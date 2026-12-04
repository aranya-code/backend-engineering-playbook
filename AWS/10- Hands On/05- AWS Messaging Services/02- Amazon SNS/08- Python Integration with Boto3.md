# 08- Python Integration with Boto3

## Overview

Amazon Simple Notification Service (SNS) provides a publish-subscribe messaging model for distributing events across applications and services. Python applications commonly integrate with SNS through Boto3, the AWS SDK for Python.

Boto3 allows backend services to:

- Create and configure SNS topics.
- Publish application events.
- Attach message attributes.
- Manage subscriptions.
- Configure subscription filter policies.
- Publish messages to FIFO topics.
- Inspect topic and subscription configuration.
- Integrate SNS with SQS, Lambda, and other AWS services.

In production systems, SNS is typically used as part of an event-driven architecture. A Django or FastAPI application publishes events, SNS distributes them, and independent SQS-backed workers process them asynchronously.

This document focuses on application integration, SDK configuration, reliability, security, testing, and operational practices.

## Architecture

Consider an order-management platform with three independent consumers:

- Inventory service.
- Notification service.
- Analytics service.

The order service publishes an event to SNS. Each subscriber receives the event through its own SQS queue.

```mermaid
flowchart TD
    API["Order API<br/>Django / FastAPI"]
    DB[("PostgreSQL")]
    OUTBOX["Transactional Outbox"]
    WORKER["Outbox Publisher"]
    SNS["SNS Topic"]
    Q1["Inventory SQS"]
    Q2["Notification SQS"]
    Q3["Analytics SQS"]
    C1["Inventory Worker"]
    C2["Notification Worker"]
    C3["Analytics Worker"]

    API --> DB
    DB --> OUTBOX
    OUTBOX --> WORKER
    WORKER --> SNS

    SNS --> Q1
    SNS --> Q2
    SNS --> Q3

    Q1 --> C1
    Q2 --> C2
    Q3 --> C3
```

SNS handles distribution, while SQS provides durable buffering and independent consumption.

The publisher does not need to know which services consume the event. Each consumer can scale, retry, and fail independently.

## Prerequisites

### Install Boto3

Install Boto3 in the Python environment:

```bash
pip install boto3
```

For a reproducible project, pin compatible dependency versions using a lock file or dependency management tool.

Verify the installation:

```bash
python -c "import boto3; print(boto3.__version__)"
```

### Configure AWS Credentials

Boto3 uses the AWS credential provider chain.

Supported credential sources include:

- Environment variables.
- Shared AWS credentials and configuration files.
- IAM roles attached to EC2 instances.
- ECS task roles.
- EKS workload identity configurations.
- Other supported AWS credential providers.

For local development, configure a named profile:

```bash
aws configure --profile development
```

Set the profile and Region:

```bash
export AWS_PROFILE=development
export AWS_REGION=ap-south-1
```

Verify the identity:

```bash
aws sts get-caller-identity
```

Do not hardcode AWS access keys in Python source files or commit credentials to Git.

For production workloads, prefer IAM roles or workload identity over long-lived static credentials.

## Boto3 Client Configuration

### Create an SNS Client

The Boto3 SNS client exposes the SNS API operations.

```python
import boto3
import os

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)
```

The client uses the configured credential provider chain automatically.

### Configure a Session

A Boto3 session represents a configuration context containing credentials, Region, and related settings.

```python
import boto3

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sns = session.client("sns")
sqs = session.client("sqs")
```

Sessions are useful when an application needs explicit configuration or multiple AWS accounts and Regions.

### Configure Retry Behavior

AWS SDK retries help handle transient failures such as throttling and temporary service errors.

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "total_max_attempts": 5,
    },
    connect_timeout=3,
    read_timeout=10,
)

sns = boto3.client(
    "sns",
    region_name="ap-south-1",
    config=config,
)
```

Important settings:

| Setting | Purpose |
|---|---|
| `mode` | Selects retry behavior |
| `total_max_attempts` | Maximum total attempts, including the initial request |
| `connect_timeout` | Maximum time to establish a connection |
| `read_timeout` | Maximum time waiting for a response |

SDK retries do not replace application-level reliability.

A request may succeed on the AWS side while the response is lost. Retrying a Standard SNS publish can therefore result in duplicate messages. Use stable application event IDs and idempotent consumers.

## Create an SNS Topic

Boto3 provides `create_topic()` to create a topic.

```python
import boto3
import os

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)


def create_topic(name: str) -> str:
    response = sns.create_topic(
        Name=name,
    )

    return response["TopicArn"]


topic_arn = create_topic("order-events")

print(f"Topic ARN: {topic_arn}")
```

The response contains the topic ARN.

```text
arn:aws:sns:ap-south-1:123456789012:order-events
```

Creating a topic with an existing name and compatible attributes in the same account and Region returns the existing topic ARN.

For production infrastructure, prefer Terraform, CloudFormation, or AWS CDK rather than creating topics dynamically during application startup.

### Create an Encrypted Topic

SNS supports server-side encryption using AWS KMS.

```python
response = sns.create_topic(
    Name="order-events-encrypted",
    Attributes={
        "KmsMasterKeyId": "alias/order-events-key",
    },
)

encrypted_topic_arn = response["TopicArn"]
```

The configured KMS key must exist, and its key policy and IAM permissions must support the required SNS operations.

Do not assume that configuring encryption alone grants the application permission to use the key.

## Inspect Topic Configuration

### List Topics

```python
response = sns.list_topics()

for topic in response.get("Topics", []):
    print(topic["TopicArn"])
```

For large result sets, use the paginator:

```python
paginator = sns.get_paginator("list_topics")

for page in paginator.paginate():
    for topic in page.get("Topics", []):
        print(topic["TopicArn"])
```

### Retrieve Topic Attributes

```python
def get_topic_attributes(topic_arn: str) -> dict:
    response = sns.get_topic_attributes(
        TopicArn=topic_arn,
    )

    return response["Attributes"]


attributes = get_topic_attributes(topic_arn)

print(attributes)
```

Important topic attributes include:

| Attribute | Purpose |
|---|---|
| `TopicArn` | Unique topic identifier |
| `DisplayName` | Optional display name |
| `Policy` | Topic resource policy |
| `KmsMasterKeyId` | Configured KMS key |
| `FifoTopic` | Indicates FIFO topic configuration |
| `ContentBasedDeduplication` | FIFO content-based deduplication setting |

## Publish Messages to SNS

The `publish()` method sends a message to an SNS topic.

### Basic Message Publishing

```python
import json
import os
import boto3

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)

topic_arn = os.environ["SNS_TOPIC_ARN"]


def publish_event(event: dict) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
    )

    return response["MessageId"]


event = {
    "event_id": "evt-1001",
    "event_type": "order.created",
    "schema_version": 1,
    "order_id": "ORD-1001",
    "customer_id": "CUS-2001",
}

message_id = publish_event(event)

print(f"Published SNS message: {message_id}")
```

A successful response confirms that SNS accepted the publication request. It does not confirm that every subscriber received or processed the event.

### Publish with Message Attributes

Message attributes provide metadata separate from the message body.

They are commonly used for subscription filtering and message classification.

```python
import json


def publish_order_created(event: dict) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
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
```

Keep message attribute names and types consistent with subscription filter policies.

For SNS-to-SQS raw message delivery, at most 10 message attributes can be delivered. Design the event metadata contract accordingly.

### Publish with a Subject

The `Subject` parameter is optional and primarily useful for notification-oriented protocols.

```python
response = sns.publish(
    TopicArn=topic_arn,
    Subject="Order Created",
    Message=json.dumps(event),
)
```

For backend event processing, place business information in the message body rather than relying on the subject.

### Publish Structured Messages

SNS supports protocol-specific message structures.

```python
structured_message = {
    "default": "A new order has been created.",
    "email": "Your order was successfully created.",
    "http": json.dumps({
        "event_type": "order.created",
        "order_id": "ORD-1001",
    }),
}

response = sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(structured_message),
    MessageStructure="json",
)
```

A structured message must contain a `default` entry. Protocol-specific values must be valid strings.

For microservice communication, a shared versioned event schema is generally easier to maintain than multiple protocol-specific representations.

## Design a Production Event Contract

A backend event should contain enough information for consumers to process it independently.

Recommended fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable identifier for idempotency |
| `event_type` | Business event classification |
| `schema_version` | Event contract version |
| `aggregate_id` | Identifier of the business entity |
| `occurred_at` | Event creation timestamp |
| `data` | Event-specific information |

Example:

```json
{
  "event_id": "evt-2001",
  "event_type": "order.created",
  "schema_version": 1,
  "aggregate_id": "ORD-2001",
  "occurred_at": "2026-11-22T10:00:00Z",
  "data": {
    "customer_id": "CUS-2001",
    "total_amount": "2499.00",
    "currency": "INR"
  }
}
```

Use a stable event ID across publication retries. Do not generate a new event ID every time an existing outbox event is retried.

For monetary values, use integer minor units or decimal strings rather than binary floating-point representations.

## Create SQS Subscriptions Using Boto3

SNS can deliver messages to multiple endpoint types. For backend consumers, SQS is a common choice because it provides durable message storage and independent consumption.

### Subscribe an SQS Queue

```python
import os
import boto3

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)

topic_arn = os.environ["SNS_TOPIC_ARN"]
queue_arn = os.environ["SQS_QUEUE_ARN"]


response = sns.subscribe(
    TopicArn=topic_arn,
    Protocol="sqs",
    Endpoint=queue_arn,
    ReturnSubscriptionArn=True,
    Attributes={
        "RawMessageDelivery": "true",
    },
)

subscription_arn = response["SubscriptionArn"]

print(subscription_arn)
```

The SQS queue must authorize the SNS topic to call `sqs:SendMessage`.

Example queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderEventsTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "SQS_QUEUE_ARN",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "SNS_TOPIC_ARN"
        }
      }
    }
  ]
}
```

Replace the placeholders with actual ARNs.

For supported AWS-to-AWS subscriptions such as SQS, confirmation is generally handled automatically. HTTP/S and email endpoints require explicit confirmation.

### Configure Raw Message Delivery

Raw delivery sends the original published message to SQS instead of wrapping it in an SNS notification envelope.

```python
sns.set_subscription_attributes(
    SubscriptionArn=subscription_arn,
    AttributeName="RawMessageDelivery",
    AttributeValue="true",
)
```

With raw delivery enabled, consumers can parse the original event directly.

Without raw delivery, the SQS body contains an SNS notification envelope, and the consumer must extract the `Message` field.

### Configure Subscription Filtering

A filter policy allows a subscriber to receive only matching messages.

```python
import json

filter_policy = {
    "event_type": [
        "order.created",
        "order.cancelled",
    ]
}

sns.set_subscription_attributes(
    SubscriptionArn=subscription_arn,
    AttributeName="FilterPolicy",
    AttributeValue=json.dumps(filter_policy),
)
```

By default, SNS evaluates message attributes.

For JSON body filtering:

```python
sns.set_subscription_attributes(
    SubscriptionArn=subscription_arn,
    AttributeName="FilterPolicyScope",
    AttributeValue="MessageBody",
)
```

Filter policy changes can take time to propagate. They should not be used as an authorization or security boundary.

## Receive Messages from SQS Using Boto3

SNS does not provide a general-purpose polling API for application consumers.

For SNS-to-SQS architectures, applications receive messages using the SQS client.

### Create an SQS Client

```python
import boto3
import os

sqs = boto3.client(
    "sqs",
    region_name=os.environ["AWS_REGION"],
)

queue_url = os.environ["SQS_QUEUE_URL"]
```

### Receive Messages

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    MessageSystemAttributeNames=[
        "ApproximateReceiveCount",
    ],
)

messages = response.get("Messages", [])

for message in messages:
    print(message["Body"])
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `QueueUrl` | Target SQS queue |
| `MaxNumberOfMessages` | Maximum messages returned, up to 10 |
| `WaitTimeSeconds` | Long-polling duration, up to 20 seconds |
| `VisibilityTimeout` | Optional visibility timeout override |
| `MessageSystemAttributeNames` | Requests SQS system attributes |
| `MessageAttributeNames` | Requests custom message attributes |

### Long Polling

Long polling reduces unnecessary API requests by waiting for messages before returning.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

A 20-second wait is a common configuration for continuously running workers.

An empty response remains valid. Consumers must handle it without treating it as an error.

### Delete Messages After Successful Processing

Receiving a message does not delete it.

After successful processing, delete it using the receipt handle:

```python
sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=message["ReceiptHandle"],
)
```

A receipt handle is associated with a specific receive operation. Always use the latest receipt handle returned for the message.

Do not delete a message before its business operation has completed successfully.

## Implement a Production-Oriented Consumer

A consumer should isolate message failures, validate event contracts, and delete messages only after successful processing.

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
        process_order_created(event)
    elif event_type == "order.cancelled":
        process_order_cancelled(event)
    else:
        raise ValueError(
            f"Unsupported event type: {event_type}"
        )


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
                extra={"sqs_message_id": message_id},
            )
            continue

        try:
            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
            )
        except Exception:
            logger.exception(
                "Message deletion failed",
                extra={"sqs_message_id": message_id},
            )
```

This is a processing baseline. Production workers should also implement:

- Durable idempotency.
- Schema validation.
- Graceful shutdown.
- Processing timeouts.
- Visibility timeout extension where required.
- DLQ configuration.
- Structured metrics and logs.
- Bounded concurrency.

A failed message remains available for retry after its visibility timeout expires.

## Handle SNS Notification Envelopes

When raw message delivery is disabled, SQS receives an SNS notification envelope.

Example:

```json
{
  "Type": "Notification",
  "MessageId": "sns-message-id",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events",
  "Message": "{\"event_id\":\"evt-1001\",\"event_type\":\"order.created\"}",
  "Timestamp": "2026-11-22T10:00:00.000Z"
}
```

Extract the application event:

```python
import json


def extract_sns_event(message: dict) -> dict:
    envelope = json.loads(message["Body"])

    if envelope.get("Type") != "Notification":
        raise ValueError("Unexpected SNS message type")

    return json.loads(envelope["Message"])
```

With raw message delivery enabled:

```python
def extract_raw_event(message: dict) -> dict:
    return json.loads(message["Body"])
```

The consumer's parsing strategy must match the subscription configuration.

If the application supports multiple subscription configurations, make the expected message format explicit rather than guessing based on arbitrary payload fields.

## Implement Idempotent Consumers

SNS Standard and SQS Standard provide at-least-once delivery behavior. Duplicate messages are possible.

A consumer must not assume that every event is delivered exactly once.

Consider this failure sequence:

1. A worker receives an order event.
2. The worker updates PostgreSQL.
3. The worker crashes before deleting the SQS message.
4. The visibility timeout expires.
5. Another worker receives the same event.

Without idempotency, the business operation may execute twice.

### PostgreSQL Idempotency Table

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Record the event and perform the business update in one database transaction.

```python
from django.db import IntegrityError, transaction

from app.models import Order, ProcessedEvent


def process_order_created(event: dict) -> None:
    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event["event_id"],
                event_type=event["event_type"],
            )
        except IntegrityError:
            return

        Order.objects.filter(
            id=event["aggregate_id"]
        ).update(
            status="created"
        )
```

The processed-event record and business update must commit or roll back together.

If the event was already processed, the unique constraint prevents duplicate execution.

For external API operations, use the event ID as an idempotency key where supported. Database transactions cannot atomically include external systems.

## Publish to FIFO Topics

SNS FIFO topics provide ordering within message groups and deduplication support.

Publishing requires a message group ID.

```python
import json
import os

import boto3

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)


def publish_order_update(event: dict) -> str:
    response = sns.publish(
        TopicArn=os.environ["SNS_FIFO_TOPIC_ARN"],
        Message=json.dumps(event),
        MessageGroupId=event["order_id"],
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

### Message Group ID

Messages with the same group ID are processed in order within that group.

Use a business identifier when ordering is required for an entity.

Examples:

- `order_id` for order lifecycle events.
- `account_id` for account operations.
- `customer_id` for customer-specific events.

Avoid using one global group ID unless global serialization is required. It can restrict concurrency.

### Message Deduplication ID

An explicit deduplication ID allows SNS FIFO to identify duplicate publications within its deduplication interval.

Content-based deduplication is also supported when enabled on the topic.

FIFO deduplication does not replace durable application idempotency. A consumer can still encounter duplicate business operations through retries, failures, or other processing paths.

FIFO topics require FIFO SQS subscriptions.

## Reliable Publishing with the Transactional Outbox

Publishing directly inside a database transaction introduces a consistency problem.

For example:

- The database transaction commits, but the SNS request fails.
- SNS accepts the message, but the database transaction rolls back.
- SNS accepts the message, but the application crashes before recording publication success.

Use the transactional outbox pattern when event publication must remain consistent with a database transaction.

### Architecture

```mermaid
flowchart TD
    API["Django / FastAPI"]
    DB[("PostgreSQL")]
    ORDER["Orders Table"]
    OUTBOX["Outbox Events Table"]
    WORKER["Outbox Publisher Worker"]
    SNS["SNS Topic"]
    SQS["SQS Subscriber"]

    API -->|"Single transaction"| DB
    DB --> ORDER
    DB --> OUTBOX
    WORKER -->|"Read pending events"| OUTBOX
    WORKER -->|"Publish"| SNS
    SNS --> SQS
    WORKER -->|"Mark published"| OUTBOX
```

The application stores the business record and event in the same database transaction.

An independent worker reads unpublished events and sends them to SNS.

### Example Outbox Model

```python
from django.db import models


class OutboxEvent(models.Model):
    event_id = models.UUIDField(primary_key=True)
    event_type = models.CharField(max_length=100)
    payload = models.JSONField()
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    attempts = models.PositiveIntegerField(default=0)
```

### Publish Pending Events

```python
import json
import logging
import os

import boto3
from django.db import transaction
from django.utils import timezone

from app.models import OutboxEvent

logger = logging.getLogger(__name__)

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"],
)


def publish_pending_events(batch_size: int = 100) -> None:
    with transaction.atomic():
        events = list(
            OutboxEvent.objects
            .select_for_update(skip_locked=True)
            .filter(published_at__isnull=True)
            .order_by("created_at")[:batch_size]
        )

        for event in events:
            try:
                sns.publish(
                    TopicArn=os.environ["SNS_TOPIC_ARN"],
                    Message=json.dumps(event.payload),
                    MessageAttributes={
                        "event_type": {
                            "DataType": "String",
                            "StringValue": event.event_type,
                        }
                    },
                )

            except Exception:
                event.attempts += 1
                event.save(update_fields=["attempts"])

                logger.exception(
                    "Outbox event publication failed",
                    extra={"event_id": str(event.event_id)},
                )

                continue

            event.published_at = timezone.now()
            event.save(
                update_fields=["published_at"]
            )
```

This example demonstrates row locking and event publication, but holding a database transaction open during network requests can increase lock duration.

A production implementation should generally:

1. Claim a bounded batch of outbox records.
2. Commit the claim.
3. Publish outside the database transaction.
4. Mark successful records as published.
5. Retry failed records with bounded backoff.
6. Recover records whose claims expire after worker failure.

The publication operation can still be duplicated if SNS accepts a message but the worker crashes before marking the outbox record as published. Keep the same event ID across retries and make consumers idempotent.

## Integrate SNS with FastAPI

FastAPI applications can publish events using a shared Boto3 client.

Boto3 is synchronous. Calling it directly inside an asynchronous endpoint can block the event loop.

For a synchronous endpoint, a normal Boto3 call is appropriate:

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


class OrderEventRequest(BaseModel):
    order_id: str
    customer_id: str
    total_amount: str


@app.post("/orders/events", status_code=202)
def publish_order_event(request: OrderEventRequest):
    event = {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "order_id": request.order_id,
        "customer_id": request.customer_id,
        "total_amount": request.total_amount,
    }

    try:
        response = sns.publish(
            TopicArn=os.environ["SNS_TOPIC_ARN"],
            Message=json.dumps(event),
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
            detail="Unable to publish event",
        ) from exc

    return {
        "event_id": event["event_id"],
        "message_id": response["MessageId"],
        "status": "accepted",
    }
```

For an `async def` endpoint, offload synchronous SDK calls to a thread pool or use an asynchronous AWS SDK.

For critical business events, persist the event in an outbox rather than relying on an independent SNS call inside the request lifecycle.

## Integrate SNS with Django

A Django application can use a shared publisher service.

A clean project structure might be:

```text
orders/
    services/
        __init__.py
        sns_publisher.py
    models.py
    views.py
    tasks.py
```

Publisher service:

```python
import json
import os

import boto3


class OrderEventPublisher:
    def __init__(self) -> None:
        self.client = boto3.client(
            "sns",
            region_name=os.environ["AWS_REGION"],
        )
        self.topic_arn = os.environ["SNS_TOPIC_ARN"]

    def publish(self, event: dict) -> str:
        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
        )

        return response["MessageId"]
```

For simple post-commit publication, Django provides `transaction.on_commit()`.

```python
from django.db import transaction


def create_order(customer):
    with transaction.atomic():
        order = Order.objects.create(
            customer=customer,
            status="created",
        )

        event = {
            "event_id": str(uuid4()),
            "event_type": "order.created",
            "order_id": str(order.id),
        }

        transaction.on_commit(
            lambda: publisher.publish(event)
        )

    return order
```

`transaction.on_commit()` prevents publication before the transaction commits. It does not guarantee reliable publication after commit if the process terminates before the callback succeeds.

Use an outbox for important business events.

## Error Handling and Retry Strategy

SNS publishing can fail for several reasons.

| Error | Possible cause | Recommended action |
|---|---|---|
| `AuthorizationError` | Missing IAM or topic policy permission | Verify IAM policy and resource policy |
| `InvalidParameter` | Invalid request parameters | Validate topic ARN, message, and attributes |
| `NotFound` | Topic does not exist or wrong Region | Verify topic ARN and Region |
| `KMSAccessDenied` | KMS key permissions are insufficient | Review KMS key policy and IAM permissions |
| `ThrottlingException` | Request rate exceeds service limits | Apply bounded retries with backoff |
| Network timeout | Connectivity or transient service issue | Retry carefully using a stable event ID |

### Application-Level Retry

Do not implement unbounded retry loops.

A retry policy should define:

- Maximum attempts.
- Exponential backoff.
- Random jitter.
- Retryable error classification.
- Maximum elapsed time.
- Logging and alerting.

For example:

```python
import random
import time

from botocore.exceptions import (
    BotoCoreError,
    ClientError,
)


def publish_with_retry(
    publisher,
    event: dict,
    max_attempts: int = 4,
) -> str:
    for attempt in range(max_attempts):
        try:
            return publisher.publish(event)

        except ClientError as exc:
            error_code = exc.response.get(
                "Error", {}
            ).get("Code")

            retryable = error_code in {
                "ThrottlingException",
                "InternalError",
                "ServiceUnavailable",
            }

            if not retryable or attempt == max_attempts - 1:
                raise

        except BotoCoreError:
            if attempt == max_attempts - 1:
                raise

        delay = min(2 ** attempt, 10)
        time.sleep(
            delay + random.uniform(0, 1)
        )

    raise RuntimeError("SNS publication failed")
```

This example illustrates application-level retry classification. In production, align application retries with SDK retry behavior to avoid multiplying attempts unexpectedly.

A network timeout can leave the publication outcome uncertain. The message may have been accepted even though the application did not receive the response.

For Standard topics, retries can create duplicate publications. Use stable event IDs and idempotent consumers.

## Configure Dead-Letter Queues

There are two important DLQ scenarios in an SNS-backed architecture.

| DLQ type | Purpose |
|---|---|
| SNS subscription DLQ | Captures messages SNS could not deliver to a supported subscription endpoint after its delivery attempts |
| SQS consumer DLQ | Captures messages delivered to an SQS queue but repeatedly failing consumer processing |

These DLQs represent different failure boundaries.

### Configure an SQS Consumer DLQ

Create a redrive policy:

```python
import json
import os

sqs = boto3.client(
    "sqs",
    region_name=os.environ["AWS_REGION"],
)

queue_url = os.environ["SQS_QUEUE_URL"]
dlq_arn = os.environ["SQS_DLQ_ARN"]

redrive_policy = {
    "deadLetterTargetArn": dlq_arn,
    "maxReceiveCount": "5",
}

sqs.set_queue_attributes(
    QueueUrl=queue_url,
    Attributes={
        "RedrivePolicy": json.dumps(redrive_policy),
    },
)
```

The DLQ must be compatible with the source queue type and configured with appropriate permissions.

Monitor DLQ depth and oldest-message age. Investigate failed events before replaying them.

## Performance and Concurrency

Boto3 clients are generally safe to share across threads, but they should not be shared across processes after a fork.

Recommended practices:

- Create clients during process initialization.
- Reuse clients rather than creating one per message.
- Configure SDK retries and timeouts.
- Use bounded worker concurrency.
- Avoid blocking asynchronous event loops.
- Batch SQS receive operations.
- Keep network calls outside long-running database transactions.
- Monitor queue backlog and processing duration.

### Threaded Publishing

For independent events, bounded concurrency can improve throughput.

```python
from concurrent.futures import ThreadPoolExecutor


def publish_event(publisher, event):
    return publisher.publish(event)


def publish_events(publisher, events):
    with ThreadPoolExecutor(max_workers=8) as executor:
        return list(
            executor.map(
                lambda event: publish_event(
                    publisher,
                    event,
                ),
                events,
            )
        )
```

Use bounded concurrency based on service quotas, downstream capacity, and retry behavior.

Do not use an unbounded number of threads for high-volume publishing.

For ordered event streams, concurrent publication may change the order in which requests reach SNS. Use FIFO topics and appropriate message group IDs when ordering is required.

## Security Considerations

### IAM Permissions for Publishers

A publisher should have only the permission required to publish to its intended topic.

Example IAM policy:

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

Avoid broad permissions such as `sns:*` for application workloads.

### IAM Permissions for Consumers

An SQS consumer typically requires:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrderEvents",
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

Add `sqs:ChangeMessageVisibility` if the consumer extends visibility timeouts.

### Protect Sensitive Event Data

Do not publish:

- Passwords.
- API keys.
- Access tokens.
- Private keys.
- Full payment credentials.
- Unnecessary personal information.

Prefer references to protected records when subscribers do not need the full sensitive payload.

Use:

- Least-privilege IAM.
- Topic and queue resource policies.
- TLS for service communication.
- SNS server-side encryption where required.
- KMS key policies with appropriate restrictions.
- CloudTrail auditing.
- Controlled log retention.

Encryption at rest does not replace application-level access control or data minimization.

## Monitoring and Observability

Monitor SNS, SQS, and application processing independently.

### SNS Metrics

Important SNS CloudWatch metrics include:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`
- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`

### SQS Metrics

Monitor:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`
- `NumberOfMessagesSent`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`

### Application Metrics

Track:

- Successfully processed events.
- Failed event processing.
- Duplicate event IDs.
- Processing duration.
- Invalid event schemas.
- External dependency failures.
- DLQ replay operations.

Use structured logging with event IDs and SQS message IDs to correlate publisher and consumer activity.

Avoid high-cardinality metric dimensions such as customer IDs, order IDs, and individual event IDs.

## Testing Boto3 Integrations

### Unit Testing with Mocks

Mock the SNS client to test publisher behavior without making AWS API calls.

```python
from unittest.mock import Mock

from publisher import SNSPublisher


def test_publish_returns_message_id():
    client = Mock()
    client.publish.return_value = {
        "MessageId": "sns-message-1001",
    }

    publisher = SNSPublisher.__new__(SNSPublisher)
    publisher.topic_arn = "arn:aws:sns:region:account:topic"
    publisher.client = client

    message_id = publisher.publish({
        "event_id": "evt-1001",
        "event_type": "order.created",
    })

    assert message_id == "sns-message-1001"

    client.publish.assert_called_once()
```

Test additional cases:

- Correct topic ARN.
- Valid JSON serialization.
- Expected message attributes.
- AWS authorization errors.
- Throttling.
- Network timeouts.
- Retry exhaustion.

### Consumer Testing

Test consumer behavior independently from AWS:

- Valid event processing.
- Invalid JSON.
- Missing required fields.
- Unsupported event types.
- Duplicate event IDs.
- Database transaction rollback.
- Processing failure.
- Successful message deletion.
- Failed message retention.

### Integration Testing

Use isolated AWS resources or a dedicated test account to verify:

1. Topic creation.
2. Queue creation.
3. Queue resource policy.
4. Subscription configuration.
5. Message publication.
6. Message delivery.
7. Consumer processing.
8. Filter policy behavior.
9. DLQ behavior.
10. Cleanup.

LocalStack can support local development and integration testing, but validate critical IAM, encryption, delivery, and retry behavior in AWS.

## Deployment Considerations

### Environment Configuration

Keep resource identifiers outside source code.

Example environment configuration:

```env
AWS_REGION=ap-south-1
SNS_TOPIC_ARN=arn:aws:sns:ap-south-1:123456789012:order-events
SQS_QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/123456789012/order-inventory
```

Do not commit sensitive credentials or environment-specific secrets.

### Docker Integration

A Dockerized Python worker can receive AWS configuration through environment variables and use the standard credential provider chain.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "-m", "workers.order_consumer"]
```

For ECS, prefer task roles. For EKS, use an appropriate workload identity mechanism.

Do not bake AWS access keys into Docker images.

### CI/CD

A deployment pipeline should:

- Run unit tests.
- Validate event schemas.
- Run static analysis.
- Deploy infrastructure changes.
- Deploy publisher and consumer workloads.
- Verify IAM permissions.
- Execute controlled integration tests.
- Monitor deployment health.

Use GitHub Actions OIDC or another federated identity mechanism instead of storing long-lived AWS credentials in CI/CD secrets when supported by the environment.

## Common Mistakes

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Creating Boto3 clients for every request | Adds unnecessary initialization overhead | Reuse clients within each process |
| Hardcoding AWS credentials | Creates security and rotation risks | Use IAM roles and credential providers |
| Publishing inside a database transaction | Creates database/event consistency problems | Use an outbox or post-commit publication |
| Assuming publish success means processing success | SNS acceptance does not confirm consumer processing | Monitor delivery and consumer metrics |
| Ignoring duplicate messages | Business operations may execute more than once | Implement durable idempotency |
| Deleting messages before processing | Can permanently lose unprocessed work | Delete only after successful processing |
| Using blocking Boto3 calls in async handlers | Blocks the event loop | Offload to threads or use an async SDK |
| Using unbounded concurrency | Can overload dependencies and exceed quotas | Apply bounded concurrency |
| Retrying every exception indefinitely | Permanent failures consume resources | Classify errors and bound retries |
| Treating FIFO deduplication as complete idempotency | Deduplication is time-bounded | Keep application-level idempotency |
| Holding database locks during network calls | Increases contention and transaction duration | Claim outbox records and publish outside the transaction |
| Logging complete event payloads | May expose sensitive information | Log identifiers and safe metadata |

## Interview Questions

**What is Boto3?**

Boto3 is the AWS SDK for Python. It provides clients and resources for interacting with AWS services through Python applications.

**What is the difference between a Boto3 client and a session?**

A session represents configuration such as credentials and Region. A client exposes service API operations such as SNS `publish()` and SQS `receive_message()`.

**How do you publish a message to SNS using Python?**

Create an SNS client and call `publish()` with the topic ARN and serialized message body. Message attributes can be included for filtering and metadata.

**How do you receive SNS messages in a Python backend?**

For an SNS-to-SQS architecture, subscribe an SQS queue to the SNS topic and use the SQS client to receive, process, and delete messages.

**Why should Boto3 clients be reused?**

Client reuse avoids unnecessary initialization overhead and connection setup. Clients can generally be shared across threads but should be initialized separately in worker processes.

**How do you prevent duplicate message processing?**

Use a stable event ID and store processed event identifiers durably. Record the idempotency result and perform the business update in the same database transaction.

**Why is the transactional outbox pattern useful?**

It ensures that the business database change and the event record are committed together. A background publisher sends committed events to SNS, while consumers handle possible duplicate publication.

**How should Boto3 be used in an asynchronous FastAPI endpoint?**

Boto3 is synchronous. Offload blocking calls to a thread pool or use an asynchronous AWS SDK rather than blocking the event loop.

**What is the difference between an SNS subscription DLQ and an SQS consumer DLQ?**

An SNS subscription DLQ captures messages SNS cannot deliver to an endpoint. An SQS consumer DLQ captures messages delivered to a queue but repeatedly failing consumer processing.

## Key Takeaways

- Boto3 provides the Python integration layer for SNS topic management, event publication, subscription configuration, and related AWS operations.
- Reuse configured SDK clients, use IAM roles, and apply bounded retries with explicit timeout and error-handling policies.
- SNS-to-SQS consumers must implement long polling, visibility management, durable idempotency, and delete-after-success processing.
- Use a transactional outbox for reliable database-backed event publication and preserve stable event IDs across retries.
- Production integrations require least-privilege IAM, structured observability, DLQ handling, controlled concurrency, and automated testing.