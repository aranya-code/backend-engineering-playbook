# 06- Idempotent Subscribers and Dead Letter Queues

## Overview

Amazon SNS provides asynchronous message distribution through a publish/subscribe model. A published message can be delivered to multiple subscribers, but successful publication does not guarantee that every subscriber will process the event successfully.

Distributed messaging systems must account for:
- Duplicate message delivery.
- Temporary subscriber failures.
- Network interruptions.
- Consumer crashes.
- Invalid or unsupported messages.
- Downstream database and API failures.
- Messages that repeatedly fail processing.

Two important reliability mechanisms address these concerns:

- **Idempotent subscribers** prevent duplicate message deliveries from producing duplicate business effects.
- **Dead Letter Queues (DLQs)** isolate messages that cannot be delivered or processed successfully so they can be investigated and recovered.

These mechanisms solve different problems. Idempotency protects business operations against repeated execution, while DLQs provide a failure-isolation and recovery mechanism.

A production SNS architecture should implement both where appropriate, especially when SNS distributes events to SQS queues or other independently deployed services.

## Understanding Duplicate Message Delivery

SNS Standard topics provide at-least-once message delivery semantics for supported subscription protocols. A notification may be delivered more than once.

Duplicate delivery can occur because of:
- Internal service retries.
- Network interruptions.
- Subscriber timeouts.
- Ambiguous acknowledgment outcomes.
- Consumer failures after performing a business operation but before acknowledging the message.

Consider an order-processing workflow:

1. The order service publishes `order.confirmed`.
2. SNS delivers the event to an SQS subscription.
3. The payment consumer receives the message.
4. The consumer charges the customer.
5. The consumer crashes before deleting the SQS message.
6. The message becomes visible again after the visibility timeout.
7. Another consumer receives the same event and attempts to charge the customer again.

Without idempotency, the customer may be charged twice.

### Duplicate delivery flow

```mermaid
sequenceDiagram
    participant P as Publisher
    participant SNS as SNS Topic
    participant SQS as SQS Queue
    participant C as Consumer
    participant DB as Database

    P->>SNS: Publish order.confirmed
    SNS->>SQS: Deliver notification
    SQS->>C: Receive message
    C->>DB: Apply business operation
    DB-->>C: Commit successful
    Note over C: Consumer crashes before DeleteMessage
    SQS-->>SQS: Visibility timeout expires
    SQS->>C: Redeliver same message
    C->>DB: Check event_id
    DB-->>C: Already processed
    C->>SQS: DeleteMessage
```

The consumer must distinguish between receiving a message and successfully applying its business effect.

## Idempotent Subscriber Design

### What is idempotency?

An operation is idempotent when executing it multiple times with the same logical input produces the same final business result as executing it once.

For example, setting an order status to `confirmed` is naturally idempotent when the operation does not trigger additional side effects.

However, incrementing an account balance or charging a payment method is not naturally idempotent.

| Operation | Naturally idempotent? | Reason |
|---|---|---|
| Set order status to `confirmed` | Usually yes | Repeating the assignment produces the same state |
| Insert a payment record | No | Repeated inserts can create duplicate records |
| Increment account balance | No | Each execution changes the balance |
| Send an email | No | Repeated execution sends multiple emails |
| Mark a document as processed | Depends | Additional processing may create duplicate artifacts |
| Update a record using a deterministic value | Usually yes | Repeated updates can produce the same state |

Idempotency is particularly important when a consumer performs non-idempotent business operations.

### Why event IDs matter

Every event should contain a stable, unique identifier.

```json
{
  "event_id": "8d7f1a2c-9c2d-4e10-8a3d-1a9d8b2f1001",
  "event_type": "payment.requested",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "producer": "order-service",
  "data": {
    "order_id": "order-1042",
    "amount": "1499.00",
    "currency": "INR"
  }
}
```

The event ID identifies the logical event, not an individual delivery attempt.

A producer must reuse the same event ID when retrying publication of the same logical event. Generating a new event ID for every retry defeats consumer-side deduplication.

SNS also provides a message ID, but an application-level event ID is preferable for business idempotency because it remains part of the event contract and can be preserved across republishing and replay workflows.

## Database-Based Idempotency

A common production approach uses a database table to record successfully processed event IDs.

The consumer checks this table before applying the business operation.

### Idempotency table

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type VARCHAR(150) NOT NULL,
    consumer_name VARCHAR(150) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The primary key prevents the same event from being recorded more than once for the same consumer when the table is designed with the appropriate uniqueness constraint.

For independent consumers, use a composite key:

```sql
CREATE TABLE processed_events (
    event_id UUID NOT NULL,
    consumer_name VARCHAR(150) NOT NULL,
    event_type VARCHAR(150) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY (event_id, consumer_name)
);
```

This allows multiple logical consumers to process the same event independently.

### Atomic idempotency and business processing

The idempotency record and business update must be committed in the same database transaction.

Otherwise, failures can create inconsistent states.

For example:

- If the idempotency record is committed before the business operation, a crash may permanently mark an unprocessed event as processed.
- If the business operation is committed before the idempotency record, a crash may cause the business operation to execute again.

Use a single database transaction whenever both operations belong to the same database.

### Python implementation with SQLAlchemy

```python
from sqlalchemy import text
from sqlalchemy.orm import Session


def process_payment_event(
    session: Session,
    event_id: str,
    order_id: str,
    amount: str,
    currency: str,
) -> bool:
    with session.begin():
        result = session.execute(
            text("""
                INSERT INTO processed_events (
                    event_id,
                    event_type,
                    consumer_name
                )
                VALUES (
                    :event_id,
                    'payment.requested',
                    'payment-consumer'
                )
                ON CONFLICT (event_id, consumer_name)
                DO NOTHING
                RETURNING event_id
            """),
            {"event_id": event_id},
        )

        inserted_event_id = result.scalar_one_or_none()

        if inserted_event_id is None:
            return False

        session.execute(
            text("""
                INSERT INTO payments (
                    order_id,
                    amount,
                    currency,
                    status
                )
                VALUES (
                    :order_id,
                    :amount,
                    :currency,
                    'initiated'
                )
            """),
            {
                "order_id": order_id,
                "amount": amount,
                "currency": currency,
            },
        )

    return True
```

The function returns:
- `True` when the event is newly processed.
- `False` when the event has already been processed.

The unique constraint and `INSERT ... ON CONFLICT` provide concurrency-safe duplicate detection.

The example assumes the payment operation is represented by a database insert. A real payment gateway call requires additional protection because an external API request cannot participate in the PostgreSQL transaction.

### Important transaction considerations

- Do not commit the idempotency record separately from the business update.
- Keep the transaction duration short.
- Ensure the database constraint enforces uniqueness.
- Handle database connection failures as processing failures.
- Do not acknowledge the SQS message before the transaction commits.
- Retain idempotency records for the required duplicate and replay protection period.

## Idempotency for External Side Effects

Database transactions cannot atomically coordinate with external systems such as:
- Payment gateways.
- Email providers.
- Third-party REST APIs.
- Other microservices.
- External document-processing systems.

Consider this sequence:

1. Consumer receives a payment event.
2. Consumer sends a charge request to a payment gateway.
3. Gateway successfully charges the customer.
4. Consumer crashes before recording the result.
5. SQS redelivers the event.
6. Consumer sends another charge request.

A database idempotency table alone cannot prevent this duplicate external side effect.

### Use downstream idempotency keys

If the external API supports idempotency keys, pass the stable event ID or a stable business-operation ID.

```python
import requests


def charge_payment(
    payment_gateway_url: str,
    event_id: str,
    amount: str,
    currency: str,
) -> dict:
    response = requests.post(
        f"{payment_gateway_url}/charges",
        json={
            "amount": amount,
            "currency": currency,
        },
        headers={
            "Idempotency-Key": event_id,
        },
        timeout=(3.05, 15),
    )

    response.raise_for_status()
    return response.json()
```

The downstream provider must actually implement and honor the idempotency-key contract. Sending a header alone does not create idempotency.

### Recommended processing workflow

```mermaid
flowchart TD
    A[Receive SQS Message] --> B[Validate Event]
    B --> C[Check Local Processing State]
    C --> D{Already Completed?}
    D -->|Yes| E[Delete SQS Message]
    D -->|No| F[Call External API with Idempotency Key]
    F --> G{External Operation Successful?}
    G -->|No| H[Retry or Fail Message]
    G -->|Yes| I[Persist Business Result]
    I --> J[Mark Event Processed]
    J --> K[Delete SQS Message]
```

For more complex workflows, use a durable state machine or an outbox/inbox architecture.

### Inbox pattern

The inbox pattern records incoming events before processing them.

It provides:
- Durable receipt tracking.
- Duplicate detection.
- Processing state management.
- Recovery after consumer crashes.
- Separation between message receipt and business execution.

A possible state model:

| State | Meaning |
|---|---|
| `RECEIVED` | Event has been durably recorded |
| `PROCESSING` | A worker has claimed the event |
| `COMPLETED` | Business processing succeeded |
| `RETRYABLE_FAILED` | Processing failed and can be retried |
| `PERMANENTLY_FAILED` | Processing requires investigation or intervention |

An inbox is useful when processing takes a long time or involves multiple external operations. It introduces additional state-management complexity and requires careful handling of concurrent workers, leases, and recovery.

## Idempotency with Redis

Redis can be used for short-lived duplicate detection or as part of a distributed coordination mechanism.

A simple pattern uses `SET NX`:

```python
import redis


redis_client = redis.Redis.from_url(
    "redis://localhost:6379/0",
    decode_responses=True,
)


def claim_event(event_id: str, ttl_seconds: int = 86400) -> bool:
    result = redis_client.set(
        f"processed-event:{event_id}",
        "processing",
        nx=True,
        ex=ttl_seconds,
    )

    return result is True
```

`NX` ensures that only one caller can create the key while it does not exist.

However, this example is only a claim mechanism. It does not provide a complete idempotent processing workflow.

Potential failure:

1. Consumer claims the Redis key.
2. Consumer crashes before completing the business operation.
3. The key remains present.
4. A retry sees the key and incorrectly treats the event as already processed.

A production Redis design needs explicit processing states, ownership, lease expiration, recovery, and completion handling.

| Approach | Advantages | Limitations |
|---|---|---|
| PostgreSQL unique constraint | Durable and transactional with business updates | Adds database writes and storage |
| Redis `SET NX` | Low-latency duplicate detection | Requires careful recovery and persistence design |
| Downstream idempotency key | Protects external business operations | Depends on provider support and retention semantics |
| Inbox table | Supports durable processing workflows | More state and operational complexity |

For critical business operations, database-enforced idempotency is generally a stronger foundation than relying exclusively on Redis.

## Understanding SNS Dead Letter Queues

An SNS subscription DLQ captures messages that SNS cannot successfully deliver to a configured subscription endpoint after exhausting its delivery attempts.

It is different from an SQS consumer DLQ.

SNS delivery failures and consumer processing failures occur at different stages of the messaging pipeline.

### SNS subscription DLQ

Used when SNS cannot deliver a notification to its subscriber.

Examples:
- An HTTP/S endpoint remains unavailable.
- SNS cannot invoke a Lambda subscription successfully.
- Delivery attempts fail because of endpoint or permission problems.

The subscription redrive policy specifies the SQS dead-letter queue that receives undeliverable notifications for supported subscription protocols.

### SQS consumer DLQ

Used when a message has already reached an SQS queue but repeatedly fails consumer processing.

Examples:
- Invalid event schema.
- Unsupported event version.
- Database processing failure.
- Repeated downstream API errors.
- Poison messages that consistently crash consumers.

SQS moves messages to the configured DLQ after the receive count exceeds the configured `maxReceiveCount` threshold.

### SNS DLQ versus SQS DLQ

| Feature | SNS Subscription DLQ | SQS Consumer DLQ |
|---|---|---|
| Failure boundary | SNS-to-subscriber delivery | Subscriber-to-business processing |
| Managed by | SNS subscription redrive policy | SQS queue redrive policy |
| Typical failure | Endpoint delivery failure | Consumer processing failure |
| Destination | SQS queue | SQS queue |
| Retry mechanism | SNS delivery policy, where supported | SQS visibility timeout and redelivery |
| Recovery | Investigate and redrive or republish | Investigate and redrive messages |

Both mechanisms may be necessary in the same architecture.

## Complete Failure-Isolation Architecture

For critical asynchronous workloads, SNS with SQS subscriptions provides independent buffering for each consumer.

```mermaid
flowchart TD
    P[Publisher Service] --> T[SNS Topic]

    T --> Q1[SQS Payment Queue]
    T --> Q2[SQS Notification Queue]

    T -. Delivery Failure .-> SD1[SNS Subscription DLQ]

    Q1 --> C1[Payment Consumer]
    Q2 --> C2[Notification Consumer]

    Q1 -. Processing Failure .-> D1[Payment Consumer DLQ]
    Q2 -. Processing Failure .-> D2[Notification Consumer DLQ]

    C1 --> DB[(Payment Database)]
    C2 --> API[Email Provider]
```

This architecture separates:
- Event publication.
- SNS endpoint delivery.
- Consumer processing.
- Business-side effects.
- Failure recovery.

Each logical consumer has an independent queue and DLQ. A failure in one consumer does not prevent other subscribers from processing their messages.

## Configuring an SNS Subscription DLQ

The SNS subscription redrive policy identifies the SQS queue used for failed notification delivery.

### Terraform example

```hcl
resource "aws_sqs_queue" "sns_delivery_dlq" {
  name                      = "orders-sns-delivery-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue_policy" "sns_delivery_dlq_policy" {
  queue_url = aws_sqs_queue.sns_delivery_dlq.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Sid    = "AllowSNSDelivery"
        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action = [
          "sqs:SendMessage"
        ]

        Resource = aws_sqs_queue.sns_delivery_dlq.arn

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.orders.arn
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "orders_subscription" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders_queue.arn

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_delivery_dlq.arn
  })
}
```

The example assumes that `aws_sns_topic.orders` and `aws_sqs_queue.orders_queue` are defined elsewhere.

Production considerations:
- The DLQ must be in the same AWS account and Region as required by the SNS subscription DLQ configuration.
- The DLQ queue policy must allow SNS to send messages.
- Restrict access using the source topic ARN.
- Configure encryption and retention according to operational requirements.
- Ensure operators and recovery tooling have appropriate permissions.
- Validate the subscription's redrive configuration after deployment.

SNS subscription DLQs are supported only for applicable subscription protocols. Verify the current protocol-specific requirements before relying on them.

## Configuring an SQS Consumer DLQ

For an SNS-to-SQS architecture, configure a separate DLQ for each consumer queue.

### Terraform example

```hcl
resource "aws_sqs_queue" "orders_consumer_dlq" {
  name                      = "orders-consumer-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "orders_queue" {
  name                       = "orders-queue"
  visibility_timeout_seconds = 120
  message_retention_seconds  = 345600
  sqs_managed_sse_enabled    = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_consumer_dlq.arn
    maxReceiveCount     = 5
  })
}
```

`maxReceiveCount` controls how many receives are allowed before SQS moves the message to the DLQ. Configure it according to the workload's processing characteristics rather than choosing an arbitrary high value.

The visibility timeout should exceed the expected processing duration with sufficient operational margin. For long-running work, extend visibility using `ChangeMessageVisibility` where appropriate.

### Allow SNS to publish to the SQS subscription queue

The subscription queue also needs a queue policy allowing the SNS topic to send messages.

```hcl
resource "aws_sqs_queue_policy" "orders_queue_policy" {
  queue_url = aws_sqs_queue.orders_queue.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Sid    = "AllowOrdersTopic"
        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action = [
          "sqs:SendMessage"
        ]

        Resource = aws_sqs_queue.orders_queue.arn

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.orders.arn
          }
        }
      }
    ]
  })
}
```

This policy restricts message delivery to the intended SNS topic.

## Choosing maxReceiveCount and Visibility Timeout

These settings determine how messages are retried and when they are moved to the DLQ.

### maxReceiveCount

A low value moves messages to the DLQ quickly. This is useful for identifying poison messages but may prematurely isolate messages affected by temporary failures.

A high value allows more retries but can increase processing delays and repeatedly consume resources.

| Workload | Consideration |
|---|---|
| Short database operations | Small retry count may be sufficient |
| Intermittent downstream API failures | Allow enough attempts for transient recovery |
| Long-running document processing | Account for processing duration and visibility extensions |
| Strictly ordered workflows | Consider the effect of failed messages on subsequent processing |
| Permanently invalid events | Avoid unnecessary repeated processing |

### Visibility timeout

When a consumer receives an SQS message, the message becomes temporarily invisible to other consumers.

If the consumer does not delete the message before the visibility timeout expires, SQS can make it available again.

Configure the timeout based on:
- Expected processing duration.
- Database transaction time.
- External API latency.
- Retry behavior within the consumer.
- Shutdown and deployment behavior.

Do not use an excessively long timeout as a substitute for proper consumer reliability. It can delay recovery after worker crashes.

## Handling Messages from a DLQ

A DLQ is a failure-isolation mechanism, not a permanent storage strategy.

Messages in a DLQ should be:
1. Detected.
2. Investigated.
3. Classified.
4. Corrected or intentionally discarded.
5. Replayed when safe.

### Failure classification

| Failure type | Example | Recommended action |
|---|---|---|
| Transient infrastructure failure | Temporary database outage | Retry after service recovery |
| External dependency failure | Payment API unavailable | Retry with controlled backoff |
| Invalid schema | Missing required field | Correct producer or quarantine |
| Unsupported version | Consumer cannot process new contract | Deploy compatible consumer |
| Business validation failure | Invalid order state | Investigate and resolve business inconsistency |
| Poison message | Repeated deterministic exception | Isolate and fix processing logic |

Do not blindly replay every DLQ message. Replaying an invalid event without correcting its cause simply recreates the failure.

### Inspecting an SQS DLQ

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    RedrivePolicy
```

Receive a small number of messages for investigation:

```bash
aws sqs receive-message \
  --queue-url "$DLQ_URL" \
  --max-number-of-messages 5 \
  --visibility-timeout 60 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All
```

Receiving a message makes it temporarily invisible. If it is not deleted, it becomes available again after the visibility timeout.

Avoid exposing sensitive message contents in terminal logs or shared operational records.

### Redriving messages

SQS supports moving messages from a DLQ back to a source queue using the `StartMessageMoveTask` API.

Example:

```bash
aws sqs start-message-move-task \
  --source-arn "$DLQ_ARN"
```

The operation is asynchronous. Inspect its progress using:

```bash
aws sqs list-message-move-tasks \
  --source-arn "$DLQ_ARN"
```

Redrive controls should be used deliberately.

Before redriving:
- Identify the root cause.
- Confirm the target consumer is ready.
- Verify schema compatibility.
- Ensure downstream systems can handle the replay volume.
- Confirm idempotency protection is active.
- Use a controlled replay rate where appropriate.

A successful redrive does not guarantee successful business processing.

### Retention considerations

SQS message retention is limited to a maximum of 14 days.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ, and expiration is based on that original timestamp. The DLQ age metric reflects time since arrival in the DLQ, so it does not by itself indicate the remaining retention period.

For FIFO queues, the enqueue timestamp resets when a message moves to the DLQ.

For long-term audit or replay requirements, persist the required event data in a separate durable storage system rather than treating an SQS DLQ as an archival solution.

## Monitoring Idempotency and DLQs

A production messaging system should make duplicate processing, delivery failures, and DLQ growth observable.

### Important SNS metrics

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages published to the topic |
| `NumberOfNotificationsDelivered` | Successful notification deliveries |
| `NumberOfNotificationsFailed` | Failed notification deliveries |

### Important SQS metrics

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |
| `ApproximateNumberOfMessagesVisible` on DLQ | Approximate DLQ backlog |

SQS metrics are approximate and should be interpreted with application-level telemetry.

### Application metrics

Track:
- `event_duplicate_detected_total`
- `event_processing_success_total`
- `event_processing_failure_total`
- `event_processing_duration_seconds`
- `event_idempotency_conflict_total`
- `event_external_api_retry_total`
- `event_dlq_replay_total`

Use dimensions such as:
- Consumer name.
- Event type.
- Schema version.
- Failure category.

Avoid using unique event IDs as metric dimensions because high-cardinality metrics can increase monitoring costs and reduce usability.

### Alerting recommendations

| Condition | Operational response |
|---|---|
| DLQ message count greater than zero | Investigate newly failed messages |
| DLQ depth increasing continuously | Identify systemic processing or delivery failures |
| Oldest message age increasing | Investigate consumer lag or dependency problems |
| Duplicate detection rate increases sharply | Investigate publisher retries or delivery behavior |
| Processing failure rate increases | Inspect application and dependency errors |
| Queue backlog grows faster than consumers process it | Scale consumers or resolve downstream bottlenecks |

A nonzero DLQ count can be a useful alert for critical workflows. For high-volume systems, use thresholds, rate-of-change alerts, and severity based on business impact.

## Security Considerations

DLQs often contain messages that failed because of invalid input, unexpected payloads, or downstream processing problems. They should be treated as sensitive operational data.

Apply the following controls:

- Enable server-side encryption for DLQ queues.
- Restrict `ReceiveMessage`, `DeleteMessage`, and redrive permissions.
- Limit access to operational roles.
- Use least-privilege IAM policies.
- Restrict SNS delivery using source ARN conditions.
- Avoid exposing message bodies in logs.
- Apply appropriate retention periods.
- Audit administrative and recovery operations.
- Protect replay tooling from unauthorized or accidental execution.

If customer or payment data is included in messages, DLQs may contain the same sensitive information. Apply the same data-protection requirements to source queues and DLQs.

## Operational Best Practices

### Consumer implementation

- Validate event structure before processing.
- Use a stable event ID for duplicate detection.
- Enforce uniqueness through a database constraint.
- Commit business updates and idempotency records atomically.
- Use downstream idempotency keys for external operations.
- Delete SQS messages only after durable processing succeeds.
- Treat duplicate events as successful no-op processing when appropriate.
- Handle unsupported schema versions explicitly.

### DLQ management

- Use separate DLQs for independent consumers.
- Configure SNS subscription DLQs for supported delivery protocols.
- Configure SQS consumer DLQs for processing failures.
- Set `maxReceiveCount` according to workload behavior.
- Monitor DLQ depth and message age.
- Document investigation and replay procedures.
- Preserve messages long enough for operational recovery.
- Archive events separately when long-term retention is required.

### Deployment and recovery

- Deploy consumers with backward-compatible schema support.
- Ensure consumers can handle messages published by older producer versions.
- Test duplicate delivery scenarios.
- Test worker termination during processing.
- Test database outages and downstream API failures.
- Verify DLQ movement and redrive behavior in non-production environments.
- Perform controlled replay after fixing the underlying failure.

## Common Mistakes and Production Pitfalls

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assuming SNS delivers each message exactly once | Duplicate delivery can occur | Implement consumer idempotency |
| Using SNS message ID as the only business event identity | It may not remain stable across republishing | Include an application-level event ID |
| Generating a new event ID for every retry | Duplicate logical events appear unrelated | Reuse the original event ID |
| Recording idempotency before business processing in a separate transaction | A crash can permanently suppress unprocessed work | Commit both in one transaction |
| Calling external APIs without idempotency protection | A retry may repeat an irreversible operation | Use downstream idempotency keys |
| Using Redis as the only durable processing record | Expiration or failures can permit duplicate effects | Use database constraints for critical business operations |
| Treating SNS DLQ and SQS DLQ as interchangeable | They capture failures at different boundaries | Configure each for its corresponding failure stage |
| Setting `maxReceiveCount` too low | Temporary failures can move valid messages to the DLQ | Tune retry behavior to the workload |
| Setting visibility timeout too short | Concurrent duplicate processing can occur | Align timeout with processing duration |
| Replaying DLQ messages without investigation | Poison messages can fail repeatedly | Fix the root cause before replay |
| Keeping messages in DLQs indefinitely | SQS retention is limited | Archive required events separately |
| Deleting messages before committing business changes | A crash can cause permanent event loss | Commit first, acknowledge afterward |

## Production Readiness Checklist

### Idempotency
- [ ] Every business event has a stable event ID.
- [ ] Event IDs are preserved across publisher retries.
- [ ] Consumers enforce duplicate detection.
- [ ] Database uniqueness constraints protect concurrent processing.
- [ ] Idempotency records and business updates share a transaction.
- [ ] External side effects use downstream idempotency keys where supported.
- [ ] Idempotency retention covers the expected retry and replay window.

### Dead Letter Queues
- [ ] SNS subscription DLQs are configured where supported and required.
- [ ] SQS consumer DLQs are configured for processing failures.
- [ ] Each consumer has an independent failure-isolation strategy.
- [ ] `maxReceiveCount` is appropriate for the workload.
- [ ] Visibility timeout is aligned with processing duration.
- [ ] DLQ retention is sufficient for investigation and recovery.
- [ ] DLQ messages can be inspected securely.
- [ ] Redrive procedures are documented and tested.

### Monitoring and recovery
- [ ] SNS delivery failures are monitored.
- [ ] SQS queue depth and oldest message age are monitored.
- [ ] DLQ growth triggers operational alerts.
- [ ] Duplicate processing rates are observable.
- [ ] Replay operations are audited.
- [ ] Replay rates are controlled to protect downstream services.
- [ ] Long-term event retention is handled outside SQS when required.

## Key Takeaways

- SNS and SQS provide at-least-once delivery behavior in relevant Standard messaging workflows; consumers must tolerate duplicate events.
- Use stable application-level event IDs and database-enforced idempotency to prevent duplicate business effects.
- Commit idempotency records and business updates in the same transaction; protect external operations with downstream idempotency keys.
- SNS subscription DLQs capture delivery failures, while SQS consumer DLQs capture repeated processing failures.
- Monitor, investigate, and validate DLQ messages before replaying them; redrive is a recovery operation, not a substitute for fixing the root cause.