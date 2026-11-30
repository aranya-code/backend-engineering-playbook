# 01- CloudWatch Monitoring and Metrics

## Overview

Amazon Kinesis Data Streams is a managed streaming service for collecting, processing, and distributing real-time data. Production workloads commonly use Kinesis to ingest application events, transaction records, telemetry, logs, and clickstream data.

CloudWatch provides monitoring capabilities for Kinesis Data Streams by exposing stream-level and shard-level metrics, supporting dashboards, alarms, and operational visibility.

Effective monitoring helps engineering teams identify:

- Increased incoming data volume.
- Insufficient shard capacity.
- Read and write throttling.
- Consumer processing delays.
- Iterator age growth.
- Uneven partition-key distribution.
- Consumer failures and processing bottlenecks.
- Data retention and availability risks.

Kinesis monitoring should cover the entire streaming pipeline rather than only stream ingestion. A stream can accept records successfully while downstream consumers fall behind or fail to process them.

## Kinesis Monitoring Architecture

A production Kinesis architecture typically includes producers, Kinesis Data Streams, consumers, and CloudWatch monitoring.

```mermaid
flowchart TD
    A["Application Producers"] --> B["Kinesis Data Streams"]
    B --> C["Shard 1"]
    B --> D["Shard 2"]
    B --> E["Shard N"]
    C --> F["Consumers"]
    D --> F
    E --> F
    F --> G["Database / Data Lake / Analytics"]
    B --> H["CloudWatch Metrics"]
    F --> H
    H --> I["CloudWatch Dashboard"]
    H --> J["CloudWatch Alarms"]
    J --> K["SNS Notifications"]
    K --> L["Operations Team"]
```

Monitoring operates across several layers:

| Layer | Monitoring responsibility |
|---|---|
| Producer | PutRecord success, failures, latency, retries |
| Kinesis stream | Incoming and outgoing throughput, throttling |
| Shards | Capacity utilization and traffic distribution |
| Consumer | Processing latency, errors, throughput |
| CloudWatch | Metrics, dashboards, alarms |
| Application | End-to-end processing latency and business failures |

Native Kinesis metrics provide service-level visibility. Application-level metrics are necessary to understand whether events are successfully processed by downstream systems.

## CloudWatch Metrics for Kinesis Data Streams

Kinesis Data Streams publishes metrics under the following CloudWatch namespace:

```text
AWS/Kinesis
```

Metrics are available at different dimensions and monitoring levels depending on the metric and stream configuration.

### Important Stream Metrics

| Metric | Description | Operational significance |
|---|---|---|
| `IncomingBytes` | Number of bytes successfully ingested | Measures incoming data volume |
| `IncomingRecords` | Number of records successfully ingested | Measures producer activity |
| `OutgoingBytes` | Number of bytes retrieved by consumers | Measures read throughput |
| `OutgoingRecords` | Number of records retrieved by consumers | Measures consumer read activity |
| `WriteProvisionedThroughputExceeded` | Write requests rejected due to provisioned throughput limits | Indicates write capacity pressure |
| `ReadProvisionedThroughputExceeded` | Read requests rejected due to provisioned throughput limits | Indicates read capacity pressure |
| `PutRecord.Success` | Successful single-record publishing requests | Measures publishing API success |
| `PutRecords.Success` | Successful records submitted through batch publishing | Measures batch publishing success |
| `PutRecords.FailedRecords` | Records that failed in a `PutRecords` request | Identifies partial batch failures |
| `PutRecords.ThrottledRecords` | Records throttled during batch publishing | Indicates write capacity constraints |
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by a `GetRecords` call | Indicates consumer processing delay |
| `ReadProvisionedThroughputExceeded` | Read throttling events | Indicates insufficient read capacity |

Metric availability and dimensions depend on the Kinesis operation, monitoring configuration, and stream mode.

### Metric Dimensions

Common dimensions include:

| Dimension | Purpose |
|---|---|
| `StreamName` | Identifies the Kinesis stream |
| `StreamName`, `ShardId` | Provides shard-level visibility where supported |
| `StreamName`, `Operation` | Identifies an API operation for applicable metrics |

Do not assume every metric supports every dimension combination. Inspect the actual CloudWatch metric definitions before creating alarms.

## Understanding Important Kinesis Metrics

### IncomingBytes

`IncomingBytes` measures the volume of data successfully ingested into a stream.

Use it to:
- Understand incoming traffic patterns.
- Identify sudden ingestion spikes.
- Estimate shard capacity requirements.
- Detect producer traffic reductions.
- Support capacity planning.

A sudden increase may indicate a traffic spike or an upstream producer issue.

A sudden decrease may indicate application failures, producer throttling, or reduced business activity.

### IncomingRecords

`IncomingRecords` measures successfully ingested records.

Monitor it alongside `IncomingBytes`.

For example:

- High record count with low byte volume indicates many small records.
- Low record count with high byte volume indicates larger records.
- Increasing records without increasing consumer throughput may cause processing delays.

### WriteProvisionedThroughputExceeded

This metric tracks write requests rejected because provisioned throughput limits were exceeded.

Possible causes include:

- Insufficient shard write capacity.
- Uneven partition-key distribution.
- Producer bursts.
- Excessive concurrent publishing.
- Poor batching strategy.

For provisioned capacity, each shard supports up to:

- 1 MB/second or 1,000 records/second for writes.
- 2 MB/second for reads through shared-throughput `GetRecords` consumption.

These are shard-level service limits; effective throughput also depends on record sizes, API behavior, and workload distribution.

### ReadProvisionedThroughputExceeded

This metric identifies read throttling caused by provisioned read throughput constraints.

Possible causes include:

- Too many consumers reading the same shard.
- Excessive `GetRecords` request frequency.
- High consumer concurrency.
- Insufficient shard read capacity.
- Inefficient polling behavior.

For shared-throughput `GetRecords`, consumers share the shard's read capacity. Enhanced fan-out provides dedicated read throughput per registered consumer.

### GetRecords.IteratorAgeMilliseconds

Iterator age is one of the most important metrics for consumer health.

It measures the age of the last record returned by a `GetRecords` call.

A growing iterator age indicates that a consumer is falling behind the stream.

Possible causes include:

- Slow event processing.
- Database bottlenecks.
- Downstream API latency.
- Insufficient consumer concurrency.
- Consumer crashes.
- Read throttling.
- Inefficient batch processing.

For a healthy real-time pipeline, iterator age should remain within the application's processing latency objective.

A sustained increase should trigger investigation before the stream approaches its retention boundary.

## Monitoring Shard-Level Performance

Kinesis Data Streams distributes records across shards using partition keys.

A stream with multiple shards can still experience uneven traffic when partition keys are poorly distributed.

Shard-level metrics help identify hot shards and uneven workload distribution.

### Shard-Level Monitoring

Monitor:
- Incoming bytes per shard.
- Incoming records per shard.
- Outgoing bytes per shard.
- Read throttling.
- Write throttling.
- Consumer iterator age where applicable.

Example architecture:

```mermaid
flowchart TD
    A["Producer Applications"] --> B["Partition Key"]
    B --> C["Kinesis Stream"]
    C --> D["Shard 1"]
    C --> E["Shard 2"]
    C --> F["Shard 3"]
    D --> G["Low Traffic"]
    E --> H["High Traffic - Hot Shard"]
    F --> I["Normal Traffic"]
```

A hot shard can throttle requests even when the overall stream has unused capacity.

### Detecting Uneven Distribution

Compare shard-level metrics over the same time interval.

Look for:
- One shard receiving substantially more records.
- Uneven byte distribution.
- Throttling isolated to individual shards.
- Consumer lag concentrated around specific shards.

Possible remediation:
- Improve partition-key distribution.
- Avoid using highly concentrated keys.
- Increase shard capacity when overall provisioned capacity is insufficient.
- Review partition-key cardinality.
- Evaluate on-demand capacity mode where appropriate.

Adding shards does not automatically solve every hot-key problem. A single partition key continues to map to a single shard at a given point in time.

## Monitoring Kinesis Consumers

Kinesis consumer monitoring must include both service-level and application-level metrics.

### Shared-Throughput Consumers

Consumers using `GetRecords` share the read throughput available on each shard.

Monitor:
- `GetRecords.IteratorAgeMilliseconds`.
- `ReadProvisionedThroughputExceeded`.
- `GetRecords` request frequency.
- Records retrieved per request.
- Consumer processing duration.

Multiple consumers reading the same shard can compete for available read throughput.

### Enhanced Fan-Out Consumers

Enhanced fan-out provides dedicated read throughput for registered consumers.

Each registered consumer receives dedicated throughput per shard, reducing competition with other consumers.

Monitor:
- Consumer registration and status.
- Subscribe-to-shard behavior.
- Consumer processing latency.
- Application processing failures.
- Iterator age and lag.
- Downstream dependency health.

Enhanced fan-out does not eliminate application-level processing bottlenecks.

### Application-Level Consumer Metrics

CloudWatch native metrics cannot fully describe business processing.

Publish custom metrics such as:

| Metric | Purpose |
|---|---|
| `RecordsProcessed` | Number of records successfully processed |
| `ProcessingErrors` | Number of processing failures |
| `ProcessingDuration` | Time spent processing records |
| `DatabaseWriteFailures` | Downstream database failures |
| `ConsumerLagSeconds` | Application-level processing lag |
| `DuplicateEvents` | Duplicate event detection |
| `DeadLetterRecords` | Records routed to a failure destination |

Use structured logs with:
- Stream name.
- Shard ID.
- Sequence number.
- Partition key where safe.
- Consumer name.
- Event ID.
- Processing duration.
- Error classification.

Avoid high-cardinality CloudWatch metric dimensions such as unique event IDs or arbitrary partition keys.

## Querying Kinesis Metrics with AWS CLI

### List Available Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/Kinesis \
  --dimensions Name=StreamName,Value=orders-stream \
  --region ap-south-1
```

Use this command to inspect available metric names and dimensions.

### Retrieve Incoming Records

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name IncomingRecords \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 60 \
  --statistics Sum \
  --region ap-south-1
```

`IncomingRecords` is a count metric. Use `Sum` to calculate records ingested during the selected period.

### Retrieve Incoming Bytes

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name IncomingBytes \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 60 \
  --statistics Sum \
  --region ap-south-1
```

### Retrieve Write Throttling Metrics

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 60 \
  --statistics Sum \
  --region ap-south-1
```

A nonzero value indicates write throughput exceeded events during the period.

### Retrieve Iterator Age

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 60 \
  --statistics Maximum \
  --region ap-south-1
```

Use `Maximum` to identify the worst observed consumer lag during each period.

### Query Metrics Using Metric Statistics

For production automation, prefer `get-metric-data` when retrieving multiple metrics or performing metric calculations.

Example:

```bash
aws cloudwatch get-metric-data \
  --metric-data-queries '[
    {
      "Id": "incoming_records",
      "MetricStat": {
        "Metric": {
          "Namespace": "AWS/Kinesis",
          "MetricName": "IncomingRecords",
          "Dimensions": [
            {
              "Name": "StreamName",
              "Value": "orders-stream"
            }
          ]
        },
        "Period": 60,
        "Stat": "Sum"
      },
      "ReturnData": true
    },
    {
      "Id": "incoming_bytes",
      "MetricStat": {
        "Metric": {
          "Namespace": "AWS/Kinesis",
          "MetricName": "IncomingBytes",
          "Dimensions": [
            {
              "Name": "StreamName",
              "Value": "orders-stream"
            }
          ]
        },
        "Period": 60,
        "Stat": "Sum"
      },
      "ReturnData": true
    }
  ]' \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --region ap-south-1
```

For automated monitoring, generate timestamps dynamically rather than hardcoding them.

## Creating CloudWatch Alarms

CloudWatch alarms evaluate metric values over configured periods and transition between alarm states.

Typical states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric violates the configured threshold |
| `INSUFFICIENT_DATA` | Not enough metric data is available |

### Alarm for Write Throttling

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-write-throttling \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

This alarm detects nonzero write throttling over the evaluation periods.

### Alarm for Consumer Iterator Age

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-consumer-lag \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 3 \
  --threshold 60000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

The threshold of 60,000 milliseconds represents one minute of iterator age. Choose a threshold based on the application's latency objective and retention requirements.

### Alarm for Incoming Traffic Reduction

A sudden reduction in incoming records may indicate producer failure.

A simple static threshold can detect a sustained reduction:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-low-ingestion \
  --namespace AWS/Kinesis \
  --metric-name IncomingRecords \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 10 \
  --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

This example is appropriate only when the stream is expected to receive records continuously. For event-driven or irregular workloads, use workload-aware thresholds or anomaly detection to avoid false alarms.

## CloudWatch Dashboard Design

A production dashboard should provide a consolidated view of stream ingestion, capacity, and consumer health.

Recommended dashboard sections:

| Dashboard section | Metrics |
|---|---|
| Ingestion | `IncomingRecords`, `IncomingBytes` |
| Consumption | `OutgoingRecords`, `OutgoingBytes` |
| Write capacity | `WriteProvisionedThroughputExceeded` |
| Read capacity | `ReadProvisionedThroughputExceeded` |
| Consumer lag | `GetRecords.IteratorAgeMilliseconds` |
| Publishing reliability | `PutRecord.Success`, `PutRecords.Success`, `PutRecords.FailedRecords` |
| Shard utilization | Shard-level incoming and outgoing metrics |
| Application health | Processing errors, duration, downstream failures |

Example dashboard widget definition:

```json
{
  "type": "metric",
  "width": 12,
  "height": 6,
  "properties": {
    "title": "Kinesis Incoming Records",
    "view": "timeSeries",
    "region": "ap-south-1",
    "metrics": [
      [
        "AWS/Kinesis",
        "IncomingRecords",
        "StreamName",
        "orders-stream",
        {
          "stat": "Sum",
          "period": 60
        }
      ]
    ]
  }
}
```

Create or update the dashboard:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name kinesis-production-dashboard \
  --dashboard-body file://dashboard.json \
  --region ap-south-1
```

Keep dashboards focused on actionable signals rather than displaying every available metric.

## Kinesis Capacity and Performance Monitoring

### Provisioned Capacity

For provisioned streams, monitor shard-level throughput against shard limits.

A shard supports up to:
- 1 MB/second or 1,000 records/second for writes.
- 2 MB/second for shared-throughput reads.

These limits are independent constraints. A workload can exceed the record-rate limit even when byte throughput remains low.

Monitor both record and byte volume.

### On-Demand Capacity

On-demand streams automatically manage capacity based on traffic patterns, subject to service quotas and scaling behavior.

Monitor:
- Incoming traffic.
- Throttling.
- Consumer lag.
- Traffic bursts.
- Capacity-related service metrics.
- Application processing throughput.

On-demand mode reduces manual shard management but does not eliminate the need for monitoring.

### Detecting Hot Shards

A hot shard occurs when a disproportionate amount of traffic maps to one shard.

Symptoms include:
- Shard-specific write throttling.
- Uneven incoming records.
- Uneven incoming bytes.
- Consumer lag concentrated on particular shards.

Remediation:
- Review partition-key distribution.
- Increase partition-key cardinality.
- Avoid highly concentrated partition keys.
- Consider explicit partition-key salting when application ordering requirements permit it.
- Evaluate stream capacity and scaling strategy.

Partition-key changes can affect ordering guarantees. Design them carefully when records belonging to the same business entity must remain ordered.

## Producer Monitoring

Producers commonly use `PutRecord` and `PutRecords`.

Monitor:
- API request latency.
- Successful records.
- Failed records.
- Throttled records.
- Retry count.
- Batch size.
- Serialization failures.

`PutRecords` can return a successful HTTP response while individual records fail. Producers must inspect the response's `FailedRecordCount` and retry failed entries appropriately.

### Producer Metrics in Python

Example using Boto3:

```python
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_event(stream_name: str, event_id: str, payload: bytes) -> None:
    started = time.perf_counter()

    try:
        response = kinesis.put_record(
            StreamName=stream_name,
            Data=payload,
            PartitionKey=event_id,
        )

        latency_ms = (time.perf_counter() - started) * 1000

        logger.info(
            "Kinesis record published",
            extra={
                "stream_name": stream_name,
                "event_id": event_id,
                "shard_id": response["ShardId"],
                "sequence_number": response["SequenceNumber"],
                "latency_ms": latency_ms,
            },
        )

    except (BotoCoreError, ClientError):
        logger.exception(
            "Kinesis publishing failed",
            extra={
                "stream_name": stream_name,
                "event_id": event_id,
            },
        )
        raise
```

In production, use bounded retries, exponential backoff with jitter, and application-level metrics.

Avoid using unbounded or unique event identifiers as CloudWatch dimensions. Keep event identifiers in logs and traces.

## Monitoring and Alerting Best Practices

### Recommended Alarms

| Alarm | Condition | Operational response |
|---|---|---|
| Write throttling | Write throttling metric is nonzero | Investigate shard capacity and partition-key distribution |
| Read throttling | Read throttling metric is nonzero | Review consumer concurrency and read capacity |
| Consumer lag | Iterator age exceeds processing objective | Investigate consumer throughput and downstream dependencies |
| Ingestion drop | Incoming records fall below expected baseline | Check producer availability |
| Processing errors | Application processing failures increase | Investigate consumer exceptions |
| Shard imbalance | One shard receives disproportionate traffic | Review partition-key distribution |
| Downstream failure | Database or API errors increase | Check dependency health and retry behavior |

### Avoiding Alert Fatigue

Production alarms should distinguish between:
- Short-lived traffic spikes.
- Sustained capacity problems.
- Actual data-processing failures.
- Expected periods of inactivity.

Use:
- Multiple evaluation periods.
- Appropriate statistics such as `Sum`, `Average`, and `Maximum`.
- Missing-data treatment aligned with workload behavior.
- Separate warning and critical thresholds.
- SNS or incident-management integrations.

An alarm should represent an actionable operational condition.

## Common Monitoring Mistakes

| Mistake | Impact | Correct approach |
|---|---|---|
| Monitoring only `IncomingRecords` | Consumer failures remain undetected | Monitor ingestion and consumption together |
| Ignoring iterator age | Processing delays accumulate unnoticed | Alarm on consumer lag |
| Monitoring only stream-level metrics | Hot shards remain hidden | Inspect shard-level metrics |
| Ignoring `PutRecords` partial failures | Records are silently lost from the publishing workflow | Inspect individual failed entries |
| Using inappropriate statistics | Traffic or throttling trends are misrepresented | Select statistics based on metric semantics |
| Treating missing data as healthy in every workload | Producer outages may go undetected | Configure missing-data behavior based on expected traffic |
| Using high-cardinality dimensions | Monitoring cost and metric volume increase | Keep metric dimensions bounded |
| Assuming on-demand mode removes throttling risks | Quotas and scaling behavior can still affect workloads | Monitor throttling and capacity signals |
| Monitoring only AWS metrics | Business processing failures remain invisible | Publish application-level metrics |

## Production Operational Recommendations

- Monitor ingestion, consumption, throttling, and iterator age together.
- Track shard-level distribution when using provisioned streams.
- Monitor producer partial failures rather than relying only on HTTP status codes.
- Instrument consumer processing duration and downstream dependency failures.
- Define latency objectives for the streaming pipeline.
- Configure alarms based on workload-specific traffic patterns.
- Use dashboards to correlate stream behavior with application deployments.
- Keep CloudWatch metric dimensions low-cardinality.
- Include monitoring and alarms in Terraform or CloudFormation deployments.
- Test alarm behavior during controlled load and failure scenarios.
- Include stream retention and consumer recovery time in disaster recovery planning.
- Review CloudWatch costs when introducing high-volume custom metrics and dashboards.

## Key Takeaways

- Monitor Kinesis ingestion, consumption, throttling, and iterator age together to understand the complete streaming pipeline.
- Use shard-level metrics to identify hot shards and uneven partition-key distribution.
- Treat `GetRecords.IteratorAgeMilliseconds` as a critical indicator of consumer processing delay.
- Monitor `PutRecords` partial failures and application-level processing metrics in addition to native AWS metrics.
- Design CloudWatch dashboards and alarms around workload-specific reliability objectives and actionable operational conditions.