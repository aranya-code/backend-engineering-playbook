# 05- Long Polling and Batch Processing

## Overview

Amazon SQS provides two important mechanisms for improving message-consumption efficiency:

- **Long polling:** Reduces unnecessary polling requests by allowing a consumer to wait for messages to become available.
- **Batch processing:** Allows producers and consumers to process multiple messages in a single API request.

These mechanisms reduce API request overhead, improve consumer efficiency, and help control messaging costs. However, they introduce additional considerations around latency, concurrency, partial failures, visibility timeouts, and message acknowledgement.

For production systems, long polling and batching should be designed together with consumer throughput, downstream capacity, message-processing duration, and reliability requirements.

## Short Polling vs Long Polling

SQS supports two message-retrieval approaches.

### Short Polling

Short polling returns immediately when a consumer calls `ReceiveMessage`.

SQS samples a subset of its servers to determine whether messages are available. A response can therefore contain fewer messages than requested, including an empty response, even when messages remain in the queue.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant S as SQS

    C->>S: ReceiveMessage
    S-->>C: Immediate response
    Note over C,S: May return empty or partial results
    C->>S: ReceiveMessage again
```

Characteristics:

- Returns immediately.
- Can generate frequent empty responses.
- May require repeated polling.
- Increases request overhead when queues are idle.
- Can increase costs due to unnecessary API requests.

Short polling may be appropriate when very low polling latency is required and request overhead is acceptable, but it is generally less efficient for continuously running consumers.

### Long Polling

Long polling allows SQS to wait for messages to become available before returning a response.

The consumer specifies `WaitTimeSeconds` between 1 and 20 seconds. SQS returns as soon as messages are available or when the configured wait period expires.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant S as SQS

    C->>S: ReceiveMessage (WaitTimeSeconds=20)
    Note over C,S: Consumer request remains open
    S->>S: Wait for available messages
    S-->>C: Return messages when available
    C->>S: Process and acknowledge messages
```

Characteristics:

- Reduces empty polling responses.
- Reduces unnecessary API requests.
- Improves request efficiency for low-volume queues.
- Can reduce SQS request costs.
- Adds a bounded wait to each polling request.

Long polling does not guarantee that every available message will be returned in one response. A response may contain fewer messages than requested, and consumers must continue polling.

### Comparison

| Characteristic | Short polling | Long polling |
|---|---|---|
| Wait behavior | Returns immediately | Waits for messages or timeout |
| Maximum wait | No waiting | 20 seconds |
| Empty responses | More frequent | Generally fewer |
| Request overhead | Higher for idle queues | Lower for idle queues |
| Cost efficiency | Less efficient for sparse workloads | Generally more efficient |
| Latency | Immediate response, but repeated polling may be needed | Returns when messages become available or wait expires |
| Configuration | `WaitTimeSeconds = 0` | `WaitTimeSeconds` from 1 to 20 |

For most continuously running backend consumers, long polling is the recommended default.

## Configuring Long Polling

Long polling can be configured at two levels:

- Queue-level configuration using `ReceiveMessageWaitTimeSeconds`.
- Per-request configuration using `WaitTimeSeconds` in `ReceiveMessage`.

### Queue-Level Configuration

Configure the default long-polling duration for a queue.

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes ReceiveMessageWaitTimeSeconds=20
```

Verify the configuration:

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names ReceiveMessageWaitTimeSeconds
```

Queue-level configuration is useful when all consumers should follow the same polling behavior.

### Per-Request Configuration

A consumer can override the queue-level setting for an individual request.

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    WaitTimeSeconds=20,
    MaxNumberOfMessages=10,
)
```

This is useful when different consumers have different latency or polling requirements.

For example, a latency-sensitive notification worker might use a shorter wait while a background reporting worker uses the full 20-second wait.

### Configuration Reference

| Parameter | Valid range | Purpose |
|---|---:|---|
| `ReceiveMessageWaitTimeSeconds` | 0–20 | Queue-level default long-polling duration |
| `WaitTimeSeconds` | 0–20 | Per-request polling duration |
| `MaxNumberOfMessages` | 1–10 | Maximum messages returned by one receive request |
| `VisibilityTimeout` | 0–43,200 seconds | Duration messages remain invisible after receipt |

When a queue has long polling enabled, the consumer should use a compatible network timeout configuration.

## Networking and HTTP Timeout Configuration

Long polling keeps the HTTP request open while SQS waits for messages.

The consumer's HTTP read timeout must be longer than the configured SQS wait time. Otherwise, the client may terminate the connection before SQS completes the request.

For example:

```text
SQS WaitTimeSeconds: 20 seconds
HTTP read timeout:   30 seconds
```

The additional margin accounts for network latency and response transmission.

### Timeout Relationship

```mermaid
flowchart LR
    A[Consumer sends request] --> B[SQS long-poll wait]
    B --> C[Messages available or wait expires]
    C --> D[HTTP response received]
    D --> E[Consumer processes messages]

    F[HTTP read timeout] -.->|Must exceed wait duration| B
```

### Boto3 Configuration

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
```

Important considerations:

- `connect_timeout` controls how long the client waits to establish a connection.
- `read_timeout` controls how long the client waits for a response.
- The read timeout must exceed `WaitTimeSeconds`.
- Reverse proxies, service meshes, NAT devices, and load balancers must not terminate long-poll connections prematurely.
- Client retries should account for the possibility that a request outcome is ambiguous.

An HTTP timeout does not prove that SQS failed to process the request. If the response is lost after SQS has returned messages, those messages may already be invisible. The consumer must tolerate subsequent redelivery.

## Batch Processing in SQS

Batch processing allows multiple messages to be handled through one API request.

SQS supports batching for:

- Sending messages.
- Receiving messages.
- Deleting messages.
- Changing message visibility.

Batching reduces API request overhead and can improve throughput.

### Batch API Limits

| API operation | Maximum entries per request |
|---|---:|
| `SendMessageBatch` | 10 |
| `ReceiveMessage` | 10 |
| `DeleteMessageBatch` | 10 |
| `ChangeMessageVisibilityBatch` | 10 |

Each batch entry is processed independently. A successful HTTP response does not necessarily mean every entry succeeded.

For example, `SendMessageBatch` can return both successful and failed entries in the same response.

Consumers and producers must inspect the response's `Successful` and `Failed` collections.

## Producer-Side Batch Processing

A producer can send multiple messages through `SendMessageBatch`.

This is useful when an application generates multiple independent events.

Example use cases:

- Publishing order events generated by a bulk operation.
- Sending notification jobs.
- Publishing records from an ETL pipeline.
- Sending events generated by a scheduled batch job.

### Python Producer Example

```python
import json
import logging
import os
import uuid

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")
QUEUE_URL = os.environ["ORDERS_QUEUE_URL"]


def publish_orders(orders: list[dict]) -> None:
    for offset in range(0, len(orders), 10):
        batch = orders[offset:offset + 10]

        entries = [
            {
                "Id": str(index),
                "MessageBody": json.dumps(order),
                "MessageAttributes": {
                    "event_type": {
                        "DataType": "String",
                        "StringValue": "order.created",
                    }
                },
            }
            for index, order in enumerate(batch)
        ]

        try:
            response = sqs.send_message_batch(
                QueueUrl=QUEUE_URL,
                Entries=entries,
            )

        except (BotoCoreError, ClientError):
            logger.exception(
                "SQS batch request failed at offset=%s",
                offset,
            )
            raise

        failed = response.get("Failed", [])

        if failed:
            logger.error(
                "SQS batch contained failed entries: %s",
                failed,
            )
            raise RuntimeError(
                f"{len(failed)} messages failed to publish"
            )

        logger.info(
            "Published %s messages",
            len(response.get("Successful", [])),
        )
```

This example divides messages into groups of at most ten and checks the batch response.

For production systems, the producer should also:

- Preserve stable application event IDs across retries.
- Retry only failed entries when the response identifies them.
- Use bounded exponential backoff with jitter.
- Persist publication state when message delivery must survive process failure.
- Avoid logging sensitive message bodies.
- Record publication failures for reconciliation.

### Partial Batch Failure

A batch request can succeed at the API level while individual entries fail.

Example response:

```json
{
  "Successful": [
    {
      "Id": "0",
      "MessageId": "message-001"
    },
    {
      "Id": "1",
      "MessageId": "message-002"
    }
  ],
  "Failed": [
    {
      "Id": "2",
      "SenderFault": false,
      "Code": "ServiceUnavailable",
      "Message": "Temporary service failure"
    }
  ]
}
```

The producer should retry only the failed entry when it can safely identify it.

Do not blindly resend the entire batch after partial success. Doing so can produce duplicate messages.

For Standard queues, use application-level idempotency because duplicate delivery is possible. For FIFO queues, use appropriate deduplication identifiers, while retaining application-level protection for business operations.

## Consumer-Side Batch Receiving

Consumers can request up to ten messages in a single `ReceiveMessage` call.

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)
```

The response contains a `Messages` collection when messages are available.

The consumer should not assume that SQS always returns the requested number of messages.

For example:

- A request for ten messages may return ten.
- It may return three.
- It may return one.
- It may return no messages.

The returned message count depends on message availability and queue behavior.

### Consumer Batch Lifecycle

```mermaid
flowchart TD
    A[ReceiveMessage] --> B[Receive up to 10 messages]
    B --> C{Messages available?}
    C -->|No| A
    C -->|Yes| D[Process each message]
    D --> E[Classify individual results]
    E --> F[Delete successful messages]
    E --> G[Leave failed messages undeleted]
    F --> H[Continue polling]
    G --> H
    H --> A
```

Batch receiving reduces polling requests, but it does not automatically mean messages are processed concurrently.

The application controls how messages are processed after receiving them.

## Consumer-Side Batch Deletion

After successful processing, consumers can acknowledge multiple messages through `DeleteMessageBatch`.

Each entry requires the receipt handle returned by the receive operation.

```python
def delete_messages(sqs, queue_url: str, messages: list[dict]) -> None:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(messages)
    ]

    if not entries:
        return

    response = sqs.delete_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )

    failed = response.get("Failed", [])

    if failed:
        raise RuntimeError(
            f"Failed to delete {len(failed)} messages"
        )
```

Important considerations:

- Use the receipt handle from the current receive operation.
- Do not use the SQS message ID as a receipt handle.
- Inspect partial failures.
- Do not assume a failed deletion means business processing failed.
- If deletion fails, the message may become visible again and be redelivered.

A deletion failure after successful business processing is one reason idempotency is essential.

## Partial Failure Handling in Batch Consumers

Batch processing introduces an important reliability challenge: some messages may succeed while others fail.

Consider a batch containing five messages:

| Message | Processing result | Action |
|---|---|---|
| A | Success | Delete |
| B | Success | Delete |
| C | Database timeout | Retry |
| D | Invalid payload | Apply failure policy |
| E | Success | Delete |

The consumer must avoid treating the entire batch as successful or failed without considering individual message outcomes.

### Recommended Processing Pattern

```python
import json
import logging
import os

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")
QUEUE_URL = os.environ["ORDERS_QUEUE_URL"]


def process_order(payload: dict) -> None:
    order_id = payload.get("order_id")

    if not order_id:
        raise ValueError("Missing order_id")

    # Perform an idempotent business operation.


def consume_batch() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        VisibilityTimeout=120,
    )

    messages = response.get("Messages", [])

    successful = []

    for message in messages:
        try:
            payload = json.loads(message["Body"])

            if not isinstance(payload, dict):
                raise ValueError("Message body must be a JSON object")

            process_order(payload)
            successful.append(message)

        except (ValueError, json.JSONDecodeError):
            logger.exception(
                "Invalid message received: message_id=%s",
                message.get("MessageId"),
            )

        except Exception:
            logger.exception(
                "Message processing failed: message_id=%s",
                message.get("MessageId"),
            )

    if not successful:
        return

    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(successful)
    ]

    try:
        deletion = sqs.delete_message_batch(
            QueueUrl=QUEUE_URL,
            Entries=entries,
        )

        if deletion.get("Failed"):
            logger.error(
                "Some messages could not be deleted: %s",
                deletion["Failed"],
            )

    except (BotoCoreError, ClientError):
        logger.exception("Batch deletion request failed")
```

This implementation demonstrates per-message processing and batch acknowledgement. A production worker should additionally:

- Use explicit domain exceptions for permanent and transient failures.
- Avoid treating every `ValueError` as a permanently invalid message without validating the business context.
- Track processing outcomes per message.
- Implement durable idempotency.
- Monitor processing duration against visibility timeout.
- Handle graceful shutdown.
- Apply bounded concurrency.
- Record failed deletion entries for operational investigation.

Messages that are not deleted become visible again after their visibility timeout and may eventually move to the DLQ according to the redrive policy.

## Sequential vs Concurrent Batch Processing

Receiving messages in batches does not require processing them sequentially.

There are two common consumer strategies.

### Sequential Processing

Messages are processed one after another.

```python
for message in messages:
    process_message(message)
```

Advantages:

- Simple error handling.
- Predictable resource usage.
- Easier debugging.
- Useful for ordered or resource-intensive workflows.

Limitations:

- Lower throughput when processing is I/O-bound.
- One slow message delays subsequent messages in the batch.
- Can increase the time required to process all received messages.

### Concurrent Processing

Messages are processed independently using bounded concurrency.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed


def process_batch(messages: list[dict]) -> list[dict]:
    successful = []

    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = {
            executor.submit(process_message, message): message
            for message in messages
        }

        for future in as_completed(futures):
            message = futures[future]

            try:
                future.result()
                successful.append(message)

            except Exception:
                logger.exception(
                    "Message failed: message_id=%s",
                    message.get("MessageId"),
                )

    return successful
```

This pattern can improve throughput for I/O-bound workloads, such as API calls and database operations, provided the downstream systems can handle the concurrency.

Advantages:

- Better utilization of worker capacity.
- Improved throughput for independent I/O-bound tasks.
- Reduced impact of slow individual messages.

Limitations:

- More complex failure handling.
- Higher concurrent database and network usage.
- Requires careful control of resource limits.
- Can violate business ordering assumptions if messages are not independent.

For CPU-bound Python workloads, threads may not provide meaningful parallel execution of Python bytecode because of the Global Interpreter Lock. Consider process-based execution or external worker processes when CPU parallelism is required.

### Concurrency and Ordering

For Standard queues, consumers should assume messages can be delivered out of order.

For FIFO queues, ordering is maintained within a message group. However, concurrent processing of messages from the same group can violate application-level completion ordering if the consumer acknowledges or commits operations out of sequence.

Use bounded concurrency and preserve sequential processing within each message group when business ordering matters.

## Visibility Timeout and Batch Size

Batch size directly affects the amount of work a consumer can hold in flight.

Suppose a consumer receives ten messages and processes them sequentially. If each message takes 15 seconds, processing the complete batch can take approximately 150 seconds, excluding overhead.

A visibility timeout of 60 seconds would be insufficient for this processing pattern.

The visibility timeout must account for the time between receiving a message and successfully deleting it.

### Estimating Visibility Timeout

For sequential processing:

```text
Expected batch duration =
    Sum of individual message processing durations
    + acknowledgement overhead
```

For concurrent processing:

```text
Expected batch duration =
    Time required by the slowest concurrent task
    + scheduling and acknowledgement overhead
```

These are planning estimates, not guarantees. Production configuration should account for processing-time percentiles, dependency latency, network delays, and retries.

### Recommendations

- Start with a conservative batch size.
- Measure actual processing duration.
- Tune visibility timeout using observed latency distributions.
- Extend visibility for long-running processing when necessary.
- Avoid receiving more messages than the worker can process safely.
- Keep the maximum in-flight workload within downstream capacity.

The SQS visibility timeout has a maximum of 12 hours, measured from the original receive. Repeated extensions do not reset that overall limit.

## Batch Size and Throughput Optimization

Batch size is one of the primary controls for consumer efficiency.

A larger batch can reduce request overhead, but it also increases the amount of work held in flight.

| Batch size | Advantages | Limitations |
|---|---|---|
| 1 | Simple processing and failure isolation | Higher request overhead |
| 2–5 | Moderate batching with manageable workload | May not maximize throughput |
| 6–10 | Better request efficiency | Requires stronger failure and timeout handling |

These are operational starting points, not fixed performance guarantees.

### Throughput Considerations

A simplified model for consumer throughput is:

```text
Throughput =
    Concurrent workers
    × Messages processed per worker
    / Average processing duration
```

For batch-based processing:

```text
Messages per second =
    Messages processed per batch
    × Batches processed per second
```

Actual throughput also depends on:

- SQS request latency.
- Message availability.
- Consumer concurrency.
- Downstream API limits.
- Database connection capacity.
- Processing-time variance.
- Visibility timeout.
- Network and acknowledgement overhead.

Do not increase batch size or concurrency without measuring downstream resource consumption.

## Cost Optimization

Long polling and batching can reduce SQS request costs.

SQS billing is based on request units, with message payload size and API operation behavior affecting the number of units charged.

Important considerations:

- Long polling reduces unnecessary empty receive requests.
- Batch APIs can reduce request overhead.
- SQS batches contain at most ten entries.
- Large messages can consume multiple request units.
- Retries and duplicate deliveries increase request volume.
- KMS usage can introduce additional costs when using customer-managed encryption keys.
- CloudWatch monitoring and consumer compute also contribute to total system cost.

A cost optimization should not compromise reliability.

For example, increasing batch size can reduce API request overhead but increase processing duration and visibility-timeout risk. The correct configuration balances cost, latency, and failure recovery.

## Producer and Consumer Architecture

A typical production architecture combines producer batching, long polling, bounded consumer concurrency, and batch acknowledgement.

```mermaid
flowchart TD
    P[Backend API / Producer] --> B[Producer Batch Builder]
    B -->|SendMessageBatch| Q[SQS Queue]
    Q -->|Long Polling| C1[Consumer Worker 1]
    Q -->|Long Polling| C2[Consumer Worker 2]
    Q -->|Long Polling| C3[Consumer Worker N]

    C1 --> DB[(PostgreSQL)]
    C2 --> DB
    C3 --> DB

    C1 -->|DeleteMessageBatch| Q
    C2 -->|DeleteMessageBatch| Q
    C3 -->|DeleteMessageBatch| Q

    Q -->|Repeated failures| DLQ[Dead Letter Queue]
    DLQ --> M[Monitoring and Recovery]
```

### Recommended Design

For a backend service:

1. The API publishes events using `SendMessageBatch` where appropriate.
2. Producers preserve stable application event identifiers.
3. Consumers use long polling to reduce empty receive requests.
4. Consumers receive no more than ten messages per request.
5. Workers process messages using bounded concurrency.
6. Successful messages are acknowledged using `DeleteMessageBatch`.
7. Failed messages remain available for retry.
8. Repeated failures move to a configured DLQ.
9. Monitoring tracks queue depth, message age, processing latency, and failure rates.

For database-backed consumers, commit the business transaction before deleting the message. Use idempotency to handle duplicate delivery and ambiguous acknowledgement outcomes.

## Integrating with Django, FastAPI, and Celery

Long polling and batch processing are particularly useful for background workloads.

### Django and FastAPI

A web API should generally publish messages and return without waiting for downstream processing.

```text
Client
  |
  v
Django / FastAPI
  |
  v
SQS SendMessageBatch
  |
  v
SQS Queue
  |
  v
Background Consumer
  |
  v
Database / External Services
```

The API should not run an infinite SQS polling loop inside a request handler.

Run consumers as independent processes or containers.

### Celery

Celery supports multiple broker backends, but SQS-specific behavior depends on the Celery version and transport implementation.

When using Celery with SQS:

- Configure the SQS transport according to the supported Celery and Kombu versions.
- Understand how the transport handles polling and message acknowledgement.
- Configure visibility timeout in coordination with task execution duration.
- Use task idempotency.
- Monitor retries and queue depth.
- Avoid assuming that Celery's task batching behavior is equivalent to the native SQS batch APIs.

For applications requiring direct control over `ReceiveMessage`, `DeleteMessageBatch`, and partial batch failures, a dedicated Boto3 consumer may be more appropriate.

## Kubernetes and Containerized Consumers

In Kubernetes, consumers commonly run as Deployments with multiple replicas.

Long polling reduces unnecessary receive requests, while batch processing improves request efficiency.

Important deployment considerations:

- Configure graceful termination.
- Stop receiving new messages during shutdown.
- Allow in-flight messages to complete within the termination grace period.
- Avoid deleting messages whose business processing did not complete.
- Ensure visibility timeout covers the expected processing duration.
- Use resource requests and limits based on measured workload.
- Scale replicas based on queue depth, message age, and processing capacity.

A Kubernetes termination event can interrupt an active consumer. If the worker cannot finish before termination, messages should become visible again and be safely processed by another worker.

For autoscaling, use queue metrics through an appropriate metrics integration such as CloudWatch-based scaling or KEDA.

## Monitoring and Observability

Long polling and batching should be monitored at both the SQS and application levels.

### SQS Metrics

| Metric | What it indicates |
|---|---|
| `NumberOfMessagesSent` | Messages published |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages acknowledged through deletion |
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfEmptyReceives` | Receive requests that returned no messages |

These metrics are useful for understanding polling efficiency, backlog growth, and consumer behavior. SQS metrics are approximate and should not be treated as exact business accounting.

### Application Metrics

Instrument the consumer with:

- Messages received per batch.
- Average batch size.
- Batch processing duration.
- Per-message processing duration.
- Successful processing count.
- Failed processing count.
- Batch deletion failures.
- Empty receive rate.
- Retry count.
- Duplicate processing count.
- Downstream API latency.
- Database connection utilization.

### Important Operational Signals

| Signal | Possible interpretation |
|---|---|
| High empty receive rate | Polling configuration or workload volume may be inefficient |
| Consistently small batches | Low arrival rate or insufficient message availability |
| High in-flight message count | Processing backlog, slow workers, or excessive prefetch |
| Increasing oldest message age | Consumer capacity is insufficient or processing is failing |
| High receive-to-delete gap | Processing failures, duplicate delivery, or acknowledgement problems |
| High processing duration | Downstream dependency or application bottleneck |

A high receive count alone does not prove that messages are being processed successfully. Compare receive, delete, processing-success, and failure metrics.

## Security Considerations

Long polling and batching do not change the fundamental SQS security model.

Apply standard security controls:

- Use IAM roles rather than embedded AWS credentials.
- Grant only required SQS actions.
- Restrict queue access through queue policies.
- Encrypt messages using SSE-SQS or SSE-KMS according to requirements.
- Avoid logging sensitive message bodies.
- Protect receipt handles and message payloads in application logs.
- Use VPC endpoints when private connectivity is required.
- Monitor configuration changes and privileged redrive operations.

For a consumer that only reads and acknowledges messages, grant the required `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` permissions. Add other permissions only when the application requires them.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Using short polling for continuously running consumers | Default behavior is not reviewed | Enable long polling |
| Setting HTTP read timeout below 20 seconds | SQS wait time is confused with client timeout | Set read timeout above the polling duration |
| Assuming every receive returns ten messages | Maximum batch size is mistaken for guaranteed size | Handle partial and empty responses |
| Assuming batch APIs are atomic | One HTTP request is treated as one transaction | Inspect individual successful and failed entries |
| Retrying an entire partially successful producer batch | Failed entries are not inspected | Retry only identified failures |
| Deleting all messages after partial processing | Batch-level acknowledgement is used incorrectly | Acknowledge only successfully processed messages |
| Using an excessive batch size | Request efficiency is prioritized over processing time | Tune against visibility timeout and resource capacity |
| Processing messages concurrently without limits | Throughput is optimized without capacity planning | Use bounded concurrency |
| Ignoring receipt handles | Message IDs are incorrectly used for deletion | Use the receipt handle from the current receive |
| Assuming successful processing guarantees deletion | Acknowledgement failures are ignored | Use idempotency and monitor deletion outcomes |
| Increasing concurrency without checking database capacity | Consumer throughput is optimized in isolation | Coordinate with connection pools and downstream limits |
| Running polling loops inside HTTP handlers | Background work is mixed with request lifecycle | Run independent consumer processes |

## Production Configuration Checklist

### Long Polling

- [ ] Queue-level long polling is configured where appropriate.
- [ ] `WaitTimeSeconds` is between 1 and 20 seconds.
- [ ] HTTP read timeout exceeds the configured wait duration.
- [ ] Proxy and network idle timeouts support long-lived requests.
- [ ] Empty receive rates are monitored.

### Producer Batching

- [ ] Producer batches contain no more than ten entries.
- [ ] Each entry has a unique batch ID.
- [ ] Partial batch failures are inspected.
- [ ] Only failed entries are retried when safely identifiable.
- [ ] Application event IDs remain stable across retries.
- [ ] Publication failures are observable and recoverable.

### Consumer Batching

- [ ] Receive requests use an appropriate batch size.
- [ ] Consumers handle empty and partial responses.
- [ ] Successful messages are acknowledged individually or in batches.
- [ ] Partial deletion failures are handled.
- [ ] Receipt handles come from the current receive operation.
- [ ] Processing is idempotent.
- [ ] Concurrency is bounded by downstream capacity.

### Reliability and Operations

- [ ] Visibility timeout covers expected processing duration.
- [ ] Long-running jobs extend visibility when necessary.
- [ ] DLQ and redrive policies are configured.
- [ ] Queue depth and oldest message age are monitored.
- [ ] Processing latency and failure rates are measured.
- [ ] Graceful shutdown preserves uncompleted messages.
- [ ] Recovery procedures are tested.

## Key Takeaways

- Long polling reduces unnecessary SQS receive requests and is generally the preferred approach for continuously running consumers.
- Configure HTTP read timeouts above the SQS long-poll duration to prevent premature connection termination.
- SQS batch APIs support up to ten entries per request, but individual entries can succeed or fail independently.
- Tune batch size, concurrency, and visibility timeout together based on measured processing duration and downstream capacity.
- Use idempotent processing, per-message acknowledgement, and partial-failure handling to maintain reliability under retries and duplicate delivery.