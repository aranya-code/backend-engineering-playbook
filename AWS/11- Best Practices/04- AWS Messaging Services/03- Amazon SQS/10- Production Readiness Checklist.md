# 10- Production Readiness Checklist

## Overview

Amazon Simple Queue Service (SQS) provides durable, managed message queuing for asynchronous communication between distributed components. However, using SQS does not automatically make an application reliable. Production readiness depends on how queues, producers, consumers, retries, failure handling, security, monitoring, and infrastructure are designed together.

A production-ready SQS implementation must handle:

- Duplicate message delivery.
- Consumer failures and unexpected restarts.
- Processing timeouts and visibility expiration.
- Poison messages and DLQ recovery.
- Traffic spikes and consumer saturation.
- Downstream dependency failures.
- Unauthorized access and sensitive data exposure.
- Infrastructure changes and operational recovery.

This document provides a practical readiness checklist for reviewing an SQS-based backend system before production deployment and during periodic operational reviews.

## Production SQS Architecture

A typical production architecture separates message publication, buffering, processing, and failure recovery.

```mermaid
flowchart TD
    API[REST API / Producer Service] --> DB[(PostgreSQL)]
    API --> OUTBOX[Transactional Outbox]
    OUTBOX --> PUBLISHER[Outbox Publisher]
    PUBLISHER --> Q[SQS Main Queue]

    Q --> C1[Consumer Instance 1]
    Q --> C2[Consumer Instance 2]
    Q --> C3[Consumer Instance N]

    C1 --> DB
    C2 --> DB
    C3 --> DB

    Q -->|Repeated processing failures| DLQ[Dead Letter Queue]

    DLQ --> ALARM[CloudWatch Alarm]
    Q --> METRICS[CloudWatch Metrics]
    C1 --> OBS[Logs / Metrics / Traces]
    C2 --> OBS
    C3 --> OBS

    ALARM --> OPS[Operations Team]
    OBS --> OPS
```

The architecture should provide independent scaling, durable processing, controlled retries, and observable failure boundaries.

## Queue Design Readiness

### Queue Type and Workload

- [ ] Standard or FIFO queue selection is documented.
- [ ] Ordering requirements are explicitly defined.
- [ ] Duplicate delivery is expected and handled.
- [ ] FIFO message group IDs reflect the required ordering boundaries.
- [ ] FIFO deduplication configuration is understood.
- [ ] Independent workloads use separate queues where isolation is required.
- [ ] Queue naming follows a consistent environment and service convention.
- [ ] Queue throughput requirements have been evaluated.
- [ ] Producer arrival rates and consumer processing capacity have been estimated.

**Review considerations**

Standard queues provide high scalability, at-least-once delivery, and best-effort ordering. FIFO queues provide ordering within message groups and deduplication within a bounded interval.

Neither queue type guarantees exactly-once business processing. Consumers must implement application-level idempotency.

### Queue Configuration

- [ ] Visibility timeout is based on actual processing duration.
- [ ] Message retention period meets recovery requirements.
- [ ] Long polling is enabled where appropriate.
- [ ] Receive batch size is configured according to consumer capacity.
- [ ] Message delay settings are intentional.
- [ ] Queue-level configuration is managed through Infrastructure as Code.
- [ ] Queue attributes are verified after deployment.

| Configuration | Production Review |
|---|---|
| Visibility timeout | Must accommodate processing and acknowledgement time |
| Message retention | Must support expected outage and recovery windows |
| Receive wait time | Consider long polling up to 20 seconds |
| Maximum message size | Must not exceed the SQS limit of 1 MiB |
| Delay configuration | Standard queue delay and message timers have a maximum of 15 minutes |
| Redrive policy | Must define the DLQ and maximum receive count |

## Producer Readiness

Producers must publish valid messages reliably and handle failures between the business transaction and message publication.

### Message Publishing

- [ ] Producers use explicit queue configuration.
- [ ] Message serialization is deterministic and validated.
- [ ] Event IDs are generated at the application level.
- [ ] Event schemas include a version.
- [ ] Message attributes are used consistently.
- [ ] Payload size is validated before publication.
- [ ] Sensitive data is minimized.
- [ ] Producer failures are logged and measured.
- [ ] AWS SDK retry behavior is configured appropriately.
- [ ] Partial failures from batch publishing are handled.

### Transactional Reliability

A common failure occurs when a producer commits a database transaction but fails to publish the corresponding SQS message.

For example:

1. An order is inserted into PostgreSQL.
2. The transaction commits successfully.
3. The application attempts to publish an SQS message.
4. The AWS request fails.
5. The order exists, but downstream processing never starts.

The transactional outbox pattern addresses this consistency problem.

- [ ] Business data and outbox events are committed in the same database transaction.
- [ ] A separate publisher processes pending outbox records.
- [ ] Published records are marked as completed.
- [ ] Publisher retries are safe.
- [ ] Consumers handle duplicate events.
- [ ] Outbox backlog and publishing failures are monitored.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant P as Outbox Publisher
    participant Q as SQS

    API->>DB: Begin transaction
    API->>DB: Insert business record
    API->>DB: Insert outbox event
    API->>DB: Commit transaction

    P->>DB: Fetch pending events
    P->>Q: Publish event
    Q-->>P: Publish confirmation
    P->>DB: Mark event published
```

The publisher may publish an event more than once if it crashes after publication but before updating the outbox record. Consumer idempotency is therefore still required.

## Consumer Readiness

Consumers are responsible for converting messages into durable business outcomes.

### Processing Lifecycle

- [ ] Messages are received using a controlled polling strategy.
- [ ] Processing is bounded by configured concurrency.
- [ ] Business processing is idempotent.
- [ ] Database transactions complete before message deletion.
- [ ] Messages are deleted only after durable processing succeeds.
- [ ] Failed messages are not acknowledged accidentally.
- [ ] Receipt handles from the latest receive operation are used.
- [ ] Visibility timeout is extended when long-running processing requires it.
- [ ] Consumers handle graceful shutdown.
- [ ] Consumer failures are observable.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: Processing succeeds and DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> DLQ: Redrive threshold reached
    Deleted --> [*]
    DLQ --> Available: Controlled redrive
```

### Idempotency

SQS Standard queues can deliver duplicates. FIFO deduplication does not eliminate the need for application-level idempotency.

- [ ] Every business event has a stable application-generated event ID.
- [ ] Processed event IDs are stored durably where required.
- [ ] A database uniqueness constraint prevents concurrent duplicate processing.
- [ ] Idempotency records and business updates are committed atomically.
- [ ] External APIs use provider-supported idempotency keys where available.
- [ ] Ambiguous external operation outcomes have a reconciliation strategy.
- [ ] Idempotency retention covers the expected retry and replay horizon.
- [ ] DLQ replay does not bypass idempotency checks.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A uniqueness constraint is important because application-level checks alone can race under concurrent processing.

### Consumer Concurrency and Backpressure

- [ ] Worker concurrency is explicitly bounded.
- [ ] Database connection pool capacity is considered.
- [ ] Downstream API rate limits are respected.
- [ ] Queue scaling does not overwhelm dependent services.
- [ ] Processing duration is measured.
- [ ] Long-running tasks use visibility extensions where appropriate.
- [ ] Worker shutdown does not abandon messages without a recovery strategy.

For Kubernetes-based consumers, configure resource requests and limits, health checks, graceful termination, and autoscaling policies.

Scaling should consider both queue backlog and downstream capacity. Increasing consumer count without controlling database connections can make an existing bottleneck worse.

## Visibility Timeout and Retry Readiness

Visibility timeout determines how long a received message remains unavailable to other consumers.

- [ ] Visibility timeout is based on measured processing duration.
- [ ] The maximum expected processing time is documented.
- [ ] Long-running jobs periodically extend visibility when necessary.
- [ ] Visibility extension failures are handled.
- [ ] The 12-hour maximum visibility period is understood.
- [ ] Receipt handles are treated as receive-specific values.
- [ ] Retry behavior is tested under worker crashes.
- [ ] Application-level retries use bounded attempts and backoff where appropriate.
- [ ] Permanent errors are not retried indefinitely.

The maximum visibility period is measured from the original receive operation. Repeated extensions do not reset the overall 12-hour limit.

### Retry Classification

| Failure Type | Example | Recommended Handling |
|---|---|---|
| Transient | Temporary database outage | Retry with bounded backoff |
| Rate limited | HTTP 429 from dependency | Respect retry guidance and apply backoff |
| Network failure | Connection timeout | Retry safely |
| Permanent validation failure | Invalid event schema | Quarantine or route for investigation |
| Business rejection | Unsupported operation | Apply explicit business failure handling |
| Poison message | Repeated deterministic processing failure | Allow controlled DLQ movement |

Do not use long `sleep()` calls inside workers as the primary retry strategy. They consume worker capacity and reduce throughput.

## Dead Letter Queue Readiness

A DLQ isolates messages that repeatedly fail processing or delivery.

- [ ] Every queue requiring failure isolation has an appropriate DLQ.
- [ ] Standard queues use Standard DLQs.
- [ ] FIFO queues use FIFO DLQs.
- [ ] `maxReceiveCount` is based on expected failure behavior.
- [ ] DLQ retention is configured.
- [ ] DLQ message count is monitored.
- [ ] DLQ message age is monitored.
- [ ] Failure investigation procedures are documented.
- [ ] Redrive permissions are restricted.
- [ ] Replay procedures are tested.
- [ ] Replayed events remain protected by idempotency.

### DLQ Retention Considerations

| Queue Type | Retention Behavior After Moving to DLQ |
|---|---|
| Standard | Original enqueue timestamp is retained |
| FIFO | Enqueue timestamp resets when the message moves to the DLQ |

The maximum SQS message retention period is 14 days.

For Standard queues, the original enqueue timestamp continues to determine expiration after movement to the DLQ. Configure DLQ retention longer than source queue retention where possible.

### Recovery Workflow

```mermaid
flowchart TD
    A[Message Moves to DLQ] --> B[DLQ Alarm]
    B --> C[Inspect Failed Messages]
    C --> D[Classify Root Cause]
    D --> E[Fix Application or Dependency]
    E --> F[Validate Correction]
    F --> G[Controlled Redrive]
    G --> H[Monitor Source Queue]
    H --> I{Processing Successful?}
    I -->|Yes| J[Close Incident]
    I -->|No| C
```

Never redrive messages blindly. A replay can repeat external side effects unless the consumer is idempotent.

## Message Contract and Payload Readiness

- [ ] Message envelopes have a documented structure.
- [ ] Event types are explicit.
- [ ] Schema versions are included.
- [ ] Required fields are validated.
- [ ] Optional fields have documented semantics.
- [ ] Consumers tolerate compatible schema evolution.
- [ ] Large payloads use an S3 reference pattern where appropriate.
- [ ] S3 object permissions and retention support message replay.
- [ ] Message attributes have documented names and types.
- [ ] Sensitive data is excluded or minimized.

Example event envelope:

```json
{
  "event_id": "evt-123456",
  "event_type": "order.created",
  "schema_version": "1.0",
  "occurred_at": "2026-11-27T10:30:00Z",
  "producer": "order-service",
  "correlation_id": "req-456",
  "data": {
    "order_id": "ord-789",
    "customer_id": "cust-123",
    "total_amount": 1499.00,
    "currency": "INR"
  }
}
```

SQS supports messages up to 1 MiB. For larger payloads, store the content in S3 and publish a reference containing the bucket, object key, version, and relevant integrity metadata.

## Security Readiness

### IAM and Queue Policies

- [ ] Producer and consumer roles are separate.
- [ ] Producer permissions are limited to required queues.
- [ ] Consumer permissions are limited to required operations.
- [ ] Queue resource policies restrict unintended access.
- [ ] Cross-account access is explicitly reviewed.
- [ ] SNS-to-SQS policies restrict access using the expected source ARN.
- [ ] Infrastructure deployment roles are separate from application roles.
- [ ] DLQ inspection and redrive permissions are restricted.
- [ ] Public or unintended access is denied.

Typical consumer permissions:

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

### Encryption and Data Protection

- [ ] Encryption at rest is enabled.
- [ ] KMS permissions are configured when customer-managed keys are used.
- [ ] TLS is used for service communication.
- [ ] Queue policies enforce secure transport where appropriate.
- [ ] Sensitive payload fields are minimized.
- [ ] Logs do not expose secrets or unnecessary personal data.
- [ ] KMS key rotation and recovery procedures are documented.
- [ ] Key retirement does not prevent access to messages that still require decryption.

### Operational Security

- [ ] CloudTrail provides the required audit coverage.
- [ ] Infrastructure changes are reviewed.
- [ ] CloudWatch logs and dashboards have controlled access.
- [ ] Terraform state is encrypted and access-restricted.
- [ ] CI/CD uses short-lived credentials where possible.
- [ ] GitHub Actions uses OIDC federation instead of long-lived AWS access keys where supported.

## Monitoring and Alerting Readiness

Queue-level metrics must be combined with application-level telemetry.

### CloudWatch Metrics

- [ ] `ApproximateNumberOfMessagesVisible` is monitored.
- [ ] `ApproximateNumberOfMessagesNotVisible` is monitored.
- [ ] `ApproximateNumberOfMessagesDelayed` is monitored where delays are used.
- [ ] `ApproximateAgeOfOldestMessage` is monitored.
- [ ] `NumberOfMessagesSent` is monitored.
- [ ] `NumberOfMessagesReceived` is monitored.
- [ ] `NumberOfMessagesDeleted` is monitored.
- [ ] `NumberOfEmptyReceives` is reviewed for polling efficiency.
- [ ] DLQ metrics are monitored independently.

### Application Metrics

- [ ] Successful processing count is measured.
- [ ] Failed processing count is measured.
- [ ] Duplicate event count is measured.
- [ ] Processing duration is measured.
- [ ] Retry count is measured.
- [ ] Active consumer count is measured.
- [ ] Downstream dependency failures are measured.
- [ ] Database latency and connection pool utilization are monitored.

### Alerting

| Alert | Trigger | Response |
|---|---|---|
| Queue backlog | Sustained backlog above workload threshold | Investigate consumer capacity |
| Message age | Age exceeds business latency objective | Investigate processing delay |
| DLQ accumulation | Unexpected visible DLQ messages | Investigate failed events |
| In-flight saturation | In-flight count approaches operational capacity | Inspect consumer behavior |
| Consumer failures | Application failure rate exceeds threshold | Inspect logs and dependencies |
| Outbox backlog | Pending events exceed expected publishing delay | Investigate publisher health |

- [ ] Alarm thresholds are workload-specific.
- [ ] Transient metric fluctuations do not create excessive alerts.
- [ ] Critical DLQ alerts have appropriate evaluation periods.
- [ ] Alarm notifications reach the responsible team.
- [ ] Every critical alarm has an investigation runbook.
- [ ] Alert routing and escalation are tested.

## Infrastructure as Code Readiness

- [ ] Queue and DLQ resources are managed through Terraform or AWS CDK.
- [ ] Queue policies are version-controlled.
- [ ] Encryption configuration is managed through IaC.
- [ ] Redrive configuration is managed through IaC.
- [ ] CloudWatch alarms are provisioned through IaC.
- [ ] Environment-specific configuration is explicit.
- [ ] Provider and module versions are controlled.
- [ ] Terraform state is stored remotely and protected.
- [ ] Infrastructure plans are reviewed before production changes.
- [ ] Destructive changes require approval.
- [ ] Configuration drift is reviewed periodically.
- [ ] One IaC system owns each resource.

### CI/CD Validation

A production infrastructure pipeline should include:

| Stage | Validation |
|---|---|
| Formatting | Terraform formatting checks |
| Static validation | Terraform validation and linting |
| Security | IAM, encryption, and policy scanning |
| Planning | Review infrastructure changes |
| Approval | Require production approval |
| Deployment | Apply approved infrastructure |
| Verification | Confirm queue attributes, policies, and alarms |
| Monitoring | Verify application connectivity and operational metrics |

Example validation commands:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

A successful infrastructure deployment is not sufficient by itself. Verify that application roles can access the intended queues and that unauthorized principals are denied.

## Performance and Scalability Readiness

- [ ] Expected message arrival rate is documented.
- [ ] Consumer processing throughput is measured.
- [ ] Burst traffic behavior is tested.
- [ ] Worker concurrency is bounded.
- [ ] Batch sizes are tuned.
- [ ] Long polling is configured where appropriate.
- [ ] Downstream dependencies have capacity limits.
- [ ] Autoscaling considers queue backlog and processing capacity.
- [ ] Database connection limits are respected.
- [ ] Retry storms are prevented.
- [ ] Queue age remains within the business latency objective.

### Capacity Planning

Estimate the aggregate processing capacity of the consumer fleet.

For example:

```text
Consumer instances:          10
Workers per instance:         5
Average processing time:    0.5 seconds

Total concurrent workers:    50
Approximate capacity:       100 messages/second
```

This estimate assumes independent processing and consistent processing time. Actual throughput depends on database latency, downstream limits, message size, network conditions, and worker utilization.

Monitor the difference between arrival rate and processing rate. A queue can absorb temporary spikes, but sustained under-capacity causes backlog growth.

## Testing Readiness

Production readiness requires tests for both normal processing and failure scenarios.

### Functional Tests

- [ ] Valid messages are processed successfully.
- [ ] Invalid message schemas are rejected safely.
- [ ] Message attributes are interpreted correctly.
- [ ] Message deletion occurs only after successful processing.
- [ ] Business transactions produce the expected result.
- [ ] Producer and consumer contracts are tested.

### Reliability Tests

- [ ] Duplicate messages do not duplicate business effects.
- [ ] Concurrent duplicate processing is safe.
- [ ] Consumer crashes result in safe redelivery.
- [ ] Visibility timeout expiration is handled.
- [ ] Database failures do not cause premature acknowledgement.
- [ ] Downstream API failures are classified correctly.
- [ ] Poison messages reach the DLQ.
- [ ] DLQ redrive is tested.
- [ ] Partial batch failures are handled correctly.
- [ ] Outbox publisher retries are safe.

### Performance Tests

- [ ] Expected production message rates are tested.
- [ ] Burst traffic is tested.
- [ ] Consumer scaling behavior is validated.
- [ ] Database saturation is tested.
- [ ] Long polling and batch sizes are measured.
- [ ] Queue backlog recovery time is measured.
- [ ] Visibility timeout behavior is tested under load.

### Failure Injection

Simulate failures that are likely to occur in production:

- Terminate a consumer during processing.
- Temporarily disable database connectivity.
- Introduce downstream API timeouts.
- Publish malformed messages.
- Force a visibility timeout to expire.
- Increase producer traffic beyond normal capacity.
- Revoke a consumer permission.
- Interrupt the outbox publisher after message publication.

The goal is to verify that failures produce controlled retries, safe redelivery, useful telemetry, and recoverable operational states.

## Operational Readiness

### Deployment

- [ ] Queue changes are reviewed before deployment.
- [ ] Consumer deployment is backward-compatible with existing messages.
- [ ] Schema changes follow compatibility rules.
- [ ] Deployment rollback procedures are documented.
- [ ] Queue configuration changes are coordinated with consumers.
- [ ] Application startup validates required configuration.
- [ ] Graceful shutdown is tested.
- [ ] Post-deployment queue health is verified.

### Incident Management

- [ ] Queue backlog runbook exists.
- [ ] DLQ investigation runbook exists.
- [ ] Consumer outage runbook exists.
- [ ] Database dependency failure runbook exists.
- [ ] Redrive and replay procedures are documented.
- [ ] On-call ownership is defined.
- [ ] Incident escalation paths are documented.
- [ ] Recovery actions are auditable.

### Disaster Recovery

- [ ] RTO and RPO are documented.
- [ ] Regional failure assumptions are explicit.
- [ ] Queue reconstruction procedures are tested.
- [ ] Producer and consumer failover behavior is documented.
- [ ] Required IAM and KMS resources can be recreated.
- [ ] Message archival and replay strategy is defined.
- [ ] Replayed events are protected by idempotency.
- [ ] Recovery dependencies are documented.

SQS queues are regional resources. Cross-Region replication must be designed explicitly when required; it should not be assumed to happen automatically.

## Cost Readiness

- [ ] Long polling reduces unnecessary empty receives.
- [ ] Batch operations are used where appropriate.
- [ ] Consumer polling frequency is reviewed.
- [ ] Worker concurrency is not unnecessarily high.
- [ ] Message payloads are appropriately sized.
- [ ] CloudWatch custom metrics have controlled cardinality.
- [ ] Log retention is configured.
- [ ] Monitoring and alarm costs are reviewed.
- [ ] DLQ retention is appropriate for recovery requirements.
- [ ] Associated KMS, Lambda, ECS, EKS, and S3 costs are considered.

Batch operations support up to 10 entries per request. They reduce API request overhead, but each entry must still be checked because batch operations are not atomic.

## Go-Live Review

Use this final review before enabling production traffic.

| Area | Go-Live Requirement | Status |
|---|---|---|
| Queue design | Queue type and workload requirements approved | Pending |
| Producer | Publishing reliability and event contracts validated | Pending |
| Consumer | Idempotency and acknowledgement behavior validated | Pending |
| Visibility timeout | Processing duration and timeout configuration reviewed | Pending |
| Retry strategy | Transient and permanent failure handling tested | Pending |
| DLQ | DLQ configured, monitored, and recoverable | Pending |
| Security | IAM, resource policies, encryption, and TLS reviewed | Pending |
| Monitoring | Dashboards, alarms, and application metrics operational | Pending |
| IaC | Infrastructure version-controlled and reviewed | Pending |
| Scalability | Throughput and backpressure tested | Pending |
| Testing | Functional, failure, and load tests completed | Pending |
| Operations | Runbooks and on-call ownership established | Pending |
| Disaster recovery | Recovery requirements and procedures documented | Pending |
| Cost | Expected service and monitoring costs reviewed | Pending |

A production launch should not proceed with unresolved critical issues involving message loss, duplicate business effects, unauthorized access, uncontrolled retries, or unrecoverable failure handling.

## Key Takeaways

- Production SQS reliability depends on the complete producer, queue, consumer, database, and recovery workflow—not queue configuration alone.
- Durable idempotency, correct acknowledgement ordering, visibility timeout management, and controlled retries are essential for safe message processing.
- DLQs must be monitored, investigated, and recovered through tested procedures rather than treated as permanent message storage.
- Security, observability, scalability, and infrastructure changes must be validated before production deployment.
- Go-live approval should require tested failure recovery, documented operational ownership, and measurable performance against business requirements.