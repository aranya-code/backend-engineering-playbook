# 02- Queue Creation and Management Commands

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service used to decouple application components and distribute asynchronous workloads. AWS CLI provides commands to create, inspect, configure, secure, and delete SQS queues.

Queue creation and management are foundational operational tasks. Queue configuration directly affects message retention, delivery latency, throughput, visibility, failure handling, security, and cost.

This document covers the AWS CLI commands required to manage SQS queues, with practical examples for backend services, distributed workers, and production deployments.

## SQS Queue Types

SQS supports two queue types: Standard and FIFO.

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| Message ordering | Best-effort ordering | Strict ordering within a message group |
| Delivery semantics | At-least-once | Exactly-once processing is not guaranteed; deduplication reduces duplicate sends |
| Throughput | High, virtually unlimited | Higher throughput with configured batching and deduplication options |
| Message deduplication | Application-managed | Built-in deduplication |
| Message groups | Not supported | Required for message-level ordering |
| Queue name suffix | None | Must end with `.fifo` |
| Typical use cases | Background jobs, event processing, notifications | Ordered workflows, financial transaction sequences, entity-specific processing |

### Standard Queues

Standard queues provide high throughput and at-least-once delivery. Messages may occasionally be delivered more than once or in a different order.

Use Standard queues when:
- High throughput is important.
- Strict ordering is unnecessary.
- Consumers can safely process duplicate messages.
- Workloads involve independent background jobs or event processing.

### FIFO Queues

FIFO queues preserve ordering within each message group and support message deduplication.

Use FIFO queues when:
- Events for a specific entity must be processed in order.
- Duplicate message submissions need to be suppressed.
- Business workflows depend on ordered state transitions.

A FIFO queue does not automatically guarantee exactly-once business processing. Consumers can still execute side effects more than once if they process a message successfully but fail before deleting it.

Use application-level idempotency even when FIFO deduplication is enabled.

## Prerequisites

Verify that AWS CLI is installed and configured.

```bash
aws --version
```

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

Check the configured Region:

```bash
aws configure get region
```

Set a Region explicitly when necessary:

```bash
export AWS_REGION=ap-south-1
```

For Windows PowerShell:

```powershell
$env:AWS_REGION = "ap-south-1"
```

Use a named profile when working with multiple AWS accounts:

```bash
aws sts get-caller-identity --profile development
```

The examples use:

```text
Region: ap-south-1
Queue: orders-processing
Account: 123456789012
```

Replace these values with the actual deployment configuration.

## Queue Creation Commands

### Create a Standard Queue

Use `create-queue` to create a Standard queue.

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --region ap-south-1
```

Example response:

```json
{
    "QueueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"
}
```

The returned Queue URL identifies the queue and is used by subsequent SQS operations.

Capture the Queue URL in a shell variable:

```bash
QUEUE_URL=$(aws sqs create-queue \
    --queue-name orders-processing \
    --region ap-south-1 \
    --query 'QueueUrl' \
    --output text)

echo "$QUEUE_URL"
```

PowerShell equivalent:

```powershell
$QUEUE_URL = aws sqs create-queue `
    --queue-name orders-processing `
    --region ap-south-1 `
    --query 'QueueUrl' `
    --output text

Write-Output $QUEUE_URL
```

### Create a FIFO Queue

FIFO queue names must end with `.fifo`.

```bash
aws sqs create-queue \
    --queue-name orders-processing.fifo \
    --attributes FifoQueue=true \
    --region ap-south-1
```

For a FIFO queue, `FifoQueue=true` is mandatory.

### Create a FIFO Queue with Content-Based Deduplication

Content-based deduplication allows SQS to generate a deduplication identifier from the message body.

```bash
aws sqs create-queue \
    --queue-name orders-processing.fifo \
    --attributes '{
        "FifoQueue": "true",
        "ContentBasedDeduplication": "true"
    }' \
    --region ap-south-1
```

When content-based deduplication is enabled, SQS calculates a SHA-256 hash of the message body to generate the deduplication identifier.

Message attributes are not included in this hash.

If two messages have identical bodies but different message attributes, they can still be treated as duplicates during the deduplication interval.

Use an explicit `MessageDeduplicationId` when deduplication must account for application-specific business identifiers.

### Create a Queue with Custom Attributes

Queue attributes control retention, visibility, delivery delay, message size, long polling, and other behavior.

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --attributes '{
        "VisibilityTimeout": "120",
        "MessageRetentionPeriod": "345600",
        "DelaySeconds": "0",
        "MaximumMessageSize": "262144",
        "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region ap-south-1
```

The example configures:

| Attribute | Value | Purpose |
|---|---:|---|
| `VisibilityTimeout` | 120 seconds | Time a received message remains invisible to other consumers |
| `MessageRetentionPeriod` | 345600 seconds | Retain messages for four days |
| `DelaySeconds` | 0 seconds | Deliver messages without an additional queue-level delay |
| `MaximumMessageSize` | 262144 bytes | Maximum supported message size |
| `ReceiveMessageWaitTimeSeconds` | 20 seconds | Enable maximum-duration long polling |

SQS queue attributes are configured as string values, including numeric values and Boolean settings.

### Create a Queue with Server-Side Encryption

SQS supports server-side encryption using SQS-managed encryption keys and AWS KMS keys.

Enable SQS-managed encryption:

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --attributes '{
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

Enable AWS KMS encryption:

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --attributes '{
        "KmsMasterKeyId": "alias/aws/sqs",
        "KmsDataKeyReusePeriodSeconds": "300"
    }' \
    --region ap-south-1
```

For a customer-managed KMS key:

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --attributes '{
        "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
        "KmsDataKeyReusePeriodSeconds": "300"
    }' \
    --region ap-south-1
```

Production considerations:
- The KMS key must be available in the same Region as the queue.
- The producer and consumer identities may need appropriate KMS permissions depending on the integration and encryption configuration.
- Customer-managed keys provide control over key policies, rotation, and auditability.
- SQS-managed encryption reduces key-management overhead.
- Encryption at rest does not replace TLS protection for requests in transit.

### Create a Queue with Multiple Configuration Attributes

Queue attributes can be combined in a single request.

```bash
aws sqs create-queue \
    --queue-name orders-processing \
    --attributes '{
        "VisibilityTimeout": "120",
        "MessageRetentionPeriod": "345600",
        "ReceiveMessageWaitTimeSeconds": "20",
        "DelaySeconds": "0",
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

This approach is useful for repeatable environment provisioning.

Queue attributes supplied during creation should represent the intended initial configuration. Use infrastructure as code for configuration that must remain consistent across environments.

## Queue Naming and Configuration Constraints

Queue names are part of the queue's identity and should follow a consistent naming convention.

Example:

```text
<application>-<environment>-<purpose>
```

Examples:

```text
orders-production-processing
orders-staging-processing
payments-production-reconciliation.fifo
```

FIFO examples:

```text
orders-production-processing.fifo
payments-production-events.fifo
```

Important naming considerations:

- Queue names are case-sensitive.
- Queue names can contain alphanumeric characters, hyphens, and underscores.
- Standard queue names can contain up to 80 characters.
- FIFO queue names must end with `.fifo`.
- Queue names must be unique within an AWS account and Region.
- Queue type cannot be changed after creation. Create a separate queue when migrating between Standard and FIFO.

## Inspecting Queue Information

### List All Queues

Use `list-queues` to retrieve queue URLs in the configured account and Region.

```bash
aws sqs list-queues \
    --region ap-south-1
```

Example response:

```json
{
    "QueueUrls": [
        "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing",
        "https://sqs.ap-south-1.amazonaws.com/123456789012/payments-processing"
    ]
}
```

If no queues exist, the response may omit `QueueUrls`.

### List Queues Using a Prefix

Use `--queue-name-prefix` to filter queues by name.

```bash
aws sqs list-queues \
    --queue-name-prefix orders \
    --region ap-south-1
```

This is useful when an application manages multiple queues.

For example:

```text
orders-production-processing
orders-production-dead-letter
orders-production-notifications
```

### Retrieve a Specific Queue URL

Use `get-queue-url` when the queue name is known.

```bash
aws sqs get-queue-url \
    --queue-name orders-processing \
    --region ap-south-1
```

For a queue owned by another AWS account:

```bash
aws sqs get-queue-url \
    --queue-name orders-processing \
    --queue-owner-aws-account-id 123456789012 \
    --region ap-south-1
```

Cross-account access also requires the appropriate IAM identity permissions and queue resource policy.

### Get Queue Attributes

Use `get-queue-attributes` to inspect queue configuration and operational attributes.

Retrieve all attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

Retrieve selected attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        VisibilityTimeout \
        MessageRetentionPeriod \
        ReceiveMessageWaitTimeSeconds \
        DelaySeconds \
        MaximumMessageSize \
    --region ap-south-1
```

Important queue attributes:

| Attribute | Description |
|---|---|
| `QueueArn` | Amazon Resource Name of the queue |
| `ApproximateNumberOfMessages` | Approximate number of messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages |
| `VisibilityTimeout` | Default visibility timeout |
| `MessageRetentionPeriod` | Message retention duration |
| `MaximumMessageSize` | Maximum message payload size |
| `DelaySeconds` | Default queue-level delivery delay |
| `ReceiveMessageWaitTimeSeconds` | Default long-polling duration |
| `RedrivePolicy` | Dead-letter queue configuration |
| `RedriveAllowPolicy` | Controls which source queues can use a queue as a DLQ |
| `Policy` | Queue resource-based access policy |
| `KmsMasterKeyId` | Configured customer-managed or AWS-managed KMS key |
| `SqsManagedSseEnabled` | Whether SQS-managed server-side encryption is enabled |
| `FifoQueue` | Whether the queue is FIFO |
| `ContentBasedDeduplication` | FIFO content-based deduplication configuration |

Some attributes are available only for specific queue types or configurations.

### Retrieve the Queue ARN

The Queue ARN is commonly required when configuring IAM policies, dead-letter queues, event integrations, and monitoring.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region ap-south-1
```

Capture the ARN:

```bash
QUEUE_ARN=$(aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region ap-south-1)

echo "$QUEUE_ARN"
```

## Updating Queue Configuration

Use `set-queue-attributes` to modify an existing queue.

The operation updates the specified attributes. Attributes that are not included remain unchanged.

### Update Visibility Timeout

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "VisibilityTimeout": "180"
    }' \
    --region ap-south-1
```

Visibility timeout controls how long a message remains invisible after a successful receive operation.

The default is 30 seconds, and the maximum is 12 hours.

A consumer should complete processing and delete the message before the visibility timeout expires. Otherwise, the message can become visible and another consumer may receive it.

For long-running processing, use `change-message-visibility` to extend the timeout while work is in progress.

### Update Message Retention Period

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "MessageRetentionPeriod": "604800"
    }' \
    --region ap-south-1
```

This sets retention to seven days.

The supported range is 60 seconds to 14 days.

Changing retention does not mean all existing messages are guaranteed to remain available for the newly configured duration. Messages already in the queue may be subject to the previous retention setting.

### Enable Long Polling

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "ReceiveMessageWaitTimeSeconds": "20"
    }' \
    --region ap-south-1
```

Long polling reduces empty responses by allowing SQS to wait for messages before returning.

The maximum wait time is 20 seconds.

Long polling is generally preferable for background workers that continuously consume messages.

### Update Queue-Level Delivery Delay

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "DelaySeconds": "30"
    }' \
    --region ap-south-1
```

This delays delivery of newly added messages by 30 seconds.

The maximum queue-level delay is 15 minutes.

Queue-level delay applies to messages sent after the setting takes effect. It is not a mechanism for changing the visibility of messages already received by consumers.

### Update Maximum Message Size

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "MaximumMessageSize": "262144"
    }' \
    --region ap-south-1
```

SQS supports message sizes up to 1 MiB.

Large payloads increase network transfer time and can increase processing latency. For large documents or binary objects, store the payload in S3 and send a reference through SQS.

### Update Multiple Attributes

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

Configuration changes should be managed through a controlled deployment process. Avoid changing production queue settings manually without recording the intended configuration.

## Visibility Timeout and Consumer Processing

Visibility timeout is one of the most important queue settings because it affects duplicate processing and worker concurrency.

The message lifecycle is:

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS Queue
    participant W as Consumer Worker

    P->>Q: SendMessage
    W->>Q: ReceiveMessage
    Q-->>W: Message + ReceiptHandle
    Note over Q: Message becomes invisible
    W->>W: Process message
    W->>Q: DeleteMessage
    Note over Q: Message removed
```

If the worker fails before deleting the message:

```mermaid
sequenceDiagram
    participant Q as SQS Queue
    participant W1 as Worker 1
    participant W2 as Worker 2

    W1->>Q: ReceiveMessage
    Q-->>W1: Message
    Note over Q: Visibility timeout starts
    W1->>W1: Processing fails
    Note over Q: Visibility timeout expires
    W2->>Q: ReceiveMessage
    Q-->>W2: Message becomes available again
    W2->>W2: Retry processing
```

### Choosing a Visibility Timeout

The visibility timeout should account for:

- Typical processing duration.
- Maximum expected processing duration.
- Downstream API and database latency.
- Retry behavior.
- Worker shutdown and deployment behavior.

For example, if a job normally takes 45 seconds, a 60-second timeout may be insufficient during periods of database or network latency.

A longer timeout reduces premature redelivery but delays recovery after a worker crashes.

For variable-duration jobs, use visibility extensions instead of relying on an excessively long fixed timeout.

## Queue Attributes and Configuration Management

Queue configuration should be version-controlled and reproducible.

A configuration file can be maintained alongside application infrastructure.

Example `queue-attributes.json`:

```json
{
    "VisibilityTimeout": "180",
    "MessageRetentionPeriod": "604800",
    "ReceiveMessageWaitTimeSeconds": "20",
    "DelaySeconds": "0",
    "MaximumMessageSize": "262144",
    "SqsManagedSseEnabled": "true"
}
```

Create a queue using the file:

```bash
aws sqs create-queue \
    --queue-name orders-production-processing \
    --attributes file://queue-attributes.json \
    --region ap-south-1
```

Update an existing queue:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes file://queue-attributes.json \
    --region ap-south-1
```

Important considerations:

- The JSON file contains attribute values as strings.
- Queue type-specific attributes must be configured consistently with the queue type.
- Queue names and attributes should be environment-specific.
- Configuration changes should be reviewed and deployed through CI/CD.
- Do not store credentials or sensitive values in queue configuration files.
- Queue creation is not a substitute for infrastructure lifecycle management.

## Queue Deletion and Purging

Deleting and purging are different operations.

| Operation | Effect | Recovery |
|---|---|---|
| Purge queue | Deletes messages currently in the queue | Cannot recover purged messages |
| Delete queue | Deletes the queue and its configuration | Queue must be recreated |

### Purge a Queue

Use `purge-queue` to remove all messages from a queue.

```bash
aws sqs purge-queue \
    --queue-url "$QUEUE_URL" \
    --region ap-south-1
```

SQS may take up to 60 seconds to delete all messages.

A queue can be purged only once every 60 seconds.

Purging does not delete the queue itself.

Use it cautiously. It is destructive and can discard business-critical work.

### Delete a Queue

```bash
aws sqs delete-queue \
    --queue-url "$QUEUE_URL" \
    --region ap-south-1
```

Queue deletion is irreversible.

After deletion, the queue URL and its configuration are no longer available. Recreating a queue with the same name produces a new queue resource.

SQS imposes a 60-second wait before a queue with the same name can be recreated after deletion.

### Delete a Queue Safely

Before deleting a production queue:

1. Stop producers from publishing new messages.
2. Stop or coordinate consumers.
3. Inspect available, in-flight, and delayed message counts.
4. Confirm that outstanding work has been processed or intentionally discarded.
5. Check dependent integrations and resource policies.
6. Confirm the deletion through the deployment or change-management process.

Example inspection:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region ap-south-1
```

The message counts are approximate and may not immediately reflect recent queue activity.

## Queue Tags

Tags provide metadata for ownership, cost allocation, automation, and environment management.

### Add Tags

```bash
aws sqs tag-queue \
    --queue-url "$QUEUE_URL" \
    --tags '{
        "Environment": "production",
        "Application": "orders",
        "Owner": "backend-platform",
        "CostCenter": "engineering"
    }' \
    --region ap-south-1
```

### List Queue Tags

```bash
aws sqs list-queue-tags \
    --queue-url "$QUEUE_URL" \
    --region ap-south-1
```

### Remove Tags

```bash
aws sqs untag-queue \
    --queue-url "$QUEUE_URL" \
    --tag-keys Owner CostCenter \
    --region ap-south-1
```

Recommended tagging strategy:

| Tag | Example | Purpose |
|---|---|---|
| `Environment` | `production` | Environment identification |
| `Application` | `orders` | Application ownership |
| `Owner` | `backend-platform` | Operational responsibility |
| `CostCenter` | `engineering` | Cost allocation |
| `ManagedBy` | `terraform` | Infrastructure ownership |

Tags should not contain secrets, credentials, or sensitive business information.

## Queue Management with AWS CLI and Shell Automation

Repeated queue-management commands can be automated through shell scripts.

The following example creates a queue if it does not already exist and applies the desired configuration.

```bash
#!/usr/bin/env bash

set -euo pipefail

REGION="ap-south-1"
QUEUE_NAME="orders-production-processing"

QUEUE_URL=$(aws sqs get-queue-url \
    --queue-name "$QUEUE_NAME" \
    --region "$REGION" \
    --query 'QueueUrl' \
    --output text 2>/dev/null || true)

if [[ -z "$QUEUE_URL" || "$QUEUE_URL" == "None" ]]; then
    echo "Creating queue: $QUEUE_NAME"

    QUEUE_URL=$(aws sqs create-queue \
        --queue-name "$QUEUE_NAME" \
        --region "$REGION" \
        --attributes '{
            "VisibilityTimeout": "180",
            "MessageRetentionPeriod": "604800",
            "ReceiveMessageWaitTimeSeconds": "20",
            "SqsManagedSseEnabled": "true"
        }' \
        --query 'QueueUrl' \
        --output text)
else
    echo "Queue already exists: $QUEUE_URL"
fi

aws sqs tag-queue \
    --queue-url "$QUEUE_URL" \
    --tags '{
        "Environment": "production",
        "Application": "orders",
        "ManagedBy": "automation"
    }' \
    --region "$REGION"

echo "Queue ready: $QUEUE_URL"
```

This script is useful for controlled operational automation, but it is not a complete infrastructure-as-code solution.

Production automation should also:
- Validate the AWS account and Region before making changes.
- Distinguish missing queues from authentication and authorization failures.
- Verify the resulting queue attributes.
- Avoid silently ignoring unexpected AWS API errors.
- Use an IAM role with narrowly scoped permissions.
- Record configuration changes in deployment logs.

## Queue Management with Boto3

The AWS CLI is useful for operational administration, while Boto3 allows queue lifecycle management to be integrated into Python applications and automation.

### Create a Queue

```python
import boto3

session = boto3.Session(region_name="ap-south-1")
sqs = session.client("sqs")

response = sqs.create_queue(
    QueueName="orders-processing",
    Attributes={
        "VisibilityTimeout": "180",
        "MessageRetentionPeriod": "604800",
        "ReceiveMessageWaitTimeSeconds": "20",
        "SqsManagedSseEnabled": "true",
    },
)

queue_url = response["QueueUrl"]

print(queue_url)
```

### Retrieve Queue Attributes

```python
response = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=["All"],
)

attributes = response["Attributes"]

for name, value in attributes.items():
    print(f"{name}: {value}")
```

### Update Queue Attributes

```python
sqs.set_queue_attributes(
    QueueUrl=queue_url,
    Attributes={
        "VisibilityTimeout": "240",
        "ReceiveMessageWaitTimeSeconds": "20",
    },
)
```

### Delete a Queue

```python
sqs.delete_queue(QueueUrl=queue_url)
```

For production automation, avoid embedding destructive operations in application startup or deployment initialization without explicit lifecycle controls.

## Operational Considerations

### Queue Configuration and Throughput

Queue configuration affects message processing behavior.

| Configuration | Operational impact |
|---|---|
| Visibility timeout | Controls when unacknowledged messages can be received again |
| Long polling | Reduces empty receives and unnecessary API requests |
| Message retention | Defines how long unprocessed messages remain available |
| Delay seconds | Controls initial message delivery delay |
| Maximum message size | Limits payload size and network transfer |
| FIFO message groups | Control ordering and parallelism |
| Encryption | Protects messages at rest |

Queue throughput also depends on producer concurrency, consumer concurrency, message size, API request patterns, batching, and downstream processing capacity.

### Standard Queue Scalability

Standard queues are designed for high throughput and distributed consumption.

Scale consumers according to workload and downstream capacity rather than simply increasing worker count.

For example, a Django application may publish order events to SQS while multiple Celery-style workers process independent jobs.

```mermaid
flowchart LR
    API["Django / FastAPI API"] --> Q["SQS Standard Queue"]
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> W3["Worker N"]
    W1 --> DB["PostgreSQL"]
    W2 --> DB
    W3 --> DB
```

Ensure that:
- Consumers can process messages independently.
- Database connection pools can support worker concurrency.
- Downstream APIs have appropriate rate limits.
- Message processing is idempotent.
- Failed messages are handled through retries and dead-letter queues.

### FIFO Queue Parallelism

FIFO queues use message groups to preserve ordering.

Messages with the same `MessageGroupId` are processed in order. Different message groups can be processed concurrently.

For example:

```text
Message 1: Order-100, MessageGroupId=order-100
Message 2: Order-100, MessageGroupId=order-100
Message 3: Order-200, MessageGroupId=order-200
Message 4: Order-200, MessageGroupId=order-200
```

The two order streams can progress independently, while messages within each order group preserve their sequence.

A single message group can become a throughput bottleneck because messages in that group must be processed in order.

Choose message-group identifiers based on the business entity whose events require ordering.

### High Availability and Disaster Recovery

SQS is a regional managed service. Queue configuration and messages should be treated as Region-specific resources.

For disaster recovery:
- Provision queues in the recovery Region.
- Replicate infrastructure configuration through Terraform or another deployment system.
- Define how producers switch to the recovery Region.
- Consider how outstanding messages and in-flight processing are reconciled.
- Plan for duplicate events during recovery and failover.
- Test recovery procedures rather than relying only on queue recreation.

A recreated queue does not restore messages from the original queue.

### Cost Considerations

SQS pricing is primarily based on requests, with payload size and batching affecting request consumption.

Operational practices that influence cost include:
- Using long polling to reduce empty receives.
- Using batch operations to reduce API request count.
- Avoiding unnecessary queue polling.
- Selecting appropriate retention periods.
- Monitoring KMS request costs when using customer-managed encryption.
- Avoiding oversized messages when S3 references are more suitable.

Long polling can reduce unnecessary requests, but it does not eliminate the need for efficient consumer concurrency and backoff behavior.

## Security and IAM Considerations

Queue creation and management require appropriate IAM permissions.

Common permissions include:

| Operation | IAM permission |
|---|---|
| Create queue | `sqs:CreateQueue` |
| List queues | `sqs:ListQueues` |
| Retrieve queue URL | `sqs:GetQueueUrl` |
| Inspect attributes | `sqs:GetQueueAttributes` |
| Update attributes | `sqs:SetQueueAttributes` |
| Delete queue | `sqs:DeleteQueue` |
| Purge queue | `sqs:PurgeQueue` |
| Add tags | `sqs:TagQueue` |
| List tags | `sqs:ListQueueTags` |
| Remove tags | `sqs:UntagQueue` |

Example IAM policy for inspecting and configuring a specific queue:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ManageOrdersQueue",
            "Effect": "Allow",
            "Action": [
                "sqs:GetQueueUrl",
                "sqs:GetQueueAttributes",
                "sqs:SetQueueAttributes",
                "sqs:TagQueue",
                "sqs:ListQueueTags",
                "sqs:UntagQueue"
            ],
            "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
        }
    ]
}
```

`ListQueues` generally requires `"Resource": "*"` because it does not support resource-level permissions.

Avoid granting destructive permissions such as `sqs:DeleteQueue` and `sqs:PurgeQueue` to routine application roles.

Additional security practices:
- Prefer IAM roles over static credentials.
- Restrict queue access through identity and resource policies.
- Use TLS for API communication.
- Enable server-side encryption where required.
- Apply least privilege to producers, consumers, and administrators.
- Review KMS key policies separately when using customer-managed keys.
- Audit administrative operations through CloudTrail.

## Common Mistakes and Production Pitfalls

### Using the Wrong Queue Type

Creating a Standard queue when strict ordering is required can break business workflows.

Queue type cannot be changed after creation. Choose the queue type based on delivery, ordering, throughput, and deduplication requirements.

### Setting an Inappropriate Visibility Timeout

A timeout shorter than the processing duration can cause duplicate concurrent processing.

A timeout that is too long can delay retries after worker failure.

Use realistic processing-time measurements and extend visibility for long-running jobs.

### Treating Queue Counts as Exact

SQS message counts are approximate.

Do not use a single queue-depth measurement as proof that all messages have been processed or that no messages are in flight.

### Purging a Queue During Deployment

Purging removes messages and can discard valid business work.

Never use purge as a routine deployment cleanup operation.

### Confusing Queue Delay and Visibility Timeout

`DelaySeconds` delays initial message delivery.

`VisibilityTimeout` temporarily hides a message after it has been received.

They solve different problems and should not be configured interchangeably.

### Assuming Queue Creation Updates Existing Configuration

Calling `create-queue` with an existing queue name does not act as a general-purpose configuration update mechanism.

Use `set-queue-attributes` to modify an existing queue.

### Replacing a Queue Policy Accidentally

The `Policy` queue attribute is a complete policy document. Updating it replaces the existing policy rather than merging individual statements.

Retrieve and review the current policy before changing it.

### Ignoring FIFO Message Group Design

Using one message group for all messages serializes processing and limits parallelism.

Choose message groups around entities that require independent ordering.

### Using Queue Deletion as a Migration Strategy

Deleting and recreating a queue does not preserve messages, queue URLs, or all configuration.

Use a controlled migration process with separate queues, producer cutover, consumer validation, and reconciliation.

## Troubleshooting Queue Management

| Problem | Likely cause | Resolution |
|---|---|---|
| `QueueDoesNotExist` | Incorrect Queue URL, Region, or deleted queue | Verify the queue URL and Region |
| `AccessDenied` | Missing IAM permission or restrictive resource policy | Review identity and queue policies |
| `QueueNameExists` | Queue exists with incompatible attributes | Inspect existing attributes and use update operations |
| Invalid queue name | Unsupported characters, length, or missing FIFO suffix | Follow SQS naming requirements |
| FIFO creation failure | Missing `FifoQueue=true` or invalid queue configuration | Verify FIFO-specific attributes |
| KMS access denied | Missing key policy or KMS permissions | Review KMS authorization |
| Queue configuration not taking effect | Incorrect attribute name or delayed propagation | Recheck attributes and allow for propagation |
| Messages reappear unexpectedly | Visibility timeout expired before deletion | Adjust visibility and implement visibility extensions |
| Queue cannot be recreated immediately | SQS deletion cooldown | Wait at least 60 seconds after deletion |

Useful diagnostic commands:

```bash
aws sts get-caller-identity
```

```bash
aws configure list
```

```bash
aws sqs list-queues \
    --region ap-south-1
```

```bash
aws sqs get-queue-url \
    --queue-name orders-processing \
    --region ap-south-1
```

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

When troubleshooting, verify the account, Region, queue URL, queue type, IAM permissions, and resource policy before changing configuration.

## Production Best Practices

- Manage queue creation and configuration through Terraform, CloudFormation, or another infrastructure-as-code system.
- Use environment-specific queue names and consistent resource tags.
- Prefer long polling for continuously running consumers.
- Set visibility timeouts based on measured processing duration.
- Use visibility extensions for long-running tasks.
- Configure dead-letter queues and redrive policies for failed-message isolation.
- Implement idempotent consumers because duplicate delivery remains possible.
- Use FIFO only when ordering or deduplication requirements justify its constraints.
- Keep message payloads small and store large objects in S3.
- Enable encryption and restrict access through least-privilege IAM policies.
- Monitor queue depth, in-flight messages, oldest-message age, and dead-letter queue activity.
- Protect purge and delete operations with separate administrative permissions.
- Test queue configuration and failure recovery in non-production environments before deployment.

## Key Takeaways

- Use Standard queues for high-throughput workloads and FIFO queues when ordered processing and message deduplication are required.
- Configure visibility timeout, retention, delivery delay, and long polling according to actual consumer behavior and workload characteristics.
- Use `create-queue`, `get-queue-attributes`, and `set-queue-attributes` for repeatable queue lifecycle management.
- Treat purge and delete operations as destructive administrative actions, and protect them with least-privilege IAM permissions.
- Manage production queues through infrastructure as code, monitor queue health, and design consumers for duplicate delivery and failure recovery.