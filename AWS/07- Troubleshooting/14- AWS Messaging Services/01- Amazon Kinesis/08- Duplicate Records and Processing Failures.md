# 08- Duplicate Records and Processing Failures

## Overview

Duplicate records and processing failures are common challenges in Amazon Kinesis Data Streams consumer architectures. They occur when records are delivered more than once, consumers fail before completing processing, checkpoints are not persisted correctly, or downstream systems cannot confirm whether an operation succeeded.

Kinesis provides durable record storage and ordered delivery within individual shards, but it does not guarantee end-to-end exactly-once processing. Consumers must account for retries, application failures, checkpoint behavior, and downstream transaction boundaries.

For backend systems, this is particularly important when Kinesis consumers trigger operations such as:

- Updating PostgreSQL or MySQL records.
- Publishing events to Kafka or another Kinesis stream.
- Invoking REST or gRPC services.
- Updating Redis caches.
- Triggering Celery tasks.
- Processing financial transactions, orders, or customer activity.
- Executing data pipelines and ETL workloads.

A reliable consumer architecture assumes that a record can be delivered more than once and designs processing operations to be idempotent.

This document covers duplicate delivery, processing failures, retry behavior, idempotency, checkpoint management, dead-letter handling, and production recovery strategies.

## Understanding Duplicate Record Delivery

### Why duplicates occur

Kinesis consumers commonly use at-least-once processing semantics at the application level.

A consumer can receive a record, process it, and fail before recording its progress. When the consumer restarts or retries, the same record can be delivered again.

Consider this sequence:

1. A consumer reads a record from Kinesis.
2. The consumer updates a PostgreSQL order record.
3. PostgreSQL commits the transaction.
4. The consumer crashes before checkpointing its position.
5. The consumer restarts.
6. Kinesis delivers the same record again.
7. The consumer repeats the database update.

The database operation succeeded, but the consumer did not persist its processing progress. The record is therefore processed again.

### Common sources of duplicates

| Source | Why duplicates occur |
|---|---|
| Consumer crashes | Processing completes, but checkpointing does not |
| Checkpoint failures | The consumer cannot persist its latest processed position |
| Network timeouts | The consumer cannot determine whether a downstream operation succeeded |
| Retry mechanisms | Failed batches or records are delivered again |
| Lambda retries | Failed event batches can be retried |
| KCL recovery | Another worker resumes from the last persisted checkpoint |
| Application retries | Custom retry logic repeats an operation |
| Downstream timeouts | A database or API may commit an operation before the client receives confirmation |

### Duplicate delivery versus duplicate business events

These are different problems and require different solutions.

**Duplicate delivery** means the same Kinesis record is processed multiple times.

**Duplicate business events** means logically equivalent events are published more than once, potentially with different Kinesis sequence numbers.

For example, an order service might publish two separate events for the same order creation because the producer retried a publish operation without using a stable event identifier.

A consumer cannot reliably detect this situation using only the Kinesis sequence number.

Use a stable application-level event ID to identify logical events.

## Kinesis Delivery and Checkpoint Semantics

### At-least-once processing

At-least-once processing allows records to be delivered more than once until successful processing progress is recorded.

It favors durability over avoiding duplicate execution.

The consumer must therefore make processing safe to repeat.

```mermaid
sequenceDiagram
    participant K as Kinesis
    participant C as Consumer
    participant DB as PostgreSQL

    K->>C: Deliver record
    C->>DB: Update order
    DB-->>C: Transaction committed
    Note over C: Consumer crashes before checkpoint
    C->>K: Restart and resume
    K->>C: Deliver same record
    C->>DB: Process record again
```

### Checkpointing

A checkpoint represents the consumer's committed processing position.

For Kinesis Client Library (KCL), checkpoints are stored in DynamoDB as part of the KCL coordination and lease-management process.

For Lambda event source mappings, checkpoint progression is managed by the integration according to the configured batch and failure-reporting behavior.

For a custom consumer, checkpoint management must be implemented explicitly.

The fundamental rule is:

**Do not checkpoint a record or batch until the corresponding processing work has completed successfully.**

Checkpointing before processing creates a data-loss risk.

Processing before checkpointing creates a duplicate-processing risk if the consumer fails between those operations.

| Checkpoint strategy | Behavior | Risk |
|---|---|---|
| Before processing | Progress is recorded before business work | Records can be lost |
| After processing | Progress is recorded after business work | Records can be processed again |
| After durable transaction | Progress follows committed business state | Requires careful coordination |
| Periodic checkpointing | Multiple records are processed between checkpoints | More records may be replayed after failure |

### Checkpoint frequency

Checkpointing every record provides a smaller replay window but increases coordination and storage overhead.

Checkpointing every batch reduces checkpoint overhead but can increase the number of records replayed after a failure.

Choose checkpoint frequency based on:

- Processing duration.
- Record volume.
- Acceptable replay window.
- Downstream transaction cost.
- Consumer recovery requirements.
- KCL lease and checkpoint behavior.

Checkpointing is not a substitute for idempotency.

## Designing Idempotent Consumers

### What is idempotency?

An operation is idempotent when executing it multiple times produces the same final business state as executing it once.

For example, setting an order's status to `SHIPPED` is naturally idempotent if repeated updates do not trigger additional side effects.

Incrementing an account balance is not naturally idempotent because every execution changes the balance.

Idempotency is essential when processing systems use retries, replay, or at-least-once delivery.

### Use stable event identifiers

Every business event should contain a unique identifier generated by the producer.

Example event:

```json
{
  "event_id": "evt_01JQ8M4K7T2P",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-22T10:30:00Z",
  "aggregate_id": "order_12345",
  "data": {
    "customer_id": "customer_789",
    "total_amount": 2499.00,
    "currency": "INR"
  }
}
```

The `event_id` identifies the logical event independently of its Kinesis sequence number.

A producer retry should reuse the original event ID rather than generating a new one for the same logical operation.

### Database-backed idempotency

A common production approach is to maintain a table of processed event IDs.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer inserts the event ID and performs the business operation inside the same database transaction.

```python
import json
import logging

import boto3
import psycopg

logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis")

DATABASE_URL = "postgresql://app_user:password@db.internal:5432/orders"


def process_order_event(event: dict) -> bool:
    event_id = event.get("event_id")
    event_type = event.get("event_type")
    data = event.get("data")

    if not event_id or not event_type or not isinstance(data, dict):
        raise ValueError("Invalid event payload")

    with psycopg.connect(DATABASE_URL) as connection:
        with connection.transaction():
            with connection.cursor() as cursor:
                cursor.execute(
                    """
                    INSERT INTO processed_events (event_id, event_type)
                    VALUES (%s, %s)
                    ON CONFLICT (event_id) DO NOTHING
                    RETURNING event_id
                    """,
                    (event_id, event_type),
                )

                inserted = cursor.fetchone()

                if inserted is None:
                    logger.info(
                        "Skipping duplicate event",
                        extra={"event_id": event_id},
                    )
                    return False

                if event_type == "order.created":
                    cursor.execute(
                        """
                        INSERT INTO orders (
                            order_id,
                            customer_id,
                            total_amount,
                            currency,
                            status
                        )
                        VALUES (%s, %s, %s, %s, %s)
                        ON CONFLICT (order_id)
                        DO UPDATE SET
                            customer_id = EXCLUDED.customer_id,
                            total_amount = EXCLUDED.total_amount,
                            currency = EXCLUDED.currency
                        """,
                        (
                            data["order_id"],
                            data["customer_id"],
                            data["total_amount"],
                            data["currency"],
                            "CREATED",
                        ),
                    )
                else:
                    raise ValueError(
                        f"Unsupported event type: {event_type}"
                    )

    return True
```

The transaction provides an important guarantee:

- If the business operation succeeds, the event ID is committed.
- If the business operation fails, the event ID insertion is rolled back.
- If the same event is delivered again, the unique constraint prevents duplicate execution.

The example assumes the event schema contains `order_id` in `data`. Production implementations should validate the complete schema before starting the transaction.

### Why the idempotency record and business update must share a transaction

Consider an incorrect implementation:

```python
mark_event_processed(event_id)
update_order(data)
```

If the first operation succeeds and the second fails, the event is permanently marked as processed even though the business operation did not complete.

The reverse order is also unsafe:

```python
update_order(data)
mark_event_processed(event_id)
```

If the business update succeeds but marking the event fails, a retry can execute the business operation again.

When both operations use the same relational database, place them in one transaction.

For operations spanning multiple systems, use an outbox, inbox, or workflow-based approach rather than assuming a distributed transaction exists.

### Idempotency strategies

| Strategy | Implementation | Suitable use case |
|---|---|---|
| Unique event ID | Unique database constraint | General event processing |
| Upsert | `INSERT ... ON CONFLICT` | State synchronization |
| Conditional update | Update only when state permits | Order and workflow transitions |
| Idempotency key | Persist request or operation key | External API integrations |
| Processed-event table | Track completed event IDs | Event consumers |
| Version checking | Reject stale aggregate versions | Ordered business state updates |

### Idempotency with Redis

Redis can be used for short-lived deduplication when the business operation does not require durable database-level guarantees.

```python
import redis

redis_client = redis.Redis(
    host="redis.internal",
    port=6379,
    decode_responses=True,
)


def claim_event(event_id: str) -> bool:
    result = redis_client.set(
        f"processed:{event_id}",
        "1",
        nx=True,
        ex=86400,
    )
    return result is True
```

This uses `SET NX` to atomically create a key only when it does not already exist.

However, Redis-based deduplication has limitations:

- Keys expire.
- Data can be lost depending on persistence and failover configuration.
- A process can claim an event and crash before completing the business operation.
- Redis and the business database do not share a transaction.

For critical business operations, use durable idempotency records in the same transactional database as the business update.

Redis is better suited to optimization, short-lived request deduplication, or workloads with explicitly accepted loss and expiration semantics.

## Handling Processing Failures

### Failure categories

Consumer failures should be classified before implementing retry logic.

| Failure category | Examples | Recommended handling |
|---|---|---|
| Transient infrastructure | Network timeout, temporary database outage | Retry with backoff |
| Throttling | Kinesis or downstream API throttling | Retry with backoff and jitter |
| Invalid input | Missing required field, malformed JSON | Reject or send to DLQ |
| Business validation | Invalid state transition | Apply business-specific handling |
| Authorization | IAM or KMS access denied | Fix permissions; avoid repeated retries |
| Resource availability | Database unavailable, service deployment | Retry within a bounded window |
| Programming error | Unexpected exception, serialization bug | Alert, investigate, and prevent uncontrolled retries |

### Transient versus permanent failures

A transient failure may succeed without changing the event.

Examples:

- Database connection temporarily unavailable.
- HTTP 503 from a downstream service.
- Request throttling.
- Temporary network interruption.

A permanent failure requires a change to the event, configuration, or application logic.

Examples:

- Invalid JSON.
- Unsupported event type.
- Missing mandatory identifier.
- Invalid business state.
- Incorrect schema version.

Retrying permanent failures indefinitely wastes capacity and can block progress.

### Retry with exponential backoff and jitter

Exponential backoff increases the delay between retry attempts.

Jitter introduces randomness to avoid synchronized retries from multiple consumers.

```python
import random
import time
from collections.abc import Callable
from typing import TypeVar

T = TypeVar("T")


def retry_with_backoff(
    operation: Callable[[], T],
    max_attempts: int = 5,
    base_delay: float = 0.5,
    max_delay: float = 15.0,
) -> T:
    for attempt in range(max_attempts):
        try:
            return operation()
        except (TimeoutError, ConnectionError):
            if attempt == max_attempts - 1:
                raise

            exponential_delay = min(
                base_delay * (2 ** attempt),
                max_delay,
            )
            delay = random.uniform(0, exponential_delay)

            time.sleep(delay)

    raise RuntimeError("Retry attempts exhausted")
```

This example retries only explicitly selected transient exceptions. Production code should classify exceptions from the actual database driver, AWS SDK, or downstream client.

Avoid retrying all exceptions indiscriminately.

### Retry design considerations

A production retry policy should define:

- Maximum attempts.
- Maximum elapsed retry time.
- Retryable error categories.
- Backoff algorithm.
- Jitter strategy.
- Downstream request timeout.
- Circuit-breaker behavior where appropriate.
- Dead-letter or quarantine behavior after exhaustion.
- Observability for retry attempts and exhaustion.

Retries should be bounded. An unbounded retry loop can consume worker capacity and increase downstream load during an outage.

## Consumer Processing Architecture

A robust consumer separates record retrieval, validation, business processing, failure handling, and progress management.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Consumer]
    B --> C[Deserialize Record]
    C --> D{Schema Valid?}
    D -- No --> E[Quarantine or DLQ]
    D -- Yes --> F[Idempotency Check]
    F --> G{Already Processed?}
    G -- Yes --> H[Skip Business Operation]
    G -- No --> I[Execute Business Transaction]
    I --> J{Processing Successful?}
    J -- Yes --> K[Commit Event and Business State]
    J -- No --> L{Retryable Failure?}
    L -- Yes --> M[Retry with Backoff]
    L -- No --> E
    M --> I
    K --> N[Checkpoint Progress]
    H --> N
    E --> O[Record Failure and Apply Failure Policy]
```

### Recommended processing stages

| Stage | Responsibility |
|---|---|
| Deserialization | Decode the Kinesis record payload |
| Validation | Validate schema, required fields, and event version |
| Idempotency | Detect previously completed events |
| Business processing | Execute the business operation |
| Persistence | Commit business state and event ID atomically |
| Failure handling | Retry, quarantine, or route to a DLQ |
| Checkpointing | Persist completed processing progress |

Keep these responsibilities separate. This makes failures easier to diagnose and allows individual stages to be tested independently.

## Handling Failures with KCL

The Kinesis Client Library provides coordination, lease management, shard processing, and checkpointing for distributed consumers.

KCL tracks shard ownership and processing progress through a DynamoDB lease table.

### KCL processing behavior

A KCL application typically:

1. Discovers available shards.
2. Acquires leases for assigned shards.
3. Retrieves records from assigned shards.
4. Passes records to the record processor.
5. Checkpoints completed processing.
6. Handles lease changes and worker failures.

If a worker crashes, another worker can acquire the lease and resume processing from the last checkpoint.

Records processed after the last successful checkpoint may be replayed.

This is why KCL applications must remain idempotent.

### Checkpoint after successful processing

Illustrative Python-style processing logic:

```python
import logging

logger = logging.getLogger(__name__)


def process_records(records, checkpointer):
    for record in records:
        try:
            process_order_event(record)

        except ValueError:
            logger.exception(
                "Permanent record validation failure",
                extra={"sequence_number": record.sequence_number},
            )
            raise

        except Exception:
            logger.exception(
                "Record processing failed",
                extra={"sequence_number": record.sequence_number},
            )
            raise

    checkpointer.checkpoint()
```

This is conceptual logic rather than a complete KCL processor implementation. Actual callback signatures and checkpoint APIs depend on the KCL version and language implementation.

If processing fails, the exception prevents the checkpoint from advancing beyond the failed work.

A poison record can consequently cause repeated replay of the same record or prevent progress through a shard.

A production implementation needs a deliberate policy for permanent failures.

### Shard-level ordering

Kinesis preserves record order within a shard.

A consumer that fails on one record and retries later records out of order can violate application-level ordering requirements.

For stateful processing, consider:

- Processing records sequentially within each shard.
- Preserving parent-child shard relationships during resharding.
- Using aggregate IDs to identify business ordering boundaries.
- Validating aggregate versions before applying updates.
- Avoiding uncontrolled parallel processing of records from the same ordering key.

Parallelism should be introduced only when the business semantics allow it.

## Handling Failures with AWS Lambda

Lambda event source mappings can consume records from Kinesis and invoke a function with batches of records.

The integration manages polling and checkpoint progression based on the configured batch processing and failure behavior.

### Batch failure behavior

By default, an invocation error can cause the entire batch to be retried.

This can produce duplicate processing for records that succeeded before another record failed.

For example:

```text
Batch:
  Record 1 -> Success
  Record 2 -> Success
  Record 3 -> Failure
  Record 4 -> Not processed
  Record 5 -> Not processed

Retry:
  Record 1 -> Delivered again
  Record 2 -> Delivered again
  Record 3 -> Delivered again
  Record 4 -> Delivered again
  Record 5 -> Delivered again
```

This makes idempotency necessary even when the Lambda function appears to process records successfully.

### Partial batch response

For Kinesis event source mappings, configure `ReportBatchItemFailures` to report failed records using their sequence numbers.

This allows the integration to retry from the reported failure position rather than treating every record in the batch as an undifferentiated failure.

Example Lambda configuration using AWS CLI:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --function-response-types ReportBatchItemFailures
```

Python handler example:

```python
import base64
import json
import logging

logger = logging.getLogger(__name__)


def lambda_handler(event, context):
    batch_item_failures = []

    for record in event.get("Records", []):
        sequence_number = record["kinesis"]["sequenceNumber"]

        try:
            payload = base64.b64decode(
                record["kinesis"]["data"]
            )
            message = json.loads(payload)

            process_order_event(message)

        except Exception:
            logger.exception(
                "Failed to process Kinesis record",
                extra={"sequence_number": sequence_number},
            )

            batch_item_failures.append(
                {"itemIdentifier": sequence_number}
            )

            # Stop processing later records in this batch when
            # ordering must be preserved.
            break

    return {
        "batchItemFailures": batch_item_failures
    }
```

The example stops after the first failure to avoid processing later records beyond the failed record when ordering matters.

The event source mapping must have `ReportBatchItemFailures` enabled. Otherwise, the returned failure structure is not applied as intended.

### Bisecting batches on failure

Lambda supports `BisectBatchOnFunctionError` for Kinesis event source mappings.

When enabled, Lambda can split a failed batch into smaller batches to isolate a problematic record.

This is useful when:

- A single malformed record causes batch failures.
- The failure is difficult to identify.
- The consumer needs to reduce the size of repeated retries.

However, batch bisection does not eliminate duplicate processing. Records from successful portions of a previously failed batch may still be delivered again.

### Relevant Lambda event source mapping settings

| Setting | Purpose | Production consideration |
|---|---|---|
| `BatchSize` | Maximum records per invocation | Balance throughput and processing duration |
| `MaximumBatchingWindowInSeconds` | Time to collect records before invocation | Affects latency |
| `ParallelizationFactor` | Concurrent batches per shard | Preserve ordering assumptions |
| `MaximumRetryAttempts` | Limits retry attempts | Requires a failure destination or recovery strategy |
| `MaximumRecordAgeInSeconds` | Limits record processing age | Consider stream retention and business recovery |
| `BisectBatchOnFunctionError` | Splits failed batches | Helps isolate poison records |
| `FunctionResponseTypes` | Enables partial batch failure reporting | Configure `ReportBatchItemFailures` |

The exact interaction between retry limits, record age, batch bisection, and failure destinations should be tested against the deployed event source mapping configuration.

## Dead-Letter Queues and Failed Record Recovery

### Why use a dead-letter queue?

A dead-letter queue (DLQ) isolates records that cannot be processed successfully after the defined retry policy.

It prevents permanent failures from repeatedly consuming normal processing capacity.

For Kinesis consumers, a DLQ is commonly implemented using Amazon SQS or another durable failure store.

A DLQ message should preserve enough information to diagnose and replay the original event.

Recommended fields:

```json
{
  "event_id": "evt_01JQ8M4K7T2P",
  "event_type": "order.created",
  "source_stream": "orders-events",
  "source_shard_id": "shardId-000000000003",
  "sequence_number": "496742...",
  "failure_category": "VALIDATION_ERROR",
  "failure_message": "Missing required field: order_id",
  "failed_at": "2026-11-22T10:45:00Z",
  "retry_count": 5,
  "payload": {
    "event_id": "evt_01JQ8M4K7T2P",
    "event_type": "order.created"
  }
}
```

Avoid placing credentials, access tokens, payment details, or unnecessary personal information in failure messages.

### DLQ architecture

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Consumer]
    B --> C{Processing Result}
    C -- Success --> D[Commit and Checkpoint]
    C -- Retryable --> E[Bounded Retry]
    E --> B
    C -- Permanent Failure --> F[SQS DLQ]
    E -- Retry Exhausted --> F
    F --> G[Failure Monitoring]
    G --> H[Operator Investigation]
    H --> I[Corrected Replay]
    I --> B
```

### Important checkpoint consideration

Writing a failed record to a DLQ and checkpointing the source record are separate operations.

If the consumer successfully sends a record to SQS but crashes before checkpointing Kinesis, the record can be delivered again and sent to the DLQ a second time.

Therefore, the DLQ publication itself should be idempotent or tolerate duplicates.

A reliable design should:

- Preserve the original event ID.
- Include source stream, shard, and sequence metadata.
- Use a deterministic failure identifier where appropriate.
- Make replay operations idempotent.
- Track failure and replay status.
- Avoid silently discarding records after retry exhaustion.

For Lambda event source mappings, configure an appropriate on-failure destination or other supported failure handling mechanism when records expire or retry limits are reached. Verify the supported destination type and behavior for the deployed integration.

### Replay strategy

A replay process should not blindly resend every DLQ record to the original stream.

Instead:

1. Identify the failure category.
2. Correct the underlying issue.
3. Validate the original payload.
4. Check whether the business operation already completed.
5. Replay using the original event ID.
6. Record replay attempts and outcomes.
7. Verify the resulting business state.

For large recovery operations, use a dedicated replay consumer with rate limits rather than creating uncontrolled traffic against the production consumer.

## Ordering and Duplicate Processing

### Why ordering matters

Kinesis guarantees ordering within a shard, not globally across all shards.

Even when records are delivered in shard order, application-level parallelism can introduce out-of-order completion.

Consider two events for the same order:

```text
Event 1: order.status = CONFIRMED
Event 2: order.status = SHIPPED
```

If the second event is processed first and the first event is applied afterward, the order can incorrectly move backward to `CONFIRMED`.

### Use aggregate versions

Include a monotonically increasing version number in events.

```json
{
  "event_id": "evt_002",
  "aggregate_id": "order_12345",
  "aggregate_version": 2,
  "event_type": "order.shipped"
}
```

The consumer can reject stale updates using a conditional database operation.

```sql
UPDATE orders
SET
    status = 'SHIPPED',
    version = 2
WHERE order_id = 'order_12345'
  AND version = 1;
```

If the update affects zero rows, investigate whether:

- The event is a duplicate.
- The event is stale.
- A previous event has not yet been processed.
- The aggregate is in an unexpected state.

Do not treat every zero-row update as a harmless duplicate. Distinguish stale events from missing predecessor events and invalid transitions.

### Partition keys and ordering

Use a partition key that groups related events requiring ordered processing.

For example:

```python
partition_key = event["aggregate_id"]

kinesis.put_record(
    StreamName="orders-events",
    PartitionKey=partition_key,
    Data=json.dumps(event).encode("utf-8"),
)
```

Events with the same partition key are routed to the same shard at a given point in the stream's topology.

Resharding can change the shard assignment of future records, so consumers must still handle shard lineage and application-level versioning correctly.

## Producer-Side Duplicate Prevention

Duplicate processing is not always caused by consumers. Producers can publish duplicate logical events when they retry requests.

For example:

1. The producer calls `PutRecord`.
2. Kinesis accepts the record.
3. The response is lost because of a network interruption.
4. The producer retries.
5. Kinesis accepts another record.

The two records can have different sequence numbers but represent the same business event.

### Generate event IDs before publishing

Generate the event ID when the business event is created, not inside the retry loop.

```python
import json
import uuid

import boto3

kinesis = boto3.client("kinesis")


def publish_order_event(order: dict) -> dict:
    event = {
        "event_id": str(uuid.uuid4()),
        "event_type": "order.created",
        "aggregate_id": order["order_id"],
        "data": order,
    }

    response = kinesis.put_record(
        StreamName="orders-events",
        PartitionKey=order["order_id"],
        Data=json.dumps(event).encode("utf-8"),
    )

    return {
        "event_id": event["event_id"],
        "sequence_number": response["SequenceNumber"],
        "shard_id": response["ShardId"],
    }
```

If the producer retries the same logical operation, it must reuse the original event ID.

Generating a new UUID for every retry defeats consumer-side deduplication.

### PutRecords considerations

`PutRecords` supports batch publishing, but individual records can fail even when the overall API request succeeds.

Inspect the response for per-record failures.

```python
response = kinesis.put_records(
    StreamName="orders-events",
    Records=[
        {
            "Data": json.dumps(event).encode("utf-8"),
            "PartitionKey": event["aggregate_id"],
        }
        for event in events
    ],
)

for event, result in zip(events, response["Records"]):
    if "ErrorCode" in result:
        logger.error(
            "Kinesis record publish failed",
            extra={
                "event_id": event["event_id"],
                "error_code": result["ErrorCode"],
                "error_message": result.get("ErrorMessage"),
            },
        )
```

A production publisher should retry only failed records and preserve their original event IDs.

It should also use bounded retries, backoff, and monitoring for exhausted failures.

For stronger producer-side deduplication within a shard, evaluate `PutRecord` with an appropriate sequence number and `ExplicitHashKey` where applicable. These mechanisms do not provide general end-to-end business-event exactly-once delivery.

## Transactional Outbox Pattern

### Why the outbox pattern is needed

A backend service often needs to update its database and publish an event.

A naive implementation performs two independent operations:

```python
save_order_to_database(order)
publish_event_to_kinesis(event)
```

This creates a dual-write problem.

| Failure | Result |
|---|---|
| Database succeeds, Kinesis fails | Business state changes without an event |
| Kinesis succeeds, database fails | Event describes a change that did not commit |
| Kinesis accepts event, response is lost | Producer may publish a duplicate |

The transactional outbox pattern addresses the database-to-stream consistency problem.

### Architecture

```mermaid
flowchart TD
    A[REST API Request] --> B[Database Transaction]
    B --> C[Update Business Table]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[Kinesis Data Stream]
    G --> H[Consumer]
    H --> I[Idempotent Business Processing]
```

The application writes the business update and outbox event in one database transaction.

A separate publisher reads pending outbox records and publishes them to Kinesis.

Example schema:

```sql
CREATE TABLE outbox_events (
    event_id UUID PRIMARY KEY,
    aggregate_id VARCHAR(128) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

The publisher marks an event as published only after receiving a successful Kinesis response.

However, if Kinesis accepts the record and the publisher crashes before updating `published_at`, the event can be published again.

The stable `event_id` allows consumers to deduplicate it.

The outbox pattern therefore provides reliable event publication from a database transaction, but it does not eliminate duplicate delivery.

## External API and Side-Effect Idempotency

Consumers often call external services while processing Kinesis records.

Examples include:

- Payment gateways.
- Shipping providers.
- Notification services.
- Third-party REST APIs.
- Internal microservices.

A timeout does not prove that the remote operation failed.

The remote service may have completed the operation while the response was lost.

### Use downstream idempotency keys

When the downstream API supports idempotency keys, pass the original event ID.

```python
import requests


def create_payment(event: dict) -> dict:
    response = requests.post(
        "https://payments.internal/api/payments",
        json=event["data"],
        headers={
            "Idempotency-Key": event["event_id"],
        },
        timeout=(3.05, 15),
    )

    response.raise_for_status()
    return response.json()
```

The downstream service must actually enforce idempotency for this header to provide protection.

If the external API does not support idempotency:

- Maintain a durable operation state in the local database.
- Use a stable operation identifier.
- Reconcile uncertain outcomes before retrying.
- Avoid repeating irreversible operations automatically.
- Implement compensating actions where appropriate.

Do not assume that a successful HTTP client call is the only way to determine whether a remote operation occurred.

## Monitoring Duplicate Records and Processing Failures

Monitoring should identify both the symptoms and the underlying failure category.

### CloudWatch metrics

| Metric | Purpose | Diagnostic value |
|---|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by a `GetRecords` call | Identifies consumer lag |
| `ReadProvisionedThroughputExceeded` | Read throughput throttling | Detects read-side capacity issues |
| `WriteProvisionedThroughputExceeded` | Write throughput throttling | Detects producer-side capacity issues |
| `IncomingRecords` | Records entering the stream | Shows incoming record volume |
| `IncomingBytes` | Incoming data volume | Helps identify traffic changes |
| Lambda `Errors` | Failed Lambda invocations | Detects consumer execution failures |
| Lambda `Throttles` | Lambda invocation throttling | Identifies execution capacity constraints |
| Lambda `Duration` | Invocation duration | Detects processing slowdowns |
| Lambda `IteratorAge` | Age of records processed by the event source mapping | Indicates consumer lag |

Metric availability and dimensions depend on the stream monitoring configuration and consumer integration.

Kinesis metrics alone do not provide a reliable count of business-level duplicate events. Application-level metrics are required.

### Application-level metrics

Instrument the consumer with metrics such as:

| Metric | Description |
|---|---|
| `records_received_total` | Total records received |
| `records_processed_total` | Successfully processed records |
| `duplicate_events_total` | Events skipped by idempotency checks |
| `processing_failures_total` | Failed processing attempts |
| `retry_attempts_total` | Number of retry attempts |
| `retry_exhausted_total` | Records exceeding retry limits |
| `dlq_messages_total` | Records routed to failure storage |
| `processing_duration_seconds` | Time spent processing records |
| `checkpoint_failures_total` | Failed checkpoint operations |

Use bounded metric labels. Avoid using event IDs, order IDs, customer IDs, or sequence numbers as metric dimensions because they create high cardinality.

### Structured logging

Log enough information to trace a record across the producer, stream, consumer, and downstream services.

```python
logger.info(
    "Kinesis event processed",
    extra={
        "event_id": event["event_id"],
        "event_type": event["event_type"],
        "aggregate_id": event["aggregate_id"],
        "stream_name": stream_name,
        "shard_id": shard_id,
        "sequence_number": sequence_number,
        "processing_status": "SUCCESS",
    },
)
```

For failures, capture:

- Event ID.
- Event type.
- Stream and shard.
- Sequence number.
- Exception class.
- Retry attempt.
- Failure category.
- Downstream dependency.
- Correlation or trace ID.

Do not log full payloads by default. Payloads may contain sensitive business or personal information.

### Alerting recommendations

| Condition | Suggested response |
|---|---|
| Iterator age increases continuously | Investigate consumer throughput and downstream latency |
| Duplicate rate suddenly increases | Inspect producer retries and checkpoint behavior |
| Processing failure rate increases | Identify the dominant exception category |
| DLQ volume increases | Investigate permanent failures and retry exhaustion |
| Checkpoint failures occur | Inspect DynamoDB permissions, capacity, and connectivity for KCL |
| Lambda errors increase | Inspect function logs and event source mapping configuration |
| Downstream latency increases | Review database and API capacity |

Alerts should use sustained conditions and meaningful thresholds rather than triggering on every isolated failure.

## Security Considerations

Duplicate handling and failure storage introduce additional security concerns.

### Protect event payloads

- Avoid placing credentials or access tokens in event payloads.
- Apply least-privilege IAM policies to consumers and publishers.
- Encrypt Kinesis streams using the required KMS configuration.
- Encrypt SQS DLQs and other failure stores.
- Restrict access to replay tooling.
- Apply retention policies to failure records.
- Avoid exposing sensitive data through application logs.

### Protect idempotency storage

Processed-event tables can contain identifiers and business metadata.

Apply:

- Database authentication and authorization.
- Least-privilege access.
- Encryption at rest and in transit.
- Retention and archival policies.
- Monitoring for unexpected deletion or modification.
- Backup and recovery procedures.

A deduplication table must remain available for at least the period during which duplicate delivery or replay is possible.

Deleting idempotency records too early can allow old events to execute again.

## Scalability and Performance Considerations

### Idempotency storage growth

A processed-event table grows continuously if records are never removed.

A retention policy should reflect:

- Maximum Kinesis stream retention.
- Maximum consumer recovery period.
- DLQ retention.
- Replay requirements.
- Business audit requirements.
- Compliance requirements.

Do not delete deduplication records while events can still be replayed.

For high-volume systems, consider time partitioning, archival, and controlled cleanup jobs.

### Batch processing

Batching improves throughput by reducing invocation and network overhead.

However, large batches can increase:

- Processing duration.
- Memory usage.
- Retry cost.
- Duplicate replay volume.
- Failure isolation complexity.

Choose batch size based on measured processing latency and downstream capacity.

### Database connection management

High consumer concurrency can exhaust database connection limits.

Use:

- Connection pooling.
- Bounded worker concurrency.
- Transaction timeouts.
- Query optimization.
- Backpressure.
- Database capacity monitoring.

Do not increase Kinesis consumer parallelism without evaluating downstream database capacity.

### Backpressure

When downstream processing becomes slower than record ingestion, consumer lag increases.

A consumer should limit concurrency rather than creating unlimited concurrent database or API requests.

For example, use a bounded worker pool and a controlled queue.

```python
from concurrent.futures import ThreadPoolExecutor


def process_batch(events: list[dict]) -> None:
    with ThreadPoolExecutor(max_workers=8) as executor:
        list(executor.map(process_order_event, events))
```

This example bounds the number of concurrent operations, but it does not establish ordering between events.

For records that require strict ordering, process them sequentially or partition work by aggregate key while preserving order within each key.

## Disaster Recovery and Replay

A production recovery strategy should account for both stream retention and downstream state.

### Recovery scenarios

| Scenario | Recovery strategy |
|---|---|
| Consumer crashes | Restart and resume from the last checkpoint |
| Database outage | Retry after recovery; monitor consumer lag |
| Invalid records | Route to DLQ or quarantine storage |
| Consumer bug | Deploy a fix and replay affected records |
| Accidental checkpoint advancement | Recover from an independent retained copy or archive |
| Duplicate business events | Reconcile using event IDs and business state |
| Lost consumer state | Rebuild processing state from retained events when feasible |

### Retention and replay limitations

Kinesis retention determines how long records remain available for consumption.

A consumer cannot recover records from the original stream after they expire.

For long-term replay and audit requirements, consider:

- Extended Kinesis retention where appropriate.
- Amazon Data Firehose delivery to Amazon S3.
- S3-based event archives.
- Independent event replication.
- Versioned event schemas.
- Controlled replay applications.

Replay must preserve original event IDs and business ordering semantics.

### Safe replay procedure

1. Identify the affected stream, shard, and sequence range.
2. Determine whether the original records are still retained.
3. Identify the consumer deployment or processing defect.
4. Confirm the idempotency mechanism is operational.
5. Test replay with a small sample.
6. Apply rate limits to avoid overwhelming downstream dependencies.
7. Replay records in the required ordering sequence.
8. Monitor duplicates, failures, lag, and downstream state.
9. Reconcile business data after replay.
10. Record the recovery operation and its outcome.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming Kinesis guarantees exactly-once business processing | Consumer failures can cause replay | Design idempotent consumers |
| Using sequence numbers as business event IDs | Separate publications can represent the same logical event | Generate stable application event IDs |
| Checkpointing before processing | Can permanently skip unprocessed records | Checkpoint only after successful work |
| Updating the database before deduplication without a transaction | Retries can repeat business effects | Use atomic idempotency and business updates |
| Using Redis as the only durable deduplication store | Expiration or data loss can permit duplicates | Use durable transactional storage for critical operations |
| Retrying all exceptions | Permanent failures consume resources indefinitely | Classify errors and bound retries |
| Retrying an entire Lambda batch unnecessarily | Successful records can be processed again | Use partial batch failure reporting |
| Sending a record to a DLQ and assuming it is exactly once | DLQ publication can also be repeated | Preserve event IDs and make failure handling idempotent |
| Increasing parallelism without considering ordering | Business state can be applied out of order | Use aggregate keys and version checks |
| Deleting idempotency records too early | Old replayed events can execute again | Align retention with replay requirements |
| Replaying DLQ records without validation | Can repeat irreversible operations | Use controlled, audited replay |
| Ignoring producer-side retries | Duplicate logical events can enter the stream | Reuse stable event IDs across retries |

## Troubleshooting Runbook

Use this sequence when a Kinesis consumer reports duplicate records or processing failures.

### Identify the symptom

Determine whether the issue is:

- Duplicate delivery of the same Kinesis record.
- Duplicate logical business events with different sequence numbers.
- Repeated Lambda batch failures.
- A KCL worker repeatedly processing the same records.
- Consumer lag caused by downstream failures.
- Permanent failures preventing shard progress.

### Inspect consumer logs

Search logs using:

- Event ID.
- Sequence number.
- Shard ID.
- Aggregate ID.
- Correlation ID.
- Processing attempt.

Compare timestamps to determine whether the same record was delivered repeatedly or whether the producer published separate copies.

### Verify checkpoint behavior

For KCL:

- Inspect lease ownership and checkpoint state.
- Check worker restarts and lease reassignment.
- Review DynamoDB access and throttling.
- Confirm that checkpoint calls occur after successful processing.

For Lambda:

- Inspect event source mapping settings.
- Check invocation errors and retries.
- Verify partial batch failure configuration.
- Review maximum retry attempts and record age.
- Inspect failure destination configuration.

### Inspect downstream dependencies

Check:

- Database connectivity.
- Transaction rollback behavior.
- Connection pool exhaustion.
- Query latency.
- Database deadlocks.
- External API response codes.
- Downstream throttling.
- Network connectivity and DNS resolution.

### Validate idempotency

Confirm:

- Event IDs remain stable across producer retries.
- A unique constraint protects the processed-event table.
- Deduplication and business updates share a transaction.
- Idempotency records have not expired prematurely.
- External APIs receive stable idempotency keys where supported.

### Recover safely

- Fix the underlying failure.
- Confirm the consumer can process new records.
- Inspect and preserve failed records.
- Replay a small sample.
- Verify business state.
- Increase replay volume gradually.
- Monitor duplicate and failure metrics.

## Production Best Practices

- Assume every Kinesis record can be delivered more than once.
- Generate stable event IDs at the point where business events are created.
- Use database transactions for idempotency records and business updates.
- Keep checkpoint progression behind successful durable processing.
- Classify errors into transient and permanent categories.
- Use bounded retries with exponential backoff and jitter.
- Configure Lambda partial batch failure handling when appropriate.
- Use DLQs or quarantine storage for records that cannot be processed.
- Preserve original event metadata for troubleshooting and replay.
- Use aggregate versions when business state transitions require ordering.
- Apply backpressure to protect databases and downstream services.
- Monitor duplicate rates, retry exhaustion, processing latency, and consumer lag.
- Retain idempotency records for the full replay and recovery window.
- Test consumer crashes, network timeouts, duplicate delivery, and downstream outages before production deployment.

## Interview Questions and Answers

### Does Kinesis guarantee exactly-once processing?

No. Kinesis provides durable stream storage and ordered records within individual shards, but consumer processing can be repeated when failures occur before checkpoint progression. End-to-end business idempotency must be implemented by the application.

### Why can a record be processed twice even after the database transaction succeeds?

The database transaction and Kinesis checkpoint are separate operations. If the database commits but the consumer crashes before checkpointing, the record can be delivered again.

### How do you prevent duplicate database updates?

Use a stable event ID and a unique constraint in a processed-event table. Insert the event ID and execute the business update inside the same database transaction.

### Is the Kinesis sequence number a suitable idempotency key?

Not generally. It identifies a record within the stream, but separate producer publications of the same logical event can have different sequence numbers. Use an application-generated event ID.

### What happens when a KCL worker crashes?

Its lease can become available to another worker. The replacement worker resumes from the last persisted checkpoint. Records processed after that checkpoint may be replayed.

### How does Lambda partial batch failure handling reduce duplicate processing?

It allows a function to report failed records using their sequence numbers. The event source mapping can retry from the failure position rather than treating the entire batch as an undifferentiated failure. It does not eliminate duplicate delivery.

### When should a record be sent to a DLQ?

When it cannot be processed after the defined retry policy or is identified as a permanent failure that requires investigation or correction. The original event and source metadata should be preserved for controlled replay.

### Why is the transactional outbox pattern useful with Kinesis?

It atomically stores the business update and the event to be published in the same database transaction. A separate publisher sends pending events to Kinesis. Consumers still need idempotency because publication can be repeated.

### How do you handle a downstream API timeout?

Treat the outcome as uncertain. If the API supports idempotency keys, reuse the original event ID. Otherwise, reconcile the operation's state before retrying to avoid repeating irreversible side effects.

### How do you prevent events from being applied out of order?

Use partition keys that group related events, preserve processing order where required, and include aggregate versions. Apply conditional database updates to reject stale events.

## Key Takeaways

- Kinesis consumers must assume at-least-once processing and tolerate duplicate delivery.
- Stable application event IDs and transactional idempotency are the foundation of reliable consumers.
- Checkpoint only after durable processing; retries and checkpoint recovery can replay records.
- Use bounded retries, partial batch failure handling, and DLQs to isolate and recover from failures.
- Preserve business ordering with aggregate keys and version checks, and monitor duplicate rates alongside consumer lag.