# 03- Consumer Processing and Throughput Metrics

## Overview

Amazon Simple Queue Service (Amazon SQS) enables asynchronous communication between distributed application components. Producers publish messages to queues, and consumers retrieve and process them independently.

In production systems, monitoring queue depth alone is insufficient. A queue may contain messages while consumers are running, but the application can still experience processing failures, insufficient throughput, excessive retries, or downstream dependency bottlenecks.

Consumer processing and throughput monitoring provides visibility into how efficiently messages move through the processing pipeline.

The primary objectives are to:

- Measure consumer processing throughput.
- Track successful and failed message processing.
- Identify consumer capacity bottlenecks.
- Monitor processing latency and retry behavior.
- Detect inefficient polling and acknowledgement patterns.
- Correlate SQS activity with application and infrastructure metrics.
- Maintain processing SLAs under variable workloads.

A reliable monitoring strategy combines native SQS CloudWatch metrics with application-level instrumentation.

## Understanding Consumer Processing

### Consumer Processing Lifecycle

An SQS consumer generally follows this lifecycle:

1. Retrieve messages using `ReceiveMessage`.
2. Deserialize and validate message payloads.
3. Execute the business operation.
4. Commit database or downstream changes.
5. Delete successfully processed messages using `DeleteMessage`.

If processing fails, the consumer should not acknowledge the message as successfully completed. The message becomes available again after its visibility timeout expires, unless another recovery mechanism is configured.

```mermaid
flowchart TD
    A[Consumer Polls SQS] --> B[Receive Message]
    B --> C[Deserialize and Validate]
    C --> D[Execute Business Logic]
    D --> E{Processing Successful?}
    E -->|Yes| F[Commit Business Transaction]
    F --> G[Delete Message]
    G --> H[Processing Completed]
    E -->|No| I[Record Failure]
    I --> J[Message Becomes Visible After Timeout]
    J --> B
```

The order of business transaction completion and message deletion is important.

Deleting a message before committing the business transaction can cause data loss if the application crashes after deletion. Conversely, committing the transaction before deletion can result in duplicate processing if the consumer crashes before acknowledging the message.

This is why idempotent processing is essential.

### Consumer Processing States

| State | Description | Monitoring Concern |
|---|---|---|
| Received | Message retrieved from SQS | Retrieval rate |
| Validating | Payload is being validated | Validation failures |
| Processing | Business operation is executing | Processing duration |
| Committing | Database or downstream transaction is completing | Dependency latency |
| Acknowledged | Message deleted from SQS | Deletion rate |
| Failed | Processing operation failed | Failure rate |
| Retrying | Message becomes available for another attempt | Retry frequency |
| Dead-lettered | Message moved to a configured DLQ | DLQ activity |

SQS does not expose every application processing state as a native metric. Consumers must instrument these stages explicitly.

## Native SQS Throughput Metrics

SQS publishes native metrics under the CloudWatch namespace:

```text
AWS/SQS
```

The following metrics are particularly relevant to consumer throughput.

### NumberOfMessagesReceived

Measures the number of messages returned by SQS receive operations.

Use it to understand consumer retrieval activity.

It is not a successful processing counter. A message can be received multiple times when processing fails, visibility expires, or duplicate delivery occurs.

### NumberOfMessagesDeleted

Measures the number of messages deleted from the queue.

This is a useful indicator of message acknowledgement activity.

However, it does not independently prove that the intended business operation completed correctly. Application instrumentation should record business processing success separately.

### NumberOfEmptyReceives

Measures receive requests that return no messages.

A high value may indicate:

- Consumers are polling an idle queue.
- Short polling is generating unnecessary requests.
- Consumer count is excessive relative to incoming traffic.
- Polling configuration is inefficient.

Long polling can reduce empty receives and unnecessary API requests.

### ApproximateNumberOfMessagesNotVisible

Measures messages that have been received but are currently invisible to other consumers.

This metric helps estimate the in-flight workload.

A sustained high value may indicate:

- High consumer concurrency.
- Long-running processing operations.
- Consumers failing to acknowledge messages.
- Visibility timeouts that are too long.
- Workers that have become unresponsive.

### ApproximateNumberOfMessagesVisible

Measures messages currently available for retrieval.

When visible messages increase while deletion throughput remains low, consumer capacity may be insufficient.

### Native Metric Reference

| Metric | What It Measures | Monitoring Purpose |
|---|---|---|
| `NumberOfMessagesReceived` | Messages returned by receive operations | Consumer retrieval throughput |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Acknowledgement throughput |
| `NumberOfEmptyReceives` | Empty receive responses | Polling efficiency |
| `ApproximateNumberOfMessagesNotVisible` | In-flight messages | Consumer workload |
| `ApproximateNumberOfMessagesVisible` | Available messages | Pending backlog |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message | Processing delay |

SQS metrics are approximate operational measurements. Metric availability and reporting behavior depend on queue activity. Do not assume that every metric is continuously emitted.

## Consumer Throughput

### What Throughput Represents

Consumer throughput measures how many messages a consumer system processes successfully within a given time interval.

A basic throughput calculation is:

\[
\text{Throughput}
=
\frac{\text{Successfully Processed Messages}}
{\text{Time Interval}}
\]

For example, if a consumer processes 6,000 messages in 60 seconds:

\[
\text{Throughput}
=
\frac{6000}{60}
=
100 \text{ messages/second}
\]

For production monitoring, distinguish between:

- Retrieval throughput.
- Processing throughput.
- Acknowledgement throughput.
- Business completion throughput.

These measurements can differ significantly.

### Retrieval Throughput

Retrieval throughput measures how quickly consumers receive messages from SQS.

\[
\text{Retrieval Rate}
=
\frac{\text{Messages Received}}
{\text{Time Interval}}
\]

This measures queue consumption activity, not successful processing.

### Processing Throughput

Processing throughput measures successfully completed business operations.

\[
\text{Processing Rate}
=
\frac{\text{Successful Processing Count}}
{\text{Time Interval}}
\]

This should be measured inside the application.

### Acknowledgement Throughput

Acknowledgement throughput measures how quickly messages are deleted from SQS.

\[
\text{Acknowledgement Rate}
=
\frac{\text{Messages Deleted}}
{\text{Time Interval}}
\]

A large difference between retrieval and deletion rates can indicate retries, long-running processing, or acknowledgement failures.

These rates should be compared over aligned time windows. SQS metrics are approximate, and batching, duplicate delivery, and retries can produce differences that do not directly represent failed business operations.

## Consumer Processing Architecture

### Monitoring Architecture

```mermaid
flowchart TB
    P[Producers]
    Q[Amazon SQS]
    C[Consumer Workers]
    DB[(PostgreSQL)]
    EXT[External Services]

    SQS[Native SQS Metrics]
    APP[Application Metrics]
    LOGS[Structured Logs]
    CW[CloudWatch]
    DASH[CloudWatch Dashboard]
    ALARM[CloudWatch Alarms]
    SNS[Operations SNS Topic]

    P --> Q
    Q --> C
    C --> DB
    C --> EXT

    Q --> SQS
    C --> APP
    C --> LOGS

    SQS --> CW
    APP --> CW
    LOGS --> CW

    CW --> DASH
    CW --> ALARM
    ALARM --> SNS
```

The monitoring architecture has three important telemetry sources:

| Source | Responsibility |
|---|---|
| SQS metrics | Queue-level retrieval, deletion, and backlog behavior |
| Application metrics | Processing success, failure, duration, and retries |
| Structured logs | Detailed diagnostic information for individual processing attempts |

These sources should use consistent queue names, consumer identifiers, event types, and correlation identifiers wherever practical.

## Application-Level Consumer Metrics

### Why Custom Metrics Are Necessary

Native SQS metrics cannot determine:

- Whether JSON deserialization succeeded.
- Whether business validation passed.
- Whether a database transaction committed.
- Whether an external API call succeeded.
- Whether a duplicate event was detected.
- Whether a business operation reached its expected state.

Application-level metrics provide this visibility.

### Recommended Metrics

| Metric | Type | Description |
|---|---|---|
| `consumer_messages_received_total` | Counter | Messages retrieved by consumers |
| `consumer_messages_processed_total` | Counter | Successfully processed messages |
| `consumer_messages_failed_total` | Counter | Failed processing attempts |
| `consumer_processing_duration_seconds` | Histogram | Time spent processing messages |
| `consumer_messages_retried_total` | Counter | Processing retry attempts |
| `consumer_messages_duplicated_total` | Counter | Duplicate events detected |
| `consumer_messages_validation_failed_total` | Counter | Payload validation failures |
| `consumer_active_workers` | Gauge | Currently active worker count |
| `consumer_processing_in_progress` | Gauge | Number of active processing operations |
| `consumer_business_operations_completed_total` | Counter | Completed business operations |

These are application-defined metrics. They are not native SQS CloudWatch metrics.

### Metric Dimensions

Use bounded dimensions to support useful aggregation.

Recommended dimensions:

- Environment.
- Queue name.
- Consumer service.
- Event type.
- Processing result.

Avoid high-cardinality dimensions such as:

- Message ID.
- Customer ID.
- Order ID.
- Request ID.
- Trace ID.

High-cardinality dimensions can significantly increase CloudWatch custom metric costs and make dashboards difficult to operate.

Store individual identifiers in structured logs or traces instead.

## Measuring Processing Duration

### Processing Latency

Processing duration measures the time between starting and completing a consumer operation.

\[
\text{Processing Duration}
=
\text{Completion Time}
-
\text{Processing Start Time}
\]

For example:

```text
Message received:       10:00:00.000
Processing started:     10:00:00.020
Processing completed:   10:00:00.850

Processing duration:    830 ms
```

Measure processing duration separately from queue waiting time.

### Latency Percentiles

Average processing duration is insufficient for production monitoring because a small number of slow operations can have a significant impact on users.

Monitor:

| Percentile | Interpretation |
|---|---|
| P50 | Typical processing duration |
| P90 | Duration below which 90% of operations complete |
| P95 | Duration below which 95% of operations complete |
| P99 | Duration below which 99% of operations complete |

Example:

```text
Consumer Processing Latency

P50:  120 ms
P90:  450 ms
P95:  800 ms
P99:  3.2 seconds
```

The P99 value indicates that a small portion of messages takes significantly longer to process.

Investigate slow database queries, external API calls, lock contention, and large payloads.

### End-to-End Processing Latency

Processing duration does not include time spent waiting in the queue.

For end-to-end latency, use an event creation timestamp.

\[
\text{End-to-End Latency}
=
\text{Business Completion Time}
-
\text{Event Creation Time}
\]

Example:

```text
Event created:             10:00:00
Message received:          10:02:30
Business processing done:  10:02:32

Queue waiting time:         2 minutes 30 seconds
Processing duration:        2 seconds
End-to-end latency:         2 minutes 32 seconds
```

Use UTC timestamps and account for clock skew across distributed services.

For reliable latency calculations, preserve the original event creation timestamp across retries.

## Instrumenting a Python Consumer

### Boto3 Consumer Example

The following example demonstrates a consumer with structured logging, processing duration measurement, and explicit acknowledgement behavior.

```python
import json
import logging
import time
from collections.abc import Callable

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def process_order_event(event: dict) -> None:
    """
    Execute the application's business operation.

    Database changes and idempotency records should be
    committed transactionally inside this operation.
    """
    order_id = event["data"]["order_id"]

    logger.info(
        "Processing order event",
        extra={
            "event_type": event["event_type"],
            "order_id": order_id,
        },
    )


def consume_once(
    queue_url: str,
    processor: Callable[[dict], None],
) -> bool:
    try:
        response = sqs.receive_message(
            QueueUrl=queue_url,
            MaxNumberOfMessages=1,
            WaitTimeSeconds=20,
            VisibilityTimeout=120,
        )
    except (BotoCoreError, ClientError):
        logger.exception("Failed to receive SQS message")
        raise

    messages = response.get("Messages", [])

    if not messages:
        return False

    message = messages[0]
    started_at = time.perf_counter()

    try:
        event = json.loads(message["Body"])
        processor(event)

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=message["ReceiptHandle"],
        )

        duration = time.perf_counter() - started_at

        logger.info(
            "SQS message processed successfully",
            extra={
                "message_id": message["MessageId"],
                "event_type": event.get("event_type"),
                "processing_duration_seconds": duration,
            },
        )

    except Exception:
        logger.exception(
            "SQS message processing failed",
            extra={"message_id": message["MessageId"]},
        )

        # Do not delete the message.
        # SQS can make it available again after visibility timeout.

    return True
```

This is a processing example rather than a complete worker framework. Production implementations should also include:

- Application metrics.
- Idempotency handling.
- Controlled concurrency.
- Graceful shutdown.
- Retry classification.
- Visibility timeout management.
- Database transaction handling.
- Dead-letter queue configuration.

### Measuring Processing Duration with Prometheus

For containerized consumers, Prometheus instrumentation can provide application-level metrics.

```python
from prometheus_client import Counter, Gauge, Histogram

messages_received = Counter(
    "consumer_messages_received_total",
    "Total messages received by consumers",
    ["queue", "event_type"],
)

messages_processed = Counter(
    "consumer_messages_processed_total",
    "Total successfully processed messages",
    ["queue", "event_type"],
)

messages_failed = Counter(
    "consumer_messages_failed_total",
    "Total failed message processing attempts",
    ["queue", "event_type"],
)

processing_duration = Histogram(
    "consumer_processing_duration_seconds",
    "Message processing duration in seconds",
    ["queue", "event_type"],
    buckets=(0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30),
)

active_workers = Gauge(
    "consumer_active_workers",
    "Number of currently active consumer workers",
    ["queue"],
)
```

Instrument the actual processing operation:

```python
import time


def process_with_metrics(
    queue_name: str,
    event_type: str,
    event: dict,
    processor,
) -> None:
    started_at = time.perf_counter()

    messages_received.labels(
        queue=queue_name,
        event_type=event_type,
    ).inc()

    try:
        processor(event)

        messages_processed.labels(
            queue=queue_name,
            event_type=event_type,
        ).inc()

    except Exception:
        messages_failed.labels(
            queue=queue_name,
            event_type=event_type,
        ).inc()
        raise

    finally:
        processing_duration.labels(
            queue=queue_name,
            event_type=event_type,
        ).observe(time.perf_counter() - started_at)
```

Use Prometheus counters for cumulative events and histograms for latency distributions.

When exporting Prometheus metrics to CloudWatch, use an appropriate collector or exporter and configure dimension aggregation carefully.

## Batch Processing Metrics

### SQS Batch Operations

SQS supports batch operations for receiving, sending, and deleting messages.

Batch operations reduce API request overhead and can improve throughput.

Relevant API operations include:

| API | Purpose |
|---|---|
| `ReceiveMessage` | Retrieves up to 10 messages per request |
| `DeleteMessageBatch` | Deletes up to 10 messages per request |
| `SendMessageBatch` | Sends up to 10 messages per request |

A successful batch API response does not guarantee that every entry succeeded.

Batch responses can contain individual successful and failed entries.

### Batch Success Rate

A useful application metric is:

\[
\text{Batch Success Rate}
=
\frac{\text{Successfully Processed Entries}}
{\text{Total Processed Entries}}
\times 100
\]

For example:

```text
Batch size:               10
Successful entries:        8
Failed entries:            2

Batch success rate:       80%
```

Record entry-level outcomes instead of treating the entire batch as successful or failed.

### Batch Processing Considerations

- Track successful and failed entries independently.
- Retry only failed entries when the operation permits it.
- Preserve message identifiers for diagnostic correlation.
- Avoid allowing one failed entry to invalidate unrelated successful processing.
- Monitor batch processing duration.
- Tune batch size against memory, latency, and downstream capacity.

Larger batches can improve throughput but may increase processing latency and memory consumption.

## Long Polling and Consumer Efficiency

### Short Polling

Short polling checks a subset of SQS servers and may return immediately even when messages are available elsewhere.

This can result in empty responses.

### Long Polling

Long polling waits for messages to become available, up to the configured wait time.

It can reduce:

- Empty receive responses.
- Unnecessary API requests.
- Consumer polling overhead.
- SQS request costs.

Configure long polling with `WaitTimeSeconds` up to 20 seconds.

Example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)
```

### Polling Metrics

Monitor:

- `NumberOfEmptyReceives`.
- `NumberOfMessagesReceived`.
- Consumer polling requests.
- Worker idle time.
- Processing throughput.
- Receive API latency.

A high empty-receive count is not automatically a failure. It can be expected for low-volume or intermittently active queues.

### Polling Recommendations

- Prefer long polling for most background consumer workloads.
- Retrieve multiple messages when batch processing is appropriate.
- Avoid creating excessive idle workers.
- Tune polling behavior against message arrival patterns.
- Monitor API request volume and empty receives.

## Visibility Timeout and Processing Throughput

### Visibility Timeout

Visibility timeout controls how long a received message remains unavailable to other consumers.

If a consumer does not delete the message before the timeout expires, the message becomes visible again.

This can cause duplicate processing.

### Processing Duration and Visibility Timeout

Consider:

```text
Visibility timeout:     60 seconds
Processing duration:    90 seconds
```

The message may become visible while the original consumer is still processing it.

Another consumer can retrieve the same message, causing concurrent duplicate processing.

Configure the visibility timeout according to expected processing duration.

For variable-duration workloads, use `ChangeMessageVisibility` to extend the timeout when appropriate.

### Extending Visibility Timeout

```python
sqs.change_message_visibility(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=120,
)
```

The visibility timeout extension should be managed carefully.

- Extend it before the current timeout expires.
- Avoid indefinite extensions.
- Keep processing deadlines bounded.
- Handle worker crashes and shutdowns.
- Maintain idempotent processing.

The maximum visibility timeout for an SQS message is 12 hours from the time it is received.

## Consumer Concurrency and Capacity Planning

### Worker Concurrency

Consumer concurrency determines how many messages can be processed simultaneously.

A simplified throughput model is:

\[
T =
\frac{N \times B}{D}
\]

Where:

- \(T\) = Theoretical processing throughput.
- \(N\) = Number of concurrent workers.
- \(B\) = Messages processed per worker per batch.
- \(D\) = Average batch processing duration in seconds.

Example:

```text
Concurrent workers:       10
Messages per batch:        5
Batch duration:            2 seconds
```

\[
T =
\frac{10 \times 5}{2}
=
25 \text{ messages/second}
\]

This is a simplified estimate. Actual throughput depends on API latency, database capacity, downstream dependencies, retries, and worker scheduling.

### Concurrency Considerations

| Factor | Impact |
|---|---|
| CPU capacity | Limits CPU-bound processing |
| Database connections | Limits concurrent database operations |
| External API quotas | Limits downstream request throughput |
| Worker memory | Limits batch size and concurrency |
| Processing duration | Determines worker occupancy |
| Visibility timeout | Affects duplicate delivery risk |
| Queue type | Influences ordering and concurrency behavior |

Increasing worker count does not always increase throughput.

For example, if PostgreSQL can safely handle only 50 concurrent application queries, increasing consumers to 200 may cause connection exhaustion and increased latency.

### Capacity Planning

A practical capacity-planning process:

1. Measure incoming message rate.
2. Measure successful processing throughput.
3. Measure P95 and P99 processing duration.
4. Determine safe downstream concurrency.
5. Estimate the required worker count.
6. Load-test the configuration.
7. Define scaling limits and headroom.
8. Monitor backlog and message age during peak traffic.

## Consumer Autoscaling

### Why Autoscaling Matters

Queue-based workloads are often bursty.

Autoscaling allows consumers to increase capacity when backlog grows and reduce capacity when demand decreases.

Kubernetes deployments can use KEDA to scale based on SQS metrics.

### KEDA ScaledObject Example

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

The example uses 50 messages per replica as an illustrative scaling target.

Production configuration must also account for:

- IAM permissions.
- Worker startup time.
- Maximum replica count.
- Database connection limits.
- External service quotas.
- Visibility timeout.
- Graceful worker shutdown.
- Scale-down cooldown periods.

For FIFO queues, message group concurrency can limit actual processing parallelism even when additional workers are available.

## Monitoring Consumer Throughput with CloudWatch

### Query Message Retrieval Metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name NumberOfMessagesReceived \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Query Message Deletion Metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name NumberOfMessagesDeleted \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Query Empty Receive Metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name NumberOfEmptyReceives \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Discover Available Queue Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=orders-queue \
    --region ap-south-1
```

Metric reporting is approximate and may not be continuous for idle queues. Validate the actual metric series before depending on it for automated decisions.

## Throughput Dashboard Design

A production consumer dashboard should correlate queue activity with application performance.

| Dashboard Section | Metrics |
|---|---|
| Retrieval | Messages received |
| Processing | Successful and failed processing counts |
| Acknowledgement | Messages deleted |
| Latency | P50, P95, P99 processing duration |
| Polling | Empty receives and receive request volume |
| Capacity | Active workers and processing concurrency |
| Backlog | Visible and not-visible messages |
| Delay | Oldest message age |
| Reliability | Retry count, duplicate count, DLQ activity |
| Dependencies | Database latency, API errors, connection pool utilization |

### Example Dashboard JSON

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
        "title": "Message Retrieval and Deletion",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SQS",
            "NumberOfMessagesReceived",
            "QueueName",
            "orders-queue"
          ],
          [
            ".",
            "NumberOfMessagesDeleted",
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
        "title": "Consumer Backlog",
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
      "x": 0,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Consumer Polling Efficiency",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SQS",
            "NumberOfEmptyReceives",
            "QueueName",
            "orders-queue"
          ]
        ]
      }
    }
  ]
}
```

Deploy the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name SQS-Consumer-Throughput \
    --dashboard-body file://dashboard.json \
    --region ap-south-1
```

Application-level metrics should be added through the appropriate CloudWatch custom metric integration or monitoring platform.

## Consumer Processing Alarms

### Recommended Alarms

| Alarm | Metric | Purpose |
|---|---|---|
| Low deletion throughput | `NumberOfMessagesDeleted` | Detect reduced acknowledgement activity |
| High message age | `ApproximateAgeOfOldestMessage` | Detect processing delays |
| High in-flight count | `ApproximateNumberOfMessagesNotVisible` | Detect abnormal active workload |
| High empty receives | `NumberOfEmptyReceives` | Detect polling inefficiency |
| High processing failures | Application failure counter | Detect business processing errors |
| High processing latency | Application latency metric | Detect slow consumers |
| DLQ backlog | DLQ visible message count | Detect messages exceeding retry limits |

### Example Low Deletion Throughput Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-low-deletion-rate \
    --alarm-description "Orders queue deletion throughput is unexpectedly low" \
    --namespace AWS/SQS \
    --metric-name NumberOfMessagesDeleted \
    --dimensions Name=QueueName,Value=orders-queue \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 100 \
    --comparison-operator LessThanThreshold \
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This example detects low deletion activity over five-minute periods.

The threshold is illustrative. A low deletion rate is not necessarily unhealthy when the queue is idle.

A production alarm should account for expected incoming traffic. Where appropriate, use metric math or composite alarms to correlate low deletion throughput with visible backlog growth.

## Reliability and Failure Handling

### At-Least-Once Delivery

Standard SQS queues provide at-least-once delivery.

Consumers must tolerate duplicate messages because a message can be delivered more than once.

Monitoring should include:

- Duplicate processing attempts.
- Idempotency conflicts.
- Retry counts.
- Processing failures.
- DLQ activity.

### Idempotent Processing

Use a stable event identifier to prevent duplicate business operations.

A PostgreSQL table can track processed events:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The consumer should coordinate the idempotency record and business update within one database transaction.

This prevents repeated deliveries from creating duplicate business effects when the implementation is transactionally correct.

### Retry Monitoring

Retries are expected in distributed systems, but uncontrolled retries can reduce throughput and increase downstream load.

Monitor:

- Retry attempts per message.
- Retry rate over time.
- Processing failures by event type.
- Time between attempts.
- DLQ arrival rate.

Use bounded retries and a configured redrive policy.

### Dead-Letter Queue Monitoring

Monitor the following DLQ signals:

- Visible message count.
- Oldest message age.
- Messages received from the DLQ.
- Messages deleted from the DLQ.
- Redrive activity.

Investigate failure causes before replaying messages.

A replay operation should be controlled, observable, and safe against duplicate business effects.

## Operational Troubleshooting

### Low Processing Throughput

**Symptoms:**

- Visible messages increase.
- Deletion rate decreases.
- Message age increases.

**Possible causes:**

- Insufficient workers.
- Slow database operations.
- External API latency.
- CPU or memory pressure.
- Worker crashes.
- Excessive retries.

**Investigation:**

1. Compare sent, received, and deleted message rates.
2. Inspect consumer processing latency.
3. Review worker count and restart history.
4. Check database connection pool utilization.
5. Inspect external dependency latency.
6. Review application exceptions and retry patterns.

**Corrective actions:**

- Increase worker capacity when downstream systems allow it.
- Optimize slow operations.
- Resolve database or API bottlenecks.
- Tune batch size and concurrency.
- Introduce bounded retries and backpressure.

### High Retrieval Rate but Low Processing Success

**Symptoms:**

- Messages received increase.
- Successful processing remains low.
- Retry count increases.

**Possible causes:**

- Payload validation failures.
- Business logic exceptions.
- Database transaction failures.
- External service outages.
- Incorrect message schema.

**Corrective actions:**

- Inspect structured logs by event type.
- Validate producer and consumer schema compatibility.
- Classify transient and permanent failures.
- Correct dependency failures.
- Route repeatedly failing messages to a DLQ.

### High Empty Receive Count

**Symptoms:**

- Empty receive requests increase.
- Queue remains mostly idle.
- Consumer API request volume is high.

**Possible causes:**

- Short polling.
- Excessive consumer replicas.
- Low message arrival rate.
- Inefficient polling configuration.

**Corrective actions:**

- Enable long polling.
- Reduce unnecessary idle consumers.
- Review worker polling configuration.
- Evaluate request volume against workload demand.

### High In-Flight Message Count

**Symptoms:**

- Not-visible messages remain high.
- Deletion throughput is low.
- Message processing duration increases.

**Possible causes:**

- Slow processing.
- Stuck workers.
- Visibility timeout misconfiguration.
- Excessive concurrency.
- Downstream dependency bottlenecks.

**Corrective actions:**

- Inspect worker health.
- Compare processing duration with visibility timeout.
- Review database and external service latency.
- Tune worker concurrency.
- Extend visibility timeout only when required and safe.

## Production Best Practices

### Consumer Design

- Make message processing idempotent.
- Commit business transactions before deleting messages.
- Use structured logging and correlation identifiers.
- Handle malformed messages explicitly.
- Classify transient and permanent failures.
- Implement graceful worker shutdown.
- Keep processing operations bounded.

### Throughput Optimization

- Use long polling.
- Use batch operations where appropriate.
- Tune concurrency against downstream capacity.
- Measure processing duration percentiles.
- Avoid unnecessary message serialization overhead.
- Monitor empty receives and API request volume.
- Use load testing to establish realistic worker capacity.

### Monitoring

- Separate retrieval, processing, and acknowledgement metrics.
- Track processing success and failure rates.
- Monitor P95 and P99 processing latency.
- Correlate consumer metrics with queue depth.
- Monitor DLQ activity independently.
- Alert on business processing SLA violations.
- Avoid high-cardinality custom metric dimensions.

### Infrastructure

- Monitor worker CPU and memory.
- Track container restarts and deployment failures.
- Configure autoscaling with safe limits.
- Protect databases from excessive concurrency.
- Use least-privilege IAM permissions.
- Manage dashboards and alarms through infrastructure as code.

## Common Mistakes and Pitfalls

| Mistake | Why It Is Problematic | Recommended Approach |
|---|---|---|
| Treating received messages as processed | Retrieval does not guarantee business completion | Track successful processing separately |
| Using deletion count as the only success metric | Message deletion does not prove business correctness | Instrument business operation completion |
| Ignoring partial batch failures | Some batch entries can fail independently | Track and handle each entry |
| Increasing concurrency without limits | Can overload databases and external services | Establish safe concurrency limits |
| Ignoring processing percentiles | Average latency hides slow operations | Monitor P95 and P99 |
| Using short polling unnecessarily | Generates avoidable empty receives and requests | Prefer long polling |
| Setting visibility timeout too short | Can cause concurrent duplicate processing | Align timeout with processing duration |
| Retrying permanent failures indefinitely | Wastes capacity and increases backlog | Classify failures and use a DLQ |
| Using message IDs as metric dimensions | Creates high-cardinality metrics | Keep identifiers in logs and traces |
| Scaling only on visible messages | Ignores worker and downstream capacity | Combine queue and application metrics |

## Production Readiness Checklist

### Consumer Processing

- [ ] Successful processing is measured independently of message retrieval.
- [ ] Processing failures are recorded.
- [ ] Processing duration is measured.
- [ ] P95 and P99 latency are available.
- [ ] Idempotency is implemented.
- [ ] Message acknowledgement follows successful business processing.
- [ ] Retry behavior is observable.

### Throughput

- [ ] Retrieval throughput is monitored.
- [ ] Processing throughput is monitored.
- [ ] Deletion throughput is monitored.
- [ ] Empty receives are monitored.
- [ ] Batch operation failures are handled individually.
- [ ] Consumer concurrency is bounded.
- [ ] Worker capacity is validated through load testing.

### Reliability

- [ ] Visibility timeout matches expected processing duration.
- [ ] Long-running operations extend visibility when necessary.
- [ ] DLQ activity is monitored.
- [ ] Graceful shutdown is implemented.
- [ ] Duplicate delivery is handled safely.
- [ ] Downstream dependencies are monitored.

### Operations

- [ ] CloudWatch dashboards include queue and consumer metrics.
- [ ] Critical processing alarms are configured.
- [ ] Alarm notification delivery is tested.
- [ ] Logs contain correlation identifiers.
- [ ] Metrics use bounded dimensions.
- [ ] Autoscaling limits reflect downstream capacity.
- [ ] Operational recovery procedures are documented.

## Key Takeaways

- Distinguish message retrieval, business processing, and SQS acknowledgement throughput; they measure different stages of the consumer lifecycle.
- Combine native SQS metrics with application-level counters and latency histograms to understand actual processing performance.
- Monitor P95 and P99 processing duration, retries, duplicate events, and failure rates rather than relying only on average throughput.
- Optimize batch size, long polling, and worker concurrency while protecting databases and downstream services from excessive load.
- Use idempotent processing, appropriate visibility timeouts, bounded retries, and DLQs to maintain reliable consumer behavior.