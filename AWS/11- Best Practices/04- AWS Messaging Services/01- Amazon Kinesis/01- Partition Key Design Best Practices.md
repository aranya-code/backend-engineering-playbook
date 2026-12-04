# 01- Partition Key Design Best Practices

## Overview

Amazon Kinesis Data Streams uses partition keys to distribute records across shards. A partition key is a producer-supplied identifier that Kinesis hashes to determine the shard responsible for storing a record.

Partition key design directly affects:

- Write throughput and shard utilization.
- Read throughput and consumer parallelism.
- Ordering guarantees.
- Hot shard formation.
- Scaling behavior.
- Data distribution across consumers.

A poorly designed partition key can concentrate traffic on a small number of shards while other shards remain underutilized. Increasing the stream's shard count does not necessarily solve this problem because records with the same partition key continue to map to the same hash range.

Partition key selection should therefore be treated as an architectural decision rather than a field-selection detail.

## How Partition Keys Work

When a producer publishes a record, it supplies a partition key. Kinesis hashes that key using MD5 and maps the resulting hash value to a shard based on the shard's hash-key range.

```mermaid
flowchart TD
    A[Producer] --> B[Record with Partition Key]
    B --> C[MD5 Hash]
    C --> D[Partition Key Hash]
    D --> E{Shard Hash Range}
    E --> F[Shard 1]
    E --> G[Shard 2]
    E --> H[Shard 3]
```

For example, consider a stream containing three shards:

| Shard | Hash-key range |
|---|---|
| Shard 1 | Lower hash range |
| Shard 2 | Middle hash range |
| Shard 3 | Upper hash range |

A record with partition key `customer-123` always maps to the shard whose hash range contains the hash of that key, unless the stream's hash-range configuration changes.

The producer does not directly select a shard by specifying its shard ID. Kinesis performs the partition-key hashing and shard selection.

### Important Properties

- The partition key is required for each record.
- Its maximum length is 256 Unicode characters.
- The key is hashed to determine the destination shard.
- Records with the same partition key map to the same shard under the same hash-range configuration.
- Records with the same partition key can benefit from shard-level ordering.
- Different partition keys can still map to the same shard.
- Partition-key hashing does not guarantee equal traffic distribution.

## Choosing a Partition Key

A good partition key distributes traffic across shards while preserving the ordering requirements of the application.

The correct choice depends on the workload's access patterns and event relationships.

### Common Partition Key Candidates

| Candidate | Example | Typical suitability |
|---|---|---|
| Customer ID | `customer-123` | Good for customer-scoped ordering |
| Account ID | `account-456` | Good for account event streams |
| Device ID | `device-789` | Good for device telemetry |
| Order ID | `order-12345` | Good for order lifecycle events |
| Session ID | `session-abc` | Good for session-scoped events |
| Event ID | `event-xyz` | Can distribute traffic but does not preserve entity-level ordering |
| Timestamp | `2026-11-26` | Often poor when traffic concentrates on a time window |
| Static value | `events` | Poor because all records map to one partition key |

### Entity-Based Partitioning

Entity-based partitioning uses a stable business identifier as the partition key.

Examples:

```text
customer_id
account_id
device_id
order_id
```

Use this approach when events belonging to the same entity must be processed in order.

Example:

```json
{
  "partition_key": "customer-123",
  "event_type": "customer.profile.updated",
  "event_id": "evt-1001",
  "data": {
    "customer_id": "customer-123",
    "email": "user@example.com"
  }
}
```

A later event for the same customer uses the same partition key.

Advantages:

- Preserves shard-level ordering for records sharing the partition key.
- Groups related entity events within the same shard.
- Supports entity-oriented processing.
- Provides predictable partitioning behavior.

Limitations:

- High-volume entities can create hot shards.
- A single entity cannot be distributed across multiple shards while retaining the same partition key.
- Uneven entity activity can produce uneven shard utilization.

Use entity-based partitioning when ordering is more important than distributing every individual entity's traffic across multiple shards.

### Composite Partition Keys

A composite key combines multiple attributes to improve distribution or represent a more precise ordering boundary.

Examples:

```text
customer-123:region-east
account-456:transaction-group-2
device-789:telemetry-type-a
```

A composite key is useful when the application needs separate ordering domains within a larger business entity.

For example, a customer platform may process independent event categories separately:

```text
customer-123:billing
customer-123:notifications
customer-123:profile
```

This can distribute a high-volume customer's workload across multiple partition keys.

However, records with different composite keys no longer share the same partition-level ordering guarantee.

Use composite keys only when the application can safely process the resulting independent event streams.

### Randomized Partition Keys

Randomized keys distribute records across a larger number of partition keys.

Example:

```python
import uuid

partition_key = str(uuid.uuid4())
```

Advantages:

- Usually provides a large key space.
- Reduces concentration caused by a small number of repeated keys.
- Suitable for independent events that do not require entity-level ordering.

Limitations:

- Does not preserve ordering for related business entities.
- Makes entity-scoped processing less direct.
- Does not automatically guarantee perfectly uniform shard traffic.

Use randomized keys for independent telemetry, logs, or events where per-entity ordering is unnecessary.

## Partition Key Distribution

The number of distinct partition keys is important, but key cardinality alone does not guarantee balanced distribution.

A workload with thousands of keys can still have severe skew if a small number of keys generate most of the traffic.

### High Cardinality

High-cardinality partition keys provide many distinct values.

Example:

```text
customer-1001
customer-1002
customer-1003
customer-1004
```

This generally gives Kinesis more opportunities to distribute records across shards.

However, distribution still depends on the hash values and traffic volume associated with each key.

### Low Cardinality

Low-cardinality keys provide only a small number of distinct values.

Example:

```text
region-east
region-west
region-central
```

If the application has a large volume of traffic but only a few partition keys, some shards may receive disproportionate traffic.

Avoid using a small set of values as partition keys for high-throughput workloads unless the resulting shard concentration is intentional.

### Skewed Distribution

A skewed workload occurs when a small number of partition keys produce a disproportionately large share of records.

Example:

| Partition key | Percentage of records |
|---|---:|
| customer-1001 | 55% |
| customer-1002 | 15% |
| customer-1003 | 10% |
| Remaining customers | 20% |

Even with many distinct customer IDs, the first customer can dominate one shard.

This is a workload-distribution problem, not necessarily a shard-count problem.

## Hot Shard Prevention

A hot shard receives disproportionately high traffic compared with other shards.

It can become a throughput bottleneck even when the stream has sufficient aggregate capacity.

### Common Causes

- A highly active customer or account.
- Static partition keys.
- Low-cardinality partition-key values.
- Time-based keys during concentrated traffic periods.
- Uneven producer workloads.
- A small number of high-volume devices.

### Detection

Monitor:

- Incoming bytes per shard.
- Incoming records per shard.
- Write throttling.
- Read throttling.
- Consumer lag and processing latency.
- Uneven shard utilization.

CloudWatch stream-level metrics can indicate aggregate pressure, but identifying a hot shard generally requires examining shard-level metrics and application-side partition-key traffic.

### Mitigation Strategies

| Strategy | How it works | Trade-off |
|---|---|---|
| Improve key cardinality | Uses more distinct partition keys | May change ordering boundaries |
| Composite keys | Splits an entity into independent logical groups | Ordering across groups is not guaranteed |
| Key salting | Adds a suffix to distribute a hot entity's records | Requires downstream reconstruction |
| On-demand capacity | Adjusts stream capacity automatically within service limits | Does not remove a single-key partitioning bottleneck |
| Provisioned shard scaling | Increases available shard capacity | A hot key can remain concentrated on one shard |
| Workload isolation | Separates high-volume workloads into different streams | Adds operational complexity |

### Key Salting

Key salting adds a controlled suffix to a hot entity's partition key.

Instead of:

```text
customer-123
```

Use:

```text
customer-123:0
customer-123:1
customer-123:2
customer-123:3
```

A producer can select a suffix using a stable hash or a controlled distribution strategy.

Example:

```python
import hashlib

SALT_BUCKETS = 4


def partition_key_for_customer(
    customer_id: str,
    event_id: str,
) -> str:
    digest = hashlib.sha256(
        event_id.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(digest[:4], "big") % SALT_BUCKETS

    return f"{customer_id}:{bucket}"
```

This approach can distribute a hot customer's events across multiple partition keys.

However, it changes the ordering model:

- Events for one customer can be written to different shards.
- Global ordering for that customer is no longer guaranteed.
- Consumers may need to merge events or coordinate processing.
- A downstream system may need sequence numbers or version checks.

Use key salting only when the application can tolerate or explicitly manage the resulting ordering behavior.

## Ordering and Partition Key Design

Kinesis ordering guarantees are tied to shard processing, not arbitrary business entities across an entire stream.

Records sharing a partition key map to the same shard under the same hash-range configuration. Their ordering should be interpreted in the context of their sequence numbers and the producer's successful write operations.

### Ordering Requirements

Before selecting a partition key, identify the required ordering boundary.

| Requirement | Recommended strategy |
|---|---|
| Per-customer ordering | Customer ID |
| Per-account ordering | Account ID |
| Per-order lifecycle ordering | Order ID |
| Per-device ordering | Device ID |
| Independent event processing | High-cardinality or randomized key |
| High-volume entity with independent substreams | Composite or salted key |

Do not assume that records with different partition keys will be processed in a predictable relative order.

### Ordering Across Multiple Shards

Consumers often process multiple shards concurrently.

Consequently:

- Ordering within a shard can be maintained by a consumer that processes records sequentially.
- Different shards can be processed independently.
- Parallel processing within a shard can reorder completion unless the application coordinates it.
- Asynchronous downstream operations can complete in a different order from record retrieval.

If business correctness requires strict ordering, preserve the ordering boundary throughout the consumer implementation.

## Partition Key Design for Backend Systems

Partition key selection should reflect the business entity and event-processing model.

### E-Commerce Order Processing

For order lifecycle events:

```text
order-10001
order-10002
order-10003
```

Use `order_id` when events for an individual order must remain ordered.

Example events:

```text
order.created
order.payment_authorized
order.shipped
order.delivered
```

All events for one order should use the same partition key.

This provides a natural ordering boundary for order processing.

### IoT Telemetry

For device telemetry:

```text
device-1001
device-1002
device-1003
```

Use `device_id` when per-device ordering matters.

For extremely active devices, evaluate whether independent telemetry categories can be partitioned separately.

### Financial Transactions

For account-level events:

```text
account-1001
account-1002
```

Use `account_id` when account operations require ordered processing.

For financial workloads, do not rely on partition-key ordering alone to enforce business invariants. Use database transactions, optimistic concurrency, sequence validation, or other domain-level controls.

## Python Producer Implementation

A producer should derive partition keys from validated business identifiers rather than arbitrary request fields.

Example using Boto3:

```python
import json
import logging
from datetime import UTC, datetime

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

client = boto3.client(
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


def publish_customer_event(
    stream_name: str,
    customer_id: str,
    event_type: str,
    payload: dict,
) -> dict:
    if not customer_id:
        raise ValueError("customer_id is required")

    event = {
        "event_type": event_type,
        "occurred_at": datetime.now(UTC).isoformat(),
        "customer_id": customer_id,
        "data": payload,
    }

    response = client.put_record(
        StreamName=stream_name,
        PartitionKey=customer_id,
        Data=json.dumps(event).encode("utf-8"),
    )

    logger.info(
        "Kinesis event published",
        extra={
            "stream_name": stream_name,
            "partition_key": customer_id,
            "shard_id": response["ShardId"],
            "sequence_number": response["SequenceNumber"],
        },
    )

    return response
```

Production considerations:

- Validate the business identifier before publishing.
- Avoid logging sensitive event payloads.
- Include a stable event ID for downstream deduplication.
- Use bounded retries and understand retry behavior for ambiguous network failures.
- Consider `PutRecords` for high-volume workloads.
- Inspect individual `PutRecords` entry failures.
- Monitor throttling and write latency.
- Use IAM roles rather than hardcoded credentials.

A successful API response returns the shard ID and sequence number. These can be useful for diagnostics and ordering-related processing.

## Enhanced Fan-Out and Consumer Implications

Partition keys determine record placement, while consumer architecture determines how records are read and processed.

Kinesis consumers can use shared-throughput consumption or enhanced fan-out.

| Consumption model | Behavior | Consideration |
|---|---|---|
| Shared throughput | Consumers share shard read throughput | Multiple consumers compete for read capacity |
| Enhanced fan-out | Registered consumers receive dedicated read throughput | Additional consumer configuration and cost |

Partition-key distribution affects both producer-side shard utilization and consumer-side workload distribution.

A single hot partition key can concentrate records on one shard, causing that shard's consumers to become bottlenecks even when other consumers are underutilized.

Checklist:

- [ ] Monitor per-shard processing rates.
- [ ] Track consumer lag.
- [ ] Avoid excessive parallelism that violates ordering requirements.
- [ ] Use enhanced fan-out when independent consumers require dedicated read throughput.
- [ ] Ensure consumer concurrency matches shard count and processing requirements.
- [ ] Handle shard splits and merges in consumer lifecycle management.

## Partition Key Design and Resharding

Resharding changes the number of shards and their hash-key ranges.

Common operations include:

- Splitting a shard.
- Merging adjacent shards.
- Increasing provisioned shard capacity.

Resharding can improve overall stream capacity, but it does not eliminate all partition-key skew.

A partition key still maps to one hash range at a time. A single hot key cannot be spread across multiple shards simply by increasing the shard count.

### Resharding Considerations

- Review per-shard traffic before changing capacity.
- Identify hot partition keys separately from aggregate stream load.
- Evaluate whether key salting or workload separation is necessary.
- Ensure consumers handle parent and child shard relationships.
- Monitor processing continuity during resharding.
- Reassess partition-key distribution after scaling.

## Monitoring Partition Key Distribution

Partition-key design should be validated using real traffic rather than assumptions about cardinality.

Recommended operational metrics:

| Metric | Purpose |
|---|---|
| Records per shard | Identifies uneven record distribution |
| Bytes per shard | Identifies payload-heavy shards |
| Write throttling | Detects write capacity pressure |
| Read throttling | Detects consumer read pressure |
| Consumer lag | Detects processing delays |
| Processing latency | Measures end-to-end workload performance |
| Partition-key frequency | Identifies high-volume keys |

Application-level instrumentation can track partition-key frequency without exposing sensitive identifiers.

For example, record a bounded entity category or a hashed identifier in diagnostic logs. Avoid using raw customer IDs as high-cardinality CloudWatch metric dimensions.

### Distribution Analysis

A useful analysis compares record counts and bytes across shards over the same time window.

```text
Shard 1: 120,000 records
Shard 2: 118,000 records
Shard 3: 125,000 records
Shard 4: 480,000 records
```

Shard 4 is receiving substantially more records than the others. Investigate:

- Whether a small number of partition keys dominate traffic.
- Whether one producer has an unusual traffic pattern.
- Whether payload sizes differ significantly.
- Whether the workload requires a different partitioning strategy.

Record counts alone are insufficient when message sizes vary. Compare both records and bytes.

## Common Partition Key Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Using a static key | Concentrates records on one shard | Use meaningful, high-cardinality keys |
| Using timestamps as keys | Can concentrate traffic during time windows | Use stable entity identifiers |
| Assuming many keys guarantee balance | Traffic skew can still create hot shards | Measure actual key frequency and shard utilization |
| Using random keys when ordering is required | Breaks entity-level ordering | Use a stable business key |
| Increasing shard count to fix one hot key | Does not distribute that key across shards | Redesign the partitioning boundary |
| Salting keys without consumer changes | Events may be processed out of order | Implement ordering coordination or independent processing |
| Using sensitive identifiers directly | Exposes business identifiers in operational metadata | Use appropriate opaque identifiers |
| Ignoring shard-level metrics | Hides uneven workload distribution | Monitor records and bytes per shard |
| Parallelizing processing without coordination | Can reorder business side effects | Preserve ordering in the consumer |

## Design Review Checklist

Before approving a partition-key strategy, verify the following:

### Functional Requirements

- [ ] The ordering boundary is explicitly defined.
- [ ] Related events use a consistent partition key.
- [ ] Independent event streams can be processed independently.
- [ ] Consumers can handle duplicate delivery and retries.
- [ ] Business invariants do not depend solely on shard ordering.

### Distribution and Capacity

- [ ] Partition-key cardinality is sufficient for the expected workload.
- [ ] Key frequency distribution has been evaluated.
- [ ] High-volume entities have been identified.
- [ ] Expected record and byte throughput have been estimated.
- [ ] Hot-key behavior has been tested.
- [ ] Resharding limitations are understood.
- [ ] Key salting is used only when its ordering trade-offs are acceptable.

### Operational Readiness

- [ ] Per-shard traffic can be monitored.
- [ ] Write and read throttling alarms are configured.
- [ ] Consumer lag is observable.
- [ ] Partition-key changes have a migration strategy.
- [ ] Consumer behavior during resharding has been tested.
- [ ] Sensitive identifiers are handled appropriately.

## Key Takeaways

- Partition keys determine shard placement through hashing and directly influence throughput distribution and ordering.
- Select stable business identifiers when per-entity ordering is required.
- High cardinality helps distribution, but actual key frequency and workload skew determine shard utilization.
- Key salting can reduce hot-key pressure but changes ordering guarantees and requires consumer coordination.
- Validate partition-key strategies using per-shard traffic, throttling, and consumer-lag metrics before production deployment.