# 02- Producer and Consumer Monitoring

## Overview

Amazon Kinesis Data Streams monitoring must cover the complete data pipeline: producers writing records, stream capacity accepting writes, consumers reading records, and downstream systems processing events.

Monitoring only stream-level metrics is insufficient. A stream can accept records successfully while consumers fall behind, individual records fail during batch processing, or downstream database operations remain incomplete.

A production monitoring strategy should answer four questions:

- Are producers publishing records successfully and at the expected rate?
- Is the stream accepting writes without throttling or capacity exhaustion?
- Are consumers reading records at an acceptable rate and maintaining low lag?
- Are records being processed and committed successfully by downstream applications?

This document focuses on producer and consumer observability, operational metrics, application instrumentation, alerting, and troubleshooting.

## Producer Monitoring

### Producer Monitoring Architecture

A Kinesis producer publishes records using operations such as `PutRecord` and `PutRecords`. Producers may run inside Django or FastAPI applications, background workers, scheduled jobs, or independent microservices.

Producer monitoring should distinguish between application-level publishing behavior and Kinesis service-level metrics.

```mermaid
flowchart TD
    A[Backend Application] --> B[Producer Service]
    B --> C[Partition Key Selection]
    C --> D[Kinesis Data Streams]
    D --> E[CloudWatch Metrics]

    B --> F[Application Metrics]
    B --> G[Structured Logs]
    B --> H[Retry and Error Tracking]

    E --> I[Monitoring Dashboard]
    F --> I
    G --> J[Centralized Logging]
    H --> I
```

The producer should expose metrics that describe its own behavior, while CloudWatch provides service-side visibility into stream ingestion.

### Producer Metrics

Important producer metrics include:

| Metric | Source | Purpose |
|---|---|---|
| `IncomingRecords` | CloudWatch | Number of records successfully ingested into the stream |
| `IncomingBytes` | CloudWatch | Total bytes ingested |
| `PutRecord.Success` | CloudWatch | Successful `PutRecord` operations |
| `PutRecords.Success` | CloudWatch | Successful `PutRecords` operations |
| `PutRecords.FailedRecords` | CloudWatch | Records that failed during batch publishing |
| `PutRecords.ThrottledRecords` | CloudWatch | Records throttled during batch publishing |
| `WriteProvisionedThroughputExceeded` | CloudWatch | Write requests rejected because provisioned throughput was exceeded |

Metric availability and dimensions depend on the operation and stream configuration. Inspect the actual metric series in CloudWatch rather than assuming every metric has identical dimensions.

Application-level metrics should complement these service metrics:

| Application Metric | Description |
|---|---|
| `producer_publish_attempts_total` | Number of attempted publish operations |
| `producer_publish_success_total` | Number of successfully acknowledged records |
| `producer_publish_failures_total` | Number of failed publish operations |
| `producer_publish_latency_seconds` | Time spent publishing records |
| `producer_retry_total` | Number of retry attempts |
| `producer_batch_size` | Number of records in each batch |
| `producer_record_size_bytes` | Size distribution of published records |
| `producer_outbox_pending_records` | Number of events waiting in an application outbox |

Use low-cardinality metric labels. Avoid labels containing event IDs, user IDs, request IDs, or arbitrary partition keys.

### Monitoring PutRecord

`PutRecord` publishes one record per API request.

Monitor:

- Request success and failure rates.
- Request latency.
- Throttling exceptions.
- Retry attempts.
- Record size.
- Partition key distribution.

A successful API response means Kinesis accepted the record. It does not mean that downstream consumers processed the record.

Example using Boto3:

```python
import logging
import time

import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
    config=Config(
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        },
        connect_timeout=3,
        read_timeout=10,
    ),
)


def publish_event(
    stream_name: str,
    partition_key: str,
    payload: bytes,
) -> dict:
    started_at = time.perf_counter()

    try:
        response = kinesis.put_record(
            StreamName=stream_name,
            Data=payload,
            PartitionKey=partition_key,
        )

        latency = time.perf_counter() - started_at

        logger.info(
            "Kinesis record published",
            extra={
                "stream_name": stream_name,
                "shard_id": response["ShardId"],
                "sequence_number": response["SequenceNumber"],
                "publish_latency_seconds": latency,
            },
        )

        return response

    except (ClientError, BotoCoreError):
        logger.exception(
            "Kinesis record publishing failed",
            extra={"stream_name": stream_name},
        )
        raise
```

In production, record latency and outcome metrics through the application's metrics backend. Avoid logging complete event payloads because they may contain sensitive information.

### Monitoring PutRecords

`PutRecords` publishes multiple records in a single API request.

Batch publishing reduces request overhead and improves producer efficiency. However, the API can partially succeed.

A successful HTTP response does not guarantee that every record in the batch was accepted.

The response contains:

- `Records`: Individual record results.
- `FailedRecordCount`: Number of records that failed.
- `SequenceNumber`: Sequence number for successful records.
- `ShardId`: Destination shard for successful records.
- `ErrorCode` and `ErrorMessage`: Failure information for individual records.

Example:

```python
def publish_batch(stream_name: str, records: list[dict]) -> dict:
    if not records:
        return {
            "successful_records": 0,
            "failed_records": 0,
        }

    response = kinesis.put_records(
        StreamName=stream_name,
        Records=records,
    )

    successful = 0
    failed = []

    for index, result in enumerate(response["Records"]):
        if "ErrorCode" in result:
            failed.append(
                {
                    "index": index,
                    "error_code": result["ErrorCode"],
                    "error_message": result.get("ErrorMessage"),
                }
            )
        else:
            successful += 1

    logger.info(
        "Kinesis batch publishing completed",
        extra={
            "stream_name": stream_name,
            "batch_size": len(records),
            "successful_records": successful,
            "failed_records": len(failed),
        },
    )

    return {
        "successful_records": successful,
        "failed_records": len(failed),
        "failures": failed,
    }
```

The application must explicitly handle failed records. Do not discard the response after receiving an HTTP success status.

### Partial Failure Handling

A batch can contain both successful and failed records.

```mermaid
flowchart TD
    A[Producer Creates Batch] --> B[PutRecords]
    B --> C{Inspect Individual Results}
    C -->|Successful| D[Record Accepted]
    C -->|Failed| E[Classify Failure]
    E --> F{Retryable?}
    F -->|Yes| G[Retry Failed Records]
    F -->|No| H[Send to Failure Handling]
    G --> I[Record Retry Metrics]
    H --> J[Log and Alert]
```

Recommended handling:

1. Inspect every record result.
2. Retain the original event identity.
3. Retry only failed records.
4. Apply exponential backoff with jitter for transient failures.
5. Enforce a bounded retry policy.
6. Route permanently failed events to durable failure storage.
7. Track retries and exhausted attempts.

A failed record should not be treated as equivalent to a failed batch. Retrying the entire batch can create duplicates for records that were already accepted.

### Producer Throttling

Throttling occurs when a producer exceeds the available write capacity for a shard or encounters applicable service limits.

For provisioned capacity, a shard supports up to:

- 1 MB/s of write throughput.
- 1,000 records/s of write throughput.

These limits are shared across producers writing to the same shard.

Monitor:

- `WriteProvisionedThroughputExceeded`.
- `PutRecords.ThrottledRecords`.
- Producer retry rates.
- Publish latency.
- Incoming records and bytes.
- Distribution of partition keys.

Common causes include:

- Uneven partition key distribution.
- Excessive publishing concurrency.
- Large records.
- Insufficient provisioned shard capacity.
- Sudden traffic spikes.
- Poor retry behavior causing retry amplification.

Recommended responses:

| Symptom | Recommended Action |
|---|---|
| Sustained write throttling | Increase capacity or evaluate on-demand mode |
| One shard receives disproportionate traffic | Review partition key distribution |
| High retry count | Investigate capacity and retry behavior |
| High publishing latency | Inspect network, SDK retries, and throttling |
| Sudden ingestion spike | Validate producer traffic and scaling behavior |

Do not respond to throttling by increasing producer concurrency without understanding stream capacity. This can amplify failures.

### Partition Key Distribution Monitoring

Kinesis hashes partition keys to assign records to shards.

A poor partition key can create a hot shard even when total stream capacity appears sufficient.

For example, using a constant partition key sends all records to the same shard.

Prefer keys that distribute traffic across the expected workload.

```python
import hashlib


def build_partition_key(tenant_id: str, entity_id: str) -> str:
    value = f"{tenant_id}:{entity_id}"
    return hashlib.sha256(value.encode()).hexdigest()
```

Hashing does not guarantee balanced traffic. If a small number of entities produce most events, the resulting distribution can still be uneven.

Monitor per-shard incoming bytes and records where shard-level metrics are available. Review partition key cardinality and traffic concentration when investigating hot shards.

### Producer Retry Monitoring

Retries improve reliability when failures are transient, but uncontrolled retries can increase load and delay recovery.

Monitor:

- Retry attempts per publish operation.
- Retry exhaustion.
- Retry delay.
- Throttling-related retries.
- Duplicate event detection.
- Time spent waiting before successful publication.

Use exponential backoff with jitter.

```python
import random
import time


def retry_delay(
    attempt: int,
    base_delay: float = 0.2,
    max_delay: float = 10.0,
) -> float:
    exponential_delay = min(
        max_delay,
        base_delay * (2 ** attempt),
    )

    return random.uniform(0, exponential_delay)


def retry_failed_publish(publish, max_attempts: int = 5):
    for attempt in range(max_attempts):
        try:
            return publish()
        except Exception:
            if attempt == max_attempts - 1:
                raise

            time.sleep(retry_delay(attempt))
```

This example illustrates the retry delay calculation. Production implementations should catch only classified retryable exceptions, account for SDK-level retries, and avoid sleeping inside latency-sensitive request handlers when an asynchronous delivery mechanism is more appropriate.

### Producer Reliability with the Transactional Outbox Pattern

A common failure occurs when a backend application commits a database transaction but fails to publish the corresponding Kinesis event.

For example:

1. An order is committed to PostgreSQL.
2. The application attempts to publish an `OrderCreated` event.
3. Kinesis publishing fails.
4. The database contains the order, but downstream systems never receive the event.

The transactional outbox pattern addresses this consistency problem.

```mermaid
flowchart TD
    A[REST API] --> B[Database Transaction]
    B --> C[Update Business Entity]
    B --> D[Insert Outbox Event]
    D --> E[Commit Transaction]
    E --> F[Outbox Worker]
    F --> G[Kinesis Producer]
    G --> H[Kinesis Data Stream]
    G --> I[Mark Outbox Event Published]
```

Both the business change and outbox record are committed in the same database transaction.

A separate worker publishes pending outbox events and marks them as published after successful acknowledgement.

Important considerations:

- Use a stable event ID.
- Store publication status and retry metadata.
- Use bounded retries and alert on old pending events.
- Make consumers idempotent.
- Avoid marking events published before Kinesis acknowledges them.
- Account for duplicate publication if the worker crashes after publishing but before updating the outbox record.

## Consumer Monitoring

### Consumer Monitoring Architecture

Consumers retrieve records from Kinesis and process them using application logic.

Common consumer implementations include:

- AWS Lambda event source mappings.
- Kinesis Client Library (KCL) applications.
- Custom consumers using `GetShardIterator` and `GetRecords`.
- Containerized workers running on ECS or Kubernetes.

Consumer monitoring must cover both record retrieval and business processing.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Consumer]
    B --> C[Record Retrieval]
    C --> D[Application Processing]
    D --> E[PostgreSQL / APIs / Services]
    D --> F[Processing Metrics]
    C --> G[Iterator Age]
    E --> H[Business Success Metrics]
    F --> I[CloudWatch Dashboard]
    G --> I
    H --> I
```

A consumer may retrieve records successfully while failing to process them. Monitoring only read operations can therefore hide application-level failures.

### Consumer Metrics

Important CloudWatch and application metrics include:

| Metric | Source | Purpose |
|---|---|---|
| `OutgoingRecords` | CloudWatch | Records retrieved from the stream |
| `OutgoingBytes` | CloudWatch | Bytes retrieved by consumers |
| `ReadProvisionedThroughputExceeded` | CloudWatch | Read throughput exceeded |
| `GetRecords.IteratorAgeMilliseconds` | CloudWatch | Age of the last record returned by `GetRecords` |
| `consumer_records_received_total` | Application | Records retrieved by the consumer |
| `consumer_records_processed_total` | Application | Records successfully processed |
| `consumer_records_failed_total` | Application | Records that failed processing |
| `consumer_processing_latency_seconds` | Application | Time required to process records |
| `consumer_checkpoint_age_seconds` | Application | Age of the latest successful checkpoint |
| `consumer_pending_records` | Application | Records waiting for processing |

The exact CloudWatch metric dimensions depend on the consumer type and operation. For Lambda consumers, use Lambda metrics alongside Kinesis metrics. For KCL applications, instrument worker and lease-management behavior separately.

### Consumer Lag and Iterator Age

Consumer lag represents the delay between record arrival and successful downstream processing.

`GetRecords.IteratorAgeMilliseconds` is a key indicator for consumers using `GetRecords`. It measures the age of the last record returned by the operation relative to the current time.

High iterator age can indicate:

- Consumer processing is slower than ingestion.
- Consumer polling is delayed.
- Downstream services are slow or unavailable.
- Read throughput is constrained.
- A consumer is failing to advance its position.
- A shard has uneven workload.

Interpret iterator age together with processing latency, incoming throughput, and checkpoint progress.

A low iterator age does not independently prove that every retrieved record has been successfully processed.

For Lambda event source mappings, monitor the Lambda-specific `IteratorAge` metric as well as invocation and error metrics.

### Monitoring Consumer Processing Success

Instrument the business processing path separately from record retrieval.

For example, a consumer might retrieve an order event, update PostgreSQL, and call another internal service.

Track:

- Records received.
- Records validated.
- Records processed successfully.
- Records rejected as invalid.
- Records retried.
- Records sent to a failure destination.
- Database transaction failures.
- Downstream API failures.
- End-to-end processing latency.

Example:

```python
import logging
import time

logger = logging.getLogger(__name__)


def process_record(record: dict) -> None:
    started_at = time.perf_counter()

    event_id = record.get("event_id")
    event_type = record.get("event_type")

    if not event_id:
        raise ValueError("Missing event_id")

    try:
        process_business_event(record)

        processing_latency = time.perf_counter() - started_at

        logger.info(
            "Kinesis record processed successfully",
            extra={
                "event_id": event_id,
                "event_type": event_type,
                "processing_latency_seconds": processing_latency,
            },
        )

    except Exception:
        logger.exception(
            "Kinesis record processing failed",
            extra={
                "event_id": event_id,
                "event_type": event_type,
            },
        )
        raise
```

The example assumes `process_business_event` implements the application's business logic. Metrics should be emitted in addition to logs.

Do not log sensitive record contents or use event IDs as metric dimensions.

### Consumer Checkpoint Monitoring

Checkpointing records the consumer's processing position so it can resume after restarts or failures.

KCL uses checkpoints to track progress through shards. Its lease and checkpoint management mechanisms coordinate processing across workers.

Monitor:

- Latest successful checkpoint time.
- Checkpoint failures.
- Lease acquisition and loss.
- Worker restarts.
- Shard processing ownership.
- Time spent processing records before checkpointing.

Checkpointing too frequently can increase coordination and storage overhead. Checkpointing too infrequently increases the amount of work that may need to be repeated after a failure.

A checkpoint must only advance after the corresponding records have been processed successfully according to the application's delivery guarantees.

### Read Throughput Monitoring

For shared-throughput `GetRecords` consumers, a shard supports up to 2 MB/s of read throughput shared by consumers.

Multiple consumers using shared throughput can compete for this capacity.

Monitor:

- `ReadProvisionedThroughputExceeded`.
- `OutgoingBytes`.
- `OutgoingRecords`.
- Iterator age.
- Consumer polling frequency.
- Processing latency.

When multiple independent applications need dedicated read throughput, evaluate enhanced fan-out.

Enhanced fan-out provides dedicated read throughput per registered consumer and uses push-based delivery through HTTP/2.

| Consumer Model | Characteristics | Considerations |
|---|---|---|
| Shared throughput | Consumers share shard read capacity | Suitable for fewer consumers with moderate traffic |
| Enhanced fan-out | Dedicated read throughput per registered consumer | Useful for independent consumers requiring predictable read capacity |

Enhanced fan-out can improve consumer isolation but introduces additional service cost and consumer registration considerations.

### Monitoring Lambda Consumers

When Lambda consumes Kinesis records through an event source mapping, monitor both Kinesis and Lambda metrics.

Important Lambda metrics:

| Metric | Purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed invocations |
| `Throttles` | Number of invocations throttled by Lambda |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Concurrent function executions |
| `IteratorAge` | Age of the last record when the event source mapping sends a batch to the function |
| `DeadLetterErrors` | Failures delivering discarded records to a configured destination, where applicable |

Additional event source mapping configuration affects throughput and retry behavior:

- Batch size.
- Maximum batching window.
- Parallelization factor.
- Bisect batch on function error.
- Maximum record age.
- Maximum retry attempts.
- Failure destination configuration.
- Partial batch response configuration.

For Kinesis event source mappings, partial batch responses use the `ReportBatchItemFailures` response format and identify failed sequence numbers.

Example Lambda response:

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

Configure the event source mapping with the `ReportBatchItemFailures` function response type.

Without partial batch failure handling, a failed batch may be retried in its entirety, causing successfully processed records to be processed again.

For ordered processing, be especially careful about reporting failures from multiple records in a batch. Follow the event source mapping's sequence-number and retry semantics to avoid advancing past an unprocessed record.

### Monitoring KCL Consumers

KCL applications require monitoring beyond basic stream metrics.

Important operational signals include:

- Worker health and restart frequency.
- Lease assignment and reassignment.
- Number of leases owned per worker.
- Shard processing throughput.
- Checkpoint progress.
- Processing exceptions.
- DynamoDB lease table availability and throttling.
- Application shutdown and failover behavior.

KCL uses a DynamoDB lease table to coordinate shard ownership between workers. Monitor this table as part of the consumer infrastructure.

A healthy stream does not guarantee a healthy KCL application. Worker crashes, lease contention, checkpoint failures, or DynamoDB throttling can stop progress.

## End-to-End Producer and Consumer Monitoring

### Pipeline Health

A complete monitoring strategy correlates producer activity with consumer progress.

```mermaid
flowchart LR
    A[Producer Applications] --> B[Kinesis Data Streams]
    B --> C[Consumer Applications]
    C --> D[Downstream Systems]

    A --> E[Producer Metrics]
    B --> F[Stream Metrics]
    C --> G[Consumer Metrics]
    D --> H[Business Metrics]

    E --> I[Observability Platform]
    F --> I
    G --> I
    H --> I
```

A useful pipeline health model includes:

| Layer | Key Questions | Important Signals |
|---|---|---|
| Producer | Are events being published? | Publish success, failures, latency, retries |
| Stream | Is ingestion healthy? | Incoming bytes, records, write throttling |
| Consumer | Are records being retrieved and processed? | Iterator age, read throttling, processing failures |
| Downstream | Are business operations completing? | Database failures, API errors, processing latency |
| End-to-end | Are events reaching their destination on time? | Event age, outbox backlog, completion latency |

### Correlation and Event Identity

Every event should have a stable identifier and useful metadata.

Example event:

```json
{
  "event_id": "evt-8f31d2a7",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-25T10:30:00Z",
  "correlation_id": "req-91ac72",
  "source": "order-service",
  "data": {
    "order_id": "ord-10293",
    "customer_id": "cus-2081"
  }
}
```

Recommended metadata:

- `event_id`: Stable identifier used for deduplication.
- `event_type`: Business event classification.
- `event_version`: Schema version.
- `occurred_at`: Event creation timestamp.
- `correlation_id`: Request or workflow correlation.
- `source`: Producing service.

Use these fields to correlate producer logs, stream records, consumer logs, and downstream operations.

Do not confuse Kinesis sequence numbers with application event IDs. Sequence numbers identify records within a shard; application event IDs identify business events across retries and systems.

### Measuring End-to-End Processing Latency

A useful application metric is the time between event creation and successful business processing.

\[
\text{End-to-End Latency}
=
\text{Processing Completion Time}
-
\text{Event Creation Time}
\]

Track latency distributions rather than averages alone.

Recommended percentiles:

- p50: Typical processing latency.
- p95: Elevated latency experienced by a significant portion of events.
- p99: Tail latency and outlier behavior.

Ensure producer and consumer timestamps use synchronized clocks, preferably UTC. Clock skew can distort event-age measurements.

## CloudWatch Monitoring

### Inspecting Stream Metrics

List available metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --region ap-south-1
```

Inspect stream details:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect shard information:

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1
```

Metric availability can depend on stream mode, operation, and dimensions. Use `list-metrics` and the CloudWatch console to identify the exact series before creating alarms.

### Querying Producer Metrics

Example: inspect incoming records over five minutes.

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

Example: inspect write throttling.

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

### Querying Consumer Metrics

Example: inspect iterator age.

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Maximum \
  --region ap-south-1
```

Use `Maximum` for iterator age when the goal is to detect the worst observed lag during a monitoring period.

### CloudWatch Alarm: Write Throttling

Example alarm for provisioned write throttling:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-write-throttling \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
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

Replace the example account ID and SNS topic ARN with actual deployment values.

### CloudWatch Alarm: Consumer Iterator Age

Example alarm:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-consumer-lag \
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

This example uses a one-minute lag threshold. Production thresholds should be based on business processing SLAs, normal workload patterns, and the consumer implementation.

For Lambda consumers, create a separate alarm for the Lambda `IteratorAge` metric using the appropriate function or event source mapping dimensions.

### Alarm Design Recommendations

| Signal | Suggested Alert Condition | Operational Response |
|---|---|---|
| Write throttling | Sustained throttled writes | Inspect shard capacity and partition distribution |
| Producer failures | Failure rate exceeds baseline | Inspect SDK errors, IAM, network, and service health |
| High publish latency | p95 exceeds publishing SLA | Investigate retries and stream capacity |
| Iterator age | Sustained increase | Investigate consumer throughput and downstream dependencies |
| Consumer errors | Error rate exceeds baseline | Inspect application logs and failure handling |
| Checkpoint stagnation | No checkpoint progress during active traffic | Inspect worker health and lease management |
| Outbox backlog | Oldest pending event exceeds SLA | Inspect publisher worker and Kinesis connectivity |

Avoid creating alarms for every metric without an operational response. Every alert should identify an owner, severity, and actionable investigation path.

## Monitoring with Python and Prometheus

Applications running on ECS or Kubernetes can expose producer and consumer metrics through Prometheus-compatible instrumentation.

Example producer instrumentation:

```python
from prometheus_client import Counter, Histogram

publish_attempts = Counter(
    "kinesis_publish_attempts_total",
    "Total Kinesis publish attempts",
)

publish_failures = Counter(
    "kinesis_publish_failures_total",
    "Total failed Kinesis publish operations",
)

publish_latency = Histogram(
    "kinesis_publish_latency_seconds",
    "Kinesis publishing latency",
)


def publish_with_metrics(publish, *args, **kwargs):
    publish_attempts.inc()

    with publish_latency.time():
        try:
            return publish(*args, **kwargs)
        except Exception:
            publish_failures.inc()
            raise
```

Example consumer instrumentation:

```python
from prometheus_client import Counter, Histogram

processed_records = Counter(
    "kinesis_consumer_processed_records_total",
    "Successfully processed Kinesis records",
)

failed_records = Counter(
    "kinesis_consumer_failed_records_total",
    "Failed Kinesis record processing attempts",
)

processing_latency = Histogram(
    "kinesis_consumer_processing_latency_seconds",
    "Kinesis consumer processing latency",
)


def process_with_metrics(record):
    with processing_latency.time():
        try:
            process_record(record)
            processed_records.inc()
        except Exception:
            failed_records.inc()
            raise
```

For Kubernetes deployments:

- Expose metrics through an authenticated or network-restricted endpoint.
- Scrape metrics using Prometheus or a compatible collector.
- Monitor worker restarts and pod availability.
- Monitor CPU and memory saturation.
- Track consumer lag independently of pod health.
- Avoid high-cardinality labels.

Application metrics should complement CloudWatch rather than replace service-side monitoring.

## Monitoring Dashboards

A useful Kinesis dashboard should provide a single operational view of ingestion and processing.

### Producer Dashboard

Include:

- Incoming records.
- Incoming bytes.
- Publish success and failure rates.
- Publish latency percentiles.
- Throttled records.
- Retry attempts.
- Batch size distribution.
- Outbox backlog.

### Stream Dashboard

Include:

- Incoming records and bytes.
- Outgoing records and bytes.
- Write throttling.
- Read throttling.
- Per-shard traffic distribution where available.
- Stream mode and shard count.
- Stream-level capacity utilization indicators.

### Consumer Dashboard

Include:

- Iterator age.
- Consumer processing rate.
- Consumer error rate.
- Processing latency percentiles.
- Checkpoint progress.
- Worker availability.
- Lambda invocation errors and throttles, where applicable.
- Downstream database and API errors.

### Business Dashboard

Include:

- Events created.
- Events successfully processed.
- Events rejected.
- Events pending.
- End-to-end processing latency.
- Duplicate event count.
- Failed business transactions.

The business dashboard is essential because infrastructure health does not necessarily reflect business completion.

## Production Troubleshooting

### Producer Publishes Slowly

**Symptoms:**
- Increased publishing latency.
- Increased retries.
- Elevated throttling.
- Incoming throughput below expected traffic.

**Investigation:**

1. Inspect `WriteProvisionedThroughputExceeded`.
2. Review producer latency percentiles.
3. Inspect `PutRecords.ThrottledRecords`.
4. Compare incoming bytes and records with expected traffic.
5. Review partition key distribution.
6. Check SDK retry behavior.
7. Inspect network and application resource utilization.

**Possible actions:**

- Correct hot partition keys.
- Increase provisioned capacity where appropriate.
- Evaluate on-demand mode.
- Reduce unnecessary producer request overhead.
- Apply bounded retries with jitter.
- Buffer events through a durable outbox when synchronous publishing is unsuitable.

### Producer Reports Success but Events Are Missing

**Possible causes:**

- Application-level event creation failure.
- Incorrect stream name or Region.
- Consumer reading the wrong stream.
- Event filtering or application-side rejection.
- Event identity or correlation mismatch.
- Consumer processing failure.

**Investigation:**

1. Verify the producer's stream name and Region.
2. Inspect the publish response.
3. Confirm the event's sequence number and shard ID.
4. Inspect consumer retrieval logs.
5. Search by stable event ID.
6. Verify downstream processing and database commits.

A successful publish acknowledgement proves Kinesis accepted the record. It does not prove business processing completed.

### Consumer Iterator Age Increases

**Possible causes:**

- Consumer processing throughput is lower than ingestion throughput.
- Downstream database or API latency increases.
- Consumer workers are unavailable.
- Read throughput is constrained.
- Checkpoint progress is delayed.
- One or more shards have disproportionate traffic.

**Investigation:**

1. Inspect iterator age over time.
2. Compare incoming and outgoing throughput.
3. Inspect processing latency and error rates.
4. Check worker health and restart history.
5. Inspect downstream database connection pools and query latency.
6. Review shard distribution.
7. Inspect checkpoint or lease progress.

**Possible actions:**

- Scale consumer workers where the consumer architecture permits.
- Optimize batch processing.
- Improve database write efficiency.
- Introduce bounded concurrency.
- Use enhanced fan-out where shared read throughput is insufficient.
- Isolate slow downstream operations.

Scaling consumers does not automatically solve a hot shard or an application bottleneck.

### Consumer Reads Records but Does Not Process Them

**Possible causes:**

- Exceptions during business processing.
- Invalid event schemas.
- Database transaction failures.
- Incorrect checkpoint ordering.
- Records being acknowledged or checkpointed prematurely.
- Failure handling that silently discards records.

**Investigation:**

1. Compare retrieved and successfully processed record counts.
2. Inspect application exception logs.
3. Verify checkpoint timing.
4. Inspect database transaction outcomes.
5. Check failure destinations and retry counters.
6. Search for the affected event ID across services.

**Recommended action:** Ensure record progress is advanced only after successful processing according to the application's delivery guarantees.

## Security and Operational Considerations

### IAM Permissions

Producer and consumer roles should use least-privilege permissions.

Typical producer permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
    }
  ]
}
```

Typical consumer permissions vary by implementation.

A custom `GetRecords` consumer may require:

- `kinesis:DescribeStreamSummary`
- `kinesis:ListShards`
- `kinesis:GetShardIterator`
- `kinesis:GetRecords`

A KCL application also needs permissions for its coordination resources, such as the DynamoDB lease table. Enhanced fan-out consumers require additional consumer registration and subscription permissions.

Lambda event source mappings use execution-role permissions appropriate to the stream and any failure destination.

Avoid granting `kinesis:*` to application roles.

### Sensitive Data in Logs and Metrics

Kinesis records can contain customer information, financial data, and internal business events.

Operational telemetry should avoid exposing:

- Complete record payloads.
- Access tokens.
- Personal information.
- Credentials.
- Sensitive database values.

Log stable event IDs, event types, stream identifiers, and error classifications where appropriate.

### Cost Considerations

Monitoring and processing costs can increase with:

- High CloudWatch metric and alarm volume.
- Custom metrics with high cardinality.
- Excessive log ingestion.
- Enhanced fan-out consumers.
- Excessive retries.
- Over-provisioned stream capacity.
- Unnecessary polling and processing.

Use metric aggregation and appropriate retention policies. Avoid creating a unique metric series for every event or tenant.

### High Availability and Recovery

Production systems should account for failures in producers, consumers, and downstream dependencies.

Recommended practices:

- Use durable event storage or a transactional outbox for important business events.
- Make consumers idempotent.
- Deploy consumer workers across multiple availability zones.
- Use appropriate KCL lease coordination and checkpointing.
- Monitor stream retention and consumer lag.
- Define recovery procedures for failed events.
- Test consumer restarts and replay behavior.
- Document the maximum acceptable recovery time and data-loss tolerance.

Kinesis retention provides a recovery window, not a substitute for durable archival or backup requirements. If consumers fall behind beyond the retention period, records may expire before they are processed.

## Common Monitoring Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Monitoring only `IncomingRecords` | Does not prove successful downstream processing | Track business processing outcomes |
| Treating `PutRecords` HTTP success as full batch success | Individual records can fail | Inspect every response entry |
| Ignoring iterator age | Consumer lag can grow unnoticed | Alert on sustained lag |
| Retrying entire batches | Successfully published records may be duplicated | Retry only failed records |
| Increasing consumer count without investigation | Does not resolve all shard or application bottlenecks | Inspect read capacity and processing behavior |
| Using constant partition keys | Creates hot shards | Distribute keys according to workload |
| Checkpointing before processing | Can permanently skip failed work | Checkpoint only after successful processing |
| Ignoring downstream dependencies | Consumer health can appear normal while business processing fails | Monitor database and API outcomes |
| Using event IDs as metric labels | Creates high-cardinality metrics | Put event IDs in logs and traces |
| Treating low iterator age as proof of completion | Retrieved records may still fail downstream | Track processing and business completion separately |

## Key Takeaways

- Monitor producers, stream ingestion, consumers, and downstream business processing as separate but correlated layers.
- Inspect individual `PutRecords` results because a successful API response can contain failed records.
- Track iterator age, processing latency, and checkpoint progress to identify consumer lag and stalled processing.
- Use stable event IDs, idempotent consumers, bounded retries, and transactional outbox patterns to improve reliability.
- Build actionable CloudWatch alarms and application dashboards around business SLAs rather than infrastructure metrics alone.