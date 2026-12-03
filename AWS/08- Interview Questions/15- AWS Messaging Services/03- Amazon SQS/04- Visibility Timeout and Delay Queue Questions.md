# 04- Visibility Timeout and Delay Queue Questions

## Overview

Amazon Simple Queue Service (Amazon SQS) provides two important message scheduling and delivery-control mechanisms:

- **Visibility Timeout:** Temporarily hides a message after a consumer retrieves it, providing a processing window before the message becomes available again.
- **Delay Queue:** Temporarily postpones message availability after publication, ensuring consumers cannot retrieve the message until the configured delay expires.

Although both mechanisms control message visibility, they solve different problems.

Visibility timeout manages messages that have already been received. Delay queues control when newly published messages become available.

These mechanisms are important for building reliable asynchronous processing systems involving Python workers, Django applications, FastAPI services, microservices, and distributed background jobs.

Consider an order-processing system:

- A Django REST API publishes an order event to SQS.
- The message becomes available to Python workers.
- A worker retrieves the message.
- SQS hides the message while processing is underway.
- If processing succeeds, the worker deletes the message.
- If processing takes longer than expected, the worker extends its visibility timeout.
- If processing fails, the message becomes available again after its visibility timeout expires.

A different requirement might be to delay sending an order notification by 60 seconds after order creation. This is where delayed message delivery becomes useful.

Understanding the distinction between these mechanisms is essential for designing reliable message-processing workflows.

---

## Visibility Timeout

### What Is Visibility Timeout?

Visibility timeout is the duration for which an SQS message remains invisible to other consumers after being received.

When a consumer calls `ReceiveMessage`, SQS returns the message and temporarily prevents other consumers from retrieving it.

The message remains in the queue until it is successfully deleted or otherwise expires.

The default visibility timeout is 30 seconds.

The configurable range is 0 seconds to 12 hours.

### Why Does Visibility Timeout Exist?

Consider a queue containing a message:

```text
Orders Queue
     |
     v
Order Message
```

Suppose three workers continuously poll the queue.

Without visibility timeout, multiple workers could retrieve the same message before processing completes.

This could cause:

- Duplicate database updates.
- Multiple payment requests.
- Duplicate email notifications.
- Concurrent execution of the same background job.

Visibility timeout provides a temporary processing window.

```text
SQS Queue
    |
    v
Worker A receives Message 1
    |
    v
Message becomes invisible
    |
    +------ Worker B cannot normally retrieve Message 1
    |
    v
Worker A processes Message 1
    |
    v
Worker A deletes Message 1
```

### How Visibility Timeout Works

The lifecycle is:

1. A producer sends a message to SQS.
2. The message becomes available in the queue.
3. A consumer calls `ReceiveMessage`.
4. SQS returns the message with a receipt handle.
5. The visibility timeout starts.
6. The message becomes temporarily invisible.
7. The consumer processes the message.
8. The consumer deletes the message after successful processing.
9. If the message is not deleted, it becomes available again after visibility timeout expires.

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS
    participant A as Worker A
    participant B as Worker B

    P->>S: SendMessage
    A->>S: ReceiveMessage
    S-->>A: Message + ReceiptHandle

    Note over S: Message becomes invisible

    B->>S: ReceiveMessage
    Note over B,S: Message is not normally returned

    A->>A: Process message
    A->>S: DeleteMessage
    S-->>A: Delete successful

    Note over S: Message permanently removed
```

### Important Characteristics

- Receiving a message does not delete it.
- Visibility timeout begins when SQS delivers the message.
- Other consumers normally cannot retrieve the invisible message.
- The original consumer can continue processing.
- Successful processing should be followed by deletion.
- If the message is not deleted, it becomes available again after visibility expires.
- Visibility timeout does not guarantee exactly-once processing.

### Configuring Visibility Timeout

Visibility timeout can be configured at two levels:

- Queue-level default.
- Individual `ReceiveMessage` request.

#### Queue-Level Configuration

Use the `VisibilityTimeout` queue attribute.

AWS CLI:

```bash
aws sqs set-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
    --attributes VisibilityTimeout=120
```

This configures a default visibility timeout of 120 seconds.

Retrieve the configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
    --attribute-names VisibilityTimeout
```

#### Request-Level Configuration

A consumer can override the queue-level default when retrieving messages.

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120
)
```

This sets the visibility timeout for the messages returned by that receive request.

It does not permanently change the queue's default configuration.

### How to Choose Visibility Timeout

Visibility timeout should account for the expected processing duration and the application's failure-recovery requirements.

Example:

| Processing Scenario | Expected Duration | Suggested Initial Timeout |
|---|---:|---:|
| Simple database update | 2 seconds | 10–15 seconds |
| REST API integration | 15 seconds | 30–45 seconds |
| Document processing | 2 minutes | 3–5 minutes |
| Report generation | 10 minutes | 12–15 minutes |
| Variable-duration workflow | Unpredictable | Initial timeout with periodic extension |

These are starting points rather than fixed AWS recommendations.

The actual timeout should be determined using processing-duration measurements, failure recovery requirements, and operational constraints.

### What Happens When Visibility Timeout Expires?

Suppose:

```text
Visibility Timeout = 60 seconds
Processing Duration = 90 seconds
```

The consumer receives a message and starts processing.

After 60 seconds, the message becomes visible again because it has not been deleted.

Another worker can retrieve it while the original worker is still processing.

```mermaid
sequenceDiagram
    participant S as SQS
    participant A as Worker A
    participant B as Worker B

    A->>S: ReceiveMessage
    S-->>A: Message
    Note over S: Visibility timeout = 60 seconds

    A->>A: Processing starts

    Note over S: 60 seconds elapsed

    B->>S: ReceiveMessage
    S-->>B: Same message delivered again

    B->>B: Duplicate processing starts
    A->>A: Original processing continues

    A->>S: DeleteMessage
    B->>S: DeleteMessage
```

This can produce concurrent duplicate processing.

It is one of the most common causes of unexpected duplicate operations in SQS-based applications.

### How to Prevent Visibility Timeout Expiration During Processing

There are two primary approaches:

**Approach 1: Increase the initial visibility timeout**

Use this when processing duration is reasonably predictable.

For example, if document processing normally takes three minutes, configure a visibility timeout that provides sufficient margin.

**Approach 2: Extend visibility dynamically**

Use `ChangeMessageVisibility` when processing duration is unpredictable.

This allows a consumer to extend the visibility period while the operation is still running.

---

## ChangeMessageVisibility API

### What Is ChangeMessageVisibility?

`ChangeMessageVisibility` changes the visibility timeout of a specific received message.

It is useful when the consumer needs additional processing time.

For example:

- Large file processing.
- Long-running ETL operations.
- Report generation.
- External API workflows.
- Data transformation jobs.

### API Parameters

| Parameter | Description |
|---|---|
| `QueueUrl` | URL of the source queue |
| `ReceiptHandle` | Receipt handle of the received message |
| `VisibilityTimeout` | New visibility timeout in seconds |

### Python Example

```python
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)


def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds
    )
```

Usage:

```python
extend_visibility(
    queue_url=QUEUE_URL,
    receipt_handle=message["ReceiptHandle"],
    timeout_seconds=300
)
```

The message receives a new visibility timeout of 300 seconds from the API request.

### Resetting Visibility Timeout to Zero

A consumer can set visibility timeout to zero.

```python
sqs.change_message_visibility(
    QueueUrl=QUEUE_URL,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=0
)
```

This makes the message immediately available for retrieval again.

Use this carefully because another worker may immediately receive the message.

### Visibility Heartbeat Pattern

For unpredictable processing durations, workers can periodically extend visibility.

The heartbeat pattern prevents a message from becoming visible while the original worker is still processing it.

Example:

```python
import logging
import threading

logger = logging.getLogger(__name__)


def visibility_heartbeat(
    sqs_client,
    queue_url,
    receipt_handle,
    stop_event,
    extension_seconds=120,
    interval_seconds=60
):
    while not stop_event.wait(interval_seconds):
        try:
            sqs_client.change_message_visibility(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
                VisibilityTimeout=extension_seconds
            )

        except Exception:
            logger.exception(
                "Failed to extend message visibility"
            )
            return
```

Example integration:

```python
def process_message_with_heartbeat(message):
    stop_event = threading.Event()

    heartbeat = threading.Thread(
        target=visibility_heartbeat,
        args=(
            sqs,
            QUEUE_URL,
            message["ReceiptHandle"],
            stop_event
        ),
        daemon=True
    )

    heartbeat.start()

    try:
        process_business_operation(message)

        sqs.delete_message(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=message["ReceiptHandle"]
        )

    finally:
        stop_event.set()
        heartbeat.join(timeout=5)
```

This is an implementation pattern rather than a complete worker framework.

Production implementations should also handle:

- Worker shutdown.
- Heartbeat API failures.
- Lost receipt handles.
- Processing deadlines.
- Maximum visibility duration.
- Cancellation and duplicate execution.
- Exceptions during message deletion.

### Important Visibility Extension Limit

The maximum visibility timeout is 12 hours.

The maximum is measured from the time SQS receives the message, not reset indefinitely by repeatedly extending visibility.

A worker cannot keep one received message invisible forever by continuously calling `ChangeMessageVisibility`.

For jobs that may exceed this limit, redesign the workflow into smaller steps or use a durable job-orchestration mechanism.

### When Should You Use Visibility Heartbeats?

| Scenario | Recommended Approach |
|---|---|
| Processing takes 5 seconds consistently | Fixed timeout |
| Processing takes 2 minutes consistently | Larger fixed timeout |
| Processing takes between 1 and 10 minutes | Heartbeat |
| Processing duration is unpredictable | Heartbeat with execution deadline |
| Processing can exceed 12 hours | Split the workflow or use orchestration |

---

## Visibility Timeout and Duplicate Processing

### Does Visibility Timeout Guarantee Exactly-Once Processing?

No.

Visibility timeout reduces concurrent retrieval of the same message, but it does not guarantee exactly-once business execution.

Duplicate processing can still happen because:

- Processing exceeds the visibility timeout.
- A worker crashes before deleting the message.
- A delete request fails.
- A network failure makes the deletion result uncertain.
- SQS Standard queues provide at-least-once delivery.

Even if a worker successfully processes a message, it may crash before deleting it.

The message can subsequently be delivered again.

### Example: Duplicate Payment Processing

Suppose a payment worker processes an order.

```text
1. Worker receives payment message.
2. Worker calls payment provider.
3. Payment provider successfully charges customer.
4. Worker crashes before deleting SQS message.
5. Visibility timeout expires.
6. Another worker receives the message.
7. Payment request is executed again.
```

This can cause duplicate charges if the payment operation is not idempotent.

### Recommended Solution

Use an idempotency key derived from the business event.

```json
{
  "event_id": "evt-payment-1001",
  "event_type": "payment.authorize",
  "order_id": 1001,
  "amount": 2500,
  "currency": "INR"
}
```

Use the event identifier when calling the external payment provider, if supported.

Also maintain a persistent processing record in PostgreSQL.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The database operation and idempotency record should be committed within the same transaction.

### Production Recommendations

- Never rely exclusively on visibility timeout for duplicate prevention.
- Implement persistent idempotency.
- Use provider-supported idempotency keys for external side effects.
- Monitor message receive counts.
- Set visibility timeout based on actual processing duration.
- Use bounded concurrency.
- Handle ambiguous deletion outcomes safely.

---

## Delay Queues

### What Is a Delay Queue?

A delay queue is an SQS queue configured to postpone message availability after publication.

When a producer sends a message with a delivery delay, the message remains unavailable to consumers until the delay expires.

The maximum supported delay is 15 minutes (900 seconds).

The default delay is zero seconds.

### Why Do Delay Queues Exist?

Not every asynchronous operation needs to execute immediately.

Consider these scenarios:

- Send an order confirmation notification after a short delay.
- Retry a temporary operation after a few seconds.
- Defer background processing.
- Allow a downstream system time to become ready.
- Delay a notification until a business condition can be evaluated.

A delay queue provides a managed mechanism for postponing message delivery without requiring the producer to remain active.

### How Delay Queues Work

1. A producer sends a message.
2. SQS accepts the message.
3. The message enters a delayed state.
4. Consumers cannot retrieve the message during the delay period.
5. The delay expires.
6. The message becomes available for retrieval.

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS
    participant W as Consumer

    P->>S: SendMessage (DelaySeconds=60)

    Note over S: Message delayed for 60 seconds

    W->>S: ReceiveMessage
    Note over W,S: Delayed message unavailable

    Note over S: Delay period expires

    W->>S: ReceiveMessage
    S-->>W: Message returned

    W->>W: Process message
    W->>S: DeleteMessage
```

### Configuring a Delay Queue

SQS supports two delay configuration approaches:

- Queue-level delay.
- Per-message delay.

### Queue-Level Delay

Use the `DelaySeconds` queue attribute.

Example:

```bash
aws sqs set-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/notifications-queue \
    --attributes DelaySeconds=60
```

This configures a default delivery delay of 60 seconds for messages sent to the queue.

Retrieve the configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/notifications-queue \
    --attribute-names DelaySeconds
```

### Per-Message Delay

Standard queues support overriding the queue-level delay for individual messages.

Example:

```python
sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody='{"order_id": 1001}',
    DelaySeconds=120
)
```

This delays the message for 120 seconds.

### Important FIFO Queue Limitation

FIFO queues do not support per-message `DelaySeconds` overrides.

For FIFO queues, delivery delay must be configured at the queue level.

Changing the queue-level delay affects messages according to the FIFO queue's delay configuration.

### Delay Configuration Reference

| Configuration | Default | Minimum | Maximum |
|---|---:|---:|---:|
| Queue-level `DelaySeconds` | 0 | 0 | 900 |
| Standard per-message `DelaySeconds` | 0 | 0 | 900 |
| FIFO per-message delay override | Unsupported | - | - |

---

## Delay Queue vs Visibility Timeout

This is one of the most important SQS interview topics.

Both mechanisms make messages unavailable to consumers, but they operate at different stages of the message lifecycle.

### Comparison

| Feature | Delay Queue | Visibility Timeout |
|---|---|---|
| Purpose | Postpone initial delivery | Temporarily hide received messages |
| Applied when | Message is published | Message is received |
| Consumer has received message | No | Yes |
| Default | 0 seconds | 30 seconds |
| Maximum | 15 minutes | 12 hours |
| Main configuration | `DelaySeconds` | `VisibilityTimeout` |
| API | `SendMessage` | `ReceiveMessage`, `ChangeMessageVisibility` |
| Typical use | Deferred processing | Processing window and retry control |

### Visual Comparison

```mermaid
flowchart TD
    A[Producer publishes message] --> B{Delay configured?}

    B -->|Yes| C[Message enters delayed state]
    B -->|No| D[Message becomes available]

    C --> E[Delay expires]
    E --> D

    D --> F[Consumer receives message]
    F --> G[Visibility timeout starts]

    G --> H{Processing successful?}

    H -->|Yes| I[Delete message]
    H -->|No| J[Visibility expires]
    J --> D
```

### Interview Example

**Question:** A message should not be available to consumers for 5 minutes after publication. Which mechanism should you use?

**Answer:** Use a delay queue or per-message `DelaySeconds` for a Standard queue.

**Question:** A worker receives a message and needs 5 additional minutes to process it. Which mechanism should you use?

**Answer:** Use `ChangeMessageVisibility` to extend the visibility timeout.

---

## Delay Queue vs Message Retention Period

These concepts are also frequently confused.

| Feature | Delay Queue | Message Retention |
|---|---|---|
| Purpose | Postpone delivery | Define message lifetime |
| Starts | At message publication | At message publication |
| Controls consumer availability | Yes | Indirectly, through expiration |
| Maximum | 15 minutes | 14 days |
| Expiration behavior | Message becomes available | Message is removed after retention expires |

### Example

Suppose:

```text
DelaySeconds = 300
MessageRetentionPeriod = 86400
```

The message becomes available after approximately five minutes.

It remains subject to the queue's one-day retention period.

A delay does not extend the configured message retention period.

---

## Delay Queues and Retry Strategies

### Can Delay Queues Be Used for Retries?

Yes.

Delay queues can support simple retry workflows where failed operations should be attempted again after a fixed period.

For example, a temporary external API failure may justify retrying after 60 seconds.

However, SQS does not automatically send a failed message from one queue to another delay queue.

The application must implement that workflow.

### Retry Architecture

```mermaid
flowchart TD
    A[Main SQS Queue] --> B[Python Worker]
    B --> C{Processing successful?}

    C -->|Yes| D[Delete original message]

    C -->|No| E{Retryable failure?}

    E -->|No| F[Failure Handling or DLQ]
    E -->|Yes| G[Publish retry message]
    G --> H[Delay Queue]
    H --> I[Delay expires]
    I --> J[Main Processing Queue]
    J --> B
```

### Important Reliability Problem

When implementing application-managed retries using multiple queues, the application must coordinate the original message and the retry message.

Consider:

1. The worker publishes a retry message.
2. SQS successfully accepts the retry message.
3. The worker crashes before deleting the original message.
4. The original message becomes visible again.
5. The same operation may be retried twice.

This is another dual-write problem.

Use stable event identifiers and idempotent processing.

For workflows with more complex retry schedules, consider a dedicated retry architecture or orchestration service.

### Exponential Backoff

Exponential backoff increases the delay between repeated retry attempts.

A common formula is:

\[
delay = \min(base \times 2^{attempt-1}, maximum)
\]

Example:

```python
def calculate_retry_delay(
    attempt: int,
    base_delay: int = 5,
    maximum_delay: int = 300
) -> int:
    return min(
        base_delay * (2 ** (attempt - 1)),
        maximum_delay
    )
```

Expected delays without jitter:

| Attempt | Delay |
|---|---:|
| 1 | 5 seconds |
| 2 | 10 seconds |
| 3 | 20 seconds |
| 4 | 40 seconds |
| 5 | 80 seconds |
| 6 | 160 seconds |
| 7 | 300 seconds |

In production, add randomized jitter to avoid synchronized retries.

For example:

```python
import random


def calculate_retry_delay_with_jitter(
    attempt: int,
    base_delay: int = 5,
    maximum_delay: int = 300
) -> int:
    maximum = min(
        base_delay * (2 ** (attempt - 1)),
        maximum_delay
    )

    return random.randint(0, maximum)
```

This is a useful application-level strategy, but the resulting delay must still respect SQS's maximum delay of 900 seconds when implemented through message delivery delay.

For longer retry schedules, use other scheduling mechanisms.

---

## Delay Queues vs Amazon EventBridge Scheduler

SQS delay queues are useful for short delivery delays, but they are not general-purpose scheduling systems.

For scheduling operations minutes, hours, or days in the future, Amazon EventBridge Scheduler is often more appropriate.

| Feature | SQS Delay Queue | EventBridge Scheduler |
|---|---|---|
| Primary purpose | Delayed message delivery | Scheduled invocation |
| Maximum delay | 15 minutes | Supports long-term scheduling |
| One-time scheduling | Limited to short delay | Supported |
| Recurring schedules | Not native | Supported |
| Cron expressions | Not supported | Supported |
| Rate expressions | Not supported | Supported |
| Message delivery | SQS queue | Configurable target |
| Typical usage | Short deferred processing | Scheduled jobs and workflows |

### When to Use Each

Use SQS delay queues for:

- Short processing delays.
- Deferred message delivery.
- Simple retry workflows.
- Temporary delivery postponement.

Use EventBridge Scheduler for:

- Scheduling jobs hours or days in advance.
- Recurring tasks.
- Cron-based execution.
- Scheduled notifications.
- Time-based business workflows.

### Example Architecture

```mermaid
flowchart TD
    API[Backend API] --> ES[EventBridge Scheduler]
    ES --> SQS[SQS Queue]
    SQS --> W[Python Worker]
    W --> DB[(PostgreSQL)]
```

A Django application can create a scheduled invocation, while EventBridge Scheduler sends the event to SQS at the required time.

This separates scheduling responsibilities from message delivery and processing.

---

## Visibility Timeout with Standard and FIFO Queues

Visibility timeout is supported by both Standard and FIFO queues.

However, FIFO queues introduce additional ordering considerations.

### Standard Queue

Standard queues provide at-least-once delivery and best-effort ordering.

If a message becomes visible again, another consumer may retrieve it.

Multiple messages can be processed concurrently.

### FIFO Queue

FIFO queues preserve ordering within a message group.

When a consumer receives a message from a message group, subsequent messages in that group are generally unavailable until the current message is deleted or becomes visible again.

This behavior helps preserve ordering.

### FIFO Processing Example

```text
Message Group: ORDER-1001

Message 1: Order Created
Message 2: Payment Authorized
Message 3: Inventory Reserved
Message 4: Order Shipped
```

Suppose a worker receives Message 1.

Until it is deleted or becomes visible again, later messages in the same message group are not normally available for processing.

This prevents subsequent messages in that group from overtaking the earlier message.

Other message groups can still be processed independently.

### Production Considerations

- Use message groups to isolate independent workflows.
- Avoid excessively long visibility timeouts.
- Monitor message groups that repeatedly fail.
- Implement idempotency.
- Consider how visibility expiration affects ordering.
- Use DLQ recovery procedures that preserve business sequencing.

---

## Practical Python Implementation

Consider a document-processing service.

A FastAPI application publishes document-processing requests to SQS.

Python workers retrieve messages and process documents that may require several minutes.

### Producer

```python
import json
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/documents-queue"
)


def publish_document(document_id: str):
    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps({
            "event_id": f"document-{document_id}",
            "event_type": "document.process",
            "document_id": document_id
        }),
        DelaySeconds=30
    )

    return response["MessageId"]
```

The message becomes available after the configured delay.

### Consumer

```python
import json
import logging

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)


def process_document(document_id: str):
    logger.info(
        "Processing document",
        extra={"document_id": document_id}
    )

    # Perform document extraction, validation,
    # transformation, and persistence.


def consume_documents(queue_url: str):
    while True:
        response = sqs.receive_message(
            QueueUrl=queue_url,
            MaxNumberOfMessages=1,
            WaitTimeSeconds=20,
            VisibilityTimeout=300
        )

        for message in response.get("Messages", []):
            try:
                payload = json.loads(message["Body"])

                process_document(
                    payload["document_id"]
                )

                sqs.delete_message(
                    QueueUrl=queue_url,
                    ReceiptHandle=message["ReceiptHandle"]
                )

            except Exception:
                logger.exception(
                    "Document processing failed",
                    extra={
                        "message_id": message["MessageId"]
                    }
                )
```

For production deployment, extend this implementation with:

- Persistent idempotency.
- Visibility heartbeat for variable-duration processing.
- Graceful shutdown.
- Bounded concurrency.
- Failure classification.
- DLQ configuration.
- Structured metrics.
- Explicit processing deadlines.

---

## Production Best Practices

### Visibility Timeout Best Practices

| Area | Recommendation |
|---|---|
| Initial timeout | Base it on measured processing duration |
| Long-running jobs | Use periodic visibility extension |
| Maximum duration | Respect the 12-hour visibility limit |
| Duplicate prevention | Implement idempotent consumers |
| Worker crashes | Allow visibility expiration for redelivery |
| Monitoring | Track processing duration and receive counts |
| Shutdown | Stop receiving new messages and handle in-flight work safely |

### Delay Queue Best Practices

| Area | Recommendation |
|---|---|
| Delivery delay | Use only when delayed availability is required |
| Maximum delay | Respect the 900-second limit |
| FIFO queues | Configure delay at queue level |
| Long-term scheduling | Use EventBridge Scheduler |
| Retry workflows | Add bounded retries and jitter |
| Duplicate publication | Use stable event identifiers |
| Monitoring | Track delayed messages and delivery latency |

### Operational Recommendations

**Measure processing duration**

Collect processing-duration percentiles such as P50, P95, and P99.

Use these measurements to select visibility timeout values.

**Control worker concurrency**

Do not allow workers to retrieve more messages than they can process within the visibility window.

**Handle downstream failures**

If a database or external API is unavailable, avoid continuously retrying without backoff.

**Implement graceful shutdown**

During container termination:

1. Stop accepting new messages.
2. Allow in-flight operations to complete within the shutdown deadline.
3. Delete successfully processed messages.
4. Leave incomplete messages undeleted.
5. Allow SQS to redeliver them when visibility expires.

**Monitor queue health**

Track:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `ApproximateAgeOfOldestMessage`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`

**Secure message operations**

Use least-privilege IAM policies for `ReceiveMessage`, `DeleteMessage`, and `ChangeMessageVisibility`.

Encrypt sensitive messages using SSE-SQS or SSE-KMS as appropriate.

---

## Common Mistakes and Production Pitfalls

### Setting Visibility Timeout Below Processing Duration

**Problem:** Multiple workers process the same message concurrently.

**Why it happens:** The message becomes visible before the original worker finishes.

**Solution:** Increase the timeout or implement periodic visibility extension.

### Setting Visibility Timeout Excessively High

**Problem:** Failed messages take too long to become available again.

**Why it happens:** A crashed worker leaves messages invisible for an unnecessarily long period.

**Solution:** Balance processing duration against recovery requirements.

### Assuming Visibility Timeout Prevents All Duplicate Processing

**Problem:** Duplicate business operations still occur.

**Why it happens:** Visibility timeout is treated as an exactly-once processing guarantee.

**Solution:** Implement persistent idempotency independently.

### Confusing DelaySeconds with VisibilityTimeout

**Problem:** Messages become available at unexpected times.

**Why it happens:** Both configurations control message visibility but operate at different lifecycle stages.

**Solution:** Use `DelaySeconds` before initial delivery and visibility timeout after retrieval.

### Using Delay Queues for Long-Term Scheduling

**Problem:** Scheduling requirements exceed the 15-minute delay limit.

**Why it happens:** SQS is treated as a general-purpose scheduling system.

**Solution:** Use EventBridge Scheduler for longer-term and recurring schedules.

### Extending Visibility Without a Processing Deadline

**Problem:** Messages can remain invisible for extended periods without meaningful progress.

**Why it happens:** Heartbeats continue even when the business operation is stuck.

**Solution:** Implement maximum execution durations, heartbeat health checks, and failure recovery.

### Ignoring Heartbeat Failures

**Problem:** A message becomes visible while the original worker continues processing.

**Why it happens:** The worker assumes visibility extension always succeeds.

**Solution:** Treat failed extensions as a potential duplicate-processing condition and rely on idempotency.

### Implementing Retries Without Jitter

**Problem:** Many workers retry simultaneously after a downstream outage.

**Why it happens:** Fixed retry intervals synchronize requests.

**Solution:** Use exponential backoff with randomized jitter.

### Assuming FIFO Supports Per-Message Delay

**Problem:** Message publication fails or behaves differently from the expected configuration.

**Why it happens:** Standard and FIFO queue delay capabilities are assumed to be identical.

**Solution:** Configure FIFO queue-level delay and do not use per-message `DelaySeconds` overrides.

---

## Interview Questions and Answers

### What is visibility timeout in Amazon SQS?

Visibility timeout is the period during which a received message remains invisible to other consumers.

It gives the current consumer time to process and delete the message.

If the message is not deleted before the timeout expires, it becomes available again.

### What is the default visibility timeout?

The default visibility timeout is 30 seconds.

### What is the maximum visibility timeout?

The maximum visibility timeout is 12 hours.

### Can visibility timeout be changed after receiving a message?

Yes.

Use the `ChangeMessageVisibility` API with the receipt handle returned by `ReceiveMessage`.

### What happens when visibility timeout expires?

The message becomes available again and can be received by another consumer.

### Does visibility timeout guarantee exactly-once processing?

No.

It reduces concurrent duplicate retrieval but does not eliminate duplicate delivery or execution.

Idempotency is still required.

### What happens if a worker takes longer than the visibility timeout?

The message can become visible while the original worker is still processing it.

Another worker may retrieve and process the same message.

### How can you handle long-running SQS messages?

Use a sufficiently large initial visibility timeout or periodically extend it using `ChangeMessageVisibility`.

Implement a heartbeat mechanism when processing duration is unpredictable.

### Can visibility timeout be set to zero?

Yes.

Setting it to zero makes the received message immediately available again.

### What is a delay queue?

A delay queue postpones message availability after publication.

Consumers cannot retrieve delayed messages until the configured delay expires.

### What is the maximum delay supported by SQS?

The maximum supported delivery delay is 15 minutes, or 900 seconds.

### What is the default delay for an SQS queue?

The default delay is zero seconds.

### What is the difference between DelaySeconds and VisibilityTimeout?

`DelaySeconds` postpones initial message availability after publication.

`VisibilityTimeout` hides a message temporarily after a consumer receives it.

### Can Standard queues support per-message delay?

Yes.

Standard queues support the `DelaySeconds` parameter in `SendMessage`.

### Can FIFO queues support per-message delay?

No.

FIFO queues do not support per-message delay overrides. Delay must be configured at the queue level.

### Can visibility timeout be configured per message?

Yes.

A consumer can configure the visibility timeout for messages returned by a receive request or change it later using `ChangeMessageVisibility`.

### What is the difference between delay queue and retention period?

A delay queue postpones message availability.

Message retention determines how long SQS keeps a message before expiration.

### Does SQS automatically retry failed messages?

SQS makes undeleted messages available again after visibility timeout expires.

It does not automatically implement application-specific exponential backoff.

### Can a delay queue implement exponential backoff?

Yes, an application can calculate retry delays and publish messages with different delay values, subject to the 15-minute limit.

For longer retry schedules, use another scheduling or orchestration mechanism.

### What is the visibility heartbeat pattern?

It is a technique in which a consumer periodically extends a message's visibility timeout while processing continues.

It is useful for long-running operations with unpredictable execution duration.

### What happens if ChangeMessageVisibility fails?

The message may become visible when its existing visibility timeout expires.

Another worker may retrieve it, potentially causing duplicate processing.

The application should monitor heartbeat failures and implement idempotency.

### Can a message remain invisible indefinitely?

No.

Visibility timeout is limited to 12 hours from the time SQS receives the message.

### Can DelaySeconds be greater than 15 minutes?

No.

SQS supports a maximum delivery delay of 900 seconds.

Use EventBridge Scheduler for longer scheduling requirements.

---

## Scenario-Based Interview Questions

### Scenario: A Python worker takes 90 seconds to process a message, but the visibility timeout is 30 seconds. What happens?

After 30 seconds, the message becomes available again.

Another worker may retrieve it while the original worker is still processing.

Increase the visibility timeout or implement periodic visibility extension.

### Scenario: A worker crashes after processing a payment but before deleting the message. How would you prevent duplicate charges?

Use a stable payment idempotency key.

The payment provider should recognize repeated requests with the same key and avoid creating duplicate charges.

Persist the processing result in PostgreSQL and make the consumer idempotent.

### Scenario: Your document-processing workload takes between 2 and 20 minutes. How would you configure visibility timeout?

Use an initial visibility timeout appropriate for typical processing duration and implement a heartbeat mechanism to extend it while processing continues.

Set an execution deadline and account for the 12-hour maximum visibility duration.

### Scenario: A message must be processed exactly 10 minutes after publication. Which mechanism would you use?

Use an SQS delay configuration with `DelaySeconds=600` if the requirement is a simple short delay.

If exact scheduling or stronger timing requirements are involved, consider EventBridge Scheduler.

### Scenario: A notification must be sent 24 hours after an order is created. Can you use an SQS delay queue?

No.

SQS delay queues support a maximum delay of 15 minutes.

Use EventBridge Scheduler to invoke an SQS target or another suitable service after 24 hours.

### Scenario: Your application retries failed messages every 5 seconds, causing excessive traffic against an unavailable API. What would you change?

Implement exponential backoff with jitter.

Classify transient and permanent failures, respect downstream retry guidance, and limit the maximum retry duration.

### Scenario: A worker extends visibility every minute, but processing is stuck for several hours. What is the problem?

The heartbeat mechanism does not distinguish healthy progress from a stuck operation.

Introduce execution deadlines, progress monitoring, cancellation, and bounded retries.

### Scenario: Your FIFO queue processes messages sequentially, but throughput is low. How would you improve it?

Use multiple independent message groups to enable parallel processing.

Each message group maintains its own ordering, while separate groups can be processed concurrently.

Ensure that the number of groups and consumer concurrency match downstream processing capacity.

### Scenario: A worker changes visibility timeout to zero after a temporary failure. What happens?

The message becomes immediately available for another receive attempt.

Another worker may retrieve it without waiting for the original timeout to expire.

Use this only when immediate retry is intentional and safe.

### Scenario: A message becomes visible even though the worker is still processing it. How would you investigate?

Inspect:

- Initial visibility timeout.
- Actual processing duration.
- Heartbeat frequency.
- `ChangeMessageVisibility` API errors.
- Worker shutdown events.
- Network failures.
- Receipt handle usage.

Then correct timeout configuration and ensure duplicate processing is safe.

---

## Key Takeaways

- **Visibility timeout** temporarily hides received messages, providing consumers with time to complete processing before messages become available again.
- **ChangeMessageVisibility** allows workers to extend or reset visibility, making it useful for long-running and variable-duration operations.
- **Delay queues** postpone initial message availability and support delays up to 15 minutes; they are fundamentally different from visibility timeout.
- **Idempotency and bounded retries** remain essential because neither visibility timeout nor delayed delivery guarantees exactly-once business execution.
- **EventBridge Scheduler** is more appropriate for long-term and recurring scheduling, while SQS delay queues are designed for short deferred message delivery.