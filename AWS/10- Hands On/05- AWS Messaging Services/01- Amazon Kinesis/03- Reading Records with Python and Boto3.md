# 03- Reading Records with Python and Boto3

## Overview

Amazon Kinesis Data Streams allows consumers to read records continuously from a stream and process them independently of producers. A consumer can retrieve records from one or more shards, transform the data, and forward it to downstream systems such as PostgreSQL, Redis, Amazon S3, or other event-processing services.

Reading records is more involved than calling `GetRecords`. A reliable consumer must manage shard discovery, shard iterators, polling intervals, throughput limits, checkpointing, duplicate delivery, retries, and shard lifecycle changes.

This document covers record consumption using Python and Boto3, from basic polling to production-oriented consumer design.

## Kinesis Consumer Architecture

A Kinesis consumer reads records from a stream shard. Each shard maintains an ordered sequence of records, identified by sequence numbers.

The consumer uses two primary APIs:

- `GetShardIterator`: Obtains a position from which reading should begin.
- `GetRecords`: Retrieves records from the position represented by the iterator.

```mermaid
flowchart TD
    A["Kinesis Data Stream"] --> B["Shard 1"]
    A --> C["Shard 2"]
    A --> D["Shard 3"]

    B --> E["Consumer Worker"]
    C --> F["Consumer Worker"]
    D --> G["Consumer Worker"]

    E --> H["Business Processing"]
    F --> H
    G --> H

    H --> I["PostgreSQL / Redis / S3"]
    H --> J["Checkpoint Store"]
```

A consumer can read records from multiple shards, but each shard has its own sequence of records and iterator position.

For production systems, shard processing should be coordinated so that records are not skipped and concurrent workers do not unintentionally process the same shard.

## Kinesis Read APIs

### GetShardIterator

`GetShardIterator` returns an iterator that identifies where reading should begin within a shard.

An iterator is a temporary reference to a position in the shard, not a durable checkpoint.

The iterator expires after five minutes. Consumers must obtain a new iterator before using an expired one.

### GetRecords

`GetRecords` retrieves records from the shard using the supplied iterator.

The response includes:

- Records returned by the request.
- The next shard iterator.
- Milliseconds behind the latest available record.
- An optional child-shard description when a closed shard has been fully read.

The consumer should use the returned `NextShardIterator` for the next read operation.

### API Comparison

| API | Responsibility | Important behavior |
|---|---|---|
| `DescribeStreamSummary` | Inspects stream configuration | Returns stream status and summary |
| `ListShards` | Discovers shards | Supports pagination and shard filtering |
| `GetShardIterator` | Establishes a read position | Iterator expires after five minutes |
| `GetRecords` | Retrieves records | Returns records and the next iterator |
| `SubscribeToShard` | Streams records using enhanced fan-out | Uses an HTTP/2 event stream |

This document focuses on polling-based consumption using `GetShardIterator` and `GetRecords`.

## Shard Iterator Types

Kinesis supports several iterator types that determine the initial read position.

| Iterator type | Starting position | Typical use |
|---|---|---|
| `TRIM_HORIZON` | Oldest retained record | Initial processing or replay |
| `LATEST` | Records arriving after iterator creation | Near-real-time consumption |
| `AT_SEQUENCE_NUMBER` | Exact specified sequence number | Resume from a known record |
| `AFTER_SEQUENCE_NUMBER` | Immediately after specified sequence number | Resume after a processed record |
| `AT_TIMESTAMP` | Records at or after a timestamp | Time-based replay |

### TRIM_HORIZON

Reads from the oldest record still retained in the shard.

```python
response = kinesis.get_shard_iterator(
    StreamName="orders-events",
    ShardId=shard_id,
    ShardIteratorType="TRIM_HORIZON",
)
```

Use this when a consumer needs to process all currently retained records.

It is also useful for rebuilding derived data or replaying a stream after a consumer outage.

### LATEST

Starts reading from the latest position when the iterator is created.

```python
response = kinesis.get_shard_iterator(
    StreamName="orders-events",
    ShardId=shard_id,
    ShardIteratorType="LATEST",
)
```

Use this when the consumer only needs new records.

Be careful when using `LATEST` during application restarts. If the consumer does not persist its position, records published before the new iterator is created can be skipped.

### AT_SEQUENCE_NUMBER

Starts at the specified sequence number.

```python
response = kinesis.get_shard_iterator(
    StreamName="orders-events",
    ShardId=shard_id,
    ShardIteratorType="AT_SEQUENCE_NUMBER",
    StartingSequenceNumber=sequence_number,
)
```

The specified record is included in the read position.

Use this when replaying from a known sequence number.

### AFTER_SEQUENCE_NUMBER

Starts immediately after the specified sequence number.

```python
response = kinesis.get_shard_iterator(
    StreamName="orders-events",
    ShardId=shard_id,
    ShardIteratorType="AFTER_SEQUENCE_NUMBER",
    StartingSequenceNumber=sequence_number,
)
```

This is useful when a checkpoint represents the last successfully processed record.

### AT_TIMESTAMP

Starts reading records at or after a specified timestamp.

```python
from datetime import UTC, datetime

response = kinesis.get_shard_iterator(
    StreamName="orders-events",
    ShardId=shard_id,
    ShardIteratorType="AT_TIMESTAMP",
    Timestamp=datetime(2026, 11, 21, 10, 0, tzinfo=UTC),
)
```

Use this for time-based replay or recovery workflows.

Timestamp-based starting positions are constrained by the stream's retention period. Records that have already expired cannot be recovered from Kinesis.

## Configure Python and Boto3

Install Boto3:

```bash
pip install boto3
```

Configure the AWS Region and credentials through the standard AWS credential provider chain.

For local development, a named AWS CLI profile can be used:

```bash
aws configure --profile development
```

For production, prefer workload identities such as:

- EC2 instance profiles.
- ECS task roles.
- EKS Pod Identity or IRSA.
- Lambda execution roles.

Avoid embedding AWS access keys in source code or container images.

### Create a Reusable Kinesis Client

```python
import boto3
from botocore.config import Config

session = boto3.Session(
    region_name="ap-south-1",
)

kinesis = session.client(
    "kinesis",
    config=Config(
        connect_timeout=3,
        read_timeout=30,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
        max_pool_connections=20,
    ),
)
```

The client should be reused rather than recreated for every polling request.

The read timeout should account for the expected request duration and the configured `Limit` parameter.

## Discover Stream Shards

A consumer must discover the shards belonging to its stream before reading records.

### List Shards Using AWS CLI

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

### List Shards Using Boto3

```python
def list_stream_shards(client, stream_name: str) -> list[dict]:
    shards = []
    paginator = client.get_paginator("list_shards")

    for page in paginator.paginate(
        StreamName=stream_name,
    ):
        shards.extend(page.get("Shards", []))

    return shards
```

Using a paginator is important because a stream can contain more shards than a single API response returns.

### Inspect Shard Metadata

A shard contains:

| Field | Purpose |
|---|---|
| `ShardId` | Identifies the shard |
| `ParentShardId` | Identifies a parent shard after resharding |
| `AdjacentParentShardId` | Identifies another parent where applicable |
| `HashKeyRange` | Defines the shard's partition-key hash range |
| `SequenceNumberRange` | Defines its sequence-number range |

A shard can be open or closed.

A closed shard has an ending sequence number. It must be consumed through its end before processing is considered complete.

## Read Records with GetShardIterator and GetRecords

The basic polling workflow is:

1. Discover a shard.
2. Request a shard iterator.
3. Call `GetRecords`.
4. Process the returned records.
5. Store the latest successfully processed position.
6. Continue using the returned iterator.

```mermaid
sequenceDiagram
    participant C as Python Consumer
    participant K as Kinesis

    C->>K: ListShards
    K-->>C: Shard metadata

    C->>K: GetShardIterator
    K-->>C: ShardIterator

    loop Polling
        C->>K: GetRecords(ShardIterator)
        K-->>C: Records + NextShardIterator
        C->>C: Process records
        C->>C: Persist checkpoint
    end
```

### Basic Consumer Implementation

```python
import json
import time
from typing import Any


def decode_record(record: dict[str, Any]) -> dict[str, Any]:
    raw_data = record["Data"].decode("utf-8")
    return json.loads(raw_data)


def process_event(event: dict[str, Any]) -> None:
    print(
        event["event_type"],
        event.get("event_id"),
    )


def consume_shard(
    client,
    stream_name: str,
    shard_id: str,
    iterator_type: str = "TRIM_HORIZON",
) -> None:
    iterator_response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType=iterator_type,
    )

    shard_iterator = iterator_response["ShardIterator"]

    while shard_iterator:
        response = client.get_records(
            ShardIterator=shard_iterator,
            Limit=100,
        )

        for record in response["Records"]:
            event = decode_record(record)
            process_event(event)

        shard_iterator = response.get("NextShardIterator")

        if not response["Records"]:
            time.sleep(1)
```

This implementation demonstrates the polling lifecycle. It is not a production checkpointing implementation.

Important limitations:

- It does not persist progress.
- It starts from a fixed iterator type.
- It does not handle iterator expiration.
- It does not coordinate multiple workers.
- It does not handle shard lifecycle transitions.
- It does not implement application-level idempotency.
- It uses a fixed polling delay.

A production consumer needs durable checkpoints and controlled recovery behavior.

## Understand GetRecords Limits

`GetRecords` supports a maximum of 10,000 records per request, but the response payload is limited to 10 MiB.

The API also has throughput constraints.

For shared-throughput consumers, each shard provides up to 2 MiB/second of read throughput across consumers. A shard also has request-rate limits for `GetRecords`.

The returned number of records may be lower than the requested `Limit` because of:

- Available records.
- Response-size limits.
- Shard throughput.
- Service-side behavior.

Never assume that a request returns the exact number of records requested.

### Configure the Record Limit

```python
response = kinesis.get_records(
    ShardIterator=shard_iterator,
    Limit=500,
)
```

The `Limit` parameter controls the maximum number of records returned, not a guarantee of that many records.

Choose a limit based on:

- Record size.
- Processing throughput.
- Memory constraints.
- Downstream database capacity.
- Polling frequency.

Large batches reduce API call overhead but can increase memory usage and processing latency.

## Process Records Safely

A consumer should separate record retrieval from business processing.

A useful processing pipeline is:

```mermaid
flowchart TD
    A["GetRecords"] --> B["Decode Payload"]
    B --> C["Validate Schema"]
    C --> D["Check Event ID"]
    D --> E["Execute Business Logic"]
    E --> F["Persist Result"]
    F --> G["Persist Checkpoint"]
```

Each step should have explicit failure behavior.

### Validate Incoming Events

A producer may publish malformed JSON, an unsupported schema version, or unexpected fields.

Validate records before applying business logic.

```python
from pydantic import BaseModel, ConfigDict, Field


class OrderCreatedEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str
    event_type: str
    event_version: int = Field(ge=1)
    order_id: str
    customer_id: str
    amount: str
```

Parse and validate a record:

```python
def parse_order_event(record: dict) -> OrderCreatedEvent:
    payload = json.loads(record["Data"].decode("utf-8"))

    return OrderCreatedEvent.model_validate(payload)
```

Schema validation protects downstream services from unexpected payloads.

For long-lived streams, use explicit schema versioning and define compatibility rules before deploying producer changes.

### Handle Invalid Records

Do not allow one malformed record to silently terminate an entire shard consumer.

A production implementation should distinguish:

- Transient processing errors.
- Permanent validation errors.
- Unsupported event versions.
- Downstream dependency failures.

For permanently invalid records, persist the original payload and error details to a durable failure store before advancing the checkpoint.

If the failure store is unavailable, do not checkpoint past the failed record unless the application has an explicit data-loss policy.

## Checkpointing

Checkpointing records the last successfully processed position in a shard.

Kinesis does not automatically maintain application checkpoints when using the low-level `GetRecords` API.

The consumer must persist its progress.

Common checkpoint stores include:

- PostgreSQL.
- DynamoDB.
- Redis, when its durability and recovery configuration meet the requirement.
- A dedicated state store.

For production workloads, checkpoints must survive process restarts and deployments.

### Sequence Number as a Checkpoint

A checkpoint should contain enough information to resume processing.

A typical checkpoint record includes:

| Field | Purpose |
|---|---|
| `stream_name` | Identifies the stream |
| `shard_id` | Identifies the shard |
| `sequence_number` | Last successfully processed record |
| `updated_at` | Checkpoint update timestamp |
| `lease_owner` | Worker currently owning the shard |
| `lease_expires_at` | Lease expiration time |

### Resume from a Checkpoint

If the stored sequence number represents the last successfully processed record, use `AFTER_SEQUENCE_NUMBER`.

```python
def create_resume_iterator(
    client,
    stream_name: str,
    shard_id: str,
    checkpoint: str | None,
) -> str:
    if checkpoint:
        iterator_type = "AFTER_SEQUENCE_NUMBER"
        extra = {
            "StartingSequenceNumber": checkpoint,
        }
    else:
        iterator_type = "TRIM_HORIZON"
        extra = {}

    response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType=iterator_type,
        **extra,
    )

    return response["ShardIterator"]
```

The initial iterator type must reflect the consumer's data-loss requirements.

Use `TRIM_HORIZON` when the consumer must process all retained records from the beginning. Use `LATEST` only when skipping existing records is intentional.

### Checkpoint After Successful Processing

For sequential processing, checkpoint only after the relevant records have completed successfully.

```python
def process_records_and_checkpoint(
    records: list[dict],
    process_event,
    save_checkpoint,
) -> None:
    for record in records:
        event = decode_record(record)
        process_event(event)

        save_checkpoint(
            record["SequenceNumber"],
        )
```

This example checkpoints each record individually.

For higher throughput, checkpoint after a batch has been processed successfully. The checkpoint must represent the highest contiguous sequence of successfully processed records.

Never checkpoint past a record that has not completed successfully.

### Checkpointing and Database Transactions

For database-backed consumers, business processing and checkpoint persistence should be coordinated.

A useful approach is to store the processed event and update the checkpoint in the same database transaction.

```python
def persist_event_and_checkpoint(
    connection,
    event: dict,
    shard_id: str,
    sequence_number: str,
) -> None:
    with connection.transaction():
        connection.execute(
            """
            INSERT INTO processed_events (
                event_id,
                event_type,
                payload
            )
            VALUES (%s, %s, %s)
            ON CONFLICT (event_id) DO NOTHING
            """,
            (
                event["event_id"],
                event["event_type"],
                json.dumps(event),
            ),
        )

        connection.execute(
            """
            INSERT INTO kinesis_checkpoints (
                shard_id,
                sequence_number,
                updated_at
            )
            VALUES (%s, %s, NOW())
            ON CONFLICT (shard_id)
            DO UPDATE SET
                sequence_number = EXCLUDED.sequence_number,
                updated_at = NOW()
            """,
            (
                shard_id,
                sequence_number,
            ),
        )
```

This example assumes the database driver provides a transaction context and that the checkpoint table is appropriately constrained.

For concurrent consumers, checkpoint updates must also be protected by ownership and ordering controls. A stale worker must not overwrite a newer checkpoint.

## At-Least-Once Processing and Idempotency

A low-level Kinesis consumer commonly provides at-least-once processing when it checkpoints only after successful processing.

Consider this failure:

1. Consumer reads a record.
2. Business processing commits to PostgreSQL.
3. The process crashes before saving the checkpoint.
4. The consumer restarts from the previous checkpoint.
5. The same record is processed again.

This is expected behavior.

Kinesis does not provide an atomic transaction spanning record consumption, database writes, and checkpoint persistence.

Consumers must therefore be idempotent.

### Use an Event ID

Every business event should contain a stable identifier.

```json
{
    "event_id": "evt-9c5f2b",
    "event_type": "OrderCreated",
    "event_version": 1,
    "order_id": "ORD-1001"
}
```

Enforce uniqueness in the database:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Use an atomic insert:

```sql
INSERT INTO processed_events (
    event_id,
    event_type,
    payload
)
VALUES (
    %s,
    %s,
    %s
)
ON CONFLICT (event_id) DO NOTHING;
```

The event ID should be generated by the producer and remain unchanged across retries and replays.

Do not use the Kinesis sequence number as the business event ID.

## Polling Strategy

Polling frequency affects latency, API request volume, and read throughput.

A consumer that continuously calls `GetRecords` with no delay can generate unnecessary requests when no records are available.

A consumer that sleeps too long can increase processing latency.

### Basic Adaptive Polling

```python
import random
import time


def poll_shard(
    client,
    shard_iterator: str,
    process_batch,
    idle_delay: float = 1.0,
) -> str | None:
    response = client.get_records(
        ShardIterator=shard_iterator,
        Limit=500,
    )

    records = response["Records"]

    if records:
        process_batch(records)
    else:
        time.sleep(
            idle_delay + random.uniform(0, 0.25)
        )

    return response.get("NextShardIterator")
```

This is a simple polling pattern. A production consumer should also account for throttling, iterator expiration, and request exceptions.

### Use MillisBehindLatest

`GetRecords` returns `MillisBehindLatest`, which indicates how far the consumer is behind the latest available record.

Monitor this value to understand consumer lag.

```python
response = kinesis.get_records(
    ShardIterator=shard_iterator,
    Limit=500,
)

lag_ms = response["MillisBehindLatest"]

if lag_ms > 60_000:
    print("Consumer is more than one minute behind")
```

A rising lag value may indicate:

- Consumer processing is too slow.
- Downstream database operations are blocking.
- The consumer is polling too infrequently.
- Read throughput is insufficient.
- The stream has experienced a traffic increase.

A low lag value is useful, but it does not prove that business processing has completed successfully.

## Handle Iterator Expiration

A shard iterator expires after five minutes.

If a consumer stops polling for too long, it must create a new iterator from its last durable checkpoint.

Do not rely only on an in-memory iterator.

A production consumer should:

1. Detect iterator expiration.
2. Load the last successfully persisted checkpoint.
3. Request a new iterator using `AFTER_SEQUENCE_NUMBER`.
4. Resume processing.

The checkpoint is the durable source of truth. The iterator is temporary polling state.

## Handle Throttling and API Errors

A consumer must handle service exceptions without losing progress.

Common conditions include:

| Error or condition | Cause | Handling |
|---|---|---|
| `ExpiredIteratorException` | Iterator has expired | Recreate iterator from checkpoint |
| `ProvisionedThroughputExceededException` | Read throughput limit exceeded | Back off and reduce request frequency |
| `ResourceNotFoundException` | Stream or shard does not exist | Verify stream, Region, and shard lifecycle |
| `AccessDeniedException` | Missing IAM or KMS permissions | Review identity and key policies |
| Network timeout | Request outcome may be uncertain | Resume from durable checkpoint |
| Empty records | No records currently available | Poll again with controlled delay |

### Example Error Handling

```python
import random
import time

from botocore.exceptions import (
    BotoCoreError,
    ClientError,
)


def get_records_with_retry(
    client,
    shard_iterator: str,
    limit: int = 500,
    max_attempts: int = 5,
) -> dict:
    for attempt in range(max_attempts):
        try:
            return client.get_records(
                ShardIterator=shard_iterator,
                Limit=limit,
            )

        except ClientError as exc:
            error_code = exc.response["Error"]["Code"]

            if error_code == "ExpiredIteratorException":
                raise

            if error_code not in {
                "ProvisionedThroughputExceededException",
                "LimitExceededException",
                "InternalFailure",
            }:
                raise

        except BotoCoreError:
            if attempt == max_attempts - 1:
                raise

        if attempt < max_attempts - 1:
            delay = min(2 ** attempt, 10)
            time.sleep(
                delay + random.uniform(0, 0.5)
            )

    raise RuntimeError("Kinesis read retries exhausted")
```

The caller must handle iterator expiration separately by obtaining a new iterator from the durable checkpoint.

Avoid retrying permanent errors such as invalid parameters or access-denied responses.

## Process Multiple Shards

A stream may contain multiple shards. Each shard has an independent sequence and iterator.

A basic consumer can discover all open shards and start one worker per shard.

```python
from concurrent.futures import ThreadPoolExecutor


def consume_stream(
    client,
    stream_name: str,
    max_workers: int = 8,
) -> None:
    shards = list_stream_shards(
        client,
        stream_name,
    )

    with ThreadPoolExecutor(
        max_workers=max_workers,
    ) as executor:
        futures = [
            executor.submit(
                consume_shard,
                client,
                stream_name,
                shard["ShardId"],
                "TRIM_HORIZON",
            )
            for shard in shards
        ]

        for future in futures:
            future.result()
```

This example illustrates parallel shard processing. It is not a complete production orchestration strategy.

Important limitations:

- It does not persist checkpoints.
- It does not coordinate shard ownership.
- It does not handle newly created shards.
- It does not correctly manage parent-child shard dependencies.
- It can create more workers than the application can safely support.
- It does not provide controlled shutdown or worker reassignment.

A production consumer must dynamically manage shard discovery and ownership.

## Shard Lifecycle and Resharding

Kinesis shards can split or merge when stream capacity changes.

When a shard is split, new child shards are created. When shards are merged, a new shard represents the combined hash-key range.

Closed parent shards must be processed through their ending sequence numbers before dependent child shards can be safely processed when strict ordering across shard lineage matters.

A consumer that discovers shards only once at startup can miss new shards created later.

### Shard Lineage

```mermaid
flowchart TD
    A["Parent Shard"] --> B["Child Shard 1"]
    A --> C["Child Shard 2"]

    B --> D["Consumer Worker 1"]
    C --> E["Consumer Worker 2"]
```

For production systems, use the Kinesis Client Library (KCL) when shard coordination, leases, checkpointing, and resharding support are required.

KCL provides functionality that would otherwise need to be implemented and maintained by the application.

## Shared Throughput vs Enhanced Fan-Out

Kinesis supports different consumer models.

### Shared Throughput Consumers

Consumers use the shared read throughput of the shard.

Characteristics:

- Multiple consumers share the shard's read capacity.
- Consumers use `GetShardIterator` and `GetRecords`.
- Consumer polling frequency affects read throughput.
- Read throttling can occur when multiple consumers compete for capacity.

This model is suitable for workloads with a limited number of consumers and moderate throughput requirements.

### Enhanced Fan-Out Consumers

Enhanced fan-out provides dedicated read throughput for registered consumers.

Consumers use `SubscribeToShard`, which delivers records through an HTTP/2 event stream.

| Feature | Shared throughput | Enhanced fan-out |
|---|---|---|
| Read API | `GetRecords` | `SubscribeToShard` |
| Throughput | Shared per shard | Dedicated per registered consumer |
| Delivery | Consumer polling | Server-pushed event stream |
| Isolation | Consumers share capacity | Dedicated read throughput |
| Operational complexity | Lower | Higher |
| Cost | Included in applicable stream capacity pricing | Additional consumer-related charges |

Use enhanced fan-out when multiple independent consumers require predictable read throughput and low-latency delivery.

Do not register enhanced fan-out consumers merely because a stream has multiple consumers. Evaluate throughput contention and cost first.

## Production Consumer Architecture

A production architecture should separate record retrieval, processing, and checkpoint management.

```mermaid
flowchart TD
    A["Kinesis Stream"] --> B["Shard Discovery"]
    B --> C["Shard Coordinator"]
    C --> D["Consumer Workers"]
    D --> E["Record Decoder"]
    E --> F["Schema Validation"]
    F --> G["Idempotent Processing"]
    G --> H["PostgreSQL Transaction"]
    H --> I["Checkpoint Store"]
    G --> J["Failure Store"]
    D --> K["CloudWatch Metrics"]
```

A robust consumer should include:

- Dynamic shard discovery.
- Worker ownership or leases.
- Durable checkpoints.
- Idempotent business processing.
- Bounded retries.
- Invalid-record handling.
- Graceful shutdown.
- Consumer lag monitoring.
- Recovery and replay procedures.

### Use KCL for Complex Workloads

The low-level Boto3 polling model is useful for learning, simple integrations, and controlled workloads.

For production systems with multiple workers and dynamic shard topology, consider KCL.

KCL provides:

- Shard lease coordination.
- Checkpoint management.
- Worker coordination.
- Shard discovery.
- Shard split and merge handling.
- Load balancing across workers.

KCL uses a lease table, typically backed by DynamoDB, to coordinate worker ownership and progress.

A custom Boto3 consumer is reasonable when the application needs full control and the operational complexity is manageable. However, the team becomes responsible for correctness across shard lifecycle changes, worker failures, and concurrent processing.

## Graceful Shutdown

Consumers should handle process termination without losing committed progress.

A safe shutdown sequence is:

1. Stop accepting new processing work.
2. Finish or safely abandon in-flight processing.
3. Persist checkpoints for completed records.
4. Release shard ownership if using a lease-based coordinator.
5. Close resources.

A Python implementation can use a shutdown event:

```python
import signal
import threading

shutdown_event = threading.Event()


def handle_shutdown(signum, frame):
    shutdown_event.set()


signal.signal(
    signal.SIGTERM,
    handle_shutdown,
)

signal.signal(
    signal.SIGINT,
    handle_shutdown,
)
```

The polling loop should check `shutdown_event.is_set()` between requests and before starting another batch.

Do not checkpoint records that have not completed successfully.

## IAM Permissions for Consumers

A polling consumer needs permissions to discover shards and read records.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadOrdersStream",
            "Effect": "Allow",
            "Action": [
                "kinesis:DescribeStreamSummary",
                "kinesis:ListShards",
                "kinesis:GetShardIterator",
                "kinesis:GetRecords"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
        }
    ]
}
```

For KCL, enhanced fan-out, or other integrations, additional permissions may be required.

For encrypted streams, review the KMS key policy and the consumer's required KMS permissions.

Use separate IAM roles for producer, consumer, and stream administration workloads.

## Monitoring Consumer Health

Consumer monitoring should cover both AWS service metrics and application-level processing metrics.

### Important Kinesis Metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Measures consumer lag |
| `GetRecords.Bytes` | Measures bytes retrieved |
| `GetRecords.Records` | Measures records retrieved |
| `ReadProvisionedThroughputExceeded` | Indicates read throttling |
| `SubscribeToShardEvent.Records` | Records delivered through enhanced fan-out |
| `SubscribeToShardEvent.MillisBehindLatest` | Lag for enhanced fan-out consumers |

Metric availability and dimensions depend on the consumer type and enabled monitoring features.

### Inspect Metrics Using AWS CLI

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

Query iterator age:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-21T01:00:00Z \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

### Application-Level Metrics

CloudWatch service metrics alone do not prove that business processing completed successfully.

Track:

- Records received.
- Records processed successfully.
- Records rejected.
- Records retried.
- Duplicate events detected.
- Processing duration.
- Checkpoint age.
- Checkpoint persistence failures.
- Oldest unprocessed event age.
- Downstream database latency.

Use event IDs and trace identifiers for correlation, but avoid high-cardinality identifiers as CloudWatch metric dimensions.

## Security Considerations

### Least-Privilege Access

Grant consumers only the permissions needed to read the intended stream.

Avoid wildcard permissions unless a specific operational requirement justifies them.

### Encryption

Use server-side encryption for data at rest and TLS for network communication.

For customer-managed KMS keys, verify that key policies and IAM permissions support the consumer's access pattern.

### Sensitive Payloads

Avoid logging complete records when payloads contain:

- Personal information.
- Authentication tokens.
- Financial data.
- Confidential business information.

Log event IDs, shard IDs, sequence numbers, and sanitized metadata instead.

### Checkpoint Security

Checkpoint stores contain operational state and may expose information about stream consumption.

Restrict access to checkpoint tables and protect them with the same security controls used for other production state.

## Performance and Scalability

Consumer throughput depends on shard read capacity, polling frequency, processing time, and downstream systems.

A consumer can retrieve records faster than it can persist them. This causes lag to increase even when Kinesis read throughput is sufficient.

### Common Bottlenecks

| Bottleneck | Symptom | Mitigation |
|---|---|---|
| Slow database writes | Iterator age increases | Batch writes and optimize queries |
| Excessive polling | High API request volume | Introduce controlled polling intervals |
| Shared read contention | Read throttling | Reduce competing consumers or use enhanced fan-out |
| Large records | High memory and network usage | Reduce payload size or use S3 references |
| Sequential processing | Low worker throughput | Optimize processing or parallelize safely |
| Too few workers | Shard backlog | Rebalance shard ownership |
| Too many workers | Resource contention | Align worker capacity with shard count and workload |

### Parallel Processing Considerations

Records within a shard are ordered. Parallelizing processing within a shard can break business ordering unless the application explicitly manages dependencies.

Safe options include:

- Sequential processing per shard.
- Parallel processing of independent records with ordered checkpoint tracking.
- Partitioning business work by entity while preserving required ordering.
- Using separate downstream queues for independent processing stages.

If records are processed concurrently, checkpoint only the highest contiguous sequence number for which all preceding records have completed successfully.

For example, if records 101, 102, and 103 are processed concurrently and record 103 completes before record 102, the checkpoint must not advance to 103 until 102 has also completed.

## Common Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Creating a new iterator on every poll | Can repeatedly restart consumption | Reuse `NextShardIterator` |
| Treating iterators as durable checkpoints | Iterators expire after five minutes | Persist sequence numbers |
| Starting with `LATEST` after restart | Can skip records published before iterator creation | Resume from a durable checkpoint |
| Checkpointing before processing | Can permanently skip failed records | Checkpoint only after successful processing |
| Assuming exactly-once processing | Crashes can cause replay | Use idempotent event handling |
| Ignoring shard lineage | Child shards may be processed incorrectly | Handle parent-child dependencies or use KCL |
| Polling continuously without backoff | Wastes requests and can cause throttling | Use controlled polling |
| Using one worker per shard without coordination | Multiple processes may process the same shard | Use leases or KCL |
| Assuming a requested record limit is guaranteed | Responses can contain fewer records | Process the actual response |
| Ignoring consumer lag | Backlog can grow without detection | Monitor iterator age and processing metrics |
| Parallelizing without ordered checkpoints | Can skip unfinished records | Track contiguous completion |
| Logging complete payloads | May expose sensitive data | Log sanitized metadata |

## Validation Checklist

Before deploying a Kinesis consumer, verify:

- [ ] The correct stream and AWS Region are configured.
- [ ] Shard discovery supports pagination.
- [ ] Iterator type matches the recovery requirements.
- [ ] The consumer reuses Boto3 clients.
- [ ] `NextShardIterator` is used for subsequent reads.
- [ ] Iterator expiration is handled.
- [ ] Checkpoints are persisted durably.
- [ ] Checkpoints advance only after successful processing.
- [ ] Database updates and checkpoint persistence are coordinated.
- [ ] Event processing is idempotent.
- [ ] Invalid records have a durable failure-handling path.
- [ ] Polling and retry intervals use bounded backoff.
- [ ] Shard splits and merges are handled.
- [ ] Worker ownership prevents conflicting consumers.
- [ ] Consumer lag and processing failures are monitored.
- [ ] IAM and KMS permissions follow least privilege.
- [ ] Shutdown and restart behavior have been tested.

## Key Takeaways

- Kinesis consumers use shard iterators and `GetRecords` to read records from individual shards; iterators are temporary and must not replace durable checkpoints.
- Checkpoint only after successful processing, and use stable event IDs with idempotent business logic to handle replay safely.
- Shard discovery, ownership, and parent-child shard lifecycle management are essential for reliable multi-worker consumers.
- Monitor iterator age, read throttling, processing latency, and checkpoint health to detect consumer backlog before it becomes an operational incident.
- Use KCL or enhanced fan-out when shard coordination, resharding support, or dedicated read throughput exceeds the practical limits of a custom polling consumer.