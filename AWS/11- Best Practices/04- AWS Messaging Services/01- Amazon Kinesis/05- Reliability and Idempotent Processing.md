# 05- Reliability and Idempotent Processing

## Overview

Amazon Kinesis Data Streams provides durable event streaming, but it does not guarantee exactly-once business processing across producers, consumers, and downstream systems.

Records can be delivered or processed more than once because of:

- Producer retries after ambiguous network failures.
- Consumer restarts and checkpoint recovery.
- Lambda invocation retries.
- Application failures after committing business changes but before checkpointing.
- Shard reassignment and consumer recovery.
- Downstream service timeouts.
- Manual replay and disaster recovery operations.

A reliable Kinesis architecture must assume that duplicate processing is possible and design every critical processing stage accordingly.

The primary reliability objectives are:

- Prevent accepted events from being silently lost.
- Make repeated event delivery safe.
- Preserve required ordering guarantees.
- Recover consumers without losing processing progress.
- Isolate malformed and permanently failing records.
- Support controlled replay and disaster recovery.
- Make failures observable and operationally recoverable.

The most important design principle is:

**Use at-least-once processing with idempotent business operations rather than assuming exactly-once delivery.**

## Understand Kinesis Delivery and Processing Guarantees

Kinesis provides durable record storage and shard-level ordering, but application-level processing guarantees depend on the producer and consumer implementation.

### Record Durability

After Kinesis successfully accepts a record, it stores the record according to the stream's retention configuration.

Consumers can retrieve records using shard iterators or supported consumer integrations.

Record durability does not mean that a downstream database transaction, API call, or business operation has completed successfully.

For example:

```text
Producer
   |
   v
Kinesis accepts event
   |
   v
Consumer retrieves event
   |
   v
Consumer crashes before database commit
```

The event remains available in Kinesis, subject to retention, and can be processed again.

### At-Least-Once Processing

At-least-once processing means that an event is processed one or more times until the application successfully advances its processing progress.

Duplicates can occur when a consumer completes a business operation but fails before recording its checkpoint.

Example:

```text
1. Consumer reads Event A.
2. Consumer updates PostgreSQL successfully.
3. Consumer crashes before checkpointing.
4. Consumer restarts.
5. Consumer reads Event A again.
6. PostgreSQL update executes again.
```

Without idempotency, this can produce incorrect business results.

### Ordering Guarantees

Kinesis preserves ordering for records with the same partition key within a shard.

It does not provide global ordering across shards.

Application-level concurrency can also change the order in which downstream operations complete.

| Guarantee | Behavior |
|---|---|
| Record storage | Durable according to stream retention and service guarantees |
| Shard ordering | Records are ordered within a shard |
| Global ordering | Not guaranteed |
| Consumer processing | May happen more than once |
| Exactly-once business effects | Must be implemented at the application or downstream system level |
| Replay | Possible while records remain retained or through an archived copy |

## Understand Where Duplicate Events Originate

Duplicate processing is not necessarily a Kinesis defect. It is a normal consequence of distributed systems, retries, and recovery.

### Producer Retry Duplicates

A producer publishes an event and experiences a network timeout.

The request may have reached Kinesis successfully even though the producer did not receive the response.

The producer retries the request, potentially creating a second record.

```mermaid
sequenceDiagram
    participant P as Producer
    participant K as Kinesis

    P->>K: PutRecord(Event A)
    K->>K: Accept Event A
    Note over K,P: Response lost due to network failure
    P->>K: Retry Event A
    K->>K: Accept duplicate Event A
    K-->>P: Success
```

The producer cannot always determine whether a timed-out request was accepted.

Use a stable application-generated event ID so consumers can identify repeated business events.

### Consumer Recovery Duplicates

A consumer may successfully process a record but fail before checkpointing.

On recovery, it reads the same record again.

This is expected in checkpoint-based processing systems.

### Downstream Timeout Duplicates

A consumer calls an external API.

The external service completes the operation, but the response is lost.

The consumer cannot determine whether the operation succeeded and may retry it.

Use an idempotency key when the downstream service supports one.

### Manual Replay Duplicates

Operators may intentionally replay records to recover from processing failures or rebuild a projection.

Replay can produce duplicate business events unless the destination supports idempotent writes or the replay process uses a separate target.

## Design Stable Event Identifiers

Every business event should have a stable identifier that remains unchanged across producer retries and consumer reprocessing.

A useful event envelope includes:

```json
{
  "event_id": "evt-7f2c91a4",
  "event_type": "payment.completed",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "aggregate_id": "payment-12345",
  "correlation_id": "req-89ab12",
  "payload": {
    "payment_id": "payment-12345",
    "amount": 2500,
    "currency": "INR"
  }
}
```

Important fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable identifier used for deduplication |
| `event_type` | Identifies the business event |
| `schema_version` | Supports event schema evolution |
| `occurred_at` | Records when the business event occurred |
| `aggregate_id` | Identifies the business entity |
| `correlation_id` | Connects related operations across services |
| `payload` | Contains business event data |

Generate the event ID once when the business event is created.

Do not generate a new event ID for every publishing retry.

### Generate Event IDs in Python

```python
from uuid import uuid4


def create_event(
    event_type: str,
    aggregate_id: str,
    payload: dict,
) -> dict:
    return {
        "event_id": str(uuid4()),
        "event_type": event_type,
        "schema_version": 1,
        "aggregate_id": aggregate_id,
        "payload": payload,
    }
```

The event should be persisted with its ID before publishing when reliable delivery is required.

## Implement Idempotent Consumer Processing

Idempotency ensures that processing the same event multiple times produces the same business outcome as processing it once.

It is one of the most important reliability mechanisms in event-driven backend systems.

### Database-Level Deduplication

For PostgreSQL-backed consumers, store processed event IDs in a table with a unique constraint.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The primary key prevents the same event ID from being recorded more than once.

However, recording the event ID and applying the business operation must happen within the same database transaction.

### Django Implementation

```python
from django.db import IntegrityError, transaction
from django.utils import timezone

from payments.models import Payment
from events.models import ProcessedEvent


def process_payment_completed(event: dict) -> bool:
    event_id = event["event_id"]
    payload = event["payload"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
                event_type=event["event_type"],
                processed_at=timezone.now(),
            )
        except IntegrityError:
            return False

        payment = (
            Payment.objects
            .select_for_update()
            .get(id=payload["payment_id"])
        )

        payment.status = Payment.Status.COMPLETED
        payment.save(update_fields=["status"])

    return True
```

This implementation relies on:

- A unique constraint on `ProcessedEvent.event_id`.
- Both writes using the same database transaction.
- A consistent database connection and transaction boundary.
- A business operation that is safe to execute under the chosen event-ordering rules.

If the business operation fails, the transaction rolls back, including the processed-event insertion.

If the event was already committed, the unique constraint prevents the business operation from running again.

In production, distinguish duplicate events from database failures. Do not treat every `IntegrityError` as a duplicate without verifying that the violated constraint is the event ID constraint.

### PostgreSQL Atomic Insert Pattern

An explicit PostgreSQL conflict-handling statement can simplify deduplication.

```sql
INSERT INTO processed_events (
    event_id,
    event_type
)
VALUES (
    %(event_id)s,
    %(event_type)s
)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;
```

If the statement returns an event ID, the current transaction acquired the right to process that event.

If no row is returned, the event has already been processed.

The business update must execute in the same transaction:

```text
BEGIN;

INSERT processed event
    ON CONFLICT DO NOTHING
    RETURNING event_id;

If an event ID was returned:
    Apply business update.

COMMIT;
```

This pattern is generally preferable to performing a separate read followed by an insert because the unique constraint provides atomic concurrency protection.

### Redis-Based Deduplication

Redis can also be used for short-lived deduplication.

```python
def claim_event(redis_client, event_id: str) -> bool:
    result = redis_client.set(
        f"processed-event:{event_id}",
        "1",
        nx=True,
        ex=86400,
    )

    return result is True
```

`NX` ensures that the key is created only if it does not already exist.

However, Redis-only deduplication has important limitations:

- Keys expire.
- Redis data can be lost depending on persistence and failover configuration.
- A crash after claiming an event but before completing the business operation can suppress a legitimate retry.
- Redis and PostgreSQL cannot participate in one ordinary atomic transaction.

For critical business operations, database-level deduplication is generally safer when the business state is also stored in that database.

Redis is more suitable for short-lived suppression, caching, or workloads where its failure semantics are acceptable.

## Understand the Transaction and Checkpoint Boundary

The relationship between business transactions and consumer checkpoints is fundamental to reliability.

A checkpoint indicates that a consumer has completed processing through a particular position in a shard.

The safe processing sequence is:

1. Retrieve records from Kinesis.
2. Validate the event.
3. Begin a database transaction.
4. Deduplicate the event.
5. Apply the business operation.
6. Commit the database transaction.
7. Advance the consumer checkpoint.

```mermaid
sequenceDiagram
    participant K as Kinesis
    participant C as Consumer
    participant D as PostgreSQL
    participant P as Checkpoint Store

    C->>K: Retrieve records
    K-->>C: Event A
    C->>D: Begin transaction
    C->>D: Insert event ID
    C->>D: Apply business update
    C->>D: Commit transaction
    D-->>C: Commit successful
    C->>P: Save checkpoint
    P-->>C: Checkpoint successful
```

There is no ordinary atomic transaction spanning PostgreSQL and Kinesis checkpoint storage.

Therefore, two failure scenarios must be handled.

| Failure point | Result | Recovery behavior |
|---|---|---|
| Before database commit | Business transaction rolls back | Event is processed again |
| After database commit, before checkpoint | Business operation succeeded | Event may be processed again |
| After checkpoint | Processing progress is recorded | Consumer continues from the next position |

The second scenario is why idempotency is mandatory.

Never advance a checkpoint before the corresponding business operation has durably completed.

## Implement the Transactional Outbox Pattern

A common reliability problem occurs when a backend service updates its database and publishes an event to Kinesis.

These are two independent operations.

Consider:

```text
1. Django updates PostgreSQL.
2. Django publishes an event to Kinesis.
3. Publishing fails.
```

The business transaction succeeds, but downstream services never receive the event.

The reverse order is also problematic:

```text
1. Django publishes an event to Kinesis.
2. PostgreSQL transaction fails.
```

Downstream services receive an event describing a business change that never committed.

The transactional outbox pattern solves this dual-write problem.

### Architecture

Store the business update and event record in the same database transaction.

A separate publisher reads pending outbox records and publishes them to Kinesis.

```mermaid
flowchart TD
    A[REST API Request] --> B[Django Service]
    B --> C[PostgreSQL Transaction]
    C --> D[Business Table]
    C --> E[Outbox Table]

    E --> F[Outbox Publisher]
    F --> G[Kinesis Data Stream]
    G --> H[Downstream Consumer]
    H --> I[Idempotent Processing]
```

### Create an Outbox Table

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished
ON outbox_events (created_at)
WHERE published_at IS NULL;
```

### Save Business Data and Event Atomically

```python
from uuid import uuid4

from django.db import transaction

from orders.models import Order
from events.models import OutboxEvent


def create_order(data: dict) -> Order:
    with transaction.atomic():
        order = Order.objects.create(
            customer_id=data["customer_id"],
            total_amount=data["total_amount"],
            status="created",
        )

        OutboxEvent.objects.create(
            id=uuid4(),
            aggregate_id=str(order.id),
            event_type="order.created",
            payload={
                "order_id": str(order.id),
                "customer_id": str(order.customer_id),
                "total_amount": str(order.total_amount),
            },
        )

    return order
```

Both the order and its outbox event commit together.

If the transaction fails, neither is persisted.

### Publish Pending Events

The publisher retrieves unpublished events and sends them to Kinesis.

After successful publication, it marks the outbox record as published.

A publisher must account for this failure scenario:

```text
1. Publisher sends event to Kinesis.
2. Kinesis accepts event.
3. Publisher crashes before updating published_at.
4. Publisher restarts.
5. The same outbox event is published again.
```

This can produce duplicate records.

The outbox event ID must remain stable across publishing attempts, and consumers must deduplicate using that ID.

### Handle Multiple Publisher Workers

Multiple publisher instances must not claim the same outbox records simultaneously.

PostgreSQL supports `FOR UPDATE SKIP LOCKED` for this purpose.

```sql
BEGIN;

SELECT *
FROM outbox_events
WHERE published_at IS NULL
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 100;

COMMIT;
```

In an actual publisher implementation, keep the transaction and row locks around the claim operation, persist a lease or claim state if publishing occurs outside the transaction, and release or expire claims after failures.

Avoid holding database row locks while performing slow network requests to Kinesis.

For higher-volume systems, consider a dedicated outbox dispatcher with explicit claim leases, retry scheduling, and stale-claim recovery.

## Handle Poison Records and Permanent Failures

A poison record is an event that repeatedly fails processing because of malformed data, unsupported schema versions, invalid business state, or another permanent error.

Repeatedly retrying poison records can block progress and increase consumer lag.

### Classify Processing Errors

| Error category | Example | Recommended handling |
|---|---|---|
| Transient infrastructure error | Database connection timeout | Retry with backoff |
| Throttling | Downstream API rate limit | Retry with backoff and rate limiting |
| Invalid event | Missing required field | Quarantine |
| Unsupported schema | Unknown event version | Quarantine or route to compatible processor |
| Permanent business rejection | Invalid state transition | Apply explicit business policy |
| Authorization failure | Missing IAM permission | Stop or alert; do not retry indefinitely |

### Use a Quarantine Destination

A quarantine destination stores records that cannot be processed automatically.

Possible destinations include:

- Amazon S3.
- A separate Kinesis stream.
- Amazon SQS.
- A dedicated database table.

Store enough information to diagnose and replay the failure:

```json
{
  "event_id": "evt-7f2c91a4",
  "event_type": "payment.completed",
  "failure_reason": "Unsupported schema version",
  "source_stream": "payments-events",
  "shard_id": "shardId-000000000001",
  "sequence_number": "496...",
  "failed_at": "2026-11-26T10:35:00Z",
  "retry_count": 3,
  "original_payload": {
    "schema_version": 99
  }
}
```

Protect quarantined payloads because they may contain sensitive business data.

### Decide When to Advance the Checkpoint

Checkpointing past a failed record means the consumer will not automatically revisit that record from its normal position.

Only advance after one of the following:

- Processing completed successfully.
- The record was durably quarantined and the operational policy explicitly allows progress.
- A documented business rule intentionally rejects the event.

Never silently discard records to maintain throughput.

For ordered workflows, quarantining one record and continuing may affect later business operations. Define whether subsequent records can safely proceed.

## Implement Reliable Lambda Consumers

AWS Lambda can consume Kinesis records through an event source mapping.

The event source mapping polls the stream and invokes the function with batches of records.

Reliability depends on batch configuration, retry behavior, checkpointing, and failure reporting.

### Understand Batch Failure Behavior

By default, a failed batch can be retried.

This can cause successful records in the same batch to be processed again.

Configure partial batch failure reporting when the function can identify individual failed records.

The event source mapping must use the `ReportBatchItemFailures` response type.

### Lambda Partial Batch Response

A Python Lambda handler can report the sequence numbers of failed records.

```python
import base64
import json


def lambda_handler(event, context):
    batch_item_failures = []

    for record in event["Records"]:
        sequence_number = record["kinesis"]["sequenceNumber"]

        try:
            payload = json.loads(
                base64.b64decode(
                    record["kinesis"]["data"]
                )
            )

            process_event(payload)

        except Exception:
            batch_item_failures.append(
                {
                    "itemIdentifier": sequence_number
                }
            )

    return {
        "batchItemFailures": batch_item_failures
    }
```

The `process_event` function must implement idempotency.

Important considerations:

- Configure `FunctionResponseTypes` with `ReportBatchItemFailures`.
- Use sequence numbers as the failure identifiers for Kinesis records.
- Understand the effect of partial batch failures on checkpoint progression.
- Configure retry and record-age policies deliberately.
- Avoid processing records concurrently when ordering is required.
- Configure a destination or other recovery mechanism for discarded records where appropriate.

For strict ordering, be particularly careful when multiple records from a shard are processed concurrently. A later record must not be treated as successfully processed while an earlier record remains unresolved if that would violate the business ordering contract.

## Preserve Business Ordering During Recovery

Idempotency prevents duplicate effects, but it does not automatically prevent out-of-order business updates.

Consider two events for the same account:

```text
Event A: Account balance becomes 500
Event B: Account balance becomes 300
```

If Event B is applied before Event A, the final state may be incorrect.

Use an explicit ordering strategy when business correctness depends on event sequence.

### Strategies for Ordering

| Strategy | Description | Suitable use |
|---|---|---|
| Partition by aggregate ID | Keep related entity events on the same shard | Entity-level ordering |
| Sequential shard processing | Process records in shard order | Strict shard ordering |
| Entity version numbers | Reject stale updates | State synchronization |
| Optimistic locking | Prevent conflicting updates | Concurrent database updates |
| Sequence-aware processing | Validate expected event progression | Financial or stateful workflows |

### Use Entity Versions

Include a monotonically increasing version in events.

```json
{
  "event_id": "evt-2001",
  "event_type": "account.updated",
  "aggregate_id": "account-123",
  "aggregate_version": 42,
  "payload": {
    "balance": 300
  }
}
```

The consumer can reject or defer stale updates.

For example, a database update can apply only when the incoming version is newer than the stored version.

```sql
UPDATE accounts
SET
    balance = %(balance)s,
    version = %(version)s
WHERE id = %(account_id)s
  AND version < %(version)s;
```

This protects against stale updates but does not replace event deduplication.

For workflows where every intermediate event must be processed, simply rejecting older versions is insufficient. The application must detect missing versions and recover the missing events.

## Manage Replay and Recovery

Replay is essential for correcting bugs, rebuilding projections, and recovering from downstream failures.

Kinesis retention determines how far back consumers can retrieve records directly from the stream.

A replay strategy should be designed before production deployment.

### Replay Strategies

| Strategy | Description | Use case |
|---|---|---|
| Reset consumer checkpoint | Reprocess retained records | Recover from consumer defects |
| New consumer application | Build a separate projection | Rebuild downstream state |
| Archived event replay | Read events stored in S3 | Replay beyond stream retention |
| Quarantine replay | Reprocess failed events | Recover permanently failed records after remediation |
| Controlled event republishing | Publish selected events again | Targeted recovery or migration |

### Replay Safely

Before replaying records:

1. Identify the affected time range or sequence range.
2. Determine whether the target database already contains processed events.
3. Confirm event IDs remain stable.
4. Verify idempotency constraints.
5. Decide whether replay should update existing projections or use a separate target.
6. Estimate replay throughput and downstream capacity.
7. Monitor duplicates, processing lag, and error rates.

Avoid replaying historical records into a production system without a defined idempotency and ordering strategy.

### Retention and Disaster Recovery

Kinesis retention should reflect the maximum expected recovery window.

For longer-term recovery, archive events to durable storage such as Amazon S3.

A common architecture is:

```mermaid
flowchart TD
    A[Producer] --> B[Kinesis Data Stream]
    B --> C[Live Consumer]
    B --> D[Archive Pipeline]
    D --> E[Amazon S3]

    C --> F[Operational Database]

    E --> G[Replay Job]
    G --> H[Recovery Consumer]
    H --> I[Rebuilt Database or Projection]
```

The archive pipeline should be monitored independently. Do not assume that configuring a consumer automatically guarantees a complete and durable archive.

Document:

- Stream retention.
- Archive format and partitioning.
- Recovery point objectives.
- Recovery time objectives.
- Replay permissions.
- Replay throttling.
- Data encryption and retention policies.

## Secure Reliable Processing

Reliability mechanisms must not weaken data security.

### IAM Permissions

Apply least-privilege permissions to each component.

| Component | Typical permissions |
|---|---|
| Producer | `kinesis:PutRecord`, `kinesis:PutRecords`, as required |
| Consumer | Read and stream-description permissions required by its consumption model |
| Enhanced fan-out consumer | Relevant consumer registration and subscription permissions |
| Archive pipeline | Required Kinesis read and S3 write permissions |
| Replay job | Required S3 read and destination stream write permissions |
| KCL application | Stream access and permissions for its coordination store |

Use separate IAM roles for producers, consumers, archive jobs, and replay processes.

### Protect Event Data

Consider:

- Kinesis encryption at rest.
- TLS for data in transit.
- S3 encryption for archived events.
- Restricted access to quarantine destinations.
- Sensitive-field minimization.
- Retention and deletion requirements.
- Audit logging for administrative operations.
- Secure handling of credentials and encryption keys.

Avoid logging full event payloads when they contain credentials, personal data, payment information, or other sensitive fields.

## Monitor Reliability and Idempotency

Reliability must be measurable.

A system can appear healthy at the stream level while silently accumulating duplicate events or quarantined records.

### Important Metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Detect consumer lag |
| `WriteProvisionedThroughputExceeded` | Detect write throttling |
| `ReadProvisionedThroughputExceeded` | Detect read throttling |
| Producer publish failures | Detect ingestion problems |
| Producer retry count | Detect unstable publishing |
| Consumer processing failures | Detect application errors |
| Duplicate event count | Measure repeated delivery |
| Quarantine count | Track permanently failed events |
| Checkpoint age | Identify stalled progress |
| End-to-end processing latency | Measure business event delay |
| Outbox backlog | Detect publisher delays |
| Oldest unpublished outbox age | Detect prolonged event delivery failures |

CloudWatch metric availability depends on the stream mode and consumer implementation. Application-level metrics should supplement AWS service metrics.

### Track Idempotency Outcomes

A useful consumer metric distinguishes:

- Newly processed events.
- Duplicate events ignored.
- Transient failures.
- Permanent failures.
- Events quarantined.
- Events successfully replayed.

For example:

```text
consumer_events_total{status="processed"}
consumer_events_total{status="duplicate"}
consumer_events_total{status="retryable_failure"}
consumer_events_total{status="quarantined"}
```

Use low-cardinality metric labels. Do not use event IDs, customer IDs, or sequence numbers as metric labels.

These identifiers belong in structured logs and traces.

### Define Operational Alerts

Recommended alerts include:

- Consumer lag remains above the service-level threshold.
- Outbox backlog continues growing.
- Oldest unpublished outbox event exceeds the delivery objective.
- Quarantine count increases unexpectedly.
- Consumer retry rate exceeds the normal baseline.
- Duplicate processing rate changes significantly.
- Checkpoints stop advancing.
- Archive delivery falls behind the required recovery point.

Alert thresholds should reflect actual business requirements rather than arbitrary universal values.

## Common Reliability Mistakes

| Mistake | Why it is dangerous | Recommended approach |
|---|---|---|
| Assuming Kinesis provides exactly-once business processing | Duplicate processing remains possible | Implement application-level idempotency |
| Generating a new event ID on every retry | Duplicate events cannot be correlated reliably | Persist and reuse stable event IDs |
| Checkpointing before database commit | Events can be lost after a crash | Commit business changes before checkpointing |
| Deduplicating only in application memory | Restart loses deduplication state | Use durable unique constraints |
| Using Redis as the only critical deduplication store | Expiration or data loss can permit duplicates | Prefer transactional database deduplication |
| Updating business state outside the deduplication transaction | Partial success can corrupt state | Use one database transaction |
| Retrying poison records indefinitely | Consumer progress can stop | Quarantine permanent failures |
| Publishing events directly after a database commit | Process failure can lose events | Use a transactional outbox |
| Ignoring ordering during parallel processing | Later events can overwrite newer state incorrectly | Use sequential or version-aware processing |
| Replaying records without capacity planning | Recovery can overload downstream systems | Throttle and monitor replay workloads |

## Key Takeaways

- Kinesis supports durable event streaming, but duplicate processing is possible; design consumers around at-least-once processing.
- Use stable event IDs and durable database uniqueness constraints to make business operations idempotent.
- Commit business transactions before advancing consumer checkpoints, and expect replay after failures.
- Use the transactional outbox pattern to prevent lost events when database updates and Kinesis publishing must remain consistent.
- Design explicit strategies for poison records, ordering, replay, monitoring, and disaster recovery rather than relying on retries alone.