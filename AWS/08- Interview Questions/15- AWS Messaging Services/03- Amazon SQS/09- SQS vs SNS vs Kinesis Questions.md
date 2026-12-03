# 09- SQS vs SNS vs Kinesis Questions

## Overview

Amazon Simple Queue Service (SQS), Amazon Simple Notification Service (SNS), and Amazon Kinesis are AWS messaging and streaming services used to build distributed, asynchronous, and event-driven architectures.

Although these services can participate in similar architectures, they solve different messaging problems.

- **Amazon SQS:** Message queuing and workload distribution between producers and consumers.
- **Amazon SNS:** Pub/sub messaging and event fan-out to multiple subscribers.
- **Amazon Kinesis Data Streams:** Real-time event streaming with ordered records within shards and replay through retained data.

Selecting the correct service affects application architecture, message delivery behavior, ordering, throughput, replay capabilities, operational complexity, and cost.

A common production architecture combines these services rather than choosing only one.

For example, an order service can publish an event to SNS, SNS can distribute it to multiple SQS queues, and a Kinesis stream can capture events for real-time analytics.

## Core Messaging Models

Understanding the messaging model is more important than memorizing individual AWS service features.

### Point-to-point messaging

Point-to-point messaging distributes messages from producers to consumers through a queue.

Multiple consumers can compete for messages from the same queue.

```mermaid
flowchart LR
    A[Producer] --> B[SQS Queue]
    B --> C[Consumer 1]
    B --> D[Consumer 2]
    B --> E[Consumer 3]
```

Each message is generally processed by one consumer at a time, although at-least-once delivery means duplicate processing is possible.

**Typical use cases:**

- Background jobs.
- Order processing.
- Email delivery.
- Image processing.
- Asynchronous API operations.
- Task distribution across worker pools.

### Publish/subscribe messaging

Publish/subscribe allows one publisher to distribute an event to multiple independent subscribers.

```mermaid
flowchart TD
    A[Publisher] --> B[SNS Topic]
    B --> C[Subscriber 1]
    B --> D[Subscriber 2]
    B --> E[Subscriber 3]
```

Each subscriber receives its own notification or message delivery.

**Typical use cases:**

- Event notifications.
- Microservice fan-out.
- Application alerts.
- Multiple independent business workflows.
- Broadcasting domain events.

### Event streaming

Event streaming stores an ordered sequence of records that consumers can read and process.

```mermaid
flowchart LR
    A[Event Producers] --> B[Kinesis Data Stream]
    B --> C[Consumer Group A]
    B --> D[Consumer Group B]
    B --> E[Analytics Consumer]
```

Consumers maintain positions in the stream and can read retained records again.

**Typical use cases:**

- Clickstream processing.
- Real-time analytics.
- Application telemetry.
- IoT event ingestion.
- Transaction event processing.
- Continuous data pipelines.

## SQS vs SNS vs Kinesis

### High-level comparison

| Feature | Amazon SQS | Amazon SNS | Amazon Kinesis Data Streams |
|---|---|---|---|
| Primary model | Message queue | Publish/subscribe | Event streaming |
| Communication | Point-to-point | One-to-many | Stream-based |
| Consumer behavior | Polling or managed integrations | Push delivery to subscribers | Consumers read records |
| Message retention | Up to 14 days | Not a general-purpose retained event log | Configurable stream retention |
| Message ordering | FIFO queues support ordering within message groups | FIFO topics support ordering within message groups under supported configurations | Ordering within a shard |
| Replay | No general-purpose offset-based replay | No general-purpose subscriber offset replay | Supported within retention |
| Independent consumers | Usually separate queues for independent processing | Multiple subscriptions | Independent consumer applications or consumer groups |
| Throughput model | Managed queue throughput | Managed notification delivery | Shard-based or on-demand stream capacity |
| Message acknowledgement | Delete message after processing | Subscriber-specific delivery acknowledgement | Consumer checkpoint or sequence position |
| Typical use case | Background processing | Event fan-out | Real-time event processing |

### Architectural differences

| Requirement | Suitable service |
|---|---|
| Distribute background jobs | SQS |
| Send an event to multiple services | SNS |
| Replay historical events within retention | Kinesis |
| Buffer work during traffic spikes | SQS |
| Broadcast notifications | SNS |
| Process continuous telemetry | Kinesis |
| Maintain independent subscriber delivery | SNS with separate SQS subscriptions |
| Maintain ordered processing per entity | SQS FIFO or Kinesis partitioning, depending on requirements |
| Build real-time analytics pipelines | Kinesis |
| Decouple microservice workloads | SQS |
| Route events to multiple destinations | SNS or EventBridge, depending on routing requirements |

## Amazon SQS

### What is SQS?

Amazon Simple Queue Service is a fully managed message queue that decouples producers from consumers.

A producer sends a message to a queue. Consumers retrieve messages, process them, and delete them after successful processing.

SQS supports two queue types:

- Standard queues.
- FIFO queues.

### How SQS works

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS
    participant C as Consumer

    P->>Q: SendMessage
    Q-->>P: MessageId
    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    Note over Q: Message becomes invisible
    C->>C: Process Message
    C->>Q: DeleteMessage
    Q-->>C: Success
```

SQS temporarily hides a received message using the visibility timeout.

The message is permanently removed from the queue after successful deletion.

If the consumer fails before deleting it, the message can become visible again.

### Delivery semantics

Standard queues provide at-least-once delivery.

FIFO queues provide ordering within message groups and deduplication capabilities.

Neither queue type should be treated as providing exactly-once business processing.

A consumer can successfully perform a business operation and crash before deleting the message. The message may then be delivered again.

Idempotency is therefore essential.

### When to use SQS

Use SQS when:

- Producers and consumers must be independently scalable.
- Work should be processed asynchronously.
- Temporary downstream failures must not block producers.
- Consumers need controlled workload distribution.
- Messages should remain available until processed or expired.
- Application-level event replay is not a primary requirement.

### Advantages

- Managed infrastructure.
- Durable message storage.
- Visibility timeout and retry behavior.
- Dead-letter queue support.
- Standard and FIFO queue options.
- Integration with Lambda, ECS, and other AWS services.
- Low operational overhead.

### Limitations

- No general-purpose event replay using consumer offsets.
- Standard queues do not guarantee strict ordering.
- Consumers must handle duplicate delivery.
- Message retention is limited to 14 days.
- Consumers need polling or a managed polling integration.

### Example: SQS producer with Python

```python
import json
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders-queue"
)


def publish_order_event(event: dict) -> str:
    response = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(event)
    )

    return response["MessageId"]
```

### Example: SQS consumer with Python

```python
import json
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders-queue"
)


def process_order(event: dict) -> None:
    print(f"Processing order: {event['order_id']}")


def consume_messages() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20
    )

    for message in response.get("Messages", []):
        try:
            event = json.loads(message["Body"])

            process_order(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"]
            )

        except Exception:
            # Leave failed messages for retry and DLQ handling.
            raise
```

Production consumers should isolate failures per message, implement idempotency, and avoid allowing one failed message to terminate processing of unrelated messages in a batch.

## Amazon SNS

### What is SNS?

Amazon Simple Notification Service is a managed publish/subscribe messaging service.

A publisher sends a message to an SNS topic. SNS distributes that message to configured subscribers.

Subscribers can include:

- SQS queues.
- AWS Lambda functions.
- HTTP or HTTPS endpoints.
- Email endpoints.
- SMS destinations.
- Other supported AWS destinations.

### How SNS works

```mermaid
sequenceDiagram
    participant P as Publisher
    participant T as SNS Topic
    participant S1 as SQS Subscription
    participant S2 as Lambda Subscription
    participant S3 as HTTPS Endpoint

    P->>T: Publish Event
    T->>S1: Deliver Message
    T->>S2: Invoke Function
    T->>S3: HTTP Delivery
    S1-->>T: Delivery Result
    S2-->>T: Delivery Result
    S3-->>T: Delivery Result
```

SNS manages delivery attempts according to the delivery protocol and configured retry behavior.

For supported subscriptions, delivery failures can be routed to a subscription-specific dead-letter queue.

### When to use SNS

Use SNS when:

- One event must reach multiple independent consumers.
- Services need event notifications.
- A publisher should not know subscriber implementations.
- Event fan-out is required.
- Multiple downstream systems need the same business event.

### Advantages

- Managed pub/sub infrastructure.
- Multiple subscriber types.
- Fan-out delivery.
- Message filtering for supported subscription protocols.
- Integration with SQS and Lambda.
- Standard and FIFO topic options.

### Limitations

- SNS is not a general-purpose event log.
- Subscribers do not maintain replayable stream offsets.
- Delivery behavior depends on subscription protocol.
- Subscriber failures require appropriate retry and dead-letter configuration.
- Delivery to an endpoint does not guarantee completion of its business workflow.

### Example: Publishing an event to SNS

```python
import json
import boto3

sns = boto3.client(
    "sns",
    region_name="ap-south-1"
)

TOPIC_ARN = (
    "arn:aws:sns:ap-south-1:"
    "123456789012:order-events"
)


def publish_order_event(event: dict) -> str:
    response = sns.publish(
        TopicArn=TOPIC_ARN,
        Message=json.dumps(event),
        Subject="Order Created"
    )

    return response["MessageId"]
```

### Example: SNS subscription architecture

Suppose an order service publishes an `order.created` event.

The event must be consumed by:

- Inventory service.
- Notification service.
- Analytics service.

Instead of publishing three separate messages from the order service, publish once to an SNS topic.

Each service subscribes through its own SQS queue.

## Amazon Kinesis Data Streams

### What is Kinesis Data Streams?

Amazon Kinesis Data Streams is a managed real-time streaming service designed to ingest and distribute continuous event records.

Unlike SQS, which manages a queue of messages for processing, Kinesis maintains a retained sequence of records that consumers can read using sequence positions.

Kinesis Data Streams organizes records into shards or uses on-demand capacity mode.

### Core components

| Component | Responsibility |
|---|---|
| Stream | Logical collection of records |
| Shard | Unit of capacity and ordered record storage |
| Partition key | Determines the shard assignment |
| Sequence number | Identifies a record's position within a shard |
| Producer | Publishes records |
| Consumer | Reads and processes records |
| Checkpoint | Stores consumer progress |

### How Kinesis works

```mermaid
flowchart TD
    A[Producers] --> B[Kinesis Data Stream]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]
    C --> F[Consumer Application]
    D --> F
    E --> F
    F --> G[Checkpoint Store]
    F --> H[Analytics or Database]
```

A producer writes records to a stream.

Kinesis assigns each record to a shard based on its partition key or explicit shard selection where supported.

Consumers read records from shards and checkpoint their progress.

### Ordering

Kinesis guarantees ordering within a shard.

Records with the same partition key are mapped to the same shard under the normal partition-key distribution model.

This makes partition-key selection an important architectural decision.

For example:

```text
PartitionKey = customer_id
```

Events for the same customer are routed to the same shard, preserving their order within that shard.

However, a poorly distributed partition key can create a hot shard.

### Retention and replay

Kinesis retains records for a configurable period.

Consumers can read records again within the retention window by selecting an appropriate starting position.

This is useful for:

- Reprocessing historical events.
- Recovering from consumer failures.
- Running new analytics consumers.
- Rebuilding downstream projections.

Retention should be selected based on recovery and replay requirements, storage cost, and compliance needs.

### When to use Kinesis

Use Kinesis when:

- Continuous event ingestion is required.
- Consumers need replayable records.
- Real-time analytics are important.
- Multiple independent applications need to read the same stream.
- Ordering within partitions is required.
- Event throughput is high and sustained.

### Advantages

- Retained event records.
- Replay within the configured retention period.
- Ordering within shards.
- Multiple independent consumers.
- Integration with real-time analytics and AWS data services.
- Managed and on-demand capacity options.

### Limitations

- Shard capacity and partition distribution require consideration.
- Consumer checkpointing must be managed.
- Hot partitions can reduce throughput.
- Consumer applications are more complex than basic SQS workers.
- Retention and enhanced fan-out can increase costs.

### Example: Kinesis producer with Python

```python
import json
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1"
)

STREAM_NAME = "order-events"


def publish_event(event: dict) -> str:
    response = kinesis.put_record(
        StreamName=STREAM_NAME,
        Data=json.dumps(event).encode("utf-8"),
        PartitionKey=event["customer_id"]
    )

    return response["SequenceNumber"]
```

### Example: Reading Kinesis records

```python
import boto3
import json

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1"
)

STREAM_NAME = "order-events"


def read_records(shard_id: str) -> None:
    iterator_response = kinesis.get_shard_iterator(
        StreamName=STREAM_NAME,
        ShardId=shard_id,
        ShardIteratorType="LATEST"
    )

    shard_iterator = iterator_response["ShardIterator"]

    response = kinesis.get_records(
        ShardIterator=shard_iterator,
        Limit=100
    )

    for record in response["Records"]:
        event = json.loads(record["Data"])
        print(event)
```

This is a basic read example. Production consumers must repeatedly obtain subsequent shard iterators, handle iterator expiration, checkpoint progress, and recover from failures.

For managed consumer processing, consider Kinesis Client Library or supported AWS integrations.

## SNS with SQS: Fan-Out Architecture

A common production design combines SNS and SQS.

SNS distributes an event to multiple SQS queues, and each service independently processes its own copy.

### Architecture

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Order Events Topic]
    B --> C[Inventory SQS Queue]
    B --> D[Notification SQS Queue]
    B --> E[Analytics SQS Queue]
    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]
```

### Why combine SNS and SQS?

SNS provides event distribution.

SQS provides durable buffering and independent consumer processing.

This combination offers several advantages:

- Each service has its own queue.
- One slow consumer does not block other subscribers.
- Each consumer can scale independently.
- Each queue can have its own retry and DLQ policy.
- Consumers can process events at their own pace.

### Example subscription architecture

The order service publishes:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "order_id": "ORD-1001",
  "customer_id": "CUST-1001"
}
```

SNS distributes the event to:

| Subscriber | Queue | Responsibility |
|---|---|---|
| Inventory service | `inventory-queue` | Reserve inventory |
| Notification service | `notification-queue` | Send confirmation |
| Analytics service | `analytics-queue` | Update reporting data |

### Important configuration

The SQS queue policy must allow the SNS topic to send messages.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSPublish",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:inventory-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

The queue policy should restrict publishing to the intended SNS topic.

### SNS message envelope vs raw message delivery

By default, SNS delivers a notification envelope to an SQS subscription.

The envelope includes metadata such as:

- Type.
- Message ID.
- Topic ARN.
- Timestamp.
- Message body.

If raw message delivery is enabled, SNS removes the envelope and sends the original message body directly.

Choose the format deliberately because consumer deserialization logic depends on it.

## Kinesis vs SQS: Detailed Comparison

### Message lifecycle

| Characteristic | SQS | Kinesis Data Streams |
|---|---|---|
| Message storage | Queue | Retained stream |
| Consumption | Receive and delete | Read records and checkpoint |
| Message removal | Deleted after processing | Expires according to retention |
| Replay | No general-purpose replay | Supported within retention |
| Consumer progress | Managed through message visibility and deletion | Managed through sequence positions and checkpoints |
| Ordering | FIFO message groups | Within each shard |
| Parallelism | Multiple consumers and queue messages | Multiple shards and consumer applications |
| Processing model | Work distribution | Stream processing |

### Consumer failure behavior

**SQS:**

A message becomes invisible after retrieval. If processing fails and the message is not deleted, it becomes available again after visibility timeout expiration.

**Kinesis:**

A consumer tracks its position in the shard. If processing fails before checkpointing, the consumer can read the record again.

### When Kinesis is preferable

Consider Kinesis when consumers need to replay records or independently process a continuous event stream.

For example, an analytics service may need to reprocess the previous 24 hours of customer activity after deploying a new aggregation algorithm.

SQS is not designed to provide this offset-based replay model.

## Throughput and Scalability

### SQS scalability

SQS Standard queues are designed for high throughput and automatically scale within service limits.

Important factors include:

- Message size.
- API request rate.
- Batch operations.
- Consumer concurrency.
- Downstream service capacity.
- Retry behavior.

FIFO queue throughput depends on queue configuration, batching, message group distribution, and applicable service quotas.

### SNS scalability

SNS manages topic publishing and subscriber delivery.

Performance depends on:

- Publishing volume.
- Subscriber protocol.
- Delivery configuration.
- Subscriber availability.
- Message filtering.
- Service quotas.

A slow subscriber should not be allowed to create uncontrolled application-level retry behavior.

For durable independent processing, subscribe through SQS queues.

### Kinesis scalability

Kinesis capacity is determined by the selected capacity mode and stream configuration.

In provisioned mode, shard count determines ingestion and consumption capacity.

A shard provides defined read and write capacity limits. Multiple shards increase aggregate capacity.

On-demand mode manages capacity automatically within service limits, but partition-key distribution and hot-shard behavior still matter.

### Hot partition problem

Consider a stream with these partition keys:

```text
customer_id = customer-100
customer_id = customer-100
customer_id = customer-100
customer_id = customer-100
```

If one customer produces a disproportionate number of records, the corresponding shard can become a bottleneck.

Possible solutions include:

- Choosing a better-distributed partition key.
- Increasing shard capacity where appropriate.
- Separating unusually high-volume entities.
- Redesigning the partitioning strategy if strict per-entity ordering is not required.

Do not select partition keys solely for convenience. Consider both ordering requirements and traffic distribution.

## Reliability and Delivery Semantics

### Delivery guarantees

| Service | Delivery behavior | Important consideration |
|---|---|---|
| SQS Standard | At least once | Duplicate processing must be handled |
| SQS FIFO | Deduplication and ordering capabilities | Business processing can still be repeated |
| SNS Standard | At-least-once notification delivery for supported delivery protocols | Subscribers must handle duplicate notifications |
| SNS FIFO | FIFO topic ordering and deduplication capabilities | Subscriber processing still requires failure handling |
| Kinesis | Records remain available for repeated reads within retention | Consumers must manage checkpointing and idempotency |

Delivery behavior is not equivalent to exactly-once business execution.

### Idempotency

All three services can be involved in architectures where repeated processing is possible.

Use stable event identifiers and enforce idempotency in the business system.

Example database table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should atomically record the event ID and apply the associated database update.

For external operations, use provider-supported idempotency keys and durable workflow state.

### Dead-letter handling

| Service | Failure handling |
|---|---|
| SQS | Queue redrive policy and DLQ |
| SNS | Subscription delivery retries and subscription DLQ where supported |
| Kinesis | Application-level retry, checkpoint, and failed-record handling |

A DLQ is not a substitute for failure classification.

Transient failures, permanent validation failures, and application defects should have different recovery strategies.

## Security Comparison

All three services support AWS IAM-based authorization and encryption capabilities, but their resource models differ.

| Security area | SQS | SNS | Kinesis |
|---|---|---|---|
| Identity policies | IAM | IAM | IAM |
| Resource policies | Queue policies | Topic policies | Stream resource policies |
| Encryption at rest | SSE-SQS or SSE-KMS | AWS-managed or KMS-backed encryption options | KMS encryption |
| Encryption in transit | TLS | TLS | TLS |
| Private connectivity | Interface VPC endpoint | Interface VPC endpoint | Interface VPC endpoint |
| Auditing | CloudTrail | CloudTrail | CloudTrail |

### Production recommendations

- Use workload IAM roles rather than long-lived access keys.
- Apply least-privilege permissions.
- Restrict cross-account access.
- Enable encryption at rest.
- Use TLS.
- Configure resource policies carefully.
- Audit sensitive API operations.
- Avoid logging complete event payloads containing confidential information.

## Monitoring and Operational Considerations

### SQS monitoring

Monitor:

- Visible message count.
- Not-visible message count.
- Oldest message age.
- Messages sent, received, and deleted.
- Empty receives.
- DLQ backlog.
- Consumer processing latency.

### SNS monitoring

Monitor:

- Published messages.
- Delivered messages.
- Delivery failures.
- Notification delivery latency.
- Subscription health.
- DLQ activity where configured.

### Kinesis monitoring

Monitor:

- Incoming records and bytes.
- Outgoing records and bytes.
- Read and write throttling.
- Iterator age.
- Consumer lag.
- Provisioned throughput utilization.
- Enhanced fan-out metrics where used.
- Failed record processing.

### Operational comparison

| Operational requirement | SQS | SNS | Kinesis |
|---|---|---|---|
| Backlog monitoring | Queue depth and message age | Delivery metrics and subscriber queues | Consumer lag and iterator age |
| Consumer scaling | Worker count | Subscriber capacity | Shards and consumer parallelism |
| Retry behavior | Visibility timeout and redrive | Delivery retry policy | Consumer retry and checkpointing |
| Replay | Limited | No general-purpose replay | Supported within retention |
| Failure isolation | Separate queues | Separate subscriptions, often with SQS | Independent consumers |
| Long-term event storage | Requires another storage system | Requires another storage system | Retention is configurable but not a permanent archive |

## Cost Considerations

Cost depends on request volume, message size, delivery configuration, retention, capacity mode, and additional services.

| Cost area | SQS | SNS | Kinesis |
|---|---|---|---|
| Primary billing model | Requests and payload-related usage | Published messages and delivery-related usage | Stream capacity, data processing, and retention-related usage |
| Batch efficiency | Reduces request count | Depends on publishing and delivery pattern | Producer and consumer batching can improve efficiency |
| Retention | Up to 14 days | Not a general-purpose event retention model | Configurable retention |
| Additional services | DLQ, CloudWatch, KMS | SQS subscriptions, Lambda, delivery retries | Consumer applications, enhanced fan-out, KMS |
| Operational cost | Low | Low | More capacity and consumer planning |

### Cost optimization recommendations

**SQS:**

- Use long polling.
- Use batch receive and delete.
- Avoid unnecessary empty receives.
- Correct retry loops.
- Use appropriate message sizes.

**SNS:**

- Use subscription filtering where appropriate.
- Avoid unnecessary fan-out.
- Monitor failed delivery attempts.
- Select appropriate subscriber architectures.

**Kinesis:**

- Choose the appropriate capacity mode.
- Avoid hot shards.
- Use efficient batching.
- Select retention based on actual replay requirements.
- Avoid unnecessary enhanced fan-out consumers.

Always evaluate total architecture cost rather than comparing only the price of individual services.

## Real-World Architecture Patterns

### Pattern: SNS + SQS for microservice fan-out

**Requirement:** One business event must trigger multiple independent microservices.

```mermaid
flowchart TD
    A[Order API] --> B[SNS Topic]
    B --> C[Inventory SQS]
    B --> D[Payment SQS]
    B --> E[Notification SQS]
    C --> F[Inventory Worker]
    D --> G[Payment Worker]
    E --> H[Notification Worker]
```

**Why this works:**

- SNS distributes the event.
- Each SQS queue buffers work independently.
- Consumers scale independently.
- A failure in one consumer does not directly block other queues.

**Use this pattern when:** Multiple services must independently react to the same event.

### Pattern: Kinesis for real-time analytics

**Requirement:** A platform generates millions of user activity events.

Analytics consumers need continuous ingestion and replay.

```mermaid
flowchart TD
    A[Web and Mobile Applications] --> B[Event Ingestion Service]
    B --> C[Kinesis Data Streams]
    C --> D[Real-Time Analytics]
    C --> E[Data Processing Consumer]
    C --> F[Monitoring Consumer]
    E --> G[Amazon S3 Data Lake]
    D --> H[Analytics Dashboard]
```

**Why this works:**

- Kinesis retains stream records.
- Consumers process events independently.
- Records can be replayed within retention.
- Data can be delivered to downstream analytics systems.

**Use this pattern when:** Continuous event processing and replay are important.

### Pattern: SQS for background processing

**Requirement:** A Django application must generate reports asynchronously.

```mermaid
flowchart TD
    A[Client] --> B[Django REST API]
    B --> C[SQS Reports Queue]
    C --> D[Report Workers]
    D --> E[PostgreSQL]
    D --> F[Amazon S3]
    F --> G[Download API]
```

**Why this works:**

- The API responds without waiting for report generation.
- Workers scale independently.
- SQS absorbs bursts.
- Reports can be stored in S3 and retrieved later.

**Use this pattern when:** Work can be performed asynchronously by independent workers.

### Pattern: Kinesis + SQS for stream processing and task distribution

**Requirement:** A platform ingests high-volume telemetry but only some events require expensive processing.

```mermaid
flowchart TD
    A[IoT Devices] --> B[Kinesis Data Streams]
    B --> C[Stream Processor]
    C --> D{Requires Action?}
    D -->|Yes| E[SQS Processing Queue]
    D -->|No| F[Analytics Pipeline]
    E --> G[Worker Fleet]
    G --> H[Database or External Service]
```

**Why this works:**

- Kinesis handles continuous event ingestion.
- Stream processing filters and transforms records.
- SQS distributes selected tasks to workers.
- Workers process expensive operations independently.

**Use this pattern when:** Streaming ingestion and asynchronous task execution are both required.

## Decision Framework

Choose the service based on the primary requirement.

```mermaid
flowchart TD
    A[Choose Messaging Service] --> B{Need Continuous Event Stream and Replay?}
    B -->|Yes| C[Kinesis Data Streams]
    B -->|No| D{Need One Event Delivered to Multiple Subscribers?}
    D -->|Yes| E{Need Independent Durable Consumer Queues?}
    E -->|Yes| F[SNS + SQS]
    E -->|No| G[SNS]
    D -->|No| H[SQS]
```

### Selection matrix

| Requirement | Recommended architecture |
|---|---|
| Asynchronous background jobs | SQS |
| One event to multiple services | SNS |
| Independent subscriber buffering | SNS + SQS |
| Real-time event ingestion | Kinesis |
| Replay retained event records | Kinesis |
| Ordered task processing | SQS FIFO |
| Ordered stream processing per key | Kinesis partitioning |
| Real-time analytics | Kinesis |
| Notification fan-out | SNS |
| High-volume task distribution | SQS Standard |
| Event-driven microservices | SNS + SQS or EventBridge |
| Continuous telemetry ingestion | Kinesis |

## Common Architecture Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using SQS when historical replay is a core requirement | SQS is not an offset-based event log | Use Kinesis or a durable event archive |
| Using SNS as a worker queue | Notification delivery is not equivalent to durable independent task processing | Subscribe through SQS |
| Using Kinesis for simple background jobs | Adds unnecessary stream and checkpoint management | Use SQS |
| Assuming SNS guarantees subscriber business completion | Delivery does not prove business processing succeeded | Use durable subscriber processing |
| Treating FIFO as exactly-once business execution | Consumer retries can repeat business operations | Implement idempotency |
| Using one Kinesis partition key for every event | Creates a hot shard | Choose a well-distributed key |
| Using one FIFO message group for all events | Serializes processing unnecessarily | Use meaningful message groups |
| Ignoring SQS visibility timeout | Causes premature redelivery | Align timeout with processing behavior |
| Assuming SNS provides replay | SNS is not a general-purpose retained event log | Use Kinesis or durable storage |
| Ignoring consumer checkpointing in Kinesis | Can cause skipped or repeated processing | Persist progress safely |
| Choosing based only on throughput | Ignores ordering, replay, and operational requirements | Evaluate the complete workload |
| Ignoring end-to-end cost | Additional subscribers, consumers, and storage increase total cost | Compare full architecture cost |

## Interview Questions and Answers

### What is the main difference between SQS, SNS, and Kinesis?

SQS is a managed message queue for distributing work among consumers.

SNS is a publish/subscribe service for distributing notifications to multiple subscribers.

Kinesis Data Streams is a retained event streaming service designed for continuous ingestion and processing with replay capabilities.

### When would you choose SQS over SNS?

Choose SQS when messages represent independent work that must be processed by a worker.

For example, a report-generation job should normally be placed in SQS because a worker can retrieve it, process it, and delete it after success.

SNS is more appropriate when an event must be distributed to multiple subscribers.

### Can SNS and SQS be used together?

Yes.

SNS can publish one event to multiple SQS queues.

Each queue provides independent buffering, retry behavior, and consumer scaling.

This is a common architecture for microservice event fan-out.

### Why is SNS + SQS better than directly publishing to multiple queues?

Without SNS, the producer must publish separately to each queue.

This increases coupling between the producer and consumers.

With SNS, the producer publishes once to a topic. SNS handles distribution to subscribers.

Each subscriber can process the event independently.

### What is the main difference between SQS and Kinesis?

SQS is primarily designed for workload distribution.

Kinesis is designed for continuous event streaming.

SQS messages are normally deleted after successful processing. Kinesis records remain available according to the configured retention period and can be replayed by consumers.

### Does Kinesis guarantee ordering?

Kinesis guarantees ordering within a shard.

Records with the same partition key are normally mapped to the same shard, preserving their order within that shard.

There is no global ordering guarantee across all shards.

### Does SQS support message replay?

SQS does not provide general-purpose replay through consumer offsets.

A message must remain available in the queue or be preserved elsewhere for recovery.

For historical event replay, use Kinesis within its retention period or an appropriate durable event archive.

### Can SNS guarantee that every subscriber processes an event?

SNS manages message delivery according to subscriber protocol and delivery policies.

However, successful delivery does not guarantee that the subscriber completed its business operation.

For durable processing, subscribe through SQS and implement consumer retries, DLQs, and idempotency.

### Which service is better for high-throughput telemetry?

Kinesis Data Streams is generally appropriate for continuous telemetry ingestion and real-time processing.

The design should account for partition-key distribution, shard capacity or on-demand behavior, consumer lag, retention, and downstream processing capacity.

### Can SQS replace Kafka?

SQS can replace Kafka for workloads that primarily need managed queue-based task distribution.

It is not a direct replacement when the system depends on retained event streams, offset management, replay, or stream-processing capabilities.

The correct choice depends on the messaging model rather than raw throughput alone.

### What is a hot shard in Kinesis?

A hot shard occurs when a disproportionate volume of records is routed to one shard.

This can happen when partition keys are poorly distributed.

Review partition-key design and distribute workload more evenly where business ordering requirements permit.

### How would you design a system where one event must trigger five microservices?

Use SNS with five independent SQS subscriptions.

Each microservice receives its own queue and processes the event independently.

This isolates failures and allows independent scaling.

### How would you design a system that needs to replay the previous 24 hours of events?

Use Kinesis Data Streams with a retention period that covers the required replay window, or use a durable event archive such as Amazon S3.

Consumers can read retained records again using an appropriate starting position.

### How would you combine Kinesis and SQS?

Use Kinesis for high-volume event ingestion and stream processing.

When selected events require asynchronous business operations, publish tasks to SQS.

This separates continuous ingestion from worker-based task execution.

### What factors should determine the choice between SQS, SNS, and Kinesis?

Evaluate:

- Messaging model.
- Delivery semantics.
- Ordering requirements.
- Replay requirements.
- Throughput.
- Consumer independence.
- Retention.
- Failure recovery.
- Operational complexity.
- Security.
- Total cost.

The service should match the business workload, not simply the highest advertised throughput.

## Key Takeaways

- SQS is designed for asynchronous workload distribution, SNS for publish/subscribe fan-out, and Kinesis Data Streams for retained event streaming.
- Combine SNS with independent SQS queues when multiple microservices must process the same event without sharing consumer state.
- Choose Kinesis when continuous ingestion, ordered records within shards, independent consumers, and replay within retention are important requirements.
- SQS FIFO and Kinesis provide different ordering models: FIFO ordering is scoped to message groups, while Kinesis ordering is scoped to shards.
- Select messaging services based on delivery semantics, ordering, replay, scalability, failure isolation, operational complexity, and total architecture cost.