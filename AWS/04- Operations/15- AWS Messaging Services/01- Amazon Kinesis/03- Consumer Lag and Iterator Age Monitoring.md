# 03- Consumer Lag and Iterator Age Monitoring

## Overview

Consumer lag is one of the most important operational signals in Amazon Kinesis Data Streams. It indicates how far behind a consumer is relative to the records being produced into a stream.

A stream can accept records successfully while consumers process them too slowly. This creates a growing backlog, increases event processing latency, and can eventually cause records to expire before they are consumed.

Kinesis exposes `GetRecords.IteratorAgeMilliseconds` to help monitor consumer progress. For Lambda event source mappings, the corresponding Lambda `IteratorAge` metric provides visibility into the age of records delivered to the function.

Monitoring iterator age alone is not sufficient. Production systems should correlate it with ingestion throughput, consumer processing rate, checkpoint progress, worker health, and downstream dependency latency.

This document covers:

- Consumer lag and iterator age semantics.
- How Kinesis consumers advance through shards.
- CloudWatch metrics and alarm strategies.
- Diagnosing and resolving growing consumer lag.
- Consumer scaling and throughput optimization.
- Python, KCL, and Lambda monitoring considerations.
- Retention, recovery, and production reliability.

## Understanding Consumer Lag

### What Is Consumer Lag?

Consumer lag is the difference between the latest records available in a stream and the records a consumer has successfully processed.

Consider an order-processing pipeline:

1. An order service publishes 10,000 events per minute.
2. Kinesis accepts the records.
3. A consumer processes 7,000 events per minute.
4. The remaining workload accumulates.
5. Processing latency increases as the consumer falls behind.

The consumer is healthy from an infrastructure perspective if it continues running, but it is not keeping up with incoming traffic.

Consumer lag can be expressed conceptually as:

\[
\text{Lag} = \text{Available Work} - \text{Processed Work}
\]

For a time-oriented view:

\[
\text{Consumer Lag Time}
=
\text{Latest Available Event Time}
-
\text{Latest Successfully Processed Event Time}
\]

This conceptual measure is not identical to every AWS iterator-age metric. Actual measurements depend on the consumer implementation and the point at which progress is observed.

### Why Consumer Lag Matters

High consumer lag can cause:

- Delayed order processing.
- Stale analytics and reporting data.
- Delayed synchronization between microservices.
- Increased event processing latency.
- Expiration of unprocessed records.
- Increased recovery time after consumer failures.
- Delayed downstream notifications and workflows.

For systems with strict processing SLAs, consumer lag should be treated as an operational reliability metric rather than merely a performance metric.

### Consumer Lag vs Iterator Age

These terms are related but should not be treated as interchangeable.

| Concept | Meaning |
|---|---|
| Consumer lag | General measure of how far processing has fallen behind ingestion |
| Iterator age | Age of the last record returned by a `GetRecords` operation |
| Processing latency | Time required to process a record after retrieval |
| Checkpoint lag | Difference between the consumer's latest successfully checkpointed position and the available stream position |
| End-to-end latency | Time between event creation and successful business processing |

Iterator age is a useful indicator of consumer progress, but it does not independently prove that every retrieved record has been processed successfully.

## Understanding GetRecords.IteratorAgeMilliseconds

### What Is Iterator Age?

`GetRecords.IteratorAgeMilliseconds` is a CloudWatch metric in the `AWS/Kinesis` namespace.

It measures the age, in milliseconds, of the last record returned by a `GetRecords` operation relative to the time the operation is performed.

For example:

- A record is published at 10:00:00.
- A consumer retrieves it at 10:00:05.
- The reported age is approximately 5,000 milliseconds.

A low iterator age generally indicates that the consumer is reading relatively recent records.

A continuously increasing iterator age indicates that the consumer may be falling behind.

### How Iterator Age Is Calculated

The age is derived from the approximate arrival timestamp associated with the record returned by the `GetRecords` operation.

Conceptually:

\[
\text{Iterator Age (ms)}
=
(\text{Current Time} - \text{Approximate Arrival Time}) \times 1000
\]

The metric is not a direct measurement of:

- Time spent executing application code.
- Time spent waiting for a database transaction.
- Time since the last successful business operation.
- Exact number of unprocessed records.

It measures the age of the last record returned by the read operation.

### Iterator Age Lifecycle

```mermaid
sequenceDiagram
    participant P as Producer
    participant K as Kinesis Stream
    participant C as Consumer
    participant CW as CloudWatch

    P->>K: Publish records
    Note over K: Records enter shard
    C->>K: GetShardIterator
    K-->>C: Shard iterator
    C->>K: GetRecords
    K-->>C: Records and timestamps
    C->>C: Process records
    C->>CW: Emit application metrics
    K->>CW: Publish iterator age metric
    Note over CW: Monitor consumer progress
```

The application processing stage occurs after records are retrieved. Consequently, a consumer may retrieve records quickly but spend substantial time processing them afterward.

This is why iterator age should be combined with application processing metrics.

### Important Metric Behavior

| Behavior | Operational Meaning |
|---|---|
| Iterator age remains low | Consumer is generally reading recent records |
| Iterator age increases steadily | Consumer may be falling behind |
| Iterator age spikes and recovers | Temporary traffic burst or processing delay may have occurred |
| Iterator age remains high | Persistent consumer capacity or dependency problem |
| Iterator age is missing | No applicable metric data, no recent activity, or metric visibility/configuration issue |

Do not automatically interpret missing data as a healthy consumer. Evaluate it against expected traffic and consumer activity.

## Shard-Level Consumer Lag

### Why Shard-Level Monitoring Matters

Kinesis distributes records across shards using partition keys.

Each shard has its own ordered sequence of records. Consumers read records independently from each shard.

A consumer can therefore experience uneven lag:

- One shard may receive substantially more traffic.
- Another shard may remain nearly idle.
- One partition key may create a hot shard.
- A consumer may process some shards faster than others.

A stream-level aggregate can hide these problems.

### Shard-Level Processing Model

```mermaid
flowchart TD
    A[Producer] --> B[Kinesis Stream]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]

    C --> F[Consumer Worker 1]
    D --> G[Consumer Worker 2]
    E --> H[Consumer Worker 3]

    F --> I[Processing Metrics]
    G --> I
    H --> I

    I --> J[Monitoring Dashboard]
```

Monitor individual shard traffic and processing progress where the consumer architecture exposes that information.

Useful signals include:

- Incoming records per shard.
- Incoming bytes per shard.
- Iterator age per shard, where available.
- Processing latency per shard.
- Checkpoint progress per shard.
- Lease ownership and reassignment for KCL consumers.

### Hot Shard Detection

A hot shard occurs when traffic is disproportionately concentrated on one shard.

For example:

| Shard | Incoming Records/s | Consumer Processing Records/s |
|---|---:|---:|
| Shard 1 | 900 | 850 |
| Shard 2 | 150 | 160 |
| Shard 3 | 120 | 125 |

Shard 1 is receiving significantly more traffic than the others.

Even if total stream capacity appears sufficient, the hot shard can become a bottleneck.

Common causes include:

- Constant partition keys.
- Low-cardinality partition keys.
- A small number of high-volume tenants.
- Uneven event distribution.
- Poor partition key design.

Recommended actions:

- Review partition key selection.
- Inspect per-shard traffic.
- Distribute workload more evenly.
- Evaluate partition key strategies based on ordering requirements.
- Consider capacity changes when appropriate.

Changing partition key design can affect ordering guarantees. Validate application requirements before modifying it.

## Causes of Increasing Consumer Lag

### Producer Throughput Exceeds Consumer Throughput

The most common cause is a consumer processing records more slowly than producers publish them.

Let:

- \(P\) = Producer records per second.
- \(C\) = Consumer processing records per second.

Then the approximate backlog growth rate is:

\[
\text{Backlog Growth Rate} = P - C
\]

When:

\[
P > C
\]

the backlog increases.

When:

\[
P = C
\]

the consumer is approximately keeping up with ingestion.

When:

\[
P < C
\]

the consumer can potentially reduce an existing backlog.

For example:

| Metric | Value |
|---|---:|
| Producer throughput | 1,000 records/s |
| Consumer throughput | 700 records/s |
| Backlog growth | 300 records/s |

After ten minutes, the approximate accumulated backlog is:

\[
300 \times 600 = 180,000 \text{ records}
\]

This simplified model assumes a stable workload and processing rate.

### Slow Downstream Dependencies

Consumers frequently call external systems or databases.

A typical processing path may be:

```text
Kinesis
   |
   v
Consumer Worker
   |
   v
Event Validation
   |
   v
PostgreSQL Transaction
   |
   v
Internal REST API
   |
   v
Checkpoint
```

If PostgreSQL query latency increases or an internal API becomes unavailable, consumer throughput decreases.

Monitor:

- Database query latency.
- Database connection pool utilization.
- Lock contention.
- API response latency.
- HTTP error rates.
- Connection timeouts.
- Retry counts.
- Worker CPU and memory.

Do not assume Kinesis itself is responsible for every iterator-age increase.

### Insufficient Consumer Concurrency

A consumer may not have enough processing capacity to handle incoming records.

Common causes:

- Too few workers.
- Sequential processing of independent records.
- Large batch processing time.
- CPU-intensive operations.
- Blocking network calls.
- Inefficient database queries.
- Limited connection pools.

Increase concurrency only after identifying the actual bottleneck.

### Read Throughput Limitations

For shared-throughput `GetRecords` consumers, a shard supports up to 2 MB/s of read throughput shared across consumers.

Multiple consumers can compete for this capacity.

Monitor `ReadProvisionedThroughputExceeded` and consumer read behavior.

If independent consumers require predictable read throughput, evaluate enhanced fan-out.

### Consumer Worker Failures

Consumer failures can stop or slow processing.

Examples:

- Container crashes.
- Lambda execution errors.
- Kubernetes pod restarts.
- KCL lease loss.
- Checkpoint failures.
- Invalid records repeatedly failing processing.
- Unavailable downstream services.

Monitor worker availability together with processing progress.

A running worker is not necessarily a progressing worker.

### Excessive Retry Behavior

Retries can improve reliability, but poorly designed retry policies can increase lag.

For example:

1. A consumer receives a record.
2. PostgreSQL is temporarily unavailable.
3. The consumer retries immediately.
4. Repeated failures consume worker capacity.
5. Other records wait longer.
6. Iterator age increases.

Use bounded retries, exponential backoff, jitter, and explicit failure handling.

## Monitoring with CloudWatch

### Important Kinesis Metrics

The following metrics are useful when investigating consumer lag.

| Metric | Purpose | Recommended Statistic |
|---|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by `GetRecords` | Maximum |
| `OutgoingRecords` | Number of records retrieved | Sum |
| `OutgoingBytes` | Bytes retrieved by consumers | Sum |
| `ReadProvisionedThroughputExceeded` | Read throughput exceeded | Sum |
| `IncomingRecords` | Number of records ingested | Sum |
| `IncomingBytes` | Bytes ingested | Sum |

Metric dimensions depend on the operation and available CloudWatch metric series. Verify the dimensions exposed for the stream before configuring dashboards or alarms.

### Inspect Available Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --region ap-south-1
```

Inspect all Kinesis metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --region ap-south-1
```

### Query Iterator Age

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Maximum Average \
  --region ap-south-1
```

Use `Maximum` to identify the worst observed iterator age during each period.

`Average` can help identify sustained trends but may hide short-lived spikes.

### Query Incoming and Outgoing Records

Incoming records:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name IncomingRecords \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Outgoing records:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name OutgoingRecords \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Compare incoming and outgoing throughput over equivalent periods.

However, `OutgoingRecords` measures records retrieved, not records successfully processed by application code. Instrument processing completion separately.

### Query Read Throttling

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name ReadProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

A sustained increase indicates read capacity pressure and should be investigated alongside consumer architecture and read patterns.

## CloudWatch Alarm Configuration

### Iterator Age Alarm

A basic alarm can detect sustained iterator age.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-high-iterator-age \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 60000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

This example alerts when iterator age exceeds 60 seconds in at least two of three five-minute evaluation periods.

The threshold is illustrative. Set it according to the application's processing SLA and normal traffic characteristics.

### Read Throttling Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-read-throttling \
  --namespace AWS/Kinesis \
  --metric-name ReadProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

### Alarm Threshold Design

Avoid using the same iterator-age threshold for every application.

Consider:

| Workload | Monitoring Priority |
|---|---|
| Payment processing | Strict processing latency and recovery objectives |
| Order processing | Business event completion SLA |
| Analytics ingestion | Acceptable data freshness |
| Audit event processing | Retention and completeness |
| Notification processing | Delivery latency and retry behavior |

For a payment event pipeline, a few minutes of lag may be unacceptable. For an analytics pipeline, a longer delay may be operationally acceptable.

### Missing Data Handling

`notBreaching` is appropriate for some metrics when missing data should not trigger an alarm.

However, it can hide a consumer that has stopped reporting metrics.

For critical consumers, add independent health signals:

- Worker heartbeat.
- Lambda invocation activity.
- Checkpoint progress.
- Application processing count.
- Expected traffic versus observed traffic.

A consumer can stop entirely without generating a high iterator-age datapoint.

## Lambda Consumer Lag Monitoring

### Lambda IteratorAge

When Lambda consumes Kinesis records through an event source mapping, monitor the Lambda `IteratorAge` metric.

It measures the age of the last record in the stream batch when the event source mapping sends the batch to the function.

This metric helps identify delays between stream ingestion and Lambda invocation.

It is distinct from `AWS/Kinesis` `GetRecords.IteratorAgeMilliseconds`.

### Important Lambda Metrics

| Metric | Purpose |
|---|---|
| `IteratorAge` | Age of records delivered to the function |
| `Errors` | Function invocation failures |
| `Throttles` | Lambda throttling |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Concurrent function executions |
| `Invocations` | Number of function invocations |
| `DeadLetterErrors` | Failures delivering discarded records to a configured destination, where applicable |

Use these metrics together.

For example:

- Increasing `IteratorAge` and increasing `Duration` may indicate slow processing.
- Increasing `IteratorAge` and `Throttles` may indicate insufficient Lambda concurrency.
- Increasing `Errors` may indicate application or downstream failures.
- Increasing `IteratorAge` without corresponding function activity may indicate event source mapping or polling problems.

### Inspect Lambda Event Source Mapping

```bash
aws lambda list-event-source-mappings \
  --function-name order-consumer \
  --region ap-south-1
```

Inspect a specific mapping:

```bash
aws lambda get-event-source-mapping \
  --uuid 12345678-1234-1234-1234-123456789012 \
  --region ap-south-1
```

Important configuration properties include:

- `BatchSize`.
- `MaximumBatchingWindowInSeconds`.
- `ParallelizationFactor`.
- `MaximumRetryAttempts`.
- `MaximumRecordAgeInSeconds`.
- `BisectBatchOnFunctionError`.
- `FunctionResponseTypes`.
- `DestinationConfig`.

### Partial Batch Failure Handling

A failed Lambda invocation can cause records in a batch to be retried.

Enable `ReportBatchItemFailures` when the application needs to report individual failed records.

Example:

```python
def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        sequence_number = record["kinesis"]["sequenceNumber"]

        try:
            process_kinesis_record(record)

        except Exception:
            failures.append(
                {
                    "itemIdentifier": sequence_number,
                }
            )

    return {
        "batchItemFailures": failures,
    }
```

Configure the event source mapping to use the `ReportBatchItemFailures` response type.

For ordered processing, handle failures carefully. Kinesis event source mappings use sequence numbers to determine retry positions. Reporting failures incorrectly can cause repeated processing or advancement past work that has not completed.

Monitor partial batch failures separately from invocation-level errors.

## KCL Consumer Lag Monitoring

The Kinesis Client Library manages shard processing and coordination for distributed consumers.

KCL uses a DynamoDB lease table to coordinate which worker processes each shard.

### Important KCL Signals

| Signal | Why It Matters |
|---|---|
| Lease ownership | Identifies which worker owns a shard |
| Lease reassignment | Indicates worker failures or rebalancing |
| Checkpoint progress | Shows whether processing advances |
| Worker availability | Identifies unavailable consumers |
| Processing latency | Reveals slow record handling |
| DynamoDB throttling | Can disrupt coordination |
| Shard processing rate | Reveals uneven throughput |

### Checkpoint Stagnation

A checkpoint that does not advance can indicate:

- A worker is stuck.
- Processing repeatedly fails.
- A downstream dependency is unavailable.
- Lease ownership is unstable.
- Checkpoint writes are failing.

Monitor the time since the latest successful checkpoint.

Do not checkpoint records before their corresponding business operations complete successfully.

### KCL Scaling Considerations

Adding workers does not always increase processing throughput.

Consider:

- Number of active shards.
- Number of available workers.
- Lease distribution.
- Processing time per record.
- Downstream capacity.
- Checkpoint overhead.
- DynamoDB coordination capacity.

A worker fleet with many idle workers may not improve throughput if the bottleneck is a single hot shard or a slow database.

## Custom Consumer Monitoring with Python

### Track Processing Latency

Application instrumentation should measure processing time independently of iterator age.

```python
import logging
import time

from prometheus_client import Counter, Histogram

logger = logging.getLogger(__name__)

processed_records = Counter(
    "kinesis_processed_records_total",
    "Successfully processed Kinesis records",
)

failed_records = Counter(
    "kinesis_failed_records_total",
    "Failed Kinesis record processing attempts",
)

processing_latency = Histogram(
    "kinesis_processing_latency_seconds",
    "Time spent processing Kinesis records",
)


def process_record_with_metrics(record: dict) -> None:
    started_at = time.perf_counter()

    try:
        process_business_event(record)

        processed_records.inc()

    except Exception:
        failed_records.inc()

        logger.exception(
            "Kinesis record processing failed",
            extra={
                "event_id": record.get("event_id"),
            },
        )

        raise

    finally:
        processing_latency.observe(
            time.perf_counter() - started_at
        )
```

Use the application event ID in structured logs, not as a Prometheus label.

### Track Consumer Progress

A custom consumer should expose progress information such as:

- Last retrieved sequence number.
- Last successfully processed sequence number.
- Last successful processing timestamp.
- Last successful checkpoint timestamp.
- Number of records awaiting processing.
- Processing failures.

For consumers using asynchronous processing, distinguish between records retrieved and records completed.

A consumer may retrieve a batch, queue the records locally, and then process them asynchronously. In that design, retrieval progress alone can substantially overstate actual processing progress.

### Calculate Application-Level Event Age

If events contain an `occurred_at` timestamp, calculate event age when processing completes.

```python
from datetime import datetime, timezone


def calculate_event_age_seconds(event: dict) -> float:
    occurred_at = datetime.fromisoformat(
        event["occurred_at"].replace("Z", "+00:00")
    )

    now = datetime.now(timezone.utc)

    return max(
        0.0,
        (now - occurred_at).total_seconds(),
    )
```

This provides an application-level measure of event age.

Use UTC timestamps and account for clock synchronization. Event creation time may differ from Kinesis arrival time, so this metric includes producer-side delay as well.

## Reducing Consumer Lag

### Increase Consumer Processing Throughput

Improve throughput by identifying and removing bottlenecks.

Possible optimizations:

- Increase worker concurrency.
- Process records in batches.
- Reduce database round trips.
- Use bulk inserts or updates.
- Optimize database indexes.
- Reuse HTTP connections.
- Avoid unnecessary synchronous network calls.
- Move CPU-intensive work to appropriate worker pools.
- Reduce excessive serialization and deserialization.

Do not increase concurrency without checking downstream capacity.

### Optimize Database Writes

A consumer that writes one database transaction per record may become inefficient under high throughput.

Consider batching independent operations.

For PostgreSQL:

```python
from django.db import transaction


def persist_events(events: list[dict]) -> None:
    with transaction.atomic():
        Event.objects.bulk_create(
            [
                Event(
                    event_id=event["event_id"],
                    event_type=event["event_type"],
                    payload=event["data"],
                )
                for event in events
            ],
            ignore_conflicts=True,
        )
```

This example uses Django ORM bulk insertion and assumes `event_id` has an appropriate database uniqueness constraint.

Important considerations:

- Choose batch sizes based on transaction duration and database capacity.
- Handle invalid records separately.
- Ensure duplicate handling is intentional.
- Do not checkpoint a batch until its required database work commits.
- Consider transaction lock contention and connection pool utilization.

### Use Enhanced Fan-Out

Enhanced fan-out provides dedicated read throughput for registered consumers.

It is useful when:

- Multiple independent applications consume the same stream.
- Shared read throughput causes contention.
- Consumers need predictable read capacity.
- Consumer isolation is important.

It does not automatically improve application processing speed. Slow database operations or inefficient code can still cause consumer lag.

### Tune Batch Processing

Batch size affects:

- Network overhead.
- Processing throughput.
- Memory consumption.
- Retry behavior.
- Processing latency.
- Failure isolation.

Larger batches can improve throughput but increase memory requirements and the amount of work associated with a failed batch.

Choose batch sizes based on workload characteristics and processing SLA.

### Avoid Unbounded Concurrency

Excessive concurrency can cause:

- Database connection exhaustion.
- API rate-limit violations.
- CPU saturation.
- Memory pressure.
- Increased retry volume.
- More difficult ordering guarantees.

Use bounded worker pools, connection pool limits, and backpressure.

## Consumer Lag and Stream Retention

### Why Retention Matters

Kinesis retains records for a configurable period.

The default retention period is 24 hours. Retention can be increased, subject to service limits and applicable configuration.

If a consumer remains behind longer than the retention period, records can expire before the consumer processes them.

This creates a data recovery problem.

For example:

- Records are retained for 24 hours.
- A consumer remains unavailable for 30 hours.
- Older records may expire before the consumer recovers.
- The consumer cannot replay expired records from the stream.

Retention should be aligned with:

- Maximum expected outage duration.
- Recovery time objective.
- Consumer lag tolerance.
- Replay requirements.
- Operational response time.

### Monitor Retention Risk

Track:

- Maximum iterator age.
- Consumer downtime.
- Oldest unprocessed event age.
- Checkpoint stagnation.
- Remaining retention headroom.

A conceptual retention safety margin is:

\[
\text{Retention Headroom}
=
\text{Retention Period}
-
\text{Consumer Lag}
\]

This is a simplified operational indicator, not an exact prediction of record expiration for every shard and consumer implementation.

Alert well before the headroom becomes critical.

### Recovery Strategy

When consumers fall behind:

1. Identify the affected shards or consumer applications.
2. Determine whether records are still within retention.
3. Restore consumer availability.
4. Increase processing capacity where safe.
5. Monitor iterator age and processing throughput.
6. Verify business-level completion.
7. Investigate whether any records expired.
8. Replay missing events from an independent durable archive if available.

Increasing retention provides more recovery time but increases storage cost.

For long-term replay and audit requirements, consider independent archival storage such as Amazon S3.

## Production Dashboard Design

A useful consumer-lag dashboard should combine stream-level and application-level signals.

| Dashboard Section | Metrics |
|---|---|
| Stream ingestion | `IncomingRecords`, `IncomingBytes` |
| Consumer retrieval | `OutgoingRecords`, `OutgoingBytes` |
| Iterator age | `GetRecords.IteratorAgeMilliseconds` |
| Read capacity | `ReadProvisionedThroughputExceeded` |
| Application processing | Processed records, failed records, processing latency |
| Checkpointing | Last checkpoint time, checkpoint failures |
| Worker health | Worker count, restarts, CPU, memory |
| Downstream dependencies | Database latency, API errors, connection pool utilization |
| Business processing | Completed events, pending events, end-to-end latency |
| Retention risk | Oldest unprocessed event age, retention headroom |

### Recommended Dashboard Panels

**Consumer lag**

- Maximum iterator age.
- Average iterator age.
- Iterator age trend by shard, where available.

**Processing throughput**

- Incoming records per second.
- Retrieved records per second.
- Successfully processed records per second.

**Consumer health**

- Worker availability.
- Checkpoint progress.
- Processing errors.
- Retry volume.

**Downstream health**

- Database query latency.
- Database connection utilization.
- API response latency.
- Dependency failure rates.

A dashboard should make it possible to determine whether lag originates from Kinesis read capacity, consumer execution, or downstream dependencies.

## Production Troubleshooting Workflow

### Scenario: Iterator Age Is Increasing

```mermaid
flowchart TD
    A[Iterator Age Increasing] --> B{Consumer Running?}
    B -->|No| C[Restore Consumer Availability]
    B -->|Yes| D{Read Throttling?}
    D -->|Yes| E[Investigate Read Capacity]
    D -->|No| F{Processing Latency High?}
    F -->|Yes| G[Investigate Application and Dependencies]
    F -->|No| H{Checkpoint Progressing?}
    H -->|No| I[Investigate Worker and Checkpoint State]
    H -->|Yes| J[Inspect Shard Distribution and Traffic]
    C --> K[Verify Lag Recovery]
    E --> K
    G --> K
    I --> K
    J --> K
```

### Investigation Checklist

**Stream health**
- Is the stream active?
- Has ingestion increased unexpectedly?
- Is traffic concentrated on specific shards?
- Is read throttling occurring?

**Consumer health**
- Are workers running?
- Are Lambda invocations succeeding?
- Are KCL leases assigned correctly?
- Are checkpoints advancing?
- Are containers restarting?

**Application health**
- Are processing exceptions increasing?
- Is database latency elevated?
- Are downstream APIs unavailable?
- Are retry attempts consuming worker capacity?
- Is local queue or memory utilization increasing?

**Recovery**
- Is the consumer still within the retention window?
- Can processing capacity be increased safely?
- Are failed records recoverable?
- Is replay required?
- Have business-level completion metrics recovered?

### Scenario: Iterator Age Is Low but Business Processing Is Delayed

This situation can occur when records are retrieved quickly but processed slowly afterward.

For example:

1. The consumer retrieves 1,000 records.
2. The records enter an internal worker queue.
3. The consumer continues polling Kinesis.
4. The internal queue grows.
5. Database processing falls behind.

Iterator age may remain relatively low because retrieval is keeping pace with ingestion.

The solution is to monitor:

- Internal queue depth.
- Processing completion rate.
- Oldest pending record age.
- Worker utilization.
- Database latency.
- Business completion latency.

Do not use iterator age as the only consumer health signal.

## Common Mistakes and Pitfalls

| Mistake | Impact | Better Approach |
|---|---|---|
| Treating iterator age as exact business processing lag | Hides failures after retrieval | Track successful processing timestamps |
| Monitoring only stream-level metrics | Hides individual shard bottlenecks | Monitor shard-level behavior where available |
| Ignoring downstream dependencies | Misdiagnoses application bottlenecks as Kinesis problems | Correlate database and API metrics |
| Scaling consumers blindly | Can overload downstream systems | Identify the bottleneck before scaling |
| Ignoring checkpoint progress | Can hide stalled processing | Monitor checkpoint age and failures |
| Treating missing iterator-age data as healthy | Can hide inactive consumers | Monitor heartbeats and expected activity |
| Increasing retention without a recovery plan | Delays rather than solves data-loss risk | Define recovery and archival strategies |
| Using average iterator age only | Hides severe lag spikes | Monitor maximum and trend |
| Ignoring internal worker queues | Retrieval appears healthy while processing falls behind | Monitor pending work and oldest queue age |
| Retrying records indefinitely | Consumes capacity and increases lag | Use bounded retries and failure handling |

## Key Takeaways

- `GetRecords.IteratorAgeMilliseconds` measures the age of the last record returned by a `GetRecords` operation, not complete business processing latency.
- Increasing iterator age usually indicates that consumer progress is falling behind, but the root cause may be read capacity, application processing, or downstream dependencies.
- Monitor shard distribution, processing throughput, checkpoint progress, and internal queue depth alongside iterator age.
- Scale consumers only after identifying the bottleneck and validating downstream capacity.
- Align stream retention with outage recovery requirements and maintain an independent replay strategy for critical events.