# 04- Dead Letter Queue Best Practices

## Overview

A Dead Letter Queue (DLQ) is a secondary Amazon SQS queue that receives messages that a consumer repeatedly fails to process. It isolates problematic messages from the primary workload so that transient or permanent failures do not continuously consume consumer capacity or block healthy processing.

A DLQ is a failure-management mechanism, not an automatic recovery mechanism. Moving a message to a DLQ does not resolve the underlying problem. Production systems must define how messages are detected, investigated, corrected, replayed, or intentionally discarded.

A well-designed DLQ strategy provides:

- Isolation of messages that repeatedly fail processing.
- Protection against infinite retry loops.
- Visibility into application and infrastructure failures.
- Controlled recovery without losing message context.
- Operational evidence for debugging and incident analysis.

## DLQ Architecture

An SQS queue can be configured with a redrive policy that specifies a dead-letter queue and a maximum receive count.

When a message is received, SQS makes it temporarily invisible according to the visibility timeout. If the consumer successfully processes the message and deletes it, processing completes. If the message repeatedly becomes visible without being deleted, SQS can move it to the configured DLQ after the receive-count threshold is reached.

```mermaid
flowchart TD
    P[Producer] --> Q[Source SQS Queue]
    Q --> C[Consumer]
    C -->|Successful processing| D[DeleteMessage]
    C -->|Processing failure| R[Message becomes visible again]
    R --> Q
    Q -->|Receive count exceeds threshold| DLQ[Dead Letter Queue]
    DLQ --> M[Monitoring and Alerting]
    DLQ --> I[Investigation]
    I --> F[Fix underlying issue]
    F --> V[Validate message]
    V --> RP[Controlled Redrive]
    RP --> Q
```

The redrive policy is enforced by SQS. The consumer does not need to explicitly send failed messages to the DLQ.

This distinction matters because manually publishing a failed message to another queue and deleting the original message introduces additional failure windows. For example, the application might publish the DLQ message successfully but fail before deleting the original message, resulting in duplicates.

## Why DLQs Are Necessary

Without a DLQ, a repeatedly failing message can consume resources indefinitely.

Consider an order-processing service that receives messages from SQS. One message contains an invalid currency code that causes every processing attempt to fail.

Without a DLQ:

- The message repeatedly becomes visible.
- Consumers continue receiving and failing it.
- Processing capacity is wasted.
- The message increases operational noise.
- Healthy messages may experience increased latency.

With a DLQ:

- SQS retries the message according to the configured delivery behavior.
- Repeated failures eventually move it to the DLQ.
- Consumers continue processing healthy messages.
- Operators can investigate the failed message separately.

A DLQ is particularly useful for asynchronous workflows where producers and consumers operate independently and failures cannot be returned synchronously to the original request.

## Redrive Policy

A redrive policy connects a source queue to a DLQ and defines the maximum receive count.

The `maxReceiveCount` determines how many times a message can be received before SQS moves it to the DLQ.

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

In this example, the message is eligible for movement to the DLQ after its receive count exceeds the configured threshold.

### Choosing maxReceiveCount

The threshold should reflect the workload's failure characteristics.

| Workload | Example starting point | Considerations |
|---|---:|---|
| Lightweight API event processing | 3–5 | Failures should usually be resolved quickly |
| Database-backed processing | 5–8 | Consider transient database failures |
| External API integration | 5–10 | Account for rate limits and temporary outages |
| Long-running processing | Workload-dependent | Consider processing duration and visibility timeout |
| Financial or critical business events | Workload-dependent | Prioritize controlled recovery and auditability |

These values are starting points, not universal production defaults.

A low threshold can move messages to the DLQ during a temporary dependency outage. A high threshold can cause repeated expensive processing attempts and delay investigation.

### Receive Count Is Not the Same as Processing Attempt Count

SQS tracks message receives, not successful application-level processing attempts.

A receive can occur even if:

- The consumer crashes immediately after receiving the message.
- The application fails before entering its business logic.
- A worker loses network connectivity.
- The visibility timeout expires while processing is still running.

Therefore, `maxReceiveCount` should not be interpreted as an exact count of completed business-processing attempts.

## Configuring a Dead Letter Queue

A typical architecture uses two queues:

- Source queue: receives normal application messages.
- DLQ: isolates messages that repeatedly fail.

The source queue references the DLQ ARN through its redrive policy.

### AWS CLI Configuration

Create the DLQ:

```bash
aws sqs create-queue \
  --queue-name orders-dlq \
  --region ap-south-1
```

Retrieve its ARN:

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names QueueArn
```

Configure the source queue:

```bash
aws sqs set-queue-attributes \
  --queue-url "$SOURCE_QUEUE_URL" \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
  }'
```

The DLQ must be compatible with the source queue:

| Source queue | DLQ |
|---|---|
| Standard | Standard |
| FIFO | FIFO |

A Standard queue cannot use a FIFO DLQ, and a FIFO queue cannot use a Standard DLQ.

For cross-account DLQ configurations, configure the required permissions and redrive allow policy on the DLQ.

## Infrastructure as Code with Terraform

DLQ configuration should be version-controlled and deployed alongside the source queue.

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "orders" {
  name                       = "orders"
  visibility_timeout_seconds = 120
  message_retention_seconds  = 345600

  receive_wait_time_seconds = 20

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })

  sqs_managed_sse_enabled = true
}
```

Important considerations:

- The DLQ retention period should support investigation and recovery.
- The source queue and DLQ must use compatible queue types.
- The source queue's redrive policy should reference the actual DLQ ARN.
- Encryption configuration must align with organizational security requirements.
- Queue policies and IAM permissions must allow the intended redrive operations.

For FIFO queues, use `.fifo` in both queue names and configure FIFO-specific attributes.

## Retention and Message Expiration

A DLQ does not preserve messages indefinitely.

SQS message retention is configurable from 60 seconds to 14 days.

A DLQ retention period should account for:

- Incident detection time.
- Investigation and diagnosis time.
- Deployment and validation time.
- Business approval requirements.
- Recovery or replay duration.

A short retention period can cause failed messages to expire before operators investigate them.

### Standard and FIFO Retention Behavior

Message retention behavior differs between Standard and FIFO queues.

| Behavior | Standard queue | FIFO queue |
|---|---|---|
| Original enqueue timestamp after movement to DLQ | Preserved | Reset when moved |
| DLQ retention calculation | Original enqueue timestamp remains relevant | New enqueue timestamp applies |
| Recommended retention relationship | DLQ retention should exceed source retention | Apply an appropriate DLQ retention period independently |

For Standard queues, the original enqueue timestamp is retained when a message moves to the DLQ. The message's expiration is still based on that original timestamp.

For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

A common configuration is to use a longer DLQ retention period than the source queue's retention period, while respecting the 14-day maximum.

## Consumer Failure Handling

A consumer should distinguish between transient and permanent failures.

Not every processing failure should be handled identically.

| Failure category | Examples | Recommended handling |
|---|---|---|
| Transient | Temporary database outage, network timeout | Retry with bounded backoff |
| Dependency throttling | HTTP 429, service rate limit | Respect retry guidance and back off |
| Permanent data failure | Invalid schema, unsupported business value | Isolate for investigation or rejection |
| Authentication/configuration failure | Expired credentials, invalid permissions | Fix configuration and assess affected messages |
| Unexpected application failure | Unhandled exception, programming bug | Investigate, deploy correction, then recover |
| Duplicate delivery | Previously processed event | Apply idempotency and acknowledge safely |

A consumer should not delete a message before its business operation is durably completed.

### Python Consumer Example

The following example uses Boto3 and separates message parsing, business processing, and acknowledgement.

```python
import json
import logging
import os
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)
logging.basicConfig(level=logging.INFO)

sqs = boto3.client("sqs", region_name=os.getenv("AWS_REGION", "ap-south-1"))

QUEUE_URL = os.environ["ORDERS_QUEUE_URL"]


class InvalidMessageError(Exception):
    """Raised when a message cannot be processed due to invalid data."""


class RetryableProcessingError(Exception):
    """Raised when processing may succeed on a later attempt."""


def process_order(payload: dict) -> None:
    order_id = payload.get("order_id")

    if not order_id:
        raise InvalidMessageError("Missing order_id")

    # Perform an idempotent business operation here.
    logger.info("Processing order_id=%s", order_id)


def process_message(message: dict) -> None:
    receipt_handle = message["ReceiptHandle"]

    try:
        payload = json.loads(message["Body"])

        if not isinstance(payload, dict):
            raise InvalidMessageError("Message body must be a JSON object")

        process_order(payload)

    except InvalidMessageError:
        logger.exception("Permanent message validation failure")
        # Do not delete the message.
        # SQS will retry it and eventually move it to the DLQ.

    except RetryableProcessingError:
        logger.exception("Retryable processing failure")
        # Do not delete the message.

    except json.JSONDecodeError:
        logger.exception("Invalid JSON message")
        # Do not delete the message.

    else:
        try:
            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=receipt_handle,
            )
        except (BotoCoreError, ClientError):
            logger.exception("Message processing succeeded but deletion failed")
            # A later delivery is possible. Business processing must be idempotent.


def consume() -> None:
    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=120,
            )

            for message in response.get("Messages", []):
                process_message(message)

        except (BotoCoreError, ClientError):
            logger.exception("SQS polling failed")
            time.sleep(5)


if __name__ == "__main__":
    consume()
```

This example demonstrates the acknowledgement boundary, not a complete production worker. Production implementations should also include:

- Durable idempotency records.
- Structured logs and correlation identifiers.
- Processing timeouts.
- Visibility timeout management.
- Graceful shutdown and worker cancellation.
- Bounded concurrency.
- Metrics for processing and acknowledgement failures.

The example intentionally leaves failed messages undeleted. SQS redrive behavior then handles repeated failures.

For a permanent failure that should not be retried, an alternative is to persist a durable rejection record and acknowledge the message. This should be an explicit business decision, not an automatic response to every exception.

## DLQ Monitoring and Alerting

A DLQ that is not monitored is only a storage location for unresolved failures.

Production systems should detect messages entering the DLQ and alert the responsible team.

### Important CloudWatch Metrics

| Metric | Purpose | Operational interpretation |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Indicates unresolved DLQ backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Indicates active inspection or processing |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message | Indicates how long failures have remained unresolved |
| `NumberOfMessagesSent` | Messages sent to the queue | Helps identify incoming DLQ traffic |
| `NumberOfMessagesReceived` | Messages received by consumers or inspection tools | Helps understand investigation and replay activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Helps track cleanup or completed recovery |

SQS metrics are approximate. Use them for operational signals rather than exact accounting.

### Recommended Alarms

| Alarm | Suggested condition | Severity |
|---|---|---|
| DLQ contains messages | Visible message count greater than zero | Warning or critical depending on workload |
| DLQ backlog increasing | Visible count continues increasing | High |
| Oldest DLQ message too old | Age exceeds recovery objective | High |
| DLQ message movement detected | New messages arrive in DLQ | Warning |
| DLQ backlog remains unresolved | Messages persist beyond operational SLA | High |

For critical workloads, even one DLQ message may warrant an alert. For high-volume systems, use thresholds based on business impact and expected failure rates.

### Example CloudWatch Alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_dlq_not_empty" {
  alarm_name          = "orders-dlq-not-empty"
  alarm_description   = "Messages are waiting in the orders dead-letter queue"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "ApproximateNumberOfMessagesVisible"
  namespace           = "AWS/SQS"
  period              = 60
  statistic           = "Maximum"
  threshold           = 0

  dimensions = {
    QueueName = aws_sqs_queue.orders_dlq.name
  }

  treat_missing_data = "notBreaching"
}
```

Connect the alarm to an SNS topic or another supported notification target.

For critical queues, also monitor the age of the oldest DLQ message. A small backlog can still represent a serious business failure if messages remain unresolved for too long.

## DLQ Investigation Workflow

A reliable DLQ process needs a defined investigation workflow.

```mermaid
flowchart TD
    A[DLQ Alarm] --> B[Identify affected queue]
    B --> C[Inspect message metadata and payload]
    C --> D[Classify failure]
    D --> E{Can the message be recovered?}
    E -->|Yes| F[Fix application or dependency]
    F --> G[Validate correction]
    G --> H[Replay a controlled sample]
    H --> I{Processing successful?}
    I -->|Yes| J[Redrive remaining messages]
    I -->|No| F
    E -->|No| K[Apply approved rejection or archival policy]
    J --> L[Verify business outcomes]
    K --> L
    L --> M[Document incident and close]
```

### Investigation Steps

1. Identify the source queue and associated DLQ.
2. Determine when messages started entering the DLQ.
3. Inspect message attributes, identifiers, timestamps, and payloads.
4. Correlate failures with application logs, traces, deployments, and dependency incidents.
5. Classify the failure as data-related, application-related, infrastructure-related, or dependency-related.
6. Fix the underlying issue.
7. Validate the correction using a controlled replay.
8. Redrive messages in a controlled manner.
9. Verify that business operations completed successfully.
10. Record the root cause and any required preventive changes.

Do not immediately redrive every message after an alarm. If the underlying problem remains unresolved, the messages can cycle back into the DLQ.

## Inspecting DLQ Messages

Operators can inspect messages using the AWS CLI.

Retrieve the DLQ URL:

```bash
aws sqs get-queue-url \
  --queue-name orders-dlq \
  --region ap-south-1
```

Receive a small number of messages:

```bash
aws sqs receive-message \
  --queue-url "$DLQ_URL" \
  --max-number-of-messages 5 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All
```

Inspect:

- Message body.
- Application event identifier.
- Message attributes.
- SQS message attributes.
- Approximate receive count.
- Sent timestamp.
- Correlation and trace identifiers included by the application.

Receiving a message makes it temporarily invisible. Avoid repeatedly polling a DLQ during investigation without a clear plan, because inspection changes its visibility state and can interfere with other operators or recovery processes.

Do not expose sensitive payloads in terminal output, shared incident channels, or logs.

## Controlled DLQ Redrive

SQS supports managed message movement from a DLQ using the `StartMessageMoveTask` API.

This is preferable to manually copying messages one by one when the objective is to return messages to their source queue.

### Start a Redrive Task

```bash
aws sqs start-message-move-task \
  --source-arn "arn:aws:sqs:ap-south-1:123456789012:orders-dlq" \
  --destination-arn "arn:aws:sqs:ap-south-1:123456789012:orders" \
  --max-number-of-messages-per-second 10
```

The destination ARN is optional when SQS can determine the original source queue from the redrive context.

The optional rate parameter helps control the redrive rate. Choose a rate that the consumer and downstream dependencies can safely handle.

### Inspect Redrive Tasks

```bash
aws sqs list-message-move-tasks \
  --source-arn "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
```

The move task is asynchronous. Monitor its status rather than assuming that starting the task means all messages have been moved.

### Redrive Best Practices

- Fix the underlying failure before initiating redrive.
- Start with a small replay volume.
- Set a controlled movement rate.
- Confirm consumer capacity and downstream dependency health.
- Monitor source queue depth and message age.
- Monitor the DLQ for messages that fail again.
- Verify business outcomes independently of queue metrics.
- Document who initiated the redrive and why.

For operational recovery, prefer managed redrive over custom scripts unless the recovery workflow requires transformation, filtering, or business-specific validation.

## Custom Replay and Message Transformation

Sometimes messages cannot be safely redriven unchanged.

Examples include:

- A message schema changed.
- A required field needs to be populated from an authoritative source.
- A downstream API now requires a different payload format.
- A business rule requires explicit approval before replay.
- Only a subset of messages should be retried.

In these situations, use a controlled replay process.

A replay service can:

1. Read a message from the DLQ.
2. Validate its structure and business context.
3. Apply an approved transformation.
4. Publish the corrected message to the destination queue.
5. Record the original event ID and replay metadata.
6. Acknowledge the original DLQ message only after successful publication and durable audit recording.

The replay operation must handle partial failures.

For example, publishing a corrected message may succeed while deleting the original DLQ message fails. The original message can then be processed again. Use stable application event identifiers and idempotent consumers to prevent duplicate business effects.

A replay service should not silently modify business-critical data. Transformations must be deterministic, version-controlled, auditable, and tested.

## Idempotency During DLQ Recovery

DLQ redrive can produce duplicate processing.

A message may have completed its business operation before the consumer crashed or failed to delete the SQS message. The message can later be delivered again or moved to the DLQ.

Therefore, idempotency remains mandatory during recovery.

Use a stable application-level event identifier:

```json
{
  "event_id": "evt-20261126-8f2a",
  "event_type": "order.created",
  "schema_version": 1,
  "order_id": "ord-10482",
  "occurred_at": "2026-11-26T10:15:00Z"
}
```

A PostgreSQL-backed idempotency table can prevent duplicate business operations:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Process the event and update business state within the same database transaction:

```python
from django.db import transaction


def process_order_event(event: dict) -> bool:
    event_id = event["event_id"]

    with transaction.atomic():
        _, created = ProcessedEvent.objects.get_or_create(
            event_id=event_id
        )

        if not created:
            return False

        order = Order.objects.select_for_update().get(
            id=event["order_id"]
        )

        order.status = "processed"
        order.save(update_fields=["status"])

    return True
```

The unique database constraint is the authoritative concurrency guard. The idempotency record and business update must be committed atomically.

For external side effects, use provider-supported idempotency keys where available. If an external operation has an ambiguous outcome, reconcile its status before replaying it.

## DLQ Security

DLQs often contain messages that failed because of malformed data, unexpected input, or dependency errors. These messages can contain sensitive business information.

Apply the same security standards to DLQs as to source queues.

### Security Recommendations

- Enable SQS encryption using SSE-SQS or SSE-KMS according to security requirements.
- Apply least-privilege IAM permissions.
- Restrict `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and redrive permissions to authorized roles.
- Restrict `sqs:StartMessageMoveTask` to approved operational identities.
- Configure queue policies to prevent unauthorized access.
- Protect KMS key policies when using customer-managed keys.
- Avoid logging full message bodies containing sensitive data.
- Audit operational access and replay activity.
- Apply data retention and deletion requirements to DLQs.
- Use VPC endpoints where private network access to SQS is required.

### Separate Inspection and Redrive Permissions

Not every operator who can inspect messages should be allowed to delete or redrive them.

A practical permission model separates responsibilities:

| Role | Typical permissions |
|---|---|
| Application consumer | Receive and delete from source queue |
| DLQ investigator | Read DLQ messages |
| Recovery operator | Start and monitor approved redrive tasks |
| Infrastructure administrator | Configure queue attributes and policies |
| Auditor | Review operational records and incident evidence |

Use IAM policies and organizational controls to enforce these boundaries.

## FIFO Queue DLQ Considerations

FIFO queues provide ordering within message groups. Moving a failed message to a DLQ can affect the business ordering guarantees of the original workflow.

Consider an order lifecycle:

```text
OrderCreated -> PaymentAuthorized -> OrderShipped
```

If `PaymentAuthorized` repeatedly fails and moves to a DLQ, later messages in the same message group may become eligible for processing after the failed message is removed from the source queue.

This can violate application-level sequencing assumptions.

For example, `OrderShipped` must not be processed before payment authorization has completed.

### FIFO DLQ Recommendations

- Use stable `MessageGroupId` values aligned with business ordering requirements.
- Design consumers to validate state transitions.
- Ensure later events cannot execute invalid business transitions.
- Use application-level sequence numbers or aggregate versions where necessary.
- Make replay order explicit.
- Consider whether moving a failed message out of the source queue is acceptable for the business workflow.

A FIFO queue does not eliminate the need for application-level ordering validation.

For workflows where strict sequential processing is essential, the recovery strategy must account for the entire message group rather than treating each failed message independently.

## DLQ Capacity and Scalability

A DLQ should be sized and operated as a recovery buffer, not as a permanent storage system.

Important factors include:

- Expected failure volume.
- Maximum message size.
- Retention period.
- Investigation and recovery duration.
- Number of source queues sharing operational tooling.
- Replay throughput.
- Consumer and downstream processing capacity.

A sudden increase in DLQ messages may indicate a systemic failure rather than isolated bad messages.

### Protecting Downstream Systems During Redrive

A large DLQ backlog can overwhelm downstream dependencies when replayed too quickly.

For example, replaying 100,000 failed order events at once can overload:

- PostgreSQL connection pools.
- Payment provider APIs.
- Inventory services.
- Internal REST or gRPC endpoints.
- Redis clusters.
- Other queues in the processing pipeline.

Use controlled redrive rates and consumer concurrency limits.

Monitor both queue-level and downstream application metrics during recovery.

## Multiple Source Queues and DLQ Design

A separate DLQ for each source queue is often the clearest operational model.

```mermaid
flowchart TD
    A[Orders Queue] --> ADLQ[Orders DLQ]
    B[Payments Queue] --> BDLQ[Payments DLQ]
    C[Notifications Queue] --> CDLQ[Notifications DLQ]

    ADLQ --> O[Operations and Recovery]
    BDLQ --> O
    CDLQ --> O
```

This provides clear ownership and failure isolation.

A shared DLQ can reduce infrastructure duplication, but it introduces additional complexity:

- Messages from different workloads become mixed.
- Recovery procedures must identify the original source.
- Permissions become harder to isolate.
- Monitoring must distinguish workload-specific failures.
- Replay tooling needs reliable routing metadata.

Prefer dedicated DLQs when workloads have different owners, security boundaries, recovery procedures, or business criticality.

## Lambda Event Source Mapping and DLQs

When AWS Lambda consumes messages from SQS, there are two distinct failure-management mechanisms:

- SQS redrive policy: moves repeatedly received messages to an SQS DLQ.
- Lambda asynchronous invocation destination or dead-letter configuration: applies to supported asynchronous Lambda invocation paths, not ordinary SQS event source mapping failures.

For SQS event source mappings, configure the source queue's redrive policy to manage messages that repeatedly fail processing.

### Partial Batch Failure Handling

Lambda can receive multiple SQS messages in a single invocation.

Without partial batch response handling, a failed record can cause the entire batch to be retried.

Enable `ReportBatchItemFailures` so the function can report only the failed records.

Example:

```python
def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        message_id = record["messageId"]

        try:
            process_record(record)

        except Exception:
            failures.append({
                "itemIdentifier": message_id
            })

    return {
        "batchItemFailures": failures
    }
```

Configure the event source mapping:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --function-response-types ReportBatchItemFailures
```

The function should report only records that need to be retried. Successfully processed records should not be included in the failure response.

Configure the source queue visibility timeout appropriately. AWS recommends a visibility timeout of at least six times the Lambda function timeout, plus the maximum batching window, subject to SQS's visibility timeout limit.

Idempotency is still required because duplicate deliveries remain possible.

## Operational Runbook

A production DLQ should have an explicit runbook.

| Situation | Action |
|---|---|
| One isolated message appears | Inspect payload, classify failure, determine business impact |
| DLQ count increases rapidly | Check deployments, dependency health, and consumer errors |
| Invalid payloads dominate | Investigate producer validation and schema compatibility |
| Database failures dominate | Check database availability, connection limits, and query failures |
| External API throttling | Verify rate limits and retry strategy |
| Messages repeatedly return after replay | Stop redrive and investigate unresolved failures |
| DLQ messages approach retention expiry | Escalate recovery and business ownership |
| Unexpected FIFO ordering behavior | Inspect message groups and business sequence constraints |

### Recovery Approval

For business-critical workloads, define who can approve replay.

A recovery record should include:

- Source queue and DLQ.
- Incident or change reference.
- Number of messages selected.
- Reason for replay.
- Application version used for recovery.
- Transformation version, if applicable.
- Operator identity.
- Replay start and completion times.
- Resulting business reconciliation status.

This provides traceability and supports post-incident analysis.

## Testing DLQ Behavior

DLQ behavior must be tested before production deployment.

### Important Test Scenarios

| Test | Expected result |
|---|---|
| Consumer processes successfully | Message is deleted from source queue |
| Consumer repeatedly fails | Message eventually moves to DLQ |
| Consumer crashes after receiving | Message becomes visible again after timeout |
| Visibility timeout expires during processing | Duplicate delivery is handled safely |
| Invalid payload is received | Failure is classified and handled according to policy |
| Dependency outage occurs | Retry behavior does not overwhelm the dependency |
| DLQ redrive starts | Messages return at a controlled rate |
| Replay fails again | Messages are handled according to the configured redrive policy |
| Duplicate message is replayed | Business operation is not duplicated |
| FIFO message fails | Business ordering constraints remain enforced |

Use integration tests against real AWS resources or an appropriate AWS-compatible test environment for behavior that depends on SQS semantics. Unit tests alone cannot validate managed redrive behavior, visibility timing, or actual queue permissions.

## Common DLQ Anti-Patterns

| Anti-pattern | Why it is problematic | Better approach |
|---|---|---|
| Treating DLQ as permanent storage | Messages can expire | Define retention and recovery SLAs |
| Ignoring DLQ alarms | Failures remain undetected | Alert on backlog and message age |
| Automatically redriving everything | Repeats unresolved failures | Fix and validate before replay |
| Setting an extremely low receive count | Transient failures reach DLQ prematurely | Tune using workload behavior |
| Setting an extremely high receive count | Wastes resources and delays recovery | Use bounded retries |
| Manually copying and deleting messages without safeguards | Can lose or duplicate messages | Use managed redrive or an audited replay service |
| Sharing one DLQ across unrelated workloads | Complicates ownership and recovery | Prefer workload-specific DLQs |
| Logging complete failed payloads | May expose sensitive information | Log identifiers and sanitized metadata |
| Assuming FIFO DLQs preserve business sequence | Moving messages can change processing eligibility | Enforce application-level sequencing |
| Replaying without idempotency | Business operations may execute twice | Use durable idempotency controls |
| Treating queue deletion as business recovery | Does not prove business state is correct | Reconcile business outcomes |

## Production Readiness Checklist

### Queue Configuration

- [ ] Every critical source queue has an appropriate DLQ.
- [ ] Source and DLQ queue types are compatible.
- [ ] `maxReceiveCount` reflects workload retry requirements.
- [ ] DLQ retention supports the incident response process.
- [ ] Queue encryption is enabled.
- [ ] Queue policies and IAM permissions follow least privilege.

### Consumer Reliability

- [ ] Consumers delete messages only after durable processing.
- [ ] Business operations are idempotent.
- [ ] Transient and permanent failures are classified.
- [ ] Visibility timeout is appropriate for processing duration.
- [ ] Long-running jobs extend visibility when necessary.
- [ ] Consumer concurrency is bounded by downstream capacity.

### Monitoring

- [ ] DLQ message count is monitored.
- [ ] Oldest message age is monitored.
- [ ] Alarms notify the responsible team.
- [ ] Application logs contain event and correlation identifiers.
- [ ] Failure rates and replay outcomes are measurable.

### Recovery

- [ ] DLQ investigation procedures are documented.
- [ ] Replay permissions are restricted.
- [ ] Redrive rates are controlled.
- [ ] Replay is tested before large-scale recovery.
- [ ] Business outcomes are reconciled after replay.
- [ ] Recovery actions are auditable.
- [ ] Retention and expiry risks are included in operational procedures.

## Key Takeaways

- A DLQ isolates repeatedly failing messages; it does not automatically resolve the underlying failure.
- Configure `maxReceiveCount` and retention based on workload behavior, recovery requirements, and business criticality.
- Monitor DLQ backlog and message age, and define an explicit investigation and recovery workflow.
- Use idempotent consumers and controlled redrive to prevent duplicate business effects and downstream overload.
- Treat DLQ access, replay permissions, message retention, and recovery auditing as production security and operational requirements.