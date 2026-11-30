# 06- FIFO Topic Commands

## Overview

Amazon Simple Notification Service (SNS) FIFO topics provide ordered message delivery and deduplication capabilities for event-driven applications that require predictable processing sequences.

FIFO topics are useful when the order of business events matters, such as:

- Financial transaction processing.
- Order lifecycle events.
- Account balance updates.
- Inventory reservation workflows.
- Sequential state transitions.
- Business operations that must not be reordered within an entity.

Unlike Standard topics, FIFO topics use message group IDs to define ordering boundaries and message deduplication IDs to identify duplicate publications.

SNS FIFO topics support fan-out to compatible FIFO SQS subscriptions. They are not interchangeable with Standard SNS topics, and their subscription protocol support is more constrained.

## FIFO Topic Fundamentals

### Ordering Guarantees

SNS FIFO preserves the order of messages within the same message group.

Messages belonging to different message groups can be processed independently.

For example:

| Message | Message group | Event |
|---|---|---|
| M1 | `order-1001` | Order created |
| M2 | `order-1001` | Payment completed |
| M3 | `order-2001` | Order created |
| M4 | `order-1001` | Order dispatched |

SNS preserves the relative order of M1, M2, and M4 within `order-1001`. The independent `order-2001` group does not need to wait for that sequence.

```mermaid
flowchart TD
    A[Backend Publisher] --> B[SNS FIFO Topic]
    B --> C[Message Group: order-1001]
    B --> D[Message Group: order-2001]
    C --> E[FIFO SQS Queue]
    D --> E
    E --> F[Consumer Workers]
```

The ordering guarantee is scoped to a message group, not the entire topic.

### Message Group ID

A message group ID identifies a logical ordering group.

Use a business identifier that represents the entity whose events must remain ordered.

Examples:

| Message group ID | Ordering scope | Suitable use case |
|---|---|---|
| `order_id` | Per order | Order lifecycle |
| `account_id` | Per account | Account transactions |
| `customer_id` | Per customer | Customer state updates |
| `inventory_sku` | Per SKU | Inventory changes |
| Constant value | Entire topic | Globally serialized processing |

A constant group ID serializes all messages into one ordering group and can severely limit parallelism.

For high-throughput systems, choose group IDs that distribute independent workloads while preserving the required business ordering.

### Message Deduplication ID

A message deduplication ID identifies a message for duplicate suppression.

SNS FIFO uses a five-minute deduplication interval.

Two publishing requests with the same deduplication ID within that interval are treated as duplicates within the relevant topic and deduplication scope.

Use a stable event identifier:

```text
evt-payment-10001
```

Avoid generating a new random deduplication ID for every retry of the same logical event. Doing so defeats deduplication.

### Content-Based Deduplication

SNS FIFO can generate a deduplication ID by hashing the message body when content-based deduplication is enabled.

Important behavior:

- SNS uses SHA-256 of the message body.
- Message attributes are excluded from the hash.
- Identical message bodies can be treated as duplicates within the deduplication interval.
- An explicitly supplied deduplication ID takes precedence over content-based deduplication.

Content-based deduplication is useful when identical payloads represent the same logical event. Explicit event IDs are generally more predictable for business workflows.

## Creating FIFO Topics

### Create a Basic FIFO Topic

FIFO topic names must end with `.fifo`.

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes FifoTopic=true \
    --region ap-south-1
```

Example response:

```json
{
    "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events.fifo"
}
```

Store the returned ARN in deployment configuration rather than constructing it manually.

### Enable Content-Based Deduplication

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes FifoTopic=true,ContentBasedDeduplication=true \
    --region ap-south-1
```

When enabled, SNS generates deduplication IDs from message bodies unless an explicit deduplication ID is supplied.

### Create an Encrypted FIFO Topic

Use server-side encryption with an AWS KMS key.

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes FifoTopic=true,KmsMasterKeyId=alias/aws/sns \
    --region ap-south-1
```

For a customer-managed key:

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes FifoTopic=true,KmsMasterKeyId=arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Verify the topic configuration:

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --region ap-south-1
```

Production considerations:

- The KMS key must be in the same Region as the topic.
- Review key policies and IAM permissions.
- Consider key rotation and deletion procedures.
- Ensure service integrations can use the configured key.
- Encryption at rest does not replace TLS for API communication.

### Create FIFO Topics with a JSON Attributes File

For more complex configurations, use a JSON file.

Create `fifo-topic-attributes.json`:

```json
{
    "FifoTopic": "true",
    "ContentBasedDeduplication": "true",
    "KmsMasterKeyId": "alias/aws/sns"
}
```

Create the topic:

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes file://fifo-topic-attributes.json \
    --region ap-south-1
```

Using a file makes configuration easier to review, version, and reuse in automation.

## Inspecting FIFO Topic Configuration

### Retrieve All Topic Attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --region ap-south-1
```

### Inspect FIFO Settings

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --query "Attributes.{FifoTopic:FifoTopic,ContentBasedDeduplication:ContentBasedDeduplication,KmsMasterKeyId:KmsMasterKeyId}" \
    --output table \
    --region ap-south-1
```

Expected configuration:

```text
-------------------------------------------------------
|                 GetTopicAttributes                  |
+----------------------------+------------------------+
| FifoTopic                  | true                   |
| ContentBasedDeduplication | true                   |
| KmsMasterKeyId             | alias/aws/sns           |
+----------------------------+------------------------+
```

### List FIFO Topics

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query "Topics[?contains(TopicArn, '.fifo')].TopicArn" \
    --output table
```

This is useful for operational inventories and deployment validation.

## Updating FIFO Topic Attributes

Some FIFO topic attributes can be updated after creation, while the fundamental topic type cannot be changed from Standard to FIFO or vice versa.

### Enable Content-Based Deduplication

```bash
aws sns set-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --attribute-name ContentBasedDeduplication \
    --attribute-value true \
    --region ap-south-1
```

### Disable Content-Based Deduplication

```bash
aws sns set-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --attribute-name ContentBasedDeduplication \
    --attribute-value false \
    --region ap-south-1
```

When content-based deduplication is disabled, publishers must provide explicit message deduplication IDs.

### Verify the Updated Configuration

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --query "Attributes.ContentBasedDeduplication" \
    --output text \
    --region ap-south-1
```

Do not change deduplication settings without coordinating publisher behavior. A publisher that omits explicit deduplication IDs may start failing after content-based deduplication is disabled.

## Publishing Messages to FIFO Topics

### Basic FIFO Publish

A FIFO publishing request requires a message group ID.

If content-based deduplication is disabled, it also requires a message deduplication ID.

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-1001","event_type":"order.created"}' \
    --message-group-id "order-1001" \
    --message-deduplication-id "evt-1001" \
    --region ap-south-1
```

Example response:

```json
{
    "MessageId": "12345678-1234-1234-1234-123456789012",
    "SequenceNumber": "10000000000000000001"
}
```

The sequence number is an SNS-generated identifier associated with the FIFO message. It is useful for diagnostics but should not be treated as a business event ID.

### Publish with Content-Based Deduplication

If the topic has content-based deduplication enabled:

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-1002","event_type":"payment.completed"}' \
    --message-group-id "order-1001" \
    --region ap-south-1
```

SNS generates the deduplication ID from the message body.

### Publish with Message Attributes

Message attributes can carry routing metadata.

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-1003","event_type":"payment.completed"}' \
    --message-group-id "order-1001" \
    --message-deduplication-id "evt-1003" \
    --message-attributes '{
        "environment": {
            "DataType": "String",
            "StringValue": "production"
        },
        "event_type": {
            "DataType": "String",
            "StringValue": "payment.completed"
        }
    }' \
    --region ap-south-1
```

Remember that message attributes are not included in the content-based deduplication hash.

If two messages have identical bodies but different attributes, content-based deduplication can still identify them as duplicates.

### Publish Sequential Events for One Entity

For an order workflow, use the order ID as the message group ID.

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-001","status":"created"}' \
    --message-group-id "order-50001" \
    --message-deduplication-id "evt-001" \
    --region ap-south-1

aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-002","status":"paid"}' \
    --message-group-id "order-50001" \
    --message-deduplication-id "evt-002" \
    --region ap-south-1

aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"evt-003","status":"dispatched"}' \
    --message-group-id "order-50001" \
    --message-deduplication-id "evt-003" \
    --region ap-south-1
```

Messages published to the same group preserve their order as accepted by SNS.

If multiple application workers publish concurrently to the same group, the order in which SNS accepts their requests determines the sequence. SNS cannot infer the intended business order from timestamps or event names.

Use application-level sequencing or serialization when concurrent publishers could submit events out of order.

## FIFO Batch Publishing

### Publish Multiple FIFO Messages

`PublishBatch` supports up to 10 entries per request.

Each FIFO batch entry must include a message group ID and, unless content-based deduplication is enabled, a message deduplication ID.

Create `fifo-batch.json`:

```json
{
    "PublishBatchRequestEntries": [
        {
            "Id": "event-001",
            "Message": "{\"event_id\":\"event-001\",\"status\":\"created\"}",
            "MessageGroupId": "order-50001",
            "MessageDeduplicationId": "event-001"
        },
        {
            "Id": "event-002",
            "Message": "{\"event_id\":\"event-002\",\"status\":\"paid\"}",
            "MessageGroupId": "order-50001",
            "MessageDeduplicationId": "event-002"
        },
        {
            "Id": "event-003",
            "Message": "{\"event_id\":\"event-003\",\"status\":\"created\"}",
            "MessageGroupId": "order-50002",
            "MessageDeduplicationId": "event-003"
        }
    ]
}
```

Execute:

```bash
aws sns publish-batch \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --publish-batch-request-entries file://fifo-batch.json \
    --region ap-south-1
```

### Batch Ordering Considerations

When multiple entries use the same message group ID, their order in the batch determines their relative publication order within that group.

For example:

```text
Batch entry 1: order-50001 -> created
Batch entry 2: order-50001 -> paid
Batch entry 3: order-50001 -> dispatched
```

Keep related events in the intended order.

A batch can contain multiple message groups, allowing independent groups to progress concurrently.

### Handle Partial Batch Failures

A batch response can contain successful and failed entries.

Retry only entries that failed and are considered retryable.

Do not retry the entire batch without examining the response because successful messages may be published again.

For FIFO workflows, preserve the original event IDs, group IDs, deduplication IDs, and intended order when retrying.

## FIFO Subscriptions

### Supported Subscription Architecture

SNS FIFO topics are designed for FIFO-compatible fan-out workflows, particularly SNS FIFO to SQS FIFO.

Example:

```mermaid
flowchart TD
    A[Order Service] --> B[SNS FIFO Topic]
    B --> C[SQS FIFO Queue: Payments]
    B --> D[SQS FIFO Queue: Fulfillment]
    B --> E[SQS FIFO Queue: Audit]
    C --> F[Payment Consumer]
    D --> G[Fulfillment Consumer]
    E --> H[Audit Consumer]
```

Each SQS FIFO queue maintains its own message ordering and processing behavior.

The subscription endpoint must support the FIFO topic integration requirements. Do not assume that every Standard SNS protocol is supported for FIFO topics.

### Subscribe an SQS FIFO Queue

```bash
aws sns subscribe \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint arn:aws:sqs:ap-south-1:123456789012:payment-processing.fifo \
    --region ap-south-1
```

The SQS FIFO queue policy must allow the SNS topic to send messages.

Example queue policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowSNSFifoTopic",
            "Effect": "Allow",
            "Principal": {
                "Service": "sns.amazonaws.com"
            },
            "Action": "sqs:SendMessage",
            "Resource": "arn:aws:sqs:ap-south-1:123456789012:payment-processing.fifo",
            "Condition": {
                "ArnEquals": {
                    "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:payment-events.fifo"
                }
            }
        }
    ]
}
```

Apply the queue policy through the SQS queue attributes.

Production considerations:

- Use FIFO queues for FIFO topic subscriptions.
- Ensure queue policies restrict publishing to the expected topic.
- Review encryption configuration for both SNS and SQS.
- Configure queue visibility timeout and consumer concurrency appropriately.
- Preserve message group semantics in downstream processing.

## Boto3 FIFO Topic Management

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

### Create a FIFO Topic

```python
def create_fifo_topic(
    topic_name: str,
    content_based_deduplication: bool = False,
) -> str:
    if not topic_name.endswith(".fifo"):
        raise ValueError("FIFO topic names must end with .fifo")

    response = sns.create_topic(
        Name=topic_name,
        Attributes={
            "FifoTopic": "true",
            "ContentBasedDeduplication": str(
                content_based_deduplication
            ).lower(),
        },
    )

    return response["TopicArn"]
```

Usage:

```python
topic_arn = create_fifo_topic(
    topic_name="payment-events.fifo",
    content_based_deduplication=True,
)
```

### Retrieve FIFO Topic Attributes

```python
def get_fifo_topic_attributes(topic_arn: str) -> dict:
    response = sns.get_topic_attributes(
        TopicArn=topic_arn
    )

    return response["Attributes"]
```

### Update Content-Based Deduplication

```python
def set_content_based_deduplication(
    topic_arn: str,
    enabled: bool,
) -> None:
    sns.set_topic_attributes(
        TopicArn=topic_arn,
        AttributeName="ContentBasedDeduplication",
        AttributeValue=str(enabled).lower(),
    )
```

### Publish a FIFO Message

```python
import json


def publish_fifo_message(
    topic_arn: str,
    event: dict,
    message_group_id: str,
) -> str:
    if not event.get("event_id"):
        raise ValueError("event_id is required")

    response = sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
        MessageGroupId=message_group_id,
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

This implementation uses an explicit deduplication ID even if content-based deduplication is enabled. That makes the business event identity explicit and stable across retries.

### Publish a FIFO Batch

```python
import json
from typing import Any


def publish_fifo_batch(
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
        event_id = event.get("event_id")
        message_group_id = event.get("message_group_id")

        if not event_id or not message_group_id:
            raise ValueError(
                "Each event requires event_id and message_group_id."
            )

        entries.append(
            {
                "Id": f"event-{index}",
                "Message": json.dumps(event),
                "MessageGroupId": message_group_id,
                "MessageDeduplicationId": event_id,
            }
        )

    return sns.publish_batch(
        TopicArn=topic_arn,
        PublishBatchRequestEntries=entries,
    )
```

Production implementations should additionally validate aggregate request size, preserve event ordering, classify failures, and retry only appropriate failed entries.

## FIFO Reliability and Idempotency

### Deduplication Is Not Exactly-Once Business Processing

FIFO deduplication suppresses duplicate publication within its defined interval. It does not guarantee exactly-once execution of application side effects.

For example:

1. A publisher sends an event.
2. SNS accepts the message.
3. The publisher times out before receiving the response.
4. The publisher retries.
5. SNS may suppress the retry if the same deduplication ID is still within the deduplication interval.
6. The consumer still needs to protect its business operation against duplicate processing.

Consumers should maintain an idempotency record using the event ID.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The event ID should be recorded in the same database transaction as the business operation.

### Transactional Outbox Integration

A backend service should avoid independently committing business state and publishing a FIFO event without a reliability mechanism.

Use a transactional outbox:

```mermaid
flowchart TD
    A[Backend API] --> B[PostgreSQL Transaction]
    B --> C[Update Order]
    B --> D[Insert Outbox Event]
    D --> E[Commit]
    E --> F[Outbox Publisher]
    F --> G[SNS FIFO Publish]
    G --> H[SQS FIFO Subscription]
    H --> I[Idempotent Consumer]
```

The outbox publisher should:

- Use the outbox event ID as the deduplication ID.
- Derive the message group ID from the business entity.
- Preserve event order for each entity.
- Retry transient failures.
- Mark events as published only after receiving a successful response.
- Handle ambiguous timeouts without creating new event identities.

If multiple publisher workers process events concurrently, use a partitioning or locking strategy that prevents later events for an entity from overtaking earlier events.

## FIFO Throughput and Scaling

### Message Group Distribution

Message group design directly affects parallelism.

| Design | Throughput characteristics | Trade-off |
|---|---|---|
| One global group | Serialized processing | Simple ordering, limited parallelism |
| Group by order ID | Independent orders progress concurrently | Good for order workflows |
| Group by customer ID | Independent customers progress concurrently | Preserves customer-level ordering |
| Group by account ID | Independent accounts progress concurrently | Useful for account-level workflows |

The number of active message groups is an important scaling consideration.

A workload with many independent groups can expose more parallelism than one where all messages share a single group.

### FIFO Throughput Considerations

SNS FIFO throughput depends on Region, message group distribution, and service quotas.

For production capacity planning:

- Review current SNS FIFO quotas for the target Region.
- Avoid unnecessary serialization through a single message group.
- Use batch publishing where appropriate.
- Monitor throttling and publishing latency.
- Apply controlled retries with exponential backoff and jitter.
- Load-test using realistic group distribution.
- Consider downstream SQS and consumer capacity.

A high publishing rate does not guarantee high end-to-end processing throughput. The slowest downstream stage can become the bottleneck.

## Monitoring FIFO Topics

### Important Metrics

Use CloudWatch to monitor publishing and subscription delivery.

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Tracks published messages |
| `PublishSize` | Tracks message sizes |
| `NumberOfNotificationsDelivered` | Tracks successful subscription deliveries |
| `NumberOfNotificationsFailed` | Tracks failed deliveries |
| `NumberOfNotificationsRedrivenToDlq` | Tracks messages moved to subscription DLQs |

Use topic-level dimensions when querying metrics.

Example:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value=payment-events.fifo \
    --start-time 2026-11-20T00:00:00Z \
    --end-time 2026-11-20T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

Also monitor downstream SQS FIFO queue metrics, consumer errors, and business-level processing latency.

SNS publishing metrics alone do not establish that consumers have completed their work.

## Security Considerations

### IAM Publishing Permissions

A publisher should receive only the permissions required to publish to the FIFO topic.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPaymentFifoPublishing",
            "Effect": "Allow",
            "Action": [
                "sns:Publish"
            ],
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events.fifo"
        }
    ]
}
```

Avoid granting broad SNS administration permissions to application roles.

### Encryption

For encrypted FIFO topics:

- Use AWS KMS-managed or customer-managed keys according to security requirements.
- Review KMS key policies.
- Grant only the required permissions.
- Keep SNS and SQS encryption configurations consistent with the security architecture.
- Monitor KMS authorization failures.

### Cross-Account Publishing

Cross-account publishers require an appropriate SNS topic resource policy and an identity policy on the external publishing role.

The topic policy should grant `sns:Publish` only to the intended external principal.

If a customer-managed KMS key is used, validate cross-account KMS access independently.

## Common Mistakes and Troubleshooting

| Problem | Cause | Resolution |
|---|---|---|
| FIFO topic creation fails | Topic name does not end with `.fifo` | Use a `.fifo` suffix |
| Publish fails due to missing group ID | FIFO request lacks `MessageGroupId` | Supply a stable message group ID |
| Publish fails due to missing deduplication ID | Content-based deduplication is disabled | Supply `MessageDeduplicationId` |
| Messages are processed out of business order | Concurrent publishers submit events out of sequence | Serialize or partition publishing by entity |
| Low throughput | All messages use one group ID | Distribute independent entities across groups |
| Unexpected deduplication | Identical message bodies with content-based deduplication | Use explicit business event IDs |
| Duplicate business operation | Consumer assumes FIFO means exactly-once processing | Implement consumer idempotency |
| FIFO subscription fails | Incompatible endpoint type | Use a supported FIFO subscription endpoint |
| KMS authorization failure | Missing key permissions or key policy access | Review IAM and KMS policies |

### Verify Topic Type

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --query "Attributes.FifoTopic" \
    --output text \
    --region ap-south-1
```

### Verify Subscription Configuration

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --query "Subscriptions[].{Protocol:Protocol,Endpoint:Endpoint,SubscriptionArn:SubscriptionArn}" \
    --output table \
    --region ap-south-1
```

### Delete a FIFO Topic

Deleting a topic removes the topic and its subscriptions.

```bash
aws sns delete-topic \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --region ap-south-1
```

Before deletion:

- Confirm that publishers no longer depend on the topic.
- Confirm that consumers have migrated or stopped processing.
- Preserve required operational records.
- Update infrastructure-as-code definitions.
- Verify that the topic is not required by a disaster recovery workflow.

## Production Validation Checklist

| Area | Validation |
|---|---|
| Topic type | Confirm `FifoTopic=true` |
| Naming | Verify `.fifo` suffix |
| Deduplication | Confirm explicit or content-based configuration |
| Message grouping | Use a stable business entity identifier |
| Ordering | Validate concurrent publisher behavior |
| Batch publishing | Handle partial failures and preserve entry order |
| Subscriptions | Use supported FIFO endpoints |
| Consumer processing | Implement idempotency |
| Encryption | Validate KMS policies and permissions |
| Monitoring | Track publishing, delivery, and consumer metrics |
| Scaling | Validate message group distribution and service quotas |
| Recovery | Test retry, replay, and disaster recovery procedures |

## Key Takeaways

- SNS FIFO topics preserve message order within each message group, not globally across the entire topic.
- Every FIFO publish requires a message group ID and requires a deduplication ID unless content-based deduplication is enabled.
- Content-based deduplication hashes the message body only; message attributes are excluded, and the deduplication interval is five minutes.
- FIFO deduplication does not provide exactly-once business processing; use stable event IDs and idempotent consumers.
- Design message groups around business ordering boundaries, use FIFO-compatible subscriptions, and monitor downstream processing capacity.