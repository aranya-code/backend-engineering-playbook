# 02- Topics and Subscription Questions

## Overview

Amazon Simple Notification Service (SNS) uses topics and subscriptions to distribute messages from publishers to independent consumers. Topic and subscription design determines how services communicate, how events are routed, and how failures are isolated.

In production architectures, choosing the correct topic boundaries and subscription topology is important for scalability, reliability, security, and maintainability.

Senior-level interviews commonly explore:
- Standard versus FIFO topic selection.
- Topic naming and domain boundaries.
- One-to-many event distribution.
- SNS-to-SQS fan-out architecture.
- Subscription protocol behavior.
- Cross-account subscriptions.
- Subscription confirmation and lifecycle management.
- Filtering, delivery policies, and dead-letter queues.
- Topic-level security and operational ownership.

## SNS Topic Fundamentals

### What is an SNS topic?

An SNS topic is a logical communication channel that receives messages from publishers and distributes them to subscribed endpoints.

Publishers interact with the topic rather than directly communicating with individual subscribers.

```mermaid
flowchart TD
    P1[Order Service]
    P2[Payment Service]
    T[SNS Topic]

    P1 --> T
    P2 --> T

    T --> S1[Inventory Queue]
    T --> S2[Billing Queue]
    T --> S3[Notification Lambda]
```

This architecture separates event production from event consumption.

For example, when an order is created, multiple services may need to react:

- Inventory reserves stock.
- Billing initiates payment processing.
- Notifications send an order confirmation.
- Analytics records the business event.

The order service publishes one event. SNS distributes it to the configured subscriptions.

### Why use topics?

Topics provide:

- Publisher-subscriber decoupling.
- Independent subscriber lifecycles.
- Fan-out delivery.
- Centralized message distribution.
- Easier integration of new consumers.
- Independent delivery configuration per subscription.

A publisher does not need to know the number, location, or implementation details of subscribers.

### Topic versus queue

| Characteristic | SNS topic | SQS queue |
|---|---|---|
| Primary model | Publish-subscribe | Message queue |
| Message distribution | Fan-out to subscriptions | Competing consumers |
| Message storage | Not a general-purpose consumer-controlled message buffer | Durable message storage |
| Consumer independence | Separate subscriptions | Consumers share queue messages |
| Consumer acknowledgment | Endpoint-specific delivery behavior | Consumer deletes message after processing |
| Replay | Not a general-purpose retained event log | Messages remain until deleted or expired |
| Typical use | Event distribution | Asynchronous task processing |

A common architecture combines both services: SNS distributes an event to multiple SQS queues, and each queue buffers work for its own consumers.

## Topic Design Strategies

Topic boundaries determine which publishers and subscribers are logically connected.

There is no universal topic naming strategy. The design should reflect business domains, event ownership, subscription requirements, and operational boundaries.

### Domain-based topics

A domain-based strategy creates topics around business capabilities.

Examples:

```text
orders-events
payments-events
inventory-events
customer-events
```

An order service publishes order-related events to the orders topic.

Advantages:
- Clear business ownership.
- Easier access-control boundaries.
- Independent subscription management.
- Reduced coupling between unrelated domains.

Limitations:
- A domain topic may contain multiple event types.
- Consumers may need subscription filtering.
- Topic count increases as domains and environments grow.

Use this approach when services own distinct business capabilities and event contracts.

### Event-type-based topics

An event-type-based strategy creates separate topics for specific event categories.

Examples:

```text
order-created
order-cancelled
payment-completed
payment-failed
```

Advantages:
- Simple subscription semantics.
- Consumers receive narrowly scoped event categories.
- Different event types can have independent access policies.

Limitations:
- Topic count can grow significantly.
- Infrastructure management becomes more complex.
- Related business events become distributed across multiple topics.

Use this approach when event categories have significantly different security, delivery, or operational requirements.

### Shared domain topic with event filtering

A domain topic can publish multiple event types using a consistent event envelope.

Example:

```json
{
  "event_id": "evt-1001",
  "event_type": "ORDER_CREATED",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:00:00Z",
  "producer": "order-service",
  "data": {
    "order_id": "order-5001"
  }
}
```

Subscribers use filter policies to receive relevant events.

Advantages:
- Fewer topics.
- Consistent event contracts.
- Easier domain-level event distribution.
- Centralized publisher configuration.

Limitations:
- Filter policies require testing and maintenance.
- Subscribers may receive a broad domain event stream before filtering.
- Topic-level permissions apply to the shared topic, so access boundaries need careful design.

### Topic design comparison

| Strategy | Advantages | Limitations | Suitable scenario |
|---|---|---|---|
| Domain-based | Clear ownership and manageable topic boundaries | Consumers may need filtering | Domain-driven microservices |
| Event-type-based | Narrow event distribution | Topic proliferation | Events with different security or operational requirements |
| Shared domain topic | Fewer topics and consistent contracts | More complex filtering and shared permissions | Multiple consumers interested in different events from one domain |

### Interview question: How would you design SNS topics for a microservices architecture?

A practical approach:

1. Identify business domains and event ownership.
2. Define event contracts for each domain.
3. Group related events when they share security and operational requirements.
4. Use subscription filters for consumers interested in specific event types.
5. Separate topics when delivery, security, or lifecycle requirements differ materially.
6. Use independent SQS queues for consumers requiring durable asynchronous processing.
7. Apply least-privilege topic and subscription policies.

Avoid creating one topic for every event without considering operational overhead. Also avoid placing unrelated domains into a single topic merely to reduce infrastructure resources.

## Standard and FIFO Topics

SNS provides two topic types with different delivery and ordering characteristics.

### Standard topics

Standard topics are designed for high-throughput message distribution.

Characteristics:
- At-least-once delivery semantics.
- Best-effort ordering.
- Duplicate notifications are possible.
- Broad protocol support.
- Suitable for most notification and event-distribution workloads.

Use Standard topics when consumers can tolerate duplicate notifications and ordering variations.

### FIFO topics

FIFO topics support ordered message distribution within message groups and deduplication within a bounded interval.

Characteristics:
- Ordering within each message group.
- Message group identifiers.
- Explicit or content-based deduplication.
- FIFO-specific throughput quotas.
- FIFO-compatible subscription requirements.

Use FIFO topics when event ordering is a business requirement.

### Standard versus FIFO comparison

| Feature | Standard | FIFO |
|---|---|---|
| Ordering | Best effort | Within a message group |
| Deduplication | No FIFO deduplication | Five-minute deduplication interval |
| Message groups | Not supported | Supported |
| Throughput | High-throughput distribution | Subject to FIFO quotas |
| Naming | Ordinary topic name | Must end with `.fifo` |
| Typical use | Notifications and independent event consumers | Ordered business event processing |

FIFO deduplication does not guarantee exactly-once execution of downstream business operations. Consumers still need idempotency.

### Interview question: When would you choose an SNS FIFO topic?

Consider an order-processing workflow where events for the same order must be delivered in order.

```text
ORDER_CREATED
ORDER_CONFIRMED
ORDER_SHIPPED
ORDER_DELIVERED
```

A stable order identifier can be used as the message group ID.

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

The group ID allows messages for the same order to be sequenced within that group.

Different message groups can be processed independently, subject to the capabilities and ordering behavior of the subscribed endpoint.

### Interview trap: Does FIFO guarantee global ordering?

No. FIFO ordering is scoped to a message group. Different groups do not have a single global ordering guarantee.

## SNS Subscription Fundamentals

### What is a subscription?

A subscription connects an SNS topic to a destination endpoint.

When a message is published, SNS evaluates the topic's subscriptions and attempts delivery to eligible endpoints.

A topic can have multiple subscriptions, including subscriptions using different protocols.

### Subscription lifecycle

```mermaid
flowchart TD
    A[Create Subscription]
    B[Endpoint Receives Confirmation Request]
    C{Subscription Confirmed?}
    D[Subscription Active]
    E[Notification Delivery]
    F[Subscription Pending Confirmation]

    A --> B
    B --> C
    C -->|Yes| D
    D --> E
    C -->|No| F
```

The lifecycle depends on the endpoint protocol. For HTTP/S and other confirmation-based subscription types, the endpoint must complete the confirmation process before normal notifications are delivered.

### Supported subscription protocols

| Protocol | Endpoint | Common use |
|---|---|---|
| `sqs` | Amazon SQS queue | Durable asynchronous processing |
| `lambda` | AWS Lambda function | Event-driven execution |
| `https` | HTTPS endpoint | External service integration |
| `http` | HTTP endpoint | Non-TLS endpoint integration where supported |
| `email` | Email address | Human-readable notifications |
| `email-json` | Email address | JSON-formatted email notifications |
| `sms` | Phone number | Text notifications |
| `application` | Mobile platform application | Mobile push notifications |
| `firehose` | Kinesis Data Firehose delivery stream | Delivery to supported streaming destinations |

The capabilities and delivery behavior differ by protocol. Select an endpoint based on processing requirements rather than assuming every protocol behaves like SQS.

## SNS-to-SQS Subscription Architecture

SNS-to-SQS is a widely used architecture for reliable event distribution.

### How it works

1. A publisher sends a message to an SNS topic.
2. SNS evaluates the topic's subscriptions.
3. SNS attempts to deliver the message to each subscribed SQS queue.
4. Each queue stores its own copy.
5. Independent workers poll their respective queues.
6. Workers process messages and delete them after successful processing.

```mermaid
flowchart TD
    P[Order Service]
    T[SNS: Order Events]

    P --> T

    T --> Q1[SQS: Inventory]
    T --> Q2[SQS: Billing]
    T --> Q3[SQS: Notifications]

    Q1 --> W1[Inventory Workers]
    Q2 --> W2[Billing Workers]
    Q3 --> W3[Notification Workers]
```

### Why use separate queues?

Each consumer has different operational requirements.

For example:

| Consumer | Processing requirement |
|---|---|
| Inventory | Fast stock reservation |
| Billing | Strict idempotency and payment reconciliation |
| Notifications | Retryable external API calls |
| Analytics | Batch processing and aggregation |

Separate queues provide:
- Independent buffering.
- Independent consumer scaling.
- Separate visibility timeout configuration.
- Independent retry and DLQ policies.
- Failure isolation.
- Independent deployments.

### Interview question: Can multiple consumers subscribe to the same SQS queue?

Yes, but they compete for messages from that queue.

They do not each receive a separate copy.

For independent broadcast delivery, create separate queues and subscribe each queue to the SNS topic.

### SQS queue policy for SNS delivery

The queue policy must allow the SNS service principal to send messages to the queue.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSOrderTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        }
      }
    }
  ]
}
```

The source ARN condition prevents unrelated SNS topics from sending messages to the queue.

### Raw message delivery

By default, SNS-to-SQS delivery wraps the published message in an SNS notification envelope.

The envelope contains metadata such as:
- `Type`
- `MessageId`
- `TopicArn`
- `Timestamp`
- `Message`
- `MessageAttributes`, when present

Raw message delivery removes the SNS envelope for supported endpoints and delivers the original message payload.

| Mode | Consumer receives |
|---|---|
| Raw delivery disabled | SNS notification envelope |
| Raw delivery enabled | Original published payload |

Raw delivery can simplify consumers that only need the application payload. However, it changes the message contract and affects where consumers obtain SNS metadata.

### Interview question: When should you enable raw message delivery?

Enable it when consumers should receive the original application payload without parsing the SNS envelope.

Keep the envelope when consumers need SNS notification metadata or when the integration explicitly depends on it.

Test the selected format before deployment because changing it can break existing consumers.

## Lambda Subscriptions

SNS can invoke Lambda functions through subscriptions.

```mermaid
flowchart TD
    P[Publisher]
    T[SNS Topic]
    L[Lambda Function]
    D[(Database)]

    P --> T
    T --> L
    L --> D
```

### When to use SNS-to-Lambda

Use this integration when:
- Processing is relatively short-lived.
- The workload fits Lambda execution constraints.
- Event-driven execution is preferred.
- Operational simplicity is important.

### Production considerations

- Design the function to be idempotent.
- Configure appropriate concurrency limits.
- Monitor invocation failures and throttling.
- Account for SNS delivery retry behavior.
- Configure a suitable failure-handling strategy.
- Use SNS-to-SQS-to-Lambda when durable queue buffering and consumer-controlled polling are required.

### SNS-to-Lambda versus SNS-to-SQS-to-Lambda

| Characteristic | SNS to Lambda | SNS to SQS to Lambda |
|---|---|---|
| Delivery path | Direct invocation | Queue-mediated |
| Buffering | No SQS buffer | Durable SQS buffer |
| Consumer polling | Managed invocation | Lambda event source mapping |
| Visibility timeout | Not applicable to direct SNS delivery | Configurable on SQS |
| Consumer DLQ | Requires appropriate failure configuration | SQS redrive policy |
| Backpressure control | Lambda concurrency and SNS delivery behavior | Queue backlog and Lambda concurrency |
| Typical use | Lightweight event processing | Workloads requiring durable buffering |

## HTTP/S Subscriptions

SNS can send notifications to external HTTP or HTTPS endpoints.

Typical integrations include:
- External SaaS platforms.
- Internal microservices.
- Webhook-based systems.
- Applications running outside AWS.

### Subscription confirmation

For confirmation-based HTTP/S subscriptions, SNS sends a confirmation request to the endpoint.

The endpoint must process the confirmation request and complete the subscription confirmation process.

After confirmation, SNS can deliver normal notifications.

### Production endpoint requirements

An HTTP/S endpoint should:

- Be reachable by SNS.
- Use HTTPS.
- Validate SNS message signatures.
- Validate the expected topic ARN.
- Handle notification and subscription-control message types.
- Respond within the configured delivery expectations.
- Return successful responses only after durable acceptance.
- Avoid blocking on long-running business operations.

### Interview question: Should an HTTP endpoint process the complete business operation before returning success?

Not necessarily.

A better design is often to validate and durably accept the event, place it into an internal queue or persistence layer, and return success. A separate worker can perform the business operation.

This reduces the risk of SNS retries caused by long-running HTTP requests.

### Security consideration

Do not blindly fetch a URL supplied in a confirmation message. Validate the message signature and expected topic identity before acting on confirmation instructions. This reduces the risk of server-side request forgery and unauthorized subscription operations.

## Subscription Filtering

### What is subscription filtering?

Subscription filtering allows SNS to deliver only messages matching a subscription's filter policy.

Filtering is useful when multiple consumers subscribe to a domain topic but require different event types.

Example:

```mermaid
flowchart TD
    P[Order Publisher]
    T[SNS Order Topic]

    P --> T

    T --> F1{Inventory Filter}
    T --> F2{Billing Filter}
    T --> F3{Notification Filter}

    F1 -->|ORDER_CREATED| Q1[Inventory Queue]
    F2 -->|PAYMENT_REQUIRED| Q2[Billing Queue]
    F3 -->|ORDER_CONFIRMED| Q3[Notification Queue]
```

Example attribute-based filter policy:

```json
{
  "event_type": [
    "ORDER_CREATED",
    "ORDER_CONFIRMED"
  ]
}
```

The publisher supplies the corresponding message attribute:

```python
sns.publish(
    TopicArn=TOPIC_ARN,
    Message='{"event_id":"evt-1001"}',
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "ORDER_CREATED",
        }
    },
)
```

SNS also supports filtering against message bodies when the subscription filter policy scope is configured accordingly.

### Why use filtering?

- Reduces unnecessary message delivery.
- Simplifies consumer routing.
- Avoids duplicating routing logic in every consumer.
- Supports multiple event types on a shared domain topic.

### Limitations

- Filter policies have service-defined complexity and size limits.
- Attribute and body filtering use different configuration scopes.
- Changes to filters can affect event delivery.
- Filtering is not an authorization mechanism.

A filter policy should never be used to protect sensitive events from unauthorized subscribers. Access control must be enforced through IAM and topic resource policies.

## Cross-Account Topic Subscriptions

SNS supports cross-account integration through topic resource policies and appropriate identity permissions.

For example, an application in Account A may publish to a topic owned by Account B.

```mermaid
flowchart TD
    subgraph A[Account A]
        P[Application Publisher]
    end

    subgraph B[Account B]
        T[SNS Topic]
        Q[SQS Queue]
        W[Consumer Worker]
    end

    P -->|Authorized Publish| T
    T --> Q
    Q --> W
```

### Required configuration

Cross-account access typically requires:

- An identity policy allowing the external principal to call `sns:Publish`.
- A topic resource policy allowing that principal or account.
- Correct AWS account and Region configuration.
- KMS permissions when customer-managed encryption keys are used.
- Appropriate subscription ownership and confirmation handling.

### Production considerations

- Prefer explicit account and principal ARNs over broad wildcards.
- Use separate topics for different trust boundaries where appropriate.
- Review resource policies during infrastructure changes.
- Audit cross-account access.
- Validate KMS key policies independently from SNS permissions.

## Subscription Lifecycle Management

Subscriptions are infrastructure resources and should be managed through infrastructure as code.

### Important lifecycle operations

| Operation | Purpose |
|---|---|
| CreateTopic | Create a topic |
| Subscribe | Create a subscription |
| ConfirmSubscription | Confirm a pending subscription |
| Unsubscribe | Remove a subscription |
| ListSubscriptionsByTopic | Inspect subscriptions |
| GetSubscriptionAttributes | Inspect subscription configuration |
| SetSubscriptionAttributes | Update subscription configuration |

### Python subscription example

```python
import boto3

sns = boto3.client("sns", region_name="ap-south-1")

topic_arn = (
    "arn:aws:sns:ap-south-1:123456789012:order-events"
)

queue_arn = (
    "arn:aws:sqs:ap-south-1:123456789012:inventory-queue"
)

response = sns.subscribe(
    TopicArn=topic_arn,
    Protocol="sqs",
    Endpoint=queue_arn,
    Attributes={
        "RawMessageDelivery": "false"
    },
)

print(response["SubscriptionArn"])
```

The SQS queue policy must also permit the SNS topic to send messages.

### Terraform example

```hcl
resource "aws_sns_topic" "orders" {
  name = "order-events"
}

resource "aws_sqs_queue" "inventory" {
  name = "inventory-queue"
}

data "aws_iam_policy_document" "inventory_queue" {
  statement {
    sid    = "AllowSNSOrderTopic"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.inventory.arn]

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

resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  depends_on = [
    aws_sqs_queue_policy.inventory
  ]
}
```

For production, define environment-specific names, encryption, retention, redrive policies, and access policies through reusable infrastructure modules.

## Topic and Subscription Security

Topic design and subscription configuration affect the system's security boundaries.

### Security controls

| Control | Purpose |
|---|---|
| IAM identity policies | Restrict who can publish and manage subscriptions |
| Topic resource policies | Control access to individual topics |
| SQS queue policies | Restrict which topics can deliver to queues |
| KMS encryption | Protect messages at rest |
| HTTPS | Protect HTTP/S notification transport |
| Signature validation | Verify SNS-originated HTTP/S notifications |
| CloudTrail | Audit supported SNS management API activity |

### Least-privilege design

Separate publisher and infrastructure-management permissions.

A publisher generally needs `sns:Publish` on a specific topic. It should not automatically receive permission to create topics, modify subscriptions, or change topic policies.

Likewise, subscribers should receive only the permissions required to process their own messages.

### Interview question: Does allowing `sns:Subscribe` automatically allow publishing?

No. Subscription management and message publication are separate permissions.

A principal may be authorized to subscribe without being authorized to publish, depending on the identity and resource policies.

## Scalability and High Availability

Topic and subscription design affects the behavior of the complete messaging system.

### Scaling publishers

- Reuse SDK clients where appropriate.
- Avoid unnecessary topic creation.
- Apply bounded retries with backoff and jitter for transient failures.
- Use a transactional outbox for reliable database-to-event publication.
- Monitor publication failures and throttling.

### Scaling subscribers

For SQS subscribers:
- Scale workers according to queue backlog and processing capacity.
- Configure visibility timeout based on actual processing duration.
- Use long polling and bounded concurrency.
- Protect downstream databases and APIs from overload.

For Lambda subscribers:
- Configure concurrency limits.
- Monitor throttling and execution failures.
- Keep processing idempotent.
- Consider SQS buffering for workloads requiring more control over backpressure.

### High availability considerations

SNS is a managed AWS service, but the complete event-processing architecture still depends on endpoint availability, IAM permissions, KMS availability, downstream dependencies, and regional architecture.

For critical workflows:
- Define RTO and RPO.
- Decide how events are recovered after regional failures.
- Retain durable event records where replay is required.
- Use controlled recovery and reconciliation procedures.
- Do not assume topic configuration alone provides cross-Region disaster recovery.

## Monitoring Topics and Subscriptions

Monitoring should identify both infrastructure delivery problems and application-level processing failures.

### Important metrics

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Tracks publication volume |
| `NumberOfNotificationsDelivered` | Tracks successful deliveries |
| `NumberOfNotificationsFailed` | Tracks failed deliveries |
| `NumberOfNotificationsFilteredOut` | Tracks filtered notifications |
| `NumberOfNotificationsRedrivenToDlq` | Tracks messages moved to subscription DLQs |

Metric availability depends on endpoint protocol and configuration.

### Operational signals

Monitor:
- Publication rate and failures.
- Delivery failures by subscription.
- Subscription DLQ depth.
- SQS queue backlog and oldest-message age.
- Lambda throttling and invocation errors.
- Consumer processing latency.
- Duplicate business event processing.
- Unexpected changes in filtered notification counts.

A message successfully delivered to SQS may still fail during consumer processing. SNS delivery metrics must therefore be correlated with downstream queue and application metrics.

## Common Topic and Subscription Design Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| One topic for every individual event | Creates unnecessary infrastructure overhead | Group related events by domain and operational boundary |
| One topic for unrelated domains | Weakens ownership and access boundaries | Separate topics according to domain and trust requirements |
| Shared SQS queue for broadcast consumers | Consumers compete for messages | Give each independent consumer its own queue |
| FIFO for every workload | Adds ordering constraints and throughput considerations without always providing value | Use FIFO only when ordering is required |
| Assuming global FIFO ordering | Ordering is limited to message groups | Design ordering around business entity identifiers |
| Missing SQS queue policy | SNS cannot deliver to the queue | Allow the specific SNS topic through the queue policy |
| Ignoring subscription confirmation | Subscription may remain pending | Automate and monitor confirmation |
| Using filtering as authorization | Unauthorized subscribers may still access the topic | Enforce permissions through IAM and resource policies |
| Changing raw delivery without testing | Existing consumers may fail to parse messages | Treat payload format as a versioned integration contract |
| No subscription DLQ | Failed endpoint delivery may become difficult to recover operationally | Configure appropriate DLQs and recovery procedures |
| Managing subscriptions manually | Configuration drifts between environments | Manage topics and subscriptions through IaC |

## Common Interview Questions

### How do you decide whether to create a new SNS topic?

Evaluate business ownership, event contracts, subscriber requirements, security boundaries, delivery configuration, and operational lifecycle.

Create a separate topic when those requirements differ materially. Use filtering when consumers share the same domain and topic-level security boundary.

### Can one SNS topic have multiple subscription protocols?

Yes. A topic can have subscriptions using supported protocols such as SQS, Lambda, HTTP/S, email, and other endpoint types.

Each subscription has its own endpoint and configuration.

### Does every subscriber receive every message?

Not necessarily. Subscription filter policies can exclude messages that do not match the subscription's configured criteria.

### What happens if an SNS topic has no subscriptions?

The message can still be accepted by SNS, but there are no subscriber endpoints to receive it. SNS should not be treated as a durable event archive for later subscriber creation.

### Can an SQS queue subscribe to multiple SNS topics?

Yes. An SQS queue can receive messages from multiple SNS topics when its resource policy permits those topics to send messages.

The consumer must be able to distinguish and process the different event contracts.

### Can multiple SNS topics publish to the same SQS queue?

Yes. Configure the queue policy to allow the required topic ARNs.

Consider whether combining the workloads is appropriate. Different retention, throughput, visibility timeout, or failure requirements may justify separate queues.

### What is the difference between a topic policy and a subscription filter policy?

A topic policy controls authorization: who can perform permitted operations on the topic.

A subscription filter policy controls routing: which messages are delivered to a subscription.

Filtering is not a security boundary.

### What happens when an HTTP/S subscription is not confirmed?

A confirmation-based subscription remains pending and does not receive normal notifications until confirmation is completed.

### Can SNS deliver directly to a private endpoint?

SNS delivery depends on the endpoint type and supported network configuration. A private application endpoint is not automatically reachable by the SNS service. Use a supported integration architecture, such as SNS-to-SQS with a private consumer, when direct network delivery is unsuitable.

### How would you isolate a slow subscriber?

Use a separate SQS queue for that subscriber. SNS can deliver independently to the queue, while the consumer processes at its own rate.

Monitor the queue backlog and scale its workers without affecting other subscribers.

### How do you handle a new subscriber that requires historical events?

SNS is not a retained event log and does not provide general-purpose replay for newly created subscriptions.

Use a durable event store, S3 archive, or another replay-capable system when historical event reconstruction is required.

### How do you prevent unauthorized subscriptions?

Use restrictive topic resource policies, IAM least privilege, controlled subscription-management permissions, and explicit endpoint policies where applicable.

Audit subscription changes and avoid unrestricted wildcard principals.

## Key Takeaways

- Topic boundaries should reflect business ownership, security requirements, event contracts, and operational responsibilities.
- Standard topics suit general fan-out workloads; FIFO topics support ordering within message groups and bounded deduplication.
- Separate SQS queues provide independent buffering and failure isolation for broadcast consumers.
- Subscription protocols have different confirmation, delivery, retry, and failure-handling behavior.
- Production-grade topic design requires least-privilege policies, infrastructure as code, observability, and an explicit recovery strategy.