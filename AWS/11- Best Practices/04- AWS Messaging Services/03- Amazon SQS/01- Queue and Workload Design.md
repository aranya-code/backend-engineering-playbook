# 01- Queue and Workload Design

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service that enables asynchronous communication between distributed applications and backend services.

SQS decouples message producers from consumers by introducing a durable queue between them. Producers submit messages without requiring consumers to be available immediately. Consumers retrieve messages independently and process them according to their available capacity.

SQS is commonly used for:

- Background job processing.
- Asynchronous API workflows.
- Microservice communication.
- Event-driven architectures.
- Workload buffering and traffic smoothing.
- Distributed task processing.
- Integration with SNS, Lambda, EventBridge, and other AWS services.

A well-designed SQS architecture requires more than creating a queue. Queue type, message structure, consumer concurrency, visibility timeout, retention, throughput, retry behavior, and downstream capacity must be considered together.

## SQS Architecture

The basic SQS architecture consists of three components:

- **Producer:** Creates and sends messages.
- **Queue:** Stores messages until consumers retrieve and delete them.
- **Consumer:** Retrieves messages and performs the required business operation.

```mermaid
flowchart LR
    A[Producer Service] -->|SendMessage| B[SQS Queue]
    B -->|ReceiveMessage| C[Consumer Worker]
    C -->|DeleteMessage| B
    C --> D[Business Processing]
```

Unlike synchronous HTTP communication, the producer does not wait for the consumer to complete processing.

### Message lifecycle

A typical SQS message lifecycle is:

1. A producer sends a message using `SendMessage`.
2. SQS stores the message in the queue.
3. A consumer retrieves the message using `ReceiveMessage`.
4. SQS makes the received message temporarily invisible to other consumers.
5. The consumer performs its business operation.
6. The consumer deletes the message using `DeleteMessage`.
7. If the consumer does not delete the message before the visibility timeout expires, the message becomes available for another receive attempt.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS Queue
    participant C as Consumer

    P->>Q: SendMessage
    Q-->>P: MessageId
    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    Note over Q,C: Message becomes temporarily invisible
    C->>C: Process business operation
    C->>Q: DeleteMessage
    Q-->>C: Message deleted
```

Receiving a message does not remove it from the queue. Deletion is a separate operation performed after successful processing.

This design supports recovery when consumers fail, but it also means duplicate processing must be handled correctly.

## Standard and FIFO Queues

SQS provides two queue types: Standard and FIFO.

The choice affects ordering, deduplication, throughput characteristics, and application design.

### Standard queues

Standard queues provide high scalability and throughput for workloads where strict message ordering is not required.

Characteristics:

- At-least-once message delivery.
- Best-effort message ordering.
- Potential duplicate delivery.
- High scalability.
- Suitable for independently processable tasks.

Use Standard queues when messages can be processed independently and the application can tolerate occasional duplicate or out-of-order processing.

Typical use cases:

- Sending email notifications.
- Image processing.
- Background report generation.
- Log processing.
- Independent API tasks.
- Asynchronous data synchronization.

### FIFO queues

FIFO queues preserve message ordering within a message group and provide deduplication capabilities.

Characteristics:

- Ordered processing within each message group.
- Message group-based parallelism.
- Deduplication within a bounded five-minute interval.
- Throughput depends on FIFO configuration and AWS quotas.

Use FIFO queues when message ordering is a business requirement.

Examples:

- Processing account balance changes sequentially.
- Applying ordered inventory updates.
- Processing state transitions for a specific entity.
- Maintaining ordered operations within a customer or account.

FIFO deduplication does not guarantee exactly-once execution of arbitrary business operations. A consumer can still perform an operation and fail before deleting the message.

### Standard versus FIFO comparison

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| Ordering | Best effort | Preserved within message groups |
| Delivery semantics | At least once | FIFO delivery with deduplication capabilities |
| Duplicate messages | Possible | Deduplication within the configured interval; consumer duplicates remain possible |
| Throughput | High scalability | Depends on FIFO throughput configuration and message groups |
| Message groups | Not supported | Required |
| Deduplication ID | Not supported | Supported |
| Typical workload | Independent background jobs | Ordered business operations |

### Queue naming

FIFO queue names must end with `.fifo`.

Examples:

```text
order-processing-queue
payment-notification-queue
inventory-updates.fifo
account-transactions.fifo
```

Use consistent naming conventions that identify the environment, application, workload, and queue type.

## Queue and Workload Design

Queue design should reflect the business responsibility and operational characteristics of the workload.

A queue represents a logical work boundary, not simply a place to store messages.

For example, an e-commerce platform may use separate queues for different responsibilities:

```mermaid
flowchart TD
    A[Order Service] --> B[Order Processing Queue]
    A --> C[Payment Queue]
    A --> D[Notification Queue]

    B --> E[Order Workers]
    C --> F[Payment Workers]
    D --> G[Notification Workers]

    E --> H[Order Database]
    F --> I[Payment Provider]
    G --> J[Email Provider]
```

Each queue can have independent:

- Consumer concurrency.
- Visibility timeout.
- Retention period.
- Dead-letter queue.
- Retry policy.
- Monitoring thresholds.
- IAM permissions.

### Separate queues by responsibility

Use separate queues when workloads have different:

- Processing requirements.
- Business ownership.
- Failure characteristics.
- Latency requirements.
- Throughput patterns.
- Scaling requirements.
- Security boundaries.

For example, payment processing and email notifications should generally not share a queue.

A payment operation may require strict idempotency, provider reconciliation, and controlled concurrency. An email notification may tolerate a different retry and processing strategy.

Combining these workloads creates unnecessary operational coupling.

### Shared queue versus separate queues

| Design | Behavior | Appropriate use |
|---|---|---|
| One queue with multiple workers | Workers compete for messages | Horizontal scaling of one logical workload |
| Separate queues for independent workloads | Each workload has its own message stream | Different business responsibilities |
| SNS with multiple SQS queues | Each subscribed queue receives its own copy | Independent consumers need the same event |

A shared queue is appropriate when multiple worker instances perform the same logical task.

It is not appropriate when every independent consumer must receive every message. Use SNS fan-out with separate SQS subscriptions for that requirement.

## Workload Capacity Planning

Queue capacity planning requires understanding message arrival rates and consumer processing capacity.

Let:

- \(\lambda\) = average incoming message rate.
- \(\mu\) = average processing rate per worker.
- \(N\) = number of active workers.

The approximate aggregate processing capacity is:

\[
C = N \times \mu
\]

For a stable backlog under sustained load:

\[
C > \lambda
\]

This is a simplified capacity model. Real workloads must account for processing-time variance, burst traffic, retries, downstream throttling, and worker availability.

### Example

Assume:

- Incoming rate: 100 messages per second.
- Average processing time: 0.2 seconds.
- Each worker processes one message at a time.

One worker can theoretically process:

\[
\mu = \frac{1}{0.2} = 5
\]

messages per second.

The approximate worker count required is:

\[
N = \frac{100}{5} = 20
\]

Twenty workers provide a theoretical processing capacity of 100 messages per second.

In production, this leaves no capacity for bursts, failures, or processing-time variation. Additional capacity and operational headroom are necessary.

### Backlog growth

When the arrival rate exceeds the processing rate:

\[
\lambda > C
\]

the queue backlog grows.

For example:

| Incoming rate | Processing capacity | Result |
|---:|---:|---|
| 50 msg/s | 100 msg/s | Backlog can decrease |
| 100 msg/s | 100 msg/s | No sustained spare capacity |
| 150 msg/s | 100 msg/s | Backlog grows by approximately 50 msg/s |

A queue absorbs temporary traffic spikes, but it does not eliminate a sustained capacity shortage.

### Queue depth and processing latency

Queue depth alone is insufficient for capacity planning.

Monitor:

- Approximate visible message count.
- Approximate in-flight message count.
- Approximate age of the oldest message.
- Message arrival rate.
- Message deletion rate.
- Consumer processing duration.
- Downstream dependency latency.

The age of the oldest message is particularly useful because it indicates how long work has been waiting.

A growing oldest-message age can reveal insufficient consumer capacity even when queue depth fluctuates.

## Message Design

SQS messages should represent well-defined units of work or business events.

A message should contain enough information for the consumer to perform its responsibility without depending on unnecessary synchronous calls to the producer.

### Recommended message structure

```json
{
  "event_id": "evt_01JABC123XYZ",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:30:00Z",
  "producer": "order-service",
  "correlation_id": "req_01JABC123",
  "data": {
    "order_id": "ord_12345",
    "customer_id": "cus_67890",
    "total_amount": 1499,
    "currency": "INR"
  }
}
```

Important fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable application-generated identifier for idempotency |
| `event_type` | Identifies the business event or task |
| `schema_version` | Supports controlled event contract evolution |
| `occurred_at` | Records the event creation time |
| `producer` | Identifies the originating service |
| `correlation_id` | Connects related operations across services |
| `data` | Contains business-specific information |

Avoid sending complete database records or ORM model representations. Messages should expose stable application contracts rather than internal storage structures.

### Message size

The maximum SQS message size is 1 MiB (1,048,576 bytes).

Large messages increase:

- Network transfer time.
- Serialization and deserialization cost.
- Memory consumption.
- Processing latency.
- Storage and request costs.

For large documents, images, or data exports, store the payload in Amazon S3 and publish a reference.

Example:

```json
{
  "event_id": "evt_01JABC123XYZ",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "data": {
    "bucket": "application-documents",
    "object_key": "documents/2026/11/document-123.pdf",
    "content_type": "application/pdf"
  }
}
```

The consumer retrieves the object using an authorized IAM role.

Do not publish long-lived public S3 URLs or expose credentials in queue messages.

### Message attributes

SQS message attributes provide additional structured metadata.

Typical uses include:

- Event type.
- Source service.
- Tenant identifier.
- Environment.
- Processing category.

Example using Boto3:

```python
import json
import boto3

sqs = boto3.client("sqs")

response = sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue",
    MessageBody=json.dumps({
        "event_id": "evt_12345",
        "event_type": "order.created",
        "data": {
            "order_id": "ord_12345"
        }
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created"
        },
        "producer": {
            "DataType": "String",
            "StringValue": "order-service"
        }
    }
)

print(response["MessageId"])
```

Message attributes are useful for metadata-based processing, but the application payload should remain self-describing.

## Message Retention and Queue Lifecycle

SQS retains messages until they are deleted or their retention period expires.

The configurable message retention period ranges from:

- Minimum: 1 minute.
- Maximum: 14 days.
- Default: 4 days.

Retention should reflect the business recovery requirements.

| Workload | Retention consideration |
|---|---|
| Short-lived notifications | Relatively short retention may be sufficient |
| Background document processing | Retain long enough to recover from temporary outages |
| Financial processing | Align retention with operational recovery and audit requirements |
| Data synchronization | Consider replay and reconciliation requirements |

Retention is not a substitute for long-term event storage.

If historical replay is required beyond SQS retention, archive events in a durable storage system such as Amazon S3.

### Queue deletion and recreation

Deleting a queue permanently removes its messages and queue configuration.

Queue deletion should be treated as a destructive infrastructure operation.

Production controls should include:

- Terraform lifecycle protection where appropriate.
- Deployment review.
- Queue inventory and ownership documentation.
- Backup or archival requirements.
- Explicit recovery procedures.

## Long Polling and Consumer Efficiency

SQS supports short polling and long polling.

Short polling may return immediately without waiting for messages to become available across the distributed queue.

Long polling waits for messages to arrive, up to the configured wait time.

Long polling supports wait times from 1 to 20 seconds.

It reduces unnecessary empty receive requests and is generally recommended for worker applications.

Example:

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20
)
```

The maximum number of messages returned by one `ReceiveMessage` request is 10.

Long polling does not guarantee that every request returns the requested number of messages. Consumers must handle empty and partially filled responses.

For HTTP clients, configure the read timeout to exceed the long-poll wait time.

## Python Producer and Consumer Integration

Boto3 provides the AWS SDK interface for sending, receiving, and deleting SQS messages.

### Producer implementation

```python
import json
import logging
import os
from uuid import uuid4

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

sqs = boto3.client(
    "sqs",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 4
        }
    )
)

QUEUE_URL = os.environ["ORDER_QUEUE_URL"]


def publish_order(order_id: str, customer_id: str) -> str:
    event = {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "data": {
            "order_id": order_id,
            "customer_id": customer_id
        }
    }

    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(event)
    )

    logger.info(
        "Order event published",
        extra={
            "event_id": event["event_id"],
            "message_id": response["MessageId"]
        }
    )

    return response["MessageId"]
```

Production considerations:

- Load queue URLs from environment-specific configuration.
- Use IAM roles rather than static AWS credentials.
- Generate stable application event IDs before publishing.
- Validate payloads before sending.
- Configure bounded retries and network timeouts.
- Use a transactional outbox when database state and message publication must remain consistent.

### Consumer implementation

```python
import json
import logging
import os
import signal
import time

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs")
QUEUE_URL = os.environ["ORDER_QUEUE_URL"]

shutdown_requested = False


def request_shutdown(signum, frame):
    global shutdown_requested
    shutdown_requested = True


signal.signal(signal.SIGTERM, request_shutdown)
signal.signal(signal.SIGINT, request_shutdown)


def process_order(event: dict) -> None:
    if event.get("event_type") != "order.created":
        raise ValueError("Unsupported event type")

    data = event["data"]

    logger.info(
        "Processing order",
        extra={
            "event_id": event["event_id"],
            "order_id": data["order_id"]
        }
    )

    # Execute the durable, idempotent business operation here.


def run_worker():
    while not shutdown_requested:
        response = sqs.receive_message(
            QueueUrl=QUEUE_URL,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20,
            VisibilityTimeout=60
        )

        for message in response.get("Messages", []):
            if shutdown_requested:
                break

            receipt_handle = message["ReceiptHandle"]

            try:
                event = json.loads(message["Body"])
                process_order(event)

                sqs.delete_message(
                    QueueUrl=QUEUE_URL,
                    ReceiptHandle=receipt_handle
                )

            except Exception:
                logger.exception(
                    "Message processing failed",
                    extra={
                        "message_id": message["MessageId"]
                    }
                )

        if shutdown_requested:
            break


if __name__ == "__main__":
    run_worker()
```

This example demonstrates the polling and deletion lifecycle. A production consumer must also implement durable idempotency, error classification, controlled concurrency, visibility-timeout management, and DLQ recovery.

For long-running processing, periodically extend the visibility timeout when appropriate. The maximum visibility period is 12 hours from the original receive operation.

A graceful shutdown should stop accepting new work and allow active processing to finish within the application's termination window. If processing cannot finish safely, do not delete the message.

## SNS and SQS Fan-Out Architecture

SQS supports direct producer-to-queue communication, but it is also commonly used as the subscriber endpoint for SNS.

Use SNS when multiple independent consumers need the same event.

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Order Topic]

    B --> C[SQS Inventory Queue]
    B --> D[SQS Payment Queue]
    B --> E[SQS Analytics Queue]

    C --> F[Inventory Workers]
    D --> G[Payment Workers]
    E --> H[Analytics Workers]
```

Advantages:

- Independent message copies.
- Independent consumer scaling.
- Separate retry and DLQ configurations.
- Failure isolation.
- Easier onboarding of new consumers.

For Standard SNS topics, subscriptions to Standard SQS queues are the typical fan-out pattern. For FIFO workflows, use compatible FIFO topic and FIFO queue configurations where supported.

## FIFO Message Design

FIFO queues require a message group ID and support deduplication identifiers.

### Message group ID

The message group ID defines the ordering boundary.

Messages with the same group ID are processed in order. Different message groups can be processed concurrently.

For example, an account transaction workload can use the account ID as its message group ID.

```python
sqs.send_message(
    QueueUrl=FIFO_QUEUE_URL,
    MessageBody=json.dumps(event),
    MessageGroupId="account-12345",
    MessageDeduplicationId=event["event_id"]
)
```

This preserves the required ordering within an account while allowing different accounts to be processed independently.

Avoid using one global message group ID unless the entire workload genuinely requires a single ordered processing stream. A single group can become a throughput bottleneck.

### Deduplication strategies

FIFO queues support:

- Content-based deduplication.
- Explicit message deduplication IDs.

Content-based deduplication derives a deduplication identifier from the message body. It does not include message attributes in the hash.

Explicit deduplication IDs are generally preferable when the application already has a stable event identifier.

The deduplication interval is five minutes. It is not a substitute for durable consumer idempotency.

## Scalability and Consumer Concurrency

SQS allows producers and consumers to operate independently, but consumer scaling must respect downstream capacity.

For example, increasing the number of workers may improve throughput until PostgreSQL connection limits or an external provider's rate limit becomes the bottleneck.

### Scaling architecture

```mermaid
flowchart TD
    A[SQS Queue] --> B[Worker Pool]
    B --> C[Worker 1]
    B --> D[Worker 2]
    B --> E[Worker N]

    C --> F[Database]
    D --> F
    E --> F
```

Use bounded concurrency to prevent resource exhaustion.

Consider:

- Database connection pool limits.
- External API rate limits.
- CPU and memory consumption.
- Average processing duration.
- Message arrival rate.
- Visibility timeout.
- Retry behavior.
- Worker startup and shutdown time.

### Kubernetes and containerized consumers

SQS consumers can run as independent Docker containers deployed through Kubernetes.

Possible scaling mechanisms include:

- Fixed replica counts for predictable workloads.
- Horizontal Pod Autoscaler using custom metrics.
- KEDA with an SQS queue-length scaler.
- Scheduled scaling for predictable traffic patterns.

Scaling should account for both queue backlog and the maximum safe concurrency of downstream systems.

Avoid scaling exclusively on visible message count if messages are frequently in flight or processing times vary significantly.

## Security and Access Management

SQS security should be designed around least-privilege access.

### IAM permissions

A producer generally needs:

- `sqs:SendMessage`

A consumer generally needs:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:ChangeMessageVisibility`
- `sqs:GetQueueAttributes`

Grant only the actions required by the application.

Example producer policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue"
    }
  ]
}
```

Example consumer policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue"
    }
  ]
}
```

### Additional security controls

- Enable server-side encryption according to data protection requirements.
- Use AWS-managed or customer-managed KMS keys as appropriate.
- Restrict queue resource policies.
- Use VPC endpoints when private network access is required.
- Audit queue policy and permission changes.
- Avoid placing secrets or unnecessary personal information in messages.
- Restrict DLQ access because failed messages may contain sensitive business data.

For encrypted queues using customer-managed KMS keys, ensure the relevant producer, consumer, and AWS service principals have the required key permissions.

## Monitoring and Operational Metrics

SQS exposes CloudWatch metrics that help identify queue and consumer problems.

| Metric | Meaning | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate number of available messages | Detect backlog growth |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of in-flight messages | Understand active processing |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages | Monitor intentional delivery delays |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Detect processing delays |
| `NumberOfMessagesSent` | Messages sent to the queue | Understand producer activity |
| `NumberOfMessagesReceived` | Messages received by consumers | Understand consumer activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Track successful completion signals |
| `NumberOfEmptyReceives` | Receive requests that returned no messages | Identify polling inefficiency |

These metrics are approximate and should not be treated as an exact transactional count.

### Recommended alarms

Configure CloudWatch alarms for:

- Sustained growth in visible messages.
- Increasing oldest-message age.
- Unexpected in-flight message growth.
- DLQ message count greater than zero.
- Consumer processing failures.
- Unusual producer or consumer activity.

Use application-level metrics for:

- Successful business operations.
- Duplicate-event detection.
- Processing latency percentiles.
- Retry counts.
- Permanent processing failures.
- Downstream dependency failures.

SQS metrics alone cannot establish whether a business operation completed correctly.

## Cost Considerations

SQS pricing is primarily influenced by API request volume, payload size, and applicable delivery features.

A request can involve multiple API calls:

- `SendMessage`
- `ReceiveMessage`
- `DeleteMessage`
- Visibility timeout changes
- Batch operations

Long polling can reduce unnecessary empty receive requests.

Batch APIs can reduce request overhead by sending, receiving, or deleting up to 10 messages per request.

Cost optimization practices:

- Enable long polling.
- Use batch operations where appropriate.
- Avoid unnecessarily frequent polling.
- Keep message payloads reasonably small.
- Use suitable retention periods.
- Avoid excessive visibility-timeout updates.
- Monitor request volume and DLQ growth.
- Evaluate the cost of KMS requests and other integrated services.

Batch APIs are not atomic. Inspect individual successful and failed entries when using batch operations.

## High Availability and Disaster Recovery

SQS is a managed regional service designed for durable queueing, but application-level recovery still requires deliberate planning.

Consider:

- Regional architecture and service dependencies.
- Queue configuration reproducibility through IaC.
- Message retention relative to outage recovery objectives.
- DLQ inspection and redrive procedures.
- Durable event archival where long-term replay is required.
- Cross-Region recovery requirements.
- Consumer idempotency during replay.
- Recovery of publisher outbox records.

SQS queue contents should not be treated as a permanent event archive.

For workloads requiring cross-Region recovery, define how messages and queue configuration are replicated or reconstructed. Cross-Region recovery is an architectural responsibility and should not be assumed to happen automatically.

## Common Queue Design Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Using one queue for unrelated workloads | Creates operational and scaling coupling | Separate queues by responsibility |
| Expecting SQS to broadcast messages | Consumers compete for messages | Use SNS fan-out with independent queues |
| Ignoring duplicate delivery | Repeated business operations | Implement durable idempotency |
| Using FIFO without a real ordering requirement | Adds complexity and throughput constraints | Choose Standard when ordering is unnecessary |
| Using one FIFO message group for all traffic | Limits parallelism | Choose a meaningful grouping key |
| Setting retention too low | Messages may expire during outages | Align retention with recovery requirements |
| Setting visibility timeout too short | Messages can be processed concurrently | Tune using actual processing duration |
| Setting visibility timeout excessively high | Delays recovery after worker failures | Use appropriate timeouts and heartbeat extensions |
| Increasing workers without downstream capacity checks | Can overload databases and APIs | Apply bounded concurrency |
| Publishing oversized payloads | Increases transfer and processing overhead | Store large objects in S3 |
| Ignoring queue age | Backlog delays remain undetected | Monitor oldest-message age |
| Treating SQS as a permanent event store | Historical messages eventually expire | Archive events separately when required |

## Production Readiness Checklist

### Queue architecture

- [ ] Queue type matches ordering and throughput requirements.
- [ ] Queues are separated by independent workload responsibilities.
- [ ] Queue names follow a consistent convention.
- [ ] Message retention matches recovery requirements.
- [ ] Message payloads use documented contracts.
- [ ] Large payloads use external object storage where appropriate.

### Producer

- [ ] Producer uses IAM roles and least-privilege permissions.
- [ ] Message serialization and schema validation are implemented.
- [ ] Application event IDs are stable.
- [ ] SDK timeouts and retries are configured.
- [ ] Critical database-to-queue publishing uses a transactional outbox.
- [ ] Producer failures are logged and monitored.

### Consumer

- [ ] Consumer uses long polling where appropriate.
- [ ] Visibility timeout reflects processing duration.
- [ ] Messages are deleted only after durable processing.
- [ ] Duplicate processing is handled safely.
- [ ] Worker concurrency is bounded.
- [ ] Graceful shutdown behavior is implemented.
- [ ] Retry and DLQ handling are configured.
- [ ] Downstream dependencies have appropriate rate limits.

### Operations and security

- [ ] Queue policies restrict unauthorized access.
- [ ] Encryption requirements are implemented.
- [ ] CloudWatch metrics and alarms are configured.
- [ ] DLQ growth is monitored.
- [ ] Queue backlog and oldest-message age are monitored.
- [ ] Recovery and redrive procedures are documented.
- [ ] Infrastructure is managed through Terraform, CDK, or CloudFormation.
- [ ] Disaster recovery requirements are defined and tested.

## Key Takeaways

- SQS decouples producers from consumers and provides durable asynchronous message processing.
- Choose Standard queues for highly scalable workloads without strict ordering requirements and FIFO queues when ordering within message groups is essential.
- Design queues around independent workload responsibilities, processing requirements, and failure boundaries.
- Capacity planning must consider message arrival rate, consumer processing capacity, downstream limits, visibility timeout, and backlog age.
- Production SQS systems require idempotent consumers, controlled concurrency, appropriate retention, DLQ recovery, least-privilege security, and operational monitoring.