# 06- Architecture Scenario Questions

## Overview

Amazon Simple Notification Service (SNS) is commonly used as the event distribution layer in distributed backend architectures. It decouples event producers from consumers and enables one published event to reach multiple independent subscribers.

In production systems, SNS architecture decisions involve more than selecting a topic and creating subscriptions. Engineers must consider delivery guarantees, consumer isolation, ordering, filtering, retries, idempotency, security, observability, and failure recovery.

This document covers practical architecture scenarios involving SNS and its integration with SQS, Lambda, EventBridge, API services, and other AWS components.

## Designing an Event-Driven Microservices Architecture

### Scenario

You are building an e-commerce platform with the following services:

- Order Service
- Payment Service
- Inventory Service
- Notification Service
- Analytics Service

When an order is created, multiple services must react independently.

How would you design this architecture using SNS?

### Recommended architecture

Use an SNS topic to distribute the `order.created` event to independent SQS queues.

```mermaid
flowchart TD
    API[Order API] --> DB[(PostgreSQL)]
    DB --> OUTBOX[Transactional Outbox]
    OUTBOX --> PUB[Outbox Publisher]
    PUB --> SNS[SNS Topic: order-events]

    SNS --> Q1[SQS: payment-queue]
    SNS --> Q2[SQS: inventory-queue]
    SNS --> Q3[SQS: notification-queue]
    SNS --> Q4[SQS: analytics-queue]

    Q1 --> P[Payment Service]
    Q2 --> I[Inventory Service]
    Q3 --> N[Notification Service]
    Q4 --> A[Analytics Service]
```

### Message flow

1. The Order Service receives an API request.
2. It creates the order and an outbox event in the same PostgreSQL transaction.
3. An outbox publisher reads pending events.
4. The publisher sends the event to the SNS topic.
5. SNS independently delivers the event to each SQS subscription.
6. Each service consumes messages from its own queue.
7. Each service processes the event independently and records its processing state.

### Why SNS with SQS?

SNS provides broadcast distribution, while SQS provides durable buffering and independent consumption.

| Requirement | Component |
|---|---|
| Event distribution | SNS |
| Independent consumer buffering | SQS |
| Durable business transaction | PostgreSQL |
| Reliable database-to-event publication | Transactional outbox |
| Asynchronous processing | SQS workers |
| Duplicate protection | Consumer idempotency |

### Production considerations

- Use a separate SQS queue for every independent consumer.
- Configure a DLQ for each queue.
- Use stable event IDs for idempotency.
- Keep event payloads small.
- Version event schemas.
- Monitor SNS delivery and SQS processing independently.
- Do not assume that successful SNS delivery means successful business processing.

### Interview follow-up

**Q: Why not publish directly from the Order Service to every SQS queue?**

Direct publishing couples the producer to the number and identity of consumers. SNS centralizes event distribution and allows subscribers to be added without changing the producer.

**Q: Why not use one SQS queue for every service?**

A shared queue implements competing-consumer behavior. Messages are distributed among consumers rather than broadcast to every service. Independent queues are required when every service must receive every event.

## Handling Database-to-SNS Dual-Write Problems

### Scenario

An API creates an order in PostgreSQL and then publishes an event to SNS.

Consider this implementation:

```python
order = Order.objects.create(
    customer_id=customer_id,
    total_amount=total_amount,
)

sns_client.publish(
    TopicArn=topic_arn,
    Message=json.dumps({
        "event_type": "order.created",
        "order_id": str(order.id),
    }),
)
```

What happens if the database transaction succeeds but the SNS publishing operation fails?

The order exists, but downstream services never receive the event.

What happens if SNS accepts the event but the application fails before recording the publication result?

The application may retry and publish the event again.

### Problem

The database write and SNS publish are two independent operations. They do not participate in one atomic transaction.

This is the dual-write problem.

### Recommended solution: Transactional outbox

Persist the business change and event record in the same database transaction.

```mermaid
sequenceDiagram
    participant API as Order API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant SNS as SNS Topic

    API->>DB: Begin transaction
    API->>DB: Insert order
    API->>DB: Insert outbox event
    API->>DB: Commit transaction
    O->>DB: Fetch unpublished events
    O->>SNS: Publish event
    SNS-->>O: Message accepted
    O->>DB: Mark event as published
```

### Example database model

```python
import uuid

from django.db import models


class OutboxEvent(models.Model):
    event_id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False,
    )
    event_type = models.CharField(max_length=150)
    payload = models.JSONField()
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    attempts = models.PositiveIntegerField(default=0)
```

### Example transaction

```python
from django.db import transaction


@transaction.atomic
def create_order(customer_id: int, total_amount: str):
    order = Order.objects.create(
        customer_id=customer_id,
        total_amount=total_amount,
    )

    OutboxEvent.objects.create(
        event_type="order.created",
        payload={
            "order_id": str(order.id),
            "customer_id": customer_id,
            "total_amount": total_amount,
        },
    )

    return order
```

A separate publisher reads unpublished events and publishes them to SNS.

### Reliability considerations

The publisher must handle the possibility that SNS accepts a message but the publisher crashes before updating `published_at`.

The event may be published again after recovery.

Therefore:

- Use stable event IDs.
- Make consumers idempotent.
- Use bounded retries with backoff.
- Monitor old unpublished outbox records.
- Use row locking or another coordination mechanism when multiple publishers operate concurrently.
- Retain publication history according to operational and audit requirements.

### Interview question

**Q: Does the transactional outbox guarantee exactly-once delivery to SNS?**

No. It guarantees that the business transaction and event record are committed atomically. Publication can still be repeated if the publisher crashes after SNS accepts a message but before recording success. Consumers must implement idempotency.

## Supporting Different Consumer Processing Speeds

### Scenario

Your SNS topic has three subscribers:

- Payment Service processes messages quickly.
- Notification Service processes messages slowly.
- Analytics Service performs expensive batch processing.

How do you prevent slow consumers from affecting faster consumers?

### Recommended architecture

Use one SQS queue per consumer.

```mermaid
flowchart TD
    P[Publisher] --> SNS[SNS Topic]
    SNS --> Q1[SQS Payment]
    SNS --> Q2[SQS Notification]
    SNS --> Q3[SQS Analytics]

    Q1 --> W1[Payment Workers]
    Q2 --> W2[Notification Workers]
    Q3 --> W3[Analytics Workers]
```

Each queue maintains its own backlog and consumer scaling behavior.

### Why this works

SNS delivers messages independently to each subscription. Once delivered to SQS, the queue buffers messages until its consumers process them.

A slow Notification Service increases the notification queue backlog without directly blocking Payment Service consumers.

### Scaling strategy

| Consumer | Scaling approach |
|---|---|
| Payment | Scale workers based on queue depth and processing latency |
| Notification | Use bounded concurrency and provider rate limits |
| Analytics | Use batch processing and larger message batches where appropriate |

### Production considerations

- Configure separate visibility timeouts.
- Use independent DLQs.
- Set appropriate retention periods.
- Monitor oldest-message age.
- Apply backpressure to external dependencies.
- Avoid unbounded worker concurrency.
- Ensure consumers are idempotent.

### Interview question

**Q: Does SNS guarantee that every subscriber finishes processing before the next subscriber receives the event?**

No. SNS distributes notifications independently. Subscriber delivery and downstream processing are not coordinated into a global sequence.

## Implementing Event Filtering for Multiple Business Domains

### Scenario

A central SNS topic receives events from several services:

- `order.created`
- `order.cancelled`
- `payment.completed`
- `payment.failed`
- `inventory.reserved`

Each subscriber needs only a subset of these events.

How would you avoid creating unnecessary topics for every event type?

### Recommended solution

Use SNS subscription filter policies.

Publish a consistent event type through message attributes.

Example:

```python
import json

sns_client.publish(
    TopicArn=topic_arn,
    Message=json.dumps({
        "event_id": "evt-1001",
        "order_id": "ord-2001",
        "status": "created",
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created",
        },
        "domain": {
            "DataType": "String",
            "StringValue": "orders",
        },
    },
)
```

### Example subscription filter policy

The Payment Service receives payment-related events.

```json
{
  "domain": [
    "payments"
  ]
}
```

The Order Analytics Service receives order events.

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

### Architecture

```mermaid
flowchart TD
    P[Multiple Publishers] --> SNS[SNS Domain Events Topic]
    SNS -->|domain = payments| PQ[Payment Queue]
    SNS -->|event_type = order.*| OQ[Order Analytics Queue]
    SNS -->|domain = inventory| IQ[Inventory Queue]
```

### Advantages

- Reduces unnecessary message delivery.
- Simplifies subscriber routing.
- Allows independent consumer subscriptions.
- Avoids creating a separate topic for every event when a shared topic is appropriate.

### Limitations

- Filtering does not provide authorization.
- Incorrect or missing attributes can silently exclude events.
- Filter policy changes can alter delivery behavior.
- A filtered-out message is not delivered to that subscription's DLQ.

### Production considerations

- Standardize event attributes across publishers.
- Use schema validation before publishing.
- Test filter policies in deployment pipelines.
- Monitor filtered notification metrics.
- Use separate topics when security boundaries, ownership, or operational requirements justify them.

### Interview question

**Q: What happens when an event does not match an SNS subscription filter policy?**

SNS does not deliver the event to that subscription. The event is not treated as a failed endpoint delivery and is not sent to the subscription DLQ.

## Designing Reliable HTTP Webhook Delivery

### Scenario

A third-party application exposes an HTTP webhook endpoint. Your system must deliver order events to it through SNS.

The endpoint occasionally experiences:

- Network timeouts.
- HTTP 5xx responses.
- Deployment downtime.
- Slow processing.
- Duplicate requests.

How would you design reliable delivery?

### Recommended architecture

```mermaid
flowchart TD
    P[Publisher] --> SNS[SNS Topic]
    SNS --> H[HTTPS Webhook]
    SNS --> DLQ[SNS Subscription DLQ]

    H --> V[Signature Validation]
    V --> I[Durable Inbox]
    I --> W[Async Worker]
    W --> DB[(Application Database)]
    W --> EXT[External Business Operation]
```

### Webhook processing strategy

The endpoint should:

1. Receive the SNS notification.
2. Validate the SNS signature.
3. Verify the expected topic ARN.
4. Validate the notification structure.
5. Persist the event in a durable inbox.
6. Return a successful HTTP response after persistence.
7. Process the business operation asynchronously.

This prevents long-running business logic from delaying the SNS delivery response.

### Why use a durable inbox?

Suppose the webhook performs a payment reconciliation operation before returning HTTP success.

If the operation takes 20 seconds and the endpoint times out, SNS may retry the notification. The original request might still complete, resulting in duplicate processing.

Persisting the event first separates notification acceptance from business processing.

### Reliability considerations

- Configure an SNS HTTP/S delivery retry policy appropriate to the endpoint.
- Configure an SNS subscription DLQ for exhausted delivery retries.
- Use an application-level retry mechanism for failures after durable acceptance.
- Use stable event IDs for deduplication.
- Make business operations idempotent.
- Monitor webhook latency and failure rates.

### Important distinction

An SNS subscription DLQ handles failures delivering notifications to the HTTP/S endpoint.

It does not handle failures that occur later inside the webhook's background worker.

Those failures require application-level retry handling or another durable processing mechanism.

### Interview question

**Q: If the webhook returns HTTP 200 but fails to process the business operation later, will SNS retry the notification?**

No. SNS considers the notification successfully delivered when the endpoint acknowledges it. Failures after durable acceptance must be handled by the application's own processing and retry mechanisms.

## Handling Duplicate Notifications

### Scenario

Your Payment Service receives the same `order.created` event multiple times.

The service must not create multiple payment records or charge a customer more than once.

How would you handle duplicate notifications?

### Why duplicates occur

SNS Standard topics provide at-least-once delivery. Duplicate notifications are possible.

Duplicates can also occur because of:

- Publisher retries.
- Outbox publisher crashes.
- Consumer crashes before acknowledging an SQS message.
- Visibility timeout expiration.
- Network failures.
- Application-level retry logic.

### Recommended solution: Durable idempotency

Every event should contain a stable event ID.

Example:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "order_id": "ord-2001"
}
```

Create a database table with a unique constraint on the event ID.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Consumer processing

The event record and business operation should be committed in the same database transaction.

```python
from django.db import IntegrityError, transaction


def process_order_created(event: dict) -> None:
    event_id = event["event_id"]

    try:
        with transaction.atomic():
            ProcessedEvent.objects.create(
                event_id=event_id,
            )

            create_payment_record(
                order_id=event["order_id"],
            )

    except IntegrityError:
        if ProcessedEvent.objects.filter(
            event_id=event_id
        ).exists():
            return

        raise
```

In a production implementation, isolate the unique-constraint violation with an appropriate database savepoint or use an atomic insert strategy such as `INSERT ... ON CONFLICT DO NOTHING`. Avoid treating every integrity error as a duplicate.

### External payment providers

Database idempotency alone cannot guarantee that an external payment operation happens once.

Use the event ID or a stable business-operation key as the provider's idempotency key when supported.

For example:

```python
payment_provider.charge(
    customer_id=customer_id,
    amount=amount,
    idempotency_key=f"order-payment:{order_id}",
)
```

### Interview question

**Q: Does SNS FIFO eliminate the need for consumer idempotency?**

No. FIFO provides ordering within message groups and bounded deduplication behavior. It does not guarantee exactly-once business processing across databases, external APIs, or arbitrary consumer failures.

## Designing Ordered Order Processing

### Scenario

An order generates the following events:

1. `order.created`
2. `payment.completed`
3. `order.confirmed`
4. `order.shipped`

The Order Service must process these events in the correct order.

Would you use an SNS Standard topic or FIFO topic?

### Recommended solution

Use SNS FIFO with SQS FIFO subscriptions when ordered delivery is a hard requirement.

Set the message group ID to the business entity identifier.

Example:

```python
sns_client.publish(
    TopicArn=fifo_topic_arn,
    Message=json.dumps({
        "event_id": "evt-1002",
        "event_type": "order.confirmed",
        "order_id": "ord-2001",
    }),
    MessageGroupId="ord-2001",
    MessageDeduplicationId="evt-1002",
)
```

### Ordering model

```mermaid
flowchart TD
    O1[Order ord-2001] --> G1[Message Group ord-2001]
    O2[Order ord-2002] --> G2[Message Group ord-2002]

    G1 --> Q[SQS FIFO Queue]
    G2 --> Q

    Q --> W[Consumer Workers]
```

Messages within a message group preserve their ordering. Different message groups can be processed independently.

### Why use order ID as the group ID?

Using the order ID creates an ordering boundary for each order.

This allows:

- Sequential processing for one order.
- Parallel processing across different orders.
- Better concurrency than using one global message group.

### Limitations

- A single message group can become a throughput bottleneck.
- FIFO ordering does not guarantee global ordering across groups.
- A failed message can block subsequent messages in its group until it is resolved or moved to a DLQ.
- Deduplication is bounded and does not replace application idempotency.

### Interview question

**Q: What happens if all messages use the same MessageGroupId?**

They belong to one ordering group. This can significantly restrict parallel processing because messages in that group must preserve their order.

## Handling Poison Messages and Failed Consumers

### Scenario

The Inventory Service receives an event that consistently causes a processing exception.

Repeated retries are consuming worker capacity and preventing successful processing.

How would you design failure handling?

### Recommended architecture

```mermaid
flowchart TD
    SNS[SNS Topic] --> Q[SQS Inventory Queue]
    Q --> W[Inventory Worker]

    W -->|Success| ACK[Delete Message]
    W -->|Repeated Failure| DLQ[SQS Dead Letter Queue]

    DLQ --> R[Investigation and Redrive]
    R --> Q
```

### Processing lifecycle

1. The worker receives a message.
2. SQS hides the message during the visibility timeout.
3. The worker validates and processes the event.
4. On success, the worker deletes the message.
5. On failure, the message becomes visible again after the visibility timeout unless explicitly deleted.
6. After the configured receive threshold, SQS moves the message to its DLQ.

### Example queue configuration

```json
{
  "RedrivePolicy": {
    "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:inventory-dlq",
    "maxReceiveCount": "5"
  }
}
```

### SNS DLQ vs SQS DLQ

These solve different failure scenarios.

| Feature | SNS subscription DLQ | SQS consumer DLQ |
|---|---|---|
| Captures | SNS delivery failures | Consumer processing failures |
| Failure location | SNS to subscriber | SQS to application worker |
| Example | SNS cannot deliver to SQS | Worker repeatedly fails processing |
| Retry owner | SNS | SQS and consumer workflow |
| Recovery | Redrive or republish through a controlled process | Inspect and redrive messages |

### Production recommendations

- Configure both DLQ types where the architecture requires them.
- Set receive thresholds based on expected transient failures.
- Ensure visibility timeout exceeds normal processing duration.
- Monitor DLQ message counts and oldest-message age.
- Preserve original event IDs.
- Record failure reasons without exposing sensitive payload data.
- Redrive messages only after correcting the underlying problem.

### Interview question

**Q: If SNS successfully delivers a message to SQS but the worker fails, will the SNS subscription DLQ capture it?**

No. SNS delivery has already succeeded. The SQS consumer's failure-handling configuration, including its DLQ, handles that failure.

## Building a Notification Platform for Multiple Channels

### Scenario

A backend application sends customer notifications through:

- Email
- SMS
- Mobile push
- Internal webhook

Different notification channels have different rate limits and processing requirements.

How would you use SNS?

### Recommended architecture

```mermaid
flowchart TD
    APP[Application Backend] --> SNS[SNS Notification Topic]

    SNS --> EMAILQ[SQS Email Queue]
    SNS --> SMSQ[SQS SMS Queue]
    SNS --> PUSHQ[SQS Push Queue]
    SNS --> WEBHOOKQ[SQS Webhook Queue]

    EMAILQ --> EMAIL[Email Worker]
    SMSQ --> SMS[SMS Worker]
    PUSHQ --> PUSH[Push Worker]
    WEBHOOKQ --> WEBHOOK[Webhook Worker]
```

### Design reasoning

SNS distributes notification events to independent channel queues.

Each worker manages its own:

- Provider integration.
- Retry strategy.
- Rate limiting.
- Delivery status.
- Failure handling.
- Scaling configuration.

### Example event

```json
{
  "event_id": "evt-notify-1001",
  "event_type": "notification.requested",
  "notification_id": "ntf-1001",
  "customer_id": "cus-1001",
  "channels": [
    "email",
    "sms"
  ],
  "template": "order-confirmation",
  "data": {
    "order_id": "ord-2001"
  }
}
```

Use SNS filtering or separate topics to route events according to the platform's ownership and isolation requirements.

### Important design consideration

Do not use SNS delivery success as proof that an email or SMS reached the customer.

SNS may successfully deliver a notification request to an SQS queue, while the downstream worker may later fail to contact the external provider.

Track business delivery states separately:

- Requested
- Queued
- Processing
- Provider accepted
- Delivered, where provider delivery receipts are available
- Failed

### Cost and scalability

- Queue buffering absorbs temporary traffic spikes.
- Workers can scale independently.
- Provider rate limits should determine maximum concurrency.
- Monitor message age and retry volume.
- Avoid repeatedly retrying permanent provider errors.

## Handling High-Volume Event Fan-Out

### Scenario

An application publishes millions of events during peak traffic. Multiple independent services subscribe to the topic.

How would you design the architecture for scale?

### Recommended approach

```mermaid
flowchart TD
    P1[Producer Service A] --> SNS[SNS Topic]
    P2[Producer Service B] --> SNS
    P3[Producer Service C] --> SNS

    SNS --> Q1[SQS Consumer A]
    SNS --> Q2[SQS Consumer B]
    SNS --> Q3[SQS Consumer C]

    Q1 --> W1[Auto-scaled Workers A]
    Q2 --> W2[Auto-scaled Workers B]
    Q3 --> W3[Auto-scaled Workers C]
```

### Scaling considerations

**Publisher side**

- Reuse SDK clients.
- Use bounded concurrency.
- Retry transient failures with exponential backoff and jitter.
- Use stable event identifiers.
- Avoid unnecessary large payloads.
- Monitor publishing throttles and latency.

**SNS side**

- Use appropriate topic types.
- Understand service quotas for the selected Region and topic type.
- Request quota increases where necessary.
- Use subscription filtering to reduce unnecessary downstream traffic.

**Consumer side**

- Scale workers independently.
- Use queue depth and message age to drive scaling.
- Bound concurrency based on database and external provider capacity.
- Configure visibility timeouts and DLQs.
- Keep processing idempotent.

### Avoiding hot consumers

A high-throughput publisher can overwhelm a subscriber even when SNS accepts all published messages.

Use SQS buffering to absorb bursts, then scale consumers according to their actual processing capacity.

### Interview question

**Q: Does SNS automatically solve downstream consumer capacity problems?**

No. SNS provides distribution, not unlimited downstream processing capacity. Subscribers must have buffering, scaling, backpressure, and failure-handling strategies appropriate to their workloads.

## Designing Cross-Account Event Distribution

### Scenario

Your organization has separate AWS accounts:

- Account A: Order Management
- Account B: Payments
- Account C: Inventory
- Account D: Central Messaging

All applications need to exchange events without directly depending on each other's infrastructure.

### Recommended architecture

```mermaid
flowchart TD
    subgraph Orders["Account A"]
        O[Order Service]
    end

    subgraph Payments["Account B"]
        P[Payment Service]
        PQ[SQS Payment Queue]
    end

    subgraph Inventory["Account C"]
        I[Inventory Service]
        IQ[SQS Inventory Queue]
    end

    subgraph Messaging["Account D"]
        SNS[SNS Central Events Topic]
    end

    O -->|Cross-account publish| SNS
    SNS -->|Cross-account delivery| PQ
    SNS -->|Cross-account delivery| IQ
    PQ --> P
    IQ --> I
```

### Required security controls

- IAM policies for external publishers.
- SNS topic resource policies.
- SQS queue policies for SNS delivery.
- KMS key policies where customer-managed keys are used.
- Source ARN and source account restrictions.
- CloudTrail auditing.
- Separate roles for deployment and runtime access.

### Production considerations

- Centralized messaging simplifies event distribution but introduces shared infrastructure ownership.
- Establish clear topic ownership and schema governance.
- Avoid granting all accounts unrestricted publish access.
- Define account-level incident and recovery procedures.
- Test permissions from the actual runtime roles.
- Monitor delivery failures across account boundaries.

### Interview question

**Q: What is the main security challenge in cross-account SNS architectures?**

Authorization must be correct at multiple boundaries. The publisher's identity permissions, SNS topic resource policy, SQS queue resource policy, and KMS key permissions must all support the intended operation without granting broader access.

## Choosing Between SNS, SQS, EventBridge, and Kinesis

### Scenario

A team needs to select an AWS messaging service for a new microservices platform.

Which service should be used?

### Comparison

| Requirement | Recommended service | Reason |
|---|---|---|
| Broadcast one event to multiple consumers | SNS | Pub/sub fan-out |
| Durable work queue with competing consumers | SQS | Message buffering and independent workers |
| Event routing based on event patterns and targets | EventBridge | Event bus and rule-based routing |
| Ordered partitioned event streaming | Kinesis Data Streams | Shards, sequence numbers, and stream consumers |
| SNS fan-out with independent consumer buffering | SNS + SQS | Broadcast distribution plus durable queues |
| Managed delivery to supported streaming destinations | Kinesis Data Firehose | Buffered delivery to configured destinations |

### Decision flow

```mermaid
flowchart TD
    A[Messaging Requirement] --> B{Broadcast to multiple consumers?}
    B -->|Yes| C{Need independent durable queues?}
    C -->|Yes| D[SNS + SQS]
    C -->|No| E[SNS]
    B -->|No| F{Need competing workers?}
    F -->|Yes| G[SQS]
    F -->|No| H{Need event pattern routing?}
    H -->|Yes| I[EventBridge]
    H -->|No| J{Need partitioned event streaming?}
    J -->|Yes| K[Kinesis Data Streams]
    J -->|No| L[Evaluate Other Services]
```

### Important architectural distinction

SNS and SQS solve different problems:

- SNS distributes notifications.
- SQS buffers work for consumers.
- EventBridge routes events using event patterns and targets.
- Kinesis Data Streams supports partitioned streaming and replay within its configured retention period.

These services can be combined rather than treated as mutually exclusive alternatives.

## Implementing an Order Processing Saga

### Scenario

An order workflow contains several independent operations:

1. Create order.
2. Reserve inventory.
3. Process payment.
4. Confirm order.
5. Send notification.

If payment fails after inventory has been reserved, the system must release the reservation.

How would you implement this workflow using SNS?

### Recommended architecture

Use SNS for event distribution and a saga orchestrator or dedicated workflow service to coordinate business state transitions.

```mermaid
flowchart TD
    O[Order Created] --> SNS[SNS Topic]
    SNS --> IQ[Inventory Queue]
    IQ --> I[Inventory Service]
    I -->|InventoryReserved| S[Saga Orchestrator]

    S --> PQ[Payment Queue]
    PQ --> P[Payment Service]

    P -->|PaymentSucceeded| S
    P -->|PaymentFailed| S

    S -->|Success| C[Confirm Order]
    S -->|Failure| R[Release Inventory]
    C --> N[Notification Event]
```

### Why use a saga?

A distributed transaction across independent microservices is generally not appropriate for ordinary database transactions.

A saga coordinates multiple local transactions and uses compensating actions when a workflow cannot complete.

### Example state model

| State | Event | Next action |
|---|---|---|
| `ORDER_CREATED` | `InventoryReserved` | Request payment |
| `INVENTORY_RESERVED` | `PaymentSucceeded` | Confirm order |
| `INVENTORY_RESERVED` | `PaymentFailed` | Release inventory |
| `PAYMENT_COMPLETED` | `OrderConfirmed` | Send notification |
| `COMPENSATING` | `InventoryReleased` | Mark workflow failed |

### Production considerations

- Use a durable saga state store.
- Give each workflow a correlation ID.
- Make every command and event idempotent.
- Define timeout and compensation behavior.
- Handle delayed and out-of-order events.
- Keep business state transitions explicit.
- Avoid relying on SNS message ordering for workflow correctness.

### Interview question

**Q: Can SNS alone coordinate a distributed saga?**

SNS distributes events but does not manage workflow state or compensation. A dedicated orchestrator or choreography-based design is required to coordinate the business process.

## Designing Disaster Recovery for SNS-Based Architectures

### Scenario

Your production Region experiences a major outage. The messaging architecture must recover without losing critical business events.

How would you design disaster recovery?

### Recommended approach

Disaster recovery must account for more than SNS topic availability.

Consider:

- Publisher availability.
- Topic configuration.
- Subscription configuration.
- SQS queues and DLQs.
- KMS keys and permissions.
- Application databases.
- Consumer deployment.
- Event retention and replay.

### Architecture

```mermaid
flowchart TD
    subgraph Primary["Primary Region"]
        PDB[(Primary Database)]
        PSNS[SNS Topic]
        PQ[SQS Queue]
        PDB --> PSNS
        PSNS --> PQ
    end

    subgraph Recovery["Recovery Region"]
        RDB[(Recovery Database)]
        RSNS[SNS Topic]
        RQ[SQS Queue]
        RDB --> RSNS
        RSNS --> RQ
    end

    PDB -.->|Database replication or recovery| RDB
    PDB -.->|Archived events| S3[S3 Event Archive]
    S3 -.->|Controlled replay| RSNS
```

### Recovery strategy

1. Define recovery time objective (RTO) and recovery point objective (RPO).
2. Provision equivalent SNS and SQS infrastructure in the recovery Region.
3. Replicate or back up business data and required event records.
4. Store critical event history in durable storage when replay is required.
5. Replicate or recreate KMS and access policies.
6. Deploy application workers and validate dependencies.
7. Switch publishers and consumers through a controlled failover process.
8. Reconcile events and business state after recovery.

### Important considerations

- SNS topics are Region-specific.
- Do not assume SNS automatically replicates topic messages across Regions.
- SQS queues and their configurations must be designed for the recovery Region.
- KMS keys and permissions require separate planning.
- Cross-Region event replay must preserve event IDs and idempotency.
- Avoid publishing the same event independently to both Regions without a clear active-active deduplication strategy.

### Interview question

**Q: Does SNS automatically provide cross-Region disaster recovery?**

No. SNS is a regional service. Cross-Region recovery requires an explicit architecture for event replication or replay, infrastructure provisioning, security configuration, and application failover.

## Designing Observability for SNS-Based Systems

### Scenario

Messages are being published successfully, but customers report that order notifications are delayed.

How would you investigate the problem?

### Recommended monitoring architecture

```mermaid
flowchart TD
    SNS[SNS Topic] --> Q[SQS Queue]
    Q --> W[Worker]
    W --> DB[(Application Database)]

    SNS --> SM[ SNS CloudWatch Metrics]
    Q --> QM[SQS CloudWatch Metrics]
    W --> AM[Application Metrics]

    SM --> DASH[Operational Dashboard]
    QM --> DASH
    AM --> DASH

    DASH --> ALERT[CloudWatch Alarms]
```

### Investigation sequence

**Check SNS delivery**

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`

Determine whether SNS is successfully delivering notifications to the subscription.

**Check SQS backlog**

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`

Determine whether messages are accumulating in the queue.

**Check consumer health**

- Worker availability.
- Processing latency.
- Exception rate.
- Database query latency.
- External provider response times.
- Retry count.
- DLQ message count.

### Recommended application metrics

| Metric | Purpose |
|---|---|
| `event_processing_latency_seconds` | Processing duration |
| `event_processing_failures_total` | Failed processing attempts |
| `event_duplicate_count` | Duplicate events detected |
| `outbox_pending_events` | Events awaiting publication |
| `outbox_oldest_event_age_seconds` | Publication delay |
| `consumer_retry_count` | Retry behavior |
| `business_event_completion_latency_seconds` | End-to-end business delay |

### Production recommendation

Include the following identifiers in structured logs and traces:

- `event_id`
- `correlation_id`
- `causation_id`
- `event_type`
- `aggregate_id`
- `publisher`
- `consumer`

These identifiers make it possible to trace an event across the publisher, SNS, SQS, and downstream services.

### Interview question

**Q: SNS reports successful delivery, but the application is not processing messages. Where would you investigate?**

Inspect the SQS queue backlog, worker health, visibility timeout, consumer exceptions, database connectivity, and downstream dependencies. SNS delivery success only confirms that the subscriber endpoint accepted the notification.

## Common Architecture Mistakes

| Mistake | Impact | Better approach |
|---|---|---|
| Using one SQS queue for independent broadcast consumers | Consumers compete instead of each receiving a copy | Create one queue per independent subscriber |
| Publishing directly after a database commit without an outbox | Events can be lost or duplicated | Use a transactional outbox |
| Assuming SNS guarantees exactly-once business processing | Duplicate side effects | Implement durable idempotency |
| Using SNS Standard when strict per-entity ordering is required | Events may arrive out of order | Evaluate SNS FIFO and SQS FIFO |
| Using one FIFO message group for all traffic | Limits parallelism | Partition by business entity |
| Treating SNS delivery as business completion | Downstream failures remain undetected | Track consumer processing state |
| Configuring only an SNS subscription DLQ | Consumer failures remain unhandled | Configure SQS consumer DLQs separately |
| Processing expensive work inside HTTP webhooks | Slow responses and repeated deliveries | Persist to a durable inbox and process asynchronously |
| Using filters as security controls | Unauthorized subscribers may still access data | Enforce IAM and resource policies |
| Ignoring event schema evolution | Consumer compatibility failures | Version and validate event schemas |
| Treating SNS as a workflow orchestrator | Missing state and compensation handling | Use a saga orchestrator or workflow service |
| Assuming automatic cross-Region replication | Recovery gaps | Design explicit replication and replay |

## Key Takeaways

- Use SNS for event distribution and separate SQS queues for independent, durable consumer processing.
- Use the transactional outbox pattern to prevent database-to-message dual-write failures, and make consumers idempotent.
- Choose SNS FIFO with SQS FIFO when per-message-group ordering is required; do not assume global ordering or exactly-once business execution.
- Design delivery retries, DLQs, webhook validation, security policies, and observability around each failure boundary.
- Treat disaster recovery, event replay, schema evolution, and saga coordination as explicit architectural responsibilities rather than automatic SNS capabilities.