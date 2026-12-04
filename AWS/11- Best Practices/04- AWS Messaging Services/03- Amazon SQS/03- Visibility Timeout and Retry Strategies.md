# 03- Visibility Timeout and Retry Strategies

## Overview

Amazon SQS uses visibility timeout and message redelivery to support reliable asynchronous processing. When a consumer receives a message, SQS temporarily hides it from other consumers. The consumer is expected to process the message and delete it after successful completion.

If processing fails or the message is not deleted before the visibility timeout expires, SQS makes the message available again.

This mechanism provides recovery from consumer failures, but it also introduces important design requirements. Incorrect visibility timeout configuration can cause concurrent duplicate processing, delayed recovery, unnecessary retries, and growing queue backlogs.

A production SQS architecture must coordinate:

- Visibility timeout.
- Consumer processing duration.
- Retry behavior.
- Message deletion.
- Dead-letter queues.
- Idempotency.
- Downstream service capacity.
- Monitoring and operational recovery.

## Understanding Visibility Timeout

Visibility timeout is the period during which a received SQS message remains unavailable to other consumers.

It starts when SQS delivers a message through `ReceiveMessage`.

During this period, the receiving consumer is responsible for processing the message and deleting it after successful completion.

### Message lifecycle

```mermaid
sequenceDiagram
    participant SQS
    participant C as Consumer

    C->>SQS: ReceiveMessage
    SQS-->>C: Message + ReceiptHandle
    Note over SQS: Message becomes invisible
    C->>C: Process message
    C->>SQS: DeleteMessage
    SQS-->>C: Delete successful
    Note over SQS: Message permanently removed
```

If the consumer does not delete the message before visibility timeout expires, SQS makes it available for another receive operation.

```mermaid
sequenceDiagram
    participant SQS
    participant C1 as Consumer A
    participant C2 as Consumer B

    C1->>SQS: ReceiveMessage
    SQS-->>C1: Message
    Note over SQS: Visibility timeout starts

    C1->>C1: Processing takes too long
    Note over SQS: Visibility timeout expires

    C2->>SQS: ReceiveMessage
    SQS-->>C2: Same message delivered again

    Note over C1,C2: Both consumers may now process the message
```

Visibility timeout reduces concurrent processing under normal conditions. It does not guarantee exclusive ownership for the entire business operation.

## Why Visibility Timeout Exists

Without visibility timeout, multiple consumers could immediately receive the same available message.

For example, if ten workers poll a queue containing one message, multiple workers could retrieve and process that message simultaneously.

Visibility timeout temporarily reserves the message for the consumer that received it.

### Advantages

- Reduces concurrent processing of the same message.
- Provides a recovery mechanism when consumers crash.
- Allows messages to become available again after failed processing.
- Supports distributed worker architectures.
- Enables controlled retry behavior without requiring producers to republish messages.

### Limitations

- Does not guarantee exactly-once processing.
- Cannot detect whether a consumer is still making progress.
- An expired timeout can cause concurrent duplicate processing.
- A long timeout delays recovery after consumer failure.
- Requires application-level idempotency.

**Production recommendation:** Treat visibility timeout as a temporary delivery coordination mechanism, not as a distributed lock or a guarantee of exclusive business execution.

## Configuring Visibility Timeout

SQS visibility timeout can be configured at the queue level and overridden for individual message receives using `ChangeMessageVisibility`.

The configurable range is from 0 seconds to 12 hours.

The default queue visibility timeout is 30 seconds.

### Queue-level configuration

Example Terraform:

```hcl
resource "aws_sqs_queue" "orders" {
  name = "production-orders"

  visibility_timeout_seconds = 120

  receive_wait_time_seconds = 20
  message_retention_seconds = 345600
}
```

Example AWS CLI:

```bash
aws sqs set-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attributes VisibilityTimeout=120
```

### Receive-level configuration

A consumer can specify a visibility timeout for a particular receive operation.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)
```

This setting applies to the messages returned by that receive operation.

### Configuration considerations

| Configuration | Purpose |
|---|---|
| Queue visibility timeout | Default visibility duration |
| Receive-level visibility timeout | Overrides the default for received messages |
| `ChangeMessageVisibility` | Extends or reduces visibility after receipt |
| Maximum visibility duration | 12 hours from the time SQS receives the message |

Do not assume that a message's visibility can be extended indefinitely. The 12-hour maximum is measured from the original receive request; repeated extensions do not reset that overall limit.

## Choosing the Correct Visibility Timeout

Visibility timeout should account for actual processing duration, not an arbitrary fixed value.

Consider:

- Normal processing duration.
- Variability in processing time.
- Database latency.
- External API latency.
- Network delays.
- Worker scheduling delays.
- Retry behavior inside the application.
- Time required to commit business changes and delete the message.

### Example

Assume a document-processing workload has the following characteristics:

| Metric | Duration |
|---|---:|
| Typical processing | 30 seconds |
| 95th percentile | 55 seconds |
| 99th percentile | 75 seconds |
| Maximum expected processing | 90 seconds |

A visibility timeout of 30 seconds would be too short because many valid jobs could exceed it.

A timeout of 120 seconds may be a reasonable starting point, subject to testing and operational observation.

The correct value depends on the workload's latency distribution and recovery requirements.

### Practical guidelines

| Workload | Visibility timeout considerations |
|---|---|
| Email delivery | Short timeout based on provider latency |
| REST API background tasks | Account for downstream API response time |
| Image processing | Account for image size and processing variability |
| Document conversion | Account for large files and variable execution time |
| Database imports | Account for batch size and transaction duration |
| Long-running reports | Consider extending visibility or redesigning as smaller jobs |

### Avoid two extremes

**Timeout too short**

- Message becomes visible while the original consumer is processing.
- Multiple consumers may execute the same operation.
- Duplicate database updates or external API calls become possible.

**Timeout too long**

- Failed messages remain invisible for longer.
- Recovery is delayed after consumer crashes.
- Backlog processing slows during outages.

**Production recommendation:** Start with a timeout that comfortably covers normal processing duration, then use observed processing percentiles and failure recovery requirements to refine it.

## Extending Visibility Timeout for Long-Running Jobs

Some jobs have unpredictable processing durations.

Examples include:

- Large document processing.
- Video transcoding.
- Data imports.
- Complex report generation.
- External API workflows.

A fixed visibility timeout may be insufficient for these workloads.

Use `ChangeMessageVisibility` to extend the visibility period while processing continues.

### Processing flow

```mermaid
sequenceDiagram
    participant SQS
    participant C as Consumer

    C->>SQS: ReceiveMessage
    SQS-->>C: Message + ReceiptHandle
    Note over SQS: Visibility timeout starts

    C->>C: Process job
    C->>SQS: ChangeMessageVisibility
    SQS-->>C: Visibility extended

    C->>C: Continue processing
    C->>SQS: DeleteMessage
    SQS-->>C: Message deleted
```

### Python implementation

```python
import logging
import time

import boto3

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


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


def process_long_running_job(
    queue_url: str,
    message: dict,
) -> None:
    receipt_handle = message["ReceiptHandle"]

    extend_visibility(
        queue_url,
        receipt_handle,
        timeout_seconds=120,
    )

    try:
        for step in range(10):
            perform_processing_step(step)

            if step in {3, 6, 8}:
                extend_visibility(
                    queue_url,
                    receipt_handle,
                    timeout_seconds=120,
                )

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=receipt_handle,
        )

    except Exception:
        logger.exception("Long-running job failed")
        raise
```

This example demonstrates the mechanism. A production implementation should use a scheduled heartbeat or dedicated worker loop rather than relying on hardcoded processing steps.

### Heartbeat strategy

For long-running processing:

1. Receive the message.
2. Start a processing task.
3. Periodically extend visibility before it expires.
4. Stop extending if processing fails or the worker is shutting down.
5. Delete the message only after successful completion.

The heartbeat interval should leave enough time for network delays and temporary AWS API failures.

### Important limitations

- A heartbeat does not guarantee that the worker still owns the message.
- A delayed heartbeat can arrive after visibility has expired.
- Another consumer may already have received the message.
- The 12-hour maximum from the original receive still applies.
- Concurrent duplicate execution must remain safe.

For jobs that can exceed the maximum visibility period, consider splitting the job into smaller messages or using a workflow orchestration service.

## Understanding SQS Message Receipt Handles

A receipt handle is returned when a consumer receives a message.

It identifies a particular receipt of that message and is required for operations such as:

- `DeleteMessage`
- `ChangeMessageVisibility`

A receipt handle is not the same as a message ID.

| Identifier | Purpose |
|---|---|
| Message ID | Identifies the SQS message |
| Receipt handle | Identifies a particular receive operation |
| Application event ID | Identifies the logical business event |

Each receive operation produces a new receipt handle.

### Common mistake

Reusing an old receipt handle after a message has been received again.

This can cause deletion or visibility changes to fail or behave unexpectedly.

Always use the receipt handle associated with the latest successful receive operation.

```python
message = response["Messages"][0]

receipt_handle = message["ReceiptHandle"]

sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
)
```

**Production recommendation:** Treat receipt handles as short-lived delivery identifiers. Never use them as business idempotency keys.

## Understanding Retry Behavior

SQS retries messages through redelivery.

When a message is not deleted, it becomes available again after its visibility timeout expires.

The next consumer can receive and attempt to process it.

### Retry lifecycle

```mermaid
flowchart TD
    A[Message Received] --> B[Process Message]
    B --> C{Processing Successful?}
    C -->|Yes| D[Delete Message]
    C -->|No| E[Do Not Delete]
    E --> F[Visibility Timeout Expires]
    F --> G[Message Becomes Available]
    G --> A
    E --> H{Receive Count Exceeds DLQ Threshold?}
    H -->|Yes| I[Move to DLQ]
```

The diagram represents the general retry lifecycle. The redrive policy and receive count determine when SQS moves a message to its dead-letter queue.

### Important distinction

SQS does not execute application retry logic automatically. It makes messages available again according to queue visibility and redelivery behavior.

The consumer and queue configuration determine how repeated failures are handled.

## Configuring Dead-Letter Queues

A dead-letter queue isolates messages that repeatedly fail processing.

It prevents poison messages from consuming worker capacity indefinitely.

### Main queue and DLQ architecture

```mermaid
flowchart TD
    P[Producer] --> Q[Main SQS Queue]
    Q --> C[Consumer]
    C -->|Success| D[Delete Message]
    C -->|Repeated Failure| R[Receive Count Exceeded]
    R --> DLQ[Dead-Letter Queue]
    DLQ --> O[Operations Investigation]
    O --> F[Fix Root Cause]
    F --> RP[Controlled Redrive]
    RP --> Q
```

### Terraform configuration

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "production-orders-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "orders" {
  name                       = "production-orders"
  visibility_timeout_seconds = 120
  message_retention_seconds  = 345600
  receive_wait_time_seconds = 20
  sqs_managed_sse_enabled    = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}
```

The `maxReceiveCount` value is an illustrative starting point. Choose it according to processing behavior, retry duration, and the likelihood that failures are transient.

### How maxReceiveCount works

The redrive policy specifies the maximum number of times a message can be received before it is moved to the DLQ.

For example:

```text
maxReceiveCount = 5
```

If the message repeatedly fails and reaches the configured receive threshold, SQS moves it to the DLQ.

Do not interpret this as five application-level retry attempts. A message receive can occur even when the application does not begin or complete meaningful processing.

### DLQ design considerations

- Configure an appropriate retention period.
- Monitor visible messages and oldest message age.
- Investigate the root cause before replay.
- Preserve idempotency during redrive.
- Control replay rate.
- Restrict access to failed messages.
- Document operational ownership.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. The DLQ retention period is therefore measured from the original enqueue time. For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

## Retry Strategies by Failure Type

Not every failure should be retried in the same way.

Classify failures before deciding whether a message should be retried, quarantined, or sent for manual investigation.

| Failure type | Example | Recommended behavior |
|---|---|---|
| Transient infrastructure failure | Database temporarily unavailable | Retry with bounded backoff |
| External API throttling | HTTP 429 | Respect provider guidance and retry |
| Network timeout | Connection interruption | Retry carefully; outcome may be ambiguous |
| Invalid payload | Missing required field | Quarantine or DLQ |
| Unsupported schema | Unknown event version | Investigate or route for compatible processing |
| Business validation failure | Invalid order state | Apply business-specific handling |
| Authentication failure | Expired or incorrect credentials | Fix configuration before replay |
| Resource exhaustion | Database connection pool exhausted | Apply backpressure and controlled retry |

### Transient failures

Examples:

- Temporary network interruptions.
- Database failover.
- External API throttling.
- Temporary service unavailability.

Retrying is appropriate when the failure is expected to resolve without changing the message.

### Permanent failures

Examples:

- Invalid message structure.
- Unsupported event type.
- Missing required business identifiers.
- Invalid business state.
- Corrupt payload.

Repeatedly retrying permanent failures wastes capacity and delays valid messages.

Route them to an appropriate failure-handling path and retain enough information for investigation.

## Exponential Backoff and Jitter

When an application performs retries inside its processing logic, exponential backoff helps reduce pressure on failing dependencies.

A common formula is:

\[
D_n = \min(D_{\max}, D_0 \times 2^n)
\]

Where:

- \(D_n\) is the delay for retry attempt \(n\).
- \(D_0\) is the initial delay.
- \(D_{\max}\) is the maximum delay.

Add random jitter to prevent multiple consumers from retrying at the same time.

### Python implementation

```python
import random


def calculate_retry_delay(
    attempt: int,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
) -> float:
    exponential_delay = min(
        max_delay,
        base_delay * (2 ** attempt),
    )

    return random.uniform(0, exponential_delay)
```

Example delays are distributed within an increasing interval rather than following one fixed schedule.

### Retry considerations

- Set a maximum retry count or elapsed-time budget.
- Respect `Retry-After` when provided by an external service.
- Avoid retrying permanent failures.
- Reuse stable idempotency keys.
- Avoid nested retries at multiple layers without an overall retry budget.
- Ensure the visibility timeout remains valid while the application waits and retries.

### Important distinction

Sleeping inside a consumer while holding a message invisible can reduce throughput and occupy worker capacity.

For long retry delays, it may be better to use controlled message scheduling, a separate retry queue, or an orchestration mechanism rather than keeping a worker idle.

## Immediate Redelivery vs Delayed Retry

By default, a message becomes available again when its visibility timeout expires.

This may result in repeated immediate processing attempts if the consumer fails quickly.

### Immediate redelivery

```text
Receive
   |
   v
Processing Failure
   |
   v
Visibility Timeout
   |
   v
Receive Again
```

This can be appropriate for short-lived transient failures.

### Delayed retry

For failures that need a longer recovery interval, use a controlled delay strategy.

Possible approaches include:

- Changing message visibility after a failed attempt.
- Moving the message to a retry queue with a configured delay.
- Using a message scheduling mechanism.
- Using an orchestration service for complex workflows.

Example:

```python
def delay_message_retry(
    queue_url: str,
    receipt_handle: str,
    delay_seconds: int,
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=delay_seconds,
    )
```

The visibility timeout can be changed up to the SQS limit, but it cannot be used to schedule delays beyond the maximum visibility period.

For Standard queues, message timers and queue delays have a maximum delay of 15 minutes. FIFO queues do not support per-message timers. Longer scheduling requirements need a different design.

## Retry Queues and Staged Backoff

A retry queue can separate failed messages from the main processing queue.

This is useful when different failure classes require different retry intervals.

### Example architecture

```mermaid
flowchart TD
    Q[Main Queue] --> C[Consumer]
    C -->|Success| D[Delete]
    C -->|Temporary Failure| R1[Retry Queue: Short Delay]
    R1 --> Q
    C -->|Repeated Failure| R2[Retry Queue: Long Delay]
    R2 --> Q
    C -->|Permanent Failure| DLQ[Dead-Letter Queue]
```

Example retry tiers:

| Queue | Delay | Intended use |
|---|---:|---|
| Main queue | Immediate | Initial processing |
| Retry queue 1 | 30 seconds | Short transient failures |
| Retry queue 2 | 5 minutes | Temporary downstream outages |
| DLQ | Manual or controlled replay | Persistent or permanent failures |

This design requires explicit message movement and careful management of receive counts and retry metadata.

### Retry metadata

A message can include application-level metadata:

```json
{
  "event_id": "evt_123",
  "event_type": "document.process",
  "retry_attempt": 2,
  "data": {
    "document_id": "doc_987"
  }
}
```

The retry count must be updated consistently when moving messages between queues.

SQS system attributes such as `ApproximateReceiveCount` are useful operational signals, but application-level retry workflows may need their own durable attempt tracking.

**Production recommendation:** Use staged retry queues only when different retry intervals materially improve recovery behavior. Additional queues introduce complexity and should have clear ownership and monitoring.

## Idempotency During Retries

Retries create repeated processing attempts. Consumers must ensure that repeating an operation does not create duplicate business effects.

For example, a payment consumer must not charge a customer twice because a message was redelivered.

### Recommended processing sequence

```mermaid
flowchart TD
    A[Receive Message] --> B[Validate Event ID]
    B --> C{Already Processed?}
    C -->|Yes| D[Skip Business Operation]
    C -->|No| E[Begin Database Transaction]
    E --> F[Record Event ID]
    F --> G[Apply Business Update]
    G --> H[Commit Transaction]
    H --> I[Delete SQS Message]
```

Use a database unique constraint or another durable idempotency mechanism.

For external side effects, use provider-supported idempotency keys and reconciliation.

The idempotency record and business update should be committed atomically when both are stored in the same database.

**Production recommendation:** Visibility timeout and retry configuration reduce unnecessary duplicate execution, but idempotency is the final protection against duplicate business operations.

## Python Consumer with Visibility Extension

The following example demonstrates a polling consumer that:

- Uses long polling.
- Receives one message at a time.
- Processes the message.
- Deletes it after successful completion.
- Leaves failed messages available for retry.
- Extends visibility when required by long-running processing.

```python
import json
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/production-orders"


def process_event(event: dict) -> None:
    event_id = event["event_id"]

    logger.info(
        "Processing event",
        extra={"event_id": event_id},
    )

    # Execute idempotent business logic here.


def consume_once() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=1,
        WaitTimeSeconds=20,
        VisibilityTimeout=120,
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

            logger.info(
                "Message processed and deleted",
                extra={
                    "message_id": message["MessageId"],
                    "event_id": event["event_id"],
                },
            )

        except (ValueError, KeyError):
            logger.exception(
                "Invalid message payload",
                extra={"message_id": message["MessageId"]},
            )
            # Leave the message for the configured failure policy.

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={"message_id": message["MessageId"]},
            )
            # The message becomes visible again after timeout.

        except (BotoCoreError, ClientError):
            logger.exception("SQS operation failed")
            raise


def run_consumer() -> None:
    while True:
        try:
            consume_once()
        except (BotoCoreError, ClientError):
            logger.exception("Consumer polling failed")
            time.sleep(5)
```

In a production implementation, refine this structure:

- Catch AWS client exceptions separately from business exceptions.
- Do not let invalid payloads retry indefinitely.
- Implement a graceful shutdown mechanism.
- Use bounded worker concurrency.
- Add idempotency and durable business transactions.
- Extend visibility for processing that may exceed the configured timeout.
- Avoid blocking a worker for long retry delays.
- Ensure message deletion failures do not cause business operations to repeat.

A message should only be deleted after the required business operation has durably completed.

## Batch Processing and Visibility Timeout

Batch processing improves API efficiency, but it introduces additional visibility and failure-handling considerations.

SQS allows up to 10 messages per `ReceiveMessage` request.

When processing a batch:

- Each message has its own receipt handle.
- Each message becomes invisible when received.
- Each message must be deleted separately or through a batch delete operation.
- Partial processing failures must be handled individually.

### Batch processing considerations

| Concern | Recommendation |
|---|---|
| Processing duration | Account for the slowest message in the batch |
| Partial failures | Track successful and failed messages independently |
| Visibility timeout | Ensure messages remain invisible while being processed |
| Batch deletion | Delete only successfully processed messages |
| Worker concurrency | Bound concurrent batch processing |
| Idempotency | Protect every logical message independently |

A large batch can create uneven processing duration. One slow message may continue running while other messages have already completed.

Avoid treating a batch as one atomic business transaction unless the application explicitly implements that guarantee.

## Lambda Event Source Mapping Considerations

When Lambda consumes SQS messages through an event source mapping, AWS manages message polling and deletion behavior.

The Lambda function receives messages in batches.

If processing succeeds, the event source mapping deletes the messages. If processing fails, messages become eligible for redelivery after the visibility timeout.

### Important configuration

| Setting | Purpose |
|---|---|
| Batch size | Maximum number of messages delivered in one invocation |
| Maximum batching window | Time allowed to gather messages before invocation |
| Visibility timeout | Must account for Lambda execution and retry behavior |
| Maximum concurrency | Controls concurrent Lambda processing |
| Function timeout | Maximum execution duration for one invocation |
| Partial batch response | Allows reporting individual failed messages |

### Visibility timeout recommendation

For Lambda event source mappings, AWS recommends configuring the queue visibility timeout to at least six times the Lambda function timeout, plus the maximum batching window where applicable.

This provides room for retry behavior and invocation delays.

The actual configuration must also respect SQS's maximum visibility period and the Lambda function timeout limit.

### Partial batch response

Enable `ReportBatchItemFailures` when the handler processes batches and individual messages can fail independently.

Example response:

```json
{
  "batchItemFailures": [
    {
      "itemIdentifier": "message-id-123"
    }
  ]
}
```

Without partial batch failure reporting, a failed invocation can cause successfully processed messages in the same batch to be delivered again.

Even with partial batch responses, consumers must remain idempotent.

## Monitoring Visibility Timeout and Retry Behavior

Visibility timeout problems often appear as duplicate processing, growing backlogs, or unexpectedly high receive counts.

Monitor both SQS metrics and application-level processing behavior.

### Important CloudWatch metrics

| Metric | What it indicates |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |
| `NumberOfMessagesSent` | Messages sent to the queue |

These metrics are approximate and should be interpreted together.

### Useful diagnostic patterns

| Observed behavior | Possible cause |
|---|---|
| High in-flight message count | High consumer concurrency or long processing duration |
| High receive count | Repeated failures or visibility timeout expiration |
| Oldest message age increasing | Processing capacity is below incoming workload |
| Receives increase but deletions remain low | Consumer failures or incomplete processing |
| Duplicate business operations | Missing idempotency or visibility timeout issues |
| DLQ message count increasing | Persistent processing failures |

### Application-level metrics

Track:

- Message processing duration.
- Visibility extension count.
- Visibility extension failures.
- Retry attempt count.
- Duplicate event count.
- Business processing success rate.
- DLQ redrive activity.
- External dependency failure rate.

Avoid high-cardinality metric labels such as message IDs and customer IDs.

### Alerting recommendations

Create alarms for:

- DLQ message count greater than zero.
- Oldest message age exceeding the workload's latency objective.
- Sustained increase in visible messages.
- Unexpectedly high in-flight messages.
- Consumer failure rate exceeding an agreed threshold.
- Repeated visibility extension failures.

Do not treat an increase in `NumberOfMessagesReceived` alone as proof of duplicate processing. Correlate it with application processing and deletion metrics.

## Operational Recovery and DLQ Redrive

When messages reach a DLQ, operators should investigate the failure before moving messages back to the source queue.

### Recovery process

1. Identify the affected message and event type.
2. Inspect failure logs and processing history.
3. Determine whether the failure is transient or permanent.
4. Fix the underlying issue.
5. Verify consumer idempotency.
6. Replay a controlled number of messages.
7. Monitor processing and downstream capacity.
8. Confirm that the DLQ is draining as expected.

SQS supports managed DLQ redrive operations through APIs such as `StartMessageMoveTask` and `ListMessageMoveTasks`.

Example:

```bash
aws sqs start-message-move-task \
  --source-arn "$DLQ_ARN"
```

The operation can move messages back to the source queue or another permitted destination, depending on configuration.

Inspect task progress:

```bash
aws sqs list-message-move-tasks \
  --source-arn "$DLQ_ARN"
```

### Redrive considerations

- Redrive is asynchronous.
- Control the movement rate.
- Ensure the destination queue has sufficient consumer capacity.
- Preserve idempotency.
- Avoid replaying messages with unresolved permanent failures.
- Record operational actions for audit purposes.

For large recovery operations, replay gradually rather than releasing the entire backlog at once.

## Common Visibility Timeout and Retry Anti-Patterns

| Anti-pattern | Impact | Recommended approach |
|---|---|---|
| Visibility timeout shorter than processing duration | Concurrent duplicate processing | Tune using processing latency |
| Excessively long visibility timeout | Slow failure recovery | Balance processing time and recovery objectives |
| Treating visibility as a distributed lock | Incorrect ownership assumptions | Use durable idempotency and concurrency controls |
| Deleting before business commit | Potential message loss | Commit first, then delete |
| No visibility heartbeat for long jobs | Premature redelivery | Extend visibility periodically |
| Extending visibility indefinitely | Jobs exceed SQS limits | Split work or use orchestration |
| Retrying permanent failures | Wasted capacity | Classify failures |
| Sleeping for long periods inside workers | Reduced throughput | Use delayed retry mechanisms |
| No DLQ | Poison messages repeatedly consume capacity | Configure redrive policies |
| Replaying DLQ messages without investigation | Repeated failures and downstream overload | Fix root cause and redrive gradually |
| Ignoring partial batch failures | Successfully processed messages may be retried | Report failures per message |
| Assuming FIFO prevents duplicate processing | Business operations may still repeat | Maintain application-level idempotency |

## Production Readiness Checklist

### Visibility timeout

- [ ] Queue visibility timeout is based on actual processing duration.
- [ ] Processing latency percentiles are measured.
- [ ] Long-running jobs extend visibility before expiration.
- [ ] Visibility extension failures are monitored.
- [ ] The 12-hour maximum is considered.
- [ ] Receipt handles are refreshed on every receive operation.

### Retry strategy

- [ ] Transient and permanent failures are classified.
- [ ] Retry behavior is bounded.
- [ ] Exponential backoff and jitter are used where appropriate.
- [ ] External API throttling and `Retry-After` are respected.
- [ ] Long retry delays do not unnecessarily occupy worker capacity.
- [ ] Nested retries have an overall retry budget.

### Dead-letter queues

- [ ] DLQs are configured for critical workloads.
- [ ] `maxReceiveCount` reflects actual workload behavior.
- [ ] DLQ retention is sufficient for investigation.
- [ ] DLQ alarms and ownership are established.
- [ ] Redrive procedures are documented and tested.
- [ ] Replay rates are controlled.

### Consumer reliability

- [ ] Business operations are idempotent.
- [ ] Database transactions complete before message deletion.
- [ ] External operations use stable idempotency keys where supported.
- [ ] Partial batch failures are handled correctly.
- [ ] Graceful shutdown does not silently lose work.
- [ ] Consumer concurrency respects downstream capacity.

### Monitoring

- [ ] Visible and in-flight message counts are monitored.
- [ ] Oldest message age is monitored.
- [ ] Processing duration and retry counts are measured.
- [ ] Duplicate processing is observable.
- [ ] Visibility extension failures are tracked.
- [ ] DLQ accumulation triggers alerts.

## Key Takeaways

- Visibility timeout temporarily hides received messages; it does not guarantee exclusive processing or exactly-once execution.
- Configure visibility timeout using real processing duration, and extend it periodically for long-running jobs within SQS's 12-hour maximum.
- Classify failures and use bounded retries, backoff, and dead-letter queues to prevent poison messages from consuming worker capacity.
- Commit business operations before deleting messages, and use idempotency to protect against redelivery and concurrent processing.
- Monitor message age, in-flight messages, receive counts, processing duration, and DLQ activity to detect retry and visibility problems early.