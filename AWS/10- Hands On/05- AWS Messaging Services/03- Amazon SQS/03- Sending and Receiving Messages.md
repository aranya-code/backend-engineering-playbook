# 03- Sending and Receiving Messages

## Overview

Amazon Simple Queue Service (SQS) provides APIs for publishing, receiving, and deleting messages from managed queues. Correct message handling is central to building reliable asynchronous backend systems.

A typical workflow involves:

- A producer serializes an application event and sends it to SQS.
- SQS stores the message until a consumer retrieves it.
- The consumer validates and processes the message.
- The consumer deletes the message after successful processing.
- Failed messages become visible again after the visibility timeout.
- Repeatedly failing messages can be moved to a dead-letter queue (DLQ).

SQS separates message delivery from business processing. It does not automatically guarantee that a database transaction, external API call, or other business operation executes exactly once.

This document covers message publishing, receiving, batch operations, message attributes, visibility management, retries, idempotency, and production integration patterns using AWS CLI and Python Boto3.

## Message Lifecycle

An SQS message moves through several states during its lifetime.

```mermaid
stateDiagram-v2
    [*] --> Available: SendMessage
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    Available --> Expired: Retention period expires
    InFlight --> DLQ: Redrive threshold exceeded
    Deleted --> [*]
    Expired --> [*]
    DLQ --> [*]
```

### Message lifecycle operations

| Operation | Purpose |
|---|---|
| `SendMessage` | Publishes a message to a queue |
| `ReceiveMessage` | Retrieves one or more messages |
| `DeleteMessage` | Removes a successfully processed message |
| `ChangeMessageVisibility` | Changes the visibility timeout of a received message |
| `SendMessageBatch` | Publishes multiple messages in one request |
| `DeleteMessageBatch` | Deletes multiple messages in one request |
| `ReceiveMessage` | Can return up to 10 messages per request |

Receiving a message does not remove it from the queue. SQS temporarily hides it from other consumers using the visibility timeout.

The consumer must explicitly delete the message after successful processing.

## Understand Message Structure

An SQS message contains a body and associated metadata.

| Field | Description |
|---|---|
| `MessageId` | Unique identifier assigned by SQS |
| `ReceiptHandle` | Identifier for a particular receive operation |
| `Body` | Application payload |
| `MD5OfBody` | Checksum of the message body |
| `Attributes` | SQS system attributes |
| `MessageAttributes` | Application-defined metadata |

### Message body

The message body contains the application payload.

Example:

```json
{
  "event_id": "evt-order-1001",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-22T10:30:00Z",
  "data": {
    "order_id": "order-1001",
    "customer_id": "customer-501",
    "total_amount": "1499.00",
    "currency": "INR"
  }
}
```

Use a stable event identifier so that consumers can implement idempotency.

Keep payloads compact and versioned. Large messages increase transfer overhead and can complicate validation and compatibility.

### Receipt handle

The receipt handle is returned when a message is received.

It is required for:

- Deleting the received message.
- Changing its visibility timeout.

A receipt handle is associated with a particular receive operation. If a message is received again, the consumer must use the latest receipt handle.

Do not treat the receipt handle as a permanent message identifier. Use `MessageId` for SQS-level identification and an application-level `event_id` for business idempotency.

## Send Messages Using AWS CLI

### Send a simple message

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body "Order processing requested" \
    --region "$AWS_REGION"
```

The response includes:

- `MessageId`
- `MD5OfMessageBody`

A successful response means SQS accepted the message. It does not prove that a consumer processed it.

### Send a JSON message

Create `order-event.json`:

```json
{
  "event_id": "evt-order-1001",
  "event_type": "order.created",
  "schema_version": 1,
  "data": {
    "order_id": "order-1001",
    "customer_id": "customer-501",
    "total_amount": "1499.00"
  }
}
```

Publish the event:

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body file://order-event.json \
    --region "$AWS_REGION"
```

Using a JSON file avoids shell quoting problems and makes the payload easier to validate.

### Send a message with attributes

Message attributes carry metadata separately from the message body.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body file://order-event.json \
    --message-attributes '{
      "event_type": {
        "DataType": "String",
        "StringValue": "order.created"
      },
      "source": {
        "DataType": "String",
        "StringValue": "order-service"
      },
      "schema_version": {
        "DataType": "Number",
        "StringValue": "1"
      }
    }' \
    --region "$AWS_REGION"
```

Attributes are useful for routing, diagnostics, and lightweight metadata.

They are not a substitute for fields required by the business consumer. Keep the event contract self-contained in the body.

### Send to a FIFO queue

FIFO messages require a message group ID.

When content-based deduplication is disabled, an explicit deduplication ID is also required.

```bash
aws sqs send-message \
    --queue-url "$FIFO_QUEUE_URL" \
    --message-body file://order-event.json \
    --message-group-id "order-1001" \
    --message-deduplication-id "evt-order-1001" \
    --region "$AWS_REGION"
```

Use a stable business identifier as the group ID when messages for that entity must be processed sequentially.

## Send Messages Using Python Boto3

### Configure the SQS client

Create `app/sqs_client.py`:

```python
import boto3
from botocore.config import Config


def create_sqs_client(region: str):
    config = Config(
        connect_timeout=3,
        read_timeout=25,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
    )

    return boto3.client(
        "sqs",
        region_name=region,
        config=config,
    )
```

Create the client once during application startup and reuse it.

Avoid creating a new Boto3 client for every message. Reusing clients reduces connection setup overhead and provides consistent retry configuration.

### Implement a publisher

Create `app/publisher.py`:

```python
import json
from datetime import datetime, timezone
from uuid import uuid4

from app.sqs_client import create_sqs_client


sqs = create_sqs_client("ap-south-1")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-events"


def publish_order_created(
    order_id: str,
    customer_id: str,
    total_amount: str,
) -> str:
    event = {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
        "data": {
            "order_id": order_id,
            "customer_id": customer_id,
            "total_amount": total_amount,
            "currency": "INR",
        },
    }

    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(event),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": "order.created",
            },
            "source": {
                "DataType": "String",
                "StringValue": "order-service",
            },
        },
    )

    return response["MessageId"]
```

The publisher returns the SQS message ID. Log it together with the application event ID.

In production, queue URLs and Regions should come from validated configuration rather than source-code constants.

### Publish a FIFO message

```python
import json

from app.sqs_client import create_sqs_client


sqs = create_sqs_client("ap-south-1")


def publish_order_event(
    queue_url: str,
    event: dict,
) -> str:
    response = sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(event),
        MessageGroupId=event["data"]["order_id"],
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

This implementation assumes content-based deduplication is disabled.

The order ID defines the ordering group, while the event ID identifies the event for deduplication.

## Send Messages in Batches

Batch operations reduce API request overhead when publishing or deleting multiple messages.

SQS supports up to 10 entries in a batch request.

### Send a batch using AWS CLI

Create `messages.json`:

```json
{
  "Entries": [
    {
      "Id": "order-1001",
      "MessageBody": "{\"event_id\":\"evt-1001\",\"order_id\":\"order-1001\"}"
    },
    {
      "Id": "order-1002",
      "MessageBody": "{\"event_id\":\"evt-1002\",\"order_id\":\"order-1002\"}"
    }
  ]
}
```

Publish:

```bash
aws sqs send-message-batch \
    --queue-url "$QUEUE_URL" \
    --entries file://messages.json \
    --region "$AWS_REGION"
```

The response contains separate `Successful` and `Failed` entries.

A batch request can partially succeed. Never assume that every entry was accepted just because the API request returned successfully.

### Send a batch using Boto3

```python
import json
from uuid import uuid4


def publish_batch(queue_url: str, events: list[dict]) -> dict:
    entries = [
        {
            "Id": str(index),
            "MessageBody": json.dumps(event),
        }
        for index, event in enumerate(events)
    ]

    if len(entries) > 10:
        raise ValueError("SQS supports at most 10 entries per batch")

    return sqs.send_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )
```

Inspect the response:

```python
response = publish_batch(QUEUE_URL, events)

successful = response.get("Successful", [])
failed = response.get("Failed", [])

print(f"Successful: {len(successful)}")
print(f"Failed: {len(failed)}")
```

In production, retry only failed entries.

Do not blindly resend the entire batch because some entries may already have been accepted. Use stable event identifiers and idempotent consumers to handle ambiguous network outcomes.

### FIFO batch publishing

FIFO batch entries must include their message group IDs and, when required, deduplication IDs.

```python
def publish_fifo_batch(queue_url: str, events: list[dict]) -> dict:
    entries = [
        {
            "Id": str(index),
            "MessageBody": json.dumps(event),
            "MessageGroupId": event["data"]["order_id"],
            "MessageDeduplicationId": event["event_id"],
        }
        for index, event in enumerate(events)
    ]

    if len(entries) > 10:
        raise ValueError("SQS supports at most 10 entries per batch")

    return sqs.send_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )
```

For messages in the same FIFO group, preserve the intended sequence when constructing batch entries. Inspect individual batch results before considering publication complete.

## Receive Messages Using AWS CLI

### Receive a single message

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 1 \
    --wait-time-seconds 20 \
    --region "$AWS_REGION"
```

### Receive multiple messages

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-system-attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

SQS returns up to the requested maximum number of messages, not necessarily that many.

Important parameters:

| Parameter | Purpose |
|---|---|
| `MaxNumberOfMessages` | Maximum number of messages to return, up to 10 |
| `WaitTimeSeconds` | Enables long polling |
| `VisibilityTimeout` | Overrides the queue's visibility timeout for this receive operation |
| `MessageSystemAttributeNames` | Selects SQS system attributes |
| `MessageAttributeNames` | Selects application message attributes |

Use long polling for continuously running consumers.

### Inspect system attributes

The `ApproximateReceiveCount` system attribute helps identify repeated delivery attempts.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-system-attribute-names ApproximateReceiveCount SentTimestamp \
    --region "$AWS_REGION"
```

The receive count is useful for diagnostics and retry analysis.

## Receive Messages Using Python Boto3

### Implement a receive operation

```python
def receive_messages(queue_url: str) -> list[dict]:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=[
            "ApproximateReceiveCount",
            "SentTimestamp",
        ],
        MessageAttributeNames=["All"],
    )

    return response.get("Messages", [])
```

The method returns an empty list when no messages are available.

Do not treat an empty response as an application failure. It is a normal result of queue polling.

### Parse and validate a message

```python
import json

from pydantic import BaseModel, ConfigDict, Field


class OrderData(BaseModel):
    model_config = ConfigDict(extra="forbid")

    order_id: str
    customer_id: str
    total_amount: str
    currency: str


class OrderEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str
    event_type: str
    schema_version: int = Field(ge=1)
    data: OrderData


def parse_message(message: dict) -> OrderEvent:
    payload = json.loads(message["Body"])
    return OrderEvent.model_validate(payload)
```

Validate messages before executing business operations.

For evolving event contracts, define explicit compatibility rules for supported schema versions.

### Delete a processed message

```python
def delete_message(queue_url: str, message: dict) -> None:
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message["ReceiptHandle"],
    )
```

Delete only after processing and committing the business operation.

The receipt handle must come from the latest receive operation for that message.

## Implement a Reliable Consumer

A production consumer should separate message retrieval, parsing, business processing, and deletion.

```python
import json
import logging

from botocore.exceptions import BotoCoreError, ClientError
from pydantic import ValidationError


logger = logging.getLogger(__name__)


def process_order_event(event: dict) -> None:
    order_id = event["data"]["order_id"]

    logger.info(
        "Processing order event",
        extra={
            "event_id": event["event_id"],
            "order_id": order_id,
        },
    )

    # Execute the application business operation here.


def handle_message(queue_url: str, message: dict) -> None:
    try:
        payload = json.loads(message["Body"])
        event = OrderEvent.model_validate(payload)

        process_order_event(event.model_dump(mode="json"))

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=message["ReceiptHandle"],
        )

    except (json.JSONDecodeError, ValidationError):
        logger.exception(
            "Message payload validation failed",
            extra={"message_id": message.get("MessageId")},
        )
        raise

    except (BotoCoreError, ClientError):
        logger.exception(
            "AWS operation failed",
            extra={"message_id": message.get("MessageId")},
        )
        raise

    except Exception:
        logger.exception(
            "Business processing failed",
            extra={"message_id": message.get("MessageId")},
        )
        raise
```

The caller should catch processing failures and continue polling without deleting the failed message.

A production implementation should classify permanent and transient failures. Invalid payloads may require quarantine or a controlled DLQ path, while temporary database failures should generally be retried.

## Build a Polling Consumer

A continuously running consumer should use long polling and handle graceful shutdown.

```python
import logging
import signal
import time

from botocore.exceptions import BotoCoreError, ClientError


logger = logging.getLogger(__name__)

running = True


def stop_consumer(signum, frame):
    global running
    running = False


signal.signal(signal.SIGINT, stop_consumer)
signal.signal(signal.SIGTERM, stop_consumer)


def consume(queue_url: str) -> None:
    while running:
        try:
            messages = receive_messages(queue_url)

            for message in messages:
                if not running:
                    break

                try:
                    handle_message(queue_url, message)

                except Exception:
                    logger.exception(
                        "Message processing failed",
                        extra={"message_id": message.get("MessageId")},
                    )

        except (BotoCoreError, ClientError):
            logger.exception("SQS polling failed")
            time.sleep(5)
```

The consumer continues polling after individual message failures.

In production, add:

- Bounded concurrency.
- Processing deadlines.
- Visibility timeout extensions.
- Structured metrics.
- Retry classification.
- Graceful shutdown with a bounded drain period.
- Database connection management.
- Backpressure when downstream dependencies are unhealthy.

## Delete Messages in Batches

Deleting messages individually creates additional API requests.

Batch deletion can improve throughput.

### Delete using AWS CLI

Create `delete-entries.json`:

```json
{
  "Entries": [
    {
      "Id": "message-1",
      "ReceiptHandle": "RECEIPT_HANDLE_1"
    },
    {
      "Id": "message-2",
      "ReceiptHandle": "RECEIPT_HANDLE_2"
    }
  ]
}
```

Execute:

```bash
aws sqs delete-message-batch \
    --queue-url "$QUEUE_URL" \
    --entries file://delete-entries.json \
    --region "$AWS_REGION"
```

### Delete using Boto3

```python
def delete_messages_batch(
    queue_url: str,
    messages: list[dict],
) -> dict:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(messages)
    ]

    if len(entries) > 10:
        raise ValueError("SQS supports at most 10 entries per batch")

    return sqs.delete_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )
```

Only include successfully processed messages in the deletion batch.

Inspect the `Successful` and `Failed` results. A failed deletion means the message may become visible again, so the consumer must remain idempotent.

## Change Message Visibility

The visibility timeout determines how long a received message remains hidden from other consumers.

If processing takes longer than the timeout, another consumer may receive the same message.

### Change visibility using AWS CLI

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "<RECEIPT_HANDLE>" \
    --visibility-timeout 120 \
    --region "$AWS_REGION"
```

### Change visibility using Boto3

```python
def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int = 120,
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

Use visibility extension for variable-duration jobs such as document processing, report generation, or external API workflows.

The extension must be coordinated with processing progress. A worker that stops making progress should not continue extending visibility indefinitely.

## Retry and Failure Handling

SQS provides message redelivery through visibility timeout expiration.

A typical retry lifecycle is:

```mermaid
flowchart TD
    A[Receive Message] --> B[Process Message]
    B -->|Success| C[Delete Message]
    B -->|Transient Failure| D[Do Not Delete]
    D --> E[Visibility Timeout Expires]
    E --> A
    D --> F[Receive Count Exceeds Threshold]
    F --> G[Dead-Letter Queue]
```

### Transient failures

Examples:

- Temporary database unavailability.
- Network timeout.
- External API rate limiting.
- Temporary service dependency failure.

These failures may succeed on a later attempt.

### Permanent failures

Examples:

- Invalid JSON.
- Unsupported schema version.
- Missing mandatory business identifiers.
- Invalid business state transition.

Repeatedly retrying permanent failures wastes processing capacity.

Use a deliberate failure classification strategy. For invalid messages, consider an explicit quarantine mechanism or a controlled path that allows the configured redrive policy to capture them.

### Configure a DLQ

A source queue's redrive policy specifies the DLQ and maximum receive count.

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:order-events-dlq",
  "maxReceiveCount": 5
}
```

The DLQ should have a retention period and monitoring policy suitable for investigation and recovery.

A DLQ is not a replacement for application error handling. It is a recovery mechanism for messages that cannot be processed normally.

## Implement Idempotent Processing

At-least-once delivery means a message may be processed more than once.

A common failure sequence is:

1. Consumer receives a message.
2. Consumer commits a database transaction.
3. Consumer crashes before deleting the message.
4. SQS makes the message visible again.
5. Another consumer receives it.

Without idempotency, the business operation can execute twice.

### PostgreSQL idempotency table

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Use an atomic insert:

```python
def claim_event(cursor, event_id: str, event_type: str) -> bool:
    cursor.execute(
        """
        INSERT INTO processed_events (event_id, event_type)
        VALUES (%s, %s)
        ON CONFLICT (event_id) DO NOTHING
        RETURNING event_id
        """,
        (event_id, event_type),
    )

    return cursor.fetchone() is not None
```

The idempotency record and business operation must be committed in the same transaction.

If processing fails, the transaction should roll back both the business changes and the idempotency record.

For external side effects, use the external system's idempotency mechanism where available. A local database transaction cannot atomically commit an operation performed by an unrelated external API.

## Integrate Message Publishing with Django

Django applications often publish events after database operations.

A basic integration uses `transaction.on_commit()`:

```python
from django.db import transaction

from app.publisher import publish_order_created


def create_order(order):
    with transaction.atomic():
        order.save()

        transaction.on_commit(
            lambda: publish_order_created(
                order_id=str(order.id),
                customer_id=str(order.customer_id),
                total_amount=str(order.total_amount),
            )
        )

    return order
```

This prevents publishing an event before the database transaction commits.

However, it does not guarantee delivery if the application crashes after committing the database transaction but before the callback publishes the message.

For critical workflows, use a transactional outbox.

### Transactional outbox flow

```mermaid
flowchart TD
    A[API Request] --> B[Database Transaction]
    B --> C[Save Business Record]
    B --> D[Save Outbox Event]
    C --> E[Commit]
    D --> E
    E --> F[Outbox Dispatcher]
    F --> G[SQS SendMessage]
    G --> H[Mark Outbox Event Published]
```

The outbox record is committed with the business data. A separate dispatcher publishes pending records and retries failures.

Design the dispatcher to avoid holding database transactions open during network calls. Use short-lived claims or leases, and make publication and downstream processing idempotent.

## Integrate with FastAPI

A FastAPI endpoint can publish a message after validating a request.

```python
from decimal import Decimal

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

from app.publisher import publish_order_created


app = FastAPI()


class OrderRequest(BaseModel):
    order_id: str
    customer_id: str
    total_amount: Decimal = Field(gt=0)


@app.post("/orders")
def create_order(request: OrderRequest):
    try:
        message_id = publish_order_created(
            order_id=request.order_id,
            customer_id=request.customer_id,
            total_amount=str(request.total_amount),
        )

        return {
            "status": "accepted",
            "message_id": message_id,
        }

    except Exception as exc:
        raise HTTPException(
            status_code=503,
            detail="Unable to publish order event",
        ) from exc
```

The endpoint returns after SQS accepts the message. It does not wait for downstream consumers.

For critical workflows, persist the business record and an outbox event before publishing asynchronously.

## Handle Large Messages

SQS supports message bodies up to 1 MiB.

For larger payloads, use S3 to store the object and send a reference through SQS.

Example message:

```json
{
  "event_id": "evt-document-1001",
  "event_type": "document.uploaded",
  "data": {
    "bucket": "application-documents",
    "key": "orders/1001/invoice.pdf",
    "version_id": "object-version-id"
  }
}
```

The consumer retrieves the object using its IAM role.

Production considerations:

- Restrict S3 access to the required bucket and object prefixes.
- Validate object ownership and expected metadata.
- Use object versioning where recovery requires immutable references.
- Avoid placing long-lived public URLs in messages.
- Define object lifecycle and retention policies.
- Handle missing or deleted objects explicitly.

## Security Considerations

### IAM permissions

A publisher generally needs:

- `sqs:SendMessage`

A consumer generally needs:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`
- `sqs:ChangeMessageVisibility` when required

Scope permissions to specific queue ARNs.

### Encryption

Use SQS-managed encryption or AWS KMS encryption based on data classification and key-management requirements.

When using customer-managed KMS keys:

- Restrict key policies.
- Grant only required application permissions.
- Monitor key usage.
- Plan key rotation and recovery.
- Verify cross-account access requirements.

### Payload security

Treat message bodies as untrusted input.

Validate:

- JSON structure.
- Event type.
- Schema version.
- Field lengths.
- Numeric ranges.
- Business authorization.
- External object references.

Avoid logging complete sensitive message bodies.

## Performance and Scalability

### Batch operations

Batch sending and deletion can reduce request overhead.

Remember:

- A batch supports up to 10 entries.
- Batch operations can partially succeed.
- Every entry requires a unique identifier within the request.
- Failed entries need separate handling.

### Long polling

Use `WaitTimeSeconds=20` for long polling where appropriate.

Long polling reduces empty receives and unnecessary API traffic.

### Consumer concurrency

Scale consumers according to:

- Queue backlog.
- Oldest message age.
- Processing duration.
- Database capacity.
- Downstream service limits.
- In-flight message volume.

Avoid unbounded worker concurrency. A queue can absorb bursts, but downstream systems still have finite capacity.

### FIFO concurrency

FIFO consumers can process different message groups concurrently.

A single group remains ordered and can become a throughput bottleneck.

Choose group IDs based on business ordering requirements, not simply to maximize the number of groups.

## Monitoring and Observability

Monitor SQS using CloudWatch metrics.

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting for consumers |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received |
| `NumberOfMessagesDeleted` | Messages deleted |
| `NumberOfEmptyReceives` | Receive requests that returned no messages |

Monitor application-level signals as well:

- Processing success and failure counts.
- Processing latency.
- Duplicate event count.
- Database transaction failures.
- Retry count.
- DLQ message count.
- Visibility extension failures.

Use structured logs containing `event_id`, `MessageId`, and business entity identifiers.

A queue can appear healthy while consumers repeatedly fail business processing. Service metrics and application metrics must be interpreted together.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Assuming receive removes a message | Messages reappear after visibility timeout | Delete after successful processing |
| Using stale receipt handles | Delete or visibility operation may fail | Use the latest handle from the receive response |
| Deleting before database commit | Business work can be lost | Commit first, then delete |
| Retrying an entire partially successful batch | Duplicate publication or processing | Retry only failed entries |
| Ignoring duplicate delivery | Duplicate business operations | Implement database-enforced idempotency |
| Using short polling continuously | Increased request overhead | Enable long polling |
| Setting visibility timeout too low | Concurrent processing of the same message | Measure processing duration and extend visibility |
| Using unbounded concurrency | Database and downstream overload | Apply backpressure and worker limits |
| Treating DLQ messages as automatically safe to replay | Repeated failures or inconsistent state | Inspect and classify before redrive |
| Logging sensitive message bodies | Data exposure | Log sanitized metadata and event IDs |
| Relying only on SDK retries | Business-level failures remain unresolved | Combine SDK retries with message-level recovery |

## Testing Strategy

### Unit tests

Test:

- Event serialization.
- Message attribute construction.
- JSON parsing.
- Schema validation.
- Idempotency logic.
- Failure classification.
- Batch partial-failure handling.

Mock the SQS client for unit tests.

Example publisher test:

```python
from unittest.mock import patch

from app.publisher import publish_order_created


@patch("app.publisher.sqs")
def test_publish_order_created(mock_sqs):
    mock_sqs.send_message.return_value = {
        "MessageId": "message-123"
    }

    message_id = publish_order_created(
        "order-1001",
        "customer-501",
        "1499.00",
    )

    assert message_id == "message-123"
    mock_sqs.send_message.assert_called_once()

    request = mock_sqs.send_message.call_args.kwargs

    assert request["MessageAttributes"]["event_type"]["StringValue"] == (
        "order.created"
    )
```

### Integration tests

Use a dedicated AWS test queue or a compatible local emulator.

Validate:

- Message publication.
- Message retrieval.
- Message deletion.
- Batch partial failures.
- Visibility timeout behavior.
- FIFO ordering.
- FIFO deduplication.
- DLQ movement.
- Idempotent processing.

### Failure injection

Simulate:

- Database connection failures.
- Invalid JSON.
- Unsupported event versions.
- External API timeouts.
- Consumer termination during processing.
- Visibility timeout expiration.
- Duplicate message delivery.

Verify that each failure results in safe retry, successful processing, or controlled quarantine.

## Key Takeaways

- SQS messages remain in the queue after receiving and must be explicitly deleted after successful business processing.
- Receipt handles are specific to receive operations; always use the latest handle for deletion and visibility changes.
- Batch operations improve efficiency but can partially succeed, so inspect individual entry results and retry only failed entries.
- At-least-once delivery requires idempotent consumers, while visibility timeout and DLQ configuration govern retry and recovery behavior.
- Use long polling, bounded concurrency, structured observability, and a transactional outbox for reliable production message processing.