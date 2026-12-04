# 04- Performance and Throughput Optimization

## Overview

Amazon Kinesis Data Streams performance depends on how efficiently producers publish records, how records are distributed across shards, and how consumers process the incoming workload.

Throughput optimization is not simply a matter of increasing shard count. A production design must balance:

- Producer request rate and batching efficiency.
- Partition key distribution and shard utilization.
- Write and read capacity.
- Consumer processing throughput and parallelism.
- Network latency and request overhead.
- Retry behavior and backpressure.
- Downstream database and service capacity.
- Operational cost and capacity headroom.

A stream can have sufficient aggregate capacity and still experience throttling because of a hot partition key. Similarly, producers can publish successfully while consumers accumulate substantial lag because their processing capacity is lower than the incoming event rate.

The optimization process should therefore evaluate the complete data path:

```mermaid
flowchart LR
    A[Backend Services] --> B[Producer Batching]
    B --> C[Kinesis Data Stream]
    C --> D[Shard Distribution]
    D --> E[Consumer Workers]
    E --> F[Processing and Validation]
    F --> G[PostgreSQL / Redis / APIs]
    G --> H[Monitoring and Feedback]
    H -. Capacity and tuning .-> B
    H -. Scaling and tuning .-> E
```

## Understand Kinesis Throughput Limits

Kinesis Data Streams supports provisioned and on-demand capacity modes. The capacity model affects how throughput is managed and which operational controls are available.

### Provisioned Capacity

In provisioned mode, capacity is allocated through shards.

A commonly referenced standard provisioned shard capacity is:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | Up to 1 MB/sec |
| Write record rate | Up to 1,000 records/sec |
| Shared read throughput | Up to 2 MB/sec |

These are shard-level reference limits. Actual usable throughput also depends on record sizes, API request limits, partition-key distribution, consumer behavior, and applicable service quotas.

For example, a stream with 10 provisioned shards has a theoretical aggregate write capacity of approximately:

- 10 MB/sec.
- 10,000 records/sec.

Both limits matter. A workload containing small records may reach the record-rate limit first, while a workload containing larger records may reach the byte-throughput limit first.

### On-Demand Capacity

On-demand mode manages stream capacity automatically based on traffic patterns and the service's scaling behavior.

It is useful when:

- Traffic is unpredictable.
- Workloads experience substantial variation.
- Manual shard-capacity management is undesirable.
- The application needs to accommodate changing traffic without routinely calculating shard counts.

However, on-demand mode does not eliminate every throughput bottleneck.

A single hot partition key can still concentrate traffic on a shard. Sudden traffic increases, account quotas, consumer capacity, and downstream limitations must also be considered.

### Provisioned vs On-Demand

| Consideration | Provisioned | On-demand |
|---|---|---|
| Capacity management | Explicit shard allocation | AWS-managed capacity |
| Traffic predictability | Suitable for predictable workloads | Suitable for variable workloads |
| Capacity planning | Requires shard calculations | Requires workload and scaling analysis |
| Operational effort | Higher | Lower |
| Cost model | Based on provisioned capacity and applicable charges | Based on on-demand usage and applicable charges |
| Hot partition keys | Can cause throttling | Can still cause concentrated load |
| Capacity control | Direct shard management | AWS-managed scaling |

Choose the mode based on workload predictability, operational requirements, and cost modeling rather than assuming one mode is universally faster.

## Optimize Producer Throughput

Producers are responsible for publishing records efficiently without overwhelming the stream or introducing excessive request overhead.

A poorly designed producer can generate unnecessary API calls, excessive network traffic, retries, and memory pressure.

### Use PutRecords for Batching

Kinesis provides two primary record-writing APIs:

| API | Behavior | Typical use |
|---|---|---|
| `PutRecord` | Publishes one record per request | Low-volume or latency-sensitive publishing |
| `PutRecords` | Publishes multiple records in one request | High-throughput event ingestion |

`PutRecords` supports up to 500 records per request, subject to the API's aggregate request-size and individual record-size constraints.

Batching reduces request overhead and improves producer efficiency.

For example, instead of publishing 500 records through 500 individual requests, a producer can submit them in a smaller number of batch requests.

However, batching introduces a trade-off:

- Larger batches improve request efficiency.
- Smaller batches reduce waiting time before publication.
- Excessively large in-memory batches increase memory usage.
- A failed batch can require selective retries.

A practical producer should use bounded batches based on both record count and accumulated bytes.

### Implement Bounded Batching

A production producer should avoid unbounded in-memory buffering.

The following example demonstrates a bounded batch publisher using Boto3. It retries only failed records and uses exponential backoff with jitter.

```python
import random
import time
from typing import Any

import boto3
from botocore.config import Config


MAX_RECORDS_PER_BATCH = 500
MAX_BATCH_BYTES = 5 * 1024 * 1024
MAX_ATTEMPTS = 5


class KinesisPublisher:
    def __init__(self, stream_name: str) -> None:
        self.stream_name = stream_name

        self.client = boto3.client(
            "kinesis",
            config=Config(
                connect_timeout=3,
                read_timeout=10,
                retries={
                    "mode": "standard",
                    "total_max_attempts": 4,
                },
            ),
        )

    def publish_batch(
        self,
        records: list[dict[str, Any]],
    ) -> None:
        pending = records

        for attempt in range(MAX_ATTEMPTS):
            if not pending:
                return

            response = self.client.put_records(
                StreamName=self.stream_name,
                Records=pending,
            )

            failed_records = []

            for record, result in zip(
                pending,
                response["Records"],
            ):
                if "ErrorCode" in result:
                    failed_records.append(record)

            if not failed_records:
                return

            pending = failed_records

            if attempt == MAX_ATTEMPTS - 1:
                break

            delay = min(2 ** attempt, 10)
            delay += random.uniform(0, 0.5)

            time.sleep(delay)

        raise RuntimeError(
            f"Failed to publish {len(pending)} records"
        )
```

The example demonstrates selective retries but is not a complete ingestion framework. A production implementation should also include:

- A durable failure path for records that exhaust retries.
- Metrics for failed and retried records.
- A bounded producer queue.
- A maximum batch age.
- Application-level event identifiers.
- Explicit handling of ambiguous network outcomes.
- Shutdown and flushing behavior.
- Rate limiting and backpressure.

A network timeout can occur after Kinesis accepts a record but before the producer receives the response. Retrying such a record can create a duplicate. Consumers should therefore implement idempotent processing.

### Batch by Record Count and Bytes

A producer should flush when any configured threshold is reached.

For example:

```python
MAX_RECORDS = 250
MAX_BATCH_BYTES = 4 * 1024 * 1024
MAX_BATCH_AGE_SECONDS = 0.2
```

These are application-level example thresholds, not Kinesis service requirements.

The producer should flush when:

- The maximum record count is reached.
- The accumulated payload size reaches the configured threshold.
- The oldest buffered record exceeds the maximum batch age.
- The application is shutting down gracefully.

This balances throughput against publication latency.

### Use Asynchronous Publishing Carefully

For high-throughput Python services, asynchronous publishing can improve resource utilization by allowing multiple requests to remain in flight.

However, concurrency must be bounded.

Unbounded asynchronous tasks can create:

- Excessive memory consumption.
- Large retry backlogs.
- Connection-pool exhaustion.
- Increased pressure on Kinesis.
- Uncontrolled request bursts.

Use a bounded queue and a fixed number of publisher workers.

For example, a FastAPI service can accept an event, validate it, and hand it to a bounded publishing pipeline rather than creating an unrestricted background task for every request.

For durable event delivery, do not rely solely on an in-memory queue. Use a transactional outbox or another durable handoff mechanism when losing accepted application events is unacceptable.

## Optimize Partition Key Distribution

Partition key distribution directly affects how evenly Kinesis spreads traffic across shards.

Kinesis hashes each partition key using MD5 and maps the resulting hash value to a shard's hash-key range.

A workload with uneven partition-key frequency can overload individual shards even when aggregate stream capacity is sufficient.

### Identify Hot Shards

Consider a stream receiving 8 MB/sec across eight shards.

An idealized balanced distribution would produce approximately 1 MB/sec per shard.

However, suppose one partition key generates 4 MB/sec while the remaining keys collectively generate 4 MB/sec.

The shard receiving the dominant key may exceed its write capacity even though the stream's total throughput appears acceptable.

```mermaid
flowchart TD
    A[Incoming Events] --> B{Partition Key}
    B -->|customer-1| C[Shard 1]
    B -->|customer-2| D[Shard 2]
    B -->|customer-3| E[Shard 3]
    B -->|customer-4| F[Shard 4]
    B -->|High-volume customer| G[Shard 1]
    G --> H[Hot Shard]
```

The important distinction is between aggregate stream throughput and per-shard throughput.

### Improve Key Distribution

Use partition keys that distribute independent workloads across the stream.

Potential strategies include:

| Strategy | Benefit | Limitation |
|---|---|---|
| Higher-cardinality keys | Spreads independent entities across shards | Does not guarantee balanced traffic |
| Composite keys | Separates independent ordering domains | Changes the ordering boundary |
| Key salting | Distributes a hot entity across multiple keys | Requires downstream coordination |
| Workload isolation | Prevents one workload from dominating another | Adds operational complexity |
| Dedicated streams | Separates capacity and operational boundaries | Increases infrastructure and cost |

For example, a high-volume customer could use a deterministic suffix:

```python
import hashlib


def partition_key(customer_id: str, event_id: str) -> str:
    digest = hashlib.sha256(
        event_id.encode("utf-8")
    ).digest()

    bucket = int.from_bytes(
        digest[:4],
        byteorder="big",
    ) % 4

    return f"{customer_id}#{bucket}"
```

This distributes the customer's records across four partition-key values.

However, salting changes the ordering boundary. Events for the same customer may now be distributed across multiple shards, so the application must not assume customer-wide ordering.

For detailed partition-key design, refer to `01- Partition Key Design Best Practices.md`.

## Optimize Consumer Throughput

Consumer performance determines how quickly records are processed after they are written to the stream.

A stream can have sufficient write capacity while consumers fall behind.

Consumer optimization should focus on:

- Processing capacity.
- Shard-level parallelism.
- API polling efficiency.
- Checkpoint frequency.
- Downstream service latency.
- Memory usage.
- Retry and recovery behavior.

### Understand Consumer Throughput Models

Kinesis supports multiple consumption approaches.

| Consumer model | Throughput characteristics | Typical use |
|---|---|---|
| Shared-throughput consumer using `GetRecords` | Consumers share shard read throughput | Moderate workloads |
| Enhanced fan-out consumer | Dedicated read throughput per registered consumer and shard | Multiple independent high-throughput consumers |
| Lambda event source mapping | Managed polling and invocation | Event-driven serverless processing |
| Kinesis Client Library (KCL) | Managed shard coordination and checkpointing | Distributed long-running consumers |

Shared-throughput consumers compete for available shard read capacity.

If several applications independently read the same stream using shared throughput, their combined read activity can become a bottleneck.

Enhanced fan-out is useful when multiple consumers need independent read capacity and lower-latency delivery.

### Scale Consumers by Shard

Kinesis shard structure influences consumer parallelism.

A consumer architecture should be designed around shard ownership and processing capacity.

For example:

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Shard 1]
    A --> C[Shard 2]
    A --> D[Shard 3]
    A --> E[Shard 4]

    B --> F[Worker 1]
    C --> G[Worker 2]
    D --> H[Worker 3]
    E --> I[Worker 4]

    F --> J[Processing Service]
    G --> J
    H --> J
    I --> J

    J --> K[Database / External APIs]
```

For a simple consumer design, one active processing worker per shard is a useful starting point when ordering within the shard must be preserved.

Additional concurrency can be introduced carefully, but parallel processing may cause records to complete out of order.

For more complex workloads, KCL provides shard discovery, lease coordination, and checkpointing support.

### Estimate Required Consumer Capacity

Suppose a stream receives 2,000 records/sec.

If a worker processes 100 records/sec at the target utilization, the approximate number of workers required is:

\[
Workers = \left\lceil \frac{2000}{100} \right\rceil = 20
\]

This is a simplified application-level estimate.

Actual capacity depends on:

- Number of shards.
- Records delivered per polling operation.
- Processing time per record.
- Batch size.
- Worker concurrency.
- Database transaction time.
- External API latency.
- Retry frequency.
- Ordering requirements.

Increasing worker count does not automatically increase throughput if all workers compete for the same downstream database or API.

### Use Batch Processing

Batch processing reduces per-record overhead.

For example, a consumer can collect records and insert them into PostgreSQL using a bulk operation rather than executing one database transaction per record.

```python
from django.db import transaction

from events.models import IncomingEvent


def persist_events(records: list[dict]) -> None:
    events = [
        IncomingEvent(
            event_id=record["event_id"],
            event_type=record["event_type"],
            payload=record["payload"],
        )
        for record in records
    ]

    with transaction.atomic():
        IncomingEvent.objects.bulk_create(
            events,
            batch_size=500,
            ignore_conflicts=True,
        )
```

This example assumes `event_id` has a database uniqueness constraint.

Batching can reduce database round trips, but it also increases transaction size and the amount of work that may need to be retried.

Choose batch sizes based on:

- Database write capacity.
- Transaction duration.
- Lock contention.
- Memory consumption.
- Acceptable processing latency.

For records that require additional business updates, ensure idempotency and transaction boundaries cover the relevant operations.

## Optimize GetRecords Polling

Consumers using the `GetRecords` API retrieve records from shard iterators.

Polling too frequently with little or no data wastes requests. Polling too slowly can increase processing latency and consumer lag.

The API supports up to 10 MiB or 10,000 records per call, subject to the applicable API limits and shard read-throughput constraints.

A consumer should:

1. Maintain the current shard iterator.
2. Retrieve records.
3. Process records successfully.
4. Advance its checkpoint after successful processing.
5. Obtain the next iterator.
6. Recover correctly when iterators expire or shards close.

### Tune Polling Behavior

A practical polling strategy should consider:

| Parameter | Optimization goal |
|---|---|
| Poll interval | Avoid unnecessary empty requests while maintaining acceptable latency |
| Records per request | Retrieve enough data to amortize API overhead |
| Processing batch size | Balance database efficiency and processing latency |
| Checkpoint frequency | Reduce recovery work without excessive checkpoint overhead |
| Worker concurrency | Match processing capacity to available shard parallelism |

Avoid tight polling loops that repeatedly call `GetRecords` without respecting throughput constraints.

Use bounded waits and exponential backoff when handling throttling and transient errors.

### Avoid Checkpointing Before Processing

A checkpoint represents the consumer's progress through a shard.

Checkpointing before business processing completes can result in records being skipped after a consumer failure.

The safer sequence is:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant K as Kinesis
    participant D as Database
    participant P as Checkpoint Store

    C->>K: GetRecords
    K-->>C: Records
    C->>D: Process and commit transaction
    D-->>C: Commit successful
    C->>P: Save checkpoint
    P-->>C: Checkpoint saved
```

If the consumer crashes after the database commit but before checkpointing, records may be processed again.

That is why idempotent processing is required.

Checkpointing frequency should be tuned against the acceptable replay window and checkpoint-store overhead.

## Optimize Downstream Processing

The consumer's downstream dependencies frequently become the actual throughput bottleneck.

Typical dependencies include:

- PostgreSQL or MySQL.
- Redis.
- REST APIs.
- gRPC services.
- Search indexes.
- Data warehouses.
- Other message streams.

A consumer that retrieves records faster than downstream systems can process them will accumulate work in memory or increase lag.

### Use Backpressure

Backpressure prevents a consumer from accepting more work than it can safely process.

A production architecture should use bounded queues between record retrieval and business processing.

```mermaid
flowchart LR
    A[Kinesis Consumer] --> B[Bounded Work Queue]
    B --> C[Worker Pool]
    C --> D[Database]
    C --> E[External API]
    D --> F[Processing Metrics]
    E --> F
    F -. Backpressure .-> B
```

When the queue reaches its configured capacity, the consumer should slow down record retrieval or stop accepting additional work until capacity becomes available.

Avoid using unbounded queues to absorb downstream failures. They only defer the problem while increasing memory consumption and recovery time.

### Optimize Database Writes

For PostgreSQL-backed consumers, consider:

- Bulk inserts and updates.
- Appropriate indexes.
- Connection pooling.
- Short transactions.
- Avoiding unnecessary ORM queries.
- Batching related business updates.
- Unique constraints for idempotency.
- Monitoring connection saturation and lock contention.

For Django applications, avoid executing one query per event when a bulk operation or set-based SQL statement is possible.

For FastAPI services, use bounded concurrency and a database connection pool sized for the actual database capacity.

### Isolate Slow Dependencies

A slow external API should not block every consumer worker indefinitely.

Use:

- Connection and read timeouts.
- Bounded concurrency.
- Retry budgets.
- Circuit breakers where appropriate.
- Separate processing pools for independent workloads.
- Durable retry or quarantine mechanisms.

Do not retry permanent business errors indefinitely.

Transient infrastructure failures and invalid business events should have different handling policies.

## Optimize Consumer Parallelism Without Losing Ordering

Kinesis provides ordering within a shard, not across the entire stream.

A consumer can accidentally lose this ordering if it processes records concurrently and allows later records to complete before earlier records.

For example:

```text
Shard 1:
Event A -> 100 ms processing
Event B -> 10 ms processing

Concurrent execution:
Event A starts first
Event B starts second
Event B completes first
Event A completes second
```

If strict ordering is required, process records sequentially within the relevant ordering domain.

If the application can tolerate out-of-order completion, use controlled concurrency and make business operations safe against reordering.

Possible strategies include:

- One sequential worker per shard.
- Partition-aware worker assignment.
- Version numbers on business entities.
- Optimistic concurrency control.
- Sequence-aware downstream updates.
- Idempotent event processing.

Do not increase consumer concurrency without first identifying the ordering guarantees required by the business workflow.

## Handle Retries Without Creating Throughput Collapse

Retries are necessary for transient failures, but uncontrolled retries can amplify an outage.

A consumer that immediately retries failed records can create a retry storm and increase pressure on an already degraded downstream system.

Use bounded exponential backoff with jitter.

```python
import random
import time


def retry_delay(attempt: int) -> float:
    base_delay = min(2 ** attempt, 30)
    return base_delay + random.uniform(0, 1)
```

A production retry policy should define:

- Maximum retry attempts or retry duration.
- Which errors are retryable.
- Maximum backoff duration.
- Whether records are retried in place or through a separate mechanism.
- How poison records are quarantined.
- When a shard checkpoint can advance.
- How operators replay failed records.

For Lambda event source mappings, configure partial batch failure reporting when appropriate. This allows the consumer to report failed records rather than treating every record in a batch as failed.

However, checkpoint and ordering behavior must be considered carefully, especially when processing records concurrently.

Kinesis does not provide a generic built-in dead-letter queue with automatic redrive semantics for arbitrary consumer failures. Implement a durable quarantine mechanism using an appropriate destination such as S3, another stream, or SQS.

## Use Enhanced Fan-Out for Independent Consumers

Enhanced fan-out provides dedicated read throughput for registered consumers.

It is useful when multiple applications independently consume the same stream and shared throughput becomes a bottleneck.

For example:

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Enhanced Fan-Out Consumer A]
    A --> C[Enhanced Fan-Out Consumer B]
    A --> D[Enhanced Fan-Out Consumer C]

    B --> E[Fraud Detection]
    C --> F[Analytics Pipeline]
    D --> G[Notification Service]
```

Each consumer receives dedicated read throughput per shard, rather than competing with other consumers for the shared read capacity.

Advantages:

- Independent consumer throughput.
- Better isolation between applications.
- Push-based record delivery through `SubscribeToShard`.
- Useful for multiple high-throughput consumers.

Limitations:

- Additional cost.
- Consumer registration and lifecycle management.
- Consumer capacity still depends on downstream processing.
- It does not solve hot partition keys or application-level bottlenecks.

Use enhanced fan-out when independent consumer throughput justifies its additional cost.

## Tune Record Size and Serialization

Record size affects both byte throughput and processing efficiency.

Large records consume more throughput per event and increase serialization, network transfer, and memory costs.

Small records reduce payload size but can increase request and processing overhead if published individually.

Choose payload formats based on the workload.

| Format | Advantages | Considerations |
|---|---|---|
| JSON | Human-readable and broadly supported | Larger payloads and parsing overhead |
| MessagePack | Compact binary representation | Requires compatible serialization support |
| Protocol Buffers | Compact, schema-oriented | Requires schema and compatibility management |
| Avro | Compact and suitable for schema evolution | Requires schema management and compatibility policies |

Practical recommendations:

- Avoid embedding large binary files directly in records.
- Store large objects in S3 and publish object references.
- Include event schema versions.
- Avoid repeatedly serializing the same payload.
- Compress only when the reduction in network and storage overhead justifies CPU cost.
- Validate record size before publishing.
- Keep payloads within current Kinesis record-size limits.

For large document or media workloads, use an S3 object reference pattern:

```json
{
  "event_id": "evt-12345",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "document": {
    "bucket": "application-documents",
    "key": "uploads/2026/11/document-123.pdf"
  }
}
```

This keeps the stream focused on event delivery rather than large-object transport.

## Monitor Performance and Throughput

Performance optimization requires visibility into both stream-level and application-level behavior.

CloudWatch provides metrics for stream ingestion, reads, throttling, and consumer lag.

### Important CloudWatch Metrics

| Metric | What it indicates | Operational use |
|---|---|---|
| `IncomingBytes` | Incoming byte volume | Evaluate write throughput |
| `IncomingRecords` | Incoming record count | Evaluate event ingestion rate |
| `PutRecords.Success` | Successful records written through `PutRecords` | Monitor producer success |
| `WriteProvisionedThroughputExceeded` | Write throttling | Identify capacity or partition-key problems |
| `ReadProvisionedThroughputExceeded` | Read throttling | Identify shared read-capacity contention |
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by a `GetRecords` call | Detect consumer lag |
| `GetRecords.Records` | Records retrieved through `GetRecords` | Evaluate read activity |
| `GetRecords.Bytes` | Bytes retrieved through `GetRecords` | Evaluate read throughput |

Metric availability and dimensions vary by API, stream mode, and monitoring configuration. Validate the metrics available for the selected consumer model.

### Monitor Application-Level Metrics

AWS metrics alone do not reveal the complete processing lifecycle.

Publish application metrics such as:

- Producer queue depth.
- Producer batch size.
- Producer request latency.
- Failed and retried records.
- Consumer processing duration.
- Consumer batch size.
- Consumer worker utilization.
- Database write latency.
- External API latency.
- Checkpoint age.
- Quarantined record count.
- End-to-end event processing latency.

A useful end-to-end latency measurement is:

\[
ProcessingLatency = ProcessedAt - EventCreatedAt
\]

Use UTC timestamps and account for clock synchronization when interpreting this metric.

### Establish Performance Alerts

Useful alert conditions include:

| Condition | Potential impact |
|---|---|
| Sustained write throttling | Producers cannot publish at the required rate |
| Sustained read throttling | Consumers cannot retrieve records efficiently |
| Increasing iterator age | Consumer processing is falling behind |
| Growing producer queue | Publishing capacity is insufficient |
| High retry rate | Dependency instability or capacity pressure |
| High database latency | Downstream processing bottleneck |
| High worker utilization | Insufficient processing capacity |
| Increasing quarantine count | Data quality or business-processing failures |

Use sustained thresholds and workload-specific baselines rather than alerting on every short-lived metric fluctuation.

## Capacity Optimization and Cost Control

Throughput optimization should account for the cost of the entire pipeline.

Potential cost drivers include:

- Provisioned shard-hours or on-demand ingestion and retrieval charges.
- Enhanced fan-out consumers.
- Data retention beyond the default period.
- Extended data retention and retrieval.
- PUT payload units where applicable.
- AWS KMS requests for encrypted streams.
- CloudWatch metrics and alarms.
- Consumer compute resources.
- Downstream database and network costs.

### Avoid Overprovisioning

Provisioned capacity should reflect expected peak traffic with reasonable headroom.

Do not size capacity using only average throughput.

Include:

- Peak request rates.
- Batch replay workloads.
- Backfills.
- Traffic bursts.
- Retry amplification.
- Seasonal demand.
- Expected growth.

On-demand mode can reduce manual capacity management, but it should still be evaluated against actual traffic patterns and applicable scaling behavior.

### Optimize Consumer Compute

Consumer compute should scale according to actual processing demand.

For ECS or Kubernetes deployments:

- Scale worker replicas based on consumer lag and processing throughput.
- Use bounded worker concurrency.
- Account for shard ownership and coordination.
- Avoid scaling beyond useful shard-level parallelism.
- Ensure database connection limits are respected.

For Lambda event source mappings:

- Tune batch size and batching window.
- Configure retry and partial batch failure behavior.
- Monitor iterator age.
- Evaluate parallelization settings against ordering requirements.
- Account for Lambda concurrency and downstream capacity.

Autoscaling should not use CPU utilization as its only signal. A consumer may be blocked on database connections or external API calls while CPU remains low.

## Performance Troubleshooting

Use a structured approach to identify the bottleneck before changing capacity.

| Symptom | Likely cause | Recommended investigation |
|---|---|---|
| Producer write throttling | Insufficient shard capacity or hot keys | Inspect throttling metrics and key distribution |
| Low aggregate throughput but one hot shard | Partition-key skew | Analyze traffic by key and shard |
| Increasing iterator age | Consumer processing slower than ingestion | Inspect processing duration and worker utilization |
| Read throttling with multiple consumers | Shared read-throughput contention | Evaluate enhanced fan-out |
| High producer latency | Network delays, retries, or oversized batches | Inspect request latency and retry metrics |
| High consumer CPU | Expensive serialization or business logic | Profile processing code |
| Low consumer CPU but increasing lag | I/O-bound processing or blocked dependencies | Inspect database and API latency |
| High database connection usage | Excessive worker concurrency | Tune connection pooling and worker limits |
| Repeated record processing | Checkpoint or retry behavior | Verify idempotency and checkpoint sequencing |
| Memory growth in consumers | Unbounded queues or large batches | Bound buffers and reduce batch sizes |

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Throughput Degradation] --> B{Producer Throttling?}
    B -->|Yes| C[Inspect Shard Capacity and Partition Keys]
    B -->|No| D{Consumer Lag Increasing?}

    C --> E[Adjust Key Distribution or Capacity]
    D -->|Yes| F[Inspect Consumer and Downstream Processing]
    D -->|No| G[Inspect Request Latency and Traffic Patterns]

    F --> H{Downstream Bottleneck?}
    H -->|Yes| I[Optimize Database or External Dependencies]
    H -->|No| J[Review Polling, Checkpoints and Concurrency]

    E --> K[Validate Throughput and Error Rates]
    I --> K
    J --> K
    G --> K
```

### Practical Optimization Sequence

When investigating a production throughput problem:

1. Establish the expected ingestion rate in records/sec and bytes/sec.
2. Identify whether write throttling, read throttling, or consumer lag is occurring.
3. Inspect partition-key distribution and shard-level traffic.
4. Measure producer batching, request latency, and retry behavior.
5. Measure consumer processing time and effective records/sec.
6. Inspect downstream database and API performance.
7. Change one major capacity or concurrency variable at a time.
8. Validate throughput, latency, error rates, and cost after each change.

Avoid increasing shard count or worker replicas before identifying the actual bottleneck.

## Production Performance Checklist

### Producers

- [ ] Use `PutRecords` batching for high-volume ingestion.
- [ ] Bound batch size by record count and payload bytes.
- [ ] Configure a maximum batch age.
- [ ] Use bounded concurrency and producer queues.
- [ ] Retry only failed records when the API provides per-record results.
- [ ] Apply exponential backoff with jitter.
- [ ] Track ambiguous publish outcomes and use stable event IDs.
- [ ] Monitor producer latency, failures, and queue depth.

### Stream Capacity

- [ ] Select provisioned or on-demand mode based on workload characteristics.
- [ ] Calculate capacity using both records/sec and bytes/sec.
- [ ] Include peak traffic and replay workloads.
- [ ] Monitor throttling and shard-level traffic.
- [ ] Review hot partition keys.
- [ ] Evaluate enhanced fan-out when shared read capacity is insufficient.

### Consumers

- [ ] Use bounded processing queues.
- [ ] Match concurrency to shard count and ordering requirements.
- [ ] Batch downstream writes where appropriate.
- [ ] Checkpoint only after successful processing.
- [ ] Implement idempotent business operations.
- [ ] Handle shard lifecycle changes and recovery.
- [ ] Apply bounded retries and quarantine poison records.
- [ ] Monitor iterator age and processing latency.

### Operations

- [ ] Monitor stream and application-level metrics.
- [ ] Alert on sustained throttling and consumer lag.
- [ ] Load-test realistic traffic distributions.
- [ ] Validate downstream capacity before increasing consumer concurrency.
- [ ] Review enhanced fan-out and retention costs.
- [ ] Test replay, recovery, and failure scenarios.
- [ ] Document capacity assumptions and operational runbooks.

## Key Takeaways

- Kinesis throughput depends on both record rate and byte volume; capacity planning must account for both.
- Producer batching, bounded concurrency, and selective retries improve ingestion efficiency without creating uncontrolled memory or request pressure.
- Partition-key skew can create hot shards even when aggregate stream capacity appears sufficient.
- Consumer throughput depends on shard parallelism, processing efficiency, checkpointing, and downstream service capacity.
- Monitor throttling, iterator age, application latency, and cost together; optimize the actual bottleneck rather than blindly increasing shards or workers.