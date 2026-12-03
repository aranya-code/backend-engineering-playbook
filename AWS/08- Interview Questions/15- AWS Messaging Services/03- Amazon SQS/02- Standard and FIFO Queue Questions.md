# 02- Standard and FIFO Queue Questions

## Overview

Amazon Simple Queue Service (SQS) provides two queue types: Standard and FIFO (First-In, First-Out). Both support asynchronous message processing, but they differ in ordering guarantees, deduplication behavior, throughput characteristics, and application design requirements.

Choosing the correct queue type is an architectural decision. Standard queues are appropriate for high-throughput workloads where messages can be processed independently. FIFO queues are designed for workflows that require ordered processing within defined message groups and deduplication of repeated sends within a bounded interval.

This document covers the differences, internal behavior, implementation patterns, production trade-offs, and common interview questions surrounding Standard and FIFO queues.

## Standard Queues

### What is an SQS Standard queue?

A Standard queue is the default SQS queue type. It provides high throughput, at-least-once message delivery, and best-effort ordering.

Messages can be processed concurrently by multiple consumers.

**Characteristics:**

- High and automatically scalable throughput.
- At-least-once delivery.
- Best-effort ordering.
- Duplicate messages are possible.
- No message groups.
- No FIFO deduplication mechanism.

### How does a Standard queue work?

A producer sends messages to the queue. Multiple consumers retrieve messages independently.

```mermaid
flowchart TD
    P[Producer] --> Q[Standard SQS Queue]
    Q --> C1[Consumer 1]
    Q --> C2[Consumer 2]
    Q --> C3[Consumer 3]
    C1 --> DB[(Database)]
    C2 --> DB
    C3 --> DB
```

Consumers can process messages concurrently, which makes Standard queues suitable for independent background jobs.

SQS distributes messages across consumers, but it does not guarantee that messages will be received or completed in publication order.

### Why does a Standard queue provide at-least-once delivery?

SQS is designed to provide reliable message delivery in distributed environments.

A message can be stored and delivered again when the service cannot establish that a previous delivery was successfully completed.

For example:

1. Consumer A receives a message.
2. Consumer A processes the business operation.
3. Consumer A crashes before deleting the message.
4. The visibility timeout expires.
5. Consumer B receives the same message.
6. The business operation may execute again unless it is idempotent.

This behavior is expected in an at-least-once delivery system.

**Production recommendation:** Consumers must tolerate duplicate messages. Use stable event IDs and durable idempotency records.

### Does a Standard queue guarantee message ordering?

No. Standard queues provide best-effort ordering.

Messages can be delivered in a different order from publication, particularly when multiple consumers process messages concurrently.

Example:

```text
Published:
    Event A
    Event B
    Event C

Possible processing completion:
    Event B
    Event A
    Event C
```

The application should not rely on Standard queue ordering for business consistency.

If ordering matters, use FIFO queues or implement an explicit ordering mechanism at the application level.

### When should you use Standard queues?

Use Standard queues when:

- Messages are independent.
- High throughput is important.
- Duplicate processing can be handled through idempotency.
- Strict ordering is unnecessary.
- Consumers can process messages concurrently.

Typical use cases:

| Use case | Why Standard queues fit |
|---|---|
| Email delivery | Independent notifications |
| Image processing | Files can be processed independently |
| Report generation | Jobs do not require strict ordering |
| Background API calls | Requests can be processed asynchronously |
| Analytics ingestion | Events can be processed independently |
| Document processing | Independent documents can be processed concurrently |

### What are the limitations of Standard queues?

- No strict ordering guarantee.
- Duplicate delivery is possible.
- No message-group mechanism.
- Consumers must implement idempotency.
- Application workflows requiring sequential transitions need additional coordination.

## FIFO Queues

### What is an SQS FIFO queue?

A FIFO queue preserves message ordering within a message group and supports message deduplication.

FIFO queues are appropriate when business operations must be processed sequentially within a defined entity or workflow.

**Characteristics:**

- FIFO ordering within message groups.
- Deduplication within a five-minute interval.
- Message groups for independent ordering boundaries.
- Support for high-throughput FIFO configurations.
- Consumer-side idempotency is still necessary.

### How does FIFO ordering work?

FIFO queues use `MessageGroupId` to define ordering boundaries.

Messages with the same group ID are processed in order. Different groups can be processed independently.

Example:

```text
MessageGroupId = order-1001

1. OrderCreated
2. PaymentCompleted
3. OrderShipped

MessageGroupId = order-1002

1. OrderCreated
2. PaymentCompleted
```

The messages for `order-1001` preserve their order independently of messages for `order-1002`.

```mermaid
flowchart TD
    P[Producer] --> Q[FIFO Queue]
    Q --> G1[Message Group: order-1001]
    Q --> G2[Message Group: order-1002]
    G1 --> C1[Consumer Processing Group 1]
    G2 --> C2[Consumer Processing Group 2]
```

**Important:** FIFO does not mean global ordering across all messages. Ordering is scoped to each message group.

### What is MessageGroupId?

`MessageGroupId` identifies the ordering group to which a message belongs.

SQS ensures that messages within the same group are processed in order.

Example:

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=payload,
    MessageGroupId=f"order-{order_id}",
)
```

For an order-processing system, using the order ID is usually appropriate.

Other examples:

| Business domain | MessageGroupId |
|---|---|
| Orders | `order-1001` |
| Customer accounts | `account-2001` |
| Inventory | `product-5001` |
| Bank transactions | `account-3001` |
| Shipment workflows | `shipment-7001` |

**Production consideration:** Choose a group identifier based on the business consistency boundary.

A single constant group ID serializes all messages and can severely limit parallelism.

### Can different FIFO message groups be processed concurrently?

Yes.

Messages in different message groups can be processed independently.

For example:

```text
Group A:
    Message 1
    Message 2
    Message 3

Group B:
    Message 4
    Message 5

Group C:
    Message 6
    Message 7
```

The queue preserves ordering within each group while allowing independent groups to make progress concurrently.

**Senior-level consideration:** Throughput depends partly on the number and distribution of active message groups. A hot group can become a bottleneck even when the queue has substantial overall capacity.

### What happens if a message in a FIFO group fails?

A failed message can block the progress of subsequent messages in the same group.

Example:

```text
Group: order-1001

Message 1: OrderCreated
Message 2: PaymentCompleted
Message 3: OrderShipped
```

If `OrderCreated` repeatedly fails, later messages in that group cannot safely progress as though the first event had succeeded.

The consumer should:

- Investigate the failure.
- Allow appropriate retries.
- Use a visibility timeout aligned with processing duration.
- Move repeatedly failing messages to a DLQ according to the redrive policy.
- Validate business sequence before recovery.

**Important:** Moving a failed message to a DLQ can allow later messages to progress, but it may create a business sequence gap. Redrive and recovery must account for this.

### When should you use FIFO queues?

Use FIFO queues when:

- Order matters within a business entity.
- Sequential state transitions must be preserved.
- Duplicate sends need bounded deduplication.
- Independent entities can be processed in parallel.

Typical use cases:

- Financial transaction workflows.
- Account balance updates.
- Order lifecycle processing.
- Inventory state changes.
- Sequential customer operations.

## Standard vs FIFO: Detailed Comparison

### What are the main differences between Standard and FIFO queues?

| Feature | Standard | FIFO |
|---|---|---|
| Ordering | Best-effort | Within message groups |
| Delivery semantics | At-least-once | FIFO processing with deduplication support |
| Duplicate delivery | Possible | Consumer-level duplicates still possible |
| Send deduplication | Not supported | Five-minute deduplication interval |
| Message groups | Not supported | Supported |
| Throughput | High and automatically scalable | Depends on FIFO throughput mode and message-group distribution |
| Parallel processing | Across available messages | Across independent message groups |
| Queue naming | Standard queue name | Must end with `.fifo` |
| Typical workload | Independent background tasks | Ordered business workflows |

### Which queue type should you choose for an order-processing system?

It depends on the ordering requirement.

If orders are independent and events can be processed concurrently, Standard queues may be sufficient.

If each order must follow a strict sequence, use FIFO queues with the order ID as `MessageGroupId`.

Example:

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=event_payload,
    MessageGroupId=f"order-{order_id}",
    MessageDeduplicationId=event_id,
)
```

The choice should be based on business consistency, not simply the fact that the application processes orders.

### Can Standard queues provide ordering through application logic?

Yes, but application-level ordering requires additional coordination.

Possible mechanisms include:

- Database sequence numbers.
- Optimistic locking.
- Per-entity locks.
- Partitioned processing.
- Application-level event sequencing.

However, these mechanisms introduce complexity.

If SQS FIFO directly satisfies the ordering requirement, it is usually simpler to use FIFO.

### Can FIFO queues achieve high throughput?

Yes.

FIFO queues support high-throughput configurations. Their effective throughput depends on the configured throughput mode, partitioning, message-group distribution, and service quotas.

Important considerations:

- Use multiple independent message groups.
- Avoid a single hot message group.
- Keep message sizes reasonable.
- Batch sends and receives where appropriate.
- Monitor throttling and processing latency.

**Common mistake:** Assuming that FIFO always means low throughput. FIFO supports high-throughput workloads, but ordering boundaries still influence parallelism.

## Message Deduplication

### How does FIFO deduplication work?

FIFO queues support deduplication to prevent duplicate sends within a five-minute interval.

Two mechanisms are available:

1. Content-based deduplication.
2. Explicit `MessageDeduplicationId`.

### What is explicit message deduplication?

The producer supplies a unique identifier for the logical message.

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=payload,
    MessageGroupId="order-1001",
    MessageDeduplicationId="evt-12345",
)
```

If the same deduplication ID is used again within the deduplication interval, SQS suppresses the duplicate send.

Use stable event IDs rather than generating a new ID for every retry.

### What is content-based deduplication?

Content-based deduplication generates the deduplication identifier using a hash of the message body.

Message attributes are not included in the generated hash.

Example queue creation:

```bash
aws sqs create-queue \
  --queue-name orders.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true
```

Use it when identical message bodies represent the same logical publication.

Use explicit deduplication IDs when business event identity should be controlled independently of payload content.

### Does FIFO deduplication guarantee exactly-once processing?

No.

Deduplication reduces duplicate sends within the five-minute interval. It does not guarantee exactly-once business processing.

A consumer can:

1. Receive a message.
2. Commit a database transaction.
3. Crash before deleting the message.
4. Receive the message again after visibility timeout expiration.

The business operation can execute again unless it is idempotent.

**Production recommendation:** Use durable consumer-side idempotency even with FIFO queues.

## Advanced FIFO Behavior

### What is a hot message group?

A hot message group is a group that receives a disproportionately large volume of messages.

Because FIFO preserves order within a group, messages in that group cannot be processed with arbitrary parallelism.

Example:

```text
Group A: 100,000 messages
Group B: 100 messages
Group C: 100 messages
```

Group A may become a bottleneck even if the other groups are mostly idle.

Solutions:

- Review whether the grouping key is too broad.
- Use a higher-cardinality business identifier where valid.
- Separate unrelated ordering domains.
- Reduce unnecessary sequential operations.
- Measure group-level workload distribution.

Do not split a business entity across multiple groups unless the application can safely handle the resulting loss of ordering.

### Can a FIFO queue guarantee global ordering?

No.

FIFO ordering is scoped to message groups.

If the entire application requires one global sequence, all messages would need to share one message group.

This serializes processing and limits parallelism.

Before implementing global ordering, determine whether the requirement is actually:

- Per-order ordering.
- Per-account ordering.
- Per-customer ordering.
- Per-aggregate ordering.
- Global ordering.

Most backend systems need ordering within a business entity rather than across the entire application.

### How does visibility timeout affect FIFO queues?

Visibility timeout controls how long a received message remains invisible.

For FIFO queues, an in-flight message affects progress within its message group.

If a consumer fails, the message can become visible again after the visibility timeout.

A suitable timeout should account for:

- Processing duration.
- Database operations.
- External API calls.
- Retry behavior.
- Worker shutdown.

Use `ChangeMessageVisibility` for long-running work when necessary.

Do not assume that FIFO ordering removes the need to configure visibility timeout correctly.

### What happens when a FIFO message is moved to a DLQ?

The message is moved after the configured `maxReceiveCount` is exceeded.

This can unblock later messages in the same group, but it also means the original sequence has a missing event from the source queue.

For example:

```text
Original sequence:
    OrderCreated
    PaymentCompleted
    OrderShipped

After OrderCreated moves to DLQ:
    PaymentCompleted
    OrderShipped
```

The remaining events may be invalid without the missing event.

**Production recommendation:**

- Understand the business impact of skipping a failed event.
- Preserve original event IDs and sequence numbers.
- Avoid blindly redriving messages.
- Reconcile aggregate state before replay.
- Consider whether the workflow requires blocking the entire entity until recovery.

## Queue Configuration and Implementation

### How do you create a Standard queue?

```bash
aws sqs create-queue \
  --queue-name orders-queue \
  --region ap-south-1
```

### How do you create a FIFO queue?

```bash
aws sqs create-queue \
  --queue-name orders.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=false \
  --region ap-south-1
```

FIFO queue names must end with `.fifo`.

### How do you configure a FIFO queue with content-based deduplication?

```bash
aws sqs create-queue \
  --queue-name orders.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true \
  --region ap-south-1
```

### How do you publish to a Standard queue using Boto3?

```python
import json
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

def publish_order_event(queue_url: str, event: dict) -> str:
    response = sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(event),
    )

    return response["MessageId"]
```

### How do you publish to a FIFO queue using Boto3?

```python
import json
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

def publish_order_event(
    queue_url: str,
    event: dict,
    order_id: str,
) -> str:
    response = sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(event),
        MessageGroupId=f"order-{order_id}",
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

The event ID should remain stable across publication retries.

### How do you inspect queue attributes?

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All
```

Important attributes include:

- `FifoQueue`
- `ContentBasedDeduplication`
- `VisibilityTimeout`
- `MessageRetentionPeriod`
- `RedrivePolicy`
- `ReceiveMessageWaitTimeSeconds`

## Architecture Scenarios

### Scenario: An application processes millions of independent image-processing jobs. Which queue type should you choose?

**Expected answer:**

A Standard queue is generally appropriate.

Each image can be processed independently, so strict ordering is unnecessary.

Use multiple consumers with bounded concurrency and scale based on queue backlog and processing latency.

Store large image files in S3 and publish object references through SQS rather than sending image contents in messages.

### Scenario: A banking application processes account transactions. Which queue type should you choose?

**Expected answer:**

FIFO is a strong candidate when transactions for the same account must be processed sequentially.

Use the account identifier as `MessageGroupId`.

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=transaction_payload,
    MessageGroupId=f"account-{account_id}",
    MessageDeduplicationId=transaction_id,
)
```

The application should still validate account versions, balances, and transaction state in the database.

FIFO ordering does not replace database consistency controls.

### Scenario: A single FIFO message group is receiving most of the traffic. How would you improve throughput?

**Expected answer:**

First determine whether the grouping key is too broad.

If independent entities are sharing one group, use a more granular business identifier.

If all messages genuinely belong to one ordered entity, parallel processing may violate the business requirement.

Optimize processing duration and remove unnecessary sequential operations instead.

### Scenario: Two consumers receive messages from a Standard queue in a different order. Is this an SQS failure?

**Expected answer:**

No. Standard queues provide best-effort ordering.

If strict ordering is required, use FIFO queues with appropriate message groups.

### Scenario: A FIFO consumer processes the same business event twice. Why?

**Expected answer:**

FIFO deduplication applies to message sends within a bounded interval. It does not prevent every duplicate-processing scenario.

A consumer can complete a business transaction and crash before deleting the message.

Use a durable idempotency record and an atomic business transaction.

### Scenario: You need independent processing across thousands of customers, but ordering within each customer is mandatory. What design would you choose?

**Expected answer:**

Use a FIFO queue with customer ID as `MessageGroupId`.

This preserves per-customer ordering while allowing independent customer groups to make progress concurrently.

Monitor message-group distribution to detect hot groups.

## Common Interview Traps

| Incorrect assumption | Correct understanding |
|---|---|
| FIFO guarantees global ordering | Ordering is scoped to message groups |
| Standard queues guarantee strict ordering | Standard queues provide best-effort ordering |
| FIFO guarantees exactly-once business processing | Consumer idempotency is still required |
| Deduplication IDs are remembered forever | The deduplication interval is five minutes |
| Content-based deduplication includes attributes | It hashes the message body |
| One message group increases parallelism | One group creates an ordering boundary |
| FIFO always has lower throughput | High-throughput FIFO configurations are supported |
| A DLQ preserves the original workflow sequence automatically | Moving a failed message can create a sequence gap |
| Standard queues are unsuitable for all financial systems | They can be used when application-level consistency and ordering are handled separately |
| Message group IDs are arbitrary metadata | They define the FIFO ordering and concurrency boundary |

## Key Takeaways

- Standard queues provide high-throughput asynchronous processing with at-least-once delivery and best-effort ordering.
- FIFO queues preserve ordering within message groups and support deduplication within a five-minute interval.
- MessageGroupId should reflect the business consistency boundary, such as an order, account, or customer.
- FIFO deduplication does not guarantee exactly-once business processing; durable consumer idempotency remains essential.
- Queue selection should balance ordering requirements, throughput, failure recovery, and operational complexity.