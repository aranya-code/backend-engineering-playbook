# 09- Common Anti-Patterns

## Overview

Amazon Kinesis Data Streams is designed for building scalable, durable, real-time streaming systems. However, incorrect partitioning, consumer design, checkpoint management, capacity planning, and operational practices can introduce bottlenecks or compromise data reliability.

Many Kinesis production problems are not caused by the service itself. They result from treating a distributed streaming platform like a conventional message queue or assuming that adding consumers automatically increases throughput.

This document covers common Kinesis Data Streams anti-patterns, explains why they cause problems, and provides practical alternatives for production backend systems.

## Treating Kinesis Like a Traditional Message Queue

Kinesis Data Streams is a partitioned streaming service. It retains records for a configured period and allows multiple independent consumers to read the same stream.

It is not equivalent to a competing-consumer queue such as Amazon SQS.

### The Anti-Pattern

Designing consumers with the assumption that each record will be delivered to exactly one consumer.

For example, deploying five identical consumers and expecting Kinesis to distribute every record among them automatically.

### Why It Fails

Kinesis distributes records across shards using partition keys. Consumer applications read from shards and maintain their own processing progress.

Multiple independent consumers can read the same records. They do not automatically compete for exclusive ownership of each record in the same way that SQS consumers do.

### Recommended Approach

Choose the service based on the required delivery and consumption model.

| Requirement | Recommended service |
|---|---|
| Independent consumers need the same event stream | Kinesis Data Streams |
| Competing workers process individual jobs | SQS |
| Event routing and notification fan-out | SNS |
| Distributed event streaming with a broader Kafka ecosystem | Amazon MSK or another Kafka deployment |

If using Kinesis for parallel processing, explicitly design shard assignment, consumer coordination, checkpointing, and processing concurrency.

## Poor Partition Key Design

Partition key selection is one of the most important Kinesis design decisions.

Kinesis uses partition keys to distribute records across shards. A partition key is hashed to determine the shard that receives a record.

### The Anti-Pattern

Using a constant or low-cardinality partition key.

```python
partition_key = "orders"
```

If every record uses the same partition key, records are directed to the same shard.

This creates a hot shard even when the stream has many available shards.

### Why It Fails

A hot shard can reach its throughput limits while other shards remain underutilized.

Consequences include:

- Increased write throttling.
- Uneven read throughput.
- Consumer lag.
- Reduced scalability.
- Poor utilization of provisioned capacity.

### Recommended Approach

Choose a partition key that distributes traffic across the stream while preserving the ordering requirements of the application.

Example:

```python
partition_key = str(order["customer_id"])
```

This distributes records across customers while preserving ordering for records that use the same customer ID.

However, a single high-volume customer can still create a hot shard.

For workloads requiring higher throughput per logical entity, consider a controlled sharding strategy.

```python
import hashlib


def get_partition_key(customer_id: str, shard_count: int = 16) -> str:
    digest = hashlib.sha256(
        customer_id.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(digest[:8], "big") % shard_count

    return f"{customer_id}#{bucket}"
```

This strategy distributes records across multiple partition-key values, but it changes the ordering model. Records for one customer can now be processed across multiple shards.

Use it only when the application can tolerate or independently enforce the required ordering.

### Partition Key Design Guidelines

| Workload | Possible partition key |
|---|---|
| Order processing | `order_id` |
| Customer activity | `customer_id` |
| Device telemetry | `device_id` |
| Financial events | Account or transaction grouping key |
| Application logs | Service or tenant identifier, depending on cardinality |

The correct partition key depends on both traffic distribution and ordering requirements.

## Ignoring Hot Shards

Adding shards does not automatically solve a hot-shard problem.

### The Anti-Pattern

Increasing stream capacity without investigating partition-key distribution.

For example, doubling the shard count while continuing to send every record with the same partition key.

### Why It Fails

A given partition key maps to a specific hash range. Increasing the number of shards changes the hash-range layout, but a constant partition key still targets only one resulting shard.

The underlying distribution problem remains.

### Recommended Approach

Monitor shard-level utilization and identify skewed partition keys.

Investigate:

- Records written per partition key.
- Write throughput per shard.
- Read throughput per shard.
- `WriteProvisionedThroughputExceeded`.
- `ReadProvisionedThroughputExceeded`.
- Consumer processing latency.

Use application-level partition-key metrics or sampled traffic analysis to identify dominant keys.

Do not log every partition key indiscriminately if the values contain sensitive or high-cardinality information.

## Assuming More Shards Always Mean Better Performance

### The Anti-Pattern

Provisioning a large number of shards without estimating actual workload requirements.

### Why It Fails

Additional shards increase capacity but also introduce operational and cost implications.

They can increase:

- Provisioned capacity costs.
- Consumer coordination overhead.
- Number of shard leases.
- Checkpoint operations.
- Monitoring complexity.
- Resource usage in shard-processing applications.

A consumer must still read and process records efficiently.

### Recommended Approach

Estimate capacity using expected record volume and size.

For provisioned mode, a shard traditionally provides approximately:

| Capacity dimension | Per-shard limit |
|---|---:|
| Writes | 1 MiB/second or 1,000 records/second |
| Reads using shared throughput | 2 MiB/second |

These limits apply to provisioned shard capacity and are subject to service quotas and operating-mode details.

For example, if a workload generates 8 MiB/second of writes, a rough initial estimate is:

```text
Required shards = 8 MiB/second / 1 MiB/second
                = 8 shards
```

Add appropriate headroom for bursts and uneven partition-key distribution.

Do not treat this calculation as a complete capacity plan. Record size, request distribution, consumer count, and operational limits also matter.

Consider on-demand capacity mode when traffic is variable and its scaling behavior fits the workload.

## Using One Consumer for Every Workload

### The Anti-Pattern

Using one shared consumer application to process unrelated event types.

For example:

```text
Kinesis Stream
    |
    v
Single Consumer
    |
    +--> Order Processing
    +--> Billing
    +--> Notifications
    +--> Analytics
```

### Why It Fails

Different workloads have different processing characteristics.

A slow analytics operation can delay order processing. A failure in one event handler can affect unrelated event types.

This creates unnecessary coupling.

### Recommended Approach

Use independent consumer applications or independent consumer pipelines for workloads with different requirements.

```mermaid
flowchart TD
    S[Kinesis Data Stream]
    S --> O[Order Consumer]
    S --> B[Billing Consumer]
    S --> N[Notification Consumer]
    S --> A[Analytics Consumer]

    O --> OD[(Orders Database)]
    B --> BD[(Billing Database)]
    N --> NS[Notification Service]
    A --> D[Data Lake]
```

Each consumer should maintain independent processing progress and operational monitoring.

This allows:

- Independent deployment.
- Separate scaling policies.
- Failure isolation.
- Different retention and replay strategies.
- Independent processing latency targets.

Choose a shared consumer only when the workloads have compatible processing, ownership, and failure characteristics.

## Confusing Enhanced Fan-Out with Consumer Parallelism

Enhanced fan-out provides dedicated read throughput for registered consumers.

It does not automatically increase the number of records that an application can process concurrently.

### The Anti-Pattern

Enabling enhanced fan-out and assuming that application processing bottlenecks will disappear.

### Why It Fails

Enhanced fan-out changes how consumers receive records. It does not eliminate:

- Slow database queries.
- CPU-intensive transformations.
- Blocking external API calls.
- Insufficient worker concurrency.
- Poor checkpoint design.

### Recommended Approach

Use enhanced fan-out when multiple consumers need dedicated read throughput and the shared-throughput model becomes a bottleneck.

For application throughput, separately optimize:

- Record-processing concurrency.
- Database connection pools.
- External API limits.
- Batch processing.
- Checkpoint frequency.
- Per-shard processing latency.

## Treating Sequence Numbers as Global Ordering Guarantees

### The Anti-Pattern

Assuming that Kinesis provides one globally ordered sequence across every shard.

### Why It Fails

Kinesis sequence numbers are associated with records within shard processing.

A stream contains multiple shards, and records in different shards do not have a single global ordering guarantee.

### Recommended Approach

Use partition keys to preserve ordering for related records.

If business processing requires ordering across multiple entities or shards, implement an explicit coordination or sequencing mechanism.

For example:

- Aggregate version numbers.
- Database sequence validation.
- Entity-level event ordering.
- State-transition validation.

Do not rely on arrival time or sequence numbers from unrelated shards to reconstruct a global business order.

## Processing Records Before Checkpointing Without Idempotency

Kinesis consumers commonly process records and then checkpoint progress.

### The Anti-Pattern

Assuming that a successfully completed business operation will never be repeated.

### Why It Fails

Consider this sequence:

1. Consumer reads a record.
2. Consumer updates PostgreSQL.
3. Consumer crashes before checkpointing.
4. The record is delivered again after the consumer resumes.
5. The business operation executes twice.

Kinesis checkpointing does not provide exactly-once execution of arbitrary external side effects.

### Recommended Approach

Use idempotent processing.

A stable event identifier can be stored in a database with a unique constraint.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The event-processing transaction should atomically record the event and update business state.

```python
from django.db import transaction


def process_event(event: dict) -> bool:
    with transaction.atomic():
        _, created = ProcessedEvent.objects.get_or_create(
            event_id=event["event_id"]
        )

        if not created:
            return False

        order = Order.objects.select_for_update().get(
            id=event["order_id"]
        )

        order.status = event["status"]
        order.save(update_fields=["status"])

    return True
```

The database uniqueness constraint is essential for concurrent duplicate protection.

For external APIs, use provider-supported idempotency keys or a durable reconciliation workflow.

## Checkpointing Too Frequently

### The Anti-Pattern

Checkpointing every individual record regardless of workload.

### Why It Fails

Checkpoint operations introduce additional coordination and storage overhead.

Frequent checkpointing can reduce processing throughput, particularly when records arrive at high volume.

### Recommended Approach

Checkpoint at controlled intervals or after processing a batch.

Choose a strategy based on:

- Record volume.
- Processing duration.
- Acceptable replay volume.
- Checkpoint overhead.
- Failure recovery requirements.

A checkpoint should never advance beyond records that have not been durably processed.

For concurrent processing, track completed records carefully. A later record completing does not mean earlier records are safe to checkpoint.

## Checkpointing Before Processing Completes

### The Anti-Pattern

Advancing the checkpoint before the corresponding business operation is durable.

### Why It Fails

Consider:

```text
Read record
    |
Checkpoint
    |
Update database
    |
Database operation fails
```

The consumer may resume after the checkpoint and skip the failed record.

This creates message-processing loss from the application's perspective.

### Recommended Approach

Use the following order:

```text
Read records
    |
Process records
    |
Commit durable business changes
    |
Checkpoint completed progress
```

The checkpoint must represent the highest contiguous position that has been successfully processed according to the application's ordering requirements.

## Unbounded Concurrent Processing

### The Anti-Pattern

Submitting every received record to an unbounded thread pool or asynchronous task queue.

```python
for record in records:
    executor.submit(process_record, record)
```

### Why It Fails

Unbounded concurrency can overwhelm:

- PostgreSQL connection pools.
- Redis.
- External REST APIs.
- CPU and memory resources.
- Downstream queues.

It can also cause records to complete out of order.

### Recommended Approach

Use bounded concurrency and explicit backpressure.

```python
from concurrent.futures import ThreadPoolExecutor


def process_batch(records: list[dict]) -> None:
    with ThreadPoolExecutor(max_workers=8) as executor:
        futures = [
            executor.submit(process_record, record)
            for record in records
        ]

        for future in futures:
            future.result()
```

This example bounds the number of active workers within the batch.

Production implementations should also:

- Limit batch size.
- Control outstanding tasks.
- Handle individual record failures.
- Preserve checkpoint ordering.
- Apply timeouts to external dependencies.
- Stop reading when downstream capacity is exhausted.

For CPU-intensive Python workloads, consider process-based execution or separate worker services rather than assuming threads provide CPU parallelism.

## Ignoring Consumer Lag

### The Anti-Pattern

Monitoring only whether the consumer process is running.

### Why It Fails

A healthy process can still be unable to keep up with incoming records.

Consumer lag can grow continuously while the application reports no process-level failures.

### Recommended Approach

Monitor:

- Iterator age.
- Records processed per second.
- Incoming records per second.
- Processing duration.
- Checkpoint progress.
- Per-shard backlog.
- Throttling metrics.

For Kinesis Data Streams, `GetRecords.IteratorAgeMilliseconds` is a key indicator of how far behind a consumer is reading.

For enhanced fan-out consumers, monitor the corresponding consumer read metrics and application-level processing progress.

Set alerts based on business latency requirements, not arbitrary thresholds.

## Ignoring Retention Limits

### The Anti-Pattern

Treating Kinesis retention as permanent storage.

### Why It Fails

Records remain available only for the configured retention period.

If consumers fall behind beyond the retention window, records can expire before they are processed or replayed.

### Recommended Approach

Configure retention based on:

- Recovery objectives.
- Expected consumer outages.
- Replay requirements.
- Incident response duration.
- Storage cost.

Monitor consumer lag and alert well before records approach expiration.

For long-term archival and replay, use a durable storage destination such as Amazon S3.

A typical architecture is:

```mermaid
flowchart TD
    P[Producers] --> K[Kinesis Data Streams]
    K --> C[Consumer Applications]
    K --> F[Firehose or Archival Consumer]
    F --> S3[(Amazon S3 Data Lake)]
    S3 --> R[Replay and Reprocessing Jobs]
```

S3 archival should be designed with appropriate delivery, partitioning, schema, and recovery guarantees. Do not assume that archival automatically provides a transactionally consistent copy of every stream record.

## Using Kinesis as a Long-Term Database

### The Anti-Pattern

Using Kinesis as the primary system of record for business entities.

For example, repeatedly scanning a stream to reconstruct the current state of every order.

### Why It Fails

Kinesis is optimized for streaming ingestion and consumption, not arbitrary transactional queries.

It does not replace:

- PostgreSQL for relational transactions.
- DynamoDB for key-value access patterns.
- S3 for durable analytical storage.
- OpenSearch for search workloads.

### Recommended Approach

Use Kinesis as the event transport layer and persist data in systems designed for the required access patterns.

```text
Producers
    |
    v
Kinesis Data Streams
    |
    +--> PostgreSQL / DynamoDB
    |
    +--> Amazon S3
    |
    +--> Analytics Platform
```

Select the destination based on query patterns, consistency requirements, and retention needs.

## Ignoring Producer Retry Semantics

### The Anti-Pattern

Retrying failed `PutRecord` or `PutRecords` operations without understanding partial success.

### Why It Fails

`PutRecords` can return a successful HTTP response while individual records fail.

Blindly retrying the entire batch can duplicate records that were already accepted.

### Recommended Approach

Inspect the response and retry only failed records.

```python
response = kinesis.put_records(
    StreamName="orders-stream",
    Records=records,
)

failed_count = response["FailedRecordCount"]

if failed_count:
    for record, result in zip(records, response["Records"]):
        if "ErrorCode" in result:
            retry_record(record, result["ErrorCode"])
```

A production producer should implement:

- Bounded retries.
- Exponential backoff with jitter.
- Per-record failure tracking.
- Stable application event identifiers.
- Duplicate-tolerant consumers.
- Durable handling of records that cannot be published.

For strict ordering requirements, consider the implications of retrying individual records. A failed record may be retried after later records have already been accepted.

Use `PutRecord` with an appropriate partition key and sequence-number coordination where ordering requirements demand it, or design application-level sequencing.

## Treating PutRecords as an Atomic Transaction

### The Anti-Pattern

Assuming that a `PutRecords` request either writes every record or writes none.

### Why It Fails

`PutRecords` is not an all-or-nothing transaction.

Individual records can succeed or fail independently.

### Recommended Approach

Inspect every result entry.

Track:

- Accepted records.
- Failed records.
- Error codes.
- Retry attempts.
- Final publication outcomes.

Do not mark a batch as fully published solely because the API request returned successfully.

## Ignoring Producer Backpressure

### The Anti-Pattern

Continuously publishing records regardless of throttling or downstream capacity.

### Why It Fails

When write throughput exceeds available capacity, producers can experience throttling and retry storms.

This can increase latency and memory consumption while making the overload worse.

### Recommended Approach

Implement producer-side backpressure:

- Use bounded queues between event generation and publishing.
- Apply bounded retries with exponential backoff and jitter.
- Limit concurrent publishing requests.
- Monitor write throttling.
- Scale capacity based on observed demand.
- Persist events when temporary buffering is insufficient.

For critical business events, consider a transactional outbox pattern so database commits and event publication can be reconciled reliably.

## Ignoring Enhanced Fan-Out Consumer Limits

### The Anti-Pattern

Registering consumers without accounting for enhanced fan-out quotas and operational requirements.

### Why It Fails

Enhanced fan-out has service quotas and requires registered stream consumers.

It also introduces additional resource and cost considerations.

### Recommended Approach

Before adopting enhanced fan-out:

- Identify the number of independent consumers.
- Estimate per-consumer read throughput.
- Evaluate shared-throughput contention.
- Review service quotas.
- Monitor consumer registration and lifecycle.
- Include enhanced fan-out costs in capacity planning.

Use shared-throughput consumers when workloads do not require dedicated read throughput.

## Assuming Resharding Is Operationally Free

### The Anti-Pattern

Changing shard count without considering consumer coordination and processing behavior.

### Why It Fails

Resharding changes shard topology.

Consumers using KCL or custom shard-management logic must handle shard lifecycle changes, including parent and child shard relationships.

A poorly designed consumer can process records incorrectly or delay progress during resharding.

### Recommended Approach

Use managed consumer coordination where possible.

For KCL-based applications:

- Use a supported KCL version.
- Monitor lease acquisition and shard processing.
- Handle shard completion and child-shard discovery.
- Validate checkpoint behavior during topology changes.
- Test resharding under realistic traffic.

Do not assume that adding shards immediately distributes existing records or guarantees an immediate throughput increase.

## Using Application Timestamps as the Only Ordering Mechanism

### The Anti-Pattern

Sorting records by producer timestamps and treating the result as authoritative event order.

### Why It Fails

Producer clocks can differ, timestamps can be delayed, and records can be retried.

A timestamp does not guarantee the original order in which records were accepted by Kinesis.

### Recommended Approach

Use an explicit ordering model:

- Partition keys for related records.
- Sequence numbers for shard-level stream position.
- Aggregate versions for business state.
- Event IDs for deduplication.
- Producer timestamps for event-time analysis where appropriate.

For analytics, distinguish event time from ingestion time.

## Ignoring Poison Records

### The Anti-Pattern

Allowing one malformed or permanently failing record to repeatedly fail processing without isolating it.

### Why It Fails

A poison record can prevent progress when the consumer processes records sequentially and checkpoints only after successful processing.

Repeated retries can also waste compute and delay healthy records in the same shard.

### Recommended Approach

Implement explicit failure classification:

| Failure type | Recommended action |
|---|---|
| Temporary network failure | Retry with bounded backoff |
| Dependency throttling | Back off and retry |
| Invalid schema | Send to a failure store |
| Unsupported event version | Quarantine for investigation |
| Permanent business validation failure | Record rejection and continue according to business policy |
| Unexpected application exception | Alert and apply controlled recovery |

A Kinesis stream does not provide an SQS-style native dead-letter queue attached to each shard.

For failed records, applications commonly publish the original record and failure metadata to a dedicated SQS queue, another Kinesis stream, or durable S3 storage.

Only advance the checkpoint after the record has been durably processed or durably quarantined according to the application's recovery policy.

## Ignoring Schema Evolution

### The Anti-Pattern

Changing event payload structures without considering existing consumers.

For example, removing a field that an older consumer still requires.

### Why It Fails

Kinesis producers and consumers are independently deployed.

A schema change can break consumers that have not yet been updated.

### Recommended Approach

Use explicit event contracts.

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "schema_version": 2,
  "occurred_at": "2026-11-27T10:30:00Z",
  "data": {
    "order_id": "ord-1042",
    "customer_id": "cus-208"
  }
}
```

Adopt compatibility rules:

- Prefer additive changes.
- Avoid silently changing field meaning.
- Define required and optional fields.
- Maintain backward-compatible consumers.
- Validate schemas in CI/CD.
- Test producers against supported consumer versions.

For larger event ecosystems, consider a schema registry and a formal schema compatibility policy.

## Logging Entire Records

### The Anti-Pattern

Logging complete Kinesis records for every processing operation.

### Why It Fails

Streaming workloads can generate large log volumes.

Full payload logging can:

- Increase CloudWatch costs.
- Expose personal or financial information.
- Make operational logs difficult to search.
- Increase storage and ingestion overhead.

### Recommended Approach

Log structured metadata.

```python
logger.info(
    "Kinesis record processed",
    extra={
        "event_id": event["event_id"],
        "event_type": event["event_type"],
        "shard_id": shard_id,
        "sequence_number": sequence_number,
    },
)
```

Log full payloads only when explicitly required and protected by appropriate access controls, retention policies, and data-masking rules.

## Insufficient Monitoring

### The Anti-Pattern

Monitoring only stream-level incoming record counts.

### Why It Fails

A stream can accept records successfully while consumers fall behind or fail to process them.

Producer health does not prove end-to-end business processing health.

### Recommended Approach

Monitor the complete pipeline.

| Area | Important signals |
|---|---|
| Producers | Incoming records, write throughput, throttling, failed records |
| Stream | Incoming bytes, incoming records, iterator age, shard utilization |
| Consumers | Records processed, processing latency, checkpoint progress |
| Reliability | Duplicate events, failed records, retry count |
| Dependencies | Database latency, API errors, connection utilization |
| Business | Completed orders, rejected transactions, delayed events |

For Kinesis Data Streams, useful CloudWatch metrics include:

- `IncomingBytes`
- `IncomingRecords`
- `PutRecord.Success`
- `PutRecords.Success`
- `WriteProvisionedThroughputExceeded`
- `ReadProvisionedThroughputExceeded`
- `GetRecords.IteratorAgeMilliseconds`
- `GetRecords.Records`
- `GetRecords.Bytes`

Metric availability and dimensions vary by operation and monitoring configuration. Use enhanced shard-level monitoring when the additional visibility is required.

## Overlooking Cost Drivers

### The Anti-Pattern

Optimizing only shard count while ignoring the rest of the streaming architecture.

### Why It Fails

Kinesis costs can include more than stream capacity.

Depending on the operating mode and architecture, costs may include:

- Provisioned or on-demand stream capacity.
- Enhanced fan-out consumers.
- Extended data retention.
- Data retrieval.
- AWS Lambda processing.
- Kinesis Data Firehose delivery.
- CloudWatch metrics and logs.
- S3 storage and downstream analytics.

### Recommended Approach

Evaluate total pipeline cost.

| Cost driver | Optimization approach |
|---|---|
| Excessive provisioned capacity | Recalculate workload requirements |
| Enhanced fan-out | Use only when dedicated throughput is justified |
| Extended retention | Align with recovery requirements |
| Excessive logging | Use structured, sampled logging |
| Unnecessary downstream processing | Filter or aggregate where appropriate |
| Repeated retries | Fix root causes and use bounded retry policies |
| Inefficient consumers | Optimize batching and processing overhead |

Use AWS Cost Explorer and service-specific billing data to identify actual cost drivers.

## Weak Disaster Recovery Design

### The Anti-Pattern

Assuming that a retained Kinesis stream is sufficient for disaster recovery.

### Why It Fails

Retention is limited, and stream availability does not automatically provide cross-Region recovery.

A regional incident can affect producers, consumers, stream access, and downstream dependencies.

### Recommended Approach

Define recovery requirements explicitly:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Cross-Region data replication requirements.
- Producer failover behavior.
- Consumer recovery behavior.
- Checkpoint recovery.
- Replay and reconciliation procedures.

For longer-term recovery, archive records to S3 and maintain tested replay procedures.

Cross-Region replication must be designed explicitly, including duplicate handling and ordering implications.

## Common Anti-Patterns Reference

| Anti-pattern | Primary consequence | Recommended practice |
|---|---|---|
| Constant partition key | Hot shard | Distribute partition keys |
| Blind shard scaling | Unnecessary cost | Measure shard utilization |
| Treating Kinesis like SQS | Incorrect consumption assumptions | Design independent consumers |
| Shared consumer for unrelated workloads | Failure coupling | Separate consumer applications |
| No idempotency | Duplicate business effects | Use durable event deduplication |
| Checkpoint before durable processing | Data loss | Commit before checkpoint |
| Checkpointing every record | Excessive overhead | Use controlled checkpoint intervals |
| Unbounded concurrency | Downstream overload | Apply backpressure |
| Ignoring iterator age | Undetected consumer lag | Monitor processing progress |
| Assuming global ordering | Incorrect business sequencing | Use partition keys and explicit ordering |
| Blind `PutRecords` retries | Duplicate records | Retry failed entries only |
| No poison-record handling | Stalled processing | Quarantine failures durably |
| Treating retention as archival | Expired records | Archive to S3 |
| Logging full payloads | Security and cost exposure | Log structured metadata |
| Ignoring schema evolution | Consumer incompatibility | Version event contracts |
| No disaster recovery plan | Extended recovery or data loss | Define and test regional recovery |

## Production Review Checklist

### Partitioning and Capacity

- [ ] Partition keys provide adequate distribution.
- [ ] Hot-shard risks have been evaluated.
- [ ] Ordering requirements are documented.
- [ ] Capacity mode matches traffic characteristics.
- [ ] Shard scaling is based on measured utilization.
- [ ] Producer throttling is monitored.

### Consumer Reliability

- [ ] Consumers are independently deployed where required.
- [ ] Checkpointing occurs after durable processing.
- [ ] Processing is idempotent.
- [ ] Concurrency is bounded.
- [ ] Checkpoint progress respects processing order.
- [ ] Poison records are handled explicitly.
- [ ] Consumer lag is monitored.
- [ ] Retention supports expected recovery windows.

### Data and Event Contracts

- [ ] Events have stable application identifiers.
- [ ] Schemas are versioned.
- [ ] Compatibility rules are defined.
- [ ] Sensitive fields are protected.
- [ ] Event-time and ingestion-time semantics are clear.

### Operations and Security

- [ ] Producer and consumer failures are observable.
- [ ] CloudWatch alarms cover throttling and iterator age.
- [ ] IAM permissions follow least privilege.
- [ ] Encryption requirements are satisfied.
- [ ] Logging avoids unnecessary payload exposure.
- [ ] Costs are monitored across the complete pipeline.
- [ ] Disaster recovery and replay procedures are tested.

## Key Takeaways

- Partition-key design determines workload distribution and is critical for avoiding hot shards and preserving required ordering.
- Kinesis checkpointing does not guarantee exactly-once business processing; use durable idempotency and checkpoint only after successful processing.
- Consumer concurrency, batch size, and downstream capacity must be controlled together to prevent overload and out-of-order completion.
- Monitor consumer lag, throttling, processing failures, and business outcomes rather than relying only on stream-level ingestion metrics.
- Treat retention, poison-record handling, schema evolution, security, cost, and disaster recovery as explicit parts of the streaming architecture.