# 02- Shards and Partitioning Questions

## Overview

Shards and partitioning are fundamental concepts in Amazon Kinesis Data Streams. They determine how records are distributed, how much throughput a stream can support, how records are ordered, and how consumers process data in parallel.

A strong understanding of partitioning is essential when designing streaming architectures for high-volume backend systems. Incorrect partition-key selection can create hot shards, uneven throughput, consumer bottlenecks, and throttling even when the stream has sufficient aggregate capacity.

This document covers common interview questions, practical partitioning strategies, shard-level behavior, scaling considerations, and production troubleshooting.

## Core Concepts

### What Is a Shard in Kinesis?

A shard is a fundamental unit of capacity and parallelism within a Kinesis Data Stream.

Each shard provides:
- A sequence of records belonging to a portion of the stream's partition-key space.
- A defined write-throughput capacity.
- A defined read-throughput capacity for shared-throughput consumers.
- An independent sequence-number progression.
- A unit of parallelism for consumer processing.

In provisioned capacity mode, a shard traditionally supports approximately:

| Operation | Per-shard capacity |
|---|---:|
| Writes | 1 MiB/second |
| Write records | 1,000 records/second |
| Shared reads | 2 MiB/second |

These are baseline provisioned-mode limits. Actual quotas and behavior depend on the stream's capacity mode, service configuration, and applicable AWS quotas.

### Why Does Kinesis Use Shards?

Shards allow a stream to distribute records across multiple independently managed units.

Instead of processing every record through one centralized partition, Kinesis distributes records based on partition keys.

This provides:
- Horizontal throughput scaling.
- Parallel record ingestion.
- Parallel consumer processing.
- Ordering within a shard.
- Independent consumer progress at shard level.

For example, a stream with four evenly utilized shards can provide approximately four times the provisioned write capacity of a single shard.

### What Is Partitioning?

Partitioning is the process of assigning records to shards based on their partition keys.

When a producer publishes a record, it supplies a partition key. Kinesis calculates an MD5 hash of that key and uses the resulting hash value to identify the shard responsible for the record.

```text
Producer
   |
   | PutRecord
   | PartitionKey = customer-123
   v
Kinesis Data Stream
   |
   | MD5("customer-123")
   v
Partition-key hash
   |
   v
Shard selection
   |
   +----------> Shard 1
   +----------> Shard 2
   +----------> Shard 3
   +----------> Shard 4
```

The partition key is therefore a critical architectural decision.

A poor partition key can overload one shard while other shards remain underutilized.

## Shard Architecture and Data Distribution

### How Does Kinesis Select a Shard?

Kinesis uses the partition key to calculate a hash value.

Each shard owns a hash-key range. The record is assigned to the shard whose range contains the calculated hash value.

Conceptually:

```text
Partition Key
     |
     v
MD5 Hash Function
     |
     v
Hash Value
     |
     v
Shard Hash-Key Range Lookup
     |
     v
Selected Shard
```

For example, consider a stream with three shards:

| Shard | Hash-key range |
|---|---|
| Shard 1 | Range A |
| Shard 2 | Range B |
| Shard 3 | Range C |

A record with a partition key of `customer-101` is hashed and assigned to the corresponding range.

The producer does not normally select a shard directly. It supplies the partition key, and Kinesis performs the mapping.

### What Is the Difference Between Partition Key and Hash Key?

| Concept | Description |
|---|---|
| Partition key | Application-provided string used to determine record placement |
| Hash key | Numeric hash value calculated from the partition key |
| Hash-key range | Portion of the hash space assigned to a shard |
| Shard | Stream partition responsible for records in its assigned range |

The partition key represents the logical grouping decision made by the application. The hash key is the value used by Kinesis for physical distribution.

### Does the Same Partition Key Always Go to the Same Shard?

Under a stable shard layout, the same partition key maps to the same shard because its hash value is deterministic.

However, shard topology can change after split or merge operations. The resulting hash-key ranges may be different.

Applications should not assume that a partition key permanently identifies a particular physical shard.

The important guarantee is the partitioning and ordering behavior provided by the stream, not permanent shard identity.

## Interview Questions: Shard Fundamentals

### What Is the Difference Between a Stream and a Shard?

| Stream | Shard |
|---|---|
| Logical container for streaming records | Capacity and partitioning unit inside a stream |
| Can contain multiple shards | Belongs to one stream |
| Represents the overall event stream | Handles a subset of the stream's hash-key space |
| Defines the stream's retention and configuration | Defines a portion of throughput and processing parallelism |

A stream is the logical data pipeline. Shards provide its underlying partitioning and capacity structure.

### How Does Increasing the Number of Shards Improve Throughput?

In provisioned mode, adding shards increases the aggregate capacity of the stream.

For example:

| Shards | Approximate write throughput | Approximate write record rate |
|---:|---:|---:|
| 1 | 1 MiB/s | 1,000 records/s |
| 2 | 2 MiB/s | 2,000 records/s |
| 4 | 4 MiB/s | 4,000 records/s |
| 8 | 8 MiB/s | 8,000 records/s |

These figures assume evenly distributed traffic and records within the applicable per-shard limits.

Increasing shard count does not automatically improve throughput when partition keys are heavily skewed.

If most records map to one shard, that shard can become throttled while other shards remain mostly idle.

### Can One Shard Handle Multiple Partition Keys?

Yes.

A shard owns a hash-key range rather than one partition key.

Multiple partition keys can hash into the same range and therefore be assigned to the same shard.

For example:

```text
customer-101 ──┐
customer-205 ──┤
customer-309 ──┼──> Shard 1
customer-411 ──┘
```

The number of partition keys is not necessarily equal to the number of shards.

### Can One Partition Key Be Distributed Across Multiple Shards?

Not through ordinary partition-key-based routing under a stable shard layout.

A single partition key produces one hash value and maps to one shard.

This is why using a constant partition key is dangerous for high-volume streams.

If the application needs to distribute records from one logical entity across multiple shards, it must change the partitioning strategy. However, doing so can affect ordering guarantees.

### Does Kinesis Guarantee Ordering Across Shards?

No.

Kinesis provides ordering within a shard, but it does not guarantee global ordering across multiple shards.

Consider:

```text
Shard 1:
  Event A
  Event B
  Event C

Shard 2:
  Event D
  Event E
  Event F
```

Each shard maintains its own sequence progression.

A consumer processing both shards cannot assume a single globally ordered sequence such as:

```text
A -> B -> C -> D -> E -> F
```

If business processing requires ordering for a particular entity, use a stable partition key that maps that entity's records to the same shard.

## Partition Key Design

### Why Is Partition Key Selection Important?

Partition-key selection directly affects:
- Data distribution.
- Write throughput.
- Hot-shard risk.
- Ordering guarantees.
- Consumer parallelism.
- Scaling efficiency.

A good partition key distributes traffic reasonably evenly while preserving the ordering required by the application.

A poor partition key creates skewed traffic and can cause throttling.

### What Makes a Good Partition Key?

A good partition key generally has:
- High cardinality.
- Reasonably uniform traffic distribution.
- Stable values for records that require ordering.
- A relationship to the application's processing model.
- No unnecessary concentration of traffic on a small number of keys.

Examples:

| Workload | Possible partition key | Considerations |
|---|---|---|
| Customer activity | `customer_id` | Preserves customer-level ordering |
| Order events | `order_id` | Keeps events for an order together |
| Device telemetry | `device_id` | Works when device traffic is reasonably distributed |
| Payment events | `account_id` | Preserves account-level ordering |
| Application logs | `service_instance_id` | Can distribute traffic across instances |
| Clickstream events | `session_id` | Preserves session-level grouping |

The correct key depends on the business ordering requirements and traffic distribution.

### What Is a Hot Shard?

A hot shard is a shard receiving significantly more traffic than other shards.

It can occur when:
- A partition key has low cardinality.
- A small number of keys generate most records.
- One entity produces unusually high traffic.
- Traffic distribution is highly skewed.
- The application uses a constant partition key.

Example:

```text
Producer Traffic
      |
      v
Partition Key Distribution
      |
      +----------------------+
      |                      |
      v                      v
  customer-1             customer-2
  90% traffic            10% traffic
      |                      |
      v                      v
   Shard 1                 Shard 2
   HOT                     NORMAL
```

Even if the stream has sufficient aggregate capacity, Shard 1 can exceed its individual limits.

### How Do You Prevent Hot Shards?

Use a partition key that distributes traffic across the available hash-key space.

Recommended approaches:

1. Select high-cardinality keys when business ordering allows it.
2. Analyze actual traffic distribution instead of assuming uniformity.
3. Avoid constant or low-cardinality partition keys.
4. Monitor per-shard throughput and throttling.
5. Use partition-key salting when one logical key generates excessive traffic and cross-record ordering is not required.
6. Consider explicit hash-key routing only when there is a clear operational reason and the resulting distribution is understood.

### What Is Partition-Key Salting?

Partition-key salting adds a suffix or prefix to a logical key to distribute its records across multiple partition keys.

For example, instead of using:

```text
customer-123
```

use:

```text
customer-123-0
customer-123-1
customer-123-2
customer-123-3
```

The suffix can be selected using a deterministic hash or another distribution strategy.

Python example:

```python
import hashlib


def get_partition_key(customer_id: str, event_id: str, buckets: int = 8) -> str:
    if buckets < 1:
        raise ValueError("buckets must be greater than zero")

    digest = hashlib.sha256(event_id.encode("utf-8")).digest()
    bucket = int.from_bytes(digest[:4], byteorder="big") % buckets

    return f"{customer_id}-{bucket}"
```

This distributes events for one customer across multiple partition keys.

**Advantages:**
- Reduces concentration on a single partition key.
- Can improve write distribution for extremely active entities.
- Allows more parallel processing.

**Limitations:**
- Breaks the single-key ordering model for that entity.
- Consumers may need to merge or coordinate events.
- More complex replay and aggregation logic may be required.
- The number of buckets must be selected carefully.

Use salting only when increased distribution is more important than ordering across all events belonging to the original logical key.

### What Is Explicit Hash-Key Routing?

Kinesis allows a producer to supply an explicit hash key for record placement.

Instead of relying on the partition key's calculated hash, the producer supplies a hash value that determines the target shard's hash-key range.

Boto3 example:

```python
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")

response = kinesis.put_record(
    StreamName="customer-events",
    Data=b'{"event_type":"customer.updated"}',
    PartitionKey="customer-123",
    ExplicitHashKey="12345678901234567890",
)

print(response["ShardId"])
```

**When to use it:**
- Controlled routing requirements.
- Specialized partitioning strategies.
- Applications that deliberately manage hash-space distribution.

**Risks:**
- Poorly selected values can create hot shards.
- Routing logic becomes more tightly coupled to stream topology.
- Shard splits and merges can change hash-key ranges.
- Operational complexity increases.

For most applications, ordinary partition-key-based routing is preferable.

## Partitioning Strategies

### What Is High-Cardinality Partitioning?

High-cardinality partitioning uses keys with many distinct values.

Example:

```text
customer-101
customer-102
customer-103
customer-104
...
```

**Advantages:**
- More opportunities for even hash distribution.
- Better potential write parallelism.
- Lower risk of concentrating all traffic on a few keys.

**Limitations:**
- High cardinality does not guarantee uniform traffic.
- A few high-volume customers can still dominate throughput.
- Ordering is maintained per partition key, not globally.

High cardinality should be combined with traffic-distribution analysis.

### What Is Low-Cardinality Partitioning?

Low-cardinality partitioning uses a small set of possible keys.

Example:

```text
region-east
region-west
region-north
region-south
```

This may be appropriate for some workloads, but it limits the number of independent partition keys.

If the stream has many shards but only four partition keys, the traffic distribution may be constrained to a small number of shard assignments.

### How Would You Partition an E-Commerce Event Stream?

Consider an e-commerce platform producing:
- Order created events.
- Payment authorized events.
- Payment failed events.
- Order shipped events.
- Order cancelled events.

A practical partition key is often `order_id`.

```json
{
  "event_id": "evt-8f91a2",
  "event_type": "order.payment_authorized",
  "schema_version": 1,
  "order_id": "ORD-10025",
  "occurred_at": "2026-11-27T10:30:00Z",
  "data": {
    "payment_status": "authorized"
  }
}
```

The producer uses:

```python
partition_key = event["order_id"]
```

This keeps events for the same order associated with the same partition under a stable shard layout.

However, if one order generates an unusually large event volume, it can still become a hot key. The partitioning strategy must reflect actual workload behavior.

### How Would You Partition IoT Telemetry?

For device telemetry, `device_id` is a common partition key.

```text
device-001 -> Shard 1
device-002 -> Shard 2
device-003 -> Shard 3
device-004 -> Shard 1
```

This provides device-level ordering while distributing devices across shards.

For a high-volume device that generates substantially more records than others, a single `device_id` can become a hot key.

Possible alternatives include:
- Partitioning by device and telemetry category.
- Partitioning by device and time window.
- Salting the device key when strict device-level ordering is unnecessary.

These alternatives must be evaluated against downstream aggregation and ordering requirements.

## Shard Splitting and Merging

### What Is Shard Splitting?

Shard splitting increases the number of shards by dividing an existing shard's hash-key range into smaller ranges.

For example:

```text
Before:
+-------------------------+
|         Shard 1         |
+-------------------------+

After:
+------------+------------+
|  Shard 2   |  Shard 3   |
+------------+------------+
```

The split increases the stream's available provisioned capacity when performed successfully and within service constraints.

**When to use it:**
- Sustained write throttling.
- Increased ingestion demand.
- A need for additional consumer parallelism.
- A shard that needs more capacity.

**Important limitation:**

Splitting a shard does not guarantee that traffic from a single hot partition key will be distributed across both resulting shards. A partition key still maps to one hash value.

### What Is Shard Merging?

Shard merging combines two adjacent shards into one shard.

```text
Before:
+------------+------------+
|  Shard 1   |  Shard 2   |
+------------+------------+

After:
+-------------------------+
|         Shard 3         |
+-------------------------+
```

Merging can reduce provisioned capacity when workload demand decreases.

It is useful for:
- Reducing unnecessary shard capacity.
- Lowering provisioned-mode costs.
- Consolidating underutilized hash-key ranges.

### Does Splitting a Shard Automatically Fix a Hot Partition Key?

No.

This is one of the most important Kinesis interview traps.

A partition key produces a deterministic hash value. Splitting a shard divides its hash-key range, but the same partition key still maps to one resulting range.

If a single key generates excessive traffic, splitting alone may not solve the problem.

Possible solutions include:
- Changing the partition key.
- Introducing salting when ordering requirements permit it.
- Redesigning the event distribution model.
- Reducing the traffic generated by the hot entity.
- Using a different stream architecture when appropriate.

### What Happens to Consumers After Shard Splitting?

Shard topology changes affect consumer processing.

Consumers must discover and process the resulting shard topology correctly.

For applications using the Kinesis Client Library (KCL), shard discovery and lifecycle management are handled by the library.

For custom consumers, the application must handle:
- Shard discovery.
- Parent and child shard relationships.
- Checkpoint management.
- Shard closure.
- Processing new child shards.
- Recovery after consumer restarts.

A consumer must not assume that the original shard set remains unchanged.

## Shard-Level Consumer Processing

### How Does Shard Count Affect Consumer Parallelism?

Shards are an important unit of parallelism for consumers.

A consumer can process multiple shards concurrently, but records within a shard must be handled in the appropriate sequence when ordering matters.

Example:

```text
Kinesis Stream
    |
    +---- Shard 1 ----> Worker 1
    |
    +---- Shard 2 ----> Worker 2
    |
    +---- Shard 3 ----> Worker 3
    |
    +---- Shard 4 ----> Worker 4
```

This design allows independent shard processing.

However, actual consumer parallelism also depends on:
- Consumer implementation.
- Available worker capacity.
- Downstream database throughput.
- Processing duration.
- Checkpoint strategy.
- Consumer read-throughput configuration.

Having many shards does not automatically mean the application can process all of them efficiently.

### Can Multiple Consumers Read the Same Shard?

Yes.

Multiple independent consumers can read the same stream.

With shared-throughput consumption, consumers share the shard's read throughput limits.

Enhanced fan-out provides dedicated read throughput for registered consumers, subject to service limits and pricing.

Each independent consumer maintains its own processing progress.

Example:

```text
                   Kinesis Stream
                         |
              +----------+----------+
              |                     |
              v                     v
         Consumer A             Consumer B
         Analytics              Fraud Detection
              |                     |
              v                     v
         Data Warehouse          Alert Service
```

One consumer's checkpoint does not advance another consumer's checkpoint.

### What Is the Difference Between Shard and Consumer Parallelism?

| Shard parallelism | Consumer parallelism |
|---|---|
| Determined by stream partitioning | Determined by consumer architecture |
| Provides independent record partitions | Determines how many partitions are processed concurrently |
| Influences available stream throughput | Influences application processing capacity |
| Increased through shard scaling | Increased through worker and consumer scaling |

A stream can have many shards while a consumer application processes them sequentially.

Conversely, deploying many workers does not create additional shard capacity.

### How Should a Python Consumer Process Multiple Shards?

A Python consumer can maintain independent processing loops for different shards.

A simplified architecture:

```python
from concurrent.futures import ThreadPoolExecutor


def process_shard(shard_id: str) -> None:
    """
    Process records from one shard.

    Production implementations must manage shard iterators,
    checkpointing, retries, and shard lifecycle.
    """
    print(f"Processing shard: {shard_id}")


def run_consumer(shard_ids: list[str]) -> None:
    with ThreadPoolExecutor(max_workers=len(shard_ids)) as executor:
        futures = [
            executor.submit(process_shard, shard_id)
            for shard_id in shard_ids
        ]

        for future in futures:
            future.result()


if __name__ == "__main__":
    run_consumer(["shard-001", "shard-002", "shard-003"])
```

This illustrates shard-level concurrency, not a complete Kinesis consumer implementation.

For production workloads, consider KCL when shard discovery, leases, checkpointing, and worker coordination are required.

## Practical Python Examples

### Publishing Records with a Partition Key

```python
import json
import boto3
from datetime import datetime, timezone

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_order_event(event: dict) -> dict:
    required_fields = {"event_id", "event_type", "order_id"}

    if not required_fields.issubset(event):
        raise ValueError("Missing required event fields")

    payload = {
        **event,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
    }

    response = kinesis.put_record(
        StreamName="order-events",
        Data=json.dumps(payload).encode("utf-8"),
        PartitionKey=str(event["order_id"]),
    )

    return {
        "shard_id": response["ShardId"],
        "sequence_number": response["SequenceNumber"],
    }
```

Using `order_id` as the partition key provides order-level grouping when that matches the business ordering requirements.

Production publishers should also implement retry handling, request timeouts, structured logging, and durable event publication where event loss is unacceptable.

### Publishing Multiple Records with PutRecords

`PutRecords` allows a producer to publish multiple records in one request.

```python
import json
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_batch(events: list[dict]) -> dict:
    records = [
        {
            "Data": json.dumps(event).encode("utf-8"),
            "PartitionKey": str(event["order_id"]),
        }
        for event in events
    ]

    response = kinesis.put_records(
        StreamName="order-events",
        Records=records,
    )

    failed_count = response["FailedRecordCount"]

    if failed_count:
        failed_records = [
            {
                "event": events[index],
                "error_code": result.get("ErrorCode"),
                "error_message": result.get("ErrorMessage"),
            }
            for index, result in enumerate(response["Records"])
            if "ErrorCode" in result
        ]

        return {
            "failed_count": failed_count,
            "failed_records": failed_records,
        }

    return {
        "failed_count": 0,
        "record_count": len(response["Records"]),
    }
```

Important considerations:
- `PutRecords` can partially succeed.
- Inspect each response entry.
- Retry only failed records.
- Use bounded exponential backoff with jitter.
- Preserve stable application event IDs across retries.
- Do not assume batch-level atomicity.
- Standard `PutRecords` does not guarantee ordering of records in the batch.

For workloads requiring strict per-entity ordering, evaluate `PutRecord` or the appropriate ordering-capable producer strategy and validate the resulting behavior.

### How Do You Monitor Partition-Key Distribution?

Kinesis CloudWatch metrics provide stream and shard-level operational signals.

Useful metrics include:

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming data volume |
| `IncomingRecords` | Measures incoming record count |
| `WriteProvisionedThroughputExceeded` | Indicates write throttling |
| `ReadProvisionedThroughputExceeded` | Indicates read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Indicates consumer processing lag |
| `OutgoingBytes` | Measures outgoing data volume |
| `OutgoingRecords` | Measures outgoing record count |

Use enhanced shard-level monitoring where required.

For deeper analysis, instrument the producer to record:
- Partition key or a safe hashed representation.
- Event count per key.
- Payload size per key.
- Publishing latency.
- Retry count.
- Throttling responses.

Avoid logging sensitive identifiers or full event payloads.

## Production Architecture and Scaling

### How Would You Design a High-Throughput Kinesis Stream?

A production architecture should consider ingestion rate, record size, partition-key distribution, consumer throughput, and downstream capacity.

```mermaid
flowchart TD
    A[Backend Services] --> B[Producer Layer]
    B --> C[Partition Key Strategy]
    C --> D[Kinesis Data Stream]

    D --> E[Shard 1]
    D --> F[Shard 2]
    D --> G[Shard 3]
    D --> H[Shard N]

    E --> I[Consumer Application]
    F --> I
    G --> I
    H --> I

    I --> J[Processing Workers]
    J --> K[PostgreSQL]
    J --> L[Redis]
    J --> M[S3 Archive]
```

Important design decisions:

- Select partition keys based on business ordering and expected traffic distribution.
- Estimate shard capacity using actual record sizes and event rates.
- Monitor per-shard utilization and throttling.
- Scale consumers according to processing lag and downstream capacity.
- Make consumer processing idempotent.
- Archive records to durable storage when long-term retention or replay is required.
- Use bounded concurrency to protect databases and external dependencies.

### How Do You Calculate the Number of Shards Required?

For provisioned capacity planning, estimate the required shard count using both write bandwidth and record rate.

Let:

- \(B\) = total incoming data volume per second in bytes.
- \(R\) = incoming records per second.
- \(W_b\) = approximate write capacity per shard in bytes per second.
- \(W_r\) = approximate write record capacity per shard per second.

Then:

\[
S = \max\left(
\left\lceil \frac{B}{W_b} \right\rceil,
\left\lceil \frac{R}{W_r} \right\rceil
\right)
\]

For the traditional provisioned shard limits:

\[
W_b \approx 1,048,576
\]

\[
W_r \approx 1,000
\]

Example:

A workload produces:
- 3 MiB of data per second.
- 2,500 records per second.

Bandwidth requirement:

\[
\left\lceil \frac{3}{1} \right\rceil = 3
\]

Record-rate requirement:

\[
\left\lceil \frac{2500}{1000} \right\rceil = 3
\]

The theoretical minimum is three shards.

In production, additional capacity may be required for:
- Traffic bursts.
- Uneven partition-key distribution.
- Growth.
- Retry traffic.
- Operational headroom.

This calculation assumes evenly distributed traffic. A hot shard can throttle even when the aggregate capacity calculation appears sufficient.

### What Is the Difference Between Provisioned and On-Demand Capacity?

Kinesis Data Streams supports different capacity modes.

| Aspect | Provisioned | On-demand |
|---|---|---|
| Capacity management | Application configures shard capacity | AWS manages capacity based on traffic |
| Scaling | Shard scaling operations | Managed scaling within service behavior and quotas |
| Capacity planning | Requires shard estimates | Requires traffic and quota awareness |
| Cost model | Provisioned shard capacity | On-demand stream usage |
| Operational responsibility | More direct shard management | Less direct capacity management |

On-demand mode reduces the need for manual shard management, but it does not eliminate partition-key skew, consumer bottlenecks, or service quotas.

Choose the capacity mode based on workload predictability, traffic patterns, operational requirements, and cost.

### How Do You Identify a Hot Shard in Production?

Investigate the following signals:

1. Write throttling errors.
2. Uneven shard-level incoming throughput.
3. High traffic concentration around specific partition keys.
4. Consumer lag for particular shards.
5. Uneven processing duration across shard workers.
6. Downstream bottlenecks affecting selected partitions.

A useful troubleshooting sequence:

```text
Write throttling detected
          |
          v
Inspect shard-level metrics
          |
          v
Is traffic uneven?
      /       \
    Yes        No
     |          |
     v          v
Analyze keys   Check aggregate
and skew       stream capacity
     |          |
     v          v
Redesign key   Evaluate scaling
or distribution and service limits
```

Do not immediately increase shard count without checking partition-key distribution.

### What Is the Difference Between Kinesis Shards and Kafka Partitions?

Both Kinesis shards and Kafka partitions provide partitioned streaming and parallel processing, but their management and operational models differ.

| Feature | Kinesis Shard | Kafka Partition |
|---|---|---|
| Service model | Managed AWS streaming resource | Partition managed by Kafka brokers |
| Partition key | Used for hash-based shard routing | Used by producer partitioner |
| Ordering | Within a shard | Within a partition |
| Scaling | Shard split and merge or managed capacity mode | Partition reassignment and broker capacity management |
| Consumer progress | Sequence/checkpoint management | Consumer offsets |
| Consumer groups | Independent consumer applications and shared throughput or enhanced fan-out | Consumer groups distribute partitions among group members |
| Storage | Managed retention within configured limits | Retention configured by time or size policies |
| Operations | AWS manages underlying infrastructure | Depends on managed Kafka service or self-managed cluster |

The concepts are similar, but their APIs, scaling behavior, consumer coordination, and operational responsibilities are different.

## Common Mistakes and Interview Traps

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using a constant partition key | Concentrates traffic on one shard | Use a suitable high-cardinality key |
| Assuming more shards always fix hot keys | One key still maps to one hash range | Analyze and redesign partitioning |
| Assuming global ordering | Ordering is shard-local | Use a stable key for the required ordering scope |
| Using random keys without evaluating ordering | Related events may be distributed across shards | Match the key to business semantics |
| Assuming high cardinality guarantees uniform traffic | Key frequency can still be highly skewed | Measure actual traffic distribution |
| Treating shard count as consumer count | Consumer capacity depends on application architecture | Design bounded shard-level concurrency |
| Ignoring partial `PutRecords` failures | Some records can fail while others succeed | Inspect and retry failed entries |
| Assuming shard identity is permanent | Shard topology changes during scaling | Handle shard discovery and lifecycle |
| Salting keys without considering ordering | Events for one entity may be processed independently | Use salting only when ordering requirements allow it |
| Scaling without checking downstream systems | Consumers may overwhelm databases or APIs | Apply backpressure and bounded concurrency |

## Scenario-Based Interview Questions

### Scenario: Your Kinesis Stream Has 10 Shards, but One Shard Is Being Throttled. What Would You Do?

**Expected answer:**

I would first inspect shard-level throughput metrics and producer behavior to determine whether the issue is aggregate capacity or partition-key skew.

If one shard is disproportionately busy, I would analyze the partition keys responsible for the traffic.

Possible corrective actions:
- Select a more evenly distributed partition key.
- Introduce salting if cross-event ordering is not required.
- Reduce the workload generated by the hot entity.
- Evaluate explicit hash-key routing only if there is a justified routing requirement.

I would not assume that adding more shards automatically resolves the problem.

### Scenario: A Customer Generates 40% of All Events. How Would You Partition the Stream?

**Expected answer:**

I would evaluate whether all events for that customer require strict ordering.

If customer-level ordering is mandatory, the customer may need to remain on one partition key. In that case, I would evaluate the event rate against one shard's capacity and consider workload redesign or a dedicated stream for that high-volume customer.

If strict customer-level ordering is unnecessary, I could distribute the customer's events using a deterministic salted partition key.

The choice must account for downstream aggregation, replay, and processing consistency.

### Scenario: Your Application Needs Ordering for Each Order but Not Across Different Orders. What Partition Key Would You Use?

**Expected answer:**

I would use `order_id` as the partition key.

This keeps events belonging to the same order within the same shard under a stable shard layout, preserving their shard-level ordering.

Different orders can be distributed across multiple shards and processed independently.

### Scenario: You Increased Shards from 4 to 12, but Throughput Did Not Improve. Why?

Possible explanations:
- One or more hot partition keys still dominate traffic.
- Producers are using a low-cardinality key.
- The producer is the bottleneck.
- The consumer is unable to process records quickly enough.
- Downstream dependencies are limiting throughput.
- The stream is using a different capacity mode or has other service constraints.

I would inspect producer throttling, per-shard metrics, consumer lag, and downstream processing latency before making further scaling changes.

### Scenario: How Would You Handle a Shard Split While Running a Custom Consumer?

**Expected answer:**

I would ensure that the consumer discovers shard topology dynamically instead of relying on a hardcoded shard list.

The consumer must:
- Detect new shards.
- Track parent and child relationships.
- Complete parent-shard processing appropriately.
- Checkpoint progress.
- Resume processing after restarts.
- Handle duplicate delivery through idempotent processing.

For production systems, I would strongly consider KCL rather than implementing all shard lifecycle management manually.

### Scenario: A Single Device Produces Millions of Telemetry Events. What Would You Do?

**Expected answer:**

I would first determine whether strict device-level ordering is required.

If it is required, I would evaluate whether one partition key can sustain the device's traffic and whether the workload should be isolated.

If it is not required, I could partition using a composite key such as:

```text
device_id + telemetry_category + bucket
```

The bucket could be selected deterministically.

I would then ensure downstream consumers can process and aggregate the distributed events correctly.

## Best Practices

- Select partition keys based on business ordering requirements, not only distribution.
- Measure actual partition-key frequency and traffic skew.
- Avoid constant and low-cardinality keys for high-volume workloads.
- Estimate shard requirements using both record rate and data volume.
- Maintain capacity headroom for bursts and uneven traffic.
- Use salting only when the resulting ordering trade-off is acceptable.
- Avoid hardcoding shard IDs in consumer applications.
- Use KCL when managed shard coordination and checkpointing are valuable.
- Monitor shard-level throttling and consumer iterator age.
- Implement idempotent consumers because retries and recovery can result in duplicate processing.
- Use bounded worker concurrency to protect downstream systems.
- Test shard split, merge, consumer restart, and replay behavior before production deployment.

## Key Takeaways

- A shard is Kinesis Data Streams' fundamental unit of capacity, partitioning, and consumer parallelism.
- Partition keys determine record placement through hash-based routing; poor key selection can create hot shards.
- Kinesis guarantees ordering within a shard, not globally across all shards.
- Increasing shard count does not automatically fix a hot partition key; partition-key redesign may be necessary.
- Production consumers must handle shard lifecycle changes, checkpointing, retries, idempotency, and downstream backpressure.