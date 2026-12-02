# 11- High Empty Receives and Polling Issues

## Overview

Amazon SQS consumers retrieve messages by calling `ReceiveMessage`. A high number of empty receive responses means consumers are making polling requests but frequently receiving no messages.

Empty receives are not necessarily an application failure. They can occur when:

- The queue is temporarily empty.
- Consumers use short polling and the service does not return messages from the subset of servers queried.
- Producers publish messages less frequently than consumers poll.
- Consumers poll too aggressively relative to message arrival rates.
- Messages are invisible because other consumers have already received them.
- Queue configuration, networking, or application-level polling logic prevents effective message retrieval.

Excessive empty receives increase API request volume, operational cost, and unnecessary workload on consumer infrastructure. They can also make queue activity metrics misleading if interpreted without understanding SQS polling behavior.

This document explains how to diagnose empty receives, configure polling correctly, and build efficient polling strategies for production workloads.

## Understanding SQS Polling

SQS consumers use the `ReceiveMessage` API to retrieve messages from a queue.

A receive request can return:
- One or more available messages.
- An empty response when no messages are returned.
- An API error when the request fails.

The maximum number of messages returned by a single `ReceiveMessage` request is 10.

### Short Polling

Short polling is the default behavior when `WaitTimeSeconds` is zero.

SQS queries a subset of its distributed servers and returns messages available from that subset. If no messages are available from the queried servers, the response can be empty even when messages exist elsewhere in the queue.

```text
Consumer
   |
   | ReceiveMessage (WaitTimeSeconds=0)
   v
SQS
   |
   | Query subset of servers
   v
Available messages on queried servers?
   |
   +---- Yes ----> Return messages
   |
   +---- No -----> Return empty response
```

Short polling is useful when:
- The application requires immediate responses from receive requests.
- Message arrival rates are consistently high.
- The consumer has a specific reason to use non-blocking polling.

However, it can produce frequent empty responses when message traffic is low or intermittent.

### Long Polling

Long polling allows SQS to wait for messages to become available before returning a response.

Configure `WaitTimeSeconds` to a value greater than zero. The maximum supported value is 20 seconds.

During long polling, SQS queries all servers rather than a subset and waits for messages to become available or for the configured wait period to expire.

```text
Consumer
   |
   | ReceiveMessage (WaitTimeSeconds=20)
   v
SQS
   |
   | Query all servers
   v
Messages available?
   |
   +---- Yes ----> Return available messages
   |
   +---- No -----> Wait for messages
                       |
                       +---- Message arrives ----> Return messages
                       |
                       +---- Timeout expires ----> Return empty response
```

Long polling is generally the preferred approach for production consumers because it reduces unnecessary receive requests and avoids many empty responses associated with short polling.

Long polling does not guarantee that every receive request returns a message. A response can still be empty when no messages become available during the wait period.

### Short Polling vs Long Polling

| Characteristic | Short Polling | Long Polling |
|---|---|---|
| `WaitTimeSeconds` | `0` | `1`–`20` |
| Server queries | Subset of servers | All servers |
| Response behavior | Returns immediately | Waits for messages or timeout |
| Empty responses | More frequent | Generally fewer |
| Request volume | Potentially high | Generally lower |
| Message latency | Depends on polling frequency | Can be low without continuous requests |
| Recommended usage | Specialized low-latency scenarios | Most production consumers |

## Common Causes of High Empty Receives

### Short Polling Configuration

The most common cause is leaving `WaitTimeSeconds` at its default value of zero.

For example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10
)
```

This request performs short polling.

If the queue receives messages intermittently, consumers can generate many empty responses between message arrivals.

**Recommended configuration:**

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20
)
```

This enables long polling for the individual receive request.

### Queue-Level Long Polling Is Not Configured

SQS supports configuring long polling at the queue level through `ReceiveMessageWaitTimeSeconds`.

When this attribute is greater than zero, receive requests use that value by default unless an individual request overrides it.

Inspect the queue configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names ReceiveMessageWaitTimeSeconds
```

Configure a queue-level default:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{"ReceiveMessageWaitTimeSeconds":"20"}'
```

Queue-level configuration is useful when multiple consumers should follow the same polling policy.

However, an application can override the queue-level setting by supplying `WaitTimeSeconds` in its receive request.

### Consumers Poll More Frequently Than Necessary

A consumer that continuously polls an empty queue can generate unnecessary API requests.

Consider a consumer that polls every 100 milliseconds:

```python
while True:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        WaitTimeSeconds=0
    )
```

When the queue is empty, this loop repeatedly calls SQS without providing useful work.

Problems include:

- Excessive API request volume.
- Increased request costs.
- Unnecessary CPU usage.
- More application logs and metrics.
- Increased pressure on connection pools and downstream infrastructure.

Long polling reduces this behavior by keeping the receive request open while waiting for messages.

### Messages Are Invisible to Other Consumers

SQS does not return messages that are currently invisible because another consumer has received them and the visibility timeout has not expired.

For example:

```text
Queue contains 10 messages
          |
          v
Consumer A receives 10 messages
          |
          v
Messages become invisible
          |
          v
Consumer B calls ReceiveMessage
          |
          v
Empty response
```

An empty receive does not necessarily mean that the queue has no messages.

Inspect approximate queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed
```

Interpretation:

| Attribute | Meaning |
|---|---|
| `ApproximateNumberOfMessages` | Approximate number of visible messages |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages |

If visible messages are low while not-visible messages are high, investigate consumer concurrency, processing duration, and visibility timeout configuration.

These counters are approximate and should not be treated as exact queue state.

### Messages Are Delayed

Messages configured with a delivery delay are not immediately available to consumers.

For example, a producer can publish a message with a delay:

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody='{"event": "order.created"}',
    DelaySeconds=60
)
```

During the delay period, consumers may receive empty responses because the message is not yet available.

Investigate:
- Queue-level `DelaySeconds`.
- Per-message delay configuration.
- Producer behavior.
- `ApproximateNumberOfMessagesDelayed`.

Remember that FIFO queues do not support per-message `DelaySeconds`; delay configuration is applied at the queue level.

### Consumer Concurrency Exceeds Message Availability

Running many consumers against a low-volume queue can result in frequent empty receives.

For example:

```text
Message arrival rate: 5 messages/minute
Consumer instances:   50
Polling behavior:     Continuous long polling
```

Long polling reduces unnecessary requests, but a large consumer fleet can still generate receive requests that return empty responses.

Consider:
- Scaling consumers based on queue depth.
- Reducing minimum consumer replicas for low-volume queues.
- Using event-driven scaling where appropriate.
- Avoiding excessive concurrency for queues with low message arrival rates.

## Configuring Long Polling

Long polling can be configured at two levels.

### Queue-Level Configuration

Use `ReceiveMessageWaitTimeSeconds` to configure the default receive wait time.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{"ReceiveMessageWaitTimeSeconds":"20"}'
```

Verify the setting:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names ReceiveMessageWaitTimeSeconds
```

### Request-Level Configuration

Set `WaitTimeSeconds` directly in the `ReceiveMessage` API call.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20
)
```

Request-level configuration is useful when different consumers require different polling behavior.

### Recommended Configuration

| Setting | Recommended approach |
|---|---|
| `ReceiveMessageWaitTimeSeconds` | `20` for general-purpose consumers |
| `WaitTimeSeconds` | `20` unless application requirements justify another value |
| `MaxNumberOfMessages` | Up to `10`, depending on processing capacity |
| `VisibilityTimeout` | Greater than expected processing duration, with a suitable extension strategy |
| HTTP read timeout | Greater than the long-poll wait time, with additional network and processing margin |

Avoid configuring both queue-level and request-level polling values without understanding which setting takes precedence.

## Implementing Efficient Polling with Python and Boto3

A production consumer should use long polling, process messages safely, and delete messages only after successful processing.

The following example demonstrates a basic sequential consumer.

```python
import json
import logging
import os
import signal
import time

import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)
logging.basicConfig(level=logging.INFO)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]

running = True


def stop_consumer(signum, frame):
    global running
    running = False


signal.signal(signal.SIGTERM, stop_consumer)
signal.signal(signal.SIGINT, stop_consumer)

sqs = boto3.client(
    "sqs",
    config=Config(
        connect_timeout=5,
        read_timeout=30,
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
    ),
)


def process_message(message: dict) -> None:
    payload = json.loads(message["Body"])

    # Perform idempotent business processing here.
    logger.info(
        "Processing message",
        extra={"message_id": message["MessageId"]},
    )


def poll_queue() -> None:
    while running:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=120,
                MessageSystemAttributeNames=[
                    "ApproximateReceiveCount"
                ],
            )

            messages = response.get("Messages", [])

            if not messages:
                logger.debug("No messages received")
                continue

            for message in messages:
                if not running:
                    break

                try:
                    process_message(message)

                    sqs.delete_message(
                        QueueUrl=QUEUE_URL,
                        ReceiptHandle=message["ReceiptHandle"],
                    )

                except (ValueError, KeyError):
                    logger.exception(
                        "Message payload validation failed",
                        extra={"message_id": message.get("MessageId")},
                    )

                except Exception:
                    logger.exception(
                        "Message processing failed",
                        extra={"message_id": message.get("MessageId")},
                    )

        except (ClientError, BotoCoreError):
            logger.exception("SQS polling failed")
            time.sleep(5)


if __name__ == "__main__":
    poll_queue()
```

Important implementation considerations:

- `WaitTimeSeconds=20` enables long polling.
- `MaxNumberOfMessages=10` reduces the number of receive requests when multiple messages are available.
- `read_timeout=30` exceeds the 20-second long-poll wait.
- Messages are deleted only after successful processing.
- Processing must be idempotent because SQS provides at-least-once delivery.
- The example uses a fixed visibility timeout. Production consumers processing variable-duration workloads should implement visibility extension or use a suitable timeout strategy.
- A real deployment should define an explicit policy for poison messages and unexpected processing failures.

The example is intentionally sequential. For concurrent processing, introduce bounded worker concurrency and ensure that visibility timeout and message deletion are handled independently for each message.

### Why HTTP Read Timeout Must Exceed Long Polling Duration

A long-polling request can remain open for up to 20 seconds.

If the HTTP client read timeout is shorter than `WaitTimeSeconds`, the client may terminate the request before SQS completes its response.

For example:

```text
WaitTimeSeconds = 20
HTTP read timeout = 10

Consumer sends ReceiveMessage
          |
          v
SQS waits for messages
          |
          v
HTTP client reaches 10-second timeout
          |
          v
Client reports request timeout
```

This can cause unnecessary retries and misleading application errors.

Use a read timeout greater than the configured long-poll duration.

For example:

```python
Config(
    connect_timeout=5,
    read_timeout=30,
)
```

Also verify:
- Reverse proxy timeouts, if requests pass through a proxy.
- NAT gateway and firewall idle connection behavior.
- SDK retry configuration.
- Connection pool capacity.
- Container shutdown and request cancellation behavior.

## Polling Behavior and Message Batching

`MaxNumberOfMessages` controls the maximum number of messages returned by one receive request.

It does not guarantee that SQS returns that many messages.

For example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

SQS may return:
- 10 messages.
- 4 messages.
- 1 message.
- No messages.

The number returned depends on message availability and queue behavior.

### Benefits of Batching

Batching can reduce:
- Number of receive requests.
- API request costs.
- Per-message polling overhead.
- Consumer scheduling overhead.

However, batching also introduces operational trade-offs.

| Consideration | Impact |
|---|---|
| Larger batches | More messages per receive request |
| Longer processing time | Messages may approach visibility timeout |
| Higher concurrency | More simultaneous in-flight messages |
| Partial processing failures | Some messages may succeed while others fail |
| Large payloads | Increased memory usage |

A consumer should not receive more work than it can process within the visibility timeout.

For example, receiving 10 messages and processing them sequentially can create problems if each message takes 30 seconds but the visibility timeout is only 60 seconds.

The last messages may become visible again before processing completes.

Use bounded concurrency, smaller batches, or visibility extension when processing duration requires it.

## Polling in Containerized and Distributed Systems

Polling behavior becomes particularly important when consumers run as multiple replicas.

### Docker and ECS

For ECS services, each task can run an independent polling loop.

A high number of tasks with low queue traffic can increase empty receives.

Recommended practices:
- Configure long polling consistently across tasks.
- Use task-level concurrency limits.
- Scale based on queue depth and message processing capacity.
- Avoid excessive minimum task counts for low-volume queues.
- Use task IAM roles instead of static AWS credentials.

### Kubernetes

Kubernetes consumers commonly run as Deployments or worker Pods.

A Horizontal Pod Autoscaler does not automatically understand SQS queue depth unless queue metrics are exposed through an appropriate metrics integration.

KEDA can scale workloads based on SQS metrics.

A typical architecture is:

```mermaid
flowchart TD
    Producer[Application Producers] --> Queue[Amazon SQS Queue]
    Queue --> Metrics[CloudWatch Queue Metrics]
    Metrics --> KEDA[KEDA Scaler]
    KEDA --> Deployment[Kubernetes Worker Deployment]
    Deployment --> Workers[Worker Pods]
    Workers --> Queue
    Workers --> Database[(PostgreSQL)]
```

Scale workers using metrics such as:
- Approximate visible messages.
- Approximate messages in flight.
- Queue age.
- Processing throughput.

Do not scale only on the number of empty receives. Empty receives are a diagnostic signal, not a direct measure of pending workload.

### Celery and Background Workers

When integrating SQS with Celery or another task-processing framework, understand the framework's broker transport and polling implementation.

Do not assume that configuring `WaitTimeSeconds` in an unrelated Boto3 client changes Celery's polling behavior.

Review:
- Broker transport configuration.
- Long-poll support.
- Worker concurrency.
- Visibility timeout compatibility.
- Message acknowledgement behavior.
- Retry and redelivery semantics.

A mismatch between framework-level acknowledgement behavior and SQS visibility settings can cause duplicate processing or unexpected message reappearance.

## Diagnosing High Empty Receives

A structured diagnostic process helps distinguish normal empty responses from incorrect polling configuration.

### Inspect Queue Attributes

Start by checking queue-level polling and message visibility attributes.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        All
```

Important attributes include:

| Attribute | Diagnostic purpose |
|---|---|
| `ReceiveMessageWaitTimeSeconds` | Determines queue-level long-poll default |
| `VisibilityTimeout` | Determines how long received messages remain invisible |
| `ApproximateNumberOfMessages` | Estimates visible messages |
| `ApproximateNumberOfMessagesNotVisible` | Estimates in-flight messages |
| `ApproximateNumberOfMessagesDelayed` | Estimates delayed messages |
| `MessageRetentionPeriod` | Determines message retention duration |
| `RedrivePolicy` | Identifies configured dead-letter queue behavior |

### Inspect CloudWatch Metrics

SQS publishes metrics that help identify polling inefficiencies and queue behavior.

Important metrics include:

| Metric | Meaning | Diagnostic use |
|---|---|---|
| `NumberOfEmptyReceives` | Number of receive requests that returned no messages | Detects empty polling |
| `NumberOfMessagesReceived` | Number of messages returned by receive requests | Measures message retrieval |
| `NumberOfMessagesSent` | Number of messages sent to the queue | Measures producer activity |
| `ApproximateNumberOfMessagesVisible` | Approximate visible message count | Indicates pending work |
| `ApproximateNumberOfMessagesNotVisible` | Approximate in-flight message count | Indicates active processing |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Indicates backlog and processing delays |

Inspect metrics using:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name NumberOfEmptyReceives \
    --dimensions Name=QueueName,Value=my-queue \
    --start-time 2026-11-24T00:00:00Z \
    --end-time 2026-11-25T00:00:00Z \
    --period 300 \
    --statistics Sum
```

Replace the timestamps and queue name with the appropriate values for the investigation.

SQS metrics are published at one-minute intervals for most queue metrics and are approximate where documented. Metric availability and dimensions should be verified for the target queue.

### Compare Empty Receives with Successful Receives

A useful diagnostic is the ratio of empty receive requests to total receive requests.

\[
\text{Empty Receive Ratio} =
\frac{\text{NumberOfEmptyReceives}}
{\text{NumberOfEmptyReceives} + \text{NumberOfMessagesReceived}}
\]

For example:

| Metric | Value |
|---|---:|
| Empty receives | 9,000 |
| Messages received | 1,000 |
| Total counted events | 10,000 |
| Empty receive ratio | 90% |

A high ratio may indicate inefficient polling, but it is not sufficient by itself to identify a problem.

Consider the workload:
- A queue receiving messages only a few times per hour can naturally have many empty receives.
- A queue with a large backlog should generally have fewer empty receives when consumers are configured correctly.
- A high in-flight count can explain why consumers receive no visible messages.
- A low message arrival rate may make aggressive consumer scaling unnecessary.

Correlate the ratio with message arrival rate, queue depth, consumer count, and processing latency.

### Check Application-Level Polling Configuration

Review the actual receive requests made by the application.

Verify:
- `WaitTimeSeconds` is configured as intended.
- The application does not override queue-level long polling with zero.
- Polling loops do not issue duplicate requests.
- HTTP read timeout exceeds the long-poll duration.
- SDK retry behavior is understood.
- Multiple worker processes are not unintentionally duplicating polling loops.

Application logs should record polling outcomes without logging sensitive message contents.

Example structured log:

```python
logger.info(
    "SQS receive completed",
    extra={
        "queue_name": "orders",
        "messages_received": len(messages),
        "wait_time_seconds": 20,
    },
)
```

Avoid logging every empty response at INFO level in high-volume systems. Use DEBUG-level logging or aggregated metrics to prevent excessive log ingestion costs.

## Polling and Scaling Strategies

Polling configuration should reflect message arrival rates and processing capacity.

### Fixed Consumer Capacity

Fixed consumer capacity is appropriate when:
- Workload volume is predictable.
- Processing latency requirements are stable.
- Operational simplicity is important.

However, permanently running a large worker fleet for a low-volume queue wastes compute resources.

### Queue-Depth-Based Scaling

Scale consumers based on queue depth and processing throughput.

For example:

```text
Visible messages increase
          |
          v
Queue backlog grows
          |
          v
Increase worker replicas
          |
          v
Processing throughput increases
          |
          v
Queue backlog decreases
          |
          v
Scale down workers
```

Do not scale based on visible messages alone.

A better scaling decision considers:
- Visible messages.
- In-flight messages.
- Age of oldest message.
- Average processing duration.
- Maximum downstream database or API throughput.
- Maximum safe consumer concurrency.

### Scale-to-Zero Considerations

For low-volume workloads, scale-to-zero can reduce compute costs.

However, startup latency and metric evaluation intervals can delay message processing.

Use scale-to-zero when:
- Workloads are intermittent.
- A small processing delay is acceptable.
- Worker startup time is predictable.
- The scaling mechanism can detect queue activity reliably.

Avoid scale-to-zero when strict low-latency processing is required and the scaling mechanism introduces unacceptable activation delays.

## Networking and Infrastructure Considerations

Long polling keeps HTTP requests open while waiting for messages. Network infrastructure must support these request durations.

### HTTP Client and Proxy Timeouts

The HTTP read timeout must exceed `WaitTimeSeconds`.

If a reverse proxy, service mesh, or other intermediary is involved, its timeout must also be compatible with the long-poll duration.

A timeout mismatch can cause:
- Premature connection termination.
- Client-side request failures.
- Unnecessary SDK retries.
- Increased empty or failed polling activity.

### Connection Pooling

A large consumer fleet can generate many concurrent long-polling requests.

Ensure that:
- HTTP connection pools support the expected concurrency.
- Connections are reused where appropriate.
- SDK clients are not unnecessarily recreated for every request.
- Socket and connection limits are appropriate for the container environment.

For Boto3, create clients outside the polling loop rather than constructing a new client for every receive request.

### VPC Endpoints

When consumers access SQS through an interface VPC endpoint, validate:
- Endpoint security groups.
- DNS configuration.
- VPC endpoint policy.
- IAM permissions.
- Queue resource policies.
- Network routes and connectivity.

A networking or authorization failure normally produces an API error rather than an ordinary empty response. Do not diagnose all empty receives as network problems.

## FIFO Queue Polling Considerations

FIFO queues have additional ordering and message-group behavior that can affect message availability.

Messages in a message group are processed in order. While a message in a group is in flight, subsequent messages in that group may not be available for processing until the earlier message is deleted or becomes visible again.

For example:

```text
Message Group A
    |
    +--> Message 1 (in flight)
    |
    +--> Message 2 (waiting)
    |
    +--> Message 3 (waiting)

Message Group B
    |
    +--> Message 4 (available)
    |
    +--> Message 5 (available)
```

If a FIFO queue has only one active message group and its current message is in flight, other consumers may receive fewer messages or empty responses.

Investigate:
- Number of active message groups.
- Message group distribution.
- Processing duration.
- Visibility timeout.
- Consumer concurrency.
- Messages repeatedly failing within the same group.

A queue with many consumers does not necessarily achieve high parallelism if messages are concentrated in a small number of message groups.

For workloads requiring parallel processing, producers should distribute messages across appropriate message group IDs while preserving required ordering boundaries.

## Cost and Performance Considerations

SQS charges for API requests, with billing based on request units and other applicable pricing dimensions. Empty receive requests still contribute to API request usage.

Long polling can reduce unnecessary requests, particularly for queues with intermittent traffic.

Performance improvements include:
- Configuring long polling.
- Receiving batches of messages.
- Reusing SDK clients and HTTP connections.
- Using bounded worker concurrency.
- Scaling consumers based on workload demand.
- Avoiding excessive idle replicas.

However, larger batches and more consumers are not automatically better.

Excessive concurrency can overload downstream databases, APIs, or other dependencies. A consumer fleet should be sized according to the entire processing pipeline, not just SQS throughput.

## Production Troubleshooting Workflow

Use the following workflow when investigating high empty receive counts.

```mermaid
flowchart TD
    A[High NumberOfEmptyReceives] --> B{Is long polling enabled?}
    B -->|No| C[Configure WaitTimeSeconds]
    B -->|Yes| D{Are visible messages available?}
    C --> D
    D -->|No| E[Check producers, delays, and arrival rate]
    D -->|Yes| F{Are messages in flight?}
    F -->|Yes| G[Inspect visibility timeout and processing]
    F -->|No| H[Inspect request-level polling configuration]
    E --> I[Correlate CloudWatch metrics]
    G --> I
    H --> I
    I --> J[Review consumer count and concurrency]
    J --> K[Validate HTTP and SDK timeouts]
    K --> L[Adjust polling and scaling strategy]
    L --> M[Monitor empty receives and queue latency]
```

Recommended investigation sequence:

1. Inspect `ReceiveMessageWaitTimeSeconds` on the queue.
2. Review application code for request-level `WaitTimeSeconds`.
3. Compare `NumberOfEmptyReceives` with `NumberOfMessagesReceived`.
4. Inspect visible, not-visible, and delayed message counts.
5. Review producer activity and message arrival patterns.
6. Check visibility timeout and message processing duration.
7. Review consumer replica count and polling concurrency.
8. Validate HTTP read timeouts, SDK retries, and connection pooling.
9. Apply a controlled configuration change.
10. Monitor empty receives, queue age, processing throughput, and application latency.

### Safe Diagnostic Practices

`ReceiveMessage` is not a read-only diagnostic operation.

Receiving a message makes it temporarily invisible to other consumers and changes its visibility state. Even if the diagnostic script does not delete the message, it can affect production processing.

Avoid running manual receive commands against production queues merely to inspect message availability.

For example, this command changes message visibility when messages are returned:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --wait-time-seconds 20 \
    --max-number-of-messages 10
```

Prefer queue attributes and CloudWatch metrics for initial investigation.

If manual receiving is necessary:
- Obtain operational approval.
- Understand the impact on visibility timeout.
- Avoid deleting messages.
- Record the time and identity used.
- Ensure received messages can be safely processed or become visible again.
- Avoid exposing sensitive message bodies in terminal output or logs.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Using short polling by default | Generates unnecessary empty receives | Configure long polling |
| Setting `WaitTimeSeconds` to zero in application code | Overrides a queue-level long-polling default | Review request-level configuration |
| Setting HTTP read timeout below 20 seconds | Can terminate long-poll requests prematurely | Use a larger read timeout |
| Treating empty responses as API failures | Empty responses are normal SQS behavior | Distinguish empty responses from exceptions |
| Assuming an empty response means the queue is empty | Messages may be delayed or invisible | Inspect queue attributes |
| Increasing consumer replicas without workload analysis | Can increase empty receives and infrastructure costs | Scale using backlog and processing capacity |
| Receiving large batches without bounded processing | Messages can exceed visibility timeout | Align batch size, concurrency, and timeout |
| Logging every empty receive at INFO level | Creates unnecessary logging volume and cost | Aggregate metrics or use DEBUG logging |
| Ignoring FIFO message groups | A small number of groups can limit parallelism | Review message group distribution |
| Recreating Boto3 clients in the polling loop | Adds unnecessary connection and initialization overhead | Reuse clients |
| Treating `NumberOfEmptyReceives` as an exact queue-state indicator | It measures receive outcomes, not total queue emptiness | Correlate with other metrics |

## Operational Best Practices

### Polling Configuration

- Enable long polling for general-purpose SQS consumers.
- Use a wait time appropriate to workload requirements, commonly 20 seconds.
- Keep the HTTP read timeout greater than the long-poll duration.
- Reuse SDK clients and connections.
- Avoid unnecessarily frequent polling loops.

### Consumer Reliability

- Make message processing idempotent.
- Delete messages only after successful processing.
- Use visibility extension for long-running operations where necessary.
- Configure a dead-letter queue for repeatedly failing messages.
- Handle graceful shutdown without losing track of in-flight processing.

### Scaling and Capacity

- Scale consumers based on queue backlog and processing capacity.
- Monitor the age of the oldest message.
- Use bounded concurrency to protect downstream dependencies.
- Account for FIFO message group limitations.
- Avoid maintaining excessive idle consumer replicas.

### Monitoring

Monitor and correlate:

- `NumberOfEmptyReceives`.
- `NumberOfMessagesReceived`.
- `NumberOfMessagesSent`.
- `ApproximateNumberOfMessagesVisible`.
- `ApproximateNumberOfMessagesNotVisible`.
- `ApproximateAgeOfOldestMessage`.
- Consumer processing duration.
- Consumer error and retry rates.

Alert on sustained queue backlog and message age rather than treating every empty receive as an incident.

### Cost Management

- Prefer long polling to reduce unnecessary receive requests.
- Use batching where processing semantics allow it.
- Right-size consumer replicas.
- Avoid excessive log ingestion.
- Review scaling policies against actual workload patterns.

## Key Takeaways

- Short polling queries a subset of SQS servers and can return empty responses even when messages exist; long polling queries all servers and waits up to 20 seconds.
- Configure `WaitTimeSeconds` or `ReceiveMessageWaitTimeSeconds` to enable long polling, and ensure the HTTP read timeout exceeds the configured wait time.
- Empty receives can result from low message arrival rates, delayed messages, in-flight messages, excessive consumer concurrency, or FIFO message-group constraints.
- Diagnose polling inefficiency by correlating `NumberOfEmptyReceives` with queue depth, in-flight messages, producer activity, message age, and consumer throughput.
- Use long polling, bounded concurrency, batch retrieval, workload-based scaling, and idempotent processing to build efficient and reliable SQS consumers.