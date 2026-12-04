# 04- Configuring Long Polling and Visibility Timeout

## Overview

Amazon SQS provides two queue-consumption settings that directly influence consumer efficiency and message-processing reliability:

- **Long polling** controls how long a `ReceiveMessage` request waits for messages when the queue is empty.
- **Visibility timeout** controls how long a received message remains hidden from other consumers while the current consumer processes it.

These settings solve different problems but must be configured together. Long polling reduces unnecessary API requests and empty responses. Visibility timeout reduces concurrent processing of the same message and provides a recovery mechanism when consumers fail.

Incorrect configuration can cause unnecessary AWS API costs, excessive message latency, duplicate processing, premature message redelivery, and delayed recovery from failed consumers.

This document covers configuring both settings through the AWS CLI and Boto3, integrating them into Python backend services, and tuning them for production workloads.

## Long Polling

### Short Polling vs Long Polling

SQS supports two message-retrieval approaches.

| Behavior | Short Polling | Long Polling |
|---|---|---|
| `WaitTimeSeconds` | `0` | `1`–`20` |
| Request behavior | Returns immediately | Waits for messages or timeout |
| Empty responses | More frequent | Reduced |
| API request volume | Potentially higher | Generally lower |
| Message delivery latency | Low when messages are available | Low when messages are available |
| Cost efficiency | Less efficient for sparse queues | More efficient for most workloads |

Short polling samples a subset of SQS servers and returns messages available from that subset. It can return an empty response even when messages exist elsewhere in the queue.

Long polling waits for messages to become available and checks across the SQS servers. It reduces empty responses and unnecessary repeated requests.

### How Long Polling Works

The `ReceiveMessage` API accepts a `WaitTimeSeconds` parameter.

- `0` enables short polling.
- A value from `1` to `20` enables long polling.
- If a message becomes available before the wait expires, SQS can return it immediately.
- If no message becomes available, the request returns an empty response after the wait period.

The following sequence illustrates long polling:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant S as SQS Queue

    C->>S: ReceiveMessage(WaitTimeSeconds=20)
    Note over S: Queue is empty
    Note over C,S: Request remains open
    C->>S: Request is still waiting
    Note over S: Message becomes available
    S-->>C: Return available message
    Note over C: Process message
    C->>S: DeleteMessage
```

Long polling does not delay a message for the configured wait duration. The request returns when messages become available or when the wait period expires.

### Why Long Polling Matters

Consider a service that polls an SQS queue every second:

```python
while True:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
    )
```

When the queue is empty, the consumer repeatedly makes requests that return no messages.

This creates unnecessary API traffic and can increase request costs for workloads with intermittent message production.

With long polling:

```python
while True:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
    )
```

The consumer waits for messages instead of continuously querying an empty queue.

Long polling is particularly useful for:

- Event-driven microservices.
- Background workers.
- Bursty workloads.
- Low-volume queues.
- SQS consumers running in Docker or Kubernetes.
- Python workers that process asynchronous backend tasks.

### Configure Long Polling at Queue Level

SQS supports a queue-level `ReceiveMessageWaitTimeSeconds` attribute.

This setting defines the default long-polling duration for receive requests that do not explicitly provide `WaitTimeSeconds`.

#### Inspect Current Configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names ReceiveMessageWaitTimeSeconds
```

A queue configured for short polling typically returns:

```json
{
  "Attributes": {
    "ReceiveMessageWaitTimeSeconds": "0"
  }
}
```

#### Enable Long Polling

Configure a 20-second wait:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "20"
    }'
```

Verify the configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names ReceiveMessageWaitTimeSeconds
```

#### Disable Long Polling

Set the queue attribute to `0`:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "0"
    }'
```

This restores short polling as the queue default.

### Configure Long Polling Per Request

Long polling can also be configured directly in each `ReceiveMessage` request.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --visibility-timeout 120 \
    --message-system-attribute-names All
```

The request-level setting takes precedence over the queue-level default for that request.

This is useful when different consumers need different polling behavior.

For example:

- A latency-sensitive worker can use a shorter wait.
- A low-volume worker can use the maximum 20-second wait.
- A temporary diagnostic consumer can override the default without changing queue configuration.

### Configure Long Polling with Boto3

```python
import boto3
from botocore.config import Config

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    config=Config(
        connect_timeout=5,
        read_timeout=30,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
    ),
)

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-processing"

response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
    MessageSystemAttributeNames=[
        "ApproximateReceiveCount",
        "SentTimestamp",
    ],
)

for message in response.get("Messages", []):
    print(message["MessageId"])
    print(message["Body"])
```

The `read_timeout` should exceed the configured long-polling duration.

For a 20-second long poll, a 30-second read timeout provides additional time for network and response handling.

If the HTTP client times out before SQS finishes the long-poll request, the consumer may experience avoidable connection errors.

### Queue-Level vs Request-Level Configuration

| Configuration | Scope | Use Case |
|---|---|---|
| `ReceiveMessageWaitTimeSeconds` | Queue | Establish a default for consumers |
| `WaitTimeSeconds` | Individual request | Override polling behavior per consumer |

**Recommendation:** Configure a sensible queue-level default, then use request-level overrides only when consumers have genuinely different requirements.

## Visibility Timeout

### What Is Visibility Timeout?

Visibility timeout is the period during which an SQS message becomes unavailable to other consumers after it has been received.

When a consumer receives a message, SQS does not immediately remove it from the queue. Instead, the message becomes invisible to other consumers for the configured duration.

The consumer is expected to:

1. Receive the message.
2. Process the message successfully.
3. Delete the message before the visibility timeout expires.

If the consumer does not delete the message before the timeout expires, SQS makes the message visible again.

This allows another consumer to process it.

### Why Visibility Timeout Exists

SQS uses visibility timeout to support reliable message processing when consumers fail.

Consider an order-processing worker:

- It receives an order event.
- It starts updating PostgreSQL.
- The worker crashes before completing the operation.
- The message is not deleted.
- The visibility timeout expires.
- Another worker receives the message.

Without visibility timeout, multiple consumers could immediately receive and process the same message concurrently.

Visibility timeout reduces this risk while allowing recovery from consumer failures.

### Message Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> InFlight: ChangeMessageVisibility
    Deleted --> [*]
```

The important distinction is that receiving a message does not delete it.

A message remains in the queue until it is successfully deleted or expires according to the queue's retention policy.

### Default and Maximum Visibility Timeout

SQS supports visibility timeout values from 0 seconds to 12 hours.

| Setting | Value |
|---|---:|
| Default visibility timeout | 30 seconds |
| Minimum | 0 seconds |
| Maximum | 43,200 seconds |
| Maximum extension from message receipt | 12 hours |

The queue-level `VisibilityTimeout` attribute defines the default timeout.

A consumer can override this value for an individual receive request or change the visibility of a message after receiving it.

### Configure Visibility Timeout at Queue Level

#### Inspect Current Configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout
```

#### Set Visibility Timeout

Configure a timeout of 120 seconds:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "VisibilityTimeout": "120"
    }'
```

Verify:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout
```

This setting becomes the default for messages received without a request-level visibility override.

### Configure Visibility Timeout Per Receive Request

A consumer can override the queue-level timeout using `VisibilityTimeout` in `ReceiveMessage`.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --visibility-timeout 180
```

The received messages use a 180-second visibility timeout.

This is useful when different workloads share a queue but have different processing-time requirements.

However, sharing one queue between workloads with significantly different processing characteristics can make retry and visibility management difficult. Separate queues are often easier to operate.

### Configure Visibility Timeout with Boto3

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=180,
)

for message in response.get("Messages", []):
    print(message["MessageId"])
```

The timeout starts when SQS delivers the message to the consumer, not when application processing begins after an arbitrary local delay.

This matters when a worker receives multiple messages in one batch and processes them sequentially.

If the worker receives ten messages but processes them one at a time, later messages consume part of their visibility period while waiting in the local process.

For long-running tasks, control batch size and processing concurrency so messages do not expire while waiting locally.

## Choosing the Correct Visibility Timeout

Visibility timeout should be based on the actual processing-time distribution, not an arbitrary value.

Suppose an order-processing task has the following processing times:

| Processing Scenario | Duration |
|---|---:|
| Typical order | 5 seconds |
| Complex order | 20 seconds |
| External API delay | 45 seconds |
| Occasional database contention | 60 seconds |

A 30-second visibility timeout may be insufficient because some valid tasks take longer than 30 seconds.

When the timeout expires, another consumer can receive the same message while the original worker is still processing it.

This can cause concurrent duplicate execution.

A practical initial configuration is to set the timeout above the expected upper processing duration, with enough margin for scheduling delays and transient latency.

For example, a task that normally completes within 60 seconds might use a 120-second visibility timeout.

Do not treat a high percentile as an absolute maximum. Long-tail processing times, dependency outages, and unusual payloads can exceed normal expectations.

### Visibility Timeout and Processing Time

```mermaid
sequenceDiagram
    participant C1 as Consumer A
    participant S as SQS
    participant C2 as Consumer B

    C1->>S: Receive message
    Note over S: Message becomes invisible
    Note over C1: Processing begins

    Note over C1: Processing exceeds visibility timeout
    S-->>C2: Message becomes available
    C2->>S: Receive same message
    Note over C1,C2: Both consumers may process it

    C1->>S: DeleteMessage using receipt handle
    Note over S: Message is deleted if receipt handle is current
```

The scenario demonstrates why visibility timeout must account for processing duration and why application-level idempotency is mandatory.

## Extending Visibility Timeout

Some tasks cannot be assigned a reliable fixed processing duration.

Examples include:

- Large document ingestion.
- Video or image processing.
- External API orchestration.
- Batch ETL workloads.
- Long-running report generation.
- Data synchronization jobs.

SQS provides `ChangeMessageVisibility` to extend or shorten the visibility timeout of an individual received message.

### AWS CLI

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 180
```

The new visibility timeout is 180 seconds from the time this operation is applied.

To make a message immediately available again:

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 0
```

This can be useful when a consumer determines that it cannot process a message and wants to release it for another worker.

Use this carefully. Releasing a message immediately can create repeated rapid retries if the underlying failure is not resolved.

### Boto3

```python
def extend_visibility(
    sqs_client,
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    sqs_client.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

The receipt handle must come from the most recent receive operation for that message.

A message's receipt handle changes each time it is received. An older receipt handle must not be reused for later delete or visibility operations.

### Heartbeat-Based Visibility Extension

For long-running tasks, a worker can periodically extend visibility while processing continues.

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as SQS
    participant P as Processing Logic

    W->>S: ReceiveMessage
    S-->>W: Message + ReceiptHandle

    loop While processing continues
        W->>P: Execute work
        W->>S: ChangeMessageVisibility
        S-->>W: Visibility updated
    end

    P-->>W: Processing completed
    W->>S: DeleteMessage
    S-->>W: Message deleted
```

A simplified Python implementation:

```python
import logging
import threading
import time
from collections.abc import Callable

logger = logging.getLogger(__name__)


def process_with_visibility_heartbeat(
    sqs_client,
    queue_url: str,
    message: dict,
    process: Callable[[dict], None],
    visibility_timeout: int = 120,
    heartbeat_interval: int = 40,
) -> None:
    receipt_handle = message["ReceiptHandle"]
    stop_event = threading.Event()
    heartbeat_error: list[Exception] = []

    def heartbeat() -> None:
        while not stop_event.wait(heartbeat_interval):
            try:
                sqs_client.change_message_visibility(
                    QueueUrl=queue_url,
                    ReceiptHandle=receipt_handle,
                    VisibilityTimeout=visibility_timeout,
                )
            except Exception as exc:
                logger.exception("Failed to extend SQS message visibility")
                heartbeat_error.append(exc)
                stop_event.set()
                return

    heartbeat_thread = threading.Thread(
        target=heartbeat,
        name="sqs-visibility-heartbeat",
        daemon=True,
    )
    heartbeat_thread.start()

    try:
        process(message)

        if heartbeat_error:
            raise RuntimeError(
                "Message visibility heartbeat failed; processing outcome "
                "must be reconciled before acknowledging the message."
            ) from heartbeat_error[0]

        sqs_client.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=receipt_handle,
        )
    finally:
        stop_event.set()
        heartbeat_thread.join(timeout=5)
```

This example illustrates the heartbeat mechanism, but it is not a complete distributed-work coordination protocol.

Production implementations should additionally consider:

- A bounded processing deadline.
- Cancellation behavior when visibility extension fails.
- The possibility that the message becomes visible to another consumer.
- Whether processing can safely continue after lease ownership is uncertain.
- Worker shutdown and graceful cancellation.
- The 12-hour maximum visibility period measured from the original receive operation.
- Idempotent business operations.

A heartbeat does not guarantee exclusive ownership indefinitely. Network failures can prevent visibility updates, and a worker may continue executing after its message becomes visible again.

Do not rely on visibility timeout as a distributed lock.

## Long Polling and Visibility Timeout Together

Long polling and visibility timeout solve separate problems.

| Concern | Long Polling | Visibility Timeout |
|---|---|---|
| Primary purpose | Reduce empty receive requests | Prevent immediate concurrent redelivery |
| Applied to | Receive requests | Received messages |
| Configuration | Queue attribute or request parameter | Queue attribute, receive request, or message update |
| Main performance effect | Reduces polling overhead | Influences retry and duplicate-processing behavior |
| Main reliability concern | Request timeout and consumer availability | Processing duration and redelivery |

A typical worker configuration might use:

- Long polling: 20 seconds.
- Visibility timeout: 120 seconds.
- Maximum messages per receive: 10.
- Processing concurrency: 5 tasks.

These values are illustrative. Actual settings must reflect task duration, throughput, worker capacity, and downstream dependencies.

### Combined Configuration

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "20",
      "VisibilityTimeout": "120"
    }'
```

Inspect both attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ReceiveMessageWaitTimeSeconds \
        VisibilityTimeout
```

## Production Consumer Implementation

A production SQS consumer must coordinate polling, processing, acknowledgement, and failure handling.

The following example demonstrates a standard queue consumer with:

- Long polling.
- Explicit visibility timeout.
- Bounded message retrieval.
- Message validation.
- Processing isolation.
- Successful message deletion.
- Failure logging.
- Graceful shutdown.

```python
import json
import logging
import signal
import threading
from decimal import Decimal, InvalidOperation

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

shutdown_event = threading.Event()

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/order-processing"
)

VISIBILITY_TIMEOUT = 120
LONG_POLL_SECONDS = 20
MAX_MESSAGES = 10


def handle_shutdown(signum, frame):
    logger.info("Shutdown signal received")
    shutdown_event.set()


signal.signal(signal.SIGTERM, handle_shutdown)
signal.signal(signal.SIGINT, handle_shutdown)


sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    config=Config(
        connect_timeout=5,
        read_timeout=30,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
    ),
)


def validate_order_event(payload: dict) -> dict:
    required_fields = {
        "event_id",
        "event_type",
        "order_id",
        "total_amount",
    }

    missing = required_fields - payload.keys()

    if missing:
        raise ValueError(f"Missing required fields: {sorted(missing)}")

    try:
        amount = Decimal(str(payload["total_amount"]))
    except InvalidOperation as exc:
        raise ValueError("Invalid total_amount") from exc

    if not amount.is_finite() or amount < 0:
        raise ValueError("total_amount must be a finite non-negative value")

    return {
        **payload,
        "total_amount": amount,
    }


def process_order_event(payload: dict) -> None:
    """
    Replace this function with an idempotent business operation.

    Persist the event ID in the same database transaction as the
    business changes so duplicate deliveries do not repeat side effects.
    """
    logger.info(
        "Processing order event",
        extra={
            "event_id": payload["event_id"],
            "order_id": payload["order_id"],
        },
    )


def process_message(message: dict) -> None:
    payload = json.loads(message["Body"])
    event = validate_order_event(payload)

    process_order_event(event)

    sqs.delete_message(
        QueueUrl=QUEUE_URL,
        ReceiptHandle=message["ReceiptHandle"],
    )


def consume() -> None:
    logger.info("Starting SQS consumer")

    while not shutdown_event.is_set():
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL,
                MaxNumberOfMessages=MAX_MESSAGES,
                WaitTimeSeconds=LONG_POLL_SECONDS,
                VisibilityTimeout=VISIBILITY_TIMEOUT,
                MessageSystemAttributeNames=[
                    "ApproximateReceiveCount",
                    "SentTimestamp",
                ],
            )

        except Exception:
            logger.exception("SQS receive request failed")
            shutdown_event.wait(5)
            continue

        messages = response.get("Messages", [])

        for message in messages:
            if shutdown_event.is_set():
                break

            try:
                process_message(message)

            except (json.JSONDecodeError, ValueError):
                logger.exception(
                    "Message validation failed",
                    extra={"message_id": message["MessageId"]},
                )

            except Exception:
                logger.exception(
                    "Message processing failed",
                    extra={"message_id": message["MessageId"]},
                )

    logger.info("SQS consumer stopped")


if __name__ == "__main__":
    consume()
```

This is a baseline single-process consumer, not a complete production worker framework.

Important implementation considerations:

- Failed messages are not deleted, so they become visible again after the visibility timeout.
- Configure a redrive policy and DLQ to prevent poison messages from retrying indefinitely.
- The business operation must be idempotent because SQS Standard queues provide at-least-once delivery.
- The example processes messages sequentially. A concurrent worker must coordinate visibility extension and acknowledgement independently for each message.
- A shutdown signal stops further polling and processing between messages. Production workers should also define how to finish or safely abandon in-flight tasks.
- A message should only be deleted after the durable business operation succeeds.

## Batch Size and Visibility Timeout

`MaxNumberOfMessages` controls how many messages SQS returns in one receive operation. Its maximum value is 10.

Batch size directly affects visibility timeout requirements.

Suppose a consumer receives 10 messages and processes them sequentially. If each message takes 20 seconds, the last message may wait approximately 180 seconds before processing begins.

If the visibility timeout is only 120 seconds, later messages may become visible again before the worker processes them.

A practical approach is to:

- Match receive batch size to actual processing concurrency.
- Avoid retrieving more messages than the worker can process promptly.
- Extend visibility for long-running tasks.
- Use separate queues for workloads with significantly different processing characteristics.

For concurrent workers, ensure the number of locally buffered messages does not exceed available processing capacity by a large margin.

## Visibility Timeout and Dead-Letter Queues

Visibility timeout also influences how quickly failed messages reach a dead-letter queue.

A queue's redrive policy defines the maximum receive count before SQS moves a message to its DLQ.

Example:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:order-processing-dlq\",\"maxReceiveCount\":\"5\"}"
    }'
```

If a message repeatedly fails processing:

1. The consumer receives the message.
2. The message becomes invisible.
3. Processing fails.
4. The consumer does not delete it.
5. Visibility timeout expires.
6. Another receive increments the approximate receive count.
7. SQS eventually moves the message to the DLQ after the configured receive threshold is reached.

The time required to reach the DLQ depends on the visibility timeout and the consumer's receive behavior.

A large visibility timeout can delay recovery and DLQ movement. A very small timeout can cause frequent duplicate processing.

Choose a timeout that balances processing safety and failure recovery.

## Django and FastAPI Integration

### Django Background Worker

A Django application should generally separate HTTP request handling from asynchronous message processing.

```mermaid
flowchart LR
    API[Django REST API] --> DB[(PostgreSQL)]
    DB --> OUTBOX[Transactional Outbox]
    OUTBOX --> PUB[Outbox Publisher]
    PUB --> SQS[SQS Queue]
    SQS --> WORKER[Django Management Command]
    WORKER --> DB
```

The API persists the business operation and an outbox event in one database transaction. A separate publisher sends the event to SQS.

A management command or dedicated worker process consumes SQS messages.

Long polling and visibility timeout belong in the worker's SQS configuration, not in the API request lifecycle.

### FastAPI Background Worker

FastAPI should not use an HTTP request handler as a substitute for a durable SQS consumer.

Run the consumer as a separate process or deployment.

For example:

```text
application/
    api/
        main.py
        routes/
    workers/
        sqs_consumer.py
    services/
        order_service.py
    infrastructure/
        sqs_client.py
    schemas/
        events.py
```

This separation allows API and worker capacity to scale independently.

### Docker and Kubernetes

When deploying SQS consumers in containers:

- Ensure the SDK read timeout exceeds the long-poll duration.
- Use IAM roles for tasks or pods instead of static credentials.
- Configure graceful termination.
- Avoid terminating a worker while it is processing a message without a recovery strategy.
- Set worker concurrency according to downstream database and API capacity.
- Use queue backlog and message age to drive scaling decisions.

Kubernetes workers can scale based on SQS queue depth or visible-message metrics using an appropriate event-driven autoscaling mechanism.

Do not scale solely on CPU utilization. An SQS consumer can be idle from a CPU perspective while a large queue backlog is accumulating.

## Infrastructure as Code

Queue behavior should be managed consistently through Terraform or another infrastructure-as-code tool.

### Terraform Configuration

```hcl
resource "aws_sqs_queue" "order_processing_dlq" {
  name                      = "order-processing-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "order_processing" {
  name                       = "order-processing"
  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20
  message_retention_seconds  = 345600

  max_message_size = 262144

  sqs_managed_sse_enabled = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.order_processing_dlq.arn
    maxReceiveCount     = 5
  })
}
```

The configuration establishes:

| Attribute | Value | Purpose |
|---|---:|---|
| `visibility_timeout_seconds` | 120 | Default message visibility period |
| `receive_wait_time_seconds` | 20 | Enable maximum long polling |
| `message_retention_seconds` | 345600 | Retain messages for four days |
| `maxReceiveCount` | 5 | Move repeatedly received messages to DLQ |
| `sqs_managed_sse_enabled` | `true` | Enable SQS-managed server-side encryption |

The DLQ retention period should be selected according to investigation and replay requirements.

For Standard queues, messages moved to a DLQ retain their original enqueue timestamp for retention calculations. Configure DLQ retention accordingly, typically longer than source-queue retention.

For FIFO queues, the enqueue timestamp resets when a message moves to the DLQ.

Apply changes through the normal infrastructure deployment process:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Avoid manually changing queue attributes in production when Terraform owns those attributes. Manual changes can create configuration drift.

## Monitoring and Operational Tuning

Long polling and visibility timeout should be evaluated using queue metrics and application telemetry.

### Important SQS Metrics

| Metric | What It Indicates | Operational Use |
|---|---|---|
| `NumberOfMessagesReceived` | Messages received by consumers | Consumer activity |
| `NumberOfMessagesDeleted` | Messages deleted after processing | Successful acknowledgement activity |
| `NumberOfMessagesNotVisible` | Messages currently in flight | Processing concurrency and stuck work |
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Queue backlog |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message | Processing delay |
| `NumberOfEmptyReceives` | Receive requests returning no messages | Polling efficiency |

SQS metrics are approximate and should be interpreted alongside application-level metrics.

### Inspect Metrics with AWS CLI

List available SQS metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=order-processing
```

Retrieve the visible-message count:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Average Maximum
```

Retrieve the in-flight message count:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesNotVisible \
    --dimensions Name=QueueName,Value=order-processing \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Average Maximum
```

For automated monitoring, use `get-metric-data` or CloudWatch dashboards and alarms rather than manually querying metrics.

### Application-Level Metrics

SQS metrics cannot explain the complete processing lifecycle.

Instrument the worker with:

- Message processing duration.
- Processing success and failure counts.
- Visibility extension count.
- Visibility extension failures.
- Duplicate event count.
- Message receive count.
- DLQ arrival count.
- Downstream dependency latency.
- Worker concurrency and saturation.

Useful operational signals include:

| Signal | Possible Interpretation |
|---|---|
| High visible-message count | Consumers cannot keep up with incoming messages |
| High in-flight count | Many messages are being processed or stuck |
| High empty-receive count | Polling may be inefficient or the queue has low traffic |
| Increasing oldest-message age | Backlog is not being drained quickly enough |
| Frequent repeated receives | Processing failures or visibility timeout too short |
| Visibility extension failures | Network, permissions, or SQS API problems |

### Tuning Strategy

Use the following process:

1. Measure actual processing duration, including downstream calls.
2. Establish a visibility timeout with sufficient margin for normal processing.
3. Enable long polling to reduce empty receives.
4. Set batch size according to worker concurrency.
5. Observe in-flight messages, backlog, and oldest-message age.
6. Monitor duplicate processing and receive counts.
7. Introduce heartbeat-based extension only when task duration requires it.
8. Adjust configuration based on production measurements.

Do not tune visibility timeout in isolation from worker concurrency, database capacity, or external API rate limits.

## Security Considerations

Long polling and visibility timeout do not replace SQS access control.

A consumer should receive only the permissions it needs.

Typical permissions include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrderMessages",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-processing"
    }
  ]
}
```

Consider the following:

- Grant `sqs:ChangeMessageVisibility` only when workers need to modify message visibility.
- Restrict access to the specific queue ARN.
- Use IAM roles for EC2, ECS, EKS, and Lambda workloads.
- Encrypt messages using SQS-managed or customer-managed encryption as required.
- Do not log sensitive message payloads.
- Protect queue URLs and AWS credentials in application configuration.
- Use CloudTrail to audit relevant SQS API activity.

A consumer that cannot delete messages will repeatedly process them after visibility expires. A consumer that cannot extend visibility may fail on long-running tasks.

Validate IAM permissions during deployment rather than discovering these failures through repeated message delivery.

## High Availability and Disaster Recovery

Visibility timeout is part of the message recovery mechanism, but it does not provide complete disaster recovery.

Production systems should consider:

- SQS queue retention appropriate to expected outages.
- DLQ retention sufficient for investigation and replay.
- Idempotent consumers.
- Durable business state in PostgreSQL or another database.
- Monitoring for growing backlog and oldest-message age.
- Consumer deployment across multiple availability zones.
- Recovery procedures for poison messages.
- Infrastructure-as-code definitions for queues, policies, and redrive configuration.

SQS Standard queues are regional resources. For regional disaster recovery, define how messages and dependent business state will be recovered in another Region.

Replicating application data without a corresponding message recovery strategy can leave business operations incomplete.

## Common Mistakes and Production Pitfalls

| Mistake | Consequence | Recommended Approach |
|---|---|---|
| Using short polling for sparse queues | Unnecessary empty receive requests | Enable long polling |
| Setting HTTP read timeout below 20 seconds | Long-poll requests can time out prematurely | Set client read timeout above the polling duration |
| Using a very short visibility timeout | Concurrent duplicate processing | Base timeout on measured processing duration |
| Using an excessively long visibility timeout | Slow recovery after worker failure | Use a reasonable timeout and controlled extensions |
| Receiving more messages than workers can process | Messages may expire while waiting locally | Align batch size with processing concurrency |
| Assuming visibility timeout guarantees exactly-once processing | Duplicate business side effects | Implement idempotency |
| Reusing old receipt handles | Delete or visibility operations may fail | Use the latest receipt handle |
| Extending visibility indefinitely | Tasks can remain in flight without bounds | Enforce a processing deadline |
| Deleting messages before committing database changes | Message loss after application failure | Commit durable business changes before acknowledgement |
| Ignoring DLQ configuration | Poison messages retry repeatedly | Configure redrive policies and DLQ monitoring |
| Scaling only on CPU | Queue backlog can grow while CPU remains low | Scale using queue depth and message age |
| Changing Terraform-managed attributes manually | Infrastructure drift | Manage queue settings through IaC |

## Testing Long Polling and Visibility Timeout

Test both settings under normal and failure conditions.

### Verify Long Polling

1. Configure `ReceiveMessageWaitTimeSeconds` to 20.
2. Ensure the queue is empty.
3. Call `ReceiveMessage`.
4. Measure the request duration.
5. Confirm that the request waits rather than immediately returning an empty response.
6. Publish a message while a receive request is waiting.
7. Verify that the message is returned before the full wait period expires.

Example:

```python
import time

started_at = time.monotonic()

response = sqs.receive_message(
    QueueUrl=queue_url,
    WaitTimeSeconds=20,
    MaxNumberOfMessages=10,
)

elapsed = time.monotonic() - started_at

print(f"Receive request duration: {elapsed:.2f}s")
print(f"Messages received: {len(response.get('Messages', []))}")
```

An empty queue should generally result in a request lasting close to the configured wait duration, subject to network and service behavior.

### Verify Visibility Timeout

1. Publish a test message.
2. Receive it with a short visibility timeout.
3. Do not delete it.
4. Attempt to receive it again immediately.
5. Confirm that it is not returned while invisible.
6. Wait for the timeout to expire.
7. Receive the message again.
8. Confirm that its receive count has increased.

Example:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=1,
    WaitTimeSeconds=5,
    VisibilityTimeout=10,
    MessageSystemAttributeNames=[
        "ApproximateReceiveCount",
    ],
)

messages = response.get("Messages", [])

if messages:
    message = messages[0]

    print("Message ID:", message["MessageId"])
    print(
        "Receive count:",
        message["Attributes"].get("ApproximateReceiveCount"),
    )
```

### Verify Visibility Extension

1. Receive a test message.
2. Record its receipt handle.
3. Extend visibility using `ChangeMessageVisibility`.
4. Attempt to receive it from another consumer.
5. Confirm it remains unavailable during the extended period.
6. Delete it using the current receipt handle.

These tests should run against an isolated development queue rather than a production queue.

## Interview Questions

### What is the difference between short polling and long polling?

Short polling returns immediately after sampling available SQS servers. Long polling waits for messages to become available, reducing empty responses and unnecessary API requests.

### What is the maximum long-polling duration?

20 seconds.

### What happens when a long-poll request reaches its timeout without receiving a message?

SQS returns an empty response. The consumer can issue another receive request.

### What is visibility timeout?

It is the period during which a received message is hidden from other consumers while the current consumer processes it.

### What happens if a consumer crashes before deleting a message?

The message becomes visible again after the visibility timeout expires and can be received by another consumer.

### Does visibility timeout guarantee exactly-once processing?

No. SQS Standard queues provide at-least-once delivery. Duplicate processing is possible, so consumers must implement idempotency.

### What is the difference between queue-level and request-level visibility timeout?

Queue-level visibility timeout defines the default for received messages. Request-level configuration overrides that default for messages returned by a particular receive operation.

### Why should the HTTP read timeout exceed the long-poll duration?

The HTTP client must allow the SQS request to remain open for the configured wait period. A shorter read timeout can terminate the request before SQS responds.

### When should `ChangeMessageVisibility` be used?

Use it when processing duration is variable or can exceed the original visibility timeout. A worker can periodically extend visibility while it continues processing.

### Can visibility timeout exceed 12 hours?

No. SQS supports a maximum visibility timeout of 12 hours, measured from the original receive operation. Repeated extensions cannot be used to bypass this maximum.

### Why can receiving ten messages with a 30-second visibility timeout cause problems?

If the worker processes messages sequentially, later messages may spend most of their visibility period waiting locally. They can become visible again before processing begins.

### Does long polling reduce message-processing latency?

It reduces unnecessary empty polling requests. When a message becomes available, a waiting long-poll request can return it promptly. It does not guarantee a fixed end-to-end processing latency.

## Key Takeaways

- Long polling reduces empty receive requests and unnecessary SQS API traffic; the maximum wait duration is 20 seconds.
- Visibility timeout temporarily hides received messages and allows redelivery when consumers fail to acknowledge them.
- Configure visibility timeout based on measured processing duration, worker concurrency, and downstream latency.
- Use `ChangeMessageVisibility` for variable-duration tasks, but enforce bounded processing and account for the 12-hour maximum.
- Visibility timeout does not guarantee exactly-once processing; durable acknowledgements, idempotency, DLQs, and monitoring remain essential.