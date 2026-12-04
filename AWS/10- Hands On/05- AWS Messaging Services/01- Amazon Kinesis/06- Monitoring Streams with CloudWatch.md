# 06- Monitoring Streams with CloudWatch

## Overview

Amazon Kinesis Data Streams integrates with Amazon CloudWatch to expose operational metrics about stream ingestion, consumption, throughput, and service-side throttling. These metrics help backend and data engineering teams detect ingestion failures, identify consumer lag, investigate shard saturation, and make capacity decisions.

Monitoring is essential because a Kinesis stream can remain in an `ACTIVE` state while applications are experiencing serious processing problems. Producers may be throttled, consumers may fall behind, and records may approach their retention limit without the stream itself becoming unavailable.

A production monitoring strategy should cover three layers:

| Layer | What to monitor | Primary concern |
|---|---|---|
| Stream ingestion | Incoming records, incoming bytes, write throttling | Can producers publish reliably? |
| Stream consumption | Outgoing records, outgoing bytes, iterator age, read throttling | Can consumers keep up? |
| Application processing | Processing duration, failures, checkpoint progress, business outcomes | Are records being processed correctly? |

Kinesis publishes service metrics to the CloudWatch namespace:

```text
AWS/Kinesis
```

CloudWatch service metrics are useful for infrastructure-level visibility, but they do not prove that a consumer successfully completed its business operation. Application-level metrics must complement them.

## CloudWatch Monitoring Architecture

A typical monitoring architecture combines Kinesis service metrics, application metrics, dashboards, and alarms.

```mermaid
flowchart TD
    P[Producers] --> K[Kinesis Data Stream]
    K --> C[Consumers]
    C --> DB[(PostgreSQL)]
    C --> A[Application Metrics]

    K --> CW[Amazon CloudWatch]
    A --> CW

    CW --> D[CloudWatch Dashboard]
    CW --> AL[CloudWatch Alarms]

    AL --> SNS[Amazon SNS]
    SNS --> N[Operations Notification]
```

The monitoring flow is:

1. Producers publish records to a Kinesis stream.
2. Kinesis publishes ingestion and throughput metrics to CloudWatch.
3. Consumers read records and publish application-level processing metrics.
4. CloudWatch collects both service and application metrics.
5. Dashboards expose operational trends.
6. Alarms notify operators when configured thresholds are breached.

For production systems, infrastructure metrics and application metrics should be correlated using consistent dimensions such as environment, service, stream, and consumer name.

## Understanding Kinesis CloudWatch Metrics

Kinesis Data Streams publishes metrics at the stream level by default. Additional shard-level metrics can be enabled through enhanced shard-level monitoring.

### Core stream metrics

The following metrics are commonly used to monitor stream ingestion and consumption.

| Metric | Description | Recommended statistic |
|---|---|---|
| `IncomingRecords` | Number of records successfully written to the stream | `Sum` |
| `IncomingBytes` | Number of bytes successfully written to the stream | `Sum` |
| `OutgoingRecords` | Number of records retrieved by consumers | `Sum` |
| `OutgoingBytes` | Number of bytes retrieved by consumers | `Sum` |
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by a `GetRecords` call relative to the current time | `Maximum` |
| `WriteProvisionedThroughputExceeded` | Number of write requests throttled due to provisioned throughput limits | `Sum` |
| `ReadProvisionedThroughputExceeded` | Number of read requests throttled due to provisioned throughput limits | `Sum` |
| `PutRecord.Success` | Successful `PutRecord` operations | `Sum` |
| `PutRecords.SuccessfulRecords` | Records successfully written through `PutRecords` | `Sum` |
| `PutRecords.FailedRecords` | Records that failed during `PutRecords` requests | `Sum` |

Metric availability and dimensions can vary by operation, stream configuration, and monitoring level. Confirm the metrics available for the stream before building alarms around them.

### Ingestion metrics

Ingestion metrics help identify producer-side problems.

**IncomingRecords**

Measures the number of records successfully added to the stream.

Use it to:
- Understand ingestion volume.
- Identify sudden drops in producer activity.
- Detect unexpected traffic spikes.
- Compare actual ingestion against expected workload patterns.

**IncomingBytes**

Measures the volume of data successfully written.

Use it to:
- Estimate ingestion throughput.
- Detect payload-size changes.
- Identify sustained write-volume increases.
- Support provisioned capacity planning.

A sudden increase in `IncomingRecords` without a corresponding increase in `IncomingBytes` may indicate that producers are sending smaller records. The reverse may indicate larger payloads.

### Consumption metrics

Consumption metrics help determine whether consumers are reading records at an acceptable rate.

**OutgoingRecords**

Measures records retrieved through consumer read operations.

**OutgoingBytes**

Measures the amount of data retrieved by consumers.

These metrics help identify changes in consumer activity, but they do not prove that records were successfully processed or committed to a downstream database.

For example, a consumer may retrieve 10,000 records, fail while writing them to PostgreSQL, and retrieve them again later. The retrieval metrics can increase even though business processing has not completed.

### Consumer lag: Iterator age

`GetRecords.IteratorAgeMilliseconds` is one of the most important Kinesis consumer health metrics.

It measures the age of the last record returned by a `GetRecords` call relative to the time the metric is emitted.

A rising iterator age indicates that a consumer is reading increasingly old records.

For example:

| Iterator age | Interpretation |
|---:|---|
| 0–1,000 ms | Consumer is close to real time |
| 1,000–30,000 ms | Some processing delay |
| 30,000–300,000 ms | Significant lag for latency-sensitive workloads |
| Above 300,000 ms | Potential backlog requiring investigation |

These values are illustrative operational thresholds, not AWS service limits. Define acceptable lag based on application latency requirements and retention configuration.

A consumer can experience high iterator age because of:

- Insufficient consumer processing capacity.
- Slow database operations.
- Downstream API latency.
- Excessive retry behavior.
- Consumer crashes or restarts.
- Read throttling.
- Poor partition-key distribution.
- Long-running processing inside the polling loop.

For consumers using `GetRecords`, monitor iterator age alongside application processing metrics.

Do not assume that a low iterator age proves successful business processing. The consumer might retrieve records quickly and then fail downstream.

### Throughput throttling metrics

Kinesis enforces throughput limits based on the stream's capacity mode and shard configuration.

| Metric | Indicates | Typical investigation |
|---|---|---|
| `WriteProvisionedThroughputExceeded` | Write throughput exceeded provisioned capacity | Shard capacity, hot partition keys, producer rate |
| `ReadProvisionedThroughputExceeded` | Shared read throughput exceeded | Consumer count, polling frequency, read distribution |

A nonzero throttling metric does not automatically mean the entire stream is unhealthy. However, sustained throttling can increase producer retries, consumer lag, and application latency.

For provisioned streams, investigate whether the affected shard requires more capacity or whether traffic is unevenly distributed.

For on-demand streams, investigate traffic spikes, service quotas, and partition-key distribution rather than assuming capacity is unlimited.

## Discover Available Metrics with AWS CLI

Before creating dashboards or alarms, inspect the metrics published for the stream.

### List Kinesis metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --region ap-south-1
```

Filter metrics by name:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --region ap-south-1
```

Inspect consumer lag metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --region ap-south-1
```

Metric discovery can be affected by CloudWatch metric publication and recent activity. A metric may not appear immediately if the stream has not generated the relevant measurements.

### Understand metric dimensions

CloudWatch dimensions identify the resource associated with a metric.

A stream-level metric commonly uses:

```text
StreamName
```

Enhanced shard-level monitoring can expose metrics with additional dimensions, including shard identifiers.

Inspect the dimensions returned by `list-metrics` instead of assuming that every metric supports the same dimension set.

Example response structure:

```json
{
  "Metrics": [
    {
      "Namespace": "AWS/Kinesis",
      "MetricName": "IncomingRecords",
      "Dimensions": [
        {
          "Name": "StreamName",
          "Value": "orders-stream"
        }
      ]
    }
  ]
}
```

Use the exact metric name and dimensions when querying or creating alarms.

## Retrieve Metrics with GetMetricStatistics

`get-metric-statistics` retrieves historical data for a single metric.

### Query incoming records

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value=orders-stream \
    --start-time 2026-11-21T10:00:00Z \
    --end-time 2026-11-21T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--namespace` | CloudWatch namespace |
| `--metric-name` | Metric to retrieve |
| `--dimensions` | Stream or shard dimensions |
| `--start-time` | Beginning of the query interval |
| `--end-time` | End of the query interval |
| `--period` | Aggregation interval in seconds |
| `--statistics` | Statistic such as `Sum`, `Average`, or `Maximum` |

For count and byte metrics, `Sum` is generally useful for measuring total activity during an interval.

For latency or lag metrics, `Maximum` can reveal the worst observed value in the interval.

### Query consumer iterator age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=orders-stream \
    --start-time 2026-11-21T10:00:00Z \
    --end-time 2026-11-21T11:00:00Z \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

The result contains datapoints with timestamps and statistical values.

CloudWatch does not guarantee that datapoints are returned in chronological order. Sort them by timestamp before processing them programmatically.

### Query write throttling

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-stream \
    --start-time 2026-11-21T10:00:00Z \
    --end-time 2026-11-21T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

A sustained nonzero result should trigger an investigation into producer traffic, shard capacity, and partition-key distribution.

## Retrieve Multiple Metrics with GetMetricData

`GetMetricData` is useful when a monitoring process needs multiple metrics in a single API request.

It supports:
- Multiple metric queries.
- Metric math expressions.
- Time-series retrieval.
- Pagination through `NextToken`.

Example:

```bash
aws cloudwatch get-metric-data \
    --metric-data-queries '[
      {
        "Id": "incoming",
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
        "Id": "outgoing",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/Kinesis",
            "MetricName": "OutgoingRecords",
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
    --start-time 2026-11-21T10:00:00Z \
    --end-time 2026-11-21T11:00:00Z \
    --region ap-south-1
```

The response contains a separate result for each query.

Use `GetMetricData` for dashboards, scheduled monitoring jobs, and automated operational reports that need several related metrics.

## Create CloudWatch Alarms

CloudWatch alarms continuously evaluate metric data against configured thresholds.

An alarm can transition between three states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric has breached the configured threshold |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough data to evaluate the alarm |

Alarms are useful for detecting sustained operational problems without requiring engineers to inspect dashboards continuously.

### Create an iterator age alarm

A consumer-lag alarm can detect when a consumer falls behind.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-stream-high-iterator-age \
    --alarm-description "Consumer lag is above the acceptable threshold" \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=orders-stream \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 30000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This configuration evaluates a 60-second period and triggers an alarm when at least two of the last three evaluation periods breach the threshold.

The threshold of 30,000 milliseconds is illustrative. Select a value based on the maximum acceptable processing delay.

The SNS topic must exist, and the identity creating the alarm must have permission to configure the alarm and use the configured action.

### Create a write-throttling alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-stream-write-throttling \
    --alarm-description "Kinesis write throughput is being throttled" \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-stream \
    --statistic Sum \
    --period 60 \
    --evaluation-periods 2 \
    --datapoints-to-alarm 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This alarm detects any reported write throttling in at least one evaluation period.

For workloads with occasional expected throttling, use a more appropriate threshold and evaluation window to reduce unnecessary notifications.

### Create a read-throttling alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-stream-read-throttling \
    --alarm-description "Kinesis read throughput is being throttled" \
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
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

Read throttling should be investigated alongside consumer lag, consumer count, and application processing duration.

### Inspect alarms

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix orders-stream \
    --region ap-south-1
```

Inspect a specific alarm:

```bash
aws cloudwatch describe-alarms \
    --alarm-names orders-stream-high-iterator-age \
    --region ap-south-1
```

### Delete an alarm

```bash
aws cloudwatch delete-alarms \
    --alarm-names orders-stream-high-iterator-age \
    --region ap-south-1
```

Deleting an alarm removes the alarm configuration. It does not delete the Kinesis stream or its data.

## Monitor Application-Level Processing

Kinesis service metrics cannot answer every operational question.

For example, `OutgoingRecords` measures records retrieved by consumers. It does not indicate whether those records were:
- Validated successfully.
- Persisted to PostgreSQL.
- Published to another service.
- Rejected by business rules.
- Processed more than once.

Production consumers should publish application-level metrics.

### Recommended application metrics

| Metric | Type | Purpose |
|---|---|---|
| `RecordsProcessed` | Counter | Successfully processed records |
| `RecordsFailed` | Counter | Records that failed processing |
| `RecordProcessingDuration` | Distribution | Processing latency |
| `ConsumerCheckpointSequence` | Gauge or custom state | Last durably processed sequence |
| `ConsumerBatchSize` | Distribution | Records processed per batch |
| `DatabaseWriteFailures` | Counter | Downstream persistence failures |
| `BusinessEventsPublished` | Counter | Successfully emitted business events |

Avoid using record IDs, customer IDs, or arbitrary partition keys as metric dimensions. High-cardinality dimensions increase metric costs and make monitoring harder to operate.

### Python consumer instrumentation

The following example illustrates application-level instrumentation around a consumer processing function. The metric publisher is intentionally separated from the business processing path.

```python
import logging
import time
from collections.abc import Callable
from typing import Any

import boto3

logger = logging.getLogger(__name__)

cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")

NAMESPACE = "Backend/KinesisConsumer"
STREAM_NAME = "orders-stream"
CONSUMER_NAME = "orders-processor"


def publish_metrics(
    *,
    processed: int,
    failed: int,
    duration_ms: float,
) -> None:
    metrics = [
        {
            "MetricName": "RecordsProcessed",
            "Dimensions": [
                {"Name": "StreamName", "Value": STREAM_NAME},
                {"Name": "ConsumerName", "Value": CONSUMER_NAME},
            ],
            "Unit": "Count",
            "Value": processed,
        },
        {
            "MetricName": "RecordsFailed",
            "Dimensions": [
                {"Name": "StreamName", "Value": STREAM_NAME},
                {"Name": "ConsumerName", "Value": CONSUMER_NAME},
            ],
            "Unit": "Count",
            "Value": failed,
        },
        {
            "MetricName": "RecordProcessingDuration",
            "Dimensions": [
                {"Name": "StreamName", "Value": STREAM_NAME},
                {"Name": "ConsumerName", "Value": CONSUMER_NAME},
            ],
            "Unit": "Milliseconds",
            "Value": duration_ms,
        },
    ]

    cloudwatch.put_metric_data(
        Namespace=NAMESPACE,
        MetricData=metrics,
    )


def process_record(record: dict[str, Any]) -> None:
    """
    Replace this function with application-specific processing.

    Database writes should be transactional and idempotent.
    """
    payload = record["Data"]
    if not payload:
        raise ValueError("Empty record payload")


def process_batch(
    records: list[dict[str, Any]],
    processor: Callable[[dict[str, Any]], None] = process_record,
) -> None:
    processed = 0
    failed = 0
    started_at = time.perf_counter()

    for record in records:
        try:
            processor(record)
            processed += 1
        except Exception:
            failed += 1
            logger.exception(
                "Record processing failed",
                extra={
                    "sequence_number": record.get("SequenceNumber"),
                    "partition_key": record.get("PartitionKey"),
                },
            )

    duration_ms = (time.perf_counter() - started_at) * 1000

    try:
        publish_metrics(
            processed=processed,
            failed=failed,
            duration_ms=duration_ms,
        )
    except Exception:
        logger.exception("Failed to publish CloudWatch application metrics")
```

This is an instrumentation example, not a complete Kinesis consumer implementation.

Production considerations:

- Do not let metric publication failure crash an otherwise healthy consumer.
- Do not log sensitive record payloads.
- Use bounded metric dimensions.
- Aggregate metrics by batch rather than making one CloudWatch API call per record.
- Use a background metrics publisher or a local metrics agent for high-throughput workloads.
- Ensure failed records are not checkpointed as successfully processed.
- Separate retryable failures from permanent validation failures.

For higher-volume systems, consider the CloudWatch Embedded Metric Format or a metrics agent rather than making synchronous `PutMetricData` calls in the record-processing path.

## Monitor Enhanced Shard-Level Metrics

Stream-level metrics can hide uneven traffic distribution.

For example, a stream with several shards may have acceptable aggregate throughput while one shard is consistently throttled.

Enhanced shard-level monitoring provides more granular metrics.

### Enable enhanced shard-level monitoring

Inspect the current monitoring configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Enable shard-level metrics:

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name orders-stream \
    --shard-level-metrics \
        IncomingBytes \
        IncomingRecords \
        OutgoingBytes \
        OutgoingRecords \
        WriteProvisionedThroughputExceeded \
        ReadProvisionedThroughputExceeded \
    --region ap-south-1
```

Inspect the result:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Disable enhanced shard-level metrics when they are no longer required:

```bash
aws kinesis disable-enhanced-monitoring \
    --stream-name orders-stream \
    --shard-level-metrics \
        IncomingBytes \
        IncomingRecords \
        OutgoingBytes \
        OutgoingRecords \
    --region ap-south-1
```

The metrics supplied to the disable operation must match the enhanced metrics configuration being removed.

### Why shard-level monitoring matters

Consider a stream with four shards:

| Shard | Incoming records/sec | Write throttling |
|---|---:|---:|
| Shard 1 | 900 | High |
| Shard 2 | 250 | None |
| Shard 3 | 220 | None |
| Shard 4 | 180 | None |

The stream's average ingestion rate may look acceptable, but Shard 1 is close to or exceeding its provisioned write record limit.

This often indicates a hot partition key.

A hot shard can result from:
- Using a constant partition key.
- Routing most records for one tenant to the same shard.
- Highly skewed customer traffic.
- An unsuitable partition-key strategy.

Possible remedies include:
- Distributing records across more partition keys.
- Adding a controlled suffix to partition keys when ordering requirements permit.
- Increasing shard capacity.
- Reviewing the stream's partitioning strategy.
- Moving to on-demand capacity where appropriate.

Changing partition keys can affect ordering guarantees. Do not introduce random partitioning without understanding the ordering requirements of the consuming application.

### Cost considerations

Enhanced shard-level monitoring can increase CloudWatch metric costs because it publishes additional metric time series.

Enable it when shard-level visibility provides operational value, especially during capacity investigations or for streams with uneven traffic.

Review the number of monitored shards and metrics as the stream scales.

## Build a CloudWatch Dashboard

A dashboard provides a consolidated view of stream health.

A useful Kinesis dashboard should include:

- Incoming records and bytes.
- Outgoing records and bytes.
- Iterator age.
- Read throttling.
- Write throttling.
- Application processing failures.
- Application processing duration.

### Create a dashboard definition

Create a file named `kinesis-dashboard.json`:

```json
{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Incoming Records",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/Kinesis",
            "IncomingRecords",
            "StreamName",
            "orders-stream"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Outgoing Records",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/Kinesis",
            "OutgoingRecords",
            "StreamName",
            "orders-stream"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 0,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Consumer Iterator Age",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Maximum",
        "metrics": [
          [
            "AWS/Kinesis",
            "GetRecords.IteratorAgeMilliseconds",
            "StreamName",
            "orders-stream"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Write Throughput Throttling",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/Kinesis",
            "WriteProvisionedThroughputExceeded",
            "StreamName",
            "orders-stream"
          ]
        ]
      }
    }
  ]
}
```

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name orders-kinesis-monitoring \
    --dashboard-body file://kinesis-dashboard.json \
    --region ap-south-1
```

Inspect dashboards:

```bash
aws cloudwatch list-dashboards \
    --dashboard-name-prefix orders \
    --region ap-south-1
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names orders-kinesis-monitoring \
    --region ap-south-1
```

Dashboard widgets should use the same Region as the stream metrics. For multi-Region architectures, create separate views or explicitly configure widgets for each Region.

## Monitor Consumer Lag and Retention Risk

Consumer lag is not only a latency concern. It can become a data-loss risk when records approach the stream's retention boundary.

Kinesis retains records for a configurable period. If a consumer remains behind longer than the configured retention period, records can expire before they are processed.

A production monitoring strategy should therefore compare:

- Current iterator age.
- Configured stream retention.
- Expected recovery time.
- Consumer processing throughput.
- Incoming record rate.

For example, if a stream retains records for 24 hours and a consumer has been unavailable for 20 hours, the remaining recovery window is limited.

An operational response should prioritize restoring processing capacity before the oldest unprocessed records expire.

### Retention-aware alerting

Use multiple thresholds:

| Condition | Example response |
|---|---|
| Iterator age exceeds normal latency target | Investigate consumer performance |
| Iterator age continues increasing | Scale consumers or resolve downstream bottleneck |
| Iterator age approaches a significant portion of retention | Escalate recovery priority |
| Iterator age approaches retention boundary | Trigger incident response and assess data recovery options |

Do not rely on a single fixed iterator-age threshold for every stream. A real-time payment event stream and a batch analytics stream have different latency requirements.

For streams with extended retention, alert thresholds should still reflect business recovery objectives rather than simply the maximum retention period.

## Monitor Kinesis with Python and Boto3

Boto3 can retrieve CloudWatch metrics and support scheduled operational checks.

### Retrieve incoming records

```python
from datetime import datetime, timedelta, timezone

import boto3

cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")

end_time = datetime.now(timezone.utc)
start_time = end_time - timedelta(hours=1)

response = cloudwatch.get_metric_statistics(
    Namespace="AWS/Kinesis",
    MetricName="IncomingRecords",
    Dimensions=[
        {
            "Name": "StreamName",
            "Value": "orders-stream",
        }
    ],
    StartTime=start_time,
    EndTime=end_time,
    Period=60,
    Statistics=["Sum"],
)

datapoints = sorted(
    response["Datapoints"],
    key=lambda item: item["Timestamp"],
)

for datapoint in datapoints:
    print(
        datapoint["Timestamp"],
        datapoint["Sum"],
    )
```

### Retrieve multiple metrics with GetMetricData

```python
from datetime import datetime, timedelta, timezone

import boto3

cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")

end_time = datetime.now(timezone.utc)
start_time = end_time - timedelta(hours=1)

queries = [
    {
        "Id": "incoming",
        "MetricStat": {
            "Metric": {
                "Namespace": "AWS/Kinesis",
                "MetricName": "IncomingRecords",
                "Dimensions": [
                    {
                        "Name": "StreamName",
                        "Value": "orders-stream",
                    }
                ],
            },
            "Period": 60,
            "Stat": "Sum",
        },
        "ReturnData": True,
    },
    {
        "Id": "iterator_age",
        "MetricStat": {
            "Metric": {
                "Namespace": "AWS/Kinesis",
                "MetricName": "GetRecords.IteratorAgeMilliseconds",
                "Dimensions": [
                    {
                        "Name": "StreamName",
                        "Value": "orders-stream",
                    }
                ],
            },
            "Period": 60,
            "Stat": "Maximum",
        },
        "ReturnData": True,
    },
]

response = cloudwatch.get_metric_data(
    MetricDataQueries=queries,
    StartTime=start_time,
    EndTime=end_time,
)

for result in response["MetricDataResults"]:
    print(f"Metric: {result['Id']}")
    print(f"Status: {result['StatusCode']}")

    for timestamp, value in zip(
        result["Timestamps"],
        result["Values"],
    ):
        print(timestamp, value)
```

For production monitoring jobs:

- Handle `NextToken` when more results are available.
- Check each query's `StatusCode`.
- Use bounded time ranges.
- Handle API throttling and transient failures.
- Reuse Boto3 clients.
- Avoid querying every metric at very short intervals without a clear operational need.

## Monitor Kinesis in a Django or FastAPI Backend

A backend application often consumes Kinesis records and persists them to PostgreSQL or publishes them to other services.

A useful monitoring architecture separates infrastructure metrics from business processing metrics.

```mermaid
flowchart LR
    K[Kinesis Stream] --> W[Python Consumer Worker]
    W --> V[Validation]
    V --> DB[(PostgreSQL)]
    V --> R[Redis or Downstream Service]

    W --> M[Application Metrics]
    M --> CW[CloudWatch]

    K --> CW
    CW --> A[CloudWatch Alarms]
    A --> SNS[Amazon SNS]
```

For a Django or FastAPI service, monitor:

- Number of records processed per interval.
- Number of failed records.
- Database transaction duration.
- Downstream API latency.
- Consumer restart count.
- Last successfully committed checkpoint.
- Time since the last successful processing operation.

A consumer should not advance its durable checkpoint before the corresponding business operation has completed successfully.

For example, a consumer that writes records to PostgreSQL should use a transaction:

```python
def process_event(event: dict, repository) -> None:
    event_id = event["event_id"]

    with repository.transaction():
        if repository.event_already_processed(event_id):
            return

        repository.persist_event(event)
        repository.mark_event_processed(event_id)
```

The repository implementation should ensure that the event uniqueness check and persistence operation are protected by appropriate database constraints and transaction semantics.

This is important because Kinesis consumers can replay records after restarts, checkpoint recovery, or retry operations.

Monitoring should distinguish:
- Records retrieved from Kinesis.
- Records successfully processed.
- Records durably committed.
- Records intentionally rejected.
- Records pending retry or manual investigation.

## CloudWatch Monitoring and Consumer Scaling

Monitoring data can support consumer scaling decisions.

For example, if incoming traffic increases while iterator age continuously rises, consumer processing capacity may be insufficient.

However, increasing the number of consumers is not always the correct response.

First identify the bottleneck:

| Observation | Potential bottleneck | Investigation |
|---|---|---|
| High iterator age, low CPU | Database or downstream dependency | Database latency, connection pool, API response time |
| High iterator age, high CPU | Consumer processing capacity | Profiling, batch size, worker concurrency |
| Read throttling | Shared read throughput | Consumer architecture, enhanced fan-out |
| Write throttling | Stream ingestion capacity | Shards, hot partition keys, producer rate |
| High processing failures | Application logic or dependency failure | Logs, validation, retries, database errors |
| Low incoming records, high iterator age | Producer inactivity or consumer issue | Producer health and checkpoint progress |

### Shared throughput and enhanced fan-out

With shared throughput, consumers share the read throughput available for a shard.

When multiple independent consumers require predictable read capacity, enhanced fan-out can provide dedicated throughput per registered consumer.

Enhanced fan-out consumers use `SubscribeToShard` rather than the ordinary polling model.

Monitoring should account for the consumer API being used. Do not assume that metrics associated with `GetRecords` describe every enhanced fan-out consumer operation.

### Scaling considerations

When scaling consumers:
- Ensure the consumer framework handles shard assignment correctly.
- Use Kinesis Client Library (KCL) when automatic shard coordination and checkpointing are required.
- Avoid multiple workers independently processing the same shard without coordination.
- Consider database connection limits before increasing worker count.
- Measure downstream throughput before scaling.
- Monitor iterator age after every scaling change.

More workers do not necessarily mean more processing throughput. A database connection pool or external API may become the new bottleneck.

## Monitoring with Kinesis Client Library

For production consumers using Kinesis Client Library, monitor both Kinesis service metrics and consumer coordination behavior.

KCL provides features such as:
- Shard lease management.
- Worker coordination.
- Checkpointing.
- Shard lifecycle handling.
- Recovery after worker failures.

Useful application-level measurements include:

| Measurement | Operational value |
|---|---|
| Lease assignment | Detect uneven shard distribution |
| Checkpoint progress | Verify durable processing progress |
| Record processing duration | Identify slow processing |
| Lease loss or reassignment | Detect worker instability |
| Shard processing errors | Identify problematic shards |
| Time since last checkpoint | Detect stalled consumers |

KCL application metrics and CloudWatch service metrics serve different purposes. A healthy stream does not guarantee healthy shard assignment or successful application processing.

## CloudWatch Logs and Structured Logging

Metrics show trends, while logs provide the details needed to investigate individual failures.

Consumer applications should emit structured logs with useful correlation fields.

Example:

```python
import logging

logger = logging.getLogger(__name__)


def log_processing_failure(
    *,
    stream_name: str,
    shard_id: str,
    sequence_number: str,
    event_id: str,
    error: Exception,
) -> None:
    logger.exception(
        "Kinesis record processing failed",
        extra={
            "stream_name": stream_name,
            "shard_id": shard_id,
            "sequence_number": sequence_number,
            "event_id": event_id,
            "error_type": type(error).__name__,
        },
    )
```

Avoid logging full message bodies when they may contain credentials, personal information, financial data, or other sensitive content.

Use CloudWatch Logs Insights to investigate consumer failures and correlate them with alarm timestamps.

A useful operational workflow is:

1. Identify the affected stream and alarm.
2. Check iterator age and throttling metrics.
3. Locate the consumer worker responsible for the affected shard.
4. Search structured logs for processing errors.
5. Check database and downstream dependency health.
6. Verify checkpoint progress.
7. Confirm that lag decreases after remediation.

## IAM Permissions for Monitoring

Monitoring tools should use least-privilege IAM permissions.

A read-only monitoring role may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadKinesisStreamMetadata",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStream",
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
    },
    {
      "Sid": "ReadCloudWatchMetrics",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:ListMetrics",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:GetMetricData",
        "cloudwatch:DescribeAlarms"
      ],
      "Resource": "*"
    }
  ]
}
```

CloudWatch metric read operations generally require wildcard resource scope because these APIs do not support the same resource-level restrictions as Kinesis stream operations.

Creating or modifying alarms requires additional permissions such as:

```text
cloudwatch:PutMetricAlarm
cloudwatch:DeleteAlarms
```

If the monitoring system publishes custom metrics, it also needs:

```text
cloudwatch:PutMetricData
```

Use IAM roles for workloads running on EC2, ECS, EKS, or Lambda rather than embedding long-lived AWS access keys.

## Monitoring, Availability, and Disaster Recovery

Monitoring should support recovery, not just alerting.

A production Kinesis system should define operational objectives for:
- Maximum acceptable consumer lag.
- Maximum recovery time.
- Maximum acceptable record processing failure rate.
- Minimum retention required for recovery.
- Expected ingestion and consumption throughput.
- Regional recovery requirements.

### Recovery considerations

If a consumer falls behind:

1. Confirm whether the stream is still receiving records.
2. Check iterator age and read throttling.
3. Inspect consumer health and checkpoint progress.
4. Identify downstream bottlenecks.
5. Restore or scale processing capacity.
6. Verify that the consumer is catching up.
7. Confirm that records are being committed successfully.

For prolonged outages, assess whether the configured retention period is sufficient to replay unprocessed records.

For longer-term recovery requirements, consider archiving records to Amazon S3 using an appropriate delivery or processing architecture.

### Multi-Region monitoring

For multi-Region systems:
- Monitor each Region independently.
- Use Region-specific dashboards and alarms.
- Include stream and Region identity in operational notifications.
- Monitor replication or forwarding pipelines separately.
- Test recovery procedures rather than assuming that a second Region is automatically ready.

CloudWatch metrics are Region-specific. A centralized operational dashboard must explicitly query the relevant Regions.

## Cost Considerations

CloudWatch monitoring introduces costs based on the metrics, alarms, dashboards, logs, and API usage configured.

Important cost drivers include:

| Component | Cost consideration |
|---|---|
| Standard service metrics | Review applicable AWS metric pricing and service inclusion |
| Enhanced shard-level monitoring | Additional metric time series |
| Custom metrics | Number of custom metrics and dimensions |
| CloudWatch alarms | Number and type of alarms |
| Dashboards | Dashboard pricing and usage |
| CloudWatch Logs | Ingestion, storage, and query volume |
| API requests | Monitoring frequency and request volume |

Control monitoring costs by:

- Avoiding unnecessary high-cardinality custom dimensions.
- Enabling enhanced monitoring only when it provides useful visibility.
- Aggregating application metrics before publishing.
- Using appropriate metric periods.
- Retaining logs according to operational and compliance requirements.
- Removing obsolete alarms and dashboards.
- Reviewing CloudWatch usage as the number of streams and shards grows.

Do not reduce monitoring coverage solely to lower costs. Prioritize metrics that protect data durability, processing latency, and service availability.

## Common Mistakes and Production Pitfalls

### Monitoring only IncomingRecords

Incoming activity does not prove that consumers are processing records.

**Better approach:** Monitor incoming records, outgoing records, iterator age, processing success, and checkpoint progress together.

### Treating OutgoingRecords as processed records

The metric measures retrieval, not successful business processing.

**Better approach:** Publish application-level success and failure metrics after processing and persistence.

### Ignoring iterator age

A consumer can remain connected while falling increasingly behind.

**Better approach:** Create iterator-age alarms using thresholds based on application latency and retention requirements.

### Monitoring only stream-level metrics

Aggregate metrics can hide hot shards.

**Better approach:** Enable enhanced shard-level monitoring when investigating uneven traffic or throttling.

### Scaling consumers without identifying the bottleneck

Additional workers can overload PostgreSQL or downstream APIs.

**Better approach:** Correlate iterator age with CPU, database latency, connection-pool utilization, and downstream response times.

### Treating missing metrics as healthy

A missing datapoint can mean no traffic, delayed publication, an inactive consumer, or a query configuration problem.

**Better approach:** Configure missing-data treatment according to workload behavior and monitor consumer liveness separately.

### Creating alarms with overly aggressive thresholds

Short-lived spikes can produce noisy alerts.

**Better approach:** Use multiple evaluation periods, appropriate datapoints-to-alarm settings, and thresholds based on actual service objectives.

### Using high-cardinality metric dimensions

Adding event IDs, user IDs, or arbitrary partition keys can create excessive metric time series.

**Better approach:** Use bounded dimensions such as environment, stream, service, and consumer group.

### Assuming monitoring guarantees recovery

An alarm only reports a condition. It does not automatically restore processing capacity or recover expired records.

**Better approach:** Connect alarms to documented runbooks, escalation procedures, and tested recovery mechanisms.

## Production Monitoring Checklist

### Stream health

- [ ] Incoming records and bytes are monitored.
- [ ] Outgoing records and bytes are monitored.
- [ ] Read and write throttling are monitored.
- [ ] Iterator age has workload-specific thresholds.
- [ ] Stream retention is sufficient for the recovery objective.

### Consumer health

- [ ] Application processing success and failure metrics are published.
- [ ] Checkpoint progress is observable.
- [ ] Database and downstream dependency latency are monitored.
- [ ] Consumer restarts and shard reassignment are observable.
- [ ] Processing failures do not silently advance checkpoints.

### CloudWatch configuration

- [ ] Dashboards cover ingestion and consumption.
- [ ] Critical alarms notify an operational SNS topic.
- [ ] Missing-data behavior is configured intentionally.
- [ ] Enhanced shard-level monitoring is enabled where justified.
- [ ] Alarm thresholds are tested under realistic load.

### Operations and security

- [ ] Monitoring workloads use IAM roles.
- [ ] Custom metrics avoid sensitive and high-cardinality dimensions.
- [ ] Structured logs contain useful correlation identifiers.
- [ ] Log retention meets operational and compliance requirements.
- [ ] Recovery and replay procedures are documented and tested.
- [ ] CloudWatch costs are reviewed periodically.

## Key Takeaways

- Kinesis CloudWatch metrics provide visibility into ingestion, consumption, throttling, and consumer lag, but they do not prove successful business processing.
- `GetRecords.IteratorAgeMilliseconds` is a critical consumer-health metric and should be monitored against application latency and stream retention requirements.
- Enhanced shard-level monitoring helps identify hot shards and uneven traffic that stream-level aggregates can hide.
- Production consumers should publish application-level metrics for processing success, failures, latency, and durable checkpoint progress.
- Effective monitoring combines CloudWatch dashboards, actionable alarms, structured logs, least-privilege IAM, and tested recovery procedures.