# 15- Production Diagnostic Commands

## Overview

Amazon Simple Queue Service (SQS) production troubleshooting requires quickly identifying queue health, message flow, consumer behavior, permissions, encryption configuration, and dead-letter queue activity.

AWS CLI provides operational commands for inspecting SQS resources, retrieving messages, validating configuration, monitoring queue metrics, and investigating failures.

This document provides a practical command reference for diagnosing SQS issues in production environments.

The commands are organized around common operational scenarios:

- Queue discovery and configuration inspection.
- Message publishing and consumption diagnostics.
- Queue backlog and message age investigation.
- Visibility timeout and retry analysis.
- Dead-letter queue inspection and redrive.
- IAM and KMS permission validation.
- CloudWatch monitoring and alarms.
- Infrastructure and integration troubleshooting.

## Prerequisites and Environment Setup

### Verify AWS CLI Installation

```bash
aws --version
```

Use AWS CLI v2 for production operations.

### Identify the Active AWS Identity

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AROAXXXXXXXXXXXXX:production-operator",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/production-operator/production-operator"
}
```

Always verify the active identity before executing administrative commands.

### Configure Region and Profile

```bash
aws configure list
```

Use an explicit profile and Region when working across environments:

```bash
aws sqs list-queues \
  --region ap-south-1 \
  --profile production
```

For repeatable command execution, define shell variables:

```bash
export AWS_PROFILE=production
export AWS_REGION=ap-south-1
export QUEUE_NAME=orders-queue
export ACCOUNT_ID=123456789012
```

Resolve the queue URL:

```bash
QUEUE_URL=$(aws sqs get-queue-url \
  --queue-name "$QUEUE_NAME" \
  --region "$AWS_REGION" \
  --query 'QueueUrl' \
  --output text)
```

Retrieve the queue ARN:

```bash
QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn \
  --region "$AWS_REGION" \
  --query 'Attributes.QueueArn' \
  --output text)
```

These variables reduce accidental operations against the wrong queue.

## Queue Discovery and Configuration

### List All Queues

```bash
aws sqs list-queues \
  --region "$AWS_REGION"
```

Filter queues by name prefix:

```bash
aws sqs list-queues \
  --queue-name-prefix orders \
  --region "$AWS_REGION"
```

Use queue discovery to verify that the expected queue exists in the intended account and Region.

### Retrieve Queue URL

```bash
aws sqs get-queue-url \
  --queue-name "$QUEUE_NAME" \
  --region "$AWS_REGION"
```

For a queue owned by another account:

```bash
aws sqs get-queue-url \
  --queue-name "$QUEUE_NAME" \
  --queue-owner-aws-account-id 222222222222 \
  --region "$AWS_REGION"
```

### Retrieve All Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All \
  --region "$AWS_REGION"
```

Inspect individual attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names \
    QueueArn \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    ApproximateNumberOfMessagesDelayed \
    VisibilityTimeout \
    MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds \
    RedrivePolicy \
    RedriveAllowPolicy \
    KmsMasterKeyId \
    KmsDataKeyReusePeriodSeconds \
  --region "$AWS_REGION"
```

Important attributes:

| Attribute | Diagnostic purpose |
|---|---|
| `QueueArn` | Verify queue identity |
| `ApproximateNumberOfMessages` | Inspect approximate visible backlog |
| `ApproximateNumberOfMessagesNotVisible` | Inspect messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Inspect delayed messages |
| `VisibilityTimeout` | Verify message visibility configuration |
| `MessageRetentionPeriod` | Check message retention |
| `ReceiveMessageWaitTimeSeconds` | Verify long-polling configuration |
| `RedrivePolicy` | Inspect DLQ configuration |
| `RedriveAllowPolicy` | Inspect which source queues can use the DLQ |
| `KmsMasterKeyId` | Identify the configured KMS key |

Queue attributes containing approximate message counts are not transactional snapshots. Use CloudWatch metrics and application-level measurements for operational decisions.

### Inspect Queue Policy

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names Policy \
  --region "$AWS_REGION" \
  --query 'Attributes.Policy' \
  --output text
```

Use this when investigating:
- SNS delivery failures.
- Cross-account access failures.
- `AccessDenied` errors.
- Unexpected external access.

## Message Publishing Diagnostics

### Publish a Test Message

```bash
aws sqs send-message \
  --queue-url "$QUEUE_URL" \
  --message-body '{"event_id":"diagnostic-001","event_type":"health_check"}' \
  --region "$AWS_REGION"
```

A successful response contains a message ID and MD5 digest.

A successful `SendMessage` response means SQS accepted the request. It does not prove that a consumer processed the message.

**Production warning:** Sending diagnostic messages to a production queue can trigger real downstream processing. Use a dedicated diagnostic queue or a controlled test event with an explicit identifier and safe processing behavior.

### Publish a Message with Attributes

```bash
aws sqs send-message \
  --queue-url "$QUEUE_URL" \
  --message-body '{"event_id":"diagnostic-002","event_type":"order_created"}' \
  --message-attributes '{
    "source": {
      "DataType": "String",
      "StringValue": "diagnostic"
    },
    "environment": {
      "DataType": "String",
      "StringValue": "production"
    }
  }' \
  --region "$AWS_REGION"
```

Message attributes can help validate filtering and consumer routing behavior.

### Publish a Batch

```bash
aws sqs send-message-batch \
  --queue-url "$QUEUE_URL" \
  --entries '[
    {
      "Id": "event-1",
      "MessageBody": "{\"event_id\":\"event-1\"}"
    },
    {
      "Id": "event-2",
      "MessageBody": "{\"event_id\":\"event-2\"}"
    }
  ]' \
  --region "$AWS_REGION"
```

Inspect both `Successful` and `Failed` entries.

A successful batch API response does not imply that every entry succeeded. Applications must inspect per-entry results.

## Message Consumption Diagnostics

### Receive Messages

```bash
aws sqs receive-message \
  --queue-url "$QUEUE_URL" \
  --max-number-of-messages 5 \
  --wait-time-seconds 10 \
  --visibility-timeout 30 \
  --attribute-names All \
  --message-attribute-names All \
  --region "$AWS_REGION"
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--max-number-of-messages` | Maximum messages requested per call, up to 10 |
| `--wait-time-seconds` | Enables long polling, up to 20 seconds |
| `--visibility-timeout` | Overrides visibility timeout for received messages |
| `--attribute-names` | Requests system attributes |
| `--message-attribute-names` | Requests custom message attributes |

### Inspect Message Metadata

Useful system attributes include:

- `ApproximateReceiveCount`
- `SentTimestamp`
- `ApproximateFirstReceiveTimestamp`
- `MessageGroupId` for FIFO queues.
- `SequenceNumber` for FIFO queues.

These attributes help diagnose repeated delivery, message age, and FIFO ordering.

### Delete a Diagnostic Message

```bash
aws sqs delete-message \
  --queue-url "$QUEUE_URL" \
  --receipt-handle "<RECEIPT_HANDLE>" \
  --region "$AWS_REGION"
```

Use the receipt handle returned by the receive operation.

A receipt handle identifies a particular receive instance. Do not reuse an old receipt handle after receiving the same message again.

**Important:** Receiving a production message makes it temporarily invisible. Deleting it permanently removes it from the queue. Do not receive or delete production messages during diagnostics without an approved operational procedure.

## Queue Backlog and Health Diagnostics

### Inspect Approximate Queue Counts

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    ApproximateNumberOfMessagesDelayed \
  --region "$AWS_REGION"
```

Interpretation:

| Metric or attribute | Meaning | Possible issue |
|---|---|---|
| Visible messages | Messages available for consumption | Consumer capacity insufficient |
| Not visible messages | Messages currently in flight | Slow processing or stuck workers |
| Delayed messages | Messages not yet available | Delay configuration or scheduled processing |

### Inspect Queue Depth Through CloudWatch

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --start-time "$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Average Maximum \
  --region "$AWS_REGION"
```

CloudWatch SQS metrics are approximate and may be emitted at intervals rather than reflecting every individual message operation.

### Inspect Oldest Message Age

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Average Maximum \
  --region "$AWS_REGION"
```

A growing oldest-message age often indicates that incoming traffic exceeds processing capacity or that consumers are failing.

For standard queues, messages that repeatedly fail and move to a DLQ have specific age semantics: the original enqueue timestamp is retained, while the DLQ's oldest-message metric reflects time since movement. FIFO queues reset the enqueue timestamp when a message moves to a DLQ.

### Inspect In-Flight Messages

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesNotVisible \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --start-time "$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Average Maximum \
  --region "$AWS_REGION"
```

A high in-flight count may indicate:
- Long-running message processing.
- Consumers failing to delete messages.
- Visibility timeout misconfiguration.
- Consumer crashes.
- Insufficient worker concurrency.

Do not interpret a high in-flight count alone as proof of a consumer failure. Compare it with processing duration, receive counts, and deletion rates.

## Visibility Timeout Diagnostics

### Inspect Current Visibility Timeout

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout \
  --region "$AWS_REGION"
```

### Change Visibility Timeout

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes VisibilityTimeout=120 \
  --region "$AWS_REGION"
```

Changing the queue's default visibility timeout affects future receives. It does not retroactively change the visibility timeout of messages already received.

For an individual message:

```bash
aws sqs change-message-visibility \
  --queue-url "$QUEUE_URL" \
  --receipt-handle "<RECEIPT_HANDLE>" \
  --visibility-timeout 120 \
  --region "$AWS_REGION"
```

For production workloads, size visibility timeout according to actual processing duration and retry behavior.

### Inspect Receive Count

Receive a message with system attributes:

```bash
aws sqs receive-message \
  --queue-url "$QUEUE_URL" \
  --max-number-of-messages 1 \
  --message-system-attribute-names ApproximateReceiveCount \
  --wait-time-seconds 5 \
  --region "$AWS_REGION"
```

Repeatedly increasing `ApproximateReceiveCount` can indicate:
- Processing exceptions.
- Worker termination.
- Visibility timeout expiration.
- Failed deletion.
- Downstream dependency failures.

## Dead-Letter Queue Diagnostics

### Inspect Redrive Policy

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names RedrivePolicy \
  --region "$AWS_REGION"
```

The redrive policy contains:
- `deadLetterTargetArn`
- `maxReceiveCount`

### Inspect DLQ Redrive Allow Policy

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names RedriveAllowPolicy \
  --region "$AWS_REGION"
```

Verify:
- The source queue is authorized.
- Source and DLQ queue types match.
- The configured DLQ ARN is correct.
- Retention settings are appropriate.

### Inspect DLQ Message Count

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    ApproximateNumberOfMessagesDelayed \
  --region "$AWS_REGION"
```

### Start Managed Redrive

```bash
aws sqs start-message-move-task \
  --source-arn "$DLQ_ARN" \
  --destination-arn "$QUEUE_ARN" \
  --region "$AWS_REGION"
```

For a DLQ, `--source-arn` identifies the DLQ. The destination ARN identifies the queue to which messages should be moved.

### Inspect Redrive Tasks

```bash
aws sqs list-message-move-tasks \
  --source-arn "$DLQ_ARN" \
  --max-results 10 \
  --region "$AWS_REGION"
```

Inspect:
- Task handle.
- Status.
- Approximate number of messages moved.
- Approximate number of messages to move.
- Failure reason.
- Start and completion timestamps.

### Cancel a Redrive Task

```bash
aws sqs cancel-message-move-task \
  --task-handle "<TASK_HANDLE>" \
  --region "$AWS_REGION"
```

Cancellation does not reverse messages already moved.

**Production warning:** Redrive can rapidly increase destination queue traffic. Use a controlled movement rate where supported and ensure consumer and downstream capacity can handle replayed messages.

## KMS Encryption Diagnostics

### Inspect Queue Encryption Configuration

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names \
    KmsMasterKeyId \
    KmsDataKeyReusePeriodSeconds \
    SqsManagedSseEnabled \
  --region "$AWS_REGION"
```

### Inspect KMS Key Metadata

```bash
aws kms describe-key \
  --key-id alias/orders-queue-key \
  --region "$AWS_REGION"
```

Verify:
- Key ARN.
- Key state.
- Key manager.
- Key usage.
- Region.
- Account.

### Inspect KMS Key Policy

```bash
aws kms get-key-policy \
  --key-id alias/orders-queue-key \
  --policy-name default \
  --region "$AWS_REGION"
```

### Inspect KMS Grants

```bash
aws kms list-grants \
  --key-id alias/orders-queue-key \
  --region "$AWS_REGION"
```

### Inspect KMS API Events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=GenerateDataKey \
  --max-results 20 \
  --region "$AWS_REGION"
```

Repeat for `Decrypt` when investigating decryption failures.

Check both the application role's IAM policy and the KMS key policy. An IAM `Allow` does not automatically override a restrictive key policy.

## IAM and AccessDenied Diagnostics

### Verify Active Identity

```bash
aws sts get-caller-identity
```

### Inspect Attached Role Policies

```bash
aws iam list-attached-role-policies \
  --role-name order-worker-role
```

### Inspect Inline Role Policies

```bash
aws iam list-role-policies \
  --role-name order-worker-role
```

### Inspect a Managed Policy

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::123456789012:policy/order-worker-policy
```

Retrieve a policy version:

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::123456789012:policy/order-worker-policy \
  --version-id v1
```

### Simulate SQS Permissions

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/order-worker-role \
  --action-names \
    sqs:ReceiveMessage \
    sqs:DeleteMessage \
    sqs:GetQueueAttributes \
  --resource-arns "$QUEUE_ARN"
```

### Simulate KMS Permissions

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/order-worker-role \
  --action-names kms:Decrypt kms:GenerateDataKey \
  --resource-arns arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

The IAM policy simulator does not fully evaluate every authorization layer. Validate resource policies, KMS key policies, SCPs, permissions boundaries, session policies, and VPC endpoint policies separately.

## CloudWatch Monitoring and Alarms

### List SQS Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SQS \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --region "$AWS_REGION"
```

### Important SQS Metrics

| Metric | Diagnostic purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Available backlog |
| `ApproximateNumberOfMessagesNotVisible` | In-flight messages |
| `ApproximateNumberOfMessagesDelayed` | Delayed messages |
| `ApproximateAgeOfOldestMessage` | Queue processing delay |
| `NumberOfMessagesSent` | Incoming message volume |
| `NumberOfMessagesReceived` | Receive activity |
| `NumberOfMessagesDeleted` | Successfully acknowledged messages |
| `NumberOfEmptyReceives` | Receive calls returning no messages |

### Create a Queue Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-backlog-high \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --statistic Average \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 1000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region "$AWS_REGION"
```

Thresholds must reflect actual workload characteristics. A backlog of 1,000 messages may be normal for one workload and critical for another.

### Inspect Alarm State

```bash
aws cloudwatch describe-alarms \
  --alarm-names orders-queue-backlog-high \
  --region "$AWS_REGION"
```

### Inspect DLQ Metrics

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 300 \
  --statistics Average Maximum \
  --region "$AWS_REGION"
```

Use the DLQ's actual queue name and account configuration.

## SNS and Lambda Integration Diagnostics

### Inspect SNS Subscriptions

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
  --region "$AWS_REGION"
```

### Inspect SNS Delivery Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --dimensions Name=TopicName,Value=orders-topic \
  --region "$AWS_REGION"
```

Useful metrics:
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`
- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`

### Inspect Lambda Event Source Mappings

```bash
aws lambda list-event-source-mappings \
  --event-source-arn "$QUEUE_ARN" \
  --region "$AWS_REGION"
```

Inspect a specific mapping:

```bash
aws lambda get-event-source-mapping \
  --uuid "<EVENT_SOURCE_MAPPING_UUID>" \
  --region "$AWS_REGION"
```

Check:
- Mapping state.
- Last processing result.
- Batch size.
- Maximum batching window.
- Function ARN.
- Queue ARN.
- Error details where available.

### Inspect Lambda Errors

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=orders-consumer \
  --start-time "$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Sum \
  --region "$AWS_REGION"
```

Correlate Lambda errors with SQS backlog and DLQ metrics to identify whether the failure originates in polling, application execution, or downstream processing.

## CloudTrail Diagnostics

### Search SQS API Events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sqs.amazonaws.com \
  --max-results 50 \
  --region "$AWS_REGION"
```

### Search KMS API Events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
  --max-results 50 \
  --region "$AWS_REGION"
```

### Search Queue Configuration Changes

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=SetQueueAttributes \
  --max-results 20 \
  --region "$AWS_REGION"
```

CloudTrail event availability depends on event type and configuration. Do not assume every SQS message-level operation is recorded as a management event.

Use application logs and CloudWatch metrics alongside CloudTrail when investigating message delivery and processing behavior.

## Operational Configuration Commands

### Update Visibility Timeout

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes VisibilityTimeout=120 \
  --region "$AWS_REGION"
```

### Enable Long Polling

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes ReceiveMessageWaitTimeSeconds=20 \
  --region "$AWS_REGION"
```

Long polling reduces empty receives and unnecessary API calls.

### Update Message Retention

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes MessageRetentionPeriod=1209600 \
  --region "$AWS_REGION"
```

The value is expressed in seconds. Confirm the required retention period and service constraints before changing production configuration.

### Purge a Queue

```bash
aws sqs purge-queue \
  --queue-url "$QUEUE_URL" \
  --region "$AWS_REGION"
```

<badge color="danger">Destructive operation</badge>

Purging removes all messages from the queue, including messages currently in flight. The operation cannot be reversed.

Use only with explicit approval and a verified operational runbook.

## Production Diagnostic Workflow

Use a consistent investigation sequence during incidents.

```mermaid
flowchart TD
    A["SQS Incident"] --> B["Verify AWS identity and Region"]
    B --> C["Resolve queue URL and ARN"]
    C --> D["Inspect queue attributes"]
    D --> E["Inspect visible and in-flight messages"]
    E --> F["Check oldest message age and CloudWatch metrics"]
    F --> G{"Messages accumulating?"}
    G -->|Yes| H["Inspect consumer health and processing errors"]
    G -->|No| I["Inspect producer and delivery activity"]
    H --> J["Check visibility timeout and receive count"]
    I --> K["Check publishing permissions and delivery"]
    J --> L["Inspect DLQ and redrive configuration"]
    K --> M["Inspect IAM, queue policy and KMS"]
    L --> M
    M --> N["Apply controlled remediation"]
    N --> O["Verify recovery using metrics and application logs"]
```

### Incident Investigation Checklist

| Priority | Diagnostic action | Objective |
|---|---|---|
| P0 | Verify caller identity | Prevent wrong-account operations |
| P0 | Verify Region and queue ARN | Confirm target resource |
| P0 | Inspect queue backlog | Establish impact |
| P1 | Inspect oldest message age | Measure processing delay |
| P1 | Inspect consumer health | Identify processing failures |
| P1 | Inspect DLQ | Identify repeated failures |
| P1 | Inspect IAM and KMS | Diagnose authorization failures |
| P2 | Inspect CloudTrail | Identify configuration and API failures |
| P2 | Review queue configuration | Identify operational misconfiguration |
| P2 | Validate recovery | Confirm normal processing resumes |

## Production Safety Guidelines

Diagnostic commands can change message state or affect downstream services.

Use these safeguards:

- Verify AWS account, Region, and caller identity before every administrative operation.
- Prefer read-only commands during initial investigation.
- Do not consume production messages merely to inspect their contents.
- Do not delete messages unless processing and ownership are understood.
- Never run `purge-queue` without explicit approval.
- Avoid changing visibility timeout during an incident without evaluating consumer behavior.
- Use controlled DLQ redrive rates.
- Protect KMS key policies and queue policies from accidental replacement.
- Avoid logging message bodies containing credentials or sensitive business data.
- Record configuration changes and correlate them with incident timelines.

For recurring operations, use reviewed scripts or infrastructure-as-code workflows rather than manually repeating high-impact CLI commands.

## Key Takeaways

- Verify the active AWS identity, account, Region, queue URL, and queue ARN before executing production commands.
- Use queue attributes and CloudWatch metrics together to diagnose backlog, in-flight messages, processing delays, and consumer failures.
- Treat receive, delete, purge, and redrive commands as state-changing operations with explicit production safeguards.
- Investigate SQS, IAM, KMS, SNS, Lambda, and CloudTrail together when diagnosing integration failures.
- Validate recovery through message processing, queue metrics, application logs, and DLQ behavior rather than relying on a successful API response alone.