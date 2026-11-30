# 08- CloudWatch Monitoring Commands

## Overview

Amazon SQS integrates with Amazon CloudWatch to expose queue-level metrics for monitoring message throughput, backlog, processing latency, and delivery health.

CloudWatch monitoring is essential for production messaging systems because a queue can continue accepting messages even when consumers are failing or unable to keep up. Without monitoring, growing backlogs, stuck messages, and processing failures may remain undetected until they affect downstream applications.

A practical SQS monitoring strategy combines:

- **Queue metrics:** Message counts, in-flight messages, delayed messages, and message age.
- **CloudWatch alarms:** Detect abnormal queue behavior and trigger notifications.
- **Dashboards:** Provide operational visibility across queues and services.
- **Application metrics:** Track successful processing, failures, retries, and business-level outcomes.
- **Logs and traces:** Correlate SQS activity with backend application behavior.

CloudWatch metrics describe queue behavior. They do not prove that a message was successfully processed by the business application.

## SQS Monitoring Architecture

Consider an order-processing service using SQS, ECS workers, and PostgreSQL.

```mermaid
flowchart TD
    P[Order API] --> Q[SQS Queue]
    Q --> W[Worker Service]
    W --> DB[(PostgreSQL)]
    W -->|Processing failure| DLQ[Dead Letter Queue]

    Q --> CW[CloudWatch Metrics]
    DLQ --> CW
    W --> APP[Application Metrics and Logs]

    CW --> AL[CloudWatch Alarms]
    APP --> AL
    AL --> SNS[SNS Alert Topic]
    SNS --> OPS[Operations Team]
```

The monitoring flow is:

1. Producers publish messages to SQS.
2. Consumers retrieve and process messages.
3. SQS publishes queue-level metrics to CloudWatch.
4. Applications publish custom metrics for processing outcomes.
5. CloudWatch alarms evaluate configured thresholds.
6. Notifications are delivered to operational channels through services such as SNS.

For reliable monitoring, observe both the messaging infrastructure and the application processing layer.

## SQS CloudWatch Metrics

SQS publishes metrics under the `AWS/SQS` namespace.

The metrics are available without installing an agent on the application servers.

### Important Queue Metrics

| Metric | Description | Typical statistic |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | `Maximum` |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | `Maximum` |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming visible | `Maximum` |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message | `Maximum` |
| `NumberOfMessagesSent` | Messages added to the queue | `Sum` |
| `NumberOfMessagesReceived` | Messages returned by receive operations | `Sum` |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | `Sum` |
| `NumberOfEmptyReceives` | Receive requests that returned no messages | `Sum` |
| `SentMessageSize` | Size of messages sent to the queue | `Average`, `Maximum` |

Metric availability and dimensions can vary with queue type and configuration.

### Queue Depth

`ApproximateNumberOfMessagesVisible` represents messages available for retrieval.

A consistently increasing value may indicate:

- Consumer capacity is insufficient.
- Consumers are failing.
- Downstream dependencies are slow.
- Message arrival rate exceeds processing rate.
- Consumer deployment or configuration problems exist.

A temporary increase is not necessarily a failure. Interpret queue depth alongside message age and consumer throughput.

### In-Flight Messages

`ApproximateNumberOfMessagesNotVisible` represents messages received by consumers but not currently available for another receive operation.

These messages may be:

- Actively processing.
- Waiting for a consumer to delete them.
- Waiting for their visibility timeout to expire.
- Stuck because a consumer crashed or failed to acknowledge processing.

A high in-flight count combined with low deletion throughput can indicate consumer problems.

### Delayed Messages

`ApproximateNumberOfMessagesDelayed` measures messages that are not yet available for retrieval because of queue-level or message-level delay.

This metric is useful when the application uses scheduled processing or delay-based workflows.

### Age of Oldest Message

`ApproximateAgeOfOldestMessage` is a useful indicator of processing latency and backlog health.

A growing oldest-message age may indicate that messages are waiting longer than the application's processing SLA.

For latency-sensitive services, this metric can be more meaningful than queue depth alone.

### Message Count Metrics

The following metrics provide insight into message flow:

| Metric | Interpretation |
|---|---|
| `NumberOfMessagesSent` | Messages accepted by SQS |
| `NumberOfMessagesReceived` | Messages returned to consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing or other application actions |
| `NumberOfEmptyReceives` | Receive calls that returned no messages |

These metrics are not direct business-processing counters.

For example, a message can be received multiple times before deletion. Therefore, `NumberOfMessagesReceived` can exceed the number of unique messages sent.

Likewise, a delete operation does not prove that the business transaction completed correctly unless the application enforces that ordering.

## Discover Available Metrics

Use `list-metrics` to discover metrics published for a queue.

### List All SQS Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --region ap-south-1
```

### Filter by Metric Name

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --region ap-south-1
```

### Filter by Queue Name

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=orders \
    --region ap-south-1
```

SQS CloudWatch metrics commonly use the `QueueName` dimension.

Metrics may not appear immediately for a newly created or inactive queue. Metric discovery also depends on whether the queue has produced the relevant activity.

## Retrieve Metrics Using AWS CLI

`get-metric-statistics` retrieves metric data for a specific metric and dimension combination.

### Retrieve Visible Messages

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--namespace` | CloudWatch metric namespace |
| `--metric-name` | Metric being queried |
| `--dimensions` | Identifies the queue |
| `--start-time` | Beginning of the query interval |
| `--end-time` | End of the query interval |
| `--period` | Aggregation interval in seconds |
| `--statistics` | Requested aggregation statistic |

The example uses five-minute aggregation periods.

### Retrieve Multiple Statistics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Average Maximum Minimum \
    --region ap-south-1
```

For queue-depth monitoring, `Maximum` is often useful because it captures backlog spikes during the period.

### Retrieve Message Throughput

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name NumberOfMessagesSent \
    --dimensions Name=QueueName,Value=orders \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

Use `Sum` for count metrics when measuring the total number of operations during each period.

### Retrieve Oldest Message Age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

The metric is expressed in seconds.

Use it to detect processing delays that may violate application SLAs.

## Query Multiple Metrics with GetMetricData

`GetMetricData` is useful when monitoring several metrics together.

It supports multiple metric queries and metric math expressions in one request.

### Query Queue Depth and In-Flight Messages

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
                            "Value": "orders"
                        }
                    ]
                },
                "Period": 300,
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
                            "Value": "orders"
                        }
                    ]
                },
                "Period": 300,
                "Stat": "Maximum"
            },
            "ReturnData": true
        }
    ]' \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --region ap-south-1
```

### Why Use GetMetricData?

| Feature | `GetMetricStatistics` | `GetMetricData` |
|---|---|---|
| Query one metric | Yes | Yes |
| Query multiple metrics | Separate calls | Single request |
| Metric math | No | Yes |
| Complex dashboards and analysis | Limited | Better suited |
| Query efficiency for multiple metrics | Lower | Higher |

For monitoring applications and operational scripts that need several related metrics, prefer `GetMetricData`.

## Create CloudWatch Alarms

CloudWatch alarms evaluate metric data against configured thresholds.

An alarm can enter one of three primary states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric violates the configured threshold |
| `INSUFFICIENT_DATA` | Not enough metric data is available for evaluation |

Alarms can trigger actions such as:

- Publishing notifications to an SNS topic.
- Invoking supported automated actions.
- Scaling supported resources through configured integrations.
- Triggering incident-management workflows.

### Alarm for Queue Backlog

Create an alarm when visible messages exceed 1,000.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-backlog \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 2 \
    --datapoints-to-alarm 2 \
    --threshold 1000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

This alarm enters `ALARM` when the metric exceeds 1,000 for both evaluation periods.

### Alarm for Oldest Message Age

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-oldest-message-age \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 2 \
    --datapoints-to-alarm 2 \
    --threshold 300 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

This detects when the oldest visible message remains older than five minutes across the configured evaluation periods.

Choose thresholds according to the service's actual processing SLA.

### Alarm for In-Flight Messages

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-inflight-messages-high \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesNotVisible \
    --dimensions Name=QueueName,Value=orders \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 500 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

A high in-flight count is not necessarily a problem. Correlate it with message deletion rate, processing duration, and consumer concurrency.

### Alarm for DLQ Messages

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-dlq-messages-present \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

For critical workloads, even one message in the DLQ may require investigation.

### Inspect an Alarm

```bash
aws cloudwatch describe-alarms \
    --alarm-names orders-queue-backlog \
    --region ap-south-1
```

### Update an Alarm

Use `put-metric-alarm` again with the complete intended configuration.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-backlog \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 1500 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

Treat alarm updates as configuration changes. Keep alarm definitions in infrastructure as code or version-controlled deployment files.

### Delete an Alarm

```bash
aws cloudwatch delete-alarms \
    --alarm-names orders-queue-backlog \
    --region ap-south-1
```

Deleting an alarm does not delete the SQS queue or its messages.

## Metric Math for Queue Health

Metric math combines multiple metrics into a derived value.

It is useful when a single metric cannot adequately represent application health.

### Compare Messages Sent and Deleted

A difference between messages sent and deleted over a time interval can indicate accumulating work, but it is not an exact backlog calculation.

Reasons include:

- Messages may be received more than once.
- Messages may remain in flight.
- Messages may expire.
- Messages may be moved to a DLQ.
- The metrics are aggregated independently.

For accurate operational backlog monitoring, use queue-depth metrics directly.

### Calculate Message Deletion Rate

A useful metric is the rate of successful message deletion.

```text
Deletion rate = NumberOfMessagesDeleted / Period
```

This measures deletion operations per second during the period.

It does not necessarily represent unique business events completed.

### Calculate Failure Rate from Application Metrics

SQS does not expose a universal application-processing failure metric.

Instrument consumers with custom metrics such as:

- `MessagesProcessed`
- `MessagesProcessingFailed`
- `MessagesRetried`
- `MessagesDeadLettered`

A failure-rate expression can be defined as:

```text
100 * failed / (processed + failed)
```

Guard against division by zero and ensure the metrics use consistent dimensions and aggregation periods.

## Monitor Dead Letter Queues

DLQs should be monitored independently from source queues.

A growing DLQ indicates that messages are repeatedly failing or are otherwise being routed to the dead-letter destination.

### Inspect DLQ Depth

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

### Inspect DLQ Message Age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders-dlq \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

For Standard queues, the enqueue timestamp resets when a message moves to a DLQ. For FIFO queues, the original enqueue timestamp is preserved.

This difference affects how message age should be interpreted.

### DLQ Monitoring Recommendations

- Alert when visible DLQ messages exceed zero for critical queues.
- Track oldest-message age.
- Correlate DLQ growth with application deployments.
- Inspect receive counts and message attributes during investigations.
- Monitor redrive task activity.
- Keep recovery procedures documented.
- Do not automatically replay messages without validating the underlying failure.

## Monitor Consumer Processing

Queue metrics alone cannot explain whether a backend worker is healthy.

A consumer may receive and delete messages while producing incorrect business results. Conversely, a consumer may be processing correctly but temporarily unable to delete messages because of a network issue.

Instrument the application separately.

### Recommended Application Metrics

| Metric | Type | Purpose |
|---|---|---|
| `messages_received_total` | Counter | Messages returned by SQS |
| `messages_processed_total` | Counter | Successfully completed processing |
| `messages_failed_total` | Counter | Processing failures |
| `message_processing_duration_seconds` | Histogram | Processing latency |
| `message_delete_failures_total` | Counter | Failed SQS delete operations |
| `message_retry_total` | Counter | Application-level retries |
| `consumer_active_workers` | Gauge | Active processing workers |

Use dimensions such as:

- Environment.
- Service name.
- Queue name.
- Consumer group.
- Message type.

Avoid high-cardinality dimensions such as message IDs, user IDs, order IDs, and correlation IDs in CloudWatch metric dimensions. Keep those identifiers in logs and traces.

### Example Python Instrumentation

```python
import time

from prometheus_client import Counter, Histogram


MESSAGES_PROCESSED = Counter(
    "sqs_messages_processed_total",
    "Number of successfully processed SQS messages",
    ["queue"],
)

MESSAGES_FAILED = Counter(
    "sqs_messages_failed_total",
    "Number of failed SQS message processing attempts",
    ["queue"],
)

PROCESSING_DURATION = Histogram(
    "sqs_message_processing_duration_seconds",
    "Time spent processing SQS messages",
    ["queue"],
)


def process_message(queue_name: str, message: dict) -> None:
    started_at = time.perf_counter()

    try:
        handle_business_event(message)
        MESSAGES_PROCESSED.labels(queue=queue_name).inc()
    except Exception:
        MESSAGES_FAILED.labels(queue=queue_name).inc()
        raise
    finally:
        PROCESSING_DURATION.labels(queue=queue_name).observe(
            time.perf_counter() - started_at
        )
```

The example uses Prometheus instrumentation. In a CloudWatch-based observability architecture, these metrics can be exported through an appropriate collector or published using CloudWatch Embedded Metric Format.

Avoid publishing one CloudWatch metric per message. Aggregate metrics at the application or collector level.

## CloudWatch Dashboard

A dashboard provides a consolidated view of queue health.

A useful SQS dashboard should include:

- Visible message count.
- In-flight message count.
- Delayed message count.
- Oldest message age.
- Messages sent.
- Messages received.
- Messages deleted.
- DLQ depth.
- Application processing failures.

### Create a Dashboard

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
        "title": "Orders Queue Depth",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "orders",
            {
              "stat": "Maximum"
            }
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
        "title": "Orders In-Flight Messages",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesNotVisible",
            "QueueName",
            "orders",
            {
              "stat": "Maximum"
            }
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
        "title": "Orders Oldest Message Age",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateAgeOfOldestMessage",
            "QueueName",
            "orders",
            {
              "stat": "Maximum"
            }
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
        "title": "Orders DLQ Depth",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "orders-dlq",
            {
              "stat": "Maximum"
            }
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
    --dashboard-name orders-sqs-monitoring \
    --dashboard-body file://sqs-dashboard.json \
    --region ap-south-1
```

### List Dashboards

```bash
aws cloudwatch list-dashboards \
    --region ap-south-1
```

### Retrieve a Dashboard

```bash
aws cloudwatch get-dashboard \
    --dashboard-name orders-sqs-monitoring \
    --region ap-south-1
```

### Delete a Dashboard

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names orders-sqs-monitoring \
    --region ap-south-1
```

Dashboards are useful for operational visibility, but alarms should independently detect conditions requiring action.

## Monitor SQS with Boto3

Boto3 allows backend operations tooling to query CloudWatch metrics programmatically.

### Retrieve Queue Depth

```python
from datetime import datetime, timedelta, timezone

import boto3


def get_queue_depth(queue_name: str) -> list[dict]:
    cloudwatch = boto3.client(
        "cloudwatch",
        region_name="ap-south-1",
    )

    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=1)

    response = cloudwatch.get_metric_statistics(
        Namespace="AWS/SQS",
        MetricName="ApproximateNumberOfMessagesVisible",
        Dimensions=[
            {
                "Name": "QueueName",
                "Value": queue_name,
            }
        ],
        StartTime=start_time,
        EndTime=end_time,
        Period=300,
        Statistics=["Maximum"],
    )

    return sorted(
        response.get("Datapoints", []),
        key=lambda item: item["Timestamp"],
    )
```

### Retrieve Multiple Metrics

```python
from datetime import datetime, timedelta, timezone

import boto3


def get_queue_metrics(queue_name: str) -> dict:
    cloudwatch = boto3.client(
        "cloudwatch",
        region_name="ap-south-1",
    )

    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=1)

    queries = []

    metrics = {
        "visible": "ApproximateNumberOfMessagesVisible",
        "inflight": "ApproximateNumberOfMessagesNotVisible",
        "oldest_age": "ApproximateAgeOfOldestMessage",
    }

    for query_id, metric_name in metrics.items():
        queries.append(
            {
                "Id": query_id,
                "MetricStat": {
                    "Metric": {
                        "Namespace": "AWS/SQS",
                        "MetricName": metric_name,
                        "Dimensions": [
                            {
                                "Name": "QueueName",
                                "Value": queue_name,
                            }
                        ],
                    },
                    "Period": 300,
                    "Stat": "Maximum",
                },
                "ReturnData": True,
            }
        )

    response = cloudwatch.get_metric_data(
        MetricDataQueries=queries,
        StartTime=start_time,
        EndTime=end_time,
        ScanBy="TimestampAscending",
    )

    return {
        result["Id"]: result.get("Values", [])
        for result in response.get("MetricDataResults", [])
    }
```

For production monitoring services, also handle pagination through `NextToken`, partial metric results, throttling, and missing datapoints.

## Queue Monitoring and Auto Scaling

SQS queue metrics can drive consumer scaling.

For example, an ECS service can scale based on queue depth or a derived backlog-per-task metric.

```mermaid
flowchart TD
    Q[SQS Queue] --> M[CloudWatch Queue Metrics]
    M --> A[CloudWatch Alarm or Scaling Metric]
    A --> AS[Application Auto Scaling]
    AS --> ECS[ECS Worker Service]
    ECS --> C[More Consumer Capacity]
    C --> Q
```

### Scaling Considerations

Queue depth alone is not always a suitable scaling metric.

Consider:

- Current worker count.
- Average processing duration.
- Message arrival rate.
- Desired processing latency.
- Downstream database capacity.
- External API rate limits.
- Maximum safe consumer concurrency.

A backlog-per-worker metric can provide a better scaling signal than raw queue depth.

For example:

```text
Backlog per worker = Visible messages / Running workers
```

A target-tracking scaling policy can use a custom metric derived from queue depth and worker capacity.

### Avoid Scaling Instability

Aggressive scaling can cause:

- Database connection exhaustion.
- Downstream API throttling.
- Increased memory and CPU usage.
- Excessive worker startup and shutdown.
- Cost spikes.

Use minimum and maximum capacity limits, scale-out cooldowns, and scale-in protection where appropriate.

## High Availability and Reliability Monitoring

SQS is a regional managed service, but the surrounding consumer infrastructure and dependencies still require availability planning.

Monitor:

- Queue backlog during worker deployments.
- Consumer service desired and running task counts.
- Worker health checks.
- Database availability and connection utilization.
- Downstream API error rates.
- DLQ depth.
- Message age and processing latency.

For multi-Region architectures, monitor each Region independently and ensure dashboards and alarms use the correct Region and queue dimensions.

A queue's availability does not guarantee that the application can process messages. Consumer health and downstream dependency availability remain part of the system's reliability boundary.

## Cost Considerations

CloudWatch monitoring introduces costs depending on the metrics, alarms, dashboards, logs, and data ingestion used.

| Feature | Cost consideration |
|---|---|
| Standard AWS service metrics | Generally available without an additional metric publication charge |
| CloudWatch alarms | Charges depend on alarm type and usage |
| Dashboards | Pricing depends on dashboard usage and account pricing |
| Custom metrics | Additional metric charges may apply |
| CloudWatch Logs | Ingestion, storage, and query costs |
| CloudTrail data events | Additional event logging charges may apply |
| High-frequency API queries | API usage and throttling considerations |

Avoid creating a large number of high-cardinality custom metrics.

Use aggregated metrics, appropriate retention, and dashboards focused on operational decisions.

## Common Monitoring Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Monitoring only visible messages | In-flight or stuck messages remain unnoticed | Monitor visible, in-flight, and oldest-message metrics |
| Treating received messages as processed messages | Messages can be received repeatedly | Instrument successful business processing |
| Ignoring DLQ depth | Poison messages can accumulate silently | Create dedicated DLQ alarms |
| Using `Average` for every metric | Short-lived backlog spikes may be hidden | Choose statistics based on metric semantics |
| Setting thresholds without an SLA | Alerts may be noisy or too slow | Derive thresholds from processing requirements |
| Treating missing data as healthy in every case | Telemetry failures can be hidden | Configure missing-data behavior per workload |
| Scaling only on queue depth | Downstream dependencies can become overloaded | Include worker capacity and dependency limits |
| Ignoring metric dimensions | Queries may return no datapoints | Use the correct queue name and dimensions |
| Assuming CloudWatch metrics are exact | SQS metrics are approximate and can be delayed | Use trends and correlate with application telemetry |
| Using message IDs as metric dimensions | High cardinality increases cost and complexity | Keep identifiers in logs and traces |
| Assuming message deletion proves business success | A delete can occur independently of correct business completion | Commit business state before deleting the message |

## Production Monitoring Checklist

- [ ] Discover and verify the expected SQS CloudWatch metrics.
- [ ] Monitor visible messages and in-flight messages.
- [ ] Monitor delayed messages where delay queues or message timers are used.
- [ ] Monitor oldest-message age against the processing SLA.
- [ ] Track sent, received, and deleted message counts.
- [ ] Create alarms for sustained queue backlog.
- [ ] Create alarms for excessive message age.
- [ ] Create dedicated alarms for DLQ accumulation.
- [ ] Instrument application-level processing success and failure.
- [ ] Correlate queue metrics with worker health and downstream dependencies.
- [ ] Build dashboards for source queues and DLQs.
- [ ] Configure auto scaling with concurrency and dependency limits.
- [ ] Review alarm thresholds and missing-data behavior.
- [ ] Monitor CloudWatch and custom metric costs.
- [ ] Test alerts and recovery procedures before production rollout.

## Key Takeaways

- SQS CloudWatch metrics expose queue behavior, but application-level instrumentation is required to measure successful business processing.
- Monitor visible messages, in-flight messages, oldest-message age, and DLQ depth together to understand queue health.
- Use CloudWatch alarms for sustained backlog, processing delays, and dead-letter accumulation.
- Use `GetMetricData` and metric math for multi-metric analysis, and choose statistics according to each metric's semantics.
- Scale consumers using queue demand and worker capacity while protecting databases and downstream services from excessive concurrency.