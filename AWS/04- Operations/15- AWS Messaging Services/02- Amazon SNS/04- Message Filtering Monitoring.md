# 04- Message Filtering Monitoring

## Overview

Amazon Simple Notification Service (SNS) message filtering allows subscribers to receive only the messages relevant to their business responsibilities.

A single SNS topic can distribute events to multiple microservices. Each subscription can define a filter policy that determines which messages SNS delivers to that endpoint.

For example, an order service may publish several event types:

- `order.created`
- `order.updated`
- `order.cancelled`
- `order.completed`

Different consumers may require different events:

- Billing processes `order.created` and `order.completed`.
- Inventory processes `order.created` and `order.cancelled`.
- Notifications process all order lifecycle events.

SNS filtering reduces unnecessary deliveries and downstream processing. However, incorrect filter policies can silently prevent expected messages from reaching subscribers.

Production monitoring must therefore cover both filtering behavior and downstream delivery.

## SNS Message Filtering Architecture

### How Message Filtering Works

SNS evaluates a subscription's filter policy against published message attributes or message body fields.

Filtering happens independently for each subscription.

```mermaid
flowchart TD
    A[Producer Application] --> B[SNS Topic]
    B --> C[Subscription Filter Evaluation]

    C --> D{Billing Filter}
    C --> E{Inventory Filter}
    C --> F{Notification Filter}

    D -->|Match| G[Billing SQS Queue]
    D -->|No Match| H[Filtered Out]

    E -->|Match| I[Inventory Lambda]
    E -->|No Match| J[Filtered Out]

    F -->|Match| K[Notification Queue]
    F -->|No Match| L[Filtered Out]

    C --> M[CloudWatch Filtering Metrics]
```

A message can match multiple subscriptions, one subscription, or none.

SNS does not require separate topics for every event type when subscription filtering can appropriately isolate consumers.

### Filtering Lifecycle

The message filtering lifecycle is:

1. A producer publishes a message to an SNS topic.
2. SNS identifies the topic's subscriptions.
3. SNS evaluates each subscription's filter policy.
4. Matching subscriptions proceed to delivery.
5. Nonmatching subscriptions are filtered out.
6. Delivery metrics reflect the applicable filtering and delivery outcomes.

A filtered message is not a delivery failure. It is an intentional decision made by the subscription's filter policy.

## Filter Policy Types

SNS supports two filtering approaches.

| Filter Policy Scope | Evaluates | Typical Use |
|---|---|---|
| `MessageAttributes` | Message attributes | Routing based on explicit event metadata |
| `MessageBody` | JSON message body fields | Routing based on structured event payloads |

The default filter policy scope is `MessageAttributes`.

### Message Attribute Filtering

Message attribute filtering evaluates metadata attached to an SNS message.

It is useful when routing decisions should be independent of the business payload.

Example attributes:

```json
{
  "event_type": {
    "DataType": "String",
    "StringValue": "order.created"
  },
  "environment": {
    "DataType": "String",
    "StringValue": "production"
  },
  "priority": {
    "DataType": "Number",
    "StringValue": "1"
  }
}
```

Example filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.completed"
  ],
  "environment": [
    "production"
  ],
  "priority": [
    {
      "numeric": [
        ">=",
        1
      ]
    }
  ]
}
```

The subscription receives messages satisfying the policy.

For ordinary property matching, different properties in a filter policy are combined using AND semantics. Multiple accepted values within one property are alternatives.

### Message Body Filtering

Message body filtering evaluates fields in a JSON message payload.

Configure the subscription with:

```json
{
  "FilterPolicyScope": "MessageBody",
  "FilterPolicy": {
    "event_type": [
      "order.created",
      "order.completed"
    ],
    "data": {
      "region": [
        "ap-south-1"
      ]
    }
  }
}
```

Example message:

```json
{
  "event_id": "evt-81a29d",
  "event_type": "order.created",
  "data": {
    "order_id": "ord-10293",
    "region": "ap-south-1"
  }
}
```

The message matches because its `event_type` and nested `data.region` values satisfy the filter policy.

Message body filtering is useful when routing depends on structured business data rather than separately supplied message attributes.

### Choosing the Filtering Scope

| Consideration | Message Attributes | Message Body |
|---|---|---|
| Routing metadata | Explicit message attributes | Payload fields |
| Payload coupling | Lower | Higher |
| Schema dependency | Attribute names and types | JSON structure and field types |
| Producer responsibility | Publish required attributes | Publish compatible JSON |
| Typical use | Event type, environment, priority | Region, business category, nested attributes |

Prefer message attributes for stable routing metadata. Use message body filtering when the routing decision genuinely depends on payload content.

## Filter Policy Operators

SNS supports several filter policy operators.

| Operator | Purpose | Example |
|---|---|---|
| Exact matching | Match a specific value | `"status": ["active"]` |
| Anything-but | Exclude specified values | `"status": [{"anything-but": "deleted"}]` |
| Prefix | Match values beginning with a string | `"event_type": [{"prefix": "order."}]` |
| Numeric | Compare numeric values | `"priority": [{"numeric": [">=", 5]}]` |
| Exists | Match when a property exists or does not exist | `"region": [{"exists": true}]` |
| Equals-ignore-case | Case-insensitive string comparison | `"status": [{"equals-ignore-case": "active"}]` |
| Wildcard | Match supported wildcard patterns | `"event_type": [{"wildcard": "order.*"}]` |

Operator availability and combinations should be validated against the current SNS filter policy constraints.

### Exact Matching

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ]
}
```

Matches messages whose `event_type` is one of the specified values.

### Anything-But

```json
{
  "status": [
    {
      "anything-but": [
        "deleted",
        "archived"
      ]
    }
  ]
}
```

Matches values other than the excluded values.

### Prefix Matching

```json
{
  "event_type": [
    {
      "prefix": "order."
    }
  ]
}
```

Matches supported string values beginning with `order.`.

### Numeric Matching

```json
{
  "priority": [
    {
      "numeric": [
        ">=",
        5
      ]
    }
  ]
}
```

Matches numeric values greater than or equal to five.

### Exists Matching

```json
{
  "region": [
    {
      "exists": true
    }
  ]
}
```

Matches messages where the specified property exists.

### Equals Ignore Case

```json
{
  "status": [
    {
      "equals-ignore-case": "active"
    }
  ]
}
```

Matches supported string values without case sensitivity.

### Wildcard Matching

```json
{
  "event_type": [
    {
      "wildcard": "order.*"
    }
  ]
}
```

Wildcard matching supports constrained patterns. It should not be treated as unrestricted regular-expression matching.

## Message Filtering Monitoring

### Why Filtering Monitoring Matters

Filtering failures can be difficult to detect because SNS may successfully publish a message while intentionally excluding it from a subscription.

For example:

1. A producer publishes an `order.created` event.
2. The billing subscription expects `order.created`.
3. A producer deployment changes the event attribute to `order_created`.
4. The subscription filter no longer matches.
5. SNS filters out the notification.
6. Billing never receives the event.

The producer and SNS topic can appear healthy while a downstream business workflow silently stops receiving relevant events.

Monitoring must identify unexpected filtering behavior before it becomes a business incident.

### Important CloudWatch Metrics

SNS publishes filtering metrics in the `AWS/SNS` namespace.

| Metric | Purpose |
|---|---|
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out by subscription policies |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered out by message attribute policies |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered out by message body policies |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered |
| `NumberOfNotificationsFailed` | Notifications that failed delivery |
| `NumberOfMessagesPublished` | Messages successfully published to the topic |

Metric availability and dimensions vary by metric and subscription protocol.

Use CloudWatch metric discovery to identify the actual dimensions available for each metric.

### Understanding Filtering Metrics

Consider this example:

| Metric | Count |
|---|---:|
| Messages published | 10,000 |
| Notifications filtered out | 3,000 |
| Notifications delivered | 6,800 |
| Notifications failed | 200 |

This indicates that filtering excluded 3,000 notification deliveries.

However, the figures must be interpreted using equivalent time windows and appropriate dimensions.

A message can be delivered to multiple subscriptions. Therefore, topic publication counts and notification delivery counts do not necessarily have a one-to-one relationship.

Do not assume that:

```text
Published Messages - Filtered Messages = Delivered Messages
```

This relationship is not generally valid across multiple subscriptions.

### Message Attribute vs Message Body Filtering Metrics

Use the filtering-specific metrics to identify which filtering mechanism is responsible.

| Metric | Investigation Focus |
|---|---|
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Missing attributes, incorrect types, attribute value changes |
| `NumberOfNotificationsFilteredOut-MessageBody` | JSON schema changes, missing fields, incorrect nested paths |
| `NumberOfNotificationsFilteredOut` | Overall filtering behavior |

An increase in filtering is not necessarily an error. It should be evaluated against expected business traffic and subscription requirements.

## Monitoring Filter Policy Configuration

### Inspect Subscription Attributes

Use the AWS CLI to inspect subscription configuration:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --region ap-south-1
```

Important attributes include:

| Attribute | Purpose |
|---|---|
| `FilterPolicy` | Configured filtering rules |
| `FilterPolicyScope` | Whether filtering uses attributes or message body |
| `RawMessageDelivery` | Controls message envelope behavior for supported endpoints |
| `DeliveryPolicy` | Delivery retry configuration where applicable |
| `RedrivePolicy` | Subscription dead-letter queue configuration |

Use configuration inspection during deployment validation and incident investigation.

### Inspect Topic Subscriptions

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
  --region ap-south-1
```

This helps identify:

- Registered subscription endpoints.
- Subscription protocols.
- Subscription ARNs.
- Pending subscriptions.
- Unexpected or missing subscribers.

For detailed filtering analysis, inspect each relevant subscription's attributes.

### Configure a Filter Policy

Example:

```bash
aws sns set-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --attribute-name FilterPolicy \
  --attribute-value '{"event_type":["order.created","order.completed"]}' \
  --region ap-south-1
```

Configure message body filtering scope:

```bash
aws sns set-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody \
  --region ap-south-1
```

Changing a filter policy affects future message delivery decisions. It does not automatically recover notifications filtered out before the change.

### Eventual Consistency Considerations

SNS filter policy updates are eventually consistent.

A change may take time to propagate across the service.

During deployment:

- Do not assume every subscription immediately uses the new policy.
- Validate the updated subscription attributes.
- Allow for propagation before evaluating test results.
- Avoid publishing critical production events during an uncontrolled filtering migration.
- Maintain a rollback strategy.

For important event routes, deploy filter changes through infrastructure-as-code and validate them in a controlled environment.

## Producer-Side Filtering Compatibility

### Publishing Message Attributes with Python

Use Boto3 to publish messages with explicit routing attributes.

```python
import json

import boto3
from botocore.config import Config

sns = boto3.client(
    "sns",
    region_name="ap-south-1",
    config=Config(
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        }
    ),
)


def publish_order_event(
    topic_arn: str,
    order_id: str,
    event_type: str,
) -> dict:
    message = {
        "event_id": f"order-{order_id}",
        "event_type": event_type,
        "data": {
            "order_id": order_id,
        },
    }

    return sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(message),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": event_type,
            },
            "environment": {
                "DataType": "String",
                "StringValue": "production",
            },
        },
    )
```

The producer must publish attributes with names and data types that match the subscription filter policies.

### Attribute Type Compatibility

SNS message attribute data types matter.

For example:

```python
MessageAttributes={
    "priority": {
        "DataType": "Number",
        "StringValue": "5",
    }
}
```

A numeric filter should use a numeric message attribute.

Do not publish a numeric business value as a string attribute when the subscription expects numeric comparison behavior.

### Producer and Consumer Schema Contracts

Filter policies create an implicit contract between producers and subscribers.

A producer schema change can break routing even when the SNS API call succeeds.

Recommended practices:

- Define event schemas centrally.
- Version event contracts.
- Keep routing attributes stable.
- Validate required attributes before publishing.
- Test filter policies against representative messages.
- Include compatibility tests in CI/CD.
- Coordinate producer and subscription policy changes.

## Infrastructure as Code

### Terraform Subscription Filtering

Example Terraform configuration:

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-topic"
}

resource "aws_sqs_queue" "billing" {
  name = "billing-orders-queue"
}

resource "aws_sqs_queue_policy" "billing" {
  queue_url = aws_sqs_queue.billing.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrdersTopic"
        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.billing.arn

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.orders.arn
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "billing" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.billing.arn

  filter_policy_scope = "MessageAttributes"

  filter_policy = jsonencode({
    event_type = [
      "order.created",
      "order.completed"
    ]

    environment = [
      "production"
    ]
  })

  depends_on = [
    aws_sqs_queue_policy.billing
  ]
}
```

The example uses message attribute filtering and an SQS subscription.

The producer must publish both `event_type` and `environment` attributes with matching values and compatible types.

### Why Infrastructure as Code Matters

Managing filter policies through Terraform or another infrastructure-as-code tool provides:

- Version-controlled configuration.
- Reviewable changes.
- Repeatable deployment.
- Consistent environments.
- Easier rollback.
- Reduced manual configuration drift.

Avoid modifying production filter policies manually without updating their infrastructure definitions.

## Testing Filter Policies

### Why Filter Testing Is Necessary

Filter policies should be tested like application routing logic.

A syntactically valid filter policy can still be logically incorrect.

For example:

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

This policy requires both properties to match.

If a producer omits `environment`, the notification will not be delivered to that subscription.

### Test Cases

For each subscription, validate:

| Test Case | Expected Result |
|---|---|
| Matching event type and environment | Delivered |
| Different event type | Filtered out |
| Missing required attribute | Filtered out |
| Incorrect attribute type | Does not match expected numeric or string condition |
| Different environment | Filtered out |
| Nested body field missing | Does not match applicable body policy |
| Case variation | Depends on the configured matching operator |

### Local Filter Policy Validation

A simple application-level test can validate producer metadata before publishing.

```python
def validate_routing_attributes(
    event_type: str,
    environment: str,
) -> None:
    if not event_type:
        raise ValueError("event_type is required")

    if environment not in {"production", "staging"}:
        raise ValueError("Unsupported environment")


def build_message_attributes(
    event_type: str,
    environment: str,
) -> dict:
    validate_routing_attributes(
        event_type,
        environment,
    )

    return {
        "event_type": {
            "DataType": "String",
            "StringValue": event_type,
        },
        "environment": {
            "DataType": "String",
            "StringValue": environment,
        },
    }
```

This validates producer-side metadata. It does not replace integration tests against actual SNS subscription policies.

### Integration Testing Strategy

A practical integration test should:

1. Create or identify a test SNS topic.
2. Create a destination queue.
3. Configure the subscription filter policy.
4. Publish a matching message.
5. Verify that the queue receives it.
6. Publish a nonmatching message.
7. Verify that the queue does not receive it.
8. Validate message attributes and payload behavior.
9. Clean up test resources.

Use isolated test resources to avoid consuming or modifying production messages.

## Monitoring with CloudWatch

### Discover Filtering Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --region ap-south-1
```

Inspect attribute filtering:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut-MessageAttributes \
  --region ap-south-1
```

Inspect body filtering:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut-MessageBody \
  --region ap-south-1
```

Use the returned metric dimensions to construct queries and alarms.

### Query Filtered Notifications

Example topic-level query:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

If a metric exposes additional subscription dimensions, use the appropriate dimensions to isolate the affected endpoint.

### Query Attribute Filtering

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut-MessageAttributes \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

### Query Message Body Filtering

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut-MessageBody \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Metric dimensions should always be verified before deploying these commands in production automation.

## CloudWatch Alarm Design

### Filtering Increase Alarm

An increase in filtered notifications can indicate a producer schema change or incorrect subscription configuration.

Example alarm:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-topic-filtered-notifications \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --dimensions Name=TopicName,Value=orders-topic \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 500 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

The threshold is illustrative. A high filtering count can be normal for subscriptions that intentionally receive only a small portion of topic traffic.

### Attribute Filtering Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-topic-attribute-filtering \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut-MessageAttributes \
  --dimensions Name=TopicName,Value=orders-topic \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 300 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

### Alarm Design Considerations

Do not alert on filtering volume alone without understanding expected behavior.

A better monitoring strategy combines:

- Filtering volume.
- Published message volume.
- Expected event distribution.
- Subscription delivery counts.
- Downstream processing counts.
- Business-level event completion.

For critical subscriptions, monitor whether expected event types are being processed rather than only monitoring how many messages were filtered.

## Production Dashboard Design

A filtering dashboard should provide visibility into policy behavior and its impact on delivery.

| Dashboard Panel | Metrics or Data |
|---|---|
| Topic publishing | `NumberOfMessagesPublished` |
| Total filtering | `NumberOfNotificationsFilteredOut` |
| Attribute filtering | `NumberOfNotificationsFilteredOut-MessageAttributes` |
| Body filtering | `NumberOfNotificationsFilteredOut-MessageBody` |
| Delivery success | `NumberOfNotificationsDelivered` |
| Delivery failures | `NumberOfNotificationsFailed` |
| Subscription configuration | Filter policy and scope |
| Business processing | Successfully processed events by type |

For critical event routes, add application-level counters for expected and completed event types.

This helps identify cases where SNS filtering is technically working but business routing is incorrect.

## Production Troubleshooting

### Scenario: Expected Messages Are Not Delivered

**Symptoms:**

- Producer reports successful publication.
- Subscription receives fewer messages than expected.
- Filtering metrics increase.

**Investigation:**

1. Identify the affected subscription.
2. Inspect `FilterPolicy`.
3. Verify `FilterPolicyScope`.
4. Compare producer attributes with the policy.
5. Check attribute names and data types.
6. Validate message body structure if using body filtering.
7. Review recent producer and infrastructure deployments.

**Resolution:**

- Correct the filter policy.
- Restore required message attributes.
- Fix producer schema changes.
- Deploy the corrected configuration.
- Publish controlled test messages.
- Verify delivery and downstream processing.

### Scenario: Attribute Filtering Suddenly Increases

**Possible causes:**

- Producer stopped publishing a required attribute.
- Attribute name changed.
- Attribute type changed.
- Attribute value changed.
- Subscription filter policy was modified.

**Investigation:**

Inspect representative producer messages and compare them against the subscription's current filter policy.

Do not assume a CloudWatch metric alone identifies the exact attribute responsible.

### Scenario: Message Body Filtering Stops Working

**Possible causes:**

- JSON structure changed.
- Nested field path changed.
- Field was removed.
- Field type changed.
- `FilterPolicyScope` is not set to `MessageBody`.

**Investigation:**

1. Inspect the actual published JSON.
2. Inspect the subscription filter policy.
3. Verify the filter scope.
4. Compare field names and types.
5. Test representative messages in an isolated environment.

### Scenario: Filtering Is Higher Than Expected After Deployment

**Possible causes:**

- Producer and consumer deployments were not coordinated.
- Filter policy was updated with incorrect values.
- Schema migration introduced incompatible metadata.
- Filter policy propagation is still in progress.

**Resolution:**

- Inspect deployment changes.
- Compare previous and current policy versions.
- Verify producer schema compatibility.
- Allow for eventual consistency.
- Roll back incorrect configuration if necessary.
- Confirm expected delivery after recovery.

## Common Mistakes and Pitfalls

| Mistake | Impact | Better Approach |
|---|---|---|
| Assuming filtering is a delivery failure | Produces misleading operational alerts | Monitor filtering separately |
| Publishing inconsistent message attributes | Expected subscribers silently miss events | Define stable routing contracts |
| Ignoring attribute data types | Numeric and string matching behave differently | Validate types before publishing |
| Using the wrong filter scope | Policy evaluates the wrong message structure | Explicitly configure `FilterPolicyScope` |
| Changing payload structure without policy validation | Body filtering stops matching | Add schema compatibility tests |
| Treating filtering metrics as message-level audit logs | Cannot identify exact missing events | Correlate application logs and event IDs |
| Monitoring only topic-level filtering | Hides subscription-specific routing issues | Use subscription-level dimensions where available |
| Updating policies manually | Creates infrastructure drift | Manage filter policies through IaC |
| Assuming updates are immediately consistent | Tests may observe old filtering behavior | Account for propagation |
| Replaying messages without deduplication | Duplicate business processing | Use stable event IDs and idempotent consumers |

## Key Takeaways

- SNS filtering evaluates each subscription independently using message attributes or JSON message body fields.
- Monitor attribute filtering and body filtering separately to identify routing anomalies.
- Keep producer metadata, event schemas, and subscription filter policies versioned and compatible.
- Use CloudWatch filtering metrics together with delivery metrics and application-level processing counters.
- Test filter policies through integration tests and manage production changes through infrastructure as code.