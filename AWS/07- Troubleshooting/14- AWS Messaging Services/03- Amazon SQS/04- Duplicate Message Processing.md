# 04- Duplicate Message Processing

## Overview

Duplicate message processing occurs when an SQS message is delivered to a consumer more than once or when the same business operation is executed multiple times for what should logically be a single event.

Amazon SQS is designed for reliable message delivery, not exactly-once business execution. Standard queues provide **at-least-once delivery**, which means a message can be delivered again even after a consumer has received and processed it.

FIFO queues provide deduplication features that reduce duplicate message delivery under specific conditions, but they do not guarantee exactly-once execution across an entire distributed application.

Duplicate processing is particularly important in backend systems where consumers perform operations such as:

- Charging a customer's payment method.
- Creating orders or invoices.
- Updating account balances.
- Sending notifications.
- Provisioning infrastructure.
- Updating database records.
- Triggering downstream API calls.

The primary production solution is **idempotent message processing**. Consumers must safely handle repeated deliveries without repeating the underlying business operation.

This document covers how duplicate processing occurs, how to identify its causes, and how to implement reliable deduplication in Python-based backend services.

## Understanding SQS Message Delivery

### At-least-once delivery

Amazon SQS Standard queues store messages redundantly across multiple availability zones. Its distributed architecture prioritizes message durability and availability.

A message can occasionally be delivered more than once because:

- A message copy remains available on another server after a receive operation.
- A consumer receives a message but fails before deleting it.
- The consumer completes processing but its delete request fails.
- A visibility timeout expires while processing is still running.
- Network failures prevent the consumer from receiving confirmation of a successful operation.

A successful `ReceiveMessage` call does not permanently remove a message from the queue.

The message becomes temporarily invisible. It must be explicitly deleted using the receipt handle returned by that receive operation.

```mermaid
sequenceDiagram
    participant SQS as SQS Queue
    participant C1 as Consumer
    participant DB as Database

    C1->>SQS: ReceiveMessage
    SQS-->>C1: Message + ReceiptHandle
    C1->>DB: Execute business operation
    DB-->>C1: Commit successful
    C1->>SQS: DeleteMessage
    SQS--xC1: Network failure
    Note over SQS: Message remains or becomes visible again
    C1->>SQS: ReceiveMessage
    SQS-->>C1: Same logical message delivered again
    C1->>DB: Execute business operation again
```

The database operation may already have succeeded even though SQS still considers the message available for future delivery.

Without idempotency, the second delivery can repeat the business operation.

### Delivery guarantees by queue type

| Queue type | Delivery behavior | Duplicate protection |
|---|---|---|
| Standard | At-least-once delivery | No built-in exactly-once processing |
| FIFO | Ordered processing within message groups | Deduplication within a five-minute interval |

FIFO deduplication reduces duplicate message acceptance and delivery under its supported conditions. It does not replace application-level idempotency.

For example, a FIFO consumer can successfully process a payment and crash before deleting the message. The message can become visible again and cause the payment operation to execute again.

## Common Causes of Duplicate Processing

### Consumer crashes after successful processing

This is one of the most common causes.

Consider the following sequence:

1. Consumer receives a message.
2. Consumer processes the order.
3. Database transaction commits.
4. Consumer crashes before calling `DeleteMessage`.
5. Visibility timeout expires.
6. Another consumer receives the message.
7. The order operation executes again.

The queue cannot determine whether the original business operation committed successfully.

**Resolution:** Persist an idempotency record as part of the same database transaction as the business operation.

### DeleteMessage fails

A consumer can complete processing successfully but fail to delete the message.

Possible causes include:

- Network interruption.
- Request timeout.
- Temporary AWS service errors.
- Invalid or outdated receipt handle.
- Insufficient IAM permissions.
- Application shutdown during deletion.

A successful business operation followed by a failed deletion creates a possible duplicate delivery.

Do not assume that a failed delete means the business operation failed.

### Visibility timeout expires during processing

When a consumer receives a message, SQS hides it for the configured visibility timeout.

If processing takes longer than that timeout, the message can become visible while the original consumer is still processing it.

Another consumer may receive the same message concurrently.

Example:

| Event | Time |
|---|---:|
| Consumer A receives message | 00:00 |
| Visibility timeout starts | 00:00 |
| Consumer A starts processing | 00:01 |
| Visibility timeout expires | 00:30 |
| Consumer B receives message | 00:31 |
| Consumer A finishes processing | 00:45 |
| Consumer B processes the same message | 00:50 |

This creates concurrent duplicate processing.

**Resolution:**

- Set an appropriate visibility timeout.
- Extend visibility during long-running processing.
- Use application-level idempotency.
- Avoid assuming that visibility timeout alone prevents duplicates.

### Producer retries after uncertain delivery

A producer may successfully send a message to SQS but fail to receive the response because of a network interruption.

The producer cannot determine whether SQS accepted the original request.

If it retries without a stable business event identifier, it may create another message representing the same operation.

For Standard queues, use a producer-generated event ID and consumer-side idempotency.

For FIFO queues, use a stable `MessageDeduplicationId` or content-based deduplication where appropriate. FIFO producer deduplication has a five-minute deduplication interval.

### Multiple consumers process the same logical event

Duplicate processing can also originate outside SQS.

Examples:

- Two producers independently publish the same business event.
- An upstream service retries an API request and publishes another message.
- A database outbox publisher republishes an event after an uncertain send result.
- A workflow triggers the same operation through multiple paths.

SQS message IDs alone cannot identify all such duplicates because two separate SQS messages can represent the same business event.

**Resolution:** Use a stable business event identifier that survives producer retries and downstream message republishing.

## Diagnostic Workflow

Use a structured investigation instead of immediately increasing the visibility timeout or purging the queue.

```mermaid
flowchart TD
    A["Duplicate business operation detected"] --> B["Identify the logical event ID"]
    B --> C["Inspect SQS receive count"]
    C --> D["Check consumer processing logs"]
    D --> E["Check database transaction state"]
    E --> F{"Did the operation commit?"}
    F -->|Yes| G["Inspect DeleteMessage outcome"]
    F -->|No| H["Inspect consumer exceptions and retries"]
    G --> I["Check visibility timeout and network errors"]
    H --> J["Inspect retry and DLQ behavior"]
    I --> K["Implement or verify idempotency"]
    J --> K
    K --> L["Test repeated and concurrent delivery"]
```

### Identify the duplicate event

Start by identifying the logical business operation.

Useful identifiers include:

- Business event ID.
- Order ID.
- Payment request ID.
- Transaction ID.
- Idempotency key.
- SQS message ID.
- SQS `ApproximateReceiveCount`.

Distinguish between an SQS message and the business event represented by that message.

| Identifier | Purpose |
|---|---|
| SQS MessageId | Identifies an SQS message |
| ReceiptHandle | Identifies a particular receive operation |
| ApproximateReceiveCount | Indicates approximate receive attempts |
| Business event ID | Identifies the logical event |
| Idempotency key | Prevents repeated execution of an operation |

The receipt handle changes across receive operations. Never use it as a stable deduplication key.

### Inspect message receive count

Use `ApproximateReceiveCount` to investigate repeated delivery.

```python
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

response = sqs.receive_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders",
    MaxNumberOfMessages=10,
    WaitTimeSeconds=10,
    MessageSystemAttributeNames=["ApproximateReceiveCount"],
)

for message in response.get("Messages", []):
    system_attributes = message.get("Attributes", {})

    print({
        "message_id": message["MessageId"],
        "receive_count": system_attributes.get("ApproximateReceiveCount"),
    })
```

**Operational warning:** `ReceiveMessage` is not a read-only diagnostic operation. It changes message visibility and can interfere with active consumers. Use it carefully, preferably in a controlled environment or with an isolated test queue.

Do not repeatedly receive production messages just to inspect their attributes.

### Inspect queue metrics

Use CloudWatch to identify patterns associated with repeated processing.

| Metric | Diagnostic value |
|---|---|
| `NumberOfMessagesReceived` | Number of messages returned by receive operations |
| `NumberOfMessagesDeleted` | Number of messages successfully deleted |
| `ApproximateNumberOfMessagesVisible` | Approximate available messages |
| `ApproximateNumberOfMessagesNotVisible` | Approximate in-flight messages |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message |
| `NumberOfEmptyReceives` | Empty receive operations |

A high receive count combined with low deletion activity can indicate processing failures, visibility timeout problems, or deletion failures.

CloudWatch SQS metrics are approximate and should not be treated as an exact per-message audit trail.

### Inspect application logs

Correlate logs across:

- Producer service.
- SQS consumer.
- Database transaction.
- Downstream services.
- Message deletion request.

A useful structured log entry includes:

```json
{
  "event": "order.created",
  "event_id": "evt-9f8c2a",
  "order_id": "ord-10452",
  "sqs_message_id": "example-message-id",
  "receive_count": 3,
  "consumer": "order-worker",
  "operation": "process_order",
  "status": "duplicate_detected"
}
```

Avoid logging credentials, access tokens, payment information, or sensitive message payloads.

## Implementing Idempotent Consumers

### What is idempotency?

An operation is idempotent when executing it multiple times with the same logical input produces the same intended business result as executing it once.

For example, setting an order status to `PAID` is naturally idempotent when implemented as a conditional state transition.

Incrementing an account balance is not naturally idempotent because executing the same operation twice increments the balance twice.

| Operation | Naturally idempotent? | Recommended approach |
|---|---|---|
| Set order status to `PAID` | Often | Conditional update |
| Insert payment transaction | No | Unique idempotency key |
| Increment account balance | No | Transaction and deduplication |
| Send email | No | Notification idempotency record |
| Update user profile field | Often | Deterministic update |
| Create invoice | No | Unique business identifier |

Idempotency must be designed around business semantics, not just message delivery.

### Database-backed idempotency

A common production approach is to maintain a dedicated table that records successfully processed events.

Example PostgreSQL schema:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The primary key prevents the same logical event from being recorded successfully more than once.

The idempotency record and business operation must execute inside the same database transaction.

Otherwise, a crash between the two operations can leave the system in an inconsistent state.

### Python implementation with PostgreSQL

The following example uses `psycopg` 3 and performs the idempotency check and business operation in one transaction.

```python
import json
import logging
import os

import boto3
import psycopg
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

DATABASE_URL = os.environ["DATABASE_URL"]
QUEUE_URL = os.environ["SQS_QUEUE_URL"]

sqs = boto3.client("sqs")


def process_order_event(conn, event: dict) -> bool:
    """
    Process an order event exactly once at the database
    transaction boundary.

    Returns:
        True: Event processed.
        False: Event already processed.
    """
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

            inserted = cursor.fetchone()

            if inserted is None:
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
                    f"Order {order_id} does not exist or "
                    "is not in the expected state"
                )

    return True


def handle_message(message: dict) -> None:
    receipt_handle = message["ReceiptHandle"]

    try:
        event = json.loads(message["Body"])

        with psycopg.connect(DATABASE_URL) as conn:
            processed = process_order_event(conn, event)

        if processed:
            logger.info(
                "Event processed successfully",
                extra={"event_id": event["event_id"]},
            )
        else:
            logger.info(
                "Duplicate event detected",
                extra={"event_id": event["event_id"]},
            )

        # Delete only after the database transaction commits.
        sqs.delete_message(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=receipt_handle,
        )

    except (json.JSONDecodeError, KeyError, ValueError):
        logger.exception("Invalid or unprocessable message")
        raise

    except (ClientError, BotoCoreError):
        logger.exception("AWS operation failed")
        raise

    except Exception:
        logger.exception("Unexpected message processing failure")
        raise
```

Important implementation details:

- `ON CONFLICT DO NOTHING` makes concurrent attempts to insert the same event ID safe.
- The unique constraint is the final protection against concurrent duplicate execution.
- The business operation and idempotency record commit together.
- A duplicate event is treated as successfully handled and can be deleted.
- The message is deleted only after the database transaction commits.
- Failed processing leaves the message available for retry after visibility expires.

The example assumes the `orders` table and its state-transition rules already exist. Adapt the update condition to the application's business workflow.

**Important:** Do not catch an exception and acknowledge the message merely because processing failed. That can permanently lose work.

### Handling concurrent duplicate messages

Two consumers can receive the same logical event concurrently.

A simple application-level check such as:

```python
if not event_already_processed(event_id):
    process_event(event)
```

is unsafe.

Both consumers can check before either has inserted the idempotency record. Both may then execute the business operation.

Use a database uniqueness constraint or another atomic coordination mechanism.

```mermaid
sequenceDiagram
    participant C1 as Consumer A
    participant C2 as Consumer B
    participant DB as PostgreSQL

    C1->>DB: INSERT event_id
    C2->>DB: INSERT same event_id
    DB-->>C1: Insert successful
    Note over DB: Unique constraint serializes conflicting inserts
    C1->>DB: Execute business operation
    DB-->>C1: Commit
    DB-->>C2: Conflict, no row inserted
    C2->>C2: Skip duplicate operation
```

The database unique constraint provides the concurrency guarantee. An in-memory Python set, Redis check followed by a separate database write, or a non-atomic read-before-write is insufficient.

## Using Redis for Idempotency

Redis can be used for fast duplicate detection when its consistency and durability characteristics are appropriate for the application.

A basic atomic operation is:

```python
import redis

redis_client = redis.Redis(
    host="redis",
    port=6379,
    decode_responses=True,
)


def claim_event(event_id: str) -> bool:
    key = f"processed-event:{event_id}"

    result = redis_client.set(
        key,
        "1",
        nx=True,
        ex=86400,
    )

    return result is not None
```

`SET NX` atomically creates the key only when it does not already exist.

However, this simple implementation has an important limitation: it records the event as processed before the business operation completes.

If the consumer crashes after creating the key but before committing the business operation, a retry may be incorrectly rejected.

A production implementation needs a more complete state model.

### Processing state and leases

A stronger design tracks processing state:

| State | Meaning |
|---|---|
| `PROCESSING` | A consumer currently owns the event |
| `COMPLETED` | Business operation completed successfully |
| `FAILED` | Processing failed and may be retried |
| `EXPIRED` | Processing lease expired and requires recovery |

A Redis-based implementation may use atomic Lua scripts, ownership tokens, and leases to coordinate workers.

However, Redis should not automatically replace a durable database idempotency record.

For critical financial or transactional operations, the durable record should generally be stored in the same transactional database as the business operation.

### When Redis is appropriate

Use Redis when:

- Fast duplicate checks are important.
- Duplicate suppression is temporary.
- The business operation has an independent durable transaction.
- Cache eviction and expiration are acceptable.
- Recovery behavior is explicitly designed.

Avoid relying exclusively on Redis when losing an idempotency key could cause a duplicate financial or irreversible operation.

## Handling External API Side Effects

Database transactions cannot atomically commit changes across an unrelated external API.

Consider a payment-processing consumer:

1. Consumer receives a payment event.
2. Consumer calls a payment provider.
3. Provider successfully charges the customer.
4. Consumer crashes before recording the result.
5. SQS redelivers the message.
6. Consumer calls the payment provider again.

A database idempotency table alone cannot prevent the second external charge if the first charge succeeded but its outcome was not persisted.

### Use downstream idempotency keys

Pass a stable idempotency key to the external provider when supported.

```python
import requests


def charge_payment(
    payment_id: str,
    amount: int,
    provider_url: str,
    api_token: str,
) -> dict:
    response = requests.post(
        f"{provider_url}/payments",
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

The provider must support and correctly implement the idempotency contract. A client-supplied header does not provide protection unless the server honors it.

### Recommended payment processing flow

```mermaid
flowchart TD
    A["Receive payment event"] --> B["Check durable processing record"]
    B --> C{"Already completed?"}
    C -->|Yes| D["Delete SQS message"]
    C -->|No| E["Claim payment operation"]
    E --> F["Call payment provider with stable idempotency key"]
    F --> G{"Provider result"}
    G -->|Success| H["Persist payment result"]
    G -->|Temporary or uncertain failure| I["Reconcile or retry safely"]
    G -->|Permanent failure| J["Record failure and apply business policy"]
    H --> K["Commit transaction"]
    K --> L["Delete SQS message"]
```

For uncertain outcomes, query the provider using the payment ID or idempotency key before attempting another charge.

Never assume that a client-side timeout means the provider did not execute the operation.

## FIFO Queues and Deduplication

FIFO queues provide producer-side deduplication and ordering within message groups.

They are useful when duplicate message acceptance and ordered processing are important.

### MessageDeduplicationId

A producer can supply a stable deduplication ID.

```python
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

response = sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders.fifo",
    MessageBody='{"event_id":"evt-9f8c2a","order_id":"ord-10452"}',
    MessageGroupId="customer-1001",
    MessageDeduplicationId="evt-9f8c2a",
)
```

SQS suppresses duplicate sends with the same deduplication ID within its five-minute deduplication interval.

### Content-based deduplication

A FIFO queue can enable content-based deduplication.

When enabled, SQS generates a deduplication ID using a hash of the message body.

This is useful when producers cannot supply an explicit deduplication ID.

However, it has limitations:

- Message attributes are not included in the content-based hash.
- Different message bodies representing the same business event are not deduplicated.
- Identical bodies representing distinct legitimate events may be treated as duplicates within the deduplication interval.
- It does not protect against duplicate business execution after a message has been received.

### FIFO deduplication versus application idempotency

| Capability | FIFO deduplication | Application idempotency |
|---|---|---|
| Prevents duplicate producer sends | Within supported deduplication interval | Yes, if the event identity is stable |
| Prevents duplicate database updates | No | Yes, when transactionally implemented |
| Prevents duplicate external API calls | No | Only with downstream idempotency or reconciliation |
| Survives consumer crashes | Does not guarantee business-level protection | Yes, with durable state |
| Works with Standard queues | No | Yes |
| Supports long-term deduplication | No | Yes, subject to retention policy |

Use FIFO deduplication as an additional protection layer, not as a substitute for consumer idempotency.

## Idempotency Key Design

The idempotency key must identify the logical operation, not merely the transport message.

Good candidates include:

- Immutable event UUID.
- Payment transaction ID.
- Order creation request ID.
- Invoice generation request ID.
- Business operation identifier.

Avoid using:

- SQS receipt handles.
- Receive timestamps.
- Random IDs generated separately on every retry.
- SQS message IDs when separate messages can represent the same business operation.

### Example event structure

```json
{
  "event_id": "evt-9f8c2a",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-25T10:30:00Z",
  "data": {
    "order_id": "ord-10452",
    "customer_id": "cust-1001",
    "total_amount": 2499
  }
}
```

The producer must preserve `event_id` across retries and republishing of the same logical event.

### Idempotency record retention

Idempotency records must remain available for at least the period during which the same logical operation could be retried or replayed.

Consider:

- Queue retention period.
- DLQ retention and redrive windows.
- Producer retry behavior.
- Manual replay procedures.
- Event archive retention.
- External provider idempotency windows.
- Business and regulatory requirements.

Deleting an idempotency record too early can make an old replay execute again.

For financial operations, retain durable transaction identifiers according to the applicable business and audit requirements rather than relying on a short-lived cache TTL.

## Visibility Timeout and Duplicate Prevention

Visibility timeout reduces concurrent processing but does not guarantee exactly-once execution.

### Configure an appropriate visibility timeout

The timeout should account for:

- Normal processing duration.
- High-percentile processing duration.
- Database latency.
- External API latency.
- Retry behavior inside the consumer.
- Shutdown and deployment behavior.

For example, if a consumer normally processes a message in 20 seconds but occasionally needs 90 seconds, a 30-second visibility timeout may cause duplicate concurrent execution.

Configure a timeout that provides sufficient headroom, then extend visibility when processing can run longer.

### Extend visibility during processing

Use `ChangeMessageVisibility` to extend the visibility period for long-running operations.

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

Important considerations:

- Use the receipt handle from the current receive operation.
- Extend visibility before the existing timeout expires.
- Handle failed visibility-change requests.
- Ensure the extension strategy does not exceed SQS limits.
- The maximum visibility period is 12 hours from the original `ReceiveMessage` request; repeated extensions do not reset that overall limit.

A visibility extension failure must not be treated as proof that the message remains hidden.

### Coordinate worker concurrency

For long-running tasks, consider:

- Limiting concurrent messages per worker.
- Avoiding excessive database connection contention.
- Separating slow workloads into dedicated queues.
- Using bounded thread or process pools.
- Monitoring processing duration and visibility extensions.

Visibility timeout is a coordination mechanism. Idempotency remains the correctness mechanism.

## Django and FastAPI Consumer Architecture

Django and FastAPI services commonly process SQS messages through background workers rather than inside HTTP request handlers.

A typical architecture is:

```mermaid
flowchart LR
    API["Django / FastAPI API"] --> DB["PostgreSQL"]
    DB --> OUTBOX["Transactional Outbox"]
    OUTBOX --> PUBLISHER["Outbox Publisher"]
    PUBLISHER --> SQS["Amazon SQS"]
    SQS --> WORKER["Python Consumer"]
    WORKER --> IDEMPOTENCY["Idempotency Table"]
    WORKER --> DB
    WORKER --> EXTERNAL["External Services"]
```

Recommended responsibilities:

| Component | Responsibility |
|---|---|
| API service | Validate requests and persist business data |
| Outbox table | Store events within the business transaction |
| Publisher | Publish pending events to SQS |
| SQS | Buffer and deliver messages |
| Consumer | Execute business operations |
| Idempotency table | Prevent repeated business execution |
| DLQ | Isolate messages that cannot be processed successfully |

### Transactional outbox and duplicate delivery

The transactional outbox solves the dual-write problem between a database transaction and message publication.

It does not eliminate duplicates.

An outbox publisher may successfully publish a message and crash before marking the outbox record as published. The publisher may send the same event again after recovery.

Therefore:

- Assign a stable event ID when creating the outbox record.
- Preserve that ID across every publish retry.
- Make consumers idempotent.
- Mark outbox records published only after successful publication confirmation.
- Reconcile uncertain publication outcomes.

The outbox and consumer idempotency patterns solve different problems and should be used together when appropriate.

## Dead-Letter Queues and Duplicate Processing

A dead-letter queue isolates messages that exceed the source queue's configured receive limit.

It helps prevent repeatedly failing messages from consuming normal processing capacity.

However, a DLQ does not automatically prevent duplicate business operations.

A message can be processed successfully at the business level but fail to be deleted. It may be delivered again before reaching the DLQ.

Configure a redrive policy with an appropriate `maxReceiveCount` and investigate repeated failures before redriving messages.

Example queue configuration:

```json
{
  "maxReceiveCount": 5,
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
}
```

Before redriving messages:

1. Identify the original business event IDs.
2. Verify whether the business operations already completed.
3. Confirm that the idempotency mechanism is active.
4. Fix the underlying processing issue.
5. Redrive in controlled batches.
6. Monitor duplicate detection and business outcomes.

Redriving without idempotency can repeat completed business operations.

## Monitoring and Observability

Duplicate processing should be observable at both the SQS and business-operation levels.

### Application metrics

Track metrics such as:

| Metric | Purpose |
|---|---|
| `messages_processed_total` | Successfully processed messages |
| `messages_duplicate_total` | Duplicate events skipped |
| `messages_failed_total` | Failed processing attempts |
| `message_processing_duration_seconds` | Processing latency |
| `message_visibility_extensions_total` | Visibility extension activity |
| `message_delete_failures_total` | Failed deletion requests |
| `idempotency_conflicts_total` | Duplicate idempotency-key conflicts |
| `external_api_retries_total` | Downstream retry activity |

Use labels with bounded cardinality, such as queue name, consumer name, and event type.

Do not use individual event IDs, customer IDs, or order IDs as Prometheus metric labels. Put those identifiers in structured logs and traces instead.

### Distributed tracing

Propagate a correlation ID and event ID across services.

A useful trace should connect:

1. API request.
2. Outbox record creation.
3. SQS publication.
4. SQS consumption.
5. Database transaction.
6. External API call.
7. Message deletion.

This makes it possible to distinguish transport retries from repeated business execution.

### CloudWatch alarms

Useful alarms include:

- High `ApproximateAgeOfOldestMessage`.
- Increasing visible message count.
- Increasing in-flight message count.
- DLQ message count greater than zero.
- Unusually high receive activity relative to deletion activity.

SQS metrics are approximate and do not directly identify duplicate business events. Combine them with application-level metrics.

## IAM and Security Considerations

Duplicate processing investigations often involve message inspection and deletion operations. Restrict access to the minimum permissions required.

A typical consumer policy may include:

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

Add `sqs:GetQueueUrl` only when the application needs to resolve the queue URL through that API.

For SSE-KMS encrypted queues, ensure the consumer has the required KMS permissions and that the key policy permits the operation.

Additional security practices:

- Use IAM roles instead of hardcoded credentials.
- Restrict consumer permissions to specific queues.
- Protect idempotency records against unauthorized modification.
- Encrypt sensitive event data.
- Avoid logging complete payment or personal-data payloads.
- Validate event schemas before processing.
- Use secure transport for downstream API calls.
- Audit manual DLQ redrive and replay operations.

## Testing Duplicate Processing

Idempotency must be tested explicitly. A test that only processes a message once does not prove that the consumer is safe.

### Test repeated delivery

Submit the same logical event multiple times and verify that the business operation executes only once.

```python
def test_duplicate_event_is_processed_once(database_connection):
    event = {
        "event_id": "evt-123",
        "order_id": "ord-456",
    }

    first_result = process_order_event(database_connection, event)
    second_result = process_order_event(database_connection, event)

    assert first_result is True
    assert second_result is False
```

The test should also verify the resulting business state and the number of associated transaction records.

### Test concurrent processing

Run two workers against the same event simultaneously.

Verify that:

- Only one idempotency record is created.
- The business operation executes once.
- The second worker identifies the duplicate.
- No partial transaction state remains.

Use PostgreSQL integration tests for this scenario. Mock-only tests cannot prove database uniqueness and transaction behavior.

### Test failure scenarios

| Scenario | Expected behavior |
|---|---|
| Consumer crashes before database commit | Retry can process the event |
| Consumer crashes after database commit | Retry detects duplicate |
| `DeleteMessage` fails | Redelivery does not repeat business operation |
| Visibility timeout expires | Concurrent delivery remains safe |
| Two consumers process the same event | Only one business operation commits |
| External API times out after accepting request | Retry uses the same downstream idempotency key |
| Message is redriven from DLQ | Completed operation is not repeated |
| Producer publishes the same event twice | Consumer identifies the same business event |

### Test with LocalStack or AWS test queues

LocalStack can help test SQS integration locally. However, validate critical delivery and concurrency assumptions against AWS test queues because emulators may not reproduce every distributed service behavior.

Keep production queues isolated from destructive integration tests.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Assuming SQS Standard delivers exactly once | Standard queues provide at-least-once delivery | Design idempotent consumers |
| Using SQS MessageId as the only idempotency key | Separate messages can represent the same event | Use a stable business event ID |
| Using receipt handles as event identifiers | Receipt handles change across receives | Use business identifiers |
| Increasing visibility timeout without investigation | Reduces some concurrent duplicates but does not solve retries | Fix processing and idempotency |
| Deleting messages before committing the database transaction | A crash can permanently lose work | Commit first, then delete |
| Recording idempotency in a separate transaction | Crash can leave inconsistent state | Commit the record and business operation atomically |
| Using Redis `SET NX` as the entire solution | A failed operation can leave a key that blocks retries | Use explicit state and recovery |
| Relying only on FIFO deduplication | The five-minute window does not protect business execution | Keep consumer idempotency |
| Retrying external API calls without an idempotency key | Can repeat irreversible operations | Use downstream idempotency and reconciliation |
| Redriving DLQ messages without checking business state | Previously completed operations can execute again | Verify event outcomes before replay |
| Using an in-memory set for deduplication | State is lost on restart and not shared across workers | Use durable shared coordination |
| Expiring idempotency records too early | Old events can execute again | Align retention with replay and business requirements |

## Production Best Practices

For reliable SQS consumer design:

- Generate stable event IDs at the producer or business transaction boundary.
- Preserve event IDs across retries and republishing.
- Use database uniqueness constraints for durable deduplication.
- Commit idempotency records and business changes in one transaction.
- Delete messages only after successful processing.
- Treat deletion failures as possible redelivery, not proof of business failure.
- Set visibility timeout based on measured processing latency.
- Extend visibility for long-running work.
- Make external API calls idempotent whenever supported.
- Reconcile uncertain outcomes for irreversible operations.
- Keep idempotency records for an appropriate replay window.
- Monitor duplicate detection, processing failures, and deletion failures.
- Test concurrent delivery, crashes, retries, and DLQ redrive.
- Use FIFO queues when ordering and producer-side deduplication are important, while retaining application-level idempotency.

## Key Takeaways

- Amazon SQS Standard provides at-least-once delivery; duplicate message delivery is an expected possibility.
- Consumer idempotency must protect business operations, not merely individual SQS message IDs.
- Store idempotency records and business changes in the same database transaction, using unique constraints to handle concurrent consumers.
- FIFO deduplication and visibility timeout reduce specific duplicate scenarios but do not guarantee exactly-once business execution.
- External API operations require downstream idempotency keys or reconciliation to handle uncertain outcomes safely.