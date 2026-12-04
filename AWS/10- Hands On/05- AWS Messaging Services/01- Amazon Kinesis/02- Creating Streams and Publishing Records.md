# 02- Creating Streams and Publishing Records

## Overview

Amazon Kinesis Data Streams is a managed streaming service for collecting, processing, and distributing real-time data records. It enables backend applications, event producers, and data platforms to publish continuous streams of events that multiple independent consumers can process.

Creating a stream and publishing records are the first operational steps in a Kinesis-based architecture. A production implementation must consider more than stream creation: capacity mode, shard distribution, partition-key design, record size, write throughput, retries, ordering, encryption, and monitoring all influence reliability and performance.

This document covers stream provisioning and record publishing using AWS CLI and Python Boto3, including production-oriented implementation patterns.

## Kinesis Data Streams Architecture

A Kinesis stream is a logical container for records. Records are distributed across shards, which provide the stream's write and read capacity.

A record contains:

- **Partition key:** Determines the shard to which Kinesis routes the record.
- **Data:** The application payload, represented as bytes.
- **Sequence number:** Assigned by Kinesis to identify the record within its shard.

```mermaid
flowchart TD
    A["Backend Services"] --> B["Producer Application"]
    B --> C["Kinesis Data Stream"]
    C --> D["Shard 1"]
    C --> E["Shard 2"]
    C --> F["Shard 3"]
    D --> G["Consumer Applications"]
    E --> G
    F --> G
    G --> H["PostgreSQL / S3 / Analytics"]
```

A stream can have multiple consumers. Consumers process records independently, allowing the same event stream to support different use cases.

For example, an order service can publish an `OrderCreated` event once. Separate consumers can update inventory, generate analytics, and trigger notifications.

## Creating a Kinesis Stream

### Choose a Capacity Mode

Kinesis Data Streams supports two capacity modes.

| Capacity mode | How capacity works | Suitable workloads |
|---|---|---|
| Provisioned | You explicitly configure the number of shards | Predictable workloads with known throughput |
| On-demand | AWS manages stream capacity based on traffic | Variable or unpredictable workloads |

**Provisioned mode** provides direct control over shard capacity. It is useful when traffic patterns are predictable and capacity planning is important.

**On-demand mode** removes manual shard provisioning. It is useful when traffic varies significantly or workload characteristics are not yet well understood.

Capacity mode affects cost and scaling behavior. Evaluate expected traffic, burst patterns, write distribution, and operational requirements before selecting one.

### Provisioned Shard Capacity

A provisioned shard supports approximately:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | 1 MB/second |
| Write records | 1,000 records/second |
| Shared read throughput | 2 MB/second |

These are shard-level service limits. Actual application throughput depends on record size, partition-key distribution, and consumer behavior.

For example, a stream with four provisioned shards has an aggregate write capacity of approximately:

- 4 MB/second.
- 4,000 records/second.

These are aggregate limits, not guarantees that every producer can use the full capacity. A hot partition key can overload an individual shard while other shards remain underutilized.

### Create a Provisioned Stream

Use `create-stream` to create a stream with a specified shard count.

```bash
aws kinesis create-stream \
    --stream-name orders-events \
    --shard-count 4 \
    --region ap-south-1
```

The command initiates stream creation. It does not mean the stream is immediately ready to accept records.

Wait until the stream becomes active:

```bash
aws kinesis wait stream-exists \
    --stream-name orders-events \
    --region ap-south-1
```

Inspect its status:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

A successfully created stream should report:

```json
{
    "StreamDescriptionSummary": {
        "StreamName": "orders-events",
        "StreamStatus": "ACTIVE",
        "StreamModeDetails": {
            "StreamMode": "PROVISIONED"
        },
        "RetentionPeriodHours": 24,
        "OpenShardCount": 4
    }
}
```

The response includes the stream ARN, status, capacity mode, retention period, and shard count.

### Create an On-Demand Stream

For workloads with unpredictable traffic, create an on-demand stream:

```bash
aws kinesis create-stream \
    --stream-name application-events \
    --stream-mode-details StreamMode=ON_DEMAND \
    --region ap-south-1
```

Wait for activation:

```bash
aws kinesis wait stream-exists \
    --stream-name application-events \
    --region ap-south-1
```

Inspect the capacity mode:

```bash
aws kinesis describe-stream-summary \
    --stream-name application-events \
    --region ap-south-1
```

On-demand mode automatically manages capacity, but it does not eliminate all scaling constraints. Sudden traffic increases, partition-key concentration, service quotas, and downstream consumer capacity still need consideration.

### Stream Creation Parameters

| Parameter | Purpose |
|---|---|
| `--stream-name` | Identifies the stream |
| `--shard-count` | Number of shards for provisioned mode |
| `--stream-mode-details` | Selects the stream capacity mode |
| `--region` | AWS Region in which the stream is created |

A stream cannot switch between Standard and FIFO because Kinesis Data Streams does not offer SQS-style FIFO queue types. Ordering is scoped to individual shards.

## Inspecting Streams and Shards

### List Streams

```bash
aws kinesis list-streams \
    --region ap-south-1
```

List streams with pagination when necessary:

```bash
aws kinesis list-streams \
    --limit 50 \
    --region ap-south-1
```

### Describe a Stream

```bash
aws kinesis describe-stream \
    --stream-name orders-events \
    --region ap-south-1
```

The response contains shard metadata and stream configuration.

For a more compact response:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

### List Shards

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

A shard response includes:

- Shard ID.
- Starting sequence number.
- Ending sequence number, if the shard is closed.
- Hash-key range.

A shard's hash-key range determines which partition-key hashes are routed to it.

### Understand Partition-Key Routing

Kinesis hashes a partition key to a numeric hash value and routes the record to the shard whose hash-key range contains that value.

```mermaid
flowchart TD
    A["Record: order_id=ORD-1001"] --> B["Partition Key: ORD-1001"]
    B --> C["MD5 Hash"]
    C --> D["Hash-Key Range Lookup"]
    D --> E["Target Shard"]
```

The partition key is therefore an important architectural decision.

For an order-processing stream, possible partition keys include:

| Partition key | Distribution behavior | Consideration |
|---|---|---|
| `order_id` | Distributes records across orders | Useful for per-order processing |
| `customer_id` | Groups a customer's events | Useful for per-customer ordering |
| `region` | Groups records by region | Can create hot shards |
| Constant value | Sends all records to one shard | Usually unsuitable for scalable workloads |

If multiple events for the same entity must be processed in order, use a stable entity identifier as the partition key.

For example, using `customer_id` ensures records with the same customer partition key are routed to the same shard at a given time. However, resharding can change shard mappings, and ordering is not globally guaranteed across the stream.

## Configuring Stream Retention

Kinesis retains records for a configurable period.

The default retention period is 24 hours. Retention can be increased up to 365 days.

Longer retention is useful when consumers may fall behind, need replay capability, or require additional recovery time.

### Inspect Retention

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.RetentionPeriodHours"
```

### Increase Retention

Set retention to seven days:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 168 \
    --region ap-south-1
```

### Decrease Retention

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 24 \
    --region ap-south-1
```

Retention changes affect how long records remain available for consumers. They do not replace durable archival storage.

For long-term storage, use a consumer that writes records to Amazon S3 or another durable data platform.

## Publishing Records

A producer publishes records to a stream using Kinesis write APIs.

The two primary APIs are:

| API | Purpose | Behavior |
|---|---|---|
| `PutRecord` | Publishes one record | Returns a sequence number and shard ID |
| `PutRecords` | Publishes multiple records | Supports batch publishing with partial failures |

Use `PutRecord` when individual publishing semantics or per-record sequence information are important.

Use `PutRecords` when publishing many independent records and reducing API request overhead is important.

### Record Structure

A record consists of:

```json
{
    "partition_key": "customer-1001",
    "data": {
        "event_type": "OrderCreated",
        "order_id": "ORD-1001",
        "customer_id": "customer-1001",
        "amount": 2499.50
    }
}
```

The application serializes the payload into bytes before sending it to Kinesis.

The partition key is supplied separately from the data payload.

### Publish a Single Record Using AWS CLI

Kinesis CLI commands accept record data as a string or binary input.

For a simple JSON payload:

```bash
aws kinesis put-record \
    --stream-name orders-events \
    --partition-key customer-1001 \
    --data '{"event_type":"OrderCreated","order_id":"ORD-1001","customer_id":"customer-1001","amount":2499.50}' \
    --region ap-south-1
```

Example response:

```json
{
    "ShardId": "shardId-000000000001",
    "SequenceNumber": "496..."
}
```

The sequence number identifies the record within its shard.

The shard ID identifies where Kinesis stored the record.

For production CLI workflows, use a file-based payload or SDK-based producer when payloads contain complex JSON, binary content, or require explicit encoding control.

### Publish a Record from a File

Create a payload file:

```json
{
    "event_type": "OrderCreated",
    "order_id": "ORD-1002",
    "customer_id": "customer-1002",
    "amount": 1799.00
}
```

Save it as `order-event.json`.

Publish it:

```bash
aws kinesis put-record \
    --stream-name orders-events \
    --partition-key customer-1002 \
    --data fileb://order-event.json \
    --region ap-south-1
```

`fileb://` reads the file as binary data. This is useful when the payload must be passed without shell escaping or text encoding transformations.

Kinesis record data is binary. For JSON applications, serialize the JSON document to UTF-8 bytes before publishing.

## Publishing Records with Python Boto3

Boto3 is suitable for integrating Kinesis producers into Django, FastAPI, Celery workers, and standalone Python services.

Install the SDK:

```bash
pip install boto3
```

Configure credentials through the AWS credential provider chain rather than embedding access keys in application code.

### Create a Kinesis Client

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
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
        max_pool_connections=50,
    ),
)
```

A reusable client avoids repeatedly creating connections and allows the SDK to manage connection pooling and retries.

For a long-running backend service, initialize the client during application startup and reuse it.

### Publish a Single Record

```python
import json
from datetime import UTC, datetime
from decimal import Decimal


def serialize_event(event: dict) -> bytes:
    return json.dumps(
        event,
        separators=(",", ":"),
        ensure_ascii=False,
    ).encode("utf-8")


def publish_order_event(
    client,
    stream_name: str,
    order_id: str,
    customer_id: str,
    amount: Decimal,
) -> dict:
    event = {
        "event_type": "OrderCreated",
        "event_version": 1,
        "event_id": order_id,
        "order_id": order_id,
        "customer_id": customer_id,
        "amount": str(amount),
        "occurred_at": datetime.now(UTC).isoformat(),
    }

    response = client.put_record(
        StreamName=stream_name,
        PartitionKey=customer_id,
        Data=serialize_event(event),
    )

    return {
        "shard_id": response["ShardId"],
        "sequence_number": response["SequenceNumber"],
    }
```

This implementation uses:

- UTF-8 JSON serialization.
- A stable partition key.
- An event identifier for downstream idempotency.
- A version field for schema evolution.
- UTC timestamps.
- SDK-managed retry configuration.

For financial or business-critical events, use a durable event identifier generated by the originating transaction rather than relying on a timestamp alone.

### Understand the Publishing Response

A successful `PutRecord` response contains:

| Field | Meaning |
|---|---|
| `ShardId` | Shard that received the record |
| `SequenceNumber` | Sequence number assigned to the record |

The sequence number is useful for tracking record position and implementing ordered publishing workflows.

It should not be treated as a globally unique event identifier. Use an application-level event ID for deduplication and correlation.

## Publishing Multiple Records with PutRecords

Batch publishing reduces the number of API requests required for high-throughput producers.

`PutRecords` supports up to 500 records per request, subject to the aggregate request-size limit of 10 MiB and individual record-size limits.

Each record contains its own partition key and payload.

### Batch Publishing Example

```python
from collections.abc import Iterable


def publish_batch(
    client,
    stream_name: str,
    events: Iterable[dict],
) -> dict:
    records = [
        {
            "PartitionKey": event["customer_id"],
            "Data": serialize_event(event),
        }
        for event in events
    ]

    if not records:
        return {
            "successful": 0,
            "failed": 0,
        }

    if len(records) > 500:
        raise ValueError("PutRecords supports at most 500 records per request")

    response = client.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_count = response["FailedRecordCount"]

    return {
        "successful": len(records) - failed_count,
        "failed": failed_count,
        "records": response["Records"],
    }
```

A critical behavior of `PutRecords` is that a request can partially succeed.

For example, a batch of 100 records may contain:

- 97 successful records.
- 3 failed records.

The producer must inspect individual record responses and retry only failed records.

### Handle Partial Failures

A production batch publisher should implement bounded retries with exponential backoff and jitter.

```python
import random
import time


def publish_batch_with_retry(
    client,
    stream_name: str,
    events: list[dict],
    max_attempts: int = 5,
) -> dict:
    pending = [
        {
            "PartitionKey": event["customer_id"],
            "Data": serialize_event(event),
        }
        for event in events
    ]

    successful = 0

    for attempt in range(max_attempts):
        if not pending:
            break

        response = client.put_records(
            StreamName=stream_name,
            Records=pending,
        )

        failed_records = []

        for record, result in zip(
            pending,
            response["Records"],
            strict=True,
        ):
            if "ErrorCode" in result:
                failed_records.append(record)
            else:
                successful += 1

        pending = failed_records

        if pending and attempt < max_attempts - 1:
            delay = min(2 ** attempt, 10)
            time.sleep(delay + random.uniform(0, 0.5))

    return {
        "successful": successful,
        "failed": len(pending),
        "unpublished_records": pending,
    }
```

This example retries records that Kinesis explicitly reports as failed. Production implementations must also handle exceptions from the API request itself, such as connection failures and service errors.

A request-level timeout can create an ambiguous outcome: Kinesis may have accepted some or all records even though the producer did not receive the response. Retrying an entire ambiguous batch can create duplicates.

Use application-level event IDs and downstream idempotency to handle duplicate delivery safely.

### Important PutRecords Behavior

- A batch can partially succeed.
- Failed records must be identified individually.
- Successful records must not be resent merely because another record failed.
- The API does not guarantee ordering among records in a batch.
- A retry can change the relative order in which records are accepted.
- A request-level exception may leave the producer uncertain about which records were accepted.

If strict ordering is required for related records, consider `PutRecord` with sequence-number coordination rather than relying on `PutRecords`.

## Record Size and Payload Design

Kinesis Data Streams supports records with data payloads up to 1 MiB.

The record payload is binary data. JSON serialization, compression, and application metadata affect the actual payload size.

A practical producer should validate payload size before publishing.

```python
MAX_RECORD_SIZE = 1024 * 1024


def validate_record_size(data: bytes) -> None:
    if len(data) > MAX_RECORD_SIZE:
        raise ValueError(
            f"Record exceeds the 1 MiB limit: {len(data)} bytes"
        )
```

Avoid placing large documents, images, or binary objects directly into stream records.

For large payloads, use an object-storage reference pattern:

1. Upload the large object to Amazon S3.
2. Publish an event containing the S3 bucket, object key, and metadata.
3. Let consumers retrieve the object when processing the event.

Example:

```json
{
    "event_type": "DocumentUploaded",
    "event_id": "evt-1001",
    "document_id": "doc-1001",
    "storage": {
        "bucket": "application-documents",
        "key": "documents/2026/11/doc-1001.pdf"
    }
}
```

This reduces stream payload size and separates event transport from large-object storage.

The consumer must have permission to retrieve the referenced object. Consider object lifecycle, versioning, encryption, and retention so that references remain valid for the required processing period.

## Partition-Key Design and Hot Shards

Partition-key distribution directly affects write throughput.

Kinesis hashes partition keys to route records to shards. If a large volume of records uses the same partition key, those records concentrate on one shard.

This is called a hot shard.

### Example: Poor Partition-Key Design

```python
response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey="orders",
    Data=payload,
)
```

Every record uses the same key. This concentrates traffic and can cause throttling.

### Better Partition-Key Design

```python
response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey=customer_id,
    Data=payload,
)
```

This distributes traffic across customers while keeping records for the same customer associated with the same partition key.

However, this approach assumes customer traffic is reasonably distributed. A single high-volume customer can still create a hot shard.

### Partition-Key Strategies

| Strategy | Distribution | Ordering implications |
|---|---|---|
| Customer ID | Distributed by customer | Preserves per-customer shard routing |
| Order ID | Distributed by order | Does not group different orders for one customer |
| Account ID | Distributed by account | Preserves account-level shard routing |
| Random key | Usually broad distribution | Does not preserve entity-level ordering |
| Composite key with suffix | Can spread high-volume entities | Can break ordering across suffixes |

Do not add random suffixes to a partition key without understanding the ordering requirement. Distributing one entity across multiple keys can improve throughput but removes the guarantee that its records are routed to the same shard.

## Ordering and Sequence Numbers

Kinesis guarantees ordering within a shard, not across the entire stream.

For records sharing a partition key, Kinesis routes them to the same shard under a stable shard mapping. Consumers can then process records in shard order.

However, ordering needs careful treatment:

- `PutRecords` does not guarantee ordering among records in the batch.
- Concurrent producers can publish records in an order different from the order in which business events occurred.
- Retries can change acceptance order.
- Resharding can change partition-key-to-shard mapping.
- Multiple shards do not provide a global ordering guarantee.

For strict per-entity ordering, use a controlled publishing strategy and a stable partition key. If sequence-number coordination is required, use `PutRecord` with `SequenceNumberForOrdering` and the previous sequence number for the same shard.

Example:

```python
response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey="customer-1001",
    Data=serialize_event(event),
)

sequence_number = response["SequenceNumber"]
```

The producer must maintain the relevant sequence-number state and coordinate concurrent writes appropriately before using sequence-number-based ordering.

Do not assume that receiving a sequence number automatically provides business-level ordering across independent producers.

## Configure Stream Encryption

Kinesis Data Streams supports server-side encryption using AWS-owned or customer-managed KMS keys.

Inspect encryption configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Enable server-side encryption with an AWS-owned key:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id alias/aws/kinesis \
    --region ap-south-1
```

For a customer-managed KMS key:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/example-key-id \
    --region ap-south-1
```

The KMS key must be in the same Region as the stream.

The producer and consumer identities may require appropriate KMS permissions depending on the encryption configuration and operation. The KMS key policy must also permit the required access.

Encryption at rest does not replace TLS in transit, IAM authorization, or application-level data protection.

## IAM Permissions for Producers

A producer needs permission to publish records to the target stream.

A minimal identity policy for a producer that uses both single-record and batch publishing:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublishToOrdersStream",
            "Effect": "Allow",
            "Action": [
                "kinesis:PutRecord",
                "kinesis:PutRecords"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
        }
    ]
}
```

For operational inspection, additional permissions may be required:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DescribeOrdersStream",
            "Effect": "Allow",
            "Action": [
                "kinesis:DescribeStream",
                "kinesis:DescribeStreamSummary"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
        }
    ]
}
```

Avoid granting `kinesis:*` to application producers.

Use IAM roles instead of static credentials:

- EC2 instance profiles.
- ECS task roles.
- EKS Pod Identity or IRSA.
- Lambda execution roles.

Separate producer permissions from stream administration permissions.

## Integrating Kinesis with Backend Services

A common architecture uses an application API to validate and persist a business transaction before publishing an event.

```mermaid
flowchart TD
    A["Client"] --> B["FastAPI / Django API"]
    B --> C["Validate Request"]
    C --> D["PostgreSQL Transaction"]
    D --> E["Outbox Table"]
    E --> F["Outbox Publisher Worker"]
    F --> G["Kinesis Data Stream"]
    G --> H["Consumer Service"]
    H --> I["PostgreSQL / Redis / S3"]
```

### Why Use the Transactional Outbox Pattern?

Publishing directly to Kinesis inside a database transaction creates a distributed consistency problem.

Consider this sequence:

1. The application commits an order to PostgreSQL.
2. The Kinesis publish request fails.
3. The order exists, but downstream consumers never receive the event.

The reverse sequence is also possible:

1. Kinesis accepts the event.
2. The database transaction fails.
3. Consumers receive an event for a transaction that was not committed.

A transactional outbox avoids this inconsistency by writing the business data and event record in the same database transaction.

A background worker publishes pending outbox records to Kinesis and marks them as published after successful acknowledgement.

The publisher must be idempotent because a crash after successful publishing but before updating the outbox row can cause the event to be published again.

### Example Outbox Table

```sql
CREATE TABLE event_outbox (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_event_outbox_pending
    ON event_outbox (created_at)
    WHERE published_at IS NULL;
```

### Example Publishing Worker

```python
def publish_outbox_event(client, stream_name, outbox_event):
    response = client.put_record(
        StreamName=stream_name,
        PartitionKey=str(outbox_event["aggregate_id"]),
        Data=serialize_event(outbox_event["payload"]),
    )

    return response["SequenceNumber"]
```

A production worker should:

- Claim pending rows safely using database locking or a lease.
- Avoid holding database transactions open during network calls.
- Apply bounded retries with backoff.
- Record attempt counts and error details.
- Mark events published only after receiving a successful response.
- Preserve stable event IDs across retries.
- Support recovery of abandoned claims.

A database commit and a Kinesis publish cannot be made atomic through a normal PostgreSQL transaction. The outbox provides reliable eventual publication, not a distributed exactly-once transaction.

## Monitoring Producer Performance

Kinesis publishes CloudWatch metrics under the `AWS/Kinesis` namespace.

Important producer metrics include:

| Metric | Meaning |
|---|---|
| `IncomingRecords` | Number of records successfully written |
| `IncomingBytes` | Incoming data volume |
| `PutRecord.Success` | Successful single-record writes |
| `PutRecords.SuccessfulRecords` | Successful records in batch requests |
| `PutRecords.FailedRecords` | Failed records in batch requests |
| `WriteProvisionedThroughputExceeded` | Write throughput throttling |

### Inspect Available Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

### Query Incoming Records

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-21T01:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Monitor Failed Batch Records

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name PutRecords.FailedRecords \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-21T01:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

Use CloudWatch metrics together with application-level metrics.

Useful application metrics include:

- Records attempted.
- Records successfully published.
- Records retried.
- Records permanently rejected.
- Publish latency.
- Batch size.
- Outbox backlog.
- Oldest unpublished event age.

CloudWatch service metrics may be delayed or aggregated. Do not use them as the only source of truth for application-level event delivery.

## Reliability and Failure Handling

A reliable producer must account for transient errors, throttling, ambiguous request outcomes, and downstream processing failures.

### Common Failure Scenarios

| Failure | Cause | Recommended handling |
|---|---|---|
| Provisioned throughput exceeded | Shard capacity exhausted | Retry with backoff; review partition-key distribution |
| Connection timeout | Network or service delay | Use bounded retries and idempotency |
| Invalid argument | Invalid stream, key, or record configuration | Validate before publishing |
| Resource not found | Incorrect stream name, ARN, or Region | Verify stream configuration |
| KMS access denied | Missing KMS permissions or key-policy access | Review IAM and KMS key policy |
| Partial batch failure | Some records rejected | Retry only failed records |
| Hot shard | Traffic concentrated on one partition key | Redesign partition-key distribution |

### Retry Strategy

A production producer should use:

- Bounded retry attempts.
- Exponential backoff.
- Random jitter.
- Explicit handling of throttling.
- Request-level exception handling.
- Dead-letter or durable storage for records that cannot be published.
- Application-level idempotency.

Avoid unbounded retry loops. They can increase load during an outage and delay recovery.

### Handle Unpublished Records

When retries are exhausted, do not silently discard failed records.

Persist them to a durable failure store, such as:

- PostgreSQL outbox records.
- Amazon S3.
- A dedicated retry queue.
- An operational failure table.

Include the original event ID, payload, error, attempt count, and timestamps so that the event can be investigated and replayed.

## Operational Best Practices

### Stream Provisioning

- Select provisioned or on-demand mode based on traffic predictability.
- Use separate streams for workloads with different throughput, retention, or access requirements.
- Provision enough shard capacity for expected traffic when using provisioned mode.
- Monitor shard utilization and throttling.
- Evaluate resharding and capacity changes before traffic increases.

### Producer Design

- Reuse Boto3 clients.
- Use stable, meaningful partition keys.
- Validate record size before publishing.
- Use `PutRecords` for independent high-volume records.
- Inspect every batch response.
- Retry failed records rather than blindly resending successful records.
- Use stable event IDs for idempotency.
- Keep payloads compact and versioned.

### Security

- Use IAM roles and least-privilege permissions.
- Enable server-side encryption.
- Use TLS for network communication.
- Restrict stream administration to deployment or platform roles.
- Avoid logging sensitive payload data.
- Review KMS key policies and rotation requirements.

### Scalability and Availability

- Monitor hot shards and write throttling.
- Avoid partition keys with highly skewed traffic.
- Use on-demand mode when workload variability justifies it.
- Design producers to tolerate transient service failures.
- Keep consumers independently scalable.
- Use S3 or another durable store for long-term retention and replay requirements.

### Cost Management

Kinesis costs depend on capacity mode, data volume, retention, enhanced fan-out, and other enabled features.

Review:

- Provisioned shard capacity.
- On-demand data ingestion and retrieval.
- Extended retention.
- Enhanced fan-out consumers.
- KMS usage.
- CloudWatch metrics, alarms, and dashboards.
- Data transfer and downstream storage.

A stream with excessive provisioned capacity can increase cost without improving application throughput if traffic is concentrated on a small number of partition keys.

## Common Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using a constant partition key | Creates a hot shard | Use a key based on the entity or workload |
| Assuming `PutRecords` is atomic | Some records may fail independently | Inspect every record response |
| Retrying the entire failed batch | Can duplicate successfully published records | Retry only known failed records |
| Ignoring ambiguous timeouts | A record may have been accepted despite the timeout | Use stable event IDs and idempotent consumers |
| Assuming global ordering | Kinesis ordering is shard-scoped | Design partition keys around ordering requirements |
| Publishing large documents directly | Increases payload size and throughput pressure | Store objects in S3 and publish references |
| Publishing inside a database transaction | Creates database-stream consistency problems | Use a transactional outbox |
| Treating sequence numbers as event IDs | Sequence numbers are shard-specific positions | Generate application-level event IDs |
| Relying only on CloudWatch metrics | Service metrics do not prove business completion | Add producer and consumer application metrics |
| Using static AWS credentials | Increases credential exposure risk | Use IAM roles |

## Stream Creation and Publishing Checklist

Before deploying a producer to production, verify the following:

- [ ] Stream name and Region are correct.
- [ ] Capacity mode matches the expected workload.
- [ ] Stream status is `ACTIVE`.
- [ ] Retention period meets recovery requirements.
- [ ] Partition-key distribution has been evaluated.
- [ ] Record payloads remain within size limits.
- [ ] Producer IAM permissions are scoped to the required stream.
- [ ] Server-side encryption is enabled where required.
- [ ] Boto3 client configuration includes appropriate timeouts and retries.
- [ ] Batch responses are inspected for partial failures.
- [ ] Ambiguous request outcomes are handled through idempotency.
- [ ] Unpublished records are persisted for recovery.
- [ ] CloudWatch and application-level monitoring are configured.
- [ ] Database-to-stream publishing uses an outbox when transactional consistency is required.

## Key Takeaways

- Kinesis Data Streams distributes records across shards; capacity mode and partition-key distribution determine effective write throughput.
- Partition keys control shard routing and are central to per-entity ordering and hot-shard prevention.
- `PutRecords` supports efficient batch publishing but allows partial failures and does not guarantee ordering within a batch.
- Reliable producers require bounded retries, stable event IDs, idempotency, and durable handling of unpublished records.
- Use a transactional outbox when publishing events from database-backed services to avoid losing events between database commits and stream publication.