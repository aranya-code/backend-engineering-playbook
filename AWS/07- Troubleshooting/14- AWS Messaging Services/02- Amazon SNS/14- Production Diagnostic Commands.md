# 14- Production Diagnostic Commands

## Overview

Amazon SNS troubleshooting in production requires more than checking whether a topic exists or whether a `Publish` request succeeds. A complete diagnosis must examine the topic configuration, publisher permissions, subscription state, delivery behavior, destination resources, encryption, and consumer processing.

AWS CLI provides a practical interface for inspecting SNS resources and correlating them with CloudWatch, CloudTrail, SQS, Lambda, and KMS.

This document provides a production-oriented command reference for diagnosing SNS issues.

The commands use the following example environment:

| Parameter | Example |
|---|---|
| AWS Region | `ap-south-1` |
| AWS Account | `123456789012` |
| Topic Name | `orders-events` |
| Topic ARN | `arn:aws:sns:ap-south-1:123456789012:orders-events` |
| SQS Queue | `orders-events` |
| Lambda Function | `orders-event-handler` |
| Alarm Topic | `operations-alerts` |

Replace these values with the actual production resources before execution.

## Establish the AWS Environment

Always verify the AWS identity and region before running diagnostic commands.

This prevents accidental investigation or modification of resources in the wrong account or region.

### Verify caller identity

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AROAXXXXXXXXXXXXX:production-session",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/ProductionReadOnlyRole/production-session"
}
```

Check:

- AWS account ID.
- Assumed role.
- IAM identity.
- Whether the identity is authorized for production diagnostics.

### Inspect CLI configuration

```bash
aws configure list
```

Check the configured region:

```bash
aws configure get region
```

For production commands, prefer explicitly specifying the region:

```bash
export AWS_REGION="ap-south-1"
export AWS_PROFILE="production-readonly"
```

Use the profile only if it is configured in the local AWS CLI environment.

### Verify SNS access

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

A successful response confirms that the caller can list topics in the selected region. It does not prove access to every topic or permission to publish.

## SNS Topic Diagnostics

### List all topics

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

Use this command to:

- Verify that a topic exists.
- Identify the exact topic ARN.
- Detect account or region mismatches.
- Check whether a topic was deleted or recreated.

SNS topic listings are paginated. AWS CLI automatically handles pagination unless pagination is disabled.

### Inspect topic attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Important attributes include:

| Attribute | Purpose |
|---|---|
| `TopicArn` | Topic identifier |
| `Owner` | Owning AWS account |
| `Policy` | Topic resource policy |
| `SubscriptionsConfirmed` | Confirmed subscriptions |
| `SubscriptionsPending` | Pending subscriptions |
| `SubscriptionsDeleted` | Deleted subscription count |
| `DisplayName` | Topic display name |
| `KmsMasterKeyId` | Configured encryption key |
| `FifoTopic` | Whether the topic is FIFO |
| `ContentBasedDeduplication` | FIFO content-based deduplication setting |

Not every attribute is present for every topic type.

### Inspect topic policy

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text
```

For readable JSON:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text | jq .
```

Check:

- Allowed principals.
- Permitted SNS actions.
- Resource ARN.
- Explicit deny statements.
- Cross-account permissions.
- AWS service principal conditions.
- Source account and source ARN restrictions.

An identity policy allowing `sns:Publish` does not override an applicable explicit deny or replace required resource-based permissions in cross-account scenarios.

### Inspect topic encryption

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text
```

If the topic uses a customer-managed KMS key, inspect its metadata:

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Inspect the key policy:

```bash
aws kms get-key-policy \
    --key-id "$KMS_KEY_ARN" \
    --policy-name default \
    --region "$AWS_REGION"
```

Verify:

- Key state is `Enabled`.
- Key is in the correct region.
- Key policy permits required operations.
- IAM policies grant the required KMS permissions.
- Cross-account authorization is configured correctly.
- The topic references the intended key.

Do not modify a production KMS key policy merely to test whether encryption is causing a failure.

## Subscription Diagnostics

A topic can accept messages successfully while one or more subscriptions remain unavailable or misconfigured.

### List topic subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Important fields:

| Field | Meaning |
|---|---|
| `SubscriptionArn` | Subscription identifier |
| `Protocol` | Endpoint protocol |
| `Endpoint` | Destination |
| `Owner` | Subscription owner |
| `TopicArn` | Associated topic |

### Inspect subscription attributes

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Inspect:

- `PendingConfirmation`
- `ConfirmationWasAuthenticated`
- `FilterPolicy`
- `FilterPolicyScope`
- `RawMessageDelivery`
- `RedrivePolicy`
- `DeliveryPolicy`

A subscription ARN of `PendingConfirmation` indicates that the subscription has not completed its confirmation process.

### Identify pending subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --query 'Subscriptions[?SubscriptionArn==`PendingConfirmation`]' \
    --output table \
    --region "$AWS_REGION"
```

For HTTP/S subscriptions, inspect the endpoint's confirmation handling and SNS signature validation.

For email subscriptions, verify that the recipient completed the confirmation process.

### Inspect subscription filter policies

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.FilterPolicy' \
    --output text
```

Inspect filter scope:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.FilterPolicyScope' \
    --output text
```

Verify:

- Attribute names match the publisher's message attributes.
- Attribute data types match the filter policy.
- `MessageAttributes` or `MessageBody` is configured as intended.
- JSON message bodies are valid when body filtering is used.
- The expected event actually satisfies the policy.

A filtered message is not a delivery failure. It is intentionally excluded from that subscription.

### Inspect raw message delivery

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.RawMessageDelivery' \
    --output text
```

When raw delivery is disabled, SNS sends its notification envelope to supported endpoints such as SQS and HTTP/S.

When raw delivery is enabled, the published message is delivered without the SNS notification envelope. Ensure consumers parse the correct format.

## Publishing Diagnostics

### Publish a controlled test message

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"diagnostic-001","event_type":"diagnostic.test"}' \
    --region "$AWS_REGION"
```

A successful response contains a `MessageId`.

This confirms that SNS accepted the publication. It does not prove that subscribers received or processed the message.

Use a dedicated diagnostic event type or a non-production topic when production subscribers could trigger business side effects.

### Publish with message attributes

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"diagnostic-002","event_type":"order.created"}' \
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

Use this command to investigate attribute-based filter policies.

The message body and message attributes are separate parts of an SNS publication. A subscription filtering on `MessageAttributes` does not automatically inspect equivalent fields in the JSON body.

### Publish to a FIFO topic

```bash
aws sns publish \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --message '{"event_id":"diagnostic-fifo-001","event_type":"order.created"}' \
    --message-group-id "order-1024" \
    --message-deduplication-id "diagnostic-fifo-001" \
    --region "$AWS_REGION"
```

Verify:

- The topic is FIFO.
- The ARN has the `.fifo` suffix.
- A message group ID is provided.
- A deduplication ID is provided when required.
- The destination supports the required FIFO behavior.

Do not use FIFO-specific publish parameters with standard topics.

### Inspect publisher permissions

Check the caller identity:

```bash
aws sts get-caller-identity
```

Inspect the IAM policies attached to a role:

```bash
aws iam list-attached-role-policies \
    --role-name orders-publisher
```

Inspect inline policies:

```bash
aws iam list-role-policies \
    --role-name orders-publisher
```

Retrieve an inline policy:

```bash
aws iam get-role-policy \
    --role-name orders-publisher \
    --policy-name sns-publish-policy
```

For an assumed role, inspect the role's policies and applicable permission boundaries, session policies, SCPs, and resource policies.

IAM simulation can help investigate identity-policy decisions:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn "$ROLE_ARN" \
    --action-names sns:Publish \
    --resource-arns "$TOPIC_ARN"
```

The simulator does not evaluate every real-world authorization control or service-specific condition. A successful simulation is not proof that the actual API call will succeed.

## Delivery Status and Logging Diagnostics

SNS delivery status logging helps investigate whether messages reach their destinations.

### Inspect topic delivery feedback attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes'
```

Relevant attributes include:

- `HTTPSuccessFeedbackRoleArn`
- `HTTPFailureFeedbackRoleArn`
- `HTTPSuccessFeedbackSampleRate`
- `LambdaSuccessFeedbackRoleArn`
- `LambdaFailureFeedbackRoleArn`
- `SQSFailureFeedbackRoleArn`

The exact attributes depend on the protocol and supported SNS delivery feedback configuration.

### Inspect CloudWatch log groups

```bash
aws logs describe-log-groups \
    --log-group-name-prefix "/aws/sns/" \
    --region "$AWS_REGION"
```

SNS delivery status logs are written to CloudWatch Logs when the corresponding delivery feedback configuration is enabled and correctly authorized.

Do not assume a particular log group exists without first checking the configured logging behavior.

### Search delivery logs

After identifying the relevant log group:

```bash
aws logs filter-log-events \
    --log-group-name "$LOG_GROUP_NAME" \
    --start-time "$START_TIME_MS" \
    --end-time "$END_TIME_MS" \
    --region "$AWS_REGION"
```

The timestamps are Unix epoch values in milliseconds.

Search for:

- Failed delivery attempts.
- Endpoint response codes.
- Connection errors.
- Timeout information.
- Destination-specific errors.

Avoid logging or exporting sensitive message payloads during incident investigation.

## CloudWatch Metrics Diagnostics

SNS metrics are published in the `AWS/SNS` namespace.

### List available SNS metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --region "$AWS_REGION"
```

List a specific metric:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --region "$AWS_REGION"
```

### Query published message count

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time "$START_TIME" \
    --end-time "$END_TIME" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

### Query successful deliveries

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsDelivered \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time "$START_TIME" \
    --end-time "$END_TIME" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

### Query failed deliveries

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time "$START_TIME" \
    --end-time "$END_TIME" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

Use time ranges that contain the incident. CloudWatch metric availability and dimensions depend on the metric and activity.

### Query metrics using get-metric-data

`get-metric-data` supports retrieving multiple metric queries in one API request.

```bash
aws cloudwatch get-metric-data \
    --metric-data-queries '[
      {
        "Id": "published",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SNS",
            "MetricName": "NumberOfMessagesPublished",
            "Dimensions": [
              {
                "Name": "TopicName",
                "Value": "orders-events"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      },
      {
        "Id": "failed",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SNS",
            "MetricName": "NumberOfNotificationsFailed",
            "Dimensions": [
              {
                "Name": "TopicName",
                "Value": "orders-events"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      }
    ]' \
    --start-time "$START_TIME" \
    --end-time "$END_TIME" \
    --region "$AWS_REGION"
```

Use this approach when correlating multiple SNS metrics over the same time range.

## CloudWatch Alarm Diagnostics

### List alarms

```bash
aws cloudwatch describe-alarms \
    --region "$AWS_REGION"
```

Inspect a specific alarm:

```bash
aws cloudwatch describe-alarms \
    --alarm-names orders-sns-delivery-failures \
    --region "$AWS_REGION"
```

Check:

- Metric namespace.
- Metric name.
- Dimensions.
- Threshold.
- Evaluation periods.
- Missing-data treatment.
- Alarm actions.
- Current state.
- Whether actions are enabled.

### Inspect alarm history

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name orders-sns-delivery-failures \
    --history-item-type StateUpdate \
    --max-records 50 \
    --region "$AWS_REGION"
```

Alarm history helps identify state transitions and the reasons CloudWatch entered a particular state.

### Inspect alarm notification topic

```bash
aws sns get-topic-attributes \
    --topic-arn "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

List notification subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

Verify that subscriptions are confirmed and the topic policy allows the required CloudWatch publishing integration.

### Test an alarm notification

Use a dedicated test alarm or an approved production test window:

```bash
aws cloudwatch set-alarm-state \
    --alarm-name orders-sns-delivery-failures \
    --state-value ALARM \
    --state-reason "Testing notification delivery" \
    --region "$AWS_REGION"
```

This changes the alarm state temporarily and can trigger configured actions. The next metric evaluation may change the state again.

It does not create a real metric breach.

## SQS Subscription Diagnostics

For SNS-to-SQS integrations, inspect the queue independently from the SNS topic.

### Find the queue URL

```bash
aws sqs get-queue-url \
    --queue-name orders-events \
    --region "$AWS_REGION"
```

Set the queue URL:

```bash
export QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-events"
```

### Inspect queue attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Important attributes include:

- `VisibilityTimeout`
- `MessageRetentionPeriod`
- `RedrivePolicy`
- `Policy`
- `KmsMasterKeyId`
- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`

### Inspect queue resource policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy \
    --region "$AWS_REGION"
```

Verify that the policy allows SNS to send messages.

A typical statement uses:

- Principal: `sns.amazonaws.com`
- Action: `sqs:SendMessage`
- Resource: the queue ARN
- Condition: `aws:SourceArn` restricted to the expected SNS topic

### Inspect queue backlog

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region "$AWS_REGION"
```

These values are approximate and are not substitutes for CloudWatch time-series metrics.

### Inspect queue DLQ configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

If configured, identify the DLQ ARN and inspect its attributes separately.

Remember the distinction:

- SNS subscription DLQ: stores messages SNS could not deliver to the subscribed destination.
- SQS consumer DLQ: stores messages delivered to SQS but repeatedly failing during consumer processing.

### Receive a message for diagnosis

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 1 \
    --wait-time-seconds 5 \
    --visibility-timeout 30 \
    --attribute-names All \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

**Production warning:** Receiving a message changes its visibility state and can interfere with active consumers. Do not use this command casually against a busy production queue.

Do not delete diagnostic messages unless their processing and recovery implications are understood.

## Lambda Subscription Diagnostics

### Inspect Lambda function configuration

```bash
aws lambda get-function-configuration \
    --function-name orders-event-handler \
    --region "$AWS_REGION"
```

Review:

- Function state.
- Runtime.
- Timeout.
- Memory size.
- Execution role.
- Environment configuration.
- Reserved concurrency.
- Last update status.

### Inspect Lambda resource-based policy

```bash
aws lambda get-policy \
    --function-name orders-event-handler \
    --region "$AWS_REGION"
```

Verify that SNS has permission to invoke the function.

The permission should identify the expected SNS topic ARN as its source.

### Inspect Lambda event source and subscription configuration

SNS invokes Lambda through a Lambda resource-based permission and an SNS subscription. It does not use an SQS-style Lambda event source mapping.

Inspect SNS subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Inspect Lambda subscription attributes:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

### Inspect Lambda asynchronous configuration

```bash
aws lambda get-function-event-invoke-config \
    --function-name orders-event-handler \
    --region "$AWS_REGION"
```

Review:

- Maximum retry attempts.
- Maximum event age.
- On-success destination.
- On-failure destination.

The configuration applies to asynchronous invocation behavior. SNS delivery and Lambda asynchronous execution are separate failure boundaries.

### Inspect Lambda logs

```bash
aws logs tail \
    /aws/lambda/orders-event-handler \
    --since 1h \
    --follow \
    --region "$AWS_REGION"
```

For incident investigation, correlate:

- SNS message ID.
- Application event ID.
- Lambda request ID.
- Error details.
- Execution duration.
- Retry attempts.

## HTTP/S Subscription Diagnostics

HTTP/S delivery failures require inspecting both SNS and the endpoint infrastructure.

### Inspect the subscription endpoint

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Verify:

- Endpoint URL.
- Confirmation state.
- Delivery policy.
- Redrive policy.
- Filter policy.
- Raw message delivery.

### Inspect endpoint connectivity

From an approved diagnostic host with network access to the endpoint:

```bash
curl -i \
    --connect-timeout 5 \
    --max-time 15 \
    -X POST \
    -H "Content-Type: application/json" \
    https://api.example.com/sns/events \
    -d '{"event_id":"connectivity-test","event_type":"diagnostic.test"}'
```

This tests endpoint connectivity and application response behavior. It does not simulate a valid SNS notification or verify SNS signature handling.

Use a dedicated test endpoint or approved test payload. Do not send arbitrary requests to a production webhook if they could trigger business processing.

Check:

- DNS resolution.
- TLS certificate validity.
- Load balancer health.
- WAF rules.
- Nginx access and error logs.
- Application response codes.
- Endpoint latency.
- Database and internal queue availability.

### Inspect delivery policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.DeliveryPolicy' \
    --output text
```

Review retry configuration and endpoint response behavior before changing delivery settings.

## CloudTrail Diagnostics

CloudTrail helps identify management API operations that changed SNS resources.

### Find topic deletion events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=DeleteTopic \
    --max-results 50 \
    --region "$AWS_REGION"
```

### Find subscription deletion events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=Unsubscribe \
    --max-results 50 \
    --region "$AWS_REGION"
```

### Find topic attribute changes

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=SetTopicAttributes \
    --max-results 50 \
    --region "$AWS_REGION"
```

### Find subscription changes

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=SetSubscriptionAttributes \
    --max-results 50 \
    --region "$AWS_REGION"
```

### Inspect event details

CloudTrail lookup results contain an `Event` field with a JSON-encoded event record.

Example extraction with `jq`:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=DeleteTopic \
    --max-results 50 \
    --region "$AWS_REGION" \
    --output json |
jq -r '.Events[].CloudTrailEvent | fromjson'
```

Review:

- `eventTime`
- `eventSource`
- `eventName`
- `awsRegion`
- `userIdentity`
- `requestParameters`
- `sourceIPAddress`
- `userAgent`
- `errorCode`
- `errorMessage`

CloudTrail Event history is limited to a retention window. Use a configured trail or CloudTrail Lake for longer-term investigation.

CloudTrail is primarily an audit source for API activity. It is not a complete record of every internal SNS delivery attempt.

## KMS Diagnostics

Encryption failures can affect publishing and delivery integrations.

### Inspect KMS key metadata

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

### Inspect KMS key policy

```bash
aws kms get-key-policy \
    --key-id "$KMS_KEY_ARN" \
    --policy-name default \
    --region "$AWS_REGION"
```

### Inspect key grants

```bash
aws kms list-grants \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

### Inspect CloudTrail KMS events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --max-results 50 \
    --region "$AWS_REGION"
```

Investigate relevant operations such as:

- `GenerateDataKey`
- `Decrypt`
- `Encrypt`
- `CreateGrant`
- `DescribeKey`

KMS authorization can involve IAM policies, key policies, grants, SCPs, permission boundaries, and session policies.

For SNS-encrypted topics and encrypted SQS destinations, inspect the relevant keys independently. Topic encryption and destination encryption are separate authorization boundaries.

## SNS Dead-Letter Queue Diagnostics

A subscription DLQ captures messages that SNS cannot successfully deliver after exhausting its configured delivery retry behavior.

### Inspect subscription redrive policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.RedrivePolicy' \
    --output text
```

### Inspect DLQ attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

### Inspect DLQ backlog

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
    --region "$AWS_REGION"
```

A growing DLQ indicates messages requiring investigation.

Before redriving messages:

- Identify the original delivery failure.
- Confirm destination permissions and availability.
- Validate message compatibility.
- Confirm consumer idempotency.
- Define replay rate limits.
- Preserve original application event IDs.

## Useful Shell Variables and Diagnostic Workflow

Set common variables once to avoid repeatedly typing long ARNs.

```bash
export AWS_REGION="ap-south-1"
export TOPIC_NAME="orders-events"
export ACCOUNT_ID="123456789012"

export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${ACCOUNT_ID}:${TOPIC_NAME}"

export QUEUE_NAME="orders-events"
export QUEUE_URL="https://sqs.${AWS_REGION}.amazonaws.com/${ACCOUNT_ID}/${QUEUE_NAME}"

export START_TIME="2026-11-24T00:00:00Z"
export END_TIME="2026-11-24T01:00:00Z"
```

For repeatable diagnostics, use a read-only AWS profile:

```bash
export AWS_PROFILE="production-readonly"
```

### Recommended investigation sequence

```mermaid
flowchart TD
    A[Production SNS issue] --> B[Verify AWS identity and region]
    B --> C[Inspect topic and attributes]
    C --> D[Inspect subscriptions]
    D --> E[Check publishing and IAM]
    E --> F[Inspect SNS metrics and delivery logs]
    F --> G[Inspect destination resources]
    G --> H[Inspect consumer processing]
    H --> I[Check CloudTrail and KMS]
    I --> J[Identify root cause]
    J --> K[Apply approved remediation]
    K --> L[Validate end-to-end delivery]
```

Follow this sequence to avoid making configuration changes before establishing the failure boundary.

## Production Safety Guidelines

Diagnostic commands can still affect production resources. Some read operations change service state or expose sensitive information.

### Classify commands by operational risk

| Operation | Risk | Consideration |
|---|---|---|
| `get-topic-attributes` | Low | Reads topic configuration |
| `list-subscriptions-by-topic` | Low | Reads subscription information |
| `get-metric-statistics` | Low | Reads CloudWatch metrics |
| `describe-alarms` | Low | Reads alarm configuration |
| `lookup-events` | Low | Reads CloudTrail history |
| `publish` | Medium | Sends a real message to subscribers |
| `receive-message` | Medium | Changes SQS message visibility |
| `set-alarm-state` | Medium | Can trigger alarm actions |
| `set-topic-attributes` | High | Changes topic behavior or policy |
| `set-subscription-attributes` | High | Changes delivery or filtering behavior |
| `subscribe` | High | Creates a new subscription |
| `unsubscribe` | High | Removes a subscription |
| `delete-topic` | Critical | Removes the topic and its subscriptions |

### Production execution practices

- Verify account and region before every destructive or mutating operation.
- Prefer a read-only IAM role for initial investigation.
- Use change approval for production configuration updates.
- Avoid testing by publishing business events to live subscribers.
- Never delete diagnostic messages without understanding recovery implications.
- Capture current configuration before changing policies or attributes.
- Use least-privilege permissions.
- Avoid printing secrets or sensitive payloads in terminal logs.
- Record the incident ID and commands used during remediation.
- Validate the complete event path after changes.

### Capture configuration for incident evidence

Save topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION" \
    > sns-topic-attributes.json
```

Save subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION" \
    > sns-subscriptions.json
```

Save CloudWatch alarm configuration:

```bash
aws cloudwatch describe-alarms \
    --region "$AWS_REGION" \
    > cloudwatch-alarms.json
```

Treat exported configuration as potentially sensitive. Store it in an approved incident evidence location with appropriate access controls.

## Common Diagnostic Mistakes

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Running commands without checking AWS identity | Investigation may target the wrong account | Start with `sts get-caller-identity` |
| Assuming the default region is correct | SNS topics and CloudWatch metrics are regional | Specify `--region` explicitly |
| Treating successful publish as successful processing | SNS acceptance does not prove subscriber completion | Verify destination and consumer behavior |
| Checking only topic attributes | Subscription or destination configuration may be broken | Inspect the complete delivery path |
| Ignoring filter policies | Messages may be intentionally filtered | Inspect policy and scope |
| Assuming all missing metrics mean zero | Sparse metrics may not be emitted | Check metric availability and missing-data behavior |
| Receiving production SQS messages casually | Changes message visibility and can affect workers | Use an approved diagnostic procedure |
| Testing with real business events | Can trigger irreversible downstream operations | Use dedicated diagnostic event types or test infrastructure |
| Modifying IAM policies before diagnosis | Can widen access or hide the real failure | Inspect authorization boundaries first |
| Assuming CloudTrail contains message payloads | CloudTrail records API activity, not a complete event archive | Use application logs and durable event sources |
| Treating SNS DLQ and SQS consumer DLQ as identical | They represent different failure boundaries | Inspect each DLQ independently |
| Replaying messages without idempotency checks | Can repeat business side effects | Preserve event IDs and use idempotent consumers |

## Key Takeaways

- Start production diagnostics by verifying AWS identity, account, and region before inspecting SNS resources.
- Inspect topic attributes, policies, subscriptions, filter settings, and delivery configuration to identify configuration failures.
- Correlate SNS metrics and delivery logs with SQS, Lambda, HTTP/S, KMS, and application-level telemetry.
- Treat commands such as `publish`, `receive-message`, `set-alarm-state`, and configuration updates as operational actions that can affect production.
- Use read-only investigation, controlled remediation, configuration evidence, and end-to-end validation to resolve SNS incidents safely.