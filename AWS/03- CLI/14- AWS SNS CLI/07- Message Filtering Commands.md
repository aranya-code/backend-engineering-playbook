# 07- Message Filtering Commands

## Overview

Amazon Simple Notification Service (SNS) message filtering allows subscribers to receive only the messages relevant to their responsibilities. Instead of delivering every published message to every subscription, SNS evaluates a subscription's filter policy and forwards messages that satisfy the configured conditions.

Filtering is configured at the **subscription level**, not at the topic level. Multiple subscriptions on the same topic can therefore apply different policies to the same published message.

For backend systems, message filtering reduces unnecessary Lambda invocations, SQS traffic, downstream processing, and application-level routing logic.

This document covers AWS CLI commands for creating, inspecting, updating, and removing SNS subscription filter policies.

## Message Filtering Architecture

An SNS topic can distribute events to multiple subscribers. Each subscription independently evaluates its filter policy.

```mermaid
flowchart TD
    P[Backend Producer] --> T[SNS Topic]
    T --> F1{Subscription A Filter}
    T --> F2{Subscription B Filter}
    T --> F3{Subscription C Filter}
    F1 -->|Order events| Q1[SQS Orders Queue]
    F2 -->|Payment events| L1[Payment Lambda]
    F3 -->|Inventory events| Q2[SQS Inventory Queue]
```

For example, a backend service publishes events with attributes:

```json
{
  "event_type": "order.created",
  "environment": "production",
  "region": "ap-south-1"
}
```

Different subscriptions can filter on `event_type`, `environment`, or `region`.

A subscription configured for `order.created` receives matching messages, while unrelated subscriptions can ignore them.

## Prerequisites

Set the AWS CLI configuration and identify the topic and subscription.

```bash
aws configure
```

Define reusable shell variables:

```bash
export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="123456789012"
export TOPIC_NAME="backend-events"

export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${AWS_ACCOUNT_ID}:${TOPIC_NAME}"
```

Retrieve existing subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Example output:

```json
{
  "Subscriptions": [
    {
      "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:backend-events:abcd1234-...",
      "Protocol": "sqs",
      "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "TopicArn": "arn:aws:sns:ap-south-1:123456789012:backend-events"
    }
  ]
}
```

Capture the subscription ARN:

```bash
export SUBSCRIPTION_ARN="arn:aws:sns:ap-south-1:123456789012:backend-events:abcd1234-..."
```

A subscription ARN is required for subscription-specific filter operations. Do not use the topic ARN in its place.

## Filter Policy Basics

SNS supports two filter policy scopes:

| Scope | Evaluated data | Typical use |
|---|---|---|
| `MessageAttributes` | Message attributes attached to the published message | Routing based on event metadata |
| `MessageBody` | JSON properties inside the message body | Routing based on structured event payloads |

The default filter policy scope is `MessageAttributes`.

### Message Attribute Filtering

A message attribute is metadata published alongside the message body.

Example filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ],
  "environment": [
    "production"
  ]
}
```

The message must satisfy both attribute conditions:

- `event_type` must match either `order.created` or `order.updated`.
- `environment` must equal `production`.

Values within one field are alternatives (logical OR). Different fields are combined using logical AND.

### Message Body Filtering

Message body filtering evaluates JSON properties in the published message body rather than its message attributes.

Example message body:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "customer": {
    "tier": "enterprise"
  },
  "order": {
    "total": 1500
  }
}
```

Example body filter policy:

```json
{
  "event_type": [
    "order.created"
  ],
  "customer": {
    "tier": [
      "enterprise"
    ]
  }
}
```

The filter matches messages whose JSON body contains the specified values at the corresponding paths.

## Create a Message Attribute Filter Policy

Create a JSON policy file:

**message-attribute-filter.json**

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ],
  "environment": [
    "production"
  ]
}
```

Apply it to the subscription:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://message-attribute-filter.json \
    --region "$AWS_REGION"
```

The `FilterPolicy` attribute stores the subscription's filtering rules.

Inspect the configured policy:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Example response:

```json
{
  "Attributes": {
    "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:backend-events:abcd1234-...",
    "TopicArn": "arn:aws:sns:ap-south-1:123456789012:backend-events",
    "Protocol": "sqs",
    "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
    "FilterPolicy": "{\"event_type\":[\"order.created\",\"order.updated\"],\"environment\":[\"production\"]}",
    "FilterPolicyScope": "MessageAttributes"
  }
}
```

The filter policy may appear as an escaped JSON string in the CLI response.

## Configure Filter Policy Scope

The `FilterPolicyScope` subscription attribute determines which part of the message SNS evaluates.

Supported values:

| Scope | Behavior |
|---|---|
| `MessageAttributes` | Evaluates message attributes |
| `MessageBody` | Evaluates the JSON message body |

Set the scope to message attributes:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicyScope \
    --attribute-value MessageAttributes \
    --region "$AWS_REGION"
```

Set the scope to message body:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicyScope \
    --attribute-value MessageBody \
    --region "$AWS_REGION"
```

When switching to `MessageBody`, ensure that the producer publishes valid JSON message bodies with the expected property names and structure.

A message body that cannot be interpreted as valid JSON cannot satisfy a JSON body filter policy.

## Create a Message Body Filter Policy

Create the policy file:

**message-body-filter.json**

```json
{
  "event_type": [
    "payment.completed"
  ],
  "payment": {
    "method": [
      "card",
      "upi"
    ],
    "amount": [
      {
        "numeric": [
          ">=",
          1000
        ]
      }
    ]
  }
}
```

Apply the policy:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://message-body-filter.json \
    --region "$AWS_REGION"
```

Configure the scope:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicyScope \
    --attribute-value MessageBody \
    --region "$AWS_REGION"
```

This policy matches a JSON body when:

- `event_type` equals `payment.completed`.
- `payment.method` is either `card` or `upi`.
- `payment.amount` is at least `1000`.

The producer must publish a numeric JSON value for `payment.amount`, not a numeric string.

## Advanced Filter Policy Operators

SNS supports several filter operators for more expressive routing.

### Exact Matching

Match one or more string or numeric values.

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ]
}
```

### Anything-But Matching

Exclude specified values.

```json
{
  "environment": [
    {
      "anything-but": [
        "development",
        "test"
      ]
    }
  ]
}
```

This matches values other than `development` and `test`.

### Prefix Matching

Match values beginning with a specified prefix.

```json
{
  "event_type": [
    {
      "prefix": "order."
    }
  ]
}
```

This can match `order.created`, `order.updated`, and other values with the same prefix.

### Suffix Matching

Match values ending with a specified suffix.

```json
{
  "file_type": [
    {
      "suffix": ".pdf"
    }
  ]
}
```

This is useful for document-processing pipelines.

### Numeric Matching

Match numeric values using comparison operators.

```json
{
  "amount": [
    {
      "numeric": [
        ">",
        1000
      ]
    }
  ]
}
```

Supported comparison operators include:

- `=`
- `>`
- `>=`
- `<`
- `<=`

A numeric policy can contain multiple comparison conditions:

```json
{
  "amount": [
    {
      "numeric": [
        ">=",
        1000,
        "<",
        10000
      ]
    }
  ]
}
```

This matches amounts greater than or equal to `1000` and less than `10000`.

### Exists Matching

Check whether a property or attribute exists.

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

For message attribute filtering, the attribute must be present for `exists: true` to match. For body filtering, the corresponding JSON property must exist.

### Case-Sensitive Matching

SNS string matching is case-sensitive.

```json
{
  "environment": [
    "production"
  ]
}
```

This does not match `Production` or `PRODUCTION`.

Normalize event metadata in the producer rather than relying on inconsistent casing.

## Filter Policy Logical Evaluation

SNS combines policy conditions using specific logical rules.

| Policy structure | Evaluation |
|---|---|
| Multiple values in one field | OR |
| Multiple fields in one policy | AND |
| Multiple nested conditions | AND across nested fields |
| Multiple subscriptions | Each subscription evaluates independently |

Example:

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ],
  "environment": [
    "production"
  ],
  "region": [
    "ap-south-1"
  ]
}
```

A message must satisfy all three fields, while either event type is acceptable.

## Publish Messages for Filter Testing

Filtering is meaningful only when the producer publishes the attributes or JSON body expected by the subscription.

### Publish with Message Attributes

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"evt-1001","order_id":"ORD-1001"}' \
    --message-attributes '{
      "event_type": {
        "DataType": "String",
        "StringValue": "order.created"
      },
      "environment": {
        "DataType": "String",
        "StringValue": "production"
      }
    }' \
    --region "$AWS_REGION"
```

The `MessageAttributes` filter scope evaluates the attributes passed to `--message-attributes`.

### Publish a JSON Message for Body Filtering

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{
      "event_id": "evt-2001",
      "event_type": "payment.completed",
      "payment": {
        "method": "upi",
        "amount": 1500
      }
    }' \
    --region "$AWS_REGION"
```

The `MessageBody` filter scope evaluates the JSON properties inside `--message`.

Do not assume that fields inside the message body are automatically available as message attributes. The two filtering scopes evaluate different data.

## Practical Backend Example

Consider an order-processing platform with separate services:

- Order service publishes order lifecycle events.
- Billing service processes payment-related events.
- Analytics service consumes selected business events.
- Notification service handles customer-facing notifications.

A single SNS topic can distribute events to multiple subscriptions with independent policies.

### Order Subscription

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

### Billing Subscription

```json
{
  "event_type": [
    "payment.completed",
    "payment.failed"
  ]
}
```

### Analytics Subscription

```json
{
  "event_type": [
    {
      "prefix": "order."
    },
    {
      "prefix": "payment."
    }
  ]
}
```

For a subscription using `MessageAttributes`, the producer must publish the corresponding `event_type` attribute.

For a subscription using `MessageBody`, the producer must include `event_type` in the JSON body.

### Python Producer with Boto3

```python
import json
import os
import uuid

import boto3


sns = boto3.client(
    "sns",
    region_name=os.environ.get("AWS_REGION", "ap-south-1"),
)

TOPIC_ARN = os.environ["SNS_TOPIC_ARN"]


def publish_order_event(
    order_id: str,
    event_type: str,
    environment: str,
) -> str:
    event = {
        "event_id": str(uuid.uuid4()),
        "order_id": order_id,
        "event_type": event_type,
    }

    response = sns.publish(
        TopicArn=TOPIC_ARN,
        Message=json.dumps(event),
        MessageAttributes={
            "event_type": {
                "DataType": "String",
                "StringValue": event_type,
            },
            "environment": {
                "DataType": "String",
                "StringValue": environment,
            },
        },
    )

    return response["MessageId"]
```

For production systems, use a stable business event ID generated when the event is created. Do not generate a new ID on every retry of the same logical event.

If event publication must be atomic with a database transaction, use a transactional outbox rather than publishing directly inside the transaction.

## Update an Existing Filter Policy

Filter policies can be replaced by setting the `FilterPolicy` attribute again.

Create a revised policy:

```json
{
  "event_type": [
    "order.created",
    "order.updated",
    "order.cancelled"
  ],
  "environment": [
    "production",
    "staging"
  ]
}
```

Apply the update:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://message-attribute-filter.json \
    --region "$AWS_REGION"
```

The new policy replaces the existing policy. It does not merge with the previous configuration.

After updating, retrieve the subscription attributes and verify the result.

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

## Remove a Filter Policy

Remove the filter policy by setting its value to an empty JSON object:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value '{}' \
    --region "$AWS_REGION"
```

An empty policy matches all messages for that subscription, subject to other subscription and delivery constraints.

Verify the change:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Do not confuse removing a filter policy with unsubscribing an endpoint. The subscription remains active.

## Inspect and Audit Filter Configuration

Retrieve all subscriptions for a topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Inspect one subscription:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Extract selected attributes with a query:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.{Protocol:Protocol,Endpoint:Endpoint,FilterPolicy:FilterPolicy,FilterPolicyScope:FilterPolicyScope}' \
    --output json \
    --region "$AWS_REGION"
```

For operational audits, track:

- Subscription ARN and endpoint.
- Filter policy and scope.
- Owning service or team.
- Last reviewed or changed configuration.
- Expected event types.
- Delivery and processing health.

Use CloudTrail to audit supported SNS API operations and identify changes to subscription attributes.

## Filter Policy Propagation and Delivery Behavior

Filter policy changes are not necessarily effective immediately. SNS can take time to propagate updated policies.

During a change, do not assume that every message published immediately afterward is evaluated using the new policy.

Important operational implications:

- Allow for propagation before validating a change.
- Avoid rapidly replacing policies during high-volume production traffic.
- Test with representative messages after the policy has propagated.
- Monitor downstream delivery and processing independently.
- Do not use filtering as a substitute for application authorization.

SNS filtering determines message routing. It does not guarantee that a consumer is authorized to perform the business operation described by a message.

## Reliability and Production Considerations

### Filtering Is Not a Delivery Guarantee

A message that does not match a subscription's filter policy is intentionally not delivered to that subscription.

This is different from a delivery failure.

A filtered-out message should not be treated as a failed message requiring a retry or DLQ redrive.

### Use Stable Event Contracts

Define a consistent event schema across producers and consumers.

Example:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-23T10:30:00Z",
  "data": {
    "order_id": "ORD-1001"
  }
}
```

Keep routing metadata stable. Renaming `event_type` or changing its representation can silently alter which subscriptions receive messages.

### Prefer Explicit Routing Attributes

For attribute-based filtering, use a small, well-defined set of routing attributes:

- `event_type`
- `tenant_id`
- `environment`
- `region`
- `event_version`

Avoid using large or frequently changing business payloads as routing metadata.

### Design for Duplicate Delivery

SNS delivery is not an exactly-once processing guarantee. Consumers must tolerate duplicate events.

Use a durable idempotency key such as `event_id` and enforce uniqueness in the consumer's persistence layer.

### Monitor the Consumer, Not Just the Topic

A successful SNS publish does not prove that the downstream business operation completed.

Monitor the complete processing path:

- SNS publication failures.
- Subscription delivery failures.
- SQS queue depth and age of oldest message.
- Lambda errors, throttling, and duration.
- Consumer processing failures.
- DLQ message counts.
- Application-level event completion rates.

## Security Considerations

Filter policies are routing controls, not security boundaries.

Apply the following controls:

- Restrict `sns:Publish` permissions to trusted producer roles.
- Restrict subscription management permissions such as `sns:SetSubscriptionAttributes`.
- Protect topic and subscription configuration through infrastructure-as-code and deployment review.
- Avoid putting credentials, tokens, or sensitive personal data in message attributes.
- Validate message schemas and authorize business operations in consumers.
- Use encryption and restrictive access policies for downstream SQS queues.
- Audit changes to filter policies and topic policies.

A consumer must never assume that a message is trusted merely because it passed an SNS filter.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Resolution |
|---|---|---|
| Subscription receives no messages | Filter policy does not match published data | Compare policy fields and actual attributes or body |
| Body filter does not match | Scope is still `MessageAttributes` | Set `FilterPolicyScope` to `MessageBody` |
| Attribute filter does not match | Producer omitted an attribute or used a different data type/value | Inspect the publish request and attribute definitions |
| Numeric condition does not match | Producer published a string instead of a JSON number | Publish a numeric value |
| Updated policy appears ineffective | Policy propagation is still in progress | Allow propagation and retest |
| All messages are delivered | Filter policy is empty or does not constrain the expected fields | Inspect the policy and scope |
| Existing policy disappears | `set-subscription-attributes` replaced the policy | Apply the complete intended policy |
| Consumer processes unexpected events | Producer event contract is inconsistent | Standardize routing attributes and schema versions |

### Inspect a Filter Policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.{FilterPolicy:FilterPolicy,FilterPolicyScope:FilterPolicyScope}' \
    --output json \
    --region "$AWS_REGION"
```

### Validate a Policy File

Use Python to check that a policy file contains valid JSON before applying it:

```bash
python -m json.tool message-attribute-filter.json
```

For automated deployments, include JSON validation and policy review in CI/CD.

### Verify the Producer Payload

For attribute filtering, inspect the `MessageAttributes` passed to `Publish`.

For body filtering, inspect the JSON message body and confirm that property names, nesting, and data types match the policy.

Do not troubleshoot only from the consumer's logs. A message excluded by a filter policy never reaches that consumer.

## Operational Best Practices

- Keep filter policies small and explicit.
- Use a consistent event naming convention.
- Choose one routing contract and document whether filtering uses attributes or the body.
- Version event schemas when introducing incompatible changes.
- Test positive and negative matching cases.
- Review filter policy changes as application routing changes.
- Use infrastructure-as-code to manage production subscriptions.
- Allow for policy propagation when deploying updates.
- Monitor downstream processing and DLQs independently.
- Keep authorization and idempotency in the consumer.

## Key Takeaways

- SNS filter policies are configured per subscription, allowing independent routing from a shared topic.
- `MessageAttributes` filters evaluate publish-time attributes, while `MessageBody` filters evaluate JSON message properties.
- Multiple values in one policy field use OR logic; separate fields use AND logic.
- Filter policy updates replace the existing policy and may take time to propagate.
- Filtering is a routing mechanism, not a delivery guarantee or authorization boundary.