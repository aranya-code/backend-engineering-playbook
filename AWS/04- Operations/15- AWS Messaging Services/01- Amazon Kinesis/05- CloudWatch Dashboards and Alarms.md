# 05- CloudWatch Dashboards and Alarms

## Overview

Amazon CloudWatch provides monitoring, visualization, and alerting capabilities for Amazon Kinesis Data Streams. CloudWatch dashboards consolidate operational metrics, while alarms detect conditions that require investigation or automated action.

A production Kinesis monitoring strategy should provide visibility into:

- Incoming record volume and write throughput.
- Read throughput and consumer activity.
- Write and read throttling.
- Consumer lag and iterator age.
- Producer failures and retry behavior.
- Lambda or Kinesis Client Library (KCL) consumer health.
- Downstream processing failures and latency.

Dashboards help engineers understand system behavior. Alarms identify deviations from expected operating conditions and notify the responsible teams.

These capabilities serve different purposes:

| Component | Primary responsibility |
|---|---|
| CloudWatch Metrics | Collect and expose operational measurements |
| CloudWatch Dashboards | Visualize service and application health |
| CloudWatch Alarms | Detect threshold violations and metric anomalies |
| Amazon SNS | Deliver alarm notifications |
| CloudWatch Logs | Store application and diagnostic logs |
| CloudWatch Metric Math | Combine and analyze multiple metrics |
| CloudWatch Composite Alarms | Combine multiple alarm states into higher-level conditions |

A useful monitoring design connects Kinesis service metrics with application-level metrics. Native metrics reveal stream behavior, while application instrumentation explains whether records are successfully processed and persisted.

## CloudWatch Metrics for Kinesis

Kinesis Data Streams publishes metrics in the `AWS/Kinesis` namespace.

The available metrics and dimensions depend on the stream configuration, monitoring mode, and operation. Some metrics are published at stream level, while enhanced shard-level monitoring exposes additional per-shard visibility.

### Core stream metrics

| Metric | Description | Monitoring purpose |
|---|---|---|
| `IncomingRecords` | Number of records successfully written | Monitor incoming event volume |
| `IncomingBytes` | Number of bytes successfully written | Monitor write throughput |
| `WriteProvisionedThroughputExceeded` | Write requests throttled due to provisioned throughput limits | Detect write-capacity pressure |
| `ReadProvisionedThroughputExceeded` | Read requests throttled due to provisioned throughput limits | Detect shared-read capacity pressure |
| `GetRecords.Records` | Records retrieved using `GetRecords` | Monitor consumer read activity |
| `GetRecords.Bytes` | Bytes retrieved using `GetRecords` | Monitor consumer read bandwidth |
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by `GetRecords` | Monitor consumer freshness |
| `PutRecord.Success` | Successful `PutRecord` operations | Monitor single-record producer operations |
| `PutRecords.Success` | Successful `PutRecords` operations | Monitor batch producer operations |
| `PutRecords.FailedRecords` | Failed records in batch writes | Detect partial batch failures |
| `PutRecords.ThrottledRecords` | Records throttled during batch writes | Monitor producer throttling |

For enhanced fan-out consumers, monitor the relevant `SubscribeToShard` event metrics, including `SubscribeToShardEvent.MillisBehindLatest`.

### Lambda consumer metrics

When Lambda consumes Kinesis records through an event source mapping, monitor the `AWS/Lambda` namespace.

| Metric | Description |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed invocations |
| `Throttles` | Number of invocations rejected due to concurrency limits |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Number of concurrent executions |
| `IteratorAge` | Age of the last record when Lambda successfully processes a batch |

Kinesis and Lambda metrics should be monitored together. A Lambda consumer can experience execution throttling even when the stream itself has sufficient read capacity.

### Metric dimensions

CloudWatch metrics are identified by their namespace, metric name, and dimensions.

For Kinesis, the stream name is a common dimension. Enhanced monitoring can expose additional shard-level dimensions.

Before creating dashboards or alarms:

1. Identify the metric namespace.
2. Inspect the published metric name.
3. Inspect the available dimensions.
4. Select the correct statistic.
5. Validate the metric in the CloudWatch console or API.

A metric query with incorrect dimensions may return no datapoints even when the service is publishing the metric.

## Designing Kinesis CloudWatch Dashboards

A CloudWatch dashboard should provide a clear operational view of the stream and its consumers.

Avoid placing every available metric on a single dashboard. Organize widgets around operational responsibilities so that engineers can identify problems quickly.

### Recommended dashboard layout

| Dashboard section | Recommended metrics |
|---|---|
| Stream traffic | `IncomingRecords`, `IncomingBytes` |
| Write health | `WriteProvisionedThroughputExceeded`, `PutRecords.FailedRecords` |
| Read health | `ReadProvisionedThroughputExceeded`, `GetRecords.Bytes`, `GetRecords.Records` |
| Consumer freshness | `GetRecords.IteratorAgeMilliseconds`, Lambda `IteratorAge` |
| Producer reliability | Success metrics, failed records, application retry metrics |
| Lambda health | `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions` |
| Downstream dependencies | Database latency, API errors, processing failures |

### Dashboard architecture

```mermaid
flowchart TD
    A[Amazon Kinesis Data Stream] --> B[CloudWatch Metrics]
    C[Producers] --> D[Producer Application Metrics]
    E[Consumers] --> F[Consumer Application Metrics]
    G[Lambda Consumers] --> H[Lambda Metrics]

    B --> I[CloudWatch Dashboard]
    D --> I
    F --> I
    H --> I

    I --> J[Operations and Engineering Teams]
    B --> K[CloudWatch Alarms]
    H --> K
    F --> K
    K --> L[Amazon SNS]
    L --> M[Email or Incident Management]
```

The dashboard should combine service metrics and custom application metrics where they provide complementary information.

### Create a dashboard using AWS CLI

CloudWatch dashboards are defined using JSON.

Example dashboard definition:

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
        "title": "Kinesis Incoming Records",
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
        "title": "Kinesis Incoming Bytes",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/Kinesis",
            "IncomingBytes",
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
        "title": "Write Throttling",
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
    },
    {
      "type": "metric",
      "x": 12,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Read Throttling",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/Kinesis",
            "ReadProvisionedThroughputExceeded",
            "StreamName",
            "orders-stream"
          ]
        ]
      }
    }
  ]
}
```

Save the configuration as `kinesis-dashboard.json`.

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name orders-kinesis-dashboard \
  --dashboard-body file://kinesis-dashboard.json \
  --region ap-south-1
```

Retrieve dashboard information:

```bash
aws cloudwatch get-dashboard \
  --dashboard-name orders-kinesis-dashboard \
  --region ap-south-1
```

Delete a dashboard when it is no longer required:

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names orders-kinesis-dashboard \
  --region ap-south-1
```

Dashboard definitions should be version-controlled alongside infrastructure configuration.

### Dashboard widget types

CloudWatch dashboards support several widget types.

| Widget type | Use case |
|---|---|
| Metric | Visualize CloudWatch metrics |
| Number | Display a current or aggregated metric value |
| Text | Add operational notes, links, and instructions |
| Alarm | Display alarm status |
| Log | Display CloudWatch Logs Insights query results |

Use time-series widgets for throughput, latency, and lag trends. Number widgets are useful for current error counts or other operational indicators, but should not replace trend analysis.

## CloudWatch Metric Math

Metric Math allows engineers to derive operational indicators from existing CloudWatch metrics.

It is useful when a single native metric does not provide enough context.

### Calculate incoming bytes per second

`IncomingBytes` is generally monitored using the `Sum` statistic over a time period.

For a 60-second period:

\[
\text{Bytes Per Second} =
\frac{\text{IncomingBytes Sum}}{60}
\]

A dashboard expression can calculate the average incoming bytes per second:

```json
{
  "metrics": [
    [
      "AWS/Kinesis",
      "IncomingBytes",
      "StreamName",
      "orders-stream",
      {
        "id": "incoming_bytes",
        "stat": "Sum",
        "period": 60,
        "visible": false
      }
    ],
    [
      {
        "expression": "incoming_bytes / 60",
        "label": "Incoming Bytes Per Second",
        "id": "bytes_per_second"
      }
    ]
  ],
  "view": "timeSeries",
  "region": "ap-south-1",
  "period": 60
}
```

The period must match the aggregation interval used by the expression.

### Calculate incoming records per second

```json
{
  "metrics": [
    [
      "AWS/Kinesis",
      "IncomingRecords",
      "StreamName",
      "orders-stream",
      {
        "id": "incoming_records",
        "stat": "Sum",
        "period": 60,
        "visible": false
      }
    ],
    [
      {
        "expression": "incoming_records / 60",
        "label": "Incoming Records Per Second",
        "id": "records_per_second"
      }
    ]
  ],
  "view": "timeSeries",
  "region": "ap-south-1",
  "period": 60
}
```

These expressions show average throughput over each one-minute interval. They do not reveal short bursts occurring within the interval.

### Calculate producer failure percentage

For a producer application that publishes custom metrics for submitted and failed records, calculate:

\[
\text{Failure Percentage} =
\frac{\text{Failed Records}}{\text{Submitted Records}} \times 100
\]

Use Metric Math only when both metrics have compatible dimensions, periods, and aggregation semantics.

Do not derive application failure rates from unrelated native request metrics without verifying what each metric counts.

### Metric Math considerations

- Use consistent periods across related metrics.
- Match dimensions and resource identifiers.
- Handle missing datapoints deliberately.
- Avoid dividing by zero.
- Distinguish request counts from record counts.
- Do not treat derived throughput as an exact instantaneous rate.
- Validate expressions with real production traffic patterns.

## CloudWatch Alarms

CloudWatch alarms monitor metrics and transition between states based on configured evaluation criteria.

An alarm can have three primary states:

| State | Meaning |
|---|---|
| `OK` | The metric is within the configured threshold |
| `ALARM` | The metric has breached the configured threshold |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough datapoints to determine the state |

Alarms can notify teams through SNS, trigger supported automated actions, or contribute to composite alarm conditions.

### Alarm evaluation

An alarm evaluates metric datapoints over a configured period.

Important configuration properties:

| Property | Purpose |
|---|---|
| Metric namespace | Identifies the metric source |
| Metric name | Identifies the measurement |
| Dimensions | Identifies the monitored resource |
| Statistic | Defines how datapoints are aggregated |
| Period | Defines the evaluation interval |
| Evaluation periods | Number of periods considered |
| Datapoints to alarm | Number of breaching datapoints required |
| Threshold | Defines the comparison boundary |
| Comparison operator | Defines how the metric is compared |
| Missing data treatment | Defines how missing datapoints are evaluated |

For example, an alarm configured with three evaluation periods and two datapoints to alarm requires at least two breaching datapoints within the evaluation window.

This reduces sensitivity to isolated spikes while still detecting sustained problems.

### Alarm state lifecycle

```mermaid
stateDiagram-v2
    [*] --> INSUFFICIENT_DATA
    INSUFFICIENT_DATA --> OK: Metric is within threshold
    INSUFFICIENT_DATA --> ALARM: Threshold is breached
    OK --> ALARM: Breaching datapoints detected
    ALARM --> OK: Metric recovers
    OK --> INSUFFICIENT_DATA: Insufficient datapoints
    ALARM --> INSUFFICIENT_DATA: Insufficient datapoints
    INSUFFICIENT_DATA --> INSUFFICIENT_DATA: Data remains unavailable
```

An alarm transitioning into `INSUFFICIENT_DATA` should not automatically be interpreted as a service failure or a healthy condition. Investigate metric publication, dimensions, and monitoring configuration.

## Important Kinesis Alarms

### Write throttling alarm

Write throttling can prevent producers from delivering records at the expected rate.

Example:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-kinesis-write-throttling \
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
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

This configuration detects sustained write throttling across the evaluation window.

### Read throttling alarm

Read throttling can affect consumer freshness and processing latency.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-kinesis-read-throttling \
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
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

### Consumer iterator age alarm

For consumers using `GetRecords`, monitor `GetRecords.IteratorAgeMilliseconds`.

Example:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-kinesis-consumer-iterator-age \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 120000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

This example uses a two-minute threshold. The actual threshold should be based on the application's event freshness objective.

For enhanced fan-out consumers, use the appropriate `SubscribeToShard` lag metrics. For Lambda event source mappings, monitor the Lambda `IteratorAge` metric.

Do not create an iterator-age alarm using a metric that the consumer configuration does not publish.

### Lambda error alarm

Lambda consumer failures can prevent successful record processing.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-kinesis-lambda-errors \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=orders-stream-consumer \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

This alarm detects function errors. It should be complemented by alarms for throttles, duration, and iterator age.

## Amazon SNS Integration

SNS provides notification delivery for CloudWatch alarms.

A typical notification flow is:

```mermaid
sequenceDiagram
    participant K as Kinesis
    participant C as CloudWatch
    participant A as CloudWatch Alarm
    participant S as SNS
    participant O as Operations Team

    K->>C: Publish operational metrics
    C->>A: Evaluate metric datapoints
    A->>A: Detect threshold breach
    A->>S: Publish alarm notification
    S->>O: Deliver notification
```

### Create an SNS topic

```bash
aws sns create-topic \
  --name platform-alerts \
  --region ap-south-1
```

### Subscribe an email address

```bash
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --protocol email \
  --notification-endpoint operations@example.com \
  --region ap-south-1
```

The email recipient must confirm the subscription before receiving notifications.

### Connect an alarm to SNS

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-kinesis-write-throttling \
  --namespace AWS/Kinesis \
  --metric-name WriteProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

Use an existing alarm configuration when updating only its notification action. Avoid unintentionally replacing other alarm properties.

### Notification design

Production notifications should include enough context for an engineer to begin diagnosis:

- Alarm name.
- AWS account and Region.
- Stream or function identifier.
- Current alarm state.
- Metric and threshold.
- Evaluation period.
- Dashboard link.
- Runbook reference.

For critical workloads, integrate notifications with an incident-management system rather than relying exclusively on email.

## Composite Alarms

Composite alarms combine the states of multiple metric alarms using logical expressions.

They are useful when an individual metric does not provide sufficient evidence of a customer-impacting problem.

For example, write throttling alone may be transient. Write throttling combined with a producer failure alarm can indicate a more serious delivery problem.

Example:

```bash
aws cloudwatch put-composite-alarm \
  --alarm-name orders-kinesis-write-degradation \
  --alarm-description "Write throttling and producer failures detected" \
  --alarm-rule "ALARM(orders-kinesis-write-throttling) AND ALARM(orders-producer-errors)" \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

Composite alarms are useful for:

- Combining service and application health signals.
- Reducing notification noise.
- Identifying multi-signal failures.
- Separating symptoms from likely customer impact.

They do not replace the underlying metric alarms. Each component alarm should remain independently observable.

## Anomaly Detection

Static thresholds work well for predictable workloads. However, traffic patterns may change throughout the day or week.

CloudWatch anomaly detection uses historical metric behavior to establish an expected range.

It can help detect:

- Unexpected traffic drops.
- Unusual traffic spikes.
- Abnormal processing behavior.
- Changes in normal operational patterns.

Use anomaly detection when normal metric values vary significantly over time.

Do not rely exclusively on anomaly detection for hard service limits or strict business objectives. For example, a consumer freshness requirement should still have a clearly defined threshold.

Combine anomaly detection with static alarms where both workload behavior and explicit operational limits matter.

## Custom Application Metrics

Native Kinesis metrics do not provide complete visibility into business processing.

A backend application should publish custom metrics for processing outcomes and dependencies.

For example, a Python consumer may publish:

- `RecordsProcessed`
- `RecordsFailed`
- `ProcessingDuration`
- `CheckpointFailures`
- `DownstreamWriteFailures`

These are application-defined metrics, not native Kinesis metrics.

### Publish a custom metric using Boto3

```python
from datetime import datetime, timezone

import boto3


cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")


def publish_processing_metric(
    stream_name: str,
    metric_name: str,
    value: float,
    unit: str = "Count",
) -> None:
    cloudwatch.put_metric_data(
        Namespace="Application/KinesisConsumer",
        MetricData=[
            {
                "MetricName": metric_name,
                "Dimensions": [
                    {
                        "Name": "StreamName",
                        "Value": stream_name,
                    }
                ],
                "Timestamp": datetime.now(timezone.utc),
                "Value": value,
                "Unit": unit,
            }
        ],
    )
```

Example usage:

```python
publish_processing_metric(
    stream_name="orders-stream",
    metric_name="RecordsProcessed",
    value=250,
)

publish_processing_metric(
    stream_name="orders-stream",
    metric_name="RecordsFailed",
    value=3,
)
```

Production considerations:

- Batch metric data instead of sending one API request per record.
- Avoid blocking the record-processing path on metric publication.
- Handle CloudWatch API errors and throttling.
- Use bounded buffering for telemetry.
- Avoid high-cardinality dimensions such as unique event IDs or request IDs.
- Prefer aggregate counters and histograms for application telemetry.

For high-volume workloads, consider CloudWatch Embedded Metric Format or an established metrics pipeline rather than issuing a CloudWatch API call for every event.

## Dashboard and Alarm Deployment with Infrastructure as Code

Dashboards and alarms should be managed through infrastructure as code to maintain consistency across environments.

Common deployment options include:

- AWS CloudFormation.
- AWS CDK.
- Terraform.

### Terraform example

The following configuration creates a CloudWatch dashboard and a write-throttling alarm.

```hcl
resource "aws_cloudwatch_dashboard" "kinesis" {
  dashboard_name = "orders-kinesis-dashboard"

  dashboard_body = jsonencode({
    widgets = [
      {
        type   = "metric"
        x      = 0
        y      = 0
        width  = 12
        height = 6

        properties = {
          title  = "Incoming Records"
          region = "ap-south-1"
          period = 60
          stat   = "Sum"
          view   = "timeSeries"

          metrics = [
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
        type   = "metric"
        x      = 12
        y      = 0
        width  = 12
        height = 6

        properties = {
          title  = "Write Throttling"
          region = "ap-south-1"
          period = 60
          stat   = "Sum"
          view   = "timeSeries"

          metrics = [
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
  })
}

resource "aws_cloudwatch_metric_alarm" "write_throttling" {
  alarm_name          = "orders-kinesis-write-throttling"
  alarm_description   = "Kinesis write throttling detected"
  namespace           = "AWS/Kinesis"
  metric_name         = "WriteProvisionedThroughputExceeded"
  statistic           = "Sum"
  period              = 60
  evaluation_periods  = 3
  datapoints_to_alarm = 2
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"

  dimensions = {
    StreamName = "orders-stream"
  }

  alarm_actions = [
    aws_sns_topic.platform_alerts.arn
  ]
}
```

The SNS topic must be defined in the same Terraform configuration or referenced through an appropriate data source.

### Infrastructure deployment considerations

- Keep dashboard definitions in version control.
- Use reusable modules for common alarm configurations.
- Parameterize stream names, Regions, thresholds, and notification topics.
- Separate development, staging, and production monitoring configurations.
- Apply environment-specific thresholds.
- Review dashboard and alarm changes through CI/CD.
- Avoid hardcoding account-specific resource identifiers.
- Validate alarm dimensions against deployed metrics.

## IAM Permissions for Monitoring

Monitoring resources require explicit IAM permissions.

A dashboard viewer may need permissions such as:

- `cloudwatch:GetDashboard`
- `cloudwatch:ListDashboards`
- `cloudwatch:GetMetricData`
- `cloudwatch:ListMetrics`
- `cloudwatch:DescribeAlarms`

An infrastructure deployment role may additionally require:

- `cloudwatch:PutDashboard`
- `cloudwatch:DeleteDashboards`
- `cloudwatch:PutMetricAlarm`
- `cloudwatch:DeleteAlarms`
- `cloudwatch:PutCompositeAlarm`

An alarm publishing to an SNS topic requires the appropriate SNS topic permissions and a valid topic ARN.

Follow least-privilege principles:

- Separate dashboard read access from monitoring administration.
- Restrict infrastructure deployment permissions.
- Avoid granting broad CloudWatch write permissions to application workloads.
- Protect notification topics from unauthorized subscriptions or modifications.
- Review cross-account monitoring permissions when dashboards span multiple accounts.

## Operational Best Practices

### Dashboard design

- Organize widgets by producer, stream, consumer, and downstream dependency.
- Use consistent time ranges and periods for related metrics.
- Include stream and consumer identifiers in widget titles.
- Display throughput trends alongside throttling and lag.
- Add links to runbooks and related dashboards.
- Keep dashboards focused on operational decisions rather than metric volume.

### Alarm design

- Alert on sustained problems rather than every isolated datapoint.
- Use `Maximum` for metrics where short-lived peaks matter.
- Use `Sum` for count-based metrics where the metric semantics support it.
- Use application-specific thresholds for consumer freshness.
- Configure missing-data treatment deliberately.
- Test alarm transitions and SNS delivery.
- Avoid duplicate alerts for the same underlying incident.
- Review thresholds after traffic or architecture changes.

### Reliability

- Monitor CloudWatch metric publication and alarm state.
- Test notification delivery during deployment.
- Maintain runbooks for common alarm conditions.
- Monitor downstream systems alongside Kinesis.
- Ensure alarm actions do not depend on the service currently experiencing an outage.
- Use composite alarms to reduce noise without hiding underlying alarm states.

### Cost management

CloudWatch monitoring costs can increase through:

- Custom metrics.
- Enhanced shard-level monitoring.
- Dashboard usage.
- Alarm creation.
- High-frequency metric publication.
- CloudWatch Logs ingestion and retention.
- Metric API requests.

Control costs by:

- Publishing only useful custom metrics.
- Avoiding high-cardinality dimensions.
- Batching metric submissions.
- Reviewing unused dashboards and alarms.
- Setting appropriate log retention.
- Enabling enhanced monitoring only where additional visibility is justified.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Using incorrect metric dimensions | Dashboard widgets return no datapoints | Inspect actual published dimensions |
| Monitoring only stream-level metrics | Hot shards may remain hidden | Enable enhanced shard-level monitoring when required |
| Using `Average` for every metric | Aggregation can hide spikes or misrepresent counts | Select statistics based on metric semantics |
| Setting thresholds without workload context | Alerts become noisy or fail to detect real incidents | Align thresholds with service-level objectives |
| Ignoring `INSUFFICIENT_DATA` | Missing metrics may indicate a monitoring problem | Investigate publication and dimension configuration |
| Alerting on every short spike | Creates unnecessary operational noise | Use evaluation periods and datapoint requirements |
| Monitoring Lambda errors without iterator age | Errors alone do not show consumer freshness | Combine errors, throttles, duration, and iterator age |
| Treating native metrics as business success metrics | Kinesis acceptance does not guarantee downstream processing | Publish application-level processing metrics |
| Creating dashboards manually in production | Configuration drifts between environments | Manage dashboards through infrastructure as code |
| Using high-cardinality metric dimensions | Increases cost and complicates monitoring | Use stable resource-level dimensions |
| Assuming SNS subscription is immediately active | Email subscriptions require confirmation | Verify subscription status and delivery |
| Relying only on email notifications | Critical incidents may be missed or delayed | Integrate with incident-management workflows |

## Key Takeaways

- CloudWatch dashboards provide operational visibility by combining Kinesis, Lambda, and application-level metrics.
- Alarms should detect sustained capacity and processing problems using appropriate statistics, dimensions, and evaluation periods.
- Monitor consumer freshness, throttling, and application processing outcomes together to distinguish infrastructure problems from downstream failures.
- Use SNS and composite alarms to deliver actionable notifications while reducing alert noise.
- Manage dashboards, alarms, and IAM permissions through infrastructure as code, with thresholds aligned to production service-level objectives.