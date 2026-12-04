# 01- Kinesis Data Streams Hands-On Lab

## Overview

Amazon Kinesis Data Streams (KDS) is a managed streaming service for collecting, processing, and distributing real-time data at scale.

Unlike traditional message queues that primarily support independent message consumption, Kinesis Data Streams retains an ordered sequence of records within each shard. Multiple independent consumers can read the same stream and process events for different business purposes.

This hands-on lab builds a practical event-streaming pipeline using:

- Amazon Kinesis Data Streams.
- AWS CLI for stream provisioning and management.
- Python and Boto3 for producing and consuming records.
- Amazon S3 for optional archival.
- CloudWatch for monitoring.
- IAM for access control.

The lab simulates an e-commerce order event pipeline in which an application publishes order events and independent consumers process them.

## Lab Architecture

The implementation uses a producer application and a consumer application connected through a Kinesis Data Stream.

```mermaid
flowchart TD
    API[Order API / Producer] -->|PutRecord| KDS[Kinesis Data Stream]
    KDS -->|Shard Records| C1[Analytics Consumer]
    KDS -->|Shard Records| C2[Order Processing Consumer]
    C1 --> S3[(Amazon S3)]
    C2 --> DB[(PostgreSQL)]
    KDS --> CW[CloudWatch Metrics]
    CW --> AL[CloudWatch Alarms]
```

### Data Flow

1. An order service generates an order event.
2. The producer publishes the event to Kinesis.
3. Kinesis assigns the record to a shard using its partition key.
4. The record is stored in the shard and assigned a sequence number.
5. Consumers retrieve records using shard iterators.
6. Each consumer processes records independently.
7. Consumer checkpoints or sequence-number state determine where processing resumes.

### Example Event

```json
{
  "event_id": "evt-10001",
  "event_type": "order.created",
  "order_id": "ORD-10001",
  "customer_id": "CUS-20001",
  "amount": 2499.50,
  "currency": "INR",
  "created_at": "2026-11-22T10:30:00Z"
}
```

## Prerequisites

### Required Tools

| Tool | Purpose |
|---|---|
| AWS Account | Access Kinesis Data Streams |
| AWS CLI v2 | Provision and manage AWS resources |
| Python 3.11+ | Implement producer and consumer |
| Boto3 | Communicate with AWS services |
| Git | Version control |
| AWS IAM | Control access to Kinesis |
| CloudWatch | Monitor stream activity |

Verify the installations:

```bash
aws --version
python --version
git --version
```

### Configure AWS Credentials

For local development, configure an AWS CLI profile:

```bash
aws configure --profile kinesis-lab
```

Provide:

- AWS Access Key ID.
- AWS Secret Access Key.
- Default Region: `ap-south-1`.
- Output format: `json`.

Verify the active identity:

```bash
aws sts get-caller-identity \
    --profile kinesis-lab
```

For production workloads, use IAM roles rather than long-lived access keys.

### Create the Python Environment

Create the project directory:

```bash
mkdir kinesis-orders-lab
cd kinesis-orders-lab
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it.

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install boto3 python-dotenv
```

Create `requirements.txt`:

```text
boto3
python-dotenv
```

## Understand Kinesis Data Streams

Before provisioning resources, understand the core components involved in this lab.

### Stream

A stream is the logical container for records.

It consists of one or more shards and provides a retention period during which records remain available for consumers.

### Shard

A shard is the basic unit of capacity and parallelism in a provisioned Kinesis stream.

Each shard supports up to:

- 1 MB per second of write throughput.
- 1,000 records per second for writes.
- 2 MB per second of read throughput for shared-throughput consumers.

These are shard-level limits for the provisioned capacity model. Enhanced fan-out provides dedicated read throughput for registered consumers.

### Partition Key

A partition key determines which shard receives a record.

Kinesis hashes the partition key to produce a hash key and maps that value to a shard's hash-key range.

Records with the same partition key are routed to the same shard while the shard mapping remains unchanged.

For an order-processing system, `customer_id` or `order_id` may be suitable partition keys depending on the required ordering boundary.

### Sequence Number

Each record receives a sequence number within its shard.

Sequence numbers support ordering and position tracking within a shard. They are not global sequence numbers across the entire stream.

### Retention Period

Kinesis retains records for a configurable duration.

The default retention period is 24 hours. It can be extended up to 365 days.

Consumers can replay retained records by reading from an earlier position.

### Shard and Capacity Models

Kinesis supports different capacity modes.

| Capacity mode | Description | Suitable workload |
|---|---|---|
| Provisioned | Explicit shard capacity | Predictable workloads requiring direct shard management |
| On-demand | Capacity automatically adjusts with traffic | Variable or unpredictable workloads |

For this lab, use provisioned capacity with one shard to make partitioning and throughput behavior easier to observe.

## Create the Kinesis Data Stream

### Set Environment Variables

Linux/macOS:

```bash
export AWS_PROFILE=kinesis-lab
export AWS_REGION=ap-south-1
export STREAM_NAME=orders-events
```

Windows PowerShell:

```powershell
$env:AWS_PROFILE = "kinesis-lab"
$env:AWS_REGION = "ap-south-1"
$env:STREAM_NAME = "orders-events"
```

### Create the Stream

```bash
aws kinesis create-stream \
    --stream-name orders-events \
    --shard-count 1 \
    --region ap-south-1
```

The command initiates stream creation. The stream may not immediately become active.

### Check Stream Status

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Wait until the stream status is `ACTIVE`.

### Wait for Stream Availability

```bash
aws kinesis wait stream-exists \
    --stream-name orders-events \
    --region ap-south-1
```

The waiter checks whether the stream exists. Confirm the stream status separately before publishing records.

### Inspect Stream Details

```bash
aws kinesis describe-stream \
    --stream-name orders-events \
    --region ap-south-1
```

Important response fields:

| Field | Description |
|---|---|
| `StreamName` | Stream name |
| `StreamARN` | Unique stream ARN |
| `StreamStatus` | Current lifecycle state |
| `Shards` | Shard configuration |
| `ShardId` | Unique shard identifier |
| `HashKeyRange` | Hash-key range assigned to a shard |
| `SequenceNumberRange` | Sequence number range |

### Retrieve Stream ARN

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --query 'StreamDescriptionSummary.StreamARN' \
    --output text \
    --region ap-south-1
```

Save the ARN for IAM policies and monitoring configuration.

## Configure Stream Retention

The default retention period is 24 hours.

For this lab, extend retention to 48 hours to allow time for consumer experiments.

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 48 \
    --region ap-south-1
```

Verify the configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --query 'StreamDescriptionSummary.RetentionPeriodHours' \
    --output text \
    --region ap-south-1
```

Retention can be increased up to 365 days.

To reduce retention:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 24 \
    --region ap-south-1
```

Reducing retention can make older records unavailable sooner. Review consumer lag and replay requirements before changing it.

## Configure Project Structure

Use a structure that separates stream configuration, producers, consumers, and shared utilities.

```text
kinesis-orders-lab/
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
│   └── events.py
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

Create `.gitignore`:

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
.pytest_cache/
.coverage
```

Create `.env`:

```dotenv
AWS_REGION=ap-south-1
AWS_PROFILE=kinesis-lab
KINESIS_STREAM_NAME=orders-events
```

Do not commit credentials or sensitive configuration.

## Implement Shared Configuration

Create `common/config.py`:

```python
import os

from dotenv import load_dotenv


load_dotenv()

AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
AWS_PROFILE = os.getenv("AWS_PROFILE")
KINESIS_STREAM_NAME = os.getenv(
    "KINESIS_STREAM_NAME",
    "orders-events",
)
```

Create `common/events.py`:

```python
from datetime import datetime, timezone
from decimal import Decimal
from uuid import uuid4


def create_order_event(
    order_id: str,
    customer_id: str,
    amount: Decimal,
) -> dict:
    return {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "order_id": order_id,
        "customer_id": customer_id,
        "amount": str(amount),
        "currency": "INR",
        "created_at": datetime.now(timezone.utc).isoformat(),
    }
```

Using `Decimal` for monetary values avoids binary floating-point representation problems. Serialize monetary values as strings or integer minor units rather than relying on floating-point JSON values.

## Implement the Kinesis Producer

A producer publishes records using `PutRecord` or `PutRecords`.

For individual records, `PutRecord` is straightforward. For higher throughput, `PutRecords` reduces API request overhead.

### Implement Single-Record Publishing

Create `producer/order_producer.py`:

```python
import json
import logging
from decimal import Decimal

import boto3

from common.config import (
    AWS_PROFILE,
    AWS_REGION,
    KINESIS_STREAM_NAME,
)
from common.events import create_order_event


logger = logging.getLogger(__name__)


def create_kinesis_client():
    session = boto3.Session(
        profile_name=AWS_PROFILE,
        region_name=AWS_REGION,
    )

    return session.client("kinesis")


def publish_order(
    order_id: str,
    customer_id: str,
    amount: Decimal,
) -> dict:
    client = create_kinesis_client()

    event = create_order_event(
        order_id=order_id,
        customer_id=customer_id,
        amount=amount,
    )

    response = client.put_record(
        StreamName=KINESIS_STREAM_NAME,
        Data=json.dumps(event).encode("utf-8"),
        PartitionKey=customer_id,
    )

    result = {
        "event_id": event["event_id"],
        "sequence_number": response["SequenceNumber"],
        "shard_id": response["ShardId"],
    }

    logger.info(
        "Published order event",
        extra=result,
    )

    return result


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)

    result = publish_order(
        order_id="ORD-10001",
        customer_id="CUS-20001",
        amount=Decimal("2499.50"),
    )

    print(result)
```

Run:

```bash
python -m producer.order_producer
```

Expected result:

```json
{
  "event_id": "generated-event-id",
  "sequence_number": "496...",
  "shard_id": "shardId-000000000000"
}
```

The actual sequence number and shard ID are generated by Kinesis.

### Understand PutRecord

The `put_record` operation accepts:

| Parameter | Purpose |
|---|---|
| `StreamName` | Destination stream |
| `Data` | Record payload as bytes |
| `PartitionKey` | Determines shard routing |
| `ExplicitHashKey` | Optional explicit hash key |
| `SequenceNumberForOrdering` | Optional ordering control for supported producer scenarios |

A partition key is mandatory.

A record's maximum data payload is 1 MiB. Account for the payload size before serialization and transmission.

### Partition Key Selection

Partition key design directly affects throughput distribution.

| Partition key | Behavior | Consideration |
|---|---|---|
| `customer_id` | Groups events by customer | Preserves ordering for a customer |
| `order_id` | Groups events by order | Distributes independent orders |
| Constant value | Routes all records to one shard | Creates a hot shard |
| Random identifier | Distributes records broadly | Does not preserve related-event ordering |

Choose the key according to the ordering boundary required by the application.

For example, if events for a customer must be processed in order, `customer_id` is a reasonable partition key. If individual orders are independent, `order_id` may distribute load more evenly.

## Implement Batch Publishing

`PutRecords` allows a producer to publish multiple records in one API request.

It accepts up to 500 records per request, subject to the request-size and throughput limits.

Create `producer/batch_producer.py`:

```python
import json
import logging
from decimal import Decimal

import boto3

from common.config import (
    AWS_PROFILE,
    AWS_REGION,
    KINESIS_STREAM_NAME,
)
from common.events import create_order_event


logger = logging.getLogger(__name__)


def create_kinesis_client():
    session = boto3.Session(
        profile_name=AWS_PROFILE,
        region_name=AWS_REGION,
    )

    return session.client("kinesis")


def publish_orders(orders: list[dict]) -> dict:
    client = create_kinesis_client()

    records = []

    for order in orders:
        event = create_order_event(
            order_id=order["order_id"],
            customer_id=order["customer_id"],
            amount=Decimal(str(order["amount"])),
        )

        records.append(
            {
                "Data": json.dumps(event).encode("utf-8"),
                "PartitionKey": order["customer_id"],
            }
        )

    response = client.put_records(
        StreamName=KINESIS_STREAM_NAME,
        Records=records,
    )

    failed_count = response["FailedRecordCount"]

    logger.info(
        "Batch publishing completed",
        extra={
            "total_records": len(records),
            "failed_records": failed_count,
        },
    )

    return response


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)

    orders = [
        {
            "order_id": "ORD-10001",
            "customer_id": "CUS-20001",
            "amount": "2499.50",
        },
        {
            "order_id": "ORD-10002",
            "customer_id": "CUS-20002",
            "amount": "1499.00",
        },
        {
            "order_id": "ORD-10003",
            "customer_id": "CUS-20001",
            "amount": "999.00",
        },
    ]

    result = publish_orders(orders)

    print(result)
```

### Handle Partial Batch Failures

Unlike a transactional database batch, `PutRecords` can partially succeed.

A successful request can contain both successful and failed records.

The producer must inspect `FailedRecordCount` and retry only failed records.

A robust retry implementation should:

- Preserve the original partition key.
- Retry only failed entries.
- Use bounded exponential backoff with jitter.
- Apply a maximum retry count.
- Record permanently failed events in a durable failure store.
- Avoid silently dropping records.

Example:

```python
import json
import random
import time

import boto3

from common.config import (
    AWS_PROFILE,
    AWS_REGION,
    KINESIS_STREAM_NAME,
)


def create_kinesis_client():
    session = boto3.Session(
        profile_name=AWS_PROFILE,
        region_name=AWS_REGION,
    )

    return session.client("kinesis")


def publish_batch_with_retry(
    records: list[dict],
    max_attempts: int = 5,
) -> None:
    client = create_kinesis_client()
    pending = records

    for attempt in range(max_attempts):
        if not pending:
            return

        response = client.put_records(
            StreamName=KINESIS_STREAM_NAME,
            Records=pending,
        )

        failed_records = []

        for record, result in zip(
            pending,
            response["Records"],
            strict=True,
        ):
            if "ErrorCode" in result:
                failed_records.append(record)

        if not failed_records:
            return

        pending = failed_records

        if attempt < max_attempts - 1:
            delay = min(2**attempt, 20)
            time.sleep(random.uniform(0, delay))

    raise RuntimeError(
        f"Failed to publish {len(pending)} Kinesis records"
    )
```

For production use, persist permanently failed records rather than only raising an exception. Also monitor retry counts and publishing latency.

### Ordering Considerations for Batch Publishing

`PutRecords` does not guarantee ordering among records in the request.

If strict ordering is required for records sharing a partition key, use `PutRecord` with appropriate sequence-number handling or a producer implementation that serializes writes per partition key.

Do not assume that placing records in a particular order in a `PutRecords` request guarantees their order in the stream.

## Read Records from Kinesis

Consumers retrieve records using shard iterators.

A shard iterator represents a position in a specific shard.

The typical consumer workflow is:

1. Discover stream shards.
2. Obtain a shard iterator.
3. Retrieve records using `GetRecords`.
4. Process records.
5. Persist the last successfully processed sequence number.
6. Continue using the returned next iterator.

### Understand Shard Iterator Types

| Iterator type | Starting position |
|---|---|
| `TRIM_HORIZON` | Oldest record still retained |
| `LATEST` | Records arriving after the iterator is created |
| `AT_SEQUENCE_NUMBER` | Specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Immediately after the specified sequence number |
| `AT_TIMESTAMP` | At or after a specified timestamp |

Use `TRIM_HORIZON` when replaying retained records from the beginning.

Use `LATEST` when only newly arriving records should be processed.

A consumer that starts with `LATEST` can miss records published before its iterator was created.

## Implement a Basic Consumer

Create `consumer/order_consumer.py`:

```python
import json
import logging
import time

import boto3

from common.config import (
    AWS_PROFILE,
    AWS_REGION,
    KINESIS_STREAM_NAME,
)


logger = logging.getLogger(__name__)


def create_kinesis_client():
    session = boto3.Session(
        profile_name=AWS_PROFILE,
        region_name=AWS_REGION,
    )

    return session.client("kinesis")


def get_shards(client) -> list[str]:
    response = client.describe_stream(
        StreamName=KINESIS_STREAM_NAME,
    )

    return [
        shard["ShardId"]
        for shard in response["StreamDescription"]["Shards"]
    ]


def process_record(record: dict) -> None:
    payload = json.loads(record["Data"])

    logger.info(
        "Processing order event",
        extra={
            "event_id": payload["event_id"],
            "order_id": payload["order_id"],
            "sequence_number": record["SequenceNumber"],
        },
    )


def consume_shard(client, shard_id: str) -> None:
    iterator_response = client.get_shard_iterator(
        StreamName=KINESIS_STREAM_NAME,
        ShardId=shard_id,
        ShardIteratorType="TRIM_HORIZON",
    )

    shard_iterator = iterator_response["ShardIterator"]

    while shard_iterator:
        response = client.get_records(
            ShardIterator=shard_iterator,
            Limit=100,
        )

        for record in response["Records"]:
            process_record(record)

        shard_iterator = response.get("NextShardIterator")

        if not response["Records"]:
            time.sleep(1)


def main() -> None:
    client = create_kinesis_client()

    shards = get_shards(client)

    for shard_id in shards:
        logger.info("Consuming shard", extra={"shard_id": shard_id})
        consume_shard(client, shard_id)


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    main()
```

Run:

```bash
python -m consumer.order_consumer
```

This implementation is intended for a basic single-process lab.

It does not provide durable checkpointing, concurrent shard processing, graceful shutdown, or comprehensive retry handling. A production consumer needs those capabilities.

## Understand GetRecords

`GetRecords` retrieves records from a shard using a shard iterator.

Important parameters:

| Parameter | Purpose |
|---|---|
| `ShardIterator` | Position from which records are retrieved |
| `Limit` | Maximum records returned in the request |

A request can return fewer records than the specified limit.

The response contains:

- `Records`
- `NextShardIterator`
- `MillisBehindLatest`
- Other response metadata

`MillisBehindLatest` helps indicate how far the consumer is behind the latest records in the shard.

### GetRecords Throughput

For shared-throughput consumers, each shard has read throughput limits.

Excessive polling can cause throttling even when the application is not processing many records.

Use an appropriate polling interval and process batches efficiently.

For multiple independent consumers requiring dedicated read throughput, consider enhanced fan-out.

## Implement Durable Checkpointing

A production consumer must remember where it stopped processing.

Without checkpointing, restarting the consumer from `TRIM_HORIZON` may replay the entire retained stream.

Checkpointing stores the last successfully processed sequence number for each shard.

For a simple lab, PostgreSQL can store checkpoint state.

### Create Checkpoint Table

```sql
CREATE TABLE kinesis_checkpoints (
    stream_name VARCHAR(255) NOT NULL,
    shard_id VARCHAR(255) NOT NULL,
    sequence_number VARCHAR(128) NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (stream_name, shard_id)
);
```

### Checkpointing Strategy

For each batch:

1. Retrieve records.
2. Process records.
3. Commit application changes.
4. Persist the last successfully processed sequence number.
5. Continue from the saved position.

Checkpoint only after successful processing.

If processing fails halfway through a batch, checkpoint only the last record whose processing has committed successfully.

### Restart from a Checkpoint

When a saved sequence number exists, use `AFTER_SEQUENCE_NUMBER` to continue after the last successfully processed record.

```python
def create_iterator(
    client,
    stream_name: str,
    shard_id: str,
    checkpoint: str | None,
):
    if checkpoint:
        iterator_type = "AFTER_SEQUENCE_NUMBER"
        kwargs = {
            "StartingSequenceNumber": checkpoint,
        }
    else:
        iterator_type = "TRIM_HORIZON"
        kwargs = {}

    response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType=iterator_type,
        **kwargs,
    )

    return response["ShardIterator"]
```

A checkpoint should be stored with its stream and shard identity. Sequence numbers from different shards are not interchangeable.

### Checkpointing and Duplicate Processing

Kinesis consumers generally provide at-least-once processing semantics when records are replayed after failures.

Consider this failure:

1. The consumer processes a record.
2. The database transaction commits.
3. The consumer crashes before saving its checkpoint.
4. The record is read again after restart.

The record is processed twice unless the application is idempotent.

Use a stable `event_id` and a database uniqueness constraint to prevent duplicate business operations.

## Implement Idempotent Event Processing

Create a processed-event table:

```sql
CREATE TABLE processed_kinesis_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A consumer can claim an event and apply business changes inside one transaction.

Example Django implementation:

```python
from django.db import transaction
from django.utils import timezone

from orders.models import Order
from events.models import ProcessedKinesisEvent


@transaction.atomic
def process_order_event(event: dict) -> None:
    event_id = event["event_id"]

    _, created = ProcessedKinesisEvent.objects.get_or_create(
        event_id=event_id,
        defaults={
            "processed_at": timezone.now(),
        },
    )

    if not created:
        return

    order = Order.objects.select_for_update().get(
        external_order_id=event["order_id"],
    )

    order.status = "processed"
    order.save(update_fields=["status"])
```

The event claim and business update must share the same database transaction.

If the transaction fails, both operations roll back.

For more advanced workloads, use transactional inbox patterns and explicit event-state management.

## Handle Shard Lifecycle Changes

Shards can split or merge when stream capacity changes.

This affects consumer topology.

When a shard is closed because of a split or merge:

- Its final records must be consumed.
- Its parent-child relationships must be respected when ordering matters.
- The consumer must discover new child shards.
- Checkpoint state must be maintained for each shard.

The basic consumer in this lab discovers shards only at startup. It is not sufficient for long-running production systems that need to handle resharding.

For production workloads, prefer the Kinesis Client Library (KCL) or a managed consumer framework that handles shard discovery, leases, checkpointing, and shard transitions.

## Configure IAM Permissions

Use separate IAM permissions for producers and consumers.

### Producer Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrderEvents",
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords",
        "kinesis:DescribeStreamSummary"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
    }
  ]
}
```

### Consumer Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrderEvents",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStream",
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
    }
  ]
}
```

For production deployments, use IAM roles associated with the workload.

If the stream uses server-side encryption with a customer-managed KMS key, the relevant producer and consumer roles must also have the required KMS permissions.

## Enable Server-Side Encryption

Kinesis Data Streams supports server-side encryption using AWS KMS.

Encryption protects stream data at rest.

Inspect the stream's encryption configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Enable encryption with a customer-managed KMS key:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id alias/kinesis-orders-key \
    --region ap-south-1
```

Verify the encryption configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Stop encryption when explicitly required:

```bash
aws kinesis stop-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id alias/kinesis-orders-key \
    --region ap-south-1
```

For production, review the KMS key policy, key lifecycle, and application permissions before enabling or changing encryption.

Do not disable encryption as a troubleshooting shortcut.

## Monitor Kinesis with CloudWatch

Kinesis Data Streams publishes metrics under the `AWS/Kinesis` namespace.

Important metrics include:

| Metric | Purpose |
|---|---|
| `IncomingRecords` | Number of records entering the stream |
| `IncomingBytes` | Incoming data volume |
| `OutgoingRecords` | Number of records retrieved |
| `OutgoingBytes` | Outgoing data volume |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag |
| `WriteProvisionedThroughputExceeded` | Write throttling |
| `ReadProvisionedThroughputExceeded` | Read throttling |
| `PutRecord.Success` | Successful single-record writes |
| `PutRecords.FailedRecords` | Failed records in batch publishing |
| `PutRecords.SuccessfulRecords` | Successful records in batch publishing |

Metric dimensions and availability depend on the metric and stream configuration.

### Discover Kinesis Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --region ap-south-1
```

### Monitor Incoming Records

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-22T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

### Monitor Consumer Lag

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-22T01:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

A growing iterator age indicates that a consumer is falling behind the stream.

### Monitor Write Throttling

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-22T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

A nonzero value indicates write throughput throttling.

Investigate partition-key distribution, shard capacity, producer batching, and traffic spikes.

### Monitor Read Throttling

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name ReadProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-22T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

Read throttling may indicate excessive polling or insufficient shard read capacity.

### Production Monitoring Signals

Monitor:

- Incoming record rate.
- Incoming byte throughput.
- Consumer iterator age.
- Write and read throttling.
- Failed producer records.
- Consumer processing failures.
- Shard-level throughput distribution.
- Checkpoint progress.
- Application processing latency.

A healthy stream does not necessarily mean healthy consumers. Monitor producer and consumer behavior independently.

## Enhanced Fan-Out

Enhanced fan-out provides dedicated read throughput to registered stream consumers.

Without enhanced fan-out, consumers share shard read throughput.

With enhanced fan-out, each registered consumer receives dedicated throughput per shard and retrieves records through HTTP/2-based SubscribeToShard connections.

| Feature | Shared-throughput consumer | Enhanced fan-out |
|---|---|---|
| Read throughput | Shared among consumers | Dedicated per registered consumer |
| Consumption API | `GetRecords` | `SubscribeToShard` |
| Transport | Standard AWS API requests | HTTP/2 streaming |
| Consumer isolation | Limited by shared capacity | Better isolation |
| Cost | No enhanced fan-out charge | Additional charges |

Enhanced fan-out is useful when multiple independent applications need low-latency access to the same stream.

It is not necessary for the basic lab.

## Production Considerations

### Partition-Key Hotspots

A poor partition key can route too much traffic to a single shard.

For example, using a constant partition key sends every record to the same shard.

Use partition keys with sufficient cardinality and distribution while preserving required ordering boundaries.

### Consumer Scaling

Consumer concurrency should be aligned with shard count and processing requirements.

For shared-throughput consumption, multiple consumers compete for the same shard read capacity.

For enhanced fan-out, each registered consumer receives dedicated read throughput, but application processing capacity still needs to scale independently.

### Record Size

Large records consume more shard throughput.

A record's data payload is limited to 1 MiB.

For larger application objects, store the payload in S3 and publish an S3 object reference through Kinesis.

### Replay and Retention

Kinesis retention allows consumers to replay records, but replaying does not automatically provide exactly-once business processing.

Use idempotent consumers and durable checkpoints.

### Ordering

Ordering is guaranteed within a shard, not globally across the stream.

Records with the same partition key are routed to the same shard, preserving their shard-level order.

`PutRecords` does not guarantee request-order preservation.

### Shard Resharding

Splitting and merging shards changes stream topology.

Consumers must discover and process new shards and handle parent-child relationships correctly.

KCL is generally preferable for complex production consumer coordination.

### High Availability

- Use multiple consumer instances where the consumer framework supports safe shard coordination.
- Run workloads across multiple Availability Zones.
- Keep checkpoint state durable.
- Monitor consumer lag.
- Implement graceful shutdown and restart behavior.
- Protect downstream databases from excessive parallel processing.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| `ResourceNotFoundException` | Incorrect stream name or Region | Verify stream ARN and AWS Region |
| `ResourceInUseException` | Stream is undergoing a state transition | Wait for the operation to complete |
| `ProvisionedThroughputExceededException` | Shard throughput exceeded | Improve partition-key distribution or capacity |
| `AccessDeniedException` | Missing IAM or KMS permission | Inspect role and key policies |
| Consumer receives no records | Incorrect iterator position or no new data | Inspect iterator type and stream activity |
| Consumer lag increases | Processing slower than incoming traffic | Optimize processing or increase capacity |
| Duplicate events | Consumer replay after failure | Implement idempotent event handling |
| Records appear out of order | Multiple shards or unordered producer writes | Use appropriate partition keys and ordered publishing |
| Batch records fail partially | Individual records were throttled or rejected | Retry only failed records |
| Consumer stops after shard changes | Static shard discovery | Use KCL or implement shard lifecycle handling |

### Verify Stream Status

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --query 'StreamDescriptionSummary.StreamStatus' \
    --output text \
    --region ap-south-1
```

### Inspect Shards

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

### Verify AWS Identity

```bash
aws sts get-caller-identity \
    --profile kinesis-lab
```

## Lab Validation

Run the following checks to verify the implementation.

### Validate Stream Provisioning

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Expected:

- Stream exists.
- Stream status is `ACTIVE`.
- Stream has one shard.
- Retention is configured as expected.

### Validate Producer

```bash
python -m producer.order_producer
```

Expected:

- A record is accepted.
- A sequence number is returned.
- A shard ID is returned.

### Validate Batch Producer

```bash
python -m producer.batch_producer
```

Expected:

- Batch request completes.
- Failed records are identified.
- Failed records are retried or reported.

### Validate Consumer

```bash
python -m consumer.order_consumer
```

Expected:

- Consumer discovers the shard.
- Records are retrieved.
- Event payloads are decoded.
- Event identifiers and order IDs are logged.

### Validate CloudWatch Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

Expected metrics should become available after stream activity.

### Failure Injection

Perform controlled tests:

- Publish a record with an invalid event schema.
- Stop the consumer while publishing records.
- Restart the consumer and verify replay behavior.
- Simulate a downstream database failure.
- Publish records using a skewed partition key.
- Increase traffic and observe throttling.
- Verify that duplicate event IDs do not produce duplicate business operations.

Do not perform high-volume failure tests against production streams without an approved capacity and cost plan.

## Cleanup

Delete the stream after completing the lab.

First, verify that no active consumers or applications depend on it.

```bash
aws kinesis delete-stream \
    --stream-name orders-events \
    --enforce-consumer-deletion \
    --region ap-south-1
```

The `--enforce-consumer-deletion` option removes registered stream consumers when required.

Verify deletion:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

The stream enters a deletion state before it becomes unavailable.

Also remove any separately created resources:

- CloudWatch alarms.
- CloudWatch dashboards.
- Customer-managed KMS keys created specifically for the lab.
- IAM policies and roles created specifically for the lab.
- S3 buckets used for optional archival.

Do not delete shared IAM roles or KMS keys used by other workloads.

## Key Takeaways

- Kinesis Data Streams stores ordered records within shards, with partition keys determining record distribution and ordering boundaries.
- Producers should use batching carefully, inspect partial failures, and implement bounded retries without assuming `PutRecords` preserves request order.
- Consumers need durable per-shard checkpointing and idempotent processing because records can be replayed after failures.
- Partition-key distribution, shard throughput, consumer lag, and retention determine the reliability and scalability of a streaming pipeline.
- Production consumers should handle shard lifecycle changes, monitor CloudWatch metrics, use least-privilege IAM roles, and protect downstream systems from excessive processing concurrency.