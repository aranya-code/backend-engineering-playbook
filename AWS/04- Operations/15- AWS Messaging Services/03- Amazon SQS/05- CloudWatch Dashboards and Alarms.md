# 05- CloudWatch Dashboards and Alarms

## Overview

Amazon CloudWatch dashboards and alarms provide centralized visibility and automated alerting for Amazon Simple Queue Service (SQS). They help engineering teams understand queue health, detect processing bottlenecks, identify delivery failures, and respond to operational incidents before they affect downstream systems.

SQS exposes operational metrics through the `AWS/SQS` CloudWatch namespace. These metrics provide information about queue depth, in-flight messages, message age, producer activity, and consumer activity. CloudWatch dashboards visualize these metrics, while alarms evaluate metric conditions and trigger actions when configured thresholds are breached.

A production monitoring strategy should combine:

- **Queue-level metrics:** Backlog, in-flight messages, delayed messages, and oldest message age.
- **Consumer-level metrics:** Processing throughput, failures, processing duration, and worker availability.
- **Dead-letter queue metrics:** Failed message accumulation, message age, and recovery activity.
- **Business-level metrics:** Successful business operations, end-to-end event latency, and processing SLA compliance.
- **Infrastructure metrics:** ECS task health, Kubernetes pod availability, CPU, memory, and downstream dependency health.

CloudWatch dashboards and alarms complement application observability. Native SQS metrics alone cannot establish whether a business operation completed successfully.

## CloudWatch Monitoring Architecture

A typical monitoring architecture connects producers, SQS queues, consumers, application instrumentation, and CloudWatch.

```mermaid
flowchart TD
    P[Backend Producers] --> Q[Amazon SQS Queue]
    Q --> C[Consumer Workers]
    Q --> DLQ[Dead Letter Queue]

    C --> DB[(PostgreSQL)]
    C --> APP[Application Metrics]

    Q --> CW[Amazon CloudWatch]
    DLQ --> CW
    APP --> CW

    CW --> DASH[CloudWatch Dashboard]
    CW --> ALARM[CloudWatch Alarms]

    ALARM --> SNS[Amazon SNS]
    SNS --> ONCALL[Operations / On-call Team]
```

### Monitoring responsibilities

| Component | Monitoring responsibility |
|---|---|
| SQS source queue | Backlog, message age, in-flight messages, producer and consumer activity |
| SQS DLQ | Failed messages, oldest message age, recovery activity |
| Consumer application | Processing duration, failures, retries, successful business operations |
| Database | Connection saturation, query latency, transaction failures |
| ECS / Kubernetes | Worker availability, CPU, memory, restarts, deployment health |
| CloudWatch dashboard | Centralized operational visibility |
| CloudWatch alarms | Threshold evaluation and incident notification |
| SNS | Notification delivery to operational channels |

### Native metrics versus application metrics

Native SQS metrics describe queue activity. Application metrics describe what the consumer actually accomplishes.

| Requirement | Recommended metric source |
|---|---|
| Number of available messages | SQS |
| Number of in-flight messages | SQS |
| Approximate age of oldest message | SQS |
| Number of messages received | SQS |
| Number of messages successfully processed | Application |
| Processing duration | Application |
| Business operation failures | Application |
| End-to-end processing latency | Application |
| Worker CPU and memory | ECS, EKS, or container monitoring |

Do not treat `NumberOfMessagesReceived` as successful processing throughput. A message can be received multiple times, fail processing, and eventually move to a DLQ.

## CloudWatch Metrics for SQS

SQS publishes metrics in the `AWS/SQS` namespace.

Most queue-level metrics use the `QueueName` dimension. Metric availability and reporting behavior can vary depending on queue activity and metric semantics.

### Important queue metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Detect queue backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently being processed or otherwise in-flight | Observe consumer concurrency |
| `ApproximateNumberOfMessagesDelayed` | Messages unavailable until their delay expires | Detect delayed workloads |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest eligible message | Detect processing delays |
| `NumberOfMessagesSent` | Messages sent to the queue | Observe producer activity |
| `NumberOfMessagesReceived` | Messages returned by receive operations | Observe consumer retrieval activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Observe acknowledgement activity |
| `NumberOfEmptyReceives` | Receive requests that returned no messages | Investigate polling efficiency |
| `SentMessageSize` | Size of messages sent | Understand message-size patterns |

### Metric interpretation

Metrics must be interpreted together rather than independently.

For example:

- High visible messages and increasing oldest message age indicate that consumers may not be keeping up.
- High in-flight messages with low visible messages can indicate substantial active processing.
- High received messages with low deletion activity can indicate failures, slow processing, or visibility timeout issues.
- High empty receives can indicate inefficient polling or over-provisioned consumers.
- Increasing delayed messages may be expected when queue delay settings are intentionally used.

SQS metrics are approximate operational signals, not strongly consistent counters. Avoid using them as exact accounting records.

### Metric statistics

The CloudWatch statistic selected for a metric changes its interpretation.

| Statistic | Appropriate use |
|---|---|
| `Average` | Observe average metric behavior over an interval |
| `Maximum` | Detect the highest observed queue depth or age |
| `Minimum` | Understand the lowest observed value |
| `Sum` | Aggregate count metrics over a period |
| `SampleCount` | Understand the number of metric samples |

For queue depth and message age, `Maximum` is often useful for detecting short-lived spikes. `Average` is useful for understanding sustained trends.

For count metrics such as messages sent or deleted, `Sum` is generally appropriate when evaluating activity over a time interval.

Do not use `Sum` for queue depth metrics as though it represented the number of unique messages in the queue.

## Designing CloudWatch Dashboards

A CloudWatch dashboard should answer operational questions quickly:

- Is the queue healthy?
- Is the backlog increasing?
- Are consumers processing messages?
- Are messages becoming older?
- Are failures accumulating?
- Is the DLQ receiving messages?
- Is the system meeting its processing SLA?

Avoid building dashboards that display every available metric without an operational purpose.

### Recommended dashboard layout

A practical SQS dashboard can be divided into four sections.

| Section | Metrics | Purpose |
|---|---|---|
| Queue health | Visible, not visible, delayed, oldest message age | Understand backlog and processing pressure |
| Throughput | Sent, received, deleted | Compare producer and consumer activity |
| Consumer health | Processing success, failures, duration, active workers | Understand application performance |
| DLQ and recovery | DLQ depth, age, redrive activity | Detect and manage failed messages |

### Dashboard architecture

```mermaid
flowchart TD
    subgraph QUEUE["Queue Health"]
        V[Visible Messages]
        NV[In-flight Messages]
        D[Delayed Messages]
        A[Oldest Message Age]
    end

    subgraph THROUGHPUT["Throughput"]
        S[Messages Sent]
        R[Messages Received]
        DEL[Messages Deleted]
    end

    subgraph CONSUMER["Consumer Health"]
        P[Successful Processing]
        F[Processing Failures]
        T[Processing Duration]
        W[Active Workers]
    end

    subgraph DLQ["Dead Letter Queue"]
        DV[DLQ Visible Messages]
        DA[DLQ Oldest Message Age]
        RD[Redrive Activity]
    end

    QUEUE --> DASH[CloudWatch Dashboard]
    THROUGHPUT --> DASH
    CONSUMER --> DASH
    DLQ --> DASH
```

### Dashboard design recommendations

**Keep related metrics together.**

Visible messages, in-flight messages, and oldest message age should be displayed near each other. This makes it easier to correlate backlog growth with processing delays.

**Use consistent time ranges.**

Use the same time range across related widgets so that producer activity, consumer activity, and queue behavior can be compared accurately.

**Use appropriate periods.**

SQS metrics generally publish at one-minute intervals. A one-minute period is useful for operational dashboards, while longer periods can reduce noise when reviewing trends.

**Include application metrics.**

A queue can appear healthy while business processing is failing. Include application-level processing success and failure metrics alongside native SQS metrics.

**Avoid excessive dimensions.**

Use stable dimensions such as environment, service, queue, and event type where appropriate. Avoid high-cardinality dimensions such as message IDs, customer IDs, and request IDs.

## Creating a CloudWatch Dashboard

CloudWatch dashboards can be created through the AWS Console, AWS CLI, CloudFormation, or Terraform.

The following example creates a dashboard containing queue depth, in-flight messages, and oldest message age.

### Dashboard JSON

Create a file named `sqs-dashboard.json`.

```json
{
  "widgets": [
    {
      "type": "metric",
      "width": 12,
      "height": 6,
      "properties": {
        "title": "SQS Queue Depth",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Maximum",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "orders-queue"
          ],
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesNotVisible",
            "QueueName",
            "orders-queue"
          ],
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesDelayed",
            "QueueName",
            "orders-queue"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Oldest Message Age",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Maximum",
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateAgeOfOldestMessage",
            "QueueName",
            "orders-queue"
          ]
        ],
        "yAxis": {
          "left": {
            "min": 0
          }
        }
      }
    },
    {
      "type": "metric",
      "width": 12,
      "height": 6,
      "properties": {
        "title": "SQS Message Throughput",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SQS",
            "NumberOfMessagesSent",
            "QueueName",
            "orders-queue"
          ],
          [
            "AWS/SQS",
            "NumberOfMessagesReceived",
            "QueueName",
            "orders-queue"
          ],
          [
            "AWS/SQS",
            "NumberOfMessagesDeleted",
            "QueueName",
            "orders-queue"
          ]
        ]
      }
    }
  ]
}
```

The queue name and AWS Region must match the deployed infrastructure.

### Deploy the dashboard

```bash
aws cloudwatch put-dashboard \
  --dashboard-name production-sqs-monitoring \
  --dashboard-body file://sqs-dashboard.json \
  --region ap-south-1
```

### Retrieve dashboard configuration

```bash
aws cloudwatch get-dashboard \
  --dashboard-name production-sqs-monitoring \
  --region ap-south-1
```

### Delete a dashboard

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names production-sqs-monitoring \
  --region ap-south-1
```

Dashboards are regional resources. Ensure the dashboard widgets reference the correct Region and queue names.

## Creating CloudWatch Alarms

A CloudWatch alarm evaluates a metric or metric expression against a configured threshold.

An alarm can transition between three states:

| State | Meaning |
|---|---|
| `OK` | The evaluated metric does not currently breach the configured threshold |
| `ALARM` | The evaluated metric breaches the configured threshold |
| `INSUFFICIENT_DATA` | CloudWatch does not have sufficient data to evaluate the alarm |

An alarm can invoke configured actions when it transitions into a supported state.

Typical actions include:

- Publishing notifications through SNS.
- Triggering automated operational workflows.
- Invoking supported AWS service integrations.
- Sending notifications to incident-management systems through integrations.

### Alarm evaluation components

| Configuration | Description |
|---|---|
| Metric name | Metric being monitored |
| Namespace | Metric namespace, such as `AWS/SQS` |
| Dimensions | Identifies the metric resource |
| Statistic | Aggregation applied to metric samples |
| Period | Metric evaluation interval |
| Threshold | Value that triggers the alarm condition |
| Comparison operator | Determines how the metric is compared with the threshold |
| Evaluation periods | Number of periods considered |
| Datapoints to alarm | Number of breaching datapoints required |
| Missing data treatment | Defines how missing metric data is evaluated |
| Alarm actions | Actions executed when the alarm enters the configured state |

### Alarm evaluation example

Consider an alarm configured with:

- Metric: `ApproximateNumberOfMessagesVisible`
- Threshold: 1,000
- Period: 60 seconds
- Evaluation periods: 5
- Datapoints to alarm: 3

The alarm enters `ALARM` when at least three of the five evaluated periods breach the threshold.

This reduces sensitivity to a single short-lived spike while still detecting sustained backlog growth.

## Recommended SQS Alarms

A production SQS deployment should have alarms based on workload characteristics and processing SLAs.

| Alarm | Metric | Example condition | Severity |
|---|---|---|---|
| Queue backlog | `ApproximateNumberOfMessagesVisible` | Above workload threshold | Warning |
| Message age | `ApproximateAgeOfOldestMessage` | Above processing SLA | Critical |
| In-flight saturation | `ApproximateNumberOfMessagesNotVisible` | Persistently near operational capacity | Warning |
| DLQ accumulation | `ApproximateNumberOfMessagesVisible` on DLQ | Above zero for a critical queue | Critical |
| Consumer processing failures | Application failure metric | Above acceptable failure rate | Critical |
| Processing latency | Application latency metric | P95 exceeds SLA | Warning |
| Empty receives | `NumberOfEmptyReceives` | Persistently high relative to useful receives | Informational |

These conditions are examples, not universal thresholds. Configure them according to expected traffic, queue retention, processing duration, worker capacity, and business SLAs.

### Queue backlog alarm

A backlog alarm identifies sustained growth in messages waiting to be processed.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-backlog-high \
  --alarm-description "Orders queue backlog exceeds the configured threshold" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 1000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

The threshold of 1,000 is illustrative. A high-volume queue may routinely exceed this value without operational impact.

### Oldest message age alarm

Message age is often more meaningful than queue depth because it directly indicates how long messages have been waiting.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-message-age-high \
  --alarm-description "Oldest message age exceeds processing SLA" \
  --namespace AWS/SQS \
  --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 300 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

This example uses 300 seconds as the threshold.

Set the actual threshold based on the maximum acceptable processing delay. For time-sensitive workloads, the threshold may be much lower.

### In-flight message alarm

An in-flight alarm helps identify workloads where messages are being received but remain unacknowledged.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-inflight-high \
  --alarm-description "Orders queue has a sustained high in-flight message count" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesNotVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 800 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

A high in-flight count is not automatically a failure. It may indicate healthy concurrency. Investigate it together with processing duration, deletion activity, visibility timeout, and worker capacity.

### Dead-letter queue alarm

For critical workloads, even a small DLQ backlog may require investigation.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-dlq-messages-detected \
  --alarm-description "Messages have accumulated in the orders dead-letter queue" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

For a critical workflow, configure notification actions and an operational runbook for investigating and recovering DLQ messages.

## Connecting Alarms to SNS

CloudWatch alarms can publish notifications to an Amazon SNS topic.

A typical notification flow is:

```mermaid
sequenceDiagram
    participant SQS as Amazon SQS
    participant CW as CloudWatch
    participant AL as CloudWatch Alarm
    participant SNS as Amazon SNS
    participant OPS as Operations Team

    SQS->>CW: Publish queue metrics
    CW->>AL: Evaluate metric threshold
    AL->>AL: Transition to ALARM
    AL->>SNS: Publish notification
    SNS->>OPS: Deliver alert
    OPS->>SQS: Investigate queue health
```

### Create an SNS topic

```bash
aws sns create-topic \
  --name production-sqs-alerts \
  --region ap-south-1
```

The command returns a topic ARN.

### Subscribe an email endpoint

```bash
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:production-sqs-alerts \
  --protocol email \
  --notification-endpoint ops@example.com \
  --region ap-south-1
```

The subscriber must confirm the subscription before receiving email notifications.

### Attach an SNS action to an existing alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-backlog-high \
  --alarm-description "Orders queue backlog exceeds the configured threshold" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 1000 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:production-sqs-alerts \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

Use the actual SNS topic ARN returned by AWS.

### Verify alarm configuration

```bash
aws cloudwatch describe-alarms \
  --alarm-names orders-queue-backlog-high \
  --region ap-south-1
```

Check:

- Alarm state.
- Metric configuration.
- Evaluation periods.
- Threshold.
- Missing data treatment.
- Configured alarm actions.

An alarm can enter `ALARM` without successfully notifying the intended recipients if the SNS topic, subscription, permissions, or delivery configuration is incorrect. Test the complete notification path.

## Missing Data and Alarm Reliability

Missing metric data requires deliberate handling.

SQS metrics may not be emitted continuously for idle queues. Therefore, missing data does not necessarily mean the queue is unhealthy.

CloudWatch supports four missing-data treatments:

| Treatment | Behavior | Typical consideration |
|---|---|---|
| `breaching` | Missing data is treated as breaching | Useful when missing telemetry itself should trigger an alert |
| `notBreaching` | Missing data is treated as healthy | Often suitable for idle queue metrics |
| `ignore` | Maintains the current alarm state | Useful when missing samples should not change the state |
| `missing` | Missing data is treated as missing | Allows CloudWatch to evaluate insufficient data behavior |

The correct setting depends on the monitored metric and workload.

For example:

- An idle queue may legitimately have no metric samples.
- A consumer heartbeat metric should normally be emitted continuously while workers are expected to be running.
- Missing application telemetry during a deployment may indicate instrumentation or service availability problems.
- A critical processing SLA should not depend exclusively on queue metrics that may be absent during idle periods.

Use separate alarms for infrastructure availability and queue workload behavior.

## Monitoring Consumer Applications

Native SQS metrics cannot establish whether a consumer successfully completed a business operation.

For production systems, instrument the consumer application.

### Recommended application metrics

| Metric | Type | Purpose |
|---|---|---|
| `sqs_messages_processed_total` | Counter | Successful processing count |
| `sqs_messages_failed_total` | Counter | Processing failure count |
| `sqs_messages_retried_total` | Counter | Retry count |
| `sqs_processing_duration_seconds` | Histogram | Processing duration distribution |
| `sqs_active_workers` | Gauge | Active worker count |
| `sqs_business_operations_completed_total` | Counter | Successful business operations |
| `sqs_processing_latency_seconds` | Histogram | End-to-end processing latency |

Use bounded labels such as:

- Environment.
- Service.
- Queue.
- Event type.
- Outcome.

Avoid using message IDs, customer IDs, transaction IDs, or request IDs as metric labels. These create high cardinality and increase monitoring costs.

Put high-cardinality identifiers in structured logs and distributed traces instead.

### Python consumer instrumentation

The following example demonstrates application-level metrics using Prometheus client instrumentation.

```python
import json
import logging
import time

import boto3
from prometheus_client import Counter, Histogram

logger = logging.getLogger(__name__)

MESSAGES_PROCESSED = Counter(
    "sqs_messages_processed_total",
    "Number of successfully processed SQS messages",
    ["queue", "event_type"],
)

MESSAGES_FAILED = Counter(
    "sqs_messages_failed_total",
    "Number of failed SQS messages",
    ["queue", "event_type", "failure_type"],
)

PROCESSING_DURATION = Histogram(
    "sqs_processing_duration_seconds",
    "SQS message processing duration",
    ["queue", "event_type"],
)

sqs = boto3.client("sqs", region_name="ap-south-1")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"


def process_order(event: dict) -> None:
    """
    Perform the business operation.

    Production implementations should enforce idempotency and
    commit the business transaction before deleting the message.
    """
    order_id = event["order_id"]
    logger.info("Processing order", extra={"order_id": order_id})


def consume_messages() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        VisibilityTimeout=120,
        MessageAttributeNames=["All"],
        AttributeNames=["ApproximateReceiveCount"],
    )

    for message in response.get("Messages", []):
        event_type = "order_created"
        started_at = time.monotonic()

        try:
            event = json.loads(message["Body"])
            event_type = event.get("event_type", "unknown")

            with PROCESSING_DURATION.labels(
                queue="orders-queue",
                event_type=event_type,
            ).time():
                process_order(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"],
            )

            MESSAGES_PROCESSED.labels(
                queue="orders-queue",
                event_type=event_type,
            ).inc()

        except Exception as exc:
            MESSAGES_FAILED.labels(
                queue="orders-queue",
                event_type=event_type,
                failure_type=type(exc).__name__,
            ).inc()

            logger.exception(
                "SQS message processing failed",
                extra={
                    "message_id": message.get("MessageId"),
                    "processing_duration_seconds": (
                        time.monotonic() - started_at
                    ),
                },
            )
```

This is an instrumentation example, not a complete production consumer. A production implementation should also include:

- Idempotent business operations.
- Explicit retry classification.
- Graceful shutdown.
- Bounded concurrency.
- Visibility timeout management.
- Partial batch failure handling where applicable.
- Structured logging and trace correlation.
- A deliberate strategy for malformed and permanently invalid messages.

If using Prometheus, expose metrics through an exporter or scrape endpoint and configure the collection pipeline. If using CloudWatch Embedded Metric Format, emit structured metric records to CloudWatch Logs.

### CloudWatch Embedded Metric Format

CloudWatch Embedded Metric Format (EMF) allows applications to publish metrics through structured log events.

This is useful when applications already send logs to CloudWatch Logs and do not need a separate custom metric publishing client.

Example:

```python
import json
import logging
import time

logger = logging.getLogger(__name__)


def emit_processing_metric(
    *,
    queue_name: str,
    event_type: str,
    duration_seconds: float,
    success: bool,
) -> None:
    metric_document = {
        "_aws": {
            "Timestamp": int(time.time() * 1000),
            "CloudWatchMetrics": [
                {
                    "Namespace": "Backend/SQS",
                    "Dimensions": [["QueueName", "EventType"]],
                    "Metrics": [
                        {
                            "Name": "ProcessingDuration",
                            "Unit": "Seconds",
                        },
                        {
                            "Name": "ProcessingSuccess",
                            "Unit": "Count",
                        },
                    ],
                }
            ],
        },
        "QueueName": queue_name,
        "EventType": event_type,
        "ProcessingDuration": duration_seconds,
        "ProcessingSuccess": 1 if success else 0,
    }

    logger.info(json.dumps(metric_document))
```

The application must send these records to a CloudWatch Logs log group using a compatible logging pipeline.

EMF extracts the metric definitions and publishes the resulting CloudWatch metrics. Avoid unbounded dimension values because each unique dimension combination can create additional custom metric identities.

## Monitoring Message Processing Latency

Queue depth and message age are important, but they do not provide complete end-to-end latency visibility.

For business-critical workloads, measure the time between event creation and business completion.

\[
\text{End-to-End Latency}
=
\text{Processing Completion Time}
-
\text{Event Creation Time}
\]

For example, an order event may be published at 10:00:00 and completed at 10:00:08. The end-to-end processing latency is eight seconds.

Capture timestamps in UTC and account for clock skew between services.

### Recommended latency measurements

| Measurement | Description |
|---|---|
| Queue waiting time | Time between event publication and consumer processing start |
| Processing duration | Time spent executing the business operation |
| End-to-end latency | Time between event creation and successful business completion |
| Dependency latency | Time spent waiting for database or external API operations |

Use histograms to monitor latency distributions rather than relying only on averages.

For example:

- P50 represents typical processing behavior.
- P95 identifies slower processing experienced by a meaningful portion of requests.
- P99 highlights tail latency and exceptional delays.

Averages can hide a small number of extremely slow messages that violate business SLAs.

## CloudWatch Composite Alarms

Composite alarms combine the states of multiple existing alarms using logical expressions.

They are useful when a single operational incident can produce several correlated alarms.

For example, a queue backlog alarm may be less meaningful when consumers are intentionally stopped during maintenance. Combining queue backlog with consumer availability can provide more actionable alerting.

### Example architecture

```mermaid
flowchart TD
    A[Queue Backlog Alarm] --> C[Composite Alarm]
    B[Consumer Failure Alarm] --> C
    D[Message Age Alarm] --> C

    C -->|ALARM| SNS[Operations SNS Topic]
    SNS --> OPS[On-call Team]
```

### Create a composite alarm

Assume the following alarms already exist:

- `orders-queue-backlog-high`
- `orders-consumer-failures-high`
- `orders-message-age-high`

```bash
aws cloudwatch put-composite-alarm \
  --alarm-name orders-processing-health-critical \
  --alarm-description "Critical order processing degradation" \
  --alarm-rule "ALARM(orders-queue-backlog-high) AND (ALARM(orders-consumer-failures-high) OR ALARM(orders-message-age-high))" \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:production-sqs-alerts \
  --region ap-south-1
```

This alarm triggers when backlog is high and either consumer failures or message age indicates additional processing degradation.

Composite alarms reduce duplicate notifications, but they should not hide independent failures. Keep individual alarms available for diagnosis.

## Infrastructure as Code with Terraform

Dashboards and alarms should be managed through Infrastructure as Code rather than manually created in production.

Terraform provides resources for CloudWatch dashboards, metric alarms, and composite alarms.

### CloudWatch dashboard

```hcl
resource "aws_cloudwatch_dashboard" "sqs_monitoring" {
  dashboard_name = "production-sqs-monitoring"

  dashboard_body = jsonencode({
    widgets = [
      {
        type   = "metric"
        width  = 12
        height = 6

        properties = {
          title  = "Orders Queue Depth"
          region = var.aws_region
          period = 60
          stat   = "Maximum"
          view   = "timeSeries"

          metrics = [
            [
              "AWS/SQS",
              "ApproximateNumberOfMessagesVisible",
              "QueueName",
              aws_sqs_queue.orders.name
            ],
            [
              "AWS/SQS",
              "ApproximateNumberOfMessagesNotVisible",
              "QueueName",
              aws_sqs_queue.orders.name
            ]
          ]
        }
      },
      {
        type   = "metric"
        width  = 12
        height = 6

        properties = {
          title  = "Orders Oldest Message Age"
          region = var.aws_region
          period = 60
          stat   = "Maximum"
          view   = "timeSeries"

          metrics = [
            [
              "AWS/SQS",
              "ApproximateAgeOfOldestMessage",
              "QueueName",
              aws_sqs_queue.orders.name
            ]
          ]
        }
      }
    ]
  })
}
```

### Backlog alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_backlog" {
  alarm_name        = "orders-queue-backlog-high"
  alarm_description = "Orders queue backlog exceeds the configured threshold"

  namespace   = "AWS/SQS"
  metric_name = "ApproximateNumberOfMessagesVisible"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 3

  threshold           = 1000
  comparison_operator = "GreaterThanThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.sqs_alerts.arn
  ]
}
```

### Message age alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_message_age" {
  alarm_name        = "orders-queue-message-age-high"
  alarm_description = "Orders queue message age exceeds the processing SLA"

  namespace   = "AWS/SQS"
  metric_name = "ApproximateAgeOfOldestMessage"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 3

  threshold           = 300
  comparison_operator = "GreaterThanThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.sqs_alerts.arn
  ]
}
```

### DLQ alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_dlq_messages" {
  alarm_name        = "orders-dlq-messages-detected"
  alarm_description = "Messages have accumulated in the orders DLQ"

  namespace   = "AWS/SQS"
  metric_name = "ApproximateNumberOfMessagesVisible"

  dimensions = {
    QueueName = aws_sqs_queue.orders_dlq.name
  }

  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 1
  datapoints_to_alarm = 1

  threshold           = 0
  comparison_operator = "GreaterThanThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.sqs_alerts.arn
  ]
}
```

### Terraform implementation considerations

- Use variables for thresholds, Regions, queue names, and notification configuration.
- Reference queue resources directly rather than hardcoding queue names.
- Keep dashboard and alarm definitions in the same infrastructure module where practical.
- Separate development, staging, and production configurations.
- Review alarm changes during pull requests.
- Avoid creating duplicate alarms through overlapping Terraform modules.
- Validate dashboards and alarm expressions during deployment.
- Ensure the deployment role has the required CloudWatch and SNS permissions.

## Alarm Tuning and Operational Strategy

An alarm should represent an actionable condition, not simply an unusual metric value.

### Threshold selection

Consider the following inputs when defining thresholds:

- Expected message arrival rate.
- Normal consumer processing throughput.
- Maximum acceptable message age.
- Worker concurrency.
- Average and tail processing duration.
- Visibility timeout.
- Queue retention period.
- Downstream database and API capacity.
- Business SLA.

A threshold that is too low produces noisy alerts. A threshold that is too high allows failures to remain undetected.

### Queue backlog versus message age

Queue backlog and message age measure different aspects of system health.

| Scenario | Queue depth | Message age | Interpretation |
|---|---|---|---|
| Temporary traffic spike | High | Low | Backlog may be acceptable if it drains quickly |
| Slow consumer | Increasing | Increasing | Processing capacity may be insufficient |
| Stuck messages | Low or moderate | High | Some messages may be delayed or repeatedly failing |
| Healthy high-throughput queue | Fluctuating | Low | Consumers are keeping up |
| Consumer outage | Increasing | Increasing | Messages are accumulating without processing |

Use both metrics to avoid false conclusions.

### Alert severity

A practical severity model:

| Severity | Example condition | Expected response |
|---|---|---|
| Critical | Message age exceeds business SLA | Immediate investigation |
| Critical | DLQ receives messages for a critical workflow | Investigate failed processing |
| Warning | Backlog grows beyond normal capacity | Review consumer throughput |
| Warning | P95 processing latency increases | Investigate application performance |
| Informational | Empty receives increase | Review polling configuration |

Define alert ownership, response expectations, and escalation paths for each severity.

## Autoscaling Based on CloudWatch Metrics

CloudWatch metrics can support consumer autoscaling.

A common approach is to scale workers according to queue backlog and consumer capacity.

For example, an ECS service can use target tracking based on a custom metric, while Kubernetes consumers can use KEDA with an SQS trigger.

### Autoscaling considerations

- Queue depth alone does not represent the full workload.
- Message age can indicate whether current capacity meets the processing SLA.
- Worker startup time delays the effect of scaling.
- Downstream database connection limits constrain useful concurrency.
- FIFO queues may be limited by the number of active message groups.
- Visibility timeout and processing duration affect safe concurrency.
- Scale-in must not interrupt active processing unexpectedly.

Avoid scaling workers without considering downstream capacity. Increasing consumers can overload PostgreSQL or external APIs even when it reduces queue backlog.

## Monitoring and Troubleshooting

CloudWatch dashboards should support diagnosis, not only detection.

Use the following investigation sequence when an SQS alarm fires:

```mermaid
flowchart TD
    A[Alarm Triggered] --> B[Inspect Queue Depth]
    B --> C[Inspect Oldest Message Age]
    C --> D[Inspect In-flight Messages]
    D --> E[Compare Sent, Received, Deleted]
    E --> F[Inspect Consumer Application Metrics]
    F --> G{DLQ Messages Present?}
    G -->|Yes| H[Inspect DLQ and Failure Logs]
    G -->|No| I[Inspect Worker Capacity and Dependencies]
    H --> J[Identify Root Cause]
    I --> J
    J --> K[Apply Fix and Validate Recovery]
```

### Common operational scenarios

| Symptom | Possible cause | Investigation |
|---|---|---|
| Visible messages continuously increase | Consumer capacity is insufficient | Compare arrival rate and successful processing rate |
| Oldest message age increases | Messages are waiting too long | Inspect consumer availability and processing duration |
| In-flight messages remain high | Slow processing or missing acknowledgements | Inspect visibility timeout and deletion activity |
| Received count increases but deleted count does not | Processing failures or retries | Inspect application logs and retry behavior |
| DLQ depth increases | Messages repeatedly fail processing | Inspect receive count, payloads, and failure categories |
| Empty receives increase | Excessive polling or insufficient traffic | Review long polling and worker count |
| Alarm remains in insufficient data | Metric is missing or telemetry is unavailable | Inspect queue activity and missing-data configuration |
| Notifications are not delivered | SNS subscription or permissions issue | Verify topic, subscription, and alarm actions |

### Useful CLI commands

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All \
  --region ap-south-1
```

Retrieve queue depth:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --start-time "<START_TIME>" \
  --end-time "<END_TIME>" \
  --period 60 \
  --statistics Maximum \
  --region ap-south-1
```

Retrieve oldest message age:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=orders-queue \
  --start-time "<START_TIME>" \
  --end-time "<END_TIME>" \
  --period 60 \
  --statistics Maximum \
  --region ap-south-1
```

Inspect alarm history:

```bash
aws cloudwatch describe-alarm-history \
  --alarm-name orders-queue-backlog-high \
  --history-item-type StateUpdate \
  --region ap-south-1
```

List alarms:

```bash
aws cloudwatch describe-alarms \
  --state-value ALARM \
  --region ap-south-1
```

Inspect DLQ queue attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible \
  --region ap-south-1
```

CloudWatch metric retrieval APIs may return no datapoints when metrics have not been published for the requested interval. Do not interpret an empty result as proof that the metric value was zero.

## Security Considerations

Monitoring infrastructure often exposes operational details and should follow least-privilege access controls.

### IAM permissions

Separate permissions for monitoring, deployment, and operational recovery.

| Role | Typical permissions |
|---|---|
| Monitoring reader | Read CloudWatch metrics, dashboards, and alarm states |
| Deployment role | Create and update dashboards, alarms, and notification resources |
| Operations role | Inspect queues and perform approved recovery operations |
| Application role | Publish application metrics or write to designated log groups |

Avoid granting broad administrative permissions merely to allow dashboard access.

### Protect operational data

- Do not include message payloads or secrets in dashboard labels.
- Avoid logging sensitive message contents.
- Restrict access to CloudWatch Logs and dashboards.
- Encrypt SNS topics and CloudWatch log groups where required by the security policy.
- Review IAM policies for alarm and notification management.
- Audit infrastructure changes through deployment pipelines and AWS CloudTrail where applicable.

### Cross-account monitoring

For multi-account environments, centralized monitoring can provide a unified operational view.

Typical patterns include:

- Cross-account CloudWatch observability.
- Shared monitoring accounts.
- Centralized dashboards.
- Centralized notification and incident-management integrations.

Use explicit account and Region boundaries when configuring metric access. Validate that cross-account permissions and monitoring configuration are correctly established before relying on centralized dashboards.

## Cost Considerations

CloudWatch monitoring costs depend on the resources and features used.

Common cost contributors include:

- Custom metrics.
- CloudWatch alarms.
- Dashboards.
- CloudWatch Logs ingestion and retention.
- Metric filters.
- API usage.
- Cross-account observability features.
- SNS notification delivery.

SQS service metrics and custom application metrics have different billing considerations.

### Cost optimization practices

- Avoid unnecessary custom metric dimensions.
- Reuse dashboards for related queues where practical.
- Remove obsolete alarms and dashboards.
- Configure appropriate log retention periods.
- Avoid publishing high-frequency custom metrics without an operational need.
- Use metric math where it reduces the need for redundant custom metrics.
- Review CloudWatch costs as part of infrastructure cost analysis.

Do not reduce monitoring coverage simply to minimize cost. Prioritize metrics that detect business-impacting failures.

## Production Best Practices

A reliable SQS monitoring implementation should follow these practices:

- Monitor both queue depth and oldest message age.
- Track successful business processing independently of SQS receive and delete metrics.
- Configure DLQ alarms for critical workflows.
- Use application-level processing duration and failure metrics.
- Choose thresholds based on workload behavior and business SLAs.
- Treat missing metric data deliberately.
- Use composite alarms where correlated conditions reduce notification noise.
- Route critical notifications to an owned operational channel.
- Test alarm transitions and notification delivery.
- Manage dashboards and alarms through Terraform or another IaC solution.
- Keep dashboards focused on actionable operational questions.
- Monitor consumer infrastructure and downstream dependencies.
- Review alarm thresholds after major traffic or architecture changes.
- Maintain runbooks for backlog growth, consumer failures, and DLQ recovery.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Monitoring only visible messages | Does not reveal processing delay or in-flight pressure | Monitor queue depth, message age, and in-flight messages |
| Treating received messages as processed messages | A receive operation does not guarantee successful processing | Publish application-level success metrics |
| Treating deleted messages as proof of business completion | Queue acknowledgement is not a complete business audit record | Record successful business operations transactionally |
| Using arbitrary alarm thresholds | Creates noisy or ineffective alerting | Derive thresholds from workload and SLA requirements |
| Treating missing metrics as zero | Can hide telemetry failures or create false health signals | Configure missing-data behavior per metric |
| Ignoring DLQ monitoring | Failed messages can accumulate unnoticed | Create DLQ depth and age alarms |
| Creating too many custom dimensions | Increases metric cardinality and cost | Use bounded dimensions |
| Scaling only from queue depth | Can overload databases and downstream APIs | Include processing capacity and dependency limits |
| Creating dashboards manually | Makes environments inconsistent and difficult to reproduce | Use Infrastructure as Code |
| Never testing notification delivery | Alarms may exist without reaching operators | Test the complete alarm-to-notification path |
| Alerting on every temporary spike | Causes alert fatigue | Use evaluation periods and datapoints-to-alarm |
| Assuming an idle queue always emits metrics | Can produce misleading insufficient-data states | Understand SQS metric publication behavior |

## Operational Readiness Checklist

Before deploying SQS monitoring to production, verify the following:

- [ ] Queue depth dashboard is configured.
- [ ] Oldest message age is visible.
- [ ] In-flight and delayed message metrics are available where applicable.
- [ ] Producer and consumer throughput can be compared.
- [ ] Application processing success and failure metrics are published.
- [ ] Processing duration and end-to-end latency are monitored.
- [ ] Critical DLQs have dedicated dashboards or widgets.
- [ ] Backlog and message-age alarms have workload-specific thresholds.
- [ ] DLQ alarms are configured for critical workflows.
- [ ] Missing-data treatment is deliberate.
- [ ] SNS subscriptions are confirmed.
- [ ] Alarm notifications have been tested.
- [ ] Alarm ownership and escalation paths are documented.
- [ ] Dashboard and alarm resources are managed through IaC.
- [ ] IAM permissions follow least privilege.
- [ ] Monitoring costs and log retention are reviewed.
- [ ] Operational runbooks cover investigation and recovery.

## Key Takeaways

- CloudWatch dashboards provide visibility into SQS queue behavior, while alarms detect conditions that require operational attention.
- Monitor queue depth, oldest message age, in-flight messages, and DLQ accumulation together rather than relying on a single metric.
- Native SQS metrics describe queue activity; application-level metrics are required to measure successful business processing and end-to-end latency.
- Alarm thresholds, evaluation periods, and missing-data treatment must reflect workload characteristics and business SLAs.
- Manage dashboards, alarms, and notification integrations through Infrastructure as Code, and test the complete alerting path before production deployment.