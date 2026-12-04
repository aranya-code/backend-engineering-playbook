# 02- Creating Standard and FIFO Queues

## Overview

Amazon Simple Queue Service (SQS) supports two queue types: Standard and FIFO (First-In-First-Out). Both provide managed message storage and asynchronous communication, but they offer different delivery, ordering, deduplication, and throughput characteristics.

Choosing the correct queue type is an architectural decision. It affects how consumers process messages, how business operations handle duplicates, and how the system scales under load.

This document covers creating, configuring, inspecting, and integrating Standard and FIFO queues using AWS CLI and Python Boto3.

The implementation focuses on an order-processing workload:

- Standard queues handle independent order events where strict ordering is unnecessary.
- FIFO queues handle workflows where messages for the same business entity must be processed in order.
- Both queue types use visibility timeouts, message retention, long polling, and dead-letter queues.
- Consumers remain responsible for idempotent business processing.

## Standard vs FIFO Queues

### Standard queues

Standard queues provide high throughput and scalable asynchronous message delivery.

They are appropriate when:

- Messages can be processed independently.
- Strict ordering is not required.
- High throughput is important.
- Consumers can tolerate duplicate deliveries.

Standard queues provide at-least-once delivery. A message can occasionally be delivered more than once, so consumers must be idempotent.

Message ordering is best effort. Messages are generally made available in the order they are sent, but consumers must not depend on that ordering.

### FIFO queues

FIFO queues provide ordering within message groups and deduplication support.

They are appropriate when:

- Operations for a business entity must be processed sequentially.
- Ordering matters within an order, account, customer, or other entity.
- Duplicate sends must be suppressed within the supported deduplication interval.
- Consumers need controlled sequential processing within a message group.

FIFO queues use two important attributes:

- `MessageGroupId`: Defines the ordering group.
- `MessageDeduplicationId`: Identifies duplicate messages during the deduplication interval when content-based deduplication is disabled.

FIFO ordering is maintained within a message group. Different groups can be processed concurrently.

### Feature comparison

| Feature | Standard | FIFO |
|---|---|---|
| Message ordering | Best effort | Strict within a message group |
| Delivery semantics | At least once | Exactly-once processing deduplication support within defined limits |
| Message deduplication | Application responsibility | Supported by SQS |
| Message groups | Not supported | Required for sending |
| Throughput | High and scalable | Subject to FIFO throughput quotas |
| Parallel processing | Across available messages | Across different message groups |
| Typical use cases | Notifications, background jobs, independent events | Financial workflows, account updates, ordered state transitions |

FIFO deduplication does not replace application-level idempotency. A consumer can still fail after performing a business operation but before deleting the message.

## Queue Architecture

### Standard queue architecture

```mermaid
flowchart TD
    A[Backend Application] --> B[SQS Standard Queue]
    B --> C[Worker 1]
    B --> D[Worker 2]
    B --> E[Worker 3]
    C --> F[(PostgreSQL)]
    D --> F
    E --> F
```

Multiple consumers can process independent messages concurrently. The application must tolerate duplicate and potentially out-of-order delivery.

### FIFO queue architecture

```mermaid
flowchart TD
    A[Order Service] --> B[SQS FIFO Queue]
    B --> C[Message Group: Order 1001]
    B --> D[Message Group: Order 1002]
    C --> E[Worker 1]
    D --> F[Worker 2]
    E --> G[(PostgreSQL)]
    F --> G
```

Messages within one group are processed in order. Different groups can be processed concurrently, allowing parallelism without sacrificing per-entity ordering.

## Configure AWS Access

Create a dedicated AWS CLI profile:

```bash
aws configure --profile messaging-lab
```

Set the profile and Region:

```bash
export AWS_PROFILE="messaging-lab"
export AWS_REGION="ap-south-1"
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "messaging-lab"
$env:AWS_REGION = "ap-south-1"
```

Verify the configured identity:

```bash
aws sts get-caller-identity
```

Confirm that the account and IAM principal are correct before creating resources.

For production workloads, use IAM roles and short-lived credentials rather than long-lived access keys.

## Create a Standard Queue

### Create the queue

Create an order-processing queue:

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

The command returns a queue URL.

Configuration:

| Attribute | Value | Purpose |
|---|---:|---|
| `VisibilityTimeout` | 60 seconds | Hides received messages while they are processed |
| `MessageRetentionPeriod` | 345600 seconds | Retains messages for four days |
| `ReceiveMessageWaitTimeSeconds` | 20 seconds | Enables long polling |

The visibility timeout should accommodate normal processing duration. For longer-running operations, use visibility extensions rather than relying on an arbitrarily large fixed timeout.

### Retrieve the queue URL

```bash
export STANDARD_QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name order-events \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

Retrieve its ARN:

```bash
export STANDARD_QUEUE_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION" \
    --query 'Attributes.QueueArn' \
    --output text)"
```

Verify:

```bash
echo "$STANDARD_QUEUE_URL"
echo "$STANDARD_QUEUE_ARN"
```

### Inspect the queue

```bash
aws sqs get-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Important attributes include:

- `QueueArn`
- `VisibilityTimeout`
- `MessageRetentionPeriod`
- `ReceiveMessageWaitTimeSeconds`
- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `SqsManagedSseEnabled`
- `KmsMasterKeyId`

### Configure long polling

Long polling allows SQS to wait for messages before returning an empty response.

Configure it at queue level:

```bash
aws sqs set-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region "$AWS_REGION"
```

Long polling reduces unnecessary receive requests and empty responses.

It is generally preferable to short polling for continuously running consumers.

## Create a FIFO Queue

### FIFO naming requirement

FIFO queue names must end with `.fifo`.

Example:

```text
order-events.fifo
```

The suffix is mandatory. A queue without the suffix is a standard queue.

### Create a FIFO queue

Create a FIFO queue with content-based deduplication:

```bash
aws sqs create-queue \
    --queue-name order-events.fifo \
    --attributes '{
      "FifoQueue": "true",
      "ContentBasedDeduplication": "true",
      "VisibilityTimeout": "60",
      "MessageRetentionPeriod": "345600",
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region "$AWS_REGION"
```

Retrieve its URL:

```bash
export FIFO_QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name order-events.fifo \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

Retrieve its ARN:

```bash
export FIFO_QUEUE_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$FIFO_QUEUE_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION" \
    --query 'Attributes.QueueArn' \
    --output text)"
```

### FIFO queue attributes

| Attribute | Purpose |
|---|---|
| `FifoQueue` | Identifies the queue as FIFO |
| `ContentBasedDeduplication` | Enables content-based deduplication |
| `VisibilityTimeout` | Controls how long received messages remain invisible |
| `MessageRetentionPeriod` | Defines message retention |
| `ReceiveMessageWaitTimeSeconds` | Configures long polling |
| `DeduplicationScope` | Defines the deduplication scope when configured |
| `FifoThroughputLimit` | Controls the FIFO throughput mode when configured |

Inspect the queue:

```bash
aws sqs get-queue-attributes \
    --queue-url "$FIFO_QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

## Understand MessageGroupId

`MessageGroupId` identifies the logical sequence to which a message belongs.

SQS guarantees ordering within a message group.

For an order-processing system, use the order ID as the message group:

```text
MessageGroupId = order_id
```

Example:

```text
Order 1001:
    order.created
    payment.completed
    order.shipped

Order 1002:
    order.created
    payment.completed
    order.cancelled
```

Messages for order 1001 are processed in sequence. Messages for order 1002 can be processed independently.

### Why message groups matter

Without message groups, FIFO cannot determine which messages belong to the same ordered workflow.

A poor group design can also reduce concurrency.

For example, using one constant group ID:

```text
MessageGroupId = "orders"
```

causes all messages to belong to the same group. This serializes processing and limits parallelism.

Using an entity identifier allows independent groups to progress concurrently:

```text
MessageGroupId = order_id
```

### Group design recommendations

| Workload | MessageGroupId |
|---|---|
| Order lifecycle | `order_id` |
| Account balance updates | `account_id` |
| Customer activity sequence | `customer_id` |
| Inventory updates | `product_id` |
| Device telemetry ordering | `device_id` |

Choose a group identifier based on the entity whose state transitions must remain ordered.

Avoid using a high-cardinality identifier that changes for every message when those messages actually belong to the same business sequence.

## Understand MessageDeduplicationId

FIFO queues support message deduplication within a five-minute deduplication interval.

There are two approaches.

### Explicit deduplication ID

The producer supplies a stable identifier:

```text
MessageDeduplicationId = event_id
```

Example:

```text
evt-order-1001-created
```

If the same deduplication ID is sent again within the deduplication interval and applicable scope, SQS suppresses the duplicate send.

Explicit deduplication is useful when the producer already has a stable event identifier.

### Content-based deduplication

Enable content-based deduplication:

```json
{
  "FifoQueue": "true",
  "ContentBasedDeduplication": "true"
}
```

SQS generates the deduplication ID using a SHA-256 hash of the message body.

Important limitations:

- Message attributes are not included in the content-based hash.
- Different message bodies produce different hashes.
- Identical message bodies can be treated as duplicates within the deduplication interval.
- The deduplication interval is five minutes.

Use explicit deduplication IDs when business event identity is more reliable than payload equality.

Content-based deduplication is useful when the message body itself represents the identity of the event.

## Send Messages to a Standard Queue

### Send using AWS CLI

Create `order-event.json`:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "order_id": "order-1001",
  "customer_id": "customer-501",
  "total_amount": "1499.00"
}
```

Send the message:

```bash
aws sqs send-message \
    --queue-url "$STANDARD_QUEUE_URL" \
    --message-body file://order-event.json \
    --message-attributes '{
      "event_type": {
        "DataType": "String",
        "StringValue": "order.created"
      }
    }' \
    --region "$AWS_REGION"
```

The response includes a message ID and MD5 checksums.

### Send using Python Boto3

```python
import json

import boto3


sqs = boto3.client("sqs", region_name="ap-south-1")

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-events"

event = {
    "event_id": "evt-1001",
    "event_type": "order.created",
    "order_id": "order-1001",
    "customer_id": "customer-501",
    "total_amount": "1499.00",
}

response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created",
        }
    },
)

print(response["MessageId"])
```

For production code, load queue URLs and Regions from validated application configuration rather than hardcoding them.

## Send Messages to a FIFO Queue

FIFO messages require a message group ID.

When content-based deduplication is disabled, the producer must also provide a message deduplication ID.

### Send using AWS CLI

```bash
aws sqs send-message \
    --queue-url "$FIFO_QUEUE_URL" \
    --message-body file://order-event.json \
    --message-group-id "order-1001" \
    --message-deduplication-id "evt-1001" \
    --region "$AWS_REGION"
```

If content-based deduplication is enabled, the explicit deduplication ID can be omitted.

### Send using Python Boto3

```python
import json

import boto3


sqs = boto3.client("sqs", region_name="ap-south-1")

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-events.fifo"

event = {
    "event_id": "evt-1001",
    "event_type": "order.created",
    "order_id": "order-1001",
    "customer_id": "customer-501",
    "total_amount": "1499.00",
}

response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps(event),
    MessageGroupId=event["order_id"],
    MessageDeduplicationId=event["event_id"],
)

print(response["MessageId"])
```

The event ID provides stable deduplication identity, while the order ID defines the ordering boundary.

## Send Multiple FIFO Messages

FIFO ordering becomes important when publishing multiple state transitions for the same entity.

Example:

```python
events = [
    {
        "event_id": "evt-1001-created",
        "event_type": "order.created",
        "order_id": "order-1001",
    },
    {
        "event_id": "evt-1001-paid",
        "event_type": "payment.completed",
        "order_id": "order-1001",
    },
    {
        "event_id": "evt-1001-shipped",
        "event_type": "order.shipped",
        "order_id": "order-1001",
    },
]
```

Publish each event using the same group ID:

```python
import json


for event in events:
    sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(event),
        MessageGroupId=event["order_id"],
        MessageDeduplicationId=event["event_id"],
    )
```

Messages in the same group are processed in order.

For production systems, consider the following:

- Publish related events in the intended sequence.
- Use stable event identifiers.
- Avoid concurrent publishers racing to publish state transitions for the same entity.
- Use an outbox dispatcher that preserves per-entity event ordering.
- Ensure consumers do not delete messages before successful processing.

FIFO ordering cannot correct an incorrectly ordered producer.

## Receive Messages from Standard Queues

Receive up to 10 messages:

```bash
aws sqs receive-message \
    --queue-url "$STANDARD_QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-system-attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

The response includes:

- Message ID.
- Message body.
- Receipt handle.
- Message attributes.
- System attributes.

The receipt handle is required for deletion and visibility changes.

### Delete a message

```bash
aws sqs delete-message \
    --queue-url "$STANDARD_QUEUE_URL" \
    --receipt-handle "<RECEIPT_HANDLE>" \
    --region "$AWS_REGION"
```

Delete only after successful business processing.

## Receive Messages from FIFO Queues

FIFO consumers use the same receive API:

```bash
aws sqs receive-message \
    --queue-url "$FIFO_QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-system-attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

The response includes FIFO-related attributes such as:

- `MessageGroupId`
- `MessageDeduplicationId`
- `SequenceNumber`

A consumer should use these attributes when diagnosing ordering or processing behavior.

### FIFO visibility behavior

If a message in a group is received but not deleted, later messages in that group remain blocked from being delivered while the earlier message is in flight.

This preserves ordering but creates a throughput dependency on the processing time of the earliest message.

A failed message can therefore delay all later messages in its group.

Design failure handling carefully, especially for workflows with strict ordering requirements.

## Configure Queue Attributes

Queue attributes control delivery, retention, visibility, and encryption behavior.

### Change visibility timeout

```bash
aws sqs set-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attributes '{
      "VisibilityTimeout": "120"
    }' \
    --region "$AWS_REGION"
```

A longer timeout reduces premature redelivery but increases recovery time after a worker crash.

### Change message retention

```bash
aws sqs set-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attributes '{
      "MessageRetentionPeriod": "604800"
    }' \
    --region "$AWS_REGION"
```

This configures seven days of retention.

SQS retention periods range from 60 seconds to 14 days.

### Configure long polling

```bash
aws sqs set-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attributes '{
      "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region "$AWS_REGION"
```

### Configure encryption

SQS supports server-side encryption using SQS-managed encryption or AWS KMS.

For SQS-managed encryption:

```bash
aws sqs set-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attributes '{
      "SqsManagedSseEnabled": "true"
    }' \
    --region "$AWS_REGION"
```

For customer-managed KMS encryption, configure `KmsMasterKeyId` with the intended KMS key identifier and ensure that the key policy and IAM permissions support the workload.

Inspect the encryption configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$STANDARD_QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Encryption should be designed together with key access, rotation, auditing, and application permissions.

## Configure Dead-Letter Queues

Both Standard and FIFO queues support dead-letter queue configurations.

A DLQ captures messages that repeatedly fail processing.

### Standard queue DLQ

The source and DLQ should both be standard queues.

### FIFO queue DLQ

The source and DLQ should both be FIFO queues.

For example:

```text
order-events.fifo
order-events-dlq.fifo
```

Retrieve the DLQ ARN:

```bash
export FIFO_DLQ_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$FIFO_DLQ_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region "$AWS_REGION")"
```

Create the redrive policy:

```json
{
  "deadLetterTargetArn": "REPLACE_WITH_FIFO_DLQ_ARN",
  "maxReceiveCount": 5
}
```

Apply it:

```bash
jq --arg arn "$FIFO_DLQ_ARN" \
    '.deadLetterTargetArn = $arn' \
    fifo-redrive-policy.json > fifo-redrive-policy-rendered.json
```

```bash
aws sqs set-queue-attributes \
    --queue-url "$FIFO_QUEUE_URL" \
    --attributes file://fifo-redrive-policy-rendered.json \
    --region "$AWS_REGION"
```

A DLQ can affect FIFO processing semantics. Moving a failed message out of its original group allows later messages to proceed, so strict business sequencing may be affected.

Before redriving a failed FIFO message, determine whether later messages in the same group have already been processed. Replaying an older event after later state transitions may require reconciliation rather than simple redelivery.

## Implement Queue Creation with Boto3

Use Boto3 when queue creation must be automated as part of application infrastructure tooling.

```python
import boto3


sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
)


def create_standard_queue(name: str) -> str:
    response = sqs.create_queue(
        QueueName=name,
        Attributes={
            "VisibilityTimeout": "60",
            "MessageRetentionPeriod": "345600",
            "ReceiveMessageWaitTimeSeconds": "20",
        },
    )

    return response["QueueUrl"]


def create_fifo_queue(name: str) -> str:
    if not name.endswith(".fifo"):
        raise ValueError("FIFO queue names must end with .fifo")

    response = sqs.create_queue(
        QueueName=name,
        Attributes={
            "FifoQueue": "true",
            "ContentBasedDeduplication": "false",
            "VisibilityTimeout": "60",
            "MessageRetentionPeriod": "345600",
            "ReceiveMessageWaitTimeSeconds": "20",
        },
    )

    return response["QueueUrl"]


standard_url = create_standard_queue("orders-standard")

fifo_url = create_fifo_queue("orders-ordered.fifo")

print(standard_url)
print(fifo_url)
```

For FIFO queues with content-based deduplication disabled, producers must supply a deduplication ID when sending messages.

`CreateQueue` is idempotent only when an existing queue with the same name has matching attributes. If the existing queue has different attributes, the operation returns an error. Use explicit infrastructure management for configuration changes.

## Terraform Configuration

For long-lived infrastructure, define queues and their policies through Terraform.

### Standard queue

```hcl
resource "aws_sqs_queue" "orders_standard" {
  name                       = "orders-standard"
  visibility_timeout_seconds = 60
  message_retention_seconds  = 345600
  receive_wait_time_seconds  = 20

  sqs_managed_sse_enabled = true

  tags = {
    Environment = "development"
    Service     = "orders"
  }
}
```

### Standard queue DLQ

```hcl
resource "aws_sqs_queue" "orders_standard_dlq" {
  name                      = "orders-standard-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true

  tags = {
    Environment = "development"
    Service     = "orders"
  }
}
```

Configure the redrive policy:

```hcl
resource "aws_sqs_queue_redrive_policy" "orders_standard" {
  queue_url = aws_sqs_queue.orders_standard.id

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_standard_dlq.arn
    maxReceiveCount     = 5
  })
}
```

### FIFO queue

```hcl
resource "aws_sqs_queue" "orders_fifo" {
  name                        = "orders-ordered.fifo"
  fifo_queue                  = true
  content_based_deduplication = false

  visibility_timeout_seconds = 60
  message_retention_seconds  = 345600
  receive_wait_time_seconds  = 20

  sqs_managed_sse_enabled = true

  tags = {
    Environment = "development"
    Service     = "orders"
  }
}
```

### FIFO dead-letter queue

```hcl
resource "aws_sqs_queue" "orders_fifo_dlq" {
  name                        = "orders-ordered-dlq.fifo"
  fifo_queue                  = true
  content_based_deduplication = true

  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true

  tags = {
    Environment = "development"
    Service     = "orders"
  }
}
```

Configure FIFO redrive:

```hcl
resource "aws_sqs_queue_redrive_policy" "orders_fifo" {
  queue_url = aws_sqs_queue.orders_fifo.id

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_fifo_dlq.arn
    maxReceiveCount     = 5
  })
}
```

For production, manage queue policies, KMS configuration, IAM permissions, and monitoring alongside queue definitions.

Validate the configuration:

```bash
terraform fmt -check
terraform validate
terraform plan
```

## Production Design Considerations

### Choosing the message group boundary

The message group determines where ordering is required.

A group that is too broad reduces concurrency. A group that is too narrow can fail to preserve business ordering.

For example, if an account balance is updated by multiple transactions, using `account_id` as the message group preserves the account's sequence.

Using a transaction ID would create independent groups and would not protect the account's overall ordering.

### Consumer idempotency

Both queue types require application-level failure handling.

For example, a consumer may:

1. Receive a message.
2. Commit a database transaction.
3. Crash before deleting the message.

SQS can deliver the message again.

Use a unique event ID and a database constraint to prevent duplicate business operations.

### Visibility timeout

The visibility timeout must be aligned with processing duration.

For long-running jobs:

- Measure processing latency.
- Extend visibility periodically.
- Handle extension failures.
- Avoid deleting messages before committing business operations.

### FIFO throughput

FIFO throughput depends on the configured throughput mode and the number of active message groups.

A single message group limits parallelism because its messages must be processed sequentially.

Distribute messages across independent groups where business semantics allow it.

### High availability

SQS is a regional managed service designed for high availability.

For production systems:

- Deploy consumers across multiple Availability Zones.
- Use workload identities for AWS access.
- Configure suitable message retention.
- Monitor queue age and backlog.
- Maintain DLQ recovery procedures.
- Use infrastructure as code.
- Define regional recovery requirements explicitly.

### Security

Apply least-privilege permissions:

| Component | Required access |
|---|---|
| Publisher | `sqs:SendMessage` |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` |
| Consumer with visibility extension | `sqs:ChangeMessageVisibility` |
| Infrastructure deployment | Required SQS and IAM management actions |

Use queue resource policies when cross-account or service-based access is required.

Enable encryption and protect KMS permissions when using customer-managed keys.

Never place credentials or unnecessary sensitive information in message bodies.

## Common Mistakes and Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Creating a FIFO queue without `.fifo` | Queue creation fails | Use the required suffix |
| Omitting `MessageGroupId` | FIFO send fails | Supply a stable business group identifier |
| Omitting deduplication ID when required | FIFO send fails | Provide an explicit ID or enable content-based deduplication |
| Using one group for all messages | Processing becomes serialized | Choose a group based on the entity requiring ordering |
| Assuming FIFO means exactly-once business execution | Duplicate business effects remain possible | Implement application idempotency |
| Assuming Standard preserves ordering | Business state transitions may be processed out of order | Use FIFO when ordering is required |
| Using different group IDs for related events | Required ordering is lost | Use a consistent entity-based group ID |
| Publishing events concurrently without sequencing | Events can enter a group in the wrong order | Serialize or sequence publication per entity |
| Setting visibility timeout too low | Messages can be processed concurrently | Measure processing duration and extend visibility |
| Ignoring FIFO DLQ behavior | Later messages may progress after an earlier message is moved | Reconcile business state before replay |
| Treating queue creation as configuration management | Existing queues may have unexpected attributes | Inspect attributes and manage infrastructure declaratively |

## Validation Checklist

### Standard queue

- [ ] Queue name does not end with `.fifo`.
- [ ] Queue URL and ARN are correct.
- [ ] Visibility timeout matches expected processing duration.
- [ ] Message retention is configured.
- [ ] Long polling is enabled where appropriate.
- [ ] Encryption configuration is verified.
- [ ] DLQ and redrive policy are configured.
- [ ] Publisher and consumer IAM permissions are scoped correctly.

### FIFO queue

- [ ] Queue name ends with `.fifo`.
- [ ] `FifoQueue` is set to `true`.
- [ ] Deduplication mode is configured.
- [ ] Producers supply `MessageGroupId`.
- [ ] Producers supply `MessageDeduplicationId` when required.
- [ ] Group IDs reflect the business ordering boundary.
- [ ] Consumer concurrency respects per-group ordering.
- [ ] FIFO DLQ is also FIFO.
- [ ] Replay procedures account for message ordering.

### Application integration

- [ ] Message contracts are versioned.
- [ ] Event IDs are stable.
- [ ] Consumers are idempotent.
- [ ] Messages are deleted only after successful processing.
- [ ] Visibility timeout extension is implemented where necessary.
- [ ] Queue backlog and DLQ metrics are monitored.
- [ ] Infrastructure is managed through Terraform or an equivalent deployment process.

## Interview Questions

**When should Standard queues be preferred over FIFO queues?**

Use Standard queues when messages can be processed independently, strict ordering is unnecessary, and high throughput is important.

**What does `MessageGroupId` control?**

It identifies the ordered message group in a FIFO queue. Messages within a group are processed in order, while different groups can progress concurrently.

**What is the difference between `MessageGroupId` and `MessageDeduplicationId`?**

`MessageGroupId` defines the ordering boundary. `MessageDeduplicationId` identifies duplicate sends within the supported deduplication interval.

**Does FIFO guarantee exactly-once business processing?**

No. FIFO supports deduplication of sends within defined limits, but consumers still need idempotency because failures can occur after business processing and before message deletion.

**Why can a single FIFO message group reduce throughput?**

Messages in one group must be processed in order. An unprocessed message can block later messages in that group, limiting parallel processing.

**Can Standard and FIFO queues use the same type of DLQ?**

No. Standard queues require standard DLQs, and FIFO queues require FIFO DLQs.

**Can FIFO queues process messages concurrently?**

Yes. Different message groups can be processed concurrently, while ordering is preserved within each group.

## Key Takeaways

- Standard queues provide high-throughput asynchronous delivery with at-least-once semantics and best-effort ordering; FIFO queues provide ordering within message groups and deduplication support.
- Choose `MessageGroupId` according to the business entity whose state transitions must remain ordered.
- Use stable event IDs for FIFO deduplication and database-enforced idempotency for reliable business processing.
- FIFO ordering depends on correct producer sequencing, consumer behavior, visibility configuration, and deliberate DLQ recovery.
- Manage queue configuration, encryption, access policies, monitoring, and dead-letter handling through repeatable infrastructure automation.