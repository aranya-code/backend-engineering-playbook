# 03- Message Filtering Best Practices

## Overview

Amazon Simple Notification Service (Amazon SNS) message filtering allows subscribers to receive only the messages relevant to their workloads. Instead of creating separate topics for every event variation, publishers can send messages to a shared topic while SNS evaluates subscription filter policies and determines which subscribers should receive each message.

Filtering reduces unnecessary message delivery, limits consumer-side processing, and simplifies event distribution across microservices.

For example, an order service may publish several event types to one `order-events` topic:

- `order.created`
- `order.confirmed`
- `order.cancelled`
- `order.shipped`

The inventory service may need only `order.created` and `order.cancelled`, while the notification service may need all four event types.

SNS filtering allows these consumers to share the topic without receiving every event.

Production filtering requires careful design. Incorrect filter policies can silently suppress expected deliveries, unstable event attributes can break routing, and overly complex policies can become difficult to maintain.

## How SNS Message Filtering Works

### Subscription-Level Filtering

A filter policy belongs to an SNS subscription, not to the topic itself.

When a publisher sends a message:

1. SNS accepts the message.
2. SNS evaluates each subscription's filter policy.
3. Matching subscriptions receive delivery attempts.
4. Non-matching subscriptions do not receive the message.
5. Each matching endpoint handles the message independently.

```mermaid
flowchart TD
    A[Order Service] -->|Publish event| B[SNS Topic: order-events]

    B --> C{Inventory Filter}
    B --> D{Notification Filter}
    B --> E{Analytics Filter}

    C -->|Match| F[Inventory Queue]
    C -->|No match| G[No Delivery]

    D -->|Match| H[Notification Queue]
    D -->|No match| I[No Delivery]

    E -->|Match| J[Analytics Queue]
    E -->|No match| K[No Delivery]
```

Filtering happens before endpoint delivery. A non-matching subscription does not receive the message and therefore does not need to discard it in application code.

### Why Subscription Filtering Matters

Without filtering, every subscriber receives every message and must inspect the payload.

This creates unnecessary:

- Network traffic.
- Queue storage.
- Consumer invocations.
- Message parsing.
- Application-level filtering logic.
- Operational complexity.

With SNS filtering, routing decisions are centralized at the distribution layer.

However, filtering is not a replacement for authorization or business validation. Consumers must still validate incoming events and enforce their own business rules.

## Filter Policy Scopes

SNS supports two filter policy scopes:

- `MessageAttributes`
- `MessageBody`

The scope determines which part of the published message SNS evaluates.

### Message Attribute Filtering

Message attribute filtering evaluates metadata explicitly supplied by the publisher through SNS message attributes.

Use it for stable routing metadata such as:

- Event type.
- Event version.
- Tenant identifier.
- Region.
- Priority.
- Business domain.

Example publication:

```python
import json
import boto3

sns = boto3.client("sns", region_name="ap-south-1")

event = {
    "event_id": "evt-10025",
    "event_type": "order.created",
    "schema_version": 1,
    "payload": {
        "order_id": "ORD-10025",
        "customer_id": "CUST-501",
        "total_amount": 1499.00,
    },
}

response = sns.publish(
    TopicArn="arn:aws:sns:ap-south-1:123456789012:order-events",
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
        "priority": {
            "DataType": "String",
            "StringValue": "high",
        },
    },
)

print(response["MessageId"])
```

Corresponding filter policy:

```json
{
  "event_type": [
    "order.created"
  ],
  "priority": [
    "high"
  ]
}
```

The subscription receives messages only when both attribute conditions match.

### Message Body Filtering

Message body filtering evaluates properties inside a JSON message body.

Use it when routing depends on structured business data rather than separately published message attributes.

Example message:

```json
{
  "event_id": "evt-10025",
  "event_type": "order.created",
  "payload": {
    "region": "ap-south-1",
    "priority": "high",
    "total_amount": 1499.00
  }
}
```

Filter policy:

```json
{
  "payload": {
    "priority": [
      "high"
    ],
    "region": [
      "ap-south-1"
    ]
  }
}
```

Configure the subscription to use message body filtering:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody
```

The message body must be valid JSON for body filtering to work as intended.

### Comparing Filter Scopes

| Characteristic | Message attributes | Message body |
|---|---|---|
| Evaluated data | SNS message attributes | JSON message body |
| Publisher requirement | Explicitly publish attributes | Publish structured JSON |
| Payload dependency | Lower | Higher |
| Suitable for | Event type, priority, tenant, routing metadata | Nested business properties |
| Schema coupling | Attribute contract | Payload schema |
| Recommended use | Stable routing metadata | Routing based on business payload fields |

Prefer message attributes for routing information that should remain independent of the business payload.

Use message body filtering when the routing decision genuinely depends on nested payload properties.

## Filter Policy Matching Semantics

Understanding matching behavior is essential because an incorrect policy can prevent expected message delivery.

### Multiple Attributes Use AND Logic

Different attribute names in a filter policy are combined using AND logic.

Example:

```json
{
  "event_type": [
    "order.created"
  ],
  "environment": [
    "production"
  ]
}
```

A message must satisfy both conditions:

```text
event_type = order.created
AND
environment = production
```

### Multiple Values Use OR Logic

Multiple values under the same attribute use OR logic.

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

The subscription receives either event type.

```text
event_type = order.created
OR
event_type = order.cancelled
```

### Combining AND and OR

Consider this policy:

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ],
  "priority": [
    "high",
    "critical"
  ]
}
```

The effective condition is:

```text
(event_type = order.created OR event_type = order.cancelled)
AND
(priority = high OR priority = critical)
```

This behavior is useful when subscribers need multiple event types but only for selected priority levels.

### Nested Message Body Filtering

Message body policies can evaluate nested JSON properties.

Example:

```json
{
  "event_type": "order.created",
  "order": {
    "region": "ap-south-1",
    "payment": {
      "status": "confirmed"
    }
  }
}
```

Filter policy:

```json
{
  "order": {
    "payment": {
      "status": [
        "confirmed"
      ]
    }
  }
}
```

Keep nested filter structures aligned with the published JSON contract. A field rename or structural change can affect delivery without producing an application-level exception.

## Advanced Filter Policy Operators

SNS supports additional filter policy operators for more expressive matching.

Use these operators only when they simplify a genuine routing requirement. Complex policies increase maintenance and testing effort.

### Prefix Matching

Prefix matching accepts values that begin with a specified string.

Example:

```json
{
  "event_type": [
    {
      "prefix": "order."
    }
  ]
}
```

This can match event types such as:

```text
order.created
order.cancelled
order.shipped
```

It can be useful when a subscriber handles an entire event family.

Avoid overly broad prefixes that unintentionally include future event types.

### Anything-But Matching

The `anything-but` operator excludes specified values.

```json
{
  "environment": [
    {
      "anything-but": [
        "development"
      ]
    }
  ]
}
```

This policy matches values other than `development`.

Use exclusions carefully. New values may be included automatically even when the consumer has not been designed to handle them.

For strict production routing, explicit allowlists are often safer than broad exclusions.

### Numeric Matching

Numeric matching supports comparison operators for numeric message attributes or JSON numeric properties.

```json
{
  "total_amount": [
    {
      "numeric": [
        ">",
        1000,
        "<=",
        10000
      ]
    }
  ]
}
```

This matches numeric values greater than 1,000 and less than or equal to 10,000.

Use numeric filtering when the subscriber's responsibility genuinely depends on a numeric threshold.

Do not publish numeric values as strings when the filter expects numeric values.

### Exists Matching

The `exists` operator checks whether a property is present.

```json
{
  "customer_id": [
    {
      "exists": true
    }
  ]
}
```

To match messages where the property is absent:

```json
{
  "customer_id": [
    {
      "exists": false
    }
  ]
}
```

This can support optional metadata, but using property existence as a substitute for schema validation is discouraged.

### Wildcard Matching

Wildcard matching supports patterns with `*` in supported filter policy structures.

Example:

```json
{
  "event_type": [
    {
      "wildcard": "order.*"
    }
  ]
}
```

Wildcard policies can be useful for event families, but broad patterns may unintentionally match future event types.

Use explicit event names when consumer behavior differs between event types.

### CIDR Matching

CIDR matching can filter IP address values against a network range.

```json
{
  "source_ip": [
    {
      "cidr": "10.0.0.0/16"
    }
  ]
}
```

Use this only when IP-based routing is part of the event distribution contract.

Do not treat SNS filtering as a network security boundary. Access control must still be enforced through IAM, resource policies, and endpoint security.

### Operator Reference

| Operator | Purpose | Example use case |
|---|---|---|
| `prefix` | Match values beginning with a string | Event family routing |
| `anything-but` | Exclude selected values | Exclude a known environment |
| `numeric` | Compare numeric values | Amount or threshold routing |
| `exists` | Check property presence | Optional metadata |
| `wildcard` | Match supported wildcard patterns | Event category routing |
| `cidr` | Match IP addresses against a network range | Source network classification |

Check the current SNS filter policy quotas and supported operator combinations before deploying complex policies.

## Designing Filter Policies for Microservices

### Filter by Event Type

Event type is one of the most common routing attributes.

Example subscriptions:

| Subscriber | Required events |
|---|---|
| Inventory service | `order.created`, `order.cancelled` |
| Notification service | `order.created`, `order.confirmed`, `order.shipped` |
| Analytics service | All order events |
| Fulfillment service | `order.confirmed` |

Inventory filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

Notification filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.confirmed",
    "order.shipped"
  ]
}
```

This approach keeps routing rules close to subscription configuration rather than duplicating event-type checks across every consumer.

### Filter by Environment

Environment filtering can be useful when a topic is intentionally shared across isolated processing paths.

```json
{
  "environment": [
    "production"
  ]
}
```

However, separate AWS accounts or isolated infrastructure per environment are generally preferable for production systems with strict security and deployment boundaries.

Do not rely on a filter policy to isolate development and production data when the underlying topic and access policies are shared.

### Filter by Tenant

Multi-tenant systems may use a tenant attribute to route messages to tenant-specific consumers.

```json
{
  "tenant_id": [
    "tenant-100"
  ]
}
```

Consider the operational cost of creating and managing a subscription for every tenant.

For large tenant populations, a small number of shared consumers with application-level tenant routing may be more manageable.

Never use a tenant filter policy as the only authorization mechanism. Consumers must validate tenant ownership and enforce access controls independently.

### Filter by Priority

Priority-based filtering can separate high-priority work from normal processing.

```json
{
  "priority": [
    "critical",
    "high"
  ]
}
```

A dedicated high-priority subscription can use a separate SQS queue with its own worker pool.

```mermaid
flowchart TD
    A[Application Publisher] --> B[SNS Topic]

    B --> C{High Priority Filter}
    B --> D{Normal Priority Filter}

    C -->|Match| E[High Priority SQS]
    D -->|Match| F[Normal Priority SQS]

    E --> G[High Priority Workers]
    F --> H[Standard Workers]
```

This allows independent scaling and processing capacity.

Priority should be part of a documented event contract. Do not allow arbitrary publishers to mark every event as critical.

## Designing Stable Routing Attributes

### Separate Routing Metadata from Business Payload

Routing attributes should be stable, predictable, and documented.

Recommended metadata:

```json
{
  "event_type": "order.created",
  "schema_version": 1,
  "domain": "orders",
  "priority": "high",
  "environment": "production"
}
```

Business payload:

```json
{
  "order_id": "ORD-10025",
  "customer_id": "CUST-501",
  "total_amount": 1499.00,
  "currency": "INR"
}
```

This separation reduces coupling between subscription configuration and business payload changes.

For example, adding a new field to an order payload should not require changing subscription filters unless the routing requirement itself changes.

### Avoid Unstable Attributes

Avoid filtering on:

- Human-readable descriptions.
- Frequently changing display names.
- Optional fields without defined semantics.
- Fields derived from mutable database records.
- Internal implementation-specific values.
- Unversioned status strings.

Use stable identifiers and controlled enumerations.

### Maintain an Event Routing Contract

Document the routing metadata for each event type.

| Attribute | Type | Example | Contract |
|---|---|---|---|
| `event_type` | String | `order.created` | Required |
| `schema_version` | Number | `1` | Required |
| `priority` | String | `high` | Optional |
| `domain` | String | `orders` | Required |
| `tenant_id` | String | `tenant-100` | Workload-dependent |

The contract should define:

- Allowed values.
- Required and optional fields.
- Data types.
- Default behavior.
- Compatibility expectations.
- Responsible owning team.

## Managing Filter Policies with AWS CLI

### Create a Subscription

```bash
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol sqs \
  --notification-endpoint "$QUEUE_ARN"
```

For an SQS endpoint, ensure its queue policy permits the intended SNS topic to call `sqs:SendMessage`.

### Configure a Filter Policy

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value '{"event_type":["order.created","order.cancelled"]}'
```

### Configure the Filter Scope

For message attributes:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageAttributes
```

For message body filtering:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody
```

### Inspect Subscription Configuration

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

Review:

- `FilterPolicy`
- `FilterPolicyScope`
- `RawMessageDelivery`
- `DeliveryPolicy`
- `RedrivePolicy`, where supported and configured

### Remove a Filter Policy

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value '{}'
```

An empty filter policy removes message-based filtering for that subscription.

Changes to filter policies can take time to become fully effective. Do not assume that an update immediately changes delivery behavior across all in-flight messages.

## Terraform Filter Policy Configuration

Manage filter policies through infrastructure as code to keep subscription behavior reviewable and reproducible.

```hcl
resource "aws_sns_topic" "order_events" {
  name = "prod-order-events"
}

resource "aws_sqs_queue" "inventory" {
  name = "prod-inventory-events"
}

resource "aws_sqs_queue_policy" "inventory" {
  queue_url = aws_sqs_queue.inventory.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrderTopicDelivery"
        Effect = "Allow"
        Principal = {
          Service = "sns.amazonaws.com"
        }
        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.inventory.arn
        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.order_events.arn
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  raw_message_delivery = true

  filter_policy = jsonencode({
    event_type = [
      "order.created",
      "order.cancelled"
    ]
    priority = [
      "high",
      "critical"
    ]
  })

  filter_policy_scope = "MessageAttributes"

  depends_on = [
    aws_sqs_queue_policy.inventory
  ]
}
```

Production considerations:

- Keep filter policies in version control.
- Review changes through pull requests.
- Validate JSON structure in CI.
- Test policies against representative event fixtures.
- Avoid manually modifying subscription attributes outside Terraform.
- Review the impact of policy changes before deployment.
- Monitor consumer delivery after changes.

## Testing Filter Policies

### Why Testing Is Important

A syntactically valid filter policy can still be logically incorrect.

For example, this policy:

```json
{
  "event_type": [
    "order.created"
  ],
  "environment": [
    "production"
  ]
}
```

will not match a message that contains only the `event_type` attribute.

The missing `environment` attribute causes the message not to match the complete policy.

Filtering failures can be difficult to detect because non-matching messages are intentionally not delivered to the subscription.

### Test Representative Cases

For each subscription, test:

- Expected event types.
- Unexpected event types.
- Missing attributes.
- Incorrect attribute types.
- Multiple allowed values.
- Boundary values for numeric filters.
- Nested body properties.
- Optional fields.
- Newly introduced event types.

Example test matrix:

| Event | Expected result | Reason |
|---|---|---|
| `order.created`, production | Match | Both required conditions match |
| `order.cancelled`, production | Match | Allowed event type |
| `order.shipped`, production | No match | Event type not allowed |
| `order.created`, development | No match | Environment mismatch |
| `order.created`, missing environment | No match | Required filter attribute missing |

### Validate Policy Logic Before Deployment

A local policy test can catch basic mistakes before applying infrastructure changes.

```python
def matches_inventory_policy(event):
    allowed_event_types = {
        "order.created",
        "order.cancelled",
    }

    allowed_priorities = {
        "high",
        "critical",
    }

    return (
        event.get("event_type") in allowed_event_types
        and event.get("priority") in allowed_priorities
    )


def test_inventory_filter_policy():
    event = {
        "event_type": "order.created",
        "priority": "high",
    }

    assert matches_inventory_policy(event)

    rejected_event = {
        "event_type": "order.shipped",
        "priority": "high",
    }

    assert not matches_inventory_policy(rejected_event)
```

This test verifies application-level routing expectations. It is not a complete implementation of the SNS filter policy engine.

For production validation, also test the actual deployed SNS subscription with representative messages in an isolated AWS environment.

## Observability and Troubleshooting

### Filtering Is Different from Delivery Failure

A message that does not match a subscription filter is intentionally not delivered. It should not be treated as an endpoint delivery failure.

This distinction matters when interpreting metrics.

| Condition | Expected behavior |
|---|---|
| Message matches filter | SNS attempts endpoint delivery |
| Message does not match filter | No delivery attempt to that subscription |
| Endpoint unavailable | Delivery failure and retry behavior may apply |
| Endpoint rejects message | Delivery failure |
| Consumer receives message but fails processing | Consumer-level failure |

### Monitoring Strategy

Monitor:

- Number of messages published.
- Number of notifications delivered.
- Number of failed notifications.
- SQS queue depth.
- Age of oldest SQS message.
- Consumer processing success.
- Application-level event counts by type.
- Expected versus actual subscriber processing volume.

SNS CloudWatch metrics include:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`

Metric availability and dimensions depend on the endpoint protocol and configuration.

SNS delivery metrics alone may not explain why a subscription did not receive a message. Maintain application-level counters for published event types and successfully processed event types.

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Expected event not processed] --> B{Was event published?}

    B -->|No| C[Inspect publisher and outbox]
    B -->|Yes| D{Does subscription exist?}

    D -->|No| E[Inspect infrastructure configuration]
    D -->|Yes| F{Does filter policy match?}

    F -->|No| G[Inspect attributes, scope and policy]
    F -->|Yes| H{Was endpoint delivery successful?}

    H -->|No| I[Inspect permissions and delivery failures]
    H -->|Yes| J{Did consumer process message?}

    J -->|No| K[Inspect queue, retries and DLQ]
    J -->|Yes| L[Verify business outcome]
```

Recommended investigation sequence:

1. Verify that the publisher received a successful SNS publish response.
2. Confirm that the expected topic ARN was used.
3. Verify that the subscription exists and is confirmed.
4. Inspect `FilterPolicy` and `FilterPolicyScope`.
5. Compare the published message attributes or body with the policy.
6. Check endpoint permissions and delivery failures.
7. Inspect the SQS queue and its DLQ.
8. Check consumer logs and business processing metrics.

## Security Considerations

Filter policies are routing controls, not security boundaries.

For example, a subscription filter for:

```json
{
  "tenant_id": [
    "tenant-100"
  ]
}
```

does not prove that the publisher is authorized to publish data for that tenant.

Use independent controls:

- Restrict `sns:Publish` through IAM.
- Apply topic resource policies.
- Restrict SQS queue policies to the intended topic ARN.
- Validate tenant ownership in consumers.
- Encrypt sensitive messages.
- Avoid exposing sensitive data in routing attributes.
- Protect filter policy changes through deployment permissions and review.

A principal with permission to change subscription attributes may be able to alter routing behavior. Treat subscription configuration as security-sensitive infrastructure.

## Performance and Cost Considerations

Filtering can reduce unnecessary endpoint deliveries and downstream processing.

It is particularly useful when:

- One topic carries several event types.
- Many subscribers need only a subset of events.
- Consumers have different processing responsibilities.
- Message delivery volume is high.
- Unnecessary queue storage and worker execution should be avoided.

However, filtering does not eliminate the cost of publishing the original message to SNS.

A single publication can still be evaluated against multiple subscriptions. Matching subscriptions generate their own delivery operations.

Consider:

- Number of subscriptions.
- Filter policy complexity.
- Message size.
- Matching delivery count.
- SQS request volume.
- Consumer compute usage.
- Operational cost of maintaining policies.

Do not create excessive subscriptions solely to implement every possible filter combination. Split topics when ownership, security, ordering, or operational isolation requires it.

## Common Message Filtering Anti-Patterns

| Anti-pattern | Consequence | Better approach |
|---|---|---|
| Filtering on unstable fields | Unexpected message suppression | Use stable routing attributes |
| Using body filtering for simple metadata | Unnecessary payload coupling | Prefer message attributes |
| Using broad wildcard policies | Unintended event delivery | Use explicit event allowlists |
| Treating filters as authorization | Security exposure | Enforce IAM and business authorization |
| Publishing attributes inconsistently | Consumers silently miss events | Define a shared event contract |
| Ignoring attribute data types | Numeric or string comparisons fail | Validate types at the publisher |
| Requiring optional attributes unintentionally | Valid events are not delivered | Define required and optional routing fields |
| Changing policies manually | Infrastructure drift | Manage policies through Terraform |
| Assuming filter changes are instantaneous | Confusing rollout behavior | Account for propagation and verify delivery |
| Monitoring only delivery failures | Filter mistakes remain undetected | Compare expected and actual event volumes |
| Using one subscription per tenant at excessive scale | Operational complexity | Consider shared consumers with application routing |
| Testing only policy JSON syntax | Logical errors remain undetected | Test representative matching and non-matching events |

## Production Readiness Checklist

### Event Contract

- [ ] Routing attributes are documented.
- [ ] Attribute names and data types are consistent.
- [ ] Event types use controlled values.
- [ ] Schema evolution preserves compatibility.
- [ ] Optional and required routing fields are defined.

### Filter Policies

- [ ] Every subscription has an intentional filter policy.
- [ ] The correct `FilterPolicyScope` is configured.
- [ ] AND and OR matching behavior is understood.
- [ ] Advanced operators are used only when necessary.
- [ ] Wildcard policies cannot unintentionally include incompatible events.
- [ ] Policy complexity remains within current SNS quotas.
- [ ] Policies are version-controlled.

### Testing and Deployment

- [ ] Positive and negative matching cases are tested.
- [ ] Missing attributes are tested.
- [ ] Data type mismatches are tested.
- [ ] Nested body filtering is tested where used.
- [ ] Actual AWS subscription behavior is verified in a test environment.
- [ ] Policy changes are reviewed through CI/CD.
- [ ] Deployment propagation is considered.

### Operations and Security

- [ ] Publisher and subscriber metrics are monitored.
- [ ] Queue depth and oldest message age are monitored.
- [ ] Unexpected drops in consumer event volume trigger investigation.
- [ ] Topic and subscription permissions follow least privilege.
- [ ] Filter policies are not used as authorization controls.
- [ ] DLQ and replay procedures are documented.
- [ ] Subscription configuration changes are audited.

## Key Takeaways

- SNS filter policies are subscription-level routing rules that determine which messages are delivered to each subscriber.
- Use message attributes for stable routing metadata and message body filtering when routing genuinely depends on structured payload properties.
- Multiple values within one policy field use OR logic, while different policy fields are combined using AND logic.
- Treat filter policies as production infrastructure: version-control them, test matching and non-matching cases, and monitor actual consumer processing.
- Filtering reduces unnecessary deliveries but does not replace IAM authorization, consumer validation, idempotency, or operational monitoring.