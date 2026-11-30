# 04- Message Publishing Commands

## Overview

Amazon Simple Notification Service (SNS) provides message publishing APIs that allow applications and AWS services to distribute messages to multiple subscribers through a topic.

Publishing is the entry point of an SNS-based event-driven architecture. Backend services publish events, and SNS handles message delivery to configured subscriptions such as Amazon SQS queues, AWS Lambda functions, HTTP/S endpoints, email, and SMS.

SNS publishing is commonly used for:

- Event-driven microservice communication.
- Notification delivery.
- Fan-out messaging to multiple consumers.
- Integration between AWS services.
- Asynchronous processing workflows.

SNS supports two topic types:

| Feature | Standard topic | FIFO topic |
|---|---|---|
| Throughput | High, scalable throughput | FIFO-specific throughput quotas |
| Message ordering | Best-effort ordering | Ordering within a message group |
| Delivery semantics | At-least-once | Exactly-once processing is not guaranteed end-to-end |
| Duplicate handling | Application-level idempotency required | Deduplication support within a five-minute interval |
| Message group ID | Not supported | Required when publishing |
| Message deduplication ID | Not supported | Supported |
| Typical use case | Notifications and high-volume event distribution | Ordered business workflows |

The publishing API should be selected based on ordering, throughput, and duplicate-handling requirements rather than treating FIFO as a universally safer alternative.

## SNS Publishing APIs

SNS provides two primary publishing operations.

| API | AWS CLI command | Purpose |
|---|---|---|
| `Publish` | `aws sns publish` | Publishes one message to a topic or supported endpoint |
| `PublishBatch` | `aws sns publish-batch` | Publishes multiple messages to a topic in one request |

The `Publish` operation is suitable for individual events and notification messages. `PublishBatch` reduces request overhead when publishing multiple messages, subject to batch limits.

Both operations return message identifiers when SNS accepts the messages.

A successful publishing response does not prove that subscribers have completed processing. Delivery and consumer processing must be monitored separately.

## Publishing a Message to a Standard Topic

### Basic Publish Command

Syntax:

```bash
aws sns publish \
    --topic-arn <topic-arn> \
    --message "<message>" \
    --region <region>
```

Example:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --message "Payment processed successfully" \
    --region ap-south-1
```

Example response:

```json
{
    "MessageId": "12345678-1234-1234-1234-123456789012"
}
```

The message ID identifies the published SNS message. It is useful for tracing and troubleshooting but is not a business-level idempotency key.

### Publish JSON Messages

For backend applications, JSON is a common message format because it supports structured event data.

Create `payment-event.json`:

```json
{
    "event_id": "evt-20261120-001",
    "event_type": "payment.completed",
    "version": 1,
    "occurred_at": "2026-11-20T08:30:00Z",
    "data": {
        "payment_id": "pay-10001",
        "order_id": "ord-50001",
        "amount": 1499.00,
        "currency": "INR",
        "status": "completed"
    }
}
```

Publish the JSON file:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message file://payment-event.json \
    --region ap-south-1
```

Using `file://` avoids shell quoting problems when messages contain nested JSON, quotes, or multiline content.

### Publish with Message Structure

SNS supports a `MessageStructure` value of `json` for protocol-specific messages.

This allows the publisher to provide different message bodies for supported subscription protocols.

Example file, `protocol-message.json`:

```json
{
    "default": "A payment has been processed.",
    "email": "Your payment was processed successfully.",
    "sms": "Payment successful."
}
```

Publish:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message file://protocol-message.json \
    --message-structure json \
    --region ap-south-1
```

Important considerations:

- The message must contain a `default` value.
- Protocol-specific keys must correspond to supported SNS protocols.
- Each message value must be a string.
- Invalid JSON or unsupported protocol values can cause the request to fail.
- Protocol-specific delivery is different from application-level content negotiation.

Use protocol-specific messages when subscribers genuinely need different representations. For complex business events, a consistent structured event schema is generally easier to maintain.

## Publishing with Message Attributes

### Understanding Message Attributes

Message attributes are structured metadata attached to an SNS message.

They allow consumers and subscription filter policies to inspect message metadata without relying entirely on the message body.

Typical use cases include:

- Event classification.
- Routing by event type.
- Tenant identification.
- Environment identification.
- Business priority classification.

Example message attributes:

| Attribute | Example value | Purpose |
|---|---|---|
| `event_type` | `payment.completed` | Event classification |
| `environment` | `production` | Environment identification |
| `tenant_id` | `tenant-1001` | Tenant routing |
| `priority` | `high` | Business priority |

Message attributes are separate from the message body. They do not automatically become fields inside the JSON payload.

### Publish with String Attributes

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message file://payment-event.json \
    --message-attributes '{
        "event_type": {
            "DataType": "String",
            "StringValue": "payment.completed"
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production"
        }
    }' \
    --region ap-south-1
```

### Publish with Numeric Attributes

SNS supports numeric message attributes.

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message "Payment priority assigned" \
    --message-attributes '{
        "priority": {
            "DataType": "Number",
            "StringValue": "10"
        }
    }' \
    --region ap-south-1
```

The `StringValue` field is used to transmit the numeric value even when the attribute data type is `Number`.

### Publish with Binary Attributes

Binary attributes can carry binary metadata.

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message "Document processing event" \
    --message-attributes '{
        "document_metadata": {
            "DataType": "Binary",
            "BinaryValue": "SGVsbG8="
        }
    }' \
    --region ap-south-1
```

The example uses Base64-encoded binary data in the CLI representation.

For production systems, avoid placing large binary payloads in message attributes. Store large objects in Amazon S3 and publish a reference with appropriate access controls.

### Attribute Constraints

Important constraints include:

- A message can contain up to 10 message attributes.
- Attribute names must follow SNS naming requirements.
- Attribute names, types, and values contribute to message size.
- Message attributes are included in the overall message-size calculation.
- Attribute data types include `String`, `Number`, and `Binary`.

For FIFO topics, message attributes do not contribute to content-based deduplication hashing. Content-based deduplication hashes the message body.

## Publishing to FIFO Topics

### FIFO Publishing Requirements

FIFO topics provide ordered message processing within a message group.

Publishing to a FIFO topic requires a message group ID.

A message deduplication ID is also required unless content-based deduplication is enabled for the topic.

| Parameter | Required | Purpose |
|---|---|---|
| `--message-group-id` | Yes | Defines the ordering group |
| `--message-deduplication-id` | Conditional | Identifies duplicate messages within the deduplication interval |

### Publish to a FIFO Topic

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events.fifo \
    --message file://payment-event.json \
    --message-group-id "order-50001" \
    --message-deduplication-id "evt-20261120-001" \
    --region ap-south-1
```

Messages using the same message group ID preserve their relative ordering.

For example:

```text
Message 1: order-50001
Message 2: order-50001
Message 3: order-50002
Message 4: order-50001
```

The messages for `order-50001` belong to the same ordering group. Messages for `order-50002` belong to a separate group.

### Message Group ID Design

The message group ID determines how FIFO ordering is partitioned.

Common strategies:

| Group ID | Ordering scope | Consideration |
|---|---|---|
| `order_id` | Per order | Good for independent order workflows |
| `customer_id` | Per customer | Useful when customer events must remain ordered |
| `account_id` | Per account | Useful for financial account operations |
| Constant value | Entire topic | Serializes processing into one ordering group and limits parallelism |

A single global message group ID can create a throughput bottleneck.

Prefer a business identifier that preserves the ordering invariant without unnecessarily serializing unrelated workflows.

### Publish with Content-Based Deduplication

When content-based deduplication is enabled on the FIFO topic, SNS generates a deduplication identifier by hashing the message body.

Example:

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message file://payment-event.json \
    --message-group-id "order-50001" \
    --region ap-south-1
```

Important behavior:

- SNS uses a SHA-256 hash of the message body.
- Message attributes are excluded from the hash.
- Messages with identical bodies can be treated as duplicates within the deduplication interval.
- The deduplication interval is five minutes.
- Content-based deduplication does not replace application-level idempotency.

Two events with identical bodies but different message attributes can be treated as duplicates when content-based deduplication is enabled.

### Explicit Deduplication IDs

An explicit deduplication ID is useful when the application has a stable event identifier.

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message file://payment-event.json \
    --message-group-id "order-50001" \
    --message-deduplication-id "evt-20261120-001" \
    --region ap-south-1
```

A stable business event ID provides more predictable deduplication behavior than relying on message-body hashing.

## Publishing Multiple Messages

### Understanding PublishBatch

`PublishBatch` allows an application to publish multiple messages through a single API request.

It is useful when:

- A backend service generates multiple independent events.
- An ETL pipeline publishes a batch of notifications.
- A worker processes multiple database records.
- Request overhead needs to be reduced.

SNS supports a maximum of 10 entries in one publish batch request.

The aggregate message payload must also remain within the SNS batch request size limit.

A successful batch request can contain individual entry failures. Always inspect the `Failed` response collection rather than assuming the entire batch succeeded.

### Publish Batch to a Standard Topic

Create `publish-batch.json`:

```json
{
    "PublishBatchRequestEntries": [
        {
            "Id": "event-001",
            "Message": "{\"event_id\":\"event-001\",\"event_type\":\"payment.completed\"}"
        },
        {
            "Id": "event-002",
            "Message": "{\"event_id\":\"event-002\",\"event_type\":\"payment.failed\"}"
        },
        {
            "Id": "event-003",
            "Message": "{\"event_id\":\"event-003\",\"event_type\":\"refund.completed\"}"
        }
    ]
}
```

Execute:

```bash
aws sns publish-batch \
    --topic-arn "$TOPIC_ARN" \
    --publish-batch-request-entries file://publish-batch.json \
    --region ap-south-1
```

Example response:

```json
{
    "Successful": [
        {
            "Id": "event-001",
            "MessageId": "11111111-1111-1111-1111-111111111111"
        },
        {
            "Id": "event-002",
            "MessageId": "22222222-2222-2222-2222-222222222222"
        }
    ],
    "Failed": [
        {
            "Id": "event-003",
            "Code": "InvalidParameter",
            "Message": "Invalid message parameter",
            "SenderFault": true
        }
    ]
}
```

The application should retry only retryable failed entries.

Do not republish the entire batch blindly. Successful entries may be delivered again, resulting in duplicate processing.

### Publish Batch to a FIFO Topic

FIFO batch entries require message group IDs and, when content-based deduplication is disabled, deduplication IDs.

Example:

```json
{
    "PublishBatchRequestEntries": [
        {
            "Id": "payment-001",
            "Message": "{\"event_id\":\"payment-001\",\"status\":\"completed\"}",
            "MessageGroupId": "order-50001",
            "MessageDeduplicationId": "payment-001"
        },
        {
            "Id": "payment-002",
            "Message": "{\"event_id\":\"payment-002\",\"status\":\"completed\"}",
            "MessageGroupId": "order-50002",
            "MessageDeduplicationId": "payment-002"
        }
    ]
}
```

Execute:

```bash
aws sns publish-batch \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --publish-batch-request-entries file://fifo-publish-batch.json \
    --region ap-south-1
```

When publishing multiple entries to the same FIFO message group, ensure the batch entry order matches the intended event order.

A batch can contain entries for different message groups, allowing independent groups to progress concurrently.

## Publishing with Subscription Filter Policies

Subscription filter policies allow SNS to deliver messages selectively based on message attributes or message body properties.

For example, a payment topic may have subscribers for:

- Successful payments.
- Failed payments.
- Refund events.

A publisher can attach an `event_type` attribute:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message file://payment-event.json \
    --message-attributes '{
        "event_type": {
            "DataType": "String",
            "StringValue": "payment.completed"
        }
    }' \
    --region ap-south-1
```

A subscription can use a filter policy such as:

```json
{
    "event_type": [
        "payment.completed"
    ]
}
```

The subscription filter policy is configured on the subscription, not on the publish request.

The publishing service is responsible for providing consistent attributes or message-body fields expected by subscribers.

Operational considerations:

- Filter policies can reduce unnecessary downstream processing.
- A message that does not match a subscription filter is not delivered to that subscription.
- Filter policy scope determines whether SNS evaluates message attributes or message body properties.
- Changes to filter policies can take time to become effective.
- Filtering is not an authorization mechanism.

Never use subscription filtering as a substitute for IAM or resource-policy access control.

## Boto3 Message Publishing

### Initialize the SNS Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=10,
)

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sns = session.client(
    "sns",
    config=config,
)
```

In production, use IAM roles or another supported AWS credential provider rather than hardcoding credentials.

### Publish a Standard Message

```python
import json


def publish_payment_event(
    topic_arn: str,
    event: dict,
) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
    )

    return response["MessageId"]
```

Usage:

```python
event = {
    "event_id": "evt-20261120-001",
    "event_type": "payment.completed",
    "data": {
        "payment_id": "pay-10001",
        "order_id": "ord-50001",
        "amount": 1499.00,
        "currency": "INR",
    },
}

message_id = publish_payment_event(
    topic_arn="arn:aws:sns:ap-south-1:123456789012:payment-events",
    event=event,
)

print("Published message:", message_id)
```

### Publish with Message Attributes

```python
def publish_event_with_attributes(
    topic_arn: str,
    event: dict,
) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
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

    return response["MessageId"]
```

Use a consistent event schema and validate required attributes before publishing.

### Publish to a FIFO Topic

```python
def publish_fifo_event(
    topic_arn: str,
    event: dict,
    message_group_id: str,
) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
        MessageGroupId=message_group_id,
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

The event ID should be stable across retries of the same logical event.

### Publish a Batch

```python
import json
from typing import Any


def publish_event_batch(
    topic_arn: str,
    events: list[dict[str, Any]],
) -> dict:
    if not events:
        return {
            "Successful": [],
            "Failed": [],
        }

    if len(events) > 10:
        raise ValueError("SNS PublishBatch supports at most 10 entries.")

    entries = []

    for index, event in enumerate(events):
        entries.append(
            {
                "Id": f"event-{index}",
                "Message": json.dumps(event),
            }
        )

    return sns.publish_batch(
        TopicArn=topic_arn,
        PublishBatchRequestEntries=entries,
    )
```

Usage:

```python
events = [
    {
        "event_id": "evt-001",
        "event_type": "payment.completed",
    },
    {
        "event_id": "evt-002",
        "event_type": "payment.failed",
    },
]

result = publish_event_batch(
    topic_arn="arn:aws:sns:ap-south-1:123456789012:payment-events",
    events=events,
)

for item in result["Successful"]:
    print("Published:", item["Id"], item["MessageId"])

for item in result["Failed"]:
    print("Failed:", item["Id"], item["Code"], item["Message"])
```

This example demonstrates batch response handling. Production implementations should additionally enforce aggregate payload limits, validate each event, classify retryable failures, and preserve event-to-entry identifiers across retries.

## Reliable Publishing from Backend Applications

### The Dual-Write Problem

A common backend architecture updates a PostgreSQL database and publishes an SNS event.

A naive implementation might look like this:

```python
def complete_payment(payment):
    payment.status = "completed"
    payment.save()

    sns.publish(
        TopicArn=PAYMENT_TOPIC_ARN,
        Message=json.dumps({
            "event_id": payment.event_id,
            "payment_id": payment.id,
            "status": payment.status,
        }),
    )
```

This creates a dual-write problem.

Possible failure scenarios:

| Failure | Result |
|---|---|
| Database transaction succeeds, SNS publish fails | State changes without an event |
| SNS publish succeeds, database transaction rolls back | Consumers receive an event for uncommitted state |
| SNS accepts the message, publisher times out | Publisher cannot determine whether the message was accepted |
| Publisher retries after an ambiguous timeout | Duplicate event publication is possible |

SNS does not participate in the PostgreSQL transaction. A successful database commit and a successful SNS publish are not one atomic operation.

### Use the Transactional Outbox Pattern

The transactional outbox pattern stores the business change and outgoing event in the same database transaction.

A separate publisher process reads pending events and publishes them to SNS.

```mermaid
flowchart TD
    A[Backend API] --> B[Database Transaction]
    B --> C[Update Business Record]
    B --> D[Insert Outbox Event]
    D --> E[Commit Transaction]
    E --> F[Outbox Publisher]
    F --> G[SNS Publish]
    G --> H[Mark Outbox Event Published]
    G --> I[Subscribers]
```

Example PostgreSQL table:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_pending
    ON outbox_events (created_at)
    WHERE published_at IS NULL;
```

The application writes both records in one transaction:

```python
from django.db import transaction
from uuid import uuid4


def complete_payment(payment):
    event_id = uuid4()

    with transaction.atomic():
        payment.status = "completed"
        payment.save(update_fields=["status"])

        OutboxEvent.objects.create(
            id=event_id,
            aggregate_id=payment.id,
            event_type="payment.completed",
            payload={
                "event_id": str(event_id),
                "payment_id": str(payment.id),
                "status": "completed",
            },
        )
```

A separate worker publishes pending events.

The publisher must handle the case where SNS accepts an event but the worker crashes before marking the outbox row as published. The event can be published again.

Therefore:

- Use a stable event ID.
- Make consumer processing idempotent.
- Retry transient publishing failures.
- Record attempt counts and error details.
- Use bounded retries and operational alerting.
- Retain published events according to audit and recovery requirements.

The outbox pattern provides reliable coordination between database commits and asynchronous publication, but it does not create exactly-once delivery.

## Message Size and Payload Design

SNS has a maximum message size of 256 KiB per published message.

The size calculation includes the message body and message attributes.

For large payloads, use the S3 pointer pattern:

1. Store the complete payload in Amazon S3.
2. Publish a compact SNS event containing the bucket, object key, and version information.
3. Allow authorized consumers to retrieve the object.
4. Apply lifecycle policies to manage object retention.

Example event:

```json
{
    "event_id": "evt-document-001",
    "event_type": "document.uploaded",
    "data": {
        "bucket": "company-document-events",
        "key": "documents/2026/11/document-001.json",
        "version_id": "3Lg...example"
    }
}
```

Production considerations:

- Use S3 object versioning when consumers need to retrieve the exact published object version.
- Restrict S3 access through IAM roles and bucket policies.
- Avoid publishing credentials or presigned URLs with unnecessarily long validity periods.
- Define object retention and cleanup policies.
- Ensure consumers handle missing or expired object references.

Keep SNS messages compact and focused on event metadata and routing information.

## Publishing Security

### IAM Permissions

A publisher generally needs `sns:Publish` on the target topic.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPaymentEventPublishing",
            "Effect": "Allow",
            "Action": [
                "sns:Publish"
            ],
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

Do not grant topic administration permissions to application publishers unless explicitly required.

### Encryption

For encrypted topics:

- Configure an appropriate KMS key.
- Review the KMS key policy.
- Grant required permissions to the publishing identity and relevant AWS services.
- Monitor KMS access failures.
- Protect sensitive payload data independently of transport and at-rest encryption.

### Sensitive Data

Avoid publishing:

- Passwords.
- Access tokens.
- Private keys.
- Payment card security codes.
- Unnecessary personally identifiable information.

SNS distributes messages to multiple subscribers. A sensitive field included in the message can be exposed to every subscriber authorized to receive it.

Prefer publishing references to protected records rather than distributing sensitive data unnecessarily.

## Monitoring and Troubleshooting

### Publishing Metrics

SNS publishes CloudWatch metrics that help monitor message publishing and delivery.

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages successfully published |
| `PublishSize` | Size of published messages |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered |
| `NumberOfNotificationsFailed` | Failed notification deliveries |
| `NumberOfNotificationsFilteredOut` | Notifications filtered out by subscription policies |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to a configured dead-letter queue |
| `NumberOfNotificationsFailedToRedriveToDlq` | Failed attempts to move notifications to a dead-letter queue |

Use CloudWatch dashboards and alarms to identify publishing or delivery problems.

Publishing success and subscriber processing success are separate operational signals.

### Inspect Publishing Metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value=payment-events \
    --start-time 2026-11-20T00:00:00Z \
    --end-time 2026-11-20T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

Use the appropriate topic dimensions and time range for the environment being investigated.

### Common Publishing Errors

| Error | Possible cause | Recommended action |
|---|---|---|
| `AuthorizationError` | Missing `sns:Publish` permission | Review identity and resource policies |
| `NotFound` | Invalid topic ARN or Region | Verify topic ARN and Region |
| `InvalidParameter` | Invalid message or publishing parameters | Validate message and API parameters |
| `InvalidParameterValue` | Invalid attribute or FIFO parameter | Check attribute and topic configuration |
| `KMSAccessDeniedException` | KMS authorization failure | Review key policy and IAM permissions |
| `Throttled` or throttling-related errors | Request rate exceeds applicable quota | Apply controlled retries and throughput management |
| Message accepted but not delivered | Subscription or endpoint issue | Inspect subscription delivery metrics and endpoint health |

### Retry Strategy

Publishing retries should distinguish between transient and permanent errors.

| Failure type | Handling |
|---|---|
| Network timeout | Treat outcome as ambiguous; retry with idempotency controls |
| Throttling | Retry with exponential backoff and jitter |
| Temporary service failure | Retry with bounded backoff |
| Invalid message | Fix the payload; do not retry unchanged |
| Access denied | Correct IAM, resource policy, or KMS configuration |
| Missing topic | Correct deployment configuration or resource reference |

A publisher should not retry indefinitely.

Use bounded retries, structured logs, and a durable outbox when message loss is unacceptable.

## Production Best Practices

### Event Schema Design

Use a stable event envelope:

```json
{
    "event_id": "evt-20261120-001",
    "event_type": "payment.completed",
    "event_version": 1,
    "occurred_at": "2026-11-20T08:30:00Z",
    "producer": "payment-service",
    "data": {
        "payment_id": "pay-10001",
        "order_id": "ord-50001",
        "status": "completed"
    }
}
```

Recommended practices:

- Include a stable event ID.
- Include event type and schema version.
- Use UTC timestamps.
- Avoid exposing internal database implementation details.
- Maintain backward-compatible event evolution.
- Validate event payloads before publishing.
- Document required and optional fields.

### Idempotent Consumers

SNS Standard topics provide at-least-once delivery behavior. Consumers must tolerate duplicate messages.

Even with FIFO deduplication, application-level idempotency remains necessary because deduplication does not guarantee exactly-once business side effects across the complete system.

A consumer can use a database table to track processed event IDs:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert the event ID and apply the business operation within the same database transaction.

If the event ID already exists, skip the duplicate business operation.

### Throughput and Scaling

For high-volume publishing:

- Use `PublishBatch` where batching is appropriate.
- Avoid a single FIFO message group when independent ordering groups are possible.
- Monitor throttling and publishing metrics.
- Apply bounded concurrency in publisher workers.
- Avoid unbounded in-memory queues.
- Use the outbox table as a durable source of pending events when required.
- Apply backpressure when downstream systems cannot keep up.

SNS quotas are Region- and topic-type-dependent. Validate current service quotas before capacity planning.

### Disaster Recovery

SNS topics are regional resources.

For multi-Region architectures:

- Provision equivalent topics in the target Region.
- Replicate required application events through an explicit cross-Region design.
- Maintain independent IAM and KMS configurations.
- Define how consumers avoid processing the same event twice.
- Test failover and recovery procedures.
- Do not assume that topic configuration or published messages are automatically replicated across Regions.

## Key Takeaways

- Use `sns publish` for individual messages and `sns publish-batch` for batches of up to 10 entries, handling partial failures explicitly.
- Use message attributes for routing metadata and subscription filtering, while keeping business event data in a versioned message body.
- FIFO publishing requires a message group ID and conditional deduplication ID; ordering is scoped to each message group.
- Use stable event IDs, idempotent consumers, and the transactional outbox pattern to handle duplicate delivery and database-to-message publishing failures.
- Monitor publishing and delivery independently, apply least-privilege IAM permissions, and use S3 references for payloads larger than SNS message limits.