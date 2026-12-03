# 09- Common Interview Traps

## Overview

Amazon Kinesis Data Streams interview questions frequently test the difference between knowing service terminology and understanding distributed streaming behavior.

A candidate may know that Kinesis uses shards, partition keys, sequence numbers, and checkpoints but still make incorrect architectural assumptions about ordering, delivery guarantees, consumer scaling, and failure recovery.

The most common interview traps involve:

- Assuming Kinesis provides exactly-once business processing.
- Confusing shard ordering with global ordering.
- Treating sequence numbers as application event identifiers.
- Assuming more shards always solve throughput problems.
- Confusing independent consumers with competing consumers.
- Checkpointing before durable processing.
- Treating Kinesis as a message queue.
- Assuming consumer scaling is unlimited.
- Confusing Kinesis Data Streams with Firehose.
- Assuming stream retention provides permanent archival.

This document explains these traps, why incorrect answers occur, and how to approach them with production-level reasoning.

---

## Delivery Guarantees and Processing Semantics

## Trap: Kinesis Guarantees Exactly-Once Processing

**Incorrect answer:**

"Kinesis guarantees exactly-once message delivery, so consumers do not need duplicate handling."

**Correct understanding:**

Kinesis Data Streams does not automatically guarantee exactly-once business processing.

Consumers can process the same record more than once, particularly when business processing succeeds but checkpoint persistence fails.

Example:

1. Consumer reads a payment event.
2. Consumer successfully updates PostgreSQL.
3. Consumer crashes before checkpointing.
4. The record is processed again after recovery.

Without idempotency, the payment operation or database update may happen twice.

**Production approach:**

- Assign a stable application-generated event ID.
- Store processed event IDs durably.
- Perform idempotency checks and business updates in the same database transaction.
- Use provider-supported idempotency keys for external side effects.
- Checkpoint only after durable processing.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Interview response:**

"Kinesis provides durable stream records and supports replay within retention, but it does not make arbitrary consumer-side business operations exactly once. I design consumers to be idempotent and checkpoint only after durable processing."

---

## Trap: Successful PutRecord Means the Business Operation Completed

**Incorrect answer:**

"If `PutRecord` returns successfully, the event has been processed."

**Correct understanding:**

A successful `PutRecord` response means Kinesis accepted the record. It does not mean that any consumer has processed it.

The producer, stream, consumer, and downstream application are separate failure boundaries.

```mermaid
flowchart LR
    P[Producer] --> K[Kinesis]
    K --> C[Consumer]
    C --> DB[(Database)]
    DB --> B[Business Operation]
```

Each stage requires independent observability and recovery.

**Production approach:**

Track:

- Producer publication success.
- Stream ingestion.
- Consumer lag.
- Processing success and failure.
- Business operation completion.

**Interview response:**

"Publication success confirms stream ingestion, not downstream business completion. I monitor and trace the complete event-processing lifecycle."

---

## Trap: Retrying a Failed Publish Cannot Create Duplicates

**Incorrect answer:**

"If the producer times out, the record was not published. Retrying is always safe."

**Correct understanding:**

A timeout can occur after Kinesis accepts a record but before the producer receives the response.

The producer cannot always determine whether the operation succeeded.

Retrying an ambiguously completed request can publish a duplicate.

**Production approach:**

- Use stable application event IDs.
- Make consumers idempotent.
- Persist unpublished events using a transactional outbox.
- Track publication attempts and outcomes.
- Avoid assuming that a network timeout means the service rejected the request.

**Interview response:**

"Publish retries must account for ambiguous outcomes. I use stable event IDs and idempotent consumers rather than assuming that every retry creates exactly one stream record."

---

## Ordering and Partitioning Traps

## Trap: Kinesis Guarantees Global Ordering

**Incorrect answer:**

"All records published to a Kinesis stream are processed in the order they were sent."

**Correct understanding:**

Kinesis provides ordering within a shard, not global ordering across the entire stream.

Records are distributed using partition keys and shard hash-key ranges.

Different partition keys may be routed to different shards.

```mermaid
flowchart TD
    P[Producer]
    K[Kinesis Stream]

    P --> K
    K --> S1[Shard 1]
    K --> S2[Shard 2]
    K --> S3[Shard 3]

    S1 --> A[Consumer Processing]
    S2 --> B[Consumer Processing]
    S3 --> C[Consumer Processing]
```

There is no automatic ordering guarantee between records in different shards.

**Production approach:**

Select a partition key based on the ordering scope required by the business.

Examples:

| Requirement | Partition key |
|---|---|
| Per-order ordering | `order_id` |
| Per-account ordering | `account_id` |
| Per-customer ordering | `customer_id` |
| No entity-level ordering | High-cardinality distribution key |

Even within a shard, an application can break processing order by dispatching records to concurrent workers and allowing later records to complete first.

**Interview response:**

"Kinesis preserves ordering within a shard. I choose partition keys around the business ordering boundary and ensure consumer concurrency does not violate that ordering."

---

## Trap: The Same Partition Key Always Maps to the Same Physical Shard Forever

**Incorrect answer:**

"An account ID always belongs to the same shard, even after stream scaling."

**Correct understanding:**

Partition keys are hashed and mapped to shard hash-key ranges.

Shard splitting and merging can change the physical topology and mapping behavior.

Do not build application correctness around a permanent physical shard assignment.

**Production approach:**

- Use partition keys to express logical ordering requirements.
- Discover shards dynamically.
- Handle shard lifecycle changes.
- Use KCL or another supported consumer framework when shard coordination becomes complex.
- Avoid hardcoding shard IDs.

**Interview response:**

"Partition keys determine routing through hash-key ranges, but physical shard assignments can change as the stream topology changes. Applications should handle shard discovery and lifecycle dynamically."

---

## Trap: Adding More Shards Always Fixes Hot Shards

**Incorrect answer:**

"If a stream is throttled, increase the shard count and the problem disappears."

**Correct understanding:**

More shards increase aggregate stream capacity, but they do not automatically correct a badly distributed partition key.

Consider:

```python
partition_key = "transaction-events"
```

If every event uses this key, traffic is concentrated on one shard under a stable topology.

Adding shards does not solve the underlying key-distribution problem.

**Production approach:**

1. Inspect shard-level traffic.
2. Analyze partition-key cardinality and distribution.
3. Identify hot keys.
4. Select a better partition key.
5. Consider deterministic salting when ordering requirements permit.
6. Reassess stream capacity.

**Interview response:**

"I would investigate partition-key skew before increasing capacity. Scaling helps aggregate throughput, but a constant or highly skewed key can continue creating a hot shard."

---

## Trap: A High-Cardinality Partition Key Always Guarantees Balanced Traffic

**Incorrect answer:**

"Using a unique transaction ID guarantees perfectly balanced shard utilization."

**Correct understanding:**

High cardinality improves distribution potential, but traffic volume can still be uneven.

For example, a few large tenants may produce most of the events even when many tenant IDs exist.

A partition key must be evaluated using actual traffic distribution, not only the number of unique values.

**Production approach:**

- Measure per-key traffic.
- Identify high-volume tenants.
- Compare per-shard bytes and record counts.
- Preserve ordering only where required.
- Use salting carefully because it can distribute one entity across multiple shards.

**Interview response:**

"Cardinality is important, but distribution is the real concern. I evaluate the traffic frequency of partition keys and balance throughput against ordering requirements."

---

## Trap: Sequence Numbers Are Global Event IDs

**Incorrect answer:**

"I can use the Kinesis sequence number as a globally unique business event identifier."

**Correct understanding:**

Kinesis sequence numbers identify record positions within a shard.

They are not substitutes for application-generated event IDs.

A sequence number is meaningful in the context of its shard and stream.

**Production approach:**

Use separate identifiers for separate purposes.

| Identifier | Purpose |
|---|---|
| `event_id` | Business-level event identity |
| Partition key | Record routing |
| Shard ID | Shard identification |
| Sequence number | Record position within a shard |
| Checkpoint | Consumer processing progress |

**Interview response:**

"I use application-generated event IDs for business idempotency and Kinesis sequence numbers for stream-position tracking."

---

## Consumer Architecture Traps

## Trap: Multiple Kinesis Consumers Compete for Records Like SQS Workers

**Incorrect answer:**

"If three consumers read one Kinesis stream, each record goes to only one consumer."

**Correct understanding:**

Independent Kinesis consumer applications can each read the same stream records.

This differs from multiple workers sharing one SQS queue, where workers compete for messages.

**Production approach:**

Use separate consumer applications for independent workloads.

```mermaid
flowchart TD
    P[Producer]
    K[Kinesis Stream]

    P --> K

    K --> C1[Inventory Consumer]
    K --> C2[Analytics Consumer]
    K --> C3[Notification Consumer]
```

Each application maintains its own processing state.

**Interview response:**

"Kinesis supports independent consumers. Each consumer application can process the same records at its own pace, whereas SQS workers sharing a queue normally compete for messages."

---

## Trap: Adding Consumer Workers Always Increases Throughput

**Incorrect answer:**

"Doubling the number of workers doubles Kinesis consumer throughput."

**Correct understanding:**

Consumer scaling depends on:

- Number of shards.
- Read throughput.
- Shared throughput limits.
- Enhanced fan-out configuration.
- Consumer coordination.
- Application processing capacity.
- Downstream system capacity.

For standard shared-throughput consumers, read capacity is shared within each shard.

Enhanced fan-out provides dedicated read throughput for registered consumers.

Adding workers without addressing the actual bottleneck may increase coordination overhead or overload downstream dependencies.

**Production approach:**

- Measure records read per second.
- Inspect iterator age.
- Check read throttling.
- Profile application processing.
- Evaluate enhanced fan-out.
- Scale downstream capacity where necessary.

**Interview response:**

"Worker count alone does not determine throughput. I identify whether the bottleneck is shard read capacity, application processing, or a downstream dependency before scaling."

---

## Trap: Checkpointing After Receiving a Record Is Sufficient

**Incorrect answer:**

"Once a consumer receives a record, it should immediately checkpoint it."

**Correct understanding:**

A checkpoint represents durable processing progress.

If a consumer checkpoints before completing the business operation, a crash can cause the record to be skipped during recovery.

Correct sequence:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant K as Kinesis
    participant DB as Database
    participant CP as Checkpoint Store

    C->>K: Read record
    K-->>C: Return record
    C->>DB: Process business operation
    DB-->>C: Commit successful
    C->>CP: Persist checkpoint
    CP-->>C: Checkpoint successful
```

**Production approach:**

- Commit business changes first.
- Persist the checkpoint afterward.
- Use idempotency to handle duplicate processing.
- Track the highest contiguous completed sequence when processing records concurrently.

**Interview response:**

"I checkpoint only after durable business processing. If processing and checkpointing are separated by a crash, the record may be replayed, so idempotency is mandatory."

---

## Trap: Concurrent Processing Cannot Break Ordering

**Incorrect answer:**

"Kinesis returns records in order, so processing them in parallel always preserves ordering."

**Correct understanding:**

Records can be returned in shard order, but asynchronous application processing can complete them out of order.

Example:

- Record 1 starts processing.
- Record 2 starts processing.
- Record 2 completes first.
- Record 1 completes later.

If business operations require strict ordering, this can produce incorrect state.

**Production approach:**

- Process ordered records sequentially where required.
- Parallelize across independent shards or entities.
- Use business sequence numbers or optimistic concurrency where appropriate.
- Checkpoint only through contiguous completed records.

**Interview response:**

"Stream ordering does not automatically guarantee application completion ordering. I preserve sequential processing within the required ordering boundary."

---

## Trap: Kinesis Has a Native SQS-Style Dead-Letter Queue

**Incorrect answer:**

"If a record repeatedly fails, Kinesis automatically moves it to a DLQ."

**Correct understanding:**

Kinesis Data Streams does not provide a native SQS-style DLQ for arbitrary consumer processing failures.

The application must implement quarantine and recovery.

**Production approach:**

- Classify transient and permanent failures.
- Retry transient failures with bounded backoff.
- Store permanent failures in S3, SQS, or another durable quarantine destination.
- Preserve the original payload and diagnostic metadata.
- Alert on quarantine volume.
- Implement controlled replay.

**Interview response:**

"Kinesis does not automatically move poison records to an SQS-style DLQ. I implement application-managed quarantine and ensure the failed record is durably captured before advancing the checkpoint."

---

## Capacity and Performance Traps

## Trap: Traditional Shard Limits Are Unlimited or Universal

**Incorrect answer:**

"A Kinesis shard can always handle the same fixed throughput regardless of stream mode and service configuration."

**Correct understanding:**

Traditional provisioned shard capacity is commonly described as approximately:

- 1 MiB/sec or 1,000 records/sec for writes.
- 2 MiB/sec shared read throughput.

These are planning figures for traditional provisioned capacity, not universal guarantees for every operating mode or service quota.

On-demand capacity and account-level quotas must also be considered.

**Production approach:**

- Verify current service quotas.
- Identify the stream capacity mode.
- Calculate both bytes/sec and records/sec.
- Include traffic bursts.
- Monitor throttling.
- Validate actual workload performance.

**Interview response:**

"I use shard capacity figures as planning inputs, not universal guarantees. I calculate both record rate and byte throughput, then validate against the stream mode and current quotas."

---

## Trap: Only Records Per Second Matters for Capacity Planning

**Incorrect answer:**

"If the stream receives 500 records per second, capacity is sufficient."

**Correct understanding:**

Throughput depends on both record count and record size.

For example:

- 1,000 records/sec at 100 bytes each.
- 1,000 records/sec at 900 KiB each.

These workloads have very different bandwidth requirements.

**Production approach:**

Estimate:

\[
\text{Incoming Bytes/sec}
=
\text{Records/sec}
\times
\text{Average Record Size}
\]

Evaluate both the records-per-second and bytes-per-second constraints.

**Interview response:**

"I calculate both record rate and byte throughput. A workload can exceed bandwidth capacity even when its record rate is relatively low."

---

## Trap: Increasing Producer Concurrency Always Improves Ingestion

**Incorrect answer:**

"More producer threads always increase Kinesis write throughput."

**Correct understanding:**

Excessive producer concurrency can cause:

- Throttling.
- Retry amplification.
- Higher request overhead.
- Uneven partition-key traffic.
- Increased application resource consumption.

**Production approach:**

- Use batching where appropriate.
- Configure bounded concurrency.
- Retry only failed `PutRecords` entries.
- Apply exponential backoff with jitter.
- Monitor throttling and request latency.
- Preserve durable pending events.

**Interview response:**

"Producer concurrency must be tuned against stream capacity and partition distribution. Unbounded concurrency can amplify throttling instead of improving throughput."

---

## Trap: PutRecords Is an Atomic Batch Operation

**Incorrect answer:**

"If one record fails in `PutRecords`, the entire batch fails."

**Correct understanding:**

`PutRecords` can partially succeed.

Each record has an individual result, and failed records must be identified and handled separately.

**Production approach:**

- Inspect `FailedRecordCount`.
- Inspect every record result.
- Retry only failed records.
- Preserve event IDs.
- Persist records that remain unsuccessful after retry exhaustion.

**Interview response:**

"`PutRecords` is not atomic. I inspect individual results and retry only failed entries to avoid unnecessarily duplicating successful records."

---

## Retention and Replay Traps

## Trap: Kinesis Retains Events Forever

**Incorrect answer:**

"Once a record is published to Kinesis, it remains available permanently."

**Correct understanding:**

Kinesis retains records according to the configured stream retention period.

Records eventually expire.

The default retention period is 24 hours. Retention can be extended up to 365 days.

**Production approach:**

- Set retention based on recovery requirements.
- Archive important records to S3.
- Align archive retention with business and compliance requirements.
- Test replay procedures.
- Monitor consumer lag against the retention horizon.

**Interview response:**

"Kinesis retention is finite. For long-term archival and replay beyond stream retention, I use an independent durable archive such as S3."

---

## Trap: A Consumer Can Replay Any Historical Record at Any Time

**Incorrect answer:**

"A consumer can always restart from any sequence number, regardless of record age."

**Correct understanding:**

A consumer can replay only records that remain available in the stream.

Expired records cannot be recovered from Kinesis.

**Production approach:**

- Check the stream retention period.
- Validate the requested timestamp or sequence position.
- Maintain S3 archival where required.
- Design a separate historical replay pipeline.

**Interview response:**

"Replay is bounded by retention. If the required record has expired, recovery depends on an independent archive or another durable source."

---

## Trap: Changing the Iterator Type Always Resets an Existing Consumer

**Incorrect answer:**

"Changing `TRIM_HORIZON` to `LATEST` guarantees that an existing consumer starts from the latest record."

**Correct understanding:**

The effective starting position depends on the consumer implementation and checkpoint state.

Frameworks such as KCL normally resume using stored checkpoints. Initial iterator configuration is not necessarily reapplied on every restart.

**Production approach:**

- Understand checkpoint ownership.
- Review existing consumer state.
- Use a new consumer identity when independent replay is required.
- Avoid deleting checkpoint state without a recovery plan.

**Interview response:**

"Iterator configuration and checkpoint state are different concerns. I inspect the consumer's persisted progress before changing its starting position."

---

## AWS Service Comparison Traps

## Trap: Kinesis and SQS Are Equivalent Messaging Services

**Incorrect answer:**

"Both send messages to consumers, so they are interchangeable."

**Correct understanding:**

Their consumption models differ.

| Kinesis Data Streams | Amazon SQS |
|---|---|
| Retained event stream | Message queue |
| Independent consumer applications | Competing workers sharing a queue |
| Checkpoint-based progress | Visibility timeout and deletion |
| Replay within retention | No general-purpose stream replay |
| Shard-level ordering | FIFO ordering within message groups |

**Interview response:**

"I use SQS for asynchronous competing-consumer workloads and Kinesis for retained streams with independent consumers and replay requirements."

---

## Trap: SNS Provides the Same Replay Capabilities as Kinesis

**Incorrect answer:**

"SNS can replace Kinesis whenever multiple consumers need the same event."

**Correct understanding:**

SNS provides subscription-based fan-out. Kinesis provides retained stream records and independent consumer progress.

SNS with separate SQS queues is appropriate for reliable fan-out with independent buffering and retry behavior.

Kinesis is appropriate when consumers require stream replay and checkpoint-based processing.

**Interview response:**

"Both support multiple downstream consumers, but their delivery and recovery models differ. I choose based on whether the requirement is subscription fan-out or retained stream processing."

---

## Trap: Kinesis Data Firehose Is a General-Purpose Kinesis Consumer

**Incorrect answer:**

"Firehose provides the same consumer checkpoint and replay model as Data Streams."

**Correct understanding:**

Firehose is a managed delivery service that buffers and delivers streaming data to supported destinations.

Data Streams supports custom consumer applications and independent processing progress.

**Interview response:**

"I use Firehose for managed data delivery and Data Streams when applications require custom consumers, independent checkpoints, and stream processing."

---

## Trap: Kinesis Data Streams Is the Same as Amazon MSK

**Incorrect answer:**

"Kinesis and MSK both provide streaming, so Kafka clients can directly consume Kinesis records."

**Correct understanding:**

Amazon MSK provides managed Apache Kafka infrastructure.

Kinesis Data Streams uses Kinesis APIs and its own consumer model.

Their APIs, partition management, and consumer coordination are different.

**Interview response:**

"I choose MSK when Kafka compatibility and ecosystem integration are important. I choose Kinesis for AWS-native streaming workloads that fit its APIs and operational model."

---

## Trap: Kinesis Performs Stateful Stream Analytics by Itself

**Incorrect answer:**

"Kinesis automatically calculates event-time windows and complex aggregations."

**Correct understanding:**

Kinesis Data Streams ingests and retains records.

Stateful processing and windowed analytics require consumers or a stream-processing engine such as Managed Service for Apache Flink.

**Interview response:**

"Kinesis provides the streaming data layer. I use Flink or custom consumers for stateful computation, aggregations, and event-time processing."

---

## Security and Operations Traps

## Trap: IAM Permissions for Kinesis Automatically Grant KMS Access

**Incorrect answer:**

"If a consumer can read the stream, it can automatically decrypt encrypted records."

**Correct understanding:**

When customer-managed KMS keys are used, the consumer may also require appropriate KMS permissions and key-policy authorization.

Kinesis access and KMS key access are separate authorization concerns.

**Production approach:**

- Verify the runtime IAM role.
- Inspect the KMS key policy.
- Grant only required permissions.
- Check CloudTrail for denied operations.
- Ensure key lifecycle policies do not make retained data inaccessible.

**Interview response:**

"Stream permissions and customer-managed KMS permissions must both be configured correctly. I validate the effective identity and key policy independently."

---

## Trap: Healthy Kinesis Metrics Mean the Entire Pipeline Is Healthy

**Incorrect answer:**

"If `IncomingRecords` and `IncomingBytes` look normal, the application is healthy."

**Correct understanding:**

Successful ingestion does not guarantee successful processing.

A consumer may be delayed, a database may be unavailable, or an external API may be failing.

**Production approach:**

Monitor the complete pipeline:

| Layer | Metrics |
|---|---|
| Producer | Publish failures, retries, latency |
| Stream | Incoming bytes, incoming records, throttling |
| Consumer | Iterator age, read throttling, checkpoint progress |
| Application | Processing failures, duplicates, duration |
| Database | Query latency, connections, lock waits |
| External services | Timeouts, HTTP 429, HTTP 5xx |
| Business | Pending transactions, incomplete orders |

**Interview response:**

"I monitor ingestion and business processing separately. Stream-level health is not sufficient to establish end-to-end application health."

---

## Trap: Kinesis Automatically Provides Cross-Region Disaster Recovery

**Incorrect answer:**

"Kinesis streams are automatically replicated across all AWS Regions."

**Correct understanding:**

Kinesis Data Streams is regional. Multi-Region recovery requires an explicit replication and failover architecture.

**Production approach:**

- Define RTO and RPO.
- Implement replication or archival.
- Monitor replication lag.
- Maintain compatible consumer deployments.
- Use stable event IDs.
- Test failover and failback.
- Define conflict resolution if both Regions accept writes.

**Interview response:**

"Kinesis does not automatically provide complete cross-Region disaster recovery. I design replication, recovery, and reconciliation explicitly."

---

## Rapid-Fire Interview Trap Reference

| Interview statement | Correct response |
|---|---|
| Kinesis guarantees exactly-once business processing | False |
| Kinesis provides global ordering | False |
| Sequence numbers are global event IDs | False |
| More shards always fix hot keys | False |
| High cardinality guarantees balanced traffic | False |
| Every consumer application can read the same records | True |
| Workers within one application can always scale independently without coordination | False |
| Checkpointing should happen before business processing | False |
| Kinesis has a native SQS-style consumer DLQ | False |
| `PutRecords` is atomic | False |
| Successful publication means consumer processing succeeded | False |
| Kinesis retention is permanent | False |
| Replay is possible after records expire | False |
| Firehose and Data Streams have identical consumer models | False |
| Kinesis and MSK use identical APIs | False |
| Kinesis can be used with Flink for stateful processing | True |
| Consumer lag can increase even when ingestion is healthy | True |
| SQS workers sharing one queue compete for messages | True |
| SNS supports subscription-based fan-out | True |

## How to Answer Kinesis Interview Traps

When an interviewer presents a statement about Kinesis, avoid answering only with "yes" or "no."

Use this structure:

1. **State the actual guarantee:** Explain what the service provides.
2. **Identify the boundary:** Clarify whether the behavior belongs to Kinesis, the consumer framework, or application code.
3. **Explain the failure case:** Describe what happens during retries, crashes, scaling, or replay.
4. **Give the production solution:** Identify the design pattern that addresses the limitation.

For example:

**Question:** Does Kinesis guarantee exactly-once processing?

**Strong answer:**

"No. Kinesis provides retained records and supports independent consumer progress, but a consumer can process a record more than once if business processing succeeds and checkpoint persistence fails. I use a stable application event ID, a durable idempotency record, and atomic database transactions. For external side effects, I use provider-supported idempotency keys and reconciliation."

This demonstrates an understanding of service guarantees, distributed failure boundaries, and production implementation.

## Key Takeaways

- Kinesis provides shard-level ordering and retained stream records, not global ordering or exactly-once business processing.
- Partition-key distribution, consumer coordination, and checkpoint correctness determine whether a streaming architecture scales and recovers safely.
- Producer retries, consumer crashes, and replay can create duplicates; durable idempotency is essential.
- Kinesis Data Streams, SQS, SNS, Firehose, MSK, and Flink solve different architectural problems and should not be treated as interchangeable.
- Strong interview answers distinguish AWS service guarantees from application-level responsibilities and explain the operational trade-offs.