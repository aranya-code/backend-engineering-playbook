# 04- Configuring Message Filtering

## Overview

Amazon SNS message filtering allows subscribers to receive only the messages relevant to them. Instead of publishing separate messages for every consumer, a publisher sends an event to a topic and SNS evaluates each subscription's filter policy before delivering the message.

Filtering is particularly useful in event-driven microservices where multiple services consume events from a shared domain. For example, an order service can publish `OrderCreated`, `OrderPaid`, and `OrderCancelled` events to one topic. The inventory service may subscribe only to order creation and cancellation events, while the billing service receives payment-related events.

SNS filtering reduces unnecessary message delivery, consumer-side filtering logic, and downstream processing costs. It is a routing mechanism, however, not an authorization boundary or a replacement for consumer-side validation.

## Message Filtering Architecture

A filter policy belongs to an SNS subscription, not to the topic itself. Each subscription can have an independent policy, allowing different consumers to receive different subsets of the same published event stream.

```mermaid
flowchart TD
    P[Backend Publisher] --> T[SNS Topic]
    T --> F1{Inventory Filter}
    T --> F2{Billing Filter}
    T --> F3{Analytics Filter}
    F1 -->|Match| Q1[Inventory SQS Queue]
    F2 -->|Match| Q2[Billing SQS Queue]
    F3 -->|Match| Q3[Analytics SQS Queue]
    F1 -->|No match| D1[No delivery]
    F2 -->|No match| D2[No delivery]
    F3 -->|No match| D3[No delivery]
    Q1 --> C1[Inventory Worker]
    Q2 --> C2[Billing Worker]
    Q3 --> C3[Analytics Consumer]
```

The message flow is:

1. A publisher sends a message to an SNS topic.
2. SNS evaluates the filter policy configured on each subscription.
3. SNS delivers the message to subscriptions whose policies match.
4. Subscriptions whose policies do not match receive no delivery for that message.
5. Matching subscribers process the message according to their own delivery and retry configuration.

A filter mismatch is not a delivery failure. SNS intentionally skips delivery when a message does not satisfy the subscription policy.

## Why Message Filtering Matters

Without filtering, every subscriber may receive every event and implement its own routing logic.

For example, an application with five consumers might publish all events to one topic. Each consumer receives the full event stream, inspects the event type, and discards irrelevant messages.

This creates unnecessary delivery traffic and processing overhead.

| Concern | Consumer-side filtering | SNS subscription filtering |
|---|---|---|
| Routing location | Consumer application | SNS |
| Irrelevant deliveries | Still delivered | Not delivered |
| Consumer complexity | Higher | Lower |
| Network and queue traffic | Potentially higher | Reduced |
| Routing consistency | Implemented independently | Centrally configured per subscription |
| Authorization | Must be enforced separately | Must still be enforced separately |

Use SNS filtering when subscribers share a topic but need different subsets of its events. Keep filtering simple enough to remain understandable and testable.

Filtering should not be used to hide events from consumers that are not authorized to access them. Enforce access through IAM, topic policies, queue policies, encryption policies, and application-level authorization.

## Filter Policy Scope

SNS supports two filtering scopes:

- `MessageAttributes`: Evaluate message attributes attached to the published message.
- `MessageBody`: Evaluate fields inside a JSON message body.

The scope is configured on the subscription using the `FilterPolicyScope` subscription attribute.

### Message attribute filtering

This is the default filtering scope. SNS evaluates the message attributes supplied by the publisher.

Example message:

```json
{
  "event_id": "evt-1001",
  "event_type": "OrderCreated",
  "order_id": "ord-9001",
  "customer_id": "cus-501",
  "total": 2499.00
}
```

Example message attributes:

```json
{
  "event_type": {
    "DataType": "String",
    "StringValue": "OrderCreated"
  },
  "region": {
    "DataType": "String",
    "StringValue": "ap-south-1"
  },
  "priority": {
    "DataType": "String",
    "StringValue": "high"
  }
}
```

A subscription can filter using these attributes without parsing the event body.

**Advantages**

- Keeps routing metadata separate from the business payload.
- Supports publishers with different payload schemas when they share a stable routing contract.
- Makes subscription policies easier to inspect.
- Avoids requiring consumers to parse the message body merely to determine whether an event is relevant.

**Limitations**

- Publishers must consistently populate the expected attributes.
- Missing or incorrectly typed attributes can cause unexpected filtering behavior.
- Attribute values must be represented using SNS-supported message attribute data types.

### Message body filtering

Body filtering evaluates fields in a JSON message body rather than message attributes.

Example event:

```json
{
  "event_id": "evt-1002",
  "event_type": "OrderCreated",
  "order": {
    "id": "ord-9002",
    "region": "ap-south-1",
    "total": 2499.00,
    "priority": "high"
  }
}
```

A subscription can filter using nested fields such as `order.region` or `order.priority`.

Body filtering is useful when routing fields already exist in the event contract and duplicating them as message attributes would create unnecessary maintenance.

**Advantages**

- Avoids duplicating routing metadata.
- Supports filtering on nested JSON fields.
- Keeps routing aligned with the published event schema.

**Limitations**

- The body must contain valid JSON for body-based filtering.
- Changes to the event schema can affect subscription behavior.
- Publishers and subscribers become more tightly coupled to the structure and names of routing fields.
- Non-JSON message bodies cannot satisfy JSON body-filtering policies.

### Choosing the scope

| Requirement | Recommended scope |
|---|---|
| Stable routing metadata separate from business payload | `MessageAttributes` |
| Routing fields already exist in JSON event body | `MessageBody` |
| Different payload schemas share common routing metadata | `MessageAttributes` |
| Routing depends on nested JSON fields | `MessageBody` |
| Non-JSON message body | `MessageAttributes` |

Choose one scope deliberately for each subscription. Do not assume SNS automatically checks both attributes and body fields.

## Filter Policy Structure

A filter policy is a JSON object containing message attribute names or JSON body field names as keys. Each key maps to one or more matching conditions.

Basic example:

```json
{
  "event_type": ["OrderCreated"]
}
```

This policy matches messages where the selected filtering scope contains an `event_type` value equal to `OrderCreated`.

Multiple values for the same key represent alternatives.

```json
{
  "event_type": [
    "OrderCreated",
    "OrderUpdated",
    "OrderCancelled"
  ]
}
```

This matches any of the three event types.

Different keys are combined using AND logic. Values within one key are generally combined using OR logic.

For example:

```json
{
  "event_type": ["OrderCreated", "OrderPaid"],
  "region": ["ap-south-1"]
}
```

The message must satisfy both conditions:

- `event_type` must match either `OrderCreated` or `OrderPaid`.
- `region` must match `ap-south-1`.

Conceptually:

```text
(event_type == "OrderCreated" OR event_type == "OrderPaid")
AND
(region == "ap-south-1")
```

This distinction is important when designing policies with several routing conditions.

## Exact Value Matching

Exact value matching is the simplest filter policy operation.

Example:

```json
{
  "event_type": ["OrderCreated"],
  "environment": ["production"]
}
```

For attribute filtering, the publisher must send both attributes with compatible data types and matching values.

For body filtering, the JSON body must contain both fields at the expected locations.

Example body:

```json
{
  "event_type": "OrderCreated",
  "environment": "production",
  "order_id": "ord-1001"
}
```

A message with `environment` set to `staging` will not match this policy.

### Matching behavior

- String matching is case-sensitive by default.
- A missing field does not match a normal value condition.
- A field with a different value does not match.
- A field with an incompatible type should not be treated as equivalent to the expected value.

Do not depend on implicit type conversion. Publish consistent data types and validate event contracts before publishing.

## Matching Multiple Event Types

A subscription can accept several event types using an array.

Example:

```json
{
  "event_type": [
    "OrderCreated",
    "OrderPaid",
    "OrderCancelled"
  ]
}
```

This is useful when one service handles multiple related domain events.

For example, an order lifecycle worker may need to react to creation, payment, and cancellation events.

Avoid using a broad policy that forwards every event to every consumer simply because the consumer currently ignores most of them. Keep subscriptions aligned with actual responsibilities.

## Filtering with Multiple Attributes

A policy can combine multiple routing attributes.

Example:

```json
{
  "event_type": ["OrderCreated"],
  "region": ["ap-south-1"],
  "priority": ["high", "critical"]
}
```

The policy matches only when:

- The event type is `OrderCreated`.
- The region is `ap-south-1`.
- The priority is either `high` or `critical`.

This allows routing to be based on multiple dimensions without introducing custom routing code into publishers.

Be careful when adding new conditions. Every additional key can reduce the number of matching messages and may unintentionally exclude events if publishers do not populate the field consistently.

## Advanced Filter Policy Operators

SNS supports operators that make filter policies more expressive than exact string matching.

The following examples use message attribute filtering unless otherwise stated. The same operator concepts can be used in JSON body filtering where supported.

### Numeric matching

The `numeric` operator supports numeric comparisons and ranges.

Example:

```json
{
  "price": [
    {
      "numeric": [">=", 100, "<", 1000]
    }
  ]
}
```

This matches numeric values greater than or equal to `100` and less than `1000`.

Supported comparison operators include:

- `=`
- `>`
- `>=`
- `<`
- `<=`

Example for a high-value order:

```json
{
  "order_total": [
    {
      "numeric": [">=", 5000]
    }
  ]
}
```

Use numeric filtering when a subscriber needs events within a business-relevant numeric range.

Production considerations:

- Publish numeric attributes using the SNS `Number` data type when filtering message attributes.
- Ensure body-filtered numeric fields are JSON numbers, not numeric strings.
- Avoid using floating-point values for business decisions that require exact decimal arithmetic.
- Do not use SNS filtering as a substitute for authoritative validation of transaction amounts.

### Prefix matching

The `prefix` operator matches values that begin with a specified string.

Example:

```json
{
  "event_type": [
    {
      "prefix": "Order"
    }
  ]
}
```

This can match values such as:

- `OrderCreated`
- `OrderPaid`
- `OrderCancelled`

It does not match `PaymentReceived`.

Prefix matching is useful when event names follow a stable naming convention.

Avoid overly broad prefixes. A policy such as `prefix: "Order"` may begin matching new event types introduced later, even when the subscriber is not designed to handle them.

### Suffix matching

The `suffix` operator matches values that end with a specified string.

Example:

```json
{
  "file_name": [
    {
      "suffix": ".pdf"
    }
  ]
}
```

This is useful for routing events based on file extensions or standardized naming conventions.

Do not use suffix filtering as a security or content-validation mechanism. Validate file type and content independently.

### Anything-but matching

The `anything-but` operator excludes specified values.

Example:

```json
{
  "environment": [
    {
      "anything-but": ["development", "test"]
    }
  ]
}
```

This matches values other than `development` and `test`.

It is useful when a subscriber should receive most values except a small set of explicitly excluded values.

However, exclusions can become difficult to maintain as new values are introduced. For critical routing, explicit allowlists are often easier to reason about.

### Exists matching

The `exists` operator checks whether a field is present.

Example:

```json
{
  "customer_id": [
    {
      "exists": true
    }
  ]
}
```

This matches messages where `customer_id` exists.

To match messages where the field is absent:

```json
{
  "customer_id": [
    {
      "exists": false
    }
  ]
}
```

Use existence checks when a field is optional and its presence determines routing.

Do not confuse field existence with value validation. A field can exist but still contain an empty, malformed, or semantically invalid value.

### Case-insensitive matching

The `equals-ignore-case` operator performs case-insensitive string matching.

Example:

```json
{
  "region": [
    {
      "equals-ignore-case": "AP-SOUTH-1"
    }
  ]
}
```

This can match `ap-south-1`, `AP-SOUTH-1`, and other case variations.

Use this only when case differences are genuinely insignificant in the event contract. Prefer canonical casing for identifiers and routing fields to reduce ambiguity.

### Combining operators

A field can have multiple alternative conditions.

Example:

```json
{
  "event_type": [
    "OrderCreated",
    {
      "prefix": "Payment"
    }
  ]
}
```

This matches either the exact value `OrderCreated` or a value beginning with `Payment`.

Another example:

```json
{
  "priority": [
    "critical",
    {
      "anything-but": ["low", "normal"]
    }
  ]
}
```

The policy accepts `critical` or values other than `low` and `normal`. Since `critical` is already included in the exclusion-based condition, the exact-value alternative is redundant in this example. Avoid redundant conditions in production policies.

SNS also supports additional policy operators and combinations, subject to service quotas and policy-complexity restrictions. Validate complex policies against the current SNS filter policy documentation and test them with representative messages before deployment.

## Nested JSON Body Filtering

When `FilterPolicyScope` is set to `MessageBody`, SNS can evaluate fields inside nested JSON objects.

Example event:

```json
{
  "event_id": "evt-2001",
  "event_type": "OrderCreated",
  "order": {
    "region": "ap-south-1",
    "priority": "high",
    "customer": {
      "tier": "enterprise"
    }
  }
}
```

Example policy:

```json
{
  "order": {
    "region": ["ap-south-1"],
    "priority": ["high"],
    "customer": {
      "tier": ["enterprise"]
    }
  }
}
```

The policy requires all specified nested conditions to match.

This is useful when the event schema has a clear hierarchy and routing decisions depend on nested business fields.

### Design recommendations

- Keep routing fields stable across event versions.
- Avoid deeply nested policies when a simpler event contract would work.
- Do not make routing depend on fields that are frequently renamed or moved.
- Treat changes to filtered fields as compatibility-sensitive changes.
- Test policies against both matching and non-matching payloads.

A useful event design separates stable envelope metadata from domain-specific details:

```json
{
  "event_id": "evt-2002",
  "event_type": "OrderCreated",
  "event_version": 1,
  "occurred_at": "2026-11-22T10:30:00Z",
  "data": {
    "order_id": "ord-2002",
    "region": "ap-south-1",
    "priority": "high"
  }
}
```

The `event_type` and other stable fields can be used for routing, while `data` contains the domain payload.

## Filtering with Logical OR

By default, different policy keys are combined with AND logic. SNS supports a `$or` policy construct for expressing alternatives across different keys.

Example:

```json
{
  "$or": [
    {
      "event_type": ["OrderCreated"]
    },
    {
      "event_type": ["PaymentReceived"]
    }
  ]
}
```

This expresses alternative policy branches.

A more useful example routes messages when either of two combinations is satisfied:

```json
{
  "$or": [
    {
      "event_type": ["OrderCreated"],
      "region": ["ap-south-1"]
    },
    {
      "event_type": ["PaymentReceived"],
      "priority": ["critical"]
    }
  ]
}
```

Conceptually:

```text
(event_type == "OrderCreated" AND region == "ap-south-1")
OR
(event_type == "PaymentReceived" AND priority == "critical")
```

Use `$or` when a subscriber has multiple distinct routing paths. For simpler policies, prefer straightforward key/value conditions because they are easier to review and maintain.

## Filter Policy Evaluation Considerations

SNS filtering is evaluated independently for each subscription.

A message can match one subscription and fail another. A successful match on one subscription does not influence the evaluation of other subscriptions.

Important behavior:

- A policy does not modify the published message.
- A policy does not transform or enrich the message.
- A non-matching message is not delivered to that subscription.
- A matching message is still subject to the subscription's delivery behavior and retry configuration.
- Filter policies do not provide exactly-once processing.
- A filter policy is not a replacement for application-level validation.

SNS filter policy changes are eventually consistent. After updating a policy, allow time for the change to propagate before relying on it for critical routing decisions.

Do not assume that an immediately updated policy is effective everywhere at the exact moment the API call returns.

## Filter Policy Quotas and Complexity

Filter policies have service-defined size, nesting, and complexity limits. Complex combinations can exceed policy quotas even when the JSON itself is syntactically valid.

Before deploying a policy:

- Check the current SNS quotas for filter policy size and complexity.
- Keep nested policies as simple as possible.
- Avoid unnecessary combinations of wildcard and alternative conditions.
- Prefer multiple subscriptions when separate routing paths have independent operational requirements.
- Validate policies in a non-production environment.

A policy that is difficult to understand is also difficult to troubleshoot. Treat filter policies as application configuration that requires review, version control, and automated validation.

## Configuring Message Filtering with AWS CLI

The following example creates an SNS topic, an SQS queue, grants the topic permission to send messages to the queue, and creates a filtered subscription.

The commands use AWS CLI v2 and assume that the caller has the required IAM permissions.

### Create the SNS topic

```bash
aws sns create-topic \
  --name order-events
```

Capture the returned topic ARN:

```bash
export TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:order-events"
```

### Create the SQS queue

```bash
aws sqs create-queue \
  --queue-name inventory-order-events
```

Capture the queue URL:

```bash
export QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/inventory-order-events"
```

Retrieve the queue ARN:

```bash
export QUEUE_ARN=$(
  aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text
)
```

### Configure the SQS queue policy

SNS requires permission to send messages to the SQS queue.

Create `queue-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderEventsTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-order-events",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        }
      }
    }
  ]
}
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes file://<(jq -n \
    --arg policy "$(cat queue-policy.json)" \
    '{Policy: $policy}')
```

The queue policy restricts SNS delivery to the intended topic. This is important because a broad service-principal permission could allow unintended SNS topics to send messages to the queue.

### Create a filtered subscription

Create `filter-policy.json`:

```json
{
  "event_type": [
    "OrderCreated",
    "OrderCancelled"
  ],
  "region": [
    "ap-south-1"
  ]
}
```

Create the subscription:

```bash
export SUBSCRIPTION_ARN=$(
  aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$QUEUE_ARN" \
    --attributes file://<(jq -n \
      --arg policy "$(cat filter-policy.json)" \
      '{
        FilterPolicy: $policy,
        FilterPolicyScope: "MessageAttributes"
      }') \
    --query SubscriptionArn \
    --output text
)
```

For same-account SNS-to-SQS subscriptions, the subscription can generally be confirmed automatically when the queue policy permits delivery. Cross-account configurations require the appropriate ownership and confirmation flow.

### Verify the subscription attributes

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

Inspect:

- `FilterPolicy`
- `FilterPolicyScope`
- `RawMessageDelivery`
- `SubscriptionArn`
- Delivery and redrive attributes, where configured

### Change the filter policy

Update the policy file and apply it:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value file://filter-policy.json
```

When changing the scope:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody
```

The scope and policy must agree with the publisher's message format. A policy written for message attributes will not automatically work as a body policy.

### Remove the filter policy

To remove the filter policy:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value '{}'
```

An empty policy matches messages without applying filtering conditions. Confirm that this broadens delivery as intended before applying it in production.

## Publishing Messages with Attributes Using Python

When filtering on message attributes, the publisher must supply the attributes in the SNS `MessageAttributes` parameter.

The following example uses Boto3.

Install the dependency:

```bash
pip install boto3
```

Publisher implementation:

```python
import json
import os
from decimal import Decimal

import boto3


class OrderEventPublisher:
    def __init__(self, topic_arn: str) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client(
            "sns",
            region_name=os.getenv("AWS_REGION", "ap-south-1"),
        )

    def publish_order_created(
        self,
        *,
        event_id: str,
        order_id: str,
        region: str,
        total: Decimal,
    ) -> str:
        event = {
            "event_id": event_id,
            "event_type": "OrderCreated",
            "event_version": 1,
            "order_id": order_id,
            "total": str(total),
        }

        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "OrderCreated",
                },
                "region": {
                    "DataType": "String",
                    "StringValue": region,
                },
            },
        )

        return response["MessageId"]


publisher = OrderEventPublisher(
    topic_arn=os.environ["SNS_TOPIC_ARN"],
)
```

Important implementation details:

- The SNS topic ARN is supplied through configuration rather than hardcoded.
- The message body contains the domain event.
- Routing attributes are explicitly supplied.
- The publisher uses a stable event ID generated by the application.
- The returned SNS message ID identifies the SNS publication, not the downstream business operation.

In production, use workload IAM roles rather than static AWS credentials. Add bounded retries for transient failures and integrate publishing with a transactional outbox when the event represents a database transaction.

## Publishing Numeric Attributes

Numeric filters require the publisher to use the SNS `Number` attribute data type.

Example:

```python
response = sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(event),
    MessageAttributes={
        "order_total": {
            "DataType": "Number",
            "StringValue": "7500.00",
        },
    },
)
```

A corresponding filter policy:

```json
{
  "order_total": [
    {
      "numeric": [">=", 5000]
    }
  ]
}
```

Do not publish a numeric value as a `String` attribute when the subscription expects numeric filtering. Keep the attribute data type consistent across publishers.

## Filtering JSON Message Bodies

For body filtering, the routing fields must exist in the JSON message itself.

Example publisher:

```python
import json

event = {
    "event_id": "evt-3001",
    "event_type": "OrderCreated",
    "order": {
        "region": "ap-south-1",
        "priority": "high",
    },
}

response = sns.publish(
    TopicArn=topic_arn,
    Message=json.dumps(event),
)
```

Example body filter policy:

```json
{
  "event_type": ["OrderCreated"],
  "order": {
    "region": ["ap-south-1"],
    "priority": ["high"]
  }
}
```

Configure the subscription with:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody
```

Do not include `MessageAttributes` merely because the policy uses the same field names. SNS evaluates only the configured scope.

## Implementing Filter Policies with Terraform

Infrastructure as Code makes subscription filtering repeatable and reviewable.

Example Terraform configuration:

```hcl
resource "aws_sns_topic" "order_events" {
  name = "order-events"
}

resource "aws_sqs_queue" "inventory_events" {
  name = "inventory-order-events"
}

data "aws_iam_policy_document" "inventory_queue_policy" {
  statement {
    sid    = "AllowOrderEventsTopic"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = ["sqs:SendMessage"]

    resources = [
      aws_sqs_queue.inventory_events.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"

      values = [
        aws_sns_topic.order_events.arn
      ]
    }
  }
}

resource "aws_sqs_queue_policy" "inventory_events" {
  queue_url = aws_sqs_queue.inventory_events.id
  policy    = data.aws_iam_policy_document.inventory_queue_policy.json
}

resource "aws_sns_topic_subscription" "inventory_events" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory_events.arn

  filter_policy = jsonencode({
    event_type = [
      "OrderCreated",
      "OrderCancelled"
    ]

    region = [
      "ap-south-1"
    ]
  })

  filter_policy_scope = "MessageAttributes"

  depends_on = [
    aws_sqs_queue_policy.inventory_events
  ]
}
```

The explicit dependency ensures that the queue policy is established before Terraform creates the subscription.

For body filtering, change the policy to match the JSON body and set:

```hcl
filter_policy_scope = "MessageBody"
```

### Terraform design recommendations

- Keep filter policies in version control.
- Review changes to routing conditions like application code changes.
- Use separate policies for independently operated subscriptions.
- Avoid broad queue policies.
- Use environment-specific topic and queue names.
- Validate policy JSON in CI before applying infrastructure changes.
- Inspect the deployed subscription attributes after applying Terraform.

Terraform manages the configured policy, but it does not validate that the application actually publishes the expected attributes or JSON fields. That contract must be tested separately.

## Message Filtering in a Microservices Architecture

Consider an e-commerce system with several backend services.

The order service publishes events to an SNS topic. Inventory, billing, notifications, and analytics services subscribe independently.

| Consumer | Required events | Routing condition |
|---|---|---|
| Inventory | `OrderCreated`, `OrderCancelled` | Region is supported |
| Billing | `OrderPaid`, `RefundRequested` | Payment-related event |
| Notifications | `OrderCreated`, `OrderPaid`, `OrderCancelled` | Customer notification enabled |
| Analytics | All supported order events | No additional restriction |

Each service receives only the events relevant to its responsibility.

This architecture reduces unnecessary queue traffic and keeps routing configuration outside individual consumer implementations.

### Example event flow

```mermaid
sequenceDiagram
    participant API as Order API
    participant DB as PostgreSQL
    participant O as Outbox Relay
    participant SNS as SNS Topic
    participant I as Inventory Queue
    participant B as Billing Queue
    participant N as Notification Queue

    API->>DB: Save order and outbox event
    DB-->>API: Transaction committed
    O->>DB: Read pending event
    O->>SNS: Publish event with attributes
    SNS->>SNS: Evaluate subscription policies
    SNS->>I: Deliver if inventory policy matches
    SNS->>B: Deliver if billing policy matches
    SNS->>N: Deliver if notification policy matches
    O->>DB: Mark outbox event published
```

The outbox relay should use a stable event ID and handle duplicate publication. SNS filtering does not eliminate the need for idempotent consumers.

## Integrating Filtering with Django and FastAPI

Filtering should generally be configured in AWS infrastructure rather than implemented as conditional logic in every API endpoint.

The backend application is responsible for publishing a consistent event contract. SNS is responsible for subscription-level routing.

A typical architecture is:

1. Django or FastAPI receives a REST request.
2. The application validates the request and applies business rules.
3. The database transaction stores business state and an outbox event.
4. An outbox worker publishes the event to SNS.
5. SNS evaluates each subscription's filter policy.
6. Matching SQS queues receive the event.
7. Consumer workers process messages idempotently.

### Example event contract

```python
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from typing import Any
from uuid import UUID


@dataclass(frozen=True)
class OrderCreated:
    event_id: UUID
    order_id: UUID
    region: str
    occurred_at: datetime
    event_version: int = 1

    def to_payload(self) -> dict[str, Any]:
        return {
            "event_id": str(self.event_id),
            "event_type": "OrderCreated",
            "event_version": self.event_version,
            "order_id": str(self.order_id),
            "region": self.region,
            "occurred_at": self.occurred_at.astimezone(
                timezone.utc
            ).isoformat(),
        }
```

A publisher can serialize this event and attach the routing attributes required by the SNS subscription.

The event contract should be shared and versioned deliberately. Avoid allowing each API endpoint to invent its own attribute names or event type conventions.

### Django integration considerations

For Django applications:

- Create the outbox event in the same database transaction as the business record.
- Publish asynchronously from a Celery worker or dedicated relay.
- Keep SNS API calls outside the request transaction.
- Persist publication attempts and error details.
- Make the relay safe to retry.
- Use stable event IDs across retries.

### FastAPI integration considerations

For FastAPI applications:

- Keep AWS publishing logic in a dedicated service or adapter.
- Use dependency injection for the publisher.
- Avoid creating a new Boto3 client for every request.
- Use a background worker or outbox relay for durable event publication.
- Do not rely solely on in-process background tasks for events that must survive process termination.

Filtering configuration should remain consistent across environments. A publisher that sends `region` as an attribute in one environment but only inside the JSON body in another will produce different routing behavior.

## Testing Message Filter Policies

A filter policy must be tested against both matching and non-matching messages.

Testing only a successful match is insufficient. A policy can appear to work while silently excluding legitimate events.

### Test matrix

For this policy:

```json
{
  "event_type": ["OrderCreated"],
  "region": ["ap-south-1"]
}
```

Use a test matrix such as:

| Test case | Event type | Region | Expected result |
|---|---|---|---|
| Valid event | `OrderCreated` | `ap-south-1` | Match |
| Wrong event type | `OrderPaid` | `ap-south-1` | No match |
| Wrong region | `OrderCreated` | `us-east-1` | No match |
| Missing event type | Missing | `ap-south-1` | No match |
| Missing region | `OrderCreated` | Missing | No match |
| Case mismatch | `ordercreated` | `ap-south-1` | No match |

### Local policy validation

A small Python test can validate the application's expected routing contract before publishing messages.

```python
def should_route_to_inventory(
    event_type: str | None,
    region: str | None,
) -> bool:
    return (
        event_type == "OrderCreated"
        and region == "ap-south-1"
    )


def test_inventory_filter_contract() -> None:
    assert should_route_to_inventory(
        "OrderCreated",
        "ap-south-1",
    )

    assert not should_route_to_inventory(
        "OrderPaid",
        "ap-south-1",
    )

    assert not should_route_to_inventory(
        "OrderCreated",
        "us-east-1",
    )

    assert not should_route_to_inventory(
        None,
        "ap-south-1",
    )
```

This test checks the application's expected routing contract. It does not reproduce the SNS filtering engine. AWS integration tests are still necessary to verify actual subscription behavior.

### Integration testing procedure

1. Create a test topic and subscriber queue.
2. Apply the intended filter policy.
3. Publish a message that should match.
4. Publish a message that should not match.
5. Read from the subscriber queue.
6. Verify that only matching messages arrive.
7. Repeat with missing attributes, incorrect types, and boundary values.
8. Verify behavior after updating the policy.
9. Delete test resources after validation.

For body filtering, test valid JSON, missing nested fields, incorrect field types, and schema-version changes.

Do not use production queues for exploratory filter-policy testing.

## Monitoring and Troubleshooting

SNS filtering can cause messages to be intentionally excluded from a subscription. This is different from delivery failure, so monitoring must distinguish routing behavior from delivery health.

### Relevant CloudWatch metrics

| Metric | Operational meaning |
|---|---|
| `NumberOfMessagesPublished` | Messages published to the topic |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered |
| `NumberOfNotificationsFailed` | Delivery attempts that failed |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by filtering |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Messages filtered out because required attributes were invalid or missing |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Messages filtered out because message attributes were absent |

Metric availability and dimensions depend on the SNS configuration and delivery protocol. Confirm the metrics exposed for the actual topic and subscription before building dashboards or alarms.

### Operational monitoring strategy

Monitor:

- Published message volume.
- Delivered notification volume.
- Filtered-out notification volume.
- Invalid or missing attribute filtering.
- Delivery failures.
- SQS queue depth and oldest-message age.
- Consumer processing failures.
- Dead-letter queue activity.

A rise in filtered messages is not automatically an incident. It may be expected when a subscription intentionally receives only a small portion of the topic's traffic.

Investigate when the filtering rate changes unexpectedly or when downstream services report missing events.

### Troubleshooting common problems

| Symptom | Likely cause | Investigation |
|---|---|---|
| No messages reach the queue | Policy does not match | Inspect policy and published attributes |
| Only some event types arrive | Event value mismatch | Check exact values and casing |
| All messages are filtered | Wrong filter scope | Verify `FilterPolicyScope` |
| Body filtering never matches | Invalid JSON or incorrect field path | Inspect the published body |
| Numeric filter does not match | Attribute is a string instead of a number | Check `DataType` |
| Messages stop after policy update | New policy excludes expected events | Review the deployed policy and propagation |
| SNS reports delivery failures | Queue policy or endpoint configuration is incorrect | Inspect SNS delivery metrics and SQS resource policy |
| Messages reach the wrong consumers | Policy is too broad | Review prefixes, alternatives, and exclusions |

### Debugging workflow

```mermaid
flowchart TD
    A[Expected event missing] --> B{Was event published?}
    B -->|No| C[Inspect publisher and outbox]
    B -->|Yes| D{Does subscription exist?}
    D -->|No| E[Inspect subscription configuration]
    D -->|Yes| F{Does filter policy match?}
    F -->|No| G[Inspect scope, keys, values and types]
    F -->|Yes| H{Was delivery successful?}
    H -->|No| I[Inspect endpoint permissions and delivery failures]
    H -->|Yes| J[Inspect queue and consumer processing]
```

When troubleshooting, compare the exact published message and attributes with the deployed subscription policy. Do not rely only on the application model or an assumed event structure.

## Security Considerations

Message filtering controls delivery selection, not access authorization.

A subscriber that is not supposed to access sensitive events must not rely on a filter policy to protect that information.

Use multiple security layers:

- Restrict `sns:Publish` to authorized publisher roles.
- Restrict `sqs:SendMessage` to the intended SNS topic using `aws:SourceArn`.
- Restrict consumer permissions to the required SQS queues.
- Use least-privilege IAM policies.
- Enable encryption at rest where required.
- Review KMS key policies for SNS and SQS integrations.
- Avoid placing secrets or unnecessary personal data in event payloads.
- Validate event contents in consumers even when SNS filtering is configured.

For cross-account subscriptions, review both the SNS topic policy and SQS queue policy. Resource policies and identity policies must collectively permit the intended operations without granting broader access.

Filter policies are not a substitute for tenant isolation. If events contain data belonging to different tenants, enforce tenant-level access controls through architecture, permissions, and application logic.

## Scalability and Performance

SNS evaluates subscription policies as part of its message delivery process. Filtering reduces downstream delivery volume, but it does not eliminate the cost of publishing messages to the topic or evaluating subscriptions.

For a topic with many subscribers:

- Keep policies small and understandable.
- Avoid unnecessary subscriptions.
- Use dedicated topics when event domains have distinct ownership or security requirements.
- Monitor delivery and filtering rates.
- Keep consumer queues independently scalable.
- Design consumers for duplicate delivery and retries.

### Filtering versus separate topics

| Design | Advantages | Limitations |
|---|---|---|
| One topic with multiple filter policies | Shared event stream, fewer publishing destinations | Policies become more complex as subscribers grow |
| Separate topics by domain | Clear ownership and isolation | Publishers may need to publish to multiple topics |
| One topic per event type | Simple subscription routing | More infrastructure and topic management |
| Broad topic with consumer-side filtering | Minimal SNS configuration | More unnecessary delivery and consumer work |

Choose the design based on domain boundaries, security requirements, ownership, and operational complexity. Do not create a large number of topics solely to avoid writing simple filter policies.

## Reliability and Event Contract Evolution

Filtering introduces a dependency between the publisher's event contract and the subscriber's policy.

A change to an event field can cause a subscriber to stop receiving messages even though publishing continues successfully.

For example, changing:

```json
{
  "region": "ap-south-1"
}
```

to:

```json
{
  "deployment_region": "ap-south-1"
}
```

breaks a body filter that still expects `region`.

The same issue occurs when message attribute names or data types change.

### Schema evolution recommendations

- Treat routing fields as part of the event contract.
- Version event schemas explicitly.
- Avoid renaming filter-dependent fields without a migration plan.
- Test old and new event versions against subscription policies.
- Deploy compatible publisher and subscriber changes in a controlled sequence.
- Keep a record of policy changes alongside application releases.

When changing a routing field, a safe migration may involve temporarily publishing both old and new fields, updating subscription policies, verifying delivery, and then removing the old field after all consumers have migrated.

### Replay and recovery

SNS filtering is applied when messages are published and routed. Do not assume that changing a filter policy will automatically recover messages that were previously excluded.

If an event was not delivered to a subscription because it did not match the policy, the subscriber cannot recover it from its SQS queue.

For important event streams, design an explicit recovery mechanism:

- Persist domain events or outbox records.
- Retain an authoritative event history where required.
- Support controlled republishing.
- Use stable event IDs.
- Make consumers idempotent.
- Record replay operations for auditability.

A filter policy is a routing configuration, not a durable event archive.

## Cost Considerations

Message filtering can reduce downstream costs by preventing irrelevant notifications from reaching subscriber endpoints.

Potential savings include:

- Fewer SQS requests and stored messages.
- Less consumer compute.
- Lower downstream processing and logging volume.
- Reduced unnecessary network and integration traffic.

However, filtering does not make SNS publishing free, and it does not eliminate all costs associated with topic operations or subscription management.

Estimate costs using actual publication volume, subscription count, delivery volume, SQS request patterns, retention, retries, encryption, and consumer runtime.

Do not optimize only for the number of messages delivered. A design with many complicated subscriptions may create operational overhead that outweighs modest delivery savings.

## Production Best Practices

- Use message attributes for stable routing metadata when publishers share a consistent routing contract.
- Use body filtering when routing fields naturally belong in the JSON event body.
- Keep policies explicit and small.
- Prefer exact matching for critical business routing.
- Use prefix, suffix, numeric, and exclusion operators only when their behavior is intentional.
- Treat filter policies as version-controlled infrastructure configuration.
- Test both matching and non-matching cases.
- Monitor filtered messages separately from delivery failures.
- Keep consumer-side validation and idempotency.
- Use transactional outbox publishing for events tied to database transactions.
- Do not use filtering as a security boundary.
- Plan schema migrations for every field used by a filter policy.
- Document the purpose and expected match rate of each subscription.

## Operational Checklist

### Configuration

- [ ] Correct SNS topic and subscription are configured.
- [ ] Filter policy is valid JSON.
- [ ] `FilterPolicyScope` matches the publisher's message format.
- [ ] Attribute names and data types are consistent.
- [ ] Body-filtered fields exist at the expected JSON paths.
- [ ] Queue policy permits delivery from only the intended topic.

### Testing

- [ ] Matching messages are delivered.
- [ ] Non-matching messages are excluded.
- [ ] Missing fields are tested.
- [ ] Incorrect data types are tested.
- [ ] Case sensitivity is tested.
- [ ] Numeric boundaries are tested where applicable.
- [ ] Policy updates are tested after propagation.
- [ ] Event schema compatibility is verified.

### Production operations

- [ ] SNS delivery and filtering metrics are monitored.
- [ ] SQS backlog and oldest-message age are monitored.
- [ ] Delivery failures and DLQ activity are monitored.
- [ ] Filter policies are reviewed through infrastructure changes.
- [ ] Replay and recovery procedures are documented.
- [ ] Consumers remain idempotent and validate incoming events.

## Key Takeaways

- SNS filter policies are configured per subscription, allowing each consumer to receive only the messages relevant to its responsibilities.
- `MessageAttributes` filtering evaluates publisher-supplied attributes, while `MessageBody` filtering evaluates fields in a JSON message body.
- Different policy keys are combined with AND logic, while multiple values for a key provide alternatives; advanced operators support numeric, prefix, suffix, existence, and exclusion matching.
- Filtering reduces unnecessary delivery but does not provide authorization, durable event retention, exactly-once processing, or automatic recovery of excluded messages.
- Treat routing fields and filter policies as versioned production contracts, and test, monitor, and review them alongside application and infrastructure changes.