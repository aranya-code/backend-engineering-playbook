# 03- Message Send and Receive Commands

## Overview

Amazon Simple Queue Service (Amazon SQS) provides message-based communication between distributed application components. Producers publish messages to queues, and consumers retrieve and process them asynchronously.

AWS CLI exposes commands for sending, receiving, inspecting, and deleting messages. These operations form the foundation of asynchronous backend workflows such as order processing, payment notifications, background jobs, and event-driven microservices.

Understanding message lifecycle operations is essential because SQS uses at-least-once delivery for Standard queues. Messages are not automatically removed after retrieval. Consumers must explicitly delete successfully processed messages using the receipt handle returned by SQS.

This document covers:

- Sending individual and batch messages.
- Receiving and inspecting messages.
- Understanding message attributes and system attributes.
- Deleting messages and managing visibility.
- Working with FIFO queues.
- Implementing reliable producer and consumer workflows.
- Handling retries, duplicate delivery, and operational failures.

## SQS Message Lifecycle

An SQS message passes through several states during its lifecycle.

```mermaid
flowchart TD
    A["Producer creates message"] --> B["SendMessage"]
    B --> C["Message stored in SQS"]
    C --> D["Consumer calls ReceiveMessage"]
    D --> E["Message becomes temporarily invisible"]
    E --> F{"Processing successful?"}
    F -->|Yes| G["DeleteMessage"]
    G --> H["Message permanently removed"]
    F -->|No| I["Message remains undeleted"]
    I --> J["Visibility timeout expires"]
    J --> D
```

The important lifecycle stages are:

| Stage | Operation | Description |
|---|---|---|
| Publish | `send-message` | Producer sends a message to SQS |
| Store | Internal SQS operation | SQS stores the message |
| Receive | `receive-message` | Consumer retrieves the message |
| Hide | Visibility timeout | Message becomes temporarily invisible |
| Process | Application operation | Consumer executes business logic |
| Acknowledge | `delete-message` | Consumer removes successfully processed message |
| Retry | Visibility expiration | Undeleted message becomes available again |

A successful `ReceiveMessage` operation does not remove the message from the queue.

This distinction is fundamental to SQS consumer design.

## Sending Messages

### Send a Basic Message

Use `send-message` to publish an individual message.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body "Process order ORD-1001" \
    --region ap-south-1
```

Example response:

```json
{
    "MD5OfMessageBody": "f0f7d4...",
    "MessageId": "a1b2c3d4-e5f6-7890-abcd-123456789012"
}
```

The response contains:

| Field | Description |
|---|---|
| `MessageId` | Unique identifier assigned to the message |
| `MD5OfMessageBody` | MD5 digest of the message body |
| `MD5OfMessageAttributes` | Digest of message attributes, when applicable |
| `SequenceNumber` | Sequence number for FIFO messages |

The `MessageId` identifies the published message. It is not the receipt handle used to delete a received message.

### Send a JSON Message

Backend services commonly publish structured JSON payloads.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{
        "event_id": "evt-1001",
        "event_type": "order.created",
        "order_id": "ORD-1001",
        "customer_id": "CUS-501",
        "amount": 2499.50,
        "currency": "INR"
    }' \
    --region ap-south-1
```

A structured message should contain enough information for the consumer to identify and process the event.

Recommended fields include:

| Field | Purpose |
|---|---|
| `event_id` | Application-level idempotency identifier |
| `event_type` | Identifies the event or operation |
| `aggregate_id` | Identifies the business entity |
| `occurred_at` | Event creation timestamp |
| `schema_version` | Supports payload evolution |
| `data` | Business payload |

Example production-oriented envelope:

```json
{
    "event_id": "evt-1001",
    "event_type": "order.created",
    "schema_version": 1,
    "occurred_at": "2026-11-22T10:30:00Z",
    "aggregate_id": "ORD-1001",
    "data": {
        "customer_id": "CUS-501",
        "amount": 2499.50,
        "currency": "INR"
    }
}
```

Keep message schemas versioned and compatible with deployed consumers.

### Send a Message from a JSON File

For complex payloads, use a file instead of embedding JSON directly in the command.

Create `order-event.json`:

```json
{
    "event_id": "evt-1002",
    "event_type": "order.created",
    "schema_version": 1,
    "data": {
        "order_id": "ORD-1002",
        "customer_id": "CUS-502",
        "amount": 1599.00,
        "currency": "INR"
    }
}
```

Send the file content as the message body:

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body file://order-event.json \
    --region ap-south-1
```

`file://` reads the local file content and passes it as the message body.

Do not confuse this with `--cli-input-json`, which supplies AWS CLI operation parameters rather than directly representing the message body.

### Send a Message with Delay

Use `--delay-seconds` to delay delivery of an individual Standard queue message.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body "Process this job after 60 seconds" \
    --delay-seconds 60 \
    --region ap-south-1
```

The supported delay range is 0–900 seconds.

Important considerations:

- Per-message delay is supported for Standard queues.
- FIFO queues do not support individual message timers.
- Queue-level delay is configured separately through the queue's `DelaySeconds` attribute.
- Delay controls initial delivery, not visibility after receiving a message.

Use delayed delivery for short scheduling requirements. For long-term scheduling, use an appropriate scheduling service rather than keeping application jobs in a queue with long delays.

### Send a Message with Message Attributes

Message attributes provide metadata separate from the message body.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{"order_id":"ORD-1003","status":"created"}' \
    --message-attributes '{
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created"
        },
        "source": {
            "DataType": "String",
            "StringValue": "orders-api"
        },
        "priority": {
            "DataType": "Number",
            "StringValue": "5"
        }
    }' \
    --region ap-south-1
```

Message attributes support additional metadata without modifying the business payload.

Supported attribute data types include:

| Data type | Description |
|---|---|
| `String` | Text metadata |
| `Number` | Numeric metadata represented as a string |
| `Binary` | Binary metadata |

Custom data type labels can also be used with supported String, Number, and Binary types.

Use attributes for metadata such as:
- Event category.
- Source service.
- Routing information.
- Priority.
- Tenant identifier.

Do not use message attributes as a replacement for essential business data.

SQS message attributes are distinct from message system attributes. System attributes are managed by SQS and expose transport-related metadata.

### Send Messages to a FIFO Queue

FIFO queues require a `MessageGroupId`.

```bash
aws sqs send-message \
    --queue-url "$FIFO_QUEUE_URL" \
    --message-body '{
        "event_id": "evt-2001",
        "order_id": "ORD-2001",
        "status": "created"
    }' \
    --message-group-id "ORD-2001" \
    --region ap-south-1
```

Messages with the same message group identifier are processed in order.

For example:

```text
Message 1: Order ORD-2001 created
Message 2: Order ORD-2001 paid
Message 3: Order ORD-2001 shipped
```

Using `ORD-2001` as the message group identifier preserves ordering for that order.

Different message groups can be processed concurrently.

Choose the group identifier according to the business entity that requires ordered processing.

### FIFO Message Deduplication

FIFO queues support deduplication to suppress duplicate message submissions within the deduplication interval.

The default deduplication interval is five minutes.

Use an explicit `MessageDeduplicationId`:

```bash
aws sqs send-message \
    --queue-url "$FIFO_QUEUE_URL" \
    --message-body '{"order_id":"ORD-2001","status":"paid"}' \
    --message-group-id "ORD-2001" \
    --message-deduplication-id "order-ORD-2001-paid-v1" \
    --region ap-south-1
```

Alternatively, enable content-based deduplication when creating the queue.

```bash
aws sqs create-queue \
    --queue-name orders-processing.fifo \
    --attributes '{
        "FifoQueue": "true",
        "ContentBasedDeduplication": "true"
    }' \
    --region ap-south-1
```

When content-based deduplication is enabled, SQS derives the deduplication identifier from the message body.

Message attributes are not included in the generated hash.

Use explicit identifiers when business-level deduplication must be independent of message-body serialization.

Deduplication prevents certain duplicate sends within the configured interval. It does not guarantee exactly-once execution of downstream business operations.

## Sending Messages in Batches

Batch operations reduce API request overhead when publishing multiple messages.

Use `send-message-batch` to send up to 10 messages in one request.

### Send a Standard Queue Batch

```bash
aws sqs send-message-batch \
    --queue-url "$QUEUE_URL" \
    --entries '[
        {
            "Id": "msg1",
            "MessageBody": "{\"order_id\":\"ORD-3001\",\"status\":\"created\"}"
        },
        {
            "Id": "msg2",
            "MessageBody": "{\"order_id\":\"ORD-3002\",\"status\":\"created\"}"
        },
        {
            "Id": "msg3",
            "MessageBody": "{\"order_id\":\"ORD-3003\",\"status\":\"created\"}"
        }
    ]' \
    --region ap-south-1
```

Example response:

```json
{
    "Successful": [
        {
            "Id": "msg1",
            "MessageId": "message-id-1",
            "MD5OfMessageBody": "..."
        },
        {
            "Id": "msg2",
            "MessageId": "message-id-2",
            "MD5OfMessageBody": "..."
        }
    ],
    "Failed": [
        {
            "Id": "msg3",
            "SenderFault": true,
            "Code": "InvalidMessageContents",
            "Message": "The message contains invalid content."
        }
    ]
}
```

Batch operations can partially succeed.

A successful HTTP response does not mean every entry succeeded. Always inspect both `Successful` and `Failed`.

### Batch Entry Constraints

| Constraint | Requirement |
|---|---|
| Maximum entries | 10 per request |
| Maximum individual message size | 1 MiB |
| Maximum aggregate batch payload | 1 MiB |
| Entry identifier | Unique within the batch |
| Entry identifier format | Alphanumeric, hyphen, and underscore characters |
| Batch result | Individual success or failure per entry |

The aggregate batch size includes the message bodies and applicable message attributes.

### Send a FIFO Batch

FIFO batch entries must include message group identifiers.

```bash
aws sqs send-message-batch \
    --queue-url "$FIFO_QUEUE_URL" \
    --entries '[
        {
            "Id": "msg1",
            "MessageBody": "{\"order_id\":\"ORD-4001\",\"status\":\"created\"}",
            "MessageGroupId": "ORD-4001",
            "MessageDeduplicationId": "ORD-4001-created-v1"
        },
        {
            "Id": "msg2",
            "MessageBody": "{\"order_id\":\"ORD-4002\",\"status\":\"created\"}",
            "MessageGroupId": "ORD-4002",
            "MessageDeduplicationId": "ORD-4002-created-v1"
        }
    ]' \
    --region ap-south-1
```

For FIFO batch operations:
- Each entry must have a unique batch identifier.
- Each entry must include a message group identifier.
- Deduplication identifiers are required unless content-based deduplication is enabled.
- Ordering is maintained according to FIFO message group semantics.
- A failed batch entry does not imply that every other entry failed.

Design retries around individual failed entries rather than resending the entire batch blindly.

## Receiving Messages

### Receive a Message

Use `receive-message` to retrieve messages from a queue.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --region ap-south-1
```

If a message is available, SQS returns its body and metadata.

Example response:

```json
{
    "Messages": [
        {
            "MessageId": "a1b2c3d4-e5f6-7890-abcd-123456789012",
            "ReceiptHandle": "AQEBexample-receipt-handle...",
            "MD5OfBody": "...",
            "Body": "{\"order_id\":\"ORD-1001\",\"status\":\"created\"}"
        }
    ]
}
```

Important fields:

| Field | Description |
|---|---|
| `MessageId` | Identifier assigned when the message was sent |
| `ReceiptHandle` | Temporary identifier for a particular receive operation |
| `Body` | Message payload |
| `MD5OfBody` | MD5 digest of the message body |
| `Attributes` | Requested SQS system attributes |
| `MessageAttributes` | Requested custom message attributes |

The receipt handle is required for deleting a message or changing its visibility.

It is not interchangeable with the message ID.

### Receive Multiple Messages

Use `--max-number-of-messages` to retrieve multiple messages in a single request.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --region ap-south-1
```

The maximum number of messages per receive request is 10.

SQS may return fewer messages than requested, even when additional messages are available.

Consumers must not assume that every receive request returns the requested number of messages.

### Configure Long Polling

Long polling allows SQS to wait for messages before returning an empty response.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --region ap-south-1
```

The maximum wait time is 20 seconds.

Long polling:
- Reduces empty responses.
- Reduces unnecessary API requests.
- Improves consumer efficiency.
- Can reduce polling-related costs.

For continuously running workers, long polling is generally preferable to short polling.

Configure the HTTP read timeout to exceed the long-polling wait duration, with sufficient additional time for network overhead.

### Receive with a Custom Visibility Timeout

The receive operation can override the queue's default visibility timeout for the returned messages.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --visibility-timeout 180 \
    --max-number-of-messages 5 \
    --wait-time-seconds 20 \
    --region ap-south-1
```

This setting applies to messages received by this request.

It does not permanently modify the queue's default visibility timeout.

### Retrieve Message Attributes

Use `--message-attribute-names` to request custom message attributes.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --message-attribute-names All \
    --max-number-of-messages 10 \
    --region ap-south-1
```

To retrieve selected attributes:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --message-attribute-names event_type source priority \
    --region ap-south-1
```

The returned attributes are included in `MessageAttributes`.

### Retrieve System Attributes

Use `--attribute-names` to request SQS system attributes.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

To retrieve selected system attributes:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateReceiveCount \
        SentTimestamp \
        ApproximateFirstReceiveTimestamp \
        MessageGroupId \
    --region ap-south-1
```

Common system attributes:

| Attribute | Description |
|---|---|
| `ApproximateReceiveCount` | Approximate number of times the message has been received |
| `SentTimestamp` | Time when the message was sent |
| `ApproximateFirstReceiveTimestamp` | Time when the message was first received |
| `MessageGroupId` | FIFO message group identifier |
| `MessageDeduplicationId` | FIFO deduplication identifier |
| `SequenceNumber` | FIFO sequence number |

For new implementations, use `--message-system-attribute-names` to request system attributes. The older `--attribute-names` parameter is retained for compatibility.

### Receive Messages with All Metadata

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-attribute-names All \
    --message-system-attribute-names All \
    --region ap-south-1
```

This is useful during development and troubleshooting.

In production, request only the attributes required by the consumer to reduce response size and unnecessary data handling.

## Short Polling vs Long Polling

SQS supports two polling approaches.

| Feature | Short Polling | Long Polling |
|---|---|---|
| Wait duration | Returns immediately | Waits up to 20 seconds |
| Empty responses | More common | Reduced |
| API request frequency | Potentially high | Lower |
| Cost efficiency | Can be lower | Generally better |
| Latency | Can return immediately | Waits for messages when necessary |
| Typical usage | Specific low-latency or compatibility cases | Continuous background consumers |

Short polling samples a subset of SQS servers and may return no messages even when messages exist elsewhere in the queue.

Long polling queries more broadly and waits for available messages until a message is available or the wait period expires.

For most continuously running backend consumers, configure long polling at the queue or receive-request level.

## Deleting Messages

### Delete a Message

After successfully processing a message, delete it using the receipt handle.

```bash
aws sqs delete-message \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --region ap-south-1
```

A successful delete permanently removes the message from the queue.

The receipt handle is returned by `receive-message`.

Do not use the `MessageId` in place of the receipt handle.

### Why the Receipt Handle Matters

Every time a message is received, SQS returns a receipt handle associated with that receive operation.

A later receive of the same message can produce a different receipt handle.

Use the most recently received receipt handle when deleting or changing visibility.

An older receipt handle may not successfully delete the current message delivery.

### Delete Multiple Messages

Use `delete-message-batch` to delete up to 10 messages in one request.

```bash
aws sqs delete-message-batch \
    --queue-url "$QUEUE_URL" \
    --entries '[
        {
            "Id": "msg1",
            "ReceiptHandle": "receipt-handle-1"
        },
        {
            "Id": "msg2",
            "ReceiptHandle": "receipt-handle-2"
        }
    ]' \
    --region ap-south-1
```

The batch response contains separate `Successful` and `Failed` entries.

Inspect both collections. A successful API response does not guarantee that all messages were deleted.

### Delete Messages After Processing

The correct consumer sequence is:

1. Receive a message.
2. Validate the message structure.
3. Execute the business operation.
4. Commit durable business state.
5. Delete the message.

For database-backed processing, commit the transaction before deleting the message.

```mermaid
sequenceDiagram
    participant Q as SQS
    participant W as Worker
    participant DB as PostgreSQL

    W->>Q: ReceiveMessage
    Q-->>W: Message + ReceiptHandle
    W->>DB: Begin transaction
    W->>DB: Apply business operation
    W->>DB: Commit transaction
    W->>Q: DeleteMessage
    Q-->>W: Delete successful
```

There is no distributed transaction spanning an ordinary database transaction and an SQS delete operation.

If the database commit succeeds but the delete fails, the message may be delivered again.

This is why consumers must implement idempotency.

## Changing Message Visibility

### Change Visibility Timeout

Use `change-message-visibility` to change the visibility timeout of an already received message.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 180 \
    --region ap-south-1
```

The message remains invisible for the configured duration.

This is useful when processing takes longer than the original visibility timeout.

### Extend Visibility for Long-Running Jobs

Suppose a worker processes a large document and the operation may take several minutes.

Instead of configuring an excessively long default visibility timeout, the worker can extend visibility while processing.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 300 \
    --region ap-south-1
```

The timeout is measured from the visibility change operation.

The maximum visibility timeout is 12 hours from when SQS receives the message. Extending visibility does not allow the total visibility period to exceed this limit.

A heartbeat-based consumer can periodically extend visibility while work is active.

If the worker crashes, visibility eventually expires and another consumer can retry the message.

### Make a Message Immediately Available

Set visibility to zero to make a received message available again.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 0 \
    --region ap-south-1
```

Use this when a consumer decides not to process a message and wants to release it immediately.

Avoid repeatedly releasing messages without backoff. This can create a high-frequency retry loop and increase request costs.

### Visibility Timeout and Retry Behavior

A visibility timeout controls redelivery timing, but it does not implement a complete retry strategy.

A production consumer should consider:
- Processing duration.
- Retryable versus permanent failures.
- Backoff behavior.
- Maximum receive count.
- Dead-letter queue configuration.
- Idempotency.
- Poison-message handling.

For repeated processing failures, configure a dead-letter queue rather than allowing messages to circulate indefinitely.

## Receiving and Processing FIFO Messages

FIFO consumers must account for message groups and ordering.

Messages in the same group are processed in order. If a message is received but not deleted, later messages in that group are generally unavailable for processing until the earlier message is deleted or becomes visible again.

Example:

```mermaid
flowchart TD
    A["FIFO Queue"] --> B["Message Group: Order-100"]
    A --> C["Message Group: Order-200"]
    B --> D["Order created"]
    D --> E["Order paid"]
    E --> F["Order shipped"]
    C --> G["Order created"]
    G --> H["Order paid"]
```

The two order groups can progress independently.

Use message groups to balance ordering requirements and parallelism.

A poorly designed message group strategy can serialize the entire queue and reduce throughput.

## Large Message Payloads

SQS supports message bodies up to 1 MiB.

For large files, documents, or binary objects, store the payload in Amazon S3 and publish a reference through SQS.

Example message:

```json
{
    "event_id": "evt-5001",
    "event_type": "document.uploaded",
    "bucket": "company-document-storage",
    "object_key": "uploads/2026/11/document-5001.pdf",
    "content_type": "application/pdf"
}
```

Architecture:

```mermaid
flowchart LR
    A["Backend API"] --> B["Upload Object to S3"]
    B --> C["Publish S3 Object Reference"]
    C --> D["SQS Queue"]
    D --> E["Document Worker"]
    E --> F["Download Object from S3"]
    F --> G["Process Document"]
```

Advantages:
- Keeps SQS payloads small.
- Reduces message transfer overhead.
- Supports large files.
- Separates object storage from event delivery.

Security considerations:
- Restrict S3 access through IAM roles.
- Validate bucket and object identifiers.
- Avoid trusting arbitrary object URLs from message bodies.
- Define object retention and lifecycle policies.
- Handle objects being unavailable or deleted before message processing.

## Boto3 Message Operations

AWS CLI is useful for manual operations and diagnostics. Boto3 is suitable for integrating SQS into Python applications and worker services.

### Send a Message with Boto3

```python
import json
import boto3

session = boto3.Session(region_name="ap-south-1")
sqs = session.client("sqs")

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"

event = {
    "event_id": "evt-6001",
    "event_type": "order.created",
    "order_id": "ORD-6001",
    "schema_version": 1,
}

response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created",
        },
        "source": {
            "DataType": "String",
            "StringValue": "orders-api",
        },
    },
)

print(response["MessageId"])
```

### Receive Messages with Boto3

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    MessageAttributeNames=["All"],
    MessageSystemAttributeNames=["All"],
)

messages = response.get("Messages", [])

for message in messages:
    print(message["MessageId"])
    print(message["Body"])
```

The `Messages` key may be absent when no messages are returned.

Always handle the empty-response case.

### Process and Delete a Message

```python
import json

def process_message(message: dict) -> None:
    event = json.loads(message["Body"])

    event_id = event["event_id"]
    order_id = event["order_id"]

    print(f"Processing event {event_id} for order {order_id}")

def consume_once(sqs, queue_url: str) -> None:
    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=["ApproximateReceiveCount"],
    )

    for message in response.get("Messages", []):
        try:
            process_message(message)

            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=message["ReceiptHandle"],
            )

        except (KeyError, ValueError, TypeError) as exc:
            print(f"Invalid message: {exc}")
            raise
```

This is a simplified processing structure. A production worker should classify failures, implement idempotency, and integrate structured logging and retry handling.

Do not automatically delete a message when processing fails.

### Send a Batch with Boto3

```python
import json

entries = [
    {
        "Id": "order-7001",
        "MessageBody": json.dumps({
            "event_id": "evt-7001",
            "order_id": "ORD-7001",
            "status": "created",
        }),
    },
    {
        "Id": "order-7002",
        "MessageBody": json.dumps({
            "event_id": "evt-7002",
            "order_id": "ORD-7002",
            "status": "created",
        }),
    },
]

response = sqs.send_message_batch(
    QueueUrl=queue_url,
    Entries=entries,
)

for item in response.get("Successful", []):
    print(f"Sent: {item['Id']}")

for item in response.get("Failed", []):
    print(f"Failed: {item['Id']} - {item['Message']}")
```

Retry only failed entries when appropriate. Use stable application-level identifiers and ensure retries do not create unintended duplicate business operations.

## Production Consumer Reliability

### At-Least-Once Delivery

Standard SQS queues provide at-least-once delivery.

A message may be delivered more than once because:
- A worker crashes after processing but before deleting.
- A delete operation fails.
- A visibility timeout expires while processing is still running.
- Distributed delivery behavior produces a duplicate.

Consumers must assume that a message can be processed more than once.

### Implement Idempotency

Idempotency ensures that processing the same business event multiple times does not produce duplicate business effects.

A common approach is to store processed event identifiers in a database.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should insert the event identifier and apply the business operation within the same database transaction.

Conceptual transaction:

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('evt-6001')
ON CONFLICT (event_id) DO NOTHING;

-- Apply the business operation only if the event was newly inserted.

COMMIT;
```

The application must determine whether the insert created a new record before applying the business operation.

This provides a durable deduplication mechanism for database-backed processing.

For external side effects, such as payment APIs, use the provider's idempotency mechanism where available.

### Database Transaction and SQS Acknowledgment

A reliable processing sequence is:

1. Receive the SQS message.
2. Begin the database transaction.
3. Insert the event identifier into the idempotency table.
4. Apply the business operation only if the event is new.
5. Commit the transaction.
6. Delete the SQS message.

If the worker crashes after the database commit but before message deletion, the message may be delivered again. The idempotency record prevents the business operation from being repeated.

This approach does not create a distributed transaction between PostgreSQL and SQS. It makes repeated delivery safe through durable application state.

### Retry and Dead-Letter Queues

A dead-letter queue (DLQ) receives messages that exceed the configured maximum receive count.

Example architecture:

```mermaid
flowchart TD
    A["Producer"] --> B["Main SQS Queue"]
    B --> C["Consumer"]
    C --> D{"Processing successful?"}
    D -->|Yes| E["Delete Message"]
    D -->|No| F["Message becomes visible again"]
    F --> B
    B -->|Maximum receive count exceeded| G["Dead-Letter Queue"]
    G --> H["Investigate and redrive"]
```

A redrive policy determines when messages move to the DLQ.

Inspect the receive count:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --message-system-attribute-names ApproximateReceiveCount \
    --region ap-south-1
```

The receive count is approximate operational metadata and should not replace application-level failure tracking.

Use a DLQ for:
- Poison messages.
- Repeated validation failures.
- Persistent downstream failures.
- Messages requiring manual investigation.

Do not automatically redrive every DLQ message without understanding the failure cause.

### Retry Backoff

Repeated immediate retries can overload downstream systems.

Use controlled backoff for transient failures.

For example:

| Attempt | Suggested delay |
|---|---:|
| First retry | 5 seconds |
| Second retry | 15 seconds |
| Third retry | 30 seconds |
| Fourth retry | 60 seconds |

SQS does not automatically implement this exponential retry schedule for every message. The application must manage retry timing, or use an architecture that supports delayed retries.

For Standard queues, per-message delay can be used for short retry delays. FIFO queues do not support per-message timers, so retry scheduling needs a different design.

A common architecture uses separate retry queues or a scheduling mechanism to manage delayed retries.

## Performance and Scaling Considerations

### Batch Operations

Batch operations reduce the number of API calls.

| Operation | Single-message API | Batch API |
|---|---|---|
| Send | `send-message` | `send-message-batch` |
| Delete | `delete-message` | `delete-message-batch` |

Batching improves request efficiency but introduces partial-success handling.

Do not treat a batch as an atomic transaction.

### Consumer Concurrency

Consumer throughput depends on:
- Number of active workers.
- Number of messages received per request.
- Message processing duration.
- Visibility timeout.
- Downstream database capacity.
- API rate limits.
- Queue type and message-group distribution.

Scale workers according to the oldest-message age and queue depth, while protecting downstream services from overload.

For FIFO queues, concurrency is also constrained by the number of active message groups and their ordering requirements.

### Connection and Timeout Configuration

For Boto3 consumers:
- Reuse clients rather than creating a new client for every message.
- Configure connection pools according to worker concurrency.
- Set HTTP read timeouts longer than the long-polling wait period.
- Use bounded retries for transient AWS API failures.
- Avoid retrying permanent validation or authorization failures.

A long-polling request can remain open for up to 20 seconds. The SDK's read timeout must exceed this duration.

### Monitoring Message Processing

Monitor:
- Number of messages sent.
- Number of messages received.
- Number of messages deleted.
- Approximate visible message count.
- Approximate in-flight message count.
- Approximate age of the oldest message.
- DLQ message count.
- Consumer processing duration.
- Processing failure rate.

SQS queue counts are approximate and can be delayed. Combine AWS metrics with application-level processing metrics and structured logs.

A message being deleted successfully does not necessarily prove that all downstream business workflows completed correctly.

## Common Mistakes and Production Pitfalls

### Using MessageId to Delete a Message

`MessageId` identifies a message, but `DeleteMessage` requires the receipt handle from the receive operation.

Always store and use the latest receipt handle.

### Assuming ReceiveMessage Deletes Messages

Receiving a message only makes it temporarily invisible.

The consumer must explicitly delete it after successful processing.

### Deleting Before Committing Business State

Deleting before committing the database transaction can cause permanent message loss if the database operation subsequently fails.

Commit durable business state before deleting the message.

### Ignoring Partial Batch Failures

Batch operations can return both successful and failed entries.

Inspect each entry and retry only appropriate failures.

### Setting Visibility Timeout Too Low

If processing exceeds the visibility timeout, another worker can receive the same message while the first worker is still processing it.

Measure processing duration and extend visibility when necessary.

### Assuming FIFO Means Exactly-Once Business Processing

FIFO deduplication suppresses duplicate sends within its deduplication interval, but consumer retries and external side effects can still produce duplicate business effects.

Implement application-level idempotency.

### Using One FIFO Message Group for Every Message

A single group serializes processing and can limit throughput.

Use business-entity-based message groups when independent ordering domains exist.

### Polling Too Frequently

Short polling can generate many empty responses and unnecessary API requests.

Use long polling for continuous consumers.

### Logging Sensitive Message Bodies

Messages may contain personal data, payment information, or internal business details.

Avoid logging complete payloads. Prefer event identifiers, correlation IDs, and sanitized metadata.

## Troubleshooting Message Operations

| Problem | Likely cause | Resolution |
|---|---|---|
| No messages returned | Queue is empty or messages are temporarily invisible | Check queue depth and visibility timeout |
| `AccessDenied` | Missing SQS permission or restrictive queue policy | Review IAM and resource policies |
| `ReceiptHandleIsInvalid` | Stale or incorrect receipt handle | Use the latest handle returned by `ReceiveMessage` |
| Message appears repeatedly | Processing failure, missing delete, or expired visibility timeout | Review worker logs and visibility configuration |
| FIFO send fails | Missing message group or deduplication identifier | Verify FIFO request parameters |
| Batch partially fails | Invalid entries or request constraints | Inspect `Failed` entries individually |
| Long polling times out | HTTP read timeout is too short | Increase the SDK or client read timeout |
| Messages move to DLQ | Maximum receive count exceeded | Inspect failure causes before redriving |
| Duplicate business operations | Consumer is not idempotent | Introduce durable event deduplication |

Useful diagnostic commands:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region ap-south-1
```

Inspect a message without requesting more than one:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 1 \
    --wait-time-seconds 5 \
    --message-system-attribute-names ApproximateReceiveCount \
    --region ap-south-1
```

Remember that receiving a message changes its visibility state. Diagnostic receives can interfere with active consumers and should be performed carefully in production.

## Production Best Practices

- Use structured, versioned JSON message envelopes.
- Include an application-level event identifier for idempotency.
- Use message attributes for metadata and routing information.
- Prefer long polling for continuously running consumers.
- Use batch operations while handling partial failures explicitly.
- Delete messages only after durable business processing succeeds.
- Use the latest receipt handle for delete and visibility operations.
- Configure visibility extensions for long-running tasks.
- Use FIFO message groups only where ordering requirements justify them.
- Configure dead-letter queues and investigate poison messages.
- Keep payloads within SQS limits and use S3 for large objects.
- Apply bounded retries and backoff for transient failures.
- Monitor message age, queue depth, in-flight messages, and DLQ activity.
- Avoid logging sensitive message content.
- Design consumers for duplicate delivery and downstream failures.

## Key Takeaways

- `send-message` publishes messages, `receive-message` retrieves them, and `delete-message` explicitly acknowledges successful processing.
- SQS Standard queues provide at-least-once delivery, so consumers must implement idempotency and tolerate duplicate messages.
- Use long polling, batch operations, and visibility extensions to improve consumer efficiency and reliability.
- FIFO queues preserve ordering within message groups and support deduplication, but do not guarantee exactly-once business side effects.
- Commit durable business state before deleting messages, and use dead-letter queues to isolate repeatedly failing messages.