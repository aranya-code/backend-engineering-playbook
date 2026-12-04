# 03- Producer and Consumer Best Practices

## Overview

Amazon Kinesis Data Streams enables applications to publish and consume streaming records with low latency. Production reliability depends on how producers publish records, how consumers retrieve and process them, and how both sides handle retries, ordering, throughput limits, and failures.

A robust Kinesis implementation must account for:

- Reliable record publication.
- Partition-key selection and distribution.
- Efficient batching and API usage.
- Consumer checkpoint management.
- Duplicate processing and idempotency.
- Shard-aware concurrency.
- Backpressure and downstream protection.
- Monitoring, security, and operational recovery.

This document covers practical producer and consumer engineering patterns for Python services, microservices, containerized workers, and AWS-based streaming architectures.

## Producer and Consumer Architecture

A typical Kinesis pipeline separates event publication from asynchronous processing.

```mermaid
flowchart TD
    A[REST API / Backend Service] --> B[Event Publisher]
    B --> C[Kinesis Data Stream]
    C --> D[Shard 1]
    C --> E[Shard 2]
    C --> F[Shard 3]
    D --> G[Consumer Application]
    E --> G
    F --> G
    G --> H[Processing Workers]
    H --> I[PostgreSQL / Redis / External APIs]
    G --> J[Checkpoint Management]
    G --> K[CloudWatch Metrics]
```

The producer is responsible for publishing valid events and handling ingestion failures. The consumer is responsible for reading records, processing them safely, and advancing checkpoints only when processing is complete.

These responsibilities should be designed independently so that producer traffic spikes do not directly destabilize downstream systems.

## Producer Best Practices

### Design Stable Event Contracts

A Kinesis record should contain a well-defined event rather than an arbitrary application object.

A production event should generally include:

- Stable event ID.
- Event type.
- Schema version.
- Event creation timestamp.
- Business entity identifier.
- Correlation or trace identifier.
- Event payload.

Example:

```json
{
  "event_id": "evt_01JXYZ123",
  "event_type": "order.payment_completed",
  "event_version": "1.0",
  "occurred_at": "2026-11-26T10:30:00Z",
  "correlation_id": "req_01JXYZ456",
  "data": {
    "order_id": "order-10001",
    "customer_id": "customer-123",
    "amount": 2499.00,
    "currency": "INR"
  }
}
```

Use an explicit schema contract to prevent producer and consumer deployments from becoming tightly coupled.

Recommended practices:

- Version event schemas.
- Prefer additive schema changes.
- Define required and optional fields.
- Validate records before publication.
- Use UTC timestamps.
- Avoid embedding credentials or unnecessary personal information.
- Keep payloads small and bounded.
- Define compatibility expectations between producer and consumer versions.

### Use Meaningful Partition Keys

The partition key determines which shard receives a record.

Select it according to the required ordering boundary and expected traffic distribution.

| Partition key | Appropriate workload |
|---|---|
| `customer_id` | Customer-scoped event ordering |
| `order_id` | Order lifecycle events |
| `account_id` | Account-level transactions |
| `device_id` | Device telemetry |
| Random identifier | Independent events without entity ordering requirements |

A stable entity-based key is appropriate when related events must be processed in order.

Avoid static keys such as `events` or `default`. They concentrate traffic on a single shard and can cause throttling even when the stream has unused aggregate capacity.

For high-volume entities, evaluate composite keys or controlled key salting. These approaches can distribute traffic but change the ordering boundary.

Refer to `01- Partition Key Design Best Practices.md` for detailed partition-key design guidance.

### Validate Records Before Publishing

Invalid records should be rejected before they enter the stream.

Validation should cover:

- Required fields.
- Data types.
- Schema version.
- Payload size.
- Partition-key availability.
- Business invariants that can be checked at publication time.

Example using Pydantic:

```python
from datetime import datetime
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class PaymentCompletedEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str = Field(min_length=1, max_length=128)
    event_type: Literal["order.payment_completed"]
    event_version: Literal["1.0"]
    occurred_at: datetime
    order_id: str = Field(min_length=1)
    customer_id: str = Field(min_length=1)
    amount: Decimal = Field(gt=0)
    currency: str = Field(min_length=3, max_length=3)
```

Validation should happen before serialization and publication. Keep schema validation separate from business processing so that consumers can independently enforce their own trust boundaries.

### Use PutRecords for High-Volume Publishing

`PutRecord` publishes one record per request. `PutRecords` publishes multiple records in a single request.

Use batching when:

- Event volume is high.
- Request overhead is significant.
- Small publication delays are acceptable.
- Records can be grouped without violating application requirements.

`PutRecords` supports up to 500 records per request, subject to API payload limits.

Important behavior:

- A successful API response does not mean every record succeeded.
- Each record has an individual result.
- Failed records must be identified and retried.
- Failed records may be returned in the response independently of successful records.

Example:

```python
import json
import logging
import random
import time

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

kinesis = boto3.client(
    "kinesis",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
    ),
)


def publish_batch(
    stream_name: str,
    records: list[dict],
    max_attempts: int = 5,
) -> None:
    pending = records

    for attempt in range(max_attempts):
        if not pending:
            return

        response = kinesis.put_records(
            StreamName=stream_name,
            Records=[
                {
                    "PartitionKey": record["partition_key"],
                    "Data": json.dumps(
                        record["payload"]
                    ).encode("utf-8"),
                }
                for record in pending
            ],
        )

        failed = [
            record
            for record, result in zip(
                pending,
                response["Records"],
                strict=True,
            )
            if "ErrorCode" in result
        ]

        if not failed:
            return

        pending = failed

        if attempt < max_attempts - 1:
            delay = min(2 ** attempt, 16)
            time.sleep(random.uniform(0, delay))

    logger.error(
        "Kinesis batch publication failed",
        extra={
            "stream_name": stream_name,
            "failed_count": len(pending),
        },
    )

    raise RuntimeError(
        f"Unable to publish {len(pending)} records"
    )
```

Production considerations:

- Validate each record before adding it to a batch.
- Respect record-count and payload-size limits.
- Inspect every result entry.
- Retry only failed records.
- Preserve original partition keys during retries.
- Use bounded exponential backoff with jitter.
- Monitor failed record counts.
- Avoid logging complete event payloads.

A network timeout can leave the producer uncertain about whether a request was accepted. Retrying an ambiguously completed operation can create duplicate logical events. Use stable event IDs and consumer-side deduplication.

### Use Explicit Retry Policies

Producer retries should distinguish transient failures from permanent failures.

| Failure category | Recommended behavior |
|---|---|
| Throttling | Retry with exponential backoff and jitter |
| Temporary service failure | Retry within a bounded policy |
| Network timeout | Retry carefully; publication outcome may be ambiguous |
| Invalid partition key | Reject and correct the input |
| Invalid payload | Reject and route to an application-level error workflow |
| Authorization failure | Fix IAM or resource policy; do not retry indefinitely |

Avoid immediate retry loops. They increase pressure on an already constrained service.

### Apply Producer-Side Batching Carefully

Batching improves request efficiency, but it introduces a latency trade-off.

Use bounded batching based on:

- Maximum batch record count.
- Maximum aggregate payload size.
- Maximum batch wait time.
- Application latency requirements.

For example, a producer may flush when either a record-count threshold or a short time threshold is reached.

Never allow an unbounded in-memory batch. A sustained publishing failure could otherwise cause memory growth and process instability.

### Use the Transactional Outbox Pattern

When a backend service updates a database and publishes a corresponding Kinesis event, a dual-write problem exists.

For example:

1. PostgreSQL commits an order payment.
2. The application attempts to publish `order.payment_completed`.
3. The database transaction succeeds, but the Kinesis request fails.

The business state and event stream are now inconsistent.

A transactional outbox solves this by storing the event in the same database transaction as the business update.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant K as Kinesis

    API->>DB: Begin transaction
    API->>DB: Update order
    API->>DB: Insert outbox event
    API->>DB: Commit
    O->>DB: Read unpublished events
    O->>K: Publish event
    K-->>O: Publication result
    O->>DB: Mark event published
```

The publisher should:

- Read unpublished records in bounded batches.
- Publish events to Kinesis.
- Mark successful publications.
- Retry transient failures.
- Preserve event identifiers.
- Handle ambiguous publication outcomes.
- Avoid holding database transactions open during network calls.

A crash after Kinesis accepts a record but before the outbox row is marked published can result in duplicate publication. The consumer must therefore be idempotent.

## Consumer Best Practices

### Choose the Appropriate Consumer Model

Kinesis supports multiple consumption approaches.

| Consumer model | Characteristics | Appropriate use |
|---|---|---|
| AWS Lambda event source mapping | Managed polling and invocation | Event-driven serverless processing |
| KCL | Shard coordination and checkpoint management | Distributed, shard-aware applications |
| AWS SDK with `GetRecords` | Direct shard iterator management | Custom consumer implementations |
| Enhanced fan-out | Dedicated read throughput per registered consumer | Multiple high-throughput consumers |

Prefer managed consumer coordination when the application does not need to implement shard ownership and checkpoint management itself.

Use direct SDK consumption when the additional control justifies the operational responsibility.

### Understand the Consumer Lifecycle

A consumer retrieves records from shards, processes them, and advances its position.

```mermaid
flowchart TD
    A[Discover Shards] --> B[Acquire Shard]
    B --> C[Create or Resume Iterator]
    C --> D[Read Records]
    D --> E[Validate Records]
    E --> F[Process Records]
    F --> G{Processing Successful?}
    G -->|Yes| H[Checkpoint Progress]
    G -->|No| I[Retry or Apply Failure Policy]
    I --> D
    H --> D
```

The exact lifecycle depends on the consumer implementation.

With KCL, shard coordination and checkpoint management are handled through the library. With direct SDK consumption, the application must manage iterators, shard transitions, checkpoint persistence, and recovery behavior.

### Checkpoint Only After Successful Processing

A checkpoint records the consumer's progress through a shard.

Checkpointing too early can cause data loss from the application's perspective.

Correct sequence:

1. Read records.
2. Validate records.
3. Process records.
4. Commit business changes.
5. Checkpoint successful progress.

For database-backed processing, checkpoint only after the business transaction has committed.

If the consumer crashes after committing the database transaction but before checkpointing, records can be processed again. This is why idempotency is essential.

Do not assume Kinesis provides exactly-once business processing. Consumer recovery and checkpointing can result in duplicate processing.

### Implement Idempotent Consumers

A consumer must tolerate repeated delivery or replay.

Use a stable event identifier and enforce uniqueness in the database.

Example:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business operation should be committed in the same transaction.

Example using Django:

```python
from django.db import IntegrityError, transaction
from django.utils import timezone

from app.models import Order, ProcessedEvent


def process_order_event(event: dict) -> bool:
    event_id = event["event_id"]
    order_id = event["data"]["order_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
                processed_at=timezone.now(),
            )
        except IntegrityError:
            return False

        order = Order.objects.select_for_update().get(
            external_id=order_id
        )

        order.status = "payment_completed"
        order.save(update_fields=["status"])

    return True
```

The database uniqueness constraint protects against concurrent duplicate processing. Ensure the idempotency record and business update share the same transaction.

For external API calls, use the external service's idempotency mechanism where available. A local database transaction cannot make an arbitrary remote side effect atomic.

### Preserve Ordering Where Required

Kinesis provides ordering within a shard. The consumer must preserve that ordering through its processing pipeline when business correctness depends on it.

Recommended practices:

- Process records sequentially within an ordering boundary.
- Avoid uncontrolled parallel processing of records from the same shard.
- Use stable partition keys for related entities.
- Use sequence numbers to identify record positions.
- Use domain-level version checks for critical state transitions.
- Coordinate asynchronous downstream operations.

A consumer that reads records sequentially but dispatches every record to independent asynchronous tasks can still complete business operations out of order.

### Use Bounded Concurrency

Concurrency improves throughput but can overload downstream services.

Use bounded worker pools and explicit limits.

Example:

```python
from concurrent.futures import ThreadPoolExecutor


class RecordProcessor:
    def __init__(self, max_workers: int = 8):
        self.executor = ThreadPoolExecutor(
            max_workers=max_workers
        )

    def submit(self, record: dict):
        return self.executor.submit(
            self.process,
            record,
        )

    def process(self, record: dict):
        # Perform bounded I/O and business processing.
        pass

    def shutdown(self):
        self.executor.shutdown(
            wait=True,
            cancel_futures=False,
        )
```

This is suitable only when record ordering does not require sequential completion. For strict per-shard or per-entity ordering, use sequential processing or partitioned serial execution.

Production considerations:

- Bound queued tasks as well as active workers.
- Avoid unbounded executor submissions.
- Limit database connections.
- Configure downstream timeouts.
- Handle graceful shutdown.
- Ensure failed tasks are surfaced to the checkpointing logic.

### Handle Shard Lifecycle Changes

Kinesis shards can split or merge during resharding.

Consumers must correctly handle:

- New child shards.
- Parent shard completion.
- Shard iterator expiration.
- Shard ownership changes.
- Worker restarts.
- Checkpoint recovery.

KCL provides shard coordination and lifecycle management. Custom consumers must implement these responsibilities explicitly.

Do not assume the set of shards remains static after application startup.

## Error Handling and Recovery

Producer and consumer failures require different handling strategies.

### Producer Failure Handling

Producer failures should be classified before retrying.

- Retry throttling and temporary service failures.
- Reject malformed records.
- Fix authorization and configuration errors.
- Persist events that cannot currently be published.
- Use a durable outbox when publication must survive application restarts.

### Consumer Failure Handling

Consumer failures should be classified by whether they are transient or permanent.

| Failure | Recommended handling |
|---|---|
| Temporary database failure | Retry with bounded backoff |
| External API throttling | Respect rate limits and retry |
| Invalid event schema | Quarantine or record the failure for investigation |
| Unsupported event version | Apply compatibility or migration policy |
| Business validation failure | Route to a controlled failure workflow |
| Consumer process crash | Recover from the last successful checkpoint |
| Poison record | Prevent repeated blocking without an explicit recovery strategy |

Kinesis does not provide an SQS-style built-in DLQ redrive policy for arbitrary consumer failures. Implement a failure-handling architecture using durable storage, a separate stream, SQS, or another suitable quarantine mechanism.

### Poison Records

A poison record repeatedly fails and can prevent progress when a consumer processes records sequentially.

Possible strategies:

- Retry transient failures with bounded attempts.
- Store permanently invalid records in a quarantine destination.
- Record the source stream, shard ID, sequence number, and event ID.
- Alert on repeated failures.
- Advance processing only according to an explicit business recovery policy.

Do not silently skip failed records. If the application chooses to advance past a poison record, preserve the failed record durably and make the loss of normal processing order explicit.

## Python Consumer Implementation Considerations

A direct SDK consumer gives the application control over polling and processing but also introduces operational responsibilities.

A simplified polling function:

```python
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis")


def consume_shard(
    stream_name: str,
    shard_id: str,
    process_record,
) -> None:
    response = kinesis.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType="LATEST",
    )

    iterator = response["ShardIterator"]

    while iterator:
        try:
            result = kinesis.get_records(
                ShardIterator=iterator,
                Limit=500,
            )

            records = result["Records"]

            for record in records:
                process_record(record)

            iterator = result.get("NextShardIterator")

            if not records:
                time.sleep(0.5)

        except (BotoCoreError, ClientError):
            logger.exception(
                "Kinesis shard polling failed",
                extra={
                    "stream_name": stream_name,
                    "shard_id": shard_id,
                },
            )
            time.sleep(2)
```

This example demonstrates the basic polling flow, not a complete production consumer.

A production implementation must additionally provide:

- Durable checkpoint storage.
- Correct iterator recovery.
- Shard discovery and lifecycle management.
- Parent-child shard handling.
- Bounded processing concurrency.
- Idempotency.
- Poison-record handling.
- Graceful shutdown.
- Backpressure.
- Metrics and structured logging.
- IAM least privilege.
- Retry classification.

For distributed production consumers, prefer KCL or another implementation with established shard coordination unless custom lifecycle management is a deliberate requirement.

## Lambda Consumer Best Practices

Lambda can consume Kinesis streams through event source mappings.

AWS manages polling and invokes the function with batches of records.

Recommended practices:

- Configure batch size according to processing time and payload size.
- Set function timeout appropriately.
- Configure retry and record-age behavior.
- Use partial batch response reporting when appropriate.
- Implement idempotent processing.
- Monitor iterator age and failed invocations.
- Control concurrency to protect downstream services.
- Review event source mapping parallelization and shard behavior.

### Partial Batch Failure Handling

Without partial batch failure reporting, a failed record can cause a larger batch to be retried.

For supported event source mappings, use `ReportBatchItemFailures` to report failed records using their sequence numbers.

Example:

```python
def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        sequence_number = record["kinesis"]["sequenceNumber"]

        try:
            process_kinesis_record(record)
        except Exception:
            failures.append({
                "itemIdentifier": sequence_number
            })

    return {
        "batchItemFailures": failures
    }
```

The event source mapping must be configured to use the `ReportBatchItemFailures` response type. The application must also account for Kinesis ordering and checkpoint semantics when processing failures.

## Security Best Practices

Producers and consumers should use separate IAM roles with only the permissions they require.

### Producer Permissions

Typical producer permissions include:

- `kinesis:PutRecord`
- `kinesis:PutRecords`
- `kinesis:DescribeStreamSummary`

Grant only the operations required by the application.

### Consumer Permissions

Consumer permissions depend on the consumption model.

For direct SDK consumption, typical permissions include:

- `kinesis:DescribeStreamSummary`
- `kinesis:ListShards`
- `kinesis:GetShardIterator`
- `kinesis:GetRecords`

KCL deployments may also require permissions for its coordination and checkpoint store, such as DynamoDB operations.

Enhanced fan-out consumers additionally require relevant registered-consumer and subscription permissions.

### Security Checklist

- [ ] Use IAM roles instead of long-lived access keys.
- [ ] Separate producer and consumer roles.
- [ ] Restrict access to specific stream resources.
- [ ] Enable server-side encryption.
- [ ] Use customer-managed KMS keys when required.
- [ ] Configure KMS key policies for authorized principals.
- [ ] Avoid storing secrets in event payloads.
- [ ] Redact sensitive fields from logs.
- [ ] Review cross-account access.
- [ ] Audit infrastructure and permission changes.

## Observability and Monitoring

Monitoring must cover both the Kinesis service and application-level processing.

### Producer Metrics

| Metric | Purpose |
|---|---|
| Published records | Measures producer activity |
| Failed records | Measures publication failures |
| Publication latency | Measures write performance |
| Retry count | Identifies transient service pressure |
| Batch size | Evaluates batching efficiency |
| Serialization failures | Detects invalid event construction |

### Consumer Metrics

| Metric | Purpose |
|---|---|
| Records retrieved | Measures read activity |
| Records processed | Measures successful business processing |
| Processing failures | Identifies application errors |
| Processing latency | Measures consumer performance |
| Iterator age | Indicates consumer lag |
| Checkpoint progress | Tracks consumer recovery position |
| Duplicate events | Measures repeated processing |
| Downstream latency | Identifies dependency bottlenecks |

### Operational Checklist

- [ ] Monitor `IncomingRecords` and `IncomingBytes`.
- [ ] Monitor producer throttling and failed publications.
- [ ] Monitor `GetRecords.IteratorAgeMilliseconds`.
- [ ] Monitor read and write throttling.
- [ ] Track processing success and failure separately.
- [ ] Track per-shard processing throughput.
- [ ] Alert on sustained consumer lag.
- [ ] Monitor downstream database and API latency.
- [ ] Use bounded metric dimensions.
- [ ] Put event IDs and correlation IDs in logs and traces rather than metric dimensions.

## Performance and Reliability Checklist

### Producer

- [ ] Use stable event schemas.
- [ ] Select partition keys based on ordering and distribution requirements.
- [ ] Validate records before publication.
- [ ] Use `PutRecords` for suitable high-volume workloads.
- [ ] Inspect individual batch results.
- [ ] Apply bounded retries with jitter.
- [ ] Use a transactional outbox for critical database-to-stream publication.
- [ ] Monitor producer latency and throttling.

### Consumer

- [ ] Use an appropriate consumer model.
- [ ] Checkpoint only after successful processing.
- [ ] Implement idempotency.
- [ ] Preserve ordering where required.
- [ ] Use bounded concurrency.
- [ ] Handle shard lifecycle changes.
- [ ] Implement explicit poison-record recovery.
- [ ] Apply backpressure to downstream dependencies.
- [ ] Monitor iterator age and processing latency.

## Common Producer and Consumer Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Retrying an entire partially failed batch | Duplicates successful publications | Retry only failed entries |
| Using static partition keys | Creates hot shards | Use meaningful, distributed keys |
| Assuming successful API calls mean all records succeeded | Individual record failures are missed | Inspect every `PutRecords` result |
| Checkpointing before business commit | Can lose processing work | Commit first, then checkpoint |
| Assuming Kinesis provides exactly-once business processing | Duplicate side effects | Implement idempotency |
| Processing records concurrently without ordering controls | Business events can complete out of order | Preserve required ordering boundaries |
| Ignoring shard lifecycle changes | Consumers can miss newly created shards | Use KCL or implement shard discovery |
| Using unbounded worker pools | Memory and downstream resource exhaustion | Apply bounded concurrency |
| Ignoring poison records | Processing can become permanently blocked | Implement durable quarantine and recovery |
| Treating stream ingestion as proof of business completion | Hides consumer failures | Track application-level completion |
| Logging full event payloads | Can expose confidential data | Log structured metadata and redact payloads |
| Scaling consumers without downstream protection | Database and API saturation | Apply backpressure and concurrency limits |

## Production Readiness Checklist

Before deploying a Kinesis producer-consumer pipeline, verify the following:

| Area | Acceptance criteria |
|---|---|
| Event schema | Versioned, validated, and documented |
| Partition keys | Stable and aligned with ordering requirements |
| Producer reliability | Bounded retries and partial batch failure handling |
| Publication consistency | Transactional outbox where required |
| Consumer processing | Idempotent and checkpoint-aware |
| Ordering | Explicitly defined and preserved where required |
| Concurrency | Bounded and tested under peak load |
| Failure handling | Poison records and transient failures have defined policies |
| Shard lifecycle | Resharding and recovery are supported |
| Security | Least-privilege IAM and encryption |
| Monitoring | Producer, consumer, and downstream metrics |
| Recovery | Replay and checkpoint recovery procedures are tested |

## Key Takeaways

- Producers should publish validated, versioned events using stable partition keys and bounded retry policies.
- `PutRecords` improves ingestion efficiency, but every individual record result must be inspected.
- Consumers must checkpoint only after successful processing and use idempotency to handle replay and duplicate execution.
- Preserve ordering deliberately; uncontrolled consumer concurrency can reorder business side effects even when records are read in shard order.
- Use bounded concurrency, backpressure, observability, and explicit failure recovery to protect the complete streaming pipeline.