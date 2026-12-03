# 10- Senior Level Interview Questions

## Overview

Senior-level Amazon Simple Notification Service (SNS) interviews focus on architectural decisions, distributed systems reliability, event-driven design, operational ownership, and failure recovery rather than basic API usage.

A senior backend engineer should be able to explain not only how SNS works, but also why a particular messaging architecture is appropriate, what failure modes it introduces, and how to operate it under production workloads.

The questions in this document cover advanced SNS architecture, transactional publishing, delivery guarantees, FIFO ordering, idempotency, scaling, security, observability, disaster recovery, and integration with backend systems such as Django, FastAPI, PostgreSQL, SQS, and Kubernetes.

## Architecture and System Design

### How would you design an event-driven microservices architecture using SNS?

**Expected answer:**

Use SNS as the event distribution layer and independent SQS queues as buffers for individual consumers.

A typical architecture:

```mermaid
flowchart TD
    API[Order API] --> DB[(PostgreSQL)]
    DB --> O[(Transactional Outbox)]
    O --> P[Outbox Publisher]
    P --> T[SNS Topic]
    T --> Q1[Payment SQS]
    T --> Q2[Notification SQS]
    T --> Q3[Analytics SQS]
    Q1 --> C1[Payment Worker]
    Q2 --> C2[Notification Worker]
    Q3 --> C3[Analytics Worker]
```

Important design decisions:

- Use domain-oriented topics to establish clear ownership boundaries.
- Use one SQS queue per independent consumer.
- Use subscription filter policies when consumers need different event subsets.
- Implement idempotent consumers.
- Use transactional outbox publishing to avoid database-to-SNS dual-write failures.
- Configure appropriate DLQs and monitoring.
- Version event schemas to support independent service deployments.

**Senior-level consideration:** SNS decouples publishers from subscribers, but it does not eliminate the need for event contracts, consumer compatibility, backpressure management, or failure recovery.

### How would you decide between one SNS topic per domain and one shared topic?

**Expected answer:**

The decision depends on ownership, security, event lifecycle, and routing complexity.

| Design | Advantages | Limitations |
|---|---|---|
| Topic per domain | Clear ownership, isolated permissions, simpler event boundaries | More infrastructure resources |
| Topic per event type | Explicit routing and lifecycle | Can create excessive topic proliferation |
| Shared domain topic with filters | Fewer topics, flexible subscription routing | More filter and schema management |

For example:

- `orders-events` can publish order lifecycle events.
- `payments-events` can publish payment lifecycle events.
- Subscribers can filter specific event types.

A shared topic is appropriate when events belong to the same domain and share security and lifecycle requirements.

Separate topics are preferable when domains have different authorization, compliance, ownership, or operational requirements.

**Senior-level consideration:** Avoid designing topic boundaries solely to minimize resource count. Optimize for ownership and operational clarity.

### How would you design SNS fan-out for hundreds of independent consumers?

**Expected answer:**

Use SNS with separate SQS queues for each consumer.

Each queue provides:

- Independent buffering.
- Independent retry and DLQ configuration.
- Independent consumer scaling.
- Independent processing throughput.
- Isolation from other consumer failures.

```mermaid
flowchart TD
    P[Event Publisher] --> SNS[SNS Topic]
    SNS --> Q1[Consumer Queue 1]
    SNS --> Q2[Consumer Queue 2]
    SNS --> Q3[Consumer Queue 3]
    SNS --> QN[Consumer Queue N]
    Q1 --> W1[Worker Pool 1]
    Q2 --> W2[Worker Pool 2]
    Q3 --> W3[Worker Pool 3]
    QN --> WN[Worker Pool N]
```

Important considerations:

- Validate SNS and SQS service quotas for the expected number of subscriptions and delivery volume.
- Automate topic and subscription provisioning.
- Manage queue policies consistently.
- Monitor delivery failures and queue backlogs.
- Avoid unnecessary payload duplication and oversized messages.
- Use filter policies to reduce irrelevant deliveries.

**Senior-level consideration:** A high subscription count increases configuration and operational complexity. Automate lifecycle management and maintain an inventory of subscribers.

### How would you handle a new consumer joining an existing SNS topic?

**Expected answer:**

Create a new subscription and configure the consumer's delivery destination.

For an SQS-based consumer:

1. Create a dedicated SQS queue.
2. Configure its resource policy to allow the intended SNS topic.
3. Subscribe the queue to the topic.
4. Configure filtering if required.
5. Configure a consumer DLQ.
6. Deploy the consumer.
7. Validate delivery and processing.
8. Configure alarms and dashboards.

A new subscriber should not require changes to existing subscribers.

**Important limitation:** SNS does not provide general-purpose historical message replay for a newly created subscription. If the consumer needs historical events, use an event archive, retained stream, database, or S3-based event store.

### How would you prevent one slow consumer from affecting other consumers?

**Expected answer:**

Give each consumer an independent SQS queue.

If all consumers share one queue, they compete for messages. A slow consumer can consume capacity and affect processing behavior.

Separate queues isolate:

- Processing latency.
- Retry behavior.
- Queue depth.
- Consumer concurrency.
- Failure recovery.

Use CloudWatch metrics such as `ApproximateAgeOfOldestMessage` and `ApproximateNumberOfMessagesVisible` to detect backlogs.

**Senior-level consideration:** Independent queues provide processing isolation, but SNS delivery failures can still affect the corresponding subscription. Monitor each subscription separately.

## Reliability and Distributed Systems

### How would you guarantee that an event is not lost between PostgreSQL and SNS?

**Expected answer:**

Use the transactional outbox pattern.

A direct database update followed by an SNS publication creates a dual-write problem.

Possible failure:

1. PostgreSQL commits the business transaction.
2. The application crashes before publishing to SNS.
3. The database contains the business change, but subscribers never receive the event.

The outbox pattern stores the business change and event record in the same database transaction.

```sql
CREATE TABLE outbox_events (
    event_id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

The application transaction:

```python
from django.db import transaction
from uuid import uuid4

def create_order(customer, items):
    with transaction.atomic():
        order = Order.objects.create(customer=customer)

        for item in items:
            OrderItem.objects.create(
                order=order,
                product=item["product"],
                quantity=item["quantity"],
            )

        OutboxEvent.objects.create(
            event_id=uuid4(),
            aggregate_id=order.id,
            event_type="OrderCreated",
            payload={
                "order_id": str(order.id),
                "customer_id": str(customer.id),
            },
        )

    return order
```

A separate publisher reads unpublished records, publishes them to SNS, and marks them as published after successful publication.

The publisher must tolerate retries and concurrent workers. Use row locking, leases, or another reliable claiming mechanism.

**Important limitation:** A publisher can crash after SNS accepts the event but before updating `published_at`. It may publish the event again after recovery.

Therefore, the outbox pattern prevents lost events from the database-to-broker dual-write problem, but consumers must still be idempotent.

### How would you achieve idempotent processing across multiple microservices?

**Expected answer:**

Assign every business event a stable unique identifier and persist processing state in each consumer.

Example event:

```json
{
  "event_id": "evt-12345",
  "event_type": "OrderCreated",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:30:00Z",
  "data": {
    "order_id": "order-1001"
  }
}
```

Consumer-side table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should atomically claim the event and apply its database changes.

Important considerations:

- Use a database uniqueness constraint.
- Avoid checking and inserting the event ID in separate transactions.
- Handle concurrent duplicate deliveries.
- Use provider idempotency keys for external API calls.
- Retain idempotency records for an appropriate business recovery period.

**Senior-level consideration:** Idempotency is a business-processing property, not simply a messaging configuration.

### What happens if an SNS publisher times out after publishing a message?

**Expected answer:**

The publisher may not know whether SNS accepted the message.

A timeout can occur after SNS has accepted the publication but before the publisher receives the response.

Blindly retrying with a new event ID can create duplicate business events.

A reliable publisher should:

- Generate a stable event ID before publication.
- Reuse the same event ID on retries.
- Use `MessageDeduplicationId` for SNS FIFO where appropriate.
- Persist publication state in an outbox.
- Make subscribers idempotent.

For Standard topics, do not assume SNS will deduplicate repeated publications.

**Senior-level consideration:** Network timeouts create an uncertain outcome. Design retries around stable event identity rather than assuming a failed request was never accepted.

### How would you handle poison messages in an SNS-to-SQS architecture?

**Expected answer:**

Use an SQS redrive policy to move repeatedly failing messages to a consumer DLQ.

The consumer should distinguish between:

- Transient infrastructure failures.
- Permanent validation failures.
- Unsupported schema versions.
- Business rule failures.
- Downstream dependency failures.

Recommended process:

1. Receive the message.
2. Validate the event schema.
3. Process within a controlled transaction.
4. Delete the message only after successful processing.
5. Allow retryable failures to become visible again.
6. Move repeatedly failing messages to the DLQ.
7. Alert and investigate.
8. Redrive only after correcting the underlying problem.

Do not repeatedly redrive malformed messages without fixing the cause.

**Senior-level consideration:** DLQ redrive is a recovery operation. It should have ownership, auditability, rate controls, and duplicate-processing safeguards.

### How would you recover from an SNS subscription delivery failure?

**Expected answer:**

First identify the failure boundary.

For an SNS-to-SQS integration:

- Verify the subscription is confirmed and points to the expected queue.
- Check the queue resource policy.
- Check KMS permissions if the queue uses a customer-managed key.
- Inspect SNS delivery failure metrics.
- Inspect the SNS subscription DLQ if configured.
- Verify that the queue is accessible and correctly configured.

For HTTP/S subscriptions:

- Verify endpoint health and TLS configuration.
- Validate SNS signature handling.
- Inspect endpoint response codes and latency.
- Check the configured delivery policy.
- Inspect the subscription DLQ.

Do not confuse SNS delivery failures with failures occurring after a message has already entered SQS.

## FIFO, Ordering, and Throughput

### How would you design an order-processing system that requires per-order ordering?

**Expected answer:**

Use SNS FIFO with SQS FIFO subscribers.

Set `MessageGroupId` to the order identifier.

```python
sns.publish(
    TopicArn=topic_arn,
    Message=event_payload,
    MessageGroupId=f"order-{order_id}",
    MessageDeduplicationId=event_id,
)
```

This provides ordering within each order's message group.

For example:

```text
order-1001:
    OrderCreated
    PaymentCompleted
    OrderShipped

order-1002:
    OrderCreated
    PaymentCompleted
```

Different order groups can be processed independently.

**Senior-level consideration:** The application must still handle invalid state transitions. FIFO ordering cannot guarantee that business events were generated correctly or that external side effects completed exactly once.

### How would you prevent a hot message group from reducing FIFO throughput?

**Expected answer:**

A message group is an ordering and concurrency boundary.

If one group receives a disproportionate amount of traffic, it can become a bottleneck because ordered processing for that group cannot be arbitrarily parallelized.

Possible approaches:

- Use a high-cardinality business identifier for message groups.
- Avoid one global message group ID.
- Separate unrelated ordering domains.
- Reduce unnecessary serialization of independent operations.
- Measure throughput and message age per business entity.
- Consider whether strict ordering is actually required.

Do not split a single entity across groups unless the application can safely handle the resulting loss of ordering.

**Senior-level consideration:** Partitioning should follow the business consistency boundary, not merely the desired throughput.

### How would you handle a consumer failure in an SNS FIFO and SQS FIFO pipeline?

**Expected answer:**

The consumer must acknowledge messages only after successful processing.

For SQS FIFO, a failed message can affect the progress of later messages in the same message group.

Consider:

```text
Message 1: OrderCreated
Message 2: PaymentCompleted
Message 3: OrderShipped
```

If `OrderCreated` repeatedly fails, later messages in the same group may not progress as expected.

Use:

- Appropriate visibility timeout.
- Bounded processing retries.
- A FIFO-compatible DLQ where required.
- Durable idempotency.
- Sequence validation.
- A controlled recovery process.

**Senior-level consideration:** Moving a failed FIFO message to a DLQ can allow later messages to progress, but it may break the original business sequence. Decide whether skipping a failed event is safe before enabling that recovery behavior.

### Does SNS FIFO provide exactly-once delivery?

**Expected answer:**

No. SNS FIFO supports ordering within message groups and bounded deduplication, but these capabilities do not guarantee exactly-once business processing.

Deduplication operates within a five-minute interval.

Consumer retries, failures after receiving messages, and external side effects still require application-level idempotency.

A strong answer should distinguish:

- Publication deduplication.
- Message delivery behavior.
- Consumer processing.
- Business transaction completion.

## Scaling and Performance

### How would you scale an SNS-based notification platform?

**Expected answer:**

Use SNS for distribution and separate SQS queues for different delivery channels or processing responsibilities.

```mermaid
flowchart TD
    API[Notification API] --> T[SNS Topic]
    T --> E[SQS Email Queue]
    T --> S[SQS SMS Queue]
    T --> P[SQS Push Queue]
    E --> EW[Email Workers]
    S --> SW[SMS Workers]
    P --> PW[Push Workers]
    EW --> EP[Email Provider]
    SW --> SP[SMS Provider]
    PW --> PP[Push Provider]
```

Each worker pool should scale independently.

Important considerations:

- Apply provider-specific rate limits.
- Use bounded concurrency.
- Implement exponential backoff with jitter for transient dependency failures.
- Separate retryable and permanent failures.
- Monitor queue age and processing latency.
- Protect downstream providers from sudden traffic spikes.
- Avoid unbounded retries that increase cost and worsen outages.

**Senior-level consideration:** Scaling consumers without controlling downstream concurrency can move the bottleneck from SQS into the database or external provider.

### How would you handle a sudden tenfold increase in event traffic?

**Expected answer:**

Evaluate the entire pipeline rather than only SNS capacity.

Review:

- SNS service quotas and delivery metrics.
- Subscription endpoint throughput.
- SQS queue depth and message age.
- Consumer concurrency.
- Database connection capacity.
- External API rate limits.
- Worker CPU and memory.
- Retry amplification.

For SQS-based subscribers, scale workers according to queue backlog and oldest-message age while respecting downstream capacity.

Use load testing to identify bottlenecks before production traffic reaches the expected peak.

**Senior-level consideration:** A messaging system can absorb a traffic burst while downstream services remain overloaded. Queue growth is a capacity signal, not proof that the architecture is healthy.

### How would you reduce unnecessary SNS message delivery and cost?

**Expected answer:**

Use subscription filter policies to avoid delivering irrelevant messages to subscribers.

Additional strategies:

- Keep event payloads compact.
- Avoid unnecessary subscriptions.
- Use domain-specific topic boundaries.
- Batch upstream business operations where appropriate.
- Avoid excessive publication of redundant events.
- Monitor message publication and delivery volume.
- Review retry and DLQ traffic.

Filtering can reduce unnecessary downstream deliveries, but it does not replace good event modeling.

**Senior-level consideration:** Evaluate cost across the complete pipeline, including SNS requests, SQS requests, Lambda invocations, data transfer, KMS requests, logging, and consumer compute.

### How would you prevent downstream systems from being overwhelmed?

**Expected answer:**

Use SQS as a buffering layer between SNS and consumers.

Apply:

- Bounded worker concurrency.
- Rate limiting.
- Backpressure.
- Queue-based autoscaling.
- Database connection-pool limits.
- Circuit breakers for external dependencies.
- Retry policies with exponential backoff and jitter.

Avoid scaling consumers solely based on queue depth if the database or downstream API cannot support the resulting concurrency.

**Senior-level consideration:** Queue depth should influence scaling decisions together with processing latency and downstream saturation signals.

## Security and Governance

### How would you secure an SNS topic used by multiple AWS accounts?

**Expected answer:**

Use IAM identity policies and SNS topic resource policies together.

The topic resource policy should explicitly authorize the intended external accounts or roles.

Apply:

- Least-privilege publisher permissions.
- Restricted subscription management.
- Explicit resource ARNs.
- Appropriate source conditions.
- Customer-managed KMS keys when required.
- CloudTrail auditing.
- Regular access reviews.

For SNS-to-SQS delivery across accounts, verify the destination queue policy independently.

**Senior-level consideration:** Cross-account access should be designed around explicit trust relationships rather than broad account-wide permissions.

### How would you protect an HTTP/S SNS webhook from forged requests?

**Expected answer:**

Validate SNS notification signatures and verify the expected topic ARN.

The endpoint should:

1. Require HTTPS.
2. Validate the SNS message signature using the supported verification procedure.
3. Validate the signing certificate URL against trusted SNS certificate locations.
4. Verify the expected topic ARN.
5. Validate the message type and structure.
6. Persist accepted events before acknowledging them.
7. Apply application-level idempotency.

Do not trust a request merely because it contains fields such as `TopicArn`, `Message`, or `Type`.

**Senior-level consideration:** Authentication of the SNS notification does not replace business authorization. The application must still validate whether the event is allowed to cause the requested business action.

### How would you manage sensitive information in SNS messages?

**Expected answer:**

Minimize sensitive data in published events.

Prefer publishing identifiers and non-sensitive metadata rather than complete customer records, credentials, payment details, or confidential documents.

For example:

```json
{
  "event_id": "evt-123",
  "event_type": "CustomerUpdated",
  "data": {
    "customer_id": "customer-1001",
    "version": 8
  }
}
```

Consumers can retrieve authorized data from the owning service when necessary.

Apply:

- IAM least privilege.
- KMS encryption at rest.
- HTTPS/TLS.
- Application-level encryption where required.
- Data retention policies.
- Secure logging practices.
- Access auditing.

**Senior-level consideration:** Encryption does not compensate for publishing unnecessary sensitive data to a large number of subscribers.

## Observability and Incident Management

### How would you monitor an SNS-based event-driven architecture?

**Expected answer:**

Monitor each stage of the event lifecycle.

| Layer | Signals |
|---|---|
| Publisher | Publish errors, request latency, publication volume |
| SNS topic | Published messages, delivery attempts |
| Subscription | Delivery failures, filtered messages |
| Subscription DLQ | Undelivered notification count |
| SQS | Visible messages, in-flight messages, oldest-message age |
| Consumer | Processing latency, failures, throughput |
| Consumer DLQ | Poison message count |
| Business layer | Event completion rate, duplicate processing, failed state transitions |

Use CloudWatch metrics and alarms, structured application logs, and distributed tracing.

Include the same `event_id` in publisher, consumer, and business-operation logs.

**Senior-level consideration:** SNS infrastructure metrics do not prove business completion. Track business-level outcomes independently.

### How would you troubleshoot a message that was published but never processed?

**Expected answer:**

Trace the event through each boundary.

```mermaid
flowchart TD
    A[Publisher] --> B{Publish accepted?}
    B -->|No| C[Inspect IAM, request errors, quotas]
    B -->|Yes| D{Subscription matched?}
    D -->|No| E[Inspect filter policy]
    D -->|Yes| F{Delivered to endpoint?}
    F -->|No| G[Inspect delivery errors and subscription DLQ]
    F -->|Yes| H{Message in SQS?}
    H -->|No| I[Inspect queue policy and KMS permissions]
    H -->|Yes| J{Consumer processed?}
    J -->|No| K[Inspect worker logs, retries and consumer DLQ]
    J -->|Yes| L[Verify business state]
```

Investigate:

- Publisher response and event ID.
- Topic ARN and Region.
- Subscription status.
- Filter policy and filter scope.
- SNS delivery metrics.
- SQS queue policy.
- KMS key policy.
- Subscription DLQ.
- SQS message visibility and retention.
- Consumer logs and processing state.

Do not conclude that the message was lost merely because the business operation did not complete.

### How would you correlate events across multiple microservices?

**Expected answer:**

Use stable event identifiers and distributed tracing context.

Recommended event metadata:

```json
{
  "event_id": "evt-12345",
  "correlation_id": "req-67890",
  "causation_id": "evt-11111",
  "event_type": "OrderCreated",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:30:00Z",
  "producer": "order-service",
  "data": {
    "order_id": "order-1001"
  }
}
```

Distinguish:

- `event_id`: Unique identity of the event.
- `correlation_id`: Groups operations belonging to one business workflow.
- `causation_id`: Identifies the event or command that caused the current event.
- Trace context: Connects distributed spans across service boundaries.

Avoid logging sensitive message contents.

**Senior-level consideration:** Correlation IDs improve investigation, but they are not substitutes for unique event IDs or durable idempotency keys.

## Disaster Recovery and Multi-Region Architecture

### How would you design SNS disaster recovery across AWS Regions?

**Expected answer:**

SNS topics are regional resources. A multi-Region solution requires explicit infrastructure and event-distribution design.

A possible architecture:

```mermaid
flowchart TD
    P[Application] --> R1[SNS Topic - Region A]
    R1 --> Q1[SQS - Region A]
    R1 --> F[Cross-Region Event Forwarding]
    F --> R2[SNS Topic - Region B]
    R2 --> Q2[SQS - Region B]
    Q1 --> W1[Region A Workers]
    Q2 --> W2[Region B Workers]
```

Consider:

- Infrastructure deployment in both Regions.
- Cross-Region event forwarding.
- Subscription and queue recreation.
- IAM and KMS configuration.
- Database replication and recovery.
- Duplicate event handling.
- Regional endpoint health.
- Failover and failback procedures.
- Recovery point objective (RPO) and recovery time objective (RTO).

**Senior-level consideration:** Replicating SNS configuration does not automatically replicate application state or guarantee that every event reaches the secondary Region.

### How would you prevent duplicate processing during regional failover?

**Expected answer:**

Use globally stable event identifiers and durable idempotency records.

If both Regions can receive the same event, the consumer must detect duplicates even when the messages arrive through different topics or queues.

Possible approaches:

- Shared or replicated idempotency storage.
- Database uniqueness constraints.
- A globally stable event ID.
- Explicit ownership or leader-election mechanisms where necessary.
- Controlled failover to prevent conflicting writers.

Be careful with asynchronously replicated databases: an idempotency record written in one Region might not be visible immediately in another.

**Senior-level consideration:** Multi-Region idempotency is a consistency problem. A globally unique event ID alone does not prevent concurrent execution in independent databases.

### How would you support replay of events after a major outage?

**Expected answer:**

SNS alone is not a general-purpose event archive.

If replay is a requirement, persist events independently.

Possible storage options:

- Amazon S3 event archive.
- Kinesis Data Streams with configured retention.
- Kafka with retained topics.
- Application-level event store.

A replay process should:

1. Identify the affected time window or event range.
2. Select the required events.
3. Validate schema compatibility.
4. Replay at a controlled rate.
5. Preserve original event identity.
6. Make consumers idempotent.
7. Monitor replay progress and failures.

Do not replay historical events into production without considering current business state and side effects.

## Integration with Backend Applications

### How would you integrate SNS with a Django application?

**Expected answer:**

Use Django for business transactions and a background publisher for outbox events.

A typical implementation includes:

- Django REST Framework for API requests.
- PostgreSQL for business state and outbox records.
- A publisher process for publishing outbox events.
- SNS for event distribution.
- SQS for consumer buffering.
- Celery workers for asynchronous processing.

Avoid publishing directly from model signals as the only reliability mechanism. Signals can obscure transaction boundaries and create unexpected publication behavior.

A service-layer transaction with an outbox provides explicit control over business changes and event creation.

### How would you integrate SNS with FastAPI?

**Expected answer:**

Use FastAPI for request handling and a separate background publisher or worker for reliable event publication.

The API should:

- Validate the incoming request.
- Commit the business transaction and outbox event.
- Return the appropriate response.
- Leave publication retries to a dedicated publisher.

Use Boto3 for SNS integration and PostgreSQL for durable outbox state.

Avoid relying exclusively on in-process background tasks for critical event delivery because process termination can interrupt them.

### How would you integrate SNS with Kubernetes?

**Expected answer:**

Use separate publisher and consumer workloads.

A typical architecture:

- API Deployment publishes business changes to PostgreSQL and outbox records.
- Publisher Deployment reads outbox records and publishes to SNS.
- SNS distributes events to SQS queues.
- Consumer Deployments poll their queues.
- Horizontal Pod Autoscaler or event-driven scaling controls worker capacity.

Important considerations:

- Use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity where appropriate.
- Do not store AWS access keys in container images.
- Configure graceful shutdown.
- Ensure SQS visibility timeout accounts for processing and termination behavior.
- Apply bounded concurrency.
- Monitor queue age and worker saturation.
- Avoid scaling beyond database capacity.

**Senior-level consideration:** Kubernetes autoscaling should be driven by workload demand while respecting downstream dependency limits.

## Advanced Design and Decision-Making

### When would you choose SNS over EventBridge?

**Expected answer:**

Choose SNS when straightforward publish-subscribe distribution and fan-out are the primary requirements.

Choose EventBridge when event-pattern routing, AWS service integration, schema discovery, or archive and replay capabilities are important.

| Requirement | Preferred service |
|---|---|
| Simple broadcast to many subscribers | SNS |
| SNS-to-SQS fan-out | SNS |
| Complex event-pattern routing | EventBridge |
| AWS service event integration | EventBridge |
| Event archive and replay | EventBridge |
| Simple notification delivery | SNS |
| Domain event routing with complex rules | Often EventBridge |

The services can also be combined when the architecture benefits from both distribution and routing capabilities.

### When would you choose SNS over Kafka or Kinesis?

**Expected answer:**

SNS is appropriate for managed notification delivery and fan-out.

Kafka and Kinesis are better suited to retained, partitioned event streams where consumers need independent offsets, replay, and stream-processing capabilities.

| Requirement | SNS | Kafka / Kinesis |
|---|---|---|
| Managed pub-sub delivery | Yes | Yes |
| Retained event log | No general-purpose retained log | Yes |
| Consumer offsets | No | Yes |
| Replay within retention | Not a general-purpose capability | Yes |
| Partition-based processing | SNS FIFO message groups | Yes |
| Stream processing ecosystem | Limited | Strong |

Choose based on retention, replay, ordering, operational complexity, and consumer requirements.

### How would you evolve event schemas without breaking existing consumers?

**Expected answer:**

Use explicit schema versions and backward-compatible changes.

Recommended practices:

- Include `schema_version`.
- Prefer additive optional fields.
- Avoid changing existing field meanings.
- Avoid changing data types unexpectedly.
- Maintain compatibility tests.
- Deploy consumers before publishers when introducing required consumer capabilities.
- Define deprecation periods.
- Version event contracts independently of application releases.

For breaking changes, consider a new event type or versioned contract.

**Senior-level consideration:** SNS does not enforce a shared schema contract across publishers and subscribers. Schema governance belongs to the application architecture.

### How would you implement event ordering when events originate from multiple application instances?

**Expected answer:**

Do not rely on application instance timestamps or publication timing to establish business ordering.

Use a durable sequence associated with the business aggregate.

For example, an order might have:

```json
{
  "event_id": "evt-123",
  "aggregate_id": "order-1001",
  "aggregate_version": 12,
  "event_type": "PaymentCompleted"
}
```

The application can use database transactions and optimistic locking or row-level locking to allocate versions.

Use the aggregate ID as the FIFO message group ID when per-aggregate ordering is required.

Consumers should validate sequence numbers and detect gaps or stale events.

**Senior-level consideration:** FIFO preserves the order in which SNS accepts messages within a group. It cannot independently determine the correct business order when concurrent publishers race.

### How would you design a reliable event-driven saga using SNS?

**Expected answer:**

Use SNS for event distribution and a dedicated orchestrator or choreography model for coordinating business operations.

For example, an order workflow might involve:

1. Order creation.
2. Inventory reservation.
3. Payment authorization.
4. Shipment scheduling.
5. Order confirmation.

Each service publishes events representing completed transitions.

Failure handling requires explicit compensating operations:

- Release reserved inventory.
- Void or refund payment authorization.
- Cancel shipment scheduling.

SNS distributes events but does not provide saga state management or transaction coordination.

Use a durable workflow state store or an orchestration service when centralized coordination is required.

**Senior-level consideration:** Choreography is suitable for relatively independent workflows. Complex workflows with many conditional branches and compensation steps often benefit from explicit orchestration.

## Scenario-Based Senior Interview Questions

### Scenario: SNS publishes successfully, but one consumer never receives the event. What do you investigate?

**Expected answer:**

Check the subscription status, filter policy, endpoint configuration, and delivery metrics.

For SQS subscribers, inspect queue policies and KMS permissions. For HTTP/S subscribers, inspect endpoint health, TLS, response codes, and confirmation status.

Check the SNS subscription DLQ where configured.

Do not assume that a successful publish means every subscriber received the message.

### Scenario: Your SQS queue backlog grows continuously despite increasing worker replicas. What do you investigate?

**Expected answer:**

Identify the actual bottleneck.

Investigate:

- Processing time per message.
- Database connection limits.
- Downstream API rate limits.
- Worker concurrency.
- CPU and memory saturation.
- Visibility timeout behavior.
- Retry amplification.
- Message group contention for FIFO queues.

More workers will not solve a saturated database or a single hot FIFO message group.

### Scenario: An event was processed twice and caused duplicate payment capture. How would you prevent recurrence?

**Expected answer:**

Introduce durable idempotency at the business-operation boundary.

Use a stable event ID and a database uniqueness constraint. For payment-provider calls, use a stable provider idempotency key.

Review the transaction boundary to ensure the event claim and business state transition are atomic.

Investigate whether the duplicate originated from publisher retries, SNS delivery, SQS visibility timeout, consumer crashes, or an external API timeout.

### Scenario: A new subscriber needs the previous six months of events. Can SNS provide them?

**Expected answer:**

Not through a general-purpose SNS replay capability.

Use a separately maintained event archive, retained stream, or application database.

Replay the required events at a controlled rate and preserve event IDs so consumers can apply idempotency.

### Scenario: A customer requires strict ordering across all events in the system. Would you use one SNS FIFO message group?

**Expected answer:**

Only if global serialization is genuinely required and its throughput limitations are acceptable.

A single message group creates a shared ordering boundary and limits parallel processing.

Most systems should use per-entity ordering, such as order ID or account ID.

Clarify whether the requirement is global ordering, per-customer ordering, or per-aggregate ordering before selecting the design.

### Scenario: Your HTTP/S endpoint is unavailable for several hours. How do you protect the integration?

**Expected answer:**

Use a durable delivery and recovery strategy.

Evaluate SNS HTTP/S retry behavior, delivery policy limits, and subscription DLQ configuration.

If the endpoint requires substantial buffering and controlled processing, consider SNS-to-SQS instead.

Monitor delivery failures and DLQ depth. Recover undelivered events after restoring the endpoint, using a process that preserves event identity and handles duplicates.

### Scenario: A consumer cannot process a newly introduced event schema. What should happen?

**Expected answer:**

The consumer should detect unsupported schema versions and avoid silently corrupting business state.

Depending on the event contract and business requirements:

- Retry only if the failure is transient.
- Route unsupported events to a controlled failure path.
- Alert the owning team.
- Deploy compatible consumers.
- Replay or redrive after compatibility is restored.

Do not allow an incompatible event to create an infinite retry loop without operational visibility.

### Scenario: Your application publishes to SNS and then crashes before recording that publication succeeded. How do you handle it?

**Expected answer:**

This is an uncertain publication outcome.

Use a transactional outbox and stable event IDs. The publisher may retry the event after recovery, so consumers must be idempotent.

SNS FIFO deduplication can reduce duplicate publications within its bounded interval, but it does not replace durable consumer deduplication.

## Senior-Level Design Evaluation Checklist

A strong senior-level answer should address the following dimensions rather than focusing only on AWS API calls.

| Engineering dimension | Expected reasoning |
|---|---|
| Architecture | Topic boundaries, fan-out, subscription topology |
| Reliability | Delivery failures, retries, DLQs, outbox |
| Consistency | Idempotency, ordering, sequence validation |
| Scalability | Throughput, backpressure, concurrency, quotas |
| Security | IAM, resource policies, KMS, signature validation |
| Observability | Delivery metrics, queue age, business completion |
| Operations | Deployment, configuration management, incident recovery |
| Disaster recovery | Regional failover, event recovery, replay |
| Maintainability | Schema evolution, ownership, automated provisioning |
| Cost | Publication volume, delivery volume, buffering, compute |

## Key Takeaways

- Senior SNS engineering is primarily about reliable event-driven architecture, not simply publishing messages to topics.
- Transactional outbox publishing, durable idempotency, and explicit event contracts address critical distributed-systems failure modes.
- FIFO ordering and deduplication must be designed around business consistency boundaries and do not guarantee exactly-once business processing.
- Production readiness requires independent subscriber buffering, backpressure, DLQs, security controls, and end-to-end observability.
- Disaster recovery, event replay, schema evolution, and cross-Region consistency require explicit application-level architecture beyond SNS configuration.