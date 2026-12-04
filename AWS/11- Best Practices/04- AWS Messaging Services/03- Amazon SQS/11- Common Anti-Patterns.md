# 11- Common Anti-Patterns

## Overview

Amazon Simple Queue Service (SQS) provides managed message queuing for asynchronous communication between distributed components. However, using SQS does not automatically produce a reliable, scalable, or loosely coupled architecture.

Many production issues arise from incorrect assumptions about message delivery, acknowledgement, retries, ordering, visibility timeouts, and consumer behavior.

An SQS anti-pattern is an implementation or operational practice that undermines the guarantees and capabilities of the service. These mistakes can cause duplicate business operations, message loss, growing backlogs, unnecessary costs, security vulnerabilities, and difficult incident recovery.

This document covers common SQS design and implementation mistakes, explains why they occur, and provides practical alternatives for production backend systems.

## Queue Design Anti-Patterns

### Using One Queue for Unrelated Workloads

A single queue is sometimes used to process unrelated workloads such as payments, email notifications, report generation, and document processing.

This creates resource contention between consumers with different processing characteristics.

For example:

- Payment processing may require low latency.
- Report generation may involve long-running database queries.
- Email delivery may depend on an external provider.
- Document processing may consume significant CPU and memory.

A slow document-processing workload can increase message age for payment-related messages if both workloads share the same queue and consumer capacity.

**Better approach:** Use separate queues for workloads that require independent scaling, retry policies, latency objectives, or failure isolation.

```mermaid
flowchart TD
    P[Producer Services] --> Q1[Payments Queue]
    P --> Q2[Notifications Queue]
    P --> Q3[Reports Queue]

    Q1 --> C1[Payment Consumers]
    Q2 --> C2[Notification Consumers]
    Q3 --> C3[Report Consumers]
```

Separate queues improve workload isolation but introduce additional infrastructure and operational overhead. Group workloads based on actual differences in processing requirements rather than creating a queue for every event type.

### Using a Shared Queue for Broadcast Processing

A shared SQS queue distributes messages among competing consumers. It does not broadcast every message to every consumer.

For example, if three services consume the same queue, one message is normally processed by one consumer rather than independently delivered to all three services.

This becomes a problem when multiple services must independently process the same event.

**Incorrect architecture:**

```text
Order Created
      |
      v
Shared SQS Queue
   /    |    \
  v     v     v
Email  Audit  Analytics
```

**Better approach:** Use Amazon SNS with separate SQS subscriptions when each consumer must receive an independent copy.

```text
                 Order Created
                       |
                       v
                  SNS Topic
                 /    |    \
                v     v     v
          Email SQS Audit SQS Analytics SQS
                |     |      |
                v     v      v
             Email  Audit  Analytics
```

Each queue provides independent buffering, retry behavior, and consumer scaling.

### Choosing FIFO Without a Real Ordering Requirement

FIFO queues provide ordering within message groups and deduplication within a bounded interval.

Using FIFO without a business requirement for ordering can introduce unnecessary design constraints.

Common problems include:

- Poor message group distribution.
- Reduced parallelism.
- Consumers blocked behind messages in the same group.
- Additional complexity around deduplication and ordering.

**Better approach:** Use Standard queues when high throughput and best-effort ordering are sufficient. Choose FIFO when the business operation requires ordered processing within a defined group.

Do not assume FIFO provides global ordering across all message groups.

### Using a Constant FIFO Message Group ID

A FIFO queue uses `MessageGroupId` to determine ordering boundaries.

If every message uses the same group ID, messages belong to one ordered processing group. This limits parallelism because messages in the same group are processed sequentially.

**Problematic implementation:**

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=message_body,
    MessageGroupId="orders",
)
```

If every order uses the same group ID, unrelated orders become unnecessarily serialized.

**Better approach:** Use a business key that represents the required ordering boundary.

```python
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=message_body,
    MessageGroupId=f"customer-{customer_id}",
)
```

This preserves ordering for messages belonging to the same customer while allowing different customers to be processed independently.

The correct key depends on the business invariant. Do not use high-cardinality or low-cardinality keys without evaluating ordering and throughput requirements.

## Message Delivery and Processing Anti-Patterns

### Assuming Exactly-Once Business Processing

SQS Standard queues provide at-least-once delivery. Duplicate messages can occur.

FIFO queues provide deduplication within a bounded five-minute deduplication interval, but this does not guarantee exactly-once execution of arbitrary business operations.

A consumer can successfully update a database and crash before deleting the message. SQS can deliver the message again.

**Problematic implementation:**

```python
def process_order(event):
    charge_customer(event["customer_id"], event["amount"])
    update_order_status(event["order_id"])
```

If the message is delivered again, the customer may be charged twice.

**Better approach:** Implement durable idempotency.

```python
def process_order(event):
    with database.transaction():
        inserted = database.execute(
            """
            INSERT INTO processed_events (event_id)
            VALUES (%s)
            ON CONFLICT DO NOTHING
            RETURNING event_id
            """,
            [event["event_id"]],
        )

        if not inserted:
            return

        update_order_status(event["order_id"])
```

The idempotency record and business update must participate in the same database transaction.

External side effects require additional protection, such as provider-supported idempotency keys and reconciliation workflows.

### Using SQS MessageId as the Business Idempotency Key

`MessageId` identifies an SQS message, not necessarily the underlying business event.

If a producer publishes the same business event more than once, SQS can assign different message IDs.

Using `MessageId` as the only deduplication key may therefore fail to prevent duplicate business operations.

**Better approach:** Generate a stable application-level event ID before publishing.

```json
{
  "event_id": "evt-123456",
  "event_type": "order.created",
  "schema_version": "1.0",
  "data": {
    "order_id": "ord-789"
  }
}
```

Use `event_id` consistently across retries, republishing, and recovery workflows.

### Deleting Messages Before Processing Completes

Deleting a message immediately after receiving it removes it from the queue before the business operation is durable.

If the consumer crashes after deletion, the message cannot be recovered through normal SQS redelivery.

**Problematic sequence:**

```text
Receive Message
      |
      v
Delete Message
      |
      v
Process Business Operation
      |
      v
Application Crashes
```

**Correct sequence:**

```text
Receive Message
      |
      v
Process Business Operation
      |
      v
Commit Durable Result
      |
      v
Delete Message
```

**Better approach:** Delete the message only after successful durable processing.

For database-backed consumers, commit the transaction before calling `DeleteMessage`. This can still result in duplicate delivery if deletion fails, so idempotency remains mandatory.

### Treating Visibility Timeout as a Lock

Visibility timeout temporarily hides a received message from other consumers. It does not provide a permanent ownership lock.

If processing takes longer than the visibility timeout, the message becomes visible again and another consumer may receive it.

This can cause concurrent processing of the same event.

**Better approach:**

- Estimate processing duration using real workload measurements.
- Set a suitable visibility timeout.
- Extend visibility for long-running jobs.
- Use heartbeat-based extension where appropriate.
- Implement durable idempotency.
- Handle visibility extension failures.

The maximum visibility period is 12 hours from the original receive operation. Repeated extensions do not reset this overall limit.

### Using ReceiptHandle as an Idempotency Key

A receipt handle is associated with a particular receive operation. It changes when a message is received again.

It is used for operations such as deleting a message or changing its visibility.

It is not a stable business identifier.

**Better approach:** Use an application-generated event ID for idempotency and the latest receipt handle for SQS acknowledgement operations.

## Retry and Failure Handling Anti-Patterns

### Retrying Every Failure Indefinitely

Not all failures are transient.

Examples:

| Failure | Retry Behavior |
|---|---|
| Temporary database outage | Retry |
| Network timeout | Retry safely |
| HTTP 429 | Respect rate limits and retry guidance |
| Invalid JSON | Usually permanent |
| Missing required field | Usually permanent |
| Unsupported event version | Requires compatibility handling |
| Business validation rejection | Depends on business semantics |

Retrying permanent failures wastes resources and delays other messages.

**Better approach:** Classify failures and use bounded retry strategies.

```python
class PermanentMessageError(Exception):
    pass


class TransientMessageError(Exception):
    pass


def process_message(event):
    try:
        validate_event(event)
        execute_business_operation(event)

    except PermanentMessageError:
        logger.exception("Permanent message failure")
        raise

    except TransientMessageError:
        logger.exception("Transient message failure")
        raise
```

The queue redrive policy should limit repeated receives. Application-level retries should use bounded attempts and appropriate backoff rather than unlimited immediate retries.

### Confusing SQS Redelivery with Application-Level Retry

SQS redelivery occurs when a received message is not deleted and its visibility timeout expires.

Application-level retry is a separate mechanism implemented by the consumer or another scheduling component.

Confusing the two can produce unpredictable retry behavior.

**Better approach:** Define retry ownership explicitly.

- SQS redelivery handles message reappearance after unsuccessful processing.
- The redrive policy moves messages to a DLQ after the configured receive threshold.
- Application retries handle specific transient operations when appropriate.
- Retry queues can implement staged delays for longer backoff periods.

Avoid combining multiple retry mechanisms without calculating their cumulative attempts and timing.

### Using Long Sleep Calls Inside Consumers

A consumer that sleeps for several minutes after a failure holds worker capacity without processing other messages.

For example:

```python
try:
    process_message(message)
except Exception:
    time.sleep(300)
```

This can reduce throughput and create unnecessary worker utilization.

**Better approach:**

- Allow SQS redelivery through visibility timeout.
- Use bounded application retries for short transient operations.
- Use separate retry queues for staged delays.
- Release worker capacity when a task cannot progress.

Standard queues support message timers and queue delays up to 15 minutes. FIFO queues do not support per-message timers. Longer scheduling requirements need another design.

### Setting `maxReceiveCount` Too High

A very high `maxReceiveCount` allows poison messages to consume resources repeatedly.

A permanently invalid message can be received and processed many times before reaching the DLQ.

**Better approach:** Set the threshold according to the expected transient failure behavior and business recovery requirements.

Monitor receive counts and DLQ activity. Do not choose the threshold arbitrarily.

### Treating the DLQ as Permanent Storage

A DLQ is a failure isolation mechanism, not an archival system.

Messages in a DLQ still have a retention period and can expire.

Leaving failed messages indefinitely without investigation creates operational risk.

**Better approach:**

- Monitor DLQ message count and age.
- Investigate failure categories.
- Preserve messages externally when long-term retention is required.
- Fix the underlying defect.
- Replay messages through a controlled process.
- Maintain idempotency and an audit trail.

### Blindly Redriving DLQ Messages

Moving all DLQ messages back to the source queue without understanding the failure can recreate the same incident.

A deterministic application bug or invalid event will likely fail again.

**Better approach:**

1. Inspect representative failed messages.
2. Identify the root cause.
3. Fix and test the consumer.
4. Validate replay safety.
5. Redrive a controlled subset.
6. Monitor processing and failure rates.
7. Continue recovery only when the results are acceptable.

Use managed SQS redrive operations where appropriate and restrict permissions to authorized operators.

## Consumer Implementation Anti-Patterns

### Unbounded Consumer Concurrency

Launching a large number of workers without considering downstream capacity can overload databases and APIs.

For example, increasing consumer concurrency from 20 to 500 may increase PostgreSQL connection demand beyond the available connection pool.

**Better approach:**

- Set explicit worker limits.
- Bound database connection pools.
- Respect downstream API rate limits.
- Use backpressure.
- Scale based on backlog and processing capacity.
- Monitor downstream latency and errors.

Queue depth alone is not a sufficient autoscaling signal.

### Receiving More Messages Than Can Be Processed

SQS allows a maximum of 10 messages per `ReceiveMessage` request.

Receiving a batch of 10 messages does not mean the consumer can process all 10 safely in parallel.

If messages remain in flight for too long, their visibility timeouts may expire before processing completes.

**Better approach:** Tune receive batch size, worker concurrency, and visibility timeout together.

For sequential processing, estimate the maximum batch duration. For concurrent processing, account for resource contention and downstream capacity.

### Ignoring Partial Batch Failures

SQS batch APIs are not atomic.

For example, `SendMessageBatch` and `DeleteMessageBatch` can return a mixture of successful and failed entries.

Assuming the entire batch succeeded can cause lost publication attempts or unnecessary duplicate processing.

**Better approach:** Inspect both `Successful` and `Failed` results.

```python
response = sqs.send_message_batch(
    QueueUrl=queue_url,
    Entries=entries,
)

failed_entries = response.get("Failed", [])

if failed_entries:
    logger.error(
        "Some messages failed to publish",
        extra={"failed_entries": failed_entries},
    )
```

Retry only failed entries and preserve stable application event IDs.

### Not Handling Graceful Shutdown

A consumer may be terminated during deployment, container replacement, autoscaling, or infrastructure maintenance.

Abrupt shutdown can interrupt processing and increase duplicate delivery.

**Better approach:**

- Stop polling when shutdown begins.
- Allow in-flight operations to finish within the termination grace period.
- Delete only successfully processed messages.
- Leave unfinished messages undeleted for redelivery.
- Ensure processing is idempotent.

For Docker and Kubernetes workloads, configure appropriate termination handling and graceful shutdown behavior.

### Treating a Successful Receive as Successful Processing

`NumberOfMessagesReceived` measures messages returned by receive operations. It does not indicate successful business processing.

A consumer can repeatedly receive messages, fail, and never delete them.

**Better approach:** Track application-level success and failure metrics separately.

Monitor:

- Processing successes.
- Processing failures.
- Duplicate events.
- Processing duration.
- Retry counts.
- DLQ accumulation.

## Message Design Anti-Patterns

### Publishing Oversized Messages

SQS supports messages up to 1 MiB.

Large payloads increase transfer overhead and can make processing, logging, and replay more expensive.

**Better approach:** Store large objects in Amazon S3 and publish a reference.

```json
{
  "event_id": "evt-123456",
  "event_type": "document.uploaded",
  "schema_version": "1.0",
  "data": {
    "bucket": "application-documents",
    "key": "documents/2026/11/document-123.pdf",
    "version_id": "3HL4kqtJlcpXroDTDmJ",
    "content_type": "application/pdf"
  }
}
```

The consumer should have narrowly scoped S3 permissions and handle missing objects, object expiration, and access failures.

### Embedding Temporary Presigned URLs Without Considering Retries

A presigned S3 URL expires. A message may remain in the queue or DLQ longer than the URL's validity.

The consumer may receive the message after the URL has expired.

**Better approach:** Prefer an S3 object reference accessed through the consumer's IAM role when the architecture allows it.

If presigned URLs are required, their expiration must be compatible with the message processing and recovery horizon.

### Publishing Unversioned Event Schemas

Consumers often remain deployed longer than producers.

Changing a payload without versioning can break older consumers that still process messages published before deployment.

**Better approach:**

- Include a schema version.
- Define required and optional fields.
- Preserve backward compatibility where possible.
- Deploy consumers that can handle old and new event versions.
- Test producer-consumer contracts.

### Using Message Attributes as the Entire Event Contract

Message attributes are useful for routing and metadata, but they should not replace a well-defined event body.

Important business data stored only in attributes can complicate event validation, replay, and integration.

**Better approach:** Keep the canonical event contract in the message body. Use attributes for routing, filtering, and supplementary metadata.

### Publishing Sensitive Data Unnecessarily

Queue encryption does not eliminate the need for data minimization.

Sensitive information can still be exposed through logs, application access, debugging tools, or overly broad IAM permissions.

**Better approach:**

- Publish only the fields required by consumers.
- Store sensitive documents in protected storage.
- Restrict queue and object permissions.
- Avoid logging complete payloads.
- Define retention and deletion policies.

## Monitoring and Operational Anti-Patterns

### Monitoring Only Queue Depth

Queue depth indicates the number of available messages, but it does not explain whether processing is healthy.

A queue may have a low visible count while consumers are stuck processing a large number of in-flight messages.

**Better approach:** Monitor queue depth, in-flight messages, oldest message age, throughput, and application processing metrics together.

| Metric | What It Reveals |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Available backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Delay experienced by the oldest available message |
| `NumberOfMessagesSent` | Incoming message activity |
| `NumberOfMessagesReceived` | Receive activity |
| `NumberOfMessagesDeleted` | Message acknowledgement activity |
| DLQ visible message count | Repeated delivery or processing failures |

SQS metrics are approximate and should be interpreted as operational signals rather than exact business counters.

### Treating Receive Count as Business Attempt Count

`ApproximateReceiveCount` represents how many times SQS has delivered a message to a consumer.

It does not necessarily represent the number of completed business processing attempts.

A consumer may receive a message and crash before processing begins.

**Better approach:** Track application-level processing attempts separately when exact business attempt history is required.

### Creating Alarms Without Runbooks

An alarm that only reports that queue depth exceeded a threshold is incomplete operational design.

Operators need to understand what to inspect and how to recover.

**Better approach:** Every critical alarm should have:

- A clear description.
- An owner.
- A severity level.
- An investigation procedure.
- A remediation procedure.
- Escalation guidance.

### Ignoring Empty Receives

Frequent empty receives can increase API request costs, particularly when consumers use short polling.

**Better approach:** Enable long polling where appropriate and review `NumberOfEmptyReceives`.

Long polling reduces unnecessary empty requests but does not guarantee that every receive operation returns a message.

### Logging Complete Message Payloads

Logging entire message bodies can expose sensitive information and create excessive storage costs.

**Better approach:** Log identifiers and processing metadata.

```json
{
  "event_id": "evt-123456",
  "sqs_message_id": "sqs-987654",
  "queue": "orders-queue",
  "processing_status": "failed",
  "error_category": "database_timeout"
}
```

Use structured logs and correlation IDs to connect producer and consumer activity.

## Security Anti-Patterns

### Granting Wildcard IAM Permissions

Using `sqs:*` or `Resource: "*"` for application roles grants broader access than most services require.

**Better approach:** Separate producer, consumer, and operations roles. Restrict actions and resources to the required queues.

### Assuming Queue Encryption Replaces Access Control

Encryption at rest protects stored messages, but it does not prevent authorized principals from reading them.

**Better approach:** Combine encryption with IAM policies, queue resource policies, TLS, and controlled KMS permissions.

### Allowing Unrestricted SNS-to-SQS Publishing

An SQS queue subscribed to an SNS topic should not accept messages from arbitrary principals when only that topic is intended to publish.

**Better approach:** Restrict the queue policy using the SNS service principal and an appropriate `aws:SourceArn` condition.

### Ignoring KMS Permissions

When customer-managed KMS keys are used, producer and consumer operations may require appropriate KMS permissions.

A queue can be configured correctly while applications fail because the required key permissions are missing.

**Better approach:** Validate queue and KMS key policies together. Test actual send and receive operations using the intended application roles.

## Infrastructure as Code Anti-Patterns

### Managing the Same Queue Through Multiple IaC Tools

Managing one SQS queue independently through Terraform and AWS CDK creates conflicting ownership.

One deployment can overwrite configuration managed by another.

**Better approach:** Assign one infrastructure management system as the authoritative owner of each resource.

### Manually Changing Production Queue Attributes

Console changes create configuration drift between deployed infrastructure and version-controlled definitions.

A later Terraform or CDK deployment may unintentionally revert the manual change.

**Better approach:**

- Manage configuration through IaC.
- Review changes through pull requests.
- Use plans or diffs before deployment.
- Detect configuration drift.
- Document emergency changes and reconcile them into source control.

### Hardcoding Environment Configuration

Development, staging, and production often have different workload and operational requirements.

Copying hardcoded queue configuration across environments can produce inappropriate timeouts, retention settings, and alarm thresholds.

**Better approach:** Use explicit environment-specific configuration while keeping infrastructure definitions consistent.

### Deploying Infrastructure Without Reviewing the Plan

A deployment may replace or delete a queue, alter its access policy, or modify retention behavior.

These changes can affect message availability and application connectivity.

**Better approach:**

- Review Terraform plans or CDK diffs.
- Protect production state.
- Require approval for destructive changes.
- Understand replacement behavior before applying changes.
- Validate the deployed queue after deployment.

## Scalability and Cost Anti-Patterns

### Scaling Consumers Without Downstream Capacity Planning

SQS can buffer messages, but it cannot prevent consumers from overwhelming databases or external services.

Increasing consumer concurrency can increase:

- Database connections.
- API request volume.
- Lock contention.
- CPU and memory utilization.
- Downstream throttling.

**Better approach:** Use bounded concurrency, rate limits, and backpressure. Scale based on queue health and downstream capacity.

### Using SQS as a Database

SQS is a message transport and buffering service, not a primary data store.

It does not provide general-purpose querying, relational constraints, or durable business-state management.

**Better approach:** Store authoritative business state in PostgreSQL or another suitable database. Use SQS to communicate work and events.

### Using SQS for Long-Term Event Archival

SQS retention is limited to a maximum of 14 days.

It is not designed for indefinite event storage or historical analytics.

**Better approach:** Archive events in Amazon S3 or another suitable durable storage system when long-term retention and replay are required.

### Ignoring the Cost of Associated Services

SQS request costs are only one part of the total messaging architecture.

Additional costs may include:

- CloudWatch metrics and logs.
- KMS requests.
- Lambda execution.
- ECS or EKS consumer capacity.
- S3 storage and retrieval.
- NAT Gateway traffic.
- Data transfer.
- Monitoring and tracing infrastructure.

**Better approach:** Evaluate the complete architecture rather than optimizing only the queue request count.

## Common Anti-Patterns Reference

| Anti-Pattern | Primary Risk | Recommended Practice |
|---|---|---|
| One queue for unrelated workloads | Resource contention | Separate workloads by operational requirements |
| Shared queue for broadcast | Consumers miss independent copies | SNS fan-out with separate SQS queues |
| FIFO without ordering need | Unnecessary complexity | Select queue type based on business semantics |
| Constant FIFO message group ID | Reduced parallelism | Choose meaningful ordering boundaries |
| Assuming exactly-once processing | Duplicate business effects | Durable idempotency |
| Using SQS MessageId as business ID | Incomplete deduplication | Stable application event ID |
| Deleting before processing | Message loss | Delete after durable processing |
| Treating visibility as a lock | Concurrent duplicate processing | Timeout management and idempotency |
| Unlimited retries | Resource exhaustion | Bounded retries and DLQ |
| Long worker sleeps | Reduced throughput | Visibility-based retries or retry queues |
| Blind DLQ redrive | Repeated failures and side effects | Controlled replay |
| Unbounded concurrency | Downstream overload | Backpressure and concurrency limits |
| Ignoring partial batch failures | Missing or duplicated work | Inspect successful and failed entries |
| Oversized payloads | Transfer and processing overhead | S3 reference pattern |
| Unversioned schemas | Consumer compatibility failures | Versioned event contracts |
| Monitoring only queue depth | Incomplete observability | Monitor queue and application metrics |
| Wildcard IAM policies | Excessive access | Least-privilege permissions |
| Manual infrastructure changes | Configuration drift | IaC-managed infrastructure |
| Using SQS as archival storage | Expiration and limited querying | S3 or another archival system |

## Production Review Checklist

Use this checklist when reviewing an existing SQS implementation.

### Architecture

- [ ] Queue type matches ordering and throughput requirements.
- [ ] Independent workloads have appropriate isolation.
- [ ] Broadcast requirements use SNS fan-out where appropriate.
- [ ] FIFO message group IDs preserve required parallelism.
- [ ] Queue ownership and consumer responsibilities are documented.

### Message Processing

- [ ] Producers publish versioned event envelopes.
- [ ] Application-generated event IDs are stable.
- [ ] Consumers are idempotent.
- [ ] Business transactions complete before message deletion.
- [ ] Receipt handles are used correctly.
- [ ] Visibility timeout matches processing requirements.
- [ ] Partial batch failures are handled.
- [ ] Graceful shutdown is implemented.

### Reliability

- [ ] Retry behavior is bounded.
- [ ] Permanent and transient errors are classified.
- [ ] DLQ configuration is correct.
- [ ] DLQ accumulation is monitored.
- [ ] Replay procedures are tested.
- [ ] External side effects have idempotency or reconciliation controls.
- [ ] Producer publication reliability is addressed through an outbox or equivalent mechanism where required.

### Security

- [ ] IAM permissions follow least privilege.
- [ ] Queue policies restrict unintended publishers.
- [ ] Encryption is enabled.
- [ ] KMS permissions are validated.
- [ ] TLS is enforced where appropriate.
- [ ] Sensitive payloads are minimized.
- [ ] Logs do not expose confidential data.

### Operations

- [ ] Queue backlog and oldest message age are monitored.
- [ ] Consumer processing metrics are available.
- [ ] Critical alarms have runbooks.
- [ ] Consumer concurrency is bounded.
- [ ] Backpressure protects downstream systems.
- [ ] Infrastructure is managed through IaC.
- [ ] Configuration drift is reviewed.
- [ ] Disaster recovery and archival requirements are documented.

## Key Takeaways

- SQS provides message delivery and buffering, but application-level correctness depends on idempotency, durable processing, and controlled acknowledgement.
- Queue design must reflect workload isolation, ordering requirements, consumer capacity, and failure boundaries.
- Retries, visibility timeouts, and DLQs must form one deliberate recovery strategy rather than independent configuration choices.
- Monitoring must cover queue behavior and actual business processing, while security and infrastructure changes require least privilege and controlled deployment.
- Avoid using SQS as a database, broadcast mechanism, or long-term archive; select complementary AWS services when those capabilities are required.