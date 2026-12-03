# 07- Architecture Scenario Questions

## Overview

Amazon Simple Queue Service (SQS) is commonly used as the messaging backbone of distributed backend systems. It decouples services, absorbs traffic spikes, supports asynchronous processing, and allows independent scaling of producers and consumers.

In architecture interviews, the important question is not simply how to create an SQS queue. It is how to design a reliable system around it.

A production SQS architecture must account for:

- Message delivery guarantees and duplicate processing.
- Consumer failures and retry strategies.
- Visibility timeout and message retention.
- Standard versus FIFO queue selection.
- Throughput and consumer concurrency.
- Database consistency and transactional event publishing.
- Dead-letter queues and controlled recovery.
- Monitoring, security, and disaster recovery.
- Cost and operational complexity.

The scenarios in this document focus on realistic backend engineering problems involving Python, FastAPI, Django, PostgreSQL, Redis, Docker, Kubernetes, and AWS services.

## Core Architecture Decisions

Before designing an SQS-based system, establish the following requirements.

| Requirement | Architectural consideration |
|---|---|
| Message ordering | Standard or FIFO queue |
| Delivery guarantee | At-least-once processing for Standard queues; FIFO deduplication and ordering capabilities |
| Duplicate handling | Idempotent consumers |
| Processing duration | Visibility timeout and heartbeat strategy |
| Failure recovery | Retry policy and DLQ |
| High throughput | Consumer concurrency and batch processing |
| Traffic spikes | Queue buffering and controlled scaling |
| Data consistency | Transactional outbox pattern |
| Security | IAM, queue policies, encryption, and private networking |
| Observability | CloudWatch, structured logs, and distributed tracing |

### Standard vs FIFO architectural selection

| Characteristic | Standard queue | FIFO queue |
|---|---|---|
| Ordering | Best-effort ordering | Ordering within a message group |
| Delivery | At least once | Exactly-once processing features through deduplication, but consumers must still handle retries safely |
| Throughput | High and scalable | Higher throughput with batching and multiple message groups; subject to service quotas |
| Deduplication | Application-managed | Content-based or explicit deduplication |
| Parallel processing | High | Parallel across message groups |
| Typical use case | Notifications, background jobs, event processing | Ordered transactions, sequential workflows |

FIFO deduplication does not guarantee that business logic executes exactly once. A consumer can complete a database operation and fail before deleting the message. The message can then be delivered again.

Idempotency remains necessary for both queue types.

## Scenario: Designing an Order Processing System

### Problem statement

An e-commerce application receives thousands of order requests per minute.

The existing architecture processes every operation synchronously:

1. Client submits an order.
2. API validates the request.
3. API stores the order.
4. API reserves inventory.
5. API initiates payment.
6. API sends confirmation email.

During traffic spikes, API response times increase and downstream services become overloaded.

Design an architecture using SQS.

### Requirements

- Return API responses quickly.
- Process orders asynchronously.
- Prevent duplicate order creation.
- Handle downstream service failures.
- Scale consumers independently.
- Preserve order processing state.
- Support operational recovery.

### Proposed architecture

<AsyncImage query="AWS SQS asynchronous ecommerce order processing architecture API Gateway ECS Lambda PostgreSQL inventory payment notification architecture diagram" aspectRatio="16:9" width="100%" />

```mermaid
flowchart TD
    A[Client] --> B[FastAPI Order Service]
    B --> C[PostgreSQL]
    B --> D[Order Events Queue]
    D --> E[Order Consumer]
    E --> F[Inventory Service]
    E --> G[Payment Service]
    E --> H[Notification Queue]
    H --> I[Notification Consumer]
    I --> J[Email Provider]
    D --> K[Order DLQ]
    H --> L[Notification DLQ]
    E --> M[CloudWatch]
```

### Processing flow

1. The client submits an order.
2. FastAPI validates the request.
3. The service persists the order with a `PENDING` status.
4. An order event is published to SQS.
5. A consumer receives the event.
6. The consumer reserves inventory.
7. The consumer initiates payment.
8. The order status is updated.
9. A notification event is published.
10. The notification consumer sends the confirmation.

The API can return HTTP `202 Accepted` when the request has been accepted for asynchronous processing.

The API should not return a successful order-completion response until the business workflow has actually completed.

### Example API response

```json
{
  "order_id": "ORD-1001",
  "status": "PENDING",
  "message": "Order accepted for processing"
}
```

### Database model

A simplified PostgreSQL order table:

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Possible order states:

```text
PENDING
  |
  v
PROCESSING
  |
  +------> CONFIRMED
  |
  +------> FAILED
  |
  +------> PAYMENT_PENDING
```

### Important architectural decisions

**Why use SQS?**

The API no longer needs to wait for inventory, payment, and notification operations to finish.

SQS provides buffering between the order service and downstream workers.

**What happens if payment fails?**

The order should transition to an appropriate business state, such as `PAYMENT_FAILED`. Transient technical failures may be retried, while permanent business failures should be handled explicitly.

**What happens if the consumer crashes?**

The message becomes visible again after its visibility timeout expires, allowing another consumer to retry processing.

**Should all operations happen in one consumer?**

Not necessarily. Separate services and queues can isolate inventory, payment, and notification workloads. A workflow orchestrator or explicit state machine may be appropriate when the process requires complex compensation and long-running coordination.

## Scenario: Preventing Duplicate Message Processing

### Problem statement

An SQS consumer processes payment events.

A message is received and the consumer successfully charges the customer. However, the consumer crashes before calling `DeleteMessage`.

After the visibility timeout expires, SQS delivers the message again.

The customer is charged twice.

### Why does this happen?

SQS Standard queues provide at-least-once delivery.

A message can be delivered more than once, including when:

- A consumer fails after processing but before deleting.
- A network failure occurs during message deletion.
- Multiple delivery attempts happen due to distributed system behavior.
- Visibility timeout expires while processing is still running.

SQS cannot determine whether an external business operation completed successfully.

### Solution: Idempotent consumer

An idempotent consumer produces the same business outcome when the same event is processed multiple times.

Use a stable event identifier and persist processing state.

### Database design

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The event identifier is unique, preventing multiple successful processing records for the same event.

### Python implementation

```python
import json
import logging

import boto3
import psycopg

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/payment-events"


def process_payment_event(
    connection: psycopg.Connection,
    event: dict
) -> None:
    with connection.transaction():
        with connection.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (event_id)
                VALUES (%s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event["event_id"],)
            )

            inserted = cursor.fetchone()

            if inserted is None:
                logger.info(
                    "Duplicate event ignored",
                    extra={"event_id": event["event_id"]}
                )
                return

            cursor.execute(
                """
                UPDATE payments
                SET status = 'COMPLETED'
                WHERE payment_id = %s
                """,
                (event["payment_id"],)
            )


def consume_message(connection: psycopg.Connection) -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=1,
        WaitTimeSeconds=20
    )

    for message in response.get("Messages", []):
        try:
            event = json.loads(message["Body"])

            process_payment_event(connection, event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"]
            )

        except Exception:
            logger.exception(
                "Payment event processing failed",
                extra={"message_id": message["MessageId"]}
            )
```

This example demonstrates database-level deduplication, but production payment processing also requires careful transaction boundaries and provider-level idempotency.

If the payment provider is external, pass a stable idempotency key to its API. A PostgreSQL transaction cannot atomically commit an external payment and a local database update.

### Important implementation detail

The deduplication record and business database changes must be committed in the same database transaction.

Otherwise, the following failure can occur:

1. Event is marked processed.
2. Application crashes before updating payment.
3. Message is delivered again.
4. Consumer sees the deduplication record.
5. Consumer skips the event.
6. Payment remains incomplete.

For external operations, use a durable processing state machine and provider idempotency keys.

### Interview takeaway

SQS message deletion is not an exactly-once business transaction.

Use idempotency at the application and database layers.

## Scenario: Database Transaction Succeeds but SQS Publishing Fails

### Problem statement

A Django application creates an order in PostgreSQL and then publishes an event to SQS.

```python
order = Order.objects.create(
    customer_id=customer_id,
    status="PENDING"
)

sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody=json.dumps({
        "order_id": str(order.id)
    })
)
```

Consider this failure:

1. PostgreSQL successfully commits the order.
2. SQS publishing fails due to a network timeout.
3. The order exists in the database.
4. No event reaches the consumer.

The system now contains an order that may never be processed.

### Why does this happen?

PostgreSQL and SQS are separate distributed systems.

A normal database transaction cannot atomically commit a PostgreSQL update and an SQS message publication.

This is a dual-write problem.

### Solution: Transactional outbox pattern

The transactional outbox pattern stores the business change and an event record in the same database transaction.

A separate publisher reads pending outbox records and sends them to SQS.

### Architecture

```mermaid
flowchart TD
    A[API Request] --> B[Database Transaction]
    B --> C[Orders Table]
    B --> D[Outbox Table]
    D --> E[Outbox Publisher]
    E --> F[SQS Queue]
    F --> G[Consumer]
    G --> H[Downstream Processing]
    E --> I[Mark Outbox Event Published]
```

### Database schema

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

### Django transaction

```python
import uuid

from django.db import transaction


@transaction.atomic
def create_order(customer_id, total_amount):
    order = Order.objects.create(
        customer_id=customer_id,
        total_amount=total_amount,
        status="PENDING"
    )

    OutboxEvent.objects.create(
        id=uuid.uuid4(),
        aggregate_id=order.id,
        event_type="order.created",
        payload={
            "order_id": str(order.id),
            "customer_id": str(customer_id),
            "total_amount": str(total_amount)
        }
    )

    return order
```

Both database records are committed together.

### Outbox publisher

A publisher periodically reads pending events and sends them to SQS.

```python
import json
import boto3

from django.db import transaction
from django.utils import timezone

sqs = boto3.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"


def publish_pending_events(batch_size: int = 50) -> None:
    with transaction.atomic():
        events = list(
            OutboxEvent.objects
            .select_for_update(skip_locked=True)
            .filter(status="PENDING")
            .order_by("created_at")[:batch_size]
        )

        for event in events:
            sqs.send_message(
                QueueUrl=QUEUE_URL,
                MessageBody=json.dumps({
                    "event_id": str(event.id),
                    "event_type": event.event_type,
                    "aggregate_id": str(event.aggregate_id),
                    "payload": event.payload
                })
            )

            event.status = "PUBLISHED"
            event.published_at = timezone.now()
            event.save(update_fields=["status", "published_at"])
```

The example illustrates the basic pattern but should not be used as-is for a high-throughput production publisher.

Holding a database transaction open during network calls can create lock contention and long-running transactions.

A production implementation should:

1. Claim events using a short database transaction.
2. Assign a lease or publishing status.
3. Commit the claim.
4. Publish outside the database transaction.
5. Mark successfully published events.
6. Recover expired claims after publisher crashes.
7. Use stable event IDs for consumer deduplication.

A publisher can still crash after sending the SQS message but before marking the outbox event as published. The event may therefore be sent again. Consumers must remain idempotent.

### When should you use the outbox pattern?

Use it when losing an event after committing a business transaction is unacceptable.

Examples include:

- Order creation.
- Payment state changes.
- Inventory reservations.
- Account creation.
- Financial transaction events.
- Workflow initiation.

## Scenario: Processing Messages in the Correct Order

### Problem statement

An order system publishes these events:

```text
OrderCreated
PaymentCompleted
OrderShipped
OrderDelivered
```

Consumers must process events in the correct order for each order.

A Standard queue may deliver messages out of order.

### Solution: FIFO queue

Use an SQS FIFO queue when ordering is a business requirement.

Configure a `MessageGroupId` representing the ordering boundary.

For an order workflow:

```text
MessageGroupId = order_id
```

Messages within the same message group are processed in order.

Different message groups can be processed concurrently.

### Architecture

```mermaid
flowchart TD
    A[Order Service] --> B[SQS FIFO Queue]
    B --> C[Consumer Group]
    C --> D[Order 1001]
    C --> E[Order 1002]
    C --> F[Order 1003]
    D --> G[Sequential Processing]
    E --> H[Sequential Processing]
    F --> I[Sequential Processing]
```

### Python producer

```python
import json
import boto3
import uuid

sqs = boto3.client("sqs")

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders.fifo"
)


def publish_order_event(order_id: str, event_type: str) -> dict:
    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps({
            "order_id": order_id,
            "event_type": event_type
        }),
        MessageGroupId=order_id,
        MessageDeduplicationId=str(uuid.uuid4())
    )

    return response
```

The example uses an explicit deduplication ID. In a production system, derive it from a stable event identifier so retries of the same logical event use the same deduplication ID.

### Message group considerations

- Messages in one group are ordered.
- Different groups can be processed concurrently.
- A single busy group can become a throughput bottleneck.
- A consumer failure can delay later messages in the same group.
- Group identifiers should represent the smallest business boundary requiring ordering.

### Common mistake

Using the same `MessageGroupId` for every message serializes processing across the entire queue.

For example:

```text
MessageGroupId = "orders"
```

This can unnecessarily restrict concurrency.

Prefer:

```text
MessageGroupId = order_id
```

when each order requires independent sequential processing.

## Scenario: Handling Long-Running SQS Message Processing

### Problem statement

A consumer processes documents stored in Amazon S3.

Processing includes:

1. Downloading the document.
2. Extracting text.
3. Performing OCR.
4. Validating extracted data.
5. Saving results to PostgreSQL.

The processing duration varies from 30 seconds to 15 minutes.

The queue visibility timeout is configured to 60 seconds.

Some messages become visible again while the original consumer is still processing them.

Multiple workers may process the same document simultaneously.

### Root cause

SQS visibility timeout temporarily hides a received message.

It does not lock the message permanently.

When the visibility timeout expires, the message becomes available again unless it has been deleted.

### Solution: Visibility timeout management

There are two main approaches:

- Configure a visibility timeout that accommodates expected processing duration.
- Extend visibility timeout dynamically using `ChangeMessageVisibility`.

For variable-duration workloads, a heartbeat mechanism is often appropriate.

### Processing flow

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as SQS
    participant P as Processing Service
    W->>S: ReceiveMessage
    S-->>W: Message + ReceiptHandle
    W->>P: Start document processing
    loop While processing
        W->>S: ChangeMessageVisibility
        S-->>W: Visibility extended
    end
    P-->>W: Processing completed
    W->>S: DeleteMessage
    S-->>W: Message deleted
```

### Python implementation

```python
import boto3
import threading
import time

sqs = boto3.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/documents-queue"

VISIBILITY_TIMEOUT = 300
HEARTBEAT_INTERVAL = 120


def extend_visibility(
    receipt_handle: str,
    stop_event: threading.Event
) -> None:
    while not stop_event.wait(HEARTBEAT_INTERVAL):
        sqs.change_message_visibility(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=receipt_handle,
            VisibilityTimeout=VISIBILITY_TIMEOUT
        )


def process_document(message: dict) -> None:
    stop_event = threading.Event()

    heartbeat = threading.Thread(
        target=extend_visibility,
        args=(message["ReceiptHandle"], stop_event),
        daemon=True
    )

    heartbeat.start()

    try:
        document_id = message["Body"]

        # Execute document processing.
        print(f"Processing document: {document_id}")

        sqs.delete_message(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=message["ReceiptHandle"]
        )

    finally:
        stop_event.set()
        heartbeat.join(timeout=5)
```

This is a simplified heartbeat example. Production code should also handle heartbeat API failures, cancellation, worker shutdown, and processing deadlines.

### Important constraints

- SQS visibility timeout has a maximum of 12 hours from the initial receive operation.
- Extending visibility does not make processing exactly once.
- A heartbeat failure can cause duplicate delivery.
- Use idempotent processing.
- Configure a suitable processing deadline.
- Delete only after durable processing succeeds.
- Do not let a worker continue indefinitely after losing ownership of the processing attempt.

For very long-running jobs, consider storing job state in a database and using SQS only to trigger work.

## Scenario: Handling Poison Messages

### Problem statement

A consumer receives a message containing an invalid JSON payload.

Every processing attempt fails.

The message repeatedly becomes visible and is received again.

It consumes worker capacity and may interfere with healthy messages.

### Solution: Dead-letter queue

Configure a DLQ and a redrive policy on the source queue.

After the configured maximum receive count is exceeded, SQS moves the message to the DLQ.

### Architecture

```mermaid
flowchart TD
    A[Producer] --> B[Source Queue]
    B --> C[Consumer]
    C --> D{Processing Successful?}
    D -->|Yes| E[Delete Message]
    D -->|No| F[Message Becomes Visible]
    F --> B
    B --> G{Receive Count Exceeded?}
    G -->|No| C
    G -->|Yes| H[Dead-Letter Queue]
    H --> I[Investigation and Recovery]
```

### Example queue configuration

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
  }'
```

### Failure classification

Not every failure should be handled identically.

| Failure | Recommended handling |
|---|---|
| Temporary database outage | Retry with controlled backoff |
| Downstream API timeout | Retry according to dependency policy |
| Invalid JSON | Send to DLQ after configured attempts or reject through a controlled failure path |
| Unsupported schema version | Investigate compatibility and route for remediation |
| Business validation failure | Persist business failure state; avoid endless retries |
| Authentication failure | Fix configuration or credentials before redriving |

### DLQ recovery procedure

1. Identify the affected message type.
2. Inspect sanitized payload and metadata.
3. Correlate with application logs and traces.
4. Determine whether the failure is transient or permanent.
5. Fix the underlying problem.
6. Validate the consumer with representative messages.
7. Redrive messages gradually.
8. Monitor the source queue and DLQ.

Do not automatically redrive a DLQ while the original failure condition remains unresolved.

## Scenario: Handling Traffic Spikes

### Problem statement

A REST API normally receives 500 requests per minute.

During promotional campaigns, traffic increases to 20,000 requests per minute.

Downstream processing services cannot scale quickly enough to handle the burst.

### Solution: SQS as a buffer

SQS decouples request ingestion from processing capacity.

Producers can publish messages while consumers process them at a controlled rate.

### Architecture

```mermaid
flowchart LR
    A[API Clients] --> B[API Gateway or Load Balancer]
    B --> C[FastAPI Producers]
    C --> D[SQS Queue]
    D --> E[Consumer Workers]
    E --> F[PostgreSQL]
    E --> G[External APIs]
    D --> H[CloudWatch]
    H --> I[Scaling Controller]
    I --> E
```

### Consumer scaling strategy

Consumers should scale according to workload pressure rather than simply running a fixed number of workers.

Useful scaling signals include:

- Approximate number of visible messages.
- Approximate age of oldest message.
- Current worker utilization.
- Average processing duration.
- Downstream service capacity.
- Error rate and retry rate.

A simplified capacity estimate:

\[
\text{Required Workers}
=
\frac{\text{Incoming Messages per Second}
\times
\text{Average Processing Time}}
{\text{Target Worker Utilization}}
\]

For example:

- Incoming rate: 100 messages/second.
- Average processing time: 2 seconds.
- Target utilization: 0.8.

\[
\text{Required Workers}
=
\frac{100 \times 2}{0.8}
=
250
\]

This is an initial capacity estimate, not a complete autoscaling algorithm. Actual capacity depends on batching, CPU and memory usage, downstream limits, and concurrency behavior.

### Kubernetes scaling

Kubernetes consumers can use KEDA to scale deployments based on SQS queue metrics.

A simplified KEDA ScaledObject:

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
  maxReplicaCount: 50
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue
        queueLength: "100"
        awsRegion: ap-south-1
```

The exact authentication configuration depends on the installed KEDA version and workload identity setup.

### Production considerations

- Set maximum consumer replicas based on downstream capacity.
- Avoid scaling faster than the database can handle.
- Use connection pooling.
- Apply rate limits to external APIs.
- Monitor queue age, not only queue depth.
- Account for scale-out and scale-in delays.
- Ensure worker shutdown does not abandon active processing unnecessarily.

SQS can absorb traffic spikes, but it does not increase the capacity of downstream dependencies automatically.

## Scenario: Preventing Database Overload During Queue Consumption

### Problem statement

A queue contains 100,000 messages.

The consumer deployment scales from 5 workers to 100 workers.

Each worker opens multiple PostgreSQL connections and performs expensive queries.

The database becomes overloaded.

### Root cause

Consumer scaling increases concurrent database operations.

Queue throughput and database throughput are not necessarily aligned.

### Solution: Controlled concurrency

Use:

- Maximum worker counts.
- Database connection pooling.
- Bounded concurrent processing.
- Batch operations where appropriate.
- Backpressure.
- Query optimization.
- Separate processing queues for workloads with different resource requirements.

### Example capacity model

Assume:

- PostgreSQL supports 200 application connections.
- Other services consume 100 connections.
- Each consumer worker uses 2 connections.

Available consumer connections:

\[
200 - 100 = 100
\]

Maximum consumer workers based on connections:

\[
\frac{100}{2} = 50
\]

This is a simplified connection-budget calculation. Actual safe concurrency must also consider query execution time, CPU, locks, memory, and transaction duration.

### Recommended architecture

```mermaid
flowchart TD
    A[SQS Queue] --> B[Consumer Deployment]
    B --> C[Concurrency Limiter]
    C --> D[Connection Pool]
    D --> E[PostgreSQL]
    C --> F[Backpressure]
    F --> G[Controlled Message Consumption]
```

### Interview takeaway

Autoscaling should be constrained by downstream capacity.

A queue can buffer excess work, but uncontrolled consumer scaling can transfer the bottleneck to the database.

## Scenario: Processing Messages in Batches

### Problem statement

A consumer receives one message per API request.

The workload contains millions of small messages.

API request overhead and network latency reduce throughput.

### Solution: Receive and process batches

SQS supports receiving up to 10 messages per `ReceiveMessage` request.

Batching reduces API request overhead and can improve throughput.

### Python example

```python
import boto3
import json

sqs = boto3.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"


def consume_batch() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        VisibilityTimeout=120
    )

    messages = response.get("Messages", [])

    for message in messages:
        try:
            event = json.loads(message["Body"])

            process_event(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"]
            )

        except Exception:
            # Leave the message for retry or DLQ handling.
            continue


def process_event(event: dict) -> None:
    print(event)
```

For production workloads, isolate errors per message and ensure each message is deleted only after its processing succeeds.

### Batch deletion

SQS also supports `DeleteMessageBatch`, which can delete up to 10 messages per API request.

Example:

```python
def delete_processed_messages(messages: list[dict]) -> None:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"]
        }
        for index, message in enumerate(messages)
    ]

    if not entries:
        return

    response = sqs.delete_message_batch(
        QueueUrl=QUEUE_URL,
        Entries=entries
    )

    if response.get("Failed"):
        raise RuntimeError(
            f"Failed to delete {len(response['Failed'])} messages"
        )
```

A successful batch API response does not mean every entry succeeded. Inspect the `Successful` and `Failed` collections.

### Batch processing considerations

- Batch receive is limited to 10 messages per request.
- Process messages independently when failures are independent.
- Do not delete the entire batch if only some messages succeeded.
- Keep visibility timeout suitable for the slowest message in the batch.
- Avoid holding large batches in memory.
- Use partial batch failure handling where supported by the consuming integration.

## Scenario: Integrating SQS with AWS Lambda

### Problem statement

A team wants to process SQS messages without maintaining EC2 or Kubernetes workers.

### Solution: Lambda event source mapping

AWS Lambda can poll an SQS queue through an event source mapping and invoke a function with batches of messages.

### Architecture

```mermaid
flowchart TD
    A[Producer] --> B[SQS Queue]
    B --> C[Lambda Event Source Mapping]
    C --> D[Lambda Function]
    D --> E[Database or External Service]
    B --> F[DLQ]
    D --> G[CloudWatch Logs and Metrics]
```

### Processing behavior

1. Messages are placed in SQS.
2. Lambda polls the queue.
3. Lambda receives a batch.
4. Lambda invokes the function.
5. Successful messages are deleted according to event source mapping behavior.
6. Failed messages remain available for retry or are moved to a DLQ according to the queue redrive policy.

### Partial batch failure handling

By default, a failed Lambda invocation can cause the entire batch to be retried.

This can unnecessarily reprocess messages that succeeded.

Enable partial batch response handling using `ReportBatchItemFailures`.

Example Python handler:

```python
import json


def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        message_id = record["messageId"]

        try:
            payload = json.loads(record["body"])
            process_event(payload)

        except Exception:
            failures.append({
                "itemIdentifier": message_id
            })

    return {
        "batchItemFailures": failures
    }


def process_event(payload: dict) -> None:
    print(payload)
```

Configure the event source mapping to enable the `ReportBatchItemFailures` response type.

### Lambda-specific considerations

- Configure the queue visibility timeout appropriately.
- AWS recommends setting the visibility timeout to at least six times the Lambda function timeout, plus the maximum batching window.
- Configure reserved concurrency to protect downstream services.
- Use partial batch failure responses where appropriate.
- Monitor throttling, invocation errors, and queue age.
- Ensure the function is idempotent.
- Use a DLQ or redrive policy for persistent failures.

Lambda is useful for event-driven processing, but long-running or highly stateful workloads may be better suited to ECS or Kubernetes workers.

## Scenario: Designing a Reliable Notification System

### Problem statement

An application sends emails and SMS notifications for:

- Order confirmations.
- Password resets.
- Payment receipts.
- Delivery updates.

The notification provider sometimes becomes unavailable.

The application should not lose notifications or block the main business workflow.

### Proposed architecture

```mermaid
flowchart TD
    A[Business Service] --> B[Notification Queue]
    B --> C[Notification Workers]
    C --> D{Notification Type}
    D -->|Email| E[Email Provider]
    D -->|SMS| F[SMS Provider]
    D -->|Push| G[Push Provider]
    C --> H[Notification DLQ]
    C --> I[Notification Database]
    B --> J[CloudWatch]
```

### Queue isolation

Use separate queues when notification types have different:

- Processing times.
- Provider rate limits.
- Retry policies.
- Availability characteristics.
- Business priorities.

For example:

| Queue | Workload | Processing characteristics |
|---|---|---|
| Email queue | Order confirmation | Moderate latency tolerance |
| SMS queue | OTP and alerts | Strict provider rate limits |
| Push queue | Mobile notifications | High throughput |
| Critical notification queue | Security alerts | Higher operational priority |

### Retry strategy

A transient provider failure should not cause immediate unlimited retries.

Use:

- Bounded retries.
- Exponential backoff with jitter.
- Provider-specific rate limits.
- DLQs for persistent failures.
- Idempotency keys where supported.
- Business-level notification status tracking.

SQS visibility timeout can delay redelivery, but complex retry schedules may require explicit delayed-message handling, separate retry queues, or a workflow orchestration service.

### Important design decision

A password reset email and an OTP SMS may have different delivery requirements.

Do not assume that one queue and one retry policy are appropriate for every notification type.

## Scenario: Delayed and Scheduled Message Processing

### Problem statement

An application must send a reminder 30 minutes after an order is placed.

The system should not keep a worker running while waiting for the delay.

### Solution: SQS delay mechanism

SQS supports delayed message delivery through:

- Queue-level delay configuration.
- Per-message `DelaySeconds` for Standard queues.

For Standard queues, the delay period can be up to 15 minutes.

FIFO queues support queue-level delay but do not support per-message `DelaySeconds`.

### Example

```python
import boto3
import json

sqs = boto3.client("sqs")

sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/reminders-queue",
    MessageBody=json.dumps({
        "order_id": "ORD-1001",
        "reminder_type": "ORDER_FOLLOW_UP"
    }),
    DelaySeconds=900
)
```

The example delays delivery by 15 minutes, which is the maximum SQS delay period.

### When the delay exceeds 15 minutes

For longer scheduling requirements, use an appropriate scheduling mechanism such as:

- Amazon EventBridge Scheduler.
- A database-backed scheduler.
- A workflow orchestration service such as AWS Step Functions.

EventBridge Scheduler can invoke targets such as SQS at scheduled times.

### Architecture

```mermaid
flowchart TD
    A[Order Service] --> B[EventBridge Scheduler]
    B --> C[Scheduled SQS Message]
    C --> D[Reminder Consumer]
    D --> E[Email or SMS Provider]
```

Do not create long-running polling workers merely to wait for scheduled execution.

## Scenario: Handling SQS Consumer Deployment During Active Processing

### Problem statement

A Kubernetes deployment runs 20 SQS consumer pods.

A new application version is deployed.

Existing pods are terminated while messages are being processed.

Some messages are delivered again.

### Risks

- Duplicate processing.
- Incomplete database transactions.
- External API operations completing after worker termination.
- Messages remaining invisible until timeout expiration.
- Increased processing latency during rollout.

### Solution: Graceful shutdown

A consumer should:

1. Stop receiving new messages when termination begins.
2. Allow active processing to complete within the shutdown deadline.
3. Delete successfully processed messages.
4. Avoid deleting messages when processing has failed.
5. Release resources and exit cleanly.

If processing cannot finish before termination, the message should remain undeleted and become available for retry after visibility timeout expiration.

### Kubernetes configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-consumer
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-consumer
  template:
    metadata:
      labels:
        app: orders-consumer
    spec:
      terminationGracePeriodSeconds: 90
      containers:
        - name: consumer
          image: example/orders-consumer:2.0.0
          lifecycle:
            preStop:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - sleep 10
```

The application must implement signal handling and stop polling when it receives a termination signal.

The `preStop` delay alone does not provide graceful processing. It should complement application-level shutdown logic.

### Production considerations

- Set shutdown deadlines based on processing duration.
- Avoid receiving more messages than the worker can process.
- Use bounded concurrency.
- Make message handling idempotent.
- Configure readiness and liveness probes appropriately.
- Test rolling deployments under active queue load.

## Scenario: Choosing Between SQS, SNS, and Kafka

### Problem statement

A company needs asynchronous communication between multiple microservices.

The architecture team is considering Amazon SQS, SNS, and Apache Kafka.

### Comparison

| Characteristic | SQS | SNS | Kafka |
|---|---|---|---|
| Primary model | Message queue | Publish/subscribe | Distributed event streaming |
| Message consumption | Consumers poll or managed integrations poll | Push delivery to subscribers | Consumers pull from partitions |
| Message retention | Configurable, up to 14 days | Not a general-purpose durable event log | Configurable retention |
| Ordering | FIFO queues provide group ordering | FIFO topics support ordering within message groups under supported configurations | Partition ordering |
| Replay | No general-purpose offset replay | No general-purpose subscriber offset replay | Consumer offsets support replay within retention |
| Multiple independent consumers | Usually separate queues for independent processing | Multiple subscribers | Consumer groups |
| Throughput | Managed queue throughput | Managed fan-out | High-throughput distributed streaming |
| Operational overhead | Low | Low | Higher for self-managed deployments |

### When to use SQS

Use SQS when:

- Work needs to be distributed among workers.
- Consumers should process messages independently.
- Queue buffering is required.
- Message replay is not a primary requirement.
- Managed messaging with minimal operational overhead is preferred.

### When to use SNS

Use SNS when:

- One event must be delivered to multiple subscribers.
- Fan-out is required.
- Subscribers may use SQS, Lambda, HTTP endpoints, or other supported protocols.

A common architecture is SNS fan-out to multiple SQS queues.

### When to use Kafka

Use Kafka when:

- Retained event streams are required.
- Consumers need replay from offsets.
- Multiple consumer groups need independent stream processing.
- High-throughput event streaming is central to the architecture.
- Stream processing and event history are important requirements.

### SNS to SQS fan-out architecture

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Topic]
    B --> C[Inventory Queue]
    B --> D[Notification Queue]
    B --> E[Analytics Queue]
    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]
```

Each subscriber has its own queue, allowing independent processing and failure isolation.

## Scenario: Handling Cross-Region Disaster Recovery

### Problem statement

A production application runs in `ap-south-1`.

The company requires a recovery strategy if the Region becomes unavailable.

The application uses SQS to process financial and business events.

### Important limitation

SQS queues are regional resources.

SQS does not automatically replicate messages across Regions.

A cross-Region recovery architecture must explicitly handle:

- Queue infrastructure.
- Message replication or event reconstruction.
- Database recovery.
- Application deployment.
- IAM and KMS configuration.
- DNS or traffic failover.
- Duplicate processing during recovery.

### Possible architecture

```mermaid
flowchart TD
    A[Primary Application] --> B[Primary Database]
    A --> C[Primary SQS Queue]
    C --> D[Primary Consumers]

    A --> E[Durable Event Replication]
    E --> F[Secondary Region]
    F --> G[Secondary SQS Queue]
    G --> H[Secondary Consumers]
    F --> I[Secondary Database]
```

### Recovery strategies

| Strategy | Description | Consideration |
|---|---|---|
| Queue reconstruction | Rebuild messages from durable application data | Requires event history or recovery records |
| Application-level replication | Publish events to queues in multiple Regions | Requires duplicate handling and failure coordination |
| Event archive and replay | Store durable events and reconstruct queue workload | Requires replay tooling and ordering strategy |
| Active-passive recovery | Activate secondary infrastructure during an outage | Requires tested failover procedures |
| Active-active processing | Process workloads in multiple Regions | Requires careful ownership, conflict handling, and idempotency |

### Production recommendations

- Persist important business events outside the queue when long-term recovery is required.
- Replicate application data using a defined database recovery strategy.
- Use stable event IDs across Regions.
- Prevent both Regions from independently executing the same non-idempotent business operation.
- Define RTO and RPO.
- Test recovery procedures regularly.
- Do not assume queue replication exists because the application is deployed in multiple Availability Zones.

For financial workflows, recovery should preserve business transaction state and provide reconciliation capabilities.

## Scenario: Monitoring an SQS-Based Microservice System

### Problem statement

A production service occasionally experiences delayed order processing.

There are no obvious API errors.

The queue continues receiving messages, but customers report that orders remain pending.

### Monitoring design

Monitor both AWS infrastructure and application behavior.

| Layer | Metrics |
|---|---|
| Producer | Messages sent, publish failures, API latency |
| SQS | Visible messages, not-visible messages, oldest message age |
| Consumer | Processing throughput, failures, execution duration |
| Database | Connection utilization, query latency, locks |
| External services | Request latency, timeout rate, error rate |
| DLQ | Visible messages, oldest message age |
| Platform | Worker count, CPU, memory, restart count |

### Operational dashboard

A useful dashboard should include:

- Queue backlog.
- Oldest message age.
- In-flight message count.
- Messages received and deleted.
- DLQ message count.
- Consumer processing latency.
- Consumer failure rate.
- Database connection usage.
- Downstream dependency latency.

### Incident investigation

```mermaid
flowchart TD
    A[Order Processing Delay Alert] --> B[Check Oldest Message Age]
    B --> C{Age Increasing?}
    C -->|No| D[Inspect Application Workflow]
    C -->|Yes| E[Check Visible Messages]
    E --> F[Check Consumer Capacity]
    F --> G[Inspect Worker Errors]
    G --> H[Check Database and Dependencies]
    H --> I[Identify Bottleneck]
    I --> J[Apply Controlled Recovery]
```

### Important distinction

A queue can have a low message count but still have high processing latency.

For example, one message may remain unprocessed for several minutes because all workers are occupied by long-running jobs.

Therefore, message age and application processing latency are often more useful than queue depth alone.

## Scenario: Designing Backpressure for an External API

### Problem statement

A consumer processes messages by calling a third-party payment API.

The provider allows only 100 requests per second.

The SQS queue contains 50,000 messages.

If consumers process messages without rate control, the provider returns HTTP 429 responses.

### Solution: Rate-limited consumption

Control consumer throughput to match the downstream API's capacity.

Possible approaches:

- Fixed worker concurrency.
- Token bucket rate limiter.
- Distributed rate limiting using Redis.
- Adaptive concurrency based on provider responses.
- Separate queues for different downstream services.

### Architecture

```mermaid
flowchart TD
    A[SQS Payment Queue] --> B[Consumer Workers]
    B --> C[Redis Distributed Rate Limiter]
    C --> D{Rate Limit Available?}
    D -->|Yes| E[Payment API]
    D -->|No| F[Delay or Retry]
    F --> B
    E --> G[Update Payment State]
```

### Example Redis token bucket concept

A distributed token bucket can maintain a shared request budget across multiple workers.

For example:

- Maximum rate: 100 requests per second.
- Available tokens replenish at a controlled rate.
- Each worker must acquire a token before calling the provider.
- If no token is available, the worker waits or defers processing.

Use an atomic Redis operation, such as a Lua script, to update bucket state safely across concurrent workers.

### Retry considerations

HTTP 429 and transient 5xx errors should be handled differently from permanent payment failures.

Use bounded retries with exponential backoff and jitter.

Avoid repeatedly receiving and immediately releasing messages, as this can create unnecessary API traffic and consume processing capacity.

## Scenario: Preventing Message Loss During Producer Failures

### Problem statement

A producer sends an SQS message but experiences a network timeout.

The application does not know whether SQS accepted the message.

It retries the request.

The message may be published twice.

### Root cause

A timeout does not necessarily mean the operation failed.

The request may have reached SQS and succeeded, but the response may have been lost.

### Solution

Use:

- Stable event IDs.
- Producer-side retry policies.
- Consumer idempotency.
- Durable event records.
- Transactional outbox where database consistency matters.

For FIFO queues, use a stable `MessageDeduplicationId` for retries of the same logical event within the deduplication interval.

For Standard queues, application-level deduplication is necessary.

### Example event structure

```json
{
  "event_id": "7b5d12f8-45e7-4f65-a99a-6f0c5a8a1c11",
  "event_type": "order.created",
  "occurred_at": "2026-11-27T10:30:00Z",
  "aggregate_id": "ORD-1001",
  "version": 1,
  "payload": {
    "customer_id": "CUST-1001",
    "total_amount": "2500.00"
  }
}
```

The stable `event_id` allows consumers to recognize repeated deliveries of the same logical event.

## Architecture Design Checklist

Before approving an SQS-based production architecture, validate the following areas.

### Messaging

- [ ] Standard or FIFO queue selected based on requirements.
- [ ] Ordering boundaries defined.
- [ ] Message schema versioning implemented.
- [ ] Stable event identifiers included.
- [ ] Message size limits considered.
- [ ] Large payload strategy defined where necessary.

### Reliability

- [ ] Consumer processing is idempotent.
- [ ] Visibility timeout matches processing behavior.
- [ ] Long-running processing uses controlled visibility extensions.
- [ ] Retry policy is bounded.
- [ ] DLQ is configured.
- [ ] DLQ recovery process is documented.
- [ ] Messages are deleted only after durable processing succeeds.

### Database consistency

- [ ] Dual-write risks evaluated.
- [ ] Transactional outbox considered where needed.
- [ ] Database deduplication uses unique constraints.
- [ ] External API idempotency is supported where possible.
- [ ] Business workflow state transitions are explicit.

### Scalability

- [ ] Consumer concurrency is bounded.
- [ ] Downstream service capacity is considered.
- [ ] Queue backlog and message age are monitored.
- [ ] Batch processing is evaluated.
- [ ] Autoscaling behavior is tested under load.
- [ ] Backpressure is implemented where necessary.

### Security and operations

- [ ] IAM roles follow least privilege.
- [ ] Queue policies restrict unintended access.
- [ ] Encryption at rest is enabled.
- [ ] TLS is used for API communication.
- [ ] CloudTrail auditing is configured.
- [ ] CloudWatch alarms are configured.
- [ ] Logs avoid sensitive payload data.
- [ ] Recovery and deployment procedures are tested.

## Common Architecture Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Assuming SQS provides exactly-once business processing | Duplicate business operations | Implement idempotent consumers |
| Deleting messages before database commit | Permanent business data loss | Delete after durable processing |
| Publishing directly after a database commit without recovery | Lost events | Use transactional outbox |
| Using FIFO for every workload | Unnecessary throughput constraints and complexity | Select FIFO only when ordering is required |
| Using one message group for all FIFO messages | Serial processing bottleneck | Use meaningful message group boundaries |
| Setting visibility timeout too low | Concurrent duplicate processing | Align timeout with processing duration |
| Setting visibility timeout too high without monitoring | Slow recovery after worker failure | Use suitable timeouts and heartbeats |
| Scaling consumers without downstream limits | Database or API overload | Apply bounded concurrency and backpressure |
| Retrying permanent failures indefinitely | Poison messages consume resources | Classify failures and configure a DLQ |
| Automatically redriving every DLQ message | Repeated failures and service overload | Fix root cause and redrive gradually |
| Treating SQS as long-term event storage | Inability to replay old messages | Persist events in a durable archive or event store |
| Assuming multi-AZ deployment provides multi-Region recovery | Regional recovery gaps | Design explicit cross-Region recovery |

## Senior-Level Interview Questions

### How would you design an SQS-based system that processes 100,000 events per minute?

Start by identifying the required delivery semantics, ordering constraints, average processing time, and downstream capacity.

Then:

1. Select Standard or FIFO based on ordering requirements.
2. Use batch receive and batch deletion where appropriate.
3. Scale consumers based on backlog and message age.
4. Bound worker concurrency.
5. Use connection pooling and efficient database operations.
6. Implement idempotency.
7. Configure DLQs and bounded retries.
8. Monitor throughput and processing latency.
9. Load-test the entire pipeline, including downstream dependencies.

The design should be based on measured end-to-end capacity rather than queue throughput alone.

### How would you guarantee that an order event is not lost between PostgreSQL and SQS?

Use the transactional outbox pattern.

Persist the order and outbox event in the same PostgreSQL transaction. A publisher sends pending events to SQS and marks them as published after successful delivery.

Because the publisher can crash after sending but before marking the record, duplicate publication is possible. Consumers must use stable event IDs and idempotent processing.

### How would you handle a consumer that takes 20 minutes to process a message?

A single SQS message's visibility timeout cannot exceed 12 hours from the initial receive operation.

Use a visibility timeout strategy that accounts for the processing duration and extend it periodically when necessary.

For long-running jobs:

- Persist job state.
- Use a heartbeat mechanism.
- Make processing resumable.
- Use idempotency.
- Apply explicit execution deadlines.
- Consider Step Functions or a dedicated job orchestration architecture.

### How would you guarantee event ordering across multiple orders while allowing parallel processing?

Use a FIFO queue with `MessageGroupId` set to the order identifier.

Events belonging to one order are processed in order, while different order groups can be processed concurrently.

### How would you prevent one failing downstream service from affecting every consumer?

Separate workloads into independent queues and consumer deployments.

Apply:

- Independent retry policies.
- Separate concurrency limits.
- Circuit breakers.
- Rate limiting.
- DLQs.
- Dependency-specific monitoring.

This prevents a slow notification provider, for example, from consuming all workers required for payment processing.

### How would you recover from a regional SQS outage?

Use an explicitly designed regional recovery strategy.

This may involve a secondary queue, replicated business data, durable event records, and application-level event reconstruction.

Define RTO and RPO, establish which Region owns processing during failover, and ensure duplicate events cannot trigger duplicate business operations.

### When would you choose Step Functions instead of implementing the workflow entirely with SQS?

Use SQS for asynchronous message delivery and buffering.

Use Step Functions when the workflow requires explicit orchestration, branching, waiting, compensation, state transitions, or visibility into long-running execution.

A common design combines both: Step Functions orchestrates the workflow while SQS distributes individual tasks to workers.

## Key Takeaways

- Design SQS around delivery semantics, idempotency, visibility timeout, retry behavior, and explicit failure recovery rather than treating it as a simple message transport.
- Use transactional outbox patterns when database commits and event publication must remain consistent.
- Select Standard or FIFO queues based on actual ordering requirements, and use message groups to preserve parallelism.
- Scale consumers according to queue age, processing capacity, and downstream limits; uncontrolled concurrency can overload databases and external APIs.
- Production reliability requires DLQs, observability, controlled redrive, least-privilege security, and tested disaster recovery procedures.