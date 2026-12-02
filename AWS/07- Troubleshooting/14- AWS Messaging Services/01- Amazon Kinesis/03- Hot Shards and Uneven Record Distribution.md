# 03- Hot Shards and Uneven Record Distribution

## Overview

Hot shards occur when a disproportionate amount of traffic is routed to one or a small number of shards in an Amazon Kinesis Data Stream. The affected shards reach their throughput limits while other shards remain underutilized.

This problem is usually caused by partition-key distribution rather than insufficient aggregate stream capacity.

For example, a stream with eight provisioned shards has approximately 8 MiB/second of aggregate write capacity. If most records use the same partition key, they are routed to the same shard and can exceed that shard's write limit even though the other seven shards have available capacity.

Hot shards can affect both producers and consumers:

- Producers experience write throttling.
- Consumers may encounter uneven processing workloads.
- Iterator age increases for affected shards.
- Downstream workers become unevenly utilized.
- Retries increase request volume and processing latency.

Resolving hot shards requires understanding partition-key hashing, traffic distribution, ordering requirements, shard capacity, and consumer architecture.

## Understand Shards and Partition-Key Distribution

Kinesis Data Streams divides a stream into shards. Each shard provides independent capacity for record ingestion and consumption.

When a producer publishes a record, it supplies a partition key. Kinesis hashes this key using an MD5-based hash function and maps the resulting hash value to a shard's hash-key range.

```mermaid
flowchart TD
    A[Producer] --> B[Record with Partition Key]
    B --> C[MD5 Hash]
    C --> D[Hash-Key Range Lookup]
    D --> E[Shard 1]
    D --> F[Shard 2]
    D --> G[Shard 3]
    D --> H[Shard 4]
```

The same partition key maps to the same shard while the relevant hash-key mapping remains unchanged.

This provides an important property: records with the same partition key are directed to the same shard, supporting per-key ordering according to Kinesis sequence-number semantics.

However, it also creates a potential bottleneck when a small number of keys generate a large percentage of the traffic.

### Partition-key distribution example

Consider an e-commerce platform publishing order events.

| Partition key | Incoming records/second | Distribution impact |
|---|---:|---|
| `customer-1001` | 2,000 | Very high traffic for one key |
| `customer-1002` | 10 | Low traffic |
| `customer-1003` | 15 | Low traffic |
| `customer-1004` | 12 | Low traffic |
| Other customers | 300 | Distributed traffic |

If `customer-1001` generates most of the records, all those records map to the same shard.

The affected shard can become hot even when the overall stream throughput is within its aggregate capacity.

## Understand Hot Shard Symptoms

Hot shards typically produce uneven resource utilization and localized throttling.

| Symptom | Possible explanation |
|---|---|
| Write throttling | One shard exceeds write capacity |
| Uneven shard-level `IncomingBytes` | Traffic is concentrated on specific shards |
| Uneven shard-level `IncomingRecords` | Record distribution is skewed |
| Increasing producer retries | Producers repeatedly encounter throttling |
| Consumer lag on selected shards | Affected shards have more records to process |
| Uneven worker utilization | Some consumers process substantially more records |
| High iterator age for selected shards | Processing is falling behind on those shards |

A stream-level metric may not reveal the problem because it aggregates traffic across shards.

Enable enhanced shard-level monitoring when investigating uneven traffic distribution.

## Understand Kinesis Hash-Key Mapping

Each shard owns a hash-key range. Kinesis uses the hash of the partition key to determine the destination shard.

Conceptually:

\[
H = MD5(\text{partition key})
\]

The resulting hash is mapped into the stream's hash-key space.

A shard owns a range:

\[
R_i = [S_i, E_i]
\]

A record is assigned to the shard whose range contains its hash value.

### Example

Suppose a stream has four shards with simplified hash ranges:

| Shard | Hash-key range |
|---|---|
| Shard 1 | 0–24 |
| Shard 2 | 25–49 |
| Shard 3 | 50–74 |
| Shard 4 | 75–99 |

If multiple records use the same partition key, they produce the same hash and map to the same range.

This explains why repeatedly publishing records with a constant partition key creates a hot shard.

The ranges above are illustrative only. Actual Kinesis hash-key ranges use a much larger numeric space.

## Identify Hot Shards Using CloudWatch

CloudWatch metrics provide the primary operational evidence for identifying uneven shard utilization.

### Stream-level metrics

Important metrics include:

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming data volume |
| `IncomingRecords` | Measures incoming record count |
| `WriteProvisionedThroughputExceeded` | Identifies write throttling |
| `ReadProvisionedThroughputExceeded` | Identifies read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Measures consumer lag |
| `GetRecords.Bytes` | Measures bytes returned by consumers |
| `GetRecords.Records` | Measures records returned by consumers |

Stream-level metrics are useful for identifying overall throughput problems but may hide individual hot shards.

### Enable shard-level monitoring

Enable detailed metrics for incoming traffic:

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name orders-events \
    --shard-level-metrics IncomingBytes IncomingRecords \
    --region ap-south-1
```

Other useful shard-level metrics include:

- `OutgoingBytes`
- `OutgoingRecords`
- `WriteProvisionedThroughputExceeded`
- `ReadProvisionedThroughputExceeded`
- `IteratorAgeMilliseconds`

The available shard-level metrics depend on the enhanced monitoring configuration.

### List available metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

### Retrieve shard-level incoming traffic

CloudWatch metric dimensions for shard-level metrics include the stream name and shard ID.

Example:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingBytes \
    --dimensions \
        Name=StreamName,Value=orders-events \
        Name=ShardId,Value=shardId-000000000001 \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

Repeat the query for relevant shards and compare their traffic.

### Compare shard utilization

Example diagnostic data:

| Shard | Incoming bytes/second | Incoming records/second |
|---|---:|---:|
| Shard 1 | 950 KiB | 720 |
| Shard 2 | 120 KiB | 90 |
| Shard 3 | 80 KiB | 60 |
| Shard 4 | 110 KiB | 85 |

Shard 1 receives substantially more traffic than the other shards.

This is evidence of uneven distribution. Confirm the actual throttling metrics and record-size distribution before deciding on remediation.

## Diagnose Partition-Key Skew

Partition-key skew occurs when a small number of partition keys account for a large percentage of incoming traffic.

### Inspect producer partition-key generation

Review the code responsible for generating partition keys.

Problematic example:

```python
def get_partition_key(event: dict) -> str:
    return "orders"
```

Every record receives the same partition key.

A better strategy may be:

```python
def get_partition_key(event: dict) -> str:
    return str(event["customer_id"])
```

This distributes traffic across customers while preserving ordering for records belonging to the same customer.

However, customer-level distribution is only effective if customer traffic is reasonably balanced. A very large customer can still become a hot key.

### Measure partition-key frequency

Instrument the producer to record partition-key usage without logging sensitive identifiers.

For example, emit a hashed key identifier:

```python
import hashlib
from collections import Counter


def key_fingerprint(partition_key: str) -> str:
    return hashlib.sha256(
        partition_key.encode("utf-8")
    ).hexdigest()[:12]


def analyze_partition_keys(
    records: list[dict],
) -> dict[str, int]:
    counts = Counter(
        key_fingerprint(record["PartitionKey"])
        for record in records
    )

    return dict(counts.most_common(20))
```

This approach is useful for analyzing a bounded sample or batch. A production implementation should use streaming aggregation or metrics rather than maintaining an unbounded in-memory collection.

Do not emit raw customer IDs, account numbers, or other sensitive identifiers into general-purpose logs.

### Measure skew ratio

A simple skew ratio compares the most heavily used key with average key usage.

\[
\text{Skew Ratio} =
\frac{\text{Maximum Key Frequency}}
{\text{Average Key Frequency}}
\]

A high ratio indicates that a small number of keys dominate traffic.

This is a diagnostic approximation, not a direct measurement of shard utilization. Different keys can map to the same shard, and record sizes can vary substantially.

## Understand Explicit Hash Keys

Kinesis supports an optional `ExplicitHashKey` parameter for `PutRecord` and `PutRecords`.

Instead of relying exclusively on the partition-key hash, the producer can supply a hash key that determines the destination shard.

This can help distribute high-volume traffic while preserving the original partition key as record metadata.

Example:

```python
import hashlib


def calculate_explicit_hash_key(
    partition_key: str,
    bucket_count: int,
) -> str:
    digest = hashlib.sha256(
        partition_key.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(digest[:8], "big") % bucket_count

    return str(bucket)
```

Use it when publishing:

```python
def publish_event(
    client,
    stream_name: str,
    partition_key: str,
    payload: bytes,
    explicit_hash_key: str,
) -> dict:
    return client.put_record(
        StreamName=stream_name,
        PartitionKey=partition_key,
        ExplicitHashKey=explicit_hash_key,
        Data=payload,
    )
```

The example assumes that the chosen explicit hash key falls within the stream's configured hash-key space. In production, hash-key assignment must be coordinated with actual shard ranges.

### Advantages

- Allows producers to control record placement.
- Can distribute a hot partition key across multiple shards.
- Preserves the original partition key in the record.
- Can support controlled traffic partitioning.

### Limitations

- Requires understanding shard hash-key ranges.
- Can create uneven distribution if bucket assignment is poorly designed.
- Can break per-key ordering across shards.
- Requires careful handling during shard scaling and resharding.
- Adds complexity to producer configuration and operations.

Explicit hash keys should not be introduced as a quick workaround without evaluating ordering and recovery semantics.

## Resolve Hot Shards Through Partition-Key Redesign

Partition-key redesign is often the most effective long-term solution.

The correct strategy depends on the application's ordering requirements.

### Strategy: Use a higher-cardinality key

Instead of using a broad key such as `orders`, use a business entity identifier.

```python
partition_key = str(order_id)
```

This increases the number of distinct keys and can improve distribution.

Use this approach when ordering is required per order rather than across the entire order stream.

### Strategy: Use a composite key

A composite key can distribute traffic according to a more appropriate business boundary.

```python
partition_key = f"{tenant_id}:{customer_id}"
```

This can be useful in multi-tenant applications where customer identifiers are not globally unique.

The composite key should reflect the ordering boundary required by the application.

### Strategy: Introduce controlled key sharding

For exceptionally high-volume entities, distribute traffic across multiple logical buckets.

```python
import hashlib


def get_partition_key(
    entity_id: str,
    event_id: str,
    bucket_count: int = 8,
) -> str:
    digest = hashlib.sha256(
        event_id.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(digest[:8], "big") % bucket_count

    return f"{entity_id}#{bucket}"
```

This spreads an entity's events across multiple partition keys.

However, it changes the ordering guarantee: records for one entity can now be processed by different shards and consumers.

Use this strategy only when the application can tolerate or explicitly reconstruct ordering.

### Compare partition-key strategies

| Strategy | Distribution | Ordering guarantee |
|---|---|---|
| Constant key | Very poor | Global ordering within that key |
| Customer ID | Depends on customer traffic | Per-customer ordering |
| Order ID | Usually high cardinality | Per-order ordering |
| Tenant and customer ID | Depends on tenant distribution | Per-tenant-customer ordering |
| Entity ID plus bucket | Better distribution for hot entities | No single-shard ordering across buckets |
| Random UUID | Usually high cardinality | No entity-level ordering |

## Understand Ordering Trade-offs

Partition-key redesign can improve throughput but may change application semantics.

Kinesis provides ordering within a shard. Records with the same partition key are normally routed to the same shard and can be consumed in sequence-number order.

If a hot entity is split across multiple keys, its records may be distributed across multiple shards.

For example:

```text
customer-1001#0
customer-1001#1
customer-1001#2
customer-1001#3
```

These keys may map to different shards. There is no global ordering guarantee across those shards.

### When ordering is important

Consider the following strategies:

- Keep one partition key per entity and accept its throughput limit.
- Partition by a smaller business entity when that preserves the required ordering.
- Include event sequence numbers and reorder downstream when necessary.
- Use a single logical processing owner for entities requiring strict serialization.
- Separate high-volume events that do not require strict ordering.

Do not trade away business ordering guarantees simply to eliminate throttling.

## Understand Why Increasing Shard Count May Not Fix Hot Shards

Increasing shard count increases aggregate provisioned capacity.

However, the effect on existing partition keys depends on how hash-key ranges change during resharding.

A partition key still maps to one shard at a time. Adding shards does not mean that every high-volume key will automatically be distributed across multiple shards.

### Inspect current shard count

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.OpenShardCount'
```

### Inspect shard ranges

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

Review:

- `ShardId`
- `HashKeyRange`
- `SequenceNumberRange`
- Parent shard information, where applicable.

### Increase shard count

```bash
aws kinesis update-shard-count \
    --stream-name orders-events \
    --target-shard-count 12 \
    --scaling-type UNIFORM_SCALING \
    --region ap-south-1
```

This operation changes shard topology. It should be performed through a controlled capacity-management procedure.

After scaling:

1. Wait for the stream to return to `ACTIVE`.
2. Refresh shard metadata.
3. Verify shard-level traffic distribution.
4. Check producer throttling.
5. Check consumer lag.
6. Confirm that consumers handle shard lifecycle changes correctly.

For KCL applications, shard discovery and lease coordination are managed through the library. Custom consumers must handle shard topology changes and parent-child shard relationships correctly.

## Use On-Demand Mode When Appropriate

On-demand mode can reduce the need to manually manage provisioned shard capacity.

It is useful when:

- Traffic is variable.
- Capacity planning is difficult.
- Workloads experience changing ingestion rates.
- Operational simplicity is important.

However, on-demand mode does not eliminate partition-key skew. A high-volume key can still create uneven processing behavior and encounter throughput constraints.

Before switching modes, evaluate:

- Current traffic.
- Recent peak traffic.
- Partition-key cardinality.
- Expected traffic growth.
- Service quotas.
- Cost.
- Consumer throughput.

Inspect the current mode:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Switch to on-demand mode:

```bash
aws kinesis update-stream-mode \
    --stream-arn STREAM_ARN \
    --stream-mode-details StreamMode=ON_DEMAND \
    --region ap-south-1
```

Do not use on-demand mode as a substitute for fixing a fundamentally poor partition-key design.

## Troubleshoot Uneven Consumer Processing

Hot shards affect consumers as well as producers.

A consumer that owns a hot shard may process significantly more records than consumers handling lightly loaded shards.

This can cause:

- Uneven CPU utilization.
- Uneven memory consumption.
- Increased processing latency.
- Database connection contention.
- Increased iterator age.
- Uneven worker utilization.

### Diagnose consumer imbalance

Inspect:

- Shard-level incoming records.
- Shard-level outgoing records.
- Iterator age.
- Consumer worker assignment.
- Processing duration per shard.
- Downstream write latency.
- Worker CPU and memory.

A useful application metric is processing duration grouped by shard ID.

Example:

```python
import logging
import time


logger = logging.getLogger(__name__)


def process_record(record: dict, shard_id: str) -> None:
    started_at = time.perf_counter()

    try:
        payload = record["Data"]
        handle_event(payload)

    finally:
        duration_ms = (
            time.perf_counter() - started_at
        ) * 1000

        logger.info(
            "Kinesis record processing completed",
            extra={
                "shard_id": shard_id,
                "processing_duration_ms": round(duration_ms, 2),
            },
        )


def handle_event(payload: bytes) -> None:
    pass
```

In a production implementation, distinguish successful processing from failed processing in the emitted metric. Avoid recording failures as successful completions.

### Optimize downstream processing

For hot shards, consider:

- Batch writes to PostgreSQL.
- Reuse database connections.
- Reduce unnecessary external API calls.
- Use bounded concurrency.
- Apply backpressure.
- Separate CPU-intensive transformations from I/O operations.
- Persist event identifiers for idempotency.

Adding consumer workers does not necessarily solve a hot shard when the consumer model allows only one active shard owner or when read throughput is the limiting factor.

## Monitor Hot Shards Proactively

A production monitoring strategy should detect both throughput exhaustion and uneven distribution.

### Recommended metrics

| Metric | Purpose |
|---|---|
| `IncomingBytes` by shard | Identify byte-volume skew |
| `IncomingRecords` by shard | Identify record-rate skew |
| `WriteProvisionedThroughputExceeded` | Detect write throttling |
| `ReadProvisionedThroughputExceeded` | Detect read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Identify consumer lag |
| `OutgoingBytes` by shard | Understand read traffic |
| `OutgoingRecords` by shard | Understand consumed record volume |

### Build a shard utilization dashboard

A useful dashboard should include:

- Incoming bytes per shard.
- Incoming records per shard.
- Write throttling per shard.
- Read throttling per shard.
- Iterator age per shard.
- Stream-wide incoming throughput.
- Consumer processing latency.
- Downstream error rate.

Compare shards over the same time window and use consistent aggregation periods.

### Alerting recommendations

Create alarms for:

- Sustained write throttling.
- Sustained read throttling.
- Increasing iterator age.
- High incoming throughput on individual shards.
- Significant deviation in shard traffic distribution.
- Consumer processing failures.

Avoid using a single static incoming-bytes threshold as the only hot-shard detector. A shard may become hot because of record count even when its byte throughput is relatively low.

## Production Architecture Recommendations

A robust event-ingestion architecture should separate event identity, partitioning, and downstream processing.

```mermaid
flowchart TD
    A[REST API / Backend Service] --> B[Event Producer]
    B --> C[Partition-Key Strategy]
    C --> D[Kinesis Data Stream]
    D --> E[Shard Distribution]
    E --> F[KCL Consumer]
    E --> G[Enhanced Fan-Out Consumer]
    F --> H[Processing and Validation]
    G --> I[Analytics Processing]
    H --> J[Idempotency Check]
    J --> K[PostgreSQL]
    H --> L[Failure Handling]
    D --> M[CloudWatch Shard Metrics]
    M --> N[Alerts and Dashboard]
```

### Producer design

- Use stable event identifiers.
- Choose partition keys based on ordering requirements.
- Measure partition-key frequency.
- Monitor shard-level write metrics.
- Batch records when appropriate.
- Retry failed records with bounded backoff.
- Avoid constant partition keys for high-volume workloads.

### Consumer design

- Use KCL when distributed shard coordination is required.
- Use enhanced fan-out for independent consumers with dedicated read throughput.
- Make processing idempotent.
- Monitor lag by shard.
- Apply backpressure when downstream systems slow down.
- Avoid unbounded in-memory buffering.

### Data architecture

For very large payloads, store the payload in S3 and publish a reference through Kinesis.

Example event:

```json
{
  "event_id": "evt-10001",
  "event_type": "document.uploaded",
  "entity_id": "document-5001",
  "s3_bucket": "application-event-payloads",
  "s3_key": "events/2026/11/document-5001.json"
}
```

This reduces stream payload size and can improve ingestion efficiency. It introduces additional requirements for S3 permissions, object retention, lifecycle policies, and reference consistency.

## Security and Operational Considerations

Partition-key analysis and shard-level observability should not expose sensitive business identifiers.

Apply the following practices:

- Hash or tokenize sensitive partition keys in diagnostic telemetry.
- Avoid logging complete event payloads.
- Restrict access to stream records and CloudWatch dashboards.
- Use least-privilege IAM permissions.
- Audit stream configuration changes through CloudTrail.
- Use infrastructure as code for shard-count and stream-mode changes.
- Validate producer and consumer changes in a non-production environment.
- Preserve encryption configuration during operational changes.

For multi-tenant systems, ensure that partition-key design does not allow one tenant to consume disproportionate shared capacity without an explicit capacity policy.

## Common Mistakes and Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Using a constant partition key | Simplifies producer implementation | Use a business key with sufficient cardinality |
| Assuming equal record counts mean equal load | Record sizes can differ | Measure both bytes and records |
| Increasing shards without checking skew | Aggregate capacity is mistaken for per-key capacity | Inspect shard-level metrics first |
| Adding random suffixes without considering ordering | Distribution is prioritized over business semantics | Define the required ordering boundary |
| Using explicit hash keys without tracking shard ranges | Custom placement is treated as static | Coordinate hash-key assignment with shard topology |
| Assuming on-demand mode eliminates hot keys | Capacity management is confused with partitioning | Retain partition-key analysis |
| Scaling consumer replicas blindly | More workers are assumed to mean more throughput | Inspect shard ownership and read limits |
| Logging raw partition keys | Debugging ignores data sensitivity | Use hashed identifiers |
| Ignoring record-size variation | Record-rate metrics are used alone | Monitor bytes and records together |

## Troubleshooting Checklist

### Partition-key design

- [ ] Review partition-key generation logic.
- [ ] Identify low-cardinality keys.
- [ ] Measure key frequency.
- [ ] Identify high-volume entities.
- [ ] Confirm ordering requirements.
- [ ] Evaluate composite or bucketed keys where appropriate.

### Shard distribution

- [ ] Confirm stream mode.
- [ ] Inspect open shard count.
- [ ] Inspect shard hash-key ranges.
- [ ] Enable enhanced shard-level monitoring.
- [ ] Compare incoming bytes by shard.
- [ ] Compare incoming records by shard.
- [ ] Inspect write throttling by shard.

### Consumer behavior

- [ ] Inspect iterator age by shard.
- [ ] Compare consumer worker utilization.
- [ ] Check processing duration.
- [ ] Inspect downstream latency.
- [ ] Verify checkpoint handling.
- [ ] Confirm idempotent processing.

### Remediation validation

- [ ] Verify the new partition-key distribution.
- [ ] Confirm write throttling has decreased.
- [ ] Confirm consumer lag is decreasing.
- [ ] Verify ordering requirements remain satisfied.
- [ ] Review capacity and cost after changes.
- [ ] Document the original cause and remediation.

## Interview Questions

**What causes a hot shard in Kinesis?**

A hot shard occurs when a disproportionate amount of traffic is routed to one shard. Common causes include low-cardinality partition keys, high-volume entities, and uneven record-size distribution.

**How does Kinesis select a shard for a record?**

Kinesis hashes the partition key and maps the resulting hash value to a shard's hash-key range. Records using the same partition key are routed to the same shard while the mapping remains unchanged.

**Why does increasing shard count not always solve hot-shard problems?**

Increasing shard count increases aggregate capacity, but a single high-volume partition key still maps to one shard at a time. Partition-key redesign may be necessary.

**What is the purpose of `ExplicitHashKey`?**

It allows a producer to specify the hash key used for shard placement instead of relying exclusively on the hash of the partition key. It provides more control over distribution but requires careful management of shard ranges and ordering semantics.

**How can partition-key sharding affect ordering?**

Splitting one entity across multiple partition keys can route its records to different shards. Kinesis does not provide global ordering across those shards, so downstream ordering may need to be reconstructed.

**How do you identify uneven record distribution?**

Enable enhanced shard-level monitoring and compare `IncomingBytes`, `IncomingRecords`, and throttling metrics across shards. Correlate the results with producer partition-key frequency.

**Does enhanced fan-out solve hot-shard write throttling?**

No. Enhanced fan-out improves consumer read throughput by providing dedicated read capacity. It does not increase shard write capacity or correct partition-key skew.

## Key Takeaways

- Hot shards are primarily a partition-key distribution problem, not necessarily an aggregate stream-capacity problem.
- Use enhanced shard-level monitoring to compare incoming bytes, record counts, throttling, and iterator age across shards.
- Design partition keys around both traffic distribution and business ordering requirements.
- Explicit hash keys and controlled key sharding can improve distribution but introduce additional operational and ordering complexity.
- Validate every remediation against producer throughput, consumer lag, downstream processing, ordering guarantees, and cost.