# 09- Production Operations Checklist

## Overview

Operating Amazon Simple Queue Service (SQS) in production requires more than creating queues and deploying consumers. Reliable operation depends on queue configuration, message-processing guarantees, consumer capacity, retry behavior, dead-letter queue (DLQ) management, security, monitoring, and controlled recovery procedures.

This checklist provides an operational reference for deploying, monitoring, troubleshooting, and maintaining SQS-based messaging systems. It is intended for backend engineers, platform engineers, and on-call teams responsible for production workloads.

The checklist applies to common architectures involving:

- Python, Django, and FastAPI services publishing messages.
- Worker services running in Docker containers, Kubernetes, ECS, or EC2.
- Lambda functions consuming SQS messages.
- PostgreSQL, Redis, and external APIs used during message processing.
- Standard and FIFO queues.
- DLQs and automated message recovery workflows.

## Production SQS Architecture

A typical production messaging architecture separates message publication from asynchronous processing.

```mermaid
flowchart TD
    A[REST API / Backend Service] --> B[SQS Source Queue]
    B --> C[Consumer Workers]
    C --> D[Database / External Services]
    C -->|Processing failure| B
    B -->|Receive count exceeded| E[Dead Letter Queue]
    E --> F[Investigation and Recovery]
    F -->|Controlled redrive| B
    B --> G[CloudWatch Metrics]
    E --> G
    C --> H[Application Logs and Metrics]
    G --> I[CloudWatch Alarms]
    H --> I
    I --> J[Operations Team]
```

The source queue provides buffering between producers and consumers. Consumers process messages asynchronously, while the DLQ isolates messages that repeatedly fail.

Production readiness must cover the entire lifecycle, from publishing to successful business processing and recovery.

## Queue Configuration Checklist

Queue configuration determines message retention, delivery behavior, encryption, retry handling, and processing constraints.

### Queue Type

| Requirement | Standard Queue | FIFO Queue |
|---|---|---|
| Throughput | High, nearly unlimited within service quotas | Higher throughput with supported FIFO throughput configuration |
| Ordering | Best-effort ordering | Ordering within message groups |
| Delivery | At-least-once | Exactly-once processing is not guaranteed for arbitrary consumer side effects; deduplication and idempotency remain necessary |
| Deduplication | Application-managed | Deduplication support |
| Message groups | Not supported | Supported |
| Typical use case | Independent background jobs | Ordered workflows and related events |

Checklist:

- [ ] Select Standard or FIFO based on actual ordering and deduplication requirements.
- [ ] Use FIFO only when ordering or deduplication semantics justify its constraints.
- [ ] Define a message-group strategy for FIFO queues.
- [ ] Ensure message-group identifiers distribute workload sufficiently.
- [ ] Verify throughput quotas and configuration for the selected queue type.
- [ ] Document why the selected queue type is appropriate.

### Retention and Delivery Settings

| Setting | Operational consideration |
|---|---|
| Message retention | Configure according to recovery and processing requirements |
| Visibility timeout | Must accommodate normal processing duration and retry behavior |
| Delivery delay | Use only when delayed availability is required |
| Long polling | Prefer long polling for most consumer workloads |
| Maximum message size | Validate payload size against SQS limits |
| Receive wait time | Configure between 0 and 20 seconds |

Checklist:

- [ ] Set message retention based on the maximum acceptable recovery window.
- [ ] Configure visibility timeout using measured processing durations.
- [ ] Review visibility timeout against the consumer's HTTP and application timeouts.
- [ ] Extend visibility for long-running jobs when necessary.
- [ ] Keep the HTTP read timeout longer than the configured long-polling wait time.
- [ ] Enable long polling to reduce empty receives.
- [ ] Validate message payload size before publishing.
- [ ] Avoid storing large documents or binary payloads directly in SQS messages.
- [ ] Use S3 references for large payloads when appropriate.
- [ ] Review queue settings after workload or consumer changes.

The visibility timeout should not be selected using average processing duration alone. Account for tail latency, downstream delays, retries, and worker shutdown behavior.

## Producer Readiness Checklist

Producers are responsible for publishing valid, traceable, and safely retryable messages.

### Message Design

A production message should include enough information for consumers to process it independently.

Example:

```json
{
  "event_id": "evt_01JXYZ123",
  "event_type": "document.uploaded",
  "event_version": "1.0",
  "occurred_at": "2026-11-26T10:30:00Z",
  "correlation_id": "req_01JXYZ456",
  "data": {
    "document_id": "doc_12345",
    "storage_bucket": "application-documents",
    "object_key": "uploads/2026/11/doc_12345.pdf"
  }
}
```

Checklist:

- [ ] Include a stable event identifier.
- [ ] Include an event type and schema version.
- [ ] Include the event creation timestamp in UTC.
- [ ] Include correlation or trace identifiers where useful.
- [ ] Keep messages self-describing.
- [ ] Avoid unnecessary personal or confidential information.
- [ ] Validate message schemas before publishing.
- [ ] Define backward and forward compatibility rules.
- [ ] Avoid embedding large documents or binary content.
- [ ] Ensure consumers can safely process duplicate events.

### Publishing Reliability

- [ ] Handle transient SQS API failures with bounded retries.
- [ ] Use exponential backoff with jitter.
- [ ] Configure SDK connection and read timeouts.
- [ ] Handle throttling and service errors separately from permanent validation failures.
- [ ] Use `SendMessageBatch` when batching improves request efficiency.
- [ ] Inspect individual batch entry results.
- [ ] Do not assume a successful batch API response means every entry succeeded.
- [ ] Avoid publishing the same business event multiple times unintentionally.
- [ ] Use a transactional outbox when database changes and event publication must remain consistent.
- [ ] Monitor producer-side publishing failures.

A transactional outbox is particularly useful when a backend service updates PostgreSQL and publishes an SQS event. It avoids the dual-write problem where the database transaction succeeds but message publication fails.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant Q as SQS

    API->>DB: Begin transaction
    API->>DB: Update business record
    API->>DB: Insert outbox event
    API->>DB: Commit transaction
    O->>DB: Read unpublished events
    O->>Q: Send message
    Q-->>O: Publish acknowledgement
    O->>DB: Mark event published
```

The publisher must tolerate duplicate publication. A crash after SQS accepts a message but before the outbox record is marked published can cause the same event to be sent again.

## Consumer Readiness Checklist

Consumers perform the actual business operation. Their reliability determines whether messages are processed correctly and whether the queue can recover from failures.

### Processing Reliability

- [ ] Validate message structure before processing.
- [ ] Validate required fields and schema versions.
- [ ] Implement idempotent processing.
- [ ] Classify permanent and transient failures.
- [ ] Configure bounded retries.
- [ ] Avoid infinite retry loops.
- [ ] Ensure processing failures do not accidentally acknowledge messages.
- [ ] Delete messages only after successful business processing.
- [ ] Handle duplicate deliveries safely.
- [ ] Handle worker crashes and graceful shutdown.
- [ ] Ensure downstream failures do not cause uncontrolled concurrency growth.

### Idempotency

SQS Standard queues provide at-least-once delivery. A message can be delivered more than once, including when a consumer completes processing but fails before deleting the message.

Use a stable event identifier to prevent duplicate business effects.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business update should be committed in the same database transaction.

Example processing pattern:

```python
from django.db import IntegrityError, transaction
from django.utils import timezone

from app.models import Document, ProcessedEvent


def process_document_event(event: dict) -> bool:
    event_id = event["event_id"]
    document_id = event["data"]["document_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
                processed_at=timezone.now(),
            )
        except IntegrityError:
            return False

        document = Document.objects.select_for_update().get(
            external_id=document_id
        )

        document.processing_status = "completed"
        document.save(update_fields=["processing_status"])

    return True
```

The database uniqueness constraint is the final protection against concurrent duplicate processing. In production, ensure that the idempotency record and all business side effects participate in the same transaction or have their own reliable deduplication strategy.

Checklist:

- [ ] Use a stable idempotency key.
- [ ] Enforce uniqueness at the database level.
- [ ] Keep idempotency records for an appropriate replay window.
- [ ] Handle concurrent duplicate deliveries.
- [ ] Ensure external API calls are also idempotent where possible.
- [ ] Avoid treating message receipt as proof of successful processing.

### Message Acknowledgement

The correct acknowledgement sequence is:

1. Receive the message.
2. Validate the payload.
3. Execute the business operation.
4. Commit the business transaction.
5. Delete the message from SQS.

Never delete a message before its business transaction is safely committed.

```mermaid
sequenceDiagram
    participant SQS
    participant Worker
    participant DB

    Worker->>SQS: ReceiveMessage
    SQS-->>Worker: Message
    Worker->>DB: Process event
    DB-->>Worker: Commit successful
    Worker->>SQS: DeleteMessage
    SQS-->>Worker: Delete acknowledged
```

If the worker crashes after the database commit but before `DeleteMessage`, SQS can deliver the message again. Idempotency prevents the second delivery from repeating the business effect.

### Visibility Timeout

- [ ] Measure processing duration under realistic load.
- [ ] Set visibility timeout above expected processing duration.
- [ ] Account for P95 and P99 processing latency.
- [ ] Extend visibility when processing may exceed the initial timeout.
- [ ] Avoid setting excessively long visibility timeouts that delay recovery.
- [ ] Monitor in-flight messages.
- [ ] Verify worker shutdown behavior when messages are being processed.

SQS visibility timeout has a maximum of 12 hours from the time a message is received. Long-running jobs should be designed with this limit in mind.

## Retry and Dead Letter Queue Checklist

Retries recover transient failures. DLQs isolate messages that repeatedly fail and require investigation.

### Retry Configuration

- [ ] Configure a redrive policy on the source queue.
- [ ] Set `maxReceiveCount` based on failure behavior.
- [ ] Ensure failed messages are not deleted.
- [ ] Distinguish transient failures from permanent failures.
- [ ] Avoid retrying invalid payloads indefinitely.
- [ ] Avoid application-level retry loops that bypass the intended SQS retry policy.
- [ ] Ensure visibility timeout supports the retry strategy.
- [ ] Monitor repeated processing failures.

### DLQ Configuration

- [ ] Create a dedicated DLQ for each appropriate failure boundary.
- [ ] Configure the source queue's `RedrivePolicy`.
- [ ] Set DLQ retention to support investigation and recovery.
- [ ] Review retention behavior for Standard and FIFO queues.
- [ ] Configure CloudWatch alarms for DLQ activity.
- [ ] Restrict DLQ access to authorized operational roles.
- [ ] Encrypt the DLQ.
- [ ] Document the recovery and redrive procedure.
- [ ] Ensure FIFO DLQ usage does not violate workflow ordering requirements.

Example Terraform configuration:

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "orders" {
  name                      = "orders"
  visibility_timeout_seconds = 180
  message_retention_seconds  = 345600
  receive_wait_time_seconds  = 20
  sqs_managed_sse_enabled    = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}
```

The values are illustrative. Set visibility timeout, retention, and receive count according to measured workload behavior and recovery requirements.

### DLQ Recovery

- [ ] Identify the failure category before redriving messages.
- [ ] Inspect representative messages without deleting them.
- [ ] Protect sensitive payloads during investigation.
- [ ] Fix the underlying application or infrastructure issue.
- [ ] Validate the corrected consumer against representative messages.
- [ ] Confirm idempotency before replay.
- [ ] Check source queue capacity and downstream service health.
- [ ] Redrive messages in controlled batches or at a controlled rate.
- [ ] Monitor source queue depth and message age during recovery.
- [ ] Verify business-level completion after redrive.
- [ ] Record recovery actions and incident findings.

Do not blindly redrive a DLQ into a source queue. This can create a repeated failure cycle or overload downstream systems.

## Monitoring and Alerting Checklist

CloudWatch provides native SQS metrics. Application-level instrumentation is required to understand actual business processing outcomes.

### Core SQS Metrics

| Metric | Operational meaning | Recommended use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Backlog monitoring |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Consumer capacity and processing investigation |
| `ApproximateNumberOfMessagesDelayed` | Messages not yet available for retrieval | Delayed delivery monitoring |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest eligible message | Latency and SLA monitoring |
| `NumberOfMessagesSent` | Messages sent to the queue | Producer activity |
| `NumberOfMessagesReceived` | Messages received by consumers | Retrieval activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Acknowledgement activity |
| `NumberOfEmptyReceives` | Receive requests returning no messages | Polling efficiency |
| `SentMessageSize` | Message size activity | Payload and cost monitoring |

Checklist:

- [ ] Monitor visible backlog.
- [ ] Monitor oldest message age.
- [ ] Monitor in-flight messages.
- [ ] Monitor delayed messages where relevant.
- [ ] Monitor sent, received, and deleted message activity.
- [ ] Monitor DLQ depth and oldest message age.
- [ ] Monitor empty receives.
- [ ] Review metric periods and statistic selection.
- [ ] Account for approximate metric behavior.
- [ ] Do not interpret missing datapoints as zero without considering queue activity and metric reporting behavior.

### Application-Level Metrics

Native SQS metrics cannot establish whether a business operation completed successfully.

Instrument consumers with metrics such as:

| Metric | Purpose |
|---|---|
| `messages_processed_total` | Successfully completed business operations |
| `messages_failed_total` | Processing failures |
| `message_processing_duration_seconds` | Processing latency |
| `message_retries_total` | Retry activity |
| `message_duplicates_total` | Duplicate delivery detection |
| `message_validation_failures_total` | Invalid payload detection |
| `active_workers` | Current worker concurrency |
| `business_completion_latency_seconds` | End-to-end business processing latency |

Checklist:

- [ ] Track successful business processing separately from message receipt.
- [ ] Track failure categories.
- [ ] Track processing latency percentiles.
- [ ] Track duplicate deliveries.
- [ ] Track active workers and concurrency.
- [ ] Track downstream dependency failures.
- [ ] Use bounded metric labels.
- [ ] Avoid message IDs, customer IDs, and request IDs as metric dimensions.
- [ ] Put high-cardinality identifiers in logs or traces instead.

### Alarm Configuration

Recommended alarm categories:

| Alarm | Trigger condition | Operational response |
|---|---|---|
| Queue backlog | Visible messages exceed workload threshold | Inspect consumer capacity |
| Message age | Oldest message age exceeds processing SLA | Investigate latency and throughput |
| DLQ activity | DLQ visible messages exceed expected baseline | Investigate failed messages |
| In-flight saturation | In-flight count approaches operational capacity | Inspect consumer concurrency and visibility timeout |
| Consumer failures | Application failure rate increases | Inspect logs and dependencies |
| Processing latency | P95/P99 exceeds target | Investigate slow processing |
| Producer failures | Publishing errors increase | Inspect producer and AWS API errors |

Checklist:

- [ ] Set thresholds using actual workload behavior.
- [ ] Use suitable evaluation periods.
- [ ] Configure missing-data behavior deliberately.
- [ ] Send critical alarms to an operational notification channel.
- [ ] Test alarm actions.
- [ ] Avoid creating noisy alarms for normal traffic variation.
- [ ] Use composite alarms where they reduce alert noise.
- [ ] Document an owner and response procedure for each critical alarm.

## Consumer Capacity and Auto Scaling Checklist

Consumer capacity must be sufficient to process incoming messages while protecting downstream systems.

### Capacity Planning

A simplified backlog model is:

\[
\frac{dB}{dt} = \lambda - \mu
\]

Where:

- \(B\) is backlog.
- \(\lambda\) is the incoming message rate.
- \(\mu\) is the successful processing rate.

If incoming traffic exceeds processing capacity for an extended period, backlog and message age increase.

A useful scaling signal is backlog per worker:

\[
\text{Backlog per Worker} =
\frac{\text{Visible Messages}}
{\max(\text{Active Workers}, 1)}
\]

Checklist:

- [ ] Measure average and peak incoming message rates.
- [ ] Measure per-worker processing throughput.
- [ ] Estimate backlog drain time.
- [ ] Define minimum and maximum worker counts.
- [ ] Include worker startup time in scaling decisions.
- [ ] Account for downstream database and API capacity.
- [ ] Account for FIFO message-group concurrency.
- [ ] Configure scale-out and scale-in behavior separately.
- [ ] Use cooldown periods to avoid scaling oscillation.
- [ ] Ensure scale-in does not interrupt active processing.

### Deployment-Specific Checks

| Runtime | Operational checks |
|---|---|
| ECS | Desired task count, running tasks, task health, scaling policies |
| EKS | KEDA/HPA configuration, pod readiness, resource limits, IAM permissions |
| EC2 | Auto Scaling Group capacity, instance health, worker startup and shutdown |
| Lambda | Event source mapping, batch size, concurrency limits, retry behavior |

For Lambda event source mappings:

- [ ] Configure batch size based on processing behavior.
- [ ] Use partial batch response reporting when appropriate.
- [ ] Configure visibility timeout relative to function timeout and batching window.
- [ ] Set reserved concurrency or event-source maximum concurrency to protect dependencies.
- [ ] Monitor throttling and failed invocations.

For container-based consumers:

- [ ] Configure graceful termination.
- [ ] Stop polling when shutdown begins.
- [ ] Allow active messages to finish or become visible again safely.
- [ ] Set CPU and memory requests and limits.
- [ ] Configure readiness and liveness checks appropriately.
- [ ] Ensure worker concurrency does not exceed downstream connection capacity.

## Security Checklist

SQS security must cover identity permissions, queue policies, encryption, network access, and message content.

### IAM and Queue Policies

- [ ] Use IAM roles instead of long-lived access keys.
- [ ] Grant producers only the permissions required to publish.
- [ ] Grant consumers only the permissions required to receive, delete, and change visibility.
- [ ] Restrict DLQ inspection and redrive permissions.
- [ ] Avoid wildcard resource permissions where practical.
- [ ] Review queue resource policies for unintended cross-account access.
- [ ] Restrict administrative permissions to deployment and operations roles.
- [ ] Use separate roles for application runtime and infrastructure deployment.

Typical permission boundaries:

| Component | Required permissions |
|---|---|
| Producer | `sqs:SendMessage` |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes` |
| Operations role | Controlled receive, inspection, and redrive permissions |
| Monitoring role | Required CloudWatch read permissions |
| Deployment role | Queue and policy management permissions |

### Encryption and Data Protection

- [ ] Enable SQS server-side encryption.
- [ ] Use SSE-KMS when customer-managed key control or audit requirements apply.
- [ ] Configure KMS key policies for authorized producers and consumers.
- [ ] Avoid storing secrets or unnecessary personal data in message bodies.
- [ ] Restrict access to logs containing message payloads.
- [ ] Use TLS for service communication.
- [ ] Enable appropriate CloudTrail management-event auditing.
- [ ] Review retention and deletion requirements for sensitive data.

SSE-SQS and SSE-KMS protect messages at rest. They do not replace IAM authorization or application-level data protection.

## High Availability and Disaster Recovery Checklist

SQS is a regional managed service, but the complete messaging workflow still depends on producers, consumers, downstream systems, IAM, encryption keys, and deployment infrastructure.

### High Availability

- [ ] Deploy container-based consumers across multiple Availability Zones.
- [ ] Configure health checks and automatic replacement of unhealthy workers.
- [ ] Ensure producer services can tolerate temporary SQS API failures.
- [ ] Use bounded retries and backoff.
- [ ] Protect downstream dependencies from traffic spikes.
- [ ] Ensure queue policies and KMS permissions remain valid across deployments.
- [ ] Monitor regional service health and AWS Health events.
- [ ] Test consumer recovery after abrupt termination.

### Disaster Recovery

- [ ] Define acceptable recovery time objectives (RTO).
- [ ] Define acceptable recovery point objectives (RPO).
- [ ] Document whether messages must be replicated or reconstructed in another Region.
- [ ] Evaluate cross-Region recovery requirements separately from normal queue operation.
- [ ] Preserve source events or business records when replay is required.
- [ ] Define how encryption keys and IAM permissions are restored.
- [ ] Test infrastructure recreation from Terraform or another IaC tool.
- [ ] Test producer and consumer recovery in the target Region.
- [ ] Validate duplicate handling during replay.
- [ ] Document operational ownership and recovery steps.

SQS queues are regional resources. Cross-Region disaster recovery requires an explicit architecture, such as application-level republishing, event replication, or replay from durable source data. Do not assume a queue automatically provides cross-Region message replication.

## Cost Optimization Checklist

SQS costs depend on API request volume, payload size, queue type, encryption configuration, monitoring, and associated compute and networking.

Checklist:

- [ ] Enable long polling where appropriate.
- [ ] Use batching for send and delete operations.
- [ ] Handle partial batch failures correctly.
- [ ] Avoid excessive empty receives.
- [ ] Right-size worker concurrency.
- [ ] Avoid repeatedly processing poison messages.
- [ ] Use S3 references for large payloads where appropriate.
- [ ] Review CloudWatch custom metric and dashboard costs.
- [ ] Review KMS request costs when using SSE-KMS.
- [ ] Monitor worker compute costs alongside queue costs.
- [ ] Use AWS Cost Explorer and the AWS Pricing Calculator for cost analysis.
- [ ] Apply ownership and environment tags to queues.

Do not reduce monitoring, encryption, or reliability controls solely to lower SQS costs. Optimize request patterns and worker utilization first.

## Deployment and Infrastructure Checklist

Infrastructure changes can affect queue availability, permissions, retention, and message delivery.

### Infrastructure as Code

- [ ] Manage production queues using Terraform, CloudFormation, or CDK.
- [ ] Version-control queue configuration.
- [ ] Review redrive policies and queue policies before deployment.
- [ ] Review IAM and KMS changes.
- [ ] Avoid accidental queue replacement.
- [ ] Protect critical queues from unintended deletion.
- [ ] Review retention and encryption changes before applying them.
- [ ] Keep environment-specific values outside reusable modules.
- [ ] Validate infrastructure plans during CI/CD.
- [ ] Document queue ownership and dependencies.

### Application Deployment

- [ ] Deploy consumers with backward-compatible message schema support.
- [ ] Ensure old and new consumer versions can safely process messages during rolling deployments.
- [ ] Avoid breaking changes to event contracts.
- [ ] Validate IAM permissions before deployment.
- [ ] Verify queue connectivity from the runtime environment.
- [ ] Confirm consumer health after deployment.
- [ ] Monitor backlog and processing latency during rollout.
- [ ] Maintain a rollback strategy.
- [ ] Avoid deleting or recreating queues as part of routine application deployment.

## Production Diagnostic Commands

The following AWS CLI commands are useful during routine operations. Replace placeholders with the appropriate Region, account, and queue URL.

### Inspect Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All \
  --region "$AWS_REGION"
```

Review:

- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `VisibilityTimeout`
- `MessageRetentionPeriod`
- `ReceiveMessageWaitTimeSeconds`
- `RedrivePolicy`
- `QueueArn`
- Encryption-related attributes

### Inspect Queue Metrics

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value="$QUEUE_NAME" \
  --start-time "$START_TIME" \
  --end-time "$END_TIME" \
  --period 300 \
  --statistics Average Maximum \
  --region "$AWS_REGION"
```

Use a suitable period and time range. CloudWatch metric data is approximate and may not be continuously emitted for idle queues.

### Inspect DLQ Messages

```bash
aws sqs receive-message \
  --queue-url "$DLQ_URL" \
  --max-number-of-messages 5 \
  --visibility-timeout 30 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All \
  --region "$AWS_REGION"
```

Receiving messages makes them temporarily invisible. Avoid deleting messages during investigation. Protect message contents and identifiers in operational logs.

### Inspect Redrive Tasks

```bash
aws sqs list-message-move-tasks \
  --source-arn "$DLQ_ARN" \
  --max-results 10 \
  --region "$AWS_REGION"
```

Use this to inspect asynchronous message move tasks.

### Inspect Queue Configuration

```bash
aws sqs get-queue-url \
  --queue-name "$QUEUE_NAME" \
  --region "$AWS_REGION"
```

Resolve the queue URL before running queue-specific diagnostic commands.

## Incident Response Checklist

Use a consistent response procedure when an SQS-backed workflow experiences delayed processing, failed messages, or unexpected backlog growth.

### Queue Backlog Increasing

- [ ] Confirm incoming message volume.
- [ ] Check visible and in-flight message counts.
- [ ] Check oldest message age.
- [ ] Verify consumer health and running worker count.
- [ ] Inspect worker logs for exceptions.
- [ ] Check database and external API latency.
- [ ] Check throttling and connection pool saturation.
- [ ] Increase consumer capacity only when downstream systems can support it.
- [ ] Monitor backlog drain rate after remediation.

### Messages Repeatedly Failing

- [ ] Identify the affected queue and event type.
- [ ] Inspect representative messages.
- [ ] Check message schema and required fields.
- [ ] Identify transient versus permanent failure causes.
- [ ] Review receive counts and visibility timeout.
- [ ] Inspect DLQ configuration.
- [ ] Correct the underlying failure.
- [ ] Validate idempotency.
- [ ] Redrive messages in a controlled manner.
- [ ] Verify business-level completion.

### Consumers Are Not Processing Messages

- [ ] Verify queue URL and AWS Region.
- [ ] Verify runtime IAM permissions.
- [ ] Check queue resource policy.
- [ ] Check KMS key permissions when SSE-KMS is enabled.
- [ ] Verify network connectivity and DNS resolution.
- [ ] Inspect application startup and worker health.
- [ ] Check whether messages are delayed or in flight.
- [ ] Check whether FIFO message groups are blocked.
- [ ] Review visibility timeout and receive behavior.
- [ ] Confirm the consumer is polling the intended queue.

### Unexpected Duplicate Processing

- [ ] Check whether the consumer deletes messages after successful processing.
- [ ] Inspect processing duration against visibility timeout.
- [ ] Check worker termination and network failure patterns.
- [ ] Verify idempotency constraints.
- [ ] Inspect external API retry behavior.
- [ ] Check whether producer retries caused duplicate publication.
- [ ] Confirm the business transaction and idempotency record are atomic.

## Operational Runbook and Ownership

Every production queue should have an operational owner and a documented recovery process.

| Operational item | Expected documentation |
|---|---|
| Queue owner | Team responsible for the workload |
| Producer | Service or application publishing messages |
| Consumer | Worker or Lambda function processing messages |
| Queue type | Standard or FIFO |
| DLQ | Associated dead-letter queue |
| Processing SLA | Maximum acceptable message processing delay |
| Retention | Source and DLQ retention settings |
| Visibility timeout | Configured timeout and justification |
| Scaling policy | Minimum, maximum, and scaling signals |
| Alarms | Queue and application alert definitions |
| Recovery | Investigation and redrive procedure |
| Security | IAM roles, queue policy, and encryption |
| Dependencies | Databases, APIs, and other services |
| Disaster recovery | Regional recovery and replay strategy |

### Routine Operational Review

**Daily**

- [ ] Review critical queue backlog and message age.
- [ ] Check DLQ activity.
- [ ] Review consumer failures and processing latency.
- [ ] Check critical alarms and unresolved incidents.

**Weekly**

- [ ] Review queue throughput and worker utilization.
- [ ] Review repeated failures and duplicate processing.
- [ ] Inspect scaling behavior.
- [ ] Review cost trends and empty receives.
- [ ] Check whether processing SLAs remain achievable.

**Monthly or after significant changes**

- [ ] Review queue policies and IAM permissions.
- [ ] Review encryption and KMS access.
- [ ] Validate DLQ recovery procedures.
- [ ] Review retention and disaster recovery requirements.
- [ ] Test infrastructure recreation and deployment rollback.
- [ ] Review capacity assumptions against actual traffic.

## Common Production Mistakes

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Deleting messages before business commit | Can permanently lose work | Commit first, then acknowledge |
| Assuming exactly-once business processing | Duplicate deliveries and side effects remain possible | Implement idempotency |
| Setting visibility timeout too low | Messages can be processed concurrently | Use measured processing duration and extend when needed |
| Setting visibility timeout too high | Failed messages take longer to become available again | Balance processing time and recovery speed |
| Ignoring DLQ messages | Failed work accumulates without recovery | Alert, investigate, and document redrive |
| Scaling only on visible backlog | Ignores processing latency and downstream saturation | Combine queue, worker, and application metrics |
| Treating received count as success | Retrieval does not prove business completion | Instrument successful processing |
| Blindly redriving a DLQ | Reintroduces failures and may overload services | Fix root cause and redrive gradually |
| Using unbounded worker concurrency | Can exhaust database connections and API quotas | Apply explicit concurrency limits |
| Logging complete message payloads | Can expose sensitive data | Log structured metadata and redact payloads |
| Recreating queues during deployment | Can disrupt workloads and lose queued messages | Manage changes carefully through IaC |
| Treating CloudWatch metrics as exact counters | Metrics are approximate operational signals | Combine native metrics with application instrumentation |

## Production Readiness Sign-Off

Before a queue-backed workload is considered production-ready, verify that the following critical controls are in place.

| Area | Minimum acceptance criteria |
|---|---|
| Queue configuration | Correct queue type, retention, visibility timeout, and encryption |
| Producer reliability | Validation, bounded retries, and publishing error handling |
| Consumer reliability | Idempotency, failure classification, and safe acknowledgement |
| Retry strategy | Defined retry behavior and redrive policy |
| DLQ | Configured, monitored, access-controlled, and recoverable |
| Monitoring | Queue metrics and application-level processing metrics |
| Alerting | Actionable alarms with documented ownership |
| Scaling | Capacity limits and downstream protection |
| Security | Least-privilege IAM, queue policies, and encryption |
| Deployment | Versioned infrastructure and rollback procedure |
| Recovery | Tested investigation and redrive runbook |
| Disaster recovery | Documented RTO, RPO, and regional recovery approach |

A queue should not be approved for production merely because messages can be sent and received. The complete workflow must demonstrate safe processing, duplicate tolerance, failure isolation, observability, and recoverability.

## Key Takeaways

- Production SQS reliability depends on the complete producer-consumer lifecycle, not queue configuration alone.
- Implement idempotent consumers and acknowledge messages only after successful business transactions.
- Monitor queue depth, oldest message age, DLQ activity, and application-level processing outcomes together.
- Scale consumers according to backlog and processing capacity while protecting downstream dependencies.
- Treat DLQ recovery, security, disaster recovery, and operational ownership as mandatory production responsibilities.