# 01- Core SQS Interview Questions

## Overview

Amazon Simple Queue Service (SQS) is a fully managed message queuing service used to decouple application components and distribute asynchronous workloads.

SQS allows producers to send messages without requiring consumers to be available at the same time. Consumers retrieve messages independently, process them, and delete them after successful completion.

In backend architectures, SQS is commonly used for background jobs, microservice communication, asynchronous workflows, workload buffering, and reliable task processing.

A strong understanding of SQS requires more than knowing `SendMessage` and `ReceiveMessage`. Production systems must account for visibility timeouts, duplicate delivery, idempotency, dead-letter queues, FIFO ordering, consumer scaling, and failure recovery.

## Core SQS Concepts

### What is Amazon SQS?

Amazon SQS is a managed message queue service that enables asynchronous communication between distributed application components.

A producer sends a message to a queue. A consumer retrieves and processes the message independently.

```mermaid
flowchart LR
    P[Producer] --> Q[SQS Queue]
    Q --> C1[Consumer 1]
    Q --> C2[Consumer 2]
    Q --> C3[Consumer 3]
```

**Why it exists:**

Without a messaging layer, application components often communicate synchronously. This creates runtime dependencies between services.

For example, an order API that directly calls an email service, analytics service, and inventory service must wait for those dependencies or handle their failures.

With SQS, the API can publish work to a queue and return without waiting for background processing.

**Advantages:**

- Decouples producers and consumers.
- Buffers workloads during traffic spikes.
- Supports independent consumer scaling.
- Provides managed message retention.
- Supports retry and failure-handling mechanisms.
- Reduces synchronous dependencies.

**Limitations:**

- Standard queues can deliver duplicate messages.
- Standard queues provide best-effort ordering.
- Consumers must explicitly delete successfully processed messages.
- SQS does not provide arbitrary exactly-once business processing.
- Queue-based communication introduces eventual processing rather than immediate completion.

### Explain the SQS message lifecycle.

An SQS message typically passes through the following states:

1. The producer sends a message.
2. SQS stores the message.
3. A consumer receives the message.
4. SQS hides the message during the visibility timeout.
5. The consumer processes the message.
6. The consumer deletes the message after successful processing.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> InFlight: ChangeMessageVisibility
    Deleted --> [*]
```

The important distinction is that receiving a message does not remove it from the queue.

If the consumer crashes before deleting it, the message becomes visible again after the visibility timeout.

**Production consideration:** Delete a message only after its business operation has completed successfully and the result is durable.

### What are the main components of SQS?

| Component | Responsibility |
|---|---|
| Queue | Stores messages until they are deleted or expire |
| Producer | Sends messages to the queue |
| Consumer | Retrieves and processes messages |
| Message body | Contains the application payload |
| Message attributes | Carries optional metadata |
| Message ID | Identifies a message assigned by SQS |
| Receipt handle | Identifies a particular received instance for deletion or visibility changes |
| Visibility timeout | Temporarily hides a received message |
| Retention period | Determines how long SQS retains a message |
| Dead-letter queue | Stores messages that exceed configured receive attempts |

### What is the difference between a message ID and a receipt handle?

This is a frequently tested distinction.

| Message ID | Receipt handle |
|---|---|
| Assigned when the message is sent | Returned when the message is received |
| Identifies the message | Identifies a particular receive instance |
| Remains associated with the message | Changes on subsequent receives |
| Not used to delete the message | Required for deleting the received message |
| Not an application idempotency key | Not a business idempotency key |

Example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=1,
)

for message in response.get("Messages", []):
    receipt_handle = message["ReceiptHandle"]

    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
    )
```

**Common mistake:** Reusing an old receipt handle after the message becomes visible and is received again.

Use the latest receipt handle returned by `ReceiveMessage`.

### What is the difference between short polling and long polling?

SQS supports two message retrieval approaches.

| Short polling | Long polling |
|---|---|
| Returns immediately based on sampled servers | Waits for messages or the configured wait period |
| Can return empty responses even when messages exist | Reduces empty responses |
| Can increase unnecessary API requests | Reduces unnecessary polling |
| Suitable for specific low-latency polling patterns | Recommended for most asynchronous consumers |

Long polling supports a `WaitTimeSeconds` value from 1 to 20 seconds.

Example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)
```

**Production recommendation:** Use long polling for most consumers. Configure the HTTP read timeout to exceed the long-poll wait time, with additional network and processing margin.

### What is the maximum SQS message size?

SQS supports a maximum message size of **1 MiB (1,048,576 bytes)**.

The limit applies to the complete message, including its body and applicable message attributes.

For larger payloads, use an external object store such as Amazon S3 and publish a reference.

Example:

```json
{
  "event_id": "evt-123",
  "event_type": "DocumentUploaded",
  "data": {
    "bucket": "application-documents",
    "key": "uploads/document-123.pdf",
    "version_id": "3Lg..."
  }
}
```

The consumer retrieves the object using appropriate IAM permissions.

**Production consideration:** Ensure the S3 object remains available for the entire processing, retry, and recovery period.

## Standard and FIFO Queues

### What is the difference between Standard and FIFO queues?

SQS provides two queue types: Standard and FIFO.

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| Delivery semantics | At-least-once | FIFO processing with deduplication support |
| Ordering | Best-effort | Preserved within message groups |
| Message duplication | Possible | Deduplication reduces duplicate sends within a bounded interval |
| Throughput | High and automatically scalable | Depends on FIFO throughput mode and message-group distribution |
| Message groups | Not supported | Supported |
| Deduplication ID | Not supported | Supported |
| Typical use case | Background jobs, independent tasks | Ordered business workflows |

**Standard queue:**

Use when high throughput and independent message processing matter more than strict ordering.

**FIFO queue:**

Use when messages must be processed in order within a business entity or workflow.

Examples include:

- Account balance updates.
- Order lifecycle transitions.
- Inventory state changes.
- Sequential financial operations.

**Important:** FIFO deduplication does not eliminate the need for application-level idempotency.

### Does a Standard queue guarantee message ordering?

No.

Standard queues provide best-effort ordering. Messages may be delivered more than once and can be received in a different order from publication.

If ordering is a business requirement, use a FIFO queue and an appropriate `MessageGroupId`.

Do not attempt to reconstruct strict ordering from Standard queue arrival timestamps alone.

### How does FIFO message ordering work?

FIFO queues use message groups.

Messages with the same `MessageGroupId` are processed in order. Different message groups can be processed independently.

Example:

```text
MessageGroupId = order-1001

1. OrderCreated
2. PaymentCompleted
3. OrderShipped
```

A separate order can use another group:

```text
MessageGroupId = order-1002

1. OrderCreated
2. PaymentCompleted
```

This allows independent processing across orders while preserving ordering within each order.

**Production recommendation:** Use a stable business entity identifier as the message group ID.

Avoid a single global message group unless global serialization is genuinely required.

### What is message deduplication in FIFO queues?

FIFO queues support message deduplication to prevent duplicate sends within a five-minute deduplication interval.

There are two main approaches:

- Content-based deduplication.
- Explicit `MessageDeduplicationId`.

Example:

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=payload,
    MessageGroupId=f"order-{order_id}",
    MessageDeduplicationId=event_id,
)
```

Content-based deduplication generates a deduplication identifier using the message body. Message attributes are not included in the content-based hash.

**Important limitation:** The five-minute deduplication interval does not guarantee that a business event can never be processed twice.

Consumers should still maintain durable idempotency records.

## Visibility Timeout and Message Processing

### What is visibility timeout?

Visibility timeout is the period during which a received message remains hidden from other consumers.

When a consumer receives a message, SQS makes it temporarily invisible.

If the consumer successfully processes and deletes the message, it is removed from the queue.

If the consumer fails to delete it, the message becomes visible again after the visibility timeout expires.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS
    participant C as Consumer

    P->>Q: SendMessage
    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    Note over Q: Message becomes invisible
    C->>C: Process message
    C->>Q: DeleteMessage
    Q-->>C: Successful deletion
```

### What happens if processing takes longer than the visibility timeout?

If the visibility timeout expires before the consumer deletes the message, another consumer may receive it.

This can cause concurrent duplicate processing.

Possible solutions:

- Set an appropriate initial visibility timeout.
- Extend visibility using `ChangeMessageVisibility`.
- Use bounded processing time.
- Make consumers idempotent.
- Avoid holding messages while waiting indefinitely for external dependencies.

Example:

```python
sqs.change_message_visibility(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=180,
)
```

**Important:** The maximum visibility timeout is 12 hours, measured from the original receive. Repeated extensions do not reset this maximum.

### What is the default visibility timeout?

The default visibility timeout is 30 seconds.

The configurable range is 0 seconds to 12 hours.

Choose a value based on actual processing duration, including:

- Database operations.
- External API calls.
- File processing.
- Network delays.
- Application retries within the same receive attempt.

A timeout that is too short causes unnecessary duplicate processing. A timeout that is too long delays recovery when a consumer crashes.

### What is the difference between message retention and visibility timeout?

| Visibility timeout | Message retention |
|---|---|
| Controls how long a received message stays invisible | Controls how long a message remains in the queue |
| Applies after receiving a message | Applies from the message's enqueue time, subject to queue-specific timestamp behavior |
| Used to coordinate consumers | Used to control message lifetime |
| Can be changed during processing | Configured at queue level |

SQS message retention can be configured from 1 minute to 14 days.

**Common mistake:** Increasing message retention to fix duplicate processing. Retention and visibility timeout solve different problems.

## Delivery Guarantees and Idempotency

### Does SQS guarantee exactly-once delivery?

The answer depends on queue type, but neither Standard nor FIFO should be treated as a guarantee of exactly-once business processing.

Standard queues provide at-least-once delivery. A message can be delivered more than once.

FIFO queues provide deduplication capabilities for message sends and ordered processing within message groups, but consumers can still encounter application-level retry and failure scenarios.

For example:

1. Consumer receives a message.
2. Consumer commits a database transaction.
3. Consumer crashes before deleting the SQS message.
4. SQS makes the message visible again.
5. Another consumer receives it.

The business operation may already have completed.

**Correct solution:** Implement durable idempotency at the application layer.

### How do you implement an idempotent SQS consumer?

Use a stable event ID and a database uniqueness constraint.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Example Django processing logic:

```python
from django.db import IntegrityError, transaction

def process_event(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(event_id=event_id)
        except IntegrityError:
            return

        order = Order.objects.select_for_update().get(
            id=event["data"]["order_id"]
        )

        order.mark_processed()
        order.save(update_fields=["status"])
```

The event claim and business operation occur in one database transaction.

For external API operations, use the provider's idempotency key where supported.

**Senior-level consideration:** Idempotency must cover the actual side effect, not merely message receipt.

### Why should consumers delete messages only after successful processing?

Deleting before processing completes can permanently lose work if the application crashes afterward.

Correct sequence:

```text
Receive
  |
Validate
  |
Process
  |
Commit business transaction
  |
Delete message
```

If processing fails, leave the message undeleted so it can be retried or eventually moved to a DLQ.

However, a failure after committing business state but before deletion can cause duplicate delivery. This is why idempotency is essential.

## Dead-Letter Queues and Failure Handling

### What is an SQS dead-letter queue?

A dead-letter queue (DLQ) stores messages that cannot be successfully processed after a configured number of receives.

A source queue uses a redrive policy containing:

- DLQ ARN.
- `maxReceiveCount`.

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

The message is moved to the DLQ when its receive count exceeds the configured threshold.

### Why are DLQs important?

DLQs prevent repeatedly failing messages from consuming normal processing capacity indefinitely.

They help isolate:

- Invalid payloads.
- Unsupported event schemas.
- Permanent business validation failures.
- Poison messages.
- Repeated downstream processing failures.

A DLQ should have monitoring, ownership, retention policies, and a documented recovery process.

### What is the difference between an SNS subscription DLQ and an SQS consumer DLQ?

These DLQs protect different stages of a messaging pipeline.

| SNS subscription DLQ | SQS consumer DLQ |
|---|---|
| Configured on an SNS subscription | Configured on an SQS source queue |
| Captures notifications SNS cannot deliver successfully | Captures messages repeatedly received without successful deletion |
| Handles delivery failures | Handles consumer processing failures |
| Used for failed SNS-to-endpoint delivery | Used for failed SQS message processing |

Do not confuse the two failure boundaries.

### What happens when a message reaches the DLQ?

The message is moved according to the source queue's redrive policy.

The application team must then:

1. Inspect the message.
2. Identify the failure reason.
3. Correct the underlying problem.
4. Validate the message.
5. Redrive or replay it safely.
6. Monitor recovery.

Do not automatically redrive every DLQ message without understanding the failure.

### What is `maxReceiveCount`?

`maxReceiveCount` determines how many receives a message can undergo before SQS moves it to the DLQ.

It counts receives, not the number of business-processing attempts inside one receive.

Choose the threshold based on:

- Expected transient failures.
- Processing duration.
- Visibility timeout.
- Downstream dependency recovery behavior.
- Operational alerting requirements.

A low value can send recoverable messages to the DLQ too early. A very high value can waste processing capacity on permanently invalid messages.

## SQS Integration with Backend Applications

### How would you integrate SQS with a Django application?

A common production architecture uses Django REST Framework for synchronous API requests and SQS for asynchronous processing.

```mermaid
flowchart TD
    API[DRF API] --> DB[(PostgreSQL)]
    API --> Q[SQS Queue]
    Q --> W[Background Worker]
    W --> DB
    W --> EXT[External Service]
```

Typical use cases:

- Sending emails.
- Generating reports.
- Processing uploaded documents.
- Calling external APIs.
- Executing background workflows.

For critical database-to-queue publishing, use a transactional outbox rather than relying on an unprotected dual write.

### How would you consume SQS messages using Python?

Boto3 provides the SQS client.

```python
import json
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

def poll_messages(queue_url: str) -> None:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        VisibilityTimeout=120,
    )

    for message in response.get("Messages", []):
        try:
            event = json.loads(message["Body"])
            process_event(event)

            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=message["ReceiptHandle"],
            )
        except Exception:
            # Log the failure and leave the message for retry.
            continue
```

For production implementations:

- Use structured logging.
- Handle shutdown signals.
- Configure HTTP connection and read timeouts.
- Implement idempotency.
- Add bounded concurrency.
- Monitor receive counts and processing failures.
- Avoid logging sensitive message contents.
- Ensure processing duration is compatible with visibility timeout.

### How would you integrate SQS with Celery?

SQS can be used as a broker for Celery.

A typical setup uses:

- Celery workers to execute tasks.
- SQS as the message broker.
- Django or FastAPI as the application layer.
- PostgreSQL as the business data store.

Important considerations:

- Configure acknowledgement behavior deliberately.
- Understand Celery's visibility timeout configuration.
- Ensure task execution is idempotent.
- Monitor queue depth and task failures.
- Configure worker concurrency based on downstream capacity.

Do not assume that Celery's task acknowledgment behavior automatically provides exactly-once processing.

### What is the difference between SNS and SQS?

| SNS | SQS |
|---|---|
| Publish-subscribe | Message queue |
| Push-based delivery | Consumer polling |
| Broadcast to subscribers | Competing consumers |
| Subscription filtering | Consumer-side filtering or application routing |
| Commonly used for fan-out | Commonly used for buffering and task processing |
| Does not provide general-purpose consumer retention | Provides configurable message retention |

A common architecture combines both:

```mermaid
flowchart TD
    P[Publisher] --> SNS[SNS Topic]
    SNS --> Q1[SQS Queue 1]
    SNS --> Q2[SQS Queue 2]
    SNS --> Q3[SQS Queue 3]
    Q1 --> C1[Consumer 1]
    Q2 --> C2[Consumer 2]
    Q3 --> C3[Consumer 3]
```

Each consumer receives an independent queue.

## Security and Access Control

### How do you secure an SQS queue?

Use multiple security controls:

- IAM identity policies.
- SQS queue resource policies.
- Server-side encryption.
- TLS for transport.
- VPC endpoints where private network access is required.
- Least-privilege permissions.
- CloudTrail auditing.

Restrict access to required actions such as:

- `sqs:SendMessage`
- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`
- `sqs:ChangeMessageVisibility`

Avoid granting `sqs:*` unless the application genuinely requires broad queue administration.

### What is the difference between an IAM policy and an SQS queue policy?

| IAM identity policy | SQS queue resource policy |
|---|---|
| Attached to an IAM user, group, or role | Attached directly to the queue |
| Controls what the identity can access | Controls which principals can access the queue |
| Commonly used for same-account application access | Important for cross-account and service-to-service access |
| Evaluated with applicable resource policies and other authorization controls | Can explicitly authorize external principals and AWS services |

For cross-account access, both the caller's identity permissions and the queue resource policy must allow the intended operation.

### How does SQS encryption work?

SQS supports server-side encryption.

Encryption options include:

- SQS-managed encryption keys (SSE-SQS).
- AWS KMS customer-managed keys (SSE-KMS).

SSE-KMS provides additional key-management and access-control capabilities.

When using a customer-managed KMS key, verify that the relevant producer and consumer permissions and key policy support the required operations.

**Important:** Server-side encryption protects message data at rest. Use TLS for transport and application-level encryption where additional field-level protection is required.

## Monitoring and Operations

### Which CloudWatch metrics are important for SQS?

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming visible |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |
| `NumberOfEmptyReceives` | Receive requests that returned no messages |

SQS metrics are approximate. Combine them with application-level metrics for reliable operational visibility.

### How do you detect a stuck SQS queue?

Monitor:

- Oldest message age.
- Visible message count.
- In-flight message count.
- Consumer processing rate.
- Worker health.
- DLQ message count.

A growing visible message count with low deletion volume can indicate insufficient consumer capacity or repeated processing failures.

A high in-flight message count can indicate slow consumers, stuck processing, or visibility timeout misconfiguration.

**Production recommendation:** Alert on message age and DLQ growth, not only queue depth.

### How would you scale SQS consumers?

Scale consumers based on workload demand and downstream capacity.

Common approaches include:

- Kubernetes Horizontal Pod Autoscaler with queue-related metrics.
- Amazon ECS service autoscaling.
- Lambda event source mappings.
- EC2 worker fleets.
- Celery worker pools.

Important signals:

- Queue depth.
- Oldest message age.
- Average processing duration.
- Worker utilization.
- Database connection saturation.
- External API rate limits.

Avoid scaling workers without considering database and downstream dependency limits.

### How do you handle SQS outages or downstream dependency failures?

Use controlled retries and backpressure.

Recommended approach:

- Keep messages in SQS until processing succeeds.
- Use bounded processing concurrency.
- Apply exponential backoff with jitter to transient dependency failures.
- Avoid retrying permanent validation failures indefinitely.
- Use DLQs for repeated failures.
- Monitor message age and queue growth.
- Recover downstream dependencies before large-scale redrive.

A queue can buffer work during temporary failures, but it cannot provide unlimited capacity. Retention and backlog growth must be included in recovery planning.

## AWS CLI and Boto3 Reference

### Create a Standard queue

```bash
aws sqs create-queue \
  --queue-name orders-queue \
  --region ap-south-1
```

### Create a FIFO queue

```bash
aws sqs create-queue \
  --queue-name orders.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=false \
  --region ap-south-1
```

### Send a message

```bash
aws sqs send-message \
  --queue-url "$QUEUE_URL" \
  --message-body '{"event_id":"evt-123","event_type":"OrderCreated"}'
```

### Receive messages

```bash
aws sqs receive-message \
  --queue-url "$QUEUE_URL" \
  --max-number-of-messages 10 \
  --wait-time-seconds 20
```

### Inspect queue attributes

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All
```

### Delete a message

```bash
aws sqs delete-message \
  --queue-url "$QUEUE_URL" \
  --receipt-handle "$RECEIPT_HANDLE"
```

### Change visibility timeout

```bash
aws sqs change-message-visibility \
  --queue-url "$QUEUE_URL" \
  --receipt-handle "$RECEIPT_HANDLE" \
  --visibility-timeout 180
```

### Inspect DLQ attributes

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```

## Common Interview Mistakes

| Incorrect assumption | Correct understanding |
|---|---|
| Receiving a message deletes it | Messages must be explicitly deleted |
| Message ID is used for deletion | The current receipt handle is required |
| Receipt handles never change | A new receive produces a new receipt handle |
| Standard queues guarantee ordering | Standard queues provide best-effort ordering |
| FIFO guarantees exactly-once business processing | Durable application-level idempotency is still required |
| Visibility timeout controls message retention | It controls temporary message invisibility |
| Extending visibility timeout resets the 12-hour maximum | The maximum is measured from the original receive |
| `maxReceiveCount` counts application retries | It counts message receives |
| All consumers share one queue for broadcast | Consumers compete for messages in one queue |
| DLQs automatically fix failed messages | DLQs isolate failures and require recovery procedures |
| Long polling guarantees a message will be returned | It reduces empty responses but can still return none |
| Increasing worker count always improves throughput | Downstream bottlenecks can make additional workers harmful |
| SQS metrics are exact real-time counters | Several queue metrics are approximate |

## Key Takeaways

- SQS decouples producers and consumers through asynchronous message storage, retrieval, visibility control, and explicit deletion.
- Standard queues provide high-throughput, at-least-once delivery with best-effort ordering; FIFO queues provide ordering within message groups and bounded deduplication.
- Visibility timeout, receipt handles, and message retention control different parts of the message lifecycle and must be configured independently.
- Reliable consumers require durable idempotency, appropriate DLQs, controlled retries, and deletion only after successful processing.
- Production SQS architectures need least-privilege security, queue-age monitoring, downstream-aware scaling, and documented recovery procedures.