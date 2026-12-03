# 01- Core SNS Interview Questions

## Overview

Amazon Simple Notification Service (SNS) is a fully managed publish-subscribe messaging service used to distribute messages from publishers to multiple subscribers. It enables asynchronous communication between services without requiring publishers to know how individual consumers are implemented or deployed.

SNS is commonly used in event-driven architectures, microservices, notification platforms, and distributed backend systems. It is particularly useful when one business event must be delivered independently to multiple downstream systems.

For backend engineers, understanding SNS requires more than knowing how to publish a message. Interviews frequently cover topic design, subscription behavior, delivery guarantees, filtering, retries, dead-letter queues, security, and SNS integration with SQS and Lambda.

## Core SNS Architecture

SNS follows a publisher-topic-subscriber model.

- **Publisher:** Produces a message and publishes it to a topic.
- **Topic:** Logical communication channel that distributes published messages.
- **Subscription:** Connects a consumer endpoint to a topic.
- **Subscriber:** Receives and processes messages delivered through the subscription.

```mermaid
flowchart TD
    P1[Order Service]
    P2[Payment Service]
    T[SNS Topic: Order Events]

    P1 --> T
    P2 --> T

    T --> S1[SQS: Inventory Queue]
    T --> S2[SQS: Notification Queue]
    T --> L[Lambda: Analytics]
    T --> H[HTTPS Endpoint]
```

A publisher sends a message to an SNS topic. SNS evaluates its subscriptions and attempts to deliver the message to eligible endpoints.

The publisher does not need to know whether subscribers use SQS, Lambda, HTTPS, email, SMS, or another supported endpoint.

### Why use SNS?

SNS addresses several distributed-system problems:

- Direct service-to-service communication creates tight coupling.
- A publisher should not need to manage every consumer's availability.
- Multiple systems may need to react to the same business event.
- Consumers should be independently deployable and scalable.
- Adding a new consumer should not require modifying the publisher.

### Typical use cases

| Use case | SNS application |
|---|---|
| Microservice event distribution | Broadcast business events to independent services |
| Order processing | Notify inventory, billing, and notification services |
| Operational alerts | Distribute application and infrastructure alerts |
| User notifications | Deliver email, SMS, and mobile push notifications |
| Event-driven processing | Trigger Lambda functions and downstream workflows |
| Multi-system integration | Distribute events to HTTP/S endpoints and SQS queues |

## SNS Topics

### What is an SNS topic?

A topic is a logical endpoint to which publishers send messages. Subscribers register interest in a topic and receive messages according to the subscription configuration.

Topics provide a stable communication contract between publishers and consumers.

### Standard and FIFO topics

SNS supports Standard and FIFO topic types.

| Feature | Standard topic | FIFO topic |
|---|---|---|
| Ordering | Best-effort ordering | Ordering within a message group |
| Delivery | At-least-once delivery semantics | Supports deduplication and ordered delivery |
| Throughput | Designed for high-throughput distribution | Subject to FIFO throughput quotas |
| Deduplication | No FIFO deduplication mechanism | Content-based or explicit deduplication |
| Message groups | Not supported | Supported |
| Naming | Standard topic name | Topic name must end with `.fifo` |
| Typical use | Notifications and independent event consumers | Workloads requiring ordered event processing |

Standard topics are appropriate for most event-distribution workloads where consumers can tolerate duplicates and ordering variations.

FIFO topics are appropriate when ordered processing within a business entity or message group is required.

FIFO deduplication has a bounded five-minute deduplication interval. It does not provide exactly-once execution of arbitrary downstream business operations.

### When should you use FIFO topics?

Use FIFO topics when:

- Related events must be delivered in order within a message group.
- Duplicate publication within the deduplication interval must be suppressed.
- Downstream consumers depend on ordered event sequences.

For example, an order lifecycle might contain:

```text
ORDER_CREATED
ORDER_CONFIRMED
ORDER_SHIPPED
ORDER_DELIVERED
```

Using a stable order identifier as the message group ID allows related events to be grouped for ordered delivery.

```python
import boto3

sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn="arn:aws:sns:ap-south-1:123456789012:order-events.fifo",
    Message='{"event_id":"evt-1001","event_type":"ORDER_CREATED"}',
    MessageGroupId="order-5001",
    MessageDeduplicationId="evt-1001",
)

print(response["MessageId"])
```

### Important FIFO considerations

- Ordering is scoped to a message group, not globally across all groups.
- A single message group can limit parallel processing.
- Deduplication is not a substitute for application-level idempotency.
- Consumer failures and downstream side effects still require explicit recovery design.
- FIFO delivery does not guarantee exactly-once business processing.

## SNS Subscriptions

A subscription connects a topic to a supported endpoint.

### Supported subscription protocols

| Protocol | Typical use |
|---|---|
| Amazon SQS | Durable asynchronous message processing |
| AWS Lambda | Event-driven function execution |
| HTTP/HTTPS | External service integration |
| Email | Operational notifications |
| Email-JSON | Structured email notifications |
| SMS | Mobile text notifications |
| Application | Mobile push notifications |
| Firehose | Delivery to supported streaming destinations |

### SNS with SQS

SNS-to-SQS integration is one of the most important patterns in AWS messaging architecture.

SNS distributes an event to multiple SQS queues. Each queue independently buffers messages for its consumer.

```mermaid
flowchart TD
    P[Order Service]
    T[SNS Topic]

    P --> T

    T --> Q1[SQS Inventory Queue]
    T --> Q2[SQS Billing Queue]
    T --> Q3[SQS Notification Queue]

    Q1 --> C1[Inventory Worker]
    Q2 --> C2[Billing Worker]
    Q3 --> C3[Notification Worker]
```

This architecture provides:

- Independent consumer processing.
- Separate queue retention and visibility timeout configuration.
- Consumer-specific retry policies.
- Independent dead-letter queues.
- Backpressure isolation.
- Independent scaling and deployment.

A critical distinction is that multiple consumers sharing one SQS queue compete for messages. They do not each receive a copy.

For broadcast delivery, use separate SQS queues subscribed to the SNS topic.

### SNS with Lambda

SNS can invoke Lambda functions when messages are published to a subscribed topic.

Typical use cases include:

- Sending notifications.
- Updating search indexes.
- Triggering lightweight data processing.
- Starting asynchronous workflows.

Production considerations:

- Lambda concurrency must be sufficient for incoming traffic.
- Function failures require retry and failure-destination planning.
- Business operations should be idempotent.
- Long-running workloads may be better handled through SNS-to-SQS-to-Lambda architecture.

### SNS with HTTP/S

SNS can deliver notifications to HTTP or HTTPS endpoints.

For HTTPS subscriptions, the endpoint must confirm the subscription before SNS begins normal message delivery.

The application should:

- Validate SNS message signatures.
- Handle subscription confirmation securely.
- Process notification types correctly.
- Return successful HTTP responses only after the message has been durably accepted.
- Avoid performing long-running business operations inside the request handler.

An HTTP success response does not necessarily mean the downstream business workflow has completed.

## Message Publishing

### Publish API

The `Publish` API sends a message to an SNS topic.

Important request fields include:

| Parameter | Purpose |
|---|---|
| `TopicArn` | Target SNS topic |
| `Message` | Message payload |
| `Subject` | Optional subject for supported notification protocols |
| `MessageAttributes` | Application metadata used for filtering and routing |
| `MessageGroupId` | FIFO message group |
| `MessageDeduplicationId` | FIFO deduplication identifier |

### Python publishing example

A production-oriented publisher should use structured payloads, stable application event identifiers, explicit serialization, and appropriate error handling.

```python
import json
import logging
from datetime import datetime, timezone
from uuid import uuid4

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sns = boto3.client("sns", region_name="ap-south-1")

TOPIC_ARN = "arn:aws:sns:ap-south-1:123456789012:order-events"


def publish_order_event(order_id: str, customer_id: str) -> str:
    event = {
        "event_id": str(uuid4()),
        "event_type": "ORDER_CREATED",
        "schema_version": 1,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
        "producer": "order-service",
        "data": {
            "order_id": order_id,
            "customer_id": customer_id,
        },
    }

    try:
        response = sns.publish(
            TopicArn=TOPIC_ARN,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "ORDER_CREATED",
                },
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        logger.exception(
            "SNS publication failed for order_id=%s",
            order_id,
        )
        raise
```

This example assumes the caller has already handled the consistency problem between committing the order and publishing its event.

For reliable database-to-event publication, use a transactional outbox rather than relying on an ordinary database transaction followed by an SNS call.

### What does a successful Publish response mean?

A successful `Publish` response indicates that SNS accepted the publication request and returned a message identifier.

It does not prove that:

- Every subscriber received the message.
- Every subscriber processed the message.
- Every downstream database transaction succeeded.
- Every external API call completed successfully.

Delivery and processing must be monitored separately.

## Message Attributes and Filtering

### What are message attributes?

Message attributes are structured metadata associated with an SNS message.

They allow subscribers to filter messages without parsing the complete payload.

Example:

```python
response = sns.publish(
    TopicArn=TOPIC_ARN,
    Message=json.dumps({
        "event_id": "evt-1001",
        "event_type": "ORDER_CREATED",
        "data": {
            "order_id": "order-5001",
        },
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "ORDER_CREATED",
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production",
        },
    },
)
```

### What is a subscription filter policy?

A filter policy determines which messages a subscription should receive.

SNS supports filtering based on message attributes or message body, depending on the subscription's filter policy scope.

For example, an inventory subscription might receive only order-related events.

```json
{
  "event_type": [
    "ORDER_CREATED",
    "ORDER_CONFIRMED"
  ]
}
```

A subscription using attribute-based filtering evaluates the corresponding message attributes. A subscription configured for body-based filtering evaluates the JSON message body.

### Why use filtering?

Without filtering, every subscriber may receive every message and must implement its own routing logic.

Filtering reduces unnecessary delivery and consumer processing.

### Production considerations

- Treat filter policies as routing rules, not authorization controls.
- Test filter policies against representative payloads.
- Keep message attribute names and types consistent.
- Understand the subscription filter scope.
- Monitor changes to filter policies because they can change which events consumers receive.
- Do not assume a filtered-out message represents a delivery failure.

## SNS Delivery Semantics

Delivery semantics describe how SNS attempts to deliver messages to subscribers.

### Standard topics

Standard SNS topics provide at-least-once delivery semantics for supported delivery protocols. Duplicate notifications are possible.

Ordering is best-effort and should not be treated as a business guarantee.

### FIFO topics

FIFO topics support ordered delivery within message groups and deduplication within a bounded interval.

They still do not guarantee exactly-once execution of arbitrary consumer-side operations.

### Delivery behavior by endpoint

Delivery behavior and retry policies depend on the subscription protocol.

| Endpoint | Delivery consideration |
|---|---|
| SQS | SNS delivers messages to the subscribed queue |
| Lambda | Invocation failures are subject to SNS delivery and retry behavior |
| HTTP/S | Endpoint response and delivery retry policy determine delivery outcome |
| Email | Delivery depends on the email delivery infrastructure |
| SMS | Delivery depends on supported carrier and messaging infrastructure |

### How should consumers handle duplicates?

Consumers should implement application-level idempotency.

For example, use a stable `event_id` generated by the producer and persist processed event identifiers in a database.

A unique database constraint can prevent duplicate business operations even when the same event is delivered more than once.

## Retry Strategies and Dead-Letter Queues

SNS retries delivery when supported endpoints fail to accept messages.

The retry policy depends on the endpoint protocol and its delivery configuration.

For HTTP/S subscriptions, SNS supports configurable delivery retry policies. Other endpoint types have protocol-specific delivery behavior.

### What is an SNS subscription DLQ?

A subscription dead-letter queue captures messages that SNS cannot successfully deliver to a subscribed endpoint after its delivery attempts are exhausted.

For supported subscription configurations, the DLQ is an SQS queue.

```mermaid
flowchart TD
    P[Publisher]
    T[SNS Topic]
    S[Subscription]
    E[Subscriber Endpoint]
    D[Subscription DLQ]

    P --> T
    T --> S
    S --> E

    E -->|Delivery failure| S
    S -->|Retry exhausted| D
```

### SNS DLQ versus SQS consumer DLQ

These two mechanisms solve different problems.

| Feature | SNS subscription DLQ | SQS consumer DLQ |
|---|---|---|
| Failure stage | SNS cannot deliver to the endpoint | Consumer repeatedly fails processing a delivered message |
| Managed by | SNS subscription redrive policy | SQS queue redrive policy |
| Typical destination | SQS queue | SQS queue |
| Example | HTTP endpoint unavailable | Worker crashes while processing an order |
| Recovery | Inspect and redrive failed deliveries | Investigate and redrive failed messages |

In an SNS-to-SQS architecture, both mechanisms may be needed.

- The SNS subscription DLQ handles failure to deliver into the target SQS queue.
- The SQS consumer DLQ handles failures after the message reaches the queue.

### Production recovery strategy

A DLQ should be treated as an operational recovery mechanism, not an automatic guarantee of successful processing.

A recovery process should:

1. Alert when messages enter the DLQ.
2. Inspect failure reasons and affected event types.
3. Identify whether the problem is transient, permanent, or caused by a schema change.
4. Correct the underlying issue.
5. Replay messages through a controlled process.
6. Ensure consumers remain idempotent.
7. Record replay outcomes for auditing.

## Message Size and Event Design

SNS supports messages up to 256 KiB.

Large payloads should generally be stored in Amazon S3, with SNS carrying a reference to the object.

Example event:

```json
{
  "event_id": "evt-1001",
  "event_type": "DOCUMENT_UPLOADED",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:00:00Z",
  "data": {
    "document_id": "doc-5001",
    "bucket": "application-documents",
    "key": "documents/doc-5001.json",
    "version_id": "object-version-id"
  }
}
```

### Event schema best practices

A stable event envelope should contain:

| Field | Purpose |
|---|---|
| `event_id` | Stable application-level event identifier |
| `event_type` | Business event classification |
| `schema_version` | Contract version |
| `occurred_at` | Event occurrence timestamp |
| `producer` | Originating service |
| `correlation_id` | Cross-service request correlation |
| `data` | Business event payload |

Use explicit schema versioning and define compatibility rules before changing event structures.

Consumers should tolerate additive changes where the contract permits them and reject unsupported incompatible versions deliberately.

## SNS Security

SNS security combines IAM identity policies, topic resource policies, encryption, and secure subscriber configuration.

### IAM permissions

Publishers should receive only the permissions required to publish to specific topics.

Example publisher policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  ]
}
```

Avoid broad permissions such as `sns:*` or unrestricted topic resources.

### Topic resource policies

Topic policies control which AWS principals and services can access a topic.

For cross-account publishing, configure both:

- An identity policy allowing the publisher to call `sns:Publish`.
- A topic resource policy allowing the external account or principal.

Use conditions such as `aws:SourceArn` and `aws:SourceAccount` where appropriate for service-to-service access.

### Encryption

SNS supports encryption at rest using AWS KMS.

For customer-managed KMS keys:

- Grant required key permissions to publishing and delivery principals.
- Apply least-privilege key policies.
- Monitor key usage and access.
- Avoid disabling or deleting keys while encrypted messages may still require access.

Encryption does not replace IAM authorization or application-level data protection.

### HTTPS endpoint security

For HTTP/S subscriptions:

- Use HTTPS.
- Validate SNS message signatures.
- Handle subscription confirmation securely.
- Avoid blindly fetching arbitrary confirmation URLs.
- Validate request content and expected topic identity.
- Protect endpoints against replay and unauthorized requests.

## Monitoring and Observability

SNS monitoring should cover publication, delivery, failures, and downstream processing.

### Important CloudWatch metrics

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages published |
| `NumberOfNotificationsDelivered` | Number of successful notification deliveries |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out |
| `NumberOfNotificationsRedrivenToDlq` | Number of notifications moved to a subscription DLQ |
| `NumberOfNotificationsFailedToRedriveToDlq` | Number of failed DLQ redrive attempts |

Metric availability depends on the endpoint protocol and SNS configuration.

### Application-level observability

CloudWatch SNS metrics alone cannot establish whether downstream business processing succeeded.

Instrument consumers with:

- Event processing success and failure counts.
- Duplicate event counts.
- Processing duration.
- Retry counts.
- DLQ depth and oldest-message age.
- External dependency failures.
- Correlation IDs and event IDs.

Use structured logging and distributed tracing to follow an event across publishers and subscribers.

## SNS Integration with Python Backend Services

A common backend architecture uses Django or FastAPI to accept requests, PostgreSQL to persist business data, and SNS to distribute events.

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI Service
    participant DB as PostgreSQL
    participant O as Outbox Worker
    participant SNS as SNS Topic
    participant Q as SQS Queue
    participant W as Consumer Worker

    Client->>API: Create order
    API->>DB: Insert order and outbox event
    DB-->>API: Transaction committed
    API-->>Client: Order accepted
    O->>DB: Read pending outbox event
    O->>SNS: Publish event
    SNS->>Q: Deliver notification
    Q->>W: Receive message
    W->>DB: Apply idempotent business update
    W->>Q: Delete message
    O->>DB: Mark outbox event published
```

The outbox pattern prevents the application from losing an event when a database transaction commits but publication fails.

The outbox worker can retry publication. Because publication outcomes can be ambiguous, consumers must still handle duplicates.

### Common integration responsibilities

| Component | Responsibility |
|---|---|
| Django/FastAPI | Validate requests and execute business operations |
| PostgreSQL | Persist business state and outbox records |
| Outbox worker | Publish committed events |
| SNS | Distribute events to subscribers |
| SQS | Buffer messages independently for consumers |
| Consumer worker | Process messages with idempotency |
| CloudWatch | Monitor delivery and operational health |

## Important AWS CLI Commands

Create a Standard topic:

```bash
aws sns create-topic \
  --name order-events \
  --region ap-south-1
```

Create a FIFO topic:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes FifoTopic=true \
  --region ap-south-1
```

List topics:

```bash
aws sns list-topics \
  --region ap-south-1
```

Publish a message:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events \
  --message '{"event_id":"evt-1001","event_type":"ORDER_CREATED"}' \
  --region ap-south-1
```

List subscriptions:

```bash
aws sns list-subscriptions \
  --region ap-south-1
```

Inspect a topic:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events \
  --region ap-south-1
```

## Common Interview Questions

### What is Amazon SNS?

Amazon SNS is a managed publish-subscribe messaging service that distributes messages from publishers to multiple subscribers through topics.

### What is the difference between SNS and SQS?

SNS is primarily used for message distribution and fan-out. SQS is primarily used for durable asynchronous message buffering and competing-consumer processing.

SNS can publish to multiple SQS queues so independent consumers receive their own copies of an event.

### Can SNS deliver a message to multiple subscribers?

Yes. SNS supports fan-out delivery to multiple subscriptions associated with a topic, subject to each subscription's configuration and delivery behavior.

### What is the difference between Standard and FIFO SNS topics?

Standard topics provide high-throughput distribution with best-effort ordering and possible duplicates. FIFO topics support ordering within message groups and bounded deduplication.

### Does SNS guarantee exactly-once delivery?

No. Standard SNS delivery is at-least-once, and duplicates can occur. FIFO deduplication is bounded and does not guarantee exactly-once business processing.

Consumers should implement idempotency.

### What happens when an SNS subscriber is unavailable?

SNS applies endpoint-specific delivery retry behavior. If delivery continues to fail and a subscription DLQ is configured and supported, the failed notification can be moved to that SQS queue after retries are exhausted.

### What is an SNS subscription filter policy?

A filter policy determines which messages a subscription receives based on message attributes or message body, depending on the configured filter policy scope.

### What is the difference between SNS and EventBridge?

SNS provides topic-based publish-subscribe distribution. EventBridge provides event-bus routing using rules and event patterns, with integrations designed for event-driven application and AWS service architectures.

### What is the purpose of SNS with SQS?

SNS with SQS enables fan-out while allowing each consumer to process messages independently. SQS provides buffering, visibility timeout, consumer-controlled deletion, and queue-level dead-letter handling.

### Does SNS guarantee message ordering?

Standard topics provide best-effort ordering. FIFO topics support ordering within message groups, but not global ordering across all groups.

### What is the transactional outbox pattern?

The transactional outbox pattern stores business changes and corresponding event records in the same database transaction. A separate worker publishes pending events to SNS, reducing the risk of database and message publication inconsistency.

### How should a backend service handle duplicate SNS messages?

Use a stable application event ID and durable idempotency storage. Enforce uniqueness at the database level and commit the idempotency record with the corresponding business operation.

### How do you monitor SNS failures?

Use CloudWatch delivery metrics, subscription DLQ metrics, delivery status logs where supported, and application-level processing metrics. Monitor downstream processing separately from SNS delivery.

## Key Takeaways

- SNS is a managed publish-subscribe service designed for asynchronous event distribution and fan-out across independent subscribers.
- Standard and FIFO topics have different ordering and deduplication behavior; neither removes the need for application-level idempotency.
- SNS-to-SQS is a common production architecture because it combines fan-out with independent buffering, retries, and consumer scaling.
- Subscription filtering, endpoint-specific retries, DLQs, IAM policies, and KMS encryption are important production design considerations.
- Senior-level SNS knowledge requires understanding event contracts, transactional outbox patterns, delivery failures, observability, and downstream recovery.