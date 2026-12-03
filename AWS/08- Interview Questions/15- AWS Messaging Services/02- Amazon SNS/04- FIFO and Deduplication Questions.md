# 04- FIFO and Deduplication Questions

## Overview

Amazon SNS FIFO topics provide ordered message distribution and deduplication for applications that require predictable event sequencing.

They are particularly useful in distributed backend systems where related events must be processed in order, such as order lifecycles, financial workflows, inventory updates, and transaction processing.

However, FIFO delivery does not guarantee exactly-once execution of arbitrary business operations. Network failures, consumer crashes, database transaction boundaries, and external API retries can still produce duplicate business effects.

Senior-level interviews focus on understanding:
- FIFO topic architecture.
- Message groups and ordering boundaries.
- Message deduplication identifiers.
- Content-based deduplication.
- Deduplication intervals and limitations.
- SNS FIFO and SQS FIFO integration.
- Throughput and partitioning considerations.
- Consumer idempotency.
- Failure recovery and replay.
- Ordering trade-offs in distributed systems.

## SNS FIFO Topic Fundamentals

### What is an SNS FIFO topic?

An SNS FIFO topic is a publish-subscribe topic that supports ordered message delivery within message groups and deduplication within a bounded time interval.

It is designed for workloads where event ordering and duplicate publication control are important.

Example order lifecycle:

```text
ORDER_CREATED
ORDER_CONFIRMED
ORDER_SHIPPED
ORDER_DELIVERED
```

If these events belong to the same order, processing them in the correct sequence may be essential.

### Standard versus FIFO topics

| Characteristic | Standard topic | FIFO topic |
|---|---|---|
| Ordering | Best effort | Within a message group |
| Deduplication | No FIFO deduplication | Five-minute deduplication interval |
| Message groups | Not supported | Supported |
| Delivery semantics | At-least-once | FIFO delivery with deduplication |
| Throughput | High-throughput distribution | Subject to FIFO throughput quotas |
| Naming | Ordinary topic name | Must end with `.fifo` |
| Typical use | Notifications and general event distribution | Ordered business event processing |

### When should you use FIFO topics?

Use FIFO topics when:

- Related events must be delivered in sequence.
- Duplicate publications within the deduplication interval should be suppressed.
- Consumers depend on ordered state transitions.
- Business workflows require per-entity ordering.

Examples include:
- Order status transitions.
- Account balance updates.
- Inventory state changes.
- Transaction lifecycle events.
- Sequential workflow execution.

Do not use FIFO merely because ordering sounds desirable. Ordering constraints can reduce parallelism and introduce additional operational complexity.

## Message Groups and Ordering

### What is a message group?

A message group is a logical grouping of related messages within an SNS FIFO topic.

Messages with the same `MessageGroupId` are processed in order within that group.

Different message groups can progress independently, subject to service throughput limits and subscriber behavior.

Example:

| Event | Message group |
|---|---|
| Order A created | `order-A` |
| Order A confirmed | `order-A` |
| Order A shipped | `order-A` |
| Order B created | `order-B` |
| Order B confirmed | `order-B` |

Messages for Order A share one ordering boundary. Messages for Order B belong to another.

```mermaid
flowchart TD
    P[Order Service]
    T[SNS FIFO Topic]

    P --> T

    T --> G1[Message Group: order-A]
    T --> G2[Message Group: order-B]

    G1 --> A1[ORDER_CREATED]
    A1 --> A2[ORDER_CONFIRMED]
    A2 --> A3[ORDER_SHIPPED]

    G2 --> B1[ORDER_CREATED]
    B1 --> B2[ORDER_CONFIRMED]
```

### Why are message groups important?

Message groups provide a balance between ordering and parallelism.

If every message uses the same group ID, all messages share one ordering boundary. This can unnecessarily restrict throughput.

If every message uses a different group ID, events that require ordering may be processed independently.

The group ID should represent the business entity or workflow whose events must remain ordered.

### Choosing a message group ID

| Workload | Suggested group ID |
|---|---|
| Order processing | `order_id` |
| Account updates | `account_id` |
| Inventory updates | `product_id` or inventory aggregate ID |
| Customer workflow | `customer_id` |
| Shipment processing | `shipment_id` |
| Payment lifecycle | `payment_id` |

The correct identifier depends on the consistency boundary.

For example, if inventory availability is maintained per warehouse and product, using only `product_id` may not represent the actual ordering boundary. A composite identifier such as `warehouse_id:product_id` may be more appropriate.

### Interview question: Does SNS FIFO guarantee global ordering?

No.

SNS FIFO guarantees ordering within a message group. Different message groups do not share a single global ordering sequence.

If a workflow requires global ordering, it must use an appropriate single ordering boundary, while accepting the associated throughput and concurrency trade-offs.

### Interview question: What happens if all messages use the same MessageGroupId?

All messages share the same ordering group.

This can create a throughput bottleneck because the application has chosen one logical serialization boundary.

Use multiple groups when independent business entities can be processed concurrently.

## Message Deduplication

### What is message deduplication?

Deduplication prevents SNS FIFO from accepting multiple publications as distinct messages when they have the same deduplication identity within the deduplication interval.

SNS FIFO supports a five-minute deduplication interval.

Deduplication is useful when publishers retry requests after ambiguous network failures.

### Why is deduplication necessary?

Consider this sequence:

1. A publisher sends an order event.
2. SNS accepts the message.
3. The response is lost.
4. The publisher assumes publication failed.
5. The publisher retries.
6. SNS receives the same logical event again.

Without deduplication, the same logical event may be published more than once.

A stable deduplication identifier helps SNS recognize repeated publications within the configured deduplication window.

### Deduplication mechanisms

SNS FIFO supports two deduplication approaches:

| Mechanism | Description |
|---|---|
| Explicit deduplication | Publisher supplies `MessageDeduplicationId` |
| Content-based deduplication | SNS derives a deduplication ID from the message body |

### Explicit deduplication

The publisher supplies a stable identifier for the logical event.

Example:

```python
import boto3
import json

sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn=(
        "arn:aws:sns:ap-south-1:123456789012:"
        "order-events.fifo"
    ),
    Message=json.dumps({
        "event_id": "evt-1001",
        "event_type": "ORDER_CREATED",
        "order_id": "order-5001",
    }),
    MessageGroupId="order-5001",
    MessageDeduplicationId="evt-1001",
)

print(response["MessageId"])
```

If the same deduplication ID is published again within the deduplication interval, SNS recognizes it as a duplicate.

### Why use application-generated identifiers?

A business event identifier should remain stable across publication retries.

For example:

```text
event_id = evt-1001
```

If the publisher generates a new random identifier for every retry, SNS sees each retry as a different publication.

A stable identifier makes deduplication effective.

### Content-based deduplication

SNS FIFO can generate a deduplication identifier by hashing the message body.

This behavior must be enabled when creating the topic.

Example Terraform:

```hcl
resource "aws_sns_topic" "orders" {
  name                        = "order-events.fifo"
  fifo_topic                  = true
  content_based_deduplication = true
}
```

Publisher example:

```python
import boto3
import json

sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn=(
        "arn:aws:sns:ap-south-1:123456789012:"
        "order-events.fifo"
    ),
    Message=json.dumps({
        "event_id": "evt-1001",
        "event_type": "ORDER_CREATED",
        "order_id": "order-5001",
    }),
    MessageGroupId="order-5001",
)
```

SNS derives the deduplication identifier from the message body when content-based deduplication is enabled and an explicit deduplication ID is not supplied.

### Important content-based deduplication behavior

Content-based deduplication uses the message body, not message attributes.

This creates several considerations:

- Identical bodies can produce the same deduplication identity.
- Different bodies produce different deduplication identities.
- Changes in serialization can affect the generated hash.
- Message attributes do not participate in the generated hash.
- An explicit `MessageDeduplicationId` takes precedence over content-based generation.

### Explicit versus content-based deduplication

| Characteristic | Explicit | Content-based |
|---|---|---|
| Identifier source | Publisher | SNS |
| Identity control | Application-defined | Derived from message body |
| Stable business identity | Explicitly supported | Depends on body stability |
| Message attribute influence | No | No |
| Main advantage | Precise control | Less publisher configuration |
| Main limitation | Publisher must manage stable IDs | Semantically identical events with different bodies may not deduplicate |

For business-critical event processing, explicit application-generated event IDs generally provide clearer identity semantics.

## Deduplication Scope and Limitations

### Five-minute deduplication interval

SNS FIFO deduplication is limited to a five-minute interval.

A repeated publication with the same deduplication identifier within that interval is recognized as a duplicate.

After the interval expires, the same identifier can be accepted as a new publication.

This means SNS FIFO deduplication is not a permanent record of previously processed events.

### What happens after five minutes?

Suppose an event is published at 10:00 AM.

| Time | Publication | Expected behavior |
|---|---|---|
| 10:00 | First publication with `evt-1001` | Accepted |
| 10:02 | Retry with `evt-1001` | Recognized as duplicate |
| 10:04 | Retry with `evt-1001` | Recognized as duplicate |
| 10:06 | Retry with `evt-1001` | Outside the original deduplication interval; may be accepted |

The application must not rely on SNS deduplication for long-term duplicate prevention.

### Deduplication does not mean exactly-once processing

This is one of the most important SNS FIFO interview concepts.

SNS deduplication prevents duplicate publication within a bounded interval. It does not guarantee that downstream business operations execute exactly once.

Duplicates can still arise through:
- Consumer retries.
- Consumer crashes.
- Downstream transaction failures.
- External API timeouts.
- Manual replay.
- Publication retries after the deduplication interval.
- Ambiguous outcomes in distributed workflows.

Use durable application-level idempotency for business correctness.

## SNS FIFO with SQS FIFO

SNS FIFO topics can distribute ordered messages to compatible FIFO subscribers, including SQS FIFO queues.

This architecture combines topic fan-out with queue-based buffering.

```mermaid
flowchart TD
    P[Order Service]
    T[SNS FIFO Topic]

    P --> T

    T --> Q1[SQS FIFO Inventory Queue]
    T --> Q2[SQS FIFO Billing Queue]
    T --> Q3[SQS FIFO Notification Queue]

    Q1 --> W1[Inventory Workers]
    Q2 --> W2[Billing Workers]
    Q3 --> W3[Notification Workers]
```

### Why combine SNS FIFO and SQS FIFO?

SNS FIFO provides:
- Ordered message distribution within groups.
- Deduplication at the topic publication boundary.
- Fan-out to multiple subscribers.

SQS FIFO provides:
- Durable queue buffering.
- Message-group ordering during consumption.
- Visibility timeout.
- Consumer-controlled deletion.
- Queue-level redrive policies.

### Production considerations

- Use compatible FIFO topic and FIFO queue types.
- Ensure message group IDs represent the correct ordering boundary.
- Configure queue redrive policies and compatible FIFO DLQs.
- Make consumers idempotent.
- Monitor queue backlog and processing latency.
- Avoid unnecessary serialization through one message group.

### Interview question: Can an SNS FIFO topic subscribe to a Standard SQS queue?

No. SNS FIFO topics require compatible FIFO subscription endpoints. A Standard SQS queue cannot be used as a subscriber endpoint for an SNS FIFO topic.

## Ordering Across Multiple Subscribers

SNS FIFO supports independent subscriptions, but each subscriber has its own delivery and processing lifecycle.

Consider one topic with three SQS FIFO subscribers:

- Inventory.
- Billing.
- Notifications.

Each subscription receives its own message stream.

```mermaid
flowchart TD
    T[SNS FIFO Topic]

    T --> Q1[SQS FIFO Inventory]
    T --> Q2[SQS FIFO Billing]
    T --> Q3[SQS FIFO Notifications]

    Q1 --> W1[Inventory Consumer]
    Q2 --> W2[Billing Consumer]
    Q3 --> W3[Notification Consumer]
```

Ordering within one subscriber's message group does not create a global transaction across all subscribers.

For example, SNS does not guarantee that the inventory consumer completes processing an event before the billing consumer begins processing the same event.

If cross-service coordination is required, implement an explicit workflow or state-transition mechanism.

## Throughput and Parallelism

### Message groups and throughput

Message groups influence the amount of independent work that can be processed concurrently.

A single group can become a bottleneck when all events must be serialized.

Multiple independent groups allow greater concurrency.

Example:

```text
MessageGroupId = order-1001
MessageGroupId = order-1002
MessageGroupId = order-1003
```

These groups represent separate ordering boundaries.

### Partitioning strategy

Choose group IDs based on the entity whose events require ordered handling.

Avoid:
- One constant group ID for unrelated events.
- Random group IDs for events that require ordering.
- Group IDs that distribute related events across different groups.
- Overly broad groups that unnecessarily serialize independent workloads.

### Throughput considerations

Actual throughput depends on:
- SNS FIFO quotas.
- Number of active message groups.
- Message size.
- Publishing pattern.
- Subscription type.
- Consumer processing capacity.
- Region and account service quotas.

Do not assume that increasing the number of message groups automatically guarantees proportional throughput. Measure actual workload behavior and verify the relevant service quotas.

### Interview question: How would you scale a high-throughput FIFO workload?

A practical approach:

1. Identify the business ordering boundary.
2. Create enough independent message groups to expose useful parallelism.
3. Avoid unnecessary serialization.
4. Measure publication and delivery throughput.
5. Monitor subscriber queue backlog and processing latency.
6. Validate service quotas and adjust capacity where supported.
7. Ensure consumers remain idempotent and respect downstream limits.

If the business requires one globally ordered sequence, parallelism is inherently constrained by that requirement.

## Producer Reliability and Deduplication

### Ambiguous publication outcomes

A publisher may not know whether SNS accepted a request if the network connection fails after the request was transmitted.

Retrying is necessary for reliability, but the retry must preserve the original event identity.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant SNS as SNS FIFO

    P->>SNS: Publish event_id=evt-1001
    SNS-->>P: Publication accepted
    Note over P: Response lost
    P->>SNS: Retry event_id=evt-1001
    SNS-->>P: Duplicate recognized
```

### Recommended producer design

- Generate an event ID before publication.
- Persist the event ID with the business event.
- Reuse the same deduplication ID during retries.
- Use bounded retries with exponential backoff and jitter.
- Inspect API errors and distinguish transient from permanent failures.
- Record publication attempts.
- Use a transactional outbox when publication must follow a database transaction.

### Transactional outbox integration

For a backend service using PostgreSQL:

1. Persist the business operation.
2. Insert the corresponding event into an outbox table in the same transaction.
3. Commit the transaction.
4. An outbox worker publishes the event to SNS FIFO.
5. Reuse the outbox event ID as the deduplication ID.
6. Mark the event as published after successful publication.

Example table:

```sql
CREATE TABLE outbox_events (
    event_id UUID PRIMARY KEY,
    aggregate_id VARCHAR(128) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

The outbox worker must tolerate ambiguous publication outcomes. SNS deduplication helps within its bounded interval, while consumer idempotency handles duplicates beyond that boundary.

## Consumer Idempotency

### Why is consumer idempotency still necessary?

SNS FIFO deduplication is a publication-level mechanism. Consumers still need to protect business operations against repeated delivery and replay.

Consider a payment service:

1. The consumer receives a payment event.
2. The payment provider processes the charge.
3. The consumer crashes before recording completion.
4. The event is delivered again.
5. The consumer attempts the payment again.

Without idempotency, the customer may be charged twice.

### Database-backed idempotency

Use a durable processed-event table.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business update should be atomic.

PostgreSQL example:

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('11111111-1111-1111-1111-111111111111')
ON CONFLICT DO NOTHING
RETURNING event_id;

-- Apply the business update only if the insert returned a row.

COMMIT;
```

The application must inspect whether the insert returned a row before applying the business update.

For external payment APIs, use the provider's idempotency-key mechanism where available. A database transaction cannot atomically commit an external API operation.

### Idempotency key versus deduplication ID

| Identifier | Responsibility |
|---|---|
| `MessageDeduplicationId` | Suppresses duplicate SNS FIFO publications within the deduplication interval |
| Application `event_id` | Identifies the logical business event |
| SQS `MessageId` | Identifies a queue message |
| SQS `ReceiptHandle` | Identifies a specific receive operation for queue acknowledgment |
| Business transaction ID | Identifies a business operation |

These identifiers serve different purposes and should not be treated as interchangeable.

## Failure Handling and Recovery

### Consumer failure

A consumer may fail after receiving a message.

For SQS FIFO subscribers:
- The message remains invisible during the visibility timeout.
- If it is not deleted, it can become available again.
- Repeated failures may move it to a configured DLQ.
- The message group can experience blocked progress while an earlier message remains unprocessed.

This behavior protects ordering but can affect throughput.

### Poison messages

A poison message consistently fails processing because of invalid data, unsupported schema versions, or permanent business errors.

For FIFO workflows, blindly skipping a poison message can violate business ordering assumptions.

A recovery process should:
- Identify the failed event.
- Determine whether later events depend on it.
- Correct the underlying problem.
- Replay or reconcile the event.
- Preserve business sequence integrity.

### FIFO dead-letter queues

For FIFO source queues, use a FIFO dead-letter queue.

Be careful when moving messages to a DLQ: removing an earlier message from a sequence can allow later messages to proceed, potentially breaking application-level workflow assumptions.

The application may need sequence validation or explicit reconciliation.

### Replay considerations

SNS FIFO deduplication does not prevent replayed events from executing again after the deduplication interval.

A replay process should preserve:
- Original event IDs.
- Business aggregate identifiers.
- Event sequence information.
- Schema versions.
- Original occurrence timestamps.

Use application-level idempotency and replay controls.

## Monitoring and Observability

FIFO systems require monitoring of both message delivery and business processing.

### Important metrics

| Metric or signal | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Publication volume |
| `NumberOfNotificationsDelivered` | Successful subscriber delivery |
| `NumberOfNotificationsFailed` | Delivery failures |
| SQS `ApproximateNumberOfMessagesVisible` | Queue backlog |
| SQS `ApproximateNumberOfMessagesNotVisible` | In-flight messages |
| SQS `ApproximateAgeOfOldestMessage` | Age of oldest available message |
| Application duplicate count | Measures duplicate event handling |
| Application processing duration | Identifies slow consumers |
| Application sequence violations | Detects ordering assumptions being violated |

CloudWatch queue metrics are approximate and should be combined with application-level instrumentation.

### Operational alerts

Monitor:
- Increasing delivery failures.
- Subscription DLQ messages.
- SQS FIFO backlog.
- Oldest-message age.
- Consumer processing failures.
- Repeated receives of the same message.
- Duplicate event detection.
- Business sequence violations.
- Downstream dependency latency.

### Structured logging

Include identifiers such as:

```json
{
  "event_id": "evt-1001",
  "event_type": "ORDER_CONFIRMED",
  "aggregate_id": "order-5001",
  "message_group_id": "order-5001",
  "correlation_id": "corr-9001"
}
```

Avoid logging sensitive business payloads unnecessarily.

## Common FIFO and Deduplication Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming FIFO means exactly-once business processing | Deduplication is bounded and does not protect all consumer operations | Implement durable idempotency |
| Using one group ID for all events | Serializes unrelated workloads | Use entity-based group IDs |
| Using random group IDs | Breaks ordering for related events | Use stable business ordering boundaries |
| Generating a new deduplication ID on every retry | Retries are treated as new events | Reuse the original event ID |
| Relying on five-minute deduplication for permanent protection | Duplicate publications outside the interval may be accepted | Maintain durable event processing records |
| Assuming message attributes affect content-based deduplication | Content-based hashing uses the message body | Include relevant identity in the body or use explicit IDs |
| Using different serialization for retries | Body hashes may differ | Use stable serialization or explicit deduplication IDs |
| Using FIFO without an ordering requirement | Adds constraints without meaningful benefit | Prefer Standard topics when ordering is unnecessary |
| Ignoring poison messages | Failed messages can block group progress | Use controlled recovery and sequence validation |
| Replaying messages without idempotency | Repeated business effects may occur | Preserve event identity and enforce deduplication at the application layer |
| Assuming all subscribers complete in order globally | Subscriber processing is independent | Implement explicit workflow coordination where required |

## Common Interview Questions

### What is an SNS FIFO topic?

An SNS FIFO topic is a publish-subscribe topic that supports ordered message delivery within message groups and deduplication within a five-minute interval.

### What is MessageGroupId?

`MessageGroupId` identifies the logical group to which a message belongs. Messages in the same group are delivered in order.

### What is MessageDeduplicationId?

`MessageDeduplicationId` is an identifier used by SNS FIFO to recognize duplicate publications within the deduplication interval.

### What is the difference between MessageGroupId and MessageDeduplicationId?

`MessageGroupId` defines the ordering boundary. `MessageDeduplicationId` identifies duplicate publications.

They solve different problems and should not be confused.

### How long does SNS FIFO deduplication last?

SNS FIFO uses a five-minute deduplication interval.

After the interval, the same deduplication ID can be accepted as a new publication.

### What is content-based deduplication?

Content-based deduplication allows SNS to generate a deduplication identifier from the message body instead of requiring the publisher to provide one.

Message attributes are not included in the generated hash.

### Can SNS FIFO guarantee exactly-once processing?

No. FIFO deduplication does not guarantee exactly-once execution of arbitrary consumer-side operations.

Consumers must implement durable idempotency.

### Can different message groups be processed concurrently?

Yes. Different groups can progress independently, subject to service quotas, subscriber behavior, and downstream processing capacity.

### What happens when a consumer fails while processing a FIFO message?

For an SQS FIFO subscriber, the message can become visible again after its visibility timeout if it is not deleted. This can block progress for later messages in the same group until the earlier message is handled.

### Why can one message group reduce throughput?

Messages in the same group share an ordering boundary. This restricts independent parallel processing for that group.

### Can SNS FIFO publish to Standard SQS queues?

No. SNS FIFO requires compatible FIFO subscription endpoints.

### How do you prevent duplicate payments in an SNS FIFO architecture?

Use a stable application event ID, durable database-backed idempotency, and the payment provider's idempotency mechanism where supported. SNS FIFO deduplication alone is insufficient.

### What is the relationship between FIFO and the transactional outbox pattern?

The transactional outbox ensures business changes and event records are committed atomically. An outbox worker publishes those events to SNS FIFO using stable group and deduplication identifiers.

### How would you design an ordered order-processing system?

Use the order ID as the message group ID, a stable event ID as the deduplication ID, and an SNS FIFO topic with FIFO subscriber queues.

Consumers should validate event sequence where necessary, process idempotently, and use controlled recovery for poison messages.

## Key Takeaways

- SNS FIFO provides ordered delivery within message groups and deduplication within a bounded five-minute interval.
- `MessageGroupId` defines the ordering boundary, while `MessageDeduplicationId` identifies duplicate publications.
- Content-based deduplication derives identity from the message body, not message attributes.
- FIFO deduplication does not guarantee exactly-once business processing; durable consumer idempotency remains essential.
- Production FIFO architecture requires careful partitioning, poison-message recovery, sequence validation, and monitoring of downstream processing.