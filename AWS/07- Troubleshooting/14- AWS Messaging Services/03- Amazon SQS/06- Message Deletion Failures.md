# 06- Message Deletion Failures

## Overview

Amazon SQS message deletion failures occur when a consumer successfully receives and processes a message but cannot permanently remove it from the queue.

SQS does not automatically delete messages after delivery. A consumer must explicitly call `DeleteMessage` using the receipt handle returned by the corresponding `ReceiveMessage` operation.

If deletion fails, the message can become visible again after its visibility timeout expires. Another consumer may receive and process it, potentially repeating business operations that already succeeded.

This issue is particularly important in distributed backend systems because message processing and message deletion are separate operations. A database transaction can commit successfully while the subsequent SQS deletion request fails.

Common symptoms include:

- Messages repeatedly appearing in the queue.
- Increasing `ApproximateReceiveCount` values.
- Business operations completing more than once.
- High receive activity relative to deletion activity.
- Messages eventually moving to a dead-letter queue.
- Consumers reporting successful processing while queue depth remains unexpectedly high.

The correct investigation must distinguish between business processing failures, deletion request failures, and uncertain deletion outcomes.

## Understanding DeleteMessage

### Message deletion lifecycle

When a consumer receives a message, SQS returns the message body, message ID, and receipt handle.

The receipt handle identifies the specific receive operation. It must be supplied when deleting or changing the visibility of that message.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant SQS as Amazon SQS
    participant DB as PostgreSQL

    C->>SQS: ReceiveMessage
    SQS-->>C: Message + ReceiptHandle
    C->>DB: Execute business transaction
    DB-->>C: Transaction committed
    C->>SQS: DeleteMessage(ReceiptHandle)
    SQS-->>C: Successful response
    Note over SQS: Message is removed from the queue
```

The expected processing sequence is:

1. Receive the message.
2. Validate the payload.
3. Execute the business operation.
4. Commit the business transaction.
5. Delete the SQS message.
6. Record successful acknowledgement in application logs.

The message should not be deleted before the business operation is durable.

### DeleteMessage API behavior

The `DeleteMessage` API accepts:

| Parameter | Description |
|---|---|
| `QueueUrl` | URL of the queue containing the message |
| `ReceiptHandle` | Receipt handle returned by the current receive operation |

Example:

```python
response = sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=message["ReceiptHandle"],
)
```

A successful API response indicates that SQS accepted the deletion request. However, distributed SQS behavior means that a message copy can occasionally be delivered again, even after a successful deletion request.

Consumers must remain idempotent.

### Message ID versus receipt handle

These identifiers serve different purposes.

| Identifier | Purpose | Changes across receives? |
|---|---|---|
| Message ID | Identifies the SQS message | No |
| Receipt handle | Identifies a particular receive operation | Yes |
| Business event ID | Identifies the logical business event | No, if designed correctly |

A common implementation error is storing a receipt handle and reusing it later.

Always use the receipt handle returned by the current receive operation.

## Common Causes of Message Deletion Failures

### Incorrect or outdated receipt handle

Each successful receive operation returns a receipt handle.

When a message is received again, SQS returns a new receipt handle. The previous handle should not be treated as a permanent identifier.

Using an outdated handle can cause deletion to fail or produce unexpected results. In particular, a successful response to a deletion request using an old receipt handle does not guarantee that the message was deleted.

Incorrect implementation:

```python
stored_receipt_handle = load_receipt_handle_from_database()

sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=stored_receipt_handle,
)
```

Correct implementation:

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

Receipt handles should normally remain transient consumer data. Do not persist them as business identifiers.

### Missing IAM permissions

A consumer can successfully receive messages but fail to delete them if its IAM permissions are incomplete.

The consumer generally needs:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`, when inspecting queue attributes
- `sqs:ChangeMessageVisibility`, when extending visibility
- `sqs:GetQueueUrl`, only when resolving the queue URL through that API

Example least-privilege policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

Check the actual identity used by the application.

For example:

- ECS applications should normally use the task role.
- EKS applications can use EKS Pod Identity or IRSA.
- EC2 applications should use an instance profile.
- Local development can use an explicitly configured AWS profile.

Do not assume that the credentials used by the AWS CLI are the same credentials used by the running application.

### Wrong queue URL or AWS Region

A consumer can receive messages from one queue but attempt deletion against another queue URL.

This can happen when:

- Environment variables point to the wrong environment.
- Development and production configuration are mixed.
- The application uses an incorrect AWS Region.
- Queue URLs are hardcoded.
- Multiple queues share similar names.

Verify the queue URL and Region used by the consumer.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn VisibilityTimeout \
    --region ap-south-1
```

Compare the returned queue ARN with the expected account, Region, and queue name.

### Network failures and request timeouts

The consumer may send a deletion request but fail to receive the response.

Possible causes include:

- Temporary network interruption.
- DNS resolution failure.
- NAT gateway connectivity problems.
- VPC endpoint issues.
- Security group or network ACL restrictions.
- Proxy configuration errors.
- HTTP connection timeout.
- AWS service connectivity problems.

An important distinction exists between a confirmed failure and an uncertain outcome.

For example:

1. Consumer sends `DeleteMessage`.
2. SQS accepts the deletion.
3. Network connection breaks before the response reaches the consumer.
4. Consumer observes a timeout.

The consumer cannot safely conclude that deletion failed.

If it retries the business operation instead of handling the uncertain acknowledgement, it may execute the same operation twice.

**Recommended approach:**

- Make business processing idempotent.
- Log deletion request outcomes separately.
- Retry transient AWS requests using bounded retry policies.
- Avoid repeating completed business operations.
- Monitor network connectivity and SDK errors.

### Visibility timeout expires before deletion

A message can become visible again before the consumer deletes it.

For example:

| Event | Time |
|---|---:|
| Message received | 10:00:00 |
| Visibility timeout starts | 10:00:00 |
| Business processing starts | 10:00:02 |
| Visibility timeout expires | 10:00:30 |
| Another consumer receives the message | 10:00:31 |
| Original consumer attempts deletion | 10:00:40 |

The original consumer may still be processing when another consumer receives the same logical message.

This can lead to concurrent processing and acknowledgement problems.

Configure visibility timeout based on measured processing duration. Extend visibility for long-running operations when necessary.

Remember that the maximum visibility period is 12 hours from the original `ReceiveMessage` request. Repeated extensions do not reset that overall limit.

### Consumer crashes during acknowledgement

A consumer may complete the database transaction and terminate before deleting the message.

Typical causes include:

- Container restart.
- Kubernetes pod termination.
- ECS task replacement.
- Out-of-memory termination.
- Unhandled Python exception.
- Host failure.
- Deployment during message processing.

The business operation may already be committed, but SQS will eventually make the message available again.

Implement graceful shutdown and durable idempotency to handle this situation safely.

### Queue resource policy restrictions

A queue resource policy can restrict which principals are allowed to access the queue.

Even if an identity policy grants `sqs:DeleteMessage`, a restrictive queue policy or other authorization control can prevent the operation.

Inspect:

- Identity-based IAM policies.
- Queue resource policies.
- Permission boundaries.
- Service control policies.
- VPC endpoint policies.
- Explicit denies.

An explicit deny overrides an allow.

### KMS authorization issues

SQS server-side encryption with AWS KMS introduces additional authorization requirements for encryption-related operations.

For SSE-KMS queues, verify the relevant KMS key policy and permissions for the producer and consumer roles.

However, distinguish message deletion authorization from message encryption and decryption authorization. A KMS configuration problem should not automatically be assumed to be the cause of every `DeleteMessage` failure.

Investigate the actual AWS error code and request context.

## Diagnostic Workflow

Use a structured investigation to identify the failure rather than repeatedly restarting consumers or increasing visibility timeout.

```mermaid
flowchart TD
    A["DeleteMessage failure reported"] --> B["Inspect application exception"]
    B --> C{"AWS error or network timeout?"}
    C -->|AWS error| D["Inspect IAM, queue URL and Region"]
    C -->|Network timeout| E["Inspect DNS, VPC endpoint and connectivity"]
    D --> F["Verify current receipt handle"]
    E --> F
    F --> G["Inspect visibility timeout"]
    G --> H["Check whether business transaction committed"]
    H --> I{"Business operation committed?"}
    I -->|Yes| J["Retry acknowledgement safely"]
    I -->|No| K["Retry business processing"]
    J --> L["Verify idempotency and redelivery behavior"]
    K --> L
```

### Inspect application exceptions

Start with the exact exception returned by Boto3.

Important error codes include:

| Error | Possible explanation |
|---|---|
| `AccessDenied` | IAM or resource-policy authorization failure |
| `InvalidAddress` | Invalid queue address or URL |
| `InvalidSecurity` | Request security requirements not satisfied |
| `ReceiptHandleIsInvalid` | Invalid or unusable receipt handle |
| `RequestThrottled` | Request throttling |
| `ServiceUnavailable` | Temporary service-side failure |

The exact error response and request context should guide the investigation. Do not classify every deletion failure as an IAM problem.

### Verify the consumer identity

Use the AWS CLI with the same execution environment or credentials as the application.

```bash
aws sts get-caller-identity
```

This identifies the AWS account and principal associated with the CLI credentials.

For containerized applications, verify the actual workload identity rather than relying on a developer's local AWS profile.

### Inspect queue attributes

Retrieve the relevant queue configuration.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        VisibilityTimeout \
        RedrivePolicy \
        MessageRetentionPeriod \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
    --region ap-south-1
```

Use this information to investigate:

- Visibility timeout configuration.
- Redrive policy.
- Message backlog.
- In-flight messages.
- Retention configuration.

Queue counters are approximate and should not be treated as exact per-message lifecycle records.

### Inspect CloudWatch metrics

Monitor the relationship between received and deleted messages.

| Metric | Diagnostic purpose |
|---|---|
| `NumberOfMessagesReceived` | Detect repeated delivery |
| `NumberOfMessagesDeleted` | Monitor successful deletion activity |
| `ApproximateNumberOfMessagesVisible` | Identify available backlog |
| `ApproximateNumberOfMessagesNotVisible` | Identify in-flight messages |
| `ApproximateAgeOfOldestMessage` | Detect growing processing delays |
| `NumberOfEmptyReceives` | Understand polling behavior |

A sustained increase in received messages without corresponding deletion activity can indicate processing failures, deletion failures, or repeated delivery.

These metrics are aggregated and approximate. They cannot prove the deletion status of an individual message.

## Reliable Python Message Deletion

A production consumer should separate business processing from message acknowledgement.

The following implementation uses Boto3 and explicitly handles deletion failures.

```python
import json
import logging
import os

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]

sqs = boto3.client("sqs", region_name="ap-south-1")


def process_business_event(event: dict) -> None:
    """
    Execute an idempotent business operation.

    Database changes must be committed before this function returns.
    """
    event_id = event["event_id"]

    logger.info(
        "Processing business event",
        extra={"event_id": event_id},
    )

    # Implement the application's transactional service layer here.


def delete_message(message: dict) -> None:
    try:
        sqs.delete_message(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=message["ReceiptHandle"],
        )

        logger.info(
            "Message deletion request succeeded",
            extra={"message_id": message["MessageId"]},
        )

    except ClientError:
        logger.exception(
            "SQS message deletion failed",
            extra={"message_id": message["MessageId"]},
        )
        raise

    except BotoCoreError:
        logger.exception(
            "SQS message deletion transport or client failure",
            extra={"message_id": message["MessageId"]},
        )
        raise


def handle_message(message: dict) -> None:
    try:
        event = json.loads(message["Body"])

        if not isinstance(event, dict):
            raise ValueError("Message body must be a JSON object")

        process_business_event(event)

    except (json.JSONDecodeError, KeyError, ValueError):
        logger.exception(
            "Message validation failed",
            extra={"message_id": message["MessageId"]},
        )
        raise

    except Exception:
        logger.exception(
            "Business processing failed",
            extra={"message_id": message["MessageId"]},
        )
        raise

    # Business processing completed before acknowledgement.
    delete_message(message)
```

This implementation intentionally propagates deletion failures to the caller.

The caller should distinguish between:

- Business processing failure.
- Confirmed deletion failure.
- Uncertain deletion outcome.

Do not catch every exception and silently continue. That can hide repeated message delivery and make operational diagnosis difficult.

The `process_business_event` function must implement durable idempotency. A database transaction should commit the idempotency record and business changes together.

## Handling Uncertain DeleteMessage Outcomes

A network timeout during deletion is particularly important because the consumer may not know whether SQS accepted the request.

Consider:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant SQS as Amazon SQS
    participant DB as Database

    C->>DB: Commit business operation
    DB-->>C: Commit successful
    C->>SQS: DeleteMessage
    SQS-->>SQS: Accept deletion
    SQS--xC: Response lost
    Note over C: Consumer observes timeout
    Note over SQS: Message may already be deleted
```

The consumer must not repeat the business operation merely because the deletion response was not received.

A safe recovery strategy is:

1. Commit the business operation.
2. Attempt message deletion.
3. If deletion returns an uncertain transport error, log the outcome as unknown.
4. Do not repeat the business operation within the same processing attempt.
5. Allow normal message redelivery if the message remains available.
6. On redelivery, check the durable idempotency record.
7. Skip the completed operation and acknowledge the message.

This approach handles both possible outcomes:

- The message was deleted, so it does not reappear.
- The message was not deleted, so it can be safely processed again.

### Retry deletion versus retry business processing

These operations must be treated separately.

| Situation | Correct behavior |
|---|---|
| Business operation fails before commit | Retry business processing according to policy |
| Business operation commits and deletion succeeds | Processing complete |
| Business operation commits and deletion fails | Do not repeat business operation |
| Deletion outcome is unknown | Rely on idempotency if redelivery occurs |
| Message validation fails | Apply poison-message handling policy |

For transient deletion failures, a bounded retry of the deletion request may be appropriate while the message is still in-flight.

However, retrying deletion is not always necessary or possible. If the receipt handle becomes unusable or the visibility period expires, rely on idempotent redelivery rather than attempting to reuse an old handle.

## Database Transactions and Acknowledgement Ordering

The database transaction and SQS deletion cannot participate in one atomic distributed transaction.

This creates an unavoidable failure window.

### Correct ordering

```mermaid
flowchart TD
    A["Receive SQS message"] --> B["Begin database transaction"]
    B --> C["Insert idempotency record"]
    C --> D["Apply business changes"]
    D --> E["Commit transaction"]
    E --> F["Delete SQS message"]
    F --> G["Processing complete"]
```

If the database transaction fails, do not delete the message.

If the database transaction commits but deletion fails, redelivery must be safe.

### PostgreSQL idempotency example

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer can atomically claim the event and apply its business operation.

```python
import psycopg


def process_order_event(conn, event: dict) -> bool:
    event_id = event["event_id"]
    order_id = event["order_id"]

    with conn.transaction():
        with conn.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (event_id, event_type)
                VALUES (%s, %s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event_id, "order.created"),
            )

            if cursor.fetchone() is None:
                return False

            cursor.execute(
                """
                UPDATE orders
                SET status = %s,
                    updated_at = NOW()
                WHERE order_id = %s
                  AND status = %s
                """,
                ("PROCESSING", order_id, "PENDING"),
            )

            if cursor.rowcount != 1:
                raise ValueError(
                    f"Order {order_id} is missing or not in PENDING state"
                )

    return True
```

The unique constraint prevents concurrent consumers from successfully claiming the same event.

The idempotency record and business update commit together.

If deletion later fails, a redelivered event finds the existing record and skips the business operation.

## Batch Message Deletion Failures

SQS supports `DeleteMessageBatch` for deleting up to ten messages in one request.

Batch deletion reduces API overhead but requires explicit handling of partial failures.

A batch request can return both successful and failed entries. A successful HTTP response does not mean every requested deletion succeeded.

### Inspect partial failures

```python
def delete_processed_batch(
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

    for failed in response.get("Failed", []):
        logger.error(
            "Batch deletion failed",
            extra={
                "entry_id": failed["Id"],
                "code": failed.get("Code"),
                "message": failed.get("Message"),
                "sender_fault": failed.get("SenderFault"),
            },
        )

    logger.info(
        "Batch deletion result",
        extra={
            "requested": len(entries),
            "successful": len(successful_ids),
            "failed": len(response.get("Failed", [])),
        },
    )
```

Important practices:

- Include only messages whose business operations have completed.
- Inspect both `Successful` and `Failed`.
- Retain the mapping between batch entry IDs and original messages.
- Retry only failed deletions when appropriate.
- Do not repeat business processing for successfully committed operations.
- Use the current receipt handles.

### Batch deletion and concurrent workers

If messages are processed concurrently, ensure each worker retains the correct receipt handle for its own message.

Do not share mutable receipt-handle variables between tasks.

For Python applications, use explicit message objects or immutable task arguments when passing work to thread or process pools.

## Visibility Timeout and Deletion Reliability

Visibility timeout controls how long a message remains invisible after receipt.

It does not guarantee successful deletion.

A consumer that consistently exceeds the visibility timeout can cause another worker to receive the message before the original worker acknowledges it.

### Configure an appropriate timeout

Choose a timeout based on:

- High-percentile processing duration.
- Database latency.
- External API latency.
- Retry behavior.
- Batch processing time.
- Container shutdown duration.

Example:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes VisibilityTimeout=120 \
    --region ap-south-1
```

This changes the queue's default visibility timeout for future receives. It does not retroactively modify messages already in-flight.

### Extend visibility when necessary

For long-running operations:

```python
def extend_visibility(
    sqs_client,
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    sqs_client.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

Use the current receipt handle and monitor extension failures.

Do not repeatedly extend visibility without a maximum processing duration and recovery strategy.

## Retry Strategy and AWS SDK Configuration

Boto3 uses botocore retry behavior for eligible AWS API failures.

Retry behavior should be configured deliberately rather than implemented through unbounded application loops.

Example:

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "total_max_attempts": 4,
    },
    connect_timeout=3,
    read_timeout=10,
)

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    config=config,
)
```

Important considerations:

- SDK retries handle eligible transient service and transport failures.
- Not every error is retryable.
- Invalid receipt handles and authorization failures require investigation, not blind retries.
- A request timeout can leave the operation outcome uncertain.
- Application-level retries should be bounded.
- Avoid multiplying SDK retries by large application retry loops.
- Keep business processing idempotent.

Use exponential backoff with jitter for application-level retry workflows where appropriate.

## Docker, ECS, and Kubernetes Considerations

Message deletion failures can occur during container lifecycle events.

### Docker

Common causes:

- Container stops while processing.
- Application exits before acknowledgement.
- Docker stop timeout is too short.
- Worker crashes due to memory pressure.

Recommendations:

- Handle `SIGTERM` and `SIGINT`.
- Stop polling for new messages during shutdown.
- Allow in-flight operations to finish within the shutdown window.
- Keep business operations idempotent.
- Use container health checks that reflect actual worker health.

### Amazon ECS

ECS can stop and replace tasks during deployments, scaling, or infrastructure events.

Recommendations:

- Use the task role for SQS API operations.
- Configure an appropriate container stop timeout.
- Implement graceful shutdown.
- Stop accepting new messages before terminating.
- Do not delete messages before business transactions commit.

The ECS task execution role is generally used by the ECS agent for image pulls and log delivery. Application code should use the task role.

### Kubernetes

Kubernetes can terminate pods during deployments, scaling, and node maintenance.

Example configuration:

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

The application must handle termination signals and stop receiving new messages.

The termination grace period must account for the worker's actual shutdown behavior. A `preStop` hook does not replace application-level graceful shutdown.

## Dead-Letter Queues and Deletion Failures

Messages that repeatedly fail to be deleted or processed can eventually reach a configured DLQ.

A source queue redrive policy defines the DLQ destination and maximum receive count.

Example:

```json
{
  "maxReceiveCount": 5,
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
}
```

A DLQ is useful for isolating:

- Poison messages.
- Persistent application failures.
- Invalid payloads.
- Authorization problems.
- Messages requiring manual investigation.

However, a DLQ does not fix deletion failures. It only limits repeated delivery according to the redrive configuration.

Before redriving messages:

1. Identify why deletion or processing failed.
2. Verify whether the business operation already committed.
3. Confirm that idempotency protection is active.
4. Correct the underlying issue.
5. Redrive messages in controlled batches.
6. Monitor the source queue and DLQ.

Do not blindly redrive messages that may already have completed irreversible business operations.

## Monitoring and Observability

Message deletion should be observable independently of business processing.

### Application metrics

Track metrics such as:

| Metric | Purpose |
|---|---|
| `sqs_delete_requests_total` | Number of deletion requests |
| `sqs_delete_failures_total` | Failed deletion requests |
| `sqs_delete_unknown_outcomes_total` | Requests with uncertain outcomes |
| `sqs_messages_processed_total` | Successfully processed business messages |
| `sqs_messages_duplicate_total` | Duplicate events safely skipped |
| `sqs_visibility_extension_failures_total` | Failed visibility extensions |
| `sqs_batch_delete_partial_failures_total` | Batch deletion failures |
| `sqs_message_processing_duration_seconds` | Processing latency |

Use bounded metric labels such as queue name, consumer name, and event type.

Do not use message IDs, order IDs, or customer IDs as metric labels. Put high-cardinality identifiers in structured logs and traces instead.

### Structured logging

A useful deletion failure log entry:

```json
{
  "event": "sqs.delete.failed",
  "queue": "orders",
  "message_id": "example-message-id",
  "event_id": "evt-9f8c2a",
  "consumer": "order-worker",
  "error_code": "RequestTimeout",
  "outcome": "unknown"
}
```

Correlate the deletion attempt with the corresponding database transaction and business event.

Avoid logging receipt handles or sensitive message payloads unnecessarily.

### CloudWatch alarms

Consider alarms for:

- Increasing `ApproximateAgeOfOldestMessage`.
- Unexpected growth in visible messages.
- High in-flight message count.
- DLQ message count greater than zero.
- Unusual receive activity relative to deletion activity.

CloudWatch metrics are approximate and aggregated. Combine them with application metrics to identify actual deletion failure patterns.

## Security Considerations

Message deletion is a privileged operation because it permanently removes a message from normal queue processing.

Apply least-privilege access.

Recommended practices:

- Grant `sqs:DeleteMessage` only to authorized consumer roles.
- Restrict policies to specific queue ARNs.
- Avoid using administrator credentials in workers.
- Use workload identity through IAM roles.
- Protect queue resource policies against unauthorized access.
- Review VPC endpoint policies.
- Encrypt sensitive message data.
- Avoid exposing receipt handles in application logs.
- Audit manual deletion and DLQ redrive operations.

For SSE-KMS queues, review the key policy and required KMS permissions separately from SQS authorization.

## Testing Message Deletion Failures

A reliable consumer must be tested under failure conditions, not only during successful processing.

### Important test scenarios

| Scenario | Expected behavior |
|---|---|
| Business processing fails | Message is not deleted |
| Database transaction commits, then deletion fails | Redelivery does not repeat the business operation |
| Delete request times out | Outcome is treated as uncertain |
| Current receipt handle is used | Deletion request targets the current receive |
| Old receipt handle is used | Application does not rely on it |
| Consumer crashes before deletion | Message can be redelivered safely |
| Batch deletion partially fails | Only failed deletions are retried |
| IAM permission is missing | Failure is logged and investigated |
| Visibility timeout expires | Duplicate delivery is handled idempotently |
| DLQ redrive occurs | Previously completed operations are not repeated |

### Test idempotency independently

A critical integration test should simulate this sequence:

1. Receive a message.
2. Commit the database transaction.
3. Simulate a deletion failure.
4. Receive the same logical event again.
5. Verify that the business operation is skipped.
6. Delete the redelivered message.

Use PostgreSQL integration tests to verify transaction and uniqueness behavior.

Mocking `DeleteMessage` alone cannot prove that database idempotency is correct.

### Test batch partial failures

Verify that the consumer:

- Identifies successful entries.
- Identifies failed entries.
- Preserves the original message-to-entry mapping.
- Retries only appropriate deletion failures.
- Does not repeat completed business operations.

Use an isolated test queue or a controlled service emulator for integration testing. Validate critical behavior against AWS test queues because emulators may not reproduce every distributed service behavior.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Reusing old receipt handles | Deletion may not remove the message | Use the handle from the current receive |
| Assuming receive permission implies delete permission | Consumer can receive but cannot delete | Verify `sqs:DeleteMessage` |
| Retrying business processing after an uncertain delete result | Duplicate business operations | Use durable idempotency |
| Deleting before database commit | Message loss if the transaction fails | Commit first, then delete |
| Ignoring batch partial failures | Messages remain in the queue | Inspect successful and failed entries |
| Treating every timeout as a confirmed deletion failure | Incorrect recovery decisions | Treat uncertain outcomes separately |
| Using unbounded deletion retries | Resource exhaustion and unnecessary API traffic | Use bounded SDK and application retries |
| Ignoring visibility timeout | Concurrent processing and repeated delivery | Measure processing duration and extend visibility |
| Logging complete receipt handles | Unnecessary exposure of message-control data | Log message and event identifiers instead |
| Assuming a DLQ fixes deletion problems | Underlying acknowledgement failures remain | Correct the consumer lifecycle |
| Testing only successful deletion | Failure windows remain undiscovered | Test crashes, timeouts, and partial failures |

## Production Best Practices

- Use the receipt handle returned by the current `ReceiveMessage` operation.
- Grant consumer roles explicit, least-privilege deletion permissions.
- Verify the queue URL, account, and Region used by the application.
- Commit business changes before deleting messages.
- Make business operations idempotent to handle uncertain deletion outcomes.
- Separate business processing failures from acknowledgement failures.
- Configure visibility timeout using measured processing duration.
- Extend visibility for long-running operations where necessary.
- Inspect partial failures from `DeleteMessageBatch`.
- Use bounded SDK and application retry strategies.
- Implement graceful shutdown in Docker, ECS, and Kubernetes consumers.
- Monitor deletion failures, uncertain outcomes, receive activity, and DLQ depth.
- Test failures occurring after database commit but before message deletion.

## Key Takeaways

- SQS requires consumers to explicitly delete messages using the receipt handle returned by the current receive operation.
- Deletion failures can result from invalid receipt handles, IAM restrictions, incorrect queue configuration, network errors, or visibility timeout expiration.
- A successful business transaction and successful message deletion are separate operations; design consumers to handle uncertain acknowledgement outcomes.
- Batch deletion can partially fail, so inspect both successful and failed response entries.
- Durable idempotency, bounded retries, graceful shutdown, and deletion-specific monitoring are essential for reliable SQS consumers.