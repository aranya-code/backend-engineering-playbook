# 09- Validation and Resource Cleanup

## Overview

Validation and resource cleanup are essential parts of an Amazon SNS hands-on implementation. A successful deployment does not necessarily mean the messaging architecture is configured correctly. Topics may exist while subscriptions are unconfirmed, SQS queues may reject SNS deliveries, filter policies may exclude valid events, and dead-letter queues may contain messages that were never processed.

A reliable validation process verifies the complete messaging workflow, including:

- SNS topic configuration and access policies.
- Subscription status and delivery configuration.
- SNS-to-SQS permissions and message delivery.
- Message filtering and event attributes.
- Consumer processing and idempotency.
- Dead-letter queue behavior.
- Encryption and security configuration.
- Monitoring and operational visibility.

Cleanup is equally important. SNS, SQS, KMS, CloudWatch, and related resources can continue generating charges after a lab is complete. Resources should be removed in dependency order without deleting unrelated infrastructure or audit data.

This document provides a repeatable validation and cleanup procedure for the SNS and SQS fan-out implementation.

## Validation Scope and Architecture

The validation process assumes a fan-out architecture in which an SNS topic distributes application events to multiple SQS queues. Each queue represents an independent consumer, and each consumer can process messages without blocking the others.

Example architecture:

```mermaid
flowchart TD
    A[Backend Application] --> B[SNS Topic: order-events]

    B --> C[SQS: inventory-queue]
    B --> D[SQS: notification-queue]
    B --> E[SQS: analytics-queue]

    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]

    C --> I[Inventory DLQ]
    D --> J[Notification DLQ]
    E --> K[Analytics DLQ]
```

The lab should validate these components independently and as an integrated system.

| Component | Validation target |
|---|---|
| SNS topic | Existence, type, encryption, access policy |
| SQS queues | Existence, attributes, retention, visibility timeout |
| SNS subscriptions | Endpoint, protocol, confirmation status |
| Queue policies | SNS publishing permission scoped to the expected topic |
| Filter policies | Correct event routing |
| Publisher | Successful message publication |
| Consumers | Correct message processing and deletion |
| Idempotency | Duplicate deliveries do not duplicate business operations |
| DLQs | Failed messages are retained and inspectable |
| Monitoring | Delivery and processing failures are observable |

## Pre-Validation Checklist

Before running validation commands, confirm that the AWS CLI is configured for the intended account and Region.

```bash
aws sts get-caller-identity

aws configure get region
```

Set the lab environment variables:

```bash
export AWS_REGION="ap-south-1"

export TOPIC_NAME="order-events"

export INVENTORY_QUEUE="inventory-queue"
export NOTIFICATION_QUEUE="notification-queue"
export ANALYTICS_QUEUE="analytics-queue"

export INVENTORY_DLQ="inventory-dlq"
export NOTIFICATION_DLQ="notification-dlq"
export ANALYTICS_DLQ="analytics-dlq"
```

Retrieve the AWS account ID:

```bash
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity \
    --query Account \
    --output text)"
```

Retrieve the SNS topic ARN:

```bash
export TOPIC_ARN="$(aws sns list-topics \
    --query "Topics[?ends_with(TopicArn, ':${TOPIC_NAME}')].TopicArn | [0]" \
    --output text)"
```

Verify the topic ARN:

```bash
echo "$TOPIC_ARN"
```

Stop validation if the topic ARN is empty or resolves to an unexpected account or Region.

For a repeatable environment, use a dedicated AWS CLI profile:

```bash
export AWS_PROFILE="messaging-lab"
```

Avoid running cleanup commands against an account or Region that has not been explicitly verified.

## Validate SNS Topic Configuration

### Verify topic existence

List available topics:

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

Inspect the target topic:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Important attributes include:

| Attribute | Purpose |
|---|---|
| `TopicArn` | Identifies the SNS topic |
| `DisplayName` | Human-readable topic name |
| `Policy` | Controls access to the topic |
| `SubscriptionsConfirmed` | Number of confirmed subscriptions |
| `SubscriptionsPending` | Number of pending subscriptions |
| `KmsMasterKeyId` | Configured KMS key, if applicable |
| `FifoTopic` | Indicates whether the topic is FIFO |
| `ContentBasedDeduplication` | FIFO content-based deduplication setting |

A topic existing in SNS does not prove that its subscriptions or downstream queues are correctly configured.

### Validate topic type

Check whether the topic is standard or FIFO:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.{FifoTopic:FifoTopic,ContentBasedDeduplication:ContentBasedDeduplication}' \
    --output table
```

Verify that the topic type matches the intended delivery semantics.

| Topic type | Expected behavior |
|---|---|
| Standard | High throughput, best-effort ordering, at-least-once delivery |
| FIFO | Ordered processing within message groups and deduplication support |

A FIFO SNS topic requires compatible FIFO endpoints for supported FIFO delivery workflows. Do not assume a standard SQS queue can be substituted for a FIFO subscription endpoint.

### Validate topic access policy

Retrieve the topic policy:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text
```

Confirm that the policy:

- Allows only intended publishers and subscribers.
- Does not grant unrestricted publishing to arbitrary AWS principals.
- Preserves required service integration permissions.
- Uses conditions such as `aws:SourceArn` where appropriate.
- Enforces secure transport where applicable.

A typical transport security condition is:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "sns:*",
  "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events",
  "Condition": {
    "Bool": {
      "aws:SecureTransport": "false"
    }
  }
}
```

Treat this as a policy statement to integrate into the existing topic policy, not as a complete replacement policy. Updating the topic `Policy` attribute replaces the entire policy document.

## Validate SQS Queues

### Verify queue existence

List the queues:

```bash
aws sqs list-queues \
    --region "$AWS_REGION"
```

Retrieve the queue URLs:

```bash
export INVENTORY_QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name "$INVENTORY_QUEUE" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"

export NOTIFICATION_QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name "$NOTIFICATION_QUEUE" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"

export ANALYTICS_QUEUE_URL="$(aws sqs get-queue-url \
    --queue-name "$ANALYTICS_QUEUE" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

Retrieve the dead-letter queue URLs:

```bash
export INVENTORY_DLQ_URL="$(aws sqs get-queue-url \
    --queue-name "$INVENTORY_DLQ" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"

export NOTIFICATION_DLQ_URL="$(aws sqs get-queue-url \
    --queue-name "$NOTIFICATION_DLQ" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"

export ANALYTICS_DLQ_URL="$(aws sqs get-queue-url \
    --queue-name "$ANALYTICS_DLQ" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)"
```

### Validate queue attributes

Inspect the inventory queue:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Repeat for the other queues.

Important attributes:

| Attribute | Validation purpose |
|---|---|
| `VisibilityTimeout` | Must accommodate normal consumer processing time |
| `MessageRetentionPeriod` | Must match the required recovery window |
| `ReceiveMessageWaitTimeSeconds` | Should support the intended polling strategy |
| `RedrivePolicy` | Must point to the correct DLQ |
| `ApproximateNumberOfMessages` | Indicates approximate available backlog |
| `ApproximateNumberOfMessagesNotVisible` | Indicates messages currently being processed or hidden |
| `ApproximateNumberOfMessagesDelayed` | Indicates delayed messages |

Check the inventory queue's redrive configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

Verify that the DLQ ARN and `maxReceiveCount` match the lab configuration.

### Validate queue policies

Retrieve the inventory queue policy:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names Policy \
    --region "$AWS_REGION"
```

The policy should allow SNS to send messages from the intended topic.

A representative statement is:

```json
{
  "Sid": "AllowOrderEventsTopic",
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
```

Validate the following:

- The service principal is `sns.amazonaws.com`.
- The resource ARN identifies the intended queue.
- The source ARN matches the expected SNS topic.
- No unintended principals have publishing permissions.
- Existing policy statements required by other integrations remain intact.

An SNS subscription can exist even when its queue policy is incorrect. Validate actual message delivery rather than relying only on subscription creation.

## Validate SNS Subscriptions

### List subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Expected endpoints should include the inventory, notification, and analytics queues.

### Inspect subscription attributes

Retrieve the subscription ARN for the inventory queue:

```bash
export INVENTORY_SUBSCRIPTION_ARN="$(aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query "Subscriptions[?Endpoint=='${INVENTORY_QUEUE_ARN}'].SubscriptionArn | [0]" \
    --output text)"
```

The queue ARN can be retrieved from its attributes:

```bash
export INVENTORY_QUEUE_ARN="$(aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text)"
```

If the subscription ARN was queried before the queue ARN was populated, retrieve it again after setting `INVENTORY_QUEUE_ARN`.

Inspect the subscription:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Check:

- `SubscriptionArn` is not `PendingConfirmation`.
- `Protocol` is `sqs`.
- `Endpoint` matches the expected queue ARN.
- `RawMessageDelivery` matches the consumer's parsing strategy.
- `FilterPolicy` contains the intended routing rules.
- `FilterPolicyScope` matches the expected filtering mode.
- `RedrivePolicy` is configured if a subscription-level delivery DLQ is part of the design.

Repeat the inspection for all subscriptions.

### Validate raw message delivery

When raw message delivery is enabled, SNS sends the message payload directly to SQS instead of wrapping it in an SNS notification envelope.

When raw message delivery is disabled, the SQS message body contains an SNS notification envelope with fields such as:

- `Type`
- `MessageId`
- `TopicArn`
- `Message`
- `Timestamp`
- `MessageAttributes`

The consumer must parse the format actually configured on the subscription.

Do not enable raw message delivery without updating consumers that expect the SNS envelope.

## Validate Message Filtering

Filter policies determine which messages are delivered to a subscription. Incorrect filters can silently prevent valid events from reaching a consumer.

### Inspect filter policies

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
    --query 'Attributes.{FilterPolicy:FilterPolicy,FilterPolicyScope:FilterPolicyScope}' \
    --output json
```

Example attribute-based filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.confirmed"
  ]
}
```

If the subscription uses message attributes, the publisher must include a matching `event_type` attribute.

Example:

```python
response = sns_client.publish(
    TopicArn=topic_arn,
    Message=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created",
        }
    },
)
```

For body-based filtering, the subscription must use `FilterPolicyScope=MessageBody`, and the policy must match the JSON structure of the message body.

Example message:

```json
{
  "event_type": "order.created",
  "data": {
    "order_id": "order-123"
  }
}
```

Example body-based policy:

```json
{
  "event_type": [
    "order.created"
  ]
}
```

### Validate positive and negative cases

Test both matching and non-matching messages.

| Test case | Expected behavior |
|---|---|
| Matching `event_type` | Delivered to the subscription |
| Non-matching `event_type` | Filtered out |
| Missing required attribute | Not delivered when the policy requires it |
| Invalid message body for body filtering | Not delivered when it cannot satisfy the policy |
| Message matching multiple allowed values | Delivered once to that subscription |

Filter policy changes can take time to propagate. Avoid treating an immediate result after an update as definitive evidence of a configuration failure.

## End-to-End Message Delivery Validation

Configuration inspection is necessary but insufficient. The most important validation is a real publish-to-consumer test.

### Publish a test event

Create a test event:

```json
{
  "event_id": "validation-order-001",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-22T10:00:00Z",
  "data": {
    "order_id": "order-123",
    "customer_id": "customer-456",
    "total_amount": "1499.00",
    "currency": "INR"
  }
}
```

Publish it:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message file://test-event.json \
    --message-attributes '{
      "event_type": {
        "DataType": "String",
        "StringValue": "order.created"
      }
    }' \
    --region "$AWS_REGION"
```

A successful publish response confirms that SNS accepted the publish request. It does not prove that every subscription received the message.

### Inspect messages in each queue

Receive a message from the inventory queue:

```bash
aws sqs receive-message \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --message-system-attribute-names ApproximateReceiveCount \
    --attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

Repeat for the notification and analytics queues.

Verify:

- The expected event was delivered.
- The payload matches the published event.
- Message attributes are present when required.
- The message format matches the subscription configuration.
- The message is not unexpectedly duplicated or filtered.

SQS delivery is at least once for standard queues. Consumers must tolerate duplicate messages.

### Delete successfully processed test messages

After verifying a message, delete it using its receipt handle:

```bash
aws sqs delete-message \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --receipt-handle "<RECEIPT_HANDLE>" \
    --region "$AWS_REGION"
```

A receipt handle belongs to a particular receive operation. Use the latest receipt handle for the message.

Do not delete messages before confirming their payload and processing behavior.

### Validate independent consumer behavior

A fan-out architecture should isolate downstream consumers.

For example:

- Inventory processing failure must not prevent notification delivery.
- Notification processing failure must not prevent analytics delivery.
- A delayed consumer must not block other queues.
- Each queue must maintain its own retry and DLQ behavior.

Test each consumer independently and verify that one consumer's failure does not affect the others.

## Validate Consumer Processing and Idempotency

### Verify message processing

A consumer should:

1. Receive the message.
2. Parse and validate the event.
3. Check whether the event has already been processed.
4. Execute the business operation.
5. Commit the database transaction.
6. Delete the SQS message only after successful processing.

The message must not be deleted before the business operation is committed.

### Validate idempotency

SNS and SQS standard delivery can produce duplicate messages. A stable event identifier should be used to prevent duplicate business operations.

A PostgreSQL table can enforce uniqueness:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(255) PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A consumer can use an atomic insert:

```sql
INSERT INTO processed_events (event_id, event_type)
VALUES (%s, %s)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;
```

If no row is returned, the event was already processed.

The idempotency record and business changes should be committed in the same database transaction. Otherwise, a crash between the business operation and idempotency recording can cause inconsistent behavior.

### Validate retry behavior

Simulate a processing failure and verify:

- The message is not deleted.
- The message becomes visible again after the visibility timeout.
- The receive count increases.
- The consumer can retry safely.
- The message is eventually moved to the configured DLQ after exceeding `maxReceiveCount`.

A test consumer should distinguish transient failures from permanent failures. Invalid payloads, unsupported schema versions, and permanent business validation errors may require a different handling strategy from temporary database or network failures.

## Validate Dead-Letter Queues

Dead-letter queues preserve messages that repeatedly fail processing or delivery.

There are two distinct DLQ mechanisms in an SNS/SQS architecture.

| DLQ type | Purpose | Configured on |
|---|---|---|
| SQS consumer DLQ | Captures messages repeatedly received but not successfully processed | Source SQS queue `RedrivePolicy` |
| SNS subscription DLQ | Captures messages SNS cannot successfully deliver to a subscription endpoint | SNS subscription `RedrivePolicy` |

These mechanisms protect different failure boundaries. A consumer DLQ does not replace an SNS subscription DLQ.

### Inspect SQS consumer DLQ messages

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Check the approximate message count:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_DLQ_URL" \
    --attribute-names ApproximateNumberOfMessages \
    --region "$AWS_REGION"
```

Receive messages for inspection:

```bash
aws sqs receive-message \
    --queue-url "$INVENTORY_DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --message-system-attribute-names ApproximateReceiveCount \
    --attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

Inspect the original payload and determine why processing failed.

Do not automatically replay every DLQ message without checking:

- Whether the underlying defect has been fixed.
- Whether the event is still valid.
- Whether the business operation has already occurred.
- Whether the consumer is idempotent.
- Whether replay volume could overload downstream services.

### Validate redrive configuration

Retrieve the source queue's redrive policy:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

Confirm:

- The DLQ ARN is correct.
- `maxReceiveCount` is appropriate.
- The DLQ retention period is sufficient.
- The source and DLQ queue types are compatible.
- The consumer has an operational recovery process.

For standard queues, consider the interaction between source and DLQ retention periods when planning message recovery.

## Validate Encryption and Security

### Validate SNS encryption

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region "$AWS_REGION"
```

If the topic uses a customer-managed KMS key, verify:

- The key exists and is enabled.
- The key policy permits the required SNS operations.
- IAM policies grant the required permissions.
- Key rotation and lifecycle settings meet organizational requirements.
- Cross-account access is configured deliberately, if applicable.

### Validate SQS encryption

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Check the encryption-related attributes, including:

- `SqsManagedSseEnabled`
- `KmsMasterKeyId`
- `KmsDataKeyReusePeriodSeconds`

The exact configuration depends on whether the queue uses SQS-managed encryption or a customer-managed KMS key.

### Validate least-privilege access

Review the permissions assigned to:

- The publisher application.
- The SNS topic.
- SNS service delivery to SQS.
- Consumer applications.
- KMS keys.
- Operators performing validation and cleanup.

Typical application permissions should be limited to required actions, such as:

| Component | Example permissions |
|---|---|
| Publisher | `sns:Publish` on the intended topic |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` on intended queues |
| SNS delivery | `sqs:SendMessage` on subscribed queues |
| Operator | Read and diagnostic permissions for the lab resources |

Avoid granting `sns:*`, `sqs:*`, or `kms:*` to application roles merely to simplify setup.

## Validate Monitoring and Operational Visibility

### Inspect SNS metrics

SNS publishes service metrics to CloudWatch under the `AWS/SNS` namespace.

Useful metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic |
| `NumberOfNotificationsDelivered` | Number of successful notification deliveries |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out by subscription policies |

Metric availability and dimensions depend on the service, protocol, and configuration. Inspect actual metric dimensions before building alarms.

List available metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --region "$AWS_REGION"
```

### Inspect SQS metrics

Useful SQS metrics include:

| Metric | Operational meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be processed |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |

A growing visible backlog can indicate insufficient consumer capacity. A growing not-visible count may indicate slow processing, stuck workers, or visibility timeout misconfiguration.

### Validate application-level metrics

AWS service metrics do not provide complete visibility into business processing.

Track application-level metrics such as:

- Events successfully processed.
- Events rejected due to schema validation.
- Duplicate events detected.
- Processing latency.
- Database transaction failures.
- Retry counts.
- DLQ ingestion and replay counts.

Use structured logs with stable event identifiers and correlation IDs so that a message can be traced across the publisher, SNS topic, SQS queue, and consumer.

## Automated Validation Script

A lightweight shell script can verify that the expected resources exist and that subscriptions are confirmed.

The following script performs read-only checks. It does not publish messages, consume messages, or modify AWS resources.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

: "${AWS_REGION:?AWS_REGION must be set}"
: "${TOPIC_NAME:?TOPIC_NAME must be set}"

ACCOUNT_ID="$(aws sts get-caller-identity \
    --query Account \
    --output text)"

TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${ACCOUNT_ID}:${TOPIC_NAME}"

echo "Validating SNS topic: ${TOPIC_ARN}"

aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION" \
    >/dev/null

echo "SNS topic exists."

SUBSCRIPTIONS="$(aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION" \
    --output json)"

EXPECTED_ENDPOINTS=(
    "${INVENTORY_QUEUE_ARN:?INVENTORY_QUEUE_ARN must be set}"
    "${NOTIFICATION_QUEUE_ARN:?NOTIFICATION_QUEUE_ARN must be set}"
    "${ANALYTICS_QUEUE_ARN:?ANALYTICS_QUEUE_ARN must be set}"
)

for endpoint in "${EXPECTED_ENDPOINTS[@]}"; do
    if ! jq -e --arg endpoint "$endpoint" '
        any(
            .Subscriptions[];
            .Endpoint == $endpoint
            and .SubscriptionArn != "PendingConfirmation"
        )
    ' <<< "$SUBSCRIPTIONS" >/dev/null; then
        echo "ERROR: Missing or unconfirmed subscription: $endpoint" >&2
        exit 1
    fi

    echo "Confirmed subscription: $endpoint"
done

echo "SNS subscription validation passed."
```

This script requires `jq` and the queue ARN environment variables to be populated.

It verifies subscription existence and confirmation status, not successful message delivery. Keep end-to-end publish and receive tests as a separate validation stage.

## Validation in CI/CD

Infrastructure validation should be part of the deployment pipeline rather than an informal manual step.

A practical pipeline separates static checks from live integration checks.

```mermaid
flowchart TD
    A[Code Commit] --> B[Unit Tests]
    B --> C[Infrastructure Validation]
    C --> D[Deploy SNS and SQS Resources]
    D --> E[Resource Configuration Checks]
    E --> F[Publish Test Event]
    F --> G[Verify Queue Delivery]
    G --> H[Verify Consumer Processing]
    H --> I[Verify Cleanup or Retain Environment]
```

Recommended pipeline stages:

| Stage | Validation |
|---|---|
| Unit tests | Publisher, consumer, event schema, idempotency |
| Infrastructure checks | Terraform validation and formatting |
| Security checks | IAM and resource policy review |
| Deployment | Create or update SNS and SQS resources |
| Configuration checks | Topic, queue, and subscription attributes |
| Integration tests | Publish and receive a controlled test event |
| Consumer tests | Processing, duplicate handling, and failure behavior |
| Cleanup | Remove temporary resources when the environment is disposable |

For production environments, do not automatically delete messaging resources after validation. Use a dedicated test environment or isolated test resources.

Use GitHub Actions OIDC or another short-lived credential mechanism instead of storing long-lived AWS access keys in CI/CD secrets.

## Resource Inventory Before Cleanup

Cleanup must be based on an explicit resource inventory.

Do not assume that every resource in the account belongs to this lab.

### Identify SNS resources

List topics:

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

List subscriptions for the lab topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Record:

- Topic ARN.
- Subscription ARNs.
- Subscription endpoints.
- Subscription-level DLQ ARNs.
- KMS key identifiers.
- Any associated topic policies.

### Identify SQS resources

List queues:

```bash
aws sqs list-queues \
    --region "$AWS_REGION"
```

Inspect the source and DLQ queue attributes before deleting anything.

Record:

- Queue URLs.
- Queue ARNs.
- Queue types.
- Redrive policies.
- Queue policies.
- Encryption configuration.
- Any queue subscriptions associated with the SNS topic.

### Identify related resources

Depending on the lab implementation, also identify:

- CloudWatch alarms.
- CloudWatch dashboards.
- CloudWatch log groups.
- Customer-managed KMS keys.
- EventBridge rules.
- Lambda functions.
- IAM policies and roles created specifically for the lab.
- S3 buckets used for large message payloads or test artifacts.

Resource cleanup should not remove shared IAM roles, shared KMS keys, or shared monitoring resources.

## Safe Resource Cleanup Strategy

### Cleanup order

Delete resources in dependency order.

A typical SNS/SQS cleanup sequence is:

1. Stop publishers and consumers.
2. Stop test jobs and scheduled workers.
3. Inspect and preserve required messages or audit records.
4. Delete SNS subscriptions.
5. Delete the SNS topic.
6. Delete source SQS queues.
7. Delete SQS dead-letter queues.
8. Delete subscription-level DLQs, if separate.
9. Delete lab-specific CloudWatch alarms and dashboards.
10. Delete lab-specific log groups and other supporting resources.
11. Remove dedicated IAM resources.
12. Schedule deletion of dedicated customer-managed KMS keys only when safe.

The order matters because subscriptions depend on the topic and queue endpoints. Deleting resources in the wrong order can leave confusing configuration remnants or make cleanup harder to audit.

### Stop application publishers and consumers

Before deleting messaging infrastructure, stop:

- Backend API instances publishing events.
- Celery workers consuming messages.
- Standalone Python consumers.
- Scheduled jobs.
- Lambda event source integrations.
- Kubernetes workloads associated with the lab.

Deleting queues while consumers are running can cause repeated errors and failed processing attempts.

### Preserve messages when required

Before deleting queues, inspect message counts:

```bash
aws sqs get-queue-attributes \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible \
    --region "$AWS_REGION"
```

SQS queue deletion permanently removes messages in that queue. If messages are needed for debugging, auditing, or replay, preserve them before cleanup.

SQS does not provide a general-purpose queue export operation. If message preservation is required, use an approved consumer or archival process to copy messages into durable storage.

### Delete SNS subscriptions

Retrieve subscription ARNs:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query 'Subscriptions[].SubscriptionArn' \
    --output text \
    --region "$AWS_REGION"
```

Delete each confirmed subscription:

```bash
aws sns unsubscribe \
    --subscription-arn "$INVENTORY_SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Repeat for the notification and analytics subscriptions.

If an endpoint has a pending confirmation subscription, inspect it before cleanup. Do not assume that every subscription belongs to the lab.

### Delete the SNS topic

After removing its subscriptions:

```bash
aws sns delete-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Deleting the topic removes its topic configuration and subscriptions. It does not delete the SQS queues that were subscription endpoints.

### Delete SQS source queues

Delete the inventory queue:

```bash
aws sqs delete-queue \
    --queue-url "$INVENTORY_QUEUE_URL" \
    --region "$AWS_REGION"
```

Repeat for the notification and analytics queues.

Queue deletion is irreversible for the queue's messages and configuration.

### Delete SQS dead-letter queues

Delete the DLQs only after confirming that no remaining source queue references them.

```bash
aws sqs delete-queue \
    --queue-url "$INVENTORY_DLQ_URL" \
    --region "$AWS_REGION"
```

Repeat for the notification and analytics DLQs.

A queue that is still referenced by another source queue should not be treated as disposable.

## Cleanup Supporting Resources

### CloudWatch alarms

List alarms:

```bash
aws cloudwatch describe-alarms \
    --region "$AWS_REGION"
```

Delete only alarms created for the lab:

```bash
aws cloudwatch delete-alarms \
    --alarm-names \
        "order-events-delivery-failures" \
        "inventory-queue-backlog" \
        "inventory-dlq-messages" \
    --region "$AWS_REGION"
```

### CloudWatch dashboards

List dashboards:

```bash
aws cloudwatch list-dashboards \
    --region "$AWS_REGION"
```

Delete a dedicated lab dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names "order-events-lab-dashboard" \
    --region "$AWS_REGION"
```

### CloudWatch log groups

List log groups:

```bash
aws logs describe-log-groups \
    --log-group-name-prefix "/aws/lambda/order-events" \
    --region "$AWS_REGION"
```

Delete only dedicated lab log groups:

```bash
aws logs delete-log-group \
    --log-group-name "/aws/lambda/order-events-lab" \
    --region "$AWS_REGION"
```

Log group deletion permanently removes its stored log events. Retain logs when they are required for audit, troubleshooting, or compliance.

### IAM resources

Review lab-specific roles and policies:

```bash
aws iam list-roles \
    --query "Roles[?contains(RoleName, 'messaging-lab')].RoleName" \
    --output table
```

IAM is a global service, so IAM commands do not use a Region parameter.

Delete only resources dedicated to the lab. Before deleting a role, remove its attached policies, inline policies, instance profiles, or other dependencies as applicable.

Do not delete a shared deployment role or a role used by other applications.

### KMS keys

List customer-managed keys:

```bash
aws kms list-keys \
    --region "$AWS_REGION"
```

Inspect a specific key:

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ID" \
    --region "$AWS_REGION"
```

Do not schedule deletion of a shared key.

For a dedicated lab key, first verify that no other SNS topics, SQS queues, S3 buckets, or applications depend on it. Key deletion is delayed by a mandatory waiting period and can permanently make encrypted data inaccessible.

Schedule deletion only after explicit verification:

```bash
aws kms schedule-key-deletion \
    --key-id "$KMS_KEY_ID" \
    --pending-window-in-days 30 \
    --region "$AWS_REGION"
```

A scheduled key deletion can be canceled before the deletion date:

```bash
aws kms cancel-key-deletion \
    --key-id "$KMS_KEY_ID" \
    --region "$AWS_REGION"
```

Disabling a key or scheduling its deletion should be treated as a security and data-availability operation, not routine cleanup.

## Terraform-Based Cleanup

When the lab infrastructure is managed through Terraform, prefer Terraform-managed destruction over manually deleting individual resources.

First inspect the workspace:

```bash
terraform workspace show
```

Inspect the state:

```bash
terraform state list
```

Review the planned destruction:

```bash
terraform plan -destroy
```

Only proceed after reviewing every resource marked for deletion.

Execute destruction:

```bash
terraform destroy
```

For an automated environment, use an explicit approval step and ensure the Terraform workspace and backend point to the intended lab environment.

Important considerations:

- Do not destroy resources managed by another Terraform state.
- Do not remove shared KMS keys or shared IAM roles.
- Preserve S3 state files and required audit artifacts.
- Review resources with retention or deletion-protection settings.
- Do not manually delete Terraform-managed resources unless the state is reconciled afterward.

Terraform state should remain consistent with the actual infrastructure.

## Post-Cleanup Validation

After cleanup, verify that the lab resources no longer exist.

### Verify SNS topic removal

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

Confirm that the lab topic ARN is absent.

### Verify SQS queue removal

```bash
aws sqs list-queues \
    --region "$AWS_REGION"
```

Confirm that the lab source queues and DLQs are absent.

### Verify monitoring resource removal

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix "order-events" \
    --region "$AWS_REGION"
```

```bash
aws cloudwatch list-dashboards \
    --dashboard-name-prefix "order-events"
```

### Verify supporting resources

Review dedicated log groups, IAM resources, and KMS keys separately.

Do not interpret the existence of unrelated resources as failed cleanup. The objective is to remove only the resources owned by the lab.

## Production Cleanup Considerations

A disposable hands-on environment and a production messaging platform require different cleanup policies.

| Area | Hands-on lab | Production |
|---|---|---|
| SNS topic | Delete after validation | Retain as application infrastructure |
| SQS queues | Delete after message inspection | Retain according to service lifecycle |
| DLQs | Inspect and delete after recovery | Retain for operational recovery |
| CloudWatch logs | Delete if no longer needed | Retain according to audit policy |
| KMS keys | Schedule deletion only if dedicated | Follow formal key lifecycle procedures |
| IAM roles | Remove lab-specific roles | Change through controlled access reviews |
| Terraform state | Preserve or archive as needed | Protect as critical infrastructure state |

Production cleanup should use change management, approval, ownership checks, backups, and an auditable execution record.

For messaging systems, deleting a queue or topic is not merely infrastructure housekeeping. It can interrupt event delivery, discard unprocessed work, and break application workflows.

## Common Validation and Cleanup Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Treating successful publish as successful delivery | SNS acceptance does not prove endpoint delivery | Verify each subscribed queue |
| Checking only subscription existence | A subscription may be pending or misconfigured | Inspect subscription attributes and send test events |
| Ignoring filter policies | Valid events may be silently filtered | Test matching and non-matching events |
| Deleting messages before processing | Business operations may be lost | Delete only after successful processing |
| Ignoring duplicate delivery | Standard queues can deliver duplicates | Use stable event IDs and idempotent consumers |
| Confusing the two DLQ types | Different failures are captured at different boundaries | Validate subscription and consumer DLQs independently |
| Deleting queues before stopping consumers | Applications continue failing against deleted resources | Stop publishers and consumers first |
| Deleting a DLQ while still referenced | Source queues lose their intended failure destination | Inspect redrive policies first |
| Replacing a resource policy during validation | Existing permissions may be removed | Preserve existing policy statements |
| Deleting shared KMS keys | Other encrypted resources may become inaccessible | Verify ownership and dependencies |
| Running cleanup against the wrong Region | Unintended resources may be affected | Verify account, profile, and Region before execution |
| Using Terraform destroy without reviewing the plan | Shared infrastructure may be deleted | Inspect the complete destroy plan |

## Production Validation Checklist

Use this checklist before considering an SNS/SQS implementation ready for deployment.

### Messaging configuration

- [ ] SNS topic exists in the expected account and Region.
- [ ] Topic type matches the event delivery requirements.
- [ ] All expected subscriptions are confirmed.
- [ ] Queue policies restrict SNS delivery to the intended topic.
- [ ] Raw message delivery configuration matches consumer expectations.
- [ ] Filter policies route the correct events.
- [ ] FIFO ordering and deduplication requirements are configured where applicable.

### Reliability and processing

- [ ] End-to-end publishing and delivery tests pass.
- [ ] Consumers validate event schemas.
- [ ] Consumers are idempotent.
- [ ] Database changes are committed before messages are deleted.
- [ ] Visibility timeouts accommodate processing duration.
- [ ] Retry behavior is tested.
- [ ] Consumer DLQs are configured and monitored.
- [ ] Subscription-level DLQs are configured where required.
- [ ] DLQ inspection and replay procedures are documented.

### Security and operations

- [ ] Publisher and consumer IAM permissions follow least privilege.
- [ ] SNS and SQS encryption settings are verified.
- [ ] KMS key policies permit only required operations.
- [ ] CloudWatch metrics and alarms cover delivery and queue health.
- [ ] Application-level processing metrics are available.
- [ ] Logs include event identifiers and correlation information.
- [ ] CI/CD validation uses controlled credentials.
- [ ] Resource ownership and cleanup procedures are documented.

## Interview Questions

**Why is a successful SNS publish response insufficient to prove successful delivery?**

SNS accepting a publish request confirms that the topic accepted the message. Delivery to each subscription is a separate operation. Endpoint permissions, subscription state, filtering, and delivery failures can affect downstream delivery.

**What is the difference between an SNS subscription DLQ and an SQS consumer DLQ?**

An SNS subscription DLQ captures messages that SNS cannot deliver to a subscription endpoint. An SQS consumer DLQ captures messages that a consumer repeatedly receives but fails to process successfully.

**Why should SQS messages be deleted only after database commits?**

Deleting before committing creates a message-loss window. If the database transaction fails after deletion, the message cannot be retried through the queue.

**Why is idempotency necessary when using SNS and SQS?**

Standard SNS and SQS delivery is at least once. A message can be delivered more than once, so consumers must prevent duplicate business operations.

**Why should subscriptions be deleted before deleting the SNS topic?**

Explicitly removing subscriptions provides controlled cleanup and makes it easier to verify which endpoints are being disconnected. Deleting the topic also removes its subscriptions, but does not delete the endpoint queues.

**Why should a KMS key not be deleted as part of generic lab cleanup?**

The key may be shared by other resources. Deleting it can make encrypted data inaccessible. Key deletion requires dependency checks and an intentional lifecycle decision.

**What should be validated after Terraform destroys the lab?**

Verify that the intended resources are absent, supporting resources have been handled according to ownership, and Terraform state remains consistent. Preserve shared infrastructure and required audit records.

## Key Takeaways

- Validate the complete SNS-to-SQS delivery path; topic creation and successful publishing alone do not prove end-to-end correctness.
- Test subscription confirmation, queue permissions, filter policies, consumer idempotency, retries, and DLQ behavior independently.
- Distinguish SNS subscription DLQs from SQS consumer DLQs because they capture failures at different stages.
- Clean up resources in dependency order, preserve required messages and audit data, and never delete shared KMS keys or infrastructure without dependency checks.
- Use automated validation, Terraform plan review, and explicit ownership boundaries to make deployment and cleanup repeatable and safe.