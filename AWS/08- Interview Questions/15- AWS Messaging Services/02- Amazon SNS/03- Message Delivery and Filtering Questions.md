# 03- Message Delivery and Filtering Questions

## Overview

Amazon Simple Notification Service (SNS) provides asynchronous message distribution through topics and subscriptions. Its delivery behavior and filtering capabilities determine which subscribers receive messages, how delivery failures are handled, and how publishers remain decoupled from consumers.

For backend engineers, understanding SNS delivery requires distinguishing message publication from endpoint delivery and downstream business processing.

A successful SNS publication does not prove that every subscriber received or processed the message. Production systems must account for retries, duplicate notifications, endpoint failures, subscription filtering, dead-letter queues, and observability.

This document covers the delivery and filtering concepts commonly evaluated in AWS messaging interviews, including practical implementation patterns and failure scenarios.

## SNS Message Delivery Lifecycle

When a publisher sends a message to an SNS topic, SNS evaluates the topic's subscriptions and attempts delivery to eligible endpoints.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant T as SNS Topic
    participant F as Subscription Filter
    participant E as Subscriber Endpoint
    participant D as Subscription DLQ

    P->>T: Publish message
    T->>F: Evaluate subscription
    alt Message matches filter
        F->>E: Attempt delivery
        alt Delivery succeeds
            E-->>T: Successful response
        else Delivery fails
            T->>E: Retry according to policy
            alt Retry attempts exhausted
                T->>D: Move notification to DLQ
            end
        end
    else Message does not match
        F-->>T: Filtered out
    end
```

The lifecycle has several distinct stages:

| Stage | Responsibility |
|---|---|
| Publication | Publisher sends a message to the topic |
| Subscription evaluation | SNS identifies eligible subscriptions |
| Filtering | SNS determines whether each subscription should receive the message |
| Delivery | SNS attempts to deliver the notification |
| Retry | SNS retries eligible delivery failures according to endpoint-specific behavior |
| DLQ handling | Failed delivery can be moved to a configured subscription DLQ |
| Consumer processing | Subscriber performs its application-specific operation |

These stages should be monitored independently.

## SNS Delivery Semantics

### What delivery guarantees does SNS provide?

SNS Standard topics provide at-least-once delivery semantics for supported delivery protocols. Duplicate notifications are possible, and ordering is best-effort.

SNS FIFO topics provide ordering within message groups and bounded deduplication, but do not guarantee exactly-once execution of arbitrary downstream business operations.

| Topic type | Delivery and ordering characteristics |
|---|---|
| Standard | At-least-once delivery semantics, possible duplicates, best-effort ordering |
| FIFO | Ordered delivery within message groups, bounded deduplication |

### Why can duplicate messages occur?

Distributed systems cannot always distinguish between a failed delivery and a successful delivery whose acknowledgment was lost or delayed.

For example:

1. SNS sends a notification to an endpoint.
2. The endpoint accepts the notification.
3. The endpoint processes the message.
4. The response is lost or SNS does not receive it successfully.
5. SNS retries delivery.
6. The endpoint receives the same notification again.

This is why consumers must implement idempotent processing.

### How should consumers handle duplicates?

Use a stable application-generated event identifier and persist processing state.

A database uniqueness constraint can prevent duplicate business operations.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business update should be committed in the same database transaction.

Do not rely solely on SNS `MessageId` as the business event identifier. The publisher should generate an event ID that remains stable across publication retries.

### Interview question: Does successful SNS publication guarantee successful delivery?

No.

A successful `Publish` response indicates that SNS accepted the publication request. It does not guarantee that every subscriber received the notification or completed its business processing.

Publication, delivery, and processing are separate operational stages.

## Endpoint-Specific Delivery Behavior

SNS supports multiple endpoint protocols, and delivery behavior differs by protocol.

| Endpoint | Delivery behavior | Important consideration |
|---|---|---|
| SQS | SNS sends the notification to the subscribed queue | Queue policy must permit SNS delivery |
| Lambda | SNS invokes the subscribed function | Invocation failures and throttling require monitoring |
| HTTP/S | SNS sends an HTTP request | Endpoint response and delivery retry policy matter |
| Email | SNS submits an email notification | Delivery is not equivalent to recipient acknowledgment |
| SMS | SNS submits a mobile notification | Carrier delivery behavior and service limits apply |
| Firehose | SNS delivers to a configured Firehose destination | Destination and integration configuration affect delivery |

Do not assume that all subscription protocols expose the same retry controls or acknowledgment semantics.

### SQS delivery

For an SNS-to-SQS subscription, SNS attempts to send the notification to the queue.

A successful SQS delivery means the message reached the queue. It does not mean that a worker processed the message.

```mermaid
flowchart TD
    P[Publisher]
    T[SNS Topic]
    Q[SQS Queue]
    W[Consumer Worker]
    DB[(PostgreSQL)]

    P --> T
    T --> Q
    Q --> W
    W --> DB
    W -->|Delete after successful processing| Q
```

This distinction creates two separate failure boundaries:

- SNS-to-SQS delivery failure.
- SQS consumer processing failure.

Each requires its own recovery mechanism.

### Lambda delivery

SNS can invoke Lambda functions directly.

A function may fail because of:
- Execution errors.
- Throttling.
- Insufficient permissions.
- Downstream dependency failures.
- Timeout conditions.

For critical workloads, consider SNS-to-SQS-to-Lambda architecture when durable buffering, queue-level retries, visibility timeout, and controlled consumer concurrency are required.

### HTTP/S delivery

SNS sends an HTTP request to the subscribed endpoint.

The endpoint's response determines whether SNS considers the delivery successful.

A robust HTTP subscriber should:

1. Validate the SNS notification.
2. Validate the expected topic identity.
3. Durably accept the message.
4. Return a successful HTTP response.
5. Process long-running business operations asynchronously.

Avoid returning success before durable acceptance. Otherwise, an endpoint crash after acknowledgment can result in lost business work.

## SNS Delivery Retry Policies

### What is a delivery retry policy?

A delivery retry policy controls how SNS retries delivery when an endpoint fails to accept a notification.

Retry behavior depends on the endpoint protocol.

For HTTP/S subscriptions, SNS supports configurable delivery retry policies. The policy can control aspects such as:

- Minimum retry delay.
- Maximum retry delay.
- Retry attempts or total retry duration.
- Backoff behavior.

The allowed configuration and retry limits are service-defined and should be checked against the endpoint's current SNS delivery-policy documentation.

### Why are retries necessary?

Subscribers may experience temporary failures caused by:

- Network interruptions.
- Service restarts.
- Deployment activity.
- Temporary resource exhaustion.
- Rate limiting.
- Downstream dependency failures.

Retries help recover from transient failures without requiring publishers to manage subscriber availability.

### Retry strategy considerations

| Failure | Recommended handling |
|---|---|
| Temporary network failure | Retry according to endpoint policy |
| HTTP throttling response | Retry with an appropriate delivery policy |
| Subscriber unavailable | Retry within configured limits |
| Invalid message schema | Correct the contract or route the message for investigation |
| Unauthorized endpoint | Fix IAM, endpoint authentication, or configuration |
| Persistent downstream failure | Buffer work using SQS and isolate consumer processing |

Retries should not be treated as a substitute for durable buffering or application-level recovery.

### Interview question: Does SNS use exponential backoff?

SNS delivery retry behavior is protocol-specific. HTTP/S delivery policies support configurable retry behavior, including backoff characteristics.

Do not assume every endpoint uses an identical retry schedule or that application-level retry settings control SNS delivery.

## Dead-Letter Queues for SNS Subscriptions

### What is an SNS subscription DLQ?

An SNS subscription dead-letter queue is an SQS queue configured to capture notifications that SNS cannot successfully deliver to a subscribed endpoint after the applicable delivery attempts are exhausted.

It preserves failed notifications for investigation and recovery.

```mermaid
flowchart TD
    P[Publisher]
    T[SNS Topic]
    S[Subscription]
    E[Subscriber Endpoint]
    D[SQS Subscription DLQ]
    O[Operations and Recovery]

    P --> T
    T --> S
    S --> E
    E -->|Delivery failure| S
    S -->|Retries exhausted| D
    D --> O
```

### SNS subscription DLQ versus SQS consumer DLQ

This distinction is frequently tested in interviews.

| Characteristic | SNS subscription DLQ | SQS consumer DLQ |
|---|---|---|
| Failure stage | SNS cannot deliver to the subscription endpoint | Consumer repeatedly fails processing a message |
| Configured through | SNS subscription redrive policy | SQS source queue redrive policy |
| Typical destination | SQS queue | SQS queue |
| Example | SNS cannot send to an SQS queue | Worker repeatedly fails to process an order |
| Recovery responsibility | Subscription delivery investigation | Consumer processing investigation |

An SNS-to-SQS architecture may need both DLQs.

```mermaid
flowchart TD
    T[SNS Topic]
    Q[SQS Inventory Queue]
    C[Inventory Worker]
    SD[SNS Subscription DLQ]
    QD[SQS Consumer DLQ]

    T -->|Delivery failure| SD
    T -->|Delivery succeeds| Q
    Q --> C
    C -->|Repeated processing failure| QD
```

### Configuring an SNS subscription DLQ

An SNS subscription can use a redrive policy containing the ARN of an SQS dead-letter queue.

Example Terraform:

```hcl
resource "aws_sqs_queue" "sns_subscription_dlq" {
  name = "order-events-subscription-dlq"
}

resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_subscription_dlq.arn
  })
}
```

The DLQ must be configured with the necessary permissions and compatible queue type.

### DLQ recovery process

A production recovery workflow should:

1. Detect messages arriving in the subscription DLQ.
2. Alert the responsible team.
3. Inspect delivery failure reasons.
4. Identify configuration, permission, network, or endpoint problems.
5. Correct the underlying issue.
6. Redrive or republish messages using a controlled process.
7. Verify successful downstream processing.
8. Record recovery activity for audit purposes.

Do not blindly replay every DLQ message. Some failures are permanent, and replaying them without correction can create repeated failures.

## Subscription Filtering

### What is SNS message filtering?

SNS subscription filtering allows a subscriber to receive only messages matching a configured filter policy.

Without filtering, every subscription may receive every topic message and implement routing logic independently.

Filtering moves part of that routing responsibility into SNS.

### Why use filtering?

Consider an order topic that publishes several event types:

```text
ORDER_CREATED
ORDER_CONFIRMED
ORDER_CANCELLED
PAYMENT_COMPLETED
PAYMENT_FAILED
```

Different services require different event types.

| Subscriber | Required events |
|---|---|
| Inventory service | `ORDER_CREATED`, `ORDER_CANCELLED` |
| Billing service | `ORDER_CONFIRMED`, `PAYMENT_FAILED` |
| Notification service | `ORDER_CONFIRMED`, `PAYMENT_COMPLETED` |
| Analytics service | All supported event types |

Subscription filters reduce unnecessary delivery and consumer-side routing logic.

### Attribute-based filtering

SNS can filter messages using message attributes.

Publisher example:

```python
import json
import boto3

sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn="arn:aws:sns:ap-south-1:123456789012:order-events",
    Message=json.dumps({
        "event_id": "evt-1001",
        "data": {
            "order_id": "order-5001"
        }
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "ORDER_CREATED"
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production"
        }
    }
)

print(response["MessageId"])
```

Example filter policy:

```json
{
  "event_type": [
    "ORDER_CREATED",
    "ORDER_CANCELLED"
  ],
  "environment": [
    "production"
  ]
}
```

For attribute-based filtering, SNS evaluates the corresponding message attributes.

### Body-based filtering

SNS also supports filtering based on JSON message bodies.

Example message:

```json
{
  "event_id": "evt-1001",
  "event_type": "ORDER_CREATED",
  "data": {
    "region": "ap-south",
    "priority": "high"
  }
}
```

Example body filter policy:

```json
{
  "data": {
    "region": [
      "ap-south"
    ],
    "priority": [
      "high"
    ]
  }
}
```

Configure the subscription's filter policy scope as `MessageBody` when using body-based filtering.

### Attribute filtering versus body filtering

| Characteristic | Message attribute filtering | Message body filtering |
|---|---|---|
| Evaluation source | Message attributes | JSON message body |
| Publisher responsibility | Supply attributes | Supply structured JSON |
| Payload changes | Business payload can remain unchanged | Filter depends on body structure |
| Suitable use | Routing metadata and event classification | Filtering based on structured business fields |
| Configuration | Attribute-based filter scope | `MessageBody` filter scope |

### Configuring filter scope

Terraform example:

```hcl
resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  filter_policy = jsonencode({
    event_type = [
      "ORDER_CREATED",
      "ORDER_CANCELLED"
    ]
  })

  filter_policy_scope = "MessageAttributes"
}
```

For body filtering:

```hcl
resource "aws_sns_topic_subscription" "high_priority" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.priority_orders.arn

  filter_policy = jsonencode({
    data = {
      priority = ["high"]
    }
  })

  filter_policy_scope = "MessageBody"
}
```

### Important filtering rules

- Attribute filtering and body filtering use different evaluation sources.
- Message attributes must use the expected data types.
- Body filtering requires a valid JSON message body.
- Nested JSON structure must match the filter policy structure.
- Filter policies have service-defined size and complexity limits.
- A message that does not match a filter is intentionally excluded, not a delivery failure.
- Filter changes can alter which events a subscriber receives.

### Interview question: Can SNS filter messages using arbitrary SQL queries?

No. SNS subscription filter policies use SNS-defined matching operators and JSON structures. They are not general-purpose SQL queries.

## Advanced Filter Policy Matching

SNS filter policies support more than simple exact string matching.

Depending on the attribute data type and filtering scope, supported matching features include:

- Exact matching.
- Multiple accepted values.
- Numeric matching.
- Prefix matching.
- Suffix matching.
- Anything-but matching.
- Exists matching.
- Case-insensitive matching.
- Combination of supported conditions.

### Multiple values

```json
{
  "event_type": [
    "ORDER_CREATED",
    "ORDER_UPDATED"
  ]
}
```

The subscription matches either event type.

### Prefix matching

```json
{
  "event_type": [
    {
      "prefix": "ORDER_"
    }
  ]
}
```

This matches string values beginning with `ORDER_`.

### Anything-but matching

```json
{
  "environment": [
    {
      "anything-but": "development"
    }
  ]
}
```

This excludes messages whose corresponding value is `development`.

### Numeric matching

```json
{
  "amount": [
    {
      "numeric": [">=", 1000]
    }
  ]
}
```

Numeric filtering is appropriate when the published attribute is represented using a compatible numeric data type.

### Exists matching

```json
{
  "customer_id": [
    {
      "exists": true
    }
  ]
}
```

This matches messages where the specified attribute exists.

### Combination of conditions

Multiple fields in one filter policy are combined using logical AND semantics. Multiple alternatives within a field are generally treated as alternatives.

For example:

```json
{
  "event_type": [
    "ORDER_CREATED",
    "ORDER_CONFIRMED"
  ],
  "environment": [
    "production"
  ]
}
```

The message must have an accepted event type and match the production environment condition.

### Production considerations

- Keep policies understandable and maintainable.
- Test matching and non-matching cases.
- Validate publisher attribute types.
- Avoid using filters as authorization controls.
- Monitor changes in filtered notification counts.
- Treat filter policies as part of the event-routing contract.

## Message Filtering and Event Schema Design

Filtering becomes more reliable when publishers use consistent event schemas.

Example:

```json
{
  "event_id": "evt-1001",
  "event_type": "ORDER_CREATED",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:00:00Z",
  "producer": "order-service",
  "data": {
    "order_id": "order-5001",
    "customer_id": "customer-2001",
    "priority": "high"
  }
}
```

A consistent event envelope provides:
- Stable routing fields.
- Schema versioning.
- Event identification.
- Producer identification.
- Correlation information.
- Business payload separation.

### Should filtering fields be duplicated as message attributes?

Sometimes.

For example, an event may contain `event_type` in its JSON body and also publish it as a message attribute.

This can be useful when multiple consumers use attribute-based filtering.

However:
- The publisher must keep both values consistent.
- Tests should detect mismatches.
- The event contract should define which representation is authoritative.

If consumers use body-based filtering, duplicating the same routing metadata as attributes may not be necessary.

## Filtering and Security

A subscription filter policy is not an access-control mechanism.

Suppose a topic publishes payment events and order events. A subscription filter that excludes payment events does not prevent an authorized subscriber from changing its configuration or subscribing through another permitted path.

Use the correct security controls:

| Requirement | Control |
|---|---|
| Restrict who can publish | IAM identity policy and topic resource policy |
| Restrict who can subscribe | IAM and topic resource policy |
| Restrict SQS delivery | SQS queue resource policy |
| Protect messages at rest | KMS encryption |
| Protect HTTP/S delivery | HTTPS and signature validation |
| Control message routing | Subscription filter policy |

Never publish sensitive data to a broadly accessible topic and rely on subscription filtering to protect it.

## Monitoring Delivery and Filtering

SNS monitoring must distinguish between delivery failures and intentionally filtered messages.

### Important CloudWatch metrics

| Metric | Meaning |
|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic |
| `NumberOfNotificationsDelivered` | Number of successful notification deliveries |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered out by message attributes |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered out by message body |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to subscription DLQs |
| `NumberOfNotificationsFailedToRedriveToDlq` | Failed attempts to move notifications to subscription DLQs |

Metric availability and dimensions depend on endpoint type and SNS configuration.

### Operational monitoring strategy

Monitor:
- Publication volume.
- Delivery failures by subscription.
- Unexpected changes in filtered notification counts.
- Subscription DLQ depth.
- SQS queue backlog.
- Consumer processing failures.
- Duplicate event processing.
- Delivery latency where supported.
- Subscriber endpoint availability.

A sudden increase in filtered notifications may indicate an expected traffic change, but it can also reveal a publisher contract change or an incorrect filter policy.

### Example alert conditions

| Signal | Operational response |
|---|---|
| Delivery failures increase | Investigate endpoint health, permissions, and retry configuration |
| Subscription DLQ receives messages | Inspect failed delivery reasons and recover |
| Filtered count changes unexpectedly | Validate filter policies and publisher attributes |
| SQS backlog grows | Investigate consumer capacity and downstream dependencies |
| Consumer processing failures increase | Inspect application logs and event contracts |

## Python Backend Integration

A Python service using Django or FastAPI should generally publish business events through a service layer or outbox worker rather than embedding SNS calls throughout request handlers.

### Example publisher service

```python
import json
import logging
from datetime import datetime, timezone
from uuid import uuid4

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sns = boto3.client("sns", region_name="ap-south-1")

TOPIC_ARN = (
    "arn:aws:sns:ap-south-1:123456789012:order-events"
)


def publish_order_created(order_id: str, customer_id: str) -> str:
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
                    "StringValue": event["event_type"],
                }
            },
        )

        logger.info(
            "Order event published",
            extra={
                "event_id": event["event_id"],
                "sns_message_id": response["MessageId"],
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        logger.exception(
            "Failed to publish order event",
            extra={"order_id": order_id},
        )
        raise
```

This example demonstrates publication and structured logging. A production request path should consider the transactional outbox pattern to avoid losing events when database commits and SNS publication become inconsistent.

### Example HTTP subscriber design

For an external HTTP/S subscriber:

```mermaid
flowchart TD
    SNS[SNS Notification]
    API[FastAPI Webhook Endpoint]
    V[Signature and Topic Validation]
    DB[(PostgreSQL Inbox)]
    W[Background Worker]
    B[Business Processing]

    SNS --> API
    API --> V
    V --> DB
    DB -->|Durable acceptance| API
    API -->|HTTP success| SNS
    DB --> W
    W --> B
```

The inbox table can enforce uniqueness on the application event ID. A background worker processes accepted events independently of the SNS HTTP request.

This architecture reduces the likelihood that a long-running business operation causes repeated SNS delivery attempts.

## Common Delivery and Filtering Mistakes

| Mistake | Why it happens | Better approach |
|---|---|---|
| Assuming publication means delivery | Confusing SNS acceptance with endpoint acknowledgment | Monitor publication and delivery independently |
| Assuming delivery means processing | SQS acceptance is mistaken for business completion | Monitor consumer processing separately |
| Ignoring duplicate notifications | Assuming a message is delivered only once | Implement durable idempotency |
| Treating Standard topics as ordered | Confusing publication order with delivery guarantees | Design consumers to tolerate ordering variations |
| Using retries for permanent failures | Treating every error as transient | Classify failures and correct permanent problems |
| No subscription DLQ | Assuming retries always succeed | Configure and monitor a DLQ |
| Confusing SNS and SQS DLQs | Ignoring their different failure boundaries | Configure each according to its responsibility |
| Incorrect filter scope | Using body policies with attribute scope or the reverse | Set and test the intended filter policy scope |
| Missing message attributes | Publisher does not publish the expected routing metadata | Validate event contracts before publication |
| Treating filtering as security | Assuming excluded messages are inaccessible | Enforce authorization through IAM and resource policies |
| Overly complex filter policies | Routing logic becomes difficult to maintain | Keep policies simple and testable |
| Returning HTTP success before durable acceptance | Endpoint acknowledges before persisting the event | Persist first, then acknowledge |
| Blind DLQ replay | Replaying without fixing the failure cause | Investigate, correct, and replay under controlled conditions |

## Common Interview Questions

### What happens when SNS cannot deliver a message to a subscriber?

SNS applies endpoint-specific delivery retry behavior. If delivery continues to fail and a supported subscription DLQ is configured, the notification can be moved to that SQS queue after retries are exhausted.

### Does SNS retry every failed delivery?

SNS uses protocol-specific delivery behavior. Retry policies and failure handling differ between HTTP/S, Lambda, SQS, and other endpoints.

### What is the difference between delivery failure and processing failure?

Delivery failure means SNS could not successfully deliver the notification to the endpoint.

Processing failure means the endpoint accepted the message, but the subscriber's business operation failed.

For SNS-to-SQS, the first failure belongs to the SNS subscription delivery path; the second belongs to the SQS consumer processing path.

### Can SNS guarantee exactly-once delivery?

No. Standard SNS topics use at-least-once delivery semantics, and duplicate notifications can occur. FIFO deduplication is bounded and does not guarantee exactly-once downstream business execution.

### What is the purpose of an SNS subscription DLQ?

It captures notifications that SNS cannot deliver successfully to a subscribed endpoint after the applicable delivery attempts are exhausted.

### What is the difference between message attribute filtering and body filtering?

Attribute filtering evaluates message attributes. Body filtering evaluates fields in a JSON message body.

The subscription must be configured with the corresponding filter policy scope.

### What happens if a message does not match a filter policy?

SNS excludes that notification from the subscription. It is not treated as a failed delivery to that subscriber.

### Can one SNS topic have different filter policies for different subscribers?

Yes. Each subscription can have its own filter policy, allowing consumers to receive different subsets of the same topic's messages.

### Can filter policies enforce authorization?

No. Filter policies control routing, not access permissions. IAM and resource policies must enforce authorization.

### How would you troubleshoot missing messages?

Investigate the complete delivery path:

1. Verify that the publisher received a successful `Publish` response.
2. Confirm the correct topic ARN and Region.
3. Inspect the subscription status.
4. Check the subscription filter policy and filter scope.
5. Verify message attributes or body structure.
6. Inspect SNS delivery metrics and logs where supported.
7. Check endpoint permissions and availability.
8. Inspect the subscription DLQ.
9. Verify downstream queue or application processing.

### How would you design a reliable SNS-to-SQS pipeline?

Use an SNS topic with a separate SQS queue for each independent consumer. Configure restrictive queue policies, subscription filtering where appropriate, queue-level redrive policies, consumer idempotency, and monitoring.

For SNS-to-SQS delivery failures, configure a subscription DLQ separately.

### Why should an HTTP subscriber acknowledge a notification only after durable acceptance?

Because acknowledging before persistence creates a message-loss risk. If the endpoint returns success and then crashes before storing the event, SNS may consider delivery complete even though the application has lost the work.

### How do you handle an unavailable downstream database?

For an HTTP subscriber, durably accept the notification into an independent queue or inbox before returning success. A background worker can retry database operations with bounded retries and idempotency.

For an SQS-based consumer, allow the message to become visible again or move it to a DLQ according to the queue's retry and redrive configuration.

## Key Takeaways

- SNS publication, endpoint delivery, and downstream business processing are separate stages with different failure boundaries.
- Standard topics can produce duplicate notifications and best-effort ordering; consumers must implement idempotency.
- SNS subscription DLQs handle endpoint delivery failures, while SQS consumer DLQs handle failures after queue delivery.
- Subscription filters support attribute-based and JSON body-based routing, but they must never be treated as authorization controls.
- Production-grade delivery requires endpoint-specific retry configuration, durable acceptance, structured observability, and controlled DLQ recovery.