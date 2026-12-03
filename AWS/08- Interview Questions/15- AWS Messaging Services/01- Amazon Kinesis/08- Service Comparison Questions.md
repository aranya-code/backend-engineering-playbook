# 08- Service Comparison Questions

## Overview

Amazon Kinesis Data Streams is one of several technologies used to build event-driven and distributed backend systems. Choosing the correct messaging or streaming service requires understanding how data is ingested, retained, distributed, processed, and recovered.

In architecture interviews, service comparison questions evaluate whether an engineer can select technology based on workload characteristics rather than popularity.

The main services and technologies commonly compared with Kinesis include:

- Amazon SQS
- Amazon SNS
- Apache Kafka
- Amazon Managed Streaming for Apache Kafka (Amazon MSK)
- Amazon Kinesis Data Firehose
- Amazon EventBridge
- Amazon Managed Service for Apache Flink

Each solves a different architectural problem. Some provide message queues, some provide event distribution, and others provide continuous streaming or stream processing.

---

## Kinesis Data Streams vs Amazon SQS

### Core Difference

Kinesis Data Streams is a partitioned event-streaming service. SQS is a managed message queue.

The most important distinction is how consumers receive and track messages.

- Kinesis allows independent consumers to read the same records and maintain separate processing progress.
- SQS typically distributes messages among competing consumers sharing a queue. A message is deleted after successful processing.

### Architecture Comparison

**Kinesis**

```mermaid
flowchart TD
    P[Producer]
    K[Kinesis Data Stream]
    C1[Consumer A]
    C2[Consumer B]
    C3[Consumer C]

    P --> K
    K --> C1
    K --> C2
    K --> C3
```

Each consumer application can independently process the same stream records.

**SQS**

```mermaid
flowchart TD
    P[Producer]
    Q[SQS Queue]
    W1[Worker A]
    W2[Worker B]
    W3[Worker C]

    P --> Q
    Q --> W1
    Q --> W2
    Q --> W3
```

Workers sharing an SQS queue compete for available messages.

### Feature Comparison

| Feature | Kinesis Data Streams | Amazon SQS |
|---|---|---|
| Primary model | Event stream | Message queue |
| Consumer behavior | Independent stream consumers | Competing consumers |
| Message lifecycle | Retained according to stream retention | Deleted after successful processing |
| Replay | Supported within retention | Not a general-purpose stream replay model |
| Ordering | Within shard | FIFO ordering within message groups |
| Consumer progress | Checkpoints or sequence positions | Message visibility and deletion |
| Scaling model | Shards or on-demand capacity | Managed queue scaling |
| Multiple independent consumers | Native stream consumption model | Usually separate queues for independent delivery |
| Typical use case | Event streaming and analytics | Background jobs and asynchronous tasks |

### When to Choose Kinesis

Choose Kinesis when:

- Multiple applications need the same events independently.
- Consumers need replay within the retention period.
- Continuous ingestion and stream processing are required.
- Consumer progress must be independent.
- The workload benefits from partition-based processing.

Example:

An order platform publishes order events. Inventory, analytics, fraud detection, and reporting services independently consume the same events.

### When to Choose SQS

Choose SQS when:

- Workers should compete for individual tasks.
- Message-level visibility timeout is useful.
- Failed messages need redrive to a DLQ.
- Work can be processed asynchronously.
- Stream replay is not a requirement.

Example:

A Django application places image-resizing tasks into SQS. Multiple workers process different tasks without processing the same message concurrently under normal queue operation.

### Important Production Differences

**Failure recovery**

Kinesis consumers recover from checkpoints and reread retained records. Duplicate processing is possible when business processing completes but checkpoint persistence does not.

SQS makes a received message temporarily invisible. If the consumer does not delete it before visibility expires, it can become available again.

Both systems require idempotent processing.

**Ordering**

Kinesis preserves ordering within a shard for records sharing the relevant partitioning behavior. SQS Standard provides best-effort ordering, while FIFO queues provide ordering within message groups.

**Broadcast**

Sharing one SQS queue among several consumers does not broadcast every message to every consumer.

For broadcast-style delivery, use SNS fan-out with a separate SQS queue for each independent consumer.

### Interview Question

**Can SQS replace Kinesis for a real-time analytics pipeline?**

It depends on the requirements.

SQS can distribute asynchronous work, but it is not designed as a general-purpose retained event stream with independent consumer checkpoints and replay.

For continuous ingestion, independent consumers, and stream replay, Kinesis is usually a better fit.

---

## Kinesis Data Streams vs Amazon SNS

### Core Difference

SNS is a publish-subscribe messaging service. Kinesis Data Streams is a retained event-streaming service.

SNS focuses on distributing published messages to subscriptions. Kinesis focuses on retaining ordered, partitioned records for independent consumers.

### Architecture Comparison

**SNS**

```mermaid
flowchart TD
    P[Publisher]
    SNS[SNS Topic]
    S1[SQS Subscription A]
    S2[Lambda Subscription]
    S3[HTTP Endpoint]

    P --> SNS
    SNS --> S1
    SNS --> S2
    SNS --> S3
```

SNS distributes messages to configured subscriptions.

**Kinesis**

```mermaid
flowchart TD
    P[Producer]
    K[Kinesis Stream]
    C1[Consumer A]
    C2[Consumer B]
    C3[Consumer C]

    P --> K
    K --> C1
    K --> C2
    K --> C3
```

Consumers independently read and process retained records.

### Feature Comparison

| Feature | SNS | Kinesis Data Streams |
|---|---|---|
| Primary model | Pub/sub messaging | Event streaming |
| Message retention | Delivery and subscription behavior, not a general replay log | Configurable stream retention |
| Consumer progress | Subscription delivery state | Independent consumer checkpoints |
| Replay | Not general-purpose stream replay | Supported within retention |
| Ordering | FIFO topic ordering within message groups where supported | Within shard |
| Fan-out | Native subscription fan-out | Independent stream consumers |
| Filtering | Subscription filter policies | Application-level filtering or supported processing integrations |
| Typical use case | Event notification and distribution | Continuous event ingestion and processing |

### When to Choose SNS

Choose SNS when:

- A published event must be distributed to multiple subscribers.
- Consumers do not require independent stream replay.
- Notifications and event-driven integrations are the primary requirement.
- Managed fan-out is preferred.

Example:

A payment service publishes `payment_completed`. SNS delivers the notification to separate SQS queues for billing, email notifications, and customer reporting.

### When to Choose Kinesis

Choose Kinesis when:

- Consumers need independent checkpoints.
- Historical records must be replayed.
- Continuous event processing is required.
- Partition-level ordering matters.
- Consumers need to process records at different speeds.

### SNS and SQS vs Kinesis

SNS and SQS together can implement reliable fan-out with independent consumer queues.

```mermaid
flowchart TD
    P[Payment Service]
    SNS[SNS Topic]

    SNS --> Q1[SQS Billing Queue]
    SNS --> Q2[SQS Notification Queue]
    SNS --> Q3[SQS Analytics Queue]

    Q1 --> C1[Billing Worker]
    Q2 --> C2[Notification Worker]
    Q3 --> C3[Analytics Worker]
```

This architecture is useful when each consumer needs independent buffering, retry behavior, and DLQ handling.

Kinesis is more appropriate when consumers need retained stream records and checkpoint-based replay.

### Interview Question

**Can SNS replace Kinesis?**

Not in every scenario.

SNS is excellent for distributing notifications and events to subscribers. Kinesis provides stream retention, partitioning, and independent consumer progress.

If the requirement is durable stream replay and continuous event processing, SNS alone is not an equivalent replacement.

---

## Kinesis Data Streams vs Apache Kafka

### Core Difference

Kinesis Data Streams and Apache Kafka both provide distributed event-streaming capabilities.

Both support partitioned data, multiple consumers, retention, and independent processing progress.

The differences are primarily in ecosystem, operational ownership, deployment flexibility, scaling model, and integration patterns.

### Architecture Comparison

**Kinesis**

```mermaid
flowchart TD
    P[Producers]
    K[Kinesis Data Stream]
    C1[Consumer Application A]
    C2[Consumer Application B]

    P --> K
    K --> C1
    K --> C2
```

**Kafka**

```mermaid
flowchart TD
    P[Producers]
    T[Kafka Topic]
    P1[Partition 0]
    P2[Partition 1]
    P3[Partition 2]

    T --> P1
    T --> P2
    T --> P3

    P1 --> C1[Consumer Group A]
    P2 --> C1
    P3 --> C1

    P1 --> C2[Consumer Group B]
    P2 --> C2
    P3 --> C2
```

Kafka distributes partitions among consumers within a consumer group. Different consumer groups independently consume the same topic.

### Feature Comparison

| Feature | Kinesis Data Streams | Apache Kafka |
|---|---|---|
| Architecture | Managed AWS streaming service | Distributed event-streaming platform |
| Partitioning | Shards | Partitions |
| Consumer progress | Checkpoints or sequence positions | Consumer offsets |
| Ordering | Within shard | Within partition |
| Retention | Configurable stream retention | Configurable topic retention |
| Consumer model | Independent consumers | Consumer groups |
| Scaling | Shard management or on-demand capacity | Broker and partition management |
| Ecosystem | AWS integrations | Broad Kafka ecosystem |
| Operations | AWS manages service infrastructure | Self-managed unless using managed Kafka |
| Portability | AWS-specific APIs and integrations | Broad multi-platform ecosystem |

### When to Choose Kinesis

Choose Kinesis when:

- The platform is primarily AWS-based.
- Managed streaming infrastructure is preferred.
- AWS service integrations are important.
- The application can use Kinesis APIs and consumer frameworks.
- Shard-based capacity management fits the workload.

### When to Choose Kafka

Choose Kafka when:

- Existing applications already depend on Kafka.
- Kafka ecosystem integrations are required.
- Multi-cloud or hybrid deployment is important.
- Kafka APIs and tooling are organizational standards.
- The team has the operational expertise or managed service support.

### Important Concept: Consumer Groups vs Independent Kinesis Consumers

Kafka consumers in the same consumer group divide partitions among themselves.

Different consumer groups independently consume the same topic.

Kinesis consumer applications independently maintain their own processing state and read the stream. KCL can coordinate workers within a consumer application through leases.

Do not confuse multiple workers within one consumer application with independent consumer applications.

### Performance Considerations

Neither service is automatically faster for every workload.

Evaluate:

- Record size.
- Partition distribution.
- Producer batching.
- Consumer concurrency.
- Network latency.
- Retention configuration.
- Replication and durability requirements.
- Downstream processing capacity.

### Interview Question

**Is Kinesis just AWS Kafka?**

No.

Both provide distributed streaming, but their APIs, partition-management models, consumer coordination, operational responsibilities, and ecosystems differ.

Kinesis Data Streams is an AWS-native streaming service. Kafka is a separate distributed streaming platform with its own protocol and ecosystem.

---

## Kinesis Data Streams vs Amazon MSK

### Core Difference

Amazon MSK is a managed service for running Apache Kafka on AWS.

Kinesis Data Streams is an AWS-native streaming service with its own APIs and shard-based architecture.

Both can support high-throughput event-driven systems, but they are not interchangeable at the API or operational level.

### Feature Comparison

| Feature | Kinesis Data Streams | Amazon MSK |
|---|---|---|
| Streaming technology | Kinesis | Apache Kafka |
| API compatibility | Kinesis APIs | Kafka APIs |
| Partitioning | Shards | Kafka partitions |
| Consumer coordination | Kinesis consumer mechanisms | Kafka consumer groups |
| Infrastructure management | AWS-managed service | AWS-managed Kafka infrastructure |
| Kafka ecosystem | Requires integration or migration | Native Kafka compatibility |
| Capacity model | On-demand or provisioned | Cluster and partition capacity planning |
| Operational model | AWS-native | Kafka operational concepts remain relevant |

### When to Choose Kinesis

- New AWS-native streaming workloads.
- Minimal Kafka-specific operational requirements.
- Direct integration with AWS services.
- Shard-based capacity and consumer models are acceptable.

### When to Choose Amazon MSK

- Existing Kafka applications need migration to AWS.
- Kafka clients and connectors are required.
- Kafka ecosystem compatibility is important.
- Existing Kafka operational knowledge is available.

### Migration Considerations

Migrating Kafka workloads to Kinesis is not simply changing the endpoint.

Review:

- Producer API usage.
- Consumer offset handling.
- Partitioning strategy.
- Ordering assumptions.
- Retention requirements.
- Schema registry integration.
- Kafka Connect dependencies.
- Transactional producer behavior.
- Consumer group coordination.

A migration may require changes to application code and data-processing architecture.

### Interview Question

**If an organization already uses Kafka, should it migrate to Kinesis because it is managed by AWS?**

Not automatically.

The migration must provide measurable operational, financial, or architectural benefits. Existing Kafka dependencies and ecosystem investments may make Amazon MSK a more suitable option.

---

## Kinesis Data Streams vs Kinesis Data Firehose

### Core Difference

Kinesis Data Streams is designed for custom stream ingestion and consumption.

Kinesis Data Firehose is a managed delivery service that collects streaming data and delivers it to supported destinations.

Firehose reduces the amount of custom consumer and delivery infrastructure required.

### Architecture Comparison

**Data Streams**

```mermaid
flowchart TD
    P[Producer]
    K[Kinesis Data Stream]
    C1[Custom Consumer]
    C2[Analytics Consumer]
    C3[Processing Consumer]

    P --> K
    K --> C1
    K --> C2
    K --> C3
```

**Data Firehose**

```mermaid
flowchart TD
    P[Producer]
    F[Kinesis Data Firehose]
    TRANSFORM[Optional Transformation]
    S3[(Amazon S3)]
    REDSHIFT[Amazon Redshift]
    OS[Amazon OpenSearch Service]

    P --> F
    F --> TRANSFORM
    TRANSFORM --> S3
    TRANSFORM --> REDSHIFT
    TRANSFORM --> OS
```

### Feature Comparison

| Feature | Data Streams | Data Firehose |
|---|---|---|
| Primary purpose | Stream ingestion and consumption | Managed delivery to destinations |
| Custom consumers | Yes | Not a general-purpose consumer API |
| Independent consumer checkpoints | Yes | No equivalent application checkpoint model |
| Record processing | Custom consumers and integrations | Optional managed transformation |
| Delivery batching | Application-controlled | Managed buffering and delivery |
| Replay | Within stream retention | Depends on destination and configured backup/recovery behavior |
| Typical use case | Real-time processing | Data delivery and archival |

### When to Choose Data Streams

- Custom real-time business processing.
- Multiple independent consumers.
- Checkpoint-based processing.
- Replay requirements.
- Custom partition-aware logic.

### When to Choose Firehose

- Delivering data to S3 or supported analytics destinations.
- Reducing custom delivery infrastructure.
- Managed buffering and delivery are sufficient.
- Complex consumer coordination is unnecessary.

### Combined Architecture

Kinesis Data Streams and Firehose can be used together.

```mermaid
flowchart TD
    P[Application Producers]
    K[Kinesis Data Stream]
    C[Real-Time Consumer]
    F[Kinesis Data Firehose]
    S3[(Amazon S3)]

    P --> K
    K --> C
    K --> F
    F --> S3
```

This allows one pipeline to support custom real-time processing and managed archival delivery.

### Interview Question

**Can Firehose replace Kinesis Data Streams?**

Only when the workload primarily requires managed delivery to supported destinations.

If applications need independent consumers, custom checkpoints, or stream replay, Data Streams is more appropriate.

---

## Kinesis Data Streams vs Amazon EventBridge

### Core Difference

EventBridge is an event bus designed for routing events between applications and AWS services.

Kinesis Data Streams is a retained, partitioned event stream designed for continuous ingestion and processing.

### Feature Comparison

| Feature | EventBridge | Kinesis Data Streams |
|---|---|---|
| Primary model | Event bus and routing | Partitioned event stream |
| Routing | Rule-based | Partition-key-based distribution |
| Filtering | Event patterns | Application filtering and supported integrations |
| Consumer progress | Target delivery behavior | Independent consumer checkpoints |
| Replay | Supported through event archive and replay when configured | Supported within stream retention |
| Ordering | No general global ordering guarantee | Within shard |
| Typical use case | Application integration and event routing | High-volume streaming and processing |

### When to Choose EventBridge

- Applications publish domain events to an event bus.
- Events must be routed to different AWS services.
- Rule-based filtering is important.
- Service-to-service integration is the main requirement.
- Event archive and replay capabilities meet the recovery needs.

Example:

An order service publishes `OrderCreated`. EventBridge routes it to separate targets based on event type and business attributes.

### When to Choose Kinesis

- Continuous high-volume ingestion is required.
- Consumers need independent checkpoints.
- Partition-level ordering matters.
- Stream processing and retained records are important.
- Consumers need to process records at different rates.

### Interview Question

**Should EventBridge replace Kinesis for a high-volume telemetry pipeline?**

Not automatically.

EventBridge is primarily an event-routing service. Kinesis is designed for continuous partitioned streaming.

Evaluate event volume, routing complexity, retention, replay, ordering, and processing requirements before selecting either service.

---

## Kinesis Data Streams vs Amazon Managed Service for Apache Flink

### Core Difference

Kinesis Data Streams transports and retains streaming records.

Amazon Managed Service for Apache Flink provides managed stream-processing capabilities using Apache Flink.

They solve different layers of a streaming architecture and are frequently used together.

### Architecture Comparison

```mermaid
flowchart TD
    P[Event Producers]
    K[Kinesis Data Stream]
    F[Flink Application]
    STATE[Managed Processing State]
    OUT[Kinesis Output Stream]
    S3[(Amazon S3)]

    P --> K
    K --> F
    F <--> STATE
    F --> OUT
    OUT --> S3
```

### Feature Comparison

| Feature | Kinesis Data Streams | Managed Service for Apache Flink |
|---|---|---|
| Primary responsibility | Stream ingestion and retention | Stateful stream processing |
| Partitioning | Shards | Parallel processing operators and source partitions |
| Stateful computation | Implemented by consumers | Native Flink state management |
| Windowing | Application-managed or external processing | Built-in event-time and processing-time windows |
| Aggregations | Custom consumer logic | Streaming aggregation operators |
| Checkpointing | Consumer progress management | Flink state and checkpoint mechanisms |
| Typical use case | Event transport | Complex real-time processing |

### When to Choose Kinesis Data Streams

Use it when the application needs to ingest, retain, distribute, and replay records.

### When to Choose Managed Service for Apache Flink

Use it when the workload requires:

- Stateful streaming computations.
- Event-time windows.
- Continuous aggregations.
- Complex event processing.
- Stateful transformations.
- Recovery of application processing state.

### Example

A clickstream system receives millions of events through Kinesis.

A Flink application can calculate:

- Active users per time window.
- Purchase conversion rates.
- Real-time transaction aggregates.
- Suspicious activity patterns.

The output can be written to another stream, database, or supported destination.

### Interview Question

**Does Kinesis provide windowed aggregations like Flink?**

Kinesis Data Streams itself is an ingestion and storage service. Windowed aggregations are implemented by consumers or stream-processing engines such as Apache Flink.

---

## Choosing the Right AWS Messaging Service

The correct service depends on the communication pattern and processing requirements.

### Decision Matrix

| Requirement | Recommended service |
|---|---|
| Distribute notifications to multiple subscribers | SNS |
| Asynchronous competing-consumer task processing | SQS |
| Retained event stream with independent consumers | Kinesis Data Streams |
| Managed delivery of streaming data to destinations | Kinesis Data Firehose |
| Kafka-compatible streaming platform on AWS | Amazon MSK |
| Rule-based event routing between AWS services | EventBridge |
| Stateful stream processing and windowed analytics | Managed Service for Apache Flink |

### Architecture Decision Flow

```mermaid
flowchart TD
    A[Choose Messaging Architecture] --> B{What is the primary requirement?}

    B -->|Competing worker tasks| SQS[Amazon SQS]
    B -->|Broadcast notifications| SNS[Amazon SNS]
    B -->|Rule-based event routing| EB[Amazon EventBridge]
    B -->|Continuous event streaming| STREAM{Need independent consumers and replay?}

    STREAM -->|Yes| KDS[Kinesis Data Streams]
    STREAM -->|Kafka compatibility| MSK[Amazon MSK]

    KDS --> PROCESS{Need complex stateful processing?}
    PROCESS -->|Yes| FLINK[Managed Service for Apache Flink]
    PROCESS -->|No| CUSTOM[Custom Consumers]

    B -->|Managed data delivery| FH[Kinesis Data Firehose]
```

### Practical Architecture Patterns

| Architecture requirement | Suggested design |
|---|---|
| Order processing with competing workers | SQS |
| Payment event broadcast | SNS with separate SQS queues |
| Real-time analytics | Kinesis Data Streams |
| Stream archival to S3 | Kinesis Data Firehose |
| Kafka-based microservices platform | Amazon MSK |
| AWS service integration | EventBridge |
| Real-time fraud detection | Kinesis Data Streams with Flink |
| High-volume telemetry ingestion | Kinesis Data Streams and Firehose |
| Independent event replay | Kinesis Data Streams or Kafka |
| Stateful streaming analytics | Managed Service for Apache Flink |

---

## Service Selection: Production Engineering Considerations

A service comparison should include more than feature availability.

### Throughput and Capacity

Evaluate:

- Average and peak records per second.
- Average and maximum record size.
- Traffic burst patterns.
- Partition-key distribution.
- Consumer processing capacity.
- Downstream system limits.

Kinesis shard capacity is not equivalent to application processing capacity. A stream can ingest records successfully while consumers fall behind.

### Ordering Requirements

Define the exact ordering requirement.

| Requirement | Design consideration |
|---|---|
| Global ordering | Requires explicit architectural coordination; not provided by ordinary partitioned streams |
| Per-account ordering | Use account-based partitioning |
| Per-order ordering | Use order ID as the partition key |
| No ordering requirement | Optimize partition distribution and parallelism |

Do not sacrifice throughput or parallelism for ordering guarantees that the business does not require.

### Reliability and Recovery

Evaluate:

- At-least-once processing behavior.
- Duplicate handling.
- Retry policies.
- DLQ or quarantine strategy.
- Retention period.
- Replay capability.
- Checkpoint recovery.
- Cross-Region disaster recovery.

A messaging service does not automatically provide exactly-once business processing across databases and external APIs.

### Security

Consider:

- IAM least privilege.
- Resource policies.
- Encryption at rest.
- TLS in transit.
- KMS key permissions.
- VPC endpoints where appropriate.
- Sensitive payload handling.
- Audit logging.

### Cost

Compare the complete architecture rather than only the service's base pricing.

Include:

- Ingestion and throughput charges.
- Retention.
- Enhanced fan-out.
- API requests.
- Data transfer.
- Consumer compute.
- Firehose delivery.
- Flink processing capacity.
- CloudWatch monitoring.
- S3 archival and retrieval.
- Operational overhead.

### High Availability and Disaster Recovery

Define:

- Availability requirements.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Regional failure behavior.
- Data replication requirements.
- Consumer recovery procedures.
- Replay and reconciliation mechanisms.

Do not assume that using a managed AWS service automatically provides the application's complete disaster recovery strategy.

---

## Common Service Selection Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using SQS as a broadcast mechanism | Consumers sharing one queue compete for messages | Use SNS fan-out with separate queues |
| Using SNS for retained stream replay | SNS is not a general-purpose event log | Use Kinesis or Kafka when replay is required |
| Choosing Kinesis for simple background jobs | Adds stream and checkpoint complexity | Use SQS for competing task workers |
| Choosing Kafka without Kafka requirements | Adds ecosystem and operational complexity | Evaluate Kinesis for AWS-native workloads |
| Assuming MSK and Kinesis are API-compatible | They use different APIs and consumer models | Plan migration at the application level |
| Using Firehose for custom consumer coordination | Firehose is a delivery service, not a general-purpose stream consumer API | Use Data Streams |
| Using EventBridge for every high-volume stream | Routing and streaming have different architectural requirements | Evaluate throughput and retention needs |
| Assuming Flink replaces Kinesis | Flink processes streams; it does not replace every ingestion requirement | Use them together where appropriate |
| Ignoring ordering requirements | Incorrect partitioning can break business sequencing | Define ordering scope before selecting partition keys |
| Comparing only service pricing | Compute, retention, networking, and operations are excluded | Compare total architecture cost |

## Interview Scenario Questions

### Scenario: A Service Must Notify Five Independent Microservices

**Question:** Would you choose Kinesis or SNS?

**Answer:** SNS is generally more appropriate when the primary requirement is to broadcast an event to multiple subscribers.

For reliable independent processing, use SNS with a separate SQS queue for each consumer.

Choose Kinesis when consumers also require retained stream records, independent checkpoints, and replay.

### Scenario: Multiple Workers Must Process Different Tasks

**Question:** Would you choose Kinesis or SQS?

**Answer:** SQS is generally the better choice.

It provides a natural competing-consumer model, visibility timeout, and DLQ integration.

Kinesis is more appropriate when the same event stream must be consumed independently by multiple applications.

### Scenario: An Analytics Platform Needs Historical Replay

**Question:** Would you choose SNS or Kinesis?

**Answer:** Kinesis is a better fit when replay within a configured retention period is required.

For longer-term replay, archive records to S3 and design a controlled replay process.

### Scenario: An Existing Kafka Platform Is Moving to AWS

**Question:** Would you choose Kinesis or Amazon MSK?

**Answer:** Amazon MSK is often a natural choice when Kafka API compatibility and existing Kafka ecosystem dependencies must be preserved.

Kinesis may be appropriate when the organization is willing to adapt producers, consumers, and operational workflows to AWS-native streaming APIs.

### Scenario: A Pipeline Needs Real-Time Windowed Aggregations

**Question:** Would you choose Kinesis or Flink?

**Answer:** They are complementary.

Kinesis provides stream ingestion and retention. Managed Service for Apache Flink provides stateful stream processing, event-time windows, and continuous aggregations.

### Scenario: A Platform Needs to Deliver Events to S3

**Question:** Would you choose Kinesis Data Streams or Firehose?

**Answer:** Firehose is generally appropriate when managed delivery to S3 is the primary requirement.

Use Data Streams when custom consumers, independent checkpoints, or stream replay are also required.

---

## Key Takeaways

- Kinesis Data Streams is a retained event-streaming service, SQS is a competing-consumer queue, and SNS is a publish-subscribe distribution service.
- Choose between Kinesis and Kafka based on API compatibility, ecosystem requirements, operational ownership, partitioning, and consumer behavior.
- Kinesis Data Firehose, EventBridge, and Managed Service for Apache Flink solve different architectural problems and can complement Kinesis rather than replace it.
- Evaluate ordering, replay, throughput, failure recovery, security, total cost, and downstream capacity before selecting a messaging service.
- The strongest architecture interview answers explain why a service fits the workload and identify the trade-offs and operational responsibilities it introduces.