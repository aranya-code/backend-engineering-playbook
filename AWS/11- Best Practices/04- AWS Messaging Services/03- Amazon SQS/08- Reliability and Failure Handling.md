# 08- Reliability and Failure Handling

## Overview

Amazon Simple Queue Service (Amazon SQS) provides asynchronous message delivery between distributed applications. It allows producers and consumers to operate independently, but reliable message processing requires explicit handling of failures, retries, duplicate delivery, visibility timeouts, and message recovery.

SQS does not guarantee that application-level business operations execute exactly once. Standard queues provide at-least-once delivery, and messages can occasionally be delivered more than once. Even when a consumer successfully processes a message, it can fail before deleting that message.

A production-ready SQS architecture must account for failures across the complete message lifecycle:

- Producer-to-queue communication.
- Message persistence and retrieval.
- Consumer execution.
- Database transactions.
- External API calls.
- Message deletion.
- Retry and redrive operations.
- Dead-letter queue recovery.

The objective is not to eliminate every failure. It is to ensure failures are detected, isolated, recoverable, and do not cause duplicate business operations or permanent message loss.

## Understanding SQS Delivery Semantics

SQS delivery semantics determine how messages behave when producers, consumers, or network operations fail.

### Standard queue delivery

Standard queues provide at-least-once delivery.

This means a message is delivered one or more times. Duplicate delivery is possible, and message ordering is best-effort.

Consider the following scenario:

1. A consumer receives an order event.
2. The consumer successfully updates PostgreSQL.
3. The consumer crashes before calling `DeleteMessage`.
4. The visibility timeout expires.
5. Another consumer receives the same message.
6. The business operation may execute again unless idempotency is implemented.

```mermaid
sequenceDiagram
    participant Q as SQS Queue
    participant C1 as Consumer 1
    participant DB as PostgreSQL
    participant C2 as Consumer 2

    C1->>Q: ReceiveMessage
    Q-->>C1: Order event
    C1->>DB: Update order
    DB-->>C1: Commit successful
    Note over C1: Consumer crashes
    Note over Q: Visibility timeout expires
    C2->>Q: ReceiveMessage
    Q-->>C2: Same order event
    C2->>DB: Process duplicate event
```

The queue cannot determine whether the business operation completed successfully before the consumer failed.

The application must implement duplicate-safe processing.

### FIFO queue delivery

FIFO queues preserve message ordering within message groups and provide deduplication capabilities.

However, FIFO deduplication does not guarantee exactly-once execution of arbitrary business operations.

A consumer can still:

- Complete a database transaction.
- Fail before deleting the message.
- Receive the message again.
- Attempt the business operation again.

Use application-level idempotency even when processing FIFO messages.

### Delivery guarantees

| Property | Standard Queue | FIFO Queue |
|---|---|---|
| Delivery model | At least once | FIFO delivery with deduplication capabilities |
| Ordering | Best effort | Within message groups |
| Duplicate delivery | Possible | Still possible at the application processing boundary |
| Application idempotency | Required | Required |
| Exactly-once business execution | Not guaranteed | Not guaranteed |

## Understanding the SQS Message Lifecycle

A message passes through several states during processing.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> Available: Consumer failure
    Available --> DLQ: Redrive policy threshold reached
    InFlight --> Available: Message not deleted
    Deleted --> [*]
```

### Available

The message is stored in the queue and can be received by a consumer.

### In flight

After `ReceiveMessage`, SQS temporarily hides the message from other consumers.

The message remains in the queue until it is deleted or becomes visible again.

### Deleted

After successful processing, the consumer calls `DeleteMessage` using the receipt handle associated with the receive operation.

### Visible again

If the consumer does not delete the message before the visibility timeout expires, the message becomes available for another receive attempt.

### Moved to a dead-letter queue

When a message exceeds the configured maximum receive count, SQS can move it to the configured dead-letter queue.

The receive count is not necessarily the number of business-processing attempts. A message can be received multiple times because of consumer crashes, visibility timeout expiration, or other delivery conditions.

## Visibility Timeout and Failure Recovery

Visibility timeout controls how long a received message remains invisible to other consumers.

It prevents multiple consumers from immediately receiving the same message during normal processing.

The default visibility timeout is 30 seconds. The configurable range is 0 seconds to 12 hours.

### How visibility timeout works

```mermaid
sequenceDiagram
    participant Q as SQS Queue
    participant C as Consumer

    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    Note over Q: Message becomes invisible
    C->>C: Process message

    alt Processing succeeds
        C->>Q: DeleteMessage
        Q-->>C: Message deleted
    else Processing exceeds visibility timeout
        Note over Q: Message becomes visible again
        Q-->>C: Message may be received again
    end
```

### Choosing an appropriate timeout

The timeout should account for:

- Average processing duration.
- Processing-time variability.
- Database transaction duration.
- External API latency.
- Network delays.
- Serialization and deserialization overhead.
- Time required to delete the message.

A timeout that is too short can cause concurrent duplicate processing.

A timeout that is excessively long delays recovery after a consumer crashes.

### Visibility timeout configuration

Using AWS CLI:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue \
  --attributes VisibilityTimeout=120
```

This configures a 120-second visibility timeout.

### Extending visibility timeout

For long-running processing, a consumer can extend the visibility timeout using `ChangeMessageVisibility`.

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

A long-running worker can periodically extend visibility while processing continues.

The maximum visibility period is 12 hours from the original receive operation. Repeated extensions do not reset this overall limit.

Visibility timeout is not a distributed lock. It does not guarantee that another consumer will never process the same business event.

### Heartbeat-based processing

For variable-duration tasks, use a heartbeat mechanism.

```mermaid
flowchart TD
    A[Receive Message] --> B[Start Processing]
    B --> C[Execute Business Operation]
    C --> D{Processing Complete?}
    D -->|No| E[Extend Visibility Timeout]
    E --> C
    D -->|Yes| F[Delete Message]
```

The heartbeat interval should be comfortably shorter than the current visibility timeout.

If a visibility extension fails, the worker should assume that another delivery may occur and rely on idempotency to protect the business operation.

## Retry Strategies

Retries allow temporary failures to recover without requiring manual intervention.

However, retries should distinguish between transient failures and permanent failures.

### Transient failures

Transient failures may succeed when retried.

Examples:

- Temporary database connectivity problems.
- Network interruptions.
- External API timeouts.
- Rate limiting.
- Temporary service unavailability.

### Permanent failures

Permanent failures are unlikely to succeed through repeated execution of the same message.

Examples:

- Invalid message schema.
- Missing required business identifiers.
- Unsupported event type.
- Invalid business state.
- Malformed payload.

### Failure classification

| Failure type | Example | Recommended action |
|---|---|---|
| Transient | Database unavailable | Retry with controlled backoff |
| Throttling | External API returns HTTP 429 | Retry according to provider guidance |
| Temporary network error | Connection timeout | Retry with bounded backoff |
| Invalid payload | Missing required field | Quarantine or move to DLQ |
| Unsupported schema | Unknown event version | Quarantine and investigate |
| Business validation failure | Invalid state transition | Apply business-specific handling |
| External outcome unknown | Provider timeout after request | Reconcile using idempotency keys |

Do not retry every failure indefinitely.

Permanent failures should be isolated for investigation rather than repeatedly consuming worker capacity.

## Exponential Backoff and Jitter

Exponential backoff increases the delay between repeated attempts.

A common strategy is:

\[
delay = \min(max\_delay,\ base\_delay \times 2^{attempt})
\]

Jitter introduces randomness into retry delays to avoid synchronized retry bursts.

A full-jitter strategy is:

\[
delay = random(0,\ min(max\_delay,\ base\_delay \times 2^{attempt}))
\]

Example:

```python
import random


def calculate_retry_delay(
    attempt: int,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
) -> float:
    exponential_delay = min(
        max_delay,
        base_delay * (2 ** attempt),
    )

    return random.uniform(0, exponential_delay)
```

This is an application-level retry calculation. SQS does not automatically apply this exponential backoff to ordinary message redelivery.

The visibility timeout and redrive policy control queue-level redelivery behavior. If delayed retry scheduling is required, use an explicit retry architecture.

### Retry design recommendations

- Set a maximum retry budget.
- Use exponential backoff with jitter for application-level retries.
- Avoid sleeping for long periods while holding worker capacity.
- Respect external API rate-limit instructions.
- Classify permanent and transient failures.
- Record retry attempts.
- Make every retry safe through idempotency.
- Use DLQs for exhausted or permanently failed messages.

## Retry Queues and Delayed Processing

Sometimes a failed message should be retried after a specific delay.

One option is to use separate retry queues with different delay stages.

```mermaid
flowchart TD
    A[Main Queue] --> B[Consumer]
    B --> C{Processing Result}

    C -->|Success| D[Delete Message]
    C -->|Temporary Failure| E[Retry Queue]
    C -->|Permanent Failure| F[Dead Letter Queue]

    E --> G[Delayed Redelivery]
    G --> A
```

For example:

| Retry stage | Delay |
|---|---:|
| Retry 1 | 30 seconds |
| Retry 2 | 2 minutes |
| Retry 3 | 10 minutes |
| Retry 4 | 30 minutes |

These values are application design choices, not SQS defaults.

SQS supports queue-level delivery delays and per-message timers for Standard queues, with a maximum delay of 15 minutes. FIFO queues do not support per-message timers.

For longer scheduling requirements, use an appropriate scheduling service or an application-managed retry mechanism.

Avoid moving messages between queues without preserving their original event ID, retry history, and business context.

## Dead-Letter Queues

A dead-letter queue (DLQ) isolates messages that cannot be processed successfully after repeated delivery attempts.

It prevents poison messages from continuously consuming consumer capacity.

```mermaid
flowchart TD
    A[Source Queue] --> B[Consumer]
    B --> C{Processing Result}

    C -->|Success| D[Delete Message]
    C -->|Failure| E[Receive Count Increases]

    E --> F{Max Receive Count Reached?}
    F -->|No| A
    F -->|Yes| G[Dead Letter Queue]
    G --> H[Investigation and Recovery]
```

### Configuring a redrive policy

A redrive policy defines:

- The dead-letter queue ARN.
- The maximum receive count.

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:order-dlq",
  "maxReceiveCount": 5
}
```

Example AWS CLI configuration:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:order-dlq\",\"maxReceiveCount\":\"5\"}"
  }'
```

Choose `maxReceiveCount` based on the expected transient failure behavior and processing characteristics.

A very low threshold can move temporarily failing messages to the DLQ too quickly. An excessively high threshold can waste resources repeatedly processing messages that cannot succeed.

### DLQ retention

The maximum SQS message retention period is 14 days.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. The message's expiration is still based on that original timestamp.

For FIFO queues, the enqueue timestamp resets when a message moves to the DLQ.

The DLQ retention period should be longer than the source queue's retention period where appropriate, but it cannot exceed the SQS maximum.

### DLQ operational practices

- Monitor DLQ message count and oldest-message age.
- Preserve failed messages for investigation.
- Identify the root cause before replay.
- Fix the consumer or event contract before redriving.
- Verify referenced S3 objects still exist.
- Replay messages gradually.
- Preserve application event IDs.
- Ensure consumer idempotency.
- Audit manual redrive activity.

A DLQ is a failure isolation mechanism, not an automatic recovery mechanism.

## Understanding Receipt Handles

When a consumer receives a message, SQS returns a receipt handle.

The receipt handle identifies a particular receive operation and is required for deleting the message or changing its visibility.

It is not the same as the message ID.

| Identifier | Purpose |
|---|---|
| Message ID | Identifies the SQS message |
| Receipt handle | Identifies a particular receive operation |
| Application event ID | Identifies the business event |

A new receipt handle is returned when a message is received again.

Use the latest receipt handle when deleting or changing visibility.

A stale receipt handle may not delete the message as expected.

Never use an SQS receipt handle as an application idempotency key. It changes across receive attempts.

## Idempotent Consumer Design

Idempotency ensures that processing the same business event multiple times does not produce repeated business effects.

It is essential because SQS can deliver duplicate messages and consumers can fail after committing business changes.

### Database-backed idempotency

A common approach is to maintain a table of processed event identifiers.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer inserts the event ID and performs the business operation in the same database transaction.

```python
from django.db import transaction


def process_order_event(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        _, created = ProcessedEvent.objects.get_or_create(
            event_id=event_id,
        )

        if not created:
            return

        order = Order.objects.select_for_update().get(
            id=event["data"]["order_id"]
        )

        order.status = "PROCESSING"
        order.save(update_fields=["status"])
```

A unique database constraint must enforce event uniqueness.

The idempotency record and business update must commit atomically. If the transaction fails, both changes should roll back.

For PostgreSQL, an explicit `INSERT ... ON CONFLICT DO NOTHING` can also be used.

### External side effects

Database transactions cannot atomically include external API operations.

Consider payment processing:

1. The consumer sends a payment request.
2. The payment provider processes the payment.
3. The network connection times out before the consumer receives the response.
4. The consumer cannot determine whether the payment succeeded.
5. Retrying without protection may charge the customer twice.

Use provider-supported idempotency keys and reconciliation.

```python
payment_provider.create_payment(
    amount=1499,
    currency="INR",
    idempotency_key=event["event_id"],
)
```

The exact parameter depends on the provider's API.

Do not assume a timeout means the external operation failed.

### Redis-based idempotency

Redis can provide fast coordination through commands such as `SET NX`.

However, a simple Redis claim is not sufficient as the only durable idempotency mechanism for critical business operations.

If a worker records an event as processed before completing the business transaction and then crashes, the event may be incorrectly treated as completed.

For critical workflows, use a durable database uniqueness constraint or a carefully designed inbox pattern.

## Handling Poison Messages

A poison message is a message that repeatedly fails because its content or required business conditions prevent successful processing.

Examples include:

- Invalid JSON.
- Unsupported event schema.
- Missing identifiers.
- Incorrect object references.
- Unrecoverable business validation failures.
- Payloads that consistently trigger application exceptions.

Repeatedly retrying a poison message wastes processing capacity.

### Poison-message handling strategy

1. Validate the message before business processing.
2. Classify the failure.
3. Retry only failures that may recover.
4. Allow the redrive policy to isolate repeatedly failing messages.
5. Capture diagnostic metadata.
6. Correct the underlying issue.
7. Replay through a controlled recovery process.

Do not log sensitive message contents while investigating malformed events.

## Python Consumer with Failure Classification

The following example demonstrates a basic consumer that distinguishes permanent validation failures from retryable failures.

```python
import json
import logging
import os

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs")

QUEUE_URL = os.environ["ORDER_QUEUE_URL"]


class PermanentMessageError(Exception):
    pass


class TransientProcessingError(Exception):
    pass


def process_event(event: dict) -> None:
    if not isinstance(event, dict):
        raise PermanentMessageError("Event must be a JSON object")

    if event.get("event_type") != "order.created":
        raise PermanentMessageError("Unsupported event type")

    if not event.get("event_id"):
        raise PermanentMessageError("Missing event ID")

    try:
        order_id = event["data"]["order_id"]
    except (KeyError, TypeError):
        raise PermanentMessageError("Invalid order payload")

    # Execute an idempotent business operation.
    logger.info(
        "Processing order event",
        extra={
            "event_id": event["event_id"],
            "order_id": order_id,
        },
    )


def run_worker() -> None:
    while True:
        response = sqs.receive_message(
            QueueUrl=QUEUE_URL,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20,
            VisibilityTimeout=60,
        )

        for message in response.get("Messages", []):
            receipt_handle = message["ReceiptHandle"]

            try:
                event = json.loads(message["Body"])
                process_event(event)

            except (json.JSONDecodeError, PermanentMessageError):
                logger.exception(
                    "Permanent message failure",
                    extra={"message_id": message["MessageId"]},
                )
                # Leave the message undeleted.
                # The configured redrive policy handles isolation.

            except TransientProcessingError:
                logger.exception(
                    "Transient processing failure",
                    extra={"message_id": message["MessageId"]},
                )
                # Leave the message undeleted for retry.

            except Exception:
                logger.exception(
                    "Unexpected processing failure",
                    extra={"message_id": message["MessageId"]},
                )

            else:
                sqs.delete_message(
                    QueueUrl=QUEUE_URL,
                    ReceiptHandle=receipt_handle,
                )
```

This example relies on the queue's redrive policy to move repeatedly received failures to a DLQ.

A production implementation should additionally include:

- Database-backed idempotency.
- Structured error classification.
- Controlled concurrency.
- Visibility-timeout extension for long-running work.
- Graceful shutdown.
- Retry and DLQ metrics.
- Bounded polling and recovery procedures.

For messages that fail permanently, leaving them undeleted allows the configured redrive policy to isolate them. If immediate quarantine is required, implement an explicit quarantine workflow that durably records the message and its diagnostic context before deleting the original.

## Partial Batch Failure Handling

Consumers often retrieve multiple messages in one `ReceiveMessage` request.

A batch can contain both successful and failed messages.

Do not treat the batch as one atomic unit.

For example:

| Message | Processing result | Action |
|---|---|---|
| Message A | Successful | Delete |
| Message B | Temporary failure | Do not delete |
| Message C | Successful | Delete |
| Message D | Invalid payload | Allow redrive or quarantine |

When processing messages individually, delete only successfully completed messages.

### Lambda SQS event source mappings

When AWS Lambda consumes SQS batches, configure partial batch response handling where appropriate.

Enable:

```text
ReportBatchItemFailures
```

The Lambda function then returns the identifiers of failed messages rather than forcing the entire batch to be retried.

Example:

```python
def lambda_handler(event, context):
    batch_item_failures = []

    for record in event["Records"]:
        try:
            process_event(record)
        except Exception:
            batch_item_failures.append({
                "itemIdentifier": record["messageId"]
            })

    return {
        "batchItemFailures": batch_item_failures
    }
```

The event source mapping must have `ReportBatchItemFailures` enabled for this response format to be honored.

Partial batch failure handling reduces unnecessary reprocessing of messages that have already succeeded.

## Producer Reliability and Message Loss Prevention

Consumer reliability is only one part of the architecture.

Producers must also handle uncertain publication outcomes.

Consider a database-backed application:

1. An order is committed to PostgreSQL.
2. The application sends an SQS message.
3. The network connection times out.
4. The producer does not know whether SQS accepted the message.

Blindly retrying can produce duplicate messages. Not retrying can lose the event if the original request was never accepted.

### Transactional outbox pattern

The transactional outbox pattern stores the event in the same database transaction as the business update.

A separate publisher reads unpublished outbox records and sends them to SQS.

```mermaid
flowchart TD
    A[Order API] --> B[Database Transaction]
    B --> C[Orders Table]
    B --> D[Outbox Table]
    D --> E[Outbox Publisher]
    E --> F[SQS Queue]
    F --> G[Consumer]
    G --> H[Business Processing]
```

The outbox prevents the application from committing business state without also recording the intent to publish the corresponding event.

It does not provide exactly-once delivery. The publisher may send a message successfully and crash before marking the outbox record as published.

Use a stable event ID and idempotent consumers.

### Producer reliability practices

- Use stable application event IDs.
- Configure SDK timeouts and retries.
- Persist publication intent for critical workflows.
- Retry only when appropriate.
- Handle uncertain API outcomes.
- Monitor unpublished outbox records.
- Preserve event ordering requirements where necessary.
- Avoid generating a new event ID for every retry of the same logical event.

## Monitoring Reliability and Failure Behavior

SQS reliability requires monitoring queue-level and application-level signals.

### Important CloudWatch metrics

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Detect available backlog |
| `ApproximateNumberOfMessagesNotVisible` | Monitor in-flight messages |
| `ApproximateAgeOfOldestMessage` | Detect processing delays |
| `NumberOfMessagesSent` | Monitor producer activity |
| `NumberOfMessagesReceived` | Monitor consumer retrieval |
| `NumberOfMessagesDeleted` | Monitor message completion activity |
| `NumberOfEmptyReceives` | Identify inefficient polling |
| DLQ visible-message count | Detect repeated processing failures |

SQS metrics are approximate. They should be combined with application-level instrumentation.

### Application metrics

Track:

- Successful processing count.
- Failed processing count.
- Duplicate event count.
- Processing duration.
- Retry attempts.
- Permanent validation failures.
- External API timeouts.
- Database transaction failures.
- Visibility timeout extensions.
- DLQ message count.
- Replay success and failure rates.

### Operational alarms

Create alarms for:

- DLQ message count greater than zero.
- Sustained growth in visible messages.
- Increasing oldest-message age.
- Unexpected in-flight message growth.
- Consumer processing error spikes.
- Unusually high receive-to-delete ratios.
- Unpublished outbox backlog growth.

Do not rely exclusively on queue depth. A small queue can still contain messages that have been waiting too long.

## Recovery and Message Replay

Recovery is the process of correcting the failure and safely reprocessing messages.

A DLQ should have a documented recovery workflow.

### Recommended recovery sequence

```mermaid
flowchart TD
    A[Message Enters DLQ] --> B[Inspect Failure Metadata]
    B --> C[Identify Root Cause]
    C --> D[Fix Consumer or Infrastructure]
    D --> E[Validate with Controlled Test]
    E --> F[Start Redrive]
    F --> G[Monitor Source Queue]
    G --> H[Verify Business Completion]
```

Before redriving:

- Confirm the underlying failure has been fixed.
- Verify the event schema is supported.
- Confirm referenced S3 objects still exist.
- Check whether the business operation already completed.
- Verify idempotency.
- Determine whether ordering matters.
- Set an appropriate redrive rate.

### Managed DLQ redrive

SQS supports managed dead-letter queue redrive operations.

Example:

```bash
aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:order-dlq \
  --destination-arn arn:aws:sqs:ap-south-1:123456789012:order-queue
```

The operation is asynchronous.

Use `ListMessageMoveTasks` to inspect task status.

Example:

```bash
aws sqs list-message-move-tasks \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:order-dlq
```

Managed redrive supports controlled movement of messages from a DLQ to a destination queue.

For application-specific transformations, selective recovery, or schema migration, use a dedicated replay process instead.

### Replay safety

A replay can execute business logic again.

Therefore:

- Preserve original event IDs.
- Keep idempotency records for the replay horizon.
- Record replay activity.
- Avoid uncontrolled replay volume.
- Validate external side effects.
- Verify business state after replay.

For FIFO workloads, a DLQ can break the original sequence of business operations. Use application-level sequence validation and recovery rules where strict business ordering matters.

## High Availability and Disaster Recovery

SQS is a managed regional service, but application-level disaster recovery still requires explicit design.

Consider:

- Queue configuration reproducibility through IaC.
- Regional recovery requirements.
- Retention periods.
- Outbox durability.
- DLQ retention and accessibility.
- Cross-Region message recovery.
- Consumer deployment availability.
- External dependency availability.
- Replay and reconciliation procedures.

Do not assume queue messages are automatically replicated across Regions for application disaster recovery.

For critical workflows, define:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Queue reconstruction procedures.
- Event archival strategy.
- Cross-Region publishing and consumption strategy.
- Business-state reconciliation.
- Controlled replay procedures.

S3 archival or another durable event store may be required when historical recovery must extend beyond SQS retention.

## Common Reliability Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Assuming SQS provides exactly-once business execution | Duplicate business operations | Implement durable idempotency |
| Deleting messages before committing business changes | Permanent work loss | Commit before deleting |
| Setting visibility timeout too low | Concurrent duplicate processing | Tune using actual processing duration |
| Setting visibility timeout excessively high | Slow failure recovery | Use appropriate timeout and heartbeat extension |
| Retrying permanent errors indefinitely | Wasted resources and growing backlog | Classify failures and use DLQs |
| Ignoring DLQ messages | Unresolved business failures | Monitor, investigate, and recover |
| Using receipt handles as event identifiers | Incorrect idempotency behavior | Use stable application event IDs |
| Retrying external payment operations without idempotency | Duplicate charges | Use provider idempotency and reconciliation |
| Retrying an entire batch after partial failure | Reprocessing successful messages | Delete or acknowledge only successful items |
| Replaying without fixing the root cause | Repeated DLQ accumulation | Validate recovery before redrive |
| Ignoring producer publication failures | Missing events or duplicate publication | Use transactional outbox and stable IDs |
| Assuming FIFO eliminates consumer duplicates | Repeated business effects | Keep application-level idempotency |

## Production Readiness Checklist

### Producer reliability

- [ ] Producer uses bounded SDK retries and network timeouts.
- [ ] Application event IDs remain stable across retries.
- [ ] Critical database-to-queue workflows use a transactional outbox.
- [ ] Publication failures are logged and monitored.
- [ ] Unpublished outbox records have a recovery process.

### Consumer reliability

- [ ] Consumers implement durable idempotency.
- [ ] Business operations commit before message deletion.
- [ ] Visibility timeout matches processing requirements.
- [ ] Long-running tasks extend visibility where appropriate.
- [ ] Transient and permanent failures are classified.
- [ ] Batch processing handles partial failures.
- [ ] Graceful shutdown does not delete unfinished work.

### Retry and recovery

- [ ] Retry policies have bounded attempts and delays.
- [ ] Exponential backoff and jitter are used where appropriate.
- [ ] DLQs are configured with suitable receive-count thresholds.
- [ ] DLQ retention meets recovery requirements.
- [ ] DLQ growth is monitored.
- [ ] Redrive procedures are documented.
- [ ] Replay preserves event identifiers and business context.
- [ ] External side effects support idempotency or reconciliation.

### Monitoring and operations

- [ ] Queue depth and oldest-message age are monitored.
- [ ] Consumer processing latency and failure rates are tracked.
- [ ] Duplicate processing is measurable.
- [ ] Visibility timeout extensions are observable.
- [ ] Outbox backlog is monitored.
- [ ] Recovery operations are audited.
- [ ] RTO and RPO requirements are defined.
- [ ] Failure scenarios are tested before production deployment.

## Key Takeaways

- SQS provides at-least-once delivery for Standard queues; duplicate-safe business processing must be implemented by consumers.
- Visibility timeout controls message redelivery behavior, but it is not a distributed lock or an exactly-once processing guarantee.
- Use bounded retries, exponential backoff with jitter, failure classification, and DLQs to isolate transient and permanent failures.
- Commit business operations before deleting messages, and use durable idempotency for database updates and external side effects.
- Reliable SQS systems require producer-side outbox handling, consumer monitoring, controlled DLQ replay, and tested disaster recovery procedures.