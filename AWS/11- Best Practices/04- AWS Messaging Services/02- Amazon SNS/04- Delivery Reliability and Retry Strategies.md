# 04- Delivery Reliability and Retry Strategies

## Overview

Amazon Simple Notification Service (Amazon SNS) provides managed message distribution between publishers and subscribers. However, accepting a message for publication does not guarantee that every subscriber successfully processes the corresponding business operation.

Production reliability depends on handling failures across multiple boundaries:

- Publisher-to-SNS publication.
- SNS-to-subscription delivery.
- Subscription endpoint acceptance.
- Subscriber processing.
- Downstream database and API operations.

Each boundary has different failure conditions, retry mechanisms, and delivery guarantees.

For example, an order service may successfully publish an event to SNS, but an SQS subscription may temporarily reject delivery because of an incorrect queue policy. Alternatively, SNS may successfully deliver the message to SQS while the inventory consumer repeatedly fails because its database is unavailable.

These are different failures and require different recovery strategies.

This document covers SNS delivery semantics, retry policies, dead-letter handling, endpoint reliability, idempotency, and production recovery patterns.

## Understanding SNS Delivery Reliability

### Message Delivery Lifecycle

When a publisher sends a message to an SNS topic, SNS accepts the publication and attempts delivery to matching subscriptions.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as SNS Topic
    participant Q as SQS Subscription
    participant W as Consumer Worker
    participant DB as Database

    P->>S: Publish event
    S-->>P: Publication accepted
    S->>Q: Deliver notification
    Q-->>S: Message accepted
    W->>Q: Receive message
    W->>DB: Process business operation
    DB-->>W: Commit successful
    W->>Q: Delete message
```

There are multiple independent acknowledgments:

| Acknowledgment | What it confirms | What it does not confirm |
|---|---|---|
| SNS publish response | SNS accepted the publication request | Every subscriber received the message |
| Subscription delivery success | The endpoint accepted the delivery | Consumer business processing completed |
| SQS receive response | A worker received the message | Business processing succeeded |
| Database commit | The database transaction committed | The SQS message was deleted |
| SQS delete success | The message was acknowledged for removal | Other subscribers completed their processing |

A reliable architecture must monitor these stages independently.

### SNS Delivery Semantics

SNS Standard topics provide at-least-once delivery for supported subscription protocols. Duplicate deliveries are possible.

SNS FIFO topics provide FIFO-specific deduplication and ordering capabilities within their supported constraints. They do not guarantee exactly-once execution of arbitrary downstream business operations.

Consumers must remain idempotent regardless of topic type.

Important distinctions:

- Publication acceptance is not consumer processing confirmation.
- SNS delivery retries are not the same as consumer retries.
- SQS visibility timeout and redrive behavior apply after delivery to SQS.
- A successful subscription delivery does not guarantee successful downstream processing.

## Failure Boundaries

### Publisher-to-SNS Failure

The publisher may fail before SNS accepts the message.

Common causes:

- Network timeout.
- Invalid topic ARN.
- IAM authorization failure.
- Service throttling.
- Invalid message attributes.
- Message size or request validation errors.

A publisher should classify failures before retrying.

| Failure | Typical handling |
|---|---|
| Network timeout | Retry cautiously; outcome may be ambiguous |
| Throttling | Retry with exponential backoff and jitter |
| Temporary service error | Retry within a bounded policy |
| Invalid topic ARN | Correct configuration; do not retry indefinitely |
| Access denied | Correct IAM or resource policy |
| Invalid message | Correct payload or quarantine the source event |

A timeout is ambiguous: SNS may have accepted the publication even though the publisher did not receive the response.

Use a stable event ID across retries and make consumers idempotent.

### SNS-to-Endpoint Failure

SNS may fail to deliver a message to a subscription endpoint.

Examples:

- SQS queue policy does not allow the SNS topic.
- HTTP endpoint is unavailable.
- Endpoint returns an unsuccessful response.
- Lambda invocation is throttled or rejected.
- Endpoint configuration is invalid.

SNS applies delivery retry behavior according to the endpoint protocol and configured delivery policy.

For supported subscription types, a subscription redrive policy can route messages that cannot be delivered successfully to a dead-letter queue.

### Subscriber Processing Failure

A subscriber may receive a message successfully but fail during business processing.

Examples:

- PostgreSQL connection failure.
- External API timeout.
- Invalid business state.
- Schema validation error.
- Unexpected application exception.

SNS cannot determine whether the subscriber's business operation completed successfully after endpoint delivery.

For SNS-to-SQS architectures, SQS provides the consumer-side retry and dead-letter mechanism.

## SNS Subscription Delivery Retry Policies

### What Is a Delivery Policy?

A delivery policy controls how SNS retries delivery when a supported endpoint fails to accept a notification.

It defines retry behavior for the subscription endpoint rather than application-level business processing.

Retry behavior is protocol-dependent. SNS supports different retry behavior for HTTP/S, AWS-managed endpoints, and other subscription protocols.

For HTTP/S subscriptions, delivery policies can configure retry behavior using:

- Healthy retry policy.
- Throttling retry policy.
- Backoff retry policy.
- Maximum retry attempts or delivery time limits, subject to the supported policy configuration.

Do not assume the same configurable delivery policy applies to every SNS protocol.

### HTTP/S Delivery Policy

An HTTP/S endpoint should return a successful HTTP response when it has accepted responsibility for the message.

If the endpoint returns an unsuccessful response or cannot be reached, SNS can retry according to the configured delivery policy.

Example policy:

```json
{
  "healthyRetryPolicy": {
    "minDelayTarget": 10,
    "maxDelayTarget": 60,
    "numRetries": 5,
    "numMaxDelayRetries": 2,
    "numNoDelayRetries": 0,
    "numMinDelayRetries": 2,
    "backoffFunction": "exponential"
  }
}
```

The values are illustrative. Validate the policy against the current SNS delivery policy schema and protocol-specific limits before deployment.

Configure the policy:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name DeliveryPolicy \
  --attribute-value file://delivery-policy.json
```

Inspect the configuration:

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

### Retry Policy Considerations

| Setting | Purpose | Engineering consideration |
|---|---|---|
| Minimum delay | Minimum interval between retries | Avoid aggressive retry traffic |
| Maximum delay | Upper bound for retry intervals | Limit recovery latency |
| Retry count | Number of attempts in the policy | Balance delivery opportunity and endpoint pressure |
| Backoff function | Controls delay progression | Exponential backoff reduces repeated pressure |
| Maximum delivery time | Limits retry duration where supported | Align with endpoint recovery expectations |

The retry policy should reflect the endpoint's recovery characteristics.

A short retry interval may be appropriate for a brief transient failure, but repeated aggressive requests can overload an already unhealthy endpoint.

## Exponential Backoff and Jitter

### Why Backoff Is Necessary

When an endpoint becomes unavailable, immediate retries from many publishers or delivery systems can create a retry storm.

Exponential backoff increases the delay between successive attempts.

A common application-level formula is:

\[
delay = \min(max\_delay,\ base\_delay \times 2^{attempt})
\]

Jitter introduces randomness to prevent many clients from retrying simultaneously.

For example:

```python
import random

def calculate_retry_delay(
    attempt: int,
    base_delay: float = 0.5,
    max_delay: float = 30.0,
) -> float:
    exponential_delay = min(
        max_delay,
        base_delay * (2 ** attempt),
    )

    return random.uniform(0, exponential_delay)
```

This is an application-level retry helper, not an implementation of SNS's internal delivery policy.

### Full Jitter

Full jitter selects a random delay between zero and the calculated exponential upper bound.

Advantages:

- Reduces synchronized retries.
- Helps prevent traffic spikes.
- Works well for distributed workers.
- Limits repeated pressure on downstream dependencies.

Use bounded retries in addition to backoff. Backoff without a maximum attempt count can still produce an indefinitely growing recovery process.

## Dead-Letter Queues for SNS Subscriptions

### What Is an SNS Subscription DLQ?

A subscription dead-letter queue captures messages that SNS cannot successfully deliver to a supported subscription endpoint after its delivery retry policy is exhausted.

This is different from an SQS consumer DLQ.

For example:

```mermaid
flowchart TD
    A[Publisher] --> B[SNS Topic]
    B --> C{SQS Subscription Delivery}

    C -->|Success| D[Main SQS Queue]
    C -->|Delivery retries exhausted| E[SNS Subscription DLQ]

    D --> F[Consumer Worker]
    F --> G{Business Processing}

    G -->|Success| H[Delete Message]
    G -->|Repeated Failure| I[SQS Consumer DLQ]
```

There are two distinct dead-letter scenarios:

- **SNS subscription DLQ:** SNS could not deliver to the subscription endpoint.
- **SQS consumer DLQ:** The message reached SQS but repeatedly failed consumer processing.

A reliable architecture may require both.

### Configure an SNS Subscription DLQ

Example Terraform configuration:

```hcl
resource "aws_sqs_queue" "sns_delivery_dlq" {
  name                      = "order-events-sns-delivery-dlq"
  message_retention_seconds = 1209600
}

resource "aws_sns_topic" "order_events" {
  name = "order-events"
}

resource "aws_sqs_queue" "order_events" {
  name = "order-events"
}

resource "aws_sqs_queue_policy" "order_events" {
  queue_url = aws_sqs_queue.order_events.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowSNSDelivery"
        Effect = "Allow"
        Principal = {
          Service = "sns.amazonaws.com"
        }
        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.order_events.arn
        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.order_events.arn
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "order_events" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.order_events.arn

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_delivery_dlq.arn
  })

  depends_on = [
    aws_sqs_queue_policy.order_events
  ]
}
```

The subscription DLQ must be configured with the required permissions for SNS to deliver failed notifications.

For production deployments:

- Keep the DLQ in the appropriate Region.
- Use a dedicated queue for the relevant failure boundary.
- Restrict queue access.
- Configure encryption where required.
- Monitor message count and age.
- Define inspection and recovery procedures.

A subscription DLQ captures endpoint delivery failures. It does not capture messages that were successfully delivered to the main SQS queue but later failed business processing.

## SQS Consumer Retry and DLQ Strategy

### Consumer Processing Lifecycle

When SNS delivers a message to SQS, SQS becomes the consumer-facing reliability boundary.

The worker receives a message with a visibility timeout. If processing succeeds, it deletes the message. If processing fails and the message is not deleted, it can become visible again after the visibility timeout.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: Processing succeeds and DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> DLQ: Receive count reaches redrive threshold
    Deleted --> [*]
    DLQ --> [*]
```

### Configure an SQS Consumer DLQ

```hcl
resource "aws_sqs_queue" "order_consumer_dlq" {
  name                      = "order-consumer-dlq"
  message_retention_seconds = 1209600
}

resource "aws_sqs_queue" "order_consumer" {
  name                       = "order-consumer"
  message_retention_seconds  = 1209600
  visibility_timeout_seconds = 180

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.order_consumer_dlq.arn
    maxReceiveCount     = 5
  })
}
```

The redrive policy moves a message to the DLQ after its receive count reaches the configured threshold.

The visibility timeout must be aligned with actual processing duration.

If processing regularly exceeds the visibility timeout, the message may become visible and be processed by another worker while the original worker is still running.

For long-running operations, extend visibility using `ChangeMessageVisibility` or use an appropriate processing architecture.

### Choosing the Receive Count

A low `maxReceiveCount` can send temporarily failing messages to the DLQ too quickly.

A high value can cause poison messages to consume worker capacity repeatedly.

Consider:

- Typical processing duration.
- Expected transient failure frequency.
- Downstream recovery time.
- Visibility timeout.
- Consumer concurrency.
- Business impact of delayed processing.

The correct value should be validated through failure testing rather than selected arbitrarily.

## Idempotency and Duplicate Delivery

### Why Duplicate Delivery Happens

Duplicates can occur at several stages:

- Publisher retries after an ambiguous timeout.
- SNS retries endpoint delivery.
- A consumer receives an SQS message again after visibility timeout expiration.
- A worker commits a database transaction but crashes before deleting the message.
- A DLQ message is redriven or manually replayed.

Therefore, delivery reliability requires idempotent business operations.

### Use Stable Event IDs

Every logical event should have a stable identifier.

```json
{
  "event_id": "evt-10025",
  "event_type": "order.created",
  "schema_version": 1,
  "payload": {
    "order_id": "ORD-10025"
  }
}
```

The event ID must remain unchanged when the same logical event is retried.

### Database Idempotency

Create a deduplication table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Process the event and record its ID in the same transaction.

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('f9a8e0a2-7b21-4f8a-9d31-6b2c7f1a0001')
ON CONFLICT DO NOTHING
RETURNING event_id;

-- Apply the business update only when the INSERT returned a row.

COMMIT;
```

The application must inspect the result of the insert. If no row is returned, the event was already processed and the business update must not execute again.

This protects database-side operations from duplicate delivery.

For external APIs, use stable idempotency keys when supported. If an external operation has an ambiguous outcome, reconcile its status rather than blindly repeating a non-idempotent action.

## Publisher Reliability with the Transactional Outbox

### The Dual-Write Problem

Consider a Django application that saves an order and then publishes an SNS event.

```python
order = Order.objects.create(...)
sns.publish(...)
```

This creates a failure window:

- The database commit may succeed.
- The application may crash before SNS publication.
- The order exists without its corresponding event.

Publishing before committing the database transaction creates the opposite problem: subscribers may receive an event for a transaction that later rolls back.

### Transactional Outbox Pattern

The outbox stores the business change and event intent in the same database transaction.

```mermaid
flowchart TD
    A[REST API] --> B[PostgreSQL Transaction]
    B --> C[Insert Order]
    B --> D[Insert Outbox Event]
    C --> E[Commit]
    D --> E

    E --> F[Outbox Publisher]
    F --> G[SNS Topic]
    G --> H[SQS Subscription]
    H --> I[Consumer]
```

Example schema:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    event_type VARCHAR(150) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);

CREATE INDEX idx_outbox_unpublished
ON outbox_events (created_at)
WHERE published_at IS NULL;
```

The publisher should:

- Read unpublished records in bounded batches.
- Coordinate multiple workers safely.
- Publish using the stable outbox event ID.
- Mark an event published only after SNS acknowledges publication.
- Retry transient failures.
- Alert on growing unpublished backlog.

A crash after SNS accepts the event but before the outbox record is marked published can cause duplicate publication. Consumer idempotency remains necessary.

## Handling Poison Messages

### What Is a Poison Message?

A poison message repeatedly fails processing because the problem is permanent or cannot be resolved through ordinary retries.

Examples:

- Invalid JSON.
- Unsupported schema version.
- Missing required fields.
- Invalid business state.
- Unsupported event type.
- Data that violates a permanent constraint.

Repeatedly retrying a poison message wastes processing capacity and can delay healthy events.

### Recommended Handling Strategy

```mermaid
flowchart TD
    A[Receive Message] --> B[Validate Event]
    B -->|Valid| C[Process Business Operation]
    B -->|Invalid| D[Classify Failure]

    C -->|Success| E[Delete Message]
    C -->|Transient Failure| F[Retry]
    C -->|Permanent Failure| G[Quarantine]

    D --> G
    F --> H{Retry Limit Reached?}
    H -->|No| A
    H -->|Yes| G

    G --> I[DLQ or Quarantine Store]
    I --> J[Investigate and Repair]
```

A quarantine record should preserve:

- Original message body.
- Event ID.
- Event type.
- Schema version.
- Source topic and subscription context where available.
- Failure category.
- Diagnostic information.
- First and most recent failure timestamps.

Do not log sensitive payloads indiscriminately.

### Separate Transient and Permanent Errors

| Error | Classification | Action |
|---|---|---|
| Temporary database outage | Transient | Retry |
| HTTP 429 from downstream API | Usually transient | Respect retry guidance and back off |
| HTTP 5xx | Usually transient | Bounded retry |
| Invalid event schema | Permanent until corrected | Quarantine |
| Unsupported event type | Contract or deployment issue | Quarantine and investigate |
| Authorization failure | Configuration or security issue | Alert and correct permissions |
| Business rule rejection | Depends on domain | Apply explicit business policy |

Not every HTTP 4xx error is permanently unrecoverable, and not every 5xx error is safe to retry indefinitely. Error classification must reflect the downstream system's contract.

## HTTP/S Endpoint Reliability

Direct HTTP/S subscriptions introduce additional operational requirements.

### Endpoint Acknowledgment

An HTTP/S endpoint should return a successful response only after it has safely accepted responsibility for the message.

For a lightweight endpoint, this may mean durable persistence to an internal queue.

Avoid returning success before the message has been safely recorded.

Otherwise:

1. SNS delivers the message.
2. The endpoint returns success.
3. The application crashes before persisting the message.
4. SNS considers delivery successful.
5. The event is lost from the application's processing workflow.

### Keep Request Processing Bounded

An SNS HTTP endpoint should avoid performing long-running business operations inside the delivery request.

A safer pattern is:

```mermaid
flowchart LR
    A[SNS HTTPS Delivery] --> B[Validate Request]
    B --> C[Persist to Durable Queue]
    C --> D[Return Successful HTTP Response]
    D --> E[Background Worker]
    E --> F[Business Processing]
```

This reduces endpoint response time and isolates SNS delivery from slow downstream dependencies.

### Validate SNS Messages

For HTTP/S subscriptions:

- Validate SNS message signatures.
- Verify the signing certificate using trusted AWS SNS certificate locations.
- Validate the expected topic ARN.
- Handle subscription confirmation securely.
- Reject unexpected message types.
- Prevent arbitrary confirmation URL requests.
- Use HTTPS.
- Avoid logging sensitive message bodies.

Do not trust a request merely because it contains fields resembling an SNS notification.

## Lambda Subscription Reliability

SNS can invoke Lambda functions directly.

Lambda invocation and function execution have distinct failure behavior.

For direct SNS-to-Lambda subscriptions:

- SNS must be authorized to invoke the function.
- Function errors and throttling can cause SNS delivery retries.
- SNS subscription delivery failures are different from asynchronous Lambda execution failures.
- A successful invocation does not mean the business operation completed successfully.

If the function is invoked successfully but fails during execution, Lambda's asynchronous invocation behavior and its configured failure destinations or DLQ mechanisms must be considered separately.

For workloads requiring explicit queue buffering and consumer-controlled retry behavior, use SNS-to-SQS with Lambda polling the queue.

```mermaid
flowchart TD
    A[SNS Topic] --> B[SQS Queue]
    B --> C[Lambda Event Source Mapping]
    C --> D[Business Processing]
    D -->|Success| E[Message Deleted]
    D -->|Repeated Failure| F[SQS DLQ]
```

This pattern makes queue-level retention, visibility timeout, redrive policy, and backlog monitoring explicit.

## FIFO Topics and Reliability

SNS FIFO topics provide ordering and deduplication capabilities for supported FIFO workflows.

### Message Group Design

Messages sharing a message group ID are processed in order within that group.

Example:

```python
import boto3
import json

sns = boto3.client("sns", region_name="ap-south-1")

sns.publish(
    TopicArn="arn:aws:sns:ap-south-1:123456789012:order-events.fifo",
    Message=json.dumps({
        "event_id": "evt-10025",
        "event_type": "order.status_changed",
        "order_id": "ORD-10025",
        "status": "CONFIRMED",
    }),
    MessageGroupId="ORD-10025",
    MessageDeduplicationId="evt-10025",
)
```

Use an entity identifier such as `order_id` when events for the same order must preserve order.

### Deduplication

FIFO topics support content-based or explicit message deduplication within a bounded deduplication interval.

Explicit deduplication IDs are useful when the application already assigns stable event identifiers.

However:

- Deduplication is not permanent.
- It does not replace database idempotency.
- It does not make external side effects exactly-once.
- Consumer retries can still repeat business operations.

### Ordering Considerations

Ordering can be affected by the downstream processing architecture.

If a consumer dispatches records to concurrent workers, completion order may differ from delivery order.

Preserve ordering at the business processing boundary when it is required.

## Monitoring and Alerting

Reliability requires visibility across publication, subscription delivery, and business processing.

### SNS Metrics

Important SNS CloudWatch metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Tracks messages accepted for publication |
| `NumberOfNotificationsDelivered` | Tracks successful subscription deliveries |
| `NumberOfNotificationsFailed` | Tracks failed notification delivery attempts |

Metric availability and dimensions depend on subscription protocol and configuration.

### SQS Metrics

For SNS-to-SQS architectures, monitor:

| Metric | Operational purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Detect growing backlog |
| `ApproximateNumberOfMessagesNotVisible` | Observe in-flight processing |
| `ApproximateAgeOfOldestMessage` | Detect delayed processing |
| `NumberOfMessagesSent` | Observe queue ingestion |
| DLQ visible message count | Detect exhausted consumer retries |

SQS metrics are approximate and should be interpreted with application-level processing metrics.

### Application Metrics

Track:

- Publish success and failure counts.
- Outbox backlog size.
- Age of oldest unpublished outbox event.
- Consumer processing duration.
- Consumer retry count.
- Idempotency duplicate count.
- Quarantine volume.
- Business operation success rate.
- Event-to-business-completion latency.

### Alerting Strategy

| Condition | Suggested alert |
|---|---|
| SNS delivery failures increase | Subscription delivery alert |
| SNS subscription DLQ receives messages | Delivery failure alert |
| SQS queue age exceeds target | Consumer lag alert |
| SQS DLQ receives messages | Processing failure alert |
| Outbox backlog grows continuously | Publisher health alert |
| Consumer retry rate increases | Dependency or application health alert |
| Quarantine volume increases | Data quality or contract alert |

Use workload-specific thresholds and sustained evaluation periods to avoid alerting on harmless short-lived fluctuations.

## Recovery and Replay Strategies

### DLQ Inspection

Before redriving messages:

1. Identify the failure category.
2. Verify whether the original issue is resolved.
3. Inspect representative failed messages.
4. Confirm the consumer supports the message schema.
5. Check whether any business side effects already occurred.
6. Confirm idempotency protection.
7. Estimate the expected replay volume.

Do not automatically redrive a large DLQ into an overloaded production consumer.

### Redriving SQS DLQ Messages

SQS provides managed DLQ redrive capabilities through `StartMessageMoveTask`.

Example:

```bash
aws sqs start-message-move-task \
  --source-arn "$DLQ_ARN" \
  --destination-arn "$SOURCE_QUEUE_ARN"
```

Inspect the task:

```bash
aws sqs list-message-move-tasks \
  --source-arn "$DLQ_ARN"
```

Redrive is asynchronous. Monitor task progress and destination queue depth.

Before redrive:

- Resolve the original failure.
- Validate consumer idempotency.
- Control replay velocity.
- Ensure downstream systems have capacity.
- Monitor queue age and processing errors.

### SNS Subscription DLQ Recovery

An SNS subscription DLQ captures endpoint delivery failures. Its messages must be inspected and recovered according to the endpoint and message format.

Do not assume that SQS consumer DLQ redrive procedures apply directly to an SNS subscription DLQ.

Preserve the original notification content and required metadata when building a recovery workflow.

### Replay Safety

Replay can repeat business side effects.

For example, replaying a payment event may attempt to charge a customer again.

Use:

- Stable event IDs.
- Business idempotency keys.
- Transactional deduplication.
- External API idempotency support.
- Reconciliation workflows.
- Controlled replay rates.

## High Availability and Disaster Recovery

### Multi-AZ Considerations

SNS and SQS are managed regional services. Design application workloads to tolerate individual worker, container, and Availability Zone failures.

For consumer applications:

- Run workers across multiple Availability Zones.
- Avoid storing processing state only in local container storage.
- Use durable databases and queues.
- Configure appropriate visibility timeouts.
- Make recovery safe after worker termination.
- Monitor regional service and application health.

### Regional Failure Planning

SNS topics and subscriptions are regional resources. A cross-Region recovery architecture requires explicit planning.

Consider:

- Infrastructure deployment in the recovery Region.
- Event publication strategy.
- Cross-Region data replication.
- Topic and queue configuration recovery.
- IAM and KMS permissions.
- Consumer deployment and scaling.
- Replay from durable event archives.

SNS does not automatically replicate topic messages to another Region as a general-purpose cross-Region disaster recovery mechanism.

For critical event streams, consider durable archival or an explicit cross-Region event distribution strategy.

## Security Considerations

Delivery reliability must not weaken access control.

Apply the following controls:

- Use least-privilege IAM policies for publishers.
- Restrict topic resource policies.
- Allow SNS to send messages only to intended SQS queues.
- Use `aws:SourceArn` conditions in queue policies.
- Encrypt queues and topics where required.
- Configure KMS key policies for service delivery.
- Validate HTTP/S SNS signatures.
- Restrict DLQ access.
- Avoid exposing sensitive payloads in logs.
- Audit changes to topics, subscriptions, and queue policies.

A DLQ may contain sensitive production events. Apply the same data protection requirements as the original queue.

## Common Reliability Anti-Patterns

| Anti-pattern | Consequence | Better approach |
|---|---|---|
| Assuming publish success means subscriber success | Hidden delivery failures | Monitor subscription delivery separately |
| Treating SNS delivery retry as consumer retry | Incorrect recovery design | Separate delivery and processing boundaries |
| Retrying every failure indefinitely | Retry storms and wasted capacity | Use bounded retries and failure classification |
| No subscription DLQ | Endpoint delivery failures become difficult to recover | Configure a subscription DLQ where supported |
| No SQS consumer DLQ | Poison messages repeatedly block processing | Configure an SQS redrive policy |
| Checkpointing or acknowledging before business commit | Lost business effects | Commit first, acknowledge afterward |
| Assuming exactly-once business processing | Duplicate side effects | Implement idempotency |
| Using very short visibility timeouts | Concurrent duplicate processing | Align timeout with processing duration |
| Redriving without fixing the cause | Repeated failure | Investigate and repair before replay |
| Retrying non-idempotent external API calls | Duplicate external operations | Use idempotency keys and reconciliation |
| Ignoring outbox backlog | Delayed event publication | Monitor unpublished event age and count |
| Treating DLQ as permanent storage | Data retention and recovery risks | Define retention, archival, and replay procedures |

## Production Readiness Checklist

### Publisher Reliability

- [ ] Publication failures are classified.
- [ ] Retries use bounded exponential backoff and jitter.
- [ ] Stable event IDs survive retries.
- [ ] Ambiguous publication outcomes are handled safely.
- [ ] Database-backed publication uses a transactional outbox where required.
- [ ] Outbox backlog and oldest event age are monitored.

### SNS Delivery

- [ ] Subscription endpoints are correctly configured.
- [ ] Delivery policies are appropriate for supported protocols.
- [ ] Subscription DLQs are configured where required and supported.
- [ ] SQS queue policies allow only intended SNS topics.
- [ ] Delivery failures generate actionable alerts.
- [ ] HTTP/S endpoints validate SNS signatures.

### Consumer Processing

- [ ] Consumers are idempotent.
- [ ] Business transactions commit before messages are deleted.
- [ ] Visibility timeout matches processing behavior.
- [ ] Retry counts are bounded.
- [ ] Poison messages have a quarantine strategy.
- [ ] SQS consumer DLQs are configured.
- [ ] Downstream operations support idempotency or reconciliation.

### Recovery and Operations

- [ ] DLQ inspection procedures are documented.
- [ ] Redrive procedures are tested.
- [ ] Replay rates are controlled.
- [ ] Consumer backlog and oldest message age are monitored.
- [ ] SNS delivery and SQS processing metrics are monitored separately.
- [ ] Sensitive DLQ data is protected.
- [ ] Regional recovery requirements are documented.
- [ ] Incident runbooks define ownership and escalation paths.

## Key Takeaways

- SNS publication, subscription delivery, and subscriber business processing are separate reliability boundaries with independent failure and acknowledgment semantics.
- Use protocol-appropriate delivery retries, subscription DLQs, and SQS consumer DLQs to isolate and recover from different failure types.
- Implement stable event IDs, transactional outbox publication, and consumer idempotency because retries and recovery can produce duplicate events.
- Use bounded exponential backoff, visibility timeout tuning, poison-message quarantine, and controlled redrive to prevent retry storms and cascading failures.
- Monitor publication, delivery, queue backlog, consumer processing, and business completion independently; a successful SNS delivery does not prove business success.