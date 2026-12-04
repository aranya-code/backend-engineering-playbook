# 10- Common Anti-Patterns

## Overview

Amazon SNS simplifies asynchronous communication between distributed services, but using it does not automatically produce a reliable or loosely coupled architecture. Poor topic design, incorrect subscription configuration, weak event contracts, missing idempotency, and inadequate operational controls can introduce hidden failure modes.

SNS anti-patterns often emerge when teams treat it as a generic message queue rather than a publish/subscribe distribution service. SNS distributes messages to subscribers; it does not provide the same consumer-controlled buffering and processing lifecycle as Amazon SQS.

This document covers common SNS design and implementation mistakes, explains their production impact, and provides practical alternatives.

## Using SNS as a Message Queue

SNS is a pub/sub messaging service. It distributes published messages to subscribed endpoints. It is not designed to provide the same message consumption model as SQS.

### Anti-pattern

Using a single SNS topic as the only messaging component for a workload that requires durable buffering, controlled consumption, and independent consumer processing.

```text
Publisher
    |
    v
SNS Topic
    |
    +------> Lambda Consumer
    |
    +------> HTTP Endpoint
    |
    +------> Another Service
```

This architecture can be appropriate for lightweight event distribution, but it becomes problematic when consumers need to control processing rate, retain messages during outages, or manage visibility and redelivery themselves.

### Why it is problematic

- SNS pushes notifications to subscribed endpoints rather than allowing arbitrary consumers to poll the topic.
- Direct delivery does not provide an application-controlled backlog equivalent to an SQS queue.
- Slow or unavailable endpoints can experience delivery failures.
- Consumers cannot independently control message visibility and deletion.
- Processing retries and business-level failure handling become endpoint-specific.

### Recommended approach

Use SNS with SQS when consumers need independent buffering and processing control.

```mermaid
flowchart TD
    P[Publisher] --> T[SNS Topic]
    T --> Q1[SQS Queue: Billing]
    T --> Q2[SQS Queue: Analytics]
    T --> Q3[SQS Queue: Notifications]

    Q1 --> C1[Billing Worker]
    Q2 --> C2[Analytics Worker]
    Q3 --> C3[Notification Worker]
```

Each logical consumer receives its own queue and processes messages independently.

### When direct SNS subscriptions are appropriate

| Subscriber | Appropriate use |
|---|---|
| Lambda | Lightweight event-driven processing |
| SQS | Durable buffering and controlled consumption |
| HTTP/S | External webhook delivery |
| Email | Human-readable notifications |
| Mobile push | Application notifications |

**Production recommendation:** Use SNS for distribution and SQS for workloads requiring durable consumer-side buffering, controlled retries, and backpressure.

## Sharing One SQS Queue Across Independent Consumers

### Anti-pattern

Multiple independent services subscribe to the same SQS queue because they all need to process the same business event.

```text
                 SNS Topic
                     |
                     v
                 SQS Queue
                  /     \
                 v       v
          Billing Worker  Analytics Worker
```

SQS distributes messages among competing consumers. It does not broadcast every message to every consumer.

If Billing receives and deletes an event, Analytics may never receive it.

### Why it is problematic

- Consumers compete for messages instead of receiving independent copies.
- One consumer can remove a message before another consumer processes it.
- Visibility timeout and retry behavior affect all consumers sharing the queue.
- Different processing requirements become difficult to manage.
- Scaling one consumer can change the distribution of work unexpectedly.

### Recommended approach

Create one queue per logical subscriber.

```text
                 SNS Topic
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Queue A    Queue B    Queue C
          |          |          |
          v          v          v
       Billing   Analytics  Notifications
```

This provides independent:

- Message retention.
- Consumer scaling.
- Visibility timeout configuration.
- Dead-letter queue handling.
- Retry policies.
- Operational monitoring.

**Production recommendation:** Treat each independently operated consumer as a separate subscription and queue boundary.

## Creating Too Many Topics

### Anti-pattern

Creating a separate SNS topic for every individual event without considering ownership, lifecycle, routing, or operational boundaries.

Examples:

```text
order-created-topic
order-updated-topic
order-cancelled-topic
order-refunded-topic
order-address-changed-topic
order-item-added-topic
```

This can create unnecessary infrastructure and operational complexity.

### Why it is problematic

- Topic policies and subscriptions become difficult to manage.
- Infrastructure-as-Code configurations grow unnecessarily.
- Monitoring and access management become fragmented.
- Consumers may need to subscribe to many topics for one business domain.
- Topic lifecycle and ownership become unclear.

### Recommended approach

Group related events around meaningful business domains and ownership boundaries.

```text
orders-topic
    ├── order.created
    ├── order.updated
    ├── order.cancelled
    └── order.refunded

payments-topic
    ├── payment.authorized
    ├── payment.completed
    └── payment.failed

customers-topic
    ├── customer.created
    ├── customer.updated
    └── customer.deleted
```

Use event types and subscription filter policies to route related events.

However, do not combine unrelated domains simply to reduce topic count. Topics should represent meaningful distribution, security, ownership, and operational boundaries.

### Topic design considerations

| Design factor | Recommendation |
|---|---|
| Business ownership | Group events with compatible ownership |
| Security | Separate topics when permissions differ materially |
| Event lifecycle | Consider retention and subscriber lifecycle requirements |
| Routing | Use attributes and subscription filters |
| Throughput | Consider service quotas and workload characteristics |
| Environment | Separate development, staging, and production resources |

**Production recommendation:** Optimize topic boundaries around business capabilities and operational ownership, not the number of event types.

## Treating SNS Delivery as Exactly-Once Processing

### Anti-pattern

Assuming that publishing a message once guarantees that every subscriber processes the corresponding business operation exactly once.

```python
response = sns.publish(
    TopicArn=topic_arn,
    Message=message,
)

# Incorrect assumption:
# A successful publish means every consumer
# has completed its business operation exactly once.
```

A successful publish response indicates that SNS accepted the publish request. It does not confirm successful completion of every subscriber's business operation.

### Why it is problematic

SNS Standard delivery is at-least-once for supported delivery protocols. Duplicate notifications can occur.

A consumer can also fail after performing a business operation but before acknowledging or completing message processing.

For example:

1. Consumer receives an order event.
2. Consumer charges an external payment provider.
3. Consumer crashes before recording successful processing.
4. The event is delivered again.
5. The payment operation may execute twice if it is not protected.

### Recommended approach

Use a stable application-generated event ID and implement idempotent processing.

```json
{
  "event_id": "evt_01JQ8K7M2X",
  "event_type": "payment.requested",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "data": {
    "payment_id": "pay_12345",
    "order_id": "ord_98765",
    "amount": 1499.00,
    "currency": "INR"
  }
}
```

For database-backed processing, enforce uniqueness using a database constraint.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(128) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Perform the idempotency check and business update within the same database transaction.

```python
from django.db import IntegrityError, transaction
from django.utils import timezone

from billing.models import Payment, ProcessedEvent


def process_payment_event(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
                event_type=event["event_type"],
                processed_at=timezone.now(),
            )
        except IntegrityError:
            # The event was already processed.
            return

        Payment.objects.filter(
            id=event["data"]["payment_id"],
            status="PENDING",
        ).update(status="PROCESSING")
```

This pattern assumes the idempotency record and business update use the same transactional database. External side effects require additional protection, such as provider-supported idempotency keys or an outbox workflow.

**Production recommendation:** Design for duplicate delivery. Never use SNS message delivery guarantees as a replacement for application-level idempotency.

## Publishing Events Without a Stable Event Contract

### Anti-pattern

Publishing arbitrary dictionaries, serialized database models, or internal application objects directly to SNS.

```python
sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(order.__dict__),
)
```

This couples subscribers to internal implementation details.

### Why it is problematic

- Database schema changes can break consumers.
- Internal fields may expose sensitive information.
- Consumers become dependent on producer-specific structures.
- Schema evolution becomes difficult to coordinate.
- Different services may interpret the same fields differently.

### Recommended approach

Define an explicit event envelope with stable identifiers, event type, schema version, and business payload.

```python
from datetime import datetime, timezone
from uuid import uuid4
import json


def build_order_created_event(order) -> dict:
    return {
        "event_id": str(uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
        "producer": "order-service",
        "data": {
            "order_id": str(order.id),
            "customer_id": str(order.customer_id),
            "total_amount": str(order.total_amount),
            "currency": order.currency,
        },
    }


def serialize_event(event: dict) -> str:
    return json.dumps(
        event,
        separators=(",", ":"),
        ensure_ascii=False,
    )
```

### Contract design recommendations

- Keep event IDs stable across retries of the same logical event.
- Version event schemas explicitly.
- Use domain-oriented event names.
- Avoid exposing database-specific representations.
- Include correlation and causation identifiers where useful.
- Define compatibility rules for adding, removing, and changing fields.
- Validate events before publishing.

**Production recommendation:** Treat an event schema as a public integration contract, even when all subscribers are internal services.

## Ignoring the SNS Message Size Limit

### Anti-pattern

Publishing complete documents, images, reports, or large serialized database records directly to SNS.

SNS supports messages up to 256 KiB. Oversized messages are rejected.

### Why it is problematic

- Publish operations fail when the payload exceeds the service limit.
- Large payloads increase serialization and transfer costs.
- Subscribers may spend unnecessary resources parsing data they do not need.
- Large messages make schema evolution and debugging harder.

### Recommended approach

Store large payloads in Amazon S3 and publish a reference through SNS.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S3 as Amazon S3
    participant SNS as SNS Topic
    participant SQS as SQS Queue
    participant C as Consumer

    P->>S3: Upload document
    S3-->>P: Object key and version
    P->>SNS: Publish event with object reference
    SNS->>SQS: Deliver notification
    SQS-->>C: Receive event
    C->>S3: Retrieve object
    S3-->>C: Document content
    C->>C: Process document
    C->>SQS: Delete message after success
```

Example event:

```json
{
  "event_id": "evt_123",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "data": {
    "bucket": "production-documents",
    "key": "documents/2026/11/report.pdf",
    "version_id": "3Lg...",
    "content_type": "application/pdf",
    "checksum_sha256": "..."
  }
}
```

Use bucket policies and IAM roles to grant consumers access to the required objects. Prefer object version references when reproducible processing matters.

Remember that S3 upload and SNS publish are separate operations. A successful upload followed by a failed publish can leave an orphaned object. Use reconciliation, lifecycle policies, or an application-level workflow to manage this condition.

**Production recommendation:** Keep SNS messages small and self-describing. Store large payloads in object storage and publish durable references.

## Using Filter Policies as an Authorization Mechanism

### Anti-pattern

Assuming that SNS subscription filter policies enforce security boundaries.

Example:

```json
{
  "tenant_id": ["tenant-123"]
}
```

This policy routes matching messages to a subscription. It does not authorize publishers or protect sensitive data from unauthorized principals.

### Why it is problematic

- Filter policies are routing rules, not access-control policies.
- Publishers may still be able to publish messages containing arbitrary attributes.
- Incorrect topic permissions can expose events to unauthorized principals.
- A consumer may receive sensitive information if the message itself contains data it should not access.

### Recommended approach

Use IAM policies, SNS topic policies, SQS queue policies, and KMS key policies to enforce access control.

For SNS-to-SQS delivery, restrict the queue policy to the intended topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOnlyExpectedSNSTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:billing-events",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Also:

- Restrict `sns:Publish` to approved publisher roles.
- Restrict subscription creation and topic administration.
- Encrypt sensitive messages using appropriate KMS keys.
- Avoid putting unnecessary sensitive information in event payloads.
- Validate tenant ownership and authorization in consumer business logic.

**Production recommendation:** Use filter policies for routing and IAM/resource policies for authorization.

## Using Message Attributes Inconsistently

### Anti-pattern

Publishing events with inconsistent or missing message attributes.

For example:

```python
# Publisher A
MessageAttributes={
    "event_type": {
        "DataType": "String",
        "StringValue": "order.created",
    }
}

# Publisher B
MessageAttributes={
    "eventType": {
        "DataType": "String",
        "StringValue": "order.created",
    }
}
```

A subscription filtering on `event_type` will not match the second message.

### Why it is problematic

- Subscribers silently miss events that do not match their filters.
- Naming inconsistencies create routing defects.
- Missing attributes can cause unexpected filtering.
- Different publishers may implement incompatible conventions.

### Recommended approach

Define a shared event publishing contract.

```python
def build_message_attributes(event: dict) -> dict:
    return {
        "event_type": {
            "DataType": "String",
            "StringValue": event["event_type"],
        },
        "schema_version": {
            "DataType": "Number",
            "StringValue": str(event["schema_version"]),
        },
        "producer": {
            "DataType": "String",
            "StringValue": event["producer"],
        },
    }
```

Use consistent attribute names and data types across publishers.

### Additional considerations

- Message attributes count toward the SNS message size limit.
- Filter policies must match the actual attribute types.
- Attribute-based filtering is useful for stable routing metadata.
- Body-based filtering is useful when routing depends on nested JSON properties.
- Test both matching and non-matching events.

**Production recommendation:** Centralize event attribute construction and validate routing metadata before publishing.

## Treating SNS Publish Success as Consumer Success

### Anti-pattern

Using the response from `sns.publish()` as proof that downstream processing completed successfully.

```python
response = sns.publish(
    TopicArn=topic_arn,
    Message=message,
)

return {
    "status": "processed",
    "message_id": response["MessageId"],
}
```

The response confirms acceptance by SNS, not successful execution by subscribers.

### Why it is problematic

A message can be accepted by SNS but fail later because:

- A subscription endpoint is unavailable.
- A subscription lacks the required permissions.
- A Lambda invocation is rejected.
- An HTTP endpoint returns unsuccessful responses.
- An SQS consumer repeatedly fails.
- A downstream database or external API is unavailable.

### Recommended approach

Track the lifecycle of an event across the system.

```text
CREATED
   |
   v
PUBLISHED
   |
   v
DELIVERED_TO_SUBSCRIPTION
   |
   v
RECEIVED_BY_CONSUMER
   |
   v
BUSINESS_PROCESSING
   |
   v
PROCESSED
```

Not every state is directly observable through SNS. Implement application-level tracking where business completion visibility is required.

Use:

- Stable event IDs.
- Correlation IDs.
- Structured logs.
- Consumer processing metrics.
- Distributed tracing.
- Durable processing records where necessary.

For critical workflows, expose a business-level status endpoint or queryable processing record instead of interpreting SNS publish acceptance as completion.

**Production recommendation:** Separate message publication status, subscription delivery status, and business processing status.

## Ignoring Transactional Outbox Requirements

### Anti-pattern

Updating a database record and publishing an SNS event as two independent operations.

```python
order.status = "CONFIRMED"
order.save()

sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(event),
)
```

There is no atomic transaction spanning a relational database transaction and an SNS publish operation.

### Why it is problematic

Consider these failure scenarios:

| Failure | Result |
|---|---|
| Database update succeeds, SNS publish fails | Business state changes without an event |
| SNS publish succeeds, application crashes | Retry may publish a duplicate |
| Network timeout occurs | Publisher may not know whether SNS accepted the message |

### Recommended approach

Use the transactional outbox pattern.

```mermaid
flowchart TD
    A[Business Request] --> B[Database Transaction]
    B --> C[Update Business Record]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[SNS Topic]
    G --> H[Subscribers]
    F --> I[Mark Outbox Event Published]
```

Example schema:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id VARCHAR(128) NOT NULL,
    event_type VARCHAR(128) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    attempts INTEGER NOT NULL DEFAULT 0
);
```

The application writes the business update and outbox record in the same database transaction. A background worker publishes pending events and records successful publication.

The publisher must tolerate duplicates. For example, SNS may accept a message immediately before the worker crashes, leaving the outbox record unpublished. A retry can publish the same logical event again.

**Production recommendation:** Use an outbox for reliable database-to-event publication and idempotent consumers for duplicate protection.

## Configuring Retries Without Understanding Failure Boundaries

### Anti-pattern

Assuming that SNS retry policies, SQS retries, and application retries solve the same problem.

They operate at different stages.

### Failure boundaries

| Failure location | Relevant mechanism |
|---|---|
| Publisher cannot publish to SNS | Application retry and outbox |
| SNS cannot deliver to subscription endpoint | SNS subscription delivery policy and subscription DLQ where supported |
| SQS consumer fails processing | Visibility timeout, receive count, and SQS DLQ |
| Lambda asynchronous execution fails | Lambda asynchronous retry and failure destinations or DLQ |
| External API temporarily unavailable | Application-level retry and provider idempotency |

### Why it is problematic

- Retries can happen at multiple layers.
- Excessive retries can amplify downstream failures.
- Retry storms can overload databases and external APIs.
- Messages may be repeatedly processed without fixing permanent failures.
- Teams may configure an SNS subscription DLQ while overlooking the consumer's SQS DLQ.

### Recommended approach

Design retries according to the component responsible for the failure.

For an SNS-to-SQS architecture:

```text
SNS Topic
    |
    v
SQS Main Queue
    |
    v
Consumer
    |
    +---- Success ----> Delete Message
    |
    +---- Failure ----> Message Becomes Visible Again
                            |
                            v
                    Receive Count Exceeded
                            |
                            v
                       SQS DLQ
```

Use exponential backoff with jitter for application-level retries where appropriate.

```python
import random


def calculate_retry_delay(
    attempt: int,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
) -> float:
    exponential_delay = min(
        max_delay,
        base_delay * (2 ** attempt),
    )

    return random.uniform(0, exponential_delay)
```

Classify failures before retrying:

- Transient failures: retry with bounded backoff.
- Permanent validation failures: reject or quarantine.
- Unsupported schema versions: route for investigation.
- Downstream outages: apply backpressure and controlled retries.

**Production recommendation:** Assign retry ownership to each failure boundary and monitor retry volume independently.

## Using DLQs Without an Operational Recovery Process

### Anti-pattern

Creating a dead-letter queue and assuming that failed messages will automatically recover.

A DLQ is a diagnostic and isolation mechanism. It is not a complete recovery strategy.

### Why it is problematic

- Messages can remain in the DLQ indefinitely.
- Root causes may remain unresolved.
- Replaying messages can reproduce the same failures.
- Duplicate business operations can occur during replay.
- Message retention limits can cause eventual loss of recoverable messages.

### Recommended approach

Define a complete DLQ lifecycle.

```mermaid
flowchart TD
    A[Message Delivery or Processing Failure] --> B[Dead-Letter Queue]
    B --> C[Alarm and Investigation]
    C --> D[Inspect Message and Failure Reason]
    D --> E{Root Cause Resolved?}
    E -- No --> C
    E -- Yes --> F[Validate Replay Safety]
    F --> G[Controlled Redrive]
    G --> H[Monitor Processing]
```

Distinguish the two common DLQ types:

| DLQ type | Captures |
|---|---|
| SNS subscription DLQ | SNS cannot successfully deliver a notification to the subscribed endpoint |
| SQS consumer DLQ | A message reaches SQS but repeatedly fails consumer processing |

Operational requirements:

- Alarm on DLQ message count and message age.
- Preserve enough logs and metadata to diagnose failures.
- Record replay activity for auditing.
- Validate consumer idempotency before replay.
- Control replay rate to avoid overwhelming downstream systems.
- Define ownership and escalation procedures.
- Account for queue retention limits.

**Production recommendation:** A DLQ without monitoring, ownership, investigation, and replay procedures is an incomplete reliability design.

## Ignoring HTTP/S Subscription Security

### Anti-pattern

Accepting incoming SNS HTTP/S notifications without validating their authenticity.

```python
@app.post("/sns/events")
async def receive_event(request: Request):
    payload = await request.json()

    await process_event(payload)

    return {"status": "accepted"}
```

This accepts requests without proving that they originated from the expected SNS topic.

### Why it is problematic

- Attackers may submit forged notifications.
- Unauthorized callers may trigger business operations.
- Subscription confirmation requests may be abused.
- Replayed notifications may cause duplicate processing.

### Recommended approach

For HTTP/S subscriptions:

- Use HTTPS.
- Validate SNS message signatures using AWS's documented verification procedure.
- Validate the expected topic ARN.
- Validate message type and expected structure.
- Handle subscription confirmation securely.
- Avoid blindly following URLs supplied in untrusted payloads.
- Implement idempotent processing.
- Apply appropriate request size and rate limits.

SNS signature verification should follow the official AWS algorithm and certificate URL validation rules. Do not implement a simplified custom signature check.

For critical processing, persist the notification durably before returning a successful response. Perform business processing asynchronously where appropriate.

**Production recommendation:** Treat an HTTP/S SNS endpoint as a public integration boundary requiring authentication, validation, replay protection, and operational monitoring.

## Ignoring Subscriber Backpressure

### Anti-pattern

Allowing publishers to generate events faster than downstream services can process them.

```text
SNS Topic
    |
    v
SQS Queue
    |
    v
Consumer
    |
    v
Overloaded PostgreSQL Database
```

Adding more consumers without considering downstream capacity can increase database contention, connection exhaustion, and external API throttling.

### Why it is problematic

- Queue depth increases continuously.
- Message age grows.
- Database connection pools become exhausted.
- Downstream APIs throttle requests.
- Consumer scaling can amplify failures rather than resolve them.

### Recommended approach

Treat consumer throughput and downstream capacity as separate constraints.

For SNS-to-SQS architectures:

- Monitor visible messages and oldest message age.
- Scale consumers based on backlog and processing capacity.
- Limit worker concurrency.
- Configure database connection pools.
- Apply rate limits to external APIs.
- Use bounded retries and backoff.
- Apply admission control when downstream dependencies are unhealthy.

A simplified capacity relationship:

\[
\text{Backlog Growth Rate}
=
\text{Incoming Rate}
-
\text{Processing Rate}
\]

If incoming traffic consistently exceeds processing capacity, the backlog grows regardless of temporary scaling adjustments.

**Production recommendation:** Scale consumers according to sustainable downstream throughput, not queue depth alone.

## Using FIFO Topics Without Understanding Ordering Constraints

### Anti-pattern

Choosing an SNS FIFO topic because the application requires globally ordered messages.

FIFO ordering is scoped to message groups, not automatically guaranteed as one global business sequence across all consumers and processing operations.

### Why it is problematic

- Different message groups can be processed independently.
- Parallel consumers can complete business operations in a different order.
- Deduplication has a bounded window.
- FIFO-compatible subscription requirements constrain architecture choices.
- External side effects are not made exactly-once by FIFO delivery.

### Recommended approach

Choose message groups based on the entity whose events must be ordered.

Example:

```text
SNS FIFO Topic
    |
    +---- MessageGroupId: order-1001
    |          |
    |          +---- order.created
    |          +---- order.confirmed
    |          +---- order.shipped
    |
    +---- MessageGroupId: order-1002
               |
               +---- order.created
               +---- order.confirmed
```

For an order-processing system, `order_id` may be an appropriate message group identifier.

Use FIFO only when ordering and deduplication requirements justify its constraints. Ensure the downstream processing model preserves the required ordering semantics.

**Production recommendation:** Define the ordering boundary explicitly and validate it across publication, delivery, consumption, and business processing.

## Treating Cross-Region SNS as Automatic Disaster Recovery

### Anti-pattern

Assuming that creating an SNS topic in another AWS Region automatically replicates messages and subscriptions.

SNS topics and subscriptions are regional resources. Cross-Region disaster recovery requires explicit architecture.

### Why it is problematic

- A regional outage can make regional messaging resources unavailable.
- Topic configuration does not automatically establish message replication.
- Subscribers and IAM permissions may not exist in the recovery Region.
- Failover can create duplicate or missing business events if publication state is not coordinated.

### Recommended approach

Design cross-Region messaging deliberately.

Consider:

- Replicating required topic and subscription infrastructure through IaC.
- Configuring regional SQS queues and consumer permissions.
- Defining publisher failover behavior.
- Using an outbox or durable event store to support recovery.
- Maintaining stable event IDs across Regions.
- Testing failover and recovery procedures.
- Defining RTO and RPO requirements.

Do not assume that duplicating infrastructure alone guarantees message continuity. The application must define how events are recovered, replayed, and deduplicated.

**Production recommendation:** Treat cross-Region messaging as an explicit disaster recovery workflow, not an automatic SNS capability.

## Ignoring Monitoring and Event Delivery Metrics

### Anti-pattern

Monitoring only whether the SNS topic exists or whether the publisher's API call succeeds.

A healthy publisher does not guarantee healthy subscribers or successful business processing.

### Why it is problematic

A subscriber may fail silently while publishing continues successfully. Queue backlogs can grow, delivery failures can increase, and business operations can become delayed.

### Recommended approach

Monitor SNS, SQS, and application-level processing independently.

| Layer | Useful signals |
|---|---|
| Publisher | Publish failures, retries, outbox backlog |
| SNS | Published messages, delivery failures, filtered messages |
| SQS | Visible messages, in-flight messages, oldest message age |
| Consumer | Processing failures, processing duration, throughput |
| DLQ | Message count, oldest message age, redrive activity |
| Business workflow | Event completion latency, failed business operations |

Common CloudWatch SNS metrics include:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`
- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsFilteredOut-InvalidAttributes`
- `PublishSize`

Metric availability and dimensions vary by protocol and configuration. Do not interpret missing metric data as proof that the value is zero.

Use structured logs containing event identifiers and correlation identifiers.

```python
import logging

logger = logging.getLogger(__name__)


def log_event_processing(
    event: dict,
    status: str,
) -> None:
    logger.info(
        "SNS event processing completed",
        extra={
            "event_id": event["event_id"],
            "event_type": event["event_type"],
            "status": status,
            "correlation_id": event.get("correlation_id"),
        },
    )
```

**Production recommendation:** Monitor the complete event lifecycle, including business completion, rather than relying exclusively on SNS metrics.

## Overusing Direct Lambda Subscriptions

### Anti-pattern

Subscribing every Lambda workload directly to SNS, even when processing is long-running, requires controlled concurrency, or needs a durable consumer backlog.

### Why it is problematic

- SNS delivery and Lambda asynchronous execution have separate failure behavior.
- Lambda asynchronous retries do not provide the same control as an SQS consumer workflow.
- Large backlogs and processing rates may be harder to manage.
- Downstream systems can become overloaded.
- Failure investigation may require understanding multiple retry and failure mechanisms.

### Recommended approach

Choose the integration based on processing requirements.

| Requirement | Recommended integration |
|---|---|
| Lightweight event-triggered operation | SNS to Lambda |
| Controlled processing rate | SNS to SQS to Lambda |
| Long-running worker | SNS to SQS to ECS or another worker |
| Independent subscriber backlog | Separate SQS queue per subscriber |
| Explicit consumer visibility and deletion | SQS-based processing |

For SNS-to-SQS-to-Lambda, configure the event source mapping's batch size, visibility timeout, concurrency, and partial batch failure handling appropriately.

**Production recommendation:** Use direct Lambda subscriptions for simple workloads. Prefer SQS buffering when explicit backlog management and consumer-side control are important.

## Publishing Events Before They Are Durable

### Anti-pattern

Publishing an event before the corresponding business transaction has committed.

```python
sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(event),
)

order.status = "CONFIRMED"
order.save()
```

Subscribers may process an event referring to a business state that has not yet been committed.

### Why it is problematic

- Consumers can observe inconsistent state.
- A database transaction may later roll back.
- Subscribers may attempt to retrieve records that do not exist.
- Event ordering and business state become difficult to reason about.

### Recommended approach

Use a transactional outbox to persist the event intent in the same transaction as the business update.

If an outbox is not used, publishing after commit can reduce premature delivery but still leaves a failure window between the database commit and SNS publication.

For Django, `transaction.on_commit()` can be useful for lightweight post-commit actions, but it does not provide durable publication if the process crashes after the database commit.

**Production recommendation:** Use a transactional outbox when losing an event after a successful business transaction is unacceptable.

## Not Testing Subscription Filtering and Delivery Behavior

### Anti-pattern

Testing only that a message can be published to an SNS topic.

A successful publish does not prove that the intended subscribers receive the correct events.

### Why it is problematic

- Filter policies may not match actual message attributes.
- Subscription confirmation may be incomplete.
- Queue policies may block SNS delivery.
- Raw message delivery may change the consumer payload format.
- Endpoint-specific delivery failures may go unnoticed.

### Recommended approach

Test the complete publication and subscription path.

| Test case | Expected behavior |
|---|---|
| Valid matching event | Intended subscriber receives event |
| Non-matching event | Subscriber does not receive event |
| Missing routing attribute | Event follows defined filtering behavior |
| Invalid attribute type | Validation or filtering behavior is verified |
| Unauthorized publisher | Publish is denied |
| Incorrect queue policy | SNS delivery failure is detected |
| Consumer processing failure | Retry and DLQ behavior is verified |
| Duplicate event | Business operation executes once |
| Unsupported schema version | Consumer handles it safely |
| Oversized message | Publisher rejects or handles it before publish |

Include integration tests against AWS test resources for behavior that local mocks cannot accurately reproduce.

**Production recommendation:** Validate the entire event lifecycle, not merely the SNS publish API call.

## Anti-Pattern Reference Table

| Anti-pattern | Production impact | Recommended alternative |
|---|---|---|
| Using SNS as a queue | Insufficient consumer-side control | SNS with SQS |
| Sharing one queue across independent consumers | Consumers compete for messages | One queue per logical consumer |
| Creating excessive topics | Operational and policy complexity | Domain-oriented topic boundaries |
| Assuming exactly-once processing | Duplicate business operations | Stable event IDs and idempotency |
| Publishing internal database models | Tight coupling and schema instability | Versioned event contracts |
| Sending large payloads | Message-size failures | S3 references |
| Using filters for security | Unauthorized access | IAM and resource policies |
| Inconsistent message attributes | Incorrect event routing | Shared publishing contract |
| Treating publish success as processing success | False business status | End-to-end lifecycle tracking |
| Skipping transactional outbox | Lost or duplicated events | Transactional outbox |
| Uncontrolled retries | Retry storms and overload | Failure-specific retry policies |
| Ignoring DLQ operations | Unrecovered messages | Monitoring and controlled replay |
| Unvalidated HTTP/S notifications | Forged or replayed requests | Signature and topic validation |
| Ignoring backpressure | Downstream overload | Bounded concurrency and rate limits |
| Misunderstanding FIFO | Incorrect ordering assumptions | Explicit message-group design |
| Assuming automatic cross-Region recovery | Incomplete DR | Explicit regional failover design |
| Monitoring only SNS publishing | Undetected subscriber failures | End-to-end monitoring |
| Overusing direct Lambda subscriptions | Limited processing control | SQS buffering where appropriate |
| Publishing before transaction durability | Inconsistent business state | Transactional outbox |
| Testing only publish operations | Undetected delivery defects | End-to-end integration tests |

## Production Design Review Checklist

### Architecture

- [ ] SNS topics represent meaningful business distribution boundaries.
- [ ] Independent consumers have independent subscriptions and queues where broadcast semantics are required.
- [ ] SNS and SQS responsibilities are clearly separated.
- [ ] Direct Lambda subscriptions are used only when their delivery and execution model is appropriate.
- [ ] FIFO is used only when ordering requirements justify its constraints.

### Event contracts

- [ ] Every event has a stable application-generated event ID.
- [ ] Event types and schema versions are explicit.
- [ ] Message attributes follow a shared naming and typing convention.
- [ ] Events do not expose internal database representations.
- [ ] Large payloads are stored in S3 with controlled references.
- [ ] Event schemas are validated before publication.

### Reliability

- [ ] Consumers are idempotent.
- [ ] Database changes and processed-event records are transactionally consistent.
- [ ] Transactional outbox is implemented where required.
- [ ] Retry policies match individual failure boundaries.
- [ ] SNS subscription DLQs and SQS consumer DLQs are configured appropriately.
- [ ] DLQ investigation and replay procedures are documented.
- [ ] Consumer backpressure and downstream capacity are controlled.

### Security

- [ ] Publisher IAM permissions are restricted to required topics.
- [ ] Topic policies restrict unauthorized publishing and subscription management.
- [ ] SQS queue policies restrict SNS delivery to expected topic ARNs.
- [ ] KMS encryption and key permissions are configured where required.
- [ ] HTTP/S notifications use HTTPS and SNS signature validation.
- [ ] Sensitive data is minimized in event payloads.

### Operations

- [ ] SNS delivery metrics are monitored.
- [ ] SQS backlog and message age are monitored.
- [ ] Consumer processing failures and latency are measured.
- [ ] DLQ alarms and ownership are established.
- [ ] Event IDs and correlation IDs appear in structured logs.
- [ ] Integration and failure-injection tests cover delivery behavior.
- [ ] Infrastructure is managed through version-controlled IaC.
- [ ] Cross-Region recovery requirements are explicitly designed and tested.

## Key Takeaways

- SNS is a pub/sub distribution service, not a substitute for SQS when consumers require durable buffering and controlled processing.
- Design independent subscriptions and queues for consumers that must each receive every event.
- Assume duplicate delivery and implement idempotency using stable application-generated event IDs.
- Treat event schemas, IAM policies, retry boundaries, DLQs, and monitoring as core production architecture concerns.
- Use transactional outbox patterns and end-to-end integration tests to protect event publication and delivery reliability.