# 01- Amazon SQS Hands-On Lab

## Overview

Amazon Simple Queue Service (SQS) provides a managed message queue for decoupling application components and processing workloads asynchronously.

This hands-on lab implements a production-oriented order processing workflow using SQS, Python, Boto3, and PostgreSQL. It focuses on reliable message delivery, independent consumers, retry handling, dead-letter queues, idempotency, and operational monitoring.

The implementation uses an order event as the message contract:

- A backend application publishes an order event.
- SQS stores the message until a consumer processes it.
- A consumer validates the event and performs its business operation.
- Successfully processed messages are deleted.
- Failed messages become visible again after the visibility timeout.
- Messages exceeding the configured receive threshold move to a dead-letter queue.

The lab uses standard SQS queues. FIFO queues are discussed separately for workloads requiring ordering and deduplication guarantees.

## Architecture

The application publishes order events to an SQS queue. Independent consumers can process those events without requiring the API request to wait for downstream operations.

```mermaid
flowchart TD
    A[FastAPI / Django Backend] --> B[SQS: order-events]
    B --> C[Order Consumer]
    C --> D[(PostgreSQL)]
    B -->|Repeated processing failures| E[SQS: order-events-dlq]
    E --> F[DLQ Inspection and Replay]
    C --> G[CloudWatch Metrics and Logs]
    B --> G
```

### Components

| Component | Responsibility |
|---|---|
| FastAPI/Django backend | Publishes order events |
| SQS source queue | Stores pending order events |
| Python consumer | Retrieves and processes messages |
| PostgreSQL | Stores business data and idempotency records |
| SQS DLQ | Stores messages that repeatedly fail processing |
| CloudWatch | Provides queue and application monitoring |
| Boto3 | Provides Python integration with AWS |

### Message lifecycle

```mermaid
sequenceDiagram
    participant API as Backend API
    participant SQS as SQS Queue
    participant Consumer
    participant DB as PostgreSQL

    API->>SQS: SendMessage
    SQS-->>API: MessageId
    Consumer->>SQS: ReceiveMessage
    SQS-->>Consumer: Message + ReceiptHandle
    Consumer->>DB: Validate and process
    DB-->>Consumer: Transaction committed
    Consumer->>SQS: DeleteMessage
    SQS-->>Consumer: Success
```

The message remains in SQS until the consumer deletes it. Receiving a message does not remove it from the queue.

## Prerequisites

The lab requires:

- Python 3.10 or later.
- AWS CLI v2.
- An AWS account with permission to manage SQS and related IAM resources.
- Boto3.
- PostgreSQL.
- Docker and Docker Compose for local database execution.
- Basic understanding of JSON, HTTP APIs, and SQL.

Install the Python dependencies:

```bash
python -m venv .venv

source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv

.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install boto3 psycopg[binary] python-dotenv pydantic
```

Create a `requirements.txt`:

```text
boto3
psycopg[binary]
python-dotenv
pydantic
```

Install the AWS CLI separately and verify the installation:

```bash
aws --version
```

## Configure AWS Access

Use an AWS CLI profile rather than hardcoding credentials in application code.

Create a dedicated profile:

```bash
aws configure --profile messaging-lab
```

Set the Region:

```bash
export AWS_PROFILE="messaging-lab"
export AWS_REGION="ap-south-1"
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "messaging-lab"
$env:AWS_REGION = "ap-south-1"
```

Verify the identity:

```bash
aws sts get-caller-identity
```

The output should identify the expected AWS account and IAM principal.

For production workloads, prefer IAM roles, ECS task roles, EKS workload identity, Lambda execution roles, or short-lived credentials obtained through an approved identity provider.

Do not commit AWS access keys or secret keys to Git.

## Create the SQS Queue

### Create the source queue

The source queue stores order events awaiting processing.

```bash
aws sqs create-queue \
    --queue-name order-events \
    --attributes '{
      "VisibilityTimeout": "60",
      "MessageRetentionPeriod": "345600",
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region "$AWS_REGION"
```

Configuration:

| Attribute | Value | Purpose |
|---|---:|---|
| Visibility timeout | 60 seconds | Hides a received message while it is processed |
| Retention period | 345600 seconds | Retains messages for four days |
| Receive wait time | 20 seconds | Enables long polling |

The visibility timeout should accommodate normal processing duration, including reasonable database and network latency.

Long polling reduces empty receives and unnecessary API requests.

### Retrieve the queue URL

```bash
export QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name order-events \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

Retrieve the queue ARN:

```bash
export QUEUE_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION" \
    --query 'Attributes.QueueArn' \
    --output text)"
```

Verify:

```bash
echo "$QUEUE_URL"
echo "$QUEUE_ARN"
```

### Create the dead-letter queue

A DLQ stores messages that repeatedly fail processing.

```bash
aws sqs create-queue \
    --queue-name order-events-dlq \
    --attributes '{
      "MessageRetentionPeriod": "1209600",
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region "$AWS_REGION"
```

Retrieve its URL and ARN:

```bash
export DLQ_URL="$(aws sqs get-queue-url \
    --queue-name order-events-dlq \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

```bash
export DLQ_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION" \
    --query 'Attributes.QueueArn' \
    --output text)"
```

### Configure the redrive policy

The redrive policy specifies when SQS moves repeatedly received messages to the DLQ.

Create `redrive-policy.json`:

```json
{
  "deadLetterTargetArn": "REPLACE_WITH_DLQ_ARN",
  "maxReceiveCount": 5
}
```

Replace the ARN:

```bash
jq --arg arn "$DLQ_ARN" \
    '.deadLetterTargetArn = $arn' \
    redrive-policy.json > redrive-policy-rendered.json
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes file://redrive-policy-rendered.json \
    --region "$AWS_REGION"
```

Verify:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

The queue must be configured to use the intended DLQ. The DLQ must be compatible with the source queue type.

`maxReceiveCount` is the maximum number of receives before a message is moved to the DLQ. It is not a count of application-level retry attempts tracked independently by the consumer.

## Understand Visibility Timeout and Long Polling

### Visibility timeout

When a consumer receives a message, SQS temporarily hides it from other consumers.

The visibility timeout prevents multiple consumers from normally processing the same message concurrently, but it does not provide an exactly-once processing guarantee.

If the consumer does not delete the message before the timeout expires, the message becomes visible again.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    Available --> InFlight: Retry receive
    InFlight --> DLQ: Receive count exceeds threshold
    Deleted --> [*]
```

Choose a visibility timeout based on observed processing duration.

If processing can exceed the timeout, extend visibility using `ChangeMessageVisibility`. Do not simply set an extremely large timeout without considering recovery time after worker failures.

### Long polling

Long polling allows SQS to wait for messages before returning an empty response.

Use:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --wait-time-seconds 20 \
    --max-number-of-messages 10 \
    --region "$AWS_REGION"
```

Benefits include:

- Fewer empty receive responses.
- Reduced API request volume.
- Lower polling overhead.
- More efficient consumer loops.

The maximum long-poll wait is 20 seconds.

## Define the Event Contract

A stable event contract separates the producer from the consumer implementation.

Example `order-event.json`:

```json
{
  "event_id": "evt-20261122-0001",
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

### Contract design considerations

| Field | Purpose |
|---|---|
| `event_id` | Stable identifier for idempotency |
| `event_type` | Identifies the business event |
| `schema_version` | Supports contract evolution |
| `occurred_at` | Records the event creation time |
| `data` | Contains the business payload |

Use a string representation for monetary values rather than binary floating-point numbers.

Keep event payloads small. SQS supports message bodies up to 1 MiB, but large messages increase transfer costs and processing overhead. For larger payloads, store the object in S3 and publish a reference with the required access controls.

## Implement the Python Project

Use a modular structure so that queue access, event validation, business processing, and configuration remain independent.

```text
sqs-order-processing/
│
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── sqs_client.py
│   ├── publisher.py
│   ├── consumer.py
│   ├── processor.py
│   ├── database.py
│   └── schemas.py
│
├── scripts/
│   └── create_tables.sql
│
├── tests/
│   ├── test_publisher.py
│   ├── test_consumer.py
│   └── test_processor.py
│
├── .env.example
├── requirements.txt
└── README.md
```

### Configure environment variables

Create `.env.example`:

```dotenv
AWS_REGION=ap-south-1
SQS_QUEUE_URL=
SQS_DLQ_URL=

DATABASE_URL=postgresql://app:app@localhost:5432/orders
```

Create a local `.env` file and populate the actual values.

Never commit `.env`.

### Configuration module

Create `app/config.py`:

```python
import os

from dotenv import load_dotenv

load_dotenv()


AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
SQS_QUEUE_URL = os.environ["SQS_QUEUE_URL"]
DATABASE_URL = os.environ["DATABASE_URL"]
```

Configuration should be loaded once at application startup and validated before workers begin processing.

### Create the SQS client

Create `app/sqs_client.py`:

```python
import boto3
from botocore.config import Config

from app.config import AWS_REGION


def create_sqs_client():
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
        region_name=AWS_REGION,
        config=config,
    )


sqs_client = create_sqs_client()
```

Reuse the client rather than creating a new client for every message.

The SDK handles connection management and retries for supported transient failures. Application-level retry logic should be designed carefully to avoid multiplying SDK retries and message-level retries.

### Define the event schema

Create `app/schemas.py`:

```python
from datetime import datetime
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class OrderData(BaseModel):
    model_config = ConfigDict(extra="forbid")

    order_id: str
    customer_id: str
    total_amount: Decimal = Field(gt=0)
    currency: str = Field(min_length=3, max_length=3)


class OrderEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str
    event_type: Literal["order.created"]
    schema_version: int = Field(ge=1)
    occurred_at: datetime
    data: OrderData
```

Schema validation should happen before business processing. Invalid messages should be classified deliberately rather than retried indefinitely.

## Implement the Publisher

Create `app/publisher.py`:

```python
import json
from datetime import datetime, timezone
from uuid import uuid4

from app.config import SQS_QUEUE_URL
from app.sqs_client import sqs_client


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

    response = sqs_client.send_message(
        QueueUrl=SQS_QUEUE_URL,
        MessageBody=json.dumps(event),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": "order.created",
            }
        },
    )

    return response["MessageId"]
```

Execute a test publication:

```python
from app.publisher import publish_order_created


message_id = publish_order_created(
    order_id="order-1001",
    customer_id="customer-501",
    total_amount="1499.00",
)

print(f"Published message: {message_id}")
```

A successful response returns an SQS message ID.

The producer should log the application event ID and SQS message ID separately. The event ID identifies the business event, while the SQS message ID identifies the queued message.

### Producer reliability and the transactional outbox

A common failure occurs when the application commits an order to PostgreSQL but fails to publish its event to SQS.

The reverse can also happen: the event is published, but the database transaction later rolls back.

For critical business workflows, use the transactional outbox pattern:

1. Create the business record and an outbox record in one database transaction.
2. Commit both records.
3. A separate dispatcher publishes pending outbox records to SQS.
4. Mark records as published after successful publication.
5. Retry unpublished records safely.

This avoids relying on two independent systems participating in one database transaction.

## Implement PostgreSQL Idempotency

SQS standard queues provide at-least-once delivery. Duplicate processing must be expected.

Create `scripts/create_tables.sql`:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE processed_orders (
    order_id VARCHAR(255) PRIMARY KEY,
    customer_id VARCHAR(255) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Execute the SQL:

```bash
psql "$DATABASE_URL" -f scripts/create_tables.sql
```

The event ID is the idempotency key. The database enforces uniqueness even when multiple workers process duplicate deliveries concurrently.

Create `app/database.py`:

```python
import os

import psycopg


DATABASE_URL = os.environ["DATABASE_URL"]


def get_connection():
    return psycopg.connect(DATABASE_URL)
```

Create `app/processor.py`:

```python
from app.database import get_connection
from app.schemas import OrderEvent


def process_order_event(payload: dict) -> bool:
    event = OrderEvent.model_validate(payload)

    with get_connection() as connection:
        with connection.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (
                    event_id,
                    event_type
                )
                VALUES (%s, %s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event.event_id, event.event_type),
            )

            inserted = cursor.fetchone()

            if inserted is None:
                return False

            cursor.execute(
                """
                INSERT INTO processed_orders (
                    order_id,
                    customer_id,
                    total_amount,
                    currency
                )
                VALUES (%s, %s, %s, %s)
                ON CONFLICT (order_id) DO NOTHING
                """,
                (
                    event.data.order_id,
                    event.data.customer_id,
                    event.data.total_amount,
                    event.data.currency,
                ),
            )

    return True
```

The database connection context commits the transaction on successful exit and rolls it back when an exception escapes.

The idempotency record and business operation are committed in the same transaction. If the business operation fails, the idempotency insert is rolled back as well.

The return value distinguishes a newly processed event from a duplicate event.

## Implement the Consumer

Create `app/consumer.py`:

```python
import json
import logging
import signal
import time

from botocore.exceptions import BotoCoreError, ClientError
from pydantic import ValidationError

from app.config import SQS_QUEUE_URL
from app.processor import process_order_event
from app.sqs_client import sqs_client


logging.basicConfig(level=logging.INFO)

logger = logging.getLogger(__name__)

running = True


def stop_consumer(signum, frame):
    global running
    running = False


signal.signal(signal.SIGINT, stop_consumer)
signal.signal(signal.SIGTERM, stop_consumer)


def process_message(message: dict) -> None:
    receipt_handle = message["ReceiptHandle"]
    body = json.loads(message["Body"])

    process_order_event(body)

    sqs_client.delete_message(
        QueueUrl=SQS_QUEUE_URL,
        ReceiptHandle=receipt_handle,
    )

    logger.info(
        "Message processed",
        extra={
            "message_id": message["MessageId"],
        },
    )


def consume_messages() -> None:
    while running:
        try:
            response = sqs_client.receive_message(
                QueueUrl=SQS_QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=60,
                MessageSystemAttributeNames=[
                    "ApproximateReceiveCount",
                    "SentTimestamp",
                ],
            )

            messages = response.get("Messages", [])

            for message in messages:
                if not running:
                    break

                try:
                    process_message(message)

                except (json.JSONDecodeError, ValidationError):
                    logger.exception(
                        "Invalid message payload",
                        extra={
                            "message_id": message.get("MessageId"),
                        },
                    )

                except (BotoCoreError, ClientError):
                    logger.exception(
                        "AWS operation failed",
                        extra={
                            "message_id": message.get("MessageId"),
                        },
                    )

                except Exception:
                    logger.exception(
                        "Message processing failed",
                        extra={
                            "message_id": message.get("MessageId"),
                        },
                    )

        except (BotoCoreError, ClientError):
            logger.exception("Failed to poll SQS")
            time.sleep(5)


if __name__ == "__main__":
    consume_messages()
```

Run the consumer:

```bash
python -m app.consumer
```

This is a learning baseline for a single worker process. Production consumers should add controlled concurrency, graceful shutdown deadlines, structured failure classification, visibility extension where necessary, and application-level metrics.

### Important processing behavior

The consumer deletes a message only after the database operation succeeds.

If processing fails, the message is not deleted. It becomes visible again after the visibility timeout.

Repeated failures eventually cause SQS to move the message to the configured DLQ.

Malformed messages are also left undeleted in this baseline. In production, distinguish permanent failures from transient failures and design a controlled path for invalid events so they do not consume repeated processing capacity indefinitely.

## Validate the End-to-End Workflow

### Publish a test message

Start the consumer:

```bash
python -m app.consumer
```

In another terminal, publish an event:

```bash
python -c "
from app.publisher import publish_order_created

print(
    publish_order_created(
        'order-2001',
        'customer-701',
        '2499.00'
    )
)
"
```

Verify that:

- The publisher receives a message ID.
- The consumer receives the message.
- The event is validated.
- PostgreSQL records the event.
- The message is deleted after successful processing.

Check PostgreSQL:

```sql
SELECT *
FROM processed_events
ORDER BY processed_at DESC;
```

```sql
SELECT *
FROM processed_orders
ORDER BY created_at DESC;
```

### Validate duplicate delivery

Publish the same event payload twice using the same `event_id`.

The first delivery should create the business record.

The second delivery should be recognized as a duplicate.

Verify that only one processed event and one business record exist for the event.

This test validates the database uniqueness constraint, not an SQS exactly-once guarantee.

### Validate failure and retry behavior

Temporarily introduce a controlled processing exception in the consumer.

Publish a test event and observe the message lifecycle:

1. The consumer receives the message.
2. Processing fails.
3. The consumer does not delete the message.
4. The visibility timeout expires.
5. SQS makes the message available again.
6. Repeated receives eventually move it to the DLQ.

Do not use a permanent failure injection in a shared or production queue.

## Inspect the Dead-Letter Queue

Retrieve DLQ attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Inspect available messages:

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --message-system-attribute-names ApproximateReceiveCount \
    --attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

Inspect:

- Original message payload.
- Approximate receive count.
- Failure reason from application logs.
- Event schema version.
- Whether the business operation partially completed.
- Whether the underlying defect has been fixed.

Do not automatically replay all DLQ messages. Validate the failure cause and idempotency behavior first.

### Redrive messages

After correcting the underlying defect, use the SQS redrive capability to move messages back to a source queue or another destination queue.

For example:

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$QUEUE_ARN" \
    --max-number-of-messages-per-second 10 \
    --region "$AWS_REGION"
```

Check the move task:

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --region "$AWS_REGION"
```

Redrive is an operational action. Validate the destination, message volume, consumer capacity, and business idempotency before starting it.

## Add Visibility Timeout Extension

A fixed visibility timeout is insufficient for tasks with unpredictable processing durations.

For example, a consumer may need to process a large document, call an external API, or perform a long-running database operation.

Extend the visibility timeout while processing:

```python
def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    visibility_timeout: int = 60,
) -> None:
    sqs_client.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=visibility_timeout,
    )
```

The consumer should extend visibility before the current timeout expires.

Considerations:

- Track processing duration.
- Extend visibility only while useful work is progressing.
- Stop extending when processing is abandoned.
- Handle visibility-extension failures.
- Keep within SQS visibility timeout limits.
- Do not assume extending visibility prevents every duplicate delivery.

For variable-duration workloads, a heartbeat-based visibility extension strategy can reduce concurrent duplicate processing.

## Implement Controlled Consumer Concurrency

A single consumer is sufficient for the initial lab, but production workloads generally need multiple workers.

```mermaid
flowchart TD
    A[SQS Queue] --> B[Worker 1]
    A --> C[Worker 2]
    A --> D[Worker 3]

    B --> E[(PostgreSQL)]
    C --> E
    D --> E
```

Concurrency should be controlled based on:

- Database connection capacity.
- Downstream API rate limits.
- Message processing duration.
- CPU and memory availability.
- SQS in-flight message limits.
- Expected queue backlog.

Avoid creating unbounded threads or tasks for every received message.

A practical worker design uses a bounded thread pool or a fixed number of asynchronous tasks, depending on whether the processing workload is CPU-bound or I/O-bound.

For CPU-intensive workloads, use process-based execution or a separate compute service rather than expecting Python threads to provide unrestricted CPU parallelism.

## Integrate with FastAPI

An API can publish an event after accepting a business request.

Example:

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

The API returns after SQS accepts the message, not after downstream processing completes.

For critical order creation workflows, persist the order and an outbox event in one database transaction. A separate dispatcher should publish the outbox event to SQS.

## Integrate with Django

A Django application can publish events using a service layer.

Example:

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

`transaction.on_commit()` prevents publication before the database transaction commits.

However, it does not provide durable delivery if the process crashes after the database commit but before the callback publishes the event. Use a transactional outbox when losing an event is unacceptable.

## Dockerize the Consumer

A containerized consumer provides a consistent runtime across local development and deployment environments.

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app

CMD ["python", "-m", "app.consumer"]
```

Build the image:

```bash
docker build -t sqs-order-consumer .
```

Run it:

```bash
docker run --rm \
    -e AWS_REGION="$AWS_REGION" \
    -e SQS_QUEUE_URL="$QUEUE_URL" \
    -e DATABASE_URL="$DATABASE_URL" \
    sqs-order-consumer
```

Use workload identity or an approved AWS credential mechanism when running in ECS or EKS. Do not bake credentials into the Docker image.

For Kubernetes deployments, use a controlled replica count or an autoscaling mechanism based on queue backlog and processing capacity.

## Monitor SQS with CloudWatch

SQS publishes queue metrics to CloudWatch under the `AWS/SQS` namespace.

Important metrics:

| Metric | Meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting for consumers |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming available |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted from the queue |
| `NumberOfEmptyReceives` | Receive requests that returned no messages |

List available metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=order-events \
    --region "$AWS_REGION"
```

Inspect queue backlog:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-events \
    --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Average Maximum \
    --region "$AWS_REGION"
```

The date command above uses GNU date syntax. On Windows, use PowerShell date formatting or another compatible timestamp generator.

Monitor both source queues and DLQs.

### Recommended alarms

| Signal | Operational response |
|---|---|
| Growing visible backlog | Investigate consumer throughput and downstream dependencies |
| Increasing oldest message age | Investigate processing delays |
| Sustained in-flight messages | Investigate slow or stuck workers |
| DLQ message count above zero | Trigger investigation and recovery |
| High empty receive count | Review polling behavior and consumer capacity |
| Processing failure rate increasing | Inspect application errors and dependencies |

CloudWatch queue metrics are approximate and may not reflect instantaneous queue state. Combine them with application-level processing metrics and structured logs.

## Security Considerations

### IAM permissions

The publisher should have only the required `sqs:SendMessage` permission.

The consumer typically requires:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`
- `sqs:ChangeMessageVisibility` when visibility extension is used

Scope permissions to the intended queue ARN.

Example publisher policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-events"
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
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-events"
    }
  ]
}
```

Remove `sqs:ChangeMessageVisibility` if the consumer does not extend visibility.

### Encryption

SQS supports server-side encryption using SQS-managed encryption and AWS KMS.

For sensitive workloads:

- Enable encryption at rest.
- Use customer-managed KMS keys when key ownership and policy control are required.
- Restrict KMS permissions.
- Protect application credentials.
- Use TLS for service communication.
- Avoid placing credentials or unnecessary personal data in messages.

### Message validation

Treat message bodies as untrusted input.

Validate:

- JSON structure.
- Event type.
- Schema version.
- Required fields.
- Field lengths and numeric ranges.
- Business authorization requirements.

A message being delivered through SQS does not make its payload trustworthy.

## High Availability and Disaster Recovery

SQS is a regional managed service designed for high availability within an AWS Region.

Production architecture should still account for regional failure, application dependencies, and recovery requirements.

Recommendations:

- Deploy consumers across multiple Availability Zones.
- Use durable database storage with appropriate backup and recovery.
- Keep application deployment independent from queue polling.
- Monitor queue age and backlog.
- Define message retention according to recovery requirements.
- Document DLQ replay procedures.
- Use infrastructure as code to recreate queues and policies.
- Evaluate cross-Region recovery requirements for critical workloads.

SQS queues are regional resources. Cross-Region recovery requires an explicit architecture, such as application-level republishing, a replicated event source, or a controlled recovery process.

## Performance and Cost Considerations

### Batch operations

SQS supports batch operations for sending, receiving, and deleting messages.

Batching can reduce API request overhead and improve throughput.

Important constraints:

- A batch contains at most 10 entries.
- Each batch entry requires a unique identifier within that request.
- Batch operations can partially succeed.
- Inspect individual entry results rather than assuming the entire batch succeeded.

For production consumers, batch deletion should be based only on successfully processed messages.

### Standard versus FIFO queues

| Feature | Standard | FIFO |
|---|---|---|
| Throughput | High and scalable | Controlled by FIFO throughput quotas |
| Ordering | Best effort | Ordered within message groups |
| Delivery | At least once | Exactly-once processing deduplication support within defined limits |
| Deduplication | Application responsibility | Deduplication window support |
| Use case | Independent asynchronous workloads | Workflows requiring ordered processing |

FIFO deduplication does not eliminate the need for idempotent business processing. Consumers can still experience failures and retries around business operations.

### Cost drivers

SQS costs depend on:

- Number of API requests.
- Batch usage.
- Payload size.
- Data transfer.
- Encryption configuration and related KMS usage.
- Additional monitoring and logging services.

Long polling and batching can reduce unnecessary request volume.

Avoid excessive polling, unnecessary message attributes, and repeated retries caused by incorrect visibility timeout configuration.

## Testing Strategy

A reliable implementation needs unit, integration, and failure-path tests.

### Unit tests

Test:

- Event schema validation.
- Publisher payload construction.
- Consumer message parsing.
- Idempotency behavior.
- Failure classification.
- Business processing.

Mock the SQS client for unit tests rather than requiring AWS access.

Example publisher test:

```python
from unittest.mock import patch

from app.publisher import publish_order_created


@patch("app.publisher.sqs_client")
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

    kwargs = mock_sqs.send_message.call_args.kwargs

    assert kwargs["QueueUrl"]
    assert kwargs["MessageAttributes"]["event_type"]["StringValue"] == (
        "order.created"
    )
```

### Integration tests

Validate against a dedicated AWS test environment or a compatible local AWS emulator.

Test:

- Queue creation and configuration.
- Message publication.
- Message retrieval.
- Message deletion.
- Visibility timeout behavior.
- Redrive policy.
- DLQ movement.
- Duplicate event handling.

Do not run destructive queue tests against production resources.

### Failure injection

Simulate:

- PostgreSQL connection failures.
- Invalid JSON payloads.
- Unsupported schema versions.
- External API timeouts.
- Worker termination during processing.
- Visibility timeout expiration.
- Duplicate deliveries.

Verify that messages are either successfully processed, safely retried, or routed to an operational recovery path.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Deleting a message before committing business changes | Permanent loss of work | Delete only after successful transaction commit |
| Assuming one delivery per message | Duplicate business operations | Use idempotency keys and database constraints |
| Setting visibility timeout too low | Concurrent duplicate processing | Measure processing duration and extend visibility |
| Setting visibility timeout excessively high | Slow recovery after worker crashes | Use realistic timeouts and heartbeat extensions |
| Using short polling unnecessarily | More empty receives and API overhead | Enable long polling |
| Ignoring partial batch failures | Messages can be lost or repeatedly processed | Inspect every batch result |
| Treating DLQ messages as automatically recoverable | Reintroduces permanent failures | Inspect and classify before replay |
| Using unbounded consumer concurrency | Database exhaustion and downstream overload | Apply bounded concurrency |
| Publishing before a database transaction commits | Events can describe rolled-back data | Use `on_commit` or transactional outbox |
| Relying only on SDK retries | Business-level failures remain unresolved | Design message retry and recovery policies |
| Logging entire sensitive payloads | Sensitive information exposure | Log event IDs and sanitized metadata |
| Sharing queue credentials across applications | Excessive access and difficult auditing | Use dedicated workload identities and least privilege |

## Cleanup

Remove lab resources after validation if the environment is disposable.

### Inspect queue state

Before deleting queues, inspect their message counts:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region "$AWS_REGION"
```

Inspect the DLQ separately:

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Preserve messages required for debugging or audit before deletion.

### Delete the source queue

```bash
aws sqs delete-queue \
    --queue-url "$QUEUE_URL" \
    --region "$AWS_REGION"
```

### Delete the DLQ

```bash
aws sqs delete-queue \
    --queue-url "$DLQ_URL" \
    --region "$AWS_REGION"
```

Queue deletion permanently removes its messages and configuration. Verify account, Region, queue ownership, and message retention requirements before executing these commands.

### Verify cleanup

```bash
aws sqs list-queues \
    --region "$AWS_REGION"
```

Confirm that the lab queues are absent.

For Terraform-managed infrastructure, prefer reviewing and executing `terraform plan -destroy` and `terraform destroy` rather than deleting resources manually.

Do not delete shared KMS keys, IAM roles, or monitoring resources as part of routine lab cleanup.

## Key Takeaways

- SQS decouples backend services and enables asynchronous processing, but standard queues require consumers to tolerate duplicate and out-of-order delivery.
- Visibility timeout, long polling, batch operations, and bounded concurrency directly affect reliability and throughput.
- Use stable event identifiers and database-enforced idempotency to protect business operations from duplicate delivery.
- Configure DLQs, monitor queue age and backlog, and establish a controlled message inspection and replay process.
- Delete messages only after successful business transactions, and use a transactional outbox when database changes and event publication must remain consistent.