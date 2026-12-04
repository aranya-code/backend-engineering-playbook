# 01- SNS and SQS Fan-Out Hands-On Lab

## Overview

This hands-on lab demonstrates how to build a fan-out messaging architecture using Amazon Simple Notification Service (SNS) and Amazon Simple Queue Service (SQS).

The objective is to publish one business event to an SNS topic and distribute it to multiple independent SQS queues. Each queue represents a separate downstream processing workflow.

For example, when an order is created:

- The inventory service receives the event and reserves stock.
- The notification service receives the event and sends a confirmation.
- The analytics service receives the event and updates reporting data.

Without fan-out messaging, the order service would need to communicate directly with every downstream service. This introduces tight coupling and makes the producer responsible for downstream availability.

SNS and SQS provide a decoupled architecture:

- SNS distributes published messages to multiple subscriptions.
- SQS provides independent message buffering for each consumer.
- Consumers process messages at their own pace.
- A temporary failure in one consumer does not directly block other consumers.

## Lab Objectives

By completing this lab, you will implement:

- An SNS standard topic.
- Multiple SQS standard queues.
- SNS subscriptions for each SQS queue.
- SQS queue resource policies that authorize SNS delivery.
- A Python producer that publishes order events.
- Independent Python consumers for each queue.
- Message processing and deletion.
- Dead-letter queues for failed processing.
- CloudWatch monitoring and basic troubleshooting.
- Cleanup of the resources created during the lab.

## Architecture

The lab uses an order-processing scenario with three independent consumers.

<text></text>

```mermaid
flowchart TD
    A[Order Producer - Python] --> B[SNS Topic: orders-events]
    B --> C[SQS Queue: inventory-queue]
    B --> D[SQS Queue: notification-queue]
    B --> E[SQS Queue: analytics-queue]
    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]
    F --> I[Inventory Database]
    G --> J[Notification Provider]
    H --> K[Analytics Database]
```

Each SQS queue receives its own copy of the published SNS message.

The consumers are independent. They can run on separate EC2 instances, ECS tasks, EKS deployments, Lambda functions, or containerized Python workers.

### Message Flow

```mermaid
sequenceDiagram
    participant P as Python Producer
    participant S as SNS Topic
    participant IQ as Inventory Queue
    participant NQ as Notification Queue
    participant AQ as Analytics Queue
    participant IC as Inventory Consumer
    participant NC as Notification Consumer
    participant AC as Analytics Consumer

    P->>S: Publish OrderCreated event
    S->>IQ: Deliver message
    S->>NQ: Deliver message
    S->>AQ: Deliver message

    IC->>IQ: Receive message
    NC->>NQ: Receive message
    AC->>AQ: Receive message

    IC->>IQ: Delete after processing
    NC->>NQ: Delete after processing
    AC->>AQ: Delete after processing
```

## Prerequisites

You need:

| Requirement | Purpose |
|---|---|
| AWS account | Create SNS and SQS resources |
| AWS CLI v2 | Provision and inspect AWS resources |
| Python 3.10+ | Implement the producer and consumers |
| Boto3 | Communicate with AWS services |
| IAM permissions | Create topics, queues, subscriptions, and policies |
| AWS Region | Keep the SNS topic and SQS queues in the same Region |

Install Boto3:

```bash
python -m pip install boto3
```

Verify the AWS CLI installation:

```bash
aws --version
```

Configure credentials using an appropriate AWS authentication mechanism.

For local development, an AWS CLI profile can be used:

```bash
aws configure --profile messaging-lab
```

Verify the active identity:

```bash
aws sts get-caller-identity --profile messaging-lab
```

Avoid hardcoding AWS access keys in Python source files or committing credentials to Git.

## Resource Naming Convention

Use consistent names across all resources.

| Resource | Name |
|---|---|
| SNS topic | `orders-events` |
| Inventory queue | `inventory-queue` |
| Notification queue | `notification-queue` |
| Analytics queue | `analytics-queue` |
| Inventory DLQ | `inventory-dlq` |
| Notification DLQ | `notification-dlq` |
| Analytics DLQ | `analytics-dlq` |

The lab uses standard SNS topics and standard SQS queues.

Standard queues are appropriate for this fan-out example because the consumers do not require strict message ordering.

## Create the SNS Topic

Create the SNS topic:

```bash
aws sns create-topic \
    --name orders-events \
    --region ap-south-1 \
    --profile messaging-lab
```

Example response:

```json
{
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
}
```

Store the returned ARN:

```bash
export AWS_REGION=ap-south-1

export SNS_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:orders-events"
```

Replace the account ID with the ARN returned by your AWS account.

On Windows PowerShell:

```powershell
$env:AWS_REGION = "ap-south-1"
$env:SNS_TOPIC_ARN = "arn:aws:sns:ap-south-1:123456789012:orders-events"
```

### Verify the Topic

```bash
aws sns list-topics \
    --region ap-south-1 \
    --profile messaging-lab
```

Inspect the topic:

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

The topic ARN is the publishing destination used by the producer.

## Create the SQS Queues

Create three independent queues:

```bash
aws sqs create-queue \
    --queue-name inventory-queue \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs create-queue \
    --queue-name notification-queue \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs create-queue \
    --queue-name analytics-queue \
    --region ap-south-1 \
    --profile messaging-lab
```

Each command returns a queue URL.

Example:

```json
{
  "QueueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/inventory-queue"
}
```

Store the queue URLs:

```bash
export INVENTORY_QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/inventory-queue"
export NOTIFICATION_QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/notification-queue"
export ANALYTICS_QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/analytics-queue"
```

Retrieve the queue ARNs:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names QueueArn \
    --region ap-south-1 \
    --profile messaging-lab
```

Repeat for the other queues.

Queue ARNs are required when configuring SNS permissions.

## Configure SNS-to-SQS Permissions

Creating an SNS subscription does not automatically grant SNS permission to publish to an SQS queue.

Each queue requires a resource-based policy that allows the SNS service principal to send messages.

The permission should be restricted to the specific SNS topic.

### Retrieve Queue ARNs

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names QueueArn \
    --region ap-south-1 \
    --profile messaging-lab
```

Example:

```json
{
  "Attributes": {
    "QueueArn": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue"
  }
}
```

### Configure the Inventory Queue Policy

Create `inventory-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSOrdersTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Replace the account ID and topic ARN with your actual values.

Apply the policy:

```bash
aws sqs set-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attributes file://inventory-attributes.json \
    --region ap-south-1 \
    --profile messaging-lab
```

The attributes file must contain the queue policy as a JSON string:

Create `inventory-attributes.json`:

```json
{
  "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"AllowSNSOrdersTopic\",\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"sns.amazonaws.com\"},\"Action\":\"sqs:SendMessage\",\"Resource\":\"arn:aws:sqs:ap-south-1:123456789012:inventory-queue\",\"Condition\":{\"ArnEquals\":{\"aws:SourceArn\":\"arn:aws:sns:ap-south-1:123456789012:orders-events\"},\"StringEquals\":{\"aws:SourceAccount\":\"123456789012\"}}}]}"
}
```

Apply the same policy structure to the notification and analytics queues, changing the queue ARN.

Alternatively, use the following Python script to configure all three policies without manually escaping JSON.

### Configure All Queue Policies with Boto3

Create `configure_queue_policies.py`:

```python
import json
import os

import boto3


REGION = os.getenv("AWS_REGION", "ap-south-1")
PROFILE = os.getenv("AWS_PROFILE", "messaging-lab")
TOPIC_ARN = os.environ["SNS_TOPIC_ARN"]

QUEUE_NAMES = [
    "inventory-queue",
    "notification-queue",
    "analytics-queue",
]


session = boto3.Session(
    profile_name=PROFILE,
    region_name=REGION,
)

sqs = session.client("sqs")


def configure_queue_policy(queue_name: str) -> None:
    queue_url = sqs.get_queue_url(
        QueueName=queue_name
    )["QueueUrl"]

    queue_arn = sqs.get_queue_attributes(
        QueueUrl=queue_url,
        AttributeNames=["QueueArn"],
    )["Attributes"]["QueueArn"]

    account_id = TOPIC_ARN.split(":")[4]

    policy = {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowSNSOrdersTopic",
                "Effect": "Allow",
                "Principal": {
                    "Service": "sns.amazonaws.com"
                },
                "Action": "sqs:SendMessage",
                "Resource": queue_arn,
                "Condition": {
                    "ArnEquals": {
                        "aws:SourceArn": TOPIC_ARN
                    },
                    "StringEquals": {
                        "aws:SourceAccount": account_id
                    },
                },
            }
        ],
    }

    sqs.set_queue_attributes(
        QueueUrl=queue_url,
        Attributes={
            "Policy": json.dumps(policy)
        },
    )

    print(f"Configured policy: {queue_name}")


if __name__ == "__main__":
    for name in QUEUE_NAMES:
        configure_queue_policy(name)
```

Run:

```bash
python configure_queue_policies.py
```

The script replaces the queue's existing policy. In a shared environment, inspect and preserve existing policy statements before applying changes.

## Subscribe SQS Queues to the SNS Topic

Create one subscription for each queue.

The subscription protocol must be `sqs`, and the endpoint must be the queue ARN.

Retrieve the queue ARN using:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names QueueArn \
    --region ap-south-1 \
    --profile messaging-lab
```

Create the inventory subscription:

```bash
aws sns subscribe \
    --topic-arn "$SNS_TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$INVENTORY_QUEUE_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Repeat for the notification and analytics queues.

### Verify Subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Expected architecture:

| SNS topic | Subscription endpoint |
|---|---|
| `orders-events` | `inventory-queue` |
| `orders-events` | `notification-queue` |
| `orders-events` | `analytics-queue` |

SNS-to-SQS subscriptions do not require the HTTP/S endpoint confirmation workflow. The queue policy must still authorize delivery.

## Publish a Test Message

Before implementing the application, verify that the SNS topic can distribute a message.

Publish a test event:

```bash
aws sns publish \
    --topic-arn "$SNS_TOPIC_ARN" \
    --message '{
      "event_id": "evt-1001",
      "event_type": "OrderCreated",
      "order_id": "ORD-1001",
      "customer_id": "CUS-1001",
      "total_amount": 2499.00,
      "currency": "INR"
    }' \
    --region ap-south-1 \
    --profile messaging-lab
```

SNS returns a message ID when the message is accepted.

This confirms publication, not successful processing by all subscribers.

## Verify Message Delivery

Inspect the inventory queue:

```bash
aws sqs receive-message \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --region ap-south-1 \
    --profile messaging-lab
```

Repeat for the other two queues.

Each queue should receive a separate copy of the published event.

### Understand the SNS Message Envelope

By default, SNS delivers an SNS notification envelope to SQS.

The SQS message body contains a JSON structure similar to:

```json
{
  "Type": "Notification",
  "MessageId": "sns-message-id",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
  "Message": "{\"event_id\":\"evt-1001\",\"event_type\":\"OrderCreated\",\"order_id\":\"ORD-1001\",\"customer_id\":\"CUS-1001\",\"total_amount\":2499.0,\"currency\":\"INR\"}",
  "Timestamp": "2026-11-25T12:00:00.000Z"
}
```

The business event is inside the `Message` field as a JSON-encoded string.

Therefore, consumers must parse the SQS body first and then parse the nested SNS message.

SNS also supports raw message delivery for SQS subscriptions. Raw delivery removes the SNS notification envelope and places the published message directly in the SQS message body.

For this lab, keep raw message delivery disabled so that the SNS envelope and message structure can be inspected.

## Build the Python Producer

Create the project structure:

```text
sns-sqs-fanout/
│
├── producer/
│   └── publish_order.py
│
├── consumers/
│   ├── inventory_consumer.py
│   ├── notification_consumer.py
│   └── analytics_consumer.py
│
├── common/
│   └── messaging.py
│
├── requirements.txt
└── .env.example
```

Create `requirements.txt`:

```text
boto3>=1.35
pydantic>=2.0
```

Use a compatible, tested dependency lock in a real deployment rather than relying on unbounded version resolution.

Create `producer/publish_order.py`:

```python
import json
import os
import uuid
from datetime import UTC, datetime
from decimal import Decimal

import boto3


REGION = os.getenv("AWS_REGION", "ap-south-1")
TOPIC_ARN = os.environ["SNS_TOPIC_ARN"]


sns = boto3.client(
    "sns",
    region_name=REGION,
)


def publish_order_created(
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

    response = sns.publish(
        TopicArn=TOPIC_ARN,
        Message=json.dumps(event),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": "OrderCreated",
            }
        },
    )

    message_id = response["MessageId"]

    print(
        f"Published event_id={event['event_id']} "
        f"sns_message_id={message_id}"
    )

    return message_id


if __name__ == "__main__":
    publish_order_created(
        order_id="ORD-1002",
        customer_id="CUS-1002",
        total_amount=Decimal("2499.00"),
    )
```

Run:

```bash
python producer/publish_order.py
```

The producer publishes one event to SNS. SNS handles distribution to all eligible subscriptions.

### Producer Design Considerations

In a real Django or FastAPI application:

- Publish events after the relevant business transaction succeeds.
- Use stable event identifiers.
- Avoid publishing sensitive customer information.
- Use the transactional outbox pattern when database commits and message publication must be coordinated reliably.
- Configure SDK retries and connection timeouts appropriately.
- Log the SNS message ID and application event ID.

## Build Shared Consumer Logic

All consumers need to:

1. Poll their own SQS queue.
2. Receive messages.
3. Parse the SNS envelope.
4. Extract the business event.
5. Validate and process the event.
6. Delete the SQS message after successful processing.

Create `common/messaging.py`:

```python
import json
import logging
import os
from collections.abc import Callable
from typing import Any

import boto3
from botocore.exceptions import BotoCoreError, ClientError


logger = logging.getLogger(__name__)

REGION = os.getenv("AWS_REGION", "ap-south-1")


def create_sqs_client():
    return boto3.client(
        "sqs",
        region_name=REGION,
    )


def extract_sns_message(body: str) -> dict[str, Any]:
    envelope = json.loads(body)

    if envelope.get("Type") != "Notification":
        raise ValueError("Unexpected SNS notification envelope")

    message = envelope.get("Message")

    if not isinstance(message, str):
        raise ValueError("SNS Message field must be a string")

    event = json.loads(message)

    if not isinstance(event, dict):
        raise ValueError("Business event must be a JSON object")

    return event


def consume_messages(
    queue_url: str,
    processor: Callable[[dict[str, Any]], None],
) -> None:
    sqs = create_sqs_client()

    logger.info("Starting consumer for queue: %s", queue_url)

    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=queue_url,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=60,
                AttributeNames=["ApproximateReceiveCount"],
            )

            messages = response.get("Messages", [])

            for message in messages:
                receipt_handle = message["ReceiptHandle"]

                try:
                    event = extract_sns_message(
                        message["Body"]
                    )

                    processor(event)

                    sqs.delete_message(
                        QueueUrl=queue_url,
                        ReceiptHandle=receipt_handle,
                    )

                    logger.info(
                        "Processed event_id=%s",
                        event.get("event_id"),
                    )

                except (ValueError, json.JSONDecodeError):
                    logger.exception(
                        "Invalid message received from queue"
                    )
                    raise

                except Exception:
                    logger.exception(
                        "Message processing failed"
                    )

        except (BotoCoreError, ClientError):
            logger.exception(
                "SQS communication failed"
            )
```

The shared function demonstrates the core processing lifecycle. For a production implementation, refine its error handling before deployment:

- A permanently malformed message should be handled through a bounded failure strategy rather than retried forever.
- A transient processing error should leave the message available for retry.
- A successful business operation should be followed by message deletion.
- If processing can exceed the visibility timeout, extend visibility while processing or redesign the workload.
- The DLQ redrive policy should bound repeated failures.

The example intentionally does not delete a message after processing failure.

## Implement the Inventory Consumer

Create `consumers/inventory_consumer.py`:

```python
import logging
import os

from common.messaging import consume_messages


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

QUEUE_URL = os.environ["INVENTORY_QUEUE_URL"]


def process_inventory(event: dict) -> None:
    if event.get("event_type") != "OrderCreated":
        raise ValueError("Unsupported event type")

    order_id = event["order_id"]

    logging.info(
        "Reserving inventory for order_id=%s",
        order_id,
    )

    # Replace with an idempotent inventory reservation operation.


if __name__ == "__main__":
    consume_messages(
        queue_url=QUEUE_URL,
        processor=process_inventory,
    )
```

This consumer represents the inventory service.

In a real application, inventory reservation should be transactional and idempotent. Repeated delivery of the same event must not reserve stock multiple times.

## Implement the Notification Consumer

Create `consumers/notification_consumer.py`:

```python
import logging
import os

from common.messaging import consume_messages


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

QUEUE_URL = os.environ["NOTIFICATION_QUEUE_URL"]


def process_notification(event: dict) -> None:
    if event.get("event_type") != "OrderCreated":
        raise ValueError("Unsupported event type")

    order_id = event["order_id"]
    customer_id = event["customer_id"]

    logging.info(
        "Sending order confirmation "
        "order_id=%s customer_id=%s",
        order_id,
        customer_id,
    )

    # Replace with an actual notification provider integration.


if __name__ == "__main__":
    consume_messages(
        queue_url=QUEUE_URL,
        processor=process_notification,
    )
```

The notification service can fail independently without blocking inventory or analytics processing.

For an external email or SMS provider, use provider-level idempotency keys where available.

## Implement the Analytics Consumer

Create `consumers/analytics_consumer.py`:

```python
import logging
import os

from common.messaging import consume_messages


logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

QUEUE_URL = os.environ["ANALYTICS_QUEUE_URL"]


def process_analytics(event: dict) -> None:
    if event.get("event_type") != "OrderCreated":
        raise ValueError("Unsupported event type")

    order_id = event["order_id"]
    amount = event["total_amount"]

    logging.info(
        "Recording order analytics "
        "order_id=%s amount=%s",
        order_id,
        amount,
    )

    # Replace with an idempotent analytics persistence operation.


if __name__ == "__main__":
    consume_messages(
        queue_url=QUEUE_URL,
        processor=process_analytics,
    )
```

Analytics processing is independent of the other consumers. It can use a separate database, data warehouse, or event-processing pipeline.

## Configure Environment Variables

Create `.env.example`:

```dotenv
AWS_REGION=ap-south-1

SNS_TOPIC_ARN=arn:aws:sns:ap-south-1:123456789012:orders-events

INVENTORY_QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/123456789012/inventory-queue

NOTIFICATION_QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/123456789012/notification-queue

ANALYTICS_QUEUE_URL=https://sqs.ap-south-1.amazonaws.com/123456789012/analytics-queue
```

The examples use environment variables directly. If using a `.env` file locally, load it with a suitable configuration library and ensure it is excluded from version control.

Do not commit real credentials or production resource identifiers that should remain private.

## Run the Consumers

Open three terminals and run each consumer independently.

Terminal 1:

```bash
python -m consumers.inventory_consumer
```

Terminal 2:

```bash
python -m consumers.notification_consumer
```

Terminal 3:

```bash
python -m consumers.analytics_consumer
```

Publish an order event:

```bash
python -m producer.publish_order
```

Each consumer should receive and process its own copy.

Expected output will resemble:

```text
INFO Processed event_id=...
INFO Reserving inventory for order_id=ORD-1002
```

```text
INFO Processed event_id=...
INFO Sending order confirmation order_id=ORD-1002 customer_id=CUS-1002
```

```text
INFO Processed event_id=...
INFO Recording order analytics order_id=ORD-1002 amount=2499.00
```

The exact log ordering is not guaranteed because each consumer operates independently.

## Configure Dead-Letter Queues

A production-oriented fan-out architecture should isolate repeatedly failing messages.

Create one DLQ for each consumer queue.

```bash
aws sqs create-queue \
    --queue-name inventory-dlq \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs create-queue \
    --queue-name notification-dlq \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs create-queue \
    --queue-name analytics-dlq \
    --region ap-south-1 \
    --profile messaging-lab
```

Retrieve each DLQ ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_DLQ_URL" \
    --attribute-names QueueArn \
    --region ap-south-1 \
    --profile messaging-lab
```

Configure a redrive policy on the inventory queue:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:inventory-dlq",
  "maxReceiveCount": 5
}
```

Apply it through the queue attributes:

```bash
aws sqs set-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attributes '{
      "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:inventory-dlq\",\"maxReceiveCount\":\"5\"}"
    }' \
    --region ap-south-1 \
    --profile messaging-lab
```

Repeat for the other two queues using their respective DLQ ARNs.

For a standard queue, the DLQ should be in the same AWS account and Region as the source queue.

### Why Separate DLQs?

Each consumer has a different processing responsibility.

A notification provider outage should not cause inventory messages to be moved into the inventory DLQ.

Separate DLQs provide:

- Independent failure investigation.
- Consumer-specific retry policies.
- Controlled message redrive.
- Better operational ownership.
- Reduced coupling between workflows.

## Test Independent Consumer Failure

This experiment demonstrates one of the main advantages of SNS and SQS fan-out.

### Scenario

Assume the notification consumer is unavailable.

Publish an order event:

```bash
python -m producer.publish_order
```

Expected behavior:

- SNS distributes the message to all three queues.
- Inventory continues processing.
- Analytics continues processing.
- Notification messages remain available in `notification-queue`.
- The notification consumer can process the backlog when it becomes available.

The producer does not need to know that the notification service is unavailable.

### Inspect Queue Backlog

```bash
aws sqs get-queue-attributes \
    --queue-url "$NOTIFICATION_QUEUE_URL" \
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible \
    --region ap-south-1 \
    --profile messaging-lab
```

Queue metrics are approximate. Use CloudWatch for sustained backlog monitoring rather than treating a single attribute response as an exact count.

## Understand Retry and Visibility Timeout

When an SQS consumer receives a message, SQS temporarily hides it from other consumers.

This period is controlled by the visibility timeout.

If processing succeeds, the consumer deletes the message.

If processing fails and the message is not deleted, it becomes visible again after the visibility timeout expires.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: Successful processing and DeleteMessage
    InFlight --> Available: Visibility timeout expires
    Available --> InFlight: Retry receive
    InFlight --> DLQ: Receive count threshold exceeded
    Deleted --> [*]
    DLQ --> [*]
```

Important considerations:

- Set visibility timeout according to processing duration.
- Extend visibility for long-running processing.
- Avoid deleting messages before business transactions commit.
- Use idempotency because duplicate delivery is possible.
- Configure a bounded receive count and DLQ.

A message can be delivered more than once even when the consumer appears to have processed it successfully. The application must not assume exactly-once business execution.

## Add Message Filtering

SNS supports subscription filters to route only relevant messages to particular queues.

For example, the notification service might receive only order-created events while another subscriber receives payment-related events.

A filter policy can be configured using message attributes.

Example notification subscription filter:

```json
{
  "event_type": [
    "OrderCreated"
  ]
}
```

Apply it:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$NOTIFICATION_SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value '{"event_type":["OrderCreated"]}' \
    --region ap-south-1 \
    --profile messaging-lab
```

Filtering behavior:

- SNS evaluates the subscription filter independently for each subscription.
- A message that does not match a filter is not delivered to that subscription.
- Multiple properties in a filter policy are combined using AND semantics.
- Multiple accepted values for one property use OR semantics.
- Filter policy changes can take time to become effective.

Filtering is a routing mechanism, not a replacement for validation inside consumers.

## Monitor the Architecture

Use CloudWatch to monitor SNS and SQS independently.

### SNS Metrics

Important SNS metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages accepted for publication |
| `NumberOfNotificationsDelivered` | Successful notification deliveries |
| `NumberOfNotificationsFailed` | Failed notification deliveries |
| `NumberOfNotificationsFilteredOut` | Messages excluded by subscription filters |

### SQS Metrics

Important SQS metrics include:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Available messages waiting for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `NumberOfMessagesSent` | Messages added to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted by consumers |

### Operational Signals

Monitor:

- Sustained queue backlog growth.
- Increasing in-flight message counts.
- Messages repeatedly entering DLQs.
- SNS delivery failures.
- Consumer processing errors.
- Consumer processing latency.
- Unexpected message volume.

SNS delivery success does not prove that the downstream application completed processing. Monitor application-level processing separately.

## Security Considerations

Use least-privilege permissions for every workload.

### Producer Permissions

The producer requires permission to publish to the SNS topic.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

### Consumer Permissions

Each consumer should have access only to its own queue.

Typical consumer permissions:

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue"
    }
  ]
}
```

### Additional Security Practices

- Restrict SNS-to-SQS delivery using queue resource policies and `aws:SourceArn`.
- Enable server-side encryption when required.
- Use HTTPS for AWS API communication.
- Avoid placing secrets or unnecessary personal data in messages.
- Restrict DLQ access and redrive operations.
- Use separate IAM roles for producer and consumer workloads.
- Avoid logging complete message bodies in production.
- Monitor queue policy and IAM policy changes.

## Troubleshooting

| Problem | Possible cause | Resolution |
|---|---|---|
| SNS publication succeeds but queues receive nothing | Missing subscriptions or incorrect queue policy | Verify subscriptions and queue resource policies |
| SNS subscription exists but delivery fails | SNS is not authorized to call `sqs:SendMessage` | Add the correct SNS service-principal permission |
| AccessDenied during publication | Producer lacks `sns:Publish` | Review the producer IAM policy |
| AccessDenied during consumption | Consumer lacks SQS permissions | Review the consumer IAM role |
| KMS access denied | Missing KMS permissions or incorrect key policy | Verify key policy and IAM permissions |
| Message appears repeatedly | Consumer failed to delete it or processing exceeded visibility timeout | Review processing and deletion logic |
| One queue receives messages while another does not | Subscription-specific policy or configuration problem | Inspect each subscription and queue independently |
| Messages enter the DLQ | Processing repeatedly fails | Inspect failure reason and correct the consumer before redrive |
| Messages are not received during testing | Another consumer may have received them, or they may be in flight | Inspect visibility and active consumers |
| Filtered subscription receives no messages | Message attributes do not match the filter | Inspect attributes and filter policy |

### Useful Diagnostic Commands

List topic subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1 \
    --profile messaging-lab
```

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Inspect a subscription:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Avoid repeatedly calling `ReceiveMessage` during production diagnostics. Receiving messages changes their visibility state and can interfere with active consumers.

## Production Improvements

The lab demonstrates the basic fan-out pattern. A production architecture requires additional controls.

### Transactional Outbox

A producer that commits an order to PostgreSQL and then publishes to SNS has a dual-write problem.

Possible failure:

1. The order transaction commits.
2. The application crashes before publishing to SNS.
3. The order exists, but downstream services never receive the event.

Use the transactional outbox pattern to persist the business change and event in one database transaction.

A separate publisher reads pending outbox records and publishes them to SNS.

### Idempotent Consumers

Use a stable event identifier and a database uniqueness constraint to prevent duplicate business operations.

For example, inventory reservation should not execute twice for the same order event.

### Schema Versioning

Include a schema version in every event.

```json
{
  "event_id": "evt-1002",
  "event_type": "OrderCreated",
  "schema_version": 1,
  "order_id": "ORD-1002"
}
```

Consumers should explicitly handle supported versions and reject unsupported schemas through a controlled failure path.

### Infrastructure as Code

For repeatable deployments, manage the following resources through Terraform:

- SNS topic.
- SQS queues.
- Dead-letter queues.
- SNS subscriptions.
- SQS queue policies.
- Redrive policies.
- KMS keys and policies.
- CloudWatch alarms.

Ensure that each queue has one clearly defined infrastructure owner for its queue policy and configuration.

### Scaling Consumers

Scale consumers according to queue backlog and processing capacity.

For example:

- Run inventory consumers as ECS tasks.
- Run notification consumers as independent workers.
- Run analytics consumers as a separate processing service.
- Scale each consumer independently based on its queue's workload.

Avoid scaling all consumers based on a single shared backlog metric.

## Lab Verification Checklist

Use this checklist to verify the implementation.

### Infrastructure

- [ ] SNS topic created successfully.
- [ ] Three SQS queues created successfully.
- [ ] Queue ARNs retrieved.
- [ ] SNS publishing permissions configured.
- [ ] Queue resource policies allow the correct SNS topic.
- [ ] Three SNS subscriptions created.
- [ ] Subscription configuration verified.

### Application

- [ ] Python producer publishes an order event.
- [ ] Inventory queue receives a copy.
- [ ] Notification queue receives a copy.
- [ ] Analytics queue receives a copy.
- [ ] SNS message envelope is parsed correctly.
- [ ] Each consumer processes its own queue.
- [ ] Messages are deleted only after successful processing.

### Reliability and Operations

- [ ] Independent consumer failure tested.
- [ ] Visibility timeout behavior understood.
- [ ] DLQs configured.
- [ ] Message filtering tested.
- [ ] CloudWatch metrics inspected.
- [ ] Duplicate processing risks addressed.
- [ ] IAM permissions reviewed.

## Cleanup

Delete the resources created during the lab after completing the exercises.

Delete the SNS subscriptions first.

```bash
aws sns unsubscribe \
    --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Repeat for the notification and analytics subscriptions.

Delete the SNS topic:

```bash
aws sns delete-topic \
    --topic-arn "$SNS_TOPIC_ARN" \
    --region ap-south-1 \
    --profile messaging-lab
```

Delete the SQS queues:

```bash
aws sqs delete-queue \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs delete-queue \
    --queue-url "$NOTIFICATION_QUEUE_URL" \
    --region ap-south-1 \
    --profile messaging-lab

aws sqs delete-queue \
    --queue-url "$ANALYTICS_QUEUE_URL" \
    --region ap-south-1 \
    --profile messaging-lab
```

Delete the three DLQs as well.

Queue deletion is destructive and permanently removes messages. Verify that the queues contain no data you need before deleting them.

## Key Takeaways

- SNS fan-out distributes one published event to multiple independent SQS queues, allowing consumers to process the event independently.
- Every SNS-to-SQS subscription requires an appropriate queue resource policy authorizing the SNS topic to call `sqs:SendMessage`.
- Consumers must parse the SNS notification envelope, implement idempotent processing, and delete messages only after successful business operations.
- Separate queues and DLQs provide independent buffering, retry handling, failure isolation, and operational ownership.
- Production fan-out architectures require least-privilege IAM, monitoring, schema versioning, transactional event publication, and infrastructure-as-code management.