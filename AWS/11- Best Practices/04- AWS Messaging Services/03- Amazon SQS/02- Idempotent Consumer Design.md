# 02- Idempotent Consumer Design

## Overview

Amazon SQS provides reliable asynchronous message delivery, but it does not guarantee that a consumer's business operation executes exactly once.

Standard queues provide at-least-once delivery. A message can be delivered more than once, even when the consumer successfully processes it. FIFO queues support message deduplication within a bounded interval, but they do not guarantee exactly-once execution of arbitrary application logic.

Idempotent consumer design ensures that processing the same logical message multiple times produces the same business outcome as processing it once.

This is essential in distributed backend systems where consumers interact with databases, payment providers, external APIs, Redis, or other services that can fail independently.

## Understanding Idempotency

An operation is idempotent when repeating it with the same logical input does not change the final result after the first successful execution.

For example, setting an order status to `CONFIRMED` is naturally idempotent if repeated updates produce the same state.

Incrementing an account balance is not naturally idempotent because repeating the operation changes the balance again.

### Idempotent vs non-idempotent operations

| Operation | Idempotent? | Explanation |
|---|---|---|
| Set order status to `CONFIRMED` | Usually yes | Repeating the same update preserves the state |
| Insert a payment transaction | No, unless protected | Repeated inserts can create duplicate transactions |
| Increment account balance | No | Each execution changes the balance |
| Set customer email to a value | Usually yes | Repeated assignment produces the same state |
| Send an email | No | Repeated execution sends multiple emails |
| Charge a payment provider | No, unless provider supports idempotency | Repeated requests may create multiple charges |
| Create a resource with a unique business key | Can be | Uniqueness prevents duplicate creation |

Idempotency is not simply checking whether a message was previously received. It requires controlling the business side effects associated with that message.

## Why SQS Consumers Need Idempotency

SQS uses visibility timeout to prevent a received message from immediately becoming available to other consumers.

When a consumer receives a message:

1. SQS returns the message and a receipt handle.
2. The message becomes temporarily invisible.
3. The consumer processes the message.
4. The consumer deletes the message after successful processing.

If the consumer fails before deletion, the message can become visible again.

### Duplicate delivery scenarios

| Scenario | Possible outcome |
|---|---|
| Consumer crashes before processing | Message is delivered again |
| Consumer processes successfully but crashes before deletion | Business operation may execute again |
| DeleteMessage request fails | Message may become visible again |
| Visibility timeout expires during processing | Another consumer may receive the message |
| Network timeout creates an ambiguous result | Consumer may not know whether processing or deletion succeeded |
| Producer retries after an ambiguous send result | Duplicate logical messages may enter the queue |

### Critical failure scenario

```mermaid
sequenceDiagram
    participant SQS
    participant C as Consumer
    participant DB as Database

    SQS->>C: Receive message
    C->>DB: Execute business operation
    DB-->>C: Transaction committed
    C--xSQS: DeleteMessage fails
    Note over SQS: Visibility timeout expires
    SQS->>C: Deliver message again
    C->>DB: Execute business operation again
```

The database operation succeeded, but SQS did not receive a successful deletion. The consumer must recognize that the logical event has already been processed.

**Production principle:** Assume every SQS message can be delivered more than once, regardless of queue type.

## Designing Stable Idempotency Keys

An idempotency key uniquely identifies a logical operation or event.

It allows a consumer to recognize that a message represents work it has already completed.

### Use application-generated event IDs

Example:

```json
{
  "event_id": "evt_01JQ8K7M2X",
  "event_type": "payment.completed",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "data": {
    "payment_id": "pay_12345",
    "order_id": "ord_98765",
    "amount": "1499.00",
    "currency": "INR"
  }
}
```

The `event_id` identifies the logical event independently of how many times it is published or delivered.

### Choosing an idempotency key

| Candidate | Suitable? | Reason |
|---|---|---|
| Application-generated event ID | Yes | Stable identity across retries and redelivery |
| Business operation ID | Yes, when unique to the operation | Identifies the operation being performed |
| SQS MessageId | Not sufficient by itself | Identifies an SQS message, not necessarily the logical business event |
| ReceiptHandle | No | Changes across receives and is used for message deletion |
| Random UUID generated by consumer | No | Changes on every processing attempt |
| Timestamp | Usually no | Different events can share timestamps and retries may generate new values |

For a payment workflow, the payment operation ID may be the appropriate idempotency key if each payment operation must execute only once.

For event-driven workflows, an application-generated event ID is generally preferable.

### Key scope

Idempotency keys must have a clearly defined scope.

For example:

- Global event ID.
- Tenant plus event ID.
- Payment provider plus payment operation ID.
- Account ID plus transaction ID.

If the same identifier can legitimately exist in different tenants or business domains, include the relevant scope in the uniqueness constraint.

## Database-Backed Idempotency

A relational database is often the most reliable place to enforce consumer idempotency when business state is stored in that database.

The database can enforce uniqueness using a primary key or unique constraint.

### Processed events table

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(128) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The table records successfully processed events.

The unique constraint prevents two concurrent transactions from successfully claiming the same event ID.

### Transactional processing

The idempotency record and business update must be part of the same database transaction.

```mermaid
flowchart TD
    A[Receive SQS Message] --> B[Begin Database Transaction]
    B --> C[Insert Event ID]
    C --> D{Unique Insert Successful?}
    D -->|No| E[Already Processed]
    E --> F[Commit or End Transaction]
    F --> G[Delete SQS Message]
    D -->|Yes| H[Apply Business Changes]
    H --> I{Business Operation Successful?}
    I -->|No| J[Rollback Transaction]
    I -->|Yes| K[Commit Transaction]
    K --> G
```

If the business operation fails, the transaction rolls back, including the idempotency record. The message can then be retried.

If the transaction commits but SQS deletion fails, the next delivery encounters the existing event ID and skips the business operation.

### Django implementation

Example models:

```python
from django.db import models


class ProcessedEvent(models.Model):
    event_id = models.CharField(
        max_length=128,
        primary_key=True,
    )
    event_type = models.CharField(max_length=128)
    processed_at = models.DateTimeField(auto_now_add=True)


class Payment(models.Model):
    id = models.CharField(
        max_length=128,
        primary_key=True,
    )
    status = models.CharField(max_length=32)
    amount = models.DecimalField(
        max_digits=12,
        decimal_places=2,
    )
```

Idempotent processing:

```python
from django.db import transaction

from billing.models import Payment, ProcessedEvent


def process_payment_event(event: dict) -> bool:
    event_id = event["event_id"]

    with transaction.atomic():
        processed_event, created = (
            ProcessedEvent.objects.get_or_create(
                event_id=event_id,
                defaults={
                    "event_type": event["event_type"],
                },
            )
        )

        if not created:
            return False

        Payment.objects.filter(
            id=event["data"]["payment_id"],
            status="PENDING",
        ).update(status="COMPLETED")

    return True
```

The unique primary key protects against concurrent duplicate inserts. Django's `get_or_create()` handles the uniqueness race by relying on the database constraint.

The business update and event record must use the same database transaction. If the update fails, the transaction rolls back.

### Important implementation considerations

- Enforce uniqueness in the database, not only in Python.
- Keep the idempotency record and business update in the same transaction.
- Do not catch database integrity errors inside a transaction and continue without correctly handling the transaction state.
- Ensure the database constraint reflects the intended idempotency scope.
- Keep processed-event records long enough to cover the possible replay window.

The example assumes that a payment record already exists and that the event represents a valid transition from `PENDING` to `COMPLETED`. Real payment workflows should also validate amount, currency, ownership, and allowed state transitions.

## Using PostgreSQL for Concurrent Idempotency

Application-level checks are insufficient when multiple consumers can process the same message concurrently.

Consider this unsafe pattern:

```python
if not ProcessedEvent.objects.filter(event_id=event_id).exists():
    ProcessedEvent.objects.create(event_id=event_id)
    process_business_operation()
```

Two workers can execute the existence check simultaneously and both observe that the event does not exist.

This is a race condition.

### Enforce uniqueness at the database layer

A primary key or unique constraint ensures that only one transaction can successfully create the idempotency record.

For PostgreSQL, `INSERT ... ON CONFLICT DO NOTHING` is a useful pattern.

```sql
INSERT INTO processed_events (
    event_id,
    event_type
)
VALUES (
    'evt_01JQ8K7M2X',
    'payment.completed'
)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;
```

Interpretation:

- A returned row means the transaction successfully claimed the event.
- No returned row means the event ID already exists.

The insert and business update must execute within the same transaction.

### Transactional SQL example

```sql
BEGIN;

INSERT INTO processed_events (
    event_id,
    event_type
)
VALUES (
    'evt_01JQ8K7M2X',
    'payment.completed'
)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;

-- Execute the business update only if the insert returned a row.

UPDATE payments
SET status = 'COMPLETED'
WHERE id = 'pay_12345'
  AND status = 'PENDING';

COMMIT;
```

The application must inspect the result of the insert and execute the update only when the event was newly claimed.

**Production recommendation:** Use database uniqueness as the final authority for idempotency. Do not rely on application-level read-before-write checks.

## Idempotency State and Processing Lifecycle

A simple processed-event table is sufficient when processing and business updates happen in one database transaction.

More complex workflows may require explicit processing states.

### Example state model

| State | Meaning |
|---|---|
| RECEIVED | Event has been durably recorded |
| PROCESSING | A worker currently owns the processing attempt |
| COMPLETED | Business operation completed successfully |
| FAILED | Processing failed |
| RETRYABLE | Failure may be retried |
| REQUIRES_REVIEW | Automatic processing stopped and intervention is required |

### State-based architecture

```mermaid
stateDiagram-v2
    [*] --> RECEIVED
    RECEIVED --> PROCESSING
    PROCESSING --> COMPLETED
    PROCESSING --> RETRYABLE
    RETRYABLE --> PROCESSING
    PROCESSING --> REQUIRES_REVIEW
    COMPLETED --> [*]
```

This model is useful when:

- Processing takes a long time.
- Multiple external systems are involved.
- Operations require manual investigation.
- A workflow must resume after a worker crash.
- The application needs a durable processing history.

Do not introduce processing states unnecessarily. A transactional unique event record is simpler and safer for short database-only operations.

## Handling External Side Effects

Database transactions cannot make external API calls atomic.

For example, a payment consumer may:

1. Call a payment provider.
2. Receive a successful response.
3. Crash before recording the result in PostgreSQL.
4. Receive the SQS message again.
5. Submit another payment request.

A local database idempotency record alone cannot prevent the second external request if the record was not committed.

### Use provider-supported idempotency keys

Pass a stable business operation ID to the external provider.

```python
import requests


def charge_payment(
    payment_id: str,
    amount: str,
    currency: str,
) -> dict:
    response = requests.post(
        "https://payments.example.com/v1/charges",
        json={
            "payment_id": payment_id,
            "amount": amount,
            "currency": currency,
        },
        headers={
            "Idempotency-Key": payment_id,
        },
        timeout=(3.05, 15),
    )

    response.raise_for_status()
    return response.json()
```

The example assumes the provider supports the `Idempotency-Key` contract. Its actual retention window, request-equivalence rules, and replay behavior must be verified with the provider.

### Recommended payment workflow

```mermaid
sequenceDiagram
    participant SQS
    participant C as Consumer
    participant DB as PostgreSQL
    participant P as Payment Provider

    SQS->>C: Receive payment event
    C->>DB: Load payment operation
    DB-->>C: Payment details and operation ID
    C->>P: Charge using stable idempotency key
    P-->>C: Payment result
    C->>DB: Persist provider result and completion
    DB-->>C: Transaction committed
    C->>SQS: Delete message
```

If the provider accepts the request but the consumer crashes before recording the result, the retry uses the same idempotency key.

The provider can then return the existing operation result instead of creating another charge, according to its documented idempotency behavior.

### When the provider does not support idempotency

Use a durable workflow:

- Persist the intended external operation before execution.
- Assign a stable operation identifier.
- Record request and response state.
- Reconcile ambiguous outcomes with the provider.
- Avoid blind retries when the previous request may have succeeded.
- Use compensating actions where the business process supports them.

Do not assume that a timeout means the external operation failed. The request may have succeeded even when the response was lost.

## Inbox Pattern for Durable Message Processing

The inbox pattern records incoming messages in a database before processing them.

It is useful when message receipt and business processing must be separated or when consumers need durable processing state.

### Architecture

```mermaid
flowchart TD
    A[SQS Message] --> B[Consumer]
    B --> C[Database Transaction]
    C --> D[Insert Inbox Record]
    D --> E{Already Exists?}
    E -->|Yes| F[Skip Duplicate]
    E -->|No| G[Commit Inbox Record]
    G --> H[Delete SQS Message]
    G --> I[Background Processor]
    I --> J[Business Processing]
    J --> K[Mark Completed]
```

The consumer durably records the event in the inbox and then deletes the SQS message. A separate worker processes pending inbox records.

This design reduces the time spent holding an SQS message while performing complex business operations.

### Example schema

```sql
CREATE TABLE inbox_events (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(128) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'RECEIVED',
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ
);
```

### Advantages

- Separates message receipt from business processing.
- Provides durable visibility into incoming events.
- Supports controlled retries and recovery.
- Allows processing to resume after application restarts.
- Helps manage long-running workflows.

### Limitations

- Adds database writes and storage requirements.
- Requires a background processing mechanism.
- Needs state transition and concurrency controls.
- Requires retention and cleanup policies.

The inbox pattern does not eliminate idempotency requirements for external side effects. Business processing must still be protected against duplicate execution.

## Redis-Based Idempotency

Redis can be used for fast idempotency checks when the application requires low-latency duplicate detection.

A common pattern uses `SET NX` with an expiration.

```python
import redis

redis_client = redis.Redis(
    host="redis",
    port=6379,
    decode_responses=True,
)


def claim_event(event_id: str) -> bool:
    result = redis_client.set(
        f"processed-event:{event_id}",
        "1",
        nx=True,
        ex=86400,
    )

    return result is True
```

`NX` ensures that the key is created only if it does not already exist.

### Advantages

- Fast key lookup.
- Low-latency duplicate detection.
- Atomic key creation.
- Automatic expiration.

### Limitations

A Redis claim is not equivalent to durable business completion.

Consider this failure:

1. Consumer creates the Redis key.
2. Consumer crashes before updating PostgreSQL.
3. Message is delivered again.
4. Redis reports that the event was already claimed.
5. Consumer skips processing even though the business operation never completed.

This creates a lost-processing risk.

### Safer Redis state management

For workflows that require Redis-based coordination, use explicit states and ownership:

```text
RECEIVED
   |
   v
PROCESSING
   |
   +----> COMPLETED
   |
   +----> RETRYABLE
```

A robust implementation also needs:

- Atomic state transitions.
- Ownership tokens.
- Lease expiration.
- Recovery of abandoned processing attempts.
- Durable completion records.
- Reconciliation with the business database.

For database-backed business operations, PostgreSQL uniqueness constraints are generally a stronger foundation.

**Production recommendation:** Use Redis for coordination or caching, not as the sole source of truth for completed business operations unless its durability and recovery model explicitly satisfies the application requirements.

## Idempotency with FIFO Queues

FIFO queues support deduplication using either content-based deduplication or an explicit `MessageDeduplicationId`.

### Explicit deduplication ID

```python
response = sqs.send_message(
    QueueUrl=fifo_queue_url,
    MessageBody=message_body,
    MessageGroupId="order-12345",
    MessageDeduplicationId="evt-01JQ8K7M2X",
)
```

The deduplication ID helps SQS suppress duplicate sends within its deduplication interval.

### Important limitations

- The deduplication interval is bounded.
- A message can be redelivered after a consumer failure.
- A consumer can commit a business operation and fail before deleting the message.
- Deduplication does not cover arbitrary downstream side effects.
- Message ordering is scoped to message groups.

FIFO deduplication and consumer idempotency solve different problems.

| Mechanism | Responsibility |
|---|---|
| FIFO send deduplication | Suppresses duplicate sends within the deduplication interval |
| Message group | Defines the ordering boundary |
| Database idempotency | Prevents repeated business operations |
| Provider idempotency key | Prevents duplicate external operations where supported |
| Consumer state tracking | Supports recovery and workflow visibility |

**Production recommendation:** Implement application-level idempotency for FIFO consumers as well as Standard consumers.

## Batch Processing and Partial Failures

SQS supports batch receives and deletes. Lambda event source mappings can also process SQS messages in batches.

A batch consumer must handle partial failures carefully.

### Anti-pattern

Treating an entire batch as successful when one message fails, or retrying every message without considering which operations already completed.

### Recommended approach

Track processing results per message.

For Lambda event source mappings, enable `ReportBatchItemFailures` so the handler can report only the messages that failed.

Example Python Lambda handler:

```python
import json
import logging

logger = logging.getLogger(__name__)


def process_message(record: dict) -> None:
    event = json.loads(record["body"])

    # Business processing must be idempotent.
    process_business_event(event)


def lambda_handler(event, context):
    batch_item_failures = []

    for record in event["Records"]:
        try:
            process_message(record)

        except Exception:
            logger.exception(
                "SQS message processing failed",
                extra={
                    "message_id": record["messageId"],
                },
            )

            batch_item_failures.append(
                {
                    "itemIdentifier": record["messageId"],
                }
            )

    return {
        "batchItemFailures": batch_item_failures,
    }
```

Configure the event source mapping with the `ReportBatchItemFailures` response type.

This allows successfully processed messages to be acknowledged while failed messages remain eligible for retry.

Idempotency is still required because Lambda or SQS can redeliver messages after failures and timeouts.

## Visibility Timeout and Idempotency

Visibility timeout controls how long a received message remains invisible to other consumers.

It is closely related to duplicate processing because a message can become available again while the original worker is still executing.

### Example failure

```text
Visibility timeout: 60 seconds
Processing duration: 100 seconds

Worker A receives message
    |
    v
Worker A starts processing
    |
    v
60 seconds elapsed
    |
    v
Message becomes visible
    |
    v
Worker B receives the same message
    |
    v
Both workers may process the operation
```

### Recommended configuration

- Set visibility timeout longer than normal processing duration.
- Include reasonable allowance for temporary delays.
- Extend visibility for long-running jobs using `ChangeMessageVisibility`.
- Ensure workers can safely handle concurrent duplicate delivery.
- Avoid relying on visibility timeout as an idempotency mechanism.

Visibility timeout reduces concurrent processing under normal conditions. Database constraints and application-level idempotency protect the business operation.

## Idempotency Retention and Cleanup

Processed-event records cannot necessarily be deleted immediately after processing.

A duplicate message may arrive later because of:

- Queue redelivery.
- Delayed retries.
- DLQ redrive.
- Manual replay.
- Producer retry.
- Disaster recovery procedures.

### Retention strategy

Choose retention based on the maximum period during which the same logical event can be replayed.

| Workload | Retention consideration |
|---|---|
| Short-lived notifications | Based on expected retry and replay window |
| Payment operations | Often requires long-lived business-level uniqueness |
| Financial transactions | May require permanent business transaction identifiers |
| Document processing | Based on queue retention and replay policies |
| Event replay workflows | Must cover the supported replay horizon |

For high-value business operations, do not rely solely on a short-lived processed-event record. Preserve durable business uniqueness constraints where duplicate execution would have serious consequences.

### Partitioning and storage growth

For high-volume systems:

- Index event IDs appropriately.
- Monitor processed-event table growth.
- Archive or partition records when required.
- Define cleanup policies based on replay requirements.
- Avoid deleting records while messages can still be replayed.
- Separate temporary processing state from permanent business transaction history.

## Observability and Operational Monitoring

Idempotency failures can be difficult to detect because the queue may appear healthy while duplicate business operations occur.

Track idempotency behavior as an application-level concern.

### Recommended metrics

| Metric | Purpose |
|---|---|
| `messages_processed_total` | Number of successfully processed messages |
| `messages_duplicate_total` | Number of messages skipped due to existing idempotency records |
| `messages_failed_total` | Number of processing failures |
| `idempotency_conflict_total` | Number of duplicate-key conflicts |
| `message_processing_duration_seconds` | Processing latency |
| `external_operation_retries_total` | External API retry volume |
| `inbox_pending_messages` | Unprocessed inbox backlog |

Use low-cardinality labels such as event type and consumer name. Avoid using event IDs, customer IDs, or order IDs as metric labels.

### Structured logging

Log event identifiers and processing outcomes.

```python
import logging

logger = logging.getLogger(__name__)


def log_processing_result(
    event: dict,
    outcome: str,
) -> None:
    logger.info(
        "Event processing result",
        extra={
            "event_id": event["event_id"],
            "event_type": event["event_type"],
            "outcome": outcome,
            "correlation_id": event.get("correlation_id"),
        },
    )
```

Do not log payment credentials, authentication tokens, or unnecessary sensitive payload data.

### Operational alerts

Consider alerts for:

- Sudden increases in duplicate processing.
- High database uniqueness conflict rates.
- Repeated external operation retries.
- Growing inbox backlog.
- Increasing message age.
- DLQ accumulation.
- Processing attempts that repeatedly exceed visibility timeout.

A duplicate delivery is not automatically an incident. A high or unexpected duplicate rate may indicate visibility timeout problems, consumer crashes, or producer retry defects.

## Testing Idempotent Consumers

Idempotency must be tested under duplicate delivery, concurrency, and failure conditions.

### Essential test scenarios

| Test | Expected result |
|---|---|
| Same event processed twice sequentially | Business operation executes once |
| Same event processed concurrently | Only one transaction claims the event |
| Consumer crashes before transaction commit | Event can be retried |
| Consumer crashes after commit but before deletion | Redelivery does not repeat the business operation |
| External API succeeds but response is lost | Retry uses the same provider idempotency key |
| Unsupported event schema | Event is rejected or quarantined according to policy |
| DLQ replay | Existing completed operations remain protected |
| Redis claim expires | Durable business protection remains effective |

### Django test example

```python
import pytest
from django.db import transaction

from billing.models import Payment, ProcessedEvent
from billing.services import process_payment_event


@pytest.mark.django_db
def test_duplicate_payment_event_is_processed_once():
    Payment.objects.create(
        id="pay_12345",
        status="PENDING",
        amount="1499.00",
    )

    event = {
        "event_id": "evt_123",
        "event_type": "payment.completed",
        "data": {
            "payment_id": "pay_12345",
        },
    }

    first_result = process_payment_event(event)
    second_result = process_payment_event(event)

    assert first_result is True
    assert second_result is False

    payment = Payment.objects.get(id="pay_12345")

    assert payment.status == "COMPLETED"
    assert ProcessedEvent.objects.filter(
        event_id="evt_123",
    ).count() == 1
```

Also test concurrent execution using separate database connections or processes. A sequential test alone does not prove that the implementation is safe under concurrent delivery.

For PostgreSQL-backed applications, use transaction-aware tests that exercise actual database uniqueness behavior.

## Common Idempotency Anti-Patterns

| Anti-pattern | Why it fails | Recommended approach |
|---|---|---|
| Assuming SQS delivers once | Standard queues can deliver duplicates | Design for at-least-once delivery |
| Using MessageId as the only business key | Does not reliably identify the logical event across republishing | Use application-generated event IDs |
| Checking existence before inserting | Concurrent consumers can race | Enforce database uniqueness |
| Recording completion before business changes | A crash can leave work permanently skipped | Commit both in one transaction |
| Recording completion after business changes in a separate transaction | A crash can cause duplicate side effects | Use one database transaction |
| Using Redis `SET NX` as the only protection | A claim can survive a failed business operation | Use durable completion state |
| Generating a new key on every retry | Duplicate attempts appear to be different operations | Reuse the same logical operation ID |
| Deleting the message before committing | Can lose unprocessed work | Commit first, delete afterward |
| Assuming FIFO eliminates duplicates | Consumer redelivery remains possible | Keep application-level idempotency |
| Retaining keys for too short a period | Old messages can execute again after cleanup | Align retention with replay horizon |
| Retrying ambiguous external calls blindly | Can duplicate external side effects | Use provider idempotency and reconciliation |

## Production Readiness Checklist

### Event identity

- [ ] Every logical event has a stable application-generated event ID.
- [ ] Event IDs remain unchanged across producer retries.
- [ ] Idempotency key scope is explicitly defined.
- [ ] Business operation IDs are unique where required.

### Database consistency

- [ ] Idempotency records use database-enforced uniqueness.
- [ ] Idempotency records and business updates share one transaction.
- [ ] Concurrent duplicate processing is tested.
- [ ] Transaction rollback allows safe retry.
- [ ] Processed-event retention covers the replay window.

### External operations

- [ ] External APIs use stable provider idempotency keys where supported.
- [ ] Ambiguous request outcomes are reconciled.
- [ ] External side effects are not assumed to be covered by database transactions.
- [ ] Long-running workflows have durable state and recovery procedures.

### SQS configuration

- [ ] Visibility timeout accommodates processing duration.
- [ ] Long-running jobs extend visibility when necessary.
- [ ] DLQs and redrive policies are configured.
- [ ] Batch processing handles partial failures.
- [ ] FIFO deduplication is not treated as a replacement for consumer idempotency.

### Operations and testing

- [ ] Duplicate processing metrics are available.
- [ ] Event IDs appear in structured logs.
- [ ] DLQ replay procedures preserve idempotency.
- [ ] Failure injection tests cover commit-before-delete scenarios.
- [ ] Concurrent consumer tests verify uniqueness enforcement.
- [ ] Database growth and idempotency retention are monitored.

## Key Takeaways

- SQS provides at-least-once delivery semantics, so consumers must tolerate duplicate messages.
- Use stable application-generated event IDs and database-enforced unique constraints to prevent repeated business operations.
- Commit idempotency records and database changes in the same transaction, then delete the SQS message.
- Protect external side effects with provider-supported idempotency keys and reconciliation workflows.
- Treat FIFO deduplication, Redis claims, visibility timeout, and DLQs as supporting mechanisms rather than replacements for durable application-level idempotency.