# 05- Advanced Streaming Questions

## Overview

Advanced Amazon Kinesis Data Streams concepts become important when building high-throughput, low-latency, fault-tolerant streaming systems.

At production scale, the engineering challenges extend beyond publishing and consuming records. They include:
- Managing ordering across partitioned streams.
- Coordinating distributed consumers.
- Handling shard lifecycle changes.
- Designing reliable replay and recovery.
- Controlling consumer lag.
- Integrating streaming workloads with databases and external systems.
- Managing schema evolution and event compatibility.
- Balancing throughput, latency, reliability, and cost.

This document covers advanced Kinesis interview questions and the architectural decisions required to operate streaming systems reliably.

## Advanced Ordering and Processing Semantics

### Does Kinesis Guarantee Exactly-Once Processing?

No. Kinesis Data Streams does not provide a general exactly-once guarantee for arbitrary application processing.

Kinesis stores records and allows consumers to retrieve them. Consumers manage their own processing progress through sequence numbers and checkpoints.

Duplicates can occur when:
- A producer retries after an ambiguous network timeout.
- A consumer crashes after processing but before checkpointing.
- A consumer restarts from an earlier checkpoint.
- A processing operation succeeds but its acknowledgment is lost.

A reliable architecture should use application-level idempotency.

```text
Kinesis Record
      |
      v
Consumer
      |
      v
Check Event ID
      |
      +---- Already Processed ----> Skip
      |
      +---- New Event ------------> Process
                                      |
                                      v
                                Commit Business Data
                                      |
                                      v
                                Commit Checkpoint
```

For database-backed processing, store the event ID and business changes in the same transaction.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should:
1. Attempt to insert the event ID.
2. Skip processing if the ID already exists.
3. Apply the business update.
4. Commit the transaction.
5. Advance the checkpoint after durable completion.

This provides effectively-once business effects within the database transaction boundary, assuming all relevant changes participate in that transaction.

External side effects require separate idempotency and reconciliation strategies.

### How Do You Maintain Ordering in a Distributed Streaming System?

Kinesis guarantees ordering within a shard, not globally across the stream.

To maintain ordering for a business entity:
- Use a stable partition key representing that entity.
- Ensure related records use the same key.
- Process records in shard order when ordering matters.
- Avoid parallel execution that reorders dependent operations.
- Coordinate checkpoint progression with completed processing.

Example:

```text
Partition Key: order-1001

Shard 1:
  order.created
  order.payment_authorized
  order.shipped

Partition Key: order-1002

Shard 2:
  order.created
  order.payment_failed
```

Events for the same order can be processed in shard order, while different orders can be processed independently.

### Can You Process Records from One Shard Concurrently?

Yes, but concurrency must preserve the required ordering semantics.

Suppose a consumer reads:

```text
Record 1
Record 2
Record 3
Record 4
```

If all records are submitted to independent workers, completion order may become:

```text
Record 2
Record 4
Record 1
Record 3
```

This can violate business ordering.

Possible approaches:

| Strategy | Behavior | Trade-off |
|---|---|---|
| Sequential processing | Processes records in order | Lower parallelism |
| Parallel processing by independent key | Preserves ordering within each key if correctly coordinated | More complex scheduling |
| Parallel processing with sequence tracking | Allows concurrent work while controlling checkpoint progress | Requires durable completion tracking |
| Batch processing | Processes groups of records together | Requires careful failure handling |

When records within a shard have dependencies, sequential processing is the simplest safe approach.

### What Is the Difference Between Sequence Number and Subsequence Number?

A Kinesis sequence number identifies a record's position within a shard.

When KPL aggregation is used, multiple user records can be contained inside one Kinesis record. KPL deaggregation uses subsequence numbers to identify individual user records within the aggregated record.

| Identifier | Purpose |
|---|---|
| Sequence number | Identifies a Kinesis record within a shard |
| Subsequence number | Identifies an individual user record inside an aggregated Kinesis record |
| Partition key | Determines record routing |
| Application event ID | Identifies a logical business event |

Consumers using KPL aggregation must account for subsequence numbers when checkpointing individual user records.

A checkpoint that only considers the outer Kinesis record may not represent the exact progress of every aggregated user record.

## Advanced Consumer Coordination

### What Is the Kinesis Client Library?

The Kinesis Client Library (KCL) simplifies the implementation of distributed Kinesis consumers.

It provides mechanisms for:
- Shard discovery.
- Lease management.
- Worker coordination.
- Checkpointing.
- Shard processing lifecycle.
- Recovery and reassignment.

KCL uses a DynamoDB lease table to coordinate workers.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Shard Discovery]
    B --> C[KCL Application]

    C --> D[Worker 1]
    C --> E[Worker 2]
    C --> F[Worker 3]

    D --> G[DynamoDB Lease Table]
    E --> G
    F --> G

    D --> H[Shard Processing]
    E --> H
    F --> H
```

Each worker acquires leases for shards and processes the shards it owns.

The lease table stores coordination and checkpoint information.

### What Is a Lease in KCL?

A lease represents ownership of a shard by a worker.

Only the worker holding the active lease should process that shard as its assigned owner.

Lease coordination allows multiple workers to distribute shard processing.

Important lease concepts include:
- Lease ownership.
- Lease renewal.
- Lease expiration.
- Lease reassignment.
- Checkpoint progression.

If a worker becomes unavailable and its lease is no longer renewed, another worker can acquire the lease according to the coordination protocol.

### What Happens When a KCL Worker Crashes?

A typical recovery sequence is:

1. The worker stops renewing its lease.
2. The lease becomes available for reassignment after the relevant lease timeout and coordination checks.
3. Another worker acquires the lease.
4. The new worker resumes from the stored checkpoint.
5. Records after that checkpoint are processed.

Previously processed but uncheckpointed records may be processed again.

Therefore, KCL does not remove the need for idempotent business processing.

### What Is a Shard Lease Table?

A shard lease table is a DynamoDB table used by KCL to coordinate distributed consumers.

It can contain information such as:
- Lease key.
- Lease owner.
- Lease counter.
- Checkpoint.
- Parent shard information.
- Child shard information.
- Lease coordination metadata.

The exact schema depends on the KCL version and configuration.

The table is operationally important. Its availability and permissions affect consumer coordination.

### How Does KCL Handle Shard Splitting?

When a shard is split, Kinesis creates child shards with parent relationships.

KCL tracks shard topology and coordinates processing of the resulting shards.

For a shard with child shards, processing and checkpoint completion of the parent influence when child processing can begin, depending on the consumer lifecycle and configured processing behavior.

This is important for preserving the intended shard lineage and ordering semantics.

Custom consumers must implement equivalent shard discovery and parent-child coordination if they do not use KCL.

## Enhanced Fan-Out and Advanced Read Patterns

### What Is Enhanced Fan-Out?

Enhanced fan-out provides dedicated read throughput for registered Kinesis consumers.

With shared-throughput consumption, consumers share the shard's read capacity.

With enhanced fan-out, each registered consumer receives dedicated read throughput per shard, subject to service limits.

It uses the `SubscribeToShard` API and an HTTP/2-based streaming connection.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Shard 1]
    A --> C[Shard 2]

    B --> D[Consumer A]
    B --> E[Consumer B]

    C --> D
    C --> E

    D --> F[Analytics Service]
    E --> G[Fraud Detection]
```

### When Should You Use Enhanced Fan-Out?

Use enhanced fan-out when:
- Multiple independent applications consume the same stream.
- Shared read throughput creates contention.
- Consumers need more predictable read capacity.
- Low-latency streaming delivery is important.

It may not be necessary for:
- A single low-volume consumer.
- Workloads that comfortably fit within shared throughput.
- Applications whose bottleneck is downstream processing rather than stream reads.

### What Is the Difference Between GetRecords and SubscribeToShard?

| Feature | GetRecords | SubscribeToShard |
|---|---|---|
| Consumption model | Polling | Streaming subscription |
| Throughput | Shared per-shard read capacity | Dedicated throughput for registered consumers |
| Consumer model | Shared-throughput consumer | Enhanced fan-out consumer |
| Typical use | Simpler consumers | Multiple independent high-throughput consumers |
| API behavior | Consumer requests records | Consumer subscribes to shard events |

Enhanced fan-out does not eliminate consumer-side processing bottlenecks or the need for checkpointing.

### Can Multiple Enhanced Fan-Out Consumers Read the Same Shard?

Yes.

Registered enhanced fan-out consumers can independently receive records from the same shard.

Each consumer maintains its own progress and processing state.

This is useful when different services need the same events without competing for shared read throughput.

## Advanced Scaling and Partitioning

### What Happens When a Hot Partition Key Exists?

A hot partition key causes a large percentage of records to map to one shard.

Increasing the number of shards does not necessarily solve the problem because the same partition key continues to map to one hash value.

Consider:

```text
Customer Events
       |
       v
Partition Key: customer-123
       |
       v
Single Hash Value
       |
       v
One Shard Receives Most Traffic
```

Possible solutions:
- Use a composite partition key.
- Introduce deterministic salting.
- Separate exceptionally high-volume entities.
- Reduce unnecessary event generation.
- Reevaluate ordering requirements.

### What Is Deterministic Partition-Key Salting?

Salting adds a deterministic suffix to a logical partition key to distribute records across multiple partition keys.

Example:

```python
import hashlib


def build_partition_key(
    customer_id: str,
    event_id: str,
    bucket_count: int = 8,
) -> str:
    if bucket_count < 1:
        raise ValueError("bucket_count must be positive")

    digest = hashlib.sha256(
        event_id.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(
        digest[:4],
        byteorder="big",
    ) % bucket_count

    return f"{customer_id}-{bucket}"
```

This can distribute events from one customer across several partition keys.

However, it changes the ordering model.

If all events for a customer must be processed sequentially, salting may be inappropriate.

### What Is Explicit Hash-Key Routing?

Explicit hash-key routing allows the producer to specify the hash value used for shard selection.

```python
response = kinesis.put_record(
    StreamName="customer-events",
    Data=b'{"event_type":"customer.updated"}',
    PartitionKey="customer-123",
    ExplicitHashKey="12345678901234567890",
)
```

It is useful for specialized routing requirements but introduces operational complexity.

The producer must understand the stream's hash-key ranges, and shard topology changes can affect the intended routing behavior.

Ordinary partition-key-based routing is preferable for most applications.

### Can Kinesis Provide Global Ordering?

No.

Kinesis provides ordering within a shard.

Global ordering across independent shards is not guaranteed.

If global ordering is a strict requirement, the architecture must serialize the relevant workload into a single ordered processing path or implement an application-level ordering mechanism.

This can significantly reduce throughput and increase latency.

A better design is usually to define the smallest business entity that requires ordering and partition by that entity.

## Advanced Reliability Patterns

### What Is the Transactional Outbox Pattern?

The transactional outbox pattern solves the dual-write problem between a relational database and Kinesis.

Without an outbox:

```text
Database Transaction
        |
        v
Publish Event to Kinesis
```

If the database commits but Kinesis publishing fails, the business operation and event stream become inconsistent.

With an outbox:

```mermaid
flowchart TD
    A[Backend API] --> B[Database Transaction]
    B --> C[Update Business Data]
    B --> D[Insert Outbox Event]
    C --> E[Commit]
    D --> E

    E --> F[Outbox Publisher]
    F --> G[Kinesis Data Stream]
    G --> H[Consumers]
```

The business update and outbox insertion happen in one database transaction.

A separate publisher reads pending outbox records and publishes them.

The publisher can retry failed records without losing the original publication intent.

Duplicate publication remains possible if the publisher crashes after Kinesis accepts a record but before the outbox row is marked as delivered.

Consumers must therefore be idempotent.

### How Do You Handle Poison Records?

Kinesis does not provide a native SQS-style dead-letter queue for arbitrary consumer processing failures.

A poison record may repeatedly fail because of:
- Invalid JSON.
- Unsupported schema version.
- Missing required fields.
- Unexpected business state.
- Application bugs.

A production consumer should use a quarantine strategy.

```mermaid
flowchart TD
    A[Read Record] --> B[Process Record]
    B --> C{Processing Successful?}

    C -->|Yes| D[Commit Business Data]
    D --> E[Checkpoint]

    C -->|No| F[Classify Error]
    F --> G[Persist to Quarantine]
    G --> H{Quarantine Successful?}

    H -->|Yes| I[Advance According to Recovery Policy]
    H -->|No| J[Retry or Stop Processing]
```

Quarantine destinations may include:
- SQS.
- S3.
- A separate Kinesis stream.
- A durable database table.

Do not advance the checkpoint until the record has been successfully processed or durably quarantined according to the recovery policy.

### How Do You Handle External API Failures During Consumer Processing?

External API calls introduce another failure boundary.

For example:

```text
Kinesis Consumer
      |
      v
Payment Provider API
      |
      v
Timeout
```

The provider may have completed the operation even if the consumer did not receive the response.

Recommended practices:
- Use provider-supported idempotency keys.
- Apply bounded retries.
- Use exponential backoff with jitter.
- Record request and event correlation IDs.
- Persist processing state.
- Reconcile ambiguous outcomes.
- Avoid holding shard progress indefinitely.

Do not assume that an HTTP timeout means the external operation failed.

### What Is the Difference Between Checkpointing and Idempotency?

| Checkpointing | Idempotency |
|---|---|
| Tracks consumer progress | Prevents duplicate business effects |
| Controls where processing resumes | Controls how repeated events affect the application |
| Usually maintained per shard | Usually maintained per business event |
| Helps recovery | Helps safe replay and retry |
| Does not prevent duplicates | Does not replace checkpointing |

Both mechanisms are required for reliable streaming consumers.

## Schema Evolution and Event Contracts

### Why Is Schema Evolution Important?

Streaming systems often have multiple producers and consumers deployed independently.

A producer may add a field or change an event representation while older consumers are still running.

Without a versioning strategy, deployments can break downstream processing.

Example event envelope:

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "schema_version": 2,
  "occurred_at": "2026-11-27T10:30:00Z",
  "producer": "order-service",
  "correlation_id": "req-98765",
  "data": {
    "order_id": "ORD-10025",
    "customer_id": "CUST-100",
    "currency": "INR",
    "total_amount": 1499.00
  }
}
```

A versioned event contract helps consumers determine how to interpret the payload.

### How Should You Evolve Event Schemas?

Recommended practices:
- Add optional fields where possible.
- Avoid silently changing field meaning.
- Preserve backward compatibility.
- Version breaking changes.
- Validate producer payloads.
- Test consumer compatibility.
- Maintain documented event contracts.

A schema registry can help manage schema definitions and compatibility rules.

### What Is the Difference Between Event Time and Processing Time?

| Event time | Processing time |
|---|---|
| Time when the business event occurred | Time when the consumer processes the record |
| Generated by the producer or source system | Determined by the consumer |
| Used for event-time analytics | Used for operational latency measurement |
| Can arrive out of order | Reflects actual processing sequence |

A delayed event may arrive after a newer event.

Applications performing time-windowed aggregation should distinguish event time from processing time.

## Event-Time Processing and Windowing

### What Is Windowing in Stream Processing?

Windowing groups events into time-based or count-based processing windows.

It is commonly used for:
- Real-time analytics.
- Fraud detection.
- Aggregations.
- Monitoring.
- Time-series calculations.

Common window types:

| Window type | Description |
|---|---|
| Tumbling window | Fixed-size, non-overlapping intervals |
| Sliding window | Windows overlap as time advances |
| Session window | Groups events based on periods of activity separated by inactivity |

Kinesis Data Streams provides the underlying streaming infrastructure, but windowing and event-time aggregation require an appropriate processing layer.

Examples include:
- Managed Apache Flink applications.
- Apache Flink running on managed infrastructure.
- Custom stream-processing applications.

### What Is a Late-Arriving Event?

A late-arriving event is an event that reaches the processing system after the expected event-time window.

Example:

```text
Event A: 10:00:05
Event B: 10:00:10
Event C: 10:00:03 (arrives at 10:00:20)
```

Event C occurred earlier but arrived later.

Stream-processing systems can use watermarks and allowed lateness to decide how to handle late events.

The application must define whether late records:
- Update previous aggregates.
- Are written to a correction stream.
- Are discarded.
- Trigger recomputation.

### What Is a Watermark?

A watermark is a stream-processing mechanism used to estimate how far event time has progressed.

It helps a processing engine decide when a time window is sufficiently complete to emit results.

Watermarks are not a Kinesis Data Streams delivery guarantee. They are implemented by stream-processing frameworks such as Apache Flink.

## Kinesis and Stream Processing Frameworks

### What Is the Difference Between Kinesis Data Streams and Managed Service for Apache Flink?

Kinesis Data Streams provides durable, partitioned streaming ingestion.

Managed Service for Apache Flink provides stream-processing capabilities such as:
- Stateful processing.
- Windowing.
- Event-time processing.
- Aggregations.
- Complex event processing.

| Kinesis Data Streams | Managed Service for Apache Flink |
|---|---|
| Stream ingestion and retention | Stream computation |
| Partitioned records | Stateful processing operators |
| Producer and consumer APIs | Streaming application runtime |
| Shard-based throughput | Parallel processing and operator scaling |
| Supports multiple independent consumers | Processes streams using Flink jobs |

They are complementary services.

### When Would You Use Kinesis with Apache Flink?

Use this combination when an application requires:
- Real-time aggregation.
- Stateful stream processing.
- Event-time windows.
- Complex transformations.
- Pattern detection.
- Continuous enrichment.

Example:

```mermaid
flowchart LR
    A[Application Events] --> B[Kinesis Data Streams]
    B --> C[Apache Flink]
    C --> D[Real-Time Aggregation]
    D --> E[Redis]
    D --> F[S3]
    D --> G[Analytics Database]
```

Flink handles computation while Kinesis provides the streaming input.

## Advanced Security and Operational Questions

### How Do You Secure a High-Throughput Kinesis Architecture?

Use layered security controls.

**Identity and access**
- Assign separate producer and consumer roles.
- Grant least-privilege IAM permissions.
- Restrict stream access by ARN.
- Use workload identities instead of long-lived credentials.

**Encryption**
- Enable server-side encryption.
- Use AWS KMS where customer-managed key control is required.
- Restrict key usage through IAM and key policies.
- Plan key rotation and recovery.

**Network**
- Use VPC endpoints where private connectivity is required.
- Apply endpoint policies.
- Restrict network access where applicable.

**Application**
- Avoid sensitive data in event payloads unless required.
- Do not log full records by default.
- Validate event schemas.
- Protect quarantine and archival destinations.

### What Should You Monitor in an Advanced Streaming System?

| Area | Signals |
|---|---|
| Producer | Publish latency, failures, retries, throttling |
| Stream | Incoming bytes, incoming records, shard-level utilization |
| Consumer | Iterator age, processing latency, checkpoint progress |
| Processing | Failed events, duplicate events, quarantine volume |
| Downstream | Database latency, API errors, connection pool usage |
| Coordination | Lease ownership, worker failures, checkpoint health |
| Recovery | Replay volume, recovery duration, retention headroom |

Monitor both AWS service metrics and application-level business metrics.

### How Do You Design Disaster Recovery for Kinesis?

Define:
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Regional failure assumptions.
- Replication strategy.
- Consumer recovery behavior.
- Checkpoint recovery.
- Data archival.
- Replay procedures.

A production architecture may use cross-Region replication and S3 archival.

Do not assume that Kinesis automatically provides cross-Region disaster recovery.

The replication process must account for duplicates, ordering, and independent consumer progress.

## Advanced Architecture Scenarios

### Scenario: Multiple Services Need the Same Events with Independent Processing Speeds. How Would You Design It?

I would use one Kinesis stream with independent consumer applications.

For example:

```mermaid
flowchart TD
    A[Order Service] --> B[Kinesis Data Stream]

    B --> C[Fraud Consumer]
    B --> D[Analytics Consumer]
    B --> E[Notification Consumer]

    C --> F[Fraud Database]
    D --> G[Data Lake]
    E --> H[Notification Service]
```

Each consumer maintains independent progress.

I would evaluate enhanced fan-out if shared read throughput becomes a bottleneck.

### Scenario: A Consumer Is Processing Events Out of Order. How Would You Investigate?

I would inspect:
- Partition-key consistency.
- Shard assignment.
- Concurrent processing behavior.
- Worker scheduling.
- Checkpoint implementation.
- Downstream asynchronous operations.

I would verify whether the business ordering requirement is per entity or global.

If ordering is required per entity, I would ensure that related records use the same partition key and that processing preserves their sequence.

### Scenario: Your Consumer Crashes During a Database Transaction. How Do You Prevent Data Inconsistency?

I would use a database transaction that atomically commits the idempotency marker and business changes.

If the transaction rolls back, the record can be retried.

If the transaction commits but the consumer crashes before checkpointing, the record may be delivered again, but the idempotency marker prevents duplicate business effects.

### Scenario: Your Kinesis Stream Is Ingesting Data Successfully, but Your Analytics Dashboard Is Stale. What Would You Check?

I would investigate the complete pipeline:

1. Incoming stream metrics.
2. Consumer iterator age.
3. Consumer processing errors.
4. Checkpoint progression.
5. Transformation latency.
6. Database or analytics sink latency.
7. Failed writes and retry queues.

Successful ingestion does not prove successful downstream processing.

### Scenario: You Need to Reprocess the Entire Stream. How Would You Do It?

I would first determine whether the records are still within the configured retention period.

Then I would:
- Create an independent consumer application or replay workflow.
- Start from `TRIM_HORIZON` or an appropriate timestamp.
- Use a separate checkpoint namespace.
- Ensure the destination supports idempotent writes.
- Control replay throughput.
- Monitor downstream capacity.
- Compare replayed results with existing state.

If the required records have expired from Kinesis, I would use an external archive such as S3.

### Scenario: A Consumer Is Processing Millions of Events and PostgreSQL Is Becoming the Bottleneck. What Would You Do?

I would avoid simply increasing consumer concurrency.

I would investigate:
- Query execution plans.
- Index usage.
- Connection pool saturation.
- Transaction duration.
- Lock contention.
- Batch write opportunities.
- Duplicate database operations.

I would consider bulk operations, partitioned processing, database-side aggregation, or an intermediate durable buffer where appropriate.

The objective is to balance stream consumption with database processing capacity.

## Common Advanced-Level Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming Kinesis provides exactly-once business processing | Retries and recovery can produce duplicate effects | Implement durable idempotency |
| Treating sequence numbers as global identifiers | Sequence numbers are shard-specific | Use application event IDs |
| Parallelizing records without ordering control | Business events may complete out of order | Coordinate processing by ordering key |
| Checkpointing before business completion | Can cause skipped processing after a crash | Commit business effects before checkpointing |
| Assuming KCL removes duplicate processing | KCL coordinates consumers but does not make business operations exactly once | Keep consumers idempotent |
| Using enhanced fan-out to fix slow database processing | Dedicated read capacity does not improve downstream capacity | Optimize the processing pipeline |
| Assuming Kinesis has a native consumer DLQ | Arbitrary processing failures require application handling | Implement durable quarantine |
| Ignoring KPL deaggregation | Aggregated user records may be interpreted incorrectly | Use compatible deaggregation logic |
| Assuming global ordering | Ordering is shard-scoped | Partition by the entity requiring order |
| Treating watermarks as Kinesis functionality | Watermarks belong to stream-processing frameworks | Use Flink or another processing engine |
| Replaying into production without isolation | Can duplicate side effects or overload dependencies | Use controlled replay and idempotent destinations |

## Best Practices

- Design partition keys around the smallest business entity requiring ordering.
- Use stable application event IDs for deduplication.
- Commit business changes before advancing consumer checkpoints.
- Use KCL when distributed shard coordination and lifecycle management are required.
- Evaluate enhanced fan-out for independent high-throughput consumers.
- Use KPL aggregation only when producer throughput justifies its complexity.
- Handle shard splits and merges dynamically.
- Quarantine poison records durably before advancing progress.
- Use transactional outbox publishing for critical database-to-stream events.
- Version event schemas and validate compatibility.
- Apply bounded concurrency and downstream backpressure.
- Monitor shard-level utilization, iterator age, checkpoint progress, and processing failures.
- Define replay, retention, and disaster recovery procedures before production deployment.
- Test duplicate delivery, worker failure, shard topology changes, and regional recovery.

## Key Takeaways

- Kinesis provides shard-level ordering and retained records, but reliable business processing requires application-level idempotency and checkpoint coordination.
- KCL simplifies distributed consumer coordination through leases, shard discovery, and checkpoint management.
- Enhanced fan-out provides dedicated read throughput but does not solve application processing or downstream bottlenecks.
- Advanced streaming architectures require deliberate handling of schema evolution, event time, poison records, replay, and external side effects.
- Production reliability depends on durable recovery mechanisms, controlled concurrency, observability, and tested disaster recovery procedures.