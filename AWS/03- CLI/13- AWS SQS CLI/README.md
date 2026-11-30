# README

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service used to decouple distributed application components. It enables backend services to exchange messages asynchronously without requiring the producer and consumer to be available at the same time.

This directory documents the AWS CLI workflows for managing SQS queues and integrating them into backend systems. It covers queue configuration, message operations, access control, reliability, monitoring, and operational troubleshooting.

SQS is commonly used in architectures involving:

- Python, Django, and FastAPI applications.
- Microservices communicating asynchronously.
- Background workers and scheduled processing.
- Event-driven applications.
- Distributed task processing.
- Integration pipelines connecting AWS services.
- Workloads that need buffering, retry handling, and failure isolation.


## Directory Structure

The documentation in this directory is organized around AWS CLI configuration and SQS operational workflows.

| File | Topic | Description |
|---|---|---|
| [01- AWS CLI and Boto3 Configuration.md](./01-%20AWS%20CLI%20and%20Boto3%20Configuration.md) | CLI and Boto3 Setup | Configure AWS CLI profiles, credentials, regions, Boto3 clients, credential provider chain, retry settings, and LocalStack integration for SQS. |
| [02- Queue Creation and Management Commands.md](./02-%20Queue%20Creation%20and%20Management%20Commands.md) | Queue Management | Create, list, describe, configure, and delete SQS queues using CLI and Boto3. |
| [03- Message Send and Receive Commands.md](./03-%20Message%20Send%20and%20Receive%20Commands.md) | Message Operations | Send, receive, batch-send, and batch-receive SQS messages with attributes and structured payloads. |
| [04- Message Deletion and Visibility Commands.md](./04-%20Message%20Deletion%20and%20Visibility%20Commands.md) | Message Deletion and Visibility | Delete messages after processing, change visibility timeout, and manage in-flight message lifecycle. |
| [05- Queue Attributes and Redrive Commands.md](./05-%20Queue%20Attributes%20and%20Redrive%20Commands.md) | Queue Attributes and Redrive | Configure queue attributes, retention periods, delivery delays, and redrive policies. |
| [06- Dead Letter Queue Commands.md](./06-%20Dead%20Letter%20Queue%20Commands.md) | Dead-Letter Queues | Create and configure dead-letter queues, set redrive policies, monitor DLQ depth, and redrive failed messages. |
| [07- Queue Security and Encryption Commands.md](./07-%20Queue%20Security%20and%20Encryption%20Commands.md) | Security and Encryption | Server-side encryption, KMS key policies, queue resource policies, VPC endpoints, and CloudTrail auditing. |
| [08- CloudWatch Monitoring Commands.md](./08-%20CloudWatch%20Monitoring%20Commands.md) | CloudWatch Monitoring | SQS CloudWatch metrics, alarms, dashboards, DLQ depth monitoring, and queue observability. |


## Amazon SQS Architecture

An SQS-based system separates message production from message processing.

```mermaid
flowchart LR
    API["REST API / Backend Service"] --> P["Message Producer"]
    P --> Q["Amazon SQS Queue"]
    Q --> W["Consumer / Worker"]
    W --> DB[("PostgreSQL")]
    W --> EXT["External Services"]
    Q -. Failed messages .-> DLQ["Dead-Letter Queue"]
    DLQ --> R["Redrive / Investigation"]
```

### Core components

| Component | Responsibility |
|---|---|
| Producer | Creates and publishes messages to a queue. |
| Queue | Stores messages until consumers retrieve and process them. |
| Consumer | Receives messages and executes business logic. |
| Visibility timeout | Temporarily hides a received message from other consumers. |
| Dead-letter queue | Stores messages that repeatedly fail processing. |
| Redrive policy | Determines when messages move to a dead-letter queue. |
| Long polling | Reduces empty responses by waiting for messages to arrive. |
| IAM policy | Controls which identities and services can access queues. |

## SQS Queue Types

SQS provides Standard and FIFO queues. Select the queue type according to ordering, throughput, and duplicate-processing requirements.

| Feature | Standard Queue | FIFO Queue |
|---|---|---|
| Message ordering | Best-effort ordering | Preserves order within a message group |
| Delivery | At least once | At least once, with FIFO-specific deduplication behavior |
| Duplicate delivery | Possible | Possible in some processing scenarios |
| Throughput | High, automatically scaled | Depends on FIFO throughput configuration |
| Message groups | Not supported | Supported |
| Deduplication | Application-managed | Deduplication ID or content-based deduplication |
| Typical use | Independent background tasks | Ordered business workflows |

### Standard queue use cases

Use Standard queues when:

- Messages can be processed independently.
- Strict ordering is unnecessary.
- High throughput is important.
- Consumers can safely handle duplicate delivery.

Examples include image processing, email delivery, report generation, and independent data synchronization jobs.

### FIFO queue use cases

Use FIFO queues when:

- Operations for a business entity must be processed in order.
- Concurrent processing must be controlled by message group.
- Duplicate publication should be reduced through FIFO deduplication.

Examples include order state transitions, account operations, and inventory workflows.

FIFO deduplication does not replace application-level idempotency.


## Documentation Guide

### AWS CLI and Boto3 Configuration

Covers the configuration required to interact with SQS from local development environments and backend applications.

Topics include:

- AWS CLI installation and configuration.
- AWS profiles and named credentials.
- IAM Identity Center and role-based authentication.
- AWS Region configuration.
- Boto3 client and resource initialization.
- Credential provider chain.
- Connection timeouts and retry configuration.
- LocalStack integration.
- FastAPI and Django integration.

Start here when setting up an environment for SQS development or automation.

### Queue Management

Covers queue creation, inspection, configuration, and deletion.

Common operations include:

```bash
aws sqs create-queue \
    --queue-name orders-queue \
    --region ap-south-1

aws sqs list-queues \
    --region ap-south-1

aws sqs get-queue-url \
    --queue-name orders-queue \
    --region ap-south-1

aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

Queue management is generally performed during infrastructure provisioning or controlled operational changes. Prefer Terraform or another infrastructure-as-code tool for repeatable production environments.

### Message Operations

Covers publishing, receiving, inspecting, and deleting messages.

Typical producer and consumer lifecycle:

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS
    participant C as Consumer
    P->>Q: SendMessage
    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    C->>C: Validate and process
    C->>Q: DeleteMessage
```

Important operations include:

- `send-message`
- `send-message-batch`
- `receive-message`
- `delete-message`
- `delete-message-batch`
- `change-message-visibility`

A message should be deleted only after its business processing has completed successfully.

### Long Polling and Visibility Timeout

Covers the controls that influence consumer efficiency and message delivery behavior.

| Configuration | Purpose |
|---|---|
| `WaitTimeSeconds` | Controls how long a receive request waits for messages. |
| `VisibilityTimeout` | Controls how long a received message remains invisible to other consumers. |
| `ReceiveMessageWaitTimeSeconds` | Configures queue-level long polling. |
| `ApproximateReceiveCount` | Helps identify repeatedly received messages. |

Long polling reduces unnecessary empty receive requests. Visibility timeout should be aligned with expected processing duration, with extensions for workloads that may take longer.

### Dead-Letter Queues

Covers failure isolation and poison-message handling.

A dead-letter queue receives messages that exceed the source queue's configured maximum receive count.

```mermaid
flowchart TD
    A["Source Queue"] --> B["Consumer"]
    B --> C{"Processing successful?"}
    C -->|Yes| D["Delete Message"]
    C -->|No| E["Message becomes visible again"]
    E --> F{"Receive count exceeds limit?"}
    F -->|No| B
    F -->|Yes| G["Dead-Letter Queue"]
    G --> H["Inspect and Redrive"]
```

Operational considerations:

- Configure a suitable maximum receive count.
- Set a retention period appropriate for investigation and recovery.
- Monitor dead-letter queue depth.
- Identify the root cause before redriving messages.
- Ensure redrive operations cannot create uncontrolled retry loops.

### FIFO Queues

Covers ordered message processing and deduplication.

Important concepts include:

- FIFO queue naming.
- Message group IDs.
- Message deduplication IDs.
- Content-based deduplication.
- Ordering within a message group.
- Throughput configuration.

Message groups should represent the smallest business entity that requires ordered processing. Using one group ID for every message can unnecessarily serialize the entire workload.

### Queue Attributes and Configuration

Covers queue-level settings that affect reliability, throughput, and cost.

Important attributes include:

| Attribute | Purpose |
|---|---|
| `VisibilityTimeout` | Message invisibility duration after receipt. |
| `MessageRetentionPeriod` | Maximum time messages remain in the queue. |
| `MaximumMessageSize` | Maximum accepted message size. |
| `DelaySeconds` | Queue-level delivery delay. |
| `ReceiveMessageWaitTimeSeconds` | Default long-polling duration. |
| `RedrivePolicy` | Dead-letter queue configuration. |
| `RedriveAllowPolicy` | Controls which source queues may use a DLQ. |
| `KmsMasterKeyId` | Configures customer-managed KMS encryption. |

Queue attributes should be reviewed as part of infrastructure changes rather than modified casually in production.

### IAM and Access Policies

Covers identity-based and resource-based permissions.

Typical access patterns include:

- Producer identities with `sqs:SendMessage`.
- Consumer identities with receive and delete permissions.
- Administrative identities with queue configuration permissions.
- SNS-to-SQS integrations using queue resource policies.
- Cross-account queue access.

Apply least privilege and avoid granting `sqs:*` to application workloads.

### Encryption and Security

Covers the security controls used to protect queue messages and restrict access.

Topics include:

- TLS for requests.
- Server-side encryption with SQS-managed keys.
- Server-side encryption with AWS KMS.
- KMS key policies and permissions.
- Queue resource policies.
- VPC endpoints and endpoint policies.
- Sensitive data handling.
- CloudTrail auditing.

Do not place credentials, access tokens, or unnecessary personal data directly in messages. Prefer references to protected objects when payloads are large or sensitive.

### CloudWatch Monitoring

Covers queue observability and operational alerting.

Important metrics include:

| Metric | Operational meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be received. |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight. |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting for their delivery delay. |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message. |
| `NumberOfMessagesSent` | Messages sent to the queue. |
| `NumberOfMessagesReceived` | Messages received by consumers. |
| `NumberOfMessagesDeleted` | Messages successfully deleted. |

Use queue metrics together with application-level metrics such as processing duration, failure rate, retry count, and idempotency conflicts.

## Recommended Learning and Implementation Order

Follow this order when working through the SQS documentation:

1. Configure AWS CLI, credentials, Region, and Boto3.
2. Create and inspect Standard queues.
3. Publish and receive messages.
4. Implement message deletion and failure handling.
5. Configure long polling and visibility timeout.
6. Create a dead-letter queue and test redrive.
7. Implement FIFO queues and message groups.
8. Configure queue attributes and access policies.
9. Apply encryption and security controls.
10. Configure CloudWatch metrics and alarms.

This sequence moves from basic queue operations to production-oriented reliability and security.

## Backend Engineering Integration

SQS is commonly integrated with Python backend services and worker processes.

### Typical architecture

```mermaid
flowchart LR
    CLIENT["Client"] --> API["FastAPI / Django API"]
    API --> DB[("PostgreSQL")]
    API --> OUTBOX["Transactional Outbox"]
    OUTBOX --> PUB["Outbox Publisher"]
    PUB --> SQS["Amazon SQS"]
    SQS --> WORKER["Python Worker"]
    WORKER --> DB
    WORKER --> REDIS["Redis"]
    WORKER --> EXT["External API"]
```

### Producer responsibilities

A producer should:

- Validate the message before publishing.
- Include a stable business event ID.
- Include a schema or event version.
- Set message attributes where useful.
- Handle transient AWS errors with bounded retries.
- Avoid publishing sensitive data unnecessarily.

For database-backed business operations, consider the transactional outbox pattern. It prevents a successful database transaction from being disconnected from a failed message publication.

### Consumer responsibilities

A consumer should:

- Validate message structure and schema version.
- Process messages idempotently.
- Use bounded processing time.
- Extend visibility timeout when required.
- Delete messages only after successful processing.
- Allow failures to trigger retries.
- Send permanently failing messages through the DLQ workflow.

### Idempotency

SQS Standard queues provide at-least-once delivery. A message may be delivered more than once, so consumers must not assume that receiving a message means it is unique.

A common approach is to store processed event IDs in PostgreSQL with a unique constraint.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The idempotency record and business database changes should be committed in the same transaction. This prevents a crash from leaving business changes committed without the corresponding idempotency record.

## Production Engineering Considerations

### Reliability

- Design consumers for at-least-once delivery.
- Make business operations idempotent.
- Configure visibility timeout according to processing duration.
- Use DLQs to isolate repeatedly failing messages.
- Apply bounded retries with backoff in application code.
- Avoid deleting messages before durable processing completes.

### Scalability

- Scale consumers according to queue backlog and processing latency.
- Use multiple workers for independent messages.
- Use FIFO message groups to control ordering and concurrency.
- Tune batch receive and delete operations where appropriate.
- Avoid excessive polling when long polling can reduce empty requests.

### Security

- Use IAM roles instead of long-lived access keys in AWS workloads.
- Restrict producer and consumer permissions.
- Encrypt messages at rest where required.
- Enforce TLS for API communication.
- Protect queue policies against unintended public or cross-account access.
- Avoid logging complete message payloads when they may contain sensitive data.

### High Availability and Disaster Recovery

SQS is a regional managed service. Production systems should consider:

- Regional dependency and failure boundaries.
- Infrastructure-as-code definitions for queues and policies.
- Cross-Region recovery requirements.
- Message retention and replay strategies.
- DLQ retention and operational ownership.
- Recovery procedures for dependent databases and external services.

SQS does not automatically replicate queue messages across Regions. Cross-Region recovery requires an explicitly designed replication or replay mechanism.

### Monitoring and Alerting

At minimum, monitor:

- Queue backlog.
- Age of oldest message.
- Messages in flight.
- DLQ message count.
- Consumer processing failures.
- Processing latency.
- Producer publication failures.
- Consumer throughput.

An increasing queue depth is not necessarily a failure by itself. Correlate it with arrival rate, processing rate, and oldest-message age to determine whether consumers are falling behind.

### Cost Management

SQS pricing is influenced by request volume, payload size, and applicable features.

Reduce unnecessary costs by:

- Enabling long polling.
- Using batch operations where appropriate.
- Avoiding excessive empty receive requests.
- Choosing suitable retention periods.
- Avoiding unnecessary message publication.
- Monitoring KMS request costs when using customer-managed keys.

Batch operations reduce API request overhead but require handling partial failures. A successful batch API response does not guarantee that every individual entry succeeded.

## Common Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Assuming messages are delivered exactly once | Duplicate business operations | Implement durable idempotency. |
| Deleting before processing completes | Permanent message loss | Delete only after successful durable processing. |
| Setting visibility timeout too low | Concurrent duplicate processing | Align timeout with processing duration. |
| Setting visibility timeout excessively high | Slow recovery after consumer failure | Use an appropriate timeout and extend it when necessary. |
| Ignoring DLQ messages | Persistent business failures remain unresolved | Monitor DLQs and investigate failure causes. |
| Using short polling unnecessarily | More empty requests and overhead | Enable long polling. |
| Using one FIFO message group for all workloads | Reduced concurrency | Partition by business entity. |
| Using broad IAM permissions | Increased security exposure | Apply least privilege. |
| Assuming queue depth represents total workload | Misleading operational decisions | Monitor visible, in-flight, delayed, and age metrics together. |
| Treating FIFO deduplication as application idempotency | Duplicate side effects remain possible | Enforce business-level idempotency. |

## Operational Checklist

Before deploying an SQS-based workload, verify:

- [ ] Queue type matches ordering and throughput requirements.
- [ ] Queue attributes are configured intentionally.
- [ ] Producer and consumer IAM policies follow least privilege.
- [ ] Encryption and transport security requirements are satisfied.
- [ ] Long polling is configured where appropriate.
- [ ] Visibility timeout matches consumer processing behavior.
- [ ] Consumers implement durable idempotency.
- [ ] Messages are deleted only after successful processing.
- [ ] DLQ and redrive policies are configured.
- [ ] DLQ depth and oldest-message age are monitored.
- [ ] Application logs include event IDs and correlation IDs.
- [ ] Queue infrastructure is managed through IaC.
- [ ] Recovery and replay procedures are documented.
- [ ] Queue backlog and processing latency have appropriate alarms.

## Key Takeaways

- Amazon SQS decouples backend services through asynchronous message delivery and independent producer-consumer lifecycles.
- Standard queues provide high-throughput delivery, while FIFO queues provide ordering within message groups and FIFO-specific deduplication.
- At-least-once delivery requires consumers to implement durable, business-level idempotency.
- Visibility timeout, long polling, DLQs, and CloudWatch metrics are essential controls for reliable queue operations.
- Production SQS deployments should use least-privilege IAM, encryption, infrastructure as code, and explicit recovery procedures.