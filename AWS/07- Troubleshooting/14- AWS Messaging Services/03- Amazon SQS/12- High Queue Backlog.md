# 12- High Queue Backlog

## Overview

A high Amazon SQS queue backlog occurs when messages arrive faster than consumers can successfully process and delete them. The backlog represents accumulated work waiting to be completed and can increase processing latency, resource consumption, and the risk of messages reaching their retention limit.

A growing backlog is not necessarily an SQS service failure. It usually indicates a capacity imbalance, downstream bottleneck, consumer failure, or incorrect queue-processing configuration.

For backend systems, queue backlog directly affects asynchronous workflows such as:

- Order processing and payment workflows.
- Email and notification delivery.
- Document ingestion and transformation.
- Data synchronization between microservices.
- Background jobs and scheduled processing.
- Event-driven integrations with AWS Lambda, ECS, and Kubernetes.

The objective is not simply to reduce the visible message count. It is to restore sustainable processing throughput without overwhelming downstream dependencies or compromising message reliability.

## Understanding SQS Queue Backlog

An SQS queue contains messages in different states:

| Message state | Description |
|---|---|
| Visible | Available for consumers to receive |
| Not visible | Received by a consumer and temporarily hidden during the visibility timeout |
| Delayed | Temporarily unavailable because of delivery delay |

A high visible message count indicates pending work. However, a high in-flight count can indicate that consumers have received messages but are processing them slowly or failing to delete them.

### Queue Backlog Lifecycle

```mermaid
flowchart TD
    A[Producer Sends Messages] --> B[SQS Queue]
    B --> C[Visible Messages]
    C --> D[Consumer Receives Messages]
    D --> E[Messages Become Invisible]
    E --> F{Processing Successful?}
    F -->|Yes| G[DeleteMessage]
    G --> H[Message Removed]
    F -->|No| I[Message Becomes Visible Again]
    I --> C
```

A backlog grows when incoming message volume consistently exceeds successful processing throughput.

Let:

- \( \lambda \) = incoming message rate.
- \( \mu \) = successful processing rate.
- \( Q(t) \) = number of pending visible messages at time \(t\).

A simplified backlog model is:

\[
\frac{dQ}{dt} = \lambda - \mu
\]

When:

\[
\lambda > \mu
\]

the backlog grows.

When:

\[
\lambda < \mu
\]

the backlog decreases.

This is a simplified model. Real SQS workloads also involve retries, delayed messages, visibility timeouts, in-flight messages, and variable processing durations.

## Common Causes of High Queue Backlog

### Consumer Capacity Is Insufficient

The most direct cause is insufficient consumer throughput.

For example:

```text
Incoming messages:       1,000 messages/minute
Consumer throughput:       600 messages/minute
Backlog growth:             400 messages/minute
```

Even when every consumer operates correctly, the queue continues growing because processing capacity is lower than message arrival rate.

Investigate:

- Number of consumer instances.
- Worker concurrency.
- Messages processed per worker.
- Average processing duration.
- CPU and memory utilization.
- Downstream dependency latency.

**Recommended approach:** Increase processing capacity carefully, preferably through horizontal scaling, while ensuring downstream services can handle the additional load.

### Consumer Applications Are Failing

Consumers may receive messages but fail during processing.

Examples include:

- Database connection failures.
- External API timeouts.
- Invalid message payloads.
- Unhandled exceptions.
- Authentication failures.
- Database transaction conflicts.
- Application deployment defects.

Failed messages are not deleted and can become visible again after the visibility timeout.

This creates repeated processing attempts without meaningful backlog reduction.

Inspect:
- Application exception logs.
- Message receive counts.
- Consumer error rates.
- Dead-letter queue activity.
- Downstream service availability.

A consumer that repeatedly receives and fails on the same messages can consume substantial capacity while making little progress.

### Downstream Dependencies Are Slow

SQS consumers frequently depend on external systems.

For example:

```mermaid
flowchart LR
    SQS[Amazon SQS] --> W[Python Workers]
    W --> DB[(PostgreSQL)]
    W --> API[External REST API]
    W --> R[Redis]
```

If PostgreSQL queries become slow or an external REST API experiences increased latency, consumer throughput decreases.

The queue then accumulates messages even though SQS itself is operating normally.

Investigate:
- Database connection pool exhaustion.
- Slow SQL queries.
- Database locks and transaction contention.
- External API rate limits.
- HTTP connection timeouts.
- Redis latency.
- Network connectivity.
- Dependency-specific retry behavior.

Do not respond to every downstream slowdown by increasing consumer concurrency. Doing so can amplify pressure on the failing dependency.

### Visibility Timeout Is Too Short

The visibility timeout determines how long a received message remains unavailable to other consumers.

If processing takes longer than the visibility timeout, the message can become visible again before the original consumer finishes.

This can produce duplicate processing and additional workload.

Example:

```text
Visibility timeout: 60 seconds
Processing duration: 90 seconds

Consumer A receives message
          |
          v
Message becomes invisible
          |
          v
Consumer A continues processing
          |
          v
60 seconds elapsed
          |
          v
Message becomes visible again
          |
          v
Consumer B receives the same message
```

Multiple consumers may now process the same logical message.

This increases database load and can reduce overall throughput.

Recommended practices:

- Set the visibility timeout based on realistic processing duration.
- Use visibility extension for long-running tasks.
- Make message processing idempotent.
- Avoid receiving more messages than workers can process within the configured timeout.

### Excessive Message Retries

Repeated failures can cause messages to cycle between visible and invisible states.

```text
Receive message
      |
      v
Processing fails
      |
      v
Visibility timeout expires
      |
      v
Message becomes visible
      |
      v
Receive message again
      |
      v
Processing fails again
```

This creates unnecessary processing attempts and can prevent healthy messages from receiving sufficient consumer capacity.

Configure a dead-letter queue with an appropriate `maxReceiveCount`.

Do not use retries as a substitute for error classification. Permanent failures, such as invalid payloads, should not be retried indefinitely.

### Consumer Polling Is Inefficient

Consumers using short polling or poorly configured polling loops can waste API requests and reduce effective worker utilization.

Long polling should generally be enabled for production consumers.

Recommended configuration:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Long polling reduces unnecessary empty receives, but it does not directly increase message-processing capacity.

For detailed polling diagnostics, refer to `11- High Empty Receives and Polling Issues.md`.

### FIFO Message Group Contention

FIFO queues preserve ordering within message groups.

Messages in the same group are processed sequentially. A message that remains in flight can prevent subsequent messages in that group from becoming available.

For example:

```text
Message Group A
    |
    +--> Message 1 (in flight)
    +--> Message 2 (waiting)
    +--> Message 3 (waiting)

Message Group B
    |
    +--> Message 4 (available)
    +--> Message 5 (available)
```

Even when many consumers are running, processing throughput can remain low if messages are concentrated in a small number of message groups.

Investigate:
- Message group distribution.
- Processing duration per group.
- Failed messages blocking group progress.
- Visibility timeout.
- Consumer concurrency.

Use message group IDs that preserve the required ordering boundary without unnecessarily serializing unrelated work.

## Diagnosing Queue Backlog

Start by determining whether the backlog is caused by message arrival rate, insufficient processing capacity, or repeated failures.

### Inspect Queue Attributes

Use the AWS CLI to inspect queue state.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
        VisibilityTimeout \
        ReceiveMessageWaitTimeSeconds \
        MessageRetentionPeriod \
        RedrivePolicy
```

Important attributes:

| Attribute | Diagnostic purpose |
|---|---|
| `ApproximateNumberOfMessages` | Estimates visible messages waiting for processing |
| `ApproximateNumberOfMessagesNotVisible` | Estimates messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Estimates messages waiting for delivery |
| `VisibilityTimeout` | Shows the configured visibility duration |
| `ReceiveMessageWaitTimeSeconds` | Shows the queue-level long-polling default |
| `MessageRetentionPeriod` | Shows how long messages remain in the queue |
| `RedrivePolicy` | Shows configured dead-letter queue behavior |

These message counts are approximate. They are useful for identifying trends, not for treating the queue as an exact transactional counter.

### Interpret Queue Metrics

Use queue attributes and CloudWatch metrics together.

| Observation | Possible explanation |
|---|---|
| Visible messages increasing | Producers exceed successful processing capacity |
| Visible and in-flight messages both high | Consumers are active but backlog remains |
| Visible messages high, in-flight messages low | Insufficient active consumers or receive failures |
| In-flight messages high and oldest message age increasing | Slow processing, stuck workers, or visibility issues |
| Delayed messages high | Delivery delay configuration or producer behavior |
| Empty receives high with low visible messages | Low arrival rate or inefficient polling |
| DLQ message count increasing | Repeated processing failures |

### Inspect CloudWatch Metrics

SQS publishes queue metrics under the `AWS/SQS` namespace.

Important metrics include:

| Metric | Meaning | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate visible message count | Measures pending backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate in-flight message count | Indicates active processing |
| `ApproximateNumberOfMessagesDelayed` | Approximate delayed message count | Identifies delivery delays |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message | Measures queue latency |
| `NumberOfMessagesSent` | Number of messages sent | Measures producer activity |
| `NumberOfMessagesReceived` | Number of messages returned by receive requests | Measures message retrieval |
| `NumberOfMessagesDeleted` | Number of messages deleted | Indicates successful removal |
| `NumberOfEmptyReceives` | Number of empty receive requests | Helps diagnose polling inefficiency |

Inspect visible backlog:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time 2026-11-24T00:00:00Z \
    --end-time 2026-11-25T00:00:00Z \
    --period 300 \
    --statistics Average Maximum
```

Inspect the age of the oldest message:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders-queue \
    --start-time 2026-11-24T00:00:00Z \
    --end-time 2026-11-25T00:00:00Z \
    --period 300 \
    --statistics Maximum
```

Use the correct queue name, Region, and time range for the investigation. SQS metric dimensions and availability should be verified in the target account.

### Compare Producer and Consumer Throughput

A useful diagnostic is comparing incoming and successfully deleted messages over the same time interval.

For example:

| Metric | Messages/minute |
|---|---:|
| Messages sent | 1,200 |
| Messages received | 1,000 |
| Messages deleted | 850 |
| Approximate backlog growth | 350 |

This suggests that successful removal is below incoming message volume.

However, SQS metrics are not a perfectly synchronized accounting system. Standard queues can deliver messages more than once, and receive and delete metrics measure different stages of the lifecycle.

Use these values to identify trends rather than calculate an exact reconciliation.

### Inspect Consumer Application Metrics

CloudWatch queue metrics do not explain why individual consumers are slow.

Instrument application-level metrics such as:

- Messages received per worker.
- Messages successfully processed.
- Messages failed.
- Processing duration.
- Database query duration.
- External API latency.
- Retry count.
- Worker concurrency.
- Active worker count.
- Visibility extension failures.

For Python applications, structured logging helps correlate processing behavior.

```python
import logging
import time

logger = logging.getLogger(__name__)


def process_message(message: dict) -> None:
    started_at = time.monotonic()

    message_id = message["MessageId"]

    try:
        handle_business_operation(message["Body"])

        duration = time.monotonic() - started_at

        logger.info(
            "Message processed successfully",
            extra={
                "message_id": message_id,
                "processing_duration_seconds": duration,
            },
        )

    except Exception:
        logger.exception(
            "Message processing failed",
            extra={"message_id": message_id},
        )
        raise
```

Do not log sensitive message payloads or credentials.

## Calculating Required Consumer Capacity

Consumer capacity should be estimated using message arrival rate, processing duration, and desired backlog recovery time.

### Basic Throughput Calculation

Suppose:

- Incoming rate: 1,000 messages per minute.
- Average processing duration: 2 seconds.
- Desired utilization: 70%.

One worker processing messages sequentially can process approximately:

\[
\frac{60}{2} = 30
\]

messages per minute.

At 70% target utilization:

\[
30 \times 0.7 = 21
\]

messages per minute per worker.

The approximate worker count required to sustain incoming traffic is:

\[
N = \frac{1000}{21} \approx 48
\]

Therefore, approximately 48 sequential workers are required under these assumptions.

This is a capacity estimate, not a guaranteed production value. Actual throughput depends on processing-time distribution, concurrency, downstream limits, retries, and message batching.

### Accounting for Backlog Recovery

Maintaining normal throughput is not enough when a backlog already exists.

Suppose:

- Existing backlog: 120,000 messages.
- Incoming rate: 1,000 messages/minute.
- Desired recovery time: 60 minutes.

The required total processing throughput is:

\[
\mu = \lambda + \frac{B}{T}
\]

Where:

- \(B\) = existing backlog.
- \(T\) = desired recovery duration.
- \(\lambda\) = incoming message rate.

Therefore:

\[
\mu = 1000 + \frac{120000}{60}
\]

\[
\mu = 3000 \text{ messages/minute}
\]

The consumer fleet must process approximately 3,000 messages per minute to clear the existing backlog within one hour while continuing to handle incoming traffic.

This estimate assumes stable arrival rates and processing capacity. Build additional headroom for retries, variable processing times, and downstream throttling.

## Scaling SQS Consumers

Horizontal scaling is usually the preferred method for increasing consumer capacity when processing can be parallelized safely.

### ECS Consumer Scaling

For ECS services, increase task count based on queue backlog and processing requirements.

A simplified architecture:

```mermaid
flowchart TD
    P[Producers] --> Q[Amazon SQS]
    Q --> M[CloudWatch Metrics]
    M --> A[Application Auto Scaling]
    A --> E[ECS Service]
    E --> W1[Worker Task 1]
    E --> W2[Worker Task 2]
    E --> W3[Worker Task N]
    W1 --> D[(Database)]
    W2 --> D
    W3 --> D
```

Consider:
- Minimum and maximum task counts.
- Task startup time.
- CPU and memory limits.
- Processing throughput per task.
- Database connection limits.
- External API quotas.
- Scale-in protection for active work where necessary.

### Kubernetes Consumer Scaling

Kubernetes workloads can use KEDA to scale worker Deployments based on SQS queue metrics.

A simplified configuration:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: sqs-worker-scaler
  namespace: backend
spec:
  scaleTargetRef:
    name: sqs-worker
  pollingInterval: 30
  cooldownPeriod: 300
  minReplicaCount: 1
  maxReplicaCount: 20
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.us-east-1.amazonaws.com/123456789012/orders-queue
        queueLength: "100"
        awsRegion: us-east-1
```

This example assumes the KEDA AWS authentication and workload identity configuration are already established.

The queue length target is a scaling threshold, not a direct guarantee of processing latency.

Tune:
- Queue length threshold.
- Scaling polling interval.
- Cooldown period.
- Minimum and maximum replicas.
- Worker processing concurrency.
- AWS authentication configuration.

Avoid scaling workers beyond the safe capacity of downstream services.

### Lambda-Based Consumers

SQS can invoke Lambda functions through an event source mapping.

The event source mapping polls the queue and invokes Lambda with batches of messages.

Important configuration considerations include:
- Batch size.
- Maximum batching window.
- Maximum concurrency.
- Function timeout.
- Visibility timeout.
- Partial batch response handling.

For Lambda event source mappings, configure the queue visibility timeout to accommodate the function timeout and the event source mapping's retry behavior. AWS recommends a visibility timeout of at least six times the function timeout, plus the maximum batching window, for standard queues.

Use partial batch responses when supported and appropriate so successfully processed messages do not need to be retried merely because another message in the batch failed.

## Improving Consumer Throughput

Scaling is only one way to reduce backlog. Optimizing message processing can produce better throughput without proportionally increasing infrastructure costs.

### Use Batch Retrieval

Retrieve up to 10 messages per `ReceiveMessage` request.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Batch retrieval reduces polling overhead but does not guarantee that SQS returns the maximum number of requested messages.

### Use Bounded Concurrent Processing

Independent messages can often be processed concurrently.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import logging

logger = logging.getLogger(__name__)


def process_batch(messages: list[dict], max_workers: int = 5) -> None:
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        futures = {
            executor.submit(process_message, message): message
            for message in messages
        }

        for future in as_completed(futures):
            message = futures[future]

            try:
                future.result()

                sqs.delete_message(
                    QueueUrl=queue_url,
                    ReceiptHandle=message["ReceiptHandle"],
                )

            except Exception:
                logger.exception(
                    "Message processing failed",
                    extra={"message_id": message.get("MessageId")},
                )
```

This example assumes `process_message`, `sqs`, and `queue_url` are defined by the application.

Production considerations:

- Use bounded concurrency.
- Ensure processing functions are thread-safe.
- Do not share mutable database sessions across threads.
- Use appropriate database connection management.
- Ensure the visibility timeout covers queueing and processing time.
- Handle shutdown and in-flight tasks safely.
- Make processing idempotent.

For CPU-intensive Python workloads, consider process-based workers or separate compute services rather than assuming threads will provide CPU parallelism.

### Optimize Database Operations

Database bottlenecks frequently limit SQS consumer throughput.

Consider:
- Adding indexes for frequently queried columns.
- Reducing unnecessary database round trips.
- Using bulk inserts or updates where appropriate.
- Keeping transactions short.
- Avoiding excessive row locking.
- Reusing connection pools safely.
- Separating read-heavy and write-heavy workloads when appropriate.

For example, processing 10 messages with 10 individual database round trips may be less efficient than performing a suitable bulk operation.

However, batching database writes must preserve transaction and failure semantics.

### Optimize External API Calls

If consumers call external APIs, use:
- Connection pooling.
- Appropriate HTTP timeouts.
- Bounded concurrency.
- Rate-limit-aware retries.
- Exponential backoff with jitter.
- Circuit breakers where appropriate.

Do not allow an external service outage to trigger unlimited concurrent retries.

## Managing Retries and Dead-Letter Queues

A growing backlog can contain messages that repeatedly fail.

Configure a dead-letter queue to isolate messages that exceed the permitted receive count.

```mermaid
flowchart TD
    A[Source SQS Queue] --> B[Consumer]
    B --> C{Processing Successful?}
    C -->|Yes| D[Delete Message]
    C -->|No| E[Message Becomes Visible Again]
    E --> F{Receive Count Exceeded?}
    F -->|No| B
    F -->|Yes| G[Dead-Letter Queue]
    G --> H[Investigate and Repair]
```

Inspect the source queue's redrive policy:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy
```

A typical policy contains:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123456789012:orders-dlq",
  "maxReceiveCount": "5"
}
```

Choose `maxReceiveCount` based on the workload's failure characteristics.

Consider:
- Transient failures may recover after a small number of retries.
- Permanent validation failures should not consume repeated processing capacity.
- Downstream outages may require controlled retry behavior.
- A DLQ requires monitoring and an operational replay process.

Do not automatically redrive every DLQ message into the source queue. Fix the root cause first and verify that replay will not duplicate business operations.

For redrive operations, use the appropriate SQS redrive APIs and inspect task status before starting another operation.

## Preventing Backlog Recurrence

A temporary backlog reduction is not sufficient if the underlying capacity imbalance remains.

### Apply Backpressure

Backpressure prevents producers or consumers from overwhelming downstream systems.

Examples include:
- Rate limiting producer requests.
- Limiting worker concurrency.
- Using bounded internal work queues.
- Applying database connection limits.
- Respecting external API quotas.
- Temporarily reducing non-critical workloads.

If a downstream dependency is unhealthy, processing fewer messages safely can be better than increasing concurrency.

### Prioritize Workloads

For systems with different business priorities, consider separate queues.

For example:

```text
                 Producers
                     |
          +----------+----------+
          |                     |
          v                     v
    High Priority Queue   Low Priority Queue
          |                     |
          v                     v
    Priority Workers       Batch Workers
          |                     |
          +----------+----------+
                     |
                     v
               Shared Database
```

Separate queues provide independent scaling and operational controls.

They do not automatically guarantee priority scheduling across queues. The application must implement the intended priority policy.

### Use Idempotency

At-least-once delivery means that messages can be processed more than once.

An idempotent consumer prevents duplicate deliveries from creating duplicate business operations.

A common database-backed approach uses a unique event identifier:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Within a transaction, insert the event identifier before applying the business operation:

```python
def process_event(connection, event_id, payload):
    with connection.transaction():
        result = connection.execute(
            """
            INSERT INTO processed_events (event_id)
            VALUES (%s)
            ON CONFLICT (event_id) DO NOTHING
            RETURNING event_id
            """,
            (event_id,),
        )

        if result.fetchone() is None:
            return

        apply_business_operation(connection, payload)
```

The idempotency record and business operation must participate in the same transaction.

This prevents a successfully committed operation from being repeated when the message is delivered again.

## Monitoring and Alerting

Queue monitoring should focus on business impact, not just message count.

### Recommended Metrics

| Metric | Why it matters |
|---|---|
| Visible message count | Measures pending work |
| In-flight message count | Shows received but unfinished work |
| Oldest message age | Measures processing delay |
| Messages sent | Measures producer activity |
| Messages received | Measures consumer retrieval |
| Messages deleted | Indicates successful removal |
| DLQ visible messages | Identifies repeatedly failing work |
| Empty receives | Helps diagnose polling efficiency |
| Processing duration | Identifies slow consumers |
| Processing failure rate | Identifies application problems |

### Alerting Strategy

Create alerts for sustained conditions rather than isolated metric spikes.

Example alert conditions:

| Condition | Operational response |
|---|---|
| Oldest message age exceeds the business SLA | Investigate processing latency |
| Visible backlog increases continuously | Check arrival rate and consumer throughput |
| In-flight count remains high | Inspect worker health and visibility timeout |
| DLQ count increases | Investigate poison messages and failures |
| Consumer processing errors increase | Inspect application and dependency failures |
| Backlog approaches retention limits | Escalate capacity and recovery actions |

Use different thresholds for queues with different business requirements.

A notification queue may tolerate several minutes of delay, while an order-processing queue may have a much stricter latency requirement.

### Example CloudWatch Alarm

The following Terraform example creates an alarm when the approximate visible message count remains above a configured threshold.

```hcl
resource "aws_cloudwatch_metric_alarm" "sqs_backlog" {
  alarm_name          = "orders-queue-high-backlog"
  alarm_description   = "Visible messages exceeded the configured threshold."
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Average"
  period              = 300
  evaluation_periods  = 3
  threshold           = 5000
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  treat_missing_data = "notBreaching"
}
```

This is an illustrative threshold. Select the actual threshold based on queue capacity, processing rate, message retention, and business latency requirements.

For critical workflows, also alarm on `ApproximateAgeOfOldestMessage`.

## High Availability and Disaster Recovery

High backlog can become a disaster-recovery concern when consumers remain unavailable for an extended period.

Consider:
- SQS message retention limits.
- Consumer deployment availability.
- Dead-letter queue retention.
- Downstream database recovery time.
- External dependency availability.
- Cross-Region recovery requirements.
- Replay and idempotency procedures.

SQS queues are Regional resources. A queue in one Region does not automatically replicate its messages to another Region.

For workloads requiring cross-Region recovery, design an explicit replication or replay strategy.

Possible approaches include:
- Publishing events to a durable multi-Region event architecture.
- Replicating source business events through an application-controlled mechanism.
- Reconstructing queue work from a durable database or event store.
- Using controlled replay after regional recovery.

Do not assume that creating a second queue provides automatic disaster recovery.

## Production Troubleshooting Checklist

Use this checklist when a queue backlog grows unexpectedly.

### Queue State

- [ ] Inspect visible, in-flight, and delayed message counts.
- [ ] Check the age of the oldest message.
- [ ] Inspect queue retention and visibility timeout.
- [ ] Verify redrive policy and DLQ configuration.
- [ ] Check whether the queue is Standard or FIFO.

### Producers

- [ ] Compare incoming message rate with historical patterns.
- [ ] Check for duplicate or unexpected producer activity.
- [ ] Inspect producer retries and publishing failures.
- [ ] Verify whether messages are being delayed intentionally.
- [ ] Identify traffic spikes or upstream dependency changes.

### Consumers

- [ ] Verify that consumers are running and healthy.
- [ ] Inspect worker count and concurrency.
- [ ] Compare receive and successful delete rates.
- [ ] Check processing duration and failure rate.
- [ ] Inspect visibility timeout and extension behavior.
- [ ] Verify long polling configuration.

### Dependencies

- [ ] Check database latency and connection pool utilization.
- [ ] Inspect external API response times and rate limits.
- [ ] Review Redis and other dependency health.
- [ ] Check network connectivity and AWS permissions.
- [ ] Identify downstream throttling or resource exhaustion.

### Recovery

- [ ] Estimate the throughput required to clear the backlog.
- [ ] Scale consumers within downstream capacity limits.
- [ ] Fix repeated processing failures.
- [ ] Verify idempotency before replaying messages.
- [ ] Monitor queue age and backlog reduction.
- [ ] Confirm the backlog remains stable after recovery.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Increasing consumers without checking database capacity | Can overload downstream dependencies | Scale based on end-to-end capacity |
| Treating visible message count as total queue work | Ignores in-flight and delayed messages | Inspect all relevant queue metrics |
| Ignoring oldest message age | Backlog size alone does not reveal business delay | Monitor queue latency |
| Increasing visibility timeout without investigation | Can delay recovery from failed consumers | Measure processing duration and use visibility extension where appropriate |
| Allowing unlimited retries | Repeatedly failing messages consume capacity | Configure a DLQ and classify failures |
| Deleting messages before business processing completes | Can permanently lose work | Delete only after durable success |
| Scaling FIFO consumers without examining message groups | More consumers may not increase parallelism | Improve message group distribution where possible |
| Replaying the entire DLQ immediately | Can reintroduce failures and duplicate operations | Fix the root cause and replay in controlled batches |
| Ignoring producer traffic spikes | Consumers may never catch up | Monitor arrival rate and apply backpressure |
| Using only CPU-based autoscaling | Workers may be blocked on I/O while CPU remains low | Include queue depth, age, and processing metrics |
| Increasing batch size without adjusting processing capacity | Can increase in-flight time and duplicate processing | Align batch size, concurrency, and visibility timeout |
| Assuming SQS automatically scales consumers | SQS manages queue infrastructure, not application worker capacity | Configure ECS, Kubernetes, Lambda, or another consumer scaling mechanism |

## Key Takeaways

- A queue backlog grows when incoming message volume exceeds successful processing throughput; diagnose both producer rate and consumer capacity.
- Use visible, in-flight, delayed, and oldest-message-age metrics together to distinguish insufficient capacity from stuck or repeatedly failing consumers.
- Scale consumers carefully, accounting for processing duration, database capacity, external API limits, FIFO message groups, and visibility timeout.
- Improve throughput through batching, bounded concurrency, database optimization, backpressure, and appropriate retry and DLQ policies.
- Monitor backlog age and business processing latency, and use idempotent processing with controlled replay to maintain reliability during recovery.