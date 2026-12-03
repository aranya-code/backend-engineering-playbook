# 08- SNS vs SQS and Other Services

## Overview

Amazon Simple Notification Service (SNS) is a managed publish-subscribe messaging service used to distribute messages to multiple subscribers. Amazon Simple Queue Service (SQS) is a managed message queuing service used to buffer work and decouple producers from consumers.

Although SNS and SQS are frequently used together, they solve different architectural problems.

- SNS distributes events to multiple subscribers.
- SQS stores messages until consumers retrieve and process them.
- Amazon EventBridge routes events based on event content and rules.
- Amazon Kinesis Data Streams supports partitioned event streaming and replay within configured retention.
- Amazon Kinesis Data Firehose delivers streaming data to configured destinations.

Selecting the correct service depends on delivery requirements, ordering, consumer isolation, replay needs, routing complexity, throughput, and operational constraints.

## SNS vs SQS

### Core architectural difference

SNS follows a publisher-subscriber model. A publisher sends a message to a topic, and SNS distributes it to subscribed endpoints.

SQS follows a message-queue model. Producers send messages to a queue, and consumers retrieve them for processing.

<grid>
<grid-item>
  **SNS: Publish-subscribe**

  <AsyncImage query="Amazon SNS publish subscribe fanout architecture diagram AWS topic multiple subscribers" aspectRatio="5:4" width="100%" />
  <text color="secondary" size="xs">One published notification can be delivered independently to multiple subscribers.</text>
</grid-item>
<grid-item>
  **SQS: Message queue**

  <AsyncImage query="Amazon SQS producer queue competing consumers architecture diagram" aspectRatio="5:4" width="100%" />
  <text color="secondary" size="xs">Consumers compete to retrieve messages from a shared queue.</text>
</grid-item>
</grid>

### Feature comparison

| Feature | SNS | SQS |
|---|---|---|
| Messaging model | Publish-subscribe | Message queue |
| Primary purpose | Message distribution | Message buffering and processing |
| Message consumption | Push-based delivery to subscribers | Consumers poll the queue |
| Multiple consumers | Each subscription receives its own delivery | Consumers compete for messages |
| Message storage | Managed delivery and retry behavior; not a general-purpose consumer queue | Messages remain in the queue until deleted or expired |
| Message acknowledgment | Protocol-specific delivery acknowledgment | Consumer deletes message after processing |
| Standard delivery | At-least-once for Standard topics | At-least-once for Standard queues |
| Ordering | Best-effort ordering for Standard topics | Best-effort ordering for Standard queues |
| FIFO support | FIFO topics | FIFO queues |
| Filtering | Subscription filter policies | No equivalent native subscription filter policy |
| Dead-letter queues | Subscription DLQs for supported endpoints | Queue-level consumer DLQs |
| Long polling | Not applicable to topic subscription delivery | Supported |
| Visibility timeout | Not applicable to topic delivery | Supported |
| Common use case | Event broadcast | Background jobs and work distribution |

### When should you use SNS?

Use SNS when one event must be distributed to multiple independent consumers.

Examples:

- An order event must reach payment, inventory, and analytics services.
- A monitoring alert must notify multiple systems.
- A business event must trigger several independent workflows.
- Multiple downstream systems need notifications without coupling the publisher to their identities.

### When should you use SQS?

Use SQS when messages represent work that needs to be processed asynchronously.

Examples:

- Background image processing.
- Sending transactional emails.
- Processing payment reconciliation jobs.
- Handling API requests asynchronously.
- Buffering workloads during traffic spikes.

### Interview question

**Q: What is the fundamental difference between SNS and SQS?**

SNS distributes messages to subscribers using a publish-subscribe model. SQS stores messages in a queue for consumers to retrieve and process. SNS is primarily for distribution, while SQS is primarily for buffering and asynchronous work processing.

## SNS vs SQS: Message Delivery and Consumption

### SNS delivery model

SNS pushes notifications to configured subscription endpoints.

Supported subscription protocols include:

- Amazon SQS
- AWS Lambda
- HTTP/S
- Email
- SMS
- Mobile push
- Amazon Data Firehose

SNS handles delivery attempts according to the endpoint protocol and configured delivery behavior.

### SQS consumption model

SQS consumers retrieve messages using polling APIs.

The typical lifecycle is:

1. Producer sends a message.
2. SQS stores the message.
3. Consumer calls `ReceiveMessage`.
4. SQS temporarily hides the message using a visibility timeout.
5. Consumer processes the message.
6. Consumer calls `DeleteMessage` after successful processing.

### SQS visibility timeout

Visibility timeout prevents multiple consumers from processing the same message concurrently during normal processing.

However, it does not guarantee exactly-once processing. If the consumer fails before deleting the message, it becomes available again after the visibility timeout.

### Comparison

| Behavior | SNS | SQS |
|---|---|---|
| Delivery initiation | SNS pushes to subscribers | Consumer polls |
| Consumer controls retrieval timing | Limited by endpoint delivery behavior | Yes |
| Message visibility timeout | No | Yes |
| Explicit message deletion | Not applicable to SNS topic delivery | Required after successful processing |
| Consumer backlog | Depends on endpoint buffering | Queue depth is directly observable |
| Consumer retry | SNS delivery retry behavior | Message becomes visible again or is moved to a DLQ |

### Production consideration

SNS and SQS should often be combined when subscribers need independent buffering and controlled consumption.

## SNS + SQS: Fan-Out Architecture

### Why combine SNS and SQS?

SNS distributes an event to multiple subscribers, while each SQS queue provides independent buffering for its consumer.

This architecture is useful when multiple microservices need the same event but process it at different speeds.

### Example: E-commerce order processing

When an order is created:

- Payment Service processes payment.
- Inventory Service reserves stock.
- Notification Service sends confirmation.
- Analytics Service updates reporting data.

Each service must receive its own copy of the event.

### Architecture

```mermaid
flowchart TD
    API[Order API] --> DB[(PostgreSQL)]
    DB --> OUTBOX[Transactional Outbox]
    OUTBOX --> PUB[Outbox Publisher]
    PUB --> SNS[SNS Topic: order-events]

    SNS --> Q1[SQS Payment Queue]
    SNS --> Q2[SQS Inventory Queue]
    SNS --> Q3[SQS Notification Queue]
    SNS --> Q4[SQS Analytics Queue]

    Q1 --> P[Payment Service]
    Q2 --> I[Inventory Service]
    Q3 --> N[Notification Service]
    Q4 --> A[Analytics Service]
```

### Advantages

- Independent consumer processing.
- Separate queue retention and retry configuration.
- Consumer-specific scaling.
- Failure isolation.
- Independent DLQs.
- New consumers can be added without modifying the publisher.

### Limitations

- More infrastructure resources to manage.
- Each subscription has its own delivery and failure behavior.
- Duplicate delivery must be handled by consumers.
- Message schemas must remain compatible across subscribers.
- SNS delivery success does not prove downstream business completion.

### When not to use SNS + SQS

Avoid introducing SNS when:

- There is only one consumer and no need for broadcast distribution.
- A simple SQS queue adequately solves the problem.
- The workload requires a streaming platform with replay and partitioned consumption.
- Complex event routing and governance are better handled by EventBridge.

### Interview question

**Q: Why is SNS + SQS a common microservices architecture?**

SNS provides event broadcast, while SQS gives each consumer independent buffering, retry behavior, and scaling. It prevents one slow consumer from directly controlling the processing rate of other consumers.

## SNS vs EventBridge

### What is Amazon EventBridge?

Amazon EventBridge is a serverless event bus that routes events from event sources to targets based on configurable rules.

It supports event pattern matching, multiple event buses, AWS service integrations, partner integrations, and custom application events.

### Architectural difference

SNS is primarily a pub/sub distribution service. EventBridge provides event routing based on event content and routing rules.

### Comparison

| Feature | SNS | EventBridge |
|---|---|---|
| Primary purpose | Pub/sub distribution | Event routing |
| Routing mechanism | Topic subscriptions and filter policies | Event patterns and rules |
| Event sources | Applications and supported AWS integrations | AWS services, SaaS partners, and custom applications |
| Filtering | Subscription filter policies | Event patterns |
| Targets | SQS, Lambda, HTTP/S, email, SMS, Firehose, and others | AWS services and supported API destinations |
| Event structure | Publisher-defined message and attributes | Structured event envelope |
| Schema registry | Not a core SNS feature | EventBridge Schema Registry |
| Replay | No general-purpose topic replay | Archive and replay support |
| Cross-account routing | Resource policies and subscription configuration | Event bus policies and supported cross-account routing |
| FIFO | FIFO topics | No FIFO event bus equivalent |

### Example: SNS routing

A publisher sends an event to an SNS topic.

Subscribers use filter policies to determine whether they should receive it.

```mermaid
flowchart TD
    P[Order Service] --> SNS[SNS Topic]
    SNS -->|order.created| Q1[SQS Payment]
    SNS -->|order.cancelled| Q2[SQS Notification]
    SNS -->|All matching events| Q3[SQS Analytics]
```

### Example: EventBridge routing

A publisher sends an event to an event bus.

Rules evaluate event content and route matching events to targets.

```mermaid
flowchart TD
    P[Order Service] --> EB[EventBridge Event Bus]

    EB --> R1{Payment Rule}
    EB --> R2{Cancellation Rule}
    EB --> R3{Analytics Rule}

    R1 --> Q1[SQS Payment]
    R2 --> L1[Lambda Cancellation Handler]
    R3 --> Q3[SQS Analytics]
```

### When should you use SNS?

Choose SNS when:

- A topic-based broadcast model is sufficient.
- Subscribers need independent notification delivery.
- Direct delivery to supported endpoints is useful.
- SNS FIFO capabilities are required.
- The routing requirements are relatively simple.

### When should you use EventBridge?

Choose EventBridge when:

- Events need complex content-based routing.
- Multiple AWS services and SaaS integrations are involved.
- Event buses should separate application domains.
- Event schemas need centralized discovery and governance.
- Event archiving and replay are important.

### Can SNS and EventBridge be used together?

Yes. They solve different problems and can be combined.

For example, EventBridge can route business events to SNS when multiple subscribers need notifications, while SNS handles fan-out to independent endpoints.

### Interview question

**Q: Why would you choose EventBridge over SNS?**

EventBridge is preferable when event-pattern routing, event buses, AWS and SaaS integrations, schema discovery, or archive-and-replay capabilities are central requirements. SNS is a simpler fit for topic-based fan-out.

## SNS vs Kinesis Data Streams

### What is Kinesis Data Streams?

Amazon Kinesis Data Streams is a managed streaming service that stores ordered records in shards and allows multiple consumers to process a continuous stream.

It is designed for high-volume streaming workloads, partitioned processing, and replay within the configured retention period.

### Architectural difference

SNS distributes notifications to subscribers. Kinesis Data Streams stores records in a stream that consumers read using stream-processing interfaces.

### Comparison

| Feature | SNS | Kinesis Data Streams |
|---|---|---|
| Primary purpose | Message distribution | Event streaming |
| Data model | Notifications | Ordered records |
| Storage | Not a general-purpose replayable event log | Retained stream records |
| Ordering | Standard: best effort; FIFO: within message groups | Within a shard |
| Consumer model | Push-based subscriptions | Pull-based or enhanced fan-out consumers |
| Replay | No general-purpose topic replay | Supported within retention |
| Partitioning | FIFO message groups where applicable | Partition keys and shard hash ranges |
| Multiple consumers | Independent subscriptions | Multiple registered consumers |
| Checkpointing | Endpoint-specific | Consumer-managed or KCL-managed |
| Typical use case | Application event distribution | Real-time data streaming and analytics |

### Example Kinesis architecture

```mermaid
flowchart TD
    P[Application Producers] --> K[Kinesis Data Stream]
    K --> C1[Real-time Analytics]
    K --> C2[Fraud Detection]
    K --> C3[Stream Processing]
    K --> S3[S3 Archive]
```

### When should you use SNS?

Use SNS for application notifications and event distribution where independent subscriber delivery is the primary requirement.

### When should you use Kinesis Data Streams?

Use Kinesis when:

- Records must be retained for replay.
- Multiple stream consumers need independent progress.
- Partitioned ordering is important.
- Continuous event ingestion is required.
- Real-time analytics or stream processing is needed.

### Important distinction: SNS FIFO vs Kinesis ordering

SNS FIFO provides ordering within a message group.

Kinesis provides ordering within a shard.

Neither provides unrestricted global ordering across all independent groups or shards.

### Interview question

**Q: Can SNS replace Kinesis Data Streams?**

Not generally. SNS is designed for notification distribution, whereas Kinesis provides retained, partitioned streaming data with consumer checkpointing and replay capabilities.

## SNS vs Amazon Kinesis Data Firehose

### What is Kinesis Data Firehose?

Amazon Data Firehose is a managed service for delivering streaming data to supported destinations such as Amazon S3, Amazon Redshift, OpenSearch Service, and other configured targets.

It handles buffering and delivery to configured destinations.

### Comparison

| Feature | SNS | Data Firehose |
|---|---|---|
| Primary purpose | Pub/sub messaging | Managed streaming data delivery |
| Consumer model | Subscribers | Configured delivery destinations |
| Message routing | Topic subscriptions and filtering | Delivery configuration and transformations |
| Data retention | Not a general-purpose event archive | Buffering before destination delivery |
| Replay | No general-purpose replay | Depends on destination and retained source data |
| Typical use case | Microservice notifications | Data ingestion and delivery pipelines |

### Example architecture

```mermaid
flowchart TD
    P[Application Events] --> SNS[SNS Topic]
    SNS --> Q[SQS Operational Consumer]
    SNS --> FH[Data Firehose]
    FH --> S3[S3 Data Lake]
```

### When should you use Data Firehose?

Use it when the primary requirement is to deliver streaming records into analytics or storage destinations with managed buffering and delivery.

### When should you use SNS?

Use SNS when independent subscribers need notifications or application events.

### Interview question

**Q: Is Data Firehose a replacement for SNS?**

No. Data Firehose is optimized for managed delivery of streaming data to destinations. SNS is optimized for distributing notifications to subscribers.

## SNS vs Amazon MQ

### What is Amazon MQ?

Amazon MQ is a managed message broker service supporting Apache ActiveMQ and RabbitMQ.

It is useful when applications require traditional broker protocols and messaging patterns.

### Comparison

| Feature | SNS | Amazon MQ |
|---|---|---|
| Architecture | Managed pub/sub service | Managed message broker |
| Protocols | AWS SNS APIs and subscription protocols | Broker-supported protocols |
| Messaging patterns | Topic-based pub/sub and supported integrations | Queues, topics, routing, and broker-specific features |
| Broker administration | AWS manages service infrastructure | AWS manages broker infrastructure; broker configuration remains relevant |
| Application integration | AWS SDK and supported endpoints | AMQP, MQTT, OpenWire, and other supported protocols depending on engine |
| Typical use case | AWS-native event distribution | Existing broker-based applications and protocol compatibility |

### When should you use SNS?

Choose SNS for AWS-native pub/sub architectures that do not require a traditional message broker protocol.

### When should you use Amazon MQ?

Choose Amazon MQ when:

- Migrating an existing ActiveMQ or RabbitMQ workload.
- Existing applications depend on broker-specific features.
- Protocol compatibility is required.
- Broker semantics and topology are important to the application.

### Interview question

**Q: Why would a company choose Amazon MQ instead of SNS?**

An organization may already use RabbitMQ or ActiveMQ and depend on broker-specific protocols, routing, acknowledgments, or application integrations. Amazon MQ can reduce migration effort while providing managed broker infrastructure.

## SNS vs Apache Kafka and Amazon MSK

### What is Apache Kafka?

Apache Kafka is a distributed event-streaming platform based on topics, partitions, producers, and consumers.

Amazon Managed Streaming for Apache Kafka (Amazon MSK) provides managed Kafka infrastructure on AWS.

### Architectural difference

SNS distributes notifications to subscribers.

Kafka stores records in partitioned topics, and consumers track their own offsets to control processing progress.

### Comparison

| Feature | SNS | Kafka / Amazon MSK |
|---|---|---|
| Primary purpose | Pub/sub distribution | Distributed event streaming |
| Data retention | Not a general-purpose retained log | Configurable topic retention |
| Consumer progress | Endpoint-specific | Consumer offsets |
| Replay | No general-purpose replay | Supported within retained data |
| Ordering | FIFO message groups where applicable | Within partitions |
| Consumer groups | Not a Kafka-style concept | Native consumer groups |
| Partitioning | FIFO message groups | Topic partitions |
| Operations | Fully managed SNS service | Kafka cluster and topic operations, with MSK managing infrastructure |
| Protocol | AWS SNS API | Kafka protocol |
| Typical use case | Notifications and service integration | Event streaming and data pipelines |

### Kafka architecture

```mermaid
flowchart TD
    P1[Producer A] --> K[Kafka Topic]
    P2[Producer B] --> K

    K --> P1A[Partition 0]
    K --> P2A[Partition 1]
    K --> P3A[Partition 2]

    P1A --> CG1[Consumer Group A]
    P2A --> CG1
    P3A --> CG1

    P1A --> CG2[Consumer Group B]
    P2A --> CG2
    P3A --> CG2
```

### When should you use SNS?

Use SNS when the main requirement is distributing notifications to multiple subscribers without operating a streaming platform.

### When should you use Kafka or MSK?

Use Kafka when:

- Event history and replay are important.
- Multiple consumer groups need independent offsets.
- High-volume partitioned event streaming is required.
- Stream processing and data pipelines are central to the architecture.
- Existing systems depend on the Kafka ecosystem.

### Can SNS and Kafka be combined?

Yes.

For example, SNS can distribute application notifications to operational services while a separate ingestion pipeline publishes events to Kafka for analytics and long-term processing.

### Interview question

**Q: What is the main difference between SNS and Kafka?**

SNS provides managed notification distribution. Kafka provides a retained, partitioned event log where consumers control their own offsets and can replay retained records.

## SNS vs AWS Lambda Asynchronous Invocation

### Scenario

A backend service needs to trigger a Lambda function asynchronously.

Should it publish to SNS or invoke Lambda directly?

### Direct Lambda asynchronous invocation

A producer invokes Lambda using the asynchronous invocation mode.

Lambda accepts the event into its internal asynchronous processing system and handles retries according to its asynchronous invocation configuration.

### SNS-to-Lambda integration

The producer publishes to SNS, and Lambda subscribes to the topic.

SNS distributes the notification to Lambda and other subscribers.

### Comparison

| Feature | SNS to Lambda | Direct asynchronous Lambda invocation |
|---|---|---|
| Primary purpose | Fan-out to subscribers | Trigger one Lambda asynchronously |
| Multiple subscribers | Supported | Not provided by a single invocation |
| Routing | SNS topic and filter policies | Application-controlled invocation |
| Delivery management | SNS subscription delivery behavior | Lambda asynchronous invocation behavior |
| Additional subscribers | Can be added to topic | Requires additional producer logic or another routing layer |
| Typical use case | One event triggers multiple handlers | One producer triggers one Lambda workflow |

### Example architecture

```mermaid
flowchart TD
    P[Order Service] --> SNS[SNS Topic]
    SNS --> L1[Payment Lambda]
    SNS --> L2[Notification Lambda]
    SNS --> Q[SQS Analytics Queue]
```

### When should you use SNS-to-Lambda?

Use it when an event must trigger multiple Lambda functions or other subscribers.

### When should you invoke Lambda directly?

Use direct asynchronous invocation when one application needs to trigger one Lambda function and does not require SNS-based fan-out.

### Production consideration

Both paths have their own retry and failure-handling configurations. Do not assume that SNS subscription delivery retries and Lambda asynchronous execution retries are interchangeable.

## SNS Standard vs SNS FIFO vs SQS FIFO

### Comparison

| Feature | SNS Standard | SNS FIFO | SQS FIFO |
|---|---|---|---|
| Messaging model | Pub/sub | FIFO pub/sub | FIFO queue |
| Ordering | Best effort | Within message groups | Within message groups |
| Duplicate handling | Duplicates possible | Bounded deduplication | Bounded deduplication |
| Message groups | No | Yes | Yes |
| Multiple subscribers | Yes | Yes | Not as broadcast subscriptions |
| Consumer model | Push to subscribers | Push to compatible subscribers | Consumers poll |
| Typical use case | High-scale event broadcast | Ordered event broadcast | Ordered work processing |

### Important design distinction

SNS FIFO and SQS FIFO solve different parts of an ordered messaging architecture.

SNS FIFO distributes ordered messages to compatible FIFO subscribers.

SQS FIFO buffers and exposes ordered messages to consumers.

A common architecture is:

```mermaid
flowchart TD
    P[Publisher] --> SNS[SNS FIFO Topic]
    SNS --> Q1[SQS FIFO Queue A]
    SNS --> Q2[SQS FIFO Queue B]
    Q1 --> W1[Consumer A]
    Q2 --> W2[Consumer B]
```

### Production considerations

- Use stable message group IDs based on business entities.
- Keep message group distribution balanced.
- Use stable deduplication IDs for publisher retries.
- Ensure consumers remain idempotent.
- Understand the effect of poison messages on FIFO processing.
- Do not assume ordering across separate message groups.

## Service Selection Decision Matrix

The following table summarizes common architectural requirements.

| Requirement | Recommended service |
|---|---|
| Broadcast an event to multiple independent subscribers | SNS |
| Distribute events with independent durable consumer queues | SNS + SQS |
| Process background jobs using competing workers | SQS |
| Route events using complex event patterns | EventBridge |
| Retain and replay partitioned event streams | Kinesis Data Streams |
| Deliver streaming records to data destinations | Kinesis Data Firehose |
| Use existing AMQP or broker-based applications | Amazon MQ |
| Build a Kafka-compatible streaming platform | Amazon MSK |
| Trigger one Lambda asynchronously | Lambda asynchronous invocation |
| Ordered notification broadcast | SNS FIFO |
| Ordered background work | SQS FIFO |

### Architecture decision flow

```mermaid
flowchart TD
    A[Messaging Requirement] --> B{Need broadcast to multiple subscribers?}

    B -->|Yes| C{Need independent durable queues?}
    C -->|Yes| D[SNS + SQS]
    C -->|No| E[SNS]

    B -->|No| F{Need competing consumers?}
    F -->|Yes| G[SQS]

    F -->|No| H{Need content-based event routing?}
    H -->|Yes| I[EventBridge]

    H -->|No| J{Need retained event streaming?}
    J -->|Yes| K[Kinesis Data Streams or Kafka]
    J -->|No| L{Need traditional broker compatibility?}
    L -->|Yes| M[Amazon MQ]
    L -->|No| N[Evaluate Direct Service Integration]
```

## Production Architecture Considerations

### Reliability

Select the service based on the failure boundary that needs to be isolated.

| Requirement | Recommendation |
|---|---|
| Reliable database-to-event publication | Transactional outbox |
| Independent consumer retry | Separate SQS queues |
| Failed notification delivery | SNS subscription DLQ where supported |
| Failed queue processing | SQS consumer DLQ |
| Duplicate protection | Durable idempotency |
| Event replay | Kinesis, Kafka, EventBridge archive, or application event archive as appropriate |
| Ordered processing | SNS FIFO and SQS FIFO, or partitioned streaming |

### Scalability

- Scale SQS consumers based on backlog and message age.
- Use SNS filtering to reduce unnecessary deliveries.
- Avoid creating unnecessary topics and subscriptions.
- Understand service quotas and request increases before peak traffic.
- Use bounded consumer concurrency.
- Protect downstream databases and APIs from traffic spikes.
- Use FIFO message groups carefully to avoid hot groups.

### Security

- Apply least-privilege IAM policies.
- Restrict topic and queue resource policies.
- Use KMS encryption where required.
- Validate SNS HTTP/S signatures.
- Protect sensitive event data.
- Restrict cross-account access.
- Audit configuration changes with CloudTrail.

### Observability

Monitor each messaging boundary independently.

| Component | Important signals |
|---|---|
| SNS | Published messages, delivery failures, filtered notifications |
| SQS | Visible messages, in-flight messages, oldest-message age |
| EventBridge | Failed invocations and target delivery behavior |
| Kinesis | Incoming records, throttling, iterator age |
| Kafka | Consumer lag, broker health, partition availability |
| Application | Processing latency, failures, duplicates, business completion |

### Cost considerations

Messaging costs depend on request volume, payload size, number of subscribers, polling behavior, delivery destinations, retention, and data transfer.

Consider:

- SNS publication and delivery request volume.
- SQS request volume and long polling.
- Number of SNS subscriptions.
- EventBridge event ingestion and target invocations.
- Kinesis shard or on-demand capacity and retention.
- Kafka broker infrastructure and storage.
- Data Firehose ingestion and destination costs.

For SNS fan-out, one published message can produce multiple subscription deliveries. Estimate downstream delivery volume rather than calculating cost only from publisher requests.

## Common Service Selection Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using SNS as a work queue | No SQS-style consumer polling and visibility timeout | Use SQS for durable work processing |
| Using one SQS queue for broadcast | Consumers compete instead of receiving independent copies | Use SNS with one queue per consumer |
| Choosing EventBridge for every simple notification | Adds routing infrastructure that may not be needed | Use SNS for straightforward fan-out |
| Using SNS for retained event history | SNS is not a general-purpose replayable event log | Use Kinesis, Kafka, or a durable event archive |
| Treating SNS FIFO as global ordering | Ordering is scoped to message groups | Design message groups around business entities |
| Replacing Kafka with SNS without reviewing replay needs | Consumer offset and replay behavior are lost | Evaluate retention and consumer progress requirements |
| Assuming all services provide the same retry semantics | Retry ownership differs by service | Design retries around each delivery boundary |
| Ignoring downstream capacity | Producers can overwhelm subscribers | Buffer with SQS and apply backpressure |
| Using multiple services without clear ownership | Increases operational complexity | Introduce services only for explicit requirements |

## Senior-Level Interview Questions

### Q: When would you use SNS instead of SQS?

Use SNS when one published event must reach multiple independent subscribers. Use SQS when consumers need to retrieve and process work from a durable queue.

### Q: Why is SNS + SQS better than SNS alone for many microservice architectures?

SQS adds independent buffering, visibility timeout, consumer-controlled acknowledgment, and consumer DLQ support. It prevents downstream processing speed from being directly coupled to SNS delivery.

### Q: Can multiple consumers read the same SQS message independently?

Not from the same queue as independent broadcast subscribers. Consumers compete for messages. Use separate queues when every consumer must receive its own copy.

### Q: When would you choose EventBridge instead of SNS?

Choose EventBridge when event-pattern routing, event buses, integrations, schema discovery, or archive-and-replay capabilities are important. Choose SNS for straightforward topic-based notification distribution.

### Q: Can SNS replace Kafka?

SNS cannot generally replace Kafka when retained event history, consumer offsets, replay, and partitioned stream processing are required. SNS is a notification distribution service rather than a retained event log.

### Q: What is the difference between SNS FIFO and SQS FIFO?

SNS FIFO distributes ordered notifications to compatible subscribers, while SQS FIFO provides ordered queue-based consumption. Combining them supports ordered fan-out with independent consumer queues.

### Q: When should you choose Amazon MQ over SNS?

Choose Amazon MQ when existing applications require traditional broker protocols or broker-specific messaging capabilities such as those provided by ActiveMQ or RabbitMQ.

### Q: Can SNS and EventBridge coexist?

Yes. EventBridge can perform event routing and SNS can distribute selected events to multiple subscribers. The combination is useful when routing and broadcast requirements are both present.

### Q: Which service should be used for real-time analytics?

The answer depends on the processing model. Kinesis Data Streams or Kafka are appropriate for retained partitioned streams and continuous processing. EventBridge can route events to analytics targets, while Data Firehose is suitable for managed delivery to storage and analytics destinations.

### Q: How would you choose between SNS + SQS and Kinesis?

Use SNS + SQS for event broadcast with independent durable work queues. Use Kinesis when retained streaming records, partitioned ordering, multiple consumer progress positions, and replay are core requirements.

## Key Takeaways

- SNS distributes notifications, while SQS buffers work for competing consumers; combine them when multiple independent services need durable copies of the same event.
- EventBridge is suited to event-pattern routing and integrations, while Kinesis and Kafka are suited to retained, partitioned event streaming.
- Data Firehose focuses on managed delivery to configured data destinations, and Amazon MQ supports traditional broker-based application requirements.
- Select services based on delivery semantics, ordering, replay, consumer isolation, operational complexity, and downstream capacity rather than popularity.
- In production, design idempotency, retries, DLQs, security, monitoring, and disaster recovery around each service boundary.