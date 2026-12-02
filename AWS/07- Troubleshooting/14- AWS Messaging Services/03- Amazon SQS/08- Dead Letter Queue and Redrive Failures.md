# 08- Dead Letter Queue and Redrive Failures

## Overview

Amazon Simple Queue Service (SQS) dead-letter queues (DLQs) isolate messages that cannot be processed successfully from their source queues. They prevent repeatedly failing messages from consuming normal processing capacity and provide a controlled path for investigation and recovery.

A message typically reaches a DLQ after its receive count exceeds the source queue's configured `maxReceiveCount` in the redrive policy. This usually indicates that a consumer repeatedly received the message without successfully deleting it.

However, a DLQ does not automatically resolve message-processing failures. Production systems must monitor both the movement of messages into the DLQ and the recovery process that moves them back to a source queue or another destination.

Common failure scenarios include:

- Messages repeatedly fail application processing.
- Consumers crash before deleting messages.
- Visibility timeouts expire while processing is still running.
- Invalid message payloads repeatedly trigger exceptions.
- Source and DLQ configurations are incorrect.
- Queue permissions prevent message movement.
- KMS permissions prevent access to encrypted queues.
- Redrive operations fail or move messages into an unhealthy destination.
- Replayed messages cause duplicate business operations.

This document covers SQS DLQ behavior, redrive configuration, failure diagnosis, recovery procedures, and production reliability practices.

## Dead-Letter Queue Architecture

A DLQ is a separate SQS queue associated with a source queue through a redrive policy.

The source queue continues receiving normal messages. Messages that repeatedly fail processing can eventually become eligible for movement to the DLQ.

### Standard DLQ architecture

```mermaid
flowchart TD
    A[Producer Service] --> B[Source SQS Queue]
    B --> C[Consumer Workers]

    C -->|Processing succeeds| D[Delete Message]
    C -->|Processing fails| E[Message Not Deleted]

    E --> F[Visibility Timeout Expires]
    F --> B

    B -->|Receive count exceeds maxReceiveCount| G[Dead-Letter Queue]

    G --> H[Investigation]
    H --> I[Fix Root Cause]
    I --> J[Redrive or Controlled Replay]
    J --> B
```

### Why DLQs exist

Without a DLQ, a permanently failing message can repeatedly return to the source queue and consume consumer capacity.

For example, a payment-processing worker may repeatedly fail on an event containing an invalid currency code. If the message remains in the source queue, it can continue consuming processing time and generate repeated errors.

A DLQ isolates the problematic message so that other messages can continue processing.

Benefits include:

- Isolation of poison messages.
- Reduced repeated processing overhead.
- Improved visibility into persistent failures.
- Controlled recovery and replay.
- Better operational investigation.
- Protection of normal consumer throughput.

A DLQ does not guarantee that every failed message will be preserved under every failure condition. Queue retention, permissions, encryption, and message lifecycle behavior must still be configured correctly.

## Redrive Policy and maxReceiveCount

A source queue uses a redrive policy to identify its DLQ and define the maximum receive count.

The policy contains:

| Attribute | Description |
|---|---|
| `deadLetterTargetArn` | ARN of the destination DLQ |
| `maxReceiveCount` | Maximum receive count before a message becomes eligible for movement to the DLQ |

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

When a message is received repeatedly without successful deletion, SQS increments its receive count. Once the configured threshold is exceeded, the message becomes eligible for movement to the DLQ.

The receive count is not the number of application exceptions. A consumer can receive a message and fail before executing business logic, or the visibility timeout can expire while processing is still running.

### Choosing maxReceiveCount

A very low value can send messages to the DLQ because of temporary failures.

A very high value can cause poison messages to consume resources repeatedly.

Consider:

- Expected transient failure frequency.
- Consumer processing duration.
- Visibility timeout.
- Downstream dependency availability.
- Retry behavior inside the application.
- Business impact of delayed processing.

Example configuration:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
  }'
```

Use infrastructure as code for production queue configuration instead of relying on manual CLI changes.

### Inspect the redrive policy

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders \
  --attribute-names All
```

Inspect:

- `RedrivePolicy`
- `RedriveAllowPolicy`
- `VisibilityTimeout`
- `MessageRetentionPeriod`
- `ReceiveMessageWaitTimeSeconds`
- `KmsMasterKeyId`
- `QueueArn`

A missing or incorrect redrive policy can prevent the expected DLQ behavior.

## Standard Queue and FIFO Queue DLQ Considerations

SQS supports standard and FIFO queues. DLQ behavior has important differences between them.

| Consideration | Standard queue | FIFO queue |
|---|---|---|
| Message ordering | Best-effort ordering | Ordering within a message group |
| Duplicate delivery | Possible | Possible within the service's delivery semantics |
| DLQ support | Supported | Supported |
| Redrive ordering | Original ordering is not guaranteed | Moving messages to a DLQ can break the exact ordering of a message group |
| Recovery design | Usually suitable for independent events | Requires careful handling of ordering dependencies |

### Standard queues

Standard queues provide at-least-once message delivery.

A message may be delivered more than once, so consumers must be idempotent.

Moving a message to a DLQ helps isolate repeated failures, but it does not guarantee that all related messages remain in their original order.

### FIFO queues

FIFO queues preserve ordering within a message group under normal processing conditions.

Moving a failed message to a DLQ can allow subsequent messages in the same group to progress, depending on the processing and redrive behavior.

This can break application-level sequencing assumptions.

For example, consider an account event stream:

```text
AccountCreated
AccountBalanceUpdated
AccountClosed
```

If `AccountBalanceUpdated` moves to a DLQ while `AccountClosed` continues processing, the application may observe an invalid business sequence.

For FIFO workflows:

- Use stable message group identifiers.
- Preserve business ordering requirements.
- Investigate failed messages before replay.
- Consider whether subsequent events must be blocked.
- Validate sequence numbers or aggregate versions during processing.

Do not assume that replaying a DLQ message restores the original processing order automatically.

## Common Causes of Messages Entering a DLQ

A message entering a DLQ is an operational symptom. The root cause may be in the producer, consumer, queue configuration, or a downstream dependency.

### Application processing failures

Common application-level causes include:

- Invalid JSON payloads.
- Missing required fields.
- Unsupported event versions.
- Database constraint violations.
- Unhandled exceptions.
- Incorrect business validation.
- External API failures.

Example:

```python
def process_order_event(event: dict) -> None:
    order_id = event["order_id"]
    amount = event["amount"]

    if amount <= 0:
        raise ValueError("Order amount must be positive")

    save_order(order_id, amount)
```

If the event does not contain the expected fields, the consumer may fail repeatedly.

Use schema validation and explicit error classification to distinguish permanent failures from transient failures.

### Consumer crashes

A consumer may crash after receiving a message but before deleting it.

Examples:

- Container termination.
- Kubernetes pod eviction.
- Process out-of-memory termination.
- Worker restart.
- Deployment interruption.
- Unhandled runtime exception.

When the visibility timeout expires, the message becomes available again.

If the consumer repeatedly crashes while processing the same message, its receive count can increase until it is moved to the DLQ.

### Visibility timeout problems

The visibility timeout controls how long a received message remains hidden from other consumers.

If processing takes longer than the visibility timeout, another consumer may receive the same message while the original worker is still processing it.

This can result in:

- Duplicate processing.
- Concurrent execution of the same event.
- Repeated database updates.
- Increased receive counts.
- Premature movement to the DLQ.

Set the visibility timeout according to realistic processing duration and extend it when necessary for long-running operations.

### Downstream dependency failures

A consumer may depend on:

- PostgreSQL.
- Redis.
- External REST APIs.
- gRPC services.
- Payment gateways.
- Other AWS services.

A prolonged dependency outage can cause repeated message failures.

Use bounded retries, circuit breakers, connection timeouts, and dependency health monitoring.

### Incorrect consumer deletion behavior

A consumer must delete a message only after the required processing has completed successfully.

Incorrect sequence:

```python
delete_message(receipt_handle)
process_business_operation(event)
```

If processing fails after deletion, the message is permanently removed from the queue.

Correct sequence:

```python
process_business_operation(event)
delete_message(receipt_handle)
```

The second sequence reduces message loss but still requires idempotency because processing can succeed while deletion fails.

## Visibility Timeout and Receive Count Failures

Visibility timeout and receive count are closely related to DLQ behavior.

### Message lifecycle

```mermaid
sequenceDiagram
    participant W as Worker
    participant Q as SQS Queue
    participant D as DLQ

    W->>Q: ReceiveMessage
    Q-->>W: Message and ReceiptHandle
    Note over Q: Message becomes invisible

    W->>W: Process message
    alt Processing succeeds
        W->>Q: DeleteMessage
        Q-->>W: Message deleted
    else Processing fails
        Note over W,Q: Message is not deleted
        Note over Q: Visibility timeout expires
        Q->>Q: Message becomes visible again
        Q->>Q: Receive count increases on next receive
        alt Receive count exceeds threshold
            Q->>D: Move message to DLQ
        else Retry processing
            Q->>W: Message becomes available
        end
    end
```

### Visibility timeout recommendations

| Processing behavior | Recommendation |
|---|---|
| Short processing operation | Configure a timeout longer than normal execution |
| Variable processing duration | Use visibility timeout extension |
| Long-running job | Extend visibility using `ChangeMessageVisibility` |
| External API dependency | Include realistic timeout and retry budgets |
| Worker shutdown | Allow in-flight processing to complete or make messages visible safely |

For Lambda event source mappings, configure the queue visibility timeout according to AWS requirements for the function timeout and batching behavior.

### Extend visibility timeout

For long-running processing, a worker can extend the message visibility timeout.

```python
import boto3

sqs = boto3.client("sqs")


def extend_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

The receipt handle belongs to a particular receive operation. Use the latest receipt handle returned by SQS.

Avoid extending visibility indefinitely. A worker that becomes unhealthy while holding a message can delay recovery.

## DLQ Configuration Failures

A DLQ can exist but still fail to receive messages because of incorrect configuration or permissions.

### Incorrect dead-letter target ARN

The source queue's `deadLetterTargetArn` must identify a valid queue.

Common problems:

- Incorrect account ID.
- Incorrect Region.
- Queue was deleted or replaced.
- Standard and FIFO queue types do not match.
- Wrong environment's DLQ ARN.

For FIFO queues, the DLQ must also be FIFO. For standard queues, use a standard DLQ.

Inspect the configured target:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders \
  --attribute-names RedrivePolicy
```

### Redrive allow policy failures

A DLQ can restrict which source queues are allowed to use it through its `RedriveAllowPolicy`.

The policy supports these permissions:

| Permission | Behavior |
|---|---|
| `allowAll` | Allows source queues to use the DLQ, subject to service and account constraints |
| `byQueue` | Allows only explicitly listed source queue ARNs |
| `denyAll` | Prevents source queues from using the DLQ |

Example policy:

```json
{
  "redrivePermission": "byQueue",
  "sourceQueueArns": [
    "arn:aws:sqs:ap-south-1:123456789012:orders"
  ]
}
```

Apply it using:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-dlq \
  --attributes '{
    "RedriveAllowPolicy": "{\"redrivePermission\":\"byQueue\",\"sourceQueueArns\":[\"arn:aws:sqs:ap-south-1:123456789012:orders\"]}"
  }'
```

Use `byQueue` when the DLQ should accept messages only from known source queues.

The `sourceQueueArns` list has service-defined limits. Verify current constraints before designing a shared DLQ architecture.

### Queue type mismatch

The source and DLQ must use compatible queue types.

| Source queue | Compatible DLQ |
|---|---|
| Standard | Standard |
| FIFO | FIFO |

A standard source queue cannot use a FIFO DLQ, and a FIFO source queue cannot use a standard DLQ.

### Retention period problems

Messages in a DLQ have their own retention period.

If messages remain in the DLQ longer than the retention period, they are deleted automatically.

For standard queues, the original enqueue timestamp is retained when a message moves to a DLQ, while the age reported by `ApproximateAgeOfOldestMessage` reflects time since movement to the DLQ. Consequently, the original message can expire based on its original retention lifecycle.

For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

Configure DLQ retention long enough to support investigation and recovery. For standard queues, the DLQ retention period should generally be longer than the source queue retention period.

## Redrive Failures

Redrive moves messages from a DLQ back to a source queue or another supported destination.

SQS provides a managed redrive operation through `StartMessageMoveTask`.

Redrive can fail because of:

- Incorrect source DLQ ARN.
- Invalid destination queue.
- Incompatible queue types.
- Missing permissions.
- KMS access problems.
- Queue configuration errors.
- Invalid or unsupported operation parameters.
- Service quotas or concurrent redrive constraints.
- Source or destination queue availability issues.

A successful redrive operation does not prove that the destination consumer can process the messages successfully.

### Redrive lifecycle

```mermaid
flowchart TD
    A[Messages in DLQ] --> B[Investigate Failure]
    B --> C[Fix Root Cause]
    C --> D[Validate Destination Queue]
    D --> E[Start Redrive Task]
    E --> F{Task Started?}

    F -->|No| G[Inspect API Error and Permissions]
    F -->|Yes| H[Monitor Redrive Task]

    H --> I{Task Completed?}
    I -->|No| J[Inspect Task Status and Failure Details]
    I -->|Yes| K[Monitor Destination Queue]

    K --> L{Consumer Processing Healthy?}
    L -->|No| M[Stop Further Recovery and Investigate]
    L -->|Yes| N[Verify Business Completion]
```

### Inspect messages in the DLQ

```bash
aws sqs receive-message \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-dlq \
  --max-number-of-messages 10 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All
```

Review:

- Message body.
- Message attributes.
- Approximate receive count.
- Sent timestamp.
- Message group ID for FIFO messages.
- Deduplication-related metadata where applicable.

Receiving a message makes it temporarily invisible. Do not use operational inspection scripts that repeatedly receive messages without a controlled visibility and deletion strategy.

## Starting and Monitoring a Redrive Task

### Start redrive

Use `start-message-move-task` to initiate a managed redrive operation.

```bash
aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:orders-dlq \
  --destination-arn arn:aws:sqs:ap-south-1:123456789012:orders
```

The destination ARN can be omitted when using the source queue's configured redrive destination where supported.

The operation returns a task handle and task identifier.

### Inspect redrive task status

```bash
aws sqs list-message-move-tasks \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:orders-dlq \
  --max-results 10
```

Inspect:

- Task handle.
- Status.
- Source ARN.
- Destination ARN.
- Approximate number of messages moved.
- Approximate number of messages to move.
- Failure reason where available.

Possible task states include:

| Status | Meaning |
|---|---|
| `RUNNING` | Redrive task is executing |
| `COMPLETED` | Task completed |
| `CANCELLING` | Cancellation is in progress |
| `CANCELLED` | Task was cancelled |
| `FAILED` | Task failed |

Use the returned task handle with `cancel-message-move-task` when a running operation needs to be stopped.

```bash
aws sqs cancel-message-move-task \
  --task-handle "TASK_HANDLE_FROM_START_OPERATION"
```

Do not assume cancellation reverses messages already moved. Validate the destination queue and task results before restarting recovery.

### Redrive velocity

SQS supports a configurable maximum message movement rate for managed redrive operations.

A velocity setting controls how quickly messages are moved.

Use a conservative rate when:

- The destination queue has limited consumer capacity.
- Messages trigger expensive database operations.
- External APIs have strict rate limits.
- The DLQ contains a large backlog.
- The destination queue is already processing normal traffic.

Avoid redriving a large DLQ backlog into an overloaded source queue. This can create a second incident by overwhelming consumers and downstream dependencies.

## Redrive Permissions and IAM Failures

Redrive operations require appropriate permissions.

The identity starting the task must have the required SQS permissions for the source and destination queues. The exact permissions depend on the operation and queue configuration.

Commonly relevant permissions include:

- `sqs:StartMessageMoveTask`
- `sqs:CancelMessageMoveTask`
- `sqs:ListMessageMoveTasks`
- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`
- `sqs:SendMessage` for applicable destination operations

Use least-privilege policies scoped to the required queue ARNs.

### Example IAM policy

The following is an illustrative policy for an operational role that starts, monitors, and cancels redrive tasks and inspects the relevant queues.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageRedriveTasks",
      "Effect": "Allow",
      "Action": [
        "sqs:StartMessageMoveTask",
        "sqs:CancelMessageMoveTask",
        "sqs:ListMessageMoveTasks"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
    },
    {
      "Sid": "InspectQueues",
      "Effect": "Allow",
      "Action": [
        "sqs:GetQueueAttributes",
        "sqs:ReceiveMessage"
      ],
      "Resource": [
        "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
        "arn:aws:sqs:ap-south-1:123456789012:orders"
      ]
    }
  ]
}
```

This example is not a universal complete policy for every redrive configuration. Validate the authorization requirements for the actual source, destination, queue policies, and encryption setup.

### Common IAM errors

| Error | Possible cause |
|---|---|
| `AccessDenied` | Missing IAM permission |
| `AccessDenied` on destination | Destination queue policy or authorization issue |
| KMS access denied | Missing key permissions |
| Invalid destination | Incorrect ARN or incompatible queue type |
| Redrive allow policy rejection | Source queue is not permitted to use the DLQ |

Use CloudTrail to investigate API calls and identify the principal responsible for failed redrive attempts.

## KMS Encryption and DLQ Failures

Encrypted SQS queues introduce additional authorization dependencies.

A source queue and DLQ may use different KMS keys. A redrive operation or consumer may require access to more than one key.

Potential problems include:

- The operational role cannot decrypt source messages.
- The destination queue cannot use its configured KMS key.
- The key policy does not allow the required principal.
- A KMS key is disabled or pending deletion.
- Cross-account key permissions are incomplete.

### KMS troubleshooting checklist

1. Inspect `KmsMasterKeyId` on both queues.
2. Verify that the keys are enabled.
3. Review key policies.
4. Review IAM permissions.
5. Validate cross-account grants where applicable.
6. Inspect CloudTrail KMS events for denied operations.
7. Confirm that the consumer and redrive roles have the required access.

Relevant KMS permissions may include:

- `kms:Decrypt`
- `kms:GenerateDataKey`
- `kms:DescribeKey`

The exact permissions depend on the encryption configuration and operation.

Do not solve KMS authorization failures by granting unrestricted key access. Restrict key usage to approved principals and service contexts.

## Monitoring DLQ Health

A DLQ requires independent monitoring.

A queue can contain failed messages for days without affecting normal processing if nobody monitors its backlog.

### Important SQS metrics

| Metric | Description | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate number of available messages | Measures DLQ backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of in-flight messages | Detects active inspection or replay |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest message | Measures recovery delay |
| `NumberOfMessagesSent` | Messages sent to the queue | Tracks incoming activity |
| `NumberOfMessagesReceived` | Messages received by consumers | Tracks inspection and processing activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Tracks message removal |

SQS metrics are approximate and should be interpreted accordingly.

### DLQ monitoring dashboard

A production dashboard should include:

- Source queue backlog.
- DLQ visible message count.
- DLQ oldest message age.
- DLQ receive and delete activity.
- Redrive task status.
- Destination queue backlog.
- Consumer processing errors.
- Consumer processing latency.

### Recommended alarms

| Alarm | Example condition | Response |
|---|---|---|
| DLQ backlog | Visible messages greater than zero | Investigate failed messages |
| DLQ growth | Backlog increases across consecutive periods | Identify recurring failures |
| Oldest message age | Above recovery SLO | Prioritize delayed recovery |
| Redrive failure | Task enters `FAILED` | Inspect permissions and configuration |
| Destination queue backlog | Above safe capacity | Reduce redrive velocity |
| Consumer errors | Sustained increase after replay | Stop replay and investigate |

For critical workflows, alert on any DLQ message. For high-volume systems, use thresholds that reflect business impact and normal operational behavior.

## Application-Level DLQ Investigation

Native SQS metrics show queue behavior but do not explain why a particular message failed.

Consumers should produce structured logs containing identifiers and failure classifications.

Recommended fields:

```json
{
  "timestamp": "2026-11-26T10:30:00Z",
  "level": "ERROR",
  "service": "order-worker",
  "event_id": "evt-82a91",
  "message_id": "sqs-message-id",
  "receive_count": 5,
  "error_type": "ValidationError",
  "error_message": "Unsupported currency code",
  "operation": "process_order",
  "status": "failed"
}
```

Avoid logging sensitive payload fields.

### Classify processing failures

| Failure type | Example | Recommended handling |
|---|---|---|
| Transient | Temporary database outage | Bounded retry |
| Dependency throttling | External API returns throttling response | Backoff and retry |
| Permanent validation | Invalid event schema | DLQ and investigation |
| Business rejection | Unsupported operation | Explicit rejection or quarantine |
| Programming defect | Unhandled exception | Fix code and controlled replay |
| Authorization | Missing IAM permission | Correct permissions before replay |

Do not send every exception directly to the DLQ without understanding its retry characteristics.

Transient failures should have an opportunity to recover. Permanent failures should not consume unlimited retry capacity.

### Example: Consumer error handling

```python
import json
import logging

logger = logging.getLogger(__name__)


class PermanentMessageError(Exception):
    pass


class TransientProcessingError(Exception):
    pass


def process_sqs_record(record: dict) -> None:
    message_id = record["messageId"]

    try:
        event = json.loads(record["body"])

        if not isinstance(event, dict):
            raise PermanentMessageError(
                "Message body must be a JSON object"
            )

        event_id = event.get("event_id")
        order_id = event.get("order_id")

        if not event_id or not order_id:
            raise PermanentMessageError(
                "Required event fields are missing"
            )

        process_order_idempotently(
            event_id=event_id,
            order_id=order_id,
        )

        logger.info(
            "SQS message processed",
            extra={
                "message_id": message_id,
                "event_id": event_id,
                "status": "success",
            },
        )

    except PermanentMessageError:
        logger.exception(
            "Permanent SQS message failure",
            extra={"message_id": message_id},
        )
        raise

    except TransientProcessingError:
        logger.exception(
            "Transient SQS processing failure",
            extra={"message_id": message_id},
        )
        raise
```

The example intentionally leaves acknowledgement to the queue integration layer.

For a manually polled SQS worker, delete the message only after successful processing. For Lambda event source mappings, configure partial batch response behavior when processing records independently.

Do not catch and suppress exceptions if the message must be retried or reported as failed.

## Partial Batch Failures with Lambda

When Lambda consumes SQS messages through an event source mapping, a function invocation may receive multiple records in one batch.

Without partial batch response handling, a failed record can cause the entire batch to be retried.

This can result in successfully processed records being delivered again.

Enable `ReportBatchItemFailures` when the consumer can identify individual failed records.

### Example Lambda handler

```python
import json
import logging

logger = logging.getLogger(__name__)


def lambda_handler(event: dict, context) -> dict:
    batch_item_failures = []

    for record in event["Records"]:
        message_id = record["messageId"]

        try:
            message = json.loads(record["body"])
            process_order_idempotently(message)

        except Exception:
            logger.exception(
                "SQS record processing failed",
                extra={"message_id": message_id},
            )

            batch_item_failures.append({
                "itemIdentifier": message_id
            })

    return {
        "batchItemFailures": batch_item_failures
    }
```

Configure the event source mapping with the `ReportBatchItemFailures` response type.

The handler must return the SQS message identifier for each failed record. Returning an incorrect identifier can prevent the expected partial failure behavior.

Partial batch responses reduce unnecessary retries, but they do not remove the need for idempotency.

## Redrive Recovery Strategies

Redrive should happen only after the root cause has been understood and the destination consumer is ready.

### Managed redrive

Use SQS managed redrive when the goal is to move messages from a DLQ back to a source queue or another supported destination.

Advantages:

- AWS-managed message movement.
- Task status visibility.
- Configurable movement velocity.
- No need to manually receive and resend every message.

Limitations:

- Requires correct queue configuration and permissions.
- Does not fix invalid payloads.
- Does not guarantee successful business processing.
- Can overload destination consumers if movement is too fast.
- Does not automatically preserve every application-level ordering assumption.

### Application-controlled replay

Application-controlled replay is useful when messages require transformation or selective recovery.

Example workflow:

```mermaid
flowchart TD
    A[DLQ Messages] --> B[Read and Inspect]
    B --> C[Classify Failure]
    C --> D{Message Recoverable?}

    D -->|No| E[Keep Quarantined]
    D -->|Yes| F[Apply Approved Transformation]
    F --> G[Validate Event]
    G --> H[Publish to Recovery Queue]
    H --> I[Process Idempotently]
    I --> J[Verify Business Outcome]
```

Use application-controlled replay when:

- Event schemas changed.
- Some messages require manual correction.
- Only selected messages should be recovered.
- The original source queue must remain untouched.
- Business operations require approval before replay.

Keep the original message and record the transformation history for auditability.

### Avoid uncontrolled replay

Do not blindly copy every DLQ message back into the source queue.

This can cause:

- Duplicate business operations.
- Repeated poison-message failures.
- Sudden traffic spikes.
- Database connection exhaustion.
- External API throttling.
- FIFO ordering violations.

Use bounded replay batches and verify consumer health between batches.

## Idempotency During Redrive

Redrive can cause previously attempted messages to be processed again.

A consumer must be designed to handle duplicate delivery safely.

### PostgreSQL idempotency example

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A consumer can use a unique event identifier to prevent duplicate processing.

The idempotency record and business operation should be committed in the same database transaction whenever possible.

Conceptually:

```text
BEGIN TRANSACTION

1. Insert event_id into processed_events.
2. If event_id already exists, skip duplicate processing.
3. Execute business operation.
4. Commit transaction.

COMMIT
```

If the transaction fails, both the idempotency record and business changes should roll back.

For workflows involving external APIs, database transactions alone cannot guarantee exactly-once effects. Use provider idempotency keys, durable operation records, and reconciliation where supported.

## Infrastructure as Code

Manage source queues, DLQs, redrive policies, and access policies together.

### Terraform example

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "orders" {
  name                      = "orders"
  visibility_timeout_seconds = 120
  message_retention_seconds = 345600

  sqs_managed_sse_enabled = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })

  depends_on = [
    aws_sqs_queue.orders_dlq
  ]
}
```

This example uses SQS-managed server-side encryption. Use a customer-managed KMS key when organizational security or key-management requirements demand it.

The DLQ retention period is longer than the source queue retention period, which is generally recommended for standard queues.

### Configure a redrive allow policy

```hcl
resource "aws_sqs_queue_redrive_allow_policy" "orders_dlq" {
  queue_url = aws_sqs_queue.orders_dlq.id

  redrive_allow_policy = jsonencode({
    redrivePermission = "byQueue"
    sourceQueueArns = [
      aws_sqs_queue.orders.arn
    ]
  })
}
```

The source queue and DLQ should be deployed with appropriate dependency ordering.

Validate Terraform plans before applying production changes. Changes to queue names, encryption, and other immutable or replacement-sensitive attributes can have significant operational consequences.

## Security and Operational Considerations

DLQs often contain messages that failed because of application defects, authorization problems, or malformed input. They may also contain sensitive business data.

Apply the same security standards to DLQs as to source queues.

### Security requirements

- Encrypt queues at rest.
- Restrict DLQ access to authorized operational roles.
- Use least-privilege IAM policies.
- Protect KMS keys and key policies.
- Avoid exposing message bodies in logs.
- Audit receive, delete, and redrive operations.
- Restrict cross-account access.
- Protect replay tooling from unauthorized use.

### Operational requirements

- Assign ownership for each DLQ.
- Define alert severity and escalation procedures.
- Document common failure classifications.
- Establish a message inspection process.
- Define replay approval requirements.
- Monitor DLQ retention.
- Test redrive procedures in non-production environments.
- Maintain recovery runbooks.
- Record redrive task identifiers and outcomes.

A DLQ should never become an unowned storage location for failed production events.

## Production Troubleshooting Checklist

| Symptom | Likely cause | Investigation |
|---|---|---|
| Messages repeatedly return to source queue | Processing failure or visibility timeout | Inspect consumer logs and receive count |
| Messages enter DLQ unexpectedly | `maxReceiveCount` too low or consumer instability | Review retry history and processing duration |
| Messages do not reach DLQ | Missing redrive policy or invalid target | Inspect source queue attributes |
| DLQ rejects source queue association | Incorrect `RedriveAllowPolicy` | Verify permitted source queue ARNs |
| FIFO redrive configuration fails | Queue type mismatch | Verify both queues are FIFO |
| Redrive task cannot start | IAM, queue configuration, or service restriction | Inspect API response and CloudTrail |
| Redrive task fails | Permission, destination, or encryption problem | Inspect task status and KMS policies |
| Redriven messages fail again | Original application defect remains | Fix root cause before retrying |
| Destination queue becomes overloaded | Redrive velocity too high | Reduce movement rate and scale consumers |
| Duplicate business operations occur | Missing idempotency | Implement transactional deduplication |
| DLQ messages disappear | Retention period expired | Review retention and message age |
| FIFO workflow becomes inconsistent | Replay violates message-group ordering | Validate business sequence before recovery |

## Key Takeaways

- A DLQ isolates repeatedly failing messages, but reliable recovery requires correct redrive policies, queue permissions, retention, and monitoring.
- `maxReceiveCount` and visibility timeout directly influence when messages become eligible for DLQ movement.
- Redrive failures commonly involve incorrect queue configuration, incompatible queue types, IAM authorization, KMS permissions, or destination restrictions.
- Use managed redrive with controlled velocity, inspect task status, and verify destination consumer health before and after recovery.
- Make consumers idempotent and establish explicit DLQ ownership, investigation, replay, and audit procedures.