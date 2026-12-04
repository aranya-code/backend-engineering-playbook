# 01- Topic and Subscription Design

## Overview

Amazon Simple Notification Service (SNS) is a fully managed publish/subscribe messaging service used to distribute messages from publishers to multiple subscribers.

SNS decouples message producers from consumers. A publisher sends a message to a topic, and SNS delivers that message to the topic's configured subscriptions.

This model is useful when multiple independent backend services need to react to the same business event without requiring the producer to know about individual consumers.

For example, when an order is created, several services may need to perform independent operations:

- An inventory service reserves stock.
- A payment service initiates payment processing.
- A notification service sends an order confirmation.
- An analytics service records the event.

Without pub/sub messaging, the order service would need to call every downstream service directly. This introduces tight coupling, dependency failures, and deployment coordination.

SNS provides a distribution layer between publishers and subscribers.

## SNS Architecture

SNS uses three primary components:

- **Publisher:** Application or AWS service that publishes a message.
- **Topic:** Logical communication channel that receives published messages.
- **Subscription:** Configuration connecting a topic to an endpoint that receives messages.

```mermaid
flowchart TD
    P[Publisher: Order Service] --> T[SNS Topic: order-events]

    T --> S1[SQS Subscription: Inventory Queue]
    T --> S2[SQS Subscription: Payment Queue]
    T --> S3[Lambda Subscription: Notification Handler]
    T --> S4[HTTPS Subscription: Analytics Service]

    S1 --> C1[Inventory Consumer]
    S2 --> C2[Payment Consumer]
    S3 --> C3[Notification Processing]
    S4 --> C4[Analytics API]
```

The publisher sends one message to the topic. SNS handles distribution to the configured subscriptions.

Each subscriber receives an independent delivery attempt. A failure at one subscriber does not inherently prevent SNS from delivering to other subscribers.

However, successful delivery to a subscriber does not guarantee successful completion of its downstream business operation. For example, successful delivery to SQS does not mean the SQS consumer has processed the message.

## Topics

A topic is the central resource in SNS pub/sub architecture.

It provides a logical destination to which publishers send messages.

### Why Topics Exist

Without topics, publishers would need to maintain knowledge of every consumer endpoint.

This creates tight coupling:

```text
Order Service
    |
    +--> Inventory Service
    +--> Payment Service
    +--> Notification Service
    +--> Analytics Service
```

Adding a new consumer would require modifying the publisher.

With SNS:

```text
Order Service
    |
    v
SNS Topic
    |
    +--> Inventory
    +--> Payment
    +--> Notification
    +--> Analytics
```

The publisher only needs to know the topic ARN.

### Topic Naming

Use names that communicate business purpose rather than implementation details.

Examples:

```text
order-events
payment-events
customer-notifications
inventory-updates
shipment-events
```

For larger systems, establish a consistent naming convention:

```text
<domain>-<event-category>-<environment>
```

Examples:

```text
orders-events-production
payments-events-staging
inventory-updates-development
```

For FIFO topics, the topic name must end with `.fifo`.

Avoid embedding frequently changing deployment details or individual consumer names in a shared topic name.

### Topic Types

SNS supports Standard and FIFO topics.

| Characteristic | Standard topic | FIFO topic |
|---|---|---|
| Delivery model | At-least-once | At-least-once |
| Ordering | Best effort | Ordered within message groups |
| Deduplication | No topic-level FIFO deduplication | Deduplication within a bounded interval |
| Throughput | High scalability | FIFO throughput quotas apply |
| Message groups | Not supported | Supported |
| Use case | General event distribution | Workloads requiring ordered event delivery |

#### Standard Topics

Standard topics are appropriate for most event-driven architectures.

Characteristics:

- High throughput and scalability.
- At-least-once delivery.
- Best-effort ordering.
- Messages can be delivered more than once.
- Subscribers must tolerate duplicate events.

Use Standard topics when consumers can process events independently and strict ordering is not required.

#### FIFO Topics

FIFO topics are designed for applications requiring ordered message delivery and deduplication.

Important characteristics:

- Messages are ordered within a message group.
- Deduplication uses a bounded five-minute deduplication interval.
- Throughput is subject to FIFO quotas and configuration.
- Subscribers must still implement idempotent business processing.

FIFO does not guarantee exactly-once execution of arbitrary downstream business operations.

For example, a payment consumer might receive an event, charge a payment provider, and crash before acknowledging the event. The event can be delivered again, so the payment operation still requires an idempotency mechanism.

## Topic Design Strategies

Topic boundaries determine how publishers and subscribers communicate.

A poorly designed topic structure creates unnecessary coupling, excessive subscriptions, and difficult operational ownership.

### Domain-Based Topics

Organize topics around business domains.

Example:

```text
orders-events
payments-events
inventory-events
shipping-events
customers-events
```

Advantages:

- Clear ownership.
- Easier access control.
- Independent lifecycle management.
- Better monitoring and incident isolation.
- Easier discovery for new consumers.

This approach works well in microservice architectures where each domain owns its business events.

### Event-Type-Based Topics

An alternative is creating separate topics for individual event types.

```text
order-created
order-cancelled
order-shipped
order-refunded
```

Advantages:

- Clear event-specific subscriptions.
- Simple routing.
- Different security and retention-related operational policies can be applied through separate resources.

Limitations:

- Large numbers of topics.
- More infrastructure configuration.
- Increased deployment and policy management.
- Greater operational overhead.

Use separate topics when event types have meaningfully different ownership, security, routing, or operational requirements.

### Shared Domain Topic

A domain topic can distribute multiple related event types.

Example:

```text
orders-events
    |
    +--> order.created
    +--> order.updated
    +--> order.cancelled
    +--> order.refunded
```

Publish an event envelope containing an explicit event type.

```json
{
  "event_id": "evt-20261127-001",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:30:00Z",
  "data": {
    "order_id": "ord-1042",
    "customer_id": "cus-208",
    "total_amount": 1499.00,
    "currency": "INR"
  }
}
```

Consumers can use subscription filter policies to receive only relevant event types.

This approach reduces topic proliferation while preserving logical event separation.

## Subscription Architecture

A subscription connects an SNS topic to a destination endpoint.

SNS supports several subscription protocols.

| Protocol | Destination | Typical use case |
|---|---|---|
| `sqs` | Amazon SQS queue | Reliable asynchronous processing |
| `lambda` | AWS Lambda function | Serverless event processing |
| `https` | HTTPS endpoint | External service integration |
| `http` | HTTP endpoint | Non-production or controlled internal integration |
| `email` | Email address | Operational notifications |
| `email-json` | JSON email endpoint | Structured notification delivery |
| `sms` | Mobile phone number | Text notifications |
| `application` | Mobile push application endpoint | Mobile push notifications |
| `firehose` | Amazon Data Firehose delivery stream | Streaming delivery to supported destinations |

Choose the protocol based on the delivery and processing requirements.

### SNS to SQS

SNS-to-SQS is a common production architecture.

SNS distributes an event to multiple queues, and each queue independently buffers messages for its consumer.

```mermaid
flowchart TD
    P[Order Service] --> T[SNS Topic]
    T --> Q1[Inventory SQS Queue]
    T --> Q2[Payment SQS Queue]
    T --> Q3[Notification SQS Queue]

    Q1 --> C1[Inventory Consumer]
    Q2 --> C2[Payment Consumer]
    Q3 --> C3[Notification Consumer]

    Q1 --> D1[Inventory DLQ]
    Q2 --> D2[Payment DLQ]
    Q3 --> D3[Notification DLQ]
```

Advantages:

- Independent consumer processing.
- Queue-based buffering.
- Consumer-controlled polling.
- Visibility timeout and retry behavior.
- Independent dead-letter queues.
- Better isolation from temporary consumer outages.

Each subscriber should generally have its own queue when every consumer must receive every event.

A shared SQS queue represents competing consumers, not broadcast delivery.

### SNS to Lambda

SNS can invoke Lambda functions directly.

This is useful for lightweight event processing and serverless workflows.

Considerations:

- Lambda concurrency limits.
- Retry and delivery behavior.
- Function timeout.
- Duplicate invocation handling.
- Failure destinations and dead-letter configuration supported by the integration.
- Processing and downstream dependency limits.

For workloads requiring independent buffering and consumer-controlled processing, SNS-to-SQS-to-Lambda provides an additional queue boundary.

### SNS to HTTPS

SNS can deliver messages to public HTTPS endpoints.

Typical use cases include external integrations and webhook-style event delivery.

Considerations:

- Subscription confirmation.
- Endpoint availability.
- HTTP response handling.
- Delivery retries.
- Message signature validation.
- Idempotent endpoint processing.
- Network security and request authentication.

An HTTPS endpoint should validate SNS message signatures before trusting the message contents.

## Subscription Confirmation

Some subscription protocols require endpoint confirmation.

For HTTP/S subscriptions, SNS sends a subscription confirmation request containing a confirmation token and a URL.

The endpoint must confirm the subscription before SNS begins normal message delivery.

Typical lifecycle:

```mermaid
sequenceDiagram
    participant A as Application
    participant S as SNS
    participant E as HTTPS Endpoint

    A->>S: Subscribe endpoint
    S->>E: SubscriptionConfirmation
    E->>E: Validate confirmation request
    E->>S: ConfirmSubscription
    S-->>A: Subscription active
    S->>E: Notification messages
```

Do not automatically confirm subscriptions without validating that the request originates from SNS and belongs to the expected topic.

Subscription confirmation URLs should not be blindly fetched from untrusted requests because this can introduce server-side request forgery risks.

## Subscription Ownership and Boundaries

Subscriptions should reflect consumer ownership and business responsibilities.

For example:

| Subscriber | Responsibility | Recommended endpoint |
|---|---|---|
| Inventory service | Reserve inventory | Inventory SQS queue |
| Payment service | Authorize payment | Payment SQS queue |
| Notification service | Send confirmation | Notification SQS queue |
| Analytics service | Record business events | Analytics SQS queue or Firehose |
| Operational monitoring | Detect critical events | Lambda or notification endpoint |

Recommended practices:

- Give each independent business consumer its own subscription.
- Avoid sharing queues between unrelated broadcast consumers.
- Assign ownership for topic and subscription configuration.
- Document the purpose of every subscription.
- Remove obsolete subscriptions through controlled infrastructure changes.
- Separate production and non-production topics.

## Message Envelope Design

A consistent message envelope makes event processing predictable across services.

A recommended structure includes:

| Field | Purpose |
|---|---|
| `event_id` | Stable application-level identifier |
| `event_type` | Business event classification |
| `schema_version` | Payload compatibility |
| `occurred_at` | Event creation timestamp |
| `producer` | Producing service |
| `correlation_id` | Request or workflow correlation |
| `data` | Business payload |

Example:

```json
{
  "event_id": "evt-20261127-001",
  "event_type": "payment.authorized",
  "schema_version": 1,
  "producer": "payment-service",
  "occurred_at": "2026-11-27T10:35:00Z",
  "correlation_id": "req-abc123",
  "data": {
    "payment_id": "pay-1024",
    "order_id": "ord-1042",
    "amount": 1499.00,
    "currency": "INR"
  }
}
```

Keep the envelope stable across event versions.

Avoid embedding unnecessary internal implementation details or sensitive information.

SNS Standard and FIFO topics have a maximum message size of 256 KiB. Use an S3 object reference for larger payloads.

## Message Publishing with Python

Boto3 provides the `publish` API for sending messages to SNS topics.

### Standard Topic Publishing

```python
import json
import os
import uuid
from datetime import datetime, timezone

import boto3

sns = boto3.client("sns", region_name="ap-south-1")

TOPIC_ARN = os.environ["ORDER_EVENTS_TOPIC_ARN"]


def publish_order_created(order: dict) -> str:
    event = {
        "event_id": str(uuid.uuid4()),
        "event_type": "order.created",
        "schema_version": 1,
        "occurred_at": datetime.now(timezone.utc).isoformat(),
        "data": {
            "order_id": order["id"],
            "customer_id": order["customer_id"],
            "total_amount": order["total_amount"],
            "currency": order["currency"],
        },
    }

    response = sns.publish(
        TopicArn=TOPIC_ARN,
        Message=json.dumps(event),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": "order.created",
            },
            "schema_version": {
                "DataType": "Number",
                "StringValue": "1",
            },
        },
    )

    return response["MessageId"]
```

The SNS `MessageId` identifies the published SNS message. It should not replace the application-generated `event_id` used for idempotency and business correlation.

### FIFO Topic Publishing

FIFO topics require a message group ID and support message deduplication.

```python
import json
import os

import boto3

sns = boto3.client("sns", region_name="ap-south-1")

FIFO_TOPIC_ARN = os.environ["ORDER_EVENTS_FIFO_TOPIC_ARN"]


def publish_order_event(event: dict) -> str:
    response = sns.publish(
        TopicArn=FIFO_TOPIC_ARN,
        Message=json.dumps(event),
        MessageGroupId=event["order_id"],
        MessageDeduplicationId=event["event_id"],
    )

    return response["MessageId"]
```

Use a message group ID that reflects the required ordering boundary.

For example, using `order_id` preserves ordering within each order's message group.

Deduplication IDs should remain stable when retrying the same logical event within the FIFO deduplication interval.

## Infrastructure as Code

Topic and subscription configuration should be managed through Terraform or AWS CDK rather than created manually in production.

### Terraform Standard Topic

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events-production"

  kms_master_key_id = "alias/aws/sns"
}
```

### SQS Subscription

```hcl
resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn
}
```

The SQS queue must have an appropriate queue policy allowing SNS to publish messages.

```hcl
data "aws_iam_policy_document" "inventory_queue" {
  statement {
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.inventory.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_sns_topic.orders.arn]
    }
  }
}

resource "aws_sqs_queue_policy" "inventory" {
  queue_url = aws_sqs_queue.inventory.id
  policy    = data.aws_iam_policy_document.inventory_queue.json
}
```

This policy restricts SNS publishing to the expected topic ARN.

For cross-account subscriptions, configure the required topic and queue permissions explicitly.

## Topic and Subscription Security

Topic design affects the security boundaries of the messaging architecture.

### Security Recommendations

- Use IAM roles for application publishers.
- Apply least-privilege `sns:Publish` permissions.
- Restrict topic access through topic policies.
- Use encryption at rest where required.
- Apply appropriate KMS key policies for customer-managed keys.
- Restrict subscription creation and deletion.
- Validate HTTPS subscription messages.
- Avoid publishing secrets or unnecessary personal information.
- Audit topic and subscription changes.
- Use source conditions in resource policies where appropriate.

A subscription filter policy is a routing mechanism, not an authorization mechanism. It must not be used as a replacement for IAM or topic policies.

### Separate Publisher and Subscriber Permissions

| Identity | Typical permissions |
|---|---|
| Application publisher | `sns:Publish` on designated topics |
| Infrastructure deployment role | Topic and subscription management |
| Subscriber integration | Required endpoint permissions |
| Operations role | Read configuration and monitor delivery |
| Security administrator | Review policies and encryption configuration |

Avoid granting application roles broad `sns:*` permissions.

## Monitoring and Operations

SNS topic and subscription health should be monitored independently.

Important operational signals include:

- Published messages.
- Delivered messages.
- Failed deliveries.
- Delivery latency.
- Subscription confirmation failures.
- Delivery retries.
- Throttling and authorization errors.

For SNS-to-SQS architectures, monitor both SNS delivery and downstream SQS processing.

A successful SNS delivery to SQS does not prove that the application consumer processed the event.

Recommended operational metrics:

| Area | Monitoring focus |
|---|---|
| Publisher | Publish success, failures, latency |
| Topic | Published message volume |
| Subscription | Delivery success and failure |
| SQS endpoint | Queue depth, oldest message age, DLQ count |
| Lambda endpoint | Invocation errors, throttles, duration |
| HTTPS endpoint | HTTP response codes, latency, availability |
| Business processing | Completed and failed business operations |

Use CloudWatch metrics and alarms to detect delivery failures. Configure subscription delivery status logging where supported and appropriate.

## Common Topic and Subscription Design Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| One topic for unrelated business domains | Tight coupling and unclear ownership | Use domain-oriented topics |
| Creating a topic for every minor event | Excessive infrastructure complexity | Group related events when appropriate |
| Sharing one SQS queue among broadcast consumers | Consumers compete instead of receiving independent copies | Create one queue per independent subscriber |
| Ignoring subscription ownership | Orphaned and unmanaged endpoints | Define clear ownership |
| Assuming SNS guarantees exactly-once processing | Duplicate business operations | Implement idempotent consumers |
| Using Standard topics for strict ordering | Events can arrive out of order | Use FIFO where ordering is required |
| Using FIFO without message groups designed properly | Poor throughput or incorrect ordering boundaries | Select groups based on business entities |
| Treating subscription filters as security controls | Unauthorized access may remain possible | Enforce IAM and resource policies |
| Ignoring HTTP subscription confirmation | Endpoint never becomes active | Implement secure confirmation handling |
| Publishing oversized messages | Publish failures | Store large payloads in S3 and publish references |
| Assuming successful delivery means successful processing | Downstream failures remain undetected | Monitor consumer and business outcomes |
| Manually creating production subscriptions | Configuration drift | Manage subscriptions through IaC |

## Production Design Checklist

### Topic Design

- [ ] Topic boundaries align with business domains.
- [ ] Standard or FIFO type matches ordering requirements.
- [ ] Naming conventions are consistent.
- [ ] Publisher ownership is documented.
- [ ] Topic policies follow least privilege.
- [ ] Encryption requirements are satisfied.

### Subscription Design

- [ ] Every independent broadcast consumer has its own endpoint.
- [ ] Subscription protocol matches processing requirements.
- [ ] SQS subscriptions have restrictive queue policies.
- [ ] HTTP/S subscriptions implement secure confirmation and signature validation.
- [ ] Subscription filter policies are tested.
- [ ] Delivery failure handling is configured.
- [ ] Subscription ownership is documented.

### Message Design

- [ ] Events have stable application-level IDs.
- [ ] Event types and schema versions are explicit.
- [ ] Payloads remain within SNS message size limits.
- [ ] Large payloads use external object storage references.
- [ ] Sensitive data is minimized.
- [ ] Consumers support duplicate delivery.

### Operations

- [ ] Publish and delivery failures are monitored.
- [ ] Delivery status logging is configured where appropriate.
- [ ] Downstream queue or consumer health is monitored.
- [ ] Topic and subscription configuration is managed through IaC.
- [ ] Recovery and replay procedures are documented.

## Key Takeaways

- SNS topics decouple publishers from subscribers and provide independent event distribution.
- Design topic boundaries around business domains, ownership, and operational requirements.
- Use one independent SQS queue per broadcast consumer when each consumer must receive every event.
- Choose Standard or FIFO topics according to ordering and throughput requirements, while retaining application-level idempotency.
- Treat subscription policies, endpoint confirmation, message contracts, monitoring, and infrastructure automation as core production design concerns.