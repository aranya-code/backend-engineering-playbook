# 04- Throughput and Throttling Monitoring

## Overview

Amazon Kinesis Data Streams throughput monitoring focuses on understanding how quickly producers write records, how consumers read them, and whether stream capacity is sufficient for the workload.

Throttling occurs when a producer or consumer exceeds the throughput available to its stream or shard. It can also occur when requests exceed API-level limits or when multiple consumers compete for shared read capacity.

Throughput and throttling monitoring matters because capacity problems often appear before a complete application failure. Producers may experience retries and increased latency, while consumers may fall behind and accumulate processing lag. In a microservices architecture, these conditions can propagate to downstream databases, APIs, and other services.

A production monitoring strategy should answer:

- Is incoming traffic approaching configured stream capacity?
- Are writes or reads being throttled?
- Which shards are experiencing uneven traffic?
- Are retries increasing producer latency?
- Can consumers keep up with incoming records?
- Is the bottleneck Kinesis capacity, application processing, or a downstream dependency?

## Kinesis Throughput Fundamentals

### Stream and shard capacity

A Kinesis Data Stream consists of one or more shards. Each shard provides a bounded amount of write and read throughput.

For provisioned-capacity streams, the commonly documented per-shard limits are:

| Operation | Per-shard throughput |
|---|---:|
| Write throughput | Up to 1 MiB/sec |
| Write records | Up to 1,000 records/sec |
| Shared-throughput reads | Up to 2 MiB/sec |

These limits apply to the relevant shard operations and are subject to service constraints. Record-size limits, API request limits, and other service quotas also apply.

A stream's aggregate capacity depends on its shard count, but aggregate capacity alone does not guarantee that traffic is distributed evenly.

For example, a stream with ten provisioned shards may have sufficient aggregate write capacity, but a single hot shard can still experience throttling.

### Write throughput

Write throughput measures how much data producers successfully submit to a stream.

Common producer APIs include:

- `PutRecord`: Writes one record.
- `PutRecords`: Writes multiple records in a single request.

A successful API request does not necessarily mean every record in a `PutRecords` batch was accepted. The response contains per-record results, and individual records can fail while others succeed.

Monitor both request-level and record-level outcomes.

### Read throughput

Read throughput measures how much data consumers retrieve from a stream.

Common read APIs include:

- `GetRecords`: Retrieves records using a shard iterator.
- `SubscribeToShard`: Provides enhanced fan-out consumption through a dedicated consumer.

With shared-throughput consumption, consumers share the shard's read capacity. Enhanced fan-out provides dedicated read throughput per registered consumer, subject to service limits and configuration.

### Throughput versus processing capacity

Kinesis read throughput is not the same as application processing throughput.

A consumer may retrieve records quickly but process them slowly because of:

- Database writes.
- External API calls.
- CPU-intensive transformations.
- Lock contention.
- Insufficient worker concurrency.
- Network latency.
- Retry-heavy processing.

Monitor Kinesis metrics alongside application-level processing metrics to identify the actual bottleneck.

## CloudWatch Metrics for Throughput Monitoring

Kinesis publishes service metrics in the `AWS/Kinesis` CloudWatch namespace.

Metric availability and dimensions depend on the stream configuration, monitoring mode, and operation. Always inspect the actual metric dimensions before creating alarms.

### Incoming traffic metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `IncomingRecords` | Number of records successfully written to the stream | Monitor producer traffic volume |
| `IncomingBytes` | Number of bytes successfully written | Monitor write bandwidth |
| `WriteProvisionedThroughputExceeded` | Write requests throttled because provisioned throughput was exceeded | Detect write-capacity pressure |

Use `IncomingRecords` and `IncomingBytes` together. Record count alone does not reveal bandwidth consumption because record sizes can vary significantly.

For example, a stream receiving 5,000 small records per second may consume less bandwidth than one receiving 500 large records per second.

### Read traffic metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `GetRecords.Records` | Records retrieved through `GetRecords` | Monitor shared-throughput consumption |
| `GetRecords.Bytes` | Bytes retrieved through `GetRecords` | Monitor read bandwidth |
| `ReadProvisionedThroughputExceeded` | Read requests throttled because provisioned read throughput was exceeded | Detect shared-read capacity pressure |
| `SubscribeToShardEvent.MillisBehindLatest` | Time-based lag reported for enhanced fan-out subscription events | Monitor enhanced fan-out consumer freshness |

Read metrics should be interpreted in the context of the number of consumers and their consumption strategy.

Multiple consumers using shared throughput can compete for the same shard read capacity. A consumer using enhanced fan-out has a different throughput allocation model.

### Producer API metrics

Producer API metrics help distinguish traffic volume from write failures.

| Metric | Purpose |
|---|---|
| `PutRecord.Success` | Monitor successful single-record write operations |
| `PutRecords.Success` | Monitor successful batch write operations |
| `PutRecords.FailedRecords` | Monitor failed records in batch writes |
| `PutRecords.ThrottledRecords` | Monitor records throttled during batch writes |

Do not rely only on request success. A `PutRecords` request can complete successfully at the API level while containing failed records.

### Metric interpretation

A useful monitoring combination is:

| Metric combination | Possible interpretation |
|---|---|
| Increasing `IncomingBytes` with write throttling | Write capacity may be insufficient |
| Stable `IncomingBytes` with increasing write throttling | Traffic may be concentrated on particular shards |
| Increasing read throttling with multiple shared consumers | Consumers may be competing for read capacity |
| Increasing iterator age with stable incoming traffic | Consumer processing capacity may have degraded |
| Increasing `PutRecords.FailedRecords` | Producer retries or record-level recovery may be required |

These are diagnostic signals, not definitive root-cause conclusions. Correlate them with shard-level metrics, application logs, and downstream service telemetry.

## Monitoring Write Throughput

### Detecting write-capacity pressure

Monitor:

- `IncomingRecords`
- `IncomingBytes`
- `WriteProvisionedThroughputExceeded`
- Producer request latency
- Producer retry count
- Failed records from `PutRecords`

A sustained increase in write throttling indicates that producers are attempting to write faster than the affected shard or API operation can accept.

A brief spike may be recoverable through bounded retries. Sustained throttling requires investigation of capacity, partition-key distribution, and producer behavior.

### Write throttling lifecycle

```mermaid
flowchart TD
    A[Producer submits record] --> B[Kinesis evaluates target shard capacity]
    B --> C{Capacity available?}
    C -->|Yes| D[Record accepted]
    C -->|No| E[Write throttling response]
    E --> F[Producer applies bounded retry policy]
    F --> G{Retry budget available?}
    G -->|Yes| A
    G -->|No| H[Record sent to durable recovery path]
    D --> I[Producer records success]
```

### Common causes of write throttling

| Cause | Explanation | Recommended action |
|---|---|---|
| Insufficient shard capacity | Incoming traffic exceeds available write throughput | Increase capacity or evaluate on-demand mode |
| Hot partition key | Many records map to one shard | Improve partition-key distribution |
| Large records | Byte throughput is exhausted before record-rate limits | Reduce payload size or increase capacity |
| Traffic bursts | Short periods of high traffic exceed available capacity | Buffer and smooth producer traffic |
| Excessive retries | Retry storms increase request pressure | Use bounded exponential backoff and jitter |
| Batch request failures | Individual records fail within a batch | Inspect and retry only failed records |

### Partition-key distribution and hot shards

Kinesis uses partition keys to determine which shard receives a record.

A partition key is hashed and mapped to a shard's hash-key range. Records with the same partition key are directed to the same shard.

This preserves ordering for records sharing a partition key, but it can create uneven traffic distribution.

Consider a multi-tenant application:

```python
def build_partition_key(tenant_id: str, event_type: str) -> str:
    return f"{tenant_id}:{event_type}"
```

If one tenant generates most of the application's traffic, this strategy can create a hot shard.

A more distributed key may be appropriate when strict ordering per tenant is not required:

```python
import hashlib

def build_partition_key(tenant_id: str, event_id: str, buckets: int = 16) -> str:
    digest = hashlib.sha256(event_id.encode("utf-8")).digest()
    bucket = int.from_bytes(digest[:4], "big") % buckets
    return f"{tenant_id}:{bucket}"
```

This distributes a tenant's events across multiple partition keys. However, it changes ordering characteristics: events for one tenant may now be processed across multiple shards.

Choose partition-key design based on ordering requirements, traffic distribution, and consumer behavior.

### Monitoring shard-level distribution

Aggregate stream metrics can hide hot shards.

For example, a stream may have enough total write capacity while one shard experiences sustained throttling.

Enhanced shard-level monitoring can expose selected metrics at shard granularity. Enable it when aggregate metrics are insufficient for diagnosing uneven traffic.

Review:

- Incoming bytes by shard.
- Incoming records by shard.
- Write throttling by shard, where available.
- Partition-key distribution.
- Traffic changes after resharding.

Enhanced monitoring produces additional CloudWatch metrics and can increase monitoring costs.

## Monitoring Read Throughput

### Detecting read-capacity pressure

For consumers using shared-throughput reads, monitor:

- `GetRecords.Bytes`
- `GetRecords.Records`
- `ReadProvisionedThroughputExceeded`
- `GetRecords.IteratorAgeMilliseconds`
- Consumer polling frequency
- Consumer processing duration

Read throttling may occur when several consumers compete for shared shard capacity or when a consumer exceeds applicable read limits.

Increasing consumer worker count does not automatically increase the read capacity available from a shard.

### Shared throughput versus enhanced fan-out

| Characteristic | Shared-throughput consumer | Enhanced fan-out consumer |
|---|---|---|
| Consumption API | `GetRecords` | `SubscribeToShard` |
| Throughput allocation | Shared among consumers | Dedicated per registered consumer |
| Consumer coordination | Application or KCL | Registered enhanced fan-out consumer |
| Monitoring | `GetRecords` metrics and iterator age | Subscription event metrics and lag |
| Best suited for | Fewer consumers with moderate read requirements | Multiple consumers requiring independent read capacity |
| Trade-off | Consumers compete for read capacity | Additional configuration and service cost |

Use enhanced fan-out when multiple independent consumers need predictable read throughput and shared consumption becomes a bottleneck.

It does not eliminate application-level bottlenecks or guarantee that downstream dependencies can handle the increased delivery rate.

### Consumer throughput monitoring

Measure both records retrieved and records successfully processed.

Recommended application-level metrics include:

| Metric | Description |
|---|---|
| `consumer_records_received_total` | Records retrieved from Kinesis |
| `consumer_records_processed_total` | Records successfully processed |
| `consumer_records_failed_total` | Records that failed processing |
| `consumer_processing_duration_seconds` | Time spent processing records |
| `consumer_checkpoint_failures_total` | Failed checkpoint operations |
| `consumer_processing_in_flight` | Records currently being processed |

These are application-level metrics, not native Kinesis CloudWatch metrics. They can be published through CloudWatch Embedded Metric Format, the CloudWatch API, or an existing observability pipeline.

A consumer that retrieves records but fails to process them can appear healthy if monitoring only measures read activity.

## Monitoring Throttling Behavior

### Write throttling

Write throttling occurs when producer operations exceed available write capacity or applicable service limits.

Monitor:

- `WriteProvisionedThroughputExceeded`
- `PutRecords.ThrottledRecords`
- Failed record count
- Retry count
- Producer latency
- Incoming byte and record rates

### Read throttling

Read throttling occurs when shared-throughput consumers exceed available read capacity or applicable API limits.

Monitor:

- `ReadProvisionedThroughputExceeded`
- `GetRecords.Bytes`
- `GetRecords.Records`
- Consumer polling intervals
- Iterator age
- Consumer concurrency

### Throttling metrics and interpretation

| Signal | Interpretation | Investigation |
|---|---|---|
| Write throttling increases | Write capacity pressure | Inspect shard distribution and producer traffic |
| Read throttling increases | Shared read capacity pressure | Inspect consumer count and read patterns |
| Throttling and iterator age increase together | Consumers may be falling behind | Inspect read capacity and processing duration |
| Throttling increases without aggregate traffic growth | Traffic may be unevenly distributed | Inspect shard-level metrics |
| Retries increase while throughput remains flat | Producers may be spending time retrying rejected writes | Inspect retry policy and capacity |
| Throttling disappears but lag remains high | Consumer processing may still be insufficient | Inspect application and downstream performance |

### Retry behavior and retry storms

Retries are necessary for transient throttling, but uncontrolled retries can amplify the problem.

A producer that immediately retries rejected writes can increase request pressure and compete with other producers for available capacity.

Use:

- Exponential backoff.
- Random jitter.
- Maximum retry attempts or elapsed-time budgets.
- Per-record failure handling for batch writes.
- Durable buffering for records that cannot be delivered within the retry budget.
- Metrics for retry attempts and exhausted retry budgets.

Example retry delay calculation:

```python
import random

def retry_delay(attempt: int, base_delay: float = 0.1, max_delay: float = 5.0) -> float:
    exponential_delay = min(base_delay * (2 ** attempt), max_delay)
    return random.uniform(0, exponential_delay)
```

This function calculates a full-jitter delay. The caller should enforce an overall retry budget and distinguish retryable errors from permanent failures.

For `PutRecords`, inspect individual record results and retry only failed records. Retrying the entire batch can duplicate successful writes.

## Monitoring with CloudWatch

### Discover available metrics

Use the AWS CLI to inspect metrics published for a stream:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --metric-name IncomingBytes
```

Inspect write-throttling metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded
```

Inspect read-throttling metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --metric-name ReadProvisionedThroughputExceeded
```

Metric discovery depends on the metric having been published. A missing result does not necessarily mean the metric is unsupported.

### Query throughput metrics

Use `get-metric-statistics` to retrieve a metric over a time range.

Example for incoming bytes:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name IncomingBytes \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-24T10:00:00Z \
  --end-time 2026-11-24T11:00:00Z \
  --period 60 \
  --statistics Sum
```

Example for write throttling:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-24T10:00:00Z \
  --end-time 2026-11-24T11:00:00Z \
  --period 60 \
  --statistics Sum
```

Replace the example timestamps and stream name with the actual monitoring window and stream.

CloudWatch metric dimensions must match the dimensions under which the metric is published. Inspect the available metrics before assuming that a particular dimension combination exists.

For more complex queries, use CloudWatch Metric Math or `GetMetricData`.

### Create a write-throttling alarm

Example CloudWatch alarm for sustained write throttling:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-write-throttling \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts
```

This example alerts when throttling is observed in at least two of three one-minute periods.

The SNS topic ARN is illustrative and must be replaced with the actual notification topic.

### Create a read-throttling alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-read-throttling \
  --namespace AWS/Kinesis \
  --metric-name ReadProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts
```

These alarms are starting points. Production thresholds should account for workload behavior, expected traffic bursts, and the consequences of delayed event processing.

### Alarm design recommendations

| Monitoring objective | Recommended signal |
|---|---|
| Detect write pressure | `WriteProvisionedThroughputExceeded` |
| Detect read pressure | `ReadProvisionedThroughputExceeded` |
| Detect incoming traffic changes | `IncomingBytes` and `IncomingRecords` |
| Detect consumer freshness degradation | Iterator age or enhanced fan-out lag |
| Detect producer reliability problems | Failed and throttled records |
| Detect consumer processing problems | Application processing failures and duration |

Use separate alarms for capacity pressure and customer-impacting symptoms. A throttling alarm may indicate an emerging issue, while an iterator-age alarm can indicate that event freshness is already degraded.

## Monitoring with Boto3

Boto3 can retrieve CloudWatch metrics for operational dashboards, scheduled diagnostics, and automated reporting.

Example:

```python
from datetime import datetime, timedelta, timezone

import boto3


cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")


def get_kinesis_metric(
    stream_name: str,
    metric_name: str,
    statistic: str = "Sum",
    period: int = 60,
) -> list[dict]:
    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(minutes=30)

    response = cloudwatch.get_metric_statistics(
        Namespace="AWS/Kinesis",
        MetricName=metric_name,
        Dimensions=[
            {
                "Name": "StreamName",
                "Value": stream_name,
            }
        ],
        StartTime=start_time,
        EndTime=end_time,
        Period=period,
        Statistics=[statistic],
    )

    return sorted(
        response.get("Datapoints", []),
        key=lambda datapoint: datapoint["Timestamp"],
    )


if __name__ == "__main__":
    for metric in (
        "IncomingBytes",
        "IncomingRecords",
        "WriteProvisionedThroughputExceeded",
        "ReadProvisionedThroughputExceeded",
    ):
        datapoints = get_kinesis_metric("orders-stream", metric)

        print(f"\n{metric}")
        for datapoint in datapoints:
            print(datapoint)
```

Production considerations:

- Use IAM roles instead of hardcoded AWS credentials.
- Handle CloudWatch API errors and throttling.
- Use `GetMetricData` for efficient retrieval of multiple metrics.
- Validate metric dimensions and statistics.
- Avoid treating missing datapoints as zero without understanding the metric's publication behavior.
- Keep monitoring jobs separate from application request paths.
- Publish diagnostic results to an observability platform rather than relying exclusively on console output.

## Application-Level Throughput Monitoring

Native Kinesis metrics provide service-level visibility. They do not explain every application processing bottleneck.

Instrument producers and consumers with application-level metrics.

### Producer instrumentation

Track:

- Records submitted.
- Records successfully accepted.
- Failed records.
- Throttled records.
- Retry attempts.
- Request latency.
- Batch size.
- Payload size.

For example, a Python producer can record metrics around each batch operation:

```python
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError


logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_batch(stream_name: str, records: list[dict]) -> None:
    started_at = time.perf_counter()

    try:
        response = kinesis.put_records(
            StreamName=stream_name,
            Records=records,
        )
    except (BotoCoreError, ClientError):
        logger.exception(
            "Kinesis batch request failed",
            extra={
                "stream_name": stream_name,
                "batch_size": len(records),
            },
        )
        raise

    elapsed_seconds = time.perf_counter() - started_at
    failed_records = response["FailedRecordCount"]

    logger.info(
        "Kinesis batch published",
        extra={
            "stream_name": stream_name,
            "submitted_records": len(records),
            "failed_records": failed_records,
            "request_duration_seconds": elapsed_seconds,
        },
    )

    if failed_records:
        logger.warning(
            "Kinesis batch contains failed records",
            extra={
                "stream_name": stream_name,
                "failed_records": failed_records,
            },
        )
```

This example records batch-level outcomes. A complete producer implementation must inspect individual response records, correlate them with the original inputs, and retry only failed records within a bounded retry budget.

Avoid logging complete event payloads. Payloads may contain sensitive customer or business data.

### Consumer instrumentation

Consumer monitoring should distinguish:

1. Records retrieved from Kinesis.
2. Records currently being processed.
3. Records successfully processed.
4. Records durably committed to downstream storage.
5. Records successfully checkpointed.

A useful processing-rate metric is:

\[
\text{Processing Rate} =
\frac{\text{Successfully Processed Records}}{\text{Elapsed Time}}
\]

Compare this rate with the incoming record rate to understand whether the consumer can keep up.

For systems using PostgreSQL, monitor transaction latency, connection-pool saturation, lock contention, and database write throughput alongside Kinesis metrics.

For systems using Redis, monitor command latency, connection saturation, memory pressure, and eviction behavior.

## Throughput Monitoring for Lambda Consumers

When AWS Lambda consumes Kinesis streams through an event source mapping, monitor both Kinesis and Lambda metrics.

Important Lambda metrics include:

| Metric | Operational purpose |
|---|---|
| `Invocations` | Monitor invocation volume |
| `Errors` | Detect processing failures |
| `Throttles` | Detect Lambda concurrency throttling |
| `Duration` | Monitor function execution time |
| `ConcurrentExecutions` | Monitor concurrency consumption |
| `IteratorAge` | Monitor age of the last record processed |

Kinesis read throttling and Lambda throttling are different problems.

- Kinesis read throttling indicates pressure on stream consumption capacity.
- Lambda throttling indicates that Lambda cannot execute invocations at the requested concurrency.
- Increasing iterator age can result from either problem or from slow application processing.

Review event source mapping settings such as:

- Batch size.
- Maximum batching window.
- Parallelization factor.
- Maximum record age.
- Retry attempts.
- Bisect batch on function error.
- Event source mapping state.

Increasing the parallelization factor can improve processing throughput, but it also increases concurrent work and downstream pressure. Preserve ordering requirements and ensure that downstream services can handle the additional load.

## Throughput and Capacity Planning

### Estimate required shard capacity

For provisioned streams, estimate write capacity using both record count and data volume.

Let:

- \(R\) = incoming records per second.
- \(S\) = average record size in bytes.
- \(W\) = required write bandwidth in bytes per second.

Then:

\[
W = R \times S
\]

For an initial estimate of shard count:

\[
N = \max\left(
\left\lceil \frac{R}{1000} \right\rceil,
\left\lceil \frac{W}{1\text{ MiB}} \right\rceil
\right)
\]

This is a simplified estimate based on commonly documented provisioned shard write limits. It does not account for uneven partition-key distribution, traffic bursts, API quotas, or operational headroom.

For example, assume:

- Incoming rate: 2,000 records/sec.
- Average record size: 2 KiB.
- Required write bandwidth: approximately 4 MiB/sec.

The record-rate estimate requires two shards, while the bandwidth estimate requires approximately four shards.

The initial capacity estimate is therefore four shards before adding operational headroom.

Validate capacity under realistic traffic patterns rather than relying only on average throughput.

### Capacity planning considerations

| Factor | Why it matters |
|---|---|
| Peak traffic | Average traffic can hide short periods of overload |
| Record size distribution | Large records consume more byte throughput |
| Partition-key distribution | Hot shards can throttle despite sufficient aggregate capacity |
| Consumer count | Shared-throughput consumers compete for read capacity |
| Retry behavior | Retries can increase request pressure |
| Downstream processing | Faster reads can overload databases and APIs |
| Growth projections | Capacity should account for expected workload changes |

### Provisioned versus on-demand capacity

| Characteristic | Provisioned mode | On-demand mode |
|---|---|---|
| Capacity management | Shard count is managed explicitly | Capacity is managed by the service |
| Planning | Requires shard and traffic planning | Reduces manual shard-capacity management |
| Cost model | Primarily based on provisioned capacity and related usage | Based on on-demand usage and applicable charges |
| Operational responsibility | Capacity planning and resharding | Traffic-pattern monitoring and service-limit awareness |
| Best suited for | Predictable workloads with deliberate capacity management | Variable workloads where automatic capacity management is useful |

On-demand mode does not mean unlimited throughput or eliminate every form of throttling. Monitor traffic growth, partition-key distribution, service quotas, and application behavior in either capacity mode.

## Production Dashboards and Alerting

A useful Kinesis dashboard should provide both service-level and application-level visibility.

### Recommended dashboard sections

**Stream traffic**
- Incoming records per second.
- Incoming bytes per second.
- Traffic trends over time.
- Peak versus average traffic.

**Write health**
- Write throttling.
- Failed records.
- Producer retry count.
- Producer request latency.

**Read health**
- Read throttling.
- Records and bytes retrieved.
- Consumer iterator age.
- Enhanced fan-out consumer lag where applicable.

**Application processing**
- Successfully processed records per second.
- Processing failures.
- Processing duration.
- In-flight records.
- Checkpoint failures.

**Downstream dependencies**
- Database latency and errors.
- API latency and error rates.
- Connection-pool saturation.
- Redis latency and availability.

### Alerting recommendations

| Alert | Suggested condition | Priority |
|---|---|---|
| Sustained write throttling | Throttling occurs across multiple evaluation periods | High |
| Sustained read throttling | Read throttling persists across multiple periods | High |
| Consumer lag increasing | Iterator age rises beyond the workload's freshness objective | High |
| Producer failures | Failed records or retry exhaustion increases | High |
| Consumer processing failures | Processing errors exceed the application's error budget | High |
| Traffic anomaly | Incoming traffic deviates significantly from its normal pattern | Medium |

Set thresholds according to the application's service-level objectives. A stream processing financial transactions may require stricter freshness and recovery targets than an analytics pipeline.

Use missing-data treatment deliberately. Missing CloudWatch datapoints do not always indicate a healthy stream.

## Troubleshooting Throughput and Throttling

### Write throttling increases

Investigate in this order:

1. Check `WriteProvisionedThroughputExceeded`.
2. Compare `IncomingBytes` and `IncomingRecords`.
3. Inspect shard-level traffic distribution.
4. Review partition-key cardinality and skew.
5. Inspect producer retries and request latency.
6. Check recent traffic increases and deployment changes.
7. Evaluate shard capacity or on-demand scaling behavior.

Possible remediation:

- Improve partition-key distribution where ordering permits.
- Increase provisioned shard capacity.
- Smooth traffic through durable producer-side buffering.
- Reduce unnecessary retries.
- Reduce record size where appropriate.

### Read throttling increases

Investigate:

1. Check `ReadProvisionedThroughputExceeded`.
2. Identify the number of shared-throughput consumers.
3. Compare read bytes and records across consumers.
4. Inspect polling frequency and consumer configuration.
5. Check iterator age and processing duration.
6. Evaluate enhanced fan-out for consumers requiring independent throughput.

Possible remediation:

- Reduce unnecessary polling.
- Optimize consumer batch processing.
- Distribute consumer workloads appropriately.
- Use enhanced fan-out when shared throughput is insufficient.
- Increase stream capacity where applicable.
- Address downstream bottlenecks before increasing consumer concurrency.

### Throttling and consumer lag increase together

This combination suggests that consumers may not be reading or processing records quickly enough.

Determine whether the bottleneck is:

- Kinesis shared read capacity.
- Consumer CPU or memory.
- Database writes.
- External API calls.
- Retry behavior.
- Checkpoint delays.

Do not assume that increasing shard count will resolve application processing bottlenecks.

### No throttling, but throughput remains low

Possible explanations include:

- Producers are not generating enough traffic.
- Consumers poll infrequently.
- Batch sizes are too small.
- Application processing is slow.
- Downstream dependencies are limiting throughput.
- Consumer concurrency is insufficient.

Throttling metrics should be interpreted alongside workload demand. No throttling does not necessarily mean the system is operating at its intended capacity.

## Operational Best Practices

### Producer reliability

- Use bounded retries with exponential backoff and jitter.
- Inspect per-record results from `PutRecords`.
- Retry only failed records.
- Preserve failed records in a durable recovery mechanism when retry budgets are exhausted.
- Track producer success rate and latency.
- Avoid retry storms during sustained capacity problems.

### Consumer reliability

- Monitor retrieved and successfully processed records separately.
- Make processing idempotent.
- Persist business changes before advancing checkpoints.
- Avoid checkpointing records that have not been durably processed.
- Use bounded concurrency to protect downstream dependencies.
- Monitor iterator age and checkpoint progress.

### Scalability

- Design partition keys to avoid hot shards.
- Measure peak traffic, not just average traffic.
- Use shard-level metrics when aggregate metrics hide distribution problems.
- Evaluate enhanced fan-out for multiple independent consumers.
- Test resharding and scaling behavior under realistic workloads.
- Reassess capacity after major traffic or architecture changes.

### Security

- Grant producers only the required write permissions.
- Grant consumers only the required read permissions.
- Restrict CloudWatch monitoring permissions to the metrics and resources required.
- Use IAM roles for workloads running on AWS.
- Avoid logging sensitive event payloads.
- Apply KMS permissions correctly when using server-side encryption with customer-managed keys.

### High availability and recovery

- Deploy producers and consumers across appropriate availability zones.
- Use durable buffering where upstream systems cannot tolerate record loss.
- Define recovery behavior for retry exhaustion and poison records.
- Monitor stream retention and ensure consumers can recover within the retention window.
- Test consumer restarts, shard changes, and downstream outages.
- Document recovery procedures for sustained throttling and consumer backlog.

### Cost considerations

Throughput monitoring and remediation affect several cost areas:

- Provisioned shard capacity.
- On-demand stream usage.
- Enhanced shard-level monitoring.
- Enhanced fan-out consumers.
- CloudWatch metrics, alarms, dashboards, and API requests.
- Producer retries and unnecessary API calls.
- Downstream compute and storage required for higher throughput.

Avoid enabling every enhanced metric without an operational reason. Start with aggregate metrics and add shard-level visibility when it materially improves diagnosis.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Monitoring only aggregate throughput | Hot shards remain hidden | Inspect shard-level distribution |
| Monitoring only `IncomingRecords` | Record size affects byte throughput | Monitor records and bytes |
| Treating `PutRecords` request success as full batch success | Individual records can fail | Inspect `FailedRecordCount` and per-record results |
| Retrying entire batches | Successful records may be submitted again | Retry only failed records |
| Increasing consumer concurrency without capacity analysis | Shared read limits or downstream services may become bottlenecks | Inspect read capacity and dependencies |
| Assuming on-demand mode prevents throttling | Service limits and uneven traffic still matter | Monitor throttling and traffic distribution |
| Treating iterator age as an exact backlog count | It measures record age, not pending record quantity | Combine lag with throughput and processing metrics |
| Scaling shards without reviewing partition keys | Hot-key traffic may remain concentrated | Fix distribution and reassess ordering |
| Using aggressive retry loops | Retries amplify capacity pressure | Apply bounded exponential backoff with jitter |
| Alerting on isolated spikes only | Transient bursts create noisy alerts | Use sustained evaluation periods and workload-specific thresholds |

## Key Takeaways

- Monitor incoming records, incoming bytes, and throttling together; record count alone does not describe throughput pressure.
- Aggregate metrics can hide hot shards, so use shard-level monitoring when partition-key distribution is a concern.
- `PutRecords` can partially succeed; inspect and retry failed records individually.
- Shared-throughput consumers compete for read capacity, while enhanced fan-out provides dedicated consumer throughput.
- Treat throttling, iterator age, producer retries, and application processing metrics as complementary signals when diagnosing capacity problems.