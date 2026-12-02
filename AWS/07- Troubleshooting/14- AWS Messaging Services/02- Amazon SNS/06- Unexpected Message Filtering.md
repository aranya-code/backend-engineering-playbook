# 06- Unexpected Message Filtering

## Overview

Amazon Simple Notification Service (SNS) supports subscription filter policies that allow subscribers to receive only messages matching specific attributes or message body properties.

Filtering reduces unnecessary message delivery and allows multiple subscribers to consume different subsets of events from a shared topic.

Unexpected filtering occurs when a subscriber does not receive a message that the publisher successfully published, even though the topic and subscription appear operational.

Common causes include:

- Filter policy does not match the published message.
- Filter policy uses the wrong attribute or property name.
- Filter policy scope does not match the message structure.
- Message attributes have incorrect data types.
- JSON message body does not match the expected structure.
- Filter policy changes have not fully propagated.
- The subscription uses a different topic or configuration than expected.

An important distinction: a message rejected by a subscription filter is not necessarily a delivery failure. SNS evaluates the filter before attempting delivery. Messages that do not match are intentionally excluded from that subscription.

## How SNS Message Filtering Works

SNS evaluates each subscription's filter policy independently when a message is published.

A topic can have multiple subscriptions, each with a different filter policy. The same message may be delivered to one subscriber and filtered out for another.

```mermaid
flowchart TD
    P["Publisher"] --> T["SNS Topic"]
    T --> F1["Subscription A Filter"]
    T --> F2["Subscription B Filter"]
    T --> F3["Subscription C Filter"]

    F1 -->|Match| Q1["Inventory Queue"]
    F1 -->|No match| X1["Not delivered"]

    F2 -->|Match| Q2["Notification Queue"]
    F2 -->|No match| X2["Not delivered"]

    F3 -->|Match| Q3["Analytics Queue"]
    F3 -->|No match| X3["Not delivered"]
```

For example, an order event may contain:

```json
{
  "event_id": "evt-10001",
  "event_type": "order.created",
  "environment": "production",
  "order_id": "ord-10001"
}
```

Different subscriptions can filter the same event:

| Subscription | Filter condition | Expected result |
|---|---|---|
| Inventory | `event_type = order.created` | Match |
| Notifications | `event_type = order.created` | Match |
| Analytics | `environment = production` | Match |
| Payment | `event_type = payment.completed` | No match |

A successful SNS publish does not mean every subscription receives the message.

## Filter Policy Scope

SNS supports two filter policy scopes:

| Scope | Description | Message content evaluated |
|---|---|---|
| `MessageAttributes` | Filters using SNS message attributes | Attributes supplied separately from the message body |
| `MessageBody` | Filters using JSON message body properties | Structured JSON message body |

The subscription's filter policy scope determines where SNS looks for matching values.

### Message Attribute Filtering

With attribute filtering, the publisher sends the message body and attributes separately.

Example message:

```python
import json
import boto3


sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn="arn:aws:sns:ap-south-1:123456789012:orders-events",
    Message=json.dumps({
        "event_id": "evt-10001",
        "order_id": "ord-10001"
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created"
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production"
        }
    }
)
```

Example subscription filter policy:

```json
{
  "event_type": ["order.created"],
  "environment": ["production"]
}
```

Both properties must match.

The message is delivered only when the subscription's filter policy matches the supplied message attributes.

### Message Body Filtering

Message body filtering evaluates properties inside a valid JSON message body.

Example message:

```json
{
  "event_id": "evt-10001",
  "event_type": "order.created",
  "order": {
    "status": "confirmed",
    "amount": 1500
  }
}
```

Example filter policy:

```json
{
  "event_type": ["order.created"],
  "order": {
    "status": ["confirmed"]
  }
}
```

Configure the subscription to use message body filtering:

```bash
aws sns set-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody
```

A common failure is configuring a body-based filter while the subscription still uses the default `MessageAttributes` scope.

### Important Scope Behavior

SNS does not automatically fall back from one scope to another.

- `MessageAttributes` evaluates message attributes.
- `MessageBody` evaluates the JSON message body.
- A filter policy is interpreted according to the configured scope.

If the policy expects `event_type` in message attributes but the publisher includes it only in the JSON body, the message will not match an attribute-based filter.

## Filter Policy Matching Rules

Understanding SNS matching semantics is essential when investigating unexpected filtering.

### Multiple Properties Use AND Logic

When a policy contains multiple properties, all properties must match.

Policy:

```json
{
  "event_type": ["order.created"],
  "environment": ["production"]
}
```

The message must satisfy both conditions.

| Event type | Environment | Result |
|---|---|---|
| `order.created` | `production` | Match |
| `order.created` | `development` | No match |
| `payment.completed` | `production` | No match |
| `payment.completed` | `development` | No match |

### Multiple Values for One Property Use OR Logic

Policy:

```json
{
  "event_type": [
    "order.created",
    "order.updated",
    "order.cancelled"
  ]
}
```

Any listed value matches.

### Numeric Matching

SNS supports numeric matching operators.

Example policy:

```json
{
  "amount": [
    {
      "numeric": [">=", 1000, "<", 10000]
    }
  ]
}
```

This matches numeric values greater than or equal to 1000 and less than 10000.

A publisher must provide the value in a compatible numeric representation.

### Prefix Matching

Prefix matching is useful when event types follow a naming convention.

```json
{
  "event_type": [
    {
      "prefix": "order."
    }
  ]
}
```

This matches values such as:

- `order.created`
- `order.updated`
- `order.cancelled`

It does not match `payment.completed`.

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

This matches messages containing the specified property.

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

Use existence filters carefully. A missing field can indicate a malformed event rather than an intentional business condition.

## Common Causes of Unexpected Filtering

### Incorrect Attribute Name

SNS filter policy property names must match the published attribute names.

Publisher:

```python
MessageAttributes={
    "eventType": {
        "DataType": "String",
        "StringValue": "order.created"
    }
}
```

Filter policy:

```json
{
  "event_type": ["order.created"]
}
```

The property names differ, so the filter does not match.

**Resolution:** Standardize event attribute names across publishers and subscribers. Prefer a consistent naming convention such as `snake_case`.

### Incorrect Attribute Data Type

SNS message attributes support data types such as:

- `String`
- `String.Array`
- `Number`
- Binary data types

A filter policy must use a compatible value and operator.

Example numeric attribute:

```python
MessageAttributes={
    "amount": {
        "DataType": "Number",
        "StringValue": "1500"
    }
}
```

Corresponding filter:

```json
{
  "amount": [
    {
      "numeric": [">", 1000]
    }
  ]
}
```

Do not assume that a numeric-looking string attribute is equivalent to an SNS `Number` attribute.

**Resolution:** Verify the publisher's `DataType` and the actual filter operator.

### Incorrect Message Body Structure

Message body filtering depends on the JSON structure.

Published message:

```json
{
  "event": {
    "type": "order.created"
  }
}
```

Incorrect filter:

```json
{
  "event_type": ["order.created"]
}
```

Correct filter:

```json
{
  "event": {
    "type": ["order.created"]
  }
}
```

The filter must reflect the actual JSON property path.

### Wrong Filter Policy Scope

A subscription can contain the correct filter policy but still reject messages because the scope is incorrect.

Inspect the subscription:

```bash
aws sns get-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --region ap-south-1
```

Check:

- `FilterPolicy`
- `FilterPolicyScope`

If the publisher sends JSON body properties, configure `MessageBody`. If the publisher sends message attributes, configure `MessageAttributes`.

### Filter Policy Changes Have Not Propagated

SNS filter policy changes are eventually consistent.

After updating a policy, the new configuration may not take effect immediately across the service.

This can create confusing behavior:

- Some messages appear to follow the old policy.
- New messages may not immediately reflect the updated policy.
- Testing immediately after a policy change produces inconsistent results.

**Resolution:**

1. Verify that the update API call succeeded.
2. Retrieve the subscription attributes again.
3. Allow time for the configuration change to propagate.
4. Publish controlled test messages.
5. Confirm delivery behavior using subscriber-side logs and metrics.

Do not repeatedly modify the filter policy while propagation is in progress.

### Publisher Sends Unexpected Values

A filter can be correct while the publisher sends values that do not match it.

For example, the subscription expects:

```json
{
  "event_type": ["order.created"]
}
```

But the publisher sends:

```json
{
  "event_type": "Order.Created"
}
```

String values must match the expected filter value. Do not assume case normalization.

**Resolution:** Inspect the actual serialized event and message attributes rather than relying on the publisher's intended schema.

## Inspecting Subscription Filter Configuration

Retrieve all subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --region ap-south-1
```

Example response:

```json
{
  "Attributes": {
    "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
    "Protocol": "sqs",
    "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue",
    "FilterPolicy": "{\"event_type\":[\"order.created\"]}",
    "FilterPolicyScope": "MessageAttributes",
    "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:orders-events:example-subscription-id"
  }
}
```

Check the following:

| Attribute | What to verify |
|---|---|
| `TopicArn` | Subscription belongs to the expected topic. |
| `Protocol` | Correct subscriber protocol is configured. |
| `Endpoint` | Correct SQS queue, Lambda function, or HTTP/S endpoint. |
| `FilterPolicy` | Policy contains the expected property names and values. |
| `FilterPolicyScope` | Scope matches the publisher's message structure. |
| `SubscriptionArn` | The subscription is active and correctly identified. |

A pending subscription must be confirmed before it can receive notifications. Verify subscription state separately from filter matching.

## Updating a Filter Policy

Use `set-subscription-attributes` to update the policy.

Example attribute-based policy:

```bash
aws sns set-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --attribute-name FilterPolicy \
  --attribute-value '{"event_type":["order.created"]}' \
  --region ap-south-1
```

Configure the scope:

```bash
aws sns set-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageAttributes \
  --region ap-south-1
```

For body filtering:

```bash
aws sns set-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody \
  --region ap-south-1
```

After updating, retrieve the subscription attributes and verify the deployed configuration.

### Remove a Filter Policy

To remove filtering from a subscription:

```bash
aws sns set-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --attribute-name FilterPolicy \
  --attribute-value '{}' \
  --region ap-south-1
```

An empty filter policy allows all messages for that subscription.

Treat this as a potentially high-impact production change. Removing a filter can substantially increase downstream message volume and processing cost.

## Terraform Filter Policy Configuration

Terraform can manage SNS subscription filters declaratively.

### Attribute-Based Filtering

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events"
}

resource "aws_sns_topic_subscription" "inventory" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.inventory.arn

  filter_policy = jsonencode({
    event_type = ["order.created"]
    environment = ["production"]
  })

  filter_policy_scope = "MessageAttributes"
}
```

### Message Body Filtering

```hcl
resource "aws_sns_topic_subscription" "analytics" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.analytics.arn

  filter_policy = jsonencode({
    event_type = ["order.created"]
    order = {
      status = ["confirmed"]
    }
  })

  filter_policy_scope = "MessageBody"
}
```

### Terraform Troubleshooting

Inspect the planned changes:

```bash
terraform plan
```

Inspect the deployed subscription:

```bash
terraform state show aws_sns_topic_subscription.inventory
```

Verify the actual AWS configuration independently:

```bash
aws sns get-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --region ap-south-1
```

Terraform state describes the infrastructure Terraform manages. It should not be treated as proof that the runtime configuration has propagated or that messages are being delivered.

Avoid managing the same subscription through both Terraform and manual CLI changes. Subsequent Terraform applies may restore the configuration declared in code.

## Python Publisher Diagnostics

When troubleshooting filtering, inspect the exact attributes sent by the publisher.

```python
import json
import logging

import boto3
from botocore.exceptions import ClientError


logger = logging.getLogger(__name__)

sns = boto3.client("sns", region_name="ap-south-1")


def publish_order_event(
    topic_arn: str,
    event: dict,
) -> str:
    attributes = {
        "event_type": {
            "DataType": "String",
            "StringValue": event["event_type"],
        },
        "environment": {
            "DataType": "String",
            "StringValue": event["environment"],
        },
    }

    try:
        response = sns.publish(
            TopicArn=topic_arn,
            Message=json.dumps(event),
            MessageAttributes=attributes,
        )

        logger.info(
            "SNS message published",
            extra={
                "message_id": response["MessageId"],
                "event_id": event.get("event_id"),
                "event_type": event.get("event_type"),
            },
        )

        return response["MessageId"]

    except ClientError:
        logger.exception(
            "SNS publishing failed",
            extra={
                "event_id": event.get("event_id"),
                "event_type": event.get("event_type"),
            },
        )
        raise
```

This example publishes both a JSON message body and separate SNS message attributes.

For attribute-based filtering, the filter evaluates the attributes. For body-based filtering, it evaluates the JSON message body.

Do not log sensitive message contents merely to debug filtering. Log the event ID, event type, schema version, and relevant non-sensitive metadata.

## Subscriber-Side Diagnostics

When a subscriber does not receive a message, investigate the subscriber independently from the publisher.

For an SQS subscription:

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names All \
  --region ap-south-1
```

Inspect:

- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- Queue resource policy
- Dead-letter queue configuration

For Lambda subscriptions, inspect the Lambda function's invocation metrics and execution logs.

For HTTP/S subscriptions, inspect endpoint availability, SNS delivery metrics, and endpoint logs.

A message excluded by a filter is not delivered to the endpoint. Therefore, an empty SQS queue or absence of a Lambda invocation does not independently prove that the subscriber endpoint is broken.

## Monitoring and Observability

SNS provides metrics that help distinguish publishing activity from delivery behavior.

| Metric | Diagnostic purpose |
|---|---|
| `NumberOfMessagesPublished` | Confirms publishing activity at the topic level. |
| `NumberOfNotificationsDelivered` | Tracks successful notification delivery. |
| `NumberOfNotificationsFailed` | Tracks failed delivery attempts. |
| `NumberOfNotificationsFilteredOut` | Tracks messages excluded by subscription filter policies. |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Tracks messages filtered by message attributes. |
| `NumberOfNotificationsFilteredOut-MessageBody` | Tracks messages filtered by message body policies. |

Metric availability and dimensions can vary by subscription and integration. Inspect the actual CloudWatch metric dimensions before creating alarms.

### Investigating Filter Metrics

Use CloudWatch to inspect available SNS metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --region ap-south-1
```

Retrieve a specific metric using its supported dimensions:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --dimensions Name=TopicName,Value=orders-events Name=Subscription,Value=<subscription-name> \
  --start-time 2026-11-24T00:00:00Z \
  --end-time 2026-11-25T00:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Use dimensions returned by CloudWatch for the actual metric. Do not assume every metric supports identical dimensions.

### Recommended Alerts

Consider monitoring:

- Unexpected increases in filtered message counts.
- Significant changes in delivery counts.
- Subscriber delivery failures.
- Differences between published and expected subscriber message volume.
- Application-level event processing delays.

Filtering is often intentional, so a nonzero filtered count is not inherently an error. Alert on deviations from expected filtering behavior rather than treating all filtered messages as failures.

## Production Best Practices

### Establish an Event Contract

Define a stable event schema shared by publishers and subscribers.

Example:

```json
{
  "event_id": "evt-10001",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-25T10:30:00Z",
  "environment": "production",
  "data": {
    "order_id": "ord-10001"
  }
}
```

Document:

- Required fields.
- Field names and types.
- Event naming conventions.
- Schema versioning rules.
- Optional fields.
- Filtering attributes.
- Compatibility requirements.

### Keep Filtering Separate from Business Validation

SNS filtering should route messages, not replace application-level validation.

A consumer must still validate:

- Event schema.
- Required identifiers.
- Business invariants.
- Authorization context where applicable.
- Idempotency requirements.

A message passing the filter does not guarantee that it is valid for business processing.

### Design Filters Conservatively

- Use stable event types.
- Avoid excessive filter complexity.
- Keep filter policies aligned with the event contract.
- Test both matching and nonmatching messages.
- Review filter changes as production configuration changes.
- Avoid filtering on fields that are frequently renamed or restructured.

### Understand Delivery and DLQ Behavior

Messages excluded by subscription filters are not delivery failures and are not sent to the subscription's delivery dead-letter queue.

A subscription DLQ captures eligible delivery failures, not intentional filter exclusions.

If a business workflow must account for every published event, do not rely exclusively on filtered SNS subscriptions. Consider an independent audit stream, event archive, or durable event-processing architecture.

### Consider Filter Policy Limits

SNS imposes limits on filter policy complexity, including policy size and combination complexity. Keep policies within the current service quotas and consult AWS Service Quotas when designing large routing configurations.

Avoid creating one extremely complex filter policy when separate subscriptions or an intermediary routing service would make the architecture easier to operate.

## Common Mistakes and Prevention

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Using the wrong filter scope | SNS evaluates the wrong message component. | Verify `FilterPolicyScope`. |
| Mismatched property names | Filter properties do not match publisher attributes or JSON fields. | Standardize event contracts. |
| Incorrect attribute data type | Numeric and string comparisons behave differently. | Verify SNS attribute types. |
| Assuming OR across all policy properties | Multiple properties are evaluated using AND logic. | Design policies according to SNS matching semantics. |
| Assuming immediate policy updates | Filter changes are eventually consistent. | Allow propagation time and retest. |
| Treating filtered messages as delivery failures | Filtering happens before endpoint delivery. | Monitor filtered and failed delivery metrics separately. |
| Assuming SNS falls back between scopes | Scope determines which message data is evaluated. | Configure the intended scope explicitly. |
| Removing filters without capacity planning | Downstream message volume can increase sharply. | Estimate consumer capacity and cost before changing policies. |
| Relying on filtering for data validation | Invalid messages can still satisfy a filter. | Validate messages in consumers. |
| Testing only matching events | Nonmatching behavior remains unverified. | Include positive and negative filter tests. |

## Key Takeaways

- SNS evaluates filter policies independently for each subscription, so a successful publish does not guarantee delivery to every subscriber.
- `MessageAttributes` and `MessageBody` are separate filtering scopes; SNS does not automatically fall back between them.
- Multiple filter properties use AND logic, while multiple values for one property use OR logic.
- Filter policy updates are eventually consistent, and filtered messages are not delivery failures or subscription DLQ events.
- Use stable event contracts, controlled test messages, CloudWatch filter metrics, and subscriber-side diagnostics to investigate unexpected filtering.