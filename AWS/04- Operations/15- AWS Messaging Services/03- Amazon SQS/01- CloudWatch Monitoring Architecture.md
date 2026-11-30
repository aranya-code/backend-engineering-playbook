# 01- CloudWatch Monitoring Architecture

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service used to decouple distributed application components. In production systems, SQS provides asynchronous communication, workload buffering, traffic smoothing, and independent scaling between message producers and consumers.

Monitoring SQS requires more than checking whether messages are being published and consumed. A reliable monitoring architecture must establish visibility into:

- Queue throughput and message accumulation.
- Consumer processing capacity and failures.
- Message age and processing latency.
- Visibility timeout behavior and message retries.
- Dead-letter queue activity.
- Queue availability and operational configuration.
- End-to-end business processing health.

Amazon CloudWatch provides native SQS metrics, dashboards, alarms, and metric math. Application-level instrumentation complements these capabilities by exposing processing outcomes and business-level latency that SQS cannot observe directly.

A production monitoring architecture should distinguish between **message transport health** and **business processing health**. A message can be successfully received and deleted while the underlying business operation has failed if the application handles errors incorrectly.

## SQS Monitoring Architecture

### Monitoring Architecture Components

A typical SQS monitoring architecture contains the following components:

| Component | Responsibility |
|---|---|
| Amazon SQS | Stores messages and exposes queue-level metrics |
| Amazon CloudWatch Metrics | Collects native SQS metrics |
| CloudWatch Dashboards | Visualizes queue and consumer health |
| CloudWatch Alarms | Detects abnormal queue behavior |
| Amazon SNS | Distributes operational alarm notifications |
| CloudWatch Logs | Stores application and consumer logs |
| AWS CloudTrail | Records supported SQS API activity |
| Application Metrics | Tracks processing success, failures, and latency |
| Dead-Letter Queue | Isolates messages that exceed retry limits |

### High-Level Architecture

```mermaid
flowchart TB
    P[Application Producers]
    Q[Amazon SQS Queue]
    C[Consumer Workers]
    DLQ[Dead-Letter Queue]
    CW[Amazon CloudWatch]
    D[CloudWatch Dashboard]
    A[CloudWatch Alarms]
    SNS[Operations SNS Topic]
    OPS[Operations Team]
    LOGS[CloudWatch Logs]
    APP[Application Metrics]

    P --> Q
    Q --> C
    Q -. Failed message processing .-> DLQ

    Q --> CW
    DLQ --> CW
    C --> APP
    C --> LOGS

    CW --> D
    CW --> A
    APP --> CW
    LOGS --> CW

    A --> SNS
    SNS --> OPS
```

The architecture separates queue-level telemetry from application-level telemetry.

SQS metrics describe queue behavior, while application metrics describe what happens after consumers receive messages. Both are necessary for identifying processing failures and capacity bottlenecks.

### Monitoring Data Flow

```mermaid
sequenceDiagram
    participant Producer
    participant SQS
    participant Consumer
    participant CloudWatch
    participant Alarm
    participant SNS
    participant Operations

    Producer->>SQS: SendMessage
    SQS-->>Producer: MessageId
    SQS-->>CloudWatch: Publish queue metrics

    Consumer->>SQS: ReceiveMessage
    SQS-->>Consumer: Message
    Consumer->>Consumer: Process business operation

    alt Processing successful
        Consumer->>SQS: DeleteMessage
    else Processing failed
        Consumer->>SQS: Do not delete message
        Note over SQS: Message becomes visible after visibility timeout
    end

    CloudWatch->>Alarm: Evaluate metric
    Alarm->>SNS: Publish alarm notification
    SNS->>Operations: Deliver notification
```

CloudWatch metric publication and alarm evaluation are asynchronous. They do not participate in the synchronous message-processing path.

## Native SQS CloudWatch Metrics

### Metric Namespace

Amazon SQS publishes native metrics to the following CloudWatch namespace:

```text
AWS/SQS
```

Metrics are collected automatically for supported queues. Standard SQS metrics are generally published at one-minute intervals, although metric availability and reporting behavior vary by metric.

CloudWatch metrics are not a replacement for application instrumentation. They provide queue-level visibility but cannot determine whether a business operation completed correctly.

### Important SQS Metrics

| Metric | Description | Operational Significance |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate number of messages available for retrieval | Detects queue backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently being processed or invisible | Indicates in-flight workload |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of messages delayed and unavailable for immediate retrieval | Identifies delayed workload |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message available in the queue | Detects processing delays |
| `NumberOfMessagesSent` | Number of messages added to the queue | Measures incoming workload |
| `NumberOfMessagesReceived` | Number of messages returned by receive operations | Measures consumer retrieval activity |
| `NumberOfMessagesDeleted` | Number of messages deleted from the queue | Measures successful queue acknowledgements |
| `NumberOfEmptyReceives` | Number of receive requests that returned no messages | Helps identify inefficient polling |
| `SentMessageSize` | Size of messages sent to the queue | Tracks message payload size |

SQS metrics are approximate operational measurements. They should not be treated as strongly consistent queue counters.

### Understanding Queue Dimensions

SQS CloudWatch metrics commonly use the following dimension:

| Dimension | Description |
|---|---|
| `QueueName` | Name of the SQS queue |

Use the exact queue dimension when querying metrics.

For example:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Average Maximum \
    --region ap-south-1
```

The command retrieves the approximate number of visible messages for `orders-queue`.

Use `Maximum` when investigating backlog spikes. Use `Average` when examining queue behavior over a longer period.

For detailed metric discovery, inspect the available metric names and dimensions:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=orders-queue \
    --region ap-south-1
```

Metric availability can depend on queue activity and reporting behavior. An absent metric series does not automatically mean that the queue is healthy.

## Queue Health Monitoring

### Visible Messages

`ApproximateNumberOfMessagesVisible` measures messages currently available for retrieval.

A continuously increasing value can indicate:

- Consumer capacity is insufficient.
- Consumers are failing before deleting messages.
- Incoming traffic exceeds processing throughput.
- Consumers are unavailable.
- Downstream dependencies are slowing processing.

A temporary increase is not necessarily a problem. Producers may legitimately generate traffic faster than consumers can process it for short periods.

The important signal is sustained backlog growth combined with increasing message age.

### Not Visible Messages

`ApproximateNumberOfMessagesNotVisible` measures messages that have been received but are currently unavailable for retrieval.

These messages are commonly being processed by consumers or waiting for their visibility timeout to expire.

A high value can indicate:

- High consumer concurrency.
- Long-running processing operations.
- Consumers that receive messages but do not delete them.
- Visibility timeouts that are too long.
- Consumers that have become unresponsive.

A high in-flight count is not automatically unhealthy. It must be interpreted alongside processing latency, consumer concurrency, and message deletion rates.

### Delayed Messages

`ApproximateNumberOfMessagesDelayed` represents messages that are temporarily unavailable for retrieval because of queue-level or message-level delay configuration.

Monitor this metric when delayed delivery is part of the application design.

Unexpected increases can indicate incorrect delay configuration or producers applying unintended delivery delays.

### Oldest Message Age

`ApproximateAgeOfOldestMessage` is one of the most useful SQS operational metrics.

It measures how long the oldest available message has been in the queue.

Increasing message age usually indicates that messages are waiting longer than expected before being processed.

This metric is particularly useful for detecting:

- Consumer outages.
- Processing bottlenecks.
- Sustained backlog growth.
- Downstream dependency degradation.
- Workloads that cannot meet processing SLAs.

Example:

```text
Queue: orders-queue

Visible messages: 15,000
Not visible messages: 500
Oldest message age: 720 seconds
```

This indicates that a significant backlog exists and that the oldest available message has been waiting approximately 12 minutes.

The appropriate response depends on the application's processing SLA and expected workload.

### Queue Health Interpretation

| Signal | Possible Interpretation | Investigation |
|---|---|---|
| Visible messages increasing | Consumer throughput is insufficient | Check worker capacity and processing latency |
| Not visible messages increasing | More messages are in flight | Check worker concurrency and visibility timeout |
| Oldest message age increasing | Messages are waiting too long | Check consumer availability and backlog |
| Delayed messages increasing | Messages are intentionally or unexpectedly delayed | Inspect delay configuration |
| Empty receives increasing | Consumers are polling without receiving messages | Review polling strategy and traffic patterns |
| Messages received increasing without corresponding deletion | Messages may be retried or repeatedly processed | Inspect application failures and acknowledgements |

## Producer and Consumer Monitoring

### Producer Monitoring

SQS provides `NumberOfMessagesSent` to measure messages added to a queue.

However, queue metrics do not fully describe producer health.

A backend service should publish application-level metrics for:

- Message publishing attempts.
- Successful publishing operations.
- Publishing failures.
- Publishing latency.
- Retry count.
- Message payload size.
- Outbox backlog, when using the transactional outbox pattern.

For a Django or FastAPI service, publishing metrics can be emitted around the SQS client operation.

```python
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def publish_order_event(queue_url: str, event: dict) -> str:
    started_at = time.perf_counter()

    try:
        response = sqs.send_message(
            QueueUrl=queue_url,
            MessageBody=__import__("json").dumps(event),
        )

        elapsed = time.perf_counter() - started_at

        logger.info(
            "SQS message published",
            extra={
                "event_type": "order.created",
                "message_id": response["MessageId"],
                "publish_latency_seconds": elapsed,
            },
        )

        return response["MessageId"]

    except (BotoCoreError, ClientError):
        logger.exception(
            "Failed to publish order event",
            extra={"event_type": "order.created"},
        )
        raise
```

For production systems, prefer a dedicated JSON serializer and metrics client rather than relying exclusively on logs.

Do not log sensitive message payloads or credentials.

### Consumer Monitoring

Consumer monitoring should measure the complete processing lifecycle:

1. Message received.
2. Message deserialized and validated.
3. Business operation started.
4. Business operation completed or failed.
5. Message deleted or allowed to become visible again.

Recommended application metrics:

| Metric | Purpose |
|---|---|
| `consumer_messages_received_total` | Counts received messages |
| `consumer_messages_processed_total` | Counts successfully processed messages |
| `consumer_messages_failed_total` | Counts failed processing attempts |
| `consumer_processing_duration_seconds` | Measures processing latency |
| `consumer_retry_total` | Tracks retry activity |
| `consumer_duplicate_total` | Tracks duplicate event processing |
| `consumer_dlq_total` | Tracks messages routed to a DLQ |
| `consumer_active_workers` | Measures active worker capacity |

Use bounded dimensions such as queue name, consumer name, and event type. Avoid customer IDs, message IDs, request IDs, and other high-cardinality values as metric dimensions.

### Example Consumer Instrumentation

```python
import json
import logging
import time

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def process_order_event(event: dict) -> None:
    """
    Replace this function with the application's transactional
    business processing implementation.
    """
    logger.info(
        "Processing order event",
        extra={"event_type": event.get("event_type")},
    )


def consume_message(queue_url: str) -> bool:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=1,
        WaitTimeSeconds=20,
        VisibilityTimeout=120,
    )

    messages = response.get("Messages", [])

    if not messages:
        return False

    message = messages[0]
    started_at = time.perf_counter()

    try:
        event = json.loads(message["Body"])
        process_order_event(event)

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=message["ReceiptHandle"],
        )

        logger.info(
            "Message processed successfully",
            extra={
                "message_id": message["MessageId"],
                "processing_duration_seconds": (
                    time.perf_counter() - started_at
                ),
            },
        )

    except Exception:
        logger.exception(
            "Message processing failed",
            extra={"message_id": message["MessageId"]},
        )

        # Do not delete the message.
        # It becomes available again after its visibility timeout,
        # unless it is moved to a configured dead-letter queue.

    return True
```

This example demonstrates the processing lifecycle. A production consumer should also implement idempotency, structured metrics, bounded concurrency, graceful shutdown, and appropriate exception classification.

The consumer should not acknowledge a message before its business transaction has completed successfully.

## Visibility Timeout Monitoring

### What Visibility Timeout Represents

When a consumer receives an SQS message, the message becomes temporarily invisible to other consumers.

This period is controlled by the visibility timeout.

If the consumer does not delete the message before the timeout expires, SQS makes it available for retrieval again.

Visibility timeout is therefore closely related to duplicate processing, retries, and consumer reliability.

### Monitoring Implications

| Condition | Operational Impact |
|---|---|
| Timeout too short | Messages may reappear while the original consumer is still processing |
| Timeout too long | Failed messages take longer to become available for retry |
| Consumer crashes | Message becomes visible again after timeout |
| Processing duration exceeds timeout | Duplicate concurrent processing may occur |
| Incorrect acknowledgement handling | Messages may be deleted before business processing completes |

The visibility timeout should be configured based on realistic processing duration, including expected downstream latency.

For long-running workloads, use visibility timeout extensions where appropriate.

### Monitoring Strategy

Correlate the following signals:

- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesVisible`
- `ApproximateAgeOfOldestMessage`
- Application processing duration
- Consumer retry count
- Consumer worker health

SQS does not provide a complete native metric describing visibility-timeout expiration events for every message. Application-level instrumentation and log correlation are required to understand the exact failure pattern.

## Dead-Letter Queue Monitoring

### DLQ Architecture

A dead-letter queue stores messages that cannot be successfully processed after the configured maximum receive count.

It prevents repeatedly failing messages from continuously cycling through the main queue.

```mermaid
flowchart TD
    P[Producer]
    Q[Main SQS Queue]
    C[Consumer]
    R{Processing Successful?}
    D[Delete Message]
    V[Visibility Timeout Expires]
    DLQ[Dead-Letter Queue]
    O[Operations Investigation]

    P --> Q
    Q --> C
    C --> R

    R -->|Yes| D
    R -->|No| V
    V --> Q

    Q -->|Maximum Receive Count Exceeded| DLQ
    DLQ --> O
```

### DLQ Monitoring Metrics

Monitor the following metrics:

| Metric | Description |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available in the DLQ |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently being processed from the DLQ |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available DLQ message |
| `NumberOfMessagesSent` | Messages sent directly to the DLQ |
| `NumberOfMessagesReceived` | Messages received from the DLQ |
| `NumberOfMessagesDeleted` | Messages deleted from the DLQ |

For a source queue with a redrive policy, messages moved automatically to its DLQ are not necessarily represented by the DLQ's ordinary `NumberOfMessagesSent` metric in the same way as direct sends. Use the source queue's redrive-related metrics where applicable.

### Source Queue Redrive Metrics

SQS also exposes:

- `ApproximateNumberOfMessagesMovedToDeadLetterQueue`
- `ApproximateNumberOfMessagesMovedToDeadLetterQueue`

The redrive-related metric identifies messages moved from a source queue to a DLQ. Verify the exact available metric series and dimensions in CloudWatch for the queue configuration being monitored.

### DLQ Operational Recommendations

- Alert when a DLQ receives messages unexpectedly.
- Track DLQ message age and visible message count.
- Investigate failure causes before replaying messages.
- Validate that replay operations are idempotent.
- Preserve message identifiers and relevant failure context.
- Use controlled redrive operations instead of blindly moving all messages back to the source queue.
- Monitor the DLQ itself for backlog and processing failures.

A non-empty DLQ is not always an infrastructure failure, but it should have an explicit operational owner and recovery procedure.

## CloudWatch Dashboards

### Dashboard Design

A production SQS dashboard should provide an operational overview without requiring engineers to inspect individual metrics manually.

Recommended dashboard sections:

| Section | Metrics |
|---|---|
| Queue Throughput | Messages sent, received, deleted |
| Queue Backlog | Visible, not visible, delayed messages |
| Message Latency | Oldest message age |
| Consumer Efficiency | Processing duration, success and failure rates |
| DLQ Health | DLQ message count and oldest message age |
| Polling Efficiency | Empty receives |
| Infrastructure Health | Worker availability, CPU, memory, restarts |
| Business Processing | Completed operations and failed business transactions |

### Example CloudWatch Dashboard JSON

The following dashboard displays queue backlog, message age, and throughput.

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
        "title": "SQS Queue Backlog",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "orders-queue"
          ],
          [
            ".",
            "ApproximateNumberOfMessagesNotVisible",
            ".",
            "."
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
        "title": "Oldest Message Age",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateAgeOfOldestMessage",
            "QueueName",
            "orders-queue"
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
        "title": "Queue Throughput",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SQS",
            "NumberOfMessagesSent",
            "QueueName",
            "orders-queue"
          ],
          [
            ".",
            "NumberOfMessagesReceived",
            ".",
            "."
          ],
          [
            ".",
            "NumberOfMessagesDeleted",
            ".",
            "."
          ]
        ]
      }
    }
  ]
}
```

Create the dashboard using the AWS CLI:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name SQS-Production-Monitoring \
    --dashboard-body file://dashboard.json \
    --region ap-south-1
```

Dashboard metric names and dimensions should be validated against the actual queue metric series before deployment.

### Dashboard Design Recommendations

- Group related metrics into logical sections.
- Use consistent periods when comparing throughput.
- Display queue and DLQ metrics together.
- Include consumer-level metrics alongside SQS metrics.
- Add separate views for each critical queue.
- Avoid mixing unrelated queues in a single graph without clear labels.
- Use metric math carefully when calculating rates and ratios.
- Include links to relevant logs, runbooks, and operational procedures.

## CloudWatch Alarms

### Why Alarms Matter

Dashboards provide visibility, but engineers should not need to continuously watch them.

CloudWatch alarms evaluate metrics against configured conditions and initiate actions when thresholds are breached.

Typical SQS alarms detect:

- Sustained queue backlog.
- Excessive message age.
- Unexpected DLQ activity.
- Abnormally low consumer throughput.
- Abnormal in-flight message counts.

### Recommended Alarm Strategy

| Alarm | Metric | Example Condition | Severity |
|---|---|---|---|
| Queue backlog | `ApproximateNumberOfMessagesVisible` | Sustained backlog above workload-specific threshold | Warning |
| Oldest message age | `ApproximateAgeOfOldestMessage` | Message age exceeds processing SLA | Critical |
| DLQ activity | DLQ `ApproximateNumberOfMessagesVisible` | DLQ contains messages | Critical |
| In-flight messages | `ApproximateNumberOfMessagesNotVisible` | Sustained abnormal in-flight count | Warning |
| Producer throughput | `NumberOfMessagesSent` | Unexpected drop in message volume | Warning |
| Consumer throughput | `NumberOfMessagesDeleted` | Deletion rate drops while backlog increases | Critical |

Thresholds must be based on actual traffic, processing SLAs, and consumer capacity. Fixed values are examples, not universal production defaults.

### Creating a Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-high-backlog \
    --alarm-description "Orders queue backlog exceeds the operational threshold" \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-queue \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 5 \
    --datapoints-to-alarm 3 \
    --threshold 1000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This configuration triggers the alarm when at least three of five evaluation periods breach the configured threshold.

The threshold of 1,000 messages is illustrative and should be replaced with an application-specific value.

### Creating an Oldest Message Age Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-message-age \
    --alarm-description "Orders queue message age exceeds the processing SLA" \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders-queue \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 300 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This example alerts when the oldest available message exceeds five minutes for a sufficient number of evaluation periods.

### Missing Data Handling

CloudWatch alarms support several missing-data behaviors:

| Setting | Behavior |
|---|---|
| `breaching` | Treat missing data as breaching |
| `notBreaching` | Treat missing data as healthy |
| `ignore` | Retain the current alarm state |
| `missing` | Treat missing data as missing and evaluate according to CloudWatch alarm rules |

Missing data must be interpreted in the context of expected traffic.

For example, an idle queue may legitimately have no metric datapoints for certain metrics. Treating all missing data as healthy can hide monitoring failures, while treating all missing data as breaching can create unnecessary alerts.

### Alarm Design Best Practices

- Use multiple evaluation periods to reduce transient alerts.
- Alert on message age when processing latency matters.
- Monitor DLQ activity independently.
- Use separate warning and critical thresholds where appropriate.
- Avoid relying exclusively on visible message count.
- Configure alarm actions and test notification delivery.
- Use anomaly detection when traffic patterns are highly variable.
- Monitor the monitoring pipeline itself.

## Application-Level Monitoring

### Why Native Metrics Are Insufficient

SQS cannot determine whether an application successfully completed a business operation.

Consider an order-processing consumer:

1. It receives an order message.
2. It updates a PostgreSQL database.
3. It calls an external payment service.
4. It deletes the SQS message.

SQS can report message retrieval and deletion, but it cannot independently verify that the order reached the expected business state.

Application-level metrics are necessary to measure business correctness.

### Recommended Application Metrics

| Metric | Type | Description |
|---|---|---|
| `sqs_publish_attempts_total` | Counter | Publishing attempts |
| `sqs_publish_failures_total` | Counter | Publishing failures |
| `sqs_consumer_received_total` | Counter | Messages received by consumers |
| `sqs_consumer_processed_total` | Counter | Successfully processed messages |
| `sqs_consumer_failures_total` | Counter | Failed processing attempts |
| `sqs_consumer_processing_seconds` | Histogram | Processing duration |
| `sqs_consumer_retries_total` | Counter | Processing retries |
| `sqs_consumer_duplicates_total` | Counter | Duplicate event detections |
| `sqs_business_operations_completed_total` | Counter | Completed business operations |

These are application-defined metrics, not native SQS CloudWatch metrics.

### End-to-End Processing Latency

For asynchronous systems, message transport and business processing are separate stages.

A useful application-level measurement is:

\[
\text{End-to-End Latency}
=
\text{Processing Completion Time}
-
\text{Event Creation Time}
\]

Include timestamps in the event envelope:

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "created_at": "2026-11-26T10:30:00Z",
  "data": {
    "order_id": "order-98765"
  }
}
```

Consumers can use the event creation timestamp to calculate end-to-end latency.

Use UTC timestamps and account for clock skew between distributed services.

Do not assume SQS automatically provides complete distributed tracing context. Propagate correlation and trace identifiers through message attributes or the event envelope.

## Monitoring SQS Consumers on Docker and Kubernetes

### Containerized Consumer Monitoring

When consumers run in Docker or Kubernetes, queue metrics should be correlated with infrastructure metrics.

| Infrastructure Metric | Operational Purpose |
|---|---|
| CPU utilization | Detects CPU-bound processing |
| Memory utilization | Detects memory pressure |
| Container restarts | Identifies repeated crashes |
| Worker count | Measures available processing capacity |
| Pod readiness | Indicates whether workers can accept workload |
| Pod replicas | Shows autoscaling behavior |
| Processing duration | Identifies slow workloads |

A growing queue backlog combined with high CPU utilization may indicate that consumers need additional compute capacity or more efficient processing.

A growing backlog combined with low CPU utilization may indicate database bottlenecks, external API latency, connection pool exhaustion, or insufficient worker concurrency.

### Queue-Based Autoscaling

SQS backlog can be used as an input to autoscaling decisions.

For Kubernetes, a controller such as KEDA can scale deployments based on SQS queue metrics.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: orders-consumer-scaler
  namespace: backend
spec:
  scaleTargetRef:
    name: orders-consumer
  pollingInterval: 30
  cooldownPeriod: 300
  minReplicaCount: 2
  maxReplicaCount: 20
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue
        queueLength: "50"
        awsRegion: ap-south-1
```

The example uses a target queue length of 50 messages per replica as an illustrative scaling threshold.

Production configuration should also account for:

- IAM permissions for reading queue metrics.
- Worker startup time.
- Maximum database connections.
- Downstream API rate limits.
- Processing duration.
- Visibility timeout.
- Minimum worker capacity.
- Scale-down behavior during active processing.

Autoscaling solely on visible message count can be misleading. Consider message age, in-flight messages, and actual worker throughput.

## Security and Monitoring Access

Monitoring infrastructure requires carefully scoped permissions.

### IAM Permissions

Separate application permissions from monitoring permissions.

| Role | Typical Permissions |
|---|---|
| Producer | `sqs:SendMessage` |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility` |
| Monitoring role | CloudWatch metric read permissions |
| Deployment role | Permission to create or update dashboards and alarms |
| Operations role | Controlled access to queue inspection and recovery procedures |

Avoid granting broad SQS administrative permissions to consumer workloads.

### Encryption and Data Protection

Production monitoring should also account for message security:

- Use SSE-SQS or SSE-KMS where appropriate.
- Apply least-privilege KMS key policies.
- Avoid exposing message bodies in logs.
- Restrict access to CloudWatch Logs.
- Encrypt operational log storage.
- Protect alarm notification destinations.
- Avoid placing secrets or sensitive personal information in metric dimensions.

Monitoring data can expose operational details about the application's architecture and workload. Apply the same access-control discipline used for application infrastructure.

## Infrastructure as Code

Dashboards and alarms should be deployed through infrastructure as code to maintain consistent monitoring across environments.

### Terraform Example

```hcl
resource "aws_cloudwatch_metric_alarm" "sqs_backlog" {
  alarm_name          = "orders-queue-high-backlog"
  alarm_description   = "Orders queue backlog exceeds the configured threshold"

  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 3

  threshold           = 1000
  comparison_operator = "GreaterThanThreshold"

  treat_missing_data = "missing"

  dimensions = {
    QueueName = "orders-queue"
  }

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}

resource "aws_sns_topic" "operations_alerts" {
  name = "operations-alerts"
}
```

This example creates an SQS backlog alarm and a dedicated operational notification topic.

The SNS topic should be configured with the required subscriptions and access policies. Do not assume that creating the topic alone guarantees notification delivery.

### Deployment Recommendations

- Maintain dashboards and alarms alongside queue infrastructure.
- Use environment-specific thresholds.
- Avoid hardcoding account-specific identifiers.
- Reuse Terraform modules for standard monitoring patterns.
- Validate alarm configuration during CI/CD.
- Test notification delivery after deployment.
- Review monitoring changes as part of infrastructure code reviews.

## Production Monitoring Strategy

### Monitoring by Workload Type

Different SQS workloads require different operational signals.

| Workload | Primary Monitoring Focus |
|---|---|
| Order processing | Message age, processing failures, business completion |
| Email notifications | Delivery attempts, retries, DLQ activity |
| Background reports | Processing duration, worker capacity, backlog |
| Data ingestion | Queue growth, consumer throughput, processing latency |
| Payment workflows | Duplicate handling, failure rate, end-to-end completion |
| Scheduled jobs | Delayed messages, execution latency, missed processing |

### Alert Prioritization

Not every metric requires an immediate page.

A practical alerting strategy separates operational symptoms from business impact.

| Severity | Example | Response |
|---|---|---|
| Critical | Message age exceeds a strict business SLA | Immediate investigation |
| Critical | DLQ receives messages from a critical workflow | Investigate failed processing |
| Warning | Backlog grows temporarily | Monitor consumer throughput |
| Warning | In-flight messages remain unusually high | Inspect worker behavior |
| Informational | Empty receives increase during idle periods | Review polling efficiency if costs matter |

Alerts should be actionable. Every critical alarm should have a corresponding investigation procedure and operational owner.

### Queue Capacity and In-Flight Limits

SQS queues have service quotas and in-flight message limits. These limits differ by queue type and configuration.

For standard queues, the in-flight message quota is generally much higher than for FIFO queues. FIFO queues have a substantially lower in-flight limit.

Monitor the relationship between:

- Number of in-flight messages.
- Consumer concurrency.
- Receive batch size.
- Visibility timeout.
- Message processing duration.
- Queue type and service quotas.

When consumers approach in-flight limits, additional receive operations may fail to make progress even when visible messages remain.

Review current AWS service quotas for the selected queue type and Region rather than assuming a universal limit.

### Cost Considerations

Monitoring introduces additional costs through CloudWatch metrics, dashboards, alarms, logs, and custom metrics.

Operational recommendations:

- Avoid unnecessary high-cardinality custom metrics.
- Use structured logs with appropriate retention.
- Review dashboard and alarm counts.
- Avoid excessively frequent custom metric publication.
- Use metric filters only when they provide meaningful operational value.
- Monitor empty receives and polling behavior.
- Prefer long polling to reduce unnecessary receive requests.

SQS monitoring should provide sufficient operational visibility without generating excessive telemetry or alert noise.

## Common Monitoring Mistakes

| Mistake | Why It Is Problematic | Recommended Approach |
|---|---|---|
| Monitoring only visible messages | Misses processing latency and in-flight behavior | Monitor backlog, age, in-flight messages, and consumer metrics |
| Treating received messages as completed | Receiving does not mean business processing succeeded | Track successful processing separately |
| Ignoring message age | Backlog size alone does not show how long messages wait | Alert on oldest message age |
| Ignoring DLQ activity | Failed messages may accumulate unnoticed | Monitor DLQ depth and age |
| Using fixed thresholds everywhere | Different workloads have different throughput and SLAs | Establish workload-specific thresholds |
| Ignoring visibility timeout | Messages may be processed more than once | Correlate processing duration with timeout configuration |
| Treating missing metrics as healthy | Missing data can hide monitoring or reporting problems | Define missing-data behavior deliberately |
| Scaling only on queue depth | Does not account for worker capacity or downstream bottlenecks | Combine queue and consumer metrics |
| Logging complete message bodies | May expose sensitive information | Log identifiers and sanitized metadata |
| Ignoring duplicate processing | SQS consumers must tolerate at-least-once delivery | Implement idempotent processing |

## Production Readiness Checklist

### Queue Monitoring

- [ ] Visible message count is monitored.
- [ ] In-flight message count is monitored.
- [ ] Delayed message count is monitored where applicable.
- [ ] Oldest message age has an alarm.
- [ ] Message send, receive, and delete rates are visible.
- [ ] Queue dimensions and metric series are validated.

### Consumer Monitoring

- [ ] Consumer processing success and failure rates are recorded.
- [ ] Processing latency is measured.
- [ ] Worker availability is monitored.
- [ ] Retry behavior is observable.
- [ ] Duplicate processing is tracked.
- [ ] Business completion is measured independently of message deletion.

### DLQ Monitoring

- [ ] A DLQ is configured where required.
- [ ] DLQ message count is monitored.
- [ ] DLQ message age is monitored.
- [ ] Redrive procedures are documented.
- [ ] Replay operations are idempotent and controlled.

### Alerting and Operations

- [ ] Critical CloudWatch alarms are configured.
- [ ] Alarm notifications are tested.
- [ ] Missing-data behavior is intentional.
- [ ] Dashboards cover queue and consumer health.
- [ ] Alarm thresholds reflect workload SLAs.
- [ ] Monitoring resources are managed through infrastructure as code.
- [ ] Operational runbooks define investigation and recovery steps.

## Key Takeaways

- CloudWatch provides native SQS metrics for queue depth, throughput, message age, and in-flight workload, but these metrics are approximate operational signals.
- Monitor visible messages, not-visible messages, and oldest message age together to understand queue health and processing bottlenecks.
- SQS metrics cannot prove business completion; instrument producers and consumers with application-level success, failure, retry, and latency metrics.
- Monitor dead-letter queues independently and use controlled, idempotent recovery procedures.
- Combine CloudWatch dashboards, actionable alarms, application telemetry, and infrastructure monitoring to operate SQS reliably at scale.