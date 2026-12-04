# 07- Monitoring Queue Health with CloudWatch

## Overview

Amazon SQS is a fully managed message queuing service, but reliable operation still depends on monitoring queue depth, message age, consumer throughput, processing failures, and dead-letter queue activity.

CloudWatch provides native SQS metrics that help identify:

- Producers publishing messages faster than consumers process them.
- Consumers that are unavailable or under-provisioned.
- Messages repeatedly becoming visible after processing failures.
- Increasing processing latency and queue backlog.
- DLQs receiving messages unexpectedly.
- Workloads approaching service or application capacity limits.

Monitoring should cover both queue-level behavior and application-level processing. SQS metrics describe message movement and queue state, while application metrics explain why processing is slow or failing.

A production monitoring strategy should connect these signals to actionable alarms, dashboards, autoscaling policies, and operational runbooks.

## SQS Monitoring Architecture

A typical monitoring architecture combines native SQS metrics, application telemetry, and CloudWatch alarms.

```mermaid
flowchart TD
    P[Message Producer] --> Q[SQS Queue]
    Q --> C[Consumer Workers]
    C --> DB[(PostgreSQL)]
    Q --> M[CloudWatch SQS Metrics]
    C --> A[Application Metrics and Logs]
    M --> D[CloudWatch Dashboard]
    A --> D
    M --> AL[CloudWatch Alarms]
    A --> AL
    AL --> SNS[SNS Notification Topic]
    SNS --> O[Operations Team]
    AL --> AS[Autoscaling Policy]
    AS --> C
```

| Component | Responsibility |
|---|---|
| SQS metrics | Expose queue activity and message state |
| CloudWatch | Collect, query, visualize, and evaluate metrics |
| Application telemetry | Capture processing duration, errors, and business outcomes |
| CloudWatch alarms | Detect operational conditions |
| SNS | Deliver alarm notifications |
| Autoscaling | Adjust worker capacity based on backlog |
| Operations team | Investigate failures and execute recovery procedures |

## SQS CloudWatch Metrics

SQS automatically publishes metrics to CloudWatch under the `AWS/SQS` namespace.

These metrics are available without installing a monitoring agent on consumer instances.

### Core Queue Metrics

| Metric | Description | Operational Significance |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Indicates pending backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Indicates messages received but not yet deleted or returned to visibility |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming available | Indicates delayed message volume |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message available for retrieval | Indicates queue processing delay |
| `NumberOfMessagesSent` | Messages sent to the queue | Indicates producer activity |
| `NumberOfMessagesReceived` | Messages received by consumers | Indicates consumer retrieval activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Indicates acknowledgement activity |
| `NumberOfEmptyReceives` | Receive requests that returned no messages | Helps evaluate polling efficiency |

SQS metrics are approximate and should not be treated as exact transactional counters.

Some metrics are emitted at intervals rather than for every individual message operation. Interpret them as operational signals, not as a replacement for application-level accounting.

### Visible Messages

`ApproximateNumberOfMessagesVisible` measures messages available for retrieval.

A steadily increasing value can indicate:

- Producer throughput exceeds consumer throughput.
- Consumers are unavailable.
- Processing is slower than expected.
- Downstream dependencies are failing.
- Worker concurrency is insufficient.

A high visible-message count is not automatically a failure. Evaluate it alongside message age, arrival rate, and processing capacity.

### Not-Visible Messages

`ApproximateNumberOfMessagesNotVisible` measures messages currently in flight.

These messages have been received and are within their visibility timeout.

A high value can indicate:

- Many messages are being processed concurrently.
- Consumers are receiving messages faster than they can complete them.
- Processing duration is increasing.
- Visibility timeouts are too long.
- Consumers are failing before deleting messages.

A high in-flight count combined with a low deletion rate deserves investigation.

### Approximate Age of Oldest Message

`ApproximateAgeOfOldestMessage` indicates how long the oldest available message has been waiting.

This is often more useful than queue depth alone because it directly reflects processing delay.

For example:

| Visible Messages | Oldest Message Age | Interpretation |
|---:|---:|---|
| 5,000 | 3 seconds | High-volume queue that may be processing efficiently |
| 100 | 15 minutes | Small backlog with potentially unacceptable latency |
| 50,000 | 2 hours | Significant processing delay |
| 0 | 0 or missing | No currently visible backlog, subject to metric reporting behavior |

For Standard queues, repeatedly received messages can affect which messages SQS considers when reporting the oldest-message age. A message that repeatedly fails can be excluded from this age calculation for a period of time. DLQ monitoring and application-level failure metrics are therefore important.

### Messages Sent, Received, and Deleted

These metrics help evaluate queue throughput.

| Pattern | Possible Interpretation |
|---|---|
| Sent increases, received remains low | Consumers may be unavailable or under-capacity |
| Received increases, deleted remains low | Processing failures or delayed acknowledgements |
| Sent and deleted remain close over time | Producers and consumers may be balanced |
| Deleted increases while visible backlog remains high | Consumers are active but may not have sufficient capacity |
| Received increases significantly faster than deleted | Repeated receives or processing delays may be occurring |

Do not calculate exact business processing success by simply subtracting these metrics. SQS metrics are approximate, and duplicate deliveries and metric semantics affect interpretation.

## Discover Available Metrics

Before creating alarms, inspect the metrics and dimensions published for the queue.

### List SQS Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=order-processing \
    --region ap-south-1
```

The result contains available metric names and their dimensions.

SQS metrics commonly use the `QueueName` dimension.

### List Metrics Without a Queue Filter

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --region ap-south-1
```

Use this when discovering metrics across multiple queues.

CloudWatch `list-metrics` is not an exhaustive historical inventory. Metrics that have not reported recently may not appear. Use known metric definitions when building dashboards and alarms.

## Retrieve Metrics with AWS CLI

### Get Visible Message Count

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Average Maximum \
    --region ap-south-1
```

This retrieves average and maximum visible-message counts for one-minute periods.

### Get In-Flight Message Count

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesNotVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Average Maximum \
    --region ap-south-1
```

### Get Oldest Message Age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=order-processing \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

For backlog and latency alarms, `Maximum` is often more useful than `Average` because a short-lived spike can be operationally important.

### Retrieve Multiple Metrics with GetMetricData

`GetMetricData` retrieves multiple metrics in one request and supports metric math.

```bash
aws cloudwatch get-metric-data \
    --metric-data-queries '[
      {
        "Id": "visible",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SQS",
            "MetricName": "ApproximateNumberOfMessagesVisible",
            "Dimensions": [
              {
                "Name": "QueueName",
                "Value": "order-processing"
              }
            ]
          },
          "Period": 60,
          "Stat": "Maximum"
        },
        "ReturnData": true
      },
      {
        "Id": "inflight",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SQS",
            "MetricName": "ApproximateNumberOfMessagesNotVisible",
            "Dimensions": [
              {
                "Name": "QueueName",
                "Value": "order-processing"
              }
            ]
          },
          "Period": 60,
          "Stat": "Maximum"
        },
        "ReturnData": true
      }
    ]' \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --region ap-south-1
```

Use `GetMetricData` when dashboards or monitoring jobs need several related metrics.

## Monitor Queue Backlog

Queue backlog represents messages waiting to be processed.

The visible-message metric is the primary signal for pending work.

However, backlog should be interpreted together with:

- Producer arrival rate.
- Consumer completion rate.
- Message age.
- Worker concurrency.
- Processing duration.
- Downstream dependency capacity.

### Backlog Growth

A queue can accumulate messages when producers publish faster than consumers complete work.

```mermaid
flowchart LR
    P[Producer Rate] --> Q[SQS Queue]
    Q --> C[Consumer Throughput]
    Q --> M[Visible Message Backlog]
    C --> D[Messages Deleted]
    P -->|Arrival rate exceeds completion rate| M
```

A simplified backlog model is:

\[
B_{t+1} = B_t + A_t - D_t
\]

Where:

- \(B_t\) is the backlog at time \(t\).
- \(A_t\) is the number of messages arriving during the interval.
- \(D_t\) is the number of messages successfully removed during the interval.

This is a conceptual model, not an exact reconstruction from CloudWatch metrics.

### Create a Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name order-processing-backlog-high \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 1000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_SNS_TOPIC_ARN" \
    --region ap-south-1
```

This alarm evaluates the maximum visible-message count over one-minute periods and requires two breaching datapoints out of three evaluation periods.

The threshold is workload-specific. A queue processing small interactive events may require a much lower threshold than a high-throughput analytics queue.

## Monitor Message Processing Latency

Queue depth alone cannot establish whether messages are being processed within the required time.

Use `ApproximateAgeOfOldestMessage` to detect messages waiting too long.

### Create an Oldest Message Age Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name order-processing-message-age-high \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=order-processing \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 300 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_SNS_TOPIC_ARN" \
    --region ap-south-1
```

This example alerts when the oldest available message remains above five minutes for the configured evaluation pattern.

Set the threshold according to the business processing SLA.

For example:

| Workload | Example Age Threshold |
|---|---:|
| Interactive notification | 30 seconds |
| Order processing | 2–5 minutes |
| Document ingestion | 15 minutes |
| Batch analytics | 1 hour |

These are illustrative thresholds, not AWS defaults.

## Monitor In-Flight Messages

Messages that are not visible are currently in flight.

A high in-flight count can indicate:

- High consumer concurrency.
- Long processing duration.
- Excessive message prefetching.
- Workers that do not delete messages.
- Visibility timeout configuration problems.

### Create an In-Flight Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name order-processing-inflight-high \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesNotVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --threshold 5000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_SNS_TOPIC_ARN" \
    --region ap-south-1
```

The threshold should reflect expected concurrency and queue limits.

Do not treat a high in-flight count as an automatic failure. A busy queue with healthy processing can legitimately have many messages in flight.

Investigate it alongside deletion rate, processing duration, and worker health.

## Monitor Dead Letter Queues

A DLQ receiving messages is an important operational signal.

A message may enter a DLQ because of:

- Invalid payloads.
- Application bugs.
- Schema incompatibility.
- Persistent downstream failures.
- Incorrect visibility timeout.
- Insufficient consumer permissions.
- Business validation failures.

### Create a DLQ Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name order-processing-dlq-not-empty \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-processing-dlq \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_SNS_TOPIC_ARN" \
    --region ap-south-1
```

A DLQ alarm should normally trigger an investigation rather than automatically replay messages.

Before replaying messages:

1. Identify the failure reason.
2. Verify whether the underlying issue is resolved.
3. Check whether the messages are still valid.
4. Confirm consumer idempotency.
5. Select an appropriate replay rate.
6. Monitor downstream capacity.

## Monitor Empty Receives and Long Polling

`NumberOfEmptyReceives` measures receive requests that return no messages.

A high value can indicate:

- Short polling against an empty queue.
- Too many consumers relative to message volume.
- Inefficient polling behavior.
- Incorrect consumer deployment or queue configuration.

For workloads with intermittent traffic, enable long polling.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region ap-south-1
```

The consumer should also use a request-level `WaitTimeSeconds` value when appropriate.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

The HTTP read timeout of the SDK client should exceed the long-poll duration.

Do not use `NumberOfEmptyReceives` as a standalone indication of application failure. A low-volume queue may legitimately have empty receive requests.

## Monitor Producer and Consumer Throughput

A healthy queue should have sufficient consumer capacity to process incoming messages within the required latency.

Monitor:

- `NumberOfMessagesSent`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`
- `ApproximateNumberOfMessagesVisible`
- `ApproximateAgeOfOldestMessage`

### Throughput Interpretation

| Observation | Possible Cause |
|---|---|
| Sent rate increases while deleted rate remains low | Consumer capacity is insufficient |
| Received rate increases but deleted rate does not | Processing failures or long-running tasks |
| Deleted rate remains close to sent rate over time | Processing may be keeping up |
| Receive count is high relative to delete count | Redelivery or repeated processing |
| Backlog and oldest-message age increase together | Sustained processing capacity problem |

CloudWatch metrics are not exact event-level counters. Avoid interpreting simple differences as exact failure counts.

For precise business throughput, publish application-level metrics after durable processing completes.

## Application-Level Metrics with Python

Native SQS metrics cannot explain why a message took 30 seconds to process or why a worker failed to delete it.

Instrument consumers with application metrics.

Useful measurements include:

- Processing duration.
- Processing success and failure counts.
- Duplicate event count.
- Validation failures.
- Downstream API latency.
- Database transaction duration.
- Visibility extension failures.
- Worker concurrency.
- Business event completion rate.

### Publish Custom CloudWatch Metrics

```python
import time
from collections import defaultdict

import boto3

cloudwatch = boto3.client(
    "cloudwatch",
    region_name="ap-south-1",
)

metrics = defaultdict(list)


def record_processing_result(
    duration_seconds: float,
    success: bool,
) -> None:
    metrics["ProcessingDuration"].append({
        "MetricName": "ProcessingDuration",
        "Dimensions": [
            {
                "Name": "QueueName",
                "Value": "order-processing",
            }
        ],
        "Value": duration_seconds,
        "Unit": "Seconds",
    })

    metrics["ProcessingResult"].append({
        "MetricName": "ProcessingResult",
        "Dimensions": [
            {
                "Name": "QueueName",
                "Value": "order-processing",
            },
            {
                "Name": "Result",
                "Value": "Success" if success else "Failure",
            },
        ],
        "Value": 1,
        "Unit": "Count",
    })


def process_with_metrics(message: dict, handler) -> None:
    started_at = time.perf_counter()
    success = False

    try:
        handler(message)
        success = True
    finally:
        duration = time.perf_counter() - started_at
        record_processing_result(duration, success)


def flush_metrics() -> None:
    for metric_name, data_points in metrics.items():
        if not data_points:
            continue

        cloudwatch.put_metric_data(
            Namespace="Application/SQS",
            MetricData=data_points[:1000],
        )

        metrics[metric_name] = data_points[1000:]
```

This illustrates metric collection, not a complete production metrics exporter.

A production implementation should:

- Batch metric submissions.
- Flush metrics on a controlled schedule.
- Bound in-memory buffers.
- Handle CloudWatch API failures.
- Avoid losing metrics during process shutdown.
- Avoid high-cardinality dimensions such as message IDs or customer IDs.
- Consider Embedded Metric Format or a dedicated telemetry pipeline.

CloudWatch `PutMetricData` supports up to 1,000 metric data items per request. Use bounded batches rather than issuing a request for every message.

## Create CloudWatch Dashboards

A dashboard provides a consolidated view of queue health.

A useful SQS dashboard should include:

- Visible messages.
- In-flight messages.
- Delayed messages.
- Oldest message age.
- Messages sent.
- Messages received.
- Messages deleted.
- DLQ visible messages.
- Application processing duration.
- Application failure rate.

### Dashboard JSON

Create `sqs-dashboard.json`:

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
        "view": "timeSeries",
        "region": "ap-south-1",
        "title": "Visible Messages",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "order-processing",
            {
              "stat": "Maximum"
            }
          ]
        ],
        "period": 60
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "view": "timeSeries",
        "region": "ap-south-1",
        "title": "In-Flight Messages",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesNotVisible",
            "QueueName",
            "order-processing",
            {
              "stat": "Maximum"
            }
          ]
        ],
        "period": 60
      }
    },
    {
      "type": "metric",
      "x": 0,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "view": "timeSeries",
        "region": "ap-south-1",
        "title": "Oldest Message Age",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateAgeOfOldestMessage",
            "QueueName",
            "order-processing",
            {
              "stat": "Maximum"
            }
          ]
        ],
        "period": 60
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "view": "timeSeries",
        "region": "ap-south-1",
        "title": "DLQ Messages",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "order-processing-dlq",
            {
              "stat": "Maximum"
            }
          ]
        ],
        "period": 60
      }
    }
  ]
}
```

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name OrderProcessingSQS \
    --dashboard-body file://sqs-dashboard.json \
    --region ap-south-1
```

Inspect dashboards:

```bash
aws cloudwatch list-dashboards \
    --region ap-south-1
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names OrderProcessingSQS \
    --region ap-south-1
```

## CloudWatch Alarm Design

Alarms should detect actionable conditions rather than every metric fluctuation.

A useful alarm definition includes:

- Metric and dimensions.
- Statistic.
- Evaluation period.
- Number of breaching datapoints.
- Threshold.
- Missing-data behavior.
- Notification or remediation action.

### Alarm Configuration Reference

| Setting | Purpose |
|---|---|
| `--period` | Length of each metric evaluation period |
| `--evaluation-periods` | Number of periods considered |
| `--datapoints-to-alarm` | Number of breaching datapoints required |
| `--threshold` | Numeric threshold |
| `--comparison-operator` | Defines the comparison |
| `--treat-missing-data` | Defines behavior when datapoints are absent |
| `--alarm-actions` | Actions invoked when alarm enters ALARM state |

### Missing Data

Choose missing-data behavior based on the metric.

For queue depth alarms, `notBreaching` is often reasonable when no metric is reported because the queue has no activity.

For application heartbeat metrics, missing data may indicate a worker failure. In that case, `breaching` or a separate heartbeat alarm may be more appropriate.

Do not use one missing-data policy for every alarm.

### Alarm States

CloudWatch alarms have three primary states:

| State | Meaning |
|---|---|
| `OK` | The metric is not breaching the threshold |
| `ALARM` | The metric is breaching the threshold according to evaluation settings |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough data to evaluate the alarm |

A transition to `INSUFFICIENT_DATA` is not necessarily a service failure. Review metric reporting and alarm configuration.

## Send Alarm Notifications Through SNS

CloudWatch alarms can publish notifications to an SNS topic.

### Create an SNS Topic

```bash
aws sns create-topic \
    --name sqs-monitoring-alerts \
    --region ap-south-1
```

Capture the topic ARN:

```bash
export ALARM_SNS_TOPIC_ARN=$(
    aws sns list-topics \
        --region ap-south-1 \
        --query 'Topics[?contains(TopicArn, `sqs-monitoring-alerts`)].TopicArn | [0]' \
        --output text
)
```

### Subscribe an Email Address

```bash
aws sns subscribe \
    --topic-arn "$ALARM_SNS_TOPIC_ARN" \
    --protocol email \
    --notification-endpoint operations@example.com \
    --region ap-south-1
```

The recipient must confirm the subscription.

### Inspect Alarm State

```bash
aws cloudwatch describe-alarms \
    --alarm-names order-processing-backlog-high \
    --region ap-south-1
```

### Inspect Alarm History

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name order-processing-backlog-high \
    --history-item-type StateUpdate \
    --max-records 20 \
    --region ap-south-1
```

Use alarm history to investigate state transitions and notification behavior.

## Autoscaling SQS Consumers

CloudWatch metrics can drive consumer scaling.

For example, an ECS service or Kubernetes worker deployment can scale based on queue backlog.

A simplified scaling strategy is:

```mermaid
flowchart TD
    Q[SQS Queue] --> M[Approximate Visible Messages]
    M --> CW[CloudWatch Metric]
    CW --> SC[Scaling Controller]
    SC --> W[Consumer Worker Count]
    W --> P[Message Processing]
    P --> Q
```

### Scaling Considerations

Do not scale solely on visible-message count.

Consider:

- Visible backlog.
- Oldest-message age.
- In-flight messages.
- Average processing duration.
- Downstream database capacity.
- External API rate limits.
- Maximum worker concurrency.
- Cost of additional compute capacity.

Scaling too aggressively can overload PostgreSQL or external services.

A worker fleet should have explicit concurrency limits and backpressure controls.

### Approximate Backlog per Worker

A useful capacity-planning estimate is:

\[
\text{Backlog per worker} =
\frac{\text{Visible messages}}{\text{Active workers}}
\]

This is a rough operational indicator, not a complete scaling policy.

A more useful estimate considers processing duration:

\[
\text{Estimated drain time} =
\frac{\text{Backlog} \times \text{Average processing time}}
{\text{Effective concurrent processing slots}}
\]

The estimate assumes relatively uniform processing time and does not account for new arrivals, failures, retries, or downstream bottlenecks.

## Terraform Monitoring Configuration

Terraform can manage CloudWatch alarms alongside SQS queues.

```hcl
resource "aws_cloudwatch_metric_alarm" "queue_backlog" {
  alarm_name          = "order-processing-backlog-high"
  alarm_description   = "Visible SQS messages exceed the configured threshold"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 3
  datapoints_to_alarm = 2

  threshold           = 1000
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"

  dimensions = {
    QueueName = "order-processing"
  }

  alarm_actions = [
    aws_sns_topic.sqs_alerts.arn
  ]
}

resource "aws_cloudwatch_metric_alarm" "queue_oldest_message" {
  alarm_name          = "order-processing-oldest-message-high"
  alarm_description   = "Oldest visible SQS message exceeds processing SLA"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateAgeOfOldestMessage"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 3
  datapoints_to_alarm = 2

  threshold           = 300
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"

  dimensions = {
    QueueName = "order-processing"
  }

  alarm_actions = [
    aws_sns_topic.sqs_alerts.arn
  ]
}
```

The SNS topic can be defined separately:

```hcl
resource "aws_sns_topic" "sqs_alerts" {
  name = "sqs-monitoring-alerts"
}
```

Add subscriptions and topic policies according to the organization's notification requirements.

Use Terraform variables for thresholds, queue names, and environment-specific configuration.

## Security and Access Control

Monitoring access should be separated from message-processing permissions.

A monitoring role generally needs read-only access to queue attributes and CloudWatch metrics.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadSQSQueueAttributes",
      "Effect": "Allow",
      "Action": [
        "sqs:GetQueueAttributes",
        "sqs:GetQueueUrl",
        "sqs:ListQueues"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ReadCloudWatchMetrics",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:GetMetricData",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:ListMetrics",
        "cloudwatch:DescribeAlarms",
        "cloudwatch:DescribeAlarmHistory"
      ],
      "Resource": "*"
    }
  ]
}
```

For production, scope permissions to the resources supported by the relevant actions and use separate roles for monitoring, alert management, and recovery.

Additional considerations:

- Restrict dashboard access to authorized users.
- Protect SNS alert subscriptions.
- Avoid exposing message payloads in dashboards.
- Audit alarm and monitoring configuration changes.
- Use workload identity for monitoring automation.
- Keep monitoring permissions separate from DLQ purge and redrive permissions.

## High Availability and Disaster Recovery

Monitoring should remain useful during partial service failures.

Consider:

- Alarms for source queues and DLQs.
- Monitoring worker availability independently of queue depth.
- Monitoring database and external dependency health.
- Alerting on oldest-message age, not just backlog size.
- Maintaining dashboards and alarms through infrastructure as code.
- Documenting operational response and recovery procedures.
- Ensuring alert delivery does not depend exclusively on the failing consumer application.

SQS and CloudWatch are regional services. Critical systems should account for regional failure scenarios and define how queue state, application state, and monitoring are recovered in another Region.

A CloudWatch alarm does not replicate messages or guarantee disaster recovery.

## Cost Considerations

SQS queue metrics are generally available through CloudWatch without additional custom metric publication charges. Detailed monitoring and additional telemetry features can have separate costs depending on the service and configuration.

Cost drivers include:

- Custom CloudWatch metrics.
- CloudWatch dashboards.
- Alarm count and evaluation frequency.
- Metric retention and API usage.
- SNS notification delivery.
- Application telemetry volume.
- High-cardinality metric dimensions.

Control costs by:

- Publishing only useful custom metrics.
- Avoiding one metric per message or customer.
- Batching metric submissions.
- Reusing dashboards across related queues.
- Choosing alarm periods that match operational requirements.
- Removing unused dashboards and alarms.

Do not remove critical monitoring solely to reduce cost. Prioritize high-value service-level indicators.

## Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| SQS metrics are missing | Queue has not reported recently or wrong Region/dimension | Verify Region, queue name, and metric availability |
| Backlog alarm never triggers | Incorrect metric dimensions or threshold | Inspect alarm configuration and metric data |
| Alarm remains in `INSUFFICIENT_DATA` | Missing datapoints or invalid configuration | Review metric reporting and missing-data policy |
| Oldest-message age is unexpectedly low | Repeatedly received messages may affect the metric | Inspect receive counts, DLQ, and application failures |
| High in-flight count | Slow consumers or excessive prefetching | Review processing duration and visibility timeout |
| High empty-receive count | Short polling or excessive consumers | Enable long polling and tune worker count |
| Queue depth increases continuously | Consumer capacity is insufficient | Scale workers after checking downstream capacity |
| DLQ alarm does not trigger | Incorrect queue dimension or alarm configuration | Verify the DLQ name and metric |
| Notifications are not delivered | SNS subscription is unconfirmed or topic permissions are incorrect | Confirm subscription and inspect topic policy |
| Autoscaling does not respond | Metric or scaling policy configuration is incorrect | Inspect scaling events and metric data |

### Inspect Queue Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

### Inspect Alarm Configuration

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix order-processing \
    --region ap-south-1
```

### Inspect Recent Alarm History

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name order-processing-backlog-high \
    --max-records 20 \
    --region ap-south-1
```

### Inspect Queue Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=order-processing \
    --region ap-south-1
```

## Production Monitoring Strategy

A production SQS monitoring strategy should be based on service-level objectives rather than arbitrary metric thresholds.

### Define Service-Level Indicators

Useful indicators include:

| Indicator | Measurement |
|---|---|
| Queue latency | Oldest-message age |
| Backlog | Visible-message count |
| Processing throughput | Successfully completed business events per second |
| Consumer reliability | Processing success and failure rates |
| Delivery reliability | Messages successfully acknowledged |
| Recovery health | DLQ message count and age |
| Worker saturation | Active processing slots and concurrency |

### Establish Alert Severity

| Severity | Example Condition | Response |
|---|---|---|
| Critical | DLQ receives messages for a critical workflow | Investigate immediately |
| High | Oldest-message age exceeds business SLA | Restore processing capacity |
| High | Backlog grows continuously | Investigate producer/consumer imbalance |
| Medium | In-flight count remains unusually high | Inspect processing and visibility behavior |
| Low | Empty receives increase on a low-volume queue | Review polling configuration |

### Operational Response Workflow

```mermaid
flowchart TD
    A[CloudWatch Alarm] --> B[Identify Queue and Metric]
    B --> C[Inspect Backlog and Message Age]
    C --> D[Check Consumer Health]
    D --> E[Inspect Application Logs]
    E --> F[Check Database and Dependencies]
    F --> G{Failure Identified?}
    G -->|Yes| H[Apply Fix]
    G -->|No| I[Escalate Investigation]
    H --> J[Verify Queue Recovery]
    I --> J
    J --> K[Review Alarm and SLA]
```

A useful runbook should include:

- Queue name and owning service.
- Business impact.
- Relevant dashboards.
- Consumer deployment and scaling information.
- DLQ inspection instructions.
- Common dependency failures.
- Safe replay procedures.
- Escalation contacts.
- Recovery verification steps.

## Common Mistakes and Production Pitfalls

| Mistake | Consequence | Recommended Approach |
|---|---|---|
| Monitoring only visible messages | Misses slow or stuck in-flight work | Monitor visible, in-flight, and age metrics |
| Treating approximate metrics as exact counters | Incorrect operational conclusions | Use application-level metrics for exact business outcomes |
| Setting thresholds without workload context | Noisy or ineffective alerts | Base thresholds on SLAs and measured throughput |
| Scaling only on queue depth | Can overload databases and external APIs | Include downstream capacity and processing duration |
| Ignoring DLQ metrics | Failed messages remain undetected | Alarm on DLQ depth and age |
| Using missing data as always healthy | Worker or metric failures may be hidden | Select missing-data behavior per metric |
| Creating high-cardinality custom metrics | Increased cost and poor metric usability | Use bounded dimensions |
| Publishing one CloudWatch request per message | Excessive API calls and overhead | Batch and aggregate metrics |
| Treating empty receives as a failure | False alerts for low-volume queues | Evaluate polling configuration and traffic patterns |
| Assuming queue depth equals processing latency | Misleading service health assessment | Monitor oldest-message age |
| Alerting without an operational runbook | Slow and inconsistent incident response | Link alarms to actionable procedures |

## Key Takeaways

- Monitor visible messages, in-flight messages, oldest-message age, throughput, and DLQ depth together to understand SQS queue health.
- Treat SQS metrics as approximate operational signals; use application-level telemetry for precise processing outcomes and business SLIs.
- Create CloudWatch alarms around service-level objectives and configure missing-data behavior deliberately.
- Use queue backlog and message age for scaling decisions, while protecting PostgreSQL and downstream dependencies from excessive concurrency.
- Maintain dashboards, alerts, IAM permissions, and recovery runbooks through infrastructure as code and test them regularly.