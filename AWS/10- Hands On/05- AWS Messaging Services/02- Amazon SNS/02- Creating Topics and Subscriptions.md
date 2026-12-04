# 02- Creating Topics and Subscriptions

## Overview

Amazon Simple Notification Service (SNS) uses topics to distribute messages from publishers to multiple subscribers. A topic provides a logical communication channel that decouples message producers from message consumers.

In a backend architecture, publishers should not need to know which services consume an event or how those services process it. They publish an event to an SNS topic, and SNS handles delivery to configured subscriptions.

This lab focuses on creating SNS topics and subscriptions using the AWS CLI and Python Boto3, configuring delivery permissions, and validating end-to-end message delivery.

By the end of the implementation, the architecture will support:

- Multiple subscribers receiving the same published event.
- Independent SQS queues for different backend services.
- Subscription-level message filtering.
- Secure SNS-to-SQS delivery.
- Operational verification and cleanup.

## Architecture

Consider an order-processing backend that publishes an event after an order is created.

The same event must reach several independent services:

- Inventory service updates stock reservations.
- Notification service sends an order confirmation.
- Analytics service records business metrics.

SNS distributes the event to each subscribed SQS queue.

```mermaid
flowchart TD
    API["Order API<br/>FastAPI / Django"]
    SNS["SNS Topic<br/>order-events"]
    INV["Inventory SQS Queue"]
    NOTIFY["Notification SQS Queue"]
    ANALYTICS["Analytics SQS Queue"]
    INVWORKER["Inventory Worker"]
    NOTIFYWORKER["Notification Worker"]
    ANALYTICSWORKER["Analytics Worker"]

    API -->|"Publish event"| SNS
    SNS --> INV
    SNS --> NOTIFY
    SNS --> ANALYTICS

    INV --> INVWORKER
    NOTIFY --> NOTIFYWORKER
    ANALYTICS --> ANALYTICSWORKER
```

Each consumer receives its own copy of the event through its queue. A failure in one consumer does not directly prevent the other consumers from processing their messages.

## Prerequisites

The lab requires:

- An AWS account with permissions to create SNS topics, SQS queues, subscriptions, and IAM policies.
- AWS CLI v2.
- Python 3.10 or later.
- Boto3.
- A configured AWS CLI profile.

Verify the CLI installation:

```bash
aws --version
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

Set the environment variables used throughout the lab:

```bash
export AWS_PROFILE=development
export AWS_REGION=ap-south-1

export TOPIC_NAME=order-events

export INVENTORY_QUEUE_NAME=order-inventory
export NOTIFICATION_QUEUE_NAME=order-notifications
export ANALYTICS_QUEUE_NAME=order-analytics
```

The examples use a named AWS profile. Do not place access keys directly in shell scripts, application source code, or committed environment files.

## Create the SNS Topic

### Standard Topic

An SNS Standard topic supports high-throughput, best-effort ordering, and at-least-once delivery semantics.

It is appropriate when:

- Consumers can process events independently.
- Strict ordering is not required.
- High throughput is important.
- Consumers implement idempotent processing.

Create the topic:

```bash
aws sns create-topic \
  --name "$TOPIC_NAME" \
  --region "$AWS_REGION"
```

The response contains the topic ARN:

```json
{
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
}
```

Store the returned ARN:

```bash
export TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:order-events"
```

Use the actual ARN returned by AWS rather than assuming the account ID or Region.

### Verify the Topic

List topics:

```bash
aws sns list-topics \
  --region "$AWS_REGION"
```

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

Important attributes include:

| Attribute | Purpose |
|---|---|
| `TopicArn` | Unique topic identifier |
| `DisplayName` | Optional display name |
| `Policy` | Resource-based access policy |
| `SubscriptionsConfirmed` | Number of confirmed subscriptions |
| `SubscriptionsPending` | Number of pending subscriptions |
| `SubscriptionsDeleted` | Number of deleted subscriptions |
| `KmsMasterKeyId` | KMS key configured for server-side encryption |
| `FifoTopic` | Indicates whether the topic is FIFO |

### Standard vs FIFO Topic

SNS supports Standard and FIFO topics.

| Capability | Standard | FIFO |
|---|---|---|
| Ordering | Best effort | Preserved within message groups |
| Delivery | At least once | Exactly-once processing support with compatible FIFO subscribers and deduplication |
| Throughput | High | Subject to FIFO throughput limits |
| Deduplication | Application-managed | Built-in deduplication support |
| SQS subscriber | Standard or FIFO queue | FIFO queue |
| Typical use | Notifications and independent events | Ordered event processing |

For a FIFO topic, the topic name must end with `.fifo`.

Create a FIFO topic:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes FifoTopic=true,ContentBasedDeduplication=true \
  --region "$AWS_REGION"
```

A FIFO topic requires FIFO SQS subscriptions. A Standard queue cannot subscribe to a FIFO topic.

FIFO ordering is maintained within a message group, not globally across all message groups. Use a stable group identifier, such as an order ID, when events for an individual order must remain ordered.

## Create SQS Queues for Subscribers

SNS subscriptions can deliver messages to several endpoint types, including SQS queues, Lambda functions, HTTP/S endpoints, email addresses, and SMS destinations.

For backend services, SQS is often a suitable subscriber because it provides durable buffering and independent consumer processing.

Create the three queues:

```bash
aws sqs create-queue \
  --queue-name "$INVENTORY_QUEUE_NAME" \
  --region "$AWS_REGION"

aws sqs create-queue \
  --queue-name "$NOTIFICATION_QUEUE_NAME" \
  --region "$AWS_REGION"

aws sqs create-queue \
  --queue-name "$ANALYTICS_QUEUE_NAME" \
  --region "$AWS_REGION"
```

Retrieve the queue URLs:

```bash
export INVENTORY_QUEUE_URL=$(
  aws sqs get-queue-url \
    --queue-name "$INVENTORY_QUEUE_NAME" \
    --query QueueUrl \
    --output text \
    --region "$AWS_REGION"
)

export NOTIFICATION_QUEUE_URL=$(
  aws sqs get-queue-url \
    --queue-name "$NOTIFICATION_QUEUE_NAME" \
    --query QueueUrl \
    --output text \
    --region "$AWS_REGION"
)

export ANALYTICS_QUEUE_URL=$(
  aws sqs get-queue-url \
    --queue-name "$ANALYTICS_QUEUE_NAME" \
    --query QueueUrl \
    --output text \
    --region "$AWS_REGION"
)
```

Retrieve the queue ARNs:

```bash
export INVENTORY_QUEUE_ARN=$(
  aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names QueueArn \
    --query Attributes.QueueArn \
    --output text \
    --region "$AWS_REGION"
)

export NOTIFICATION_QUEUE_ARN=$(
  aws sqs get-queue-attributes \
    --queue-url "$NOTIFICATION_QUEUE_URL" \
    --attribute-names QueueArn \
    --query Attributes.QueueArn \
    --output text \
    --region "$AWS_REGION"
)

export ANALYTICS_QUEUE_ARN=$(
  aws sqs get-queue-attributes \
    --queue-url "$ANALYTICS_QUEUE_URL" \
    --attribute-names QueueArn \
    --query Attributes.QueueArn \
    --output text \
    --region "$AWS_REGION"
)
```

Keep the queue URL and ARN separate:

- Queue URL identifies the queue in SQS API operations.
- Queue ARN identifies the queue in IAM policies and SNS subscription configuration.

## Configure Queue Permissions

### Why Queue Policies Are Required

Creating an SNS subscription does not automatically guarantee that SNS can deliver messages to an SQS queue.

The SQS queue must authorize the SNS service principal to call `sqs:SendMessage`.

Use a queue resource policy with an `aws:SourceArn` condition. This restricts delivery to the intended SNS topic.

Without this restriction, a policy that broadly allows SNS delivery could expose the queue to unwanted publishers or topics.

### Create the Inventory Queue Policy

Create a policy file:

```bash
cat > inventory-queue-policy.json <<EOF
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
      "Resource": "$INVENTORY_QUEUE_ARN",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "$TOPIC_ARN"
        }
      }
    }
  ]
}
EOF
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --attributes file://<(jq -n \
    --arg policy "$(cat inventory-queue-policy.json)" \
    '{Policy: $policy}') \
  --region "$AWS_REGION"
```

The process substitution syntax above requires Bash and `jq`. For a portable alternative, create an explicit attributes file:

```bash
jq -n \
  --arg policy "$(cat inventory-queue-policy.json)" \
  '{Policy: $policy}' \
  > inventory-queue-attributes.json

aws sqs set-queue-attributes \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --attributes file://inventory-queue-attributes.json \
  --region "$AWS_REGION"
```

Repeat the policy creation and application for the notification and analytics queues, replacing the queue ARN and queue URL.

For example, the notification queue policy should use:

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
      "Resource": "NOTIFICATION_QUEUE_ARN",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "SNS_TOPIC_ARN"
        }
      }
    }
  ]
}
```

Replace the placeholders with the actual ARNs before applying the policy.

**Operational consideration:** `set-queue-attributes` replaces the queue's `Policy` attribute. If the queue already has a policy containing other required statements, merge the SNS statement into the existing policy instead of overwriting it.

## Create SNS Subscriptions

### Subscribe an SQS Queue

The `subscribe` operation connects an endpoint to an SNS topic.

The protocol must match the endpoint type.

For SQS, use the `sqs` protocol and provide the queue ARN.

Create the inventory subscription:

```bash
export INVENTORY_SUBSCRIPTION_ARN=$(
  aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$INVENTORY_QUEUE_ARN" \
    --return-subscription-arn \
    --region "$AWS_REGION" \
    --query SubscriptionArn \
    --output text
)
```

Create the notification subscription:

```bash
export NOTIFICATION_SUBSCRIPTION_ARN=$(
  aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$NOTIFICATION_QUEUE_ARN" \
    --return-subscription-arn \
    --region "$AWS_REGION" \
    --query SubscriptionArn \
    --output text
)
```

Create the analytics subscription:

```bash
export ANALYTICS_SUBSCRIPTION_ARN=$(
  aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$ANALYTICS_QUEUE_ARN" \
    --return-subscription-arn \
    --region "$AWS_REGION" \
    --query SubscriptionArn \
    --output text
)
```

For supported AWS-to-AWS endpoints such as SQS, subscription confirmation is generally handled automatically. HTTP/S and email subscriptions require endpoint confirmation.

### Verify Subscriptions

List subscriptions for the topic:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

Inspect a specific subscription:

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
  --region "$AWS_REGION"
```

Check the following:

- The subscription endpoint is the expected queue ARN.
- The protocol is `sqs`.
- The subscription ARN is not `PendingConfirmation`.
- The queue policy authorizes the intended topic.
- The subscription has the expected delivery configuration.

## Configure Raw Message Delivery

By default, SNS wraps published messages in a JSON notification envelope before delivering them to SQS.

A consumer receives an SNS notification structure containing fields such as:

```json
{
  "Type": "Notification",
  "MessageId": "example-message-id",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events",
  "Message": "{\"event_type\":\"order.created\",\"order_id\":\"ORD-1001\"}",
  "Timestamp": "2026-11-22T10:00:00.000Z"
}
```

With raw message delivery enabled, the SQS message body contains the original published message instead of the SNS envelope.

Enable raw delivery for the inventory subscription:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
  --attribute-name RawMessageDelivery \
  --attribute-value true \
  --region "$AWS_REGION"
```

Enable it for the other subscriptions:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$NOTIFICATION_SUBSCRIPTION_ARN" \
  --attribute-name RawMessageDelivery \
  --attribute-value true \
  --region "$AWS_REGION"

aws sns set-subscription-attributes \
  --subscription-arn "$ANALYTICS_SUBSCRIPTION_ARN" \
  --attribute-name RawMessageDelivery \
  --attribute-value true \
  --region "$AWS_REGION"
```

### Raw Delivery Trade-offs

| Consideration | Raw delivery disabled | Raw delivery enabled |
|---|---|---|
| SQS message body | SNS notification envelope | Original published message |
| Consumer parsing | Extract `Message` from envelope | Parse original payload |
| SNS metadata | Available in envelope | Not included in the body |
| Message attributes | Available through SNS notification structure and delivery behavior | Delivered as SQS message attributes, subject to supported limits |
| Typical use | Consumers need SNS envelope metadata | Consumers use a stable application event contract |

Raw message delivery is useful when the publisher already produces a structured event contract and consumers do not need the SNS envelope.

Do not treat raw delivery as a replacement for application-level event metadata. Include fields such as event ID, event type, schema version, and creation timestamp in the original event payload.

## Publish a Test Message

Create an event payload:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "schema_version": 1,
  "order_id": "ORD-1001",
  "customer_id": "CUS-2001",
  "total_amount": 2499.00,
  "currency": "INR",
  "created_at": "2026-11-22T10:00:00Z"
}
```

Save it as `order-event.json`.

Publish the event:

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message file://order-event.json \
  --region "$AWS_REGION"
```

The response includes a message ID:

```json
{
  "MessageId": "example-message-id"
}
```

SNS accepts the message and attempts delivery to the topic's subscriptions. A successful publish response does not guarantee that every subscriber has processed the message.

Delivery must be validated independently.

## Verify Delivery to Each Queue

Receive messages from the inventory queue:

```bash
aws sqs receive-message \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --max-number-of-messages 10 \
  --wait-time-seconds 10 \
  --message-system-attribute-names All \
  --region "$AWS_REGION"
```

Repeat for the notification and analytics queues:

```bash
aws sqs receive-message \
  --queue-url "$NOTIFICATION_QUEUE_URL" \
  --max-number-of-messages 10 \
  --wait-time-seconds 10 \
  --message-system-attribute-names All \
  --region "$AWS_REGION"

aws sqs receive-message \
  --queue-url "$ANALYTICS_QUEUE_URL" \
  --max-number-of-messages 10 \
  --wait-time-seconds 10 \
  --message-system-attribute-names All \
  --region "$AWS_REGION"
```

With raw message delivery enabled, the `Body` should contain the original JSON event.

Receiving a message does not delete it. SQS temporarily hides the message for the visibility timeout period.

After successful processing, delete the message using its receipt handle:

```bash
aws sqs delete-message \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --receipt-handle "RECEIPT_HANDLE" \
  --region "$AWS_REGION"
```

Use the actual receipt handle returned by `receive-message`. A receipt handle is associated with a particular receive operation and should not be treated as a permanent message identifier.

## Configure Subscription-Level Message Filtering

SNS subscription filter policies allow subscribers to receive only messages relevant to their responsibilities.

For example:

- Inventory receives `order.created` and `order.cancelled`.
- Notification receives `order.created`.
- Analytics receives all order lifecycle events.

Without filtering, every subscriber receives every event and must discard irrelevant messages itself.

### Create an Attribute-Based Filter Policy

SNS can filter messages using message attributes.

Publishers must provide the attributes when publishing the message.

Create an inventory filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.cancelled"
  ]
}
```

Save it as `inventory-filter-policy.json`.

Apply it:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value file://inventory-filter-policy.json \
  --region "$AWS_REGION"
```

Create a notification filter:

```json
{
  "event_type": [
    "order.created"
  ]
}
```

Apply it to the notification subscription:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$NOTIFICATION_SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value file://notification-filter-policy.json \
  --region "$AWS_REGION"
```

The analytics subscription can remain unfiltered.

### Publish with Message Attributes

A message attribute is separate from the message body.

Publish an event with an `event_type` attribute:

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message file://order-event.json \
  --message-attributes '{
    "event_type": {
      "DataType": "String",
      "StringValue": "order.created"
    }
  }' \
  --region "$AWS_REGION"
```

The inventory and notification subscriptions match this event. The analytics subscription receives it because no filter policy is configured.

For an `order.shipped` event, the inventory and notification subscriptions will not match their configured policies.

Filter policies are evaluated by SNS before delivery to the corresponding subscription. They do not change the topic's message body.

### Filter Policy Scope

SNS supports two filter policy scopes:

| Scope | Description |
|---|---|
| `MessageAttributes` | Evaluates message attributes; this is the default |
| `MessageBody` | Evaluates properties in a JSON message body |

For JSON body filtering, configure:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$ANALYTICS_SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicyScope \
  --attribute-value MessageBody \
  --region "$AWS_REGION"
```

A body filter policy might look like:

```json
{
  "event_type": [
    "order.created"
  ],
  "region": [
    "ap-south-1"
  ]
}
```

When using body filtering, ensure the published message body is valid JSON and contains the expected fields.

### Filter Policy Operational Considerations

- Filter policies are subscription-specific.
- Filter changes can take time to propagate.
- Messages published during propagation may be evaluated using the previous policy.
- Filtering is not an authorization mechanism.
- A subscriber should still validate the event type and payload.
- Avoid placing rapidly changing business rules in subscription policies.
- Test filter policies with representative matching and non-matching events.

## Create Subscriptions with Python and Boto3

The AWS CLI is useful for provisioning and troubleshooting. Backend applications can use Boto3 to publish messages and inspect SNS resources.

For infrastructure provisioning, prefer Terraform, CloudFormation, or AWS CDK rather than creating topics and subscriptions dynamically during every application startup.

### Install Boto3

```bash
pip install boto3
```

Configure the AWS profile using the standard credential chain:

```bash
export AWS_PROFILE=development
export AWS_REGION=ap-south-1
```

### Create a Topic

```python
import boto3
import os

region = os.environ["AWS_REGION"]

sns = boto3.client("sns", region_name=region)

response = sns.create_topic(
    Name="order-events"
)

topic_arn = response["TopicArn"]

print(f"Topic ARN: {topic_arn}")
```

`create_topic` is idempotent for an existing topic with the same name and compatible attributes in the same account and Region.

For production provisioning, manage topic configuration declaratively and avoid relying on application startup to reconcile infrastructure.

### Create an SQS Subscription

```python
import boto3
import os

region = os.environ["AWS_REGION"]

sns = boto3.client("sns", region_name=region)

topic_arn = os.environ["SNS_TOPIC_ARN"]
queue_arn = os.environ["SQS_QUEUE_ARN"]

response = sns.subscribe(
    TopicArn=topic_arn,
    Protocol="sqs",
    Endpoint=queue_arn,
    ReturnSubscriptionArn=True,
    Attributes={
        "RawMessageDelivery": "true"
    }
)

subscription_arn = response["SubscriptionArn"]

print(f"Subscription ARN: {subscription_arn}")
```

The queue policy must already authorize the SNS topic to send messages to the queue.

### Configure a Filter Policy

```python
import json
import os

import boto3

sns = boto3.client(
    "sns",
    region_name=os.environ["AWS_REGION"]
)

subscription_arn = os.environ["SNS_SUBSCRIPTION_ARN"]

filter_policy = {
    "event_type": [
        "order.created",
        "order.cancelled"
    ]
}

sns.set_subscription_attributes(
    SubscriptionArn=subscription_arn,
    AttributeName="FilterPolicy",
    AttributeValue=json.dumps(filter_policy)
)
```

Keep subscription configuration in infrastructure code where possible. If an application must manage subscriptions, use explicit reconciliation and handle partial failures.

## Publish Events from a Backend Application

A backend application should publish a stable event contract rather than exposing internal database models directly.

A useful event structure includes:

| Field | Purpose |
|---|---|
| `event_id` | Unique identifier for idempotency |
| `event_type` | Business event classification |
| `schema_version` | Contract evolution |
| `aggregate_id` | Entity associated with the event |
| `occurred_at` | Business event timestamp |
| `data` | Event-specific payload |

Example:

```json
{
  "event_id": "evt-1002",
  "event_type": "order.created",
  "schema_version": 1,
  "aggregate_id": "ORD-1002",
  "occurred_at": "2026-11-22T10:30:00Z",
  "data": {
    "customer_id": "CUS-2002",
    "total_amount": 1599.00,
    "currency": "INR"
  }
}
```

### Python Publisher

```python
import json
import os
from datetime import datetime, timezone
from uuid import uuid4

import boto3


class OrderEventPublisher:
    def __init__(self, topic_arn: str, region: str) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client("sns", region_name=region)

    def publish_order_created(
        self,
        order_id: str,
        customer_id: str,
        total_amount: float,
    ) -> str:
        event = {
            "event_id": str(uuid4()),
            "event_type": "order.created",
            "schema_version": 1,
            "aggregate_id": order_id,
            "occurred_at": datetime.now(timezone.utc).isoformat(),
            "data": {
                "customer_id": customer_id,
                "total_amount": total_amount,
                "currency": "INR",
            },
        }

        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "order.created",
                }
            },
        )

        return response["MessageId"]


publisher = OrderEventPublisher(
    topic_arn=os.environ["SNS_TOPIC_ARN"],
    region=os.environ["AWS_REGION"],
)

message_id = publisher.publish_order_created(
    order_id="ORD-1002",
    customer_id="CUS-2002",
    total_amount=1599.00,
)

print(f"Published SNS message: {message_id}")
```

The `event_id` is an application-generated identifier. SNS's `MessageId` identifies the SNS message, but it should not replace the event ID used by consumers for business-level idempotency.

For financial workloads, use `Decimal` rather than binary floating-point values for monetary calculations. Serialize decimal amounts as strings or integer minor units according to the event contract.

### Transactional Outbox for Reliable Publishing

A common failure occurs when an application commits a database transaction but fails before publishing the corresponding SNS event.

For example:

1. The order is committed to PostgreSQL.
2. The application calls SNS.
3. The network request fails.
4. The order exists, but downstream services never receive the event.

Publishing before committing introduces the opposite problem: subscribers may receive an event for a transaction that later rolls back.

Use the transactional outbox pattern when the database transaction and event publication must remain consistent.

```mermaid
flowchart TD
    API["Order API"]
    DB[("PostgreSQL")]
    OUTBOX["Outbox Table"]
    WORKER["Outbox Publisher"]
    SNS["SNS Topic"]
    SQS["SQS Subscriber"]

    API -->|"Single DB transaction"| DB
    DB --> OUTBOX
    WORKER -->|"Read unpublished events"| OUTBOX
    WORKER -->|"Publish"| SNS
    SNS --> SQS
    WORKER -->|"Mark published"| OUTBOX
```

The order record and outbox event are committed in the same database transaction. A background worker publishes pending events and marks them as published after successful publication.

The publisher must tolerate retries. A process can crash after SNS accepts a message but before the outbox record is marked as published. That can cause duplicate publication, so consumers still need idempotency.

## Security Considerations

### Least-Privilege IAM Permissions

The publisher needs permission to publish to the intended topic:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrderEvents",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  ]
}
```

The infrastructure deployment role should have the permissions required to create and configure topics, subscriptions, and queue policies.

Do not grant application workloads broad permissions such as `sns:*` unless there is a specific, justified requirement.

### Cross-Account Subscriptions

For cross-account delivery, account boundaries require explicit authorization.

Validate:

- The topic policy allows the intended external principal or account to subscribe or publish.
- The destination queue policy authorizes the expected SNS topic.
- The subscription is created in the intended account.
- The deployment roles have the required permissions.
- Encryption key policies permit the required service access when customer-managed KMS keys are used.

Do not use a wildcard principal without restrictive conditions.

### Encryption

SNS supports server-side encryption using AWS KMS.

For sensitive event payloads:

- Enable topic encryption where required.
- Use customer-managed KMS keys when key policy control and audit requirements justify them.
- Restrict KMS permissions.
- Monitor KMS key usage and lifecycle.
- Avoid publishing credentials, access tokens, or unnecessary personal information.

Encryption at rest does not replace transport security, IAM authorization, or application-level data protection.

## Reliability and Operational Considerations

### At-Least-Once Delivery

SNS Standard topics provide at-least-once delivery semantics for supported endpoints. Duplicate delivery is possible.

Consumers must therefore:

- Use a stable application event ID.
- Store processed event IDs durably.
- Make business operations idempotent.
- Avoid assuming that a message is delivered exactly once.
- Delete SQS messages only after successful processing.

### Subscription Delivery vs Consumer Processing

SNS delivery and SQS processing are separate stages.

| Stage | Responsibility | Failure handling |
|---|---|---|
| SNS publication | Accept event from publisher | Publisher retry and outbox |
| SNS subscription delivery | Deliver event to endpoint | SNS delivery retries and subscription DLQ where supported |
| SQS message processing | Execute consumer business logic | Visibility timeout, retries, and SQS DLQ |
| Application side effects | Update databases or external systems | Idempotency and transactional processing |

A successful SNS publish does not confirm successful business processing by subscribers.

### Monitoring

Monitor SNS and SQS independently.

SNS monitoring should include:

- Number of messages published.
- Number of notifications delivered.
- Number of failed notifications.
- Delivery failures by endpoint where available.

SQS monitoring should include:

- Approximate number of visible messages.
- Approximate number of messages not visible.
- Approximate age of the oldest message.
- Number of messages sent and received.
- DLQ message count.

Use CloudWatch alarms for sustained delivery failures, unexpected queue growth, and DLQ activity.

### High Availability and Disaster Recovery

SNS is a regional service. A topic and its subscriptions are associated with a Region.

For workloads requiring regional resilience:

- Define a documented recovery strategy.
- Provision topics and subscriptions through repeatable infrastructure code.
- Maintain event replay capability where business requirements justify it.
- Use durable source records or an outbox for recovery.
- Consider cross-Region replication or application-level republishing where required.
- Test failover and recovery procedures.

Do not assume that creating a topic in one Region automatically replicates it to another.

### Cost Considerations

SNS pricing depends on factors such as publication requests, delivery protocol, message size, and data transfer.

Subscription fan-out increases downstream delivery volume. A single published event delivered to several subscribers creates multiple delivery operations.

Use subscription filtering when consumers do not need every event. Avoid publishing oversized payloads; for large objects, store the data in S3 and publish a reference with appropriate authorization and retention controls.

## Troubleshooting

| Symptom | Likely cause | Investigation |
|---|---|---|
| Subscription cannot be created | Missing IAM permission or invalid endpoint | Inspect the API error and endpoint ARN |
| SQS queue receives no messages | Missing queue policy or incorrect topic ARN | Inspect the queue policy and SNS subscription |
| Subscription remains pending | Endpoint confirmation required | Inspect confirmation state |
| Some consumers receive messages but others do not | Incorrect subscription or filter configuration | Inspect each subscription independently |
| Filtered events are missing | Attribute mismatch or incorrect filter scope | Compare message attributes and filter policy |
| Duplicate messages appear | At-least-once delivery or publisher retry | Verify event ID and consumer idempotency |
| Messages remain in SQS | Consumer failure or messages not deleted | Inspect worker logs and receive counts |
| SNS publish succeeds but processing fails | Downstream delivery or consumer failure | Trace SNS delivery and SQS processing separately |

Useful inspection commands:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"

aws sns get-topic-attributes \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"

aws sqs get-queue-attributes \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --attribute-names All \
  --region "$AWS_REGION"
```

## Cleanup

Delete the subscriptions before deleting the topic:

```bash
aws sns unsubscribe \
  --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
  --region "$AWS_REGION"

aws sns unsubscribe \
  --subscription-arn "$NOTIFICATION_SUBSCRIPTION_ARN" \
  --region "$AWS_REGION"

aws sns unsubscribe \
  --subscription-arn "$ANALYTICS_SUBSCRIPTION_ARN" \
  --region "$AWS_REGION"
```

Delete the topic:

```bash
aws sns delete-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

Delete the queues:

```bash
aws sqs delete-queue \
  --queue-url "$INVENTORY_QUEUE_URL" \
  --region "$AWS_REGION"

aws sqs delete-queue \
  --queue-url "$NOTIFICATION_QUEUE_URL" \
  --region "$AWS_REGION"

aws sqs delete-queue \
  --queue-url "$ANALYTICS_QUEUE_URL" \
  --region "$AWS_REGION"
```

Queue deletion is destructive. Verify that the queues contain no messages or required data before cleanup.

## Common Mistakes

- **Creating subscriptions without queue policies:** SNS cannot deliver to an SQS queue unless the queue policy authorizes the topic.
- **Using queue URLs instead of queue ARNs:** SNS subscription endpoints for SQS require queue ARNs.
- **Assuming publish success means processing success:** Publication acceptance, endpoint delivery, and consumer processing are separate operations.
- **Ignoring duplicate delivery:** Standard SNS and SQS workflows require idempotent consumers.
- **Using filtering as security:** Filter policies control delivery selection, not access authorization.
- **Overwriting existing queue policies:** Replacing the policy can remove permissions required by other integrations.
- **Embedding large business payloads:** Large messages increase delivery costs and complicate event evolution. Prefer references to durable object storage when appropriate.
- **Provisioning infrastructure on every application startup:** Separate infrastructure lifecycle from application runtime.
- **Ignoring subscription propagation delays:** Filter policy changes may not take effect immediately.

## Interview Questions

**What is an SNS topic?**

A logical publish-subscribe communication channel that distributes messages to multiple subscribed endpoints.

**Why integrate SNS with SQS?**

SNS provides fan-out distribution, while SQS provides durable buffering and independent asynchronous processing for each consumer.

**Why does an SQS queue need a resource policy?**

The queue must authorize the SNS service principal to call `sqs:SendMessage`. Restricting the policy with the expected topic ARN prevents unrelated topics from delivering messages.

**What is raw message delivery?**

It delivers the original published message to supported endpoints such as SQS without wrapping the body in an SNS notification envelope.

**How does SNS message filtering work?**

SNS evaluates subscription-level filter policies against message attributes or JSON message bodies and delivers only matching messages to that subscription.

**Does SNS Standard guarantee exactly-once delivery?**

No. Duplicate delivery is possible. Consumers should use durable idempotency mechanisms.

**What is the difference between an SNS subscription DLQ and an SQS consumer DLQ?**

An SNS subscription DLQ captures messages SNS could not deliver to an endpoint after its delivery attempts. An SQS consumer DLQ captures messages that were delivered to a queue but could not be successfully processed after repeated receives.

**How do you prevent database and event publication inconsistencies?**

Use the transactional outbox pattern. Persist the business change and event record in the same database transaction, then publish the event asynchronously.

## Key Takeaways

- SNS topics decouple publishers from consumers and provide fan-out delivery to multiple independent endpoints.
- SQS subscriptions require explicit queue resource policies that authorize the intended SNS topic.
- Raw message delivery and subscription filtering simplify consumer integration, but application event contracts must remain explicit and versioned.
- Standard SNS and SQS workflows require idempotent consumers because duplicate delivery is possible.
- Production publishing should account for transactional consistency, delivery failures, monitoring, encryption, and repeatable infrastructure provisioning.