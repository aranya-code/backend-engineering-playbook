# 07- Visibility Timeout Issues

## Overview

Amazon SQS visibility timeout controls how long a message remains invisible to other consumers after it has been received.

When a consumer receives a message, SQS does not immediately remove it from the queue. Instead, the message becomes temporarily invisible. The consumer is expected to process the message and explicitly delete it before the visibility timeout expires.

Incorrect visibility timeout configuration can cause:

- Messages becoming visible while the original consumer is still processing them.
- Multiple consumers processing the same message concurrently.
- Messages repeatedly reappearing after processing.
- Increasing `ApproximateReceiveCount`.
- Unnecessary database updates and external API calls.
- Messages reaching a dead-letter queue prematurely.
- Reduced consumer throughput and increased operational cost.

Visibility timeout is a delivery coordination mechanism, not an exactly-once processing guarantee. Consumers must remain idempotent even when visibility timeout is configured correctly.

## Understanding Visibility Timeout

### What is visibility timeout?

Visibility timeout is the period during which a received message is hidden from other consumers.

When a consumer calls `ReceiveMessage`, SQS:

1. Returns the message to the consumer.
2. Makes the message temporarily invisible.
3. Starts the visibility timeout.
4. Waits for the consumer to process and delete the message.
5. Makes the message available again if it is not deleted before the timeout expires.

```mermaid
sequenceDiagram
    participant C1 as Consumer A
    participant SQS as SQS Queue
    participant C2 as Consumer B

    C1->>SQS: ReceiveMessage
    SQS-->>C1: Message
    Note over SQS: Visibility timeout starts
    C1->>C1: Process message
    Note over SQS: Timeout expires
    C2->>SQS: ReceiveMessage
    SQS-->>C2: Same logical message
    Note over C1,C2: Both consumers may process concurrently
```

If Consumer A is still processing when the timeout expires, Consumer B can receive the same message.

This can create duplicate business operations unless the consumer implements idempotency.

### Message lifecycle

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> Available: ChangeMessageVisibility(0)
    InFlight --> InFlight: Extend visibility
    Deleted --> [*]
```

| State | Description |
|---|---|
| Available | Message can be received |
| In-flight | Message has been received and is temporarily invisible |
| Deleted | Message has been successfully deleted |
| Visible again | Visibility timeout expired or visibility was explicitly changed |

A message being in-flight does not mean that business processing is progressing successfully.

## Default and Maximum Visibility Timeout

SQS visibility timeout can be configured at the queue level or overridden for an individual message during receipt or through `ChangeMessageVisibility`.

| Configuration | Value |
|---|---|
| Default visibility timeout | 30 seconds |
| Minimum visibility timeout | 0 seconds |
| Maximum visibility timeout | 12 hours |
| Maximum total visibility period | 12 hours from the original `ReceiveMessage` request |

The 12-hour limit is measured from the original receive request. Repeated visibility extensions do not reset that overall limit.

A queue-level timeout is the default applied to messages received without a per-message override.

For example, a queue configured with a 120-second visibility timeout makes newly received messages invisible for up to 120 seconds unless the consumer specifies a different value.

## Common Visibility Timeout Problems

### Timeout is shorter than processing duration

This is the most common visibility timeout configuration problem.

Consider a consumer that processes a message in 90 seconds while the queue visibility timeout is configured to 30 seconds.

| Event | Time |
|---|---:|
| Consumer A receives message | 00:00 |
| Visibility timeout starts | 00:00 |
| Consumer A starts processing | 00:02 |
| Visibility timeout expires | 00:30 |
| Consumer B receives message | 00:31 |
| Consumer A finishes processing | 01:32 |
| Consumer B continues processing | 01:40 |

Both consumers may execute the same business operation.

Possible consequences include:

- Duplicate database writes.
- Multiple payment requests.
- Concurrent updates to the same record.
- Duplicate notifications.
- Conflicting state transitions.

**Resolution:**

- Measure actual processing duration.
- Configure sufficient visibility timeout.
- Extend visibility for long-running operations.
- Use idempotency at the business-operation level.
- Limit concurrency when downstream dependencies cannot handle duplicate work.

Do not choose a timeout using only average processing duration. Use high-percentile latency and account for operational overhead.

### Processing duration is unpredictable

Some workloads have highly variable processing times.

Examples include:

- Document conversion.
- Image processing.
- Large file ingestion.
- External API orchestration.
- Report generation.
- Data synchronization.
- Long-running ETL operations.

A fixed visibility timeout may be too long for short operations and too short for unusually long operations.

A better approach is to use an initial timeout for normal processing and extend it when the operation requires more time.

### Consumer receives a batch of messages

SQS can return up to ten messages in a single `ReceiveMessage` request.

All returned messages become in-flight as part of that receive operation.

If the consumer processes messages sequentially, later messages may spend a significant portion of their visibility period waiting for earlier messages.

Example:

| Message | Processing duration | Completion time |
|---|---:|---:|
| Message A | 30 seconds | 00:30 |
| Message B | 30 seconds | 01:00 |
| Message C | 30 seconds | 01:30 |
| Message D | 30 seconds | 02:00 |

With a 60-second visibility timeout, Messages C and D may become visible before processing begins or finishes.

**Resolution:**

- Reduce `MaxNumberOfMessages`.
- Increase visibility timeout based on total batch processing duration.
- Process messages concurrently with bounded concurrency.
- Extend visibility for messages waiting in the processing pipeline.
- Separate long-running workloads into dedicated queues.

Do not increase concurrency without considering database connection limits, downstream API rate limits, and memory consumption.

### Consumer crashes before deletion

A consumer can successfully process a message but terminate before calling `DeleteMessage`.

Possible causes include:

- Python process crash.
- Docker container restart.
- ECS task replacement.
- Kubernetes pod termination.
- Out-of-memory termination.
- Host failure.
- Application deployment.

The message becomes visible again after its visibility timeout expires.

This is expected SQS behavior.

The correct solution is not to increase visibility timeout indefinitely. Use graceful shutdown, durable idempotency, and appropriate acknowledgement ordering.

### Visibility timeout is set too high

A visibility timeout that is excessively long can delay recovery from failed consumers.

For example, if a consumer receives a message and crashes immediately, the message may remain invisible for several minutes or hours.

Consequences include:

- Slower recovery from worker failures.
- Delayed message retries.
- Increased message age.
- Reduced processing capacity.
- Slower movement of repeatedly failing messages toward a DLQ.

Choose a timeout that balances duplicate-delivery risk against recovery time.

### Visibility timeout is set to zero

A visibility timeout of zero makes the message immediately available after receipt.

This can be useful when intentionally releasing a message for another consumer, but it is generally inappropriate as a normal processing configuration.

If a consumer receives a message and immediately sets visibility to zero, another consumer can receive it while the original consumer is still processing.

Avoid using zero visibility timeout as a generic retry mechanism.

## Choosing the Correct Visibility Timeout

### Estimate processing duration

Use measured processing latency rather than assumptions.

A practical starting point is to configure visibility timeout above the high-percentile processing duration, with additional headroom for acknowledgement and infrastructure delays.

For example:

| Processing duration | Possible timeout starting point |
|---|---:|
| Usually below 5 seconds | 30 seconds |
| Usually below 20 seconds | 60 seconds |
| Usually below 45 seconds | 120 seconds |
| Usually below 2 minutes | 300 seconds |
| Highly variable or long-running | Dynamic visibility extension |

These are illustrative starting points, not universal AWS recommendations. Validate them using production-like workload measurements.

### Include the complete processing lifecycle

Visibility timeout should account for more than the core business function.

Consider:

- Message deserialization.
- Schema validation.
- Database connection acquisition.
- Database transaction duration.
- External API calls.
- Internal retries.
- File processing.
- Business validation.
- Message deletion.
- Scheduling delays inside the consumer.

For batch consumers, include the time a message waits before its individual processing starts.

### Account for shutdown behavior

The visibility timeout should also fit the worker's shutdown strategy.

For example, if Kubernetes terminates a pod after a 120-second grace period, but the consumer processes messages for up to 300 seconds without extending visibility, the worker may be terminated while another consumer can already receive the same messages.

Design shutdown and visibility handling together.

## Configuring Visibility Timeout

### Configure at queue level

Use the AWS CLI to update the queue's default visibility timeout.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes VisibilityTimeout=120 \
    --region ap-south-1
```

This configures a 120-second default visibility timeout.

Inspect the current configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout \
    --region ap-south-1
```

Queue-level changes affect future receives. They do not retroactively change the visibility timeout of messages already in-flight.

### Configure per-message visibility during receipt

The `ReceiveMessage` API supports a per-message visibility timeout override through `VisibilityTimeout`.

```python
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

response = sqs.receive_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders",
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
    MessageSystemAttributeNames=[
        "ApproximateReceiveCount",
    ],
)
```

This applies the specified visibility timeout to messages returned by that receive operation.

Use it when different consumer workloads need different visibility settings. Avoid configuring conflicting values across consumers sharing the same queue without an explicit design.

### Configure with Terraform

```hcl
resource "aws_sqs_queue" "orders" {
  name                       = "orders"
  visibility_timeout_seconds = 120

  message_retention_seconds = 345600

  receive_wait_time_seconds = 20
}
```

Important considerations:

- `visibility_timeout_seconds` configures the queue default.
- `receive_wait_time_seconds` configures default long polling.
- Visibility timeout and long-polling duration serve different purposes.
- Review the visibility timeout whenever processing behavior changes.

## Extending Visibility Timeout Dynamically

For long-running operations, use `ChangeMessageVisibility`.

This API changes the visibility timeout of a message that has already been received.

### Basic implementation

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError

sqs = boto3.client("sqs", region_name="ap-south-1")


def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    try:
        sqs.change_message_visibility(
            QueueUrl=queue_url,
            ReceiptHandle=receipt_handle,
            VisibilityTimeout=timeout_seconds,
        )

    except (ClientError, BotoCoreError):
        raise
```

The consumer must use the receipt handle returned by the current receive operation.

A visibility extension failure should be treated as an operational failure. Another consumer may receive the message when its existing visibility period expires.

### Periodic visibility extension

For operations with unpredictable durations, a worker can extend visibility periodically.

```python
import logging
import threading

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def visibility_heartbeat(
    queue_url: str,
    receipt_handle: str,
    stop_event: threading.Event,
    extension_seconds: int = 120,
    interval_seconds: int = 60,
) -> None:
    while not stop_event.wait(interval_seconds):
        try:
            sqs.change_message_visibility(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
                VisibilityTimeout=extension_seconds,
            )

            logger.info("Message visibility extended")

        except (ClientError, BotoCoreError):
            logger.exception("Message visibility extension failed")
            return
```

The heartbeat should run alongside the business operation.

Example integration:

```python
def process_long_running_message(
    message: dict,
    queue_url: str,
) -> None:
    stop_event = threading.Event()

    heartbeat = threading.Thread(
        target=visibility_heartbeat,
        args=(
            queue_url,
            message["ReceiptHandle"],
            stop_event,
        ),
        daemon=True,
    )

    heartbeat.start()

    try:
        event = json.loads(message["Body"])
        process_business_event(event)

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=message["ReceiptHandle"],
        )

    finally:
        stop_event.set()
        heartbeat.join(timeout=5)
```

The example assumes `json`, `sqs`, `process_business_event`, and the logging configuration are provided by the application.

Production considerations:

- The heartbeat interval should leave sufficient time before the current visibility timeout expires.
- Do not wait until the last moment to extend visibility.
- Handle extension failures explicitly.
- Stop the heartbeat after processing and acknowledgement finish.
- Ensure the heartbeat does not continue after the message is no longer owned by the worker.
- Monitor extension failures and processing duration.
- Enforce the 12-hour maximum measured from the original receive request.

A heartbeat is a coordination mechanism, not a substitute for idempotency.

## Handling Visibility Timeout Extension Failures

A visibility extension can fail because of:

- Invalid receipt handle.
- Network interruption.
- AWS service errors.
- Missing `sqs:ChangeMessageVisibility` permission.
- Incorrect queue URL.
- Request throttling.

If an extension fails, the worker cannot safely assume that the message remains invisible for the expected period.

Recommended behavior:

1. Log the failure with the message ID and event ID.
2. Stop assuming ownership beyond the known visibility deadline.
3. Avoid starting additional irreversible work.
4. Allow in-flight processing to finish only if the operation remains safe.
5. Use idempotency to protect against concurrent redelivery.
6. Alert when extension failures become frequent.

Do not automatically delete a message simply because its visibility extension failed.

## Visibility Timeout and Idempotency

Visibility timeout cannot guarantee exactly-once processing.

Even with a sufficiently long timeout, duplicates can occur due to:

- Standard queue at-least-once delivery.
- Consumer crashes.
- Network failures.
- Failed deletion requests.
- Producer retries.
- Concurrent delivery.
- Manual message replay.

The consumer must make repeated processing safe.

### Database-backed idempotency

A PostgreSQL table can track completed events.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business update should commit in the same transaction.

```python
import psycopg


def process_event(conn, event: dict) -> bool:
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
                SET status = %s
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

The unique constraint prevents concurrent workers from successfully claiming the same event.

If the message becomes visible again, the next consumer can detect the completed event and skip the business operation.

### External API operations

Database transactions cannot atomically protect external API calls.

For example, a payment provider may successfully charge a customer while the consumer loses its connection before receiving the response.

Use a stable downstream idempotency key where supported.

```python
import requests


def submit_payment(
    payment_id: str,
    amount: int,
    api_token: str,
) -> dict:
    response = requests.post(
        "https://payments.example.com/v1/payments",
        json={
            "payment_id": payment_id,
            "amount": amount,
        },
        headers={
            "Authorization": f"Bearer {api_token}",
            "Idempotency-Key": payment_id,
        },
        timeout=(3.05, 15),
    )

    response.raise_for_status()
    return response.json()
```

The downstream provider must support and enforce the idempotency contract. For uncertain outcomes, reconcile the payment using the stable payment identifier before retrying an irreversible operation.

## Visibility Timeout and Batch Consumers

Batch processing requires special attention because visibility starts when messages are received, not when each message begins processing.

### Sequential batch processing

Suppose a consumer receives ten messages and processes them sequentially.

If each message takes 20 seconds, the last message may wait approximately 180 seconds before processing starts.

A 60-second visibility timeout is insufficient for that batch.

Possible solutions:

- Receive fewer messages per request.
- Use bounded parallel processing.
- Increase visibility timeout based on batch duration.
- Extend visibility for messages waiting in the worker.
- Separate slow messages into dedicated queues.

### Parallel batch processing

Parallel processing reduces waiting time but increases resource consumption.

Consider:

- Database connection pool capacity.
- External API concurrency limits.
- CPU and memory usage.
- Thread or process scheduling.
- Message acknowledgement ordering.
- Per-message failure isolation.

Do not acknowledge the entire batch merely because some messages succeeded.

Delete only messages whose business operations completed successfully. Inspect partial failures when using `DeleteMessageBatch`.

## Visibility Timeout and FIFO Queues

FIFO queues preserve ordering within a message group.

Visibility timeout still applies to FIFO messages.

If a message is in-flight, subsequent messages in the same message group are generally not made available for processing until the earlier message is deleted or becomes available again according to the queue's delivery behavior.

This can cause message-group blocking.

Example:

```mermaid
flowchart TD
    A["Message A: Group customer-1001"] --> B["Message B: Group customer-1001"]
    B --> C["Message C: Group customer-1001"]
    A --> D["Message A received"]
    D --> E["Message A remains in-flight"]
    E --> F["Later messages in group wait"]
    E --> G["Delete or visibility expiry"]
    G --> H["Next eligible message can be received"]
```

A long visibility timeout can delay progress for a message group when an earlier message is not deleted.

Recommendations:

- Keep FIFO message processing efficient.
- Configure visibility based on realistic processing duration.
- Extend visibility for long-running work.
- Use multiple message groups for independent workloads.
- Make processing idempotent.
- Understand the ordering consequences of moving messages to a DLQ.

FIFO ordering is per message group, not across the entire queue.

## Visibility Timeout and Dead-Letter Queues

A message that repeatedly becomes visible and is received again can eventually reach the configured DLQ after exceeding the source queue's `maxReceiveCount`.

This can happen even when the business operation occasionally succeeds but the consumer repeatedly fails to acknowledge the message.

Example redrive policy:

```json
{
  "maxReceiveCount": 5,
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
}
```

Do not increase `maxReceiveCount` to compensate for an incorrectly configured visibility timeout.

Before redriving messages:

1. Identify the processing duration.
2. Inspect visibility extension failures.
3. Verify deletion behavior.
4. Check whether business operations already completed.
5. Confirm idempotency protection.
6. Fix the underlying issue.
7. Redrive in controlled batches.

For Standard queues, a message moved to a DLQ retains its original enqueue timestamp for retention-age purposes. For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

## Docker, ECS, and Kubernetes Considerations

### Docker

A container may stop while messages are being processed.

Recommendations:

- Handle `SIGTERM` and `SIGINT`.
- Stop polling for new messages during shutdown.
- Allow in-flight work to finish within the shutdown window.
- Ensure visibility timeout accounts for processing duration.
- Use idempotency to handle unexpected termination.

### Amazon ECS

ECS tasks can be replaced during deployment, scaling, or infrastructure events.

Recommendations:

- Use the ECS task role for SQS operations.
- Configure container stop timeout appropriately.
- Implement graceful shutdown.
- Stop receiving new messages before termination.
- Avoid acknowledging messages before database transactions commit.

The task execution role is generally used by the ECS agent for operations such as image pulls and log delivery. Application code should use the task role.

### Kubernetes

Kubernetes can terminate pods during rolling deployments, scaling, and node maintenance.

Example:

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

The application must still handle termination signals and stop polling for new messages.

The termination grace period should account for the worker's actual shutdown behavior. A `preStop` hook does not replace application-level graceful shutdown.

## Monitoring and Observability

Visibility timeout problems should be monitored using both SQS metrics and application-level telemetry.

### CloudWatch metrics

| Metric | Diagnostic use |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for processing |
| `ApproximateNumberOfMessagesNotVisible` | In-flight messages |
| `ApproximateAgeOfOldestMessage` | Processing backlog and delays |
| `NumberOfMessagesReceived` | Receive activity |
| `NumberOfMessagesDeleted` | Successful deletion activity |
| `NumberOfEmptyReceives` | Consumer polling behavior |

Interpret metrics together.

For example:

- High in-flight count may indicate slow processing or insufficient consumer capacity.
- Increasing visible messages may indicate insufficient processing throughput.
- High receive activity relative to deletion activity may indicate repeated delivery or processing failures.
- Increasing oldest-message age may indicate a growing backlog.

SQS metrics are approximate and aggregated. They do not provide an exact per-message processing timeline.

### Application metrics

Track:

- Message processing duration.
- Visibility extension attempts.
- Visibility extension failures.
- Message deletion failures.
- Duplicate events detected.
- Processing failures.
- Receive count distribution.
- Number of messages approaching processing deadlines.

Use bounded labels such as queue name, consumer name, and event type.

Do not use message IDs, customer IDs, or order IDs as Prometheus labels. Put those identifiers in structured logs and traces instead.

### Structured logging

Example:

```json
{
  "event": "sqs.visibility.extended",
  "queue": "orders",
  "message_id": "example-message-id",
  "event_id": "evt-9f8c2a",
  "consumer": "order-worker",
  "extension_seconds": 120,
  "processing_stage": "document_generation"
}
```

Correlate visibility extension events with processing start, completion, database commit, and message deletion.

Avoid logging sensitive message payloads or credentials.

## IAM and Security Considerations

A consumer that extends visibility needs `sqs:ChangeMessageVisibility`.

Example policy:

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

Security recommendations:

- Use workload IAM roles.
- Restrict access to specific queue ARNs.
- Avoid hardcoded credentials.
- Review queue resource policies.
- Inspect VPC endpoint policies when using private connectivity.
- Audit manual visibility changes.
- Protect application logs from sensitive payload exposure.

Visibility extension permissions should be granted only to the consumer components that require them.

## Troubleshooting Checklist

Use this checklist when messages become visible before processing completes.

- [ ] Confirm the queue URL and AWS Region.
- [ ] Inspect the current queue visibility timeout.
- [ ] Measure actual message processing duration.
- [ ] Check whether batch processing causes messages to wait too long.
- [ ] Inspect `ApproximateReceiveCount` in existing consumer logs.
- [ ] Verify `sqs:ChangeMessageVisibility` permission.
- [ ] Check visibility extension failures.
- [ ] Verify that the current receipt handle is used.
- [ ] Inspect container termination and restart events.
- [ ] Check database transaction duration and external API latency.
- [ ] Confirm messages are deleted only after successful processing.
- [ ] Verify durable idempotency protection.
- [ ] Inspect DLQ activity and redrive configuration.
- [ ] Review CloudWatch metrics and application processing metrics.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Setting timeout based on average processing duration | Slow messages become visible too early | Use measured high-percentile latency |
| Configuring an excessively long timeout | Failed messages take longer to recover | Balance processing time and recovery time |
| Assuming visibility timeout guarantees exactly-once processing | Duplicates remain possible | Implement idempotency |
| Ignoring batch waiting time | Later messages expire before processing | Account for total batch duration |
| Extending visibility too late | Another consumer may already receive the message | Use a heartbeat with sufficient headroom |
| Ignoring extension failures | Worker assumes ownership it may no longer have | Log, alert, and handle uncertainty |
| Using zero visibility timeout for normal processing | Concurrent consumers may process the same message | Use zero only for intentional release |
| Extending indefinitely | Processing can exceed the 12-hour limit | Redesign long-running workflows |
| Increasing DLQ receive count to hide timeout issues | Failures remain unresolved | Fix processing and visibility configuration |
| Treating visibility timeout as a lock | It does not provide exclusive business execution | Use transactional idempotency |
| Ignoring shutdown behavior | Messages reappear during deployments | Implement graceful termination |

## Production Best Practices

- Configure visibility timeout using measured high-percentile processing duration.
- Account for database, network, external API, and acknowledgement latency.
- Use dynamic visibility extension for unpredictable workloads.
- Extend visibility before the existing timeout approaches expiration.
- Handle visibility extension failures explicitly.
- Respect the 12-hour maximum measured from the original receive request.
- Account for batch waiting time when receiving multiple messages.
- Keep FIFO message-group processing efficient.
- Implement durable idempotency independently of visibility settings.
- Delete messages only after successful business transaction commit.
- Coordinate worker shutdown with visibility timeout and container termination grace periods.
- Monitor in-flight messages, processing duration, extension failures, and message age.
- Use DLQs to isolate persistent failures, not to compensate for incorrect timeout configuration.

## Key Takeaways

- Visibility timeout temporarily hides a received SQS message; it does not delete the message or guarantee exclusive business processing.
- If processing exceeds the timeout, another consumer can receive the same message while the original consumer is still working.
- Configure timeout using measured processing duration, batch waiting time, and operational overhead.
- Use `ChangeMessageVisibility` for long-running work, while respecting the 12-hour limit from the original receive request.
- Durable idempotency, graceful shutdown, and visibility monitoring are essential because visibility timeout alone cannot guarantee exactly-once processing.