# 10- Senior Level Interview Questions

## Overview

Senior-level Amazon Kinesis Data Streams interviews focus on architectural judgment, distributed systems behavior, failure recovery, scalability, and operational ownership.

At this level, knowing APIs such as `PutRecord`, `PutRecords`, `GetRecords`, and `SubscribeToShard` is not sufficient. Candidates must explain how Kinesis behaves under load, how consumer applications maintain correctness, and how the overall architecture handles partial failures.

Senior engineers are expected to reason about:

- Stream partitioning and workload distribution.
- Producer reliability and transactional outbox patterns.
- Consumer coordination and checkpoint correctness.
- Idempotency and external side effects.
- Throughput planning and hot-shard mitigation.
- Backpressure and downstream capacity.
- Stateful stream processing.
- Multi-Region recovery.
- Security, observability, and cost optimization.
- Architecture trade-offs against Kafka, SQS, SNS, and EventBridge.

---

## Stream Architecture and Distributed Systems

## How Would You Design a Kinesis Architecture for a High-Volume Microservices Platform?

**Expected answer:**

Start by identifying the workload requirements:

- Average and peak event throughput.
- Average and maximum record size.
- Ordering requirements.
- Number of independent consumers.
- Consumer processing latency.
- Retention and replay requirements.
- Downstream database capacity.
- Availability and recovery objectives.

A typical architecture:

```mermaid
flowchart TD
    API[FastAPI / Django Services]
    DB[(PostgreSQL)]
    OUTBOX[Transactional Outbox]
    PRODUCER[Publisher Workers]
    STREAM[Kinesis Data Stream]

    API --> DB
    DB --> OUTBOX
    OUTBOX --> PRODUCER
    PRODUCER --> STREAM

    STREAM --> C1[Inventory Consumer]
    STREAM --> C2[Payment Consumer]
    STREAM --> C3[Analytics Consumer]
    STREAM --> C4[Notification Consumer]

    C1 --> DB1[(Inventory DB)]
    C2 --> DB2[(Payment DB)]
    C3 --> S3[(Amazon S3)]
    C4 --> PROVIDER[Notification Provider]
```

**Important design decisions:**

- Use domain-oriented event contracts.
- Select partition keys based on ordering requirements and traffic distribution.
- Use a transactional outbox to avoid database-to-stream dual-write inconsistencies.
- Give independent consumer applications separate processing state.
- Implement durable idempotency.
- Use bounded concurrency and downstream backpressure.
- Archive records when long-term replay is required.
- Monitor consumer lag and shard-level throughput.

**Senior-level consideration:**

Avoid designing around Kinesis alone. The actual system includes producers, consumers, databases, external APIs, deployment infrastructure, and recovery workflows.

---

## How Would You Design a Multi-Tenant Kinesis Stream?

**Expected answer:**

A multi-tenant system must balance tenant isolation, partition distribution, ordering, and operational cost.

Possible partition-key strategies:

| Strategy | Advantage | Limitation |
|---|---|---|
| `tenant_id` | Preserves tenant-level ordering | Large tenants can create hot shards |
| `tenant_id + entity_id` | Better distribution within a tenant | No tenant-wide ordering |
| `tenant_id + hash_bucket` | Distributes high-volume tenant traffic | Requires application-level ordering if needed |
| `event_id` | High distribution potential | No entity-level ordering |

A practical key might be:

```python
partition_key = f"{tenant_id}:{account_id}"
```

This supports account-level ordering under a stable shard topology while distributing different accounts.

**Senior-level considerations:**

- Monitor traffic by tenant.
- Identify noisy tenants.
- Apply producer-side rate limits.
- Separate workloads when isolation requirements justify it.
- Avoid relying on physical shard assignment for tenant ownership.
- Consider dedicated streams for tenants with materially different throughput, security, or retention requirements.

**Interview follow-up:**

What if one tenant produces 40% of all events?

A shared stream may suffer from skew depending on the partition key. Consider deterministic salting, workload isolation, or a dedicated stream. Salting must be evaluated against ordering requirements.

---

## How Would You Design Event Schema Evolution Across Hundreds of Consumers?

**Expected answer:**

Schema evolution must allow producers and consumers to deploy independently.

Use a versioned event envelope:

```json
{
  "event_id": "evt-10001",
  "event_type": "order_created",
  "schema_version": 2,
  "occurred_at": "2026-11-27T14:30:00Z",
  "producer": "order-service",
  "data": {
    "order_id": "order-501",
    "customer_id": "customer-101",
    "currency": "INR"
  }
}
```

Recommended practices:

- Add optional fields rather than changing existing field meanings.
- Avoid removing fields until consumers have migrated.
- Define defaults for newly introduced optional fields.
- Validate events before publication.
- Maintain compatibility tests.
- Use a schema registry or equivalent contract-management process when appropriate.
- Track consumer adoption before retiring older versions.

**Senior-level consideration:**

A schema change is a distributed deployment problem. Producers and consumers do not necessarily deploy simultaneously.

A compatibility strategy should account for retained records because a consumer may encounter events produced by an older application version during replay.

---

## Producer Reliability and Data Consistency

## How Would You Prevent Events from Being Lost Between PostgreSQL and Kinesis?

**Expected answer:**

Use the transactional outbox pattern.

The problem is a dual write:

```text
1. Commit database transaction.
2. Publish event to Kinesis.
```

If the database commit succeeds and publication fails, the business operation exists without its corresponding event.

If publication happens first and the database transaction fails, consumers may process an event for a transaction that never committed.

**Recommended architecture:**

```mermaid
sequenceDiagram
    participant API as Order API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant K as Kinesis

    API->>DB: Begin transaction
    API->>DB: Insert order
    API->>DB: Insert outbox event
    API->>DB: Commit transaction

    O->>DB: Read pending outbox event
    O->>K: PutRecord
    K-->>O: Publication response
    O->>DB: Mark event published
```

The order and outbox event are committed in one database transaction.

The publisher retries pending events until publication succeeds.

**Important limitation:**

The outbox does not guarantee exactly-once publication. If Kinesis accepts an event but the publisher crashes before marking it published, the event may be published again.

Consumers must therefore be idempotent.

**Senior-level considerations:**

- Use indexed outbox polling or CDC.
- Implement bounded retry and backoff.
- Track publication age and pending backlog.
- Make outbox cleanup safe.
- Preserve stable event IDs.
- Monitor publisher throughput against incoming event volume.

---

## How Would You Handle Ambiguous Producer Timeouts?

**Expected answer:**

A network timeout does not prove that Kinesis rejected the record.

The request may have reached Kinesis and been accepted while the response was lost.

Retrying can create a duplicate record.

Recommended approach:

- Assign a stable application event ID before publication.
- Persist the event in an outbox.
- Retry ambiguous outcomes.
- Make consumers idempotent.
- Record publication attempts and outcomes.

For FIFO-like deduplication requirements, do not assume Kinesis Data Streams provides the same semantics as SQS FIFO. Kinesis producer-side deduplication must be handled through the appropriate producer and application design.

**Senior-level consideration:**

Correctness should not depend on determining whether every network request succeeded. It should depend on making repeated processing safe.

---

## How Would You Handle Partial Failures from PutRecords?

**Expected answer:**

`PutRecords` can partially succeed.

Each record has an individual result. A successful API response does not mean every record was accepted.

A reliable publisher should:

1. Inspect `FailedRecordCount`.
2. Inspect individual record results.
3. Retry only failed records.
4. Apply bounded exponential backoff with jitter.
5. Persist records that remain unsuccessful.
6. Track duplicate risk from ambiguous outcomes.

**Senior-level consideration:**

Batch retries must preserve record-to-result association. Retrying the entire batch can duplicate successfully accepted records.

---

## Consumer Coordination and Correctness

## How Would You Guarantee Correct Processing When Multiple Workers Process One Shard?

**Expected answer:**

First clarify the ordering requirement.

If strict shard-level ordering is required, process records sequentially within that ordering boundary.

If independent records can be processed concurrently, use bounded concurrency and track completion positions carefully.

Consider records:

```text
Record 1: Processing
Record 2: Completed
Record 3: Completed
Record 4: Completed
```

The consumer cannot safely checkpoint beyond record 1.

A checkpoint must represent the highest contiguous record position whose required processing is durably complete.

**Recommended strategies:**

- Sequential processing within a shard.
- Parallel processing across independent shards.
- Per-entity serialization when entity ordering matters.
- Durable idempotency.
- Contiguous completion tracking.
- Business sequence validation.

**Senior-level consideration:**

A checkpoint is not simply the highest sequence number received or completed. It represents a safe recovery boundary.

---

## How Would You Design Consumer Recovery After a Crash?

**Expected answer:**

A consumer should recover from its last durable checkpoint.

Consider this sequence:

1. Consumer reads a record.
2. Database transaction commits.
3. Consumer crashes before checkpointing.
4. Record is delivered again after recovery.

The repeated record must not repeat the business operation.

Use a unique application event ID and an atomic database transaction.

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('evt-10001')
ON CONFLICT DO NOTHING;

-- Apply the business update only when the event was newly inserted.

COMMIT;
```

In a real implementation, the application must check whether the insert succeeded before applying the business update. Both operations must remain in the same transaction.

**Senior-level considerations:**

- Checkpoint only after durable processing.
- Keep idempotency records for the full replay and redrive horizon.
- Handle concurrent duplicate processing.
- Reconcile external side effects.
- Test crashes before and after database commit.

---

## How Would You Handle a Poison Record Without Blocking a Shard?

**Expected answer:**

Kinesis Data Streams does not provide a native SQS-style DLQ for arbitrary consumer processing failures.

Implement application-managed quarantine.

A safe workflow is:

1. Classify the failure.
2. Retry transient errors with bounded backoff.
3. Persist permanent failures to durable quarantine storage.
4. Preserve the original payload and diagnostic metadata.
5. Confirm quarantine persistence.
6. Advance the checkpoint only when the failure policy permits it.
7. Alert and support controlled replay.

**Quarantine metadata should include:**

- Event ID.
- Stream name.
- Shard ID.
- Sequence number.
- Consumer application version.
- Error category.
- Failure timestamp.
- Original payload or secure object reference.

**Senior-level consideration:**

Quarantine must not become a mechanism for silently discarding business-critical events. Recovery ownership, retention, replay authorization, and auditability must be explicit.

---

## How Would You Scale a Consumer Without Overloading PostgreSQL?

**Expected answer:**

Consumer capacity should be constrained by sustainable downstream capacity.

Increasing workers can increase database connections, lock contention, transaction conflicts, and query latency.

A suitable architecture uses bounded concurrency:

```mermaid
flowchart TD
    K[Kinesis Stream]
    C[Consumer]
    B[Bounded Work Queue]
    W[Worker Pool]
    DB[(PostgreSQL)]

    K --> C
    C --> B
    B --> W
    W --> DB
```

Evaluate:

- Kinesis read throughput.
- Records processed per second.
- Average processing duration.
- Database connection pool.
- Query latency.
- Lock contention.
- Retry rate.
- Iterator age.

**Senior-level consideration:**

Use backpressure rather than allowing the consumer to create unlimited pending work.

A consumer that reads faster than it can safely process can exhaust memory and database resources.

---

## Throughput, Partitioning, and Scaling

## How Would You Estimate Required Kinesis Capacity?

**Expected answer:**

Calculate both record throughput and byte throughput.

\[
\text{Records/sec}
=
\text{Peak Event Rate}
\]

\[
\text{Bytes/sec}
=
\text{Records/sec}
\times
\text{Average Record Size}
\]

For traditional provisioned capacity, a shard is commonly planned around:

- Approximately 1 MiB/sec or 1,000 records/sec for writes.
- Approximately 2 MiB/sec shared read throughput.

These are planning figures, not universal guarantees for every capacity mode or service quota.

Example:

- Peak ingestion: 5,000 records/sec.
- Average record size: 2 KiB.

\[
5000 \times 2\text{ KiB}
=
10000\text{ KiB/sec}
\]

This is approximately 9.77 MiB/sec.

The bandwidth estimate and record-rate estimate must both be evaluated.

**Senior-level considerations:**

- Include burst traffic.
- Account for uneven partition distribution.
- Validate current AWS quotas.
- Consider on-demand capacity.
- Include consumer read requirements.
- Evaluate enhanced fan-out where appropriate.
- Plan headroom for traffic growth and recovery.

---

## How Would You Resolve a Hot-Shard Problem in a Multi-Tenant Platform?

**Expected answer:**

First identify whether the issue is aggregate capacity or partition-key skew.

Investigate:

- Per-shard incoming bytes.
- Per-shard incoming records.
- Write throttling.
- Partition-key frequency.
- Tenant traffic distribution.
- Producer retry behavior.

If one tenant dominates traffic, possible strategies include:

- Better partition-key selection.
- Deterministic salting.
- Tenant-specific stream isolation.
- Producer rate limiting.
- Capacity adjustments.

Example deterministic salting:

```python
import hashlib


def partition_key(tenant_id: str, event_id: str) -> str:
    digest = hashlib.sha256(event_id.encode()).hexdigest()
    bucket = int(digest[:8], 16) % 8

    return f"{tenant_id}#{bucket}"
```

This distributes one tenant's events across multiple keys, but it can break tenant-level ordering.

**Senior-level consideration:**

Do not apply salting without defining how downstream consumers reconstruct the required business order.

---

## How Would You Scale Consumers When One Consumer Has Much Higher Read Requirements?

**Expected answer:**

Evaluate enhanced fan-out.

Standard shared-throughput consumers share read capacity within each shard.

Enhanced fan-out provides dedicated read throughput for registered consumers and uses `SubscribeToShard` for delivery.

Choose enhanced fan-out when:

- Multiple consumers compete for shared read throughput.
- Dedicated read capacity is needed.
- Lower-latency delivery is important.
- The additional cost is justified.

It does not solve application processing bottlenecks or downstream database saturation.

**Senior-level consideration:**

Measure consumer latency and throttling before introducing enhanced fan-out. It is a read-capacity isolation mechanism, not a general-purpose performance optimization.

---

## How Would You Handle Shard Splitting and Merging in a Production Consumer?

**Expected answer:**

Shard topology is dynamic.

When shards split or merge, a consumer must handle shard lifecycle and parent-child relationships correctly.

Important considerations:

- Discover new shards dynamically.
- Track parent and child shard relationships.
- Avoid assuming a fixed shard count.
- Preserve checkpoint state.
- Coordinate workers.
- Process parent-shard records correctly before dependent child-shard processing where the consumer framework requires it.

KCL handles much of the coordination and shard lifecycle management.

A custom consumer must implement these behaviors correctly.

**Senior-level consideration:**

Hardcoded shard IDs and simplistic polling loops are fragile in production systems that undergo resharding.

---

## Advanced Stream Processing

## How Would You Design Real-Time Fraud Detection Using Kinesis?

**Expected answer:**

Kinesis can provide the ingestion layer while a stream-processing application performs fraud analysis.

```mermaid
flowchart TD
    P[Transaction Producers]
    K[Kinesis Data Stream]
    F[Flink Processing]
    R[(Redis / Stateful Store)]
    DB[(PostgreSQL)]
    A[Fraud Alert Service]
    S3[(S3 Archive)]

    P --> K
    K --> F
    F <--> R
    F --> DB
    F --> A
    K --> S3
```

The processing layer can calculate:

- Transaction velocity.
- Account activity windows.
- Device changes.
- Geographic anomalies.
- Suspicious transaction patterns.

Use event time for business event analysis and processing time for operational latency measurements.

**Senior-level considerations:**

- Define late-event behavior.
- Manage state recovery.
- Make fraud decisions auditable.
- Handle missing reference data.
- Avoid synchronous calls to multiple external services in the hot path.
- Define behavior when state stores are unavailable.
- Reprocess historical events when fraud rules change.

---

## How Would You Implement Event-Time Processing and Handle Late Events?

**Expected answer:**

Event time represents when the business event occurred. Processing time represents when the application handled it.

These timestamps can differ because of:

- Network delays.
- Producer retries.
- Mobile clients going offline.
- Distributed clock differences.
- Stream backlogs.

A stream-processing engine such as Apache Flink can use event-time windows and watermarks to manage late events.

**Example:**

A fraud system calculates transaction totals over five-minute windows.

An event generated at 10:02 may arrive at 10:07. Processing-time aggregation may place it in the wrong window, while event-time processing can account for its original timestamp according to the watermark and late-event policy.

**Senior-level considerations:**

- Define acceptable lateness.
- Configure watermark strategies.
- Decide whether late events update previous results.
- Make aggregation outputs idempotent.
- Monitor event-time lag separately from consumer lag.

Kinesis itself does not provide event-time windowing guarantees.

---

## How Would You Rebuild Stateful Consumer Data After a Failure?

**Expected answer:**

The recovery approach depends on where processing state is stored.

Possible state sources include:

- Database snapshots.
- Redis snapshots or durable persistence.
- Flink checkpoints and savepoints.
- S3 archives.
- Retained Kinesis records.

A robust design should define:

1. The last consistent state snapshot.
2. The corresponding stream position.
3. The replay starting point.
4. How duplicate events are handled.
5. How outputs are reconciled.
6. How recovery progress is monitored.

**Senior-level consideration:**

State restoration and stream replay must be coordinated. Restoring a database snapshot and replaying from an unrelated stream position can cause missing or duplicated state transitions.

---

## Reliability, Disaster Recovery, and Security

## How Would You Design Multi-Region Kinesis Disaster Recovery?

**Expected answer:**

Kinesis Data Streams is regional. Cross-Region recovery requires an explicit replication or archival architecture.

A typical design:

```mermaid
flowchart TD
    subgraph Primary["Primary Region"]
        P[Producers]
        K1[Kinesis Stream A]
        C1[Consumers A]
        S1[(S3 Archive A)]

        P --> K1
        K1 --> C1
        K1 --> S1
    end

    subgraph Recovery["Recovery Region"]
        K2[Kinesis Stream B]
        C2[Consumers B]
        S2[(S3 Archive B)]

        K2 --> C2
        K2 --> S2
    end

    K1 --> R[Replication Pipeline]
    R --> K2
```

Define:

- RTO.
- RPO.
- Replication lag.
- Regional ownership.
- Failover procedure.
- Failback procedure.
- Duplicate handling.
- Conflict resolution.

**Senior-level consideration:**

Dual-writing to both Regions is not automatically consistent. One publication may succeed while the other fails.

Use durable publication state, stable event IDs, replication monitoring, and reconciliation.

---

## How Would You Prevent Duplicate External API Operations?

**Expected answer:**

A database idempotency table cannot make an external HTTP request and a local database transaction atomic.

Consider a payment consumer:

1. Calls a payment provider.
2. Provider successfully charges the customer.
3. Network response is lost.
4. Consumer retries the event.

Without provider-side idempotency, the second request may create another charge.

Use:

- Stable payment IDs.
- Provider-supported idempotency keys.
- Durable local operation state.
- Explicit timeout handling.
- Reconciliation through provider transaction references.

**Senior-level consideration:**

Treat external side effects as distributed workflows, not ordinary database updates.

---

## How Would You Secure a Kinesis Stream Used by Multiple Microservices?

**Expected answer:**

Apply least-privilege security at both the identity and resource levels.

**Producer permissions:**

- `kinesis:PutRecord`
- `kinesis:PutRecords`

**Consumer permissions:**

- Required stream description and shard discovery actions.
- `kinesis:GetShardIterator`
- `kinesis:GetRecords`
- Enhanced fan-out permissions where applicable.

Additional controls:

- IAM roles for workloads.
- Resource policies where required.
- KMS encryption.
- TLS in transit.
- VPC endpoints and endpoint policies where appropriate.
- CloudTrail auditing.
- Sensitive-data minimization.

**Senior-level consideration:**

For KCL applications, also secure the DynamoDB lease/checkpoint resources and any CloudWatch permissions required by the application.

---

## How Would You Design a Safe Replay System?

**Expected answer:**

Replay should be a controlled operational workflow, not an unrestricted command that reprocesses arbitrary records.

A safe replay process should define:

- Source stream or archive.
- Time or sequence range.
- Consumer identity.
- Target environment.
- Replay rate.
- Idempotency strategy.
- Downstream capacity limits.
- Audit trail.
- Completion verification.

```mermaid
flowchart TD
    SOURCE[Kinesis / S3 Archive]
    REPLAY[Replay Controller]
    VALIDATE[Validate Range and Schema]
    RATE[Rate-Limited Replay]
    CONSUMER[Replay Consumer]
    DB[(Target Database)]
    AUDIT[Replay Audit Log]

    SOURCE --> REPLAY
    REPLAY --> VALIDATE
    VALIDATE --> RATE
    RATE --> CONSUMER
    CONSUMER --> DB
    REPLAY --> AUDIT
```

**Senior-level consideration:**

A replay can overload production databases or trigger external side effects again.

Use idempotency, rate limiting, dry-run validation, and explicit replay authorization.

---

## How Would You Prevent a Consumer Outage from Causing Permanent Data Loss?

**Expected answer:**

Start by defining the maximum acceptable outage and ensuring stream retention exceeds the expected recovery period with operational headroom.

If retention is insufficient, archive records independently.

The recovery design should include:

- Consumer checkpoint persistence.
- Stream retention monitoring.
- S3 archival.
- Backlog recovery capacity.
- Controlled replay.
- Idempotent processing.
- Alerts before records approach expiration.

**Senior-level consideration:**

A consumer backlog is not necessarily data loss. It becomes a data-loss risk when required records expire before the consumer can process them.

---

## Performance and Cost Optimization

## How Would You Reduce Kinesis Cost Without Sacrificing Reliability?

**Expected answer:**

Evaluate the entire pipeline rather than only stream capacity.

Potential optimizations:

- Choose an appropriate capacity mode.
- Avoid unnecessary shard overprovisioning.
- Optimize record size.
- Batch producer writes.
- Avoid unnecessary enhanced fan-out consumers.
- Tune retention to business recovery requirements.
- Archive to S3 where appropriate.
- Reduce unnecessary consumer polling.
- Review CloudWatch monitoring costs.
- Optimize downstream compute.

**Senior-level consideration:**

Cost reduction must not remove required recovery capabilities, retention headroom, or operational visibility.

---

## How Would You Optimize a Consumer That Processes Millions of Records Per Minute?

**Expected answer:**

Profile the entire processing pipeline.

Evaluate:

- Record deserialization cost.
- CPU utilization.
- Memory allocation.
- Database transaction time.
- Network latency.
- Batch size.
- Worker concurrency.
- Checkpoint frequency.
- Read throughput.

For Python consumers:

- Use efficient JSON or binary serialization where appropriate.
- Avoid unnecessary object creation.
- Use bounded queues.
- Use threads for I/O-bound work when appropriate.
- Consider processes or native execution for CPU-bound workloads.
- Batch database writes where transaction semantics permit.
- Avoid blocking the event loop in asynchronous applications.

**Senior-level consideration:**

Checkpoint frequency is a trade-off.

Frequent checkpoints reduce potential replay after failure but increase coordination and storage overhead. Infrequent checkpoints reduce checkpoint overhead but increase the amount of work that may be repeated after a crash.

The correct strategy depends on the consumer framework and recovery requirements.

---

## How Would You Handle Backpressure in a Kinesis Consumer?

**Expected answer:**

Backpressure prevents the consumer from accepting more work than it can safely process.

A consumer should have bounded in-flight work.

When the downstream database or API slows down:

- Reduce read or dispatch concurrency.
- Pause additional work where the consumer design permits.
- Allow the stream backlog to increase within retention limits.
- Resume normal processing when capacity recovers.
- Alert before lag approaches the recovery boundary.

**Senior-level consideration:**

Backpressure is preferable to unbounded buffering. An overloaded consumer that keeps reading and storing records in memory can eventually fail with memory exhaustion.

---

## Architecture Trade-Off Questions

## When Would You Choose Kinesis Instead of Kafka?

**Expected answer:**

Choose Kinesis when:

- AWS-native integration is important.
- Managed streaming infrastructure is preferred.
- Kinesis APIs and consumer models fit the application.
- Shard-based capacity management is acceptable.

Choose Kafka or Amazon MSK when:

- Kafka API compatibility is required.
- Existing Kafka tooling and connectors are important.
- The organization has established Kafka expertise.
- Portability and ecosystem integration are important.

**Senior-level consideration:**

Compare total operational cost, ecosystem dependencies, performance requirements, migration effort, and recovery behavior. Do not choose solely based on throughput claims.

---

## When Would You Choose Kinesis Instead of SNS and SQS?

**Expected answer:**

Choose Kinesis when consumers need:

- Retained stream records.
- Independent checkpoints.
- Replay within retention.
- Partition-level ordering.
- Continuous stream processing.

Choose SNS with separate SQS queues when consumers need:

- Broadcast delivery.
- Independent queue buffering.
- Message-level retries.
- Visibility timeout.
- DLQ-based failure isolation.

**Senior-level consideration:**

These patterns can coexist. A platform can use Kinesis for ingestion and SNS/SQS for downstream task distribution.

---

## How Would You Decide Between Kinesis Data Streams and Firehose?

**Expected answer:**

Choose Data Streams when applications need custom consumers, independent checkpoints, and stream processing.

Choose Firehose when managed buffering and delivery to supported destinations are sufficient.

Use both when the architecture needs custom real-time processing and managed archival delivery.

---

## Senior-Level Scenario Questions

### Scenario: Consumer Lag Increases Every Day Even Though Worker Count Is Increasing

**Question:** What would you investigate?

**Expected answer:**

- Incoming record and byte rates.
- Per-shard traffic distribution.
- Consumer iterator age.
- Read throttling.
- Processing duration.
- Database throughput.
- External API latency.
- Checkpoint progress.
- Worker coordination.

I would identify the bottleneck before adding workers. If incoming traffic consistently exceeds processing capacity, the system needs a sustainable throughput increase or a workload redesign.

### Scenario: A Consumer Processes a Payment Event Twice After Deployment

**Question:** How would you prevent this?

**Expected answer:**

I would inspect checkpoint behavior and the business transaction boundary.

The consumer should use a stable event ID and atomically persist the idempotency record with the database update. External payment operations should use provider-supported idempotency keys.

### Scenario: One Tenant Causes Throttling Across the Stream

**Question:** What is your approach?

**Expected answer:**

I would inspect per-shard traffic and partition-key distribution.

If one tenant dominates traffic, I would evaluate deterministic salting, tenant-specific stream isolation, and producer-side rate limiting. The decision must preserve required ordering semantics.

### Scenario: A Consumer Is Healthy but Business Events Are Delayed

**Question:** How would you investigate?

**Expected answer:**

I would correlate stream ingestion with consumer lag, processing duration, database latency, external API latency, and business completion metrics.

A healthy stream does not guarantee healthy downstream processing.

### Scenario: A Regional Outage Occurs While Events Are Being Published

**Question:** How would the system recover?

**Expected answer:**

I would follow the documented regional failover procedure, inspect replication lag, identify the last consistent recovery point, and resume processing in the recovery Region.

Stable event IDs, idempotency, and reconciliation are required to handle duplicate or partially replicated events.

---

## Senior-Level Evaluation Framework

A strong senior-level answer should demonstrate more than service familiarity.

| Competency | Expected engineering judgment |
|---|---|
| Architecture | Designs the full producer-to-consumer pipeline |
| Distributed systems | Understands partial failures and ambiguous outcomes |
| Partitioning | Balances ordering and throughput |
| Reliability | Uses outbox, idempotency, and durable recovery |
| Consumer coordination | Understands checkpoints and shard lifecycle |
| Scalability | Calculates capacity and controls concurrency |
| Performance | Identifies bottlenecks across the entire pipeline |
| Security | Applies least privilege and encryption correctly |
| Observability | Uses infrastructure and business-level telemetry |
| Disaster recovery | Defines RTO, RPO, replay, and regional recovery |
| Cost | Evaluates total pipeline cost |
| Operations | Provides runbooks, deployment controls, and recovery procedures |

### What Distinguishes a Senior Answer?

A senior engineer should:

- State assumptions before proposing an architecture.
- Quantify throughput and recovery requirements.
- Explain failure scenarios.
- Distinguish AWS guarantees from application responsibilities.
- Identify trade-offs rather than presenting one universal solution.
- Explain how the design will be monitored and operated.
- Include a recovery strategy for every critical failure boundary.

## Key Takeaways

- Senior Kinesis interviews evaluate distributed systems reasoning, not just API knowledge or service definitions.
- Reliable architectures require transactional outbox patterns, durable idempotency, safe checkpointing, and explicit handling of ambiguous outcomes.
- Partitioning, consumer concurrency, backpressure, and downstream capacity must be designed together.
- Production readiness includes replay, observability, security, cost management, and tested disaster recovery.
- Strong senior answers explain assumptions, failure boundaries, trade-offs, and operational consequences before recommending an implementation.