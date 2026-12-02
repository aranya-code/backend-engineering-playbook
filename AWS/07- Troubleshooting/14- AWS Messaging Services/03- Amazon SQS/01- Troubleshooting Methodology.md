# 01- Troubleshooting Methodology

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service used to decouple distributed application components. It enables producers to send messages independently of consumers, providing asynchronous communication, workload buffering, and fault isolation.

SQS is commonly used with Django, FastAPI, Celery, AWS Lambda, ECS, EKS, and event-driven microservices. It is also frequently integrated with SNS, EventBridge, and other AWS services.

SQS troubleshooting requires understanding the complete message lifecycle rather than focusing only on whether a message exists in a queue. A message can be successfully published but never processed, repeatedly delivered, moved to a dead-letter queue, or become temporarily invisible because of visibility timeout behavior.

A reliable troubleshooting methodology should establish which stage is failing:

- Message production and sending.
- Queue configuration and access control.
- Message availability and visibility.
- Consumer polling and message receipt.
- Application processing and acknowledgment.
- Retry and dead-letter queue behavior.
- Monitoring, networking, and infrastructure configuration.

The most important operational distinction is that **successful message delivery to SQS does not guarantee successful application processing**.

## SQS Message Lifecycle

Understanding the message lifecycle is essential before investigating production failures.

```mermaid
flowchart TD
    A[Producer Application] --> B[SendMessage API]
    B --> C{SQS accepts message?}
    C -->|No| D[Send Failure]
    C -->|Yes| E[Message Stored in Queue]
    E --> F[Consumer ReceiveMessage]
    F --> G[Message Becomes Invisible]
    G --> H[Application Processes Message]
    H --> I{Processing successful?}
    I -->|Yes| J[DeleteMessage]
    I -->|No| K[Message Not Deleted]
    K --> L[Visibility Timeout Expires]
    L --> F
    J --> M[Message Removed]
    K --> N{Receive Count Exceeds Redrive Limit?}
    N -->|Yes| O[Dead-Letter Queue]
    N -->|No| L
```

The lifecycle consists of several independent operations:

| Stage | Operation | Typical failure |
|---|---|---|
| Production | `SendMessage` | Access denied, invalid queue URL, throttling |
| Storage | SQS accepts the message | Encryption or queue configuration issue |
| Polling | `ReceiveMessage` | Missing permissions, incorrect polling configuration |
| Processing | Application handles the message | Exceptions, timeouts, invalid payload |
| Acknowledgment | `DeleteMessage` | Missing permissions, stale receipt handle |
| Retry | Visibility timeout expires | Repeated processing |
| Dead-letter handling | Redrive policy moves message | Incorrect DLQ configuration or permissions |

A failure at one stage should not automatically be attributed to another stage.

## Establish the Investigation Context

Start every production investigation by identifying the AWS account, region, queue URL, queue ARN, queue type, and affected consumer.

Do not assume that the CLI profile, application environment, and deployed workload use the same AWS identity or region.

### Verify AWS identity

```bash
aws sts get-caller-identity
```

Expected response:

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/developer"
}
```

For production workloads, the ARN may represent an assumed role rather than an IAM user.

### Verify AWS region

```bash
aws configure get region
```

Check environment overrides:

```bash
echo "$AWS_REGION"
echo "$AWS_DEFAULT_REGION"
```

Inspect the active profile:

```bash
aws configure list
```

Specify the region explicitly during investigation:

```bash
aws sqs list-queues \
    --region ap-south-1
```

### Define investigation variables

```bash
export AWS_REGION="ap-south-1"
export QUEUE_NAME="orders-processing"
export QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"
```

Retrieve the queue ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION"
```

The queue URL and queue ARN serve different purposes:

- Queue URL is used by SQS API operations such as `SendMessage` and `ReceiveMessage`.
- Queue ARN is used in IAM policies, resource policies, redrive configuration, and service integrations.

### Investigation checklist

Before changing infrastructure, establish:

- Which AWS account owns the queue?
- Which region contains the queue?
- Is the queue standard or FIFO?
- Which application publishes messages?
- Which application consumes messages?
- Are messages missing, delayed, duplicated, or repeatedly failing?
- Is the problem affecting all messages or a specific message type?
- Did a recent deployment or infrastructure change introduce the issue?
- Is the queue encrypted?
- Is a dead-letter queue configured?

## Identify the Failure Category

Classifying the symptom prevents unnecessary changes to unrelated components.

| Symptom | Likely investigation area |
|---|---|
| Producer cannot send messages | IAM, queue URL, resource policy, KMS, network |
| Messages are not appearing | Producer logic, wrong queue, send failure |
| Messages accumulate | Consumer availability, polling, processing throughput |
| Messages are received repeatedly | Visibility timeout, missing deletion, consumer failure |
| Messages disappear unexpectedly | Successful deletion, retention expiry, incorrect queue |
| Messages move to DLQ | Repeated processing failures, redrive policy |
| FIFO messages are blocked | Message group ordering, in-flight messages |
| Consumer receives no messages | Queue state, permissions, long polling, filtering in application |
| Messages are processed more than once | At-least-once delivery, acknowledgment failure, application retries |
| API calls return AccessDenied | IAM, queue policy, KMS, organization restrictions |
| Consumer processing is slow | Application bottlenecks, concurrency, downstream dependencies |
| Queue metrics appear incorrect | Metric period, dimensions, approximate metric behavior |

A useful investigation follows the actual data path:

```mermaid
flowchart TD
    A[Production Symptom] --> B[Verify Account and Region]
    B --> C[Inspect Queue Configuration]
    C --> D[Inspect Producer]
    D --> E[Inspect Message Availability]
    E --> F[Inspect Consumer]
    F --> G[Inspect Processing and Deletion]
    G --> H[Inspect DLQ and Retries]
    H --> I[Inspect Metrics and Logs]
    I --> J[Identify Root Cause]
    J --> K[Apply Controlled Fix]
    K --> L[Validate End-to-End]
```

## Inspect Queue Configuration

Queue configuration affects message retention, visibility, delivery behavior, encryption, throughput, and failure recovery.

Retrieve all queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Important attributes include:

| Attribute | Purpose | Troubleshooting relevance |
|---|---|---|
| `QueueArn` | Queue resource identity | Verify policies and integrations |
| `VisibilityTimeout` | Message invisibility duration | Investigate repeated delivery |
| `MessageRetentionPeriod` | Maximum message retention | Investigate expired messages |
| `ReceiveMessageWaitTimeSeconds` | Default long-polling duration | Investigate polling behavior |
| `MaximumMessageSize` | Maximum accepted message size | Investigate send failures |
| `RedrivePolicy` | Dead-letter queue configuration | Investigate repeated failures |
| `RedriveAllowPolicy` | Controls which source queues can use a DLQ | Investigate redrive authorization |
| `KmsMasterKeyId` | Customer-managed KMS key configuration | Investigate encryption |
| `SqsManagedSseEnabled` | SQS-managed encryption status | Verify encryption configuration |
| `FifoQueue` | FIFO queue indicator | Verify ordering and deduplication behavior |
| `ContentBasedDeduplication` | FIFO deduplication configuration | Investigate duplicate sends |

Do not interpret every missing attribute as a configuration error. Some attributes are optional or only applicable to particular queue types.

### Inspect queue type

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names FifoQueue ContentBasedDeduplication \
    --region "$AWS_REGION"
```

FIFO queues require a `.fifo` queue name. Standard and FIFO queues have different delivery and ordering semantics.

### Inspect redrive configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy RedriveAllowPolicy \
    --region "$AWS_REGION"
```

The redrive policy identifies the dead-letter queue and the maximum receive count.

Do not modify redrive configuration during an investigation until the existing failure pattern and recovery requirements are understood.

## Troubleshoot Message Production

A producer is responsible for submitting messages to SQS. A successful application request does not necessarily mean the message reached the intended queue.

### Verify the producer's queue URL

Check the deployed configuration rather than relying exclusively on local environment variables.

Common configuration mistakes include:

- Using a development queue URL in production.
- Using a queue URL from another AWS region.
- Referencing a deleted or recreated queue.
- Using a queue ARN where an API requires a queue URL.
- Incorrect environment variable names.
- Deploying a producer with stale configuration.

### Test queue access

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --region "$AWS_REGION"
```

This verifies that the caller can retrieve queue attributes. It does not prove that the caller has permission to send messages.

### Inspect producer permissions

A producer typically requires `sqs:SendMessage` on the target queue.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "sqs:SendMessage"
            ],
            "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
        }
    ]
}
```

Additional permissions may be necessary for batch operations, queue discovery, or encryption.

Do not grant `sqs:*` merely to resolve a publishing failure.

### Test a controlled message

The following command sends a real message to the queue. Use a dedicated test queue or an approved production test procedure.

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{"event_id":"diagnostic-001","event_type":"health_check"}' \
    --region "$AWS_REGION"
```

A successful response includes a `MessageId`.

This confirms that SQS accepted the message. It does not confirm that a consumer received or processed it.

### Inspect producer application behavior

For Python applications using Boto3:

```python
import json
import logging

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def publish_event(queue_url: str, event: dict) -> str:
    try:
        response = sqs.send_message(
            QueueUrl=queue_url,
            MessageBody=json.dumps(event),
        )

        message_id = response["MessageId"]

        logger.info(
            "SQS message accepted",
            extra={
                "message_id": message_id,
                "event_id": event.get("event_id"),
            },
        )

        return message_id

    except (ClientError, BotoCoreError):
        logger.exception(
            "Failed to publish SQS message",
            extra={"event_id": event.get("event_id")},
        )
        raise
```

Production considerations:

- Log the application event ID and SQS message ID.
- Avoid logging sensitive message bodies.
- Propagate failures to the caller or retry mechanism.
- Use bounded retries with exponential backoff and jitter where appropriate.
- Avoid generating a new logical event ID for every retry.
- Use a transactional outbox when database changes and event publication must remain consistent.

For FIFO queues, the producer must also provide the required `MessageGroupId` and either a `MessageDeduplicationId` or enable content-based deduplication.

## Troubleshoot Message Availability

Messages can exist in a queue without being immediately available to consumers.

SQS exposes approximate message counters that help distinguish available messages from in-flight messages.

### Inspect message counters

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed \
    --region "$AWS_REGION"
```

| Metric or attribute | Meaning |
|---|---|
| `ApproximateNumberOfMessages` | Approximate number of messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of messages delayed and not yet available |

These values are approximate and may not immediately reflect recent queue activity.

### Interpret queue behavior

| Available | In-flight | Possible interpretation |
|---:|---:|---|
| High | Low | Consumers may not be polling or may lack sufficient throughput |
| High | High | Consumer capacity may be insufficient for incoming traffic |
| Low | High | Messages may be actively processing or stuck in-flight |
| Low | Low | Queue may be healthy, idle, or receiving no messages |
| High | Increasing | Producer throughput exceeds processing throughput |
| Low | Repeatedly fluctuating | Consumers may be processing and retrying messages |

Always correlate queue counters with producer logs, consumer logs, and CloudWatch metrics.

## Troubleshoot Consumer Polling

Consumers retrieve messages using `ReceiveMessage`.

A consumer can fail to process messages even when the queue and producer are functioning correctly.

Common causes include:

- Incorrect queue URL.
- Missing `sqs:ReceiveMessage` permission.
- Missing `sqs:DeleteMessage` permission.
- Incorrect AWS role or credentials.
- Consumer process not running.
- Polling loop terminated after an exception.
- Network connectivity issues.
- Incorrect long-polling configuration.
- Consumer concurrency or connection pool exhaustion.

### Verify consumer permissions

A typical consumer needs:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage",
                "sqs:ChangeMessageVisibility",
                "sqs:GetQueueAttributes"
            ],
            "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
        }
    ]
}
```

Grant only the operations the consumer actually performs.

For example, `sqs:ChangeMessageVisibility` is required when the application explicitly extends message visibility.

### Inspect long polling

Long polling reduces empty responses and unnecessary API requests.

The `ReceiveMessageWaitTimeSeconds` queue attribute controls the default wait time. The API also accepts `WaitTimeSeconds` for individual requests.

Example:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --attribute-names ApproximateReceiveCount \
    --message-attribute-names All \
    --region "$AWS_REGION"
```

Important considerations:

- Long polling can wait up to 20 seconds.
- The HTTP response timeout should be longer than the long-polling wait.
- Empty responses are normal when no messages are available.
- Short polling may return empty responses even when messages exist because it samples a subset of SQS servers.
- Long polling reduces empty responses but does not eliminate all empty receives.

**Operational warning:** `ReceiveMessage` changes message visibility. Retrieved messages become temporarily invisible to other consumers. Running this command against production can interfere with normal processing.

## Troubleshoot Visibility Timeout

Visibility timeout controls how long a received message remains invisible to other consumers.

When a consumer receives a message, SQS makes it temporarily unavailable. The consumer must delete the message after successful processing.

If the message is not deleted before visibility expires, it becomes available again.

### Understand visibility timeout behavior

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS
    participant C as Consumer

    P->>S: SendMessage
    S-->>P: MessageId
    C->>S: ReceiveMessage
    S-->>C: Message + ReceiptHandle
    Note over S: Message becomes invisible
    C->>C: Process message
    alt Processing succeeds
        C->>S: DeleteMessage(ReceiptHandle)
        S-->>C: Success
        Note over S: Message removed
    else Processing fails or times out
        Note over S: Visibility timeout expires
        S-->>C: Message becomes available again
    end
```

### Inspect visibility timeout

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout \
    --region "$AWS_REGION"
```

### Identify visibility timeout problems

Typical symptoms:

- The same event is processed multiple times.
- Messages repeatedly reappear.
- `ApproximateNumberOfMessagesNotVisible` remains elevated.
- Consumers process messages longer than the configured visibility timeout.
- Multiple workers process the same logical event concurrently.

### Set an appropriate timeout

A practical starting point is to configure visibility timeout above the expected maximum processing duration, including normal application overhead.

For workloads with variable processing times, use `ChangeMessageVisibility` to extend the timeout while processing.

Example:

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 300 \
    --region "$AWS_REGION"
```

The receipt handle must belong to the most recent receive operation for that message.

### Important design considerations

- Visibility timeout is not a distributed lock or exactly-once processing guarantee.
- A consumer can continue processing after its visibility expires.
- Another consumer may receive the same message while the original consumer is still working.
- A stale receipt handle can cause deletion or visibility changes to fail.
- The maximum visibility timeout is 12 hours from the original `ReceiveMessage` request; extending visibility does not reset that overall limit.
- A visibility timeout that is too short increases duplicate processing.
- A visibility timeout that is too long delays recovery after a consumer crashes.

For long-running workloads, combine visibility extension with idempotent processing and bounded execution time.

## Troubleshoot Message Deletion

SQS does not automatically remove a message after the consumer receives it.

The consumer must explicitly call `DeleteMessage` after successful processing.

### Understand receipt handles

Each successful `ReceiveMessage` operation returns a receipt handle.

A receipt handle:

- Identifies a particular receive instance.
- Is required for `DeleteMessage`.
- Must be treated as temporary.
- Can change when the message is received again.

Do not store a receipt handle as a permanent message identifier.

### Verify deletion permissions

The consumer requires `sqs:DeleteMessage`.

A successful receive operation does not prove that deletion is authorized.

### Inspect consumer acknowledgment order

Correct processing sequence:

1. Receive the message.
2. Validate the payload.
3. Execute the business operation.
4. Commit durable changes.
5. Delete the SQS message.

Deleting before committing the business operation can cause data loss if the application crashes after deletion.

If the application commits the business operation but fails before deletion, the message may be delivered again. Idempotency is therefore mandatory for reliable processing.

## Troubleshoot Dead-Letter Queues

A dead-letter queue (DLQ) isolates messages that repeatedly fail processing.

A source queue uses a redrive policy to specify:

- The DLQ ARN.
- The maximum receive count.

When a message's receive count exceeds the configured threshold, SQS moves it to the DLQ.

### Inspect the redrive policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

Example:

```json
{
    "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
    "maxReceiveCount": "5"
}
```

### Inspect DLQ messages

Retrieve the DLQ URL:

```bash
aws sqs get-queue-url \
    --queue-name orders-dlq \
    --region "$AWS_REGION"
```

Inspect its counters:

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-dlq" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Use a controlled inspection process to retrieve messages. Receiving a message changes its visibility and can affect other operators investigating the same DLQ.

### Common DLQ causes

| Cause | Investigation |
|---|---|
| Invalid payload | Inspect schema and serialization |
| Missing database record | Verify producer-consumer consistency |
| Downstream API unavailable | Inspect dependency health and retry behavior |
| Permission failure | Inspect IAM, queue policy, and KMS |
| Processing timeout | Review application execution duration |
| Poison message | Identify deterministic processing failure |
| Incorrect visibility timeout | Compare processing duration with queue configuration |
| Deployment regression | Compare failures against deployment timestamps |

### Inspect receive count

The `ApproximateReceiveCount` message system attribute indicates how many times a message has been received.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --attribute-names ApproximateReceiveCount SentTimestamp \
    --region "$AWS_REGION"
```

### Redrive messages safely

After identifying and correcting the root cause, use the SQS redrive capability where appropriate.

Example:

```bash
aws sqs start-message-move-task \
    --source-arn "arn:aws:sqs:ap-south-1:123456789012:orders-dlq" \
    --destination-arn "arn:aws:sqs:ap-south-1:123456789012:orders-processing" \
    --region "$AWS_REGION"
```

Inspect the task:

```bash
aws sqs list-message-move-tasks \
    --source-arn "arn:aws:sqs:ap-south-1:123456789012:orders-dlq" \
    --region "$AWS_REGION"
```

Redrive is an operational action, not a substitute for fixing the underlying defect.

Before redriving:

- Confirm that the original failure has been resolved.
- Verify consumer idempotency.
- Estimate the replay volume.
- Check downstream database and API capacity.
- Consider FIFO ordering requirements.
- Preserve event IDs and correlation IDs.
- Monitor the source queue, destination queue, and DLQ during recovery.

## Troubleshoot FIFO Queue Issues

FIFO queues provide ordering within message groups and deduplication of sends within a limited deduplication interval.

They introduce additional configuration and operational constraints.

### Verify FIFO configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names FifoQueue ContentBasedDeduplication \
    --region "$AWS_REGION"
```

### Common FIFO problems

| Symptom | Possible cause |
|---|---|
| SendMessage fails | Missing `MessageGroupId` |
| SendMessage fails | Missing deduplication ID when content-based deduplication is disabled |
| Messages appear blocked | Earlier message in the same group remains in-flight |
| Ordering is unexpected | Different messages use different group IDs |
| Duplicate business operations occur | Consumer processing is not idempotent |
| Throughput is limited | Too few active message groups |

### Message group behavior

Messages with the same `MessageGroupId` are processed in order.

A message group can become blocked when an earlier message remains in-flight or repeatedly fails processing.

Investigate the group identifier and consumer acknowledgment behavior before increasing concurrency.

### Production recommendations

- Choose message group IDs based on the ordering boundary, such as customer ID or aggregate ID.
- Avoid using one global message group unless strict global ordering is necessary.
- Use stable deduplication IDs for logical events.
- Keep consumer processing idempotent.
- Monitor in-flight messages and consumer throughput.
- Understand that FIFO send deduplication does not provide exactly-once business processing.

## Troubleshoot IAM and AccessDenied Errors

SQS access control can involve multiple independent authorization layers.

A request can fail even when an identity policy appears to allow the operation.

Investigate:

- IAM identity policies.
- SQS queue resource policies.
- AWS Organizations service control policies.
- Permission boundaries.
- STS session policies.
- VPC endpoint policies.
- KMS key policies and grants.
- Cross-account access configuration.

### Identify the caller

```bash
aws sts get-caller-identity
```

For EC2, ECS, EKS, and Lambda workloads, verify the effective role rather than assuming the application uses the developer's local credentials.

### Inspect the queue resource policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy \
    --region "$AWS_REGION"
```

A resource policy is particularly important for cross-account access and service-to-service integrations.

### Inspect the VPC endpoint policy

If the application uses an SQS interface VPC endpoint, inspect the endpoint policy and security configuration.

Check:

- Endpoint service name and region.
- Endpoint policy permissions.
- Security group inbound rules.
- Private DNS configuration.
- Route and DNS resolution.
- Whether traffic is using the intended endpoint.

### Use IAM policy simulation carefully

```bash
aws iam simulate-principal-policy \
    --policy-source-arn "arn:aws:iam::123456789012:role/orders-consumer-role" \
    --action-names sqs:ReceiveMessage sqs:DeleteMessage \
    --resource-arns "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
```

The simulator is useful for evaluating identity-based policy decisions, but it does not prove that every resource policy, KMS policy, organization restriction, endpoint policy, or runtime condition permits the real request.

Do not treat a successful simulation as definitive evidence of access.

## Troubleshoot Encryption and KMS Errors

SQS supports server-side encryption using SQS-managed encryption keys and AWS KMS customer-managed keys.

For customer-managed keys, investigate both the queue configuration and KMS authorization.

### Inspect queue encryption

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names KmsMasterKeyId SqsManagedSseEnabled \
    --region "$AWS_REGION"
```

### Inspect KMS key state

```bash
aws kms describe-key \
    --key-id "arn:aws:kms:ap-south-1:123456789012:key/example-key-id" \
    --region "$AWS_REGION"
```

Check:

- Key state.
- Key policy.
- Grants.
- Key account and region.
- Key rotation and deletion status.
- IAM permissions required by the calling identity.
- Service-specific KMS authorization requirements.

### Common encryption problems

| Problem | Investigation |
|---|---|
| Producer cannot send | Check required KMS permissions for the producer and queue configuration |
| Consumer cannot retrieve messages | Check KMS authorization and queue access |
| Cross-account access fails | Verify key policy and identity policy |
| Key is disabled | Check KMS key state |
| Key is pending deletion | Review recovery options and deletion schedule |
| Queue uses the wrong key | Verify deployed queue configuration |
| Service integration fails | Verify the relevant service principal and key policy requirements |

Do not assume that granting SQS permissions automatically grants KMS permissions.

Also distinguish SQS queue encryption from encryption performed by the application inside the message body. These are separate security controls.

## Troubleshoot Network and Connectivity Issues

SQS API calls use HTTPS endpoints.

Applications running outside AWS or inside private subnets must have a valid network path to the regional SQS endpoint.

### Typical connectivity failures

- DNS resolution failures.
- Connection timeouts.
- TLS handshake failures.
- Proxy configuration problems.
- Missing NAT gateway or internet gateway routing.
- Incorrect VPC endpoint configuration.
- Security group or network ACL restrictions.
- Corporate firewall restrictions.

### Test endpoint connectivity

```bash
curl -I \
    "https://sqs.ap-south-1.amazonaws.com"
```

A response from the endpoint can help verify basic connectivity, but it does not prove that the application has valid AWS credentials or SQS permissions.

### Check DNS resolution

```bash
nslookup sqs.ap-south-1.amazonaws.com
```

### Check TLS connectivity

```bash
openssl s_client \
    -connect sqs.ap-south-1.amazonaws.com:443 \
    -servername sqs.ap-south-1.amazonaws.com
```

### Private subnet considerations

For workloads running in private subnets, consider an SQS interface VPC endpoint.

The endpoint can provide private connectivity without requiring a NAT gateway for SQS traffic.

Validate:

- VPC endpoint policy.
- Endpoint security groups.
- Private DNS.
- Subnet availability.
- Route and DNS configuration.
- IAM permissions.

Do not expose queue access through broad network or IAM permissions merely to bypass a connectivity problem.

## Troubleshoot Consumer Application Failures

Application-level failures are among the most common causes of repeated message delivery.

A consumer may successfully receive a message but fail during validation, database operations, downstream API calls, or acknowledgment.

### Common application failures

| Failure | Recommended investigation |
|---|---|
| JSON decoding error | Validate producer serialization |
| Pydantic validation error | Compare producer and consumer schemas |
| Database connection timeout | Inspect PostgreSQL health and connection pool |
| Transaction rollback | Inspect database exceptions and transaction boundaries |
| External API timeout | Review timeout and retry policies |
| Duplicate key violation | Verify idempotency handling |
| Worker crash | Inspect process logs and container exit status |
| Memory exhaustion | Inspect container memory limits and message size |
| Unexpected message format | Verify raw delivery and envelope assumptions |

### Example: FastAPI-compatible SQS consumer

The following example uses Boto3 and PostgreSQL to demonstrate a durable processing pattern. The business operation and idempotency record are committed in the same database transaction.

```python
import json
import logging
import os

import boto3
import psycopg
from botocore.exceptions import BotoCoreError, ClientError
from psycopg.types.json import Jsonb

logger = logging.getLogger(__name__)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]
DATABASE_URL = os.environ["DATABASE_URL"]

sqs = boto3.client("sqs")


def process_event(event: dict) -> None:
    event_id = event["event_id"]

    with psycopg.connect(DATABASE_URL) as connection:
        with connection.transaction():
            inserted = connection.execute(
                """
                INSERT INTO processed_events (event_id, processed_at)
                VALUES (%s, NOW())
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event_id,),
            ).fetchone()

            if inserted is None:
                logger.info(
                    "Duplicate event ignored",
                    extra={"event_id": event_id},
                )
                return

            connection.execute(
                """
                INSERT INTO order_events (event_id, payload)
                VALUES (%s, %s)
                """,
                (event_id, Jsonb(event)),
            )


def consume_once() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        AttributeNames=["ApproximateReceiveCount"],
    )

    for message in response.get("Messages", []):
        receipt_handle = message["ReceiptHandle"]

        try:
            event = json.loads(message["Body"])
            process_event(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=receipt_handle,
            )

        except (ValueError, KeyError):
            logger.exception(
                "Invalid SQS message",
                extra={"message_id": message["MessageId"]},
            )
            raise

        except (ClientError, BotoCoreError):
            logger.exception(
                "SQS operation failed",
                extra={"message_id": message["MessageId"]},
            )
            raise

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={"message_id": message["MessageId"]},
            )
            raise
```

This example illustrates the processing and acknowledgment boundary. A production worker should also implement:

- A continuous polling loop with controlled shutdown.
- Per-message error isolation so one failure does not prevent processing unrelated messages in the batch.
- Bounded retries and dependency timeouts.
- Visibility timeout management.
- A poison-message policy.
- Structured logging and metrics.
- Database connection pooling where appropriate.
- A defined strategy for permanent validation failures.
- Idempotency for external side effects.

The database transaction protects the idempotency record and database operation together. It does not make external API calls atomic with the database transaction. Use downstream idempotency keys or an outbox workflow for external side effects.

## Troubleshoot Batch Processing

SQS supports batch operations, but batch APIs can return partial failures.

For example, `SendMessageBatch` and `DeleteMessageBatch` can return successful and failed entries in the same response.

Do not assume that an HTTP-successful batch API response means every entry succeeded.

### Inspect batch response fields

For batch operations, inspect:

- `Successful`
- `Failed`
- `Id`
- `SenderFault`
- `Code`
- `Message`

Retry only failed entries where appropriate.

Avoid retrying the entire batch blindly because successful entries may be submitted again.

For FIFO queues, preserve the original message group and deduplication semantics during retries.

## Monitor SQS with CloudWatch

CloudWatch provides queue-level metrics that help identify message accumulation, processing delays, and consumer capacity problems.

The namespace is:

```text
AWS/SQS
```

### Important metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate available message count | Detect queue backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate in-flight message count | Detect processing or acknowledgment problems |
| `ApproximateNumberOfMessagesDelayed` | Approximate delayed message count | Investigate message delays |
| `NumberOfMessagesSent` | Messages sent to the queue | Measure incoming workload |
| `NumberOfMessagesReceived` | Messages received by consumers | Measure retrieval activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Measure acknowledgment activity |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Detect processing delays |
| `NumberOfEmptyReceives` | Receive requests that returned no messages | Investigate polling efficiency |

SQS metrics are approximate and are not guaranteed to provide an instantaneous representation of queue state.

### Query queue metrics

List available metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=orders-processing \
    --region "$AWS_REGION"
```

Retrieve the approximate visible message count:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-processing \
    --start-time "2026-11-24T00:00:00Z" \
    --end-time "2026-11-24T01:00:00Z" \
    --period 300 \
    --statistics Average Maximum \
    --region "$AWS_REGION"
```

Use timestamps appropriate to the investigation window.

### Recommended alarms

| Alarm | Suggested condition | Purpose |
|---|---|---|
| Queue backlog | Visible messages above workload threshold | Detect consumer lag |
| Oldest message age | Age exceeds processing SLO | Detect delayed processing |
| DLQ messages | Visible messages greater than zero | Detect failed processing |
| In-flight messages | Sustained high value | Investigate slow consumers |
| Empty receives | Unusually high relative to throughput | Investigate polling inefficiency |

Thresholds should be based on workload characteristics and service-level objectives rather than arbitrary universal values.

### Interpret metrics together

A high visible message count alone does not identify the root cause.

For example:

- Increasing sent messages with flat receive activity suggests a consumer polling or capacity problem.
- Increasing receive activity with low deletion activity suggests processing or acknowledgment problems.
- High in-flight messages with increasing message age suggests slow processing or stuck consumers.
- A growing DLQ indicates repeated processing failures or a configuration problem.

Combine CloudWatch metrics with application-level processing metrics.

## Logging and Observability

SQS queue metrics cannot explain every application-level failure.

A production consumer should emit structured logs containing enough context to trace a message through the system.

Recommended fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable business event identifier |
| `message_id` | SQS message identifier |
| `correlation_id` | Cross-service request tracing |
| `queue_name` | Queue identification |
| `consumer_name` | Consumer application identification |
| `receive_count` | Retry investigation |
| `processing_duration_ms` | Performance analysis |
| `result` | Processing outcome |
| `error_type` | Failure classification |

Avoid logging:

- Credentials.
- Access tokens.
- Full sensitive payloads.
- Personal data without a justified operational need.
- Receipt handles unless there is a controlled debugging requirement.

### Application metrics

Track application-level metrics such as:

- Messages received per second.
- Messages successfully processed.
- Messages failed.
- Messages retried.
- Duplicate events detected.
- Processing duration.
- Database transaction duration.
- External dependency latency.
- Worker concurrency.
- Worker crashes.

Use stable, low-cardinality metric labels. Do not use individual message IDs or customer IDs as metric dimensions.

## Scaling and Throughput Investigation

A queue backlog generally indicates that incoming workload exceeds the consumer's effective processing capacity.

A useful approximation is:

\[
\text{Backlog Growth Rate} =
\text{Incoming Rate} - \text{Successful Processing Rate}
\]

If the incoming rate remains higher than the successful processing rate, the backlog continues to grow.

### Investigate consumer capacity

Review:

- Number of active workers.
- Messages retrieved per poll.
- Processing duration.
- Batch size.
- Database connection pool size.
- Downstream API rate limits.
- CPU and memory utilization.
- Container or Lambda concurrency.
- Visibility timeout.
- FIFO message group distribution.

### Scaling considerations

| Consumer model | Scaling consideration |
|---|---|
| EC2 workers | Scale instance count and worker processes |
| ECS | Scale task count using backlog and processing metrics |
| EKS | Scale deployments and worker concurrency |
| Lambda | Review event source mapping concurrency and batch configuration |
| Celery workers | Review concurrency, prefetching, and acknowledgment behavior |

For Lambda event source mappings, inspect batch size, concurrency, failure handling, and partial batch response configuration. A failed batch can cause successful records to be retried unless partial batch failure reporting is configured and handled correctly.

### Avoid uncontrolled scaling

Increasing consumer concurrency without checking downstream capacity can make the system less reliable.

For example, scaling workers from 10 to 100 may overload PostgreSQL or an external API.

Scale the complete processing path, not only the SQS consumer.

## Security and Operational Considerations

SQS troubleshooting should preserve least privilege and protect message contents.

### Security checklist

- Use IAM roles rather than long-lived access keys.
- Restrict `sqs:*` permissions.
- Scope policies to specific queue ARNs.
- Use queue resource policies carefully for cross-account and service integrations.
- Enable server-side encryption where required.
- Protect customer-managed KMS keys.
- Use HTTPS for AWS API communication.
- Restrict VPC endpoint access where appropriate.
- Avoid exposing message payloads in application logs.
- Review DLQ access because failed messages may contain sensitive data.
- Audit policy and configuration changes using CloudTrail.

### Operational safety

The following actions can affect production processing:

| Operation | Risk |
|---|---|
| `SendMessage` | Injects a real message |
| `ReceiveMessage` | Makes messages temporarily invisible |
| `DeleteMessage` | Permanently removes a message |
| `ChangeMessageVisibility` | Changes retry and recovery timing |
| `PurgeQueue` | Removes messages from the queue |
| `SetQueueAttributes` | Changes queue behavior |
| `StartMessageMoveTask` | Moves messages from a DLQ |
| `DeleteQueue` | Deletes the queue and its messages |

Never use `PurgeQueue` as a routine troubleshooting step. It permanently removes messages and cannot be reversed.

Before making a production change:

1. Capture the existing configuration.
2. Identify the affected queue and consumers.
3. Understand the impact on in-flight messages.
4. Confirm rollback options.
5. Apply the smallest necessary change.
6. Validate the end-to-end processing path.

## Disaster Recovery Considerations

SQS is a regional service. Queue configuration and messages should not be assumed to be automatically replicated to another AWS region.

A production recovery strategy should account for:

- Queue infrastructure recreation.
- IAM and resource policies.
- KMS key availability.
- DLQ configuration.
- Producer configuration changes.
- Consumer deployment.
- Message replay.
- Idempotency during recovery.
- Regional dependency availability.

For critical workloads, maintain infrastructure definitions in Terraform or CloudFormation and define how messages are recovered from durable application storage, upstream systems, or regional replication mechanisms.

Do not treat a recreated queue as a restoration of the original queue. A new queue does not automatically recover the original messages, policies, or operational state.

## Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming successful `SendMessage` means processing succeeded | SQS acceptance and consumer processing are separate stages | Trace the message through the consumer |
| Deleting messages before committing business data | Can cause permanent data loss | Commit durable changes before deletion |
| Setting an extremely short visibility timeout | Causes unnecessary redelivery | Align timeout with processing duration |
| Setting an extremely long visibility timeout | Delays recovery after worker failure | Use appropriate timeout and visibility extensions |
| Treating receipt handles as permanent IDs | Receipt handles change across receives | Use stable application event IDs |
| Increasing worker count without capacity analysis | Can overload downstream services | Scale based on end-to-end capacity |
| Retrying every batch entry after partial failure | Can duplicate successful operations | Retry only failed entries |
| Ignoring DLQ messages | Allows permanent failures to accumulate | Alert and investigate DLQ activity |
| Using `ReceiveMessage` casually in production | Changes message visibility | Use controlled inspection procedures |
| Assuming FIFO means exactly-once business processing | Consumer retries can still repeat operations | Implement idempotent consumers |
| Treating IAM simulation as complete proof | Other policy layers can still deny access | Inspect the complete authorization path |
| Purging a queue to resolve a backlog | Permanently deletes queued messages | Identify and resolve the processing bottleneck |

## Production Troubleshooting Runbook

Use this sequence during a production incident.

### Initial triage

- [ ] Confirm AWS account and region.
- [ ] Identify the exact queue URL and ARN.
- [ ] Confirm standard or FIFO queue.
- [ ] Identify affected producers and consumers.
- [ ] Determine when the issue started.
- [ ] Check recent deployments and infrastructure changes.

### Queue inspection

- [ ] Retrieve all queue attributes.
- [ ] Check visible, in-flight, and delayed message counts.
- [ ] Inspect visibility timeout and retention period.
- [ ] Inspect redrive policy and DLQ.
- [ ] Verify encryption configuration.

### Producer investigation

- [ ] Verify the deployed queue URL.
- [ ] Inspect producer logs and API errors.
- [ ] Verify `sqs:SendMessage`.
- [ ] Inspect queue resource policy.
- [ ] Check KMS authorization where applicable.
- [ ] Check network connectivity.

### Consumer investigation

- [ ] Verify the worker is running.
- [ ] Verify `sqs:ReceiveMessage` and `sqs:DeleteMessage`.
- [ ] Inspect polling and long-polling configuration.
- [ ] Review processing duration and exceptions.
- [ ] Check visibility timeout behavior.
- [ ] Verify database and external dependencies.
- [ ] Confirm deletion occurs after durable processing.

### Recovery and validation

- [ ] Inspect DLQ messages.
- [ ] Identify poison messages and permanent failures.
- [ ] Confirm idempotency before replay.
- [ ] Apply the smallest corrective change.
- [ ] Validate producer-to-consumer processing.
- [ ] Confirm queue backlog is decreasing.
- [ ] Monitor DLQ activity and processing latency.
- [ ] Record root cause and preventive actions.

## Key Takeaways

- SQS troubleshooting must follow the complete message lifecycle: production, retrieval, processing, acknowledgment, and retry.
- Visibility timeout, receipt handles, and explicit message deletion are central to understanding repeated delivery and message loss.
- Standard and FIFO queues have different ordering and throughput behavior, but neither eliminates the need for idempotent consumers.
- Diagnose queue backlog using CloudWatch metrics together with application logs, processing latency, and downstream dependency health.
- Treat DLQ replay, message deletion, queue purging, and configuration changes as controlled production operations.