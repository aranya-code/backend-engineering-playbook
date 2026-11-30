# 04- Dead Letter Queue Monitoring

## Overview

Amazon Simple Queue Service (Amazon SQS) provides dead-letter queues (DLQs) to isolate messages that cannot be successfully processed after repeated delivery attempts.

In production systems, message processing failures are expected. They can result from malformed payloads, application bugs, unavailable dependencies, database failures, permission issues, or incompatible event schemas.

Without a DLQ, repeatedly failing messages can consume consumer capacity, increase processing latency, and interfere with normal workload processing.

A DLQ provides an isolation mechanism that allows failed messages to be investigated, classified, and recovered independently of the primary processing pipeline.

DLQ monitoring focuses on:

- Detecting messages moved from source queues to DLQs.
- Measuring DLQ backlog and message age.
- Identifying recurring processing failures.
- Monitoring redrive activity.
- Preventing uncontrolled message accumulation.
- Supporting safe message replay and recovery.
- Maintaining visibility into failed business operations.

A DLQ is not an automatic error-resolution mechanism. It preserves messages for investigation and controlled recovery.

## Understanding SQS Dead-Letter Queues

### What Is a Dead-Letter Queue?

A dead-letter queue is a separate SQS queue that receives messages that have exceeded the configured maximum receive count on a source queue.

The source queue defines a redrive policy containing:

- The DLQ ARN.
- The maximum receive count.

When a message is received repeatedly without successful deletion, SQS can move it to the configured DLQ.

### Why DLQs Are Necessary

Consider an order-processing service:

1. An API publishes an order event to SQS.
2. A consumer retrieves the event.
3. The consumer attempts to update PostgreSQL.
4. The database operation repeatedly fails.
5. The message becomes visible again after its visibility timeout.
6. The consumer retries the message.
7. The message eventually exceeds the configured receive count.
8. SQS moves the message to the DLQ.

Without a DLQ, a poison message can repeatedly consume processing resources.

A DLQ provides several operational advantages:

- Isolates repeatedly failing messages.
- Prevents indefinite retry cycles.
- Preserves failed messages for investigation.
- Reduces interference with normal processing.
- Supports controlled recovery and replay.
- Provides visibility into recurring application failures.

### DLQ Architecture

```mermaid
flowchart TD
    P[Producer]
    Q[Source SQS Queue]
    C[Consumer Workers]
    R{Processing Successful?}
    D[Delete Message]
    V[Visibility Timeout Expires]
    RC{Receive Count Exceeded?}
    DLQ[Dead-Letter Queue]
    OPS[Operations Investigation]
    FIX[Fix Root Cause]
    REPLAY[Controlled Redrive]

    P --> Q
    Q --> C
    C --> R

    R -->|Yes| D
    R -->|No| V
    V --> RC

    RC -->|No| Q
    RC -->|Yes| DLQ

    DLQ --> OPS
    OPS --> FIX
    FIX --> REPLAY
    REPLAY --> Q
```

The source queue and DLQ should be monitored independently.

A healthy source queue does not necessarily mean that the overall processing pipeline is healthy. Messages may already have been moved to the DLQ.

## Configuring a Dead-Letter Queue

### Source Queue and DLQ Relationship

A DLQ is a normal SQS queue configured as the destination of another queue's redrive policy.

For example:

| Component | Queue Name | Purpose |
|---|---|---|
| Source queue | `orders-queue` | Receives order events |
| Dead-letter queue | `orders-dlq` | Stores repeatedly failing order events |

The source queue references the DLQ using its ARN.

### Redrive Policy

A redrive policy defines the maximum number of times a message can be received before SQS moves it to the DLQ.

Example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

In this example, the message is eligible for movement to the DLQ after exceeding the configured receive count.

The maximum receive count should be selected according to the workload's failure characteristics.

A transient network failure may succeed after a retry, while an invalid message schema is unlikely to succeed without intervention.

### Configure a DLQ Using AWS CLI

Create the DLQ:

```bash
aws sqs create-queue \
    --queue-name orders-dlq \
    --region ap-south-1
```

Retrieve the DLQ ARN:

```bash
aws sqs get-queue-attributes \
    --queue-url "<DLQ_QUEUE_URL>" \
    --attribute-names QueueArn \
    --region ap-south-1
```

Configure the source queue redrive policy:

```bash
aws sqs set-queue-attributes \
    --queue-url "<SOURCE_QUEUE_URL>" \
    --attributes '{
        "RedrivePolicy": "{\"deadLetterTargetArn\":\"<DLQ_ARN>\",\"maxReceiveCount\":\"5\"}"
    }' \
    --region ap-south-1
```

Replace the placeholders with the actual queue URL and DLQ ARN.

Verify the configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "<SOURCE_QUEUE_URL>" \
    --attribute-names RedrivePolicy \
    --region ap-south-1
```

### Redrive Policy Considerations

- Use a separate DLQ for workloads with different failure characteristics.
- Select `maxReceiveCount` based on realistic retry behavior.
- Ensure the DLQ retention period is sufficient for investigation and recovery.
- Restrict access to the DLQ.
- Monitor the source queue and DLQ together.
- Document the recovery and replay procedure.

For standard queues, the DLQ retention period should generally be longer than the source queue's retention period.

For FIFO queues, moving messages to a DLQ can break the original operation sequence. Evaluate whether isolating a failed message is compatible with the application's ordering requirements.

## Native CloudWatch DLQ Metrics

### SQS Metric Namespace

SQS publishes metrics to the CloudWatch namespace:

```text
AWS/SQS
```

DLQ monitoring uses native SQS metrics associated with the DLQ and, where applicable, redrive-related metrics associated with the source queue.

### Important DLQ Metrics

| Metric | Description | Monitoring Purpose |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate number of available messages | Detects DLQ backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of in-flight messages | Tracks messages being inspected or recovered |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Detects prolonged unresolved failures |
| `NumberOfMessagesReceived` | Number of messages returned by receive operations | Tracks investigation and recovery activity |
| `NumberOfMessagesDeleted` | Number of messages deleted | Tracks acknowledgement or cleanup activity |
| `NumberOfMessagesSent` | Number of messages sent directly to the queue | Provides context for direct publishing activity |

SQS also exposes redrive-related metrics, including:

- `ApproximateNumberOfMessagesMovedToDLQ`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesVisible`

Use the actual metric series and dimensions available in CloudWatch when configuring monitoring. Do not assume that every redrive-related metric is available for every queue configuration.

### Source Queue and DLQ Monitoring

Monitor both queues because they represent different parts of the failure lifecycle.

| Monitoring Target | Important Signals |
|---|---|
| Source queue | Visible messages, not-visible messages, oldest message age |
| DLQ | Visible messages, not-visible messages, oldest message age |
| Source queue redrive activity | Messages moved to DLQ |
| Recovery consumer | Messages received, processed, and deleted |
| Application | Failure categories, retry attempts, and processing outcomes |

A DLQ receiving messages is an important failure signal even when the source queue continues processing normally.

## Monitoring DLQ Depth

### DLQ Visible Message Count

`ApproximateNumberOfMessagesVisible` measures messages available for retrieval from the DLQ.

This is the primary metric for identifying unresolved failed messages.

Example:

```text
Queue: orders-dlq

Visible messages:       250
Not visible messages:    10
Oldest message age:     900 seconds
```

This indicates that approximately 250 messages are waiting in the DLQ and the oldest available message has been waiting for around 15 minutes.

For a critical order-processing workflow, this should trigger investigation.

### Why DLQ Depth Matters

A growing DLQ backlog may indicate:

- A deployment introduced a processing defect.
- A downstream service is unavailable.
- Producers are publishing invalid event schemas.
- Consumers lack required permissions.
- Database transactions are failing.
- A dependency is rejecting requests.
- Retry configuration is unsuitable.

A non-empty DLQ should have an explicit operational owner and documented response procedure.

### Retrieve DLQ Depth

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Average Maximum \
    --region ap-south-1
```

Use `Maximum` to identify backlog spikes and `Average` to understand sustained accumulation.

### Retrieve DLQ In-Flight Messages

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesNotVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --start-time "<START_TIME>" \
    --end-time "<END_TIME>" \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

This is useful when an investigation or recovery consumer is actively reading messages from the DLQ.

## Monitoring DLQ Message Age

### ApproximateAgeOfOldestMessage

`ApproximateAgeOfOldestMessage` measures the approximate age of the oldest available message in the DLQ.

Message age helps identify how long failures remain unresolved.

Example:

```text
DLQ: payments-dlq

Visible messages:       80
Oldest message age:     3600 seconds
```

The oldest available message has been waiting for approximately one hour.

This may indicate that:

- The failure has not been investigated.
- The recovery process is delayed.
- The DLQ consumer is unavailable.
- Messages are accumulating faster than they can be investigated.

### Retention Period Considerations

SQS queues have configurable message retention periods.

The maximum retention period is 14 days.

When a message moves from a standard source queue to a DLQ, its original enqueue timestamp is retained. The message's age in the DLQ is measured from the time it entered the DLQ, but its expiration continues to be based on the original enqueue timestamp.

This means a message can expire from a standard DLQ sooner than expected if it has already spent substantial time in the source queue.

For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

Operationally:

- Configure DLQ retention longer than source queue retention where possible.
- Monitor message age and retention deadlines.
- Investigate critical failures promptly.
- Do not treat the DLQ as permanent storage.
- Archive messages separately if long-term retention is required.

## Monitoring Redrive Activity

### What Is Message Redrive?

Redrive is the process of moving messages from a DLQ back to a source queue or another supported destination queue.

It is commonly used after the root cause of a processing failure has been resolved.

For example:

1. A deployment introduces a serialization defect.
2. Messages fail repeatedly.
3. SQS moves them to the DLQ.
4. The defect is fixed.
5. Engineers validate the corrected consumer.
6. Messages are redriven.
7. Consumers process the recovered workload.

### Redrive Monitoring Metrics

The source queue exposes redrive-related metrics, including:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesMovedToDLQ` | Tracks messages moved to a DLQ |
| `ApproximateNumberOfMessagesNotVisible` | Tracks in-flight source queue messages |
| `ApproximateNumberOfMessagesVisible` | Tracks source queue backlog |

Verify the available redrive metric series in CloudWatch before creating alarms.

Do not confuse automatic movement to a DLQ with manual redrive from a DLQ back into a source queue. They are different operations and should be monitored separately.

### Start a Controlled Redrive Task

SQS provides a message movement API for redriving messages.

Example:

```bash
aws sqs start-message-move-task \
    --source-arn "<DLQ_ARN>" \
    --destination-arn "<SOURCE_QUEUE_ARN>" \
    --max-number-of-messages-per-second 50 \
    --region ap-south-1
```

The example limits the redrive rate to 50 messages per second.

The redrive task is asynchronous. Capture the returned task handle and monitor its status.

### Inspect Redrive Task Status

```bash
aws sqs list-message-move-tasks \
    --source-arn "<DLQ_ARN>" \
    --max-results 10 \
    --region ap-south-1
```

Use this command to inspect recent message movement tasks and their status.

### Redrive Operational Considerations

- Fix the original failure before starting redrive.
- Validate the consumer using representative failed messages.
- Start with a controlled movement rate.
- Monitor source queue depth and message age during recovery.
- Monitor database and downstream service capacity.
- Verify that duplicate processing is safe.
- Record the operator, task identifier, and recovery window.
- Stop or adjust recovery if the original failure returns.

Redriving messages without correcting the root cause can create another failure cycle.

## DLQ Monitoring Architecture

### Operational Monitoring Flow

```mermaid
flowchart TB
    Q[Source SQS Queue]
    C[Consumer]
    DLQ[Dead-Letter Queue]
    METRICS[CloudWatch Metrics]
    DASH[DLQ Dashboard]
    ALARM[DLQ CloudWatch Alarm]
    SNS[Operations SNS Topic]
    OPS[Operations Team]
    FIX[Root Cause Resolution]
    REDRIVE[Controlled Redrive]

    Q --> C
    C -->|Repeated processing failures| DLQ

    Q --> METRICS
    DLQ --> METRICS

    METRICS --> DASH
    METRICS --> ALARM
    ALARM --> SNS
    SNS --> OPS

    OPS --> FIX
    FIX --> REDRIVE
    REDRIVE --> Q
```

### Monitoring Layers

| Layer | Responsibility |
|---|---|
| Source queue | Detect processing backlog and retries |
| DLQ | Detect isolated failed messages |
| Consumer | Capture application failure details |
| CloudWatch | Collect queue metrics and evaluate alarms |
| Dashboard | Visualize failure and recovery trends |
| Operations | Investigate, correct, and recover failures |

## Creating DLQ CloudWatch Alarms

### Why DLQ Alarms Matter

A DLQ alarm should notify operators when messages enter the DLQ unexpectedly.

For critical workloads, even a single failed message may require investigation.

The alarm threshold should reflect the business impact of the queue.

For example:

- Payment processing may require immediate notification when any message reaches the DLQ.
- Batch processing may use a larger threshold.
- Non-critical notification workflows may use a warning threshold.

### DLQ Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-dlq-message-count \
    --alarm-description "Orders DLQ contains failed messages" \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This example triggers when the DLQ has more than zero visible messages in a reported period.

Because SQS metrics are approximate and may not be continuously emitted for idle queues, validate alarm behavior with a controlled test message.

### DLQ Message Age Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-dlq-message-age \
    --alarm-description "Oldest orders DLQ message exceeds the investigation SLA" \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value=orders-dlq \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --datapoints-to-alarm 2 \
    --threshold 900 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data missing \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

This example alerts when the oldest available DLQ message exceeds 15 minutes for a sufficient number of evaluation periods.

The threshold should reflect the operational investigation SLA.

### Alarm Design Recommendations

- Configure a DLQ depth alarm.
- Configure a DLQ message age alarm.
- Monitor source queue redrive activity where supported.
- Use separate warning and critical thresholds.
- Send notifications to a dedicated operations topic.
- Test alarm delivery.
- Avoid relying on DLQ message count alone.
- Document the response procedure for every critical alarm.

## Investigating DLQ Messages

### Retrieve DLQ Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "<DLQ_QUEUE_URL>" \
    --attribute-names All \
    --region ap-south-1
```

This retrieves queue configuration and approximate queue attributes.

### Inspect Messages

Use `ReceiveMessage` to retrieve a controlled sample of DLQ messages.

```bash
aws sqs receive-message \
    --queue-url "<DLQ_QUEUE_URL>" \
    --max-number-of-messages 5 \
    --wait-time-seconds 10 \
    --attribute-names All \
    --message-attribute-names All \
    --region ap-south-1
```

Receiving a message makes it temporarily invisible. Do not delete it during investigation unless the recovery or cleanup procedure explicitly requires deletion.

Record relevant information:

- Message ID.
- Event type.
- Event creation timestamp.
- Message attributes.
- Approximate receive count, where available.
- Producer service.
- Correlation identifier.
- Failure category from application logs.

Avoid exposing sensitive message bodies in terminal history, shared logs, or incident reports.

### Correlating DLQ Messages with Application Logs

A reliable event envelope should contain stable identifiers.

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "created_at": "2026-11-26T10:30:00Z",
  "correlation_id": "corr-98765",
  "data": {
    "order_id": "order-456"
  }
}
```

Use these identifiers to correlate:

- Producer publishing logs.
- Consumer processing logs.
- Database transaction logs.
- External API requests.
- DLQ investigation records.

Do not use message IDs or correlation IDs as CloudWatch metric dimensions. Keep them in logs and traces.

## Common DLQ Failure Categories

| Failure Category | Example | Recommended Action |
|---|---|---|
| Invalid payload | Malformed JSON | Fix producer validation or quarantine the event |
| Schema incompatibility | Consumer expects a missing field | Restore schema compatibility |
| Database failure | Connection timeout | Resolve database availability |
| Authorization failure | Missing IAM permission | Correct the relevant role or policy |
| External API failure | Downstream service unavailable | Restore dependency and validate retries |
| Business validation failure | Invalid order state | Investigate business data and processing rules |
| Application defect | Unhandled exception | Fix and test consumer code |
| Expired business event | Event is no longer actionable | Apply explicit business recovery or discard policy |

Failure classification matters because not all messages should be replayed.

A permanent validation error may require data correction, while a temporary dependency outage may only require controlled redrive.

## Safe DLQ Recovery

### Recovery Workflow

```mermaid
flowchart TD
    A[DLQ Alarm Triggered]
    B[Inspect Failed Messages]
    C[Classify Failure]
    D{Root Cause Resolved?}
    E[Fix Application or Dependency]
    F[Validate Corrected Consumer]
    G{Replay Safe?}
    H[Apply Data Correction or Manual Recovery]
    I[Start Controlled Redrive]
    J[Monitor Source Queue]
    K[Verify Business Completion]
    L[Close Incident]

    A --> B
    B --> C
    C --> D
    D -->|No| E
    E --> F
    F --> D
    D -->|Yes| G
    G -->|No| H
    G -->|Yes| I
    H --> K
    I --> J
    J --> K
    K --> L
```

### Recovery Procedure

1. Acknowledge the DLQ alert.
2. Identify the affected source queue and workload.
3. Retrieve a controlled sample of failed messages.
4. Inspect application logs and failure categories.
5. Determine whether the failure is transient or permanent.
6. Fix the root cause.
7. Validate the corrected consumer.
8. Verify idempotency and replay safety.
9. Start a controlled redrive operation.
10. Monitor source queue depth, processing throughput, and message age.
11. Verify business operations completed successfully.
12. Record the recovery outcome.

### Why Blind Redrive Is Dangerous

Blind redrive can:

- Reintroduce malformed messages.
- Trigger repeated failures.
- Overload downstream services.
- Duplicate business operations.
- Create another DLQ backlog.
- Increase processing latency for healthy messages.

Redrive should be an operationally controlled activity rather than an automatic response to every DLQ alarm.

## Application-Level DLQ Monitoring

Native SQS metrics show queue behavior, but application instrumentation explains why messages failed.

### Recommended Metrics

| Metric | Type | Purpose |
|---|---|---|
| `consumer_dlq_events_total` | Counter | Tracks failed events routed to DLQ |
| `consumer_processing_failures_total` | Counter | Tracks processing failures |
| `consumer_retry_attempts_total` | Counter | Tracks retry attempts |
| `consumer_validation_failures_total` | Counter | Tracks invalid messages |
| `consumer_recovery_attempts_total` | Counter | Tracks recovery operations |
| `consumer_recovery_success_total` | Counter | Tracks successful recovery |
| `consumer_recovery_failures_total` | Counter | Tracks unsuccessful recovery |

These metrics should use bounded dimensions such as queue name, event type, and failure category.

Do not assume that every DLQ movement is directly observable by the application consumer. A message may be moved by SQS after repeated receives without the application receiving a separate notification that the movement occurred.

Use SQS redrive metrics and DLQ queue metrics to observe the actual queue-level movement.

### Structured Failure Logging

Example:

```python
import logging

logger = logging.getLogger(__name__)


def log_processing_failure(
    event_id: str,
    event_type: str,
    failure_category: str,
    attempt: int,
) -> None:
    logger.error(
        "Message processing failed",
        extra={
            "event_id": event_id,
            "event_type": event_type,
            "failure_category": failure_category,
            "attempt": attempt,
        },
    )
```

The application should record enough diagnostic context to identify the cause without logging sensitive message content.

## DLQ Security and Access Control

DLQs frequently contain failed business events and potentially sensitive payloads.

Apply the same security controls used for source queues.

### IAM Permissions

Separate permissions by responsibility.

| Role | Typical Permissions |
|---|---|
| Producer | `sqs:SendMessage` to source queue |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility` |
| Operations role | Controlled DLQ inspection and recovery |
| Monitoring role | CloudWatch metric read permissions |
| Deployment role | Queue and redrive policy management |

Avoid granting ordinary application consumers unrestricted DLQ deletion or redrive permissions.

### Security Recommendations

- Use least-privilege IAM policies.
- Restrict DLQ access to authorized operators and recovery services.
- Enable SSE-SQS or SSE-KMS where appropriate.
- Apply appropriate KMS key policies.
- Avoid logging complete message bodies.
- Protect CloudWatch Logs and incident records.
- Monitor administrative changes through CloudTrail.
- Review retention and deletion policies.
- Audit manual redrive and cleanup operations.

For cross-account DLQ configurations, ensure that queue policies and permissions support the intended source-to-DLQ relationship.

## Infrastructure as Code

DLQs and redrive policies should be managed through infrastructure as code.

### Terraform Example

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "orders" {
  name                      = "orders-queue"
  message_retention_seconds = 345600

  sqs_managed_sse_enabled = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_cloudwatch_metric_alarm" "orders_dlq_depth" {
  alarm_name        = "orders-dlq-message-count"
  alarm_description = "Orders DLQ contains failed messages"

  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 1
  datapoints_to_alarm = 1

  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "missing"

  dimensions = {
    QueueName = aws_sqs_queue.orders_dlq.name
  }
}
```

This example creates a source queue, a DLQ, a redrive policy, and a DLQ depth alarm.

The retention periods are illustrative. The source queue retention is four days, while the DLQ retention is 14 days.

For a standard queue, this longer DLQ retention provides additional investigation time, although expiration still accounts for the original enqueue timestamp.

### Deployment Recommendations

- Define source queues and DLQs in the same infrastructure module where practical.
- Validate redrive policy references.
- Apply environment-specific retention settings.
- Manage alarms through Terraform.
- Review queue policies and KMS permissions.
- Test DLQ movement in non-production environments.
- Include recovery procedures in deployment documentation.

## Production Troubleshooting

### DLQ Depth Is Increasing

**Symptoms:**

- DLQ visible message count increases.
- Source queue processing failures increase.
- Application logs contain repeated exceptions.

**Possible causes:**

- Invalid message payloads.
- Consumer deployment defects.
- Database or external API outages.
- Incorrect IAM permissions.
- Incompatible event schemas.

**Investigation:**

1. Inspect a controlled sample of DLQ messages.
2. Identify common event types and failure categories.
3. Correlate event identifiers with consumer logs.
4. Review recent deployments and configuration changes.
5. Inspect downstream dependency health.
6. Validate the source queue redrive policy.

**Corrective actions:**

- Fix the root cause.
- Validate the corrected consumer.
- Apply data corrections when required.
- Redrive messages at a controlled rate.
- Verify successful business completion.

### DLQ Message Age Is Increasing

**Symptoms:**

- DLQ backlog remains unresolved.
- Oldest message age increases.
- Recovery operations are not progressing.

**Possible causes:**

- No operational owner.
- Recovery process is unavailable.
- Messages require manual investigation.
- DLQ retention is approaching expiration.

**Corrective actions:**

- Escalate according to the business SLA.
- Prioritize messages by business impact.
- Establish an investigation and recovery owner.
- Archive messages when longer-term retention is required.
- Monitor retention deadlines.

### Messages Return to the DLQ After Redrive

**Symptoms:**

- Messages are moved back to the source queue.
- Consumer processing fails again.
- DLQ depth increases after recovery.

**Possible causes:**

- Original failure remains unresolved.
- Fix was not deployed to every consumer.
- Message schema is still incompatible.
- Downstream dependency remains unavailable.
- Recovery was started too quickly.

**Corrective actions:**

- Stop further redrive activity.
- Inspect the repeated failure.
- Verify deployment and dependency health.
- Test representative messages.
- Resume recovery only after validation.

## Common Mistakes and Pitfalls

| Mistake | Why It Is Problematic | Recommended Approach |
|---|---|---|
| Treating DLQ as permanent storage | Messages can expire according to retention settings | Archive messages separately when required |
| Ignoring DLQ alarms | Failed business operations remain unresolved | Configure actionable depth and age alarms |
| Using too few receive attempts | Transient failures may reach the DLQ unnecessarily | Choose a workload-appropriate receive count |
| Using too many receive attempts | Poison messages consume resources repeatedly | Apply bounded retries |
| Blindly redriving messages | Reintroduces unresolved failures | Fix and validate the root cause first |
| Deleting messages during investigation | Destroys recovery evidence | Use controlled inspection procedures |
| Monitoring only source queue depth | DLQ failures remain invisible | Monitor source and DLQ independently |
| Ignoring FIFO ordering implications | DLQ isolation can break business sequence | Evaluate ordering requirements before configuring a DLQ |
| Assuming every failure is transient | Permanent validation failures keep retrying | Classify failures and apply appropriate recovery |
| Ignoring DLQ retention | Failed messages can expire before investigation | Monitor age and retention deadlines |

## Production Readiness Checklist

### DLQ Configuration

- [ ] A DLQ is configured for critical source queues.
- [ ] Redrive policy references the correct DLQ ARN.
- [ ] Maximum receive count reflects workload retry requirements.
- [ ] DLQ retention is appropriate.
- [ ] FIFO ordering implications are evaluated where applicable.
- [ ] Queue encryption is configured.

### Monitoring

- [ ] DLQ visible message count is monitored.
- [ ] DLQ in-flight message count is monitored where relevant.
- [ ] DLQ oldest message age is monitored.
- [ ] Source queue redrive activity is monitored.
- [ ] Critical CloudWatch alarms are configured.
- [ ] Notification delivery is tested.
- [ ] Application failure categories are recorded.

### Recovery

- [ ] Failed messages can be inspected safely.
- [ ] Root cause investigation is documented.
- [ ] Idempotent processing is implemented.
- [ ] Redrive procedures are documented.
- [ ] Redrive rate can be controlled.
- [ ] Recovery operations are audited.
- [ ] Business completion is verified after replay.

### Security and Operations

- [ ] DLQ access follows least-privilege principles.
- [ ] Sensitive payloads are protected.
- [ ] CloudTrail auditing is enabled where required.
- [ ] Operational ownership is defined.
- [ ] Retention and archival policies are documented.
- [ ] Recovery procedures are tested periodically.

## Key Takeaways

- A DLQ isolates messages that repeatedly fail processing, allowing investigation and recovery without indefinitely retrying them in the source queue.
- Monitor DLQ depth, oldest message age, and source queue redrive activity together to detect unresolved processing failures.
- SQS retention limits apply to DLQ messages; for standard queues, expiration continues to account for the original enqueue timestamp.
- Redrive should happen only after the root cause is resolved, the consumer is validated, and duplicate processing risks are addressed.
- Secure DLQ access, implement actionable alarms, and maintain documented recovery procedures to preserve failed messages and restore processing safely.