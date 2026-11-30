# 05- Subscription Management Commands

## Overview

Amazon Simple Notification Service (SNS) subscriptions define how messages published to a topic are delivered to consumers.

A topic can have multiple subscriptions, allowing one published event to reach different destinations such as:

- Amazon SQS queues.
- AWS Lambda functions.
- HTTP/S endpoints.
- Email addresses.
- SMS endpoints.
- Mobile application endpoints.
- Amazon Data Firehose delivery streams, where supported.

Subscription management is an important operational responsibility in event-driven systems. Incorrect subscription configuration can cause missing notifications, duplicate processing, unexpected message delivery, or unauthorized access.

AWS CLI provides commands to create, inspect, update, confirm, and remove subscriptions.

## SNS Subscription Lifecycle

An SNS subscription has a lifecycle that depends on its endpoint protocol.

For protocols requiring confirmation, SNS sends a confirmation request to the endpoint. The subscription becomes active only after the endpoint confirms it.

```mermaid
stateDiagram-v2
    [*] --> PendingConfirmation: Subscribe
    PendingConfirmation --> Confirmed: Confirm subscription
    PendingConfirmation --> Deleted: Unsubscribe or expire
    Confirmed --> Confirmed: Set attributes
    Confirmed --> Deleted: Unsubscribe
    Deleted --> [*]
```

Not every protocol follows the same confirmation workflow. AWS-managed integrations and endpoints such as SQS and Lambda have protocol-specific authorization and subscription behavior.

| State | Description |
|---|---|
| Pending confirmation | Subscription requires endpoint confirmation |
| Confirmed | Subscription is active |
| Deleted | Subscription has been removed |

For production integrations, verify the subscription state rather than assuming that a successful `subscribe` API response means the endpoint is ready to receive messages.

## Listing Subscriptions

### List All Subscriptions

Use `list-subscriptions` to retrieve subscriptions in the current AWS account and Region.

```bash
aws sns list-subscriptions \
    --region ap-south-1
```

Example response:

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:payment-events:11111111-1111-1111-1111-111111111111",
            "Owner": "123456789012",
            "Protocol": "sqs",
            "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:payment-processing",
            "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

The command is useful for account-level subscription inventory and troubleshooting.

### List Subscriptions for a Specific Topic

Use `list-subscriptions-by-topic` when inspecting one topic.

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region ap-south-1
```

Filter the output:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query "Subscriptions[].{Protocol:Protocol,Endpoint:Endpoint,SubscriptionArn:SubscriptionArn}" \
    --output table \
    --region ap-south-1
```

This is useful when validating whether all expected consumers are configured.

### Filter Subscriptions by Protocol

Retrieve only SQS subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query "Subscriptions[?Protocol=='sqs']" \
    --output table \
    --region ap-south-1
```

Retrieve HTTP/S subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query "Subscriptions[?Protocol=='https' || Protocol=='http']" \
    --output table \
    --region ap-south-1
```

Retrieve subscriptions that are pending confirmation:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query "Subscriptions[?SubscriptionArn=='PendingConfirmation']" \
    --output table \
    --region ap-south-1
```

A pending subscription should be investigated because it cannot be treated as an active delivery destination.

### Pagination

Subscription listing operations support pagination.

Use the AWS CLI paginator by default:

```bash
aws sns list-subscriptions \
    --region ap-south-1
```

The CLI automatically retrieves additional pages unless pagination is disabled.

For controlled pagination:

```bash
aws sns list-subscriptions \
    --page-size 50 \
    --max-items 200 \
    --region ap-south-1
```

Important options:

| Option | Purpose |
|---|---|
| `--page-size` | Controls the number of items requested per service page |
| `--max-items` | Limits the total number of items returned by the CLI |
| `--starting-token` | Continues from a previous CLI pagination token |
| `--no-paginate` | Disables automatic pagination |

Use the `NextToken` returned by the CLI as the `--starting-token` value when continuing a paginated CLI operation.

Do not confuse the CLI pagination token with a service API token. The CLI manages pagination state and may encode additional information in its token.

## Creating Subscriptions

### Understanding the Subscribe Command

The `subscribe` command creates a subscription between an SNS topic and an endpoint.

Syntax:

```bash
aws sns subscribe \
    --topic-arn <topic-arn> \
    --protocol <protocol> \
    --notification-endpoint <endpoint> \
    --region <region>
```

The endpoint format depends on the selected protocol.

| Protocol | Endpoint |
|---|---|
| `sqs` | SQS queue ARN |
| `lambda` | Lambda function ARN |
| `https` | HTTPS endpoint URL |
| `http` | HTTP endpoint URL |
| `email` | Email address |
| `email-json` | Email address |
| `sms` | Phone number |
| `application` | SNS platform application endpoint ARN |
| `firehose` | Data Firehose delivery stream ARN |

The supported protocols and endpoint requirements depend on the SNS integration.

### Subscribe an SQS Queue

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint arn:aws:sqs:ap-south-1:123456789012:payment-processing \
    --region ap-south-1
```

For an SNS-to-SQS integration, the SQS queue policy must allow SNS to send messages.

Example queue policy statement:

```json
{
    "Sid": "AllowSNSToSendMessages",
    "Effect": "Allow",
    "Principal": {
        "Service": "sns.amazonaws.com"
    },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:ap-south-1:123456789012:payment-processing",
    "Condition": {
        "ArnEquals": {
            "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    }
}
```

This restricts publishing into the queue to the specified SNS topic.

Production considerations:

- Restrict the queue policy to the expected topic ARN.
- Include `aws:SourceAccount` where appropriate.
- Review KMS permissions when the queue uses a customer-managed encryption key.
- Configure visibility timeout and dead-letter queue behavior independently.
- Make consumers idempotent because Standard SNS and SQS delivery can result in duplicates.

### Subscribe a Lambda Function

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol lambda \
    --notification-endpoint arn:aws:lambda:ap-south-1:123456789012:function:payment-processor \
    --region ap-south-1
```

The Lambda function must allow SNS to invoke it.

Add the resource-based permission:

```bash
aws lambda add-permission \
    --function-name payment-processor \
    --statement-id AllowPaymentEventsSNS \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn "$TOPIC_ARN" \
    --region ap-south-1
```

This grants the specified SNS topic permission to invoke the function.

A Lambda subscription should be treated as an event-driven invocation path, not as a synchronous API call from the publisher.

### Subscribe an HTTPS Endpoint

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol https \
    --notification-endpoint https://api.example.com/webhooks/payment-events \
    --region ap-south-1
```

For HTTP/S endpoints, SNS generally sends a subscription confirmation request that the endpoint must process.

The endpoint should:

- Validate SNS message signatures.
- Handle subscription confirmation securely.
- Return appropriate HTTP status codes.
- Process notifications asynchronously when processing is expensive.
- Be idempotent.
- Avoid exposing internal services directly to untrusted traffic.

Use HTTPS rather than HTTP for production endpoints.

### Subscribe an Email Endpoint

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol email \
    --notification-endpoint operations@example.com \
    --region ap-south-1
```

SNS sends a confirmation email. The recipient must confirm the subscription before receiving notifications.

For JSON-formatted email notifications:

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol email-json \
    --notification-endpoint operations@example.com \
    --region ap-south-1
```

Email subscriptions are useful for operational notifications, but they are not a replacement for durable message-processing infrastructure.

### Subscribe an SMS Endpoint

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sms \
    --notification-endpoint +919876543210 \
    --region ap-south-1
```

Use the international E.164 phone-number format.

SMS delivery is subject to regional availability, sender identity requirements, spend controls, and messaging regulations.

Do not use SMS as a durable event-processing channel.

## Subscription Attributes

### Understanding Subscription Attributes

Subscription attributes configure behavior specific to an individual subscription.

Examples include:

- Raw message delivery.
- Subscription filter policies.
- Filter policy scope.
- Redrive policy.
- Delivery-related configuration for supported protocols.

Topic attributes configure the topic as a whole. Subscription attributes configure how one subscriber receives and processes messages.

### Retrieve Subscription Attributes

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:payment-events:11111111-1111-1111-1111-111111111111",
        "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events",
        "Protocol": "sqs",
        "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:payment-processing",
        "Owner": "123456789012",
        "RawMessageDelivery": "false",
        "PendingConfirmation": "false"
    }
}
```

### Important Subscription Attributes

| Attribute | Purpose |
|---|---|
| `SubscriptionArn` | Identifies the subscription |
| `TopicArn` | Identifies the source topic |
| `Protocol` | Identifies the endpoint protocol |
| `Endpoint` | Identifies the subscriber endpoint |
| `Owner` | Account associated with the subscription |
| `RawMessageDelivery` | Controls SNS envelope behavior for supported endpoints |
| `FilterPolicy` | Defines message filtering rules |
| `FilterPolicyScope` | Determines whether filtering uses attributes or message body |
| `RedrivePolicy` | Configures a dead-letter queue for supported delivery failures |
| `PendingConfirmation` | Indicates whether confirmation is still required |

Attribute availability depends on the subscription protocol and state.

## Raw Message Delivery

### Understanding Raw Message Delivery

By default, SNS wraps messages in an SNS notification envelope before delivering them to supported endpoints.

For example, an SQS consumer normally receives a JSON envelope containing fields such as:

```json
{
    "Type": "Notification",
    "MessageId": "12345678-1234-1234-1234-123456789012",
    "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events",
    "Message": "{\"event_id\":\"evt-001\",\"status\":\"completed\"}",
    "Timestamp": "2026-11-20T08:30:00.000Z"
}
```

With raw message delivery enabled, SNS delivers the message body without the standard SNS notification envelope for supported endpoint protocols.

This is particularly useful when integrating SNS with SQS consumers that expect a direct application payload.

### Enable Raw Message Delivery

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name RawMessageDelivery \
    --attribute-value true \
    --region ap-south-1
```

Verify:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query "Attributes.RawMessageDelivery" \
    --output text \
    --region ap-south-1
```

### Disable Raw Message Delivery

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name RawMessageDelivery \
    --attribute-value false \
    --region ap-south-1
```

### Raw Delivery Considerations

| Mode | Consumer receives | Consideration |
|---|---|---|
| Raw delivery disabled | SNS notification envelope | Includes SNS metadata |
| Raw delivery enabled | Original message body | Consumer handles application payload directly |

Important limitations:

- Raw message delivery is supported only for applicable endpoint protocols.
- For SQS and HTTP/S, raw delivery changes the message representation.
- When raw delivery is enabled for SQS, SNS message attributes are delivered as SQS message attributes, subject to raw-delivery limits.
- Consumers lose the SNS JSON envelope fields unless those fields are included in the application payload.
- Changing this setting can break existing consumers that expect the SNS envelope.

Coordinate subscription changes with consumer deployments.

## Subscription Filter Policies

### Understanding Filter Policies

Subscription filter policies allow SNS to selectively deliver messages to individual subscribers.

A topic can distribute different event types to different consumers without requiring every consumer to process every message.

Example architecture:

```mermaid
flowchart TD
    A[Payment Service] --> B[SNS Payment Topic]
    B --> C[Successful Payment Filter]
    B --> D[Failed Payment Filter]
    B --> E[Refund Filter]
    C --> F[Payment Analytics Queue]
    D --> G[Failure Monitoring Queue]
    E --> H[Refund Processing Queue]
```

SNS supports two filter policy scopes:

| Scope | Description |
|---|---|
| `MessageAttributes` | Evaluates message attributes |
| `MessageBody` | Evaluates JSON properties in the message body |

### Configure an Attribute-Based Filter Policy

Create `payment-success-filter.json`:

```json
{
    "event_type": [
        "payment.completed"
    ]
}
```

Apply it:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://payment-success-filter.json \
    --region ap-south-1
```

The default filter policy scope is `MessageAttributes`.

The publisher must include the matching message attribute:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"evt-001","status":"completed"}' \
    --message-attributes '{
        "event_type": {
            "DataType": "String",
            "StringValue": "payment.completed"
        }
    }' \
    --region ap-south-1
```

### Configure Message Body Filtering

Use `MessageBody` when filtering should be based on JSON fields inside the message body.

Create `payment-body-filter.json`:

```json
{
    "event_type": [
        "payment.completed"
    ],
    "data": {
        "currency": [
            "INR"
        ]
    }
}
```

Apply the filter:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://payment-body-filter.json \
    --region ap-south-1
```

Set the filter policy scope:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicyScope \
    --attribute-value MessageBody \
    --region ap-south-1
```

The publisher must send a valid JSON message body matching the expected structure.

### Filter Policy Operators

SNS supports multiple filtering operators.

| Operator | Purpose | Example |
|---|---|---|
| Exact match | Matches a specific value | `"payment.completed"` |
| Anything-but | Excludes specified values | `{"anything-but": "failed"}` |
| Prefix | Matches values with a prefix | `{"prefix": "payment."}` |
| Numeric | Matches numeric ranges | `{"numeric": [">=", 1000]}` |
| Exists | Checks whether a field exists | `{"exists": true}` |
| Equals-ignore-case | Case-insensitive string matching | `{"equals-ignore-case": "INR"}` |

Example:

```json
{
    "priority": [
        {
            "numeric": [
                ">=",
                5
            ]
        }
    ],
    "environment": [
        {
            "anything-but": "development"
        }
    ]
}
```

### Remove a Filter Policy

Set the filter policy to an empty JSON object:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value '{}' \
    --region ap-south-1
```

Verify:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query "Attributes.FilterPolicy" \
    --output text \
    --region ap-south-1
```

### Filter Policy Operational Considerations

- Filter policies apply independently to each subscription.
- Filtering is not an access-control mechanism.
- A message that does not match a filter is not delivered to that subscription.
- Filter policy changes can take up to 15 minutes to fully take effect.
- Attribute-based filtering requires publishers to use consistent attribute names and data types.
- Message-body filtering requires valid JSON message bodies.
- Keep filter policies simple enough to maintain and test.

Do not introduce a filter policy without validating it against representative production event payloads.

## Dead-Letter Queues for Subscriptions

### Understanding Subscription Redrive Policies

SNS supports subscription-level dead-letter queues for supported delivery protocols.

A dead-letter queue captures messages that SNS cannot successfully deliver to a subscription after its delivery retry policy is exhausted.

This is different from an SQS consumer dead-letter queue:

| Dead-letter queue | Captures |
|---|---|
| SNS subscription DLQ | Messages SNS could not deliver to the subscription endpoint |
| SQS consumer DLQ | Messages delivered to SQS but not successfully processed by the consumer |

For an SNS-to-SQS integration, these are separate failure boundaries.

### Configure a Subscription DLQ

Create an SQS queue dedicated to failed SNS deliveries:

```bash
aws sqs create-queue \
    --queue-name payment-notification-dlq \
    --region ap-south-1
```

Retrieve its ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_QUEUE_URL" \
    --attribute-names QueueArn \
    --query "Attributes.QueueArn" \
    --output text \
    --region ap-south-1
```

Configure a redrive policy:

```json
{
    "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:payment-notification-dlq"
}
```

Apply it:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name RedrivePolicy \
    --attribute-value file://redrive-policy.json \
    --region ap-south-1
```

The DLQ must have a resource policy that permits SNS to send messages.

Example queue policy statement:

```json
{
    "Sid": "AllowSNSSubscriptionDLQ",
    "Effect": "Allow",
    "Principal": {
        "Service": "sns.amazonaws.com"
    },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:ap-south-1:123456789012:payment-notification-dlq",
    "Condition": {
        "ArnEquals": {
            "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    }
}
```

Operational considerations:

- Configure retention appropriate to the recovery window.
- Monitor messages in the DLQ.
- Define a controlled redrive procedure.
- Preserve the original event identifiers.
- Make replayed messages safe for idempotent processing.
- Ensure the DLQ policy and encryption configuration permit SNS delivery.

## Confirming Pending Subscriptions

### Understanding Subscription Confirmation

Some SNS protocols require the endpoint owner to confirm a subscription.

A pending subscription may appear as:

```text
PendingConfirmation
```

The subscription is not fully active until confirmation is completed.

For email subscriptions, the recipient follows the confirmation link sent by SNS.

For HTTP/S subscriptions, the endpoint processes the confirmation request and confirms the subscription.

### Confirm a Subscription

The `confirm-subscription` command accepts the topic ARN and confirmation token.

```bash
aws sns confirm-subscription \
    --topic-arn "$TOPIC_ARN" \
    --token "$TOKEN" \
    --region ap-south-1
```

To skip subscription confirmation where the API permits it, the caller can use `--authenticate-on-unsubscribe` as applicable to the subscription workflow. This option is not a general replacement for endpoint confirmation.

The confirmation token is sensitive and should not be written to application logs.

### Inspect Subscription Confirmation State

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query "Attributes.PendingConfirmation" \
    --output text \
    --region ap-south-1
```

A value of `false` indicates that the subscription is no longer pending confirmation.

## Unsubscribing from a Topic

### Remove a Subscription

Use `unsubscribe` to remove a subscription.

```bash
aws sns unsubscribe \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region ap-south-1
```

A subscription ARN is returned by subscription listing or creation operations.

Before removing a production subscription:

- Confirm the endpoint is no longer required.
- Check whether other systems depend on the subscription.
- Review the impact on downstream processing.
- Update infrastructure-as-code definitions.
- Preserve operational evidence where required.

### Remove a Pending Subscription

Pending subscriptions may not have a normal subscription ARN.

Depending on the subscription workflow, the subscription owner or endpoint may need to complete or cancel the confirmation process.

Do not assume that every pending subscription can be removed through the same `unsubscribe` workflow as a confirmed subscription.

## Boto3 Subscription Management

### Initialize the SNS Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=10,
)

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sns = session.client(
    "sns",
    config=config,
)
```

In production, prefer IAM roles and temporary credentials.

### List Subscriptions by Topic

```python
def list_topic_subscriptions(topic_arn: str) -> list[dict]:
    paginator = sns.get_paginator(
        "list_subscriptions_by_topic"
    )

    subscriptions = []

    for page in paginator.paginate(
        TopicArn=topic_arn
    ):
        subscriptions.extend(
            page.get("Subscriptions", [])
        )

    return subscriptions
```

Usage:

```python
subscriptions = list_topic_subscriptions(
    "arn:aws:sns:ap-south-1:123456789012:payment-events"
)

for subscription in subscriptions:
    print(
        subscription["Protocol"],
        subscription["Endpoint"],
        subscription["SubscriptionArn"],
    )
```

Use paginators for account inventories and topics with many subscriptions.

### Create a Subscription

```python
def subscribe_sqs_queue(
    topic_arn: str,
    queue_arn: str,
) -> str:
    response = sns.subscribe(
        TopicArn=topic_arn,
        Protocol="sqs",
        Endpoint=queue_arn,
        ReturnSubscriptionArn=True,
    )

    return response["SubscriptionArn"]
```

The `ReturnSubscriptionArn` option requests a subscription ARN even when confirmation is pending, where supported by the API.

The SQS queue policy must still permit SNS to deliver messages.

### Retrieve Subscription Attributes

```python
def get_subscription_attributes(
    subscription_arn: str,
) -> dict:
    response = sns.get_subscription_attributes(
        SubscriptionArn=subscription_arn
    )

    return response["Attributes"]
```

### Update Raw Message Delivery

```python
def set_raw_message_delivery(
    subscription_arn: str,
    enabled: bool,
) -> None:
    sns.set_subscription_attributes(
        SubscriptionArn=subscription_arn,
        AttributeName="RawMessageDelivery",
        AttributeValue=str(enabled).lower(),
    )
```

### Configure a Filter Policy

```python
import json


def set_subscription_filter_policy(
    subscription_arn: str,
    filter_policy: dict,
    scope: str = "MessageAttributes",
) -> None:
    if scope not in {"MessageAttributes", "MessageBody"}:
        raise ValueError("Unsupported filter policy scope.")

    sns.set_subscription_attributes(
        SubscriptionArn=subscription_arn,
        AttributeName="FilterPolicy",
        AttributeValue=json.dumps(filter_policy),
    )

    sns.set_subscription_attributes(
        SubscriptionArn=subscription_arn,
        AttributeName="FilterPolicyScope",
        AttributeValue=scope,
    )
```

Example:

```python
set_subscription_filter_policy(
    subscription_arn="arn:aws:sns:ap-south-1:123456789012:payment-events:11111111-1111-1111-1111-111111111111",
    filter_policy={
        "event_type": [
            "payment.completed"
        ]
    },
    scope="MessageAttributes",
)
```

Updating filter policy and scope involves separate API operations. Deploy these changes carefully and validate the resulting subscription attributes.

### Unsubscribe

```python
def unsubscribe(subscription_arn: str) -> None:
    sns.unsubscribe(
        SubscriptionArn=subscription_arn
    )
```

Treat unsubscribe operations as destructive changes and require appropriate authorization.

## Production Subscription Architecture

A common backend architecture uses SNS for fan-out and SQS for durable consumer processing.

```mermaid
flowchart TD
    A[FastAPI or Django Backend] --> B[SNS Topic]
    B --> C[SQS Payment Queue]
    B --> D[SQS Analytics Queue]
    B --> E[Lambda Notification Handler]
    C --> F[Celery or Worker Service]
    D --> G[Analytics Consumer]
    F --> H[PostgreSQL]
    G --> I[Data Warehouse]
```

The SNS topic distributes events, while SQS provides independent queues for consumers that need durable buffering and controlled processing.

This architecture provides:

- Independent consumer scaling.
- Isolation between downstream services.
- Retry handling at the queue-consumer boundary.
- Dead-letter queues for failed processing.
- Decoupled producer and consumer deployments.

For production deployments, define subscription attributes, queue policies, Lambda permissions, and DLQs as infrastructure code.

## Security Considerations

### Least-Privilege Subscription Management

Subscription administration should be separated from application publishing.

| Role | Typical permissions |
|---|---|
| Application publisher | `sns:Publish` |
| Subscription provisioning role | `sns:Subscribe` |
| Subscription configuration role | `sns:GetSubscriptionAttributes`, `sns:SetSubscriptionAttributes` |
| Subscription removal role | `sns:Unsubscribe` |
| Monitoring role | Required read-only SNS operations |

Restrict resource ARNs to the topics and subscriptions managed by each role.

### Secure HTTP/S Endpoints

For HTTP/S subscriptions:

- Use HTTPS.
- Validate SNS message signatures.
- Validate certificate chains and expected message structure.
- Handle subscription confirmation securely.
- Avoid trusting arbitrary callback requests.
- Implement idempotent processing.
- Restrict network access to the application endpoint where appropriate.

### Protect Subscription Configuration

Filter policies and redrive policies can change which consumers receive messages and where failed deliveries are stored.

Treat these settings as security- and reliability-sensitive configuration.

Use IAM permissions and infrastructure-as-code reviews to control changes.

## Troubleshooting

### Subscription Remains Pending

Possible causes:

- Email confirmation has not been completed.
- HTTP/S endpoint did not process the confirmation request.
- The endpoint is unreachable.
- The confirmation token expired.
- The endpoint rejected the confirmation request.

Recommended checks:

1. Inspect the subscription listing.
2. Check endpoint availability and logs.
3. Confirm that the endpoint handles SNS confirmation requests.
4. Verify the topic and Region.
5. Repeat the subscription workflow if the pending request is no longer usable.

### SQS Subscription Does Not Receive Messages

Investigate:

- Whether the subscription is confirmed.
- Whether the queue policy allows the correct topic ARN.
- Whether the message matches the subscription filter policy.
- Whether raw message delivery changed the expected payload format.
- Whether the queue is receiving messages but consumers are failing.
- Whether queue encryption permissions are correct.

Check the SQS queue directly:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible \
    --region ap-south-1
```

SNS delivery success does not prove that the SQS consumer has processed the message.

### Lambda Subscription Does Not Invoke the Function

Check the Lambda resource policy:

```bash
aws lambda get-policy \
    --function-name payment-processor \
    --region ap-south-1
```

Verify that the policy permits `sns.amazonaws.com` to invoke the function and that the source ARN matches the expected topic.

Also inspect Lambda invocation metrics, function errors, and SNS delivery metrics.

### Unexpected Messages Are Filtered Out

Inspect the filter policy:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query "Attributes.{FilterPolicy:FilterPolicy,Scope:FilterPolicyScope}" \
    --output json \
    --region ap-south-1
```

Validate:

- Attribute names and data types.
- JSON body structure when using `MessageBody`.
- Filter policy scope.
- Filter policy syntax.
- Whether a recent policy update has propagated.

### Unsubscribe Fails

Possible causes:

- Incorrect subscription ARN.
- Subscription already removed.
- Insufficient IAM permissions.
- Subscription belongs to another account.
- Confirmation or ownership restrictions.

Retrieve the current subscription inventory before retrying destructive operations.

## Production Validation Checklist

| Area | Validation |
|---|---|
| Subscription state | Confirm subscription is active |
| Endpoint | Verify protocol and endpoint ARN or URL |
| Queue integration | Validate queue resource policy |
| Lambda integration | Validate Lambda resource permission |
| Raw delivery | Confirm consumer payload expectations |
| Filtering | Test representative matching and non-matching events |
| Dead-letter queue | Verify DLQ policy, retention, and monitoring |
| Security | Apply least-privilege subscription permissions |
| Monitoring | Track delivery failures and consumer processing failures |
| Change management | Manage subscription configuration through infrastructure as code |

## Key Takeaways

- SNS subscriptions connect topics to consumer endpoints; verify confirmation state rather than assuming that subscription creation means the endpoint is active.
- Use `list-subscriptions-by-topic`, `get-subscription-attributes`, and `set-subscription-attributes` to inspect and manage individual subscriptions.
- Raw message delivery and filter policies change the consumer's message contract and should be coordinated with application deployments.
- SNS subscription DLQs capture delivery failures, while SQS consumer DLQs capture downstream processing failures; manage these as separate failure boundaries.
- Secure subscriptions with least-privilege IAM, endpoint validation, queue policies, Lambda permissions, and infrastructure-as-code controls.