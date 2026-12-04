# 02- Publisher and Subscriber Decoupling

## Overview

Publisher and subscriber decoupling is a core architectural capability of Amazon Simple Notification Service (Amazon SNS). It allows backend services to publish events without knowing which services consume them, how those consumers are implemented, or when they process the events.

SNS acts as a managed publish-subscribe messaging layer. Publishers send messages to topics, and SNS distributes those messages to independently configured subscriptions.

This architecture reduces direct service dependencies, improves fault isolation, and allows new consumers to be introduced without modifying existing publishers.

In a microservices environment, decoupling is particularly valuable when multiple services need to react to the same business event.

For example, when an order is placed:

- The order service publishes an `OrderCreated` event.
- The inventory service reserves stock.
- The payment service initiates payment processing.
- The notification service sends a confirmation.
- The analytics service records the event.

The order service does not need to know whether these consumers exist or how they implement their processing logic.

## Why Publisher and Subscriber Decoupling Matters

Without messaging-based decoupling, services often communicate through synchronous HTTP or gRPC calls.

Consider an order service that directly invokes three downstream services:

```mermaid
flowchart TD
    A[Order Service] --> B[Inventory Service]
    A --> C[Payment Service]
    A --> D[Notification Service]
    A --> E[Analytics Service]
```

This architecture introduces several dependencies:

- The order service must know the downstream service endpoints.
- Changes to downstream APIs can affect the publisher.
- A slow downstream service can increase request latency.
- A downstream outage can cause the original request to fail.
- Adding another consumer requires modifying publisher logic.
- Retry and failure handling become distributed across application services.

SNS changes this interaction model.

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Topic: Order Events]
    B --> C[SQS Queue: Inventory]
    B --> D[SQS Queue: Payments]
    B --> E[SQS Queue: Notifications]
    B --> F[SQS Queue: Analytics]
    C --> G[Inventory Service]
    D --> H[Payment Service]
    E --> I[Notification Service]
    F --> J[Analytics Service]
```

The publisher depends on the event contract and SNS topic rather than individual consumers.

This provides:

- **Temporal decoupling:** Consumers do not need to be available when the publisher sends an event, provided the configured delivery path can accept and retain it.
- **Deployment decoupling:** Consumers can be deployed independently.
- **Technology decoupling:** Publishers and subscribers can use different languages and frameworks.
- **Operational isolation:** Each consumer can have its own queue, retry policy, and dead-letter queue.
- **Extensibility:** New subscribers can be added without changing publisher implementation.

Decoupling does not eliminate all dependencies. Publishers and subscribers still depend on shared event contracts, delivery configuration, and infrastructure policies.

## How SNS Enables Decoupling

SNS provides a managed fan-out mechanism.

The publisher sends a message to a topic. SNS identifies the topic's subscriptions and attempts to deliver the message to each eligible endpoint.

A subscription represents a delivery relationship between an SNS topic and an endpoint.

Supported subscription protocols include:

| Protocol | Typical use case | Delivery behavior |
|---|---|---|
| Amazon SQS | Asynchronous service processing | Message is delivered to a queue |
| AWS Lambda | Event-driven execution | SNS invokes the configured function |
| HTTPS | External services and webhooks | SNS sends an HTTP POST request |
| Email | Operational notifications | SNS sends email notifications |
| SMS | Mobile notifications | SNS sends SMS messages |
| Firehose | Streaming delivery pipelines | SNS delivers messages to a Firehose delivery stream |

For backend microservices, SNS-to-SQS is generally a strong default when consumers need independent buffering, retries, and processing control.

### Publisher lifecycle

The publisher performs the following operations:

1. Creates or obtains the SNS topic ARN.
2. Constructs a business event.
3. Serializes the event into a supported message format.
4. Publishes the message to SNS.
5. Receives a publish response containing the SNS message identifier.

The publisher does not synchronously wait for subscribers to complete their business operations.

### Subscriber lifecycle

For an SNS-to-SQS subscription:

1. SNS receives a published message.
2. SNS evaluates the subscription configuration and any applicable filter policy.
3. SNS delivers the message to the subscribed SQS queue.
4. The consumer polls the queue.
5. The consumer processes the message.
6. The consumer deletes the message after successful processing.

The consumer's processing lifecycle is independent of the publisher's request lifecycle.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant SNS as SNS Topic
    participant Q as SQS Queue
    participant C as Consumer

    P->>SNS: Publish event
    SNS-->>P: Publish response
    SNS->>Q: Deliver event
    Q-->>SNS: Delivery accepted
    C->>Q: ReceiveMessage
    Q-->>C: Event payload
    C->>C: Execute business operation
    C->>Q: DeleteMessage
```

The SNS publish response confirms that SNS accepted the publish request. It does not confirm that every subscriber received the event or completed its business operation.

Similarly, successful SNS delivery to SQS means the message reached the queue, not that the consumer processed it successfully.

## Choosing the Right Communication Pattern

SNS is not a replacement for every synchronous communication pattern. The choice depends on whether the caller needs an immediate result or whether downstream processing can happen asynchronously.

| Requirement | Recommended approach |
|---|---|
| Caller needs an immediate response | REST or gRPC |
| One producer distributes events to multiple independent consumers | SNS |
| One consumer group processes competing messages | SQS |
| Multiple independent consumers need the same event | SNS with one SQS queue per consumer |
| Ordered processing within message groups | SNS FIFO with SQS FIFO, where supported and configured |
| High-volume event streaming with replay and partition-based processing | Amazon Kinesis or Kafka |
| Background execution with task lifecycle management | Celery or SQS-based workers |

### SNS versus direct SQS

These services solve related but different problems.

**Direct SQS publishing**

```mermaid
flowchart LR
    A[Order Service] --> B[SQS Queue]
    B --> C[Order Worker]
```

Use direct SQS when a message represents work that should be consumed by workers competing for messages from the same queue.

**SNS with multiple SQS subscriptions**

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Topic]
    B --> C[SQS Inventory Queue]
    B --> D[SQS Payment Queue]
    B --> E[SQS Notification Queue]
```

Use SNS fan-out when independent consumers must each receive their own copy of an event.

A common mistake is to attach multiple workers to one SQS queue and expect every worker to receive every message. SQS distributes messages among competing consumers. It does not broadcast each message to every consumer.

## Designing Independent Subscribers

A decoupled architecture requires subscribers to have independent operational boundaries.

Each consumer should be able to:

- Process messages without relying on another subscriber.
- Scale independently according to its workload.
- Retry failed processing without affecting other consumers.
- Maintain its own dead-letter queue.
- Deploy without requiring coordinated publisher deployments.
- Monitor its own processing health.
- Handle duplicate messages safely.

### One SQS queue per independent consumer

Consider an order-processing system with four subscribers.

| Consumer | Responsibility | Queue |
|---|---|---|
| Inventory service | Reserve stock | `order-inventory-queue` |
| Payment service | Initiate payment | `order-payment-queue` |
| Notification service | Send customer notifications | `order-notification-queue` |
| Analytics service | Update reporting data | `order-analytics-queue` |

Each queue receives an independent copy of the published event.

This prevents a slow analytics consumer from directly blocking inventory or payment processing.

Each queue can use different:

- Visibility timeout settings.
- Message retention periods.
- Dead-letter queues.
- Consumer concurrency limits.
- Monitoring thresholds.
- IAM permissions.

### Shared queue versus independent queues

| Design | Behavior | Appropriate use |
|---|---|---|
| One SQS queue with multiple workers | Workers compete for messages | Horizontal scaling of one logical consumer |
| SNS topic with multiple SQS queues | Each queue receives its own copy | Independent business consumers |
| Multiple SNS subscriptions using different protocols | SNS delivers to different endpoint types | Heterogeneous event consumers |

Do not create separate queues merely because multiple worker processes exist. Separate queues are justified when consumers have independent responsibilities, failure policies, scaling requirements, or ownership boundaries.

## Event Contract Design

Decoupling at the infrastructure level is insufficient if publishers and subscribers are tightly coupled through unstable payload structures.

An event contract defines the structure and meaning of the message exchanged between services.

A good event contract should be:

- Explicit and versioned.
- Independent of internal database models.
- Stable across service deployments.
- Backward-compatible where possible.
- Self-describing.
- Suitable for asynchronous processing.

### Recommended event envelope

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
    "total_amount": 1499.00,
    "currency": "INR"
  }
}
```

Important fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable application-generated event identifier |
| `event_type` | Identifies the business event |
| `schema_version` | Defines the event payload version |
| `occurred_at` | Indicates when the business event occurred |
| `producer` | Identifies the originating service |
| `correlation_id` | Connects related operations across services |
| `data` | Contains event-specific business information |

Avoid publishing complete ORM model representations or database rows. Doing so exposes internal implementation details and makes consumers dependent on the publisher's storage model.

### Event versus command

An event communicates something that has already happened.

```json
{
  "event_type": "order.created",
  "data": {
    "order_id": "ord_12345"
  }
}
```

A command requests that another component perform an action.

```json
{
  "command_type": "payment.initiate",
  "data": {
    "order_id": "ord_12345",
    "amount": 1499.00
  }
}
```

This distinction matters because events describe facts, whereas commands express intent.

SNS is particularly suitable for broadcasting events to multiple interested consumers. Commands are often better represented through a targeted queue or service API, depending on the required processing semantics.

## Implementing a Decoupled Publisher with Python

The publisher should be responsible for constructing and publishing a valid event. It should not contain subscriber-specific logic.

The following example uses Boto3 and an application-level event contract.

### Publisher implementation

```python
import json
import logging
from datetime import datetime, timezone
from uuid import uuid4

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

sns = boto3.client(
    "sns",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        },
    ),
)

ORDER_EVENTS_TOPIC_ARN = "arn:aws:sns:ap-south-1:123456789012:order-events"


def publish_order_created(
    *,
    order_id: str,
    customer_id: str,
    total_amount: float,
) -> str:
    event = {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
        "producer": "order-service",
        "data": {
            "order_id": order_id,
            "customer_id": customer_id,
            "total_amount": total_amount,
            "currency": "INR",
        },
    }

    try:
        response = sns.publish(
            TopicArn=ORDER_EVENTS_TOPIC_ARN,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "order.created",
                },
            },
        )

        message_id = response["MessageId"]

        logger.info(
            "Published order event",
            extra={
                "event_id": event["event_id"],
                "sns_message_id": message_id,
                "order_id": order_id,
            },
        )

        return message_id

    except Exception:
        logger.exception(
            "Failed to publish order event",
            extra={
                "event_id": event["event_id"],
                "order_id": order_id,
            },
        )
        raise
```

Production considerations:

- Load the topic ARN from environment-specific configuration rather than hardcoding it.
- Use IAM roles instead of static AWS credentials.
- Generate the application event ID before publishing.
- Use structured logs and avoid logging sensitive payload data.
- Configure network timeouts and SDK retries.
- Validate the event against its schema before publishing.
- Do not assume a successful API response means downstream business processing completed.

For financial values, use `Decimal` or integer minor units rather than binary floating-point arithmetic. The example uses a floating-point field only to keep the payload structure concise.

### Publisher configuration

A deployment can provide the topic ARN through an environment variable:

```python
import os

ORDER_EVENTS_TOPIC_ARN = os.environ["ORDER_EVENTS_TOPIC_ARN"]
```

For Docker or Kubernetes deployments, inject environment-specific configuration through the deployment configuration or a managed secrets/configuration mechanism.

The application should not require code changes when moving between development, staging, and production topics.

## Implementing Independent Subscribers

Each subscriber should consume messages from its own queue and implement its own business logic.

For example:

- Inventory consumer reserves stock.
- Payment consumer initiates payment.
- Notification consumer sends a confirmation.

These consumers share an event contract but not processing responsibilities.

### SQS consumer example

```python
import json
import logging
import os

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs")

QUEUE_URL = os.environ["ORDER_INVENTORY_QUEUE_URL"]


def process_order_created(event: dict) -> None:
    event_type = event.get("event_type")
    schema_version = event.get("schema_version")
    data = event.get("data", {})

    if event_type != "order.created":
        raise ValueError(f"Unsupported event type: {event_type}")

    if schema_version != 1:
        raise ValueError(
            f"Unsupported schema version: {schema_version}"
        )

    order_id = data["order_id"]
    customer_id = data["customer_id"]

    # Execute the inventory reservation using an idempotent
    # business operation.
    logger.info(
        "Processing inventory reservation",
        extra={
            "event_id": event["event_id"],
            "order_id": order_id,
            "customer_id": customer_id,
        },
    )


def poll_messages() -> None:
    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=60,
            )

            for message in response.get("Messages", []):
                receipt_handle = message["ReceiptHandle"]

                try:
                    event = json.loads(message["Body"])
                    process_order_created(event)

                    sqs.delete_message(
                        QueueUrl=QUEUE_URL,
                        ReceiptHandle=receipt_handle,
                    )

                except (ValueError, KeyError, json.JSONDecodeError):
                    logger.exception(
                        "Message contains an invalid event payload"
                    )
                    # Do not delete. The queue's redrive policy
                    # determines when the message moves to its DLQ.

                except Exception:
                    logger.exception(
                        "Failed to process order event"
                    )
                    # Do not delete. The message can be retried.

        except (BotoCoreError, ClientError):
            logger.exception("SQS polling failed")
```

This example demonstrates the basic processing boundary. A production worker should additionally implement:

- Durable idempotency.
- Database transaction management.
- Controlled concurrency.
- Graceful shutdown.
- Explicit error classification.
- Visibility-timeout management for long-running work.
- Metrics and tracing.
- Poison-message handling.
- A bounded polling and retry strategy.

A message should be deleted only after its business operation has been durably completed or safely recorded for later processing.

### SNS envelope handling

When SNS delivers a message to SQS, the SQS message body normally contains an SNS notification envelope. The actual application event is inside the envelope's `Message` field.

The consumer must therefore account for the delivery format.

```python
import json


def extract_sns_event(sqs_body: str) -> dict:
    notification = json.loads(sqs_body)

    if notification.get("Type") != "Notification":
        raise ValueError("Unexpected SNS notification envelope")

    message = notification.get("Message")

    if not isinstance(message, str):
        raise ValueError("SNS notification has no valid Message field")

    event = json.loads(message)

    if not isinstance(event, dict):
        raise ValueError("Application event must be a JSON object")

    return event
```

If SNS raw message delivery is enabled for the SQS subscription, the SQS message body contains the published message directly rather than the SNS notification envelope.

The consumer implementation must match the subscription configuration. Do not assume both formats are interchangeable.

## Decoupling Django and FastAPI Services

SNS can provide a common event distribution layer for services implemented using different backend frameworks.

For example:

```mermaid
flowchart TD
    A[Django Order API] --> B[SNS: Order Events]
    B --> C[SQS: Inventory]
    B --> D[SQS: Payment]
    B --> E[SQS: Notification]
    C --> F[Python Inventory Worker]
    D --> G[FastAPI Payment Service]
    E --> H[Notification Worker]
```

The Django application publishes an event after an order is created. The FastAPI payment service and other consumers process their respective queue messages independently.

### Django publisher integration

A basic integration can use a service-layer function:

```python
from django.conf import settings
import boto3


sns = boto3.client("sns")


def publish_order_event(event: dict) -> str:
    response = sns.publish(
        TopicArn=settings.ORDER_EVENTS_TOPIC_ARN,
        Message=json.dumps(event),
    )

    return response["MessageId"]
```

In a real application, keep AWS publishing logic outside Django views and use a dedicated service or infrastructure adapter.

### Avoid publishing before transaction commit

A critical consistency problem occurs when an application publishes an event before its database transaction commits.

Consider this sequence:

1. Django creates an order.
2. Django publishes `order.created`.
3. SNS successfully distributes the event.
4. The database transaction rolls back.

Subscribers may now process an event describing an order that does not exist.

Publishing only after a successful transaction commit reduces this risk, but it does not eliminate the database-to-SNS dual-write problem.

### Using Django transaction.on_commit()

For simpler applications, Django's `transaction.on_commit()` can prevent publishing before a successful database commit.

```python
import json
import boto3

from django.conf import settings
from django.db import transaction


sns = boto3.client("sns")


def create_order_event(order):
    event = {
        "event_id": str(order.event_id),
        "event_type": "order.created",
        "schema_version": 1,
        "data": {
            "order_id": str(order.id),
            "customer_id": str(order.customer_id),
        },
    }

    transaction.on_commit(
        lambda: sns.publish(
            TopicArn=settings.ORDER_EVENTS_TOPIC_ARN,
            Message=json.dumps(event),
        )
    )
```

This ensures that the callback runs only after the transaction commits.

However, a process crash or network failure after the database commit but before successful publication can still result in a lost event.

For business-critical event delivery, use the transactional outbox pattern.

## Transactional Outbox Pattern

The transactional outbox pattern solves the dual-write problem between a relational database and a messaging system.

Instead of directly publishing an event during the business transaction, the application writes the event to an outbox table in the same database transaction as the business update.

A separate publisher process reads pending outbox records and publishes them to SNS.

```mermaid
flowchart TD
    A[Order API] --> B[Database Transaction]
    B --> C[Orders Table]
    B --> D[Outbox Table]
    D --> E[Outbox Publisher]
    E --> F[SNS Topic]
    F --> G[SQS Inventory Queue]
    F --> H[SQS Payment Queue]
    F --> I[SQS Notification Queue]
```

### Outbox table design

A PostgreSQL implementation might use:

```sql
CREATE TABLE outbox_events (
    id BIGSERIAL PRIMARY KEY,
    event_id UUID NOT NULL UNIQUE,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    schema_version INTEGER NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished
    ON outbox_events (created_at)
    WHERE published_at IS NULL;
```

The outbox record and business update must be committed in the same database transaction.

### Writing the outbox record

```python
from django.db import transaction


@transaction.atomic
def create_order(customer, items):
    order = Order.objects.create(
        customer=customer,
        status="PENDING",
    )

    event = {
        "event_id": str(order.event_id),
        "event_type": "order.created",
        "schema_version": 1,
        "data": {
            "order_id": str(order.id),
            "customer_id": str(customer.id),
        },
    }

    OutboxEvent.objects.create(
        event_id=event["event_id"],
        aggregate_id=order.id,
        event_type=event["event_type"],
        schema_version=event["schema_version"],
        payload=event,
    )

    return order
```

If the transaction fails, neither the order nor its outbox event is committed.

### Outbox publisher responsibilities

The publisher process should:

1. Identify unpublished events.
2. Claim a bounded batch of records.
3. Publish each event to SNS.
4. Mark successfully published events.
5. Retry failed publications.
6. Record attempts and operational failures.

When multiple publisher instances operate concurrently, use row locking and `FOR UPDATE SKIP LOCKED` to claim work safely.

```sql
BEGIN;

SELECT id, event_id, payload
FROM outbox_events
WHERE published_at IS NULL
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 100;

COMMIT;
```

In a complete implementation, keep the row locks for the claim and state transition in a controlled transaction. Avoid holding database locks while making slow network calls.

A common approach is to claim records with a lease or status field, commit the claim, publish outside the transaction, and then update the publication status. Expired claims must be recoverable after publisher crashes.

### Outbox delivery semantics

The outbox pattern provides durable event publication intent, but it does not provide exactly-once delivery.

Consider this failure:

1. The publisher sends an event to SNS.
2. SNS accepts the event.
3. The publisher crashes before updating `published_at`.
4. The publisher restarts and publishes the same event again.

This creates a duplicate delivery.

Subscribers must use application-level idempotency based on the stable `event_id`.

The outbox pattern is particularly useful for:

- Order processing.
- Payment workflows.
- Inventory updates.
- Financial transactions.
- Multi-service business workflows.
- Any operation where database state and event publication must remain consistent.

## Failure Isolation and Independent Retry Policies

Decoupling is only effective when failures in one subscriber do not unnecessarily affect other subscribers.

With SNS and independent SQS queues, each consumer has its own processing and recovery lifecycle.

```mermaid
flowchart TD
    A[SNS Order Topic] --> B[SQS Inventory]
    A --> C[SQS Payment]
    A --> D[SQS Notification]

    B --> E[Inventory Worker]
    C --> F[Payment Worker]
    D --> G[Notification Worker]

    E --> H[Inventory DLQ]
    F --> I[Payment DLQ]
    G --> J[Notification DLQ]
```

For example:

- Inventory processing may fail because a database is temporarily unavailable.
- Payment processing may fail because an external payment provider is unavailable.
- Notification processing may fail because an email provider rejects a request.

These failures should not require the order service to repeat the original operation.

### Retry boundaries

There are multiple delivery and processing boundaries:

| Boundary | Failure example | Recovery mechanism |
|---|---|---|
| Publisher to SNS | Network failure or authorization error | Publisher retry and durable outbox |
| SNS to SQS | Queue policy denies delivery | SNS delivery retry and subscription DLQ |
| SQS to consumer | Worker unavailable | SQS message visibility and redelivery |
| Consumer business operation | Database or provider failure | Consumer retry and SQS redrive policy |
| External side effect | Provider timeout with ambiguous result | Provider idempotency key and reconciliation |

An SNS subscription DLQ and an SQS consumer DLQ solve different problems.

- An SNS subscription DLQ captures messages SNS could not successfully deliver to the subscribed endpoint after its delivery attempts.
- An SQS consumer DLQ captures messages that reached the queue but repeatedly failed consumer processing.

Both may be required in a production SNS-to-SQS architecture.

### Consumer idempotency

SNS and SQS Standard delivery can produce duplicate messages. A consumer must not assume that each event is processed exactly once.

Use a stable application event ID and a durable idempotency mechanism.

For database-backed consumers, a common pattern is:

1. Start a database transaction.
2. Insert the event ID into a processed-events table with a unique constraint.
3. Apply the business update.
4. Commit the transaction.
5. Delete the SQS message.

If the event ID already exists, the consumer can safely treat the message as already processed, provided the original business transaction committed atomically with the idempotency record.

For external operations such as payment processing, use the provider's idempotency mechanism where available.

## Managing Subscriber Evolution

A major advantage of decoupling is the ability to add, remove, or modify subscribers independently.

However, subscriber lifecycle changes must be handled carefully.

### Adding a new subscriber

Suppose a reporting service needs to consume order events.

The required changes are:

1. Create a new SQS queue.
2. Create an SNS subscription.
3. Configure the queue policy to allow delivery from the intended SNS topic.
4. Configure filtering if the subscriber only needs certain event types.
5. Deploy the reporting consumer.
6. Monitor delivery and processing metrics.

The order service does not need to change.

A newly created subscription normally receives future messages. SNS does not automatically replay historical messages published before the subscription existed.

If historical backfill is required, use an explicit replay or backfill mechanism, such as an event archive in S3 or another durable event store.

### Removing a subscriber

Removing a subscriber requires more than deleting its SNS subscription.

Before removal:

- Confirm the consumer is no longer required.
- Check for messages still pending in its SQS queue.
- Review its DLQ.
- Preserve required audit or replay data.
- Remove unused IAM permissions and infrastructure.
- Update monitoring and operational documentation.

Do not delete a queue containing unprocessed business events without an explicit recovery or data-disposition decision.

### Updating subscriber behavior

Consumers should be deployable independently, but event contracts must remain compatible during rolling deployments.

For example, adding an optional field is generally safer than renaming or removing an existing field.

| Change | Compatibility |
|---|---|
| Add an optional field | Usually backward-compatible |
| Add a new event type | Compatible if consumers ignore unsupported types safely |
| Remove an existing field | Potentially breaking |
| Rename a field | Breaking without a migration strategy |
| Change a field's data type | Potentially breaking |
| Change event semantics without changing the schema | Dangerous and difficult to detect |

Use explicit schema versions and contract tests to manage evolution.

For breaking changes, consider publishing a new event version or event type while allowing consumers to migrate independently.

## Message Filtering and Consumer Specialization

SNS subscription filter policies allow different subscribers to receive only relevant messages.

For example:

- Inventory receives `order.created` and `order.cancelled`.
- Payment receives `order.created` and `order.refunded`.
- Notifications receive selected order lifecycle events.
- Analytics receives all relevant order events.

Example subscription filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

Publishers can provide message attributes:

```python
sns.publish(
    TopicArn=ORDER_EVENTS_TOPIC_ARN,
    Message=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": event["event_type"],
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production",
        },
    },
)
```

Filtering reduces unnecessary deliveries and helps consumers remain specialized.

However:

- Filter policies are routing mechanisms, not security boundaries.
- A filter policy does not replace IAM permissions or queue policies.
- A filter policy must be tested against actual published attributes or message-body structure.
- A subscriber that needs all events should not depend on a restrictive filter.

## Security Boundaries in a Decoupled Architecture

Decoupling increases the number of communication boundaries. Each boundary needs explicit authorization.

### Publisher permissions

A publisher should receive only the permissions required to publish to its intended topic.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  ]
}
```

### SQS queue policy

For an SNS-to-SQS subscription, the queue policy must allow SNS to deliver messages.

Restrict the permission to the intended topic using `aws:SourceArn`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderTopicDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-inventory-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        }
      }
    }
  ]
}
```

For cross-account subscriptions, configure the topic and queue resource policies, subscription ownership, and required IAM permissions deliberately.

Additional security considerations:

- Use encryption at rest for SNS topics and SQS queues where required.
- Configure KMS key policies to permit the required publishing and delivery operations.
- Avoid including passwords, payment credentials, access tokens, or unnecessary personal information in event payloads.
- Use least-privilege roles for each publisher and consumer.
- Monitor changes to topic policies, subscriptions, and queue policies.
- Apply appropriate network controls to consumers and external HTTPS endpoints.

## Scalability and Backpressure

Publisher and subscriber decoupling allows each consumer to scale independently.

For example, analytics processing may require fewer workers than inventory processing. Separate queues allow each workload to use an appropriate concurrency level.

### Independent scaling

```mermaid
flowchart TD
    A[SNS Topic] --> B[SQS Inventory Queue]
    A --> C[SQS Analytics Queue]

    B --> D[Inventory Workers]
    C --> E[Analytics Workers]

    D --> F[Inventory Database]
    E --> G[Analytics Database]
```

Inventory workers can scale based on queue depth and processing latency without increasing analytics worker capacity.

### Backpressure

A queue absorbs temporary differences between message production and consumption rates.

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

This simplified model assumes reasonably consistent processing times and available downstream capacity. Real systems must also account for bursts, retries, throttling, and workload variability.

If publishers continuously produce messages faster than consumers can process them, the queue backlog grows.

Monitor:

- Approximate visible message count.
- Approximate age of the oldest message.
- Approximate in-flight message count.
- Consumer processing rate.
- Consumer error rate.
- Downstream database and API saturation.

Increasing worker concurrency without checking downstream capacity can move the bottleneck from SQS to PostgreSQL, Redis, or an external API.

### Scaling recommendations

- Scale consumers independently.
- Use bounded concurrency.
- Set queue visibility timeouts based on actual processing duration.
- Apply downstream rate limits.
- Use exponential backoff with jitter for transient failures.
- Avoid unlimited worker creation during traffic spikes.
- Use queue age and processing latency alongside queue depth when scaling.

## Observability and Distributed Tracing

Decoupled services make request tracing more challenging because message processing occurs outside the original HTTP request lifecycle.

A correlation ID should be propagated through the event envelope.

Example:

```json
{
  "event_id": "evt_01JABC123XYZ",
  "event_type": "order.created",
  "correlation_id": "req_01JABC123",
  "producer": "order-service",
  "data": {
    "order_id": "ord_12345"
  }
}
```

Every consumer should include relevant identifiers in its logs.

Recommended fields:

- `event_id`
- `event_type`
- `correlation_id`
- `order_id`
- `consumer_name`
- `sns_message_id`, where available
- SQS message ID
- Processing duration
- Processing outcome

### Monitoring responsibilities

| Component | Monitoring focus |
|---|---|
| Publisher | Publish success, failures, latency, outbox backlog |
| SNS topic | Published messages, delivery failures, delivery latency |
| SQS queue | Visible messages, in-flight messages, oldest message age |
| Consumer | Processing rate, error rate, retries, processing duration |
| DLQ | Message count, oldest message age, redrive activity |
| Database | Connection pool saturation, transaction latency, query failures |
| External provider | Request failures, timeouts, rate limits, reconciliation backlog |

SNS delivery metrics and SQS queue metrics do not provide complete visibility into application-level processing.

Instrument consumers with application metrics and distributed tracing so that the full event lifecycle can be investigated.

## Infrastructure as Code

Messaging infrastructure should be managed through Terraform, AWS CDK, or CloudFormation rather than manually created resources.

The following Terraform example creates a topic, independent queues, and subscriptions.

```hcl
resource "aws_sns_topic" "order_events" {
  name = "order-events"

  tags = {
    Environment = "production"
    Service     = "order-platform"
  }
}

resource "aws_sqs_queue" "inventory" {
  name                      = "order-inventory-queue"
  message_retention_seconds = 345600
  visibility_timeout_seconds = 60

  tags = {
    Consumer = "inventory"
  }
}

resource "aws_sqs_queue" "payment" {
  name                      = "order-payment-queue"
  message_retention_seconds = 345600
  visibility_timeout_seconds = 120

  tags = {
    Consumer = "payment"
  }
}

resource "aws_sqs_queue_policy" "inventory" {
  queue_url = aws_sqs_queue.inventory.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrderTopicDelivery"
        Effect = "Allow"
        Principal = {
          Service = "sns.amazonaws.com"
        }
        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.inventory.arn
        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.order_events.arn
          }
        }
      }
    ]
  })
}

resource "aws_sqs_queue_policy" "payment" {
  queue_url = aws_sqs_queue.payment.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrderTopicDelivery"
        Effect = "Allow"
        Principal = {
          Service = "sns.amazonaws.com"
        }
        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.payment.arn
        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.order_events.arn
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  depends_on = [
    aws_sqs_queue_policy.inventory
  ]
}

resource "aws_sns_topic_subscription" "payment" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.payment.arn

  depends_on = [
    aws_sqs_queue_policy.payment
  ]
}
```

This is a baseline fan-out configuration. A production deployment should also include:

- Dedicated DLQs and redrive policies.
- Encryption and KMS configuration.
- Appropriate topic and queue policies.
- Subscription filter policies where required.
- CloudWatch alarms.
- IAM roles for publishers and consumers.
- Environment-specific naming and configuration.
- Terraform state management and deployment review.

### Deployment considerations

Deploy infrastructure and application changes in a compatible order.

A typical rollout is:

1. Create the SNS topic and subscriber queues.
2. Apply queue policies and subscriptions.
3. Deploy consumers.
4. Verify queue delivery and processing.
5. Deploy or enable publisher changes.
6. Monitor event flow and failure metrics.

This order reduces the risk of publishing events before the required consumers and infrastructure are ready.

For new subscribers, verify that the subscription is active and that queue policies permit delivery before relying on the new consumer.

## Common Anti-Patterns

| Anti-pattern | Why it is problematic | Better approach |
|---|---|---|
| Publisher calls every subscriber directly | Reintroduces synchronous coupling | Publish a business event to SNS |
| One SQS queue shared by independent consumers | Consumers compete instead of receiving independent copies | Use one queue per independent subscriber |
| Publishing before database commit | Subscribers may observe nonexistent business state | Use transaction hooks or an outbox |
| Assuming SNS publish means processing completed | Publish acceptance is not business completion | Track consumer-level processing |
| Assuming exactly-once delivery | Duplicate messages can occur | Implement durable idempotency |
| Embedding subscriber-specific logic in publishers | Publisher becomes coupled to consumer behavior | Keep publishers focused on event publication |
| Treating filters as security controls | Filtering does not authorize access | Use IAM and resource policies |
| Publishing internal ORM models | Exposes storage implementation and creates brittle contracts | Publish explicit event schemas |
| Deleting queues during subscriber removal | Can discard unprocessed events | Drain, archive, or explicitly dispose of messages |
| Scaling workers without downstream limits | Can overload databases and external APIs | Apply bounded concurrency and backpressure |
| Using only `transaction.on_commit()` for critical delivery | Publication can still fail after database commit | Use a transactional outbox |
| Ignoring schema compatibility | Independent deployments can break consumers | Version contracts and test compatibility |

## Production Engineering Checklist

### Publisher

- [ ] Publishes business events rather than internal database representations.
- [ ] Uses stable application-generated event IDs.
- [ ] Uses versioned event schemas.
- [ ] Does not contain subscriber-specific processing logic.
- [ ] Uses IAM roles and least-privilege permissions.
- [ ] Uses bounded SDK retries and network timeouts.
- [ ] Uses a transactional outbox when event loss is unacceptable.
- [ ] Logs event identifiers and correlation IDs.

### Subscriber

- [ ] Has an independent SQS queue when it represents an independent consumer.
- [ ] Processes events without depending on other subscribers.
- [ ] Implements durable idempotency.
- [ ] Deletes messages only after successful durable processing.
- [ ] Has appropriate visibility timeout and redrive configuration.
- [ ] Handles unsupported event versions and malformed messages explicitly.
- [ ] Uses bounded concurrency and downstream rate limits.
- [ ] Has a recovery process for DLQ messages.

### Architecture and operations

- [ ] Event contracts are documented and versioned.
- [ ] Breaking schema changes have a migration strategy.
- [ ] New subscriptions are tested before publisher rollout.
- [ ] Historical replay requirements are addressed separately.
- [ ] SNS subscription delivery failures are monitored.
- [ ] SQS queue age and backlog are monitored.
- [ ] Consumer-level metrics and tracing are available.
- [ ] Queue and topic policies restrict access to intended principals.
- [ ] Encryption requirements are implemented.
- [ ] Infrastructure is managed through version-controlled IaC.
- [ ] Recovery and replay procedures are documented and tested.

## Key Takeaways

- SNS decouples publishers from subscribers by distributing events through topics rather than requiring direct service-to-service calls.
- Use one SQS queue per independent consumer when each subscriber needs its own copy, retry policy, scaling behavior, and failure boundary.
- Treat event schemas as long-lived service contracts; use explicit versions, stable event IDs, and backward-compatible evolution.
- Use the transactional outbox pattern when database commits and event publication must remain consistent; consumers must still handle duplicate delivery.
- Production decoupling requires independent failure handling, least-privilege access, bounded concurrency, and end-to-end observability.