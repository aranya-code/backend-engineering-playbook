# 10- Common Interview Traps

## Overview

Amazon Simple Queue Service (SQS) is frequently discussed in backend engineering interviews because its behavior involves several distributed-systems concepts: at-least-once delivery, visibility timeouts, message ordering, retries, deduplication, durability, and eventual consistency.

Many interview questions appear straightforward but test whether the candidate understands the difference between queue-level guarantees and application-level guarantees.

For example:

- Does SQS guarantee that a message is processed exactly once?
- Does increasing visibility timeout prevent duplicate processing?
- Does FIFO ordering guarantee that messages are processed in business-event order?
- Does sending a message successfully mean that the consumer processed it?
- Can a dead-letter queue guarantee that failed messages are recovered?
- Does deleting a message immediately after receiving it make processing reliable?

The critical distinction is that SQS manages message storage and delivery. The application remains responsible for idempotency, transaction boundaries, business-level ordering, failure recovery, and observability.

This document covers common SQS interview traps, explains the correct engineering interpretation, and provides practical guidance for production systems.

## Delivery Semantics and Processing Guarantees

### Trap: SQS guarantees exactly-once processing

**Incorrect:** SQS guarantees that every message is delivered and processed exactly once.

**Correct:** Standard queues provide at-least-once delivery. FIFO queues provide deduplication capabilities and ordered delivery within message groups, but they do not guarantee exactly-once business processing.

A Standard queue can deliver a message more than once because distributed message replication and delivery behavior can produce duplicate deliveries.

FIFO queues support deduplication during a five-minute deduplication interval. However, a consumer can still execute the same business operation more than once if it crashes after completing the operation but before deleting the message.

Example:

1. Consumer receives a payment message.
2. Consumer charges the customer.
3. Consumer crashes before deleting the SQS message.
4. Visibility timeout expires.
5. Another consumer receives the same message.
6. The payment operation executes again unless the application prevents it.

**Production recommendation:**

Implement idempotent consumers regardless of queue type.

Use a stable business identifier, such as `payment_id`, `order_id`, or `event_id`, and enforce uniqueness at the persistence layer.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A database transaction can coordinate deduplication with business processing:

```python
from django.db import IntegrityError, transaction

def process_payment(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(event_id=event_id)
        except IntegrityError:
            return

        payment = Payment.objects.select_for_update().get(
            id=event["payment_id"]
        )

        if payment.status == "completed":
            return

        payment.status = "completed"
        payment.save(update_fields=["status"])
```

The uniqueness constraint prevents concurrent consumers from independently claiming the same event. The business operation and deduplication record must participate in the same transaction.

For external side effects, such as payment gateway calls, database transactions alone cannot provide atomicity across systems. Use provider-supported idempotency keys, transactional outbox/inbox patterns, or explicit reconciliation.

### Trap: FIFO means exactly-once execution

FIFO provides:

- Ordering within a message group.
- Deduplication based on a deduplication ID or content-based deduplication.
- Exactly-once processing support at the SQS delivery/deduplication layer under its documented conditions.

It does not guarantee that an external side effect happens exactly once.

| Concern | FIFO behavior |
|---|---|
| Message ordering | Preserved within a message group |
| Ordering across groups | Not guaranteed |
| Duplicate sends | Deduplicated within the five-minute deduplication interval |
| Consumer application execution | Can occur more than once |
| External database transaction | Not coordinated with SQS |
| External API side effect | Requires application-level idempotency |

**Interview answer:** FIFO reduces duplicate message acceptance and preserves ordering within message groups, but consumers must still be idempotent because processing and message deletion are separate operations.

### Trap: Successful SendMessage means successful processing

`SendMessage` returning successfully means SQS accepted the message.

It does not mean:

- A consumer received the message.
- A consumer processed the message.
- The business transaction committed.
- The downstream service completed its operation.

The message lifecycle is asynchronous.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS
    participant C as Consumer
    participant DB as Database

    P->>Q: SendMessage
    Q-->>P: MessageId
    Note over P,Q: Message accepted
    C->>Q: ReceiveMessage
    Q-->>C: Message body and receipt handle
    C->>DB: Execute business operation
    DB-->>C: Commit
    C->>Q: DeleteMessage
    Q-->>C: Delete confirmation
```

A production system should track processing completion separately from message publication.

Use:

- Producer-side publication metrics.
- Consumer-side success and failure metrics.
- Business-level completion status.
- Correlation IDs across services.

## Visibility Timeout Traps

### Trap: Visibility timeout prevents duplicate delivery

Visibility timeout temporarily hides a received message from other consumers.

It does not permanently lock the message or guarantee that only one consumer will ever process it.

If a consumer fails to delete the message before the visibility timeout expires, SQS makes it available again.

A duplicate can also occur in Standard queues because at-least-once delivery permits occasional duplicate delivery.

**Correct mental model:** Visibility timeout reduces concurrent delivery of the same message. It is not an exactly-once processing mechanism.

### Trap: A longer visibility timeout is always better

A long visibility timeout can reduce premature redelivery, but it also delays recovery when a consumer crashes.

A short visibility timeout allows faster recovery but can cause duplicate processing when legitimate work takes longer than expected.

| Visibility timeout | Potential consequence |
|---|---|
| Too short | Message becomes visible while processing is still running |
| Appropriate | Covers expected processing duration with recovery margin |
| Too long | Failed messages remain unavailable for longer |
| Maximum configured value | Can delay retry and recovery significantly |

The maximum SQS visibility timeout is 12 hours.

A practical configuration should account for:

- Normal processing duration.
- Worst-case processing duration.
- External API timeouts.
- Database transaction duration.
- Retry behavior.
- Consumer shutdown and deployment behavior.

For variable-duration jobs, extend visibility using `ChangeMessageVisibility`.

```python
import boto3

sqs = boto3.client("sqs")

def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

Do not blindly extend visibility indefinitely. A stuck consumer could otherwise keep a message unavailable for an excessive period.

### Trap: Visibility timeout starts when processing begins

Visibility timeout starts when SQS delivers the message to the consumer through `ReceiveMessage`, not when the consumer begins executing its business logic.

This matters when:

- Consumers prefetch messages.
- A worker has a local processing backlog.
- A message waits in an in-memory buffer.
- Multiple messages are received in one batch.

For example, receiving ten messages while processing only two concurrently can cause the remaining eight messages to consume visibility time before processing begins.

**Production recommendation:** Align receive batch size, worker concurrency, and visibility timeout. Avoid prefetching substantially more messages than the consumer can process safely.

### Trap: ChangeMessageVisibility resets the complete message lifecycle

Changing visibility affects the message's current visibility period. It does not reset the message's receive count or erase its delivery history.

Repeated receives can still contribute to the redrive policy's `maxReceiveCount`.

Do not use visibility changes as a substitute for a retry strategy.

## Message Deletion Traps

### Trap: Delete the message before processing to avoid duplicates

Deleting a message immediately after receiving it prevents SQS from redelivering that message, but it creates a message-loss risk.

If the consumer crashes after deletion and before completing the business operation, the message cannot be recovered from the source queue.

The safer sequence is:

1. Receive the message.
2. Validate the payload.
3. Execute the business operation.
4. Commit the business transaction.
5. Delete the message.

```python
def handle_message(message: dict) -> None:
    payload = parse_and_validate(message["Body"])

    process_business_operation(payload)

    sqs.delete_message(
        QueueUrl=QUEUE_URL,
        ReceiptHandle=message["ReceiptHandle"],
    )
```

The business operation must be idempotent because a crash between steps 4 and 5 can result in redelivery.

### Trap: Message ID and receipt handle are interchangeable

They are different identifiers.

| Identifier | Purpose |
|---|---|
| Message ID | Identifies the SQS message |
| Receipt handle | Identifies a particular receive instance and is used for deletion or visibility changes |

A message can receive a new receipt handle after redelivery.

Use the latest receipt handle returned by `ReceiveMessage` when deleting or changing visibility.

Using an old receipt handle can cause the operation to fail or not apply to the current receive instance.

### Trap: Deleting a message always means the message is permanently gone

A successful `DeleteMessage` removes the message from the queue, but Standard queue behavior is distributed. SQS documentation notes that a message copy can occasionally remain in a server if a server is unavailable during deletion, potentially allowing another delivery.

This is another reason consumers must be idempotent.

Do not treat queue deletion as a replacement for application-level duplicate protection.

## Standard vs FIFO Queue Traps

### Trap: FIFO is always better than Standard

FIFO provides ordering and deduplication features, but those features introduce constraints and can limit throughput depending on message-group distribution and workload.

Standard queues are appropriate when:

- Very high throughput is required.
- Strict ordering is unnecessary.
- Consumers can handle duplicate messages.
- Independent messages can be processed concurrently.

FIFO queues are appropriate when:

- Ordering within a business entity matters.
- Duplicate message acceptance must be reduced.
- Operations must be sequenced within a group.

| Requirement | Standard | FIFO |
|---|---|---|
| Ordering | Best-effort | Within message group |
| Delivery | At least once | Exactly-once processing support at queue level, subject to documented constraints |
| Deduplication | Application-managed | Five-minute deduplication mechanism |
| Throughput | Very high, nearly unlimited | Depends on batching, quotas, and message-group distribution |
| Parallelism | High | Across independent message groups |
| Consumer idempotency | Required | Still required |

### Trap: FIFO preserves ordering across the entire queue

FIFO ordering is scoped to `MessageGroupId`.

Messages within one group are processed in order. Different groups can be processed concurrently, and no global ordering is guaranteed across groups.

For example:

```text
MessageGroupId = order-101
  Event 1: OrderCreated
  Event 2: PaymentAuthorized
  Event 3: OrderShipped

MessageGroupId = order-202
  Event 1: OrderCreated
  Event 2: PaymentAuthorized
```

The events for `order-101` retain their relative order. The events for `order-202` can be processed independently.

**Production recommendation:** Choose a message group based on the entity or aggregate whose events require ordering, such as an order, account, or customer.

Avoid using one global message group unless the workload genuinely requires serialization across all messages.

### Trap: More FIFO message groups automatically guarantee more throughput

More groups can increase parallelism because independent groups can be processed concurrently.

However, throughput also depends on:

- FIFO throughput quotas.
- Per-message-group processing constraints.
- Batch size.
- Consumer concurrency.
- Downstream database capacity.
- External API rate limits.

A single hot message group can become a bottleneck even when many other groups exist.

Use message-group distribution metrics and workload analysis to identify hot partitions.

### Trap: Content-based deduplication guarantees business-level deduplication

Content-based deduplication calculates a hash from the message body when enabled.

It does not automatically consider message attributes, and messages with different bodies are not treated as duplicates even if they represent the same business operation.

For business-critical deduplication, use an explicit stable `MessageDeduplicationId` derived from the business event identifier.

```python
sqs.send_message(
    QueueUrl=FIFO_QUEUE_URL,
    MessageBody=json.dumps(event),
    MessageGroupId=event["order_id"],
    MessageDeduplicationId=event["event_id"],
)
```

The deduplication interval is five minutes. It is not a permanent event registry.

## Retry and Dead-Letter Queue Traps

### Trap: SQS automatically retries failed application processing

SQS does not understand whether application processing succeeded or failed.

It makes a message available again after visibility timeout expires if the message has not been deleted.

The consumer controls the processing outcome by deleting the message, allowing visibility to expire, or explicitly changing visibility.

A retry policy must therefore be designed at the application and queue configuration levels.

### Trap: maxReceiveCount means maximum number of processing attempts

`maxReceiveCount` controls how many times a message can be received before SQS moves it to the configured dead-letter queue.

It is not necessarily the exact number of completed business-processing attempts.

For example, a message may be received and then the consumer crashes before processing begins. That receive can still contribute to the count.

Configure the redrive policy based on expected transient failures and consumer behavior.

### Trap: Every failed message should go directly to the DLQ

Not all failures are permanent.

| Failure | Recommended handling |
|---|---|
| Temporary database outage | Retry with backoff |
| Rate-limited external API | Retry after appropriate delay |
| Invalid JSON | DLQ or quarantine |
| Unsupported schema version | DLQ and investigate compatibility |
| Missing required business entity | Retry only if eventual creation is expected |
| Authentication failure | Investigate configuration; avoid uncontrolled retries |
| Programming defect | Stop or limit retries and investigate |

A DLQ should capture messages that cannot be processed successfully after the configured receive threshold.

### Trap: DLQ redrive automatically fixes failed messages

Redriving messages moves them back toward a source queue. It does not repair malformed payloads, resolve dependency outages, or fix consumer defects.

Before redriving:

1. Identify the failure reason.
2. Confirm the consumer fix or dependency recovery.
3. Inspect message schema and business identifiers.
4. Check whether the business operation already completed.
5. Redrive a controlled batch.
6. Monitor processing results and DLQ depth.

For FIFO source queues, the DLQ must also be FIFO. For Standard source queues, use a Standard DLQ.

A FIFO source queue with a DLQ can lose end-to-end business ordering when a failed message is moved out of the source queue. Evaluate whether skipping a failed message is acceptable for the business workflow.

### Trap: DLQ retention is independent of source queue retention

The source queue and DLQ have separate retention configurations.

For Standard queues, when a message moves to a DLQ, its original enqueue timestamp is retained for expiration purposes. The DLQ retention period therefore needs to be longer than the source queue retention period to provide sufficient investigation time.

For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

Configure retention according to queue type and recovery requirements.

## Long Polling and ReceiveMessage Traps

### Trap: Long polling increases message processing latency

Long polling reduces unnecessary empty responses by allowing SQS to wait for messages before returning.

It can reduce API request volume and cost without inherently increasing processing latency.

The `WaitTimeSeconds` parameter supports values from 0 to 20 seconds.

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)
```

Use long polling for most worker-based consumers unless a specific workload requires short polling.

### Trap: MaxNumberOfMessages can be arbitrarily large

`ReceiveMessage` supports a maximum of 10 messages per request.

This is a batch retrieval limit, not a guarantee that the requested number of messages will always be returned.

SQS may return fewer messages than requested.

Consumers must handle partial and empty batches correctly.

### Trap: Long polling eliminates all empty responses

Long polling reduces empty responses but does not guarantee that every receive request returns a message.

Applications must continue polling safely and avoid treating an empty response as a queue failure.

### Trap: HTTP client timeout can be shorter than long-poll wait time

If `WaitTimeSeconds` is 20 seconds but the HTTP read timeout is shorter, the client may terminate the request before SQS returns a response.

Configure the client read timeout to exceed the long-poll wait time, with additional network margin.

For example:

```python
import boto3
from botocore.config import Config

config = Config(
    connect_timeout=5,
    read_timeout=30,
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
)

sqs = boto3.client("sqs", config=config)
```

Also configure the visibility timeout and application-level request deadlines independently.

## Message Size and Payload Traps

### Trap: SQS supports unlimited message size

SQS messages support a maximum size of 1 MiB.

Large payloads should not be placed directly in the message body.

A common architecture is to store the payload in Amazon S3 and send a reference through SQS.

```json
{
  "event_id": "evt-12345",
  "event_type": "document.uploaded",
  "bucket": "production-document-storage",
  "object_key": "documents/2026/11/document-12345.json",
  "schema_version": 2
}
```

This pattern is useful for document processing, media pipelines, and large ETL workloads.

Consider:

- S3 object lifecycle and retention.
- IAM permissions for consumers.
- Object encryption.
- Object availability and deletion.
- Payload schema versioning.
- Cleanup of orphaned objects.

### Trap: Message attributes count as unlimited metadata

Message attributes have their own limits, and message body plus attributes must comply with the SQS message-size constraints.

Do not use message attributes as an unbounded metadata store.

Use them for small routing or classification metadata, such as event type, tenant identifier, or schema version.

### Trap: SQS validates the application payload

SQS transports message content. It does not validate application-specific JSON schemas, enforce business rules, or guarantee that a consumer understands the payload.

Validate messages at the consumer boundary.

```python
from pydantic import BaseModel, Field
from uuid import UUID

class OrderCreatedEvent(BaseModel):
    event_id: UUID
    order_id: UUID
    schema_version: int = Field(ge=1)
    customer_id: UUID
```

Use explicit schema versions and define compatibility rules for producers and consumers.

## Lambda Integration Traps

### Trap: Lambda event source mappings provide exactly-once processing

Lambda event source mappings poll SQS and invoke functions with batches of messages.

If a batch fails, messages can become visible again after their visibility timeout. This can result in repeated processing.

For Standard queues, a function invocation failure can cause messages from the batch to be retried.

For FIFO queues, failures can affect subsequent processing within the same message group.

Implement idempotent function handlers.

### Trap: One failed message always requires retrying the entire batch

Without partial batch response support, a batch failure can cause all messages in that batch to be retried.

Enable `ReportBatchItemFailures` when appropriate so Lambda can identify individual messages that failed processing.

Example response:

```python
def lambda_handler(event, context):
    batch_item_failures = []

    for record in event["Records"]:
        try:
            process_record(record)
        except Exception:
            batch_item_failures.append(
                {"itemIdentifier": record["messageId"]}
            )

    return {
        "batchItemFailures": batch_item_failures
    }
```

Configure the event source mapping with the `ReportBatchItemFailures` response type.

Partial batch responses reduce unnecessary retries, but they do not eliminate the need for idempotency.

### Trap: Lambda timeout can exceed SQS visibility timeout safely

For SQS-triggered Lambda functions, configure the queue visibility timeout to accommodate the Lambda function timeout and the event source mapping's retry behavior.

AWS recommends a visibility timeout of at least six times the Lambda function timeout, plus the maximum batching window.

An insufficient visibility timeout can cause messages to reappear while Lambda is still processing them.

### Trap: Batch size determines function concurrency

Batch size controls how many messages can be delivered in an invocation. It does not directly define maximum concurrency.

Concurrency also depends on:

- Available messages.
- Event source mapping configuration.
- Function reserved concurrency.
- Account concurrency limits.
- FIFO message-group availability.
- Downstream capacity.

Monitor Lambda concurrency and SQS backlog together.

## Security and IAM Traps

### Trap: IAM permissions for SQS are interchangeable

Different operations require different permissions.

| Operation | IAM action |
|---|---|
| Send message | `sqs:SendMessage` |
| Receive messages | `sqs:ReceiveMessage` |
| Delete messages | `sqs:DeleteMessage` |
| Change visibility | `sqs:ChangeMessageVisibility` |
| Inspect queue attributes | `sqs:GetQueueAttributes` |
| Get queue URL | `sqs:GetQueueUrl` |
| Purge queue | `sqs:PurgeQueue` |

Grant only the permissions required by each producer, consumer, and operational role.

A consumer should not automatically receive permission to purge queues or modify queue policies.

### Trap: Queue policy and IAM identity policy are the same

They are different policy mechanisms.

- Identity-based IAM policies grant permissions to principals.
- SQS resource-based policies define which principals can access a queue.
- AWS KMS key policies control access to customer-managed encryption keys.

Cross-account access can require appropriate permissions in both the caller's identity policy and the queue resource policy.

For SSE-KMS, producers and consumers may also need appropriate KMS permissions, such as `kms:GenerateDataKey` and `kms:Decrypt`, depending on the operation and configuration.

### Trap: Encryption means messages are secure from every unauthorized principal

SQS encryption at rest protects stored message data. It does not replace:

- TLS for network transport.
- IAM access control.
- Queue resource policies.
- KMS key policies.
- Application-level authorization.
- Sensitive-data handling and logging controls.

Never log credentials, access tokens, or sensitive message bodies unnecessarily.

### Trap: VPC endpoints make SQS publicly inaccessible

An SQS VPC endpoint provides private connectivity from a VPC to the SQS service.

It does not automatically make the queue private or prevent access from other networks and AWS accounts.

Use endpoint policies, queue policies, IAM restrictions, and appropriate network controls together.

## Ordering and Concurrency Traps

### Trap: Processing messages concurrently is always safe

Concurrent processing can violate business ordering or create race conditions.

For example, an account balance workflow may receive:

```text
Deposit: +100
Withdrawal: -50
```

If the withdrawal is processed before the deposit, the application may encounter an invalid balance or inconsistent business state.

For Standard queues, do not assume delivery or processing order.

For FIFO queues, preserve sequential processing within a message group when business ordering matters.

### Trap: FIFO guarantees ordered completion when using multiple workers

FIFO guarantees ordered delivery within a message group, but application-level concurrency and downstream asynchronous work can still produce out-of-order completion.

If messages from the same group are processed concurrently by application code, the application can violate the intended order.

Ensure that the consumer processes messages in a group sequentially and does not acknowledge a message before its required business operation completes.

### Trap: A single FIFO message group is the best way to preserve ordering

A single message group serializes processing for that group and can limit throughput.

Prefer multiple independent groups when the business domain permits parallel processing.

For example:

```text
order-101 -> sequential events
order-102 -> sequential events
order-103 -> sequential events
```

This preserves per-order ordering while allowing different orders to progress independently.

## Polling, Scaling, and Cost Traps

### Trap: Increasing consumer count always reduces queue backlog

Additional consumers help only when the workload can be processed concurrently and downstream systems can handle the extra load.

More consumers can increase:

- Database connection pressure.
- External API throttling.
- Lock contention.
- CPU and memory usage.
- Duplicate processing during deployment or failure.

Scale consumers based on queue backlog and processing capacity, not queue depth alone.

### Trap: ApproximateNumberOfMessagesVisible is an exact queue count

SQS queue metrics are approximate.

Important metrics include:

| Metric | Meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming visible |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent |
| `NumberOfMessagesReceived` | Messages received |
| `NumberOfMessagesDeleted` | Messages deleted |

Do not build correctness guarantees or exact accounting from approximate queue metrics.

Use database records and application-level processing events for authoritative business state.

### Trap: Queue depth alone is sufficient for autoscaling

Queue depth does not indicate how quickly the system is processing messages.

A queue with 10,000 messages may be healthy if consumers process 5,000 messages per minute. A queue with 100 messages may be unhealthy if the oldest message has been waiting for an hour.

Consider:

- Visible message count.
- Age of oldest message.
- In-flight message count.
- Consumer processing duration.
- Failure rate.
- Downstream capacity.
- Target processing latency.

For worker services on ECS or Kubernetes, use queue backlog per worker or estimated drain time as part of scaling decisions.

### Trap: SQS is free if consumers use long polling

Long polling reduces unnecessary receive requests, but SQS remains a metered service.

Costs can include:

- API requests.
- Payload size and request billing units.
- FIFO-specific pricing.
- Data transfer where applicable.
- KMS requests for encrypted queues.
- Lambda invocations when using Lambda consumers.
- CloudWatch metrics and logs.

Batching can reduce API request volume, but measure the effect on latency and processing complexity.

## Producer and Consumer Design Traps

### Trap: A database commit followed by SendMessage is atomic

Consider this workflow:

```text
1. Update PostgreSQL order.
2. Commit transaction.
3. Send OrderCreated message to SQS.
```

If the application crashes between steps 2 and 3, the database is updated but the message is never published.

Reversing the order creates the opposite problem: the message may be published even if the database transaction fails.

This is a dual-write problem.

Use the transactional outbox pattern:

1. Update business data.
2. Insert an outbox event in the same database transaction.
3. Commit both changes.
4. A separate publisher reads unpublished outbox events.
5. Publish events to SQS.
6. Mark events as published after successful publication.

```sql
BEGIN;

UPDATE orders
SET status = 'created'
WHERE id = 'order-123';

INSERT INTO outbox_events (
    event_id,
    aggregate_id,
    event_type,
    payload,
    created_at
)
VALUES (
    'evt-123',
    'order-123',
    'OrderCreated',
    '{"order_id":"order-123"}',
    NOW()
);

COMMIT;
```

The publisher must also be idempotent because it can crash after sending a message but before marking the outbox record as published.

### Trap: A successful SQS send prevents message loss

A successful send confirms that SQS accepted the message. However, producer-side reliability still requires handling:

- Network timeouts.
- Transient service errors.
- Throttling.
- Client retries.
- Ambiguous outcomes where the request may have succeeded but the response was lost.

A retry after an ambiguous outcome can publish a duplicate.

Use stable event identifiers, application-level idempotency, and FIFO deduplication where appropriate.

### Trap: A consumer should retry every exception indefinitely

Unbounded retries can create poison-message loops and consume processing capacity.

Classify failures:

- Transient: retry with bounded backoff.
- Permanent: send to a DLQ or quarantine.
- Dependency outage: use controlled retry and circuit-breaking behavior.
- Invalid payload: reject and investigate.
- Unknown failure: log diagnostic context and apply a bounded retry policy.

Do not catch every exception and silently delete the message.

### Trap: SQS is a replacement for a database

SQS is a message transport and buffering service, not a queryable business data store.

It does not provide general-purpose querying, relational transactions, joins, or durable business-state management.

Persist business state in an appropriate database and use SQS to distribute asynchronous work.

## Practical Interview Scenarios

### Scenario: Consumer crashes after database commit

**Question:** A consumer updates PostgreSQL successfully but crashes before deleting the SQS message. What happens?

**Answer:**

The message can become visible again after the visibility timeout expires. Another consumer may process it again.

Use an idempotency key and a database uniqueness constraint so the second attempt does not repeat the business operation.

### Scenario: Queue backlog keeps increasing

**Question:** The producer publishes messages faster than consumers process them. What would you investigate?

**Answer:**

Investigate:

- Producer publication rate.
- Consumer throughput.
- Average and percentile processing duration.
- Visible and in-flight messages.
- Consumer concurrency.
- Database and external API bottlenecks.
- Retry and DLQ rates.
- Age of oldest message.

Scale consumers only after confirming that downstream dependencies can support additional load.

### Scenario: FIFO queue has low throughput

**Question:** A FIFO queue is processing messages slowly despite having many consumers. Why?

**Answer:**

The workload may be concentrated in one or a small number of message groups. FIFO ordering prevents parallel processing of messages within the same group.

Review `MessageGroupId` distribution and increase independent groups where business ordering permits.

### Scenario: Messages disappear without business processing

**Question:** A message is received but never appears in the queue again. What could cause this?

**Answer:**

Possible causes include:

- The consumer deleted the message before processing completed.
- The application acknowledged the message incorrectly.
- A successful processing path deleted the message despite an incomplete business operation.
- The message expired due to retention settings.
- An operator purged the queue.

Check consumer logs, deletion operations, queue retention, and operational audit records.

### Scenario: Messages repeatedly enter the DLQ

**Question:** How would you investigate repeated DLQ movement?

**Answer:**

Inspect:

- Message body and schema version.
- Receive count.
- Consumer exceptions.
- Visibility timeout.
- Downstream dependency health.
- IAM and KMS permissions.
- Deployment changes.
- Redrive policy.

Correct the underlying issue before redriving messages.

### Scenario: Two consumers process the same Standard queue message

**Question:** Is this possible even with a visibility timeout?

**Answer:**

Yes. Standard queues provide at-least-once delivery, and duplicate delivery can occur. Visibility timeout reduces concurrent visibility but does not guarantee exactly-once processing.

Use idempotent processing and durable deduplication.

### Scenario: FIFO messages are processed out of business order

**Question:** The queue is FIFO, but downstream updates are out of order. Why?

**Answer:**

The consumer may be dispatching messages from the same message group to concurrent workers or asynchronous tasks. FIFO ordering does not automatically serialize every downstream operation.

Preserve sequential processing within each group and ensure the consumer does not acknowledge work before its required operation completes.

## Quick Reference: Incorrect Assumptions vs Correct Behavior

| Incorrect assumption | Correct behavior |
|---|---|
| SQS guarantees exactly-once business processing | Consumers must be idempotent |
| FIFO means global ordering | Ordering is scoped to message groups |
| Visibility timeout prevents all duplicates | It temporarily hides messages |
| Delete before processing is safer | It can cause message loss |
| Message ID can delete a message | Use the latest receipt handle |
| Successful send means processing completed | It only confirms message acceptance |
| Long polling eliminates empty responses | It reduces, but does not eliminate, them |
| ReceiveMessage always returns the requested batch size | It can return fewer messages |
| `maxReceiveCount` equals completed processing attempts | It counts receives for redrive behavior |
| DLQ redrive repairs messages | It only moves messages back for processing |
| More consumers always improve throughput | Downstream capacity can become the bottleneck |
| Queue metrics are exact | Several queue metrics are approximate |
| FIFO removes the need for idempotency | Application-level duplicates remain possible |
| SQS provides database transactions | Database and queue operations are separate |
| SQS validates message schemas | Consumers must validate payloads |
| Encryption replaces IAM | Encryption and authorization are separate controls |

## Senior-Level Interview Checklist

Before answering an SQS architecture question, evaluate these areas:

| Area | Questions to consider |
|---|---|
| Delivery semantics | Can duplicate delivery occur? What does the application guarantee? |
| Idempotency | What stable identifier prevents duplicate business operations? |
| Visibility timeout | Does it cover processing duration and recovery requirements? |
| Deletion | Is the message deleted only after durable processing? |
| Ordering | Is ordering required globally or per business entity? |
| FIFO groups | Can independent groups execute concurrently? |
| Retries | Which failures are transient and which are permanent? |
| DLQ | What is the recovery and redrive procedure? |
| Producer reliability | Can a database update and message publication become inconsistent? |
| Consumer scaling | Can downstream dependencies handle additional concurrency? |
| Security | Are IAM, queue policies, KMS, and network controls configured correctly? |
| Observability | Are backlog age, processing failures, and business completion monitored? |
| Cost | Are batching, long polling, retries, and payload sizes optimized? |

## Key Takeaways

- SQS provides message delivery guarantees, not exactly-once business execution; consumers must be idempotent.
- Visibility timeout controls temporary message availability, while message deletion acknowledges successful processing.
- FIFO ordering and deduplication are scoped to message groups and a finite deduplication interval.
- DLQs, retries, and redrive policies require explicit failure classification and recovery procedures.
- Production reliability depends on coordinating database transactions, message publication, consumer processing, security, and observability.