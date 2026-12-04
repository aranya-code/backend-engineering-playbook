# 08- Python Producer and Consumer Implementation

## Overview

Amazon Simple Queue Service (SQS) enables asynchronous communication between distributed application components. Python applications can interact with SQS through Boto3 to publish messages, consume messages, handle failures, and implement reliable background processing.

This document covers a practical producer-consumer implementation using Python and Boto3.

The implementation uses an order-processing workflow:

- A producer publishes order events to an SQS queue.
- A consumer continuously polls the queue.
- The consumer validates and processes each message.
- Successfully processed messages are deleted.
- Failed messages remain available for retry.
- Repeatedly failing messages are eventually moved to a dead-letter queue (DLQ).

The implementation uses a standard SQS queue. FIFO-specific behavior is discussed separately.

## Architecture

```mermaid
flowchart TD
    A[REST API / Django / FastAPI] --> B[Python Producer]
    B --> C[Amazon SQS Queue]
    C --> D[Python Consumer]
    D --> E[Message Validation]
    E --> F[Business Processing]
    F --> G[PostgreSQL / External API]
    F --> H[Delete Message]
    C --> I[Dead-Letter Queue]
```

The producer and consumer operate independently.

The producer does not wait for the consumer to finish processing. SQS stores the message until a consumer receives and successfully processes it.

## SQS Message Processing Lifecycle

Understanding the SQS message lifecycle is essential before implementing a consumer.

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS
    participant C as Consumer
    participant DB as Database

    P->>S: SendMessage
    S-->>P: MessageId
    C->>S: ReceiveMessage
    S-->>C: Message + ReceiptHandle
    C->>DB: Process business operation
    DB-->>C: Transaction committed
    C->>S: DeleteMessage
    S-->>C: Message deleted
```

The lifecycle consists of the following stages:

1. **Send:** The producer sends a message using `SendMessage`.
2. **Store:** SQS stores the message until it is consumed or expires.
3. **Receive:** The consumer retrieves the message using `ReceiveMessage`.
4. **Visibility:** SQS temporarily hides the received message from other consumers.
5. **Process:** The consumer executes the business operation.
6. **Delete:** The consumer calls `DeleteMessage` after successful processing.

If the consumer fails before deleting the message, the message becomes visible again after the visibility timeout expires.

SQS standard queues provide at-least-once delivery. Duplicate delivery is possible, so consumers must implement idempotent processing.

## Prerequisites

| Requirement | Purpose |
|---|---|
| Python 3.10+ | Producer and consumer implementation |
| Boto3 | AWS SDK for Python |
| AWS CLI | Queue creation and diagnostics |
| AWS account | SQS infrastructure |
| IAM permissions | Message publishing and consumption |
| SQS queue | Message storage and delivery |

Install Boto3:

```bash
python -m pip install boto3
```

Verify the installation:

```bash
python -c "import boto3; print(boto3.__version__)"
```

Verify AWS credentials:

```bash
aws sts get-caller-identity
```

For local development, configure an AWS CLI profile:

```bash
aws configure --profile messaging-lab
```

Use IAM roles for workloads running on AWS instead of embedding access keys in application code.

## Create the SQS Queue

Create a standard queue:

```bash
aws sqs create-queue \
    --queue-name orders-queue \
    --region ap-south-1 \
    --profile messaging-lab
```

Example response:

```json
{
  "QueueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"
}
```

Store the queue URL in an environment variable:

```bash
export AWS_REGION=ap-south-1

export SQS_QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"
```

For Windows PowerShell:

```powershell
$env:AWS_REGION = "ap-south-1"
$env:SQS_QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"
```

Verify the queue:

```bash
aws sqs get-queue-attributes \
    --queue-url "$SQS_QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1 \
    --profile messaging-lab
```

## Project Structure

Use a modular structure that separates configuration, producer logic, consumer logic, and message validation.

```text
sqs-python-app/
│
├── producer/
│   ├── __init__.py
│   └── order_producer.py
│
├── consumer/
│   ├── __init__.py
│   └── order_consumer.py
│
├── common/
│   ├── __init__.py
│   ├── config.py
│   └── schemas.py
│
├── requirements.txt
└── .env.example
```

Create `requirements.txt`:

```text
boto3>=1.35
pydantic>=2.0
```

Use a tested dependency lock for production deployments.

## Configure the Application

Create `common/config.py`:

```python
import os

import boto3


AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
SQS_QUEUE_URL = os.environ["SQS_QUEUE_URL"]

AWS_PROFILE = os.getenv("AWS_PROFILE")


def create_sqs_client():
    if AWS_PROFILE:
        session = boto3.Session(
            profile_name=AWS_PROFILE,
            region_name=AWS_REGION,
        )
        return session.client("sqs")

    return boto3.client(
        "sqs",
        region_name=AWS_REGION,
    )
```

The configuration supports two authentication approaches:

- Local development through an AWS CLI profile.
- AWS workload authentication through the default credential provider chain.

When running on EC2, ECS, EKS, or Lambda, configure the appropriate IAM role or workload identity.

Do not use a shared developer profile inside production containers.

## Define the Message Schema

A message should have a predictable structure.

For an order-processing system, use the following event format:

```json
{
  "event_id": "evt-1001",
  "event_type": "OrderCreated",
  "schema_version": 1,
  "order_id": "ORD-1001",
  "customer_id": "CUS-1001",
  "total_amount": "2499.00",
  "currency": "INR",
  "occurred_at": "2026-11-25T12:00:00+00:00"
}
```

Create `common/schemas.py`:

```python
from datetime import datetime
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class OrderCreatedEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str = Field(min_length=1, max_length=128)
    event_type: Literal["OrderCreated"]
    schema_version: int = Field(ge=1)

    order_id: str = Field(min_length=1, max_length=128)
    customer_id: str = Field(min_length=1, max_length=128)

    total_amount: str
    currency: str = Field(min_length=3, max_length=3)

    occurred_at: datetime
```

Schema validation protects the consumer from malformed or unexpected messages.

For financial values, use decimal strings rather than binary floating-point values to avoid precision problems.

## Implement the SQS Producer

A producer is responsible for publishing messages to an SQS queue.

Boto3 provides the `send_message()` method for publishing individual messages.

Create `producer/order_producer.py`:

```python
import json
import logging
import uuid
from datetime import UTC, datetime
from decimal import Decimal

from botocore.exceptions import BotoCoreError, ClientError

from common.config import SQS_QUEUE_URL, create_sqs_client


logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

sqs = create_sqs_client()


def publish_order(
    order_id: str,
    customer_id: str,
    total_amount: Decimal,
) -> str:
    event = {
        "event_id": str(uuid.uuid4()),
        "event_type": "OrderCreated",
        "schema_version": 1,
        "order_id": order_id,
        "customer_id": customer_id,
        "total_amount": str(total_amount),
        "currency": "INR",
        "occurred_at": datetime.now(UTC).isoformat(),
    }

    try:
        response = sqs.send_message(
            QueueUrl=SQS_QUEUE_URL,
            MessageBody=json.dumps(event),
        )

        message_id = response["MessageId"]

        logger.info(
            "Published order event_id=%s message_id=%s",
            event["event_id"],
            message_id,
        )

        return message_id

    except (BotoCoreError, ClientError):
        logger.exception(
            "Failed to publish order_id=%s",
            order_id,
        )
        raise


if __name__ == "__main__":
    publish_order(
        order_id="ORD-1001",
        customer_id="CUS-1001",
        total_amount=Decimal("2499.00"),
    )
```

Run the producer:

```bash
python -m producer.order_producer
```

Expected output:

```text
INFO Published order event_id=... message_id=...
```

### Understanding `send_message()`

The important parameters are:

| Parameter | Purpose |
|---|---|
| `QueueUrl` | Target SQS queue |
| `MessageBody` | Serialized message payload |
| `DelaySeconds` | Delays message availability for standard queues |
| `MessageAttributes` | Additional typed metadata |
| `MessageGroupId` | Required for FIFO queues |
| `MessageDeduplicationId` | FIFO deduplication identifier when content-based deduplication is not used |

The maximum SQS message body size is 1 MiB.

For larger payloads, store the data in Amazon S3 and publish a reference to the object.

### Add Message Attributes

Message attributes allow metadata to be transmitted separately from the message body.

Example:

```python
response = sqs.send_message(
    QueueUrl=SQS_QUEUE_URL,
    MessageBody=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "OrderCreated",
        },
        "schema_version": {
            "DataType": "Number",
            "StringValue": "1",
        },
    },
)
```

Attributes are useful for routing, filtering, and message classification.

They do not replace payload validation.

## Implement the SQS Consumer

A consumer continuously polls an SQS queue and processes available messages.

Create `consumer/order_consumer.py`:

```python
import json
import logging
import time

from botocore.exceptions import BotoCoreError, ClientError
from pydantic import ValidationError

from common.config import SQS_QUEUE_URL, create_sqs_client
from common.schemas import OrderCreatedEvent


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

logger = logging.getLogger(__name__)

sqs = create_sqs_client()


def process_order(event: OrderCreatedEvent) -> None:
    logger.info(
        "Processing order_id=%s customer_id=%s amount=%s",
        event.order_id,
        event.customer_id,
        event.total_amount,
    )

    # Replace with an idempotent business operation.
    # Commit the business transaction before deleting the SQS message.


def handle_message(message: dict) -> None:
    receipt_handle = message["ReceiptHandle"]

    try:
        payload = json.loads(message["Body"])

        event = OrderCreatedEvent.model_validate(payload)

        process_order(event)

        sqs.delete_message(
            QueueUrl=SQS_QUEUE_URL,
            ReceiptHandle=receipt_handle,
        )

        logger.info(
            "Successfully processed event_id=%s",
            event.event_id,
        )

    except (json.JSONDecodeError, ValidationError):
        logger.exception(
            "Message validation failed"
        )
        raise

    except Exception:
        logger.exception(
            "Message processing failed"
        )
        raise


def consume_messages() -> None:
    logger.info("Starting SQS consumer")

    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=SQS_QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=60,
                AttributeNames=["ApproximateReceiveCount"],
            )

            messages = response.get("Messages", [])

            for message in messages:
                try:
                    handle_message(message)

                except Exception:
                    logger.error(
                        "Message will remain available for retry"
                    )

        except (BotoCoreError, ClientError):
            logger.exception(
                "SQS polling failed"
            )
            time.sleep(5)


if __name__ == "__main__":
    consume_messages()
```

Run the consumer:

```bash
python -m consumer.order_consumer
```

The consumer uses long polling to reduce empty responses and unnecessary API requests.

### Important Consumer Behavior

The consumer follows an important rule:

**Delete a message only after successful business processing.**

If processing fails, the message is not deleted. SQS makes it available again after the visibility timeout expires.

The receipt handle is specific to a received message instance. Use the latest receipt handle returned by `ReceiveMessage` when deleting or changing message visibility.

## Understand Long Polling

SQS supports short polling and long polling.

| Feature | Short polling | Long polling |
|---|---|---|
| `WaitTimeSeconds` | `0` | `1` to `20` |
| Empty responses | More frequent | Reduced |
| API request overhead | Potentially higher | Usually lower |
| Typical usage | Specialized low-latency polling | Most background consumers |

Example:

```python
response = sqs.receive_message(
    QueueUrl=SQS_QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Long polling waits for messages to become available, up to the configured wait period.

For most background workers, a wait time of 20 seconds is a sensible starting point.

## Understand Visibility Timeout

Visibility timeout controls how long a received message remains hidden from other consumers.

Suppose:

- Visibility timeout is 60 seconds.
- Consumer receives a message.
- Processing takes 20 seconds.
- Consumer successfully deletes the message.

The message is permanently removed from the queue.

If the consumer crashes before deletion, the message becomes visible again after the visibility timeout expires.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    Available --> InFlight: Redelivery
    Deleted --> [*]
```

For long-running processing, extend the visibility timeout using `ChangeMessageVisibility`.

```python
sqs.change_message_visibility(
    QueueUrl=SQS_QUEUE_URL,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=120,
)
```

The maximum visibility timeout is 12 hours from the original `ReceiveMessage` request. Extending visibility does not reset that overall limit.

Configure the queue's default visibility timeout to accommodate normal processing duration, and extend it when individual jobs take longer.

## Implement Batch Message Processing

SQS allows consumers to receive up to 10 messages per `ReceiveMessage` request.

Batch receiving reduces API request overhead.

```python
response = sqs.receive_message(
    QueueUrl=SQS_QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=60,
)
```

The consumer receives messages in the `Messages` response field.

Each message must still be processed and deleted independently.

### Batch Deletion

SQS supports `DeleteMessageBatch`, which can reduce API calls.

```python
def delete_processed_messages(
    queue_url: str,
    messages: list[dict],
) -> None:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(messages)
    ]

    response = sqs.delete_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )

    if response.get("Failed"):
        logger.error(
            "Batch deletion failures: %s",
            response["Failed"],
        )
```

Batch operations can partially fail even when the API request succeeds.

Inspect the `Successful` and `Failed` response entries. Retry only failed entries and avoid assuming that every message was deleted.

For production processing, associate each result with the corresponding business event so that retries do not repeat completed operations.

## Implement Idempotent Processing

SQS standard queues provide at-least-once delivery.

A consumer can receive the same message more than once, including when:

- A consumer crashes after completing a database transaction but before deleting the message.
- The visibility timeout expires during processing.
- SQS delivers a duplicate message.
- A network failure makes the delete operation outcome uncertain.

Business operations must therefore be idempotent.

### PostgreSQL Idempotency Example

Create a table to record processed events:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Use a transaction to coordinate event registration and the business operation:

```python
def process_order_idempotently(
    connection,
    event: OrderCreatedEvent,
) -> None:
    with connection.transaction():
        inserted = connection.execute(
            """
            INSERT INTO processed_events (event_id)
            VALUES (%s)
            ON CONFLICT (event_id) DO NOTHING
            RETURNING event_id
            """,
            (event.event_id,),
        ).fetchone()

        if inserted is None:
            logger.info(
                "Duplicate event ignored: %s",
                event.event_id,
            )
            return

        connection.execute(
            """
            INSERT INTO orders (order_id, customer_id, total_amount)
            VALUES (%s, %s, %s)
            ON CONFLICT (order_id) DO NOTHING
            """,
            (
                event.order_id,
                event.customer_id,
                event.total_amount,
            ),
        )
```

The event registration and business operation must commit in the same transaction.

If the transaction fails, both changes roll back. If it succeeds but message deletion fails, a redelivery encounters the existing event identifier and avoids repeating the business operation.

The consumer can then safely delete the duplicate delivery.

For external API calls, database transactions alone are insufficient. Use downstream idempotency keys, durable workflow state, or an outbox/inbox design.

## Configure a Dead-Letter Queue

A dead-letter queue stores messages that repeatedly fail processing.

Create a DLQ:

```bash
aws sqs create-queue \
    --queue-name orders-dlq \
    --region ap-south-1 \
    --profile messaging-lab
```

Retrieve its ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_QUEUE_URL" \
    --attribute-names QueueArn \
    --region ap-south-1 \
    --profile messaging-lab
```

Configure the source queue's redrive policy:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

Apply the configuration:

```bash
aws sqs set-queue-attributes \
    --queue-url "$SQS_QUEUE_URL" \
    --attributes '{
      "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
    }' \
    --region ap-south-1 \
    --profile messaging-lab
```

The `maxReceiveCount` controls how many receives are allowed before SQS moves the message to the DLQ.

For production:

- Use a separate DLQ for independent workflows where appropriate.
- Monitor DLQ message counts.
- Inspect failure causes before redriving.
- Restrict DLQ access.
- Configure retention based on investigation requirements.

For standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. The expiration period continues from that original timestamp.

## Implement a More Reliable Consumer

The earlier consumer demonstrates the basic lifecycle. A production worker should also distinguish permanent failures from transient failures and avoid retrying messages indefinitely.

A useful classification is:

| Failure | Handling |
|---|---|
| Invalid JSON | Permanent failure; allow bounded retry and DLQ handling |
| Schema validation error | Permanent failure; investigate or correct the event |
| Temporary database outage | Retry |
| External API timeout | Retry with bounded backoff |
| Duplicate event | Treat as successfully handled |
| Unexpected application error | Log, alert, and apply controlled retry policy |

Avoid deleting malformed messages immediately if the DLQ is intended to preserve failed events for investigation.

Avoid catching every exception and silently continuing without recording the failure.

## Producer Reliability and the Transactional Outbox

A common backend failure occurs when an application commits a database transaction and then publishes an SQS message.

Consider this sequence:

1. The application inserts an order into PostgreSQL.
2. The database transaction commits.
3. The application attempts to publish an SQS message.
4. The AWS request fails.

The order exists, but downstream consumers never receive the event.

The transactional outbox pattern addresses this problem.

```mermaid
flowchart TD
    A[Order API] --> B[Database Transaction]
    B --> C[Insert Order]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[SQS Queue]
    G --> H[Consumer]
```

The business record and outbox event are committed in the same database transaction.

A separate publisher reads pending outbox records, sends them to SQS, and marks them as published.

The publisher must still tolerate duplicate sends. Consumers should use stable event identifiers and idempotent processing.

## Configure Security

### Producer IAM Permissions

The producer generally needs:

- `sqs:SendMessage`
- `sqs:SendMessageBatch`, if batch publishing is used.
- `sqs:GetQueueUrl` or `sqs:GetQueueAttributes` only when required.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:SendMessageBatch"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

### Consumer IAM Permissions

The consumer generally needs:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:ChangeMessageVisibility`
- `sqs:GetQueueAttributes`

Example:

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Use separate IAM roles for producer and consumer workloads.

Do not grant application workers permission to delete queues, modify queue policies, or administer encryption keys unless explicitly required.

### Additional Security Practices

- Use HTTPS for AWS API communication.
- Enable server-side encryption when required.
- Use KMS permissions appropriate to the configured encryption mode.
- Avoid placing credentials and secrets in message bodies.
- Validate message payloads before processing.
- Avoid logging complete sensitive payloads.
- Restrict access to DLQs and redrive operations.
- Use IAM roles instead of hardcoded access keys.

## Monitoring and Observability

Monitor both the queue and the application.

Important SQS metrics include:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be processed |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |

Useful application metrics include:

- Messages processed successfully.
- Processing failures.
- Processing duration.
- Retry count.
- Duplicate events detected.
- DLQ message count.
- Consumer availability.

Use structured logs with identifiers such as:

```text
event_id
order_id
sqs_message_id
consumer_name
processing_duration_ms
```

Avoid logging message bodies containing sensitive data.

SQS queue counters are approximate and are not a substitute for application-level processing records.

## Performance and Scaling

### Batch Receiving

Receiving multiple messages reduces polling overhead.

Use `MaxNumberOfMessages` up to 10 and tune batch size according to message size, processing duration, and available worker capacity.

### Long Polling

Use `WaitTimeSeconds=20` for most background consumers to reduce empty receives.

### Concurrent Consumers

Multiple consumer instances can process messages from the same standard queue.

```mermaid
flowchart TD
    A[SQS Queue] --> B[Worker 1]
    A --> C[Worker 2]
    A --> D[Worker 3]
    B --> E[Database]
    C --> E
    D --> E
```

Scale workers based on:

- Queue backlog.
- Age of the oldest message.
- Processing duration.
- Database connection capacity.
- External API rate limits.

Do not scale consumers beyond downstream system capacity. Excessive concurrency can overload databases and external services.

### Connection Management

Reuse Boto3 clients rather than creating a new client for every message.

Boto3 clients use connection pooling and should be reused within the worker process.

For long-running consumers, configure SDK retry behavior and connection timeouts according to operational requirements.

## FIFO Queue Considerations

FIFO queues are useful when message ordering and queue-level deduplication are required.

| Feature | Standard queue | FIFO queue |
|---|---|---|
| Ordering | Best-effort | Ordered within a message group |
| Throughput | High, virtually unlimited scaling | Subject to FIFO throughput limits and configuration |
| Delivery | At-least-once | Exactly-once processing is not guaranteed at the business-operation level |
| Deduplication | Application-level handling | Five-minute deduplication interval |
| Message group | Not required | Required |

For FIFO queues, the producer must provide a `MessageGroupId`.

Example:

```python
response = sqs.send_message(
    QueueUrl=SQS_QUEUE_URL,
    MessageBody=json.dumps(event),
    MessageGroupId=event["order_id"],
    MessageDeduplicationId=event["event_id"],
)
```

Using `order_id` as the group identifier preserves ordering for messages belonging to the same order while allowing different orders to be processed independently.

FIFO deduplication does not eliminate the need for application-level idempotency.

## Common Mistakes

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Deleting messages before processing | Business operations can be lost after a failure | Delete only after successful processing |
| Ignoring duplicate delivery | Business operations may execute more than once | Implement idempotency |
| Using an excessively short visibility timeout | Messages can be processed concurrently | Align visibility timeout with processing duration |
| Using short polling unnecessarily | Increases empty responses and API requests | Prefer long polling |
| Ignoring partial batch failures | Some messages may remain undeleted | Inspect individual batch results |
| Logging complete payloads | Sensitive data may be exposed | Use structured and redacted logs |
| Sharing producer and consumer IAM roles | Expands access unnecessarily | Separate workload permissions |
| Retrying permanent failures indefinitely | Wastes resources and increases backlog | Use bounded retries and DLQs |
| Publishing large payloads | Increases processing and message-size constraints | Store large data in S3 and publish references |
| Assuming FIFO means exactly-once business processing | External side effects can still be repeated | Implement application-level idempotency |
| Creating a new Boto3 client for every message | Increases connection and initialization overhead | Reuse clients |

## Testing the Implementation

Test the producer and consumer independently.

### Producer Test

Verify that the producer returns a message ID after successful publication.

```python
def test_publish_order_returns_message_id():
    message_id = publish_order(
        order_id="ORD-2001",
        customer_id="CUS-2001",
        total_amount=Decimal("100.00"),
    )

    assert message_id
```

For automated tests, mock the SQS client instead of publishing to a real AWS queue.

### Consumer Test

Test message parsing and validation separately from AWS operations.

```python
import json

from common.schemas import OrderCreatedEvent


def test_order_event_validation():
    payload = {
        "event_id": "evt-2001",
        "event_type": "OrderCreated",
        "schema_version": 1,
        "order_id": "ORD-2001",
        "customer_id": "CUS-2001",
        "total_amount": "100.00",
        "currency": "INR",
        "occurred_at": "2026-11-25T12:00:00+00:00",
    }

    event = OrderCreatedEvent.model_validate(
        json.loads(json.dumps(payload))
    )

    assert event.order_id == "ORD-2001"
    assert event.event_type == "OrderCreated"
```

### Integration Test Scenarios

| Scenario | Expected behavior |
|---|---|
| Valid message | Process and delete |
| Invalid JSON | Reject and retain for controlled failure handling |
| Invalid schema | Reject and eventually route to DLQ |
| Database unavailable | Retry without losing the message |
| Consumer crashes after processing | Redelivery must not repeat business effects |
| Visibility timeout expires | Message becomes available again |
| Duplicate event | Idempotency prevents duplicate business operations |
| Batch deletion partially fails | Retry only failed deletions |

## Key Takeaways

- Boto3 provides `send_message`, `receive_message`, `delete_message`, and `change_message_visibility` for implementing SQS producer-consumer workflows.
- Consumers must delete messages only after successful business processing and use the latest receipt handle.
- Standard SQS provides at-least-once delivery, making idempotency essential for reliable business operations.
- Long polling, batch receiving, visibility-timeout management, and DLQs improve consumer efficiency and failure handling.
- Production implementations require least-privilege IAM, structured observability, bounded retries, and reliable database-to-message publication.