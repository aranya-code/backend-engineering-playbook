# 05- Consumer Commands and APIs

## Overview

Amazon Kinesis Data Streams provides APIs that allow consumer applications to retrieve records from streams, process events, and maintain progress through checkpoints or sequence numbers.

Consumers are responsible for reading records, handling shard topology changes, managing processing state, and recovering from failures without losing business events.

Kinesis supports two primary consumption approaches:

- **Shared-throughput consumers:** Retrieve records using `GetShardIterator` and `GetRecords`.
- **Enhanced fan-out consumers:** Subscribe to a shard using `SubscribeToShard` and receive records through an HTTP/2 event stream.

The choice affects throughput isolation, latency, consumer coordination, and operational complexity.

## Consumer Architecture

A typical consumer reads records from Kinesis, validates them, performs business processing, and persists the result.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Shard Discovery]
    B --> C[Shard Iterator or Subscription]
    C --> D[Consumer Worker]
    D --> E[Deserialize and Validate]
    E --> F[Business Processing]
    F --> G[PostgreSQL or Downstream API]
    G --> H[Checkpoint Progress]
    H --> C
```

A production consumer must handle:

- Shard discovery and lifecycle changes.
- Record retrieval and pagination.
- Checkpoint management.
- Duplicate delivery.
- Processing failures.
- Consumer lag.
- Parent-child shard dependencies.
- Backpressure from downstream systems.

A successful record retrieval does not mean that the application has durably processed the record.

## Consumer API Fundamentals

### Kinesis Record Structure

A retrieved Kinesis record contains metadata and the original payload.

| Field | Description |
|---|---|
| `SequenceNumber` | Sequence number assigned to the record |
| `ApproximateArrivalTimestamp` | Approximate time the record arrived in Kinesis |
| `Data` | Binary payload |
| `PartitionKey` | Partition key supplied by the producer |
| `EncryptionType` | Encryption type associated with the record |

Example response record:

```json
{
    "SequenceNumber": "496...",
    "ApproximateArrivalTimestamp": 1795168800.0,
    "Data": "eyJldmVudF90eXBlIjoib3JkZXIuY3JlYXRlZCJ9",
    "PartitionKey": "ORD-10025",
    "EncryptionType": "KMS"
}
```

The `Data` field is binary data. When using AWS CLI JSON output, it is represented as Base64-encoded content.

### Consumer Processing Lifecycle

A typical consumer lifecycle is:

1. Discover the stream's shards.
2. Obtain an iterator or subscribe to a shard.
3. Retrieve records.
4. Deserialize and validate the payload.
5. Execute business processing.
6. Persist the processing result.
7. Save the checkpoint.
8. Continue reading from the next position.

Checkpointing must follow successful durable processing. Saving progress before completing the business operation can cause data loss after a failure.

## Describe Stream and Discover Shards

Before consuming records, inspect the stream and identify its shards.

### Describe Stream Summary

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Useful fields include:

- `StreamStatus`
- `StreamModeDetails`
- `OpenShardCount`
- `RetentionPeriodHours`

A consumer should verify that the stream is available before attempting to read records.

### List Shards

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1
```

Retrieve only shard IDs:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].ShardId' \
    --output text
```

Retrieve shard lineage:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].{ShardId:ShardId,Parent:ParentShardId,AdjacentParent:AdjacentParentShardId}' \
    --output table
```

Shard discovery is not a one-time operation. Shards can be split or merged while consumers are running.

## GetShardIterator API

### Purpose

`GetShardIterator` obtains an iterator that identifies where a consumer should begin reading within a shard.

The iterator is a temporary reference to a position in a shard, not a durable checkpoint.

Use it when implementing consumers based on the shared-throughput `GetRecords` API.

### Iterator Types

| Iterator type | Behavior |
|---|---|
| `TRIM_HORIZON` | Starts at the oldest available retained record |
| `LATEST` | Starts at the end of the shard and reads new records |
| `AT_SEQUENCE_NUMBER` | Starts at the specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Starts immediately after the specified sequence number |
| `AT_TIMESTAMP` | Starts at the specified timestamp |

### Retrieve an Iterator from the Beginning

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type TRIM_HORIZON \
    --region ap-south-1
```

Use `TRIM_HORIZON` when historical retained records must be processed.

### Retrieve an Iterator from the Latest Position

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type LATEST \
    --region ap-south-1
```

Use `LATEST` when the application only needs records arriving after the iterator is established.

This can skip records that arrived before the consumer started.

### Retrieve an Iterator at a Sequence Number

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type AT_SEQUENCE_NUMBER \
    --starting-sequence-number 496... \
    --region ap-south-1
```

To start immediately after a sequence number:

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type AFTER_SEQUENCE_NUMBER \
    --starting-sequence-number 496... \
    --region ap-south-1
```

### Retrieve an Iterator at a Timestamp

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type AT_TIMESTAMP \
    --timestamp 2026-11-20T10:00:00Z \
    --region ap-south-1
```

Timestamp-based reads are useful for replay and recovery workflows.

The timestamp is interpreted against the records available in the shard's retention window.

### Iterator Expiration

Shard iterators expire after a short period, currently five minutes.

Consumers should use the next iterator returned by `GetRecords` rather than storing an iterator as long-term progress.

Persist sequence numbers or application-managed checkpoints when durable recovery is required.

## GetRecords API

### Purpose

`GetRecords` retrieves records using a shard iterator.

It is the primary read operation for shared-throughput consumers.

### AWS CLI Syntax

```bash
aws kinesis get-records \
    --shard-iterator "$SHARD_ITERATOR" \
    --limit 100 \
    --region ap-south-1
```

The response contains:

- Retrieved records.
- The next shard iterator.
- Milliseconds behind the latest record.
- The number of records returned.

Example response:

```json
{
    "Records": [
        {
            "SequenceNumber": "496...",
            "ApproximateArrivalTimestamp": 1795168800.0,
            "Data": "eyJldmVudF90eXBlIjoib3JkZXIuY3JlYXRlZCJ9",
            "PartitionKey": "ORD-10025"
        }
    ],
    "NextShardIterator": "AAAA...",
    "MillisBehindLatest": 250,
    "ChildShards": []
}
```

The next iterator is used for subsequent reads.

### Retrieve Records Continuously

A consumer must repeatedly call `GetRecords` using the latest iterator.

```mermaid
flowchart TD
    A[GetShardIterator] --> B[GetRecords]
    B --> C[Process Records]
    C --> D[Persist Checkpoint]
    D --> E{Next Iterator Available?}
    E -->|Yes| B
    E -->|No| F[Shard Completed or Iterator Unavailable]
```

For a continuously active shard, the consumer normally continues polling.

When no records are returned, the consumer should wait before polling again. Aggressive polling can exhaust the per-shard read transaction allowance.

### GetRecords Limits

For shared-throughput reads, commonly documented limits include:

| Limit | Value |
|---|---:|
| Maximum records per call | 10,000 |
| Maximum returned payload per call | 10 MiB |
| Maximum read throughput per shard | 2 MiB/s |
| Maximum read transactions per shard | 5 calls/s |

These limits are subject to service quotas and current AWS documentation.

The 10,000-record limit is a maximum, not a guaranteed batch size. The actual response can contain fewer records because of available data and throughput constraints.

### MillisBehindLatest

`MillisBehindLatest` indicates how far the consumer is behind the latest available record.

Interpretation:

| Value | Meaning |
|---|---|
| Near zero | Consumer is close to the latest records |
| Increasing | Consumer may be falling behind |
| Persistently high | Consumer capacity or downstream processing may be insufficient |

Use this value together with processing latency and CloudWatch iterator-age metrics.

## Decode Kinesis Records

Kinesis returns record payloads as binary data.

When retrieving records through AWS CLI, the data is represented in Base64 form.

Example:

```bash
aws kinesis get-records \
    --shard-iterator "$SHARD_ITERATOR" \
    --region ap-south-1 \
    --query 'Records[].Data' \
    --output text
```

Decode a Base64 payload:

```bash
echo 'eyJldmVudF90eXBlIjoib3JkZXIuY3JlYXRlZCJ9' \
    | base64 --decode
```

Expected output:

```json
{"event_type":"order.created"}
```

On Windows PowerShell:

```powershell
[Text.Encoding]::UTF8.GetString(
    [Convert]::FromBase64String(
        "eyJldmVudF90eXBlIjoib3JkZXIuY3JlYXRlZCJ9"
    )
)
```

Do not assume every record contains UTF-8 JSON. Validate the event format and handle malformed payloads explicitly.

## Boto3 Consumer Implementation

### Initialize the Kinesis Client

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

Reuse the client across consumer operations. Avoid creating a new SDK client for every polling request.

### Obtain a Shard Iterator

```python
def get_shard_iterator(
    client,
    stream_name: str,
    shard_id: str,
    iterator_type: str = "TRIM_HORIZON",
) -> str:
    response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType=iterator_type,
    )

    return response["ShardIterator"]
```

For sequence-based recovery:

```python
def get_iterator_after_sequence(
    client,
    stream_name: str,
    shard_id: str,
    sequence_number: str,
) -> str:
    response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType="AFTER_SEQUENCE_NUMBER",
        StartingSequenceNumber=sequence_number,
    )

    return response["ShardIterator"]
```

### Read Records

```python
def get_records(
    client,
    shard_iterator: str,
    limit: int = 1000,
) -> dict:
    return client.get_records(
        ShardIterator=shard_iterator,
        Limit=limit,
    )
```

### Deserialize Records

```python
import json
from typing import Any


def deserialize_record(record: dict[str, Any]) -> dict:
    payload = record["Data"].decode("utf-8")

    event = json.loads(payload)

    if not isinstance(event, dict):
        raise ValueError("Expected a JSON object.")

    return {
        "event": event,
        "sequence_number": record["SequenceNumber"],
        "partition_key": record["PartitionKey"],
        "arrival_timestamp": record.get(
            "ApproximateArrivalTimestamp"
        ),
    }
```

Validate the event schema before business processing. Consider versioned event contracts to support backward-compatible deployments.

### Basic Polling Loop

```python
import time


def consume_shard(
    client,
    stream_name: str,
    shard_id: str,
) -> None:
    iterator = get_shard_iterator(
        client,
        stream_name,
        shard_id,
        "TRIM_HORIZON",
    )

    while iterator:
        response = client.get_records(
            ShardIterator=iterator,
            Limit=1000,
        )

        records = response.get("Records", [])

        for record in records:
            event = deserialize_record(record)

            process_event(event["event"])

        iterator = response.get("NextShardIterator")

        if not records:
            time.sleep(0.2)
```

This is a basic polling example. It does not implement durable checkpoints, graceful shutdown, shard discovery, parent-child coordination, or complete failure recovery.

A production consumer should persist progress and resume from a durable checkpoint rather than always restarting from `TRIM_HORIZON`.

## Checkpointing and Recovery

### What Is a Checkpoint?

A checkpoint records the last successfully processed position in a shard.

It allows a consumer to resume after a restart without intentionally replaying the entire retained stream.

For custom consumers, checkpoint data can be stored in PostgreSQL, DynamoDB, or another durable coordination store.

A checkpoint should include:

- Stream identity.
- Shard ID.
- Last successfully processed sequence number.
- Consumer identity or processing version.
- Checkpoint timestamp.

Example PostgreSQL table:

```sql
CREATE TABLE kinesis_checkpoints (
    stream_name VARCHAR(200) NOT NULL,
    shard_id VARCHAR(200) NOT NULL,
    sequence_number VARCHAR(128) NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (stream_name, shard_id)
);
```

### Correct Processing Order

The recommended order is:

1. Retrieve records.
2. Validate records.
3. Execute business processing.
4. Commit durable business state.
5. Persist the checkpoint.
6. Retrieve the next batch.

If a process crashes after business processing but before checkpoint persistence, records may be processed again.

This is expected in at-least-once processing systems. Business operations must be idempotent.

### Checkpointing After a Batch

Checkpointing after every record reduces replay after failure but increases checkpoint-write overhead.

Checkpointing after a batch reduces storage overhead but can cause the entire batch to be replayed if the consumer crashes before saving progress.

Choose a checkpoint frequency based on:

- Processing cost.
- Acceptable replay volume.
- Checkpoint-store throughput.
- Business idempotency.
- Recovery-time objectives.

### Idempotent Processing

Use stable event IDs and durable uniqueness constraints.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The event insertion and business state change should occur in the same database transaction.

This prevents a replayed event from repeating the same business operation.

## Shard Lifecycle and Consumer Coordination

### Open and Closed Shards

Shards can become closed after a split or merge.

A closed shard can still contain records that a consumer must process.

Consumers should:

- Finish processing available records.
- Detect shard closure.
- Discover child shards.
- Respect parent-child processing dependencies.
- Persist the final checkpoint.

### Parent-Child Relationships

A split creates child shards from a parent shard. A merge creates a child shard from two parent shards.

```mermaid
flowchart TD
    P[Parent Shard] --> A[Child Shard A]
    P --> B[Child Shard B]

    A --> C[Consumer Worker A]
    B --> D[Consumer Worker B]
```

If the application requires ordering across shard lineage, it must finish the relevant parent processing before processing child shards.

Custom consumers must implement this coordination explicitly.

### Shard Discovery

A custom consumer should periodically call `ListShards` and compare the returned topology with its known shard state.

Avoid assuming that the set of shards discovered at application startup remains valid for the lifetime of the process.

## Enhanced Fan-Out Consumers

### What Is Enhanced Fan-Out?

Enhanced fan-out provides dedicated read throughput for registered consumers.

Instead of sharing the standard shard read throughput, each registered enhanced fan-out consumer can receive up to 2 MiB/s per shard.

Records are delivered through an HTTP/2 event stream using `SubscribeToShard`.

Use enhanced fan-out when:

- Multiple independent applications consume the same stream.
- Shared read throughput becomes a bottleneck.
- Lower-latency record delivery is required.
- Consumers need isolated read capacity.

### Shared Throughput vs Enhanced Fan-Out

| Capability | Shared throughput | Enhanced fan-out |
|---|---|---|
| Read API | `GetRecords` | `SubscribeToShard` |
| Throughput | Shared per shard | Dedicated per registered consumer |
| Delivery | Polling | Push-style HTTP/2 event stream |
| Consumer coordination | Application-managed or KCL | Consumer registration and subscription |
| Operational complexity | Lower for simple consumers | Higher |
| Best suited for | Small consumer workloads | Multiple high-throughput consumers |

Enhanced fan-out has additional cost and registration considerations.

### Register a Consumer

```bash
aws kinesis register-stream-consumer \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --consumer-name order-analytics-consumer \
    --region ap-south-1
```

Registration is asynchronous.

Inspect the consumer:

```bash
aws kinesis describe-stream-consumer \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --consumer-name order-analytics-consumer \
    --region ap-south-1
```

Wait until the consumer reaches the `ACTIVE` state before subscribing.

### List Registered Consumers

```bash
aws kinesis list-stream-consumers \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

### Deregister a Consumer

```bash
aws kinesis deregister-stream-consumer \
    --consumer-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream:consumer:order-analytics-consumer:1234567890 \
    --region ap-south-1
```

Deregister consumers that are no longer required. Consumer registrations have service quotas and can affect operational management.

## SubscribeToShard API

### Purpose

`SubscribeToShard` establishes an enhanced fan-out subscription to a shard.

The API uses an HTTP/2 event stream. Records are delivered through subscription events rather than retrieved through repeated `GetRecords` polling.

### AWS CLI/API Considerations

The standard AWS CLI exposes the `subscribe-to-shard` operation:

```bash
aws kinesis subscribe-to-shard \
    --consumer-arn "$CONSUMER_ARN" \
    --shard-id shardId-000000000000 \
    --starting-position Type=TRIM_HORIZON \
    --region ap-south-1
```

The operation establishes a streaming response. It is not equivalent to a normal request returning one JSON document.

For production enhanced fan-out applications, use an AWS SDK that supports the Kinesis HTTP/2 event stream interface.

### Starting Positions

The subscription supports starting positions such as:

| Position | Behavior |
|---|---|
| `TRIM_HORIZON` | Start from the oldest retained record |
| `LATEST` | Start from new records |
| `AT_SEQUENCE_NUMBER` | Start at a specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Start after a specified sequence number |
| `AT_TIMESTAMP` | Start from a timestamp |

### Subscription Lifecycle

An enhanced fan-out subscription session is finite and must be renewed or re-established when it expires.

Consumers should:

- Handle stream completion.
- Reconnect when required.
- Resume from durable processing progress.
- Avoid assuming the subscription is permanent.
- Handle transient network failures.

The application must maintain its own durable checkpoint state.

## Enhanced Fan-Out with Boto3

### Subscribe to a Shard

Boto3 exposes the event-stream response through `EventStream`.

```python
import boto3
from botocore.config import Config

config = Config(
    connect_timeout=5,
    read_timeout=70,
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
    config=config,
)


def subscribe_to_shard(
    client,
    consumer_arn: str,
    shard_id: str,
    sequence_number: str | None = None,
):
    starting_position = (
        {
            "Type": "AFTER_SEQUENCE_NUMBER",
            "SequenceNumber": sequence_number,
        }
        if sequence_number
        else {
            "Type": "TRIM_HORIZON",
        }
    )

    return client.subscribe_to_shard(
        ConsumerARN=consumer_arn,
        ShardId=shard_id,
        StartingPosition=starting_position,
    )
```

### Process Subscription Events

```python
import json


def process_subscription(
    response: dict,
) -> None:
    event_stream = response["EventStream"]

    for event in event_stream:
        if "SubscribeToShardEvent" not in event:
            continue

        shard_event = event["SubscribeToShardEvent"]

        for record in shard_event.get("Records", []):
            payload = json.loads(
                record["Data"].decode("utf-8")
            )

            process_event(payload)
```

`process_event` represents the application's durable processing operation.

A production implementation must also handle:

- Subscription exceptions.
- Event-stream completion.
- Reconnection.
- Checkpoint persistence.
- Session renewal.
- Shard closure.
- Parent-child dependencies.

Do not treat the iterator returned by the event stream as a durable checkpoint.

## Kinesis Client Library

### Purpose

Kinesis Client Library (KCL) provides a framework for building distributed consumers.

It manages important coordination responsibilities:

- Shard discovery.
- Shard lease management.
- Worker coordination.
- Checkpoint storage.
- Parent-child shard dependencies.
- Recovery after worker failure.

KCL is useful when multiple consumer workers must coordinate processing across a dynamically changing shard topology.

### Lease Coordination

KCL uses a coordination store, commonly DynamoDB, to manage shard leases and checkpoints.

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[KCL Worker 1]
    A --> C[KCL Worker 2]
    B --> D[DynamoDB Lease Table]
    C --> D
    B --> E[Business Processing]
    C --> F[Business Processing]
```

Each worker acquires leases for shards and processes records associated with those leases.

When a worker fails, another worker can acquire its leases and resume from the stored checkpoint.

### KCL Responsibilities vs Application Responsibilities

| Responsibility | KCL | Application |
|---|---|---|
| Shard discovery | Yes | No |
| Lease coordination | Yes | No |
| Checkpoint management | Provides framework | Chooses safe checkpoint points |
| Record deserialization | No | Yes |
| Business processing | No | Yes |
| Idempotency | No | Yes |
| Downstream transactions | No | Yes |
| Business failure handling | No | Yes |

KCL does not make arbitrary business side effects exactly once.

### Python Consumer Considerations

KCL is primarily a Java-based library. Python applications can integrate with KCL through supported multi-language or deployment approaches, but the operational complexity should be evaluated.

For Python workloads, consider:

- A Java KCL worker that invokes Python processing through a defined integration boundary.
- A custom Boto3 consumer for simple workloads with carefully implemented coordination.
- A managed consumer integration where it satisfies the application's processing requirements.

Avoid implementing custom distributed shard coordination unless the workload justifies the additional complexity.

## Consumer Concurrency and Scaling

### Worker-per-Shard Model

A common consumer architecture assigns one worker to each shard.

```text
Kinesis Stream
    |
    +-- Shard 1 --> Worker 1
    |
    +-- Shard 2 --> Worker 2
    |
    +-- Shard 3 --> Worker 3
```

This simplifies processing and checkpoint ownership, but it can create operational overhead when shard counts are high.

### Shared Worker Pool

A worker pool can process multiple shards while maintaining independent checkpoint state.

This approach improves resource utilization but requires careful scheduling and coordination.

### Scaling Considerations

Consumer capacity depends on:

- Number of shards.
- Record arrival rate.
- Average record size.
- Processing duration.
- Downstream database throughput.
- External API rate limits.
- Number of consumer applications.

Adding more workers does not necessarily increase throughput if the stream's shared read capacity or downstream database is already saturated.

### Backpressure

When downstream systems slow down, consumers should avoid unlimited buffering.

Use:

- Bounded queues.
- Controlled worker concurrency.
- Database connection limits.
- Retry queues or durable failure storage.
- Consumer lag monitoring.
- Graceful shutdown and lease handoff.

For example, a Python consumer that writes to PostgreSQL should limit concurrent database operations rather than creating one database connection per record.

## Error Handling and Retry Strategy

### Common Consumer Errors

| Error | Possible cause | Recommended handling |
|---|---|---|
| `ExpiredIteratorException` | Iterator expired | Obtain a new iterator from the last durable checkpoint |
| `ProvisionedThroughputExceededException` | Shared read capacity exceeded | Reduce polling or use enhanced fan-out |
| `ResourceNotFoundException` | Stream or shard does not exist | Verify stream identity and topology |
| `LimitExceededException` | API quota or request limit exceeded | Apply bounded backoff and review quotas |
| `KMSAccessDeniedException` | Missing KMS permissions | Review IAM and KMS key policy |
| `KMSDisabledException` | KMS key unavailable | Restore the key or use an approved recovery path |

### Retry Principles

- Retry transient service and network errors.
- Do not retry invalid payloads indefinitely.
- Recreate expired iterators from durable progress.
- Apply exponential backoff with jitter.
- Preserve event IDs across retries.
- Record permanently failed events.
- Make processing idempotent.

### Poison Messages

A poison message is a record that repeatedly fails processing.

Examples include:

- Invalid JSON.
- Unsupported event version.
- Missing required fields.
- Invalid business state.
- Downstream validation failures.

A consumer should isolate permanently failing records rather than allowing one record to block all processing indefinitely.

Possible strategies include:

- Store the original payload and metadata in a durable failure store.
- Publish the failure to an SQS dead-letter queue.
- Record the event ID, shard ID, and sequence number.
- Alert on repeated failures.
- Support controlled replay after remediation.

Do not checkpoint past a failed record unless the failure has been durably captured and the application explicitly permits skipping it.

## Monitoring Consumer Operations

### Important CloudWatch Metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Measures how far shared-throughput consumers lag behind |
| `ReadProvisionedThroughputExceeded` | Identifies shared read throttling |
| `OutgoingBytes` | Measures stream read volume |
| `OutgoingRecords` | Measures records delivered to consumers |
| `IncomingBytes` | Helps correlate producer activity |
| `IncomingRecords` | Helps correlate ingestion volume |

For enhanced fan-out consumers, monitor consumer-specific metrics and application-level processing latency.

### Application Metrics

Track:

- Records received.
- Records successfully processed.
- Records failed.
- Processing latency.
- Checkpoint latency.
- Current checkpoint sequence.
- Consumer lag.
- Retry count.
- Poison-message count.
- Active shard workers.
- Lease acquisition and loss.
- Downstream database errors.

### Alerting

Useful alerts include:

- Iterator age above the application SLO.
- Sustained read throttling.
- Consumer processing failure rate above threshold.
- Checkpoint progress stopped.
- Shard workers repeatedly restarting.
- Unprocessed shard backlog increasing.
- Failure-store volume exceeding expected limits.

A consumer that continues polling successfully can still be unhealthy if it is not making durable processing progress.

## Security Considerations

### IAM Permissions

Shared-throughput consumers commonly require:

| Permission | Purpose |
|---|---|
| `kinesis:DescribeStreamSummary` | Inspect stream configuration |
| `kinesis:ListShards` | Discover shards |
| `kinesis:GetShardIterator` | Obtain shard iterators |
| `kinesis:GetRecords` | Retrieve records |

Enhanced fan-out consumers additionally require:

| Permission | Purpose |
|---|---|
| `kinesis:DescribeStreamConsumer` | Inspect consumer registration |
| `kinesis:SubscribeToShard` | Subscribe to a shard |

Example policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kinesis:DescribeStreamSummary",
                "kinesis:ListShards",
                "kinesis:GetShardIterator",
                "kinesis:GetRecords"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
        }
    ]
}
```

Enhanced fan-out consumer permissions should also be scoped to the relevant registered consumer resource.

### KMS Permissions

For customer-managed KMS keys, consumers may require appropriate KMS permissions depending on the stream encryption configuration and access model.

Review both:

- IAM policies.
- KMS key policies and grants.

Do not assume that Kinesis read permissions alone are sufficient for every encrypted-stream configuration.

### Payload Security

- Validate event schemas.
- Avoid logging sensitive payloads.
- Restrict access to failure stores.
- Apply encryption at rest and in transit.
- Define retention and deletion policies.
- Prevent untrusted event payloads from triggering unsafe operations.

## Cost and Reliability Considerations

### Cost

Consumer-related costs can include:

- Shared or enhanced fan-out read capacity.
- Enhanced fan-out consumer registrations and data retrieval.
- Extended stream retention.
- DynamoDB lease-table activity for KCL.
- Consumer compute resources.
- Downstream database and storage operations.
- CloudWatch monitoring.

Enhanced fan-out should be selected based on throughput isolation and latency requirements, not simply because it is available.

### Reliability

A reliable consumer should:

- Use durable checkpoints.
- Process records idempotently.
- Handle shard lineage.
- Apply bounded retries.
- Isolate poison messages.
- Monitor processing progress.
- Use graceful shutdown.
- Recover from worker failure.
- Avoid unbounded in-memory buffering.

### Disaster Recovery

Kinesis consumers are Region-specific unless the application implements a cross-Region recovery architecture.

A recovery plan should define:

- How the recovery stream is populated.
- How consumer checkpoints are restored.
- How replayed events are deduplicated.
- How shard topology is rediscovered.
- How downstream dependencies are restored.
- How processing capacity is provisioned.
- How recovery is validated through tests.

## Common Mistakes and Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Starting with `LATEST` without evaluating history requirements | Older retained records may be skipped | Select the starting position deliberately |
| Treating an iterator as a checkpoint | Iterator expires | Persist sequence numbers or durable checkpoints |
| Polling continuously without delay | Read transaction limits can be exceeded | Use controlled polling |
| Checkpointing before processing completes | Records can be lost after failure | Checkpoint after durable processing |
| Assuming records are globally ordered | Cross-shard order is not guaranteed | Design ordering around partition keys |
| Ignoring closed shards | Records in historical shards may remain unprocessed | Drain parents and discover children |
| Ignoring duplicate delivery | Business operations may execute multiple times | Use durable idempotency |
| Treating `GetRecords` as a permanent subscription | Polling and iterator management are still required | Maintain the polling lifecycle |
| Assuming KCL provides exactly-once business processing | External side effects can still repeat | Implement application-level idempotency |
| Ignoring consumer lag | Backlog grows without detection | Monitor iterator age and processing latency |
| Using enhanced fan-out without need | Adds cost and operational complexity | Evaluate shared throughput first |
| Increasing workers without checking downstream capacity | Database or API bottlenecks remain | Scale the entire processing pipeline |

## Operational Checklist

Before deploying a consumer:

- [ ] Confirm the stream is active and in the expected Region.
- [ ] Choose the correct starting position.
- [ ] Define checkpoint storage and recovery behavior.
- [ ] Implement idempotent business processing.
- [ ] Handle expired iterators and transient errors.
- [ ] Implement shard discovery and lineage handling.
- [ ] Set bounded concurrency and backpressure.
- [ ] Define poison-message handling.
- [ ] Configure IAM and KMS permissions.
- [ ] Monitor iterator age and processing latency.
- [ ] Test worker restarts and checkpoint recovery.
- [ ] Test shard split and merge scenarios.
- [ ] Validate replay and disaster recovery procedures.

## Consumer API Reference

| API or command | Purpose |
|---|---|
| `DescribeStreamSummary` | Inspect stream configuration |
| `ListShards` | Discover shard topology |
| `GetShardIterator` | Obtain a position within a shard |
| `GetRecords` | Retrieve records using a shard iterator |
| `RegisterStreamConsumer` | Register an enhanced fan-out consumer |
| `DescribeStreamConsumer` | Inspect consumer registration |
| `ListStreamConsumers` | List registered consumers |
| `SubscribeToShard` | Subscribe to an enhanced fan-out shard |
| `DeregisterStreamConsumer` | Remove an enhanced fan-out consumer |

Useful AWS CLI commands:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1
```

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-stream \
    --shard-id shardId-000000000000 \
    --shard-iterator-type TRIM_HORIZON \
    --region ap-south-1
```

```bash
aws kinesis get-records \
    --shard-iterator "$SHARD_ITERATOR" \
    --limit 1000 \
    --region ap-south-1
```

```bash
aws kinesis list-stream-consumers \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1
```

## Key Takeaways

- Shared-throughput consumers use `GetShardIterator` and `GetRecords`, while enhanced fan-out consumers use `SubscribeToShard` over HTTP/2.
- Shard iterators are temporary references; durable recovery requires sequence-number-based checkpoints or a consumer coordination framework.
- Process records and commit business state before checkpointing, and use idempotency to handle replay and duplicate delivery.
- Production consumers must handle shard lineage, retries, poison messages, backpressure, and downstream capacity constraints.
- Monitor iterator age, processing latency, checkpoint progress, and throttling to detect consumer health problems.