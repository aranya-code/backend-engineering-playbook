# 02- Queue Depth and Message Age Monitoring

## Overview

Amazon Simple Queue Service (Amazon SQS) provides asynchronous message delivery between distributed application components. Queue depth and message age are two of the most important operational signals for determining whether an SQS-based system is keeping up with incoming workload.

Queue depth indicates how much work is waiting to be processed. Message age indicates how long messages have been waiting. Together, these metrics help identify consumer bottlenecks, processing delays, capacity shortages, and failures in asynchronous workflows.

A queue can have a large backlog without violating its processing SLA if consumers are keeping pace with the workload. Conversely, a relatively small backlog can be operationally critical when messages represent time-sensitive operations.

Production monitoring should therefore evaluate queue depth and message age in relation to:

- Incoming message rate.
- Consumer processing throughput.
- Processing duration.
- Consumer concurrency.
- Visibility timeout.
- Retry behavior.
- Dead-letter queue activity.
- Business processing SLAs.

## Understanding Queue Depth

### What Queue Depth Represents

Queue depth describes the number of messages currently in different SQS queue states.

SQS exposes approximate metrics for these states:

| Metric | Meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages received by consumers but currently invisible |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed and not yet available for retrieval |

These metrics provide different views of the workload. They should not be treated as interchangeable.

### Visible Messages

`ApproximateNumberOfMessagesVisible` represents messages currently available for consumers to retrieve.

This is the primary metric for monitoring pending queue backlog.

A growing visible message count can indicate:

- Producers are generating messages faster than consumers process them.
- Consumers are unavailable or under-provisioned.
- Processing duration has increased.
- Consumers are failing and messages are becoming visible again.
- Downstream dependencies are preventing successful processing.

Example:

```text
Queue: orders-queue

Visible messages:      12,000
Not visible messages:   1,500
Delayed messages:         200
```

The queue has approximately 12,000 messages waiting for retrieval, 1,500 messages currently in flight, and 200 messages delayed.

A single queue-depth value does not reveal whether the system is healthy. The trend and processing throughput are equally important.

### Not Visible Messages

`ApproximateNumberOfMessagesNotVisible` represents messages that have been received but are temporarily unavailable to other consumers.

These messages are commonly being processed.

A high value can indicate:

- High consumer concurrency.
- Long-running processing operations.
- Slow database or external API calls.
- Consumers that have received messages but have not deleted them.
- Visibility timeouts that are too long.
- Consumer failures that have not yet reached the visibility timeout.

A high in-flight count is not necessarily a problem. It should be interpreted alongside consumer capacity, processing duration, and message deletion activity.

### Delayed Messages

`ApproximateNumberOfMessagesDelayed` represents messages that are temporarily unavailable for retrieval because of queue-level or message-level delay settings.

Monitor this metric when delayed delivery is part of the workload design.

Unexpected increases may indicate incorrect producer configuration or unintended delivery delays.

## Understanding Message Age

### Approximate Age of the Oldest Message

`ApproximateAgeOfOldestMessage` measures the approximate age of the oldest available message in the queue.

It is a critical indicator of processing latency and queue health.

A message can remain in the queue for an extended period even when the total backlog is relatively small.

For example:

```text
Queue: payment-events

Visible messages: 150
Oldest message age: 900 seconds
```

The queue contains approximately 150 available messages, but the oldest available message has been waiting for around 15 minutes.

If the payment workflow has a two-minute processing SLA, this is a serious operational issue despite the relatively small queue depth.

### Why Message Age Matters

Message age helps identify problems that queue depth alone cannot reveal.

It is useful for:

- Detecting consumer outages.
- Measuring asynchronous processing delays.
- Identifying sustained throughput shortages.
- Detecting downstream service degradation.
- Monitoring business processing SLAs.
- Prioritizing operational incidents.

Message age is particularly important for workflows such as payment processing, order fulfillment, notifications, and time-sensitive background jobs.

### Message Age and Processing Latency

Message age and application processing duration measure different stages.

| Measurement | Meaning |
|---|---|
| Queue message age | Time a message has been waiting in the queue |
| Consumer processing duration | Time spent executing the business operation |
| End-to-end processing latency | Time between event creation and business completion |

For example:

```text
Event created:             10:00:00
Message received:          10:04:00
Processing completed:      10:04:08

Queue waiting time:         4 minutes
Processing duration:        8 seconds
End-to-end latency:         4 minutes 8 seconds
```

A consumer can process messages quickly while the queue continues accumulating backlog. This usually indicates that incoming workload exceeds available processing throughput.

## Queue Depth and Message Age Architecture

### Monitoring Architecture

```mermaid
flowchart TB
    P[Producers]
    Q[Amazon SQS Queue]
    C[Consumer Workers]
    DB[(PostgreSQL / Downstream Services)]
    CW[CloudWatch Metrics]
    D[CloudWatch Dashboard]
    A[CloudWatch Alarms]
    SNS[Operations SNS Topic]
    OPS[Operations Team]
    DLQ[Dead-Letter Queue]

    P --> Q
    Q --> C
    C --> DB
    Q -. Failed messages .-> DLQ

    Q --> CW
    DLQ --> CW
    C --> CW

    CW --> D
    CW --> A
    A --> SNS
    SNS --> OPS
```

CloudWatch collects native SQS metrics automatically. Application instrumentation supplies additional processing and business-level measurements.

### Queue Processing Lifecycle

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS Queue
    participant C as Consumer
    participant DB as Database
    participant CW as CloudWatch

    P->>Q: SendMessage
    Note over Q: Message becomes visible

    CW-->>CW: Observe queue metrics

    C->>Q: ReceiveMessage
    Q-->>C: Return message
    Note over Q: Message becomes invisible

    C->>DB: Execute business operation

    alt Processing succeeds
        DB-->>C: Transaction committed
        C->>Q: DeleteMessage
    else Processing fails
        DB-->>C: Error
        Note over Q: Message becomes visible after timeout
    end

    CW-->>CW: Observe updated queue metrics
```

Queue metrics are asynchronous operational measurements. They do not provide a synchronous guarantee about the state of every individual message.

## Factors That Influence Queue Depth

### Producer Throughput

Producer throughput determines how quickly messages enter the queue.

SQS exposes the following metric:

`NumberOfMessagesSent`

Use this metric to understand incoming workload.

A sustained increase in producer throughput can cause backlog growth if consumer capacity remains unchanged.

Monitor:

- Messages sent per minute.
- Producer publishing failures.
- Publishing latency.
- Retry rates.
- Message payload size.

When multiple producers publish to the same queue, aggregate throughput should be evaluated alongside workload distribution.

### Consumer Throughput

Consumer throughput represents the rate at which messages are successfully processed and removed from the queue.

SQS provides:

- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`

These metrics are useful, but they have important limitations.

Receiving a message does not mean processing succeeded. Deleting a message indicates that it was removed from the queue, but it does not independently prove that the intended business operation completed correctly.

Instrument consumers with application-level success and failure metrics.

### Backlog Growth

A simplified queue backlog model is:

\[
B_{t+1} = B_t + P_t - C_t
\]

Where:

- \(B_t\) = Existing backlog.
- \(P_t\) = Messages added during the interval.
- \(C_t\) = Messages successfully removed during the interval.

This is a conceptual model, not an exact SQS accounting equation. Delayed messages, in-flight messages, retries, batching, duplicate deliveries, and approximate metrics affect observed values.

Example:

| Interval | Messages Sent | Messages Deleted | Approximate Backlog Change |
|---|---:|---:|---:|
| Minute 1 | 1,000 | 800 | +200 |
| Minute 2 | 1,000 | 900 | +100 |
| Minute 3 | 1,000 | 1,200 | -200 |

The backlog grows during the first two intervals and decreases during the third.

A sustained positive backlog trend indicates that processing capacity is not keeping pace with incoming workload.

## Queue Depth and Message Age Relationships

Queue depth and message age should be interpreted together.

| Queue Depth | Message Age | Possible Interpretation |
|---|---|---|
| Low | Low | Normal workload |
| High | Low | Temporary traffic spike or sufficient processing capacity |
| High | High | Sustained processing bottleneck |
| Low | High | Old messages remain unprocessed or workload has recently stopped |
| Increasing | Increasing | Consumer throughput may be insufficient |
| Decreasing | Increasing | Older messages may remain while newer messages are processed |

The last two cases require particular attention.

A decreasing queue depth does not guarantee that message age is improving. Consumers may be processing newer messages while older messages remain delayed or otherwise unavailable.

### Standard Queue Ordering Considerations

Standard SQS queues provide at-least-once delivery and best-effort ordering.

Messages are not guaranteed to be processed in strict FIFO order. Consequently, queue age and processing order should not be assumed to correspond exactly.

For standard queues, a poison message that repeatedly fails processing can be retried while other messages continue to be processed.

SQS also has special behavior for repeatedly received messages when calculating oldest-message age. For standard queues, messages received repeatedly without successful deletion can be moved behind other messages, and their age may no longer be reflected as the oldest-message metric in the same way.

Therefore, `ApproximateAgeOfOldestMessage` is an important operational signal, but it is not a complete per-message latency measurement.

For workflows requiring strict ordering, evaluate FIFO queues and their message group behavior.

## Monitoring Queue Depth with CloudWatch

### Native Metric Reference

The following metrics are particularly useful for queue-depth monitoring.

| Metric | Statistic | Purpose |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Maximum | Detect backlog spikes |
| `ApproximateNumberOfMessagesNotVisible` | Maximum | Monitor in-flight workload |
| `ApproximateNumberOfMessagesDelayed` | Maximum | Monitor delayed messages |
| `ApproximateAgeOfOldestMessage` | Maximum | Detect processing delays |
| `NumberOfMessagesSent` | Sum | Measure incoming workload |
| `NumberOfMessagesReceived` | Sum | Measure consumer retrieval |
| `NumberOfMessagesDeleted` | Sum | Measure queue acknowledgements |

SQS metrics use the `AWS/SQS` namespace and commonly use `QueueName` as their dimension.

Metric availability depends on queue activity and reporting behavior. Always inspect the actual metric series before building dashboards or alarms.

### Retrieve Queue Depth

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

The command retrieves average and maximum visible message counts over one-minute periods.

Use `Maximum` to identify backlog spikes and `Average` to understand general queue behavior.

### Retrieve Message Age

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

This command retrieves the maximum reported age of the oldest available message for each period.

### Retrieve Queue Metrics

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

For throughput analysis, use `Sum` over a known interval.

To calculate messages processed per second:

\[
\text{Processing Rate}
=
\frac{\text{Messages Deleted}}{\text{Interval in Seconds}}
\]

For example, if 3,000 messages are deleted over 60 seconds:

\[
\text{Processing Rate}
=
\frac{3000}{60}
=
50 \text{ messages/second}
\]

This is a queue-level acknowledgement rate, not necessarily a business processing success rate.

## Building a Queue Depth Dashboard

### Dashboard Metrics

A useful queue-depth dashboard should display:

- Visible messages.
- Not-visible messages.
- Delayed messages.
- Oldest message age.
- Messages sent.
- Messages received.
- Messages deleted.
- Application processing failures.
- Consumer worker capacity.

### Example CloudWatch Dashboard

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
        "title": "Visible Queue Messages",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "orders-queue"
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
        "title": "In-Flight Messages",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 60,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesNotVisible",
            "QueueName",
            "orders-queue"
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
        "title": "Message Throughput",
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

Deploy the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name SQS-Queue-Depth \
    --dashboard-body file://dashboard.json \
    --region ap-south-1
```

### Dashboard Design Recommendations

- Display queue depth and message age together.
- Use consistent periods when comparing throughput metrics.
- Include DLQ metrics for critical queues.
- Separate production and non-production dashboards.
- Add consumer processing metrics where available.
- Use clear queue names and labels.
- Include workload-specific SLA thresholds.
- Avoid treating missing metric data as zero without validation.

## Queue Depth Alarms

### Why Queue Depth Alarms Are Necessary

A queue backlog can grow gradually without causing an immediate application failure.

An alarm helps identify sustained workload accumulation before it violates processing SLAs.

However, a fixed queue-depth threshold is not suitable for every workload.

For example:

- A queue with 100,000 messages may be normal for a batch-processing workload.
- A queue with 100 messages may be critical for a payment-processing workload.

Thresholds should reflect expected throughput, processing capacity, and business deadlines.

### Example Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-high-depth \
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
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This example triggers an alarm when at least three of five evaluation periods exceed 1,000 visible messages.

The threshold is illustrative and must be adjusted to the workload.

### Message Age Alarm

Message age is often a more useful alerting signal than queue depth for latency-sensitive systems.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-high-message-age \
    --alarm-description "Oldest orders message exceeds the processing SLA" \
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

This example detects when the oldest available message exceeds five minutes for a sufficient number of evaluation periods.

### Alarm Threshold Design

| Workload | Primary Threshold Basis |
|---|---|
| Payment processing | Maximum acceptable message age |
| Order processing | Processing SLA and backlog growth |
| Email notifications | Acceptable notification delay |
| Batch processing | Expected batch completion window |
| Data ingestion | Ingestion throughput and downstream capacity |

Use separate warning and critical thresholds when operational response times differ.

### Missing Data Considerations

CloudWatch alarms support the following missing-data treatments:

| Setting | Behavior |
|---|---|
| `breaching` | Treat missing data as breaching |
| `notBreaching` | Treat missing data as healthy |
| `ignore` | Retain the current alarm state |
| `missing` | Treat missing data as missing and evaluate according to CloudWatch alarm rules |

An idle queue may not produce every metric continuously. Missing data should be interpreted according to expected traffic and the metric's reporting behavior.

## Queue Backlog Analysis

### Producer and Consumer Rate Comparison

A queue backlog grows when the producer rate exceeds the consumer processing rate over time.

Define:

- \(\lambda\) = Average incoming message rate.
- \(\mu\) = Average successful processing rate.
- \(B\) = Queue backlog.

A simplified backlog growth rate is:

\[
\frac{dB}{dt} = \lambda - \mu
\]

If:

\[
\lambda > \mu
\]

the backlog tends to increase.

If:

\[
\lambda < \mu
\]

the backlog tends to decrease, assuming other workload conditions remain stable.

If:

\[
\lambda = \mu
\]

the system may maintain a relatively stable backlog, but it has little spare capacity for traffic spikes.

### Example Capacity Analysis

Assume:

```text
Incoming rate:       120 messages/second
Processing rate:      90 messages/second
Initial backlog:       0 messages
```

The backlog grows at approximately:

\[
120 - 90 = 30 \text{ messages/second}
\]

After ten minutes:

\[
30 \times 600 = 18,000 \text{ messages}
\]

The system accumulates approximately 18,000 messages if these rates remain constant and retries or other queue behavior do not materially change the result.

This calculation helps estimate the capacity required to prevent sustained backlog growth.

### Estimating Required Consumer Capacity

Suppose each worker processes an average of 10 messages per second.

The workload receives 120 messages per second.

The theoretical minimum worker count is:

\[
N = \frac{120}{10} = 12
\]

Operating at exactly the theoretical minimum leaves no capacity for traffic spikes, worker failures, or variable processing times.

A production system should maintain headroom and validate actual throughput under realistic load.

## Diagnosing Queue Depth and Message Age Problems

### Scenario: Queue Depth Is Increasing

**Symptoms:**

- Visible messages continuously increase.
- Message age increases.
- Consumer deletion rate remains below incoming rate.

**Possible causes:**

- Insufficient worker count.
- Slow database queries.
- External API latency.
- CPU-bound processing.
- Excessive retry activity.
- Consumer deployment failures.

**Investigation:**

1. Compare `NumberOfMessagesSent` and `NumberOfMessagesDeleted`.
2. Inspect visible and not-visible message trends.
3. Check worker count and application processing latency.
4. Inspect database connection pools and query latency.
5. Review consumer logs for repeated failures.
6. Check whether autoscaling is functioning.

**Corrective actions:**

- Increase consumer capacity where downstream systems permit.
- Optimize expensive processing operations.
- Introduce bounded concurrency.
- Resolve downstream bottlenecks.
- Apply backpressure where necessary.

### Scenario: Queue Depth Is Low but Message Age Is High

**Symptoms:**

- Relatively few visible messages.
- Oldest message age remains elevated.
- Processing SLA is being violated.

**Possible causes:**

- Old messages remain unprocessed.
- Consumer processing is delayed.
- Message retry behavior is affecting observed age.
- A subset of workload is blocked.
- Messages are not being processed in the expected order.

**Investigation:**

- Inspect application processing timestamps.
- Review retry and visibility-timeout behavior.
- Check whether consumers are processing the expected event types.
- Inspect DLQ activity.
- Correlate message IDs and event creation timestamps in logs.

Do not assume that a low visible message count means the queue is healthy.

### Scenario: Queue Depth Is Increasing but Message Age Is Stable

**Symptoms:**

- Visible messages increase.
- Oldest message age remains relatively stable.

**Possible causes:**

- Temporary traffic burst.
- Consumers are keeping up with older messages.
- Incoming workload is increasing but spare processing capacity remains.
- Message arrival patterns are uneven.

**Investigation:**

- Compare incoming and deletion rates.
- Inspect consumer concurrency.
- Observe whether backlog growth is sustained.
- Estimate time to reach processing capacity or SLA limits.

A temporary backlog may be acceptable if the system drains it within the required processing window.

### Scenario: Not-Visible Messages Remain High

**Symptoms:**

- In-flight message count is consistently high.
- Message deletion rate is low.
- Visible backlog may increase.

**Possible causes:**

- Slow business processing.
- Long visibility timeout.
- Consumers receive messages but fail before deletion.
- Worker processes are stuck.
- Downstream dependencies are unavailable.

**Investigation:**

- Compare processing duration with visibility timeout.
- Inspect active worker count.
- Check consumer error logs.
- Review database and external API latency.
- Verify acknowledgement behavior.

## Queue Depth and Autoscaling

### Why Queue-Based Autoscaling Matters

Queue-based workloads often experience uneven traffic.

Static worker capacity can lead to:

- Under-provisioning during traffic spikes.
- Unnecessary infrastructure costs during idle periods.
- Increased message age.
- Delayed business operations.

Autoscaling adjusts consumer capacity based on workload demand.

### Autoscaling Architecture

```mermaid
flowchart TD
    P[Producers]
    Q[SQS Queue]
    M[CloudWatch Queue Metrics]
    K[Autoscaling Controller]
    W[Consumer Workers]
    DB[(Database)]

    P --> Q
    Q --> M
    M --> K
    K -->|Scale Out / Scale In| W
    W --> Q
    W --> DB
```

The autoscaling controller evaluates queue metrics and adjusts consumer capacity.

### KEDA Example for Kubernetes

KEDA can scale Kubernetes workloads based on SQS queue metrics.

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

The example targets approximately 50 messages per replica. The value should be calibrated against actual worker throughput and processing duration.

Production autoscaling should account for:

- Worker startup time.
- Minimum and maximum replicas.
- Database connection limits.
- External service rate limits.
- Visibility timeout.
- Message batch size.
- Processing duration.
- Scale-down behavior during active work.

Do not scale consumers beyond the capacity of downstream dependencies.

### Avoiding Autoscaling Instability

Rapid scale-up and scale-down can create unstable workloads.

For example:

1. A traffic spike increases queue depth.
2. Autoscaling creates additional workers.
3. Workers begin processing messages.
4. Queue depth decreases temporarily.
5. Autoscaling removes workers too aggressively.
6. Another traffic spike causes backlog growth.

Use appropriate cooldown periods, minimum replica counts, and scaling policies.

Scale-down should not interrupt active message processing.

## Backend Engineering Considerations

### Django and FastAPI Producers

A REST API may publish an event after a business transaction.

For example:

```text
POST /orders
    |
    v
Django / FastAPI Service
    |
    v
PostgreSQL Transaction
    |
    v
Event Publishing
    |
    v
SQS Queue
```

A production implementation should consider the transactional outbox pattern.

If the database transaction commits but publishing to SQS fails, the business operation and asynchronous event can become inconsistent.

An outbox table stores the event in the same database transaction as the business update. A separate publisher sends pending events to SQS and marks them as published after successful delivery.

Monitor:

- Pending outbox record count.
- Oldest unpublished event age.
- Publishing failures.
- Publishing retries.
- SQS queue depth.
- Consumer processing latency.

### Celery and SQS

Celery can use SQS as a broker.

When monitoring Celery workloads backed by SQS, distinguish between broker-level queue metrics and Celery task execution metrics.

SQS metrics show message movement. Celery instrumentation provides task-level execution state, retries, failures, and duration.

A task may be received by a worker but still fail during execution. Queue deletion and task completion must not be assumed to be equivalent without understanding the broker and worker acknowledgement configuration.

### Idempotency and Duplicate Processing

SQS standard queues provide at-least-once delivery. Consumers must be prepared to receive duplicate messages.

A retry can cause the same business event to be processed more than once.

Use stable event identifiers and persist idempotency state transactionally with the business operation.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The consumer should coordinate the idempotency record and business update within one database transaction.

This prevents duplicate deliveries from creating duplicate business effects when implemented correctly.

## Production Best Practices

### Queue Depth Monitoring

- Monitor visible, not-visible, and delayed messages separately.
- Evaluate queue-depth trends instead of isolated readings.
- Compare incoming and deletion rates.
- Set thresholds based on workload characteristics.
- Monitor DLQ depth independently.
- Use message age to detect processing delays.

### Message Age Monitoring

- Define an explicit processing SLA for each queue.
- Alert when message age approaches the SLA.
- Track event creation and completion timestamps.
- Use application-level latency measurements.
- Account for retry behavior and message ordering.
- Investigate persistent age increases even when queue depth is low.

### Consumer Capacity

- Measure actual messages processed per second.
- Maintain sufficient worker headroom.
- Tune batch size and concurrency carefully.
- Protect databases and downstream services from excessive parallelism.
- Use autoscaling with appropriate minimum and maximum capacity.
- Avoid terminating workers while they are processing messages.

### Reliability

- Implement idempotent message processing.
- Configure visibility timeout according to processing duration.
- Use bounded retries and appropriate DLQ policies.
- Avoid deleting messages before business processing completes.
- Monitor worker failures and restarts.
- Test recovery and replay procedures.

### Operational Readiness

- Maintain CloudWatch dashboards for critical queues.
- Configure alarms for backlog and message age.
- Test alarm notification delivery.
- Document investigation procedures.
- Review queue metrics after deployments.
- Validate monitoring behavior during load tests and failure simulations.

## Common Mistakes and Pitfalls

| Mistake | Why It Happens | How to Avoid It |
|---|---|---|
| Monitoring only visible messages | Visible backlog appears to represent total workload | Monitor all queue states and consumer metrics |
| Treating queue depth as an SLA | Message count does not directly represent waiting time | Monitor oldest message age |
| Assuming received means processed | Receive operations do not guarantee business completion | Instrument successful processing separately |
| Ignoring in-flight messages | Invisible messages are overlooked | Monitor `ApproximateNumberOfMessagesNotVisible` |
| Using the same threshold for every queue | Workloads have different traffic and processing requirements | Define workload-specific thresholds |
| Scaling only on queue depth | Queue count does not show downstream capacity | Include worker and dependency health |
| Ignoring duplicate delivery | SQS can deliver a message more than once | Implement idempotency |
| Assuming message age is exact | SQS metrics are approximate and have special retry behavior | Use application timestamps for end-to-end latency |
| Setting visibility timeout too short | Long-running messages become visible again prematurely | Align timeout with processing duration |
| Treating an empty queue as proof of health | Producers may have stopped publishing or consumers may be deleting messages incorrectly | Monitor producer and business-level health |

## Key Takeaways

- `ApproximateNumberOfMessagesVisible` measures available backlog, while `ApproximateNumberOfMessagesNotVisible` measures in-flight workload; monitor both.
- `ApproximateAgeOfOldestMessage` is a critical signal for detecting processing delays and evaluating queue-related SLAs.
- Compare incoming message rates with successful processing and deletion rates to identify sustained capacity shortages.
- Use queue depth and message age together, supported by application-level processing metrics, rather than relying on a single CloudWatch metric.
- Autoscale consumers based on workload demand while respecting database capacity, downstream limits, visibility timeout, and idempotent processing requirements.