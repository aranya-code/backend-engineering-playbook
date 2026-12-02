# 09- SQS Subscription Delivery Failures

## Overview

Amazon Simple Notification Service (SNS) integrates with Amazon Simple Queue Service (SQS) through subscriptions. This pattern allows SNS to distribute messages to one or more durable queues, where independent consumers process them asynchronously.

SNS-to-SQS integration is widely used in event-driven backend architectures for:

- Decoupling microservices.
- Distributing business events to independent consumers.
- Buffering traffic spikes.
- Implementing asynchronous processing.
- Building retryable background workflows.
- Supporting independent consumer scaling.
- Integrating services across AWS accounts.

SQS subscription delivery failures occur when SNS cannot successfully deliver a notification to the subscribed queue.

The most common causes include:

- Missing or incorrect SQS queue resource policies.
- Incorrect SNS topic ARN restrictions.
- Cross-account authorization failures.
- KMS encryption permission problems.
- Incorrect queue or topic configuration.
- Subscription filter policies excluding messages.
- Queue deletion or replacement.
- Invalid delivery configuration.

A successful SNS `Publish` operation does not guarantee that the message reached the SQS queue. SNS accepts the publication independently of downstream subscription delivery.

Troubleshooting requires distinguishing between SNS delivery failures and SQS consumer-processing failures. These are separate stages with different retry mechanisms and dead-letter queues.

## SNS-to-SQS Architecture

SNS uses the SQS `SendMessage` API to deliver notifications to subscribed queues.

The receiving queue must have a resource-based policy allowing the SNS service principal to send messages.

```mermaid
flowchart TD
    A[Backend Publisher] --> B[SNS Topic]
    B --> C{Subscription Filter}
    C -->|Matches| D[SNS Delivery]
    C -->|Does Not Match| E[Filtered Out]
    D --> F[SQS Queue Resource Policy]
    F --> G{SendMessage Authorized?}
    G -->|Yes| H[SQS Queue]
    G -->|No| I[Delivery Failure]
    H --> J[Consumer]
    J --> K{Processing Result}
    K -->|Success| L[Delete Message]
    K -->|Failure| M[Retry After Visibility Timeout]
    M --> J
```

The delivery lifecycle is:

1. A publisher sends a message to an SNS topic.
2. SNS evaluates the subscription filter policy.
3. SNS attempts to send the notification to the subscribed SQS queue.
4. SQS evaluates the queue resource policy and encryption permissions.
5. If authorized, SQS accepts the message.
6. An SQS consumer retrieves the message.
7. The consumer processes the event and deletes the message after successful processing.

SNS delivery success means SQS accepted the message. It does not mean that a consumer retrieved or processed it.

## Understand the Two Failure Boundaries

SNS-to-SQS integrations have two independent delivery and processing boundaries.

| Boundary | Responsibility | Failure mechanism |
|---|---|---|
| SNS to SQS | Deliver notification to the queue | SNS delivery retries and subscription DLQ |
| SQS to consumer | Process and acknowledge the message | Visibility timeout, redelivery, and SQS consumer DLQ |

This distinction is essential during incident investigation.

For example:

- If SNS cannot send a message to SQS because of `AccessDenied`, investigate the queue policy.
- If SNS successfully delivers the message but the consumer repeatedly fails, investigate the consumer, visibility timeout, and SQS redrive policy.

Configuring an SQS consumer DLQ does not solve SNS-to-SQS delivery failures.

Similarly, an SNS subscription DLQ does not capture messages that were successfully delivered to SQS but later failed during consumer processing.

## Verify the SNS Subscription

Start by confirming that the expected SQS subscription exists.

List subscriptions for the topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

A valid SQS subscription should contain:

```text
Protocol: sqs
Endpoint: arn:aws:sqs:ap-south-1:123456789012:orders-processing
```

Inspect the subscription attributes:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Review these attributes:

| Attribute | Purpose |
|---|---|
| `Protocol` | Identifies the destination protocol |
| `Endpoint` | SQS queue ARN |
| `PendingConfirmation` | Indicates whether confirmation is pending |
| `FilterPolicy` | Defines which messages are delivered |
| `FilterPolicyScope` | Determines whether filtering uses message attributes or message body |
| `RawMessageDelivery` | Controls whether SNS removes its notification envelope |
| `RedrivePolicy` | Configures the subscription delivery DLQ |

Verify that:

- The protocol is `sqs`.
- The endpoint ARN references the intended queue.
- The topic and queue belong to the expected accounts and regions.
- The subscription is not pending confirmation.
- The filter policy matches the intended event contract.
- The subscription DLQ is configured if required.

A subscription pointing to a deleted or replaced queue can remain an operational problem even when the SNS topic itself is healthy.

## Inspect the SQS Queue Policy

The most common SNS-to-SQS delivery failure is an incorrect SQS queue resource policy.

SNS needs permission to call:

```text
sqs:SendMessage
```

on the destination queue.

The permission must be granted through the SQS queue policy.

### Why the queue policy is required

SNS is an AWS service acting as the message sender. The destination queue must explicitly authorize that service principal.

The queue policy should:

- Allow `sns.amazonaws.com`.
- Permit `sqs:SendMessage`.
- Restrict access to the intended SNS topic ARN.
- Target the correct queue ARN.

### Retrieve the queue policy

First, obtain the queue URL:

```bash
aws sqs get-queue-url \
    --queue-name orders-processing \
    --region ap-south-1
```

Then inspect its attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names Policy \
    --region ap-south-1
```

The `Policy` attribute contains the queue's resource-based policy.

### Correct queue policy

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSToSendMessages",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        }
      }
    }
  ]
}
```

The `aws:SourceArn` condition restricts delivery to the specified SNS topic.

Without this restriction, the queue may authorize messages from unintended SNS topics.

### Apply the queue policy

Save the policy as `queue-policy.json`.

```bash
aws sqs set-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attributes file://queue-policy.json \
    --region ap-south-1
```

Verify the updated policy:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names Policy \
    --region ap-south-1
```

Do not replace an existing queue policy without reviewing it. The queue may already have permissions for other producers, consumers, or AWS services.

Merge the SNS permission into the existing policy instead of unintentionally removing unrelated statements.

## Cross-Account SNS-to-SQS Delivery

Cross-account delivery requires explicit authorization on the destination queue.

Consider:

- Account A owns the SNS topic.
- Account B owns the SQS queue.

```mermaid
flowchart LR
    subgraph AccountA["AWS Account A"]
        P[Publisher]
        T[SNS Topic]
        P --> T
    end

    subgraph AccountB["AWS Account B"]
        QP[SQS Queue Policy]
        Q[SQS Queue]
        C[Consumer]
        QP --> Q
        Q --> C
    end

    T -->|SendMessage| QP
```

The SQS queue policy in Account B must allow SNS to send messages from the topic in Account A.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountSNS",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders-processing",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:111111111111:orders-events"
        }
      }
    }
  ]
}
```

The SNS subscription must reference the queue ARN in Account B.

The identity creating the subscription must have the required SNS permissions and satisfy the applicable cross-account authorization requirements.

For cross-account integrations, verify:

- SNS topic account ID.
- SQS queue account ID.
- AWS region.
- Queue resource policy.
- Topic policy, where applicable.
- KMS key policy if the queue is encrypted with a customer-managed key.
- Subscription endpoint ARN.

Do not assume that successfully creating a subscription proves that the destination queue can accept messages.

## KMS Encryption Permission Failures

SQS queues can use server-side encryption.

For customer-managed KMS keys, SNS delivery can fail if the key policy or IAM permissions do not authorize the required encryption operations.

This is particularly important when:

- The queue uses a customer-managed KMS key.
- The SNS topic and queue belong to different accounts.
- The KMS key belongs to another account.
- The key policy was recently restricted.
- The queue was migrated to a different encryption key.

### Inspect queue encryption settings

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names KmsMasterKeyId KmsDataKeyReusePeriodSeconds SqsManagedSseEnabled \
    --region ap-south-1
```

Inspect the customer-managed key:

```bash
aws kms describe-key \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Review:

- Key state.
- Key policy.
- Key account and region.
- Grants.
- Relevant IAM permissions.
- Cross-account key authorization.

### SNS permissions for encrypted SQS queues

For an SNS topic to deliver to an SQS queue encrypted with a customer-managed KMS key, the KMS key policy must permit the SNS service to use the key.

A representative key policy statement is:

```json
{
  "Sid": "AllowSNSForSQSDelivery",
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  }
}
```

This statement is an illustrative policy component. Integrate it into the existing key policy and validate the exact authorization requirements for the queue's encryption configuration.

Do not replace an existing KMS key policy with a minimal example. Doing so can remove administrative access or permissions required by other workloads.

### Important encryption considerations

| Encryption configuration | Operational consideration |
|---|---|
| SQS-managed SSE | AWS manages the encryption key |
| Customer-managed KMS key | Key policy and permissions must authorize required operations |
| Cross-account KMS key | Both resource ownership and cross-account authorization must be correct |
| Disabled or pending-deletion key | Delivery or subsequent queue operations may fail |
| Incorrect key ARN | Queue configuration may reference an unintended key |

Encryption permissions for SNS-to-SQS delivery are separate from permissions used by consumers to decrypt or retrieve messages.

For cross-account consumers, verify the permissions required by the consumer's identity and the applicable KMS key policy.

## Region and ARN Mismatches

SNS topics and SQS queues are regional resources.

An integration configured with an incorrect region or ARN can fail even when both resources exist.

Example topic ARN:

```text
arn:aws:sns:ap-south-1:123456789012:orders-events
```

Example queue ARN:

```text
arn:aws:sqs:ap-south-1:123456789012:orders-processing
```

Verify both resources:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names All \
    --region ap-south-1
```

Check:

- AWS partition.
- Region.
- Account ID.
- Resource name.
- Queue ARN.
- Topic ARN.

Do not derive queue ARNs from queue names when the actual ARN is available from AWS.

For cross-region designs, use an explicitly supported architecture rather than assuming that a normal SNS-to-SQS subscription can connect arbitrary regional resources.

## SNS Message Filtering Problems

SNS evaluates a subscription's filter policy before delivering a notification to SQS.

A message can be successfully published to the topic and delivered to other subscribers while being excluded from one SQS subscription.

### Inspect the filter policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Example policy:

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

When `FilterPolicyScope` is `MessageAttributes`, the publisher must provide matching message attributes.

Example:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --message '{"event_id":"evt-1001","order_id":"ord-9001"}' \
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
    --region ap-south-1
```

When the scope is `MessageBody`, SNS evaluates properties in the JSON message body instead.

Common filtering problems include:

- Missing message attributes.
- Incorrect attribute names.
- Incorrect data types.
- Case-sensitive value mismatches.
- Incorrect filter scope.
- Invalid JSON when filtering the message body.
- Incorrect nested property structure.

Multiple properties in a filter policy are evaluated using AND semantics, while alternative values for a property use OR semantics.

Filter policy changes are eventually consistent. Do not assume that a newly updated policy takes effect immediately.

### Distinguish filtering from delivery failure

Filtered notifications are not delivery failures.

They are excluded before SNS attempts delivery to the queue.

Monitor:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsFailed`

Metric availability and dimensions depend on the subscription and service configuration. Verify actual emitted metrics before creating alarms.

## Raw Message Delivery and Payload Structure

By default, SNS wraps the published message in a notification envelope before sending it to SQS.

Example:

```json
{
  "Type": "Notification",
  "MessageId": "11111111-2222-3333-4444-555555555555",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
  "Subject": "Order created",
  "Message": "{\"event_id\":\"evt-1001\",\"order_id\":\"ord-9001\"}",
  "Timestamp": "2026-11-23T10:30:00.000Z",
  "MessageAttributes": {}
}
```

The original application message is inside the `Message` field.

When raw message delivery is enabled, SNS removes the notification envelope and sends the original message directly to SQS.

### Inspect raw delivery configuration

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Enable raw message delivery:

```bash
aws sns set-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --attribute-name RawMessageDelivery \
    --attribute-value true \
    --region ap-south-1
```

### Delivery format comparison

| Configuration | SQS message body | Consumer responsibility |
|---|---|---|
| Raw delivery disabled | SNS notification envelope | Extract and parse the `Message` property |
| Raw delivery enabled | Original published message | Parse the application payload directly |

Raw message delivery also affects how message attributes are propagated.

For SQS subscriptions, SNS supports up to 10 message attributes when raw message delivery is enabled. Messages exceeding this limit are treated as client-side delivery errors.

Changing raw delivery configuration can break consumers that depend on the existing envelope structure.

Treat this setting as part of the event contract and deploy consumer changes accordingly.

## Verify SQS Queue Availability

An SNS subscription may point to a queue that has been deleted, recreated, or replaced.

Inspect the queue:

```bash
aws sqs get-queue-url \
    --queue-name orders-processing \
    --region ap-south-1
```

Inspect all relevant queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names All \
    --region ap-south-1
```

Review:

- Queue ARN.
- Queue type.
- Queue policy.
- Encryption configuration.
- Visibility timeout.
- Message retention period.
- Redrive policy.
- FIFO configuration, if applicable.

### Queue deletion and recreation

Deleting and recreating a queue with the same name does not guarantee that every integration reference remains valid.

A recreated queue can have:

- A different queue ARN.
- Different permissions.
- Different encryption configuration.
- Different redrive settings.
- Different consumer configuration.

SNS subscriptions reference queue ARNs, not merely queue names.

After recreating a queue, update the subscription endpoint and resource policy as necessary.

## FIFO Topic and Queue Compatibility

SNS and SQS both support FIFO messaging.

A FIFO SNS topic must deliver to a compatible FIFO SQS queue.

Typical naming conventions include:

```text
orders-events.fifo
orders-processing.fifo
```

A FIFO subscription must satisfy the applicable FIFO topic and queue compatibility requirements.

Inspect the queue type:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing.fifo \
    --attribute-names FifoQueue ContentBasedDeduplication \
    --region ap-south-1
```

Common FIFO integration mistakes include:

- Connecting a FIFO topic to an incompatible queue.
- Using an incorrect queue ARN.
- Assuming standard queue semantics.
- Ignoring message group ordering.
- Misunderstanding deduplication behavior.

FIFO ordering and deduplication are scoped by the relevant message group and deduplication configuration. They do not eliminate the need for idempotent consumers.

For standard SNS topics and standard SQS queues, ordering is not guaranteed.

## SQS Consumer Failures Are Not SNS Delivery Failures

A frequent operational mistake is investigating SNS when the message is already available in SQS.

Once SNS successfully delivers the message, the SQS consumer is responsible for retrieval, processing, and deletion.

### Inspect queue message counts

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
    --region ap-south-1
```

Important attributes:

| Attribute | Meaning |
|---|---|
| `ApproximateNumberOfMessages` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting because of delay configuration |

If the queue contains messages but consumers are not processing them, investigate:

- Consumer deployment health.
- IAM permissions.
- Polling configuration.
- Visibility timeout.
- Long polling.
- Worker concurrency.
- Database availability.
- Message parsing.
- Application exceptions.

### Visibility timeout

When a consumer receives an SQS message, the message becomes temporarily invisible to other consumers.

If the consumer does not delete the message before the visibility timeout expires, SQS makes it available again.

A visibility timeout that is too short can cause duplicate processing while the original worker is still active.

A visibility timeout that is too long delays recovery after a worker crash.

Set the timeout based on the expected processing duration and retry strategy.

For Lambda functions using SQS event source mappings, the queue visibility timeout should be configured in relation to the function timeout and batching behavior. Follow the Lambda event source mapping requirements rather than applying an arbitrary value.

### Inspect consumer failures

Monitor:

- Approximate age of oldest message.
- Visible message count.
- Not-visible message count.
- DLQ message count.
- Consumer error rate.
- Processing duration.
- Receive count.
- Database and downstream dependency failures.

A growing queue depth with healthy SNS delivery metrics usually indicates a consumer-capacity or processing problem.

## Configure an SNS Subscription Delivery DLQ

SNS supports a subscription-level dead-letter queue for notifications that cannot be delivered to the subscribed endpoint.

For an SQS subscription, this queue captures failed SNS delivery attempts after the applicable delivery policy is exhausted.

The subscription DLQ is separate from the destination queue.

```mermaid
flowchart TD
    A[SNS Topic] --> B[SQS Subscription]
    B --> C{Destination Queue Accepts Message?}
    C -->|Yes| D[Destination SQS Queue]
    C -->|No| E[SNS Delivery Retries]
    E --> F{Retries Exhausted?}
    F -->|No| B
    F -->|Yes| G[SNS Subscription DLQ]
    D --> H[SQS Consumer]
    H --> I{Processing Successful?}
    I -->|Yes| J[Delete Message]
    I -->|No| K[Consumer Retry]
    K --> L{Receive Count Exceeded?}
    L -->|No| H
    L -->|Yes| M[SQS Consumer DLQ]
```

### Create the subscription DLQ

```bash
aws sqs create-queue \
    --queue-name orders-sns-delivery-dlq \
    --attributes '{
      "MessageRetentionPeriod": "1209600",
      "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

Retrieve the queue URL and ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-sns-delivery-dlq \
    --attribute-names QueueArn \
    --region ap-south-1
```

Configure the DLQ resource policy to allow SNS to send messages from the intended topic:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSDeliveryFailureMessages",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-sns-delivery-dlq",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        }
      }
    }
  ]
}
```

Configure the subscription redrive policy:

```bash
aws sns set-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --attribute-name RedrivePolicy \
    --attribute-value '{"deadLetterTargetArn":"arn:aws:sqs:ap-south-1:123456789012:orders-sns-delivery-dlq"}' \
    --region ap-south-1
```

Verify:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

### Subscription DLQ versus consumer DLQ

| Property | SNS subscription DLQ | SQS consumer DLQ |
|---|---|---|
| Managed by | SNS subscription configuration | SQS redrive policy |
| Captures | Failed SNS-to-SQS delivery | Messages repeatedly received but not successfully processed |
| Failure boundary | SNS delivery | Consumer processing |
| Configuration | SNS subscription `RedrivePolicy` | Source queue `RedrivePolicy` |
| Typical cause | Queue policy or KMS permission failure | Application exception or processing timeout |

Both DLQs can be useful in the same architecture.

Monitor them independently and establish separate recovery procedures.

## Configure an SQS Consumer DLQ

The consumer DLQ handles messages that were successfully delivered to the primary queue but repeatedly failed during processing.

Example:

```bash
aws sqs create-queue \
    --queue-name orders-consumer-dlq \
    --attributes '{
      "MessageRetentionPeriod": "1209600",
      "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

Configure the source queue redrive policy:

```bash
aws sqs set-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --attributes '{
      "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-consumer-dlq\",\"maxReceiveCount\":\"5\"}"
    }' \
    --region ap-south-1
```

The `maxReceiveCount` value determines how many receives are allowed before SQS moves the message to the DLQ.

Choose it based on the expected failure characteristics and processing strategy.

A transient database outage may justify retries, while a permanently invalid message should be isolated quickly.

## Python Boto3: Publish and Verify Delivery

The publisher should treat SNS publication and downstream delivery as separate operational outcomes.

Example publisher:

```python
import json
import logging
from typing import Any

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sns = boto3.client("sns", region_name="ap-south-1")

TOPIC_ARN = "arn:aws:sns:ap-south-1:123456789012:orders-events"


def publish_order_event(event: dict[str, Any]) -> str:
    try:
        response = sns.publish(
            TopicArn=TOPIC_ARN,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": event["event_type"],
                },
                "environment": {
                    "DataType": "String",
                    "StringValue": "production",
                },
            },
        )

        message_id = response["MessageId"]

        logger.info(
            "SNS accepted order event",
            extra={"message_id": message_id},
        )

        return message_id

    except (ClientError, BotoCoreError):
        logger.exception("Failed to publish order event")
        raise
```

This code confirms that SNS accepted the publication. It does not confirm delivery to every subscribed queue.

Use SNS delivery status logging, CloudWatch metrics, and destination queue monitoring to verify downstream delivery.

### Read messages from SQS

```python
import json
import logging

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders-processing"
)


def poll_orders() -> None:
    try:
        response = sqs.receive_message(
            QueueUrl=QUEUE_URL,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20,
            VisibilityTimeout=60,
            AttributeNames=["All"],
            MessageAttributeNames=["All"],
        )

    except (ClientError, BotoCoreError):
        logger.exception("Failed to receive SQS messages")
        raise

    for message in response.get("Messages", []):
        receipt_handle = message["ReceiptHandle"]

        try:
            body = json.loads(message["Body"])

            if "Message" in body:
                event = json.loads(body["Message"])
            else:
                event = body

            process_order_event(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=receipt_handle,
            )

        except Exception:
            logger.exception(
                "Failed to process SQS message",
                extra={"message_id": message.get("MessageId")},
            )
```

The example illustrates the difference between SNS-wrapped and raw message payloads.

A production consumer should additionally implement:

- Idempotency.
- Schema validation.
- Controlled concurrency.
- Visibility timeout extension for long-running work.
- Structured failure classification.
- Metrics and tracing.
- A tested DLQ recovery procedure.

Do not delete messages before successful processing. If the worker crashes after deletion, the message cannot be redelivered by SQS.

For production workers, use bounded polling loops, graceful shutdown, and explicit handling for transient versus permanent errors.

## Terraform: Complete SNS-to-SQS Integration

Infrastructure as code should manage the topic, queue, queue policy, subscription, and failure handling together.

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events"
}

resource "aws_sqs_queue" "orders" {
  name                      = "orders-processing"
  message_retention_seconds = 1209600
  visibility_timeout_seconds = 120

  sqs_managed_sse_enabled = true
}

data "aws_iam_policy_document" "allow_sns" {
  statement {
    sid    = "AllowSNSToSendMessages"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.orders.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"

      values = [
        aws_sns_topic.orders.arn
      ]
    }
  }
}

resource "aws_sqs_queue_policy" "orders" {
  queue_url = aws_sqs_queue.orders.id
  policy    = data.aws_iam_policy_document.allow_sns.json
}

resource "aws_sns_topic_subscription" "orders" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders.arn

  raw_message_delivery = false

  depends_on = [
    aws_sqs_queue_policy.orders
  ]
}

resource "aws_sqs_queue" "sns_delivery_dlq" {
  name                      = "orders-sns-delivery-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

data "aws_iam_policy_document" "sns_delivery_dlq" {
  statement {
    sid    = "AllowSNSDeliveryFailures"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.sns_delivery_dlq.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"

      values = [
        aws_sns_topic.orders.arn
      ]
    }
  }
}

resource "aws_sqs_queue_policy" "sns_delivery_dlq" {
  queue_url = aws_sqs_queue.sns_delivery_dlq.id
  policy    = data.aws_iam_policy_document.sns_delivery_dlq.json
}

resource "aws_sns_topic_subscription" "orders_with_dlq" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders.arn

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_delivery_dlq.arn
  })

  depends_on = [
    aws_sqs_queue_policy.orders,
    aws_sqs_queue_policy.sns_delivery_dlq
  ]
}
```

The example demonstrates the individual resources, but it intentionally does not create two subscriptions for the same queue and topic in a real deployment.

Use a single `aws_sns_topic_subscription` resource and combine its `redrive_policy` and other configuration into that resource.

The final subscription should be structured as:

```hcl
resource "aws_sns_topic_subscription" "orders" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders.arn

  raw_message_delivery = false

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_delivery_dlq.arn
  })

  depends_on = [
    aws_sqs_queue_policy.orders,
    aws_sqs_queue_policy.sns_delivery_dlq
  ]
}
```

Production deployment considerations:

- Keep one subscription resource for the intended topic and queue pair.
- Apply the queue policy before creating the subscription.
- Restrict the queue policy to the intended topic ARN.
- Configure a separate consumer DLQ if consumer processing failures must be isolated.
- Add monitoring for both DLQs.
- Validate KMS permissions when using customer-managed encryption.
- Avoid destructive queue replacement without migrating subscriptions and consumers.
- Review Terraform plans before applying policy changes.

## Monitoring and Observability

Monitor SNS delivery and SQS queue health independently.

### SNS metrics

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Messages accepted by the SNS topic |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered |
| `NumberOfNotificationsFailed` | Failed delivery attempts |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by subscription filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to the subscription DLQ |
| `NumberOfNotificationsFailedToRedriveToDlq` | Failed attempts to move notifications to the DLQ |

Metric availability and dimensions vary by configuration. Verify the actual metrics emitted for the topic and subscription.

### SQS metrics

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `ApproximateAgeOfOldestMessage` | Age of the oldest message |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |
| `NumberOfEmptyReceives` | Receive requests that returned no messages |

SQS queue metrics are generally approximate. Interpret them as operational indicators rather than exact transactional counts.

### Recommended alarms

Create alarms for:

- SNS delivery failures.
- SNS subscription DLQ message count.
- Failed delivery DLQ redrive attempts.
- SQS visible message count.
- SQS oldest message age.
- SQS consumer DLQ depth.
- Sustained growth in not-visible messages.
- Consumer error rate.
- Processing latency.

An increasing `ApproximateNumberOfMessagesNotVisible` value can indicate slow consumers, stuck workers, or insufficient processing capacity.

A growing oldest-message age is often a stronger indicator of business-processing delay than queue depth alone.

### Structured logging

Use consistent event identifiers across publisher and consumer logs.

Example:

```json
{
  "timestamp": "2026-11-23T10:30:00Z",
  "service": "orders-worker",
  "event": "sqs_message_processed",
  "queue": "orders-processing",
  "sns_message_id": "11111111-2222-3333-4444-555555555555",
  "event_id": "evt-1001",
  "status": "success",
  "duration_ms": 85
}
```

Avoid logging full message bodies when they may contain customer data, credentials, or sensitive business information.

## Reliability, Scaling, and Cost Considerations

### Consumer scaling

SNS can deliver messages faster than a consumer can process them.

SQS provides buffering, but it does not automatically guarantee that consumer capacity is sufficient.

Scale consumers using:

- Queue depth.
- Approximate age of oldest message.
- Processing duration.
- Worker concurrency.
- Downstream database capacity.

For Lambda consumers, use an SQS event source mapping and configure concurrency and batch size according to downstream capacity.

For containerized consumers, scale ECS or Kubernetes workers based on queue metrics.

Avoid scaling solely on visible message count. A queue with a small number of very old messages may require more urgent intervention than a queue with a large but rapidly draining backlog.

### High availability

For critical workloads:

- Use managed SNS and SQS services rather than maintaining custom message brokers unnecessarily.
- Deploy consumers across multiple Availability Zones where applicable.
- Avoid single-instance consumer architectures.
- Monitor queue and consumer health independently.
- Keep failure queues available during primary queue incidents.
- Test recovery procedures.
- Use explicit regional recovery strategies for disaster recovery requirements.

SNS and SQS provide regional managed-service resilience, but a regional outage still requires an application-level recovery plan if cross-region continuity is required.

### Cost considerations

SNS-to-SQS integrations incur costs associated with:

- SNS publishing and delivery requests.
- SQS API requests.
- Message retention.
- Consumer polling.
- Data transfer where applicable.
- CloudWatch metrics, logs, and alarms.
- KMS operations for customer-managed encryption.

Long polling reduces unnecessary empty receives and can lower SQS request costs.

Use `WaitTimeSeconds` values appropriate for the consumer model, with a maximum long-polling wait of 20 seconds.

Batch receive and delete operations where appropriate to reduce API request volume.

Do not increase message retention indefinitely as a substitute for fixing consumer failures. Longer retention increases the time messages remain stored and can increase operational recovery complexity.

## Production Troubleshooting Runbook

Follow this sequence when SNS messages are not appearing in the destination SQS queue.

| Step | Check | Expected result | If unsuccessful |
|---|---|---|---|
| 1 | SNS topic | Correct topic exists | Verify account and region |
| 2 | Subscription | SQS subscription exists | Recreate or correct subscription |
| 3 | Subscription endpoint | Correct queue ARN | Update the endpoint |
| 4 | Queue existence | Queue is available | Restore or recreate the queue and subscription |
| 5 | Queue policy | Allows SNS `SendMessage` | Correct resource policy |
| 6 | Source ARN condition | Matches the intended topic | Correct the condition |
| 7 | KMS configuration | SNS delivery is authorized | Fix key policy and permissions |
| 8 | Filter policy | Event matches the subscription | Correct attributes, scope, or filter |
| 9 | Raw delivery | Consumer expects the configured payload format | Align producer and consumer contracts |
| 10 | SNS delivery metrics | Successful delivery is increasing | Inspect delivery status and authorization |
| 11 | Subscription DLQ | No unexpected failed messages | Investigate delivery failures |
| 12 | Destination queue metrics | Messages are arriving | Investigate consumers if messages are not processed |

### End-to-end test

Publish a controlled message:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --message '{"event_id":"evt-test-001","event_type":"order.created","order_id":"ord-test-001"}' \
    --region ap-south-1
```

Inspect the destination queue:

```bash
aws sqs receive-message \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --message-attribute-names All \
    --attribute-names All \
    --region ap-south-1
```

Verify:

1. SNS accepted the publication.
2. The subscription exists and targets the correct queue.
3. The filter policy allows the event.
4. SNS successfully delivered the notification.
5. SQS accepted the message.
6. The consumer retrieved the message.
7. The consumer processed it successfully.
8. The consumer deleted the message.

A successful publish response alone is not evidence that the message reached SQS.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Missing SQS queue policy | SNS cannot call `sqs:SendMessage` | Add a resource policy allowing SNS |
| Using an unrestricted service principal | Unintended topics may send messages | Restrict with `aws:SourceArn` |
| Granting permissions to the consumer role only | Does not authorize SNS delivery | Configure the destination queue policy |
| Confusing subscription DLQ with consumer DLQ | Failure messages are routed to the wrong recovery mechanism | Configure and monitor both independently |
| Ignoring KMS permissions | Encrypted queue delivery can fail | Validate key policy and required permissions |
| Using the wrong queue ARN | SNS targets an incorrect or obsolete destination | Verify the actual queue ARN |
| Assuming successful publish means successful delivery | SNS publication and subscriber delivery are separate | Monitor delivery status and queue metrics |
| Ignoring filter policies | Messages can be excluded before delivery | Validate filter scope and event attributes |
| Changing raw delivery without updating consumers | Payload parsing breaks | Treat delivery format as a versioned contract |
| Deleting and recreating a queue without updating SNS | Subscription may reference an obsolete queue ARN | Reconcile queue and subscription resources |
| Setting visibility timeout too low | Messages can be processed concurrently more than once | Size timeout around processing duration |
| Deleting messages before processing completes | Failed work is permanently lost | Delete only after successful processing |
| Ignoring consumer idempotency | Redelivery can repeat business operations | Use stable event IDs and deduplication |
| Increasing retention without fixing consumers | Backlogs accumulate and recovery becomes harder | Fix processing capacity and failure causes |
| Replaying DLQ messages without inspection | Persistent failures can recur | Correct the root cause and replay in controlled batches |

## Key Takeaways

- SNS-to-SQS delivery requires an SQS resource policy that allows `sns.amazonaws.com` to call `sqs:SendMessage`, preferably restricted by the intended topic ARN.
- Customer-managed KMS encryption introduces additional authorization requirements that must be validated independently of the queue policy.
- SNS subscription delivery failures and SQS consumer-processing failures are separate boundaries with different retry and dead-letter mechanisms.
- Filter policies, queue ARNs, cross-account configuration, and raw message delivery settings must align with the event contract.
- Monitor SNS delivery metrics, subscription DLQs, SQS queue age, consumer DLQs, and processing failures independently to support reliable recovery.