# 03- Publishing and Receiving Messages

## Overview

Amazon Simple Notification Service (SNS) provides a managed publish-subscribe messaging model. Publishers send messages to topics, and SNS distributes those messages to subscribed endpoints such as SQS queues, Lambda functions, HTTP/S endpoints, email addresses, and mobile push services.

Publishing and receiving messages involves two distinct responsibilities:

- **Publisher:** Creates an event, serializes its payload, and sends it to an SNS topic.
- **Subscriber:** Receives the delivered message through its configured endpoint and processes it.

For backend systems, SNS is commonly combined with SQS to build asynchronous, event-driven microservices. SNS handles fan-out distribution, while SQS provides durable buffering and independent consumer processing.

This document covers message publishing, message attributes, delivery behavior, SQS message reception, Python integration, reliability, and production considerations.

## Message Publishing Architecture

Consider an order service that publishes an `order.created` event after successfully creating an order.

The event must reach inventory, notification, and analytics services.

```mermaid
flowchart TD
    API["Order API<br/>FastAPI / Django"]
    DB[("PostgreSQL")]
    OUTBOX["Transactional Outbox"]
    PUBLISHER["SNS Publisher Worker"]
    SNS["SNS Topic<br/>order-events"]
    INVENTORY["Inventory SQS Queue"]
    NOTIFICATION["Notification SQS Queue"]
    ANALYTICS["Analytics SQS Queue"]
    IW["Inventory Worker"]
    NW["Notification Worker"]
    AW["Analytics Worker"]

    API --> DB
    DB --> OUTBOX
    OUTBOX --> PUBLISHER
    PUBLISHER --> SNS
    SNS --> INVENTORY
    SNS --> NOTIFICATION
    SNS --> ANALYTICS

    INVENTORY --> IW
    NOTIFICATION --> NW
    ANALYTICS --> AW
```

Each subscriber receives an independent copy of the published event. Consumers can scale separately and do not need direct knowledge of one another.

## Publishing Messages to SNS

### Publish API

The SNS `Publish` API sends a message to a topic.

The request can contain:

| Parameter | Purpose |
|---|---|
| `TopicArn` | ARN of the destination topic |
| `Message` | Message body |
| `Subject` | Optional subject, primarily useful for supported notification protocols |
| `MessageAttributes` | Additional metadata used for filtering or downstream processing |
| `MessageStructure` | Specifies structured message delivery, such as protocol-specific JSON |
| `MessageGroupId` | Message group identifier for FIFO topics |
| `MessageDeduplicationId` | Deduplication identifier for FIFO topics |

The publisher requires `sns:Publish` permission on the target topic.

### Publish a Standard Topic Message Using AWS CLI

Set the topic ARN:

```bash
export AWS_REGION=ap-south-1
export TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:order-events"
```

Create an event payload:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "schema_version": 1,
  "order_id": "ORD-1001",
  "customer_id": "CUS-2001",
  "total_amount": 2499.00,
  "currency": "INR",
  "created_at": "2026-11-22T10:00:00Z"
}
```

Save it as `order-created.json`.

Publish the message:

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message file://order-created.json \
  --region "$AWS_REGION"
```

A successful response contains an SNS message ID:

```json
{
  "MessageId": "example-message-id"
}
```

The message ID identifies the accepted SNS message. It is not a guarantee that every subscriber has received or processed the event.

### Publish with a Subject

A subject is optional and is primarily relevant to notification-oriented protocols such as email.

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --subject "Order Created" \
  --message file://order-created.json \
  --region "$AWS_REGION"
```

For backend event processing through SQS, keep business event information in the message body rather than depending on the subject.

## Message Attributes

Message attributes provide metadata separately from the message body.

They are useful for:

- Subscription-level filtering.
- Event classification.
- Routing decisions.
- Metadata propagation.
- Consumer-specific processing.

For example, an order service can publish an event with an `event_type` attribute.

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message file://order-created.json \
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

### Attribute Data Types

SNS supports the following message attribute data types:

| Data type | Purpose | Example |
|---|---|---|
| `String` | Text metadata | `order.created` |
| `Number` | Numeric metadata | `1`, `2499.50` |
| `Binary` | Binary metadata | Encoded binary value |

Message attributes have size and count limitations. For SNS-to-SQS delivery, raw message delivery supports at most 10 message attributes. Design event metadata accordingly.

### Attributes vs Message Body

| Message attributes | Message body |
|---|---|
| Metadata separate from payload | Contains the business event |
| Useful for SNS filtering | Contains complete event information |
| Limited number and size | Subject to SNS message size limits |
| Not a replacement for event data | Should define the application event contract |

Do not place required business information exclusively in message attributes. A consumer may receive the event through another transport or through a replay mechanism that does not preserve the original attributes.

## Structured Messages

SNS supports structured messages using the `MessageStructure` parameter.

This is useful when the same publication must contain protocol-specific message representations.

For example, an email subscriber and an HTTP subscriber may require different message content.

Create `structured-message.json`:

```json
{
  "default": "A new order has been created.",
  "email": "Your order has been successfully created.",
  "http": "{\"event_type\":\"order.created\",\"order_id\":\"ORD-1001\"}"
}
```

Publish it:

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message file://structured-message.json \
  --message-structure json \
  --region "$AWS_REGION"
```

SNS selects the appropriate representation for supported protocols.

Structured messages require a valid JSON object with a `default` key. Protocol-specific values must be valid strings, and the resulting message must satisfy SNS message constraints.

For microservice event distribution, a common application event schema is generally easier to version and maintain than protocol-specific payloads.

## Publish Messages with Python and Boto3

Boto3 provides the SNS client for publishing messages from Python applications.

### Basic Publisher

```python
import json
import os

import boto3


class SNSPublisher:
    def __init__(self, topic_arn: str, region: str) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client(
            "sns",
            region_name=region,
        )

    def publish(self, event: dict) -> str:
        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
        )

        return response["MessageId"]


publisher = SNSPublisher(
    topic_arn=os.environ["SNS_TOPIC_ARN"],
    region=os.environ["AWS_REGION"],
)

event = {
    "event_id": "evt-1002",
    "event_type": "order.created",
    "schema_version": 1,
    "order_id": "ORD-1002",
    "customer_id": "CUS-2002",
}

message_id = publisher.publish(event)

print(f"Published message: {message_id}")
```

The AWS SDK uses the configured credential provider chain. In production, prefer IAM roles or workload identity over static credentials.

### Publisher with Message Attributes

```python
import json
import os

import boto3


class OrderEventPublisher:
    def __init__(self, topic_arn: str, region: str) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client(
            "sns",
            region_name=region,
        )

    def publish_order_created(self, event: dict) -> str:
        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": event["event_type"],
                },
                "source": {
                    "DataType": "String",
                    "StringValue": "order-service",
                },
                "schema_version": {
                    "DataType": "Number",
                    "StringValue": str(event["schema_version"]),
                },
            },
        )

        return response["MessageId"]


publisher = OrderEventPublisher(
    topic_arn=os.environ["SNS_TOPIC_ARN"],
    region=os.environ["AWS_REGION"],
)

event = {
    "event_id": "evt-1003",
    "event_type": "order.created",
    "schema_version": 1,
    "order_id": "ORD-1003",
}

message_id = publisher.publish_order_created(event)

print(message_id)
```

Keep the attribute names and types consistent with the subscription filter policies.

### Reuse SDK Clients

Create clients during application initialization rather than creating a new client for every request.

```python
import boto3
import os

sns_client = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)
```

Boto3 clients are generally safe to share across threads, subject to the SDK's documented limitations. Do not share clients across processes after forking. Initialize clients in each worker process.

For asynchronous Python applications, remember that Boto3 is synchronous. Calling it directly inside an `async def` request handler can block the event loop. Use a worker, an appropriate thread offloading mechanism, or an asynchronous AWS SDK when non-blocking I/O is required.

## Publishing from Django and FastAPI

### Django Integration

Publishing directly inside a database transaction can create consistency problems.

For example:

1. Django saves an order.
2. SNS publication succeeds.
3. The database transaction rolls back.

A downstream service may process an event for an order that does not exist.

Alternatively, the database transaction may commit while the SNS request fails.

For simple use cases, Django's `transaction.on_commit()` can prevent publishing before the transaction commits:

```python
import json
import os

import boto3
from django.db import transaction

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)


def publish_order_event(event: dict) -> None:
    sns.publish(
        TopicArn=os.environ["SNS_TOPIC_ARN"],
        Message=json.dumps(event),
    )


def create_order(customer, items):
    with transaction.atomic():
        order = Order.objects.create(
            customer=customer,
            status="created",
        )

        event = {
            "event_id": str(uuid4()),
            "event_type": "order.created",
            "schema_version": 1,
            "order_id": str(order.id),
        }

        transaction.on_commit(
            lambda: publish_order_event(event)
        )

    return order
```

This prevents publication before the transaction commits, but it does not guarantee reliable publication. The process can terminate after the database commit and before the callback successfully publishes.

For important business events, use a transactional outbox with a background publisher.

### FastAPI Integration

A FastAPI endpoint should avoid treating successful SNS publication as proof that downstream business processing is complete.

```python
import json
import os
from uuid import uuid4

import boto3
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)


class OrderEvent(BaseModel):
    order_id: str
    customer_id: str
    total_amount: float


@app.post("/orders/events", status_code=202)
def publish_order_event(event: OrderEvent):
    payload = {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "order_id": event.order_id,
        "customer_id": event.customer_id,
        "total_amount": event.total_amount,
    }

    try:
        response = sns.publish(
            TopicArn=os.environ["SNS_TOPIC_ARN"],
            Message=json.dumps(payload),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "order.created",
                }
            },
        )
    except Exception as exc:
        raise HTTPException(
            status_code=503,
            detail="Unable to publish order event",
        ) from exc

    return {
        "event_id": payload["event_id"],
        "sns_message_id": response["MessageId"],
        "status": "accepted",
    }
```

This example demonstrates the publication boundary. In a real order workflow, persist the order and outbox event transactionally rather than using an independent publication endpoint as a substitute for durable business processing.

Avoid exposing internal AWS exception details to API clients. Log the exception with a correlation identifier and return a controlled error response.

## Receiving Messages Through SQS

SNS does not provide a general-purpose application polling API for consuming messages from a topic.

For backend workloads, subscribe an SQS queue to the SNS topic and consume messages from SQS.

The flow is:

1. Publisher sends a message to SNS.
2. SNS evaluates subscription configuration and filter policies.
3. SNS attempts delivery to the SQS endpoint.
4. SQS stores the message.
5. A consumer receives the message.
6. The consumer processes the message.
7. The consumer deletes the message after successful processing.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant SNS as SNS Topic
    participant SQS as SQS Queue
    participant W as Worker
    participant DB as PostgreSQL

    P->>SNS: Publish event
    SNS->>SQS: Deliver message
    SQS-->>SNS: Delivery accepted
    W->>SQS: ReceiveMessage
    SQS-->>W: Message and receipt handle
    W->>DB: Process event transactionally
    DB-->>W: Commit successful
    W->>SQS: DeleteMessage
    SQS-->>W: Delete successful
```

SNS delivery acceptance and SQS consumer processing are separate operations. Monitor both stages.

## Receive Messages Using AWS CLI

Set the queue URL:

```bash
export QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/order-inventory"
```

Receive messages:

```bash
aws sqs receive-message \
  --queue-url "$QUEUE_URL" \
  --max-number-of-messages 10 \
  --wait-time-seconds 20 \
  --message-system-attribute-names All \
  --message-attribute-names All \
  --region "$AWS_REGION"
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--queue-url` | Target queue |
| `--max-number-of-messages` | Maximum messages returned in one request, up to 10 |
| `--wait-time-seconds` | Long-polling duration, up to 20 seconds |
| `--visibility-timeout` | Optional per-receive visibility timeout override |
| `--message-system-attribute-names` | Requests SQS system attributes |
| `--message-attribute-names` | Requests custom message attributes |

### Long Polling

Long polling reduces empty responses by allowing SQS to wait for messages before returning.

A long-polling duration of up to 20 seconds is commonly used for worker processes.

Advantages include:

- Fewer unnecessary API requests.
- Lower empty-response frequency.
- Reduced polling overhead.
- More efficient worker operation.

Configure queue-level long polling:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes ReceiveMessageWaitTimeSeconds=20 \
  --region "$AWS_REGION"
```

Long polling does not guarantee that every receive request returns a message. Consumers must still handle empty responses.

### Visibility Timeout

When a consumer receives a message, SQS temporarily hides it from other consumers.

The visibility timeout provides a processing window.

If the consumer does not delete the message before the timeout expires, the message can become visible again and another consumer may receive it.

Configure the queue visibility timeout:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes VisibilityTimeout=60 \
  --region "$AWS_REGION"
```

Choose a timeout that reflects realistic processing duration.

If processing can exceed the timeout, extend it using `ChangeMessageVisibility`. Do not simply set an excessively long timeout because it delays recovery when a consumer crashes.

## Receive Messages Using Python and Boto3

### Basic SQS Consumer

```python
import json
import os

import boto3

sqs = boto3.client(
    "sqs",
    region_name=os.environ["AWS_REGION"],
)

queue_url = os.environ["SQS_QUEUE_URL"]


def process_event(event: dict) -> None:
    event_type = event["event_type"]

    if event_type == "order.created":
        print(f"Processing order: {event['order_id']}")
    else:
        raise ValueError(
            f"Unsupported event type: {event_type}"
        )


def consume_messages() -> None:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=[
            "ApproximateReceiveCount",
        ],
    )

    for message in response.get("Messages", []):
        receipt_handle = message["ReceiptHandle"]

        try:
            event = json.loads(message["Body"])
            process_event(event)

        except Exception:
            # Leave the message undeleted so SQS can retry it.
            raise

        else:
            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
            )


if __name__ == "__main__":
    consume_messages()
```

This is a minimal processing example. A production worker should isolate failures per message, implement durable idempotency, log structured metadata, and avoid terminating the entire batch because one message fails.

### Batch Processing and Partial Failures

SQS can return up to 10 messages per receive operation.

A worker should process each message independently unless the business operation requires batch-level atomicity.

```python
import json
import logging
import os

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client(
    "sqs",
    region_name=os.environ["AWS_REGION"],
)

queue_url = os.environ["SQS_QUEUE_URL"]


def process_event(event: dict) -> None:
    event_type = event["event_type"]

    if event_type == "order.created":
        logger.info(
            "Processing order",
            extra={"order_id": event["order_id"]},
        )
        return

    raise ValueError(f"Unsupported event type: {event_type}")


def consume_batch() -> None:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=[
            "ApproximateReceiveCount",
        ],
    )

    for message in response.get("Messages", []):
        receipt_handle = message["ReceiptHandle"]
        message_id = message["MessageId"]

        try:
            event = json.loads(message["Body"])
            process_event(event)

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={"message_id": message_id},
            )
            continue

        try:
            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
            )
        except Exception:
            logger.exception(
                "Failed to delete processed message",
                extra={"message_id": message_id},
            )
```

This approach prevents one failed message from stopping processing of the remaining messages in the batch.

However, a message whose processing fails remains in the queue and becomes eligible for retry after its visibility timeout expires.

## Processing SNS Messages with Raw Delivery Disabled

When raw message delivery is disabled, SNS sends an envelope to SQS.

The SQS message body contains JSON similar to:

```json
{
  "Type": "Notification",
  "MessageId": "example-message-id",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events",
  "Message": "{\"event_id\":\"evt-1001\",\"event_type\":\"order.created\"}",
  "Timestamp": "2026-11-22T10:00:00.000Z"
}
```

The consumer must parse the outer SNS envelope and then parse the `Message` field.

```python
import json


def extract_event(sqs_message: dict) -> dict:
    envelope = json.loads(sqs_message["Body"])

    if envelope.get("Type") != "Notification":
        raise ValueError("Unexpected SNS notification envelope")

    return json.loads(envelope["Message"])
```

When raw delivery is enabled, the body contains the original event directly:

```python
def extract_raw_event(sqs_message: dict) -> dict:
    return json.loads(sqs_message["Body"])
```

Do not make consumers depend on one message format without explicitly documenting the subscription configuration.

If multiple subscriptions use different raw-delivery settings, their consumers may need different parsing strategies.

## Implement Idempotent Message Processing

SQS Standard queues provide at-least-once delivery. A message may be delivered more than once.

For example:

1. A worker receives an event.
2. The worker updates PostgreSQL.
3. The worker crashes before deleting the SQS message.
4. The visibility timeout expires.
5. Another worker receives the same event.

Without idempotency, the business operation may execute twice.

### Database-Based Idempotency

Use the event ID as a durable deduplication key.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Process the event and record its identifier in the same database transaction as the business operation.

```python
from django.db import IntegrityError, transaction

from app.models import Order, ProcessedEvent


def process_order_created(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
                event_type=event["event_type"],
            )
        except IntegrityError:
            return

        Order.objects.filter(
            id=event["order_id"]
        ).update(
            status="created"
        )
```

The processed-event record and business update must share the same transaction. If the business update fails, the processed-event record must roll back as well.

In production, ensure the idempotency record is scoped appropriately and that duplicate handling is explicit.

### Idempotency with External Services

A database transaction cannot atomically include an external payment gateway or third-party API.

For external side effects:

- Use the event ID as the external idempotency key where supported.
- Persist operation state before and after the external call.
- Make retries safe.
- Reconcile uncertain outcomes.
- Avoid assuming a network timeout means the external operation failed.

## Retry and Dead-Letter Queue Handling

Messages that repeatedly fail processing should not remain in the primary queue indefinitely.

Configure a dead-letter queue (DLQ) and a redrive policy.

Example redrive policy:

```json
{
  "deadLetterTargetArn": "SQS_DLQ_ARN",
  "maxReceiveCount": 5
}
```

Apply it:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes file://redrive-policy-attributes.json \
  --region "$AWS_REGION"
```

The attributes file should contain:

```json
{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"SQS_DLQ_ARN\",\"maxReceiveCount\":\"5\"}"
}
```

Replace `SQS_DLQ_ARN` with the actual DLQ ARN.

A DLQ helps isolate poison messages and supports controlled investigation and replay.

Distinguish between two failure paths:

| Failure | Handling mechanism |
|---|---|
| SNS cannot deliver to a subscription endpoint | SNS subscription delivery retries and subscription DLQ where supported |
| SQS message reaches a consumer but repeatedly fails processing | SQS redrive policy and consumer DLQ |

These mechanisms solve different problems and should be monitored independently.

## Handling FIFO Messages

SNS FIFO topics support ordered message delivery within message groups and deduplication features.

Publishing to a FIFO topic requires a message group ID.

Example:

```python
import json
import os

import boto3

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)

response = sns.publish(
    TopicArn=os.environ["SNS_FIFO_TOPIC_ARN"],
    Message=json.dumps({
        "event_id": "evt-2001",
        "event_type": "order.updated",
        "order_id": "ORD-2001",
    }),
    MessageGroupId="ORD-2001",
    MessageDeduplicationId="evt-2001",
)

print(response["MessageId"])
```

### Message Group ID

Messages with the same group ID are processed in order within that group.

Use a business entity identifier when ordering is required for that entity.

Examples:

- `order_id` for order lifecycle events.
- `customer_id` for customer-specific events.
- `account_id` for account ledger operations.

Avoid using a single global group ID unless global serialization is intentional. It can limit concurrency.

### Message Deduplication ID

The deduplication ID identifies messages for FIFO deduplication.

SNS FIFO supports content-based deduplication when configured. Alternatively, provide an explicit deduplication ID.

Deduplication has a bounded time window and is not a substitute for durable application-level idempotency.

## Error Handling and Retry Strategy

A production consumer should distinguish between transient and permanent failures.

| Failure type | Example | Recommended behavior |
|---|---|---|
| Transient | Database unavailable | Retry |
| Rate limit | External API returns throttling | Backoff and retry |
| Permanent validation | Invalid event schema | Route for investigation or DLQ |
| Missing dependency | Referenced entity not yet available | Retry if eventual consistency is expected |
| Unauthorized | IAM or external API permission failure | Alert and investigate |
| Duplicate event | Previously processed event ID | Treat as successful no-op |

Use bounded retries with exponential backoff and jitter for application-level retry loops.

Avoid repeatedly retrying permanent failures without changing the input or configuration.

For SQS, coordinate application retries with the visibility timeout and queue redrive policy. A message that is not deleted becomes visible again after the timeout.

## Message Size and Large Payloads

SNS supports messages up to its documented message-size limit, currently 256 KB for a published message.

For larger payloads, store the data in Amazon S3 and publish a reference.

Example event:

```json
{
  "event_id": "evt-3001",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "bucket": "application-documents",
  "object_key": "orders/ORD-3001/document.pdf",
  "content_type": "application/pdf"
}
```

The consumer retrieves the object from S3 using its own IAM permissions.

Consider:

- Object lifecycle and retention.
- Encryption and bucket policies.
- Object versioning where required.
- Access control between publisher and subscriber.
- Object deletion and event replay behavior.
- Avoiding long-lived public URLs.

A reference-based event is more efficient than repeatedly transmitting large payloads to multiple subscribers.

## Security Considerations

### Publisher Authorization

Grant publishers only the permission to publish to the intended topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrderEvents",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  ]
}
```

Do not grant broad SNS administrative permissions to application workloads.

### Consumer Authorization

The SQS consumer requires permission to:

- Receive messages.
- Delete messages.
- Change visibility when required.
- Inspect queue attributes if operationally necessary.

A minimal policy for ordinary consumption:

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
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-inventory"
    }
  ]
}
```

Add `sqs:ChangeMessageVisibility` if the worker extends message visibility.

### Sensitive Payloads

Do not publish:

- Passwords.
- Access tokens.
- Private keys.
- Unnecessary personal information.
- Full payment credentials.

Prefer publishing references to protected records rather than duplicating sensitive data across multiple services.

Use encryption at rest, TLS, restrictive IAM policies, and appropriate retention controls.

## Scalability and Performance

SNS and SQS scale independently, but the consumer architecture must be designed for downstream capacity.

### Consumer Concurrency

For SQS-backed workers, increase processing concurrency based on:

- Queue depth.
- Age of the oldest message.
- Average processing duration.
- Database connection capacity.
- Downstream API limits.
- Worker CPU and memory utilization.

Do not scale workers solely based on visible queue depth. Messages currently being processed are not visible, so monitor both visible and in-flight messages.

### Batch Size

Receiving up to 10 messages per request reduces API overhead.

However, larger batches increase:

- Worker memory consumption.
- Processing time per batch.
- Potential duplicate work after worker failure.
- Visibility timeout requirements.

Use a batch size that matches the processing model and downstream capacity.

### Backpressure

SQS acts as a buffer between SNS delivery and consumer processing.

When consumers are slower than publishers, the queue grows rather than forcing publishers to wait for every consumer.

Monitor queue age and establish scaling or alerting thresholds before backlog growth becomes an operational incident.

### Connection and Resource Management

For Python workers:

- Reuse Boto3 clients within each process.
- Use bounded concurrency.
- Avoid unbounded task creation.
- Manage database connection pools.
- Apply timeouts to external API calls.
- Handle worker shutdown gracefully.
- Ensure visibility timeouts account for realistic processing duration.

## Monitoring and Observability

Use CloudWatch metrics for both SNS and SQS.

### SNS Metrics

Important SNS metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages accepted for publication |
| `NumberOfNotificationsDelivered` | Number of successful deliveries |
| `NumberOfNotificationsFailed` | Number of failed deliveries |
| `PublishSize` | Published message size |

Metric availability and dimensions depend on the protocol and service configuration.

### SQS Metrics

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesSent` | Messages delivered to the queue |
| `NumberOfMessagesReceived` | Receive operations that returned messages |
| `NumberOfMessagesDeleted` | Messages deleted from the queue |

SQS metrics are approximate and should be interpreted as operational indicators rather than exact transactional counts.

### Application-Level Metrics

Track application metrics that CloudWatch service metrics cannot fully represent:

- Events successfully processed.
- Events rejected by validation.
- Duplicate events detected.
- Processing duration.
- Business operation failures.
- External API retry count.
- DLQ replay count.

Include the event ID, message ID, and relevant correlation identifiers in structured logs.

Avoid logging sensitive message payloads.

## Testing Message Publishing and Consumption

### Unit Testing the Publisher

Mock the SNS client to verify the publication contract.

```python
from unittest.mock import Mock

from publisher import SNSPublisher


def test_publish_sends_message():
    client = Mock()
    client.publish.return_value = {
        "MessageId": "sns-message-1"
    }

    publisher = SNSPublisher.__new__(SNSPublisher)
    publisher.topic_arn = "arn:aws:sns:region:account:topic"
    publisher.client = client

    message_id = publisher.publish({
        "event_id": "evt-1",
        "event_type": "order.created",
    })

    assert message_id == "sns-message-1"

    client.publish.assert_called_once()
```

The test verifies that the publisher invokes SNS and returns its message ID. Add assertions for the exact topic ARN, payload serialization, and message attributes.

### Consumer Testing

Test the consumer independently from AWS infrastructure.

Important cases include:

- Valid event processing.
- Invalid JSON.
- Unsupported event types.
- Missing required fields.
- Duplicate event IDs.
- Database failures.
- External service timeouts.
- Successful deletion after processing.
- No deletion after failed processing.

### Integration Testing

Use a dedicated AWS test account or isolated test resources.

Validate:

1. Topic creation.
2. SQS queue policy.
3. Subscription creation.
4. Message publication.
5. Delivery to every intended queue.
6. Filter policy behavior.
7. Consumer processing.
8. DLQ behavior.
9. Cleanup.

LocalStack can help with fast local integration tests, but validate critical IAM, delivery, encryption, and service behavior in AWS before production deployment.

## Production Best Practices

- Use a versioned event schema with a stable event ID.
- Prefer a transactional outbox for important database-backed business events.
- Use SNS for fan-out and SQS for durable asynchronous consumption.
- Enable long polling for SQS consumers.
- Tune visibility timeout using actual processing duration.
- Implement durable idempotency before adding worker concurrency.
- Separate transient failures from permanent failures.
- Configure and monitor DLQs.
- Use least-privilege IAM permissions and encrypted resources where required.
- Monitor both SNS delivery and SQS processing.
- Keep message payloads small and use S3 references for large objects.
- Test duplicate delivery, consumer crashes, and downstream outages.

## Common Mistakes

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Treating SNS publish success as consumer success | Publication and processing are separate stages | Track delivery and processing independently |
| Ignoring duplicate delivery | Business operations may execute multiple times | Use durable event-ID idempotency |
| Deleting before processing completes | Failed work may be permanently lost | Delete only after successful processing |
| Setting an insufficient visibility timeout | Another worker may receive the same message while processing continues | Tune timeout or extend visibility |
| Ignoring message attributes | Subscription filters may not match | Keep publisher attributes aligned with filter policies |
| Using unbounded worker concurrency | Database and external services can become overloaded | Apply bounded concurrency and backpressure |
| Retrying permanent failures indefinitely | Poison messages consume resources | Use validation and DLQs |
| Publishing large payloads | Increases delivery overhead and can exceed message limits | Store large objects in S3 |
| Creating Boto3 clients per request | Adds unnecessary client initialization overhead | Reuse clients within each process |
| Assuming FIFO deduplication replaces idempotency | Deduplication is bounded and does not cover every business failure | Keep application-level deduplication |

## Interview Questions

**How does SNS publish a message to multiple consumers?**

A publisher sends one message to an SNS topic. SNS evaluates each subscription and attempts delivery to matching endpoints independently.

**Does SNS guarantee that a Standard topic message is delivered exactly once?**

No. Duplicate delivery is possible. Consumers must be idempotent.

**What is the difference between SNS and SQS?**

SNS is a publish-subscribe distribution service. SQS is a message queue that stores messages until consumers retrieve and delete them.

**Why is long polling useful for SQS consumers?**

It reduces empty receive responses and unnecessary API requests by waiting for messages to become available.

**What happens if a consumer crashes after processing but before deleting a message?**

The message becomes visible after its visibility timeout expires and can be delivered again. Idempotent processing prevents duplicate business effects.

**How do you handle messages that repeatedly fail?**

Configure an SQS redrive policy with a DLQ, investigate failed messages, and replay them after resolving the underlying issue.

**Why use a transactional outbox with SNS?**

It prevents the database transaction and event publication from becoming independently committed operations. The outbox worker publishes committed events asynchronously, with idempotency handling duplicate publication.

**When should SNS FIFO be used?**

Use SNS FIFO when ordering within message groups and FIFO delivery behavior are required. Choose group identifiers that preserve ordering for the relevant business entity without unnecessarily serializing unrelated work.

**How do you scale SNS-backed consumers?**

Scale SQS workers based on queue depth, oldest-message age, processing duration, and downstream capacity. Apply bounded concurrency and backpressure.

## Key Takeaways

- SNS publishers should send versioned application events with stable event IDs and explicit metadata.
- SNS-to-SQS consumers must handle message envelopes, visibility timeouts, retries, and duplicate delivery correctly.
- Durable idempotency and transactional outbox publishing protect business workflows against crashes and partial failures.
- Consumer concurrency, long polling, visibility timeout, and DLQ configuration determine the reliability and throughput of the processing pipeline.
- Production observability must cover SNS publication, subscription delivery, SQS backlog, and application-level processing outcomes.