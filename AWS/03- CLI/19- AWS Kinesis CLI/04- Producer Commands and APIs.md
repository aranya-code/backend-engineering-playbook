# 04- Producer Commands and APIs

## Overview

Amazon Kinesis Data Streams provides APIs for publishing records into a stream. Producers send application events, telemetry, transaction updates, and other streaming data that downstream consumers process independently.

Producer operations are primarily built around two APIs:

- `PutRecord`: Publishes one record per API request.
- `PutRecords`: Publishes multiple records in a single API request.

AWS CLI exposes both operations, while Boto3 and other AWS SDKs provide programmatic interfaces for backend applications.

Producer implementation directly affects ingestion throughput, latency, ordering, cost, and reliability. Production systems must account for partition-key distribution, partial failures, retries, duplicate delivery, and downstream processing requirements.

## Producer Architecture

A typical backend producer publishes events after a business operation has been completed or durably recorded.

```mermaid
flowchart TD
    A[Client Request] --> B[FastAPI or Django Service]
    B --> C[Business Logic]
    C --> D[PostgreSQL Transaction]
    D --> E[Outbox or Event Publisher]
    E --> F[Kinesis Producer]
    F --> G[Kinesis Data Stream]
    G --> H[Consumer Applications]
```

The producer is responsible for:

- Constructing a valid record.
- Selecting a partition key.
- Publishing the record.
- Handling API errors and throttling.
- Managing retries safely.
- Recording publication outcomes when required.

Kinesis accepts the record into a shard based on the partition key. Consumers independently retrieve and process the record.

## Producer API Fundamentals

### Kinesis Record Structure

A Kinesis record contains three primary fields:

| Field | Description |
|---|---|
| `Data` | Application payload represented as bytes |
| `PartitionKey` | Key used to determine the target shard |
| `SequenceNumber` | Sequence assigned by Kinesis after accepting the record |

The producer supplies `Data` and `PartitionKey`. Kinesis assigns the sequence number.

A record can also include an explicit `StreamName` or `StreamARN` in the API request.

### Record Size

Kinesis Data Streams supports records up to 10 MiB, including the partition key and data payload according to the service's record-size constraints.

For large payloads, consider storing the content in Amazon S3 and publishing a reference through Kinesis.

Example:

```json
{
    "event_id": "a2b7c1e0-4d21-4c18-9b5c-1f6e9d2a8b10",
    "event_type": "order.created",
    "order_id": "ORD-10025",
    "payload_location": {
        "bucket": "application-events",
        "key": "orders/ORD-10025.json"
    }
}
```

This avoids repeatedly transferring large payloads through the stream.

## PutRecord API

### Purpose

`PutRecord` publishes a single record to a Kinesis stream.

Use it when:

- Individual records require low-latency publication.
- The application publishes records infrequently.
- Each record has independent publication handling.
- The producer needs the returned sequence number and shard ID immediately.

### AWS CLI Syntax

```bash
aws kinesis put-record \
    --stream-name orders-stream \
    --partition-key order-10025 \
    --data '{"event_id":"evt-10025","event_type":"order.created"}' \
    --region ap-south-1
```

The AWS CLI encodes the supplied data as required by the API.

Example response:

```json
{
    "ShardId": "shardId-000000000001",
    "SequenceNumber": "496..."
}
```

The response confirms that Kinesis accepted the record.

It does not confirm that a consumer processed the event or that a downstream business operation completed.

### Explicit Hash-Key Routing

Normally, Kinesis calculates the hash key from the partition key.

The API also supports an explicit hash key:

```bash
aws kinesis put-record \
    --stream-name orders-stream \
    --partition-key order-10025 \
    --explicit-hash-key 85070591730234615865843651857942052864 \
    --data '{"event_id":"evt-10025","event_type":"order.created"}' \
    --region ap-south-1
```

Use explicit hash keys only when the application has a deliberate routing strategy.

Incorrect explicit hash-key selection can concentrate records on particular shards and create hot shards.

### Sequence Number for Ordering

`PutRecord` supports `SequenceNumberForOrdering`.

It can be used to sequence records for a given partition key by supplying the previous sequence number returned by Kinesis.

```bash
aws kinesis put-record \
    --stream-name orders-stream \
    --partition-key order-10025 \
    --sequence-number-for-ordering 496... \
    --data '{"event_id":"evt-10026","event_type":"order.updated"}' \
    --region ap-south-1
```

This is useful when a producer must preserve publication order for records sharing a partition key.

Important considerations:

- The sequence number must be valid for the relevant ordering operation.
- It is not a global ordering mechanism.
- Concurrent producers need coordination if they publish to the same partition key.
- It does not replace application-level event sequencing or idempotency.

## PutRecords API

### Purpose

`PutRecords` publishes multiple records in one API request.

It reduces request overhead and is useful for high-throughput ingestion workloads.

Common use cases include:

- Application event collection.
- IoT telemetry ingestion.
- Clickstream processing.
- Log aggregation.
- Batch publishing from background workers.

### AWS CLI Syntax

```bash
aws kinesis put-records \
    --stream-name orders-stream \
    --records file://records.json \
    --region ap-south-1
```

Example `records.json`:

```json
[
    {
        "Data": "eyJldmVudF90eXBlIjoib3JkZXIuY3JlYXRlZCJ9",
        "PartitionKey": "order-10025"
    },
    {
        "Data": "eyJldmVudF90eXBlIjoib3JkZXIudXBkYXRlZCJ9",
        "PartitionKey": "order-10026"
    }
]
```

The `Data` values in the API request are Base64-encoded representations of the original payload bytes.

### PutRecords Limits

A `PutRecords` request supports:

| Limit | Value |
|---|---:|
| Maximum records per request | 500 |
| Maximum request payload | 10 MiB |
| Maximum individual record size | 10 MiB |
| Maximum partition-key length | 256 Unicode characters |

The aggregate request size and individual record limits both apply. A request must satisfy all applicable service constraints.

### Partial Success

`PutRecords` does not provide all-or-nothing batch semantics.

A request can succeed partially. The response contains one result entry for each submitted record.

Example response:

```json
{
    "FailedRecordCount": 1,
    "Records": [
        {
            "SequenceNumber": "496...",
            "ShardId": "shardId-000000000001"
        },
        {
            "ErrorCode": "ProvisionedThroughputExceededException",
            "ErrorMessage": "Rate exceeded for shard"
        },
        {
            "SequenceNumber": "497...",
            "ShardId": "shardId-000000000002"
        }
    ]
}
```

The producer must inspect individual result entries.

Retrying the entire batch can duplicate records that were already accepted.

### Correct Batch Retry Strategy

A reliable batch publisher should:

1. Submit a batch.
2. Inspect each response entry.
3. Identify failed records.
4. Retry only failed records.
5. Apply bounded exponential backoff with jitter.
6. Stop retrying after a configured deadline or attempt limit.
7. Send permanently failed records to an appropriate failure-handling path.

The original record order may change when failed records are retried separately. If strict ordering matters, use a producer design that serializes publication for the relevant partition key.

## Partition-Key Strategy

### Why Partition Keys Matter

Kinesis hashes the partition key to determine the shard that receives a record.

Records with the same partition key are routed to the same shard while the stream's hash-key mapping remains unchanged.

A good partition key distributes traffic while preserving the ordering requirements of the application.

### Common Partition-Key Choices

| Partition key | Suitable workload | Consideration |
|---|---|---|
| Order ID | Order lifecycle events | Preserves per-order shard affinity |
| Customer ID | Customer activity streams | High-volume customers may create hot keys |
| Device ID | IoT telemetry | Works well when device traffic is distributed |
| Session ID | Clickstream events | Supports per-session ordering |
| Random UUID | Independent events | Good distribution but no entity-level ordering |
| Constant value | Rarely appropriate | Concentrates all records on one shard |

### Example: Order Events

```json
{
    "event_id": "evt-10025",
    "event_type": "order.created",
    "order_id": "ORD-10025",
    "partition_key": "ORD-10025"
}
```

Use the order ID as the partition key when events for an individual order must remain ordered.

Different orders can be distributed across multiple shards.

### Avoid Hot Partition Keys

A hot partition key occurs when a small number of keys generate a disproportionate volume of traffic.

For example:

```text
Partition Key: GLOBAL
        |
        v
    One Shard
        |
        v
   Write Throttling
```

A constant partition key prevents effective distribution across shards.

If ordering is not required for a particular entity, use a higher-cardinality key or an intentional distribution strategy.

Do not append random suffixes to a partition key without considering ordering. Doing so distributes records but can break per-entity ordering guarantees.

## Boto3 Producer Implementation

### Initialize a Kinesis Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=30,
)

session = boto3.Session(
    region_name="ap-south-1",
)

kinesis = session.client(
    "kinesis",
    config=config,
)
```

The SDK uses the configured credential provider chain. In production, prefer IAM roles attached to the workload.

### Publish a Single Record

```python
import json
from typing import Any


def publish_record(
    client: Any,
    stream_name: str,
    partition_key: str,
    event: dict,
) -> dict:
    payload = json.dumps(
        event,
        separators=(",", ":"),
    ).encode("utf-8")

    response = client.put_record(
        StreamName=stream_name,
        PartitionKey=partition_key,
        Data=payload,
    )

    return {
        "shard_id": response["ShardId"],
        "sequence_number": response["SequenceNumber"],
    }


result = publish_record(
    kinesis,
    "orders-stream",
    "ORD-10025",
    {
        "event_id": "evt-10025",
        "event_type": "order.created",
        "order_id": "ORD-10025",
    },
)

print(result)
```

The function returns Kinesis publication metadata. It should not be interpreted as confirmation of downstream processing.

### Publish Multiple Records

```python
import json
from typing import Any


def serialize_record(event: dict) -> dict:
    return {
        "Data": json.dumps(
            event,
            separators=(",", ":"),
        ).encode("utf-8"),
        "PartitionKey": event["order_id"],
    }


def publish_batch(
    client: Any,
    stream_name: str,
    events: list[dict],
) -> dict:
    if not events:
        return {
            "successful": 0,
            "failed": 0,
            "failures": [],
        }

    if len(events) > 500:
        raise ValueError("PutRecords supports at most 500 records.")

    records = [
        serialize_record(event)
        for event in events
    ]

    response = client.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failures = []

    for index, result in enumerate(response["Records"]):
        if "ErrorCode" in result:
            failures.append({
                "index": index,
                "event_id": events[index].get("event_id"),
                "error_code": result["ErrorCode"],
                "error_message": result.get("ErrorMessage"),
            })

    return {
        "successful": len(records) - len(failures),
        "failed": len(failures),
        "failures": failures,
    }
```

This example reports partial failures but does not retry them. A production publisher should implement bounded retries and durable failure handling.

## Reliable Batch Publishing with Retries

### Retry Design

Transient failures can occur because of:

- Per-shard throughput limits.
- Temporary service throttling.
- Network interruptions.
- Service-side transient errors.

A retry mechanism should distinguish retryable errors from permanent failures.

Do not retry malformed records indefinitely.

### Bounded Exponential Backoff

A typical backoff strategy is:

\[
delay = \min(maxDelay,\ baseDelay \times 2^{attempt})
\]

Add random jitter to prevent many producer workers from retrying simultaneously.

The following implementation retries only failed records returned by `PutRecords`.

```python
import random
import time
from typing import Any


RETRYABLE_ERRORS = {
    "ProvisionedThroughputExceededException",
    "InternalFailure",
}


def put_records_with_retry(
    client: Any,
    stream_name: str,
    records: list[dict],
    max_attempts: int = 5,
    base_delay: float = 0.2,
    max_delay: float = 5.0,
) -> list[dict]:
    pending = [
        (index, record)
        for index, record in enumerate(records)
    ]

    failures = []

    for attempt in range(max_attempts):
        if not pending:
            break

        response = client.put_records(
            StreamName=stream_name,
            Records=[
                record
                for _, record in pending
            ],
        )

        next_pending = []

        for (original_index, record), result in zip(
            pending,
            response["Records"],
            strict=True,
        ):
            error_code = result.get("ErrorCode")

            if error_code is None:
                continue

            failure = {
                "index": original_index,
                "record": record,
                "error_code": error_code,
                "error_message": result.get("ErrorMessage"),
            }

            if error_code in RETRYABLE_ERRORS:
                next_pending.append(
                    (original_index, record)
                )
            else:
                failures.append(failure)

        pending = next_pending

        if pending and attempt < max_attempts - 1:
            delay = min(
                max_delay,
                base_delay * (2 ** attempt),
            )

            time.sleep(
                random.uniform(0, delay)
            )

    for original_index, record in pending:
        failures.append({
            "index": original_index,
            "record": record,
            "error_code": "RetryLimitExceeded",
            "error_message": "Maximum retry attempts reached.",
        })

    return failures
```

Important production considerations:

- Preserve original event identifiers across retries.
- Record failed events durably.
- Avoid retrying permanent validation errors.
- Use a total retry deadline in latency-sensitive services.
- Consider request-level SDK retries separately from record-level retries.
- Avoid allowing multiple retry layers to multiply latency unexpectedly.

This implementation demonstrates record-level retries. A production implementation should also enforce request-size limits, a total time budget, structured metrics, and durable failure storage.

### Duplicate Publication Risk

A network timeout can occur after Kinesis has accepted a record but before the producer receives the response.

The producer may not know whether the record was accepted.

Retrying can publish the same business event again.

Kinesis does not provide general application-level deduplication for `PutRecord` or `PutRecords`.

Use a stable event ID:

```json
{
    "event_id": "evt-10025",
    "event_type": "order.created",
    "order_id": "ORD-10025"
}
```

Consumers should enforce idempotency using durable storage, such as a PostgreSQL uniqueness constraint.

## Producer Ordering Guarantees

### Ordering Within a Shard

Kinesis preserves record order within a shard based on the order in which records are written.

Records with the same partition key are normally routed to the same shard, which supports per-key ordering.

There is no global ordering guarantee across all shards.

### PutRecord vs PutRecords Ordering

`PutRecord` provides `SequenceNumberForOrdering` for controlled ordering of successive writes.

`PutRecords` does not guarantee ordering among records in a batch. Retrying failed records can further change publication order.

Use `PutRecord` with appropriate sequencing or a serialized producer workflow when ordering requirements are strict.

### Concurrent Producers

Multiple workers publishing events for the same entity can introduce ordering ambiguity.

For example:

```text
Worker A: order.updated
Worker B: order.cancelled
```

If both publish concurrently, the application must define which event should logically precede the other.

Possible approaches:

- Serialize publication per entity.
- Use a partition-key-based producer queue.
- Include a business version number in each event.
- Reject stale events at the consumer.
- Use a transactional outbox with deterministic event sequencing.

Partition keys alone do not coordinate concurrent application workers.

## Transactional Outbox Integration

### The Dual-Write Problem

A backend service may update PostgreSQL and publish an event to Kinesis.

If the database transaction succeeds but the Kinesis request fails, the business operation is committed without an event.

If the Kinesis request succeeds but the database transaction rolls back, consumers may receive an event for an operation that never committed.

A transactional outbox reduces this risk.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant K as Kinesis

    API->>DB: Begin transaction
    API->>DB: Update order
    API->>DB: Insert outbox event
    API->>DB: Commit transaction
    O->>DB: Fetch unpublished events
    O->>K: PutRecord
    K-->>O: Sequence number
    O->>DB: Mark event published
```

### Outbox Table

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

The business transaction inserts the outbox event in the same transaction as the business update.

A separate publisher reads pending events and publishes them to Kinesis.

### Publication Semantics

The publisher can crash after Kinesis accepts the event but before it marks the outbox row as published.

The event may then be published again.

Therefore:

- Use the outbox ID as the event ID.
- Make consumer processing idempotent.
- Mark events published only after receiving a successful Kinesis response.
- Retain failed events for investigation and controlled retry.
- Use a lease or row-locking strategy to prevent multiple publishers from processing the same row concurrently.

The transactional outbox provides reliable coordination between database state and publication intent. It does not create exactly-once delivery to consumers.

## FastAPI Producer Example

A FastAPI service can publish business events through an application service rather than placing AWS SDK calls directly inside route handlers.

```python
from contextlib import asynccontextmanager

import boto3
from botocore.config import Config
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field


class OrderEvent(BaseModel):
    event_id: str
    order_id: str
    event_type: str = Field(
        pattern=r"^order\.(created|updated|cancelled)$"
    )


@asynccontextmanager
async def lifespan(app: FastAPI):
    config = Config(
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
        connect_timeout=5,
        read_timeout=30,
    )

    app.state.kinesis = boto3.client(
        "kinesis",
        region_name="ap-south-1",
        config=config,
    )

    yield

    app.state.kinesis.close()


app = FastAPI(lifespan=lifespan)


@app.post("/events/orders")
def publish_order_event(event: OrderEvent):
    try:
        response = app.state.kinesis.put_record(
            StreamName="orders-stream",
            PartitionKey=event.order_id,
            Data=event.model_dump_json().encode("utf-8"),
        )

    except Exception as exc:
        raise HTTPException(
            status_code=503,
            detail="Unable to publish event.",
        ) from exc

    return {
        "accepted": True,
        "shard_id": response["ShardId"],
        "sequence_number": response["SequenceNumber"],
    }
```

This example demonstrates SDK integration, not a complete transactional event architecture.

Production considerations:

- Use a durable outbox when publication must follow a committed database transaction.
- Do not expose internal AWS exception details to clients.
- Avoid blocking asynchronous request handlers with synchronous SDK calls in high-concurrency workloads; use a worker thread, asynchronous-compatible client, or background publisher.
- Define request timeouts and publication deadlines.
- Do not return success before the application has reached its required durability boundary.
- Reuse SDK clients rather than creating a new client for every request.

## Producer Throughput and Performance

### Batch Size

Batching reduces the number of API requests required to publish a given number of records.

For example, publishing 500 records individually requires 500 requests, while a single `PutRecords` request can submit up to 500 records if the aggregate payload constraints are satisfied.

Batching improves request efficiency but introduces trade-offs:

| Strategy | Advantages | Limitations |
|---|---|---|
| Single-record publishing | Simple failure handling and lower batching latency | Higher request overhead |
| Batch publishing | Better request efficiency and throughput | Partial failures and more complex retries |
| Buffered publishing | Efficient for sustained traffic | Adds buffering latency and memory usage |
| Parallel publishing | Higher aggregate throughput | More complex ordering and retry behavior |

### Producer Concurrency

Multiple producer workers can publish concurrently.

However, increasing concurrency without measuring shard capacity can increase throttling.

A production producer should use:

- Bounded worker pools.
- Controlled batch sizes.
- Backpressure when the stream is throttled.
- Per-shard or partition-key distribution analysis.
- Metrics for retry rate and publication latency.

### Aggregation

Kinesis Producer Library (KPL) supports aggregation and batching to improve producer efficiency.

Aggregation combines multiple user records into a Kinesis record. Consumers must deaggregate these records when using KPL aggregation.

Use KPL when high-volume workloads benefit from aggregation and the application can support its producer and consumer integration requirements.

Do not confuse KPL aggregation with the `PutRecords` API:

| Capability | PutRecords | KPL aggregation |
|---|---|---|
| Combines multiple API entries in one request | Yes | Can batch requests |
| Combines multiple user records into one Kinesis record | No | Yes |
| Consumer deaggregation required | No | Yes, when aggregation is used |
| Primary benefit | Request efficiency | Improved throughput and reduced per-record overhead |

## Monitoring Producer Operations

Producer monitoring should cover publication success, throttling, retries, latency, and data distribution.

### Important CloudWatch Metrics

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming payload volume |
| `IncomingRecords` | Measures accepted record count |
| `WriteProvisionedThroughputExceeded` | Identifies write throttling |
| `PutRecord.Success` | Tracks successful single-record API calls |
| `PutRecords.Success` | Tracks successful batch API calls |
| `PutRecords.FailedRecords` | Tracks failed records in batch requests |
| `PutRecords.ThrottledRecords` | Tracks throttled records |
| `PutRecords.TotalRecords` | Tracks records submitted through batch API calls |

Some producer-side metrics are emitted by SDK or producer libraries rather than being native Kinesis stream metrics. Configure application telemetry accordingly.

### Application Metrics

Track at least:

- Records submitted.
- Records accepted.
- Failed records.
- Retry attempts.
- Retry exhaustion.
- Publication latency.
- Batch size.
- Throttling rate.
- Outbox backlog age.
- Duplicate event rate observed by consumers.

Use structured logs with event IDs and stream identifiers. Avoid logging sensitive payload data.

### Alerting

Useful alerts include:

- Sustained write throttling.
- Sudden increase in failed records.
- Outbox backlog exceeding its service-level objective.
- Publication latency exceeding the application threshold.
- Producer retry exhaustion.
- Unexpected drops in accepted record volume.

Correlate producer metrics with consumer iterator age. A successful producer does not guarantee that downstream consumers are keeping up.

## Security Considerations

### IAM Permissions

Producer workloads typically need `kinesis:PutRecord` or `kinesis:PutRecords`.

Example policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kinesis:PutRecord",
                "kinesis:PutRecords",
                "kinesis:DescribeStreamSummary"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
        }
    ]
}
```

Apply least privilege by restricting permissions to the required stream ARN.

### Credential Management

- Use ECS task roles, EKS IAM Roles for Service Accounts or EKS Pod Identity, EC2 instance profiles, or Lambda execution roles.
- Avoid static credentials in source code and container images.
- Use IAM policies that separate producer permissions from stream administration.
- Rotate credentials when using external credential systems.
- Audit access and configuration changes through CloudTrail.

### Payload Security

- Do not publish passwords, access tokens, or unnecessary personal information.
- Encrypt sensitive payloads when application-level encryption is required.
- Use Kinesis server-side encryption for stream data at rest.
- Use TLS for requests in transit.
- Apply data retention policies appropriate to the sensitivity of the event data.

## Cost and Reliability Considerations

### Cost

Producer-related costs depend on the stream's capacity mode and usage.

Consider:

- Provisioned shard capacity or on-demand throughput.
- API request volume.
- Enhanced monitoring.
- Extended data retention.
- KPL aggregation and producer infrastructure.
- Downstream consumer and delivery costs.

Batching can reduce request overhead, but it does not remove the stream's data-ingestion capacity requirements.

### Reliability

A reliable producer should:

- Use bounded retries with exponential backoff and jitter.
- Retry only failed records from partial batch responses.
- Preserve stable event identifiers.
- Persist publication intent when business correctness requires it.
- Avoid unbounded in-memory queues.
- Apply backpressure when downstream capacity is constrained.
- Monitor and alert on failed publication.
- Use consumer-side idempotency.

### Disaster Recovery

Kinesis streams are regional resources. Successful publication in one Region does not automatically replicate the record to another Region.

For multi-Region producer architectures:

- Define the primary and recovery stream.
- Implement an explicit replication mechanism.
- Preserve event IDs across Regions.
- Define producer failover behavior.
- Avoid uncontrolled dual publishing.
- Validate consumer idempotency during replay.
- Test recovery procedures and regional capacity.

## Common Mistakes and Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Ignoring `FailedRecordCount` | Partial batch failures are lost | Inspect every record result |
| Retrying the entire batch | Successfully accepted records may be duplicated | Retry only failed records |
| Using a constant partition key | Creates a hot shard | Use a high-cardinality distribution strategy |
| Assuming global ordering | Events from different shards can be processed independently | Design ordering around partition keys |
| Assuming `PutRecords` preserves order | Batch records and retries can be reordered | Serialize publication when ordering is required |
| Treating API acceptance as business completion | Consumers may not have processed the event | Track downstream processing separately |
| Using unbounded retries | Causes resource exhaustion and increased latency | Apply retry limits and deadlines |
| Ignoring ambiguous network timeouts | Retrying may publish duplicates | Use stable event IDs and idempotent consumers |
| Publishing large payloads directly | Increases transfer and processing overhead | Store large objects in S3 and publish references |
| Creating a client per request | Adds connection and initialization overhead | Reuse SDK clients |
| Publishing before database commit | Can create events for rolled-back operations | Use a transactional outbox |
| Assuming shard scaling fixes hot keys | Traffic may remain concentrated | Analyze partition-key distribution |

## Producer API Reference

| API or command | Purpose |
|---|---|
| `PutRecord` | Publish one record |
| `PutRecords` | Publish multiple records |
| `put-record` | AWS CLI interface for `PutRecord` |
| `put-records` | AWS CLI interface for `PutRecords` |
| `DescribeStreamSummary` | Inspect stream configuration |
| `ListShards` | Inspect shard topology |

Useful AWS CLI commands:

```bash
aws kinesis put-record \
    --stream-name orders-stream \
    --partition-key order-10025 \
    --data '{"event_type":"order.created"}' \
    --region ap-south-1
```

```bash
aws kinesis put-records \
    --stream-name orders-stream \
    --records file://records.json \
    --region ap-south-1
```

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

## Key Takeaways

- `PutRecord` publishes individual records, while `PutRecords` supports efficient batch ingestion with per-record partial failures.
- Partition-key design determines shard distribution and is fundamental to throughput and per-key ordering.
- Producers must handle throttling, ambiguous network failures, bounded retries, and duplicate publication.
- Transactional outbox patterns protect publication intent when Kinesis events must follow committed database transactions.
- Monitor producer success, throttling, retries, latency, and consumer lag as one end-to-end streaming pipeline.