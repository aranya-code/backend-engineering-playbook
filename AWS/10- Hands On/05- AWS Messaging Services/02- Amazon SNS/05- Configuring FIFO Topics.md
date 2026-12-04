# 05- Configuring FIFO Topics

## Overview

Amazon Simple Notification Service (SNS) supports FIFO (First-In-First-Out) topics for applications that require message ordering and deduplication at the messaging layer.

Standard SNS topics prioritize high-throughput, best-effort message delivery without ordering guarantees. FIFO topics provide stronger ordering guarantees and message deduplication within defined boundaries.

FIFO topics are useful when event order affects business correctness, such as:

- Processing account balance changes.
- Maintaining order lifecycle transitions.
- Handling inventory reservations and releases.
- Processing sequential workflow commands.
- Synchronizing state changes for individual business entities.

SNS FIFO topics are commonly integrated with Amazon SQS FIFO queues. This combination provides ordered fan-out to multiple independent consumers.

FIFO messaging does not guarantee exactly-once business processing. Consumers must still implement idempotency, transactional state updates, and recovery mechanisms.

## Standard Topics vs FIFO Topics

SNS provides two topic types.

| Capability | Standard topic | FIFO topic |
|---|---|---|
| Message ordering | Best effort; no ordering guarantee | Preserves order within a message group |
| Deduplication | No FIFO deduplication mechanism | Supports message deduplication |
| Delivery semantics | At-least-once for supported delivery protocols | Deduplicated publishing within the configured deduplication scope |
| Throughput | Designed for high throughput | Subject to FIFO throughput quotas |
| Message groups | Not supported | Required for FIFO publishing |
| SQS subscription | Standard and FIFO queues, subject to compatibility | FIFO SQS queues |
| Topic name | Normal SNS topic name | Must end with `.fifo` |
| Use case | Independent events where order is not essential | Related events where ordering matters |

Choose a standard topic when events are independent and ordering is not required. Choose a FIFO topic when consumers must observe related messages in publication order.

Do not select FIFO simply because the application publishes events frequently. FIFO introduces additional design constraints around message groups, throughput, deduplication, and consumer concurrency.

## FIFO Topic Architecture

An SNS FIFO topic distributes messages to subscribed FIFO SQS queues while preserving message order within each message group.

A message group represents a sequence of related messages that must be processed in order.

For example, all events belonging to one order can use the same message group ID. Events for different orders can use different message groups and be processed independently.

```mermaid
flowchart TD
    P[Backend Publisher] --> T[SNS FIFO Topic]
    T --> Q1[SQS FIFO Inventory Queue]
    T --> Q2[SQS FIFO Billing Queue]
    T --> Q3[SQS FIFO Audit Queue]

    Q1 --> W1[Inventory Worker]
    Q2 --> W2[Billing Worker]
    Q3 --> W3[Audit Worker]

    subgraph Group A
        A1[Order 1001 Created]
        A2[Order 1001 Paid]
        A3[Order 1001 Shipped]
        A1 --> A2 --> A3
    end

    subgraph Group B
        B1[Order 1002 Created]
        B2[Order 1002 Paid]
        B3[Order 1002 Shipped]
        B1 --> B2 --> B3
    end
```

Each subscription receives its own copy of matching messages. Each FIFO queue maintains ordering within its message groups independently.

A FIFO topic does not create one global processing sequence across all consumers. Ordering is scoped to message groups and the relevant delivery path.

## FIFO Topic Naming

SNS FIFO topic names must end with `.fifo`.

Example:

```text
order-events.fifo
payment-events.fifo
inventory-events.fifo
```

Create a FIFO topic:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes FifoTopic=true
```

A FIFO topic cannot be treated as a standard topic simply by changing its name. The topic type is part of its configuration.

Use explicit naming conventions so that operators can identify FIFO resources during deployments and incident investigations.

## Message Groups

A message group defines the ordering boundary for FIFO messages.

Messages with the same `MessageGroupId` are processed in order. Messages with different group IDs can be processed independently.

For an e-commerce application, use the order ID as the message group ID:

```python
message_group_id = f"order-{order_id}"
```

Example:

| Message | Message group ID | Ordering relationship |
|---|---|---|
| Order 1001 created | `order-1001` | Group A |
| Order 1001 paid | `order-1001` | Group A |
| Order 1001 shipped | `order-1001` | Group A |
| Order 1002 created | `order-1002` | Group B |
| Order 1002 paid | `order-1002` | Group B |

The first three messages must retain their relative order. Messages for order 1002 form a separate sequence.

### Choosing a message group key

The group key should represent the entity whose events require ordered processing.

| Business requirement | Possible message group ID |
|---|---|
| Order lifecycle | `order-{order_id}` |
| Account transactions | `account-{account_id}` |
| Inventory updates | `sku-{sku_id}` |
| Customer profile updates | `customer-{customer_id}` |
| Workflow execution | `workflow-{workflow_id}` |

Avoid using a single constant message group ID for the entire application unless global serialization is explicitly required.

A single group can become a throughput bottleneck because messages within that group must be processed sequentially.

### Message group design trade-offs

**Too few groups**

- Limits parallel processing.
- Creates hot message groups.
- Increases queue backlog.
- Reduces effective throughput.

**Too many groups**

- Can increase coordination and operational complexity.
- May make it harder to reason about ordering across related entities.
- Does not automatically improve throughput if the workload is unevenly distributed.

Choose a group key based on the smallest business entity that requires ordering.

## Message Deduplication

SNS FIFO topics support deduplication to reduce duplicate publications within a defined deduplication interval.

Deduplication is based on a message deduplication ID or a content-derived hash, depending on topic configuration.

Two deduplication strategies are available.

### Content-based deduplication

When content-based deduplication is enabled, SNS generates a deduplication identifier using a hash of the message body.

Create a topic with content-based deduplication:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes \
    FifoTopic=true,ContentBasedDeduplication=true
```

With this configuration, publishers do not need to provide `MessageDeduplicationId` for each message.

However, content-based deduplication has limitations:

- The message body determines the deduplication hash.
- Message attributes are not included in the content-based hash.
- Different attributes with identical message bodies can therefore be treated as duplicates within the deduplication scope.
- Messages with identical business meaning but different serialized bodies may not be deduplicated.

Content-based deduplication is suitable when the message body itself provides a reliable identity for duplicate publication detection.

### Explicit message deduplication ID

Publishers can supply a stable `MessageDeduplicationId`.

Example:

```text
evt-order-1001-created-v1
```

This is useful when the application has a stable event identifier.

The same logical event should reuse the same deduplication ID when retried.

Do not generate a new random deduplication ID for every retry. Doing so prevents SNS from recognizing repeated publication attempts as duplicates.

### Deduplication interval

SNS FIFO deduplication uses a five-minute deduplication interval.

A repeated message with the same deduplication identity within the interval is treated as a duplicate within the applicable deduplication scope.

Do not interpret this as permanent duplicate prevention. A retry after the deduplication interval may be accepted as a new message.

SNS FIFO deduplication is not a replacement for durable application-level idempotency.

## Deduplication Scope

SNS FIFO topics support deduplication scopes that determine where message deduplication is applied.

The supported scopes are:

| Scope | Behavior |
|---|---|
| `Topic` | Deduplication is applied across the topic |
| `MessageGroup` | Deduplication is applied within a message group |

For topic-level deduplication, a deduplication ID is considered across the topic.

For message-group-level deduplication, the same deduplication ID can be used in different message groups without treating those messages as duplicates of one another.

Example:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes \
    FifoTopic=true,DeduplicationScope=MessageGroup,ContentBasedDeduplication=true
```

Choose the scope based on the identity and uniqueness requirements of the event stream.

For most entity-oriented event processing, message-group-level deduplication can be useful when event IDs are generated within entity-specific sequences. Ensure the application understands the resulting deduplication boundaries.

## FIFO Topic Throughput

FIFO topics have throughput limits that differ from standard topics.

Throughput depends on the AWS Region, topic configuration, message group distribution, and current service quotas.

A key design consideration is message group distribution.

Messages within one group must retain order. A high-volume workload concentrated in one group cannot scale in the same way as a workload distributed across many groups.

For high-throughput workloads:

- Use multiple message groups.
- Distribute traffic across business entities.
- Avoid a single global message group.
- Monitor throttling and publishing latency.
- Check the current SNS FIFO throughput quotas for the target Region.
- Design publishers to handle throttling with bounded retries and backoff.

Do not assume that adding more application workers increases FIFO throughput when all messages use the same message group.

## Creating FIFO Topics with AWS CLI

### Create a FIFO topic

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes \
    FifoTopic=true,ContentBasedDeduplication=false
```

The response contains the topic ARN:

```json
{
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events.fifo"
}
```

Store the ARN in deployment configuration rather than hardcoding it in application code.

### Create a FIFO topic with content-based deduplication

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes \
    FifoTopic=true,ContentBasedDeduplication=true
```

### Inspect topic attributes

```bash
aws sns get-topic-attributes \
  --topic-arn \
  arn:aws:sns:ap-south-1:123456789012:order-events.fifo
```

Review:

- `FifoTopic`
- `ContentBasedDeduplication`
- `DeduplicationScope`
- `FifoThroughputScope`
- `Policy`
- `KmsMasterKeyId`, if encryption is configured

### Update topic attributes

For example, update content-based deduplication:

```bash
aws sns set-topic-attributes \
  --topic-arn \
  arn:aws:sns:ap-south-1:123456789012:order-events.fifo \
  --attribute-name ContentBasedDeduplication \
  --attribute-value true
```

Some FIFO properties have creation-time constraints or compatibility requirements. Verify the current service behavior before attempting to change an existing production topic.

## Creating an SQS FIFO Queue

SNS FIFO topics require compatible FIFO SQS queues for FIFO SQS subscriptions.

The queue name must end with `.fifo`.

Create a queue:

```bash
aws sqs create-queue \
  --queue-name inventory-events.fifo \
  --attributes \
    FifoQueue=true,ContentBasedDeduplication=false
```

Capture the queue URL:

```bash
export QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/inventory-events.fifo"
```

Retrieve its ARN:

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn \
  --query 'Attributes.QueueArn' \
  --output text
```

A FIFO queue supports ordered message processing within message groups. Consumers must still process and acknowledge messages correctly to preserve the intended sequence.

## Configuring the Queue Policy

The SQS queue must allow the SNS FIFO topic to send messages.

Create `queue-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderEventsFifoTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-events.fifo",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events.fifo"
        }
      }
    }
  ]
}
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes file://<(jq -n \
    --arg policy "$(cat queue-policy.json)" \
    '{Policy: $policy}')
```

Restricting the source ARN prevents unrelated SNS topics from publishing to the queue.

## Subscribing an SQS FIFO Queue

Create the subscription:

```bash
aws sns subscribe \
  --topic-arn \
  arn:aws:sns:ap-south-1:123456789012:order-events.fifo \
  --protocol sqs \
  --notification-endpoint \
  arn:aws:sqs:ap-south-1:123456789012:inventory-events.fifo
```

For a same-account subscription, the queue policy generally allows automatic confirmation when permissions are configured correctly.

Inspect the subscription:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn \
  arn:aws:sns:ap-south-1:123456789012:order-events.fifo
```

### Subscription compatibility

| SNS topic | SQS queue | Compatibility |
|---|---|---|
| Standard | Standard | Supported |
| Standard | FIFO | Not supported |
| FIFO | Standard | Not supported |
| FIFO | FIFO | Supported |

A FIFO topic should be connected to FIFO SQS queues when using SQS subscriptions.

## Publishing FIFO Messages with Python

Boto3 supports FIFO publishing through the SNS `publish` API.

The publisher must provide:

- `TopicArn`
- `Message`
- `MessageGroupId`
- `MessageDeduplicationId`, unless content-based deduplication is enabled

Example:

```python
import json
import os
from uuid import UUID

import boto3


class FifoOrderPublisher:
    def __init__(self, topic_arn: str) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client(
            "sns",
            region_name=os.getenv("AWS_REGION", "ap-south-1"),
        )

    def publish(
        self,
        *,
        event_id: UUID,
        order_id: UUID,
        event_type: str,
        payload: dict,
    ) -> str:
        message = {
            "event_id": str(event_id),
            "event_type": event_type,
            "event_version": 1,
            "order_id": str(order_id),
            "data": payload,
        }

        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(message),
            MessageGroupId=f"order-{order_id}",
            MessageDeduplicationId=str(event_id),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": event_type,
                }
            },
        )

        return response["MessageId"]
```

The message group ID ensures that events for the same order share an ordering boundary.

The event ID is reused as the deduplication ID so that retries of the same logical event can be recognized within the deduplication interval.

### Publisher implementation considerations

- Generate event IDs before publishing.
- Persist event IDs when using an outbox.
- Reuse the same event ID for retries.
- Use stable message group IDs.
- Avoid generating message group IDs randomly.
- Keep message serialization deterministic when using content-based deduplication.
- Handle throttling and transient service errors.
- Do not interpret a successful publish response as proof that every subscriber processed the event.

## Publishing Multiple Events in Sequence

For a single order, related events should use the same message group ID.

Example:

```python
events = [
    {
        "event_id": "evt-1001",
        "event_type": "OrderCreated",
        "order_id": "1001",
    },
    {
        "event_id": "evt-1002",
        "event_type": "OrderPaid",
        "order_id": "1001",
    },
    {
        "event_id": "evt-1003",
        "event_type": "OrderShipped",
        "order_id": "1001",
    },
]
```

Publish them with:

```python
for event in events:
    sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
        MessageGroupId=f"order-{event['order_id']}",
        MessageDeduplicationId=event["event_id"],
    )
```

The publisher must preserve the intended publication order.

If multiple publisher processes concurrently publish events for the same group, the application must coordinate publication order. SNS preserves the order in which it accepts messages for a group; it cannot infer the correct business sequence from event timestamps or database state.

For strict ordering, use a serialized outbox relay or another mechanism that guarantees ordered publication for each entity.

## Transactional Outbox with FIFO Topics

A common production problem occurs when a backend application commits a database transaction and then publishes an event.

Consider this sequence:

1. PostgreSQL commits an order.
2. The application calls SNS.
3. The SNS request fails.

The database contains the order, but the event was not published.

The transactional outbox pattern solves this dual-write problem by storing the event in the same database transaction as the business state.

For FIFO publishing, the outbox should also preserve entity-level publication order.

### Example outbox schema

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    aggregate_version BIGINT NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0,

    UNIQUE (
        aggregate_type,
        aggregate_id,
        aggregate_version
    )
);
```

`aggregate_version` provides a sequence for events belonging to the same entity.

### Publication flow

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant R as Outbox Relay
    participant SNS as SNS FIFO Topic
    participant Q as SQS FIFO Queue

    API->>DB: Begin transaction
    API->>DB: Update order
    API->>DB: Insert outbox event
    API->>DB: Commit transaction
    R->>DB: Fetch next unpublished event per order
    R->>SNS: Publish with order MessageGroupId
    SNS->>Q: Deliver in group order
    SNS-->>R: Publish response
    R->>DB: Mark event published
```

### Ordering requirements for the relay

A relay must not publish version 3 before version 2 for the same aggregate.

A practical strategy is:

- Partition outbox processing by aggregate ID.
- Select the earliest unpublished event for each aggregate.
- Prevent concurrent relay workers from publishing the same aggregate simultaneously.
- Reuse the event ID as the SNS deduplication ID.
- Mark events published only after a successful SNS response.
- Retry failed events without advancing that aggregate's sequence.

A database lock or lease-based coordination mechanism can help prevent concurrent workers from processing the same aggregate.

Do not use a global lock for all outbox events unless the throughput and serialization requirements justify it.

### Duplicate publication behavior

A relay can crash after SNS accepts an event but before PostgreSQL records `published_at`.

When the relay restarts, it may publish the same event again.

The stable event ID allows SNS FIFO deduplication to suppress a duplicate within its deduplication interval. If the retry occurs after that interval, the duplicate may be accepted.

Consumers must therefore use durable idempotency.

## Consuming FIFO Messages from SQS

Consumers receive messages from SQS FIFO queues and process them according to message group ordering.

Messages within a group are not made available for concurrent processing in a way that violates FIFO ordering. A message that has not been deleted can block subsequent messages in its group while it remains in flight.

The consumer should:

1. Receive a message.
2. Validate its structure and event version.
3. Check durable idempotency state.
4. Apply the business operation.
5. Commit the database transaction.
6. Delete the SQS message.

Example:

```python
import json
import os

import boto3


sqs = boto3.client(
    "sqs",
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]


def process_message(body: str) -> None:
    envelope = json.loads(body)

    if "Message" in envelope:
        event = json.loads(envelope["Message"])
    else:
        event = envelope

    event_id = event["event_id"]
    event_type = event["event_type"]

    process_idempotently(
        event_id=event_id,
        event_type=event_type,
        event=event,
    )


def consume_once() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        AttributeNames=["All"],
        MessageAttributeNames=["All"],
    )

    for message in response.get("Messages", []):
        process_message(message["Body"])

        sqs.delete_message(
            QueueUrl=QUEUE_URL,
            ReceiptHandle=message["ReceiptHandle"],
        )
```

`process_idempotently` represents application-specific transactional processing. It should persist the event ID and business state changes in the same database transaction.

The example demonstrates the receive and acknowledgement lifecycle. A production worker must also handle malformed messages, transient failures, visibility timeout extensions, graceful shutdown, and partial batch processing.

### FIFO consumer concurrency

Messages in different groups can be processed concurrently. Messages in the same group must retain their order.

For example:

| Message group | Processing behavior |
|---|---|
| `order-1001` | Sequential |
| `order-1002` | Can run concurrently with another group |
| `order-1003` | Can run concurrently with another group |

A consumer should avoid processing multiple messages from the same group concurrently.

If a message fails, later messages in that group may be blocked until the failed message is successfully processed, expires from visibility, or is moved through the configured redrive process.

## Deduplication vs Idempotency

SNS FIFO deduplication and consumer idempotency solve different problems.

| Concern | SNS FIFO deduplication | Consumer idempotency |
|---|---|---|
| Responsibility | Duplicate publication detection | Duplicate business processing prevention |
| Scope | SNS deduplication scope | Application-defined |
| Duration | Five-minute deduplication interval | Can be permanent or retention-based |
| Location | SNS | Consumer database or durable store |
| Protects business side effects | No | Yes, when correctly implemented |

A robust consumer uses an event ID as an idempotency key.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should insert the event ID and apply the business change in one transaction.

```python
def process_order_event(event: dict) -> None:
    with database.transaction():
        inserted = database.execute(
            """
            INSERT INTO processed_events (event_id)
            VALUES (%s)
            ON CONFLICT DO NOTHING
            RETURNING event_id
            """,
            [event["event_id"]],
        )

        if not inserted:
            return

        apply_order_transition(event)
```

If the transaction fails, both the idempotency record and business update should roll back.

This protects against duplicate delivery, retries after the SNS deduplication interval, and consumer restarts.

## FIFO Dead-Letter Queues

FIFO SQS queues support dead-letter queues when configured with compatible FIFO queue types.

A dead-letter queue isolates messages that cannot be processed successfully after the configured receive count.

Create a FIFO DLQ:

```bash
aws sqs create-queue \
  --queue-name inventory-events-dlq.fifo \
  --attributes FifoQueue=true
```

Configure the source queue redrive policy:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:inventory-events-dlq.fifo",
  "maxReceiveCount": "5"
}
```

Apply it:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes file://<(jq -n \
    --arg policy "$(cat redrive-policy.json)" \
    '{RedrivePolicy: $policy}')
```

The dead-letter queue should have a clear operational process:

- Alert when messages arrive.
- Capture failure details.
- Identify the root cause.
- Correct the processing issue.
- Replay messages deliberately.
- Preserve event identity during replay.

### FIFO ordering and DLQ considerations

A failed message can block later messages in the same message group while it remains in the source queue and is repeatedly received.

Moving a failed message to a DLQ allows processing to continue with later messages in the source group. This can break the original business sequence from the perspective of the source consumer.

For example:

```text
OrderCreated
OrderPaid       -> Fails and moves to DLQ
OrderShipped    -> Continues in source queue
```

If `OrderShipped` depends on successful processing of `OrderPaid`, continuing may create an invalid business state.

Choose a redrive strategy based on the business semantics:

- Use a DLQ when failed events can be isolated safely.
- Use application-level blocking when later events must not proceed.
- Design consumers to detect missing aggregate versions.
- Support replay of failed events before allowing dependent state transitions.
- Monitor the age and count of messages in the DLQ.

A DLQ is an operational isolation mechanism, not an automatic guarantee that business ordering remains valid after failures.

## FIFO Message Filtering

SNS FIFO topics support subscription filter policies.

Filtering can route selected FIFO messages to different FIFO SQS queues while retaining ordering within message groups for each delivery path.

Example subscription filter policy:

```json
{
  "event_type": [
    "OrderCreated",
    "OrderCancelled"
  ]
}
```

Configure it:

```bash
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol sqs \
  --notification-endpoint "$QUEUE_ARN" \
  --attributes file://subscription-attributes.json
```

Example `subscription-attributes.json`:

```json
{
  "FilterPolicy": "{\"event_type\":[\"OrderCreated\",\"OrderCancelled\"]}",
  "FilterPolicyScope": "MessageAttributes"
}
```

Filtering affects which messages are delivered to each subscription. It does not create a single global sequence across different subscriber queues.

When different subscriptions filter different subsets of the same message group, each consumer observes its own delivered sequence. Do not assume that every consumer receives every position in the original event sequence.

If consumers require complete aggregate history, avoid filtering out events that are necessary to interpret later state transitions.

## Security Considerations

FIFO topics use the same fundamental SNS security model as standard topics.

Apply least privilege to:

- Publisher IAM roles.
- Topic resource policies.
- SQS queue policies.
- Consumer IAM roles.
- KMS key policies, where encryption is enabled.

Example publisher permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events.fifo"
    }
  ]
}
```

Do not grant publishers permission to modify topic attributes or subscriptions unless their responsibilities require it.

For encrypted topics and queues, verify that the relevant principals and AWS services have the required KMS permissions. Validate the exact SNS-to-SQS encryption configuration rather than applying broad key permissions.

Avoid publishing sensitive credentials, access tokens, or unnecessary personal data in FIFO messages.

## Monitoring and Observability

FIFO messaging requires visibility into publishing, queue behavior, and consumer processing.

Monitor both AWS service metrics and application-level metrics.

| Metric or signal | What it helps identify |
|---|---|
| Published messages | Publisher activity |
| Failed notifications | Delivery problems |
| Deduplication-related metrics, where available | Duplicate publication behavior |
| SQS `ApproximateNumberOfMessagesVisible` | Queue backlog |
| SQS `ApproximateNumberOfMessagesNotVisible` | In-flight messages |
| SQS `ApproximateAgeOfOldestMessage` | Processing delay |
| DLQ message count | Poison messages or repeated failures |
| Consumer processing latency | Application performance |
| Aggregate version gaps | Missing or out-of-order business events |

CloudWatch metrics can be approximate or delayed. Do not treat queue metrics as a precise transactional view.

### Structured logging

Include these fields in publisher and consumer logs where applicable:

```json
{
  "event_id": "evt-1001",
  "event_type": "OrderCreated",
  "aggregate_id": "1001",
  "aggregate_version": 1,
  "message_group_id": "order-1001",
  "sns_message_id": "sns-message-id",
  "consumer": "inventory-worker",
  "correlation_id": "req-9001"
}
```

Avoid logging full payloads when they contain sensitive information.

Track message age from the event timestamp and distinguish publication time from consumer processing time.

### Alerting recommendations

Configure alerts for:

- Sustained queue backlog growth.
- Oldest-message age exceeding business thresholds.
- Increasing notification delivery failures.
- DLQ messages appearing.
- Publisher throttling.
- Consumer processing failures.
- Aggregate version gaps.
- Abnormally high retry rates.

A FIFO system can appear healthy at the topic level while one message group is blocked. Include entity-level diagnostics where practical.

## High Availability and Disaster Recovery

SNS and SQS are managed regional services, but the application must still design for regional failures and recovery.

Production recommendations:

- Deploy publishers and consumers with appropriate availability across multiple Availability Zones.
- Use durable outbox storage.
- Persist event identity and aggregate sequence numbers.
- Monitor queue backlog and DLQ activity.
- Document replay and recovery procedures.
- Evaluate cross-Region event replication where required.
- Avoid assuming FIFO ordering is automatically preserved across independent regional streams.

If messages are republished into a different FIFO topic during disaster recovery, define how ordering and deduplication identities are preserved.

A failover design should specify:

- Which Region becomes authoritative.
- How duplicate publication is detected.
- How aggregate sequence numbers are reconciled.
- Whether old and new publishers can run concurrently.
- How consumers resume without applying stale events.

Cross-Region recovery requires explicit coordination. Two independent FIFO topics do not create a shared global ordering guarantee.

## Cost Considerations

FIFO messaging costs depend on SNS publishing, subscription delivery, SQS requests, payload size, retries, encryption, and monitoring.

Additional engineering costs can arise from:

- Serialized processing within hot message groups.
- Longer queue retention during blocked processing.
- DLQ storage and replay operations.
- Additional outbox coordination.
- Cross-Region replication and data transfer.

Estimate costs using actual traffic and current AWS pricing for the target Region.

Do not assume FIFO is more expensive or cheaper in every workload. Evaluate the service charges together with the compute and operational cost of maintaining ordering through alternative designs.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Using a standard topic for ordered events | Standard topics do not guarantee ordering | Use SNS FIFO and SQS FIFO |
| Omitting `MessageGroupId` | FIFO publishing requires a group ID | Derive it from the ordered business entity |
| Reusing one group for all entities | Creates a serialization bottleneck | Partition by aggregate or entity |
| Generating a new deduplication ID on every retry | Duplicate detection becomes ineffective | Reuse the stable event ID |
| Assuming five-minute deduplication is permanent | Later retries can be accepted again | Implement durable consumer idempotency |
| Publishing concurrently without coordination | Business event order can be wrong before SNS receives it | Serialize publication per aggregate |
| Deleting an SQS message before committing business state | A failure can permanently lose processing work | Commit first, then acknowledge |
| Treating a DLQ as a complete ordering solution | Later events may proceed while an earlier event is isolated | Validate aggregate sequence and replay dependencies |
| Using one global message group | Limits parallelism | Use entity-specific groups |
| Assuming every subscription sees the same sequence | Filtering can produce different delivered subsets | Design consumers around their own event contracts |
| Treating SNS publish success as consumer success | SNS acceptance does not prove downstream completion | Track consumer processing separately |

## Deployment with Terraform

Terraform can manage SNS FIFO topics, SQS FIFO queues, queue policies, subscriptions, and redrive configuration.

Example:

```hcl
resource "aws_sns_topic" "order_events" {
  name                        = "order-events.fifo"
  fifo_topic                  = true
  content_based_deduplication = false
  deduplication_scope         = "MessageGroup"
  fifo_throughput_scope       = "MessageGroup"
}

resource "aws_sqs_queue" "inventory_events" {
  name                        = "inventory-events.fifo"
  fifo_queue                  = true
  content_based_deduplication = false
  visibility_timeout_seconds  = 60
  message_retention_seconds   = 345600
}

resource "aws_sqs_queue" "inventory_events_dlq" {
  name       = "inventory-events-dlq.fifo"
  fifo_queue = true
}

resource "aws_sqs_queue_redrive_policy" "inventory_events" {
  queue_url = aws_sqs_queue.inventory_events.id

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.inventory_events_dlq.arn
    maxReceiveCount     = 5
  })
}

data "aws_iam_policy_document" "inventory_queue_policy" {
  statement {
    sid    = "AllowOrderEventsTopic"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = ["sqs:SendMessage"]

    resources = [
      aws_sqs_queue.inventory_events.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"

      values = [
        aws_sns_topic.order_events.arn
      ]
    }
  }
}

resource "aws_sqs_queue_policy" "inventory_events" {
  queue_url = aws_sqs_queue.inventory_events.id
  policy    = data.aws_iam_policy_document.inventory_queue_policy.json
}

resource "aws_sns_topic_subscription" "inventory_events" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory_events.arn

  depends_on = [
    aws_sqs_queue_policy.inventory_events
  ]
}
```

The configuration explicitly creates FIFO resources and scopes deduplication to message groups.

Before deployment:

- Validate Terraform syntax and provider compatibility.
- Review the planned topic and queue attributes.
- Confirm the target Region's FIFO throughput configuration.
- Verify IAM and KMS permissions.
- Confirm the queue policy references the intended topic ARN.
- Test publishing and consuming with multiple message groups.
- Test failure handling and DLQ behavior.

Do not change a production queue from standard to FIFO by simply changing its name or configuration. Treat resource-type changes as infrastructure migrations that require a planned cutover.

## Testing Strategy

Test FIFO behavior at multiple levels.

### Publisher tests

Verify that:

- Every message has a stable event ID.
- Related events use the same message group ID.
- Different aggregates use different group IDs.
- Retries reuse the original deduplication ID.
- Event versions are monotonically increasing per aggregate.

### Integration tests

Verify that:

- The topic is FIFO.
- Subscriptions target FIFO queues.
- Messages in the same group arrive in order.
- Messages in different groups can progress independently.
- Duplicate publications within the deduplication interval are suppressed.
- Messages are not lost when consumers fail.
- DLQ behavior matches the business recovery policy.

### Failure-injection tests

Simulate:

- SNS throttling.
- Publisher timeouts.
- Outbox relay crashes after successful publication.
- Consumer crashes before database commit.
- Consumer crashes after database commit but before SQS deletion.
- Visibility timeout expiration.
- Poison messages.
- DLQ redrive and replay.

The most important test is whether the business state remains correct after retries, duplicate deliveries, and partial failures.

## Operational Checklist

### Topic and queue configuration

- [ ] SNS topic name ends with `.fifo`.
- [ ] `FifoTopic` is enabled.
- [ ] FIFO SQS queues are configured.
- [ ] Message group strategy is documented.
- [ ] Deduplication strategy is documented.
- [ ] Deduplication scope is appropriate.
- [ ] Queue policy restricts delivery to the intended topic.

### Publisher and consumer behavior

- [ ] Every event has a stable event ID.
- [ ] Retries reuse the same deduplication ID.
- [ ] Events are published in aggregate order.
- [ ] Consumer processing is idempotent.
- [ ] Business changes and idempotency records share a transaction.
- [ ] Messages are acknowledged only after successful processing.
- [ ] Visibility timeout is appropriate for processing duration.

### Reliability and operations

- [ ] FIFO DLQ behavior is tested.
- [ ] Aggregate sequence validation is implemented where required.
- [ ] Queue backlog and oldest-message age are monitored.
- [ ] Publisher throttling and delivery failures are monitored.
- [ ] Replay procedures preserve event identity.
- [ ] Disaster recovery preserves aggregate ordering assumptions.
- [ ] IAM and KMS permissions follow least privilege.

## Key Takeaways

- SNS FIFO topics provide ordered message delivery within message groups and are designed for event streams where sequence matters.
- Message group IDs define the ordering boundary; choose them around business aggregates to preserve per-entity order without unnecessarily serializing the entire workload.
- FIFO deduplication uses a five-minute interval and does not replace durable consumer idempotency or transactional processing.
- Transactional outbox publishing must preserve aggregate order, while SQS FIFO consumers must acknowledge messages only after successful business processing.
- DLQs, filtering, monitoring, replay, and disaster recovery must be designed around the possibility that a failed event can interrupt or invalidate a business sequence.