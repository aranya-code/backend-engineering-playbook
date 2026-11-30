# 05- Queue Attributes and Redrive Commands

## Overview

Amazon Simple Queue Service (Amazon SQS) queue attributes control message delivery, retention, visibility, encryption, access policies, and failure handling. Redrive configuration determines how messages that repeatedly fail processing are moved from a source queue to a dead-letter queue (DLQ).

These settings directly affect reliability, throughput, operational recovery, and security in distributed backend systems.

AWS CLI provides commands to inspect and modify queue attributes, configure dead-letter queues, control which source queues can use a DLQ, and recover messages through redrive operations.

This document covers:

- Inspecting and updating queue attributes.
- Configuring message retention, visibility, delay, and long polling.
- Understanding redrive policies and dead-letter queues.
- Configuring redrive allow policies.
- Inspecting and managing message move tasks.
- Recovering failed messages safely.
- Applying production reliability and security practices.

## Queue Attributes

### What Are Queue Attributes?

Queue attributes are configuration properties associated with an SQS queue.

They determine how SQS stores, delivers, protects, and manages messages.

Examples include:

- Visibility timeout.
- Message retention period.
- Delivery delay.
- Maximum message size.
- Long-polling duration.
- Server-side encryption.
- Queue resource policy.
- Dead-letter queue configuration.

Queue attributes can be configured during queue creation or modified later.

### Retrieve All Queue Attributes

Use `get-queue-attributes` to inspect the complete queue configuration.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "ApproximateNumberOfMessages": "12",
        "ApproximateNumberOfMessagesNotVisible": "4",
        "ApproximateNumberOfMessagesDelayed": "0",
        "VisibilityTimeout": "120",
        "MessageRetentionPeriod": "604800",
        "MaximumMessageSize": "262144",
        "DelaySeconds": "0",
        "ReceiveMessageWaitTimeSeconds": "20",
        "QueueArn": "arn:aws:sqs:ap-south-1:123456789012:orders-processing",
        "SqsManagedSseEnabled": "true"
    }
}
```

### Retrieve Selected Attributes

Request only the attributes required for a specific operational task.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        VisibilityTimeout \
        MessageRetentionPeriod \
        DelaySeconds \
        ReceiveMessageWaitTimeSeconds \
        MaximumMessageSize \
    --region ap-south-1
```

### Common Queue Attributes

| Attribute | Purpose | Supported range or behavior |
|---|---|---|
| `VisibilityTimeout` | Hides received messages temporarily | 0–43,200 seconds |
| `MessageRetentionPeriod` | Controls message retention | 60–1,209,600 seconds |
| `DelaySeconds` | Delays initial message delivery | 0–900 seconds |
| `MaximumMessageSize` | Maximum message body size | Up to 1 MiB |
| `ReceiveMessageWaitTimeSeconds` | Default long-polling duration | 0–20 seconds |
| `RedrivePolicy` | Defines the DLQ and maximum receive count | JSON policy |
| `RedriveAllowPolicy` | Controls which source queues can use this queue as a DLQ | JSON policy |
| `Policy` | Queue resource-based access policy | JSON policy |
| `KmsMasterKeyId` | KMS key used for encryption | Key ID, ARN, or alias |
| `KmsDataKeyReusePeriodSeconds` | Data-key reuse interval | 60–86,400 seconds |
| `SqsManagedSseEnabled` | Enables SQS-managed server-side encryption | Boolean |
| `FifoQueue` | Identifies a FIFO queue | Boolean |
| `ContentBasedDeduplication` | Enables content-based FIFO deduplication | Boolean |

Some attributes are specific to FIFO queues or encryption configurations.

### Update Queue Attributes

Use `set-queue-attributes` to modify selected attributes.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "VisibilityTimeout": "180",
        "MessageRetentionPeriod": "604800",
        "ReceiveMessageWaitTimeSeconds": "20",
        "DelaySeconds": "0"
    }' \
    --region ap-south-1
```

The operation updates the specified attributes. Attributes not included in the request remain unchanged.

Important considerations:

- Attribute values are supplied as strings.
- The request does not merge JSON policy documents internally.
- Some changes can take time to propagate.
- Queue configuration should be version-controlled.
- Validate the resulting attributes after updates.

## Message Retention Configuration

### What Is Message Retention?

Message retention determines how long SQS retains a message if it is not deleted.

The default retention period is four days. The supported range is 60 seconds to 14 days.

Use longer retention periods when consumers may be temporarily unavailable or when the application requires additional recovery time.

### Inspect Message Retention

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names MessageRetentionPeriod \
    --region ap-south-1
```

### Update Message Retention

Set retention to seven days:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "MessageRetentionPeriod": "604800"
    }' \
    --region ap-south-1
```

Set retention to 14 days:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "MessageRetentionPeriod": "1209600"
    }' \
    --region ap-south-1
```

Production considerations:

- Longer retention provides more recovery time.
- Retention does not replace a DLQ.
- Messages are automatically removed after their retention period expires.
- Changing the retention period can affect messages already in the queue.
- Retention should reflect the business recovery requirements and operational capacity.

For FIFO queues, the enqueue timestamp is not reset when a message moves to a DLQ. For Standard queues, the enqueue timestamp is reset when a message moves to a DLQ, which affects how retention is calculated.

## Visibility Timeout Configuration

Visibility timeout controls how long a received message remains invisible to other consumers.

### Inspect Visibility Timeout

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout \
    --region ap-south-1
```

### Update Visibility Timeout

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "VisibilityTimeout": "180"
    }' \
    --region ap-south-1
```

A suitable timeout should account for:

- Normal message processing duration.
- Downstream API latency.
- Database transaction duration.
- Worker concurrency.
- Retry and recovery behavior.

For long-running tasks, extend visibility through `change-message-visibility` rather than setting an unnecessarily large default timeout.

A visibility timeout does not guarantee exactly-once processing. Standard queues provide at-least-once delivery, so consumers must be idempotent.

## Delivery Delay and Long Polling

### Update Queue Delivery Delay

`DelaySeconds` controls how long newly sent messages remain unavailable before initial delivery.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "DelaySeconds": "30"
    }' \
    --region ap-south-1
```

The supported range is 0–900 seconds.

Queue-level delay applies to messages sent after the configuration takes effect. It is different from visibility timeout, which applies after a message is received.

FIFO queues do not support per-message timers. Their delivery delay is configured at the queue level.

### Update Long-Polling Configuration

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region ap-south-1
```

Long polling reduces empty receive responses by allowing SQS to wait for messages.

The maximum duration is 20 seconds.

For continuously running consumers, long polling generally reduces unnecessary API requests and improves request efficiency.

## Dead-Letter Queues

### What Is a Dead-Letter Queue?

A dead-letter queue is an SQS queue used to isolate messages that cannot be successfully processed by a source queue's consumers.

When a message is received repeatedly without successful deletion, its receive count increases. Once the configured maximum receive count is exceeded, SQS moves the message to the configured DLQ according to the redrive policy.

A DLQ separates problematic messages from normal processing.

### Why Dead-Letter Queues Are Important

Without a DLQ, a poison message can repeatedly consume worker capacity.

Examples include:

- Invalid JSON payloads.
- Unsupported event schema versions.
- Missing business identifiers.
- Permanent validation failures.
- Repeated downstream processing failures.
- Application defects affecting a specific message type.

A DLQ allows engineers to inspect and recover these messages independently.

### DLQ Architecture

```mermaid
flowchart TD
    P["Producer"] --> Q["Source SQS Queue"]
    Q --> W["Consumer Workers"]
    W --> R{"Processing successful?"}
    R -->|Yes| D["Delete Message"]
    R -->|No| V["Visibility Timeout Expires"]
    V --> Q
    Q -->|Receive count exceeds limit| DLQ["Dead-Letter Queue"]
    DLQ --> I["Investigation"]
    I --> F["Fix underlying failure"]
    F --> RD["Redrive Messages"]
    RD --> Q
```

The source queue and DLQ should normally be in the same AWS account and Region. SQS requires the DLQ type to match the source queue type: Standard queues use Standard DLQs, and FIFO queues use FIFO DLQs.

## Create a Dead-Letter Queue

Create a Standard DLQ:

```bash
aws sqs create-queue \
    --queue-name orders-processing-dlq \
    --region ap-south-1
```

Create a FIFO DLQ:

```bash
aws sqs create-queue \
    --queue-name orders-processing-dlq.fifo \
    --attributes '{
        "FifoQueue": "true"
    }' \
    --region ap-south-1
```

Retrieve the DLQ URL:

```bash
DLQ_URL=$(aws sqs get-queue-url \
    --queue-name orders-processing-dlq \
    --query 'QueueUrl' \
    --output text \
    --region ap-south-1)
```

Retrieve its ARN:

```bash
DLQ_ARN=$(aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region ap-south-1)
```

The DLQ ARN is required when configuring the source queue's redrive policy.

## Redrive Policy

### What Is a Redrive Policy?

A redrive policy defines how SQS moves repeatedly received messages from a source queue to a DLQ.

It contains two important fields:

| Field | Description |
|---|---|
| `deadLetterTargetArn` | ARN of the destination DLQ |
| `maxReceiveCount` | Maximum receive count before the message is moved to the DLQ |

The maximum receive count should be selected based on the application's retry behavior.

### Configure a Redrive Policy

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes "{
        \"RedrivePolicy\": \"{\\\"deadLetterTargetArn\\\":\\\"$DLQ_ARN\\\",\\\"maxReceiveCount\\\":\\\"5\\\"}\"
    }" \
    --region ap-south-1
```

This configures the source queue to use the specified DLQ with a maximum receive count of five.

### Verify the Redrive Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq\",\"maxReceiveCount\":\"5\"}"
    }
}
```

The `RedrivePolicy` value is itself a JSON document represented as a string inside the response.

### Choose Maximum Receive Count

The maximum receive count determines how many receives are permitted before SQS moves a message to the DLQ.

Example configuration:

```json
{
    "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq",
    "maxReceiveCount": "5"
}
```

Consider:

- Whether failures are transient or permanent.
- How long a worker takes to process a message.
- Whether downstream services have retry windows.
- Whether repeated attempts can create side effects.
- How quickly operators can investigate failed messages.

A very low receive count can move recoverable messages to the DLQ prematurely. A very high count can waste processing capacity and delay investigation.

SQS receive counts are not equivalent to application-level business retry counts. A message can be received without being fully processed.

## Redrive Allow Policy

### What Is a Redrive Allow Policy?

A redrive allow policy controls which source queues are permitted to use a queue as a DLQ.

It is configured on the destination DLQ through the `RedriveAllowPolicy` attribute.

This provides an additional control over which queues can designate a particular queue as their dead-letter destination.

Supported permission modes include:

| Mode | Description |
|---|---|
| `allowAll` | Any source queue in the same account and Region can use the DLQ |
| `denyAll` | No source queue can use the DLQ |
| `byQueue` | Only explicitly listed source queue ARNs can use the DLQ |

The default behavior is `allowAll` when no redrive allow policy is configured.

### Allow All Source Queues

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes '{
        "RedriveAllowPolicy": "{\"redrivePermission\":\"allowAll\"}"
    }' \
    --region ap-south-1
```

This allows source queues in the same account and Region to use the DLQ.

### Restrict Access to Specific Source Queues

Use `byQueue` when a DLQ should accept messages from only a defined set of source queues.

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes "{
        \"RedriveAllowPolicy\": \"{\\\"redrivePermission\\\":\\\"byQueue\\\",\\\"sourceQueueArns\\\":[\\\"$QUEUE_ARN\\\"]}\"
    }" \
    --region ap-south-1
```

The `sourceQueueArns` list supports up to 10 source queue ARNs.

This is useful when multiple applications share an account but must keep failure handling isolated.

### Deny All Source Queues

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes '{
        "RedriveAllowPolicy": "{\"redrivePermission\":\"denyAll\"}"
    }' \
    --region ap-south-1
```

Use this when the DLQ should not be available for new source-queue associations.

### Inspect the Redrive Allow Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names RedriveAllowPolicy \
    --region ap-south-1
```

Changing a DLQ's redrive allow policy does not automatically change the redrive policy configured on source queues.

## Remove a Redrive Policy

To disable the source queue's DLQ association, set the `RedrivePolicy` attribute to an empty value.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "RedrivePolicy": ""
    }' \
    --region ap-south-1
```

Verify the result:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region ap-south-1
```

Removing a redrive policy does not delete the DLQ or its existing messages.

Before removing the association, confirm that the change does not leave repeatedly failing messages without an appropriate recovery strategy.

## Message Redrive and Recovery

### What Is Message Redrive?

Redrive is the process of moving messages from a DLQ back into a source queue or another supported destination queue.

It is useful after the underlying processing problem has been fixed.

Examples:

- A consumer deployment introduced a defect that has now been corrected.
- A downstream API was unavailable for an extended period.
- A message schema issue has been resolved.
- A database migration has restored compatibility.

Do not redrive messages until the root cause has been understood.

### Start a Message Move Task

SQS supports managed message movement through `start-message-move-task`.

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$QUEUE_ARN" \
    --region ap-south-1
```

SQS returns a task handle.

Example response:

```json
{
    "TaskHandle": "example-task-handle"
}
```

The destination can be:
- The original source queue.
- Another supported SQS queue.
- An SQS queue in the same account and Region, subject to service constraints.

When using a custom destination queue, ensure that its queue type is compatible with the source DLQ.

### Start Redrive with a Custom Destination

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$RECOVERY_QUEUE_ARN" \
    --region ap-south-1
```

This is useful when recovered messages should be processed through a separate queue or a controlled migration workflow.

### Start Redrive with a Maximum Message Rate

The managed redrive operation supports an optional maximum message movement rate.

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$QUEUE_ARN" \
    --max-number-of-messages-per-second 50 \
    --region ap-south-1
```

The configured rate is a maximum, not a guaranteed processing rate.

Use a controlled rate to avoid overwhelming consumers or downstream systems when many messages are being recovered.

### List Message Move Tasks

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --max-results 10 \
    --region ap-south-1
```

The response provides task details such as:

- Task handle.
- Source ARN.
- Destination ARN.
- Status.
- Approximate number of messages moved.
- Approximate number of messages to move.
- Failure information, when available.

### Inspect a Redrive Task

Use the task details returned by `list-message-move-tasks` to monitor the operation.

Example response structure:

```json
{
    "Results": [
        {
            "TaskHandle": "example-task-handle",
            "Status": "RUNNING",
            "SourceArn": "arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq",
            "DestinationArn": "arn:aws:sqs:ap-south-1:123456789012:orders-processing",
            "ApproximateNumberOfMessagesMoved": 120,
            "ApproximateNumberOfMessagesToMove": 500
        }
    ]
}
```

The counts are approximate.

Task states can include:

| Status | Description |
|---|---|
| `RUNNING` | Message movement is in progress |
| `COMPLETED` | Message movement completed |
| `CANCELLING` | Cancellation is in progress |
| `CANCELLED` | Task was cancelled |
| `FAILED` | Task failed |

### Cancel a Message Move Task

```bash
aws sqs cancel-message-move-task \
    --task-handle "$TASK_HANDLE" \
    --region ap-south-1
```

Cancellation is useful when:
- The destination queue is incorrect.
- Consumers are overloaded.
- The original processing defect has returned.
- The recovery operation must be paused.

Cancellation does not reverse messages that have already been moved.

## Manual DLQ Inspection and Recovery

Managed redrive is generally preferable for bulk recovery. Manual processing can still be useful for inspecting or selectively handling individual messages.

### Receive DLQ Messages

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-attribute-names All \
    --message-system-attribute-names All \
    --region ap-south-1
```

Inspect:
- Message body.
- Event identifier.
- Message attributes.
- Approximate receive count.
- Original event timestamp.
- Application correlation identifiers.

### Send a Recovered Message to Another Queue

After investigation, a message can be republished to a recovery queue.

```bash
aws sqs send-message \
    --queue-url "$RECOVERY_QUEUE_URL" \
    --message-body "$MESSAGE_BODY" \
    --region ap-south-1
```

For FIFO queues, include the required message group and deduplication identifiers.

Manual republishing requires careful acknowledgment handling. If the destination send succeeds but deletion from the DLQ fails, the message may be recovered more than once.

Use application-level idempotency to protect against duplicate recovery.

### Delete a DLQ Message After Successful Recovery

```bash
aws sqs delete-message \
    --queue-url "$DLQ_URL" \
    --receipt-handle "$DLQ_RECEIPT_HANDLE" \
    --region ap-south-1
```

Only delete the DLQ message after the recovery operation has been confirmed.

## Queue Policy and Redrive Security

Queue policies and redrive policies serve different purposes.

| Policy | Purpose |
|---|---|
| IAM identity policy | Controls what an IAM principal can do |
| Queue resource policy | Controls access to the queue |
| Redrive policy | Defines where repeatedly received messages are moved |
| Redrive allow policy | Controls which source queues can use a queue as a DLQ |
| KMS key policy | Controls access to the encryption key |

A redrive allow policy does not grant permission to receive, send, delete, or move messages.

### Required Permissions

Common permissions for queue and redrive administration include:

| Operation | IAM permission |
|---|---|
| Inspect queue attributes | `sqs:GetQueueAttributes` |
| Update queue attributes | `sqs:SetQueueAttributes` |
| Receive DLQ messages | `sqs:ReceiveMessage` |
| Delete DLQ messages | `sqs:DeleteMessage` |
| Send recovered messages | `sqs:SendMessage` |
| Start message movement | `sqs:StartMessageMoveTask` |
| Inspect move tasks | `sqs:ListMessageMoveTasks` |
| Cancel move tasks | `sqs:CancelMessageMoveTask` |

Exact permissions depend on the operation, source queue, destination queue, and encryption configuration.

For KMS-encrypted queues, the relevant KMS permissions and key policies must also allow the operation.

### Least-Privilege Administration

Separate routine consumer permissions from queue administration permissions.

Application consumers generally need:
- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:ChangeMessageVisibility`
- `sqs:GetQueueAttributes`

Queue administrators may additionally need:
- `sqs:SetQueueAttributes`
- `sqs:StartMessageMoveTask`
- `sqs:ListMessageMoveTasks`
- `sqs:CancelMessageMoveTask`

Avoid granting all SQS actions to ordinary application roles.

## Queue Attribute Configuration Through JSON Files

For repeatable deployments, maintain queue attributes in version-controlled configuration files.

Example `source-queue-attributes.json`:

```json
{
    "VisibilityTimeout": "180",
    "MessageRetentionPeriod": "604800",
    "ReceiveMessageWaitTimeSeconds": "20",
    "DelaySeconds": "0",
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq\",\"maxReceiveCount\":\"5\"}"
}
```

Apply the configuration:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes file://source-queue-attributes.json \
    --region ap-south-1
```

For the DLQ, maintain a separate configuration file.

Example `dlq-attributes.json`:

```json
{
    "MessageRetentionPeriod": "1209600",
    "ReceiveMessageWaitTimeSeconds": "20",
    "RedriveAllowPolicy": "{\"redrivePermission\":\"byQueue\",\"sourceQueueArns\":[\"arn:aws:sqs:ap-south-1:123456789012:orders-processing\"]}"
}
```

Apply the DLQ configuration:

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes file://dlq-attributes.json \
    --region ap-south-1
```

Keep source queue and DLQ configuration separate. This makes the relationship explicit and reduces accidental policy replacement.

For production environments, infrastructure as code should be the source of truth rather than ad hoc CLI updates.

## Boto3 Queue Attributes and Redrive Operations

Python automation can manage queue configuration and redrive workflows through Boto3.

### Inspect Queue Attributes

```python
import boto3

session = boto3.Session(region_name="ap-south-1")
sqs = session.client("sqs")

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"

response = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=["All"],
)

attributes = response["Attributes"]

print(attributes.get("VisibilityTimeout"))
print(attributes.get("MessageRetentionPeriod"))
print(attributes.get("RedrivePolicy"))
```

### Update Redrive Policy

```python
import json

dlq_arn = "arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq"

redrive_policy = {
    "deadLetterTargetArn": dlq_arn,
    "maxReceiveCount": "5",
}

sqs.set_queue_attributes(
    QueueUrl=queue_url,
    Attributes={
        "RedrivePolicy": json.dumps(redrive_policy),
    },
)
```

### Configure Redrive Allow Policy

```python
import json

source_queue_arn = (
    "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
)

allow_policy = {
    "redrivePermission": "byQueue",
    "sourceQueueArns": [source_queue_arn],
}

sqs.set_queue_attributes(
    QueueUrl=dlq_url,
    Attributes={
        "RedriveAllowPolicy": json.dumps(allow_policy),
    },
)
```

### Start a Message Move Task

```python
response = sqs.start_message_move_task(
    SourceArn=dlq_arn,
    DestinationArn=queue_arn,
    MaxNumberOfMessagesPerSecond=50,
)

task_handle = response["TaskHandle"]

print(task_handle)
```

### Inspect Message Move Tasks

```python
response = sqs.list_message_move_tasks(
    SourceArn=dlq_arn,
    MaxResults=10,
)

for task in response.get("Results", []):
    print(
        task["TaskHandle"],
        task["Status"],
        task.get("ApproximateNumberOfMessagesMoved"),
    )
```

### Cancel a Message Move Task

```python
sqs.cancel_message_move_task(
    TaskHandle=task_handle,
)
```

For production automation, use explicit approval and audit controls before starting or cancelling bulk redrive operations.

## Monitoring Queue and DLQ Health

A DLQ is useful only when failed messages are detected and investigated.

Monitor both source and destination queues.

| Metric | Queue | Operational meaning |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Source queue | Messages waiting for consumers |
| `ApproximateNumberOfMessagesNotVisible` | Source queue | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Source queue | Indicates processing backlog |
| `ApproximateNumberOfMessagesVisible` | DLQ | Messages requiring investigation |
| `ApproximateAgeOfOldestMessage` | DLQ | Age of the oldest failed message |
| `NumberOfMessagesSent` | Source and DLQ | Message publishing activity |
| `NumberOfMessagesDeleted` | Source queue | Message deletion activity |

Recommended alarms:

- DLQ visible message count greater than zero.
- Source queue oldest-message age above the processing SLA.
- Source queue visible message count continuously increasing.
- In-flight message count unexpectedly high.
- DLQ age approaching its retention limit.

Queue metrics are approximate and may be delayed. Combine them with application-level processing metrics.

### Inspect DLQ Message Counts

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region ap-south-1
```

A nonzero DLQ depth should trigger investigation according to the application's operational policy.

Do not automatically assume every DLQ message is a permanent failure. Some messages may have failed because of temporary infrastructure or dependency problems.

## Common Mistakes and Production Pitfalls

### Using the Wrong Queue Type for a DLQ

A Standard source queue requires a Standard DLQ. A FIFO source queue requires a FIFO DLQ.

Create compatible queues before configuring the redrive policy.

### Setting an Inappropriate Maximum Receive Count

A low value can move transient failures to the DLQ prematurely. A high value can cause repeated processing attempts without resolving permanent failures.

Choose the value based on processing behavior and retry strategy.

### Confusing Redrive Policy and Redrive Allow Policy

The source queue's `RedrivePolicy` specifies the destination DLQ and receive-count threshold.

The destination queue's `RedriveAllowPolicy` controls which source queues may use it.

Configure both when restricted DLQ association is required.

### Assuming DLQ Messages Are Automatically Reprocessed

Messages moved to a DLQ remain there until explicitly handled, redriven, or removed.

Implement monitoring and an operational recovery process.

### Redriving Before Fixing the Root Cause

Moving messages back to a broken source queue causes repeated failures.

Verify the application fix, dependency health, and schema compatibility before recovery.

### Redriving Too Many Messages at Once

A large redrive can overwhelm workers, databases, or external APIs.

Use a controlled message movement rate and monitor downstream capacity.

### Overwriting Queue Policies

The `Policy`, `RedrivePolicy`, and `RedriveAllowPolicy` attributes contain complete policy documents.

When updating them, supply the complete intended JSON value. Do not assume SQS merges individual policy statements.

### Ignoring DLQ Retention

Messages in a DLQ can expire according to its retention configuration.

Choose a retention period that provides enough time for detection, investigation, and recovery.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. For FIFO queues, the enqueue timestamp is reset when it moves.

### Treating Redrive as a Transaction

Managed redrive moves messages asynchronously. It does not create an atomic transaction across the DLQ, destination queue, and business database.

Consumers must remain idempotent during recovery.

## Production Best Practices

- Configure a DLQ for queues that process business-critical workloads.
- Select a maximum receive count based on realistic retry behavior.
- Keep source queue and DLQ types compatible.
- Restrict DLQ associations with `RedriveAllowPolicy` when multiple applications share an account.
- Monitor DLQ depth and oldest-message age.
- Alert on DLQ messages rather than relying on manual inspection.
- Investigate the underlying failure before redriving.
- Use managed message move tasks for bulk recovery.
- Control redrive rate to protect downstream services.
- Validate recovered messages through application-level idempotency.
- Set DLQ retention long enough for operational investigation.
- Manage queue attributes through Terraform or another infrastructure-as-code tool.
- Separate queue administration permissions from application consumer permissions.
- Record redrive operations and require approval for high-impact production recovery.

## Key Takeaways

- Queue attributes control SQS delivery, retention, visibility, encryption, and operational behavior; inspect and update them with `get-queue-attributes` and `set-queue-attributes`.
- A source queue's `RedrivePolicy` defines its DLQ and maximum receive count, while the DLQ's `RedriveAllowPolicy` controls permitted source queues.
- Dead-letter queues isolate repeatedly failing messages and provide a controlled path for investigation and recovery.
- Use managed message move tasks for bulk redrive, control the movement rate, and verify the underlying processing failure has been resolved.
- Monitor DLQ depth and age, maintain idempotent consumers, and manage queue configuration through infrastructure as code.