# 08- CloudWatch Monitoring Commands

## Overview

Amazon Kinesis Data Streams integrates with Amazon CloudWatch to expose operational metrics, monitor stream health, identify throughput bottlenecks, and trigger automated responses to streaming failures.

CloudWatch monitoring is essential for production Kinesis workloads because stream health depends on several independent components:

- Producer throughput and publishing failures.
- Shard-level write and read capacity.
- Consumer processing latency.
- Iterator age and processing lag.
- Throttling and service-side exceptions.
- Enhanced fan-out consumer performance.
- Stream availability and resource state.

Kinesis publishes metrics to the `AWS/Kinesis` CloudWatch namespace. These metrics can be inspected using the AWS CLI, visualized through dashboards, and used to configure CloudWatch alarms.

This document covers practical AWS CLI commands for discovering Kinesis metrics, retrieving metric statistics, monitoring stream and consumer behavior, configuring alarms, and integrating monitoring into backend operations.

## CloudWatch Monitoring Architecture

Kinesis monitoring follows a metric collection and alerting workflow.

```mermaid
flowchart TD
    A[Producers] --> B[Kinesis Data Stream]
    B --> C[Shards]
    C --> D[Consumers]
    B --> E[CloudWatch Metrics]
    D --> E
    E --> F[CloudWatch Alarms]
    F --> G[SNS Notifications]
    F --> H[Operational Automation]
    E --> I[CloudWatch Dashboards]
    G --> J[Operations Team]
```

Kinesis publishes service metrics automatically. Enhanced shard-level monitoring provides additional granularity for supported metrics.

CloudWatch alarms evaluate metric data over configured periods and trigger actions when thresholds are breached.

## CloudWatch Namespace and Dimensions

### Namespace

Kinesis Data Streams publishes metrics under:

```text
AWS/Kinesis
```

Retrieve available metrics using:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --region ap-south-1
```

The output includes metric names and their associated dimensions.

### Metric Dimensions

Dimensions identify the resource or processing context associated with a metric.

Common dimensions include:

| Dimension | Description |
|---|---|
| `StreamName` | Kinesis stream name |
| `ShardId` | Individual shard identifier |
| `ConsumerName` | Registered enhanced fan-out consumer name |

Not every metric supports every dimension. The exact dimension combination must match the metric being queried.

For example, a stream-level metric may use:

```json
[
    {
        "Name": "StreamName",
        "Value": "payment-events"
    }
]
```

A shard-level metric may use:

```json
[
    {
        "Name": "StreamName",
        "Value": "payment-events"
    },
    {
        "Name": "ShardId",
        "Value": "shardId-000000000001"
    }
]
```

A metric query using incorrect or incomplete dimensions may return no datapoints even when the stream is active.

## List Available Metrics

### List All Kinesis Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --region ap-south-1
```

### Filter by Metric Name

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --region ap-south-1
```

### Filter by Stream Name

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=payment-events \
    --region ap-south-1
```

### Filter by Metric and Stream

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --metric-name IncomingBytes \
    --dimensions Name=StreamName,Value=payment-events \
    --region ap-south-1
```

### Inspect Metric Dimensions

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --region ap-south-1 \
    --query 'Metrics[].{Metric:MetricName,Dimensions:Dimensions}' \
    --output json
```

Use `list-metrics` for discovery rather than assuming that every metric is available at every dimension level.

CloudWatch does not retain metric discovery results indefinitely. Metrics that have not reported data recently may no longer appear in metric discovery results. A missing result does not necessarily mean the resource or metric is invalid.

## Important Kinesis CloudWatch Metrics

Kinesis metrics help identify whether the bottleneck is on the producer, stream, shard, or consumer side.

### Incoming Metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `IncomingBytes` | Bytes successfully ingested into the stream | Monitor incoming data volume |
| `IncomingRecords` | Records successfully ingested | Track producer throughput |
| `WriteProvisionedThroughputExceeded` | Write requests exceeding provisioned shard throughput | Detect write throttling |

Use `IncomingBytes` and `IncomingRecords` to understand ingestion patterns and capacity requirements.

### Outgoing Metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `OutgoingBytes` | Bytes retrieved from the stream | Monitor consumer read throughput |
| `OutgoingRecords` | Records retrieved from the stream | Track consumer read activity |
| `ReadProvisionedThroughputExceeded` | Read requests exceeding provisioned read throughput | Detect shared read-capacity throttling |

### Consumer Metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by a `GetRecords` call | Detect consumer lag |
| `SubscribeToShard.RateExceeded` | Enhanced fan-out subscription rate-limit events | Identify subscription throttling |
| `SubscribeToShard.Success` | Successful enhanced fan-out subscription operations | Monitor subscription activity |

The exact metric availability and dimensions depend on the consumer model and monitoring configuration.

### Stream Health Metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `StreamReadProvisionedThroughputExceeded` | Stream-level read throughput exceeded | Detect read-capacity pressure |
| `StreamWriteProvisionedThroughputExceeded` | Stream-level write throughput exceeded | Detect write-capacity pressure |
| `OpenShardCount` | Number of open shards | Monitor stream topology and capacity |

Use stream-level and shard-level metrics together. Aggregate metrics can hide hot shards and uneven partition-key distribution.

## Retrieve Metric Statistics

### GetMetricStatistics

`get-metric-statistics` retrieves metric datapoints over a specified time range.

Example: retrieve incoming records for the previous hour.

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value=payment-events \
    --start-time 2026-11-20T11:00:00Z \
    --end-time 2026-11-20T12:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--namespace` | CloudWatch metric namespace |
| `--metric-name` | Metric to retrieve |
| `--dimensions` | Resource dimensions |
| `--start-time` | Beginning of query interval |
| `--end-time` | End of query interval |
| `--period` | Aggregation interval in seconds |
| `--statistics` | Aggregation method |
| `--region` | AWS Region |

The period must be compatible with CloudWatch metric resolution and retention rules.

### Choose the Correct Statistic

Different metrics require different aggregation methods.

| Statistic | Meaning | Typical use |
|---|---|---|
| `Sum` | Total values during the period | Total records or bytes |
| `Average` | Average value | Average iterator age |
| `Maximum` | Highest observed value | Peak lag or throttling |
| `Minimum` | Lowest observed value | Capacity analysis |
| `SampleCount` | Number of samples | Sampling frequency |

For incoming records, use `Sum` to calculate total ingestion during a period.

For iterator age, use `Maximum` to detect the worst observed consumer lag.

### Retrieve Incoming Bytes

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingBytes \
    --dimensions Name=StreamName,Value=payment-events \
    --start-time 2026-11-20T11:00:00Z \
    --end-time 2026-11-20T12:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

### Retrieve Iterator Age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=payment-events \
    --start-time 2026-11-20T11:00:00Z \
    --end-time 2026-11-20T12:00:00Z \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

A sustained increase in iterator age indicates that a consumer is falling behind the stream.

The metric is useful for detecting delayed processing, but it does not independently explain the cause. Investigate consumer errors, processing duration, downstream database latency, and throttling.

## Metric Math and Throughput Analysis

CloudWatch metric math allows calculations across retrieved metrics without exporting the data.

### Calculate Incoming Records Per Second

If `IncomingRecords` is retrieved using `Sum` over a 60-second period:

\[
\text{RecordsPerSecond} =
\frac{\text{IncomingRecords}}{60}
\]

For example:

```text
IncomingRecords = 120000
Period = 60 seconds

RecordsPerSecond = 2000
```

This represents average ingestion rate over the selected interval, not instantaneous peak throughput.

### Calculate Incoming Bytes Per Second

\[
\text{BytesPerSecond} =
\frac{\text{IncomingBytes}}{\text{PeriodSeconds}}
\]

Use the result to compare ingestion rate with provisioned capacity and investigate sudden traffic increases.

### Inspect Metric Data with GetMetricData

`get-metric-data` supports multiple metric queries in one request and supports metric math expressions.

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
                            "Value": "payment-events"
                        }
                    ]
                },
                "Period": 60,
                "Stat": "Sum"
            },
            "ReturnData": true
        },
        {
            "Id": "records_per_second",
            "Expression": "incoming_records / 60",
            "Label": "Average Incoming Records Per Second",
            "ReturnData": true
        }
    ]' \
    --start-time 2026-11-20T11:00:00Z \
    --end-time 2026-11-20T12:00:00Z \
    --region ap-south-1
```

Use `get-metric-data` when monitoring multiple metrics or calculating derived values.

## Enhanced Shard-Level Monitoring

By default, Kinesis publishes important metrics at stream level. Enhanced shard-level monitoring provides additional visibility into individual shards.

This is useful when aggregate stream metrics look healthy but one shard experiences disproportionate traffic.

### Why Shard-Level Monitoring Matters

Consider a stream with four open shards:

| Shard | Incoming records per second |
|---|---:|
| Shard 0 | 100 |
| Shard 1 | 110 |
| Shard 2 | 120 |
| Shard 3 | 2,000 |

The aggregate stream metric may not immediately reveal that one shard is receiving a disproportionate share of traffic.

This can happen when producers repeatedly use the same partition key or when partition-key distribution is uneven.

### Enable Enhanced Monitoring

Use `enable-enhanced-monitoring` to enable additional monitoring dimensions.

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name payment-events \
    --shard-level-metrics IncomingBytes IncomingRecords \
    --region ap-south-1
```

Supported shard-level metrics include:

- `IncomingBytes`
- `IncomingRecords`
- `OutgoingBytes`
- `OutgoingRecords`
- `WriteProvisionedThroughputExceeded`
- `ReadProvisionedThroughputExceeded`
- `IteratorAgeMilliseconds`
- `ALL`

Use `ALL` when full shard-level visibility is required and the additional monitoring cost is justified.

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name payment-events \
    --shard-level-metrics ALL \
    --region ap-south-1
```

### Describe Enhanced Monitoring Configuration

```bash
aws kinesis describe-stream-summary \
    --stream-name payment-events \
    --region ap-south-1
```

Inspect the monitoring configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name payment-events \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.EnhancedMonitoring'
```

### Disable Enhanced Monitoring

```bash
aws kinesis disable-enhanced-monitoring \
    --stream-name payment-events \
    --shard-level-metrics ALL \
    --region ap-south-1
```

Disable only the additional metrics that are no longer required. Do not assume that disabling enhanced monitoring removes standard stream-level CloudWatch metrics.

Enhanced shard-level monitoring incurs additional CloudWatch metric charges. Evaluate the operational value and cost before enabling it across every stream.

## CloudWatch Alarm Management

CloudWatch alarms evaluate metric data and transition between states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Threshold condition has been breached |
| `INSUFFICIENT_DATA` | CloudWatch cannot determine the state from available data |

Alarms can trigger SNS notifications, incident-management integrations, or supported automated actions.

### Create an Iterator Age Alarm

Consumer lag is a critical signal for real-time processing systems.

Create an alarm when iterator age exceeds 60 seconds.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name payment-events-high-iterator-age \
    --alarm-description "Consumer lag exceeds 60 seconds" \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=payment-events \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 60000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data missing \
    --region ap-south-1
```

This configuration triggers an alarm when at least two of the last three evaluation periods exceed the threshold.

The threshold is an operational example. Set it according to the application's latency objectives and processing SLA.

### Create a Write Throttling Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name payment-events-write-throttling \
    --alarm-description "Kinesis write throughput is being exceeded" \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=payment-events \
    --statistic Sum \
    --period 60 \
    --evaluation-periods 2 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --region ap-south-1
```

This detects periods in which write throughput is exceeded.

For shard-level alarms, use the exact dimensions reported by CloudWatch metric discovery and enhanced monitoring.

### Create a Read Throttling Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name payment-events-read-throttling \
    --alarm-description "Kinesis read throughput is being exceeded" \
    --namespace AWS/Kinesis \
    --metric-name ReadProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=payment-events \
    --statistic Sum \
    --period 60 \
    --evaluation-periods 2 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --region ap-south-1
```

For shared-throughput consumers, investigate competing consumers and excessive polling frequency.

For enhanced fan-out consumers, investigate consumer registration, subscription behavior, and consumer-specific metrics.

### Add an SNS Notification Action

Create an alarm with an SNS action:

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name payment-events-high-iterator-age \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=payment-events \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --threshold 60000 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
    --region ap-south-1
```

The SNS topic must exist, and the principal configuring the alarm must have permission to associate it.

The SNS topic must also have appropriate subscription configuration for the intended notification recipients.

### Inspect Alarm State

```bash
aws cloudwatch describe-alarms \
    --alarm-names payment-events-high-iterator-age \
    --region ap-south-1
```

Retrieve only alarm state information:

```bash
aws cloudwatch describe-alarms \
    --alarm-names payment-events-high-iterator-age \
    --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Reason:StateReason}' \
    --output table \
    --region ap-south-1
```

### List Kinesis-Related Alarms

```bash
aws cloudwatch describe-alarms \
    --query 'MetricAlarms[?contains(AlarmName, `payment-events`)].{Name:AlarmName,State:StateValue}' \
    --output table \
    --region ap-south-1
```

### Delete an Alarm

```bash
aws cloudwatch delete-alarms \
    --alarm-names payment-events-high-iterator-age \
    --region ap-south-1
```

Deleting an alarm does not delete its associated SNS topic or Kinesis stream.

## CloudWatch Dashboard Management

Dashboards provide a centralized view of stream and consumer health.

### Create a Dashboard

Create `kinesis-dashboard.json`:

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
                        "payment-events"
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
                        "payment-events"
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
                "title": "Incoming Bytes",
                "view": "timeSeries",
                "region": "ap-south-1",
                "period": 60,
                "stat": "Sum",
                "metrics": [
                    [
                        "AWS/Kinesis",
                        "IncomingBytes",
                        "StreamName",
                        "payment-events"
                    ]
                ]
            }
        }
    ]
}
```

Apply the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name payment-events-monitoring \
    --dashboard-body file://kinesis-dashboard.json \
    --region ap-south-1
```

### List Dashboards

```bash
aws cloudwatch list-dashboards \
    --region ap-south-1
```

### Retrieve Dashboard Definition

```bash
aws cloudwatch get-dashboard \
    --dashboard-name payment-events-monitoring \
    --region ap-south-1
```

### Delete Dashboard

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names payment-events-monitoring \
    --region ap-south-1
```

Treat dashboard definitions as infrastructure configuration. Store them in version control and deploy them through CI/CD.

## Monitor Stream-Level and Shard-Level Performance

A production monitoring strategy should distinguish between aggregate stream behavior and individual shard behavior.

### Producer Monitoring

Monitor:

- Incoming records.
- Incoming bytes.
- Write throughput exceeded.
- Producer-side API errors.
- Retry counts.
- Publishing latency.

A rising write-throttling metric may indicate insufficient shard capacity or uneven partition-key distribution.

### Consumer Monitoring

Monitor:

- Iterator age.
- Outgoing records and bytes.
- Read throughput exceeded.
- Consumer processing duration.
- Checkpoint failures.
- Downstream database and API latency.

A consumer can retrieve records successfully but still fall behind if business processing is slower than ingestion.

### Enhanced Fan-Out Monitoring

Enhanced fan-out consumers receive dedicated read throughput per shard.

Monitor:

- `SubscribeToShard` success and rate-limit metrics.
- Iterator age where applicable.
- Consumer processing latency.
- Subscription reconnect frequency.
- Downstream processing failures.

Do not assume that a healthy stream-level read metric guarantees that every registered consumer is healthy.

## Production Monitoring Strategy

A practical monitoring design combines service metrics with application-level telemetry.

| Layer | Signals | Purpose |
|---|---|---|
| Producer | Publish errors, retries, latency | Detect ingestion failures |
| Kinesis stream | Incoming bytes, records, throttling | Detect capacity problems |
| Shards | Per-shard throughput and throttling | Detect hot shards |
| Consumer | Iterator age, processing duration | Detect lag |
| Application | Failed records, retry counts | Detect business-processing failures |
| Downstream | Database latency, API errors | Identify dependencies causing backlog |

### Recommended Alarm Coverage

| Alarm | Suggested condition | Operational response |
|---|---|---|
| High iterator age | Exceeds application latency objective | Investigate consumer lag |
| Write throttling | Greater than zero for sustained periods | Inspect partition keys and write capacity |
| Read throttling | Greater than zero for sustained periods | Inspect consumer concurrency and read sharing |
| Unexpected ingestion drop | Incoming records below expected baseline | Investigate producer availability |
| Sustained consumer errors | Application error rate above threshold | Inspect processing failures and dependencies |
| Shard imbalance | One shard consistently exceeds others | Investigate partition-key distribution |

Avoid treating zero incoming records as an automatic failure. Some streams legitimately have periods without traffic.

For workloads with known traffic schedules, use anomaly detection or business-aware thresholds rather than a universal fixed threshold.

## Backend Application Monitoring

CloudWatch service metrics should be complemented by application metrics.

For example, a FastAPI producer can publish custom metrics for application-level publishing failures and latency.

```python
import time

import boto3
from botocore.config import Config


cloudwatch = boto3.client(
    "cloudwatch",
    region_name="ap-south-1",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        },
    ),
)


def publish_application_metric(
    metric_name: str,
    value: float,
    unit: str,
) -> None:
    cloudwatch.put_metric_data(
        Namespace="PaymentPlatform/KinesisProducer",
        MetricData=[
            {
                "MetricName": metric_name,
                "Value": value,
                "Unit": unit,
                "Dimensions": [
                    {
                        "Name": "Environment",
                        "Value": "Production",
                    },
                    {
                        "Name": "Application",
                        "Value": "payment-processing",
                    },
                ],
            }
        ],
    )


def record_publish_latency(started_at: float) -> None:
    latency_ms = (time.perf_counter() - started_at) * 1000

    publish_application_metric(
        metric_name="PublishLatency",
        value=latency_ms,
        unit="Milliseconds",
    )
```

Do not call CloudWatch synchronously for every record in a high-throughput producer. Batch custom metrics, aggregate them locally, or use an appropriate telemetry pipeline.

Avoid high-cardinality dimensions such as transaction IDs, user IDs, request IDs, or arbitrary partition keys. High-cardinality custom metrics can increase cost and make dashboards difficult to operate.

## Automation and Scripting

### Retrieve Recent Incoming Records

The following script retrieves incoming record totals for a configurable period.

```bash
#!/usr/bin/env bash

set -euo pipefail

STREAM_NAME="${1:?Usage: ./stream-metrics.sh STREAM_NAME}"
AWS_REGION="${AWS_REGION:-ap-south-1}"

END_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
START_TIME=$(date -u -d '1 hour ago' +"%Y-%m-%dT%H:%M:%SZ")

aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value="$STREAM_NAME" \
    --start-time "$START_TIME" \
    --end-time "$END_TIME" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION" \
    --output json
```

This example uses GNU `date`, which is available on common Linux environments. Windows and macOS environments may require a different date command.

### Retrieve Multiple Metrics with Boto3

```python
from datetime import datetime, timedelta, timezone

import boto3


cloudwatch = boto3.client(
    "cloudwatch",
    region_name="ap-south-1",
)


def get_kinesis_metrics(stream_name: str) -> dict:
    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=1)

    queries = [
        {
            "Id": "incoming_records",
            "MetricStat": {
                "Metric": {
                    "Namespace": "AWS/Kinesis",
                    "MetricName": "IncomingRecords",
                    "Dimensions": [
                        {
                            "Name": "StreamName",
                            "Value": stream_name,
                        }
                    ],
                },
                "Period": 60,
                "Stat": "Sum",
            },
            "ReturnData": True,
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
                            "Value": stream_name,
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
                            "Value": stream_name,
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
        ScanBy="TimestampAscending",
    )

    return {
        result["Id"]: result.get("Values", [])
        for result in response["MetricDataResults"]
    }


if __name__ == "__main__":
    metrics = get_kinesis_metrics("payment-events")

    for metric_name, values in metrics.items():
        print(f"{metric_name}: {values}")
```

For production reporting:

- Handle `NextToken` when the API returns additional results.
- Validate metric availability and dimension combinations.
- Distinguish missing datapoints from zero-valued metrics.
- Use structured logging instead of printing results.
- Apply timeouts and retry policies.
- Avoid querying metrics more frequently than operationally necessary.

## Security and IAM Permissions

CloudWatch monitoring requires permissions for metric discovery, metric retrieval, alarm management, and dashboard management.

Typical permissions include:

| Operation | IAM action |
|---|---|
| List metrics | `cloudwatch:ListMetrics` |
| Retrieve metric statistics | `cloudwatch:GetMetricStatistics` |
| Retrieve multiple metrics | `cloudwatch:GetMetricData` |
| Create or update alarms | `cloudwatch:PutMetricAlarm` |
| Inspect alarms | `cloudwatch:DescribeAlarms` |
| Delete alarms | `cloudwatch:DeleteAlarms` |
| Create dashboards | `cloudwatch:PutDashboard` |
| Retrieve dashboards | `cloudwatch:GetDashboard` |
| List dashboards | `cloudwatch:ListDashboards` |
| Delete dashboards | `cloudwatch:DeleteDashboards` |

Example read-only monitoring policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadKinesisCloudWatchMetrics",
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

CloudWatch metric read operations commonly require wildcard resource scope. Keep alarm and dashboard mutation permissions separate from read-only monitoring roles.

For production workloads:

- Use IAM roles for EC2, ECS, Lambda, and EKS workloads.
- Avoid long-lived access keys.
- Restrict alarm and dashboard modification permissions.
- Audit monitoring configuration changes through CloudTrail.
- Keep notification destinations restricted to approved operational systems.

## Cost and Performance Considerations

CloudWatch monitoring has cost implications, particularly when enhanced monitoring and custom metrics are enabled.

Important cost drivers include:

- Number of custom metrics.
- Enhanced shard-level metrics.
- CloudWatch alarms.
- Dashboard usage beyond free allowances.
- API request volume.
- Metric retention and resolution.
- Cross-account and cross-Region monitoring architecture.

Recommendations:

- Enable enhanced shard-level metrics only where the operational value justifies the cost.
- Use standard-resolution metrics unless high-resolution monitoring is specifically required.
- Avoid unnecessary custom dimensions.
- Use `GetMetricData` to retrieve multiple metrics efficiently.
- Avoid excessively frequent polling from custom monitoring applications.
- Use dashboards and alarms to reduce repeated manual metric queries.
- Review CloudWatch billing alongside Kinesis stream costs.

CloudWatch metric retention depends on resolution and age. Design historical reporting around the actual retention and aggregation behavior rather than assuming raw one-minute data remains available indefinitely.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| No datapoints returned | Incorrect dimensions or time range | Verify metric dimensions and timestamps |
| Metric missing from discovery | Metric has not reported recently | Check resource activity and monitoring configuration |
| Iterator age increases | Consumer cannot keep up | Inspect processing latency, errors, and downstream dependencies |
| Write throttling occurs | Hot shard or insufficient write capacity | Inspect partition-key distribution and shard capacity |
| Read throttling occurs | Shared read capacity exceeded | Review consumer count and polling behavior |
| Alarm remains in `INSUFFICIENT_DATA` | No usable datapoints | Review metric activity and missing-data treatment |
| Dashboard displays no data | Incorrect Region or dimensions | Verify dashboard widget configuration |
| Shard-level metrics unavailable | Enhanced monitoring not enabled or incorrect dimensions | Enable monitoring and inspect metric discovery |
| Alarm notifications not delivered | SNS subscription or topic permissions issue | Verify topic ARN, subscription confirmation, and permissions |
| Unexpected monitoring costs | Excessive custom or enhanced metrics | Review metric cardinality and monitoring configuration |

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Monitoring Alert] --> B{Metric Available?}
    B -->|No| C[Check Region, Namespace and Dimensions]
    B -->|Yes| D{Stream-Level or Shard-Level?}
    D --> E[Inspect Producer Throughput]
    D --> F[Inspect Consumer Lag]
    E --> G[Check Write Throttling and Partition Keys]
    F --> H[Check Read Throttling and Processing Latency]
    G --> I[Adjust Capacity or Partitioning]
    H --> J[Scale Consumers or Fix Dependencies]
    I --> K[Verify Recovery]
    J --> K
```

Do not immediately increase shard count whenever throttling occurs. First determine whether the problem is caused by a hot partition key, shared consumer throughput, excessive polling, or insufficient provisioned capacity.

## Operational Checklist

Before deploying Kinesis monitoring in production, verify:

- [ ] CloudWatch metrics are available in the correct Region.
- [ ] Stream-level metrics are being collected.
- [ ] Enhanced shard-level monitoring is enabled where required.
- [ ] Producer ingestion and throttling metrics are monitored.
- [ ] Consumer iterator age is monitored against application SLAs.
- [ ] Read and write throttling alarms are configured.
- [ ] Alarm thresholds reflect actual workload behavior.
- [ ] Missing-data treatment is appropriate for each alarm.
- [ ] SNS notification destinations are configured and tested.
- [ ] Dashboards are version-controlled and deployed consistently.
- [ ] IAM permissions follow least privilege.
- [ ] Custom metrics avoid high-cardinality dimensions.
- [ ] CloudWatch monitoring costs are reviewed periodically.
- [ ] Operational runbooks explain how to investigate each critical alarm.

## Key Takeaways

- Kinesis publishes operational metrics under the `AWS/Kinesis` CloudWatch namespace, covering ingestion, consumption, throttling, and stream health.
- Use `list-metrics`, `get-metric-statistics`, and `get-metric-data` to discover and retrieve metrics; metric dimensions must match the published metric.
- Enhanced shard-level monitoring exposes uneven traffic and hot-shard behavior that aggregate stream metrics can hide.
- CloudWatch alarms should monitor iterator age, read throttling, write throttling, and workload-specific ingestion expectations.
- Combine AWS service metrics with application-level telemetry, SNS notifications, dashboards, and operational runbooks for production monitoring.