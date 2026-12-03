# 06- Architecture Scenario Questions

## Overview

Amazon Kinesis Data Streams is commonly used in distributed backend architectures that require continuous event ingestion, independent consumers, near-real-time processing, and replayable event data.

Architecture interviews often focus less on individual API operations and more on how Kinesis fits into an end-to-end system. Candidates are expected to evaluate partitioning, throughput, ordering, consumer coordination, failure recovery, data retention, downstream dependencies, and operational complexity.

A strong design should explain:

- Why Kinesis is appropriate for the workload.
- How producers publish events reliably.
- How partition keys distribute traffic.
- How consumers scale independently.
- How processing failures and duplicate records are handled.
- How the system recovers from outages and reprocesses historical events.
- How monitoring, security, and cost are managed.

This document covers common architecture scenarios, design trade-offs, and interview reasoning for production-oriented Kinesis implementations.

---

## Real-Time Order Event Processing

### Scenario

An e-commerce platform processes thousands of orders per second. Multiple backend services need to consume order events independently:

- Inventory service updates stock.
- Payment service processes payment-related events.
- Notification service sends customer notifications.
- Analytics service aggregates order activity.

The system must support independent consumer scaling and avoid tightly coupling the order API to downstream services.

### Recommended Architecture

Use Kinesis Data Streams as the central event stream.

```mermaid
flowchart TD
    API[Order API - FastAPI/Django]
    DB[(PostgreSQL)]
    OUTBOX[Transactional Outbox]
    PRODUCER[Event Publisher]
    STREAM[Kinesis Data Stream]

    API --> DB
    DB --> OUTBOX
    OUTBOX --> PRODUCER
    PRODUCER --> STREAM

    STREAM --> INVENTORY[Inventory Consumer]
    STREAM --> PAYMENT[Payment Consumer]
    STREAM --> NOTIFY[Notification Consumer]
    STREAM --> ANALYTICS[Analytics Consumer]

    INVENTORY --> INVDB[(Inventory Database)]
    PAYMENT --> PAYDB[(Payment Database)]
    NOTIFY --> PROVIDER[Notification Provider]
    ANALYTICS --> S3[(Amazon S3)]
```

### Design Decisions

**Why Kinesis?**

Kinesis provides a durable, partitioned event stream that supports multiple independent consumers. Each consumer maintains its own processing progress and can replay retained records.

This is useful when several services need the same event without competing for ownership of individual messages.

**Why use a transactional outbox?**

A common failure occurs when an API commits an order to PostgreSQL but fails before publishing the corresponding event.

Without an outbox, the database and stream can become inconsistent.

The transactional outbox records the order and its event in the same database transaction. A separate publisher reads pending outbox records and publishes them to Kinesis.

The publisher marks an event as published only after successful publication. Ambiguous publishing outcomes can still produce duplicates, so consumers must be idempotent.

**How should partition keys be selected?**

For order events, `order_id` is a reasonable partition key when ordering within an order matters.

```python
import json
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")

def publish_order_event(event: dict) -> dict:
    response = kinesis.put_record(
        StreamName="order-events",
        PartitionKey=str(event["order_id"]),
        Data=json.dumps(event).encode("utf-8"),
    )
    return response
```

This keeps records with the same partition key together under a stable shard topology.

However, a highly uneven order distribution can create hot shards. Partition-key cardinality and traffic distribution must be evaluated using actual workload characteristics.

### Consumer Design

Each consumer should have independent processing logic and checkpoint state.

| Consumer | Responsibility | Idempotency strategy |
|---|---|---|
| Inventory | Reserve stock | Unique event ID and database transaction |
| Payment | Initiate payment | Payment-provider idempotency key |
| Notification | Send notifications | Notification delivery record |
| Analytics | Aggregate metrics | Deduplicated event ingestion |

### Production Considerations

- Use a stable application-generated `event_id`.
- Persist consumer progress only after durable business processing.
- Expect duplicate delivery after consumer crashes or checkpoint failures.
- Use separate consumer applications and checkpoints for independent workloads.
- Monitor per-consumer lag rather than relying only on stream-level metrics.
- Store long-term historical events in S3 if replay requirements exceed stream retention.
- Avoid making the order API synchronously wait for every downstream consumer.

### Interview Follow-up

**Question: Why not use SQS instead?**

SQS is primarily a message queue with competing-consumer semantics. Multiple consumers sharing a queue compete for messages.

Kinesis is a stream. Independent consumers can read the same records using separate consumer applications and checkpoints.

If the requirement is independent broadcast-style consumption, Kinesis or SNS fan-out with separate SQS queues may be appropriate. The decision depends on replay, ordering, throughput, and operational requirements.

---

## Designing a High-Throughput Clickstream Pipeline

### Scenario

A web platform generates millions of user activity events daily.

Events include:

- Page views.
- Button clicks.
- Search requests.
- Product impressions.
- Checkout activity.

The system must ingest events continuously, support multiple analytics consumers, and archive raw events for historical analysis.

### Recommended Architecture

```mermaid
flowchart TD
    WEB[Web and Mobile Clients]
    API[Event Collection API]
    STREAM[Kinesis Data Streams]

    WEB --> API
    API --> STREAM

    STREAM --> REALTIME[Real-Time Analytics Consumer]
    STREAM --> FIREHOSE[Kinesis Data Firehose]

    REALTIME --> REDIS[(Redis)]
    REALTIME --> DASHBOARD[Analytics Dashboard]

    FIREHOSE --> S3[(Amazon S3)]
    S3 --> GLUE[AWS Glue Data Catalog]
    GLUE --> ATHENA[Amazon Athena]
```

### Design Decisions

**Event ingestion**

Clients should generally send events through a controlled ingestion API rather than receiving unrestricted access to the stream.

The API can:

- Authenticate clients.
- Validate event schemas.
- Enforce payload limits.
- Attach server-generated timestamps and identifiers.
- Apply rate limits.
- Publish records to Kinesis.

For very high-volume ingestion, evaluate direct ingestion using appropriate AWS-supported mechanisms and security controls.

**Partition key selection**

A partition key such as `user_id` can preserve ordering for events belonging to the same user.

However, a small number of highly active users may create uneven traffic distribution.

A partition key should balance two requirements:

1. Preserve the ordering scope required by the application.
2. Distribute traffic sufficiently across available shards.

If global ordering is not required, avoid using a constant partition key.

**Raw event archival**

Kinesis Data Firehose can deliver stream records to S3 for durable archival and analytical processing.

This separates real-time processing from historical data analysis.

The S3 layout should support efficient querying:

```text
s3://company-analytics/
    clickstream/
        year=2026/
            month=11/
                day=27/
                    hour=14/
                        data-0001.parquet
```

Partitioning should reflect query patterns. Excessively granular partitions can create many small files and increase query overhead.

### Event Schema

A practical event envelope:

```json
{
  "event_id": "evt-8f3a21",
  "event_type": "product_viewed",
  "schema_version": 1,
  "user_id": "user-1024",
  "occurred_at": "2026-11-27T14:30:00Z",
  "received_at": "2026-11-27T14:30:02Z",
  "source": "web",
  "data": {
    "product_id": "product-501",
    "page": "/products/501"
  }
}
```

Use `occurred_at` for event-time analysis and `received_at` for ingestion diagnostics.

Do not assume records arrive in event-time order. Network delays, retries, and distributed producers can cause late or out-of-order events.

### Scaling Considerations

| Component | Scaling strategy |
|---|---|
| Event collection API | Horizontal scaling behind a load balancer |
| Kinesis Data Streams | On-demand capacity or provisioned shard management |
| Real-time consumers | Scale processing capacity with shard count and workload |
| Firehose | Managed delivery scaling |
| S3 | Managed object storage scaling |
| Analytics | Query and compute scaling based on workload |

### Production Considerations

- Validate schemas before publishing.
- Use high-cardinality partition keys where ordering requirements permit.
- Monitor hot shards and write throttling.
- Use compression and suitable serialization formats for downstream storage.
- Avoid storing sensitive personal information unless required and appropriately protected.
- Apply retention and lifecycle policies to S3 archives.
- Monitor ingestion latency, consumer lag, and delivery failures separately.

### Interview Follow-up

**Question: What happens if the analytics consumer is unavailable for several hours?**

Kinesis retains records according to the configured stream retention period. When the consumer recovers, it can resume from its checkpoint or replay from an earlier position.

Recovery is possible only while the required records remain available. If the outage exceeds stream retention, an S3 archive or another durable source may be needed for recovery.

---

## Handling Hot Shards in a High-Volume System

### Scenario

A payment platform publishes transaction events to Kinesis.

Initially, the stream performs well. After a new feature launches, traffic becomes concentrated around a small number of partition keys.

Some shards experience throttling while others remain underutilized.

### Root Cause

Kinesis hashes partition keys to assign records to shard hash-key ranges.

A partition key with highly uneven traffic can overload a shard even when aggregate stream capacity appears sufficient.

Example of a problematic design:

```python
partition_key = "payment-events"
```

Every event uses the same partition key, concentrating traffic on one shard.

### Recommended Solution

Use a key that distributes traffic while preserving the required ordering scope.

```python
partition_key = str(transaction["account_id"])
```

This may distribute traffic more evenly when account activity is reasonably distributed.

However, a few high-volume accounts can still create hot shards.

### Advanced Option: Deterministic Key Salting

If strict per-entity ordering is not required, traffic can be distributed across multiple derived keys.

```python
import hashlib

def get_partition_key(account_id: str, transaction_id: str) -> str:
    digest = hashlib.sha256(transaction_id.encode()).hexdigest()
    bucket = int(digest[:8], 16) % 8
    return f"{account_id}#{bucket}"
```

This distributes one account's transactions across multiple partition-key values.

The trade-off is that records for the same account may now be processed by different shards. The application must handle ordering and aggregation accordingly.

### Architecture Trade-offs

| Strategy | Advantage | Limitation |
|---|---|---|
| Account ID | Preserves account-level ordering under stable topology | Hot accounts can overload a shard |
| Transaction ID | High distribution potential | No account-level ordering |
| Account ID with salt | Distributes high-volume account traffic | Breaks single-shard account ordering |
| Constant key | Simple implementation | Severe hot-shard risk |

### Production Investigation

Investigate:

- Write throttling metrics.
- Incoming bytes and records per shard.
- Partition-key distribution.
- Producer retry rates.
- Per-shard traffic imbalance.
- Whether the workload requires entity-level ordering.

Adding shards can increase aggregate capacity, but it does not solve a poorly distributed partition key by itself.

### Interview Follow-up

**Question: Does increasing the shard count always fix hot shards?**

No. Increasing shard count increases aggregate capacity and can improve distribution for suitable partition keys. However, a constant or highly skewed partition key can continue concentrating traffic.

The partition-key strategy must be corrected alongside capacity planning.

---

## Building an Order-Independent Consumer Architecture

### Scenario

A financial platform has three independent processing systems:

- Fraud detection.
- Transaction reporting.
- Customer notifications.

All three consume transaction events, but each has different processing latency, availability, and scaling requirements.

The reporting service may need to replay historical events without affecting fraud detection.

### Recommended Architecture

Use separate logical consumer applications with independent checkpoints.

```mermaid
flowchart TD
    PRODUCER[Transaction Service]
    STREAM[Kinesis Data Stream]

    PRODUCER --> STREAM

    STREAM --> FRAUD[Fraud Consumer]
    STREAM --> REPORT[Reporting Consumer]
    STREAM --> NOTIFY[Notification Consumer]

    FRAUD --> FRAUDDB[(Fraud Database)]
    REPORT --> REPORTDB[(Reporting Database)]
    NOTIFY --> PROVIDER[Notification Provider]

    FRAUD --> FRAUDCP[(Fraud Checkpoint)]
    REPORT --> REPORTCP[(Reporting Checkpoint)]
    NOTIFY --> NOTIFYCP[(Notification Checkpoint)]
```

### Design Decisions

Each consumer application owns its processing state.

| Consumer | Processing characteristics | Recovery strategy |
|---|---|---|
| Fraud | Low-latency, latency-sensitive | Fast restart and checkpoint recovery |
| Reporting | Batch-oriented, replay-friendly | Replay from an earlier checkpoint |
| Notification | External API dependencies | Idempotent delivery and controlled retries |

**Why independent checkpoints?**

A consumer checkpoint represents its own progress through the stream.

If reporting falls behind, fraud detection should continue processing independently.

A shared checkpoint across unrelated applications would couple their progress and make recovery difficult.

### Enhanced Fan-Out

Kinesis enhanced fan-out provides dedicated read throughput for registered consumers.

It is useful when:

- Multiple consumers read the same stream.
- Shared read throughput becomes a bottleneck.
- Consumers require lower-latency delivery.
- Independent read capacity is important.

Enhanced fan-out has additional cost and should be justified by measured throughput and latency requirements.

### Production Considerations

- Keep consumer application identities separate.
- Use independent checkpoint storage.
- Monitor iterator age for each consumer.
- Apply bounded processing concurrency.
- Make replay operations independent of normal production processing.
- Avoid using a shared database table for unrelated consumer checkpoints unless ownership and isolation are explicit.

### Interview Follow-up

**Question: Can multiple Kinesis consumers read the same records simultaneously?**

Yes. Independent consumers can read the same stream records using separate consumer applications and processing state.

They do not compete for ownership of records in the same way that workers sharing one SQS queue do.

---

## Designing a Reliable Payment Event Processing System

### Scenario

A payment service publishes transaction events to Kinesis.

Consumers update internal payment records and call an external payment gateway.

The system must avoid duplicate charges, tolerate consumer crashes, and recover from gateway timeouts.

### Recommended Architecture

```mermaid
sequenceDiagram
    participant API as Payment API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant K as Kinesis
    participant C as Payment Consumer
    participant G as Payment Gateway

    API->>DB: Begin transaction
    API->>DB: Insert payment and outbox event
    API->>DB: Commit transaction

    O->>DB: Read unpublished event
    O->>K: PutRecord
    K-->>O: Publish response

    C->>K: Read record
    C->>DB: Check idempotency record
    C->>G: Charge with idempotency key
    G-->>C: Payment result
    C->>DB: Persist result and processing state
    C->>K: Checkpoint after durable processing
```

### Failure Scenarios

| Failure | Risk | Mitigation |
|---|---|---|
| API commits but publisher fails | Event not published | Transactional outbox and retry |
| Publisher times out after publishing | Duplicate event | Stable event ID and idempotent consumer |
| Consumer crashes before gateway call | Event processed again | Durable idempotency |
| Gateway succeeds but response times out | Charge outcome is ambiguous | Gateway idempotency key and reconciliation |
| Consumer crashes after DB commit but before checkpoint | Duplicate processing | Atomic idempotency record and business update |
| Checkpoint occurs before business commit | Event may be skipped after recovery | Checkpoint only after durable processing |

### Idempotency Design

Use a stable application event ID:

```json
{
  "event_id": "payment-evt-12345",
  "event_type": "payment_requested",
  "payment_id": "payment-987",
  "amount": 1500,
  "currency": "INR"
}
```

Persist processing state using a unique constraint:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should perform its local database update and idempotency-record insertion in the same transaction.

For external payment operations, use a provider-supported idempotency key derived from a stable business identifier, such as `payment_id`.

A database transaction cannot atomically include an external gateway request. The application must handle ambiguous outcomes through idempotency and reconciliation.

### Production Considerations

- Never assume Kinesis provides exactly-once business processing.
- Keep payment operations idempotent across retries and replay.
- Do not checkpoint before durable business processing.
- Use an outbox to avoid database-to-stream dual-write inconsistencies.
- Maintain a reconciliation process for uncertain gateway outcomes.
- Alert on payments stuck in intermediate states.
- Protect payment payloads and credentials.
- Maintain an audit trail for retries and manual recovery.

### Interview Follow-up

**Question: What if the payment gateway processes the charge but the consumer crashes before saving the response?**

The consumer may retry the same event. If the gateway supports idempotency keys, the repeated request should resolve to the original operation rather than create another charge.

If the gateway does not provide this capability, the system needs a reconciliation strategy based on provider transaction references and payment status queries.

---

## Processing Large Events Without Exceeding Record Limits

### Scenario

A document-processing platform publishes metadata and document content through Kinesis.

Some documents are several megabytes in size.

Publishing the complete document as a Kinesis record exceeds the maximum record size.

### Recommended Architecture

Store large payloads in S3 and publish a reference through Kinesis.

```mermaid
flowchart TD
    API[Document API]
    S3[(Amazon S3)]
    STREAM[Kinesis Data Stream]
    CONSUMER[Document Consumer]
    PROCESSOR[Processing Service]
    DB[(PostgreSQL)]

    API --> S3
    API --> STREAM
    STREAM --> CONSUMER
    CONSUMER --> S3
    CONSUMER --> PROCESSOR
    PROCESSOR --> DB
```

### Event Design

Publish metadata and an object reference:

```json
{
  "event_id": "document-evt-1001",
  "event_type": "document_uploaded",
  "schema_version": 1,
  "document_id": "doc-501",
  "object": {
    "bucket": "company-documents",
    "key": "documents/2026/11/doc-501.pdf",
    "version_id": "3Lg...",
    "checksum_sha256": "abc123..."
  }
}
```

The consumer retrieves the object using its IAM role.

### Why This Design?

- Kinesis records remain compact.
- S3 handles large object storage efficiently.
- Consumers can retrieve the same object independently.
- Object versioning can support reproducible processing.
- Stream retention and object retention can be managed separately.

### Failure Handling

| Failure | Handling |
|---|---|
| S3 upload fails | Do not publish the event |
| S3 succeeds but event publishing fails | Retry publication using the outbox or durable upload workflow |
| Event arrives before object is available | Retry retrieval with bounded backoff |
| Object is deleted before replay | Retention policy or archival strategy |
| Object content changes | Reference a specific object version |
| Consumer lacks S3 permission | Correct IAM policy and alert |

The upload and stream publication are not one atomic transaction. The producer must handle partial completion and retries.

### Production Considerations

- Validate the object checksum.
- Use object version IDs where reproducibility matters.
- Restrict bucket access using least-privilege IAM policies.
- Encrypt objects using appropriate S3 encryption settings.
- Avoid long-lived public or presigned URLs.
- Align S3 retention with the stream replay and recovery horizon.
- Monitor missing-object and retrieval failures.

### Interview Follow-up

**Question: Why not increase the Kinesis record size limit?**

Kinesis has a service-defined maximum record size. Large payloads also increase ingestion bandwidth, storage consumption, and consumer processing overhead.

An S3 pointer pattern separates event transport from large object storage.

---

## Recovering from Consumer Outages and Processing Backlogs

### Scenario

A Kinesis consumer processes customer activity events.

A deployment introduces a bug, causing the consumer to stop processing for two hours.

Producers continue publishing events.

After the bug is fixed, the consumer must catch up without overwhelming downstream databases.

### Recommended Recovery Strategy

1. Identify the affected consumer and its last durable checkpoint.
2. Confirm that the required records remain within stream retention.
3. Deploy the corrected consumer.
4. Resume from the last safe checkpoint.
5. Monitor iterator age and processing throughput.
6. Scale processing capacity within shard and downstream limits.
7. Verify that duplicate processing does not create duplicate business effects.

### Backlog Recovery Model

Let:

- \(\lambda\) = incoming event rate per second.
- \(\mu\) = consumer processing capacity per second.
- \(B\) = accumulated backlog.

The backlog changes approximately as:

\[
\frac{dB}{dt} = \lambda - \mu
\]

When consumer capacity exceeds incoming traffic:

\[
\mu > \lambda
\]

the backlog can decrease.

Approximate recovery time under constant rates is:

\[
T = \frac{B}{\mu - \lambda}
\]

For example:

- Incoming rate: 500 records/sec.
- Consumer capacity: 800 records/sec.
- Backlog: 360,000 records.

\[
T = \frac{360000}{800 - 500}
= 1200 \text{ seconds}
\]

The estimated recovery time is 20 minutes.

This is a simplified capacity estimate. Actual recovery depends on record sizes, processing variability, shard distribution, retries, downstream latency, and scaling constraints.

### Important Operational Constraints

Increasing consumer concurrency does not automatically increase stream read capacity.

For standard shared-throughput consumers, read throughput is shared within each shard. Enhanced fan-out provides dedicated read throughput for registered consumers.

Downstream databases and APIs can become bottlenecks even when Kinesis can deliver records faster.

Use bounded concurrency and backpressure rather than scaling workers without limits.

### Monitoring

| Signal | What it indicates |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag |
| Read throughput | Consumer consumption rate |
| Read throttling | Shared read capacity pressure |
| Processing duration | Application processing performance |
| Database connection saturation | Downstream bottleneck |
| Failed record count | Processing failures |
| Checkpoint progress | Durable consumer advancement |

### Interview Follow-up

**Question: What if the outage lasts longer than stream retention?**

The missing records may no longer be available in Kinesis.

A durable archive such as S3 can provide a recovery source if records were continuously archived before the outage. The recovery design must define how archived data is replayed and deduplicated.

---

## Handling Poison Records Without Blocking a Shard

### Scenario

A consumer processes records from a stream.

One malformed record causes repeated processing failures. Because records are processed sequentially within a shard, the failed record prevents progress for subsequent records.

### Recommended Architecture

Use application-managed quarantine storage.

```mermaid
flowchart TD
    STREAM[Kinesis Data Stream]
    CONSUMER[Consumer]
    VALIDATE[Validate and Process]
    QUARANTINE[Quarantine Handler]
    S3[(S3 Quarantine Bucket)]
    ALERT[CloudWatch Alarm / Alert]

    STREAM --> CONSUMER
    CONSUMER --> VALIDATE

    VALIDATE -->|Success| CHECKPOINT[Advance Checkpoint]
    VALIDATE -->|Permanent Failure| QUARANTINE

    QUARANTINE --> S3
    QUARANTINE --> ALERT
    QUARANTINE --> CHECKPOINT
```

### Failure Classification

| Failure | Handling |
|---|---|
| Invalid JSON | Quarantine |
| Unsupported schema version | Quarantine or compatibility handler |
| Temporary database outage | Retry with bounded backoff |
| External API timeout | Retry with idempotency |
| Invalid business state | Quarantine or business rejection workflow |
| Missing required reference | Retry if transient; otherwise quarantine |

### Checkpoint Safety

A poison record should not be silently skipped.

Before advancing the checkpoint, the application must durably preserve the failed record and its failure context.

A quarantine record should contain:

- Original stream name.
- Shard ID.
- Sequence number.
- Original payload or secure reference.
- Event ID.
- Error category.
- Error details.
- Failure timestamp.
- Consumer application version.

### Production Considerations

- Encrypt quarantine storage.
- Restrict access to potentially sensitive payloads.
- Alert on quarantine volume and repeated failure categories.
- Build a controlled replay process.
- Validate records again before replay.
- Ensure replayed records remain idempotent.
- Avoid unlimited retries that block shard progress indefinitely.

Kinesis Data Streams does not provide a native SQS-style dead-letter queue for arbitrary consumer processing failures. Quarantine and replay are application-level responsibilities.

### Interview Follow-up

**Question: Should a consumer always skip a failed record to continue processing?**

No. Skipping is safe only after the record has been durably handled according to an explicit failure policy.

For financial, inventory, or compliance events, silently skipping a record can cause data inconsistency.

---

## Designing Ordered Event Processing Across Multiple Entities

### Scenario

A banking system processes account events:

- Account created.
- Money deposited.
- Money withdrawn.
- Account suspended.

Events for the same account must be processed in order, but different accounts should be processed concurrently.

### Recommended Architecture

Use the account ID as the partition key.

```mermaid
flowchart TD
    PRODUCER[Account Event Producer]
    STREAM[Kinesis Data Stream]

    PRODUCER --> STREAM

    STREAM --> SHARD1[Shard 1]
    STREAM --> SHARD2[Shard 2]
    STREAM --> SHARD3[Shard 3]

    SHARD1 --> WORKER1[Worker 1]
    SHARD2 --> WORKER2[Worker 2]
    SHARD3 --> WORKER3[Worker 3]

    WORKER1 --> DB[(Account Database)]
    WORKER2 --> DB
    WORKER3 --> DB
```

### Design Decisions

The partition key determines which shard receives a record.

Records with the same partition key are routed to the same shard under a stable shard topology, preserving their shard-level order.

Different partition keys may be routed to different shards and processed independently.

However, shard-level ordering does not automatically guarantee correct application processing.

If a consumer dispatches records from one shard to multiple asynchronous workers, later records may finish before earlier records.

### Recommended Processing Model

- Preserve sequential processing for records requiring strict order.
- Parallelize processing across independent shards.
- Use bounded concurrency for independent work.
- Persist sequence or business version information where required.
- Make state transitions conditional and idempotent.

Example of optimistic state validation:

```sql
UPDATE accounts
SET balance = :new_balance,
    version = version + 1
WHERE account_id = :account_id
  AND version = :expected_version;
```

If the update affects zero rows, the event may be stale, duplicated, or out of sequence and should be handled according to the business consistency policy.

### Important Limitation

Shard-level ordering is not global ordering.

If an account's events are deliberately distributed across multiple partition keys to avoid hot shards, the application must implement ordering or reconciliation using business sequence numbers.

Shard splits and merges also change the physical topology. Applications should rely on Kinesis consumer mechanisms and shard lifecycle handling rather than assuming a permanent mapping between an entity and a particular physical shard.

### Interview Follow-up

**Question: How would you increase throughput without breaking account-level ordering?**

First, distribute different accounts across shards using `account_id`.

Then scale processing across shards while preserving sequential processing for each account's records.

If one account becomes a hot key, splitting its events across partition keys may improve throughput but requires an application-level ordering strategy.

---

## Choosing Between Kinesis Data Streams, SQS, and Kafka

### Scenario

A company is designing an event-driven backend platform.

The architecture team is considering:

- Amazon Kinesis Data Streams.
- Amazon SQS.
- Apache Kafka.

The platform must support asynchronous processing, multiple consumers, event replay, and horizontal scaling.

### Comparison

| Requirement | Kinesis Data Streams | Amazon SQS | Apache Kafka |
|---|---|---|---|
| Primary model | Partitioned event stream | Message queue | Distributed event log |
| Multiple independent consumers | Yes | Usually separate queues for broadcast | Yes, through consumer groups |
| Consumer progress | Checkpoints or sequence positions | Messages deleted after processing | Consumer offsets |
| Replay | Within retention | Not a general stream replay model | Within configured retention |
| Ordering | Within shard | FIFO queue/group semantics | Within partition |
| Competing consumers | Application-dependent consumer coordination | Native queue pattern | Consumer groups |
| Managed AWS option | Yes | Yes | Amazon MSK is managed Kafka |
| Long-term archival | Typically S3 integration | Separate archival design | Separate archival or retention design |

### When to Choose Kinesis

Choose Kinesis when:

- The workload is continuous event ingestion.
- Multiple independent consumers need the same events.
- Replay within configured retention is important.
- AWS-managed streaming infrastructure is preferred.
- Shard-based partitioning and scaling fit the workload.

### When to Choose SQS

Choose SQS when:

- Workers should compete for individual messages.
- Message-level visibility timeout and redrive are important.
- Independent stream replay is unnecessary.
- The workload is naturally modeled as asynchronous tasks.

For broadcast processing, SNS fan-out with separate SQS queues is often a better fit than sharing one SQS queue among unrelated consumers.

### When to Choose Kafka

Choose Kafka when:

- Kafka ecosystem compatibility is important.
- Existing applications depend on Kafka APIs and tooling.
- The platform needs Kafka-specific integrations or operational capabilities.
- The organization has the expertise to operate or manage Kafka infrastructure.

### Interview Trap

Do not select a technology solely because it supports high throughput.

Evaluate:

- Ordering requirements.
- Consumer isolation.
- Replay requirements.
- Retention.
- Operational ownership.
- Integration requirements.
- Cost.
- Recovery objectives.

The correct answer is determined by workload behavior and system requirements.

---

## Designing a Multi-Region Kinesis Architecture

### Scenario

A financial application operates in multiple AWS Regions.

The business requires regional fault isolation and the ability to recover from a regional outage.

Events must be available for recovery, but the system must avoid duplicate financial operations.

### Architecture Considerations

Kinesis Data Streams is regional. A multi-Region architecture requires an explicit replication and recovery strategy.

```mermaid
flowchart TD
    subgraph RegionA["Primary Region"]
        PROD[Producers]
        KA[Kinesis Stream A]
        CA[Consumer A]
        SA[(S3 Archive A)]

        PROD --> KA
        KA --> CA
        KA --> SA
    end

    subgraph RegionB["Recovery Region"]
        KB[Kinesis Stream B]
        CB[Consumer B]
        SB[(S3 Archive B)]

        KB --> CB
        KB --> SB
    end

    KA -->|Replication Pipeline| KB
```

### Replication Options

A replication pipeline can use:

- A dedicated stream consumer that reads the source stream and writes to the destination stream.
- A managed or custom data-processing pipeline.
- S3 archival and controlled replay.
- An application-level dual-publication design where its consistency implications are understood.

A replication pipeline introduces additional failure modes and must track its own progress.

### Important Design Questions

**How much data loss is acceptable?**

Define the Recovery Point Objective (RPO). If the replication pipeline is delayed, the destination Region may not contain the most recent events.

**How quickly must service recover?**

Define the Recovery Time Objective (RTO). Recovery requires more than creating a destination stream. Consumers, permissions, configuration, checkpoints, and downstream dependencies must also be available.

**How are duplicates prevented?**

The same business event may exist in both Regions after replication or replay. Use stable event IDs and durable idempotency records.

**How is split-brain behavior avoided?**

If both Regions accept writes during a failure, the system needs an explicit ownership and conflict-resolution model.

### Production Recommendations

- Define primary and recovery Region responsibilities.
- Monitor replication lag and failures.
- Maintain compatible stream schemas and consumer deployments.
- Protect replication roles using least privilege.
- Keep an independent archival strategy.
- Test failover and failback procedures.
- Validate idempotency across Regions.
- Document RTO and RPO assumptions.
- Avoid assuming Kinesis automatically replicates streams across Regions.

### Interview Follow-up

**Question: Is dual-writing to two regional streams sufficient for disaster recovery?**

Not necessarily. A producer may successfully write to one Region and fail in the other.

Dual-writing creates a distributed consistency problem. Use a durable outbox, explicit replication state, stable event IDs, and reconciliation to handle partial publication.

---

## Designing a Real-Time Fraud Detection Pipeline

### Scenario

A financial platform must identify suspicious transactions within seconds.

Fraud detection uses multiple signals:

- Transaction amount.
- Transaction frequency.
- Account activity.
- Device information.
- Geographic changes.
- Historical transaction behavior.

The platform must process events continuously and support independent downstream consumers.

### Recommended Architecture

```mermaid
flowchart TD
    API[Transaction APIs]
    STREAM[Kinesis Data Stream]
    FRAUD[Fraud Detection Consumer]
    STATE[(Redis / Stateful Store)]
    RULES[Fraud Rules Engine]
    DB[(PostgreSQL)]
    ALERT[Alerting Service]
    S3[(S3 Historical Events)]

    API --> STREAM
    STREAM --> FRAUD
    FRAUD --> STATE
    FRAUD --> RULES
    RULES --> DB
    RULES --> ALERT
    STREAM --> S3
```

### Design Decisions

**Partitioning**

Use `account_id` when account-level event ordering or localized state processing is important.

If fraud detection requires global or cross-account signals, the architecture needs an additional aggregation or state-management layer.

**State management**

Redis can provide low-latency access to recent activity windows, while PostgreSQL stores durable business decisions and audit records.

The state store must be designed for recovery. If Redis is lost, the application may need to rebuild derived state from retained stream records or an archival source.

**Event-time processing**

Transactions may arrive late or out of order.

The system should distinguish:

- Event time: when the transaction occurred.
- Processing time: when the consumer handled it.

Fraud rules should explicitly define how late events affect decisions.

### Reliability Considerations

- Use idempotent fraud decision records.
- Avoid making irreversible decisions from incomplete event state.
- Define behavior when Redis or a downstream service is unavailable.
- Apply timeouts and bounded retries.
- Quarantine malformed events.
- Preserve an audit trail for fraud decisions.
- Keep a replay mechanism for correcting derived state.

### Performance Considerations

- Keep the hot processing path short.
- Avoid synchronous calls to multiple external systems per record.
- Cache reference data where appropriate.
- Use bounded concurrency.
- Monitor processing latency and iterator age.
- Separate real-time scoring from expensive historical analytics.

### Interview Follow-up

**Question: Would Kinesis itself perform fraud detection?**

No. Kinesis transports and retains event records. Fraud detection is implemented by consumers or a stream-processing engine such as Amazon Managed Service for Apache Flink.

Kinesis provides the ingestion and distribution layer, not the business decision logic.

---

## Architecture Design Framework for Kinesis Interviews

When answering an architecture scenario, use a consistent engineering framework instead of jumping directly to a service diagram.

### Clarify Requirements

Identify:

- Average and peak records per second.
- Average and maximum record size.
- Ordering scope.
- Number of independent consumers.
- Processing latency requirements.
- Retention and replay requirements.
- Expected consumer downtime.
- Downstream database and API capacity.
- Security and compliance requirements.
- RTO and RPO.

### Design the Data Model

Define:

- Event envelope.
- Stable event ID.
- Event type.
- Schema version.
- Event timestamp.
- Partition key.
- Payload size.
- Correlation ID.
- Data ownership.

### Design the Stream

Evaluate:

- Provisioned versus on-demand capacity.
- Shard count and capacity requirements.
- Partition-key distribution.
- Shared throughput versus enhanced fan-out.
- Retention period.
- Encryption and access policies.

### Design Producers

Consider:

- Producer retries.
- Partial failures from `PutRecords`.
- Transactional outbox.
- Duplicate publication.
- Schema validation.
- Backpressure.
- Rate limiting.

### Design Consumers

Consider:

- Independent consumer applications.
- Checkpoint strategy.
- Idempotent processing.
- Bounded concurrency.
- Poison-record handling.
- Retry classification.
- Downstream backpressure.

### Design Operations

Include:

- CloudWatch metrics and alarms.
- Structured logging.
- Distributed tracing.
- Deployment strategy.
- Replay procedures.
- Capacity planning.
- Disaster recovery.
- Cost monitoring.

### Interview Evaluation Checklist

| Area | Strong answer demonstrates |
|---|---|
| Requirements | Quantified throughput, latency, ordering, and recovery needs |
| Partitioning | Correct key selection and hot-shard awareness |
| Producer reliability | Outbox, retries, and duplicate handling |
| Consumer design | Independent checkpoints and idempotency |
| Scalability | Capacity planning and bounded concurrency |
| Failure handling | Retry classification and durable quarantine |
| Observability | Consumer lag, throttling, and application metrics |
| Security | IAM least privilege, encryption, and data protection |
| Recovery | Retention-aware replay and explicit DR strategy |
| Trade-offs | Clear reasoning for choosing Kinesis over alternatives |

## Key Takeaways

- Design Kinesis architectures around partitioning, ordering scope, independent consumers, and replay requirements rather than aggregate throughput alone.
- Use transactional outbox patterns for reliable database-to-stream publication and durable idempotency for consumer-side business operations.
- Treat checkpointing, poison-record handling, backpressure, and downstream capacity as first-class reliability concerns.
- Monitor consumer lag, per-shard traffic distribution, throttling, and application processing failures independently.
- Define retention, archival, RTO, RPO, and cross-Region recovery explicitly; Kinesis does not automatically provide complete multi-Region disaster recovery.