# 07- Working with Multiple Consumers

## Overview

Amazon Kinesis Data Streams supports multiple independent consumers reading records from the same stream. This allows different backend services, analytics pipelines, and data-processing applications to consume the same event data without requiring producers to publish duplicate records to separate streams.

For example, an e-commerce platform may publish order events to one Kinesis stream. Multiple consumers can independently process those events:

- An order-processing service updates order workflows.
- An analytics service aggregates sales metrics.
- A fraud-detection service evaluates transaction patterns.
- A notification service triggers email or SMS workflows.
- A data-archival service stores events in Amazon S3.

Each consumer maintains its own processing progress and can process records independently.

The main engineering challenge is not simply connecting multiple consumers. It is choosing the correct consumption model, managing read throughput, preserving processing correctness, and ensuring that one consumer's workload does not negatively affect another.

## Multiple Consumer Architecture

A Kinesis stream stores records in shards. Consumers read records from those shards using either shared-throughput polling or enhanced fan-out.

```mermaid
flowchart TD
    P[Producers] --> K[Kinesis Data Stream]

    K --> S1[Shard 1]
    K --> S2[Shard 2]

    S1 --> C1[Order Processor]
    S1 --> C2[Analytics Consumer]
    S1 --> C3[Fraud Detection]

    S2 --> C1
    S2 --> C2
    S2 --> C3

    C1 --> DB[(Orders Database)]
    C2 --> A[Analytics Storage]
    C3 --> R[Risk Engine]
```

All consumers read the same stream records, but they maintain independent processing state.

For example:

| Consumer | Responsibility | Processing state |
|---|---|---|
| Order processor | Update order state | Order consumer checkpoint |
| Analytics consumer | Aggregate sales events | Analytics checkpoint |
| Fraud detector | Evaluate suspicious transactions | Fraud consumer checkpoint |
| Notification service | Trigger customer notifications | Notification checkpoint |

A consumer does not delete records from Kinesis after processing them. Records remain available according to the stream's retention configuration.

This is fundamentally different from a traditional competing-consumer queue, where consumers generally compete to receive individual messages.

## Consumer Models

Kinesis supports two primary consumption approaches:

- Shared-throughput consumers using `GetRecords`.
- Enhanced fan-out consumers using `SubscribeToShard`.

### Shared-throughput consumers

Shared-throughput consumers retrieve records using the `GetRecords` API.

All consumers reading a shard through this model share the shard's read throughput.

For provisioned capacity, a shard provides approximately 2 MiB/sec of shared read throughput. The request rate is also subject to shard-level API limits.

Example:

```text
Kinesis Stream
    |
    +-- Shard 1
    |     |
    |     +-- Consumer A
    |     +-- Consumer B
    |     +-- Consumer C
    |
    +-- Shard 2
          |
          +-- Consumer A
          +-- Consumer B
          +-- Consumer C
```

If several consumers continuously read the same shard, they compete for the available read throughput.

**Advantages**
- Simple integration using Boto3.
- No consumer registration required.
- Suitable for a small number of consumers.
- No dedicated enhanced fan-out throughput allocation.

**Limitations**
- Consumers share shard read throughput.
- One consumer's aggressive polling can affect other consumers.
- Consumer scaling can increase read throttling.
- Independent consumer latency becomes harder to guarantee.

Use shared throughput when:
- The number of consumers is small.
- Aggregate read traffic is relatively low.
- Consumers can tolerate shared capacity.
- Dedicated per-consumer throughput is unnecessary.

### Enhanced fan-out consumers

Enhanced fan-out provides dedicated read throughput for each registered consumer.

Consumers use the `SubscribeToShard` API to receive records through a persistent HTTP/2 connection.

Each registered enhanced fan-out consumer receives dedicated throughput of up to 2 MiB/sec per shard, subject to applicable service quotas and configuration.

```text
Kinesis Data Stream
    |
    +-- Shard 1
    |     |
    |     +-- Enhanced Consumer A
    |     |       Dedicated read throughput
    |     |
    |     +-- Enhanced Consumer B
    |     |       Dedicated read throughput
    |     |
    |     +-- Enhanced Consumer C
    |             Dedicated read throughput
    |
    +-- Shard 2
          |
          +-- Same consumer applications
```

Enhanced fan-out isolates consumer read throughput.

A high-volume analytics consumer is less likely to interfere with an order-processing consumer because each registered consumer receives its own read throughput allocation.

**Advantages**
- Dedicated read throughput per registered consumer.
- Better isolation between independent applications.
- Lower contention for shard read capacity.
- Push-based record delivery through HTTP/2.
- Useful for latency-sensitive consumers.

**Limitations**
- Requires consumer registration.
- Introduces additional service configuration.
- Consumer registration and subscription lifecycle must be managed.
- Additional enhanced fan-out charges apply.
- Does not remove downstream processing bottlenecks.

Use enhanced fan-out when:
- Multiple independent applications consume the same stream.
- Consumers have different processing rates.
- Read-throughput contention affects latency.
- Consumer isolation is an important operational requirement.

## Shared Throughput vs Enhanced Fan-Out

| Feature | Shared throughput | Enhanced fan-out |
|---|---|---|
| Read API | `GetRecords` | `SubscribeToShard` |
| Delivery model | Polling | HTTP/2 subscription |
| Throughput | Shared per shard | Dedicated per registered consumer per shard |
| Consumer isolation | Limited | Better |
| Consumer registration | Not required | Required |
| Read contention | Possible | Reduced through dedicated throughput |
| Operational complexity | Lower | Higher |
| Additional cost | Standard stream costs | Enhanced fan-out charges |
| Suitable for | Small consumer populations | Multiple independent consumers |

The choice should be based on aggregate read throughput, consumer latency requirements, and operational isolation requirements.

Enhanced fan-out is not automatically necessary for every multi-consumer architecture.

## Register Multiple Enhanced Fan-Out Consumers

Enhanced fan-out consumers must be registered with the stream before subscribing.

Each consumer has:
- A consumer name.
- A consumer ARN.
- A registration status.
- An associated Kinesis stream.

Consumer names must be unique within the stream.

### Create a stream

If a stream does not already exist:

```bash
aws kinesis create-stream \
    --stream-name orders-stream \
    --shard-count 3 \
    --region ap-south-1
```

Wait until the stream becomes active:

```bash
aws kinesis wait stream-exists \
    --stream-name orders-stream \
    --region ap-south-1
```

Inspect the stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

### Register the first consumer

```bash
aws kinesis register-stream-consumer \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --consumer-name order-processor \
    --region ap-south-1
```

### Register additional consumers

```bash
aws kinesis register-stream-consumer \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --consumer-name analytics-processor \
    --region ap-south-1
```

```bash
aws kinesis register-stream-consumer \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --consumer-name fraud-detector \
    --region ap-south-1
```

Each registration creates an independent enhanced fan-out consumer.

### List registered consumers

```bash
aws kinesis list-stream-consumers \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

### Describe a consumer

```bash
aws kinesis describe-stream-consumer \
    --consumer-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/order-processor:1234567890 \
    --region ap-south-1
```

Consumer registration is asynchronous. Wait until the consumer reaches the `ACTIVE` status before subscribing.

### Deregister a consumer

```bash
aws kinesis deregister-stream-consumer \
    --consumer-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/order-processor:1234567890 \
    --region ap-south-1
```

Deregistering a consumer removes its enhanced fan-out registration. It does not delete stream records or undo processing performed by the consumer.

## Enhanced Fan-Out Request Lifecycle

The enhanced fan-out lifecycle is different from the polling lifecycle.

```mermaid
sequenceDiagram
    participant App as Consumer Application
    participant K as Kinesis Data Streams
    participant S as Shard

    App->>K: RegisterStreamConsumer
    K-->>App: Consumer ARN

    App->>K: SubscribeToShard
    K-->>App: HTTP/2 subscription

    loop Record delivery
        K->>App: SubscribeToShardEvent
        App->>App: Process records
        App->>App: Persist application state
    end

    App->>K: SubscribeToShard again
    K-->>App: Continue from sequence position
```

The application establishes a subscription and receives records asynchronously.

The consumer must:
- Handle subscription events.
- Process records safely.
- Persist processing progress.
- Recover from interrupted subscriptions.
- Reconnect when a subscription expires or fails.

Enhanced fan-out does not automatically provide durable application-level processing or checkpoint management.

## Read Records Using Enhanced Fan-Out with Python and Boto3

Boto3 provides the Kinesis APIs required to register consumers and subscribe to shards.

Install Boto3:

```bash
pip install boto3
```

Create a client:

```python
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)
```

### Retrieve the consumer ARN

```python
response = kinesis.describe_stream_consumer(
    StreamARN="arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream",
    ConsumerName="order-processor",
)

consumer_arn = response["ConsumerDescription"]["ConsumerARN"]

print(consumer_arn)
```

### Subscribe to a shard

A consumer subscribes to a specific shard using `SubscribeToShard`.

```python
response = kinesis.subscribe_to_shard(
    ConsumerARN=consumer_arn,
    ShardId="shardId-000000000000",
    StartingPosition={
        "Type": "LATEST",
    },
)
```

The response contains an event stream that delivers records.

### Process enhanced fan-out events

```python
import json
import logging

import boto3

logger = logging.getLogger(__name__)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)

STREAM_ARN = (
    "arn:aws:kinesis:ap-south-1:"
    "123456789012:stream/orders-stream"
)

CONSUMER_NAME = "order-processor"
SHARD_ID = "shardId-000000000000"


def process_record(record: dict) -> None:
    payload = json.loads(record["Data"].decode("utf-8"))

    logger.info(
        "Processing order event",
        extra={
            "sequence_number": record["SequenceNumber"],
            "partition_key": record["PartitionKey"],
            "event_type": payload.get("event_type"),
        },
    )

    # Persist the event using an idempotent database operation.


def consume_shard() -> None:
    consumer_response = kinesis.describe_stream_consumer(
        StreamARN=STREAM_ARN,
        ConsumerName=CONSUMER_NAME,
    )

    consumer_arn = consumer_response[
        "ConsumerDescription"
    ]["ConsumerARN"]

    response = kinesis.subscribe_to_shard(
        ConsumerARN=consumer_arn,
        ShardId=SHARD_ID,
        StartingPosition={
            "Type": "LATEST",
        },
    )

    event_stream = response["EventStream"]

    for event in event_stream:
        if "SubscribeToShardEvent" not in event:
            continue

        shard_event = event["SubscribeToShardEvent"]

        for record in shard_event["Records"]:
            try:
                process_record(record)
            except Exception:
                logger.exception(
                    "Failed to process Kinesis record",
                    extra={
                        "sequence_number": record["SequenceNumber"],
                        "partition_key": record["PartitionKey"],
                    },
                )
                raise


if __name__ == "__main__":
    consume_shard()
```

This example demonstrates the basic event-stream processing model. A production implementation needs durable checkpointing, reconnection logic, shard discovery, subscription renewal, controlled retries, and graceful shutdown.

Do not treat the example as a complete production consumer.

### Subscription lifecycle and renewal

A `SubscribeToShard` subscription has a limited lifetime. Consumers must establish new subscriptions when the current subscription expires or is interrupted.

A robust implementation should:

1. Load the last durable checkpoint.
2. Subscribe from the correct sequence position.
3. Process delivered records.
4. Persist completed processing progress.
5. Renew or reconnect when required.
6. Resume from the checkpoint after failures.

Avoid blindly reconnecting from `LATEST` after a subscription failure. Doing so can skip records that were not processed.

## Starting Positions and Independent Consumer Progress

Each consumer maintains its own position in the stream.

Kinesis supports several starting-position types:

| Starting position | Behavior |
|---|---|
| `TRIM_HORIZON` | Start from the oldest available record |
| `LATEST` | Start from records arriving after subscription |
| `AT_SEQUENCE_NUMBER` | Start at a specific sequence number |
| `AFTER_SEQUENCE_NUMBER` | Start after a specific sequence number |
| `AT_TIMESTAMP` | Start from records at or after a timestamp |

Example:

```python
starting_position = {
    "Type": "TRIM_HORIZON",
}
```

Start from the latest records:

```python
starting_position = {
    "Type": "LATEST",
}
```

Resume after a known sequence number:

```python
starting_position = {
    "Type": "AFTER_SEQUENCE_NUMBER",
    "SequenceNumber": "49678912345678901234567890123456789012345678901234",
}
```

The starting position is used when establishing a subscription. It does not replace durable checkpoint storage.

For multiple consumers, maintain separate checkpoint state.

Example:

| Consumer | Last processed sequence |
|---|---|
| Order processor | `1000005` |
| Analytics consumer | `1000012` |
| Fraud detector | `999998` |

The consumers can be at different positions without affecting one another.

## Consumer Checkpointing and Idempotency

Kinesis does not automatically maintain application-level processing checkpoints for a basic Boto3 consumer.

A consumer must store its progress somewhere durable.

Possible checkpoint stores include:
- PostgreSQL.
- DynamoDB.
- A KCL-managed checkpoint store.
- Another durable storage system with suitable consistency guarantees.

### Why independent checkpoints matter

Suppose three services consume the same order stream:

- The order processor is caught up.
- The analytics consumer is processing historical records.
- The fraud detector is temporarily unavailable.

Each consumer must resume independently.

If all consumers share one checkpoint, a fast consumer could advance the position beyond records that a slower consumer has not processed.

This can cause data loss from the perspective of the slower consumer.

Use a checkpoint key that includes the consumer identity and shard identity.

Example schema:

```sql
CREATE TABLE kinesis_checkpoints (
    consumer_name VARCHAR(100) NOT NULL,
    stream_name VARCHAR(200) NOT NULL,
    shard_id VARCHAR(128) NOT NULL,
    sequence_number VARCHAR(128) NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (
        consumer_name,
        stream_name,
        shard_id
    )
);
```

Each consumer updates only its own checkpoint.

### Transactional processing

For a consumer that persists events to PostgreSQL, processing and checkpoint advancement should be coordinated.

A common approach is:

1. Begin a database transaction.
2. Insert or update the business record.
3. Record the processed event ID.
4. Update the consumer checkpoint.
5. Commit the transaction.

Example:

```sql
BEGIN;

INSERT INTO processed_events (
    consumer_name,
    event_id
)
VALUES (
    'order-processor',
    'evt-10001'
)
ON CONFLICT DO NOTHING;

-- Apply the business update only when the event
-- was newly inserted into processed_events.

UPDATE kinesis_checkpoints
SET
    sequence_number = '1000010',
    updated_at = NOW()
WHERE
    consumer_name = 'order-processor'
    AND stream_name = 'orders-stream'
    AND shard_id = 'shardId-000000000000';

COMMIT;
```

The application must ensure that the business update is conditional on successfully claiming the event ID. The checkpoint must only advance through a contiguous range of successfully processed records.

For more complex processing, use a transactional repository implementation rather than issuing independent updates.

### Idempotency

Kinesis consumers should be designed for at-least-once processing.

A record may be processed again after:
- Consumer restart.
- Application crash.
- Checkpoint recovery.
- Subscription interruption.
- Retry after a downstream failure.

Use stable event IDs and database uniqueness constraints to prevent duplicate business effects.

Independent consumers should use independent idempotency namespaces when their processing responsibilities differ.

For example, the same event may legitimately be processed once by the order service and once by the analytics service.

## Multiple Consumers with Shared Throughput

When using `GetRecords`, consumers share the read throughput available on each shard.

Consider a stream with three shards and three consumers.

Each shard has approximately 2 MiB/sec of shared read throughput.

If all three consumers read continuously from every shard, they compete for that capacity.

```mermaid
flowchart TD
    K[Kinesis Stream]

    K --> S1[Shard 1]
    K --> S2[Shard 2]
    K --> S3[Shard 3]

    S1 --> A[Consumer A]
    S1 --> B[Consumer B]
    S1 --> C[Consumer C]

    S2 --> A
    S2 --> B
    S2 --> C

    S3 --> A
    S3 --> B
    S3 --> C
```

Potential symptoms include:
- `ReadProvisionedThroughputExceeded`.
- Increasing consumer iterator age.
- Uneven consumer processing latency.
- Repeated API throttling.
- Increased retry activity.

### Shared-throughput optimization

If enhanced fan-out is unnecessary, reduce contention by:

- Avoiding unnecessary polling.
- Using appropriate polling intervals.
- Processing records in batches.
- Avoiding multiple workers reading the same shard without coordination.
- Reducing redundant consumers.
- Monitoring read throttling and iterator age.

Do not use excessive polling to compensate for slow downstream processing. It can increase API pressure without improving end-to-end throughput.

## Multiple Consumers with Enhanced Fan-Out

Enhanced fan-out is useful when independent applications need predictable read capacity.

Each registered consumer receives dedicated throughput per shard.

For example, with three registered enhanced fan-out consumers and four shards:

| Consumer | Shards | Dedicated throughput per shard |
|---|---:|---:|
| Order processor | 4 | Up to 2 MiB/sec |
| Analytics consumer | 4 | Up to 2 MiB/sec |
| Fraud detector | 4 | Up to 2 MiB/sec |

This provides isolation at the Kinesis read layer.

It does not guarantee that all consumers process records at the same speed. Database capacity, CPU usage, and downstream service latency remain independent bottlenecks.

### Consumer registration limits

Enhanced fan-out consumer registrations are subject to AWS service quotas.

Do not assume that an unlimited number of enhanced fan-out consumers can be registered.

Review the applicable account and Region quotas before designing a high-consumer-count architecture.

## Shard Assignment and Consumer Coordination

A consumer application must ensure that shard processing is coordinated correctly.

For example, a deployment may run several worker instances:

```text
Order Processor Deployment
    |
    +-- Worker 1
    +-- Worker 2
    +-- Worker 3
```

Without coordination, multiple workers may process the same shard simultaneously.

This can lead to:
- Duplicate processing.
- Conflicting checkpoint updates.
- Incorrect ordering.
- Increased read pressure.
- Unnecessary database load.

### Use Kinesis Client Library for coordinated processing

Kinesis Client Library (KCL) provides shard coordination and checkpoint management.

It supports:
- Automatic shard discovery.
- Lease management.
- Worker coordination.
- Checkpointing.
- Shard lifecycle handling.
- Recovery after worker failures.

KCL is generally preferable to implementing complex shard assignment and lease management manually.

A conceptual architecture:

```mermaid
flowchart TD
    K[Kinesis Data Stream]

    K --> L[Lease and Checkpoint Store]

    K --> W1[KCL Worker 1]
    K --> W2[KCL Worker 2]
    K --> W3[KCL Worker 3]

    W1 --> L
    W2 --> L
    W3 --> L

    W1 --> D[(Application Database)]
    W2 --> D
    W3 --> D
```

KCL coordinates workers within a consumer application. Different consumer applications should maintain independent processing state.

For enhanced fan-out, each KCL application can be configured to use its own registered enhanced fan-out consumer.

## Multiple Consumer Architecture with Python Microservices

A realistic backend architecture can use one Kinesis stream to distribute domain events to several independent services.

```mermaid
flowchart TD
    API[FastAPI Order API] --> O[(PostgreSQL)]
    API --> P[Event Publisher]
    P --> K[Kinesis Orders Stream]

    K --> OP[Order Processor]
    K --> AN[Analytics Service]
    K --> FD[Fraud Detection Service]
    K --> NT[Notification Service]

    OP --> ODB[(Order Database)]
    AN --> S3[(Amazon S3)]
    FD --> R[Risk Database]
    NT --> SNS[Amazon SNS]
```

Each service owns its own processing logic and checkpoint state.

### Order processor

Responsibilities:
- Update order workflow state.
- Apply inventory-related business rules.
- Persist order events.
- Enforce idempotency.

### Analytics service

Responsibilities:
- Aggregate order activity.
- Calculate sales metrics.
- Store historical events.
- Support reporting workloads.

### Fraud detection service

Responsibilities:
- Evaluate transaction patterns.
- Check risk signals.
- Apply fraud rules.
- Trigger investigation workflows.

### Notification service

Responsibilities:
- Trigger customer notifications.
- Publish notification requests.
- Track delivery attempts.
- Avoid duplicate notifications.

This architecture separates event production from downstream business responsibilities.

However, each consumer should be independently deployable and observable.

## Filtering and Routing Responsibilities

Kinesis distributes records to consumers based on shard assignment and partition keys. It does not provide SNS-style subscription filter policies.

If different consumers require different event types, implement filtering in the consumer application or introduce an explicit routing layer.

For example:

```python
def should_process_event(
    event: dict,
    supported_types: set[str],
) -> bool:
    return event.get("event_type") in supported_types
```

A consumer can ignore irrelevant events without affecting other consumers.

For high-volume systems, consider:
- Separate streams for distinct event domains.
- A routing service that publishes to dedicated streams.
- Amazon EventBridge for event routing use cases.
- Amazon SNS for fan-out to supported subscriber protocols.

Do not assume that filtering a record in one consumer removes it from the stream or prevents other consumers from reading it.

## Consumer Failure Isolation

Multiple consumers provide processing isolation, but they do not automatically provide complete failure isolation.

A consumer can still affect shared infrastructure such as:
- Kinesis shared read throughput.
- PostgreSQL connection pools.
- Redis capacity.
- External APIs.
- Shared network resources.

Enhanced fan-out isolates Kinesis read throughput, but not downstream dependencies.

For example, an analytics consumer that performs expensive database queries may overload a database shared with the order processor.

Production architecture should isolate critical dependencies where necessary.

Recommended controls:
- Separate database workloads where appropriate.
- Use bounded connection pools.
- Apply downstream rate limits.
- Use circuit breakers for external services.
- Use independent retry policies.
- Monitor consumer-specific processing latency.
- Avoid coupling deployment lifecycles between consumers.

## Monitoring Multiple Consumers

Monitor each consumer independently.

A stream-level metric alone cannot show which consumer is behind.

Recommended application dimensions include:

```text
Environment
StreamName
ConsumerName
ShardId
```

Use `ShardId` only when the resulting metric cardinality is acceptable.

### Important monitoring metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Monitor polling consumer lag |
| `IncomingRecords` | Monitor stream ingestion |
| `OutgoingRecords` | Monitor record retrieval |
| `ReadProvisionedThroughputExceeded` | Detect shared read contention |
| `RecordsProcessed` | Track successful application processing |
| `RecordsFailed` | Track processing failures |
| `ProcessingDuration` | Track consumer latency |
| `CheckpointAge` | Detect stalled checkpoint progress |

Enhanced fan-out consumers should also monitor subscription health and application processing progress. Do not rely exclusively on `GetRecords` metrics for a `SubscribeToShard` architecture.

### Consumer-specific alarms

Create alarms for:
- Excessive consumer lag.
- Sustained processing failures.
- Stalled checkpoint progress.
- Unexpected consumer inactivity.
- Downstream dependency failures.

For production systems, an alarm should identify the affected consumer and stream rather than simply reporting that Kinesis is unhealthy.

## IAM Permissions for Multiple Consumers

Each consumer should have its own IAM role.

This provides independent access control and limits the impact of a compromised or misconfigured service.

Example policy for an enhanced fan-out consumer:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersStream",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards",
        "kinesis:DescribeStreamConsumer",
        "kinesis:SubscribeToShard"
      ],
      "Resource": [
        "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream",
        "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/order-processor:*"
      ]
    }
  ]
}
```

The policy is illustrative. Confirm the required resource ARN patterns and actions for the exact API operations used by the application.

For a shared-throughput consumer, the role generally needs the relevant stream read permissions, including:

```text
kinesis:DescribeStreamSummary
kinesis:ListShards
kinesis:GetShardIterator
kinesis:GetRecords
```

Use separate roles for order processing, analytics, fraud detection, and notification services.

Avoid granting every consumer administrative permissions over the stream.

## Deployment Considerations

Multiple consumers are often deployed independently using Docker, ECS, or Kubernetes.

A consumer deployment should define:
- Consumer identity.
- Stream ARN.
- AWS Region.
- Processing concurrency.
- Checkpoint storage.
- Retry policy.
- Graceful shutdown behavior.
- Health checks.
- Resource limits.

Example environment configuration:

```env
AWS_REGION=ap-south-1
KINESIS_STREAM_NAME=orders-stream
KINESIS_CONSUMER_NAME=order-processor
CHECKPOINT_TABLE=kinesis-checkpoints
```

Do not place AWS access keys in container images or committed environment files.

Use ECS task roles, EKS Pod Identity or IRSA, or another supported workload identity mechanism.

### Kubernetes considerations

For Kubernetes deployments:
- Use separate Deployments for independent consumer applications.
- Configure CPU and memory requests and limits.
- Use readiness and liveness probes appropriately.
- Implement graceful termination.
- Prevent abrupt checkpoint loss during rolling deployments.
- Coordinate shard assignment through KCL or another reliable mechanism.

Increasing the replica count should not cause uncontrolled duplicate processing.

### Graceful shutdown

A consumer should stop accepting new work, finish or safely abandon in-flight processing, and persist its latest durable checkpoint before terminating.

A shutdown sequence should look like:

```mermaid
flowchart TD
    S[Shutdown Signal] --> N[Stop New Work]
    N --> I[Finish or Safely Abandon In-Flight Records]
    I --> C[Persist Durable Checkpoint]
    C --> R[Release Resources]
    R --> X[Exit]
```

If the worker cannot finish processing before the termination deadline, it should leave uncommitted records available for replay.

## Cost and Capacity Considerations

Multiple consumers increase the amount of work performed around a stream.

Important cost drivers include:

| Component | Cost consideration |
|---|---|
| Kinesis stream capacity | Provisioned shards or on-demand usage |
| Enhanced fan-out | Registered consumer and data retrieval charges |
| Consumer compute | EC2, ECS, EKS, or Lambda resources |
| Checkpoint storage | DynamoDB or database storage and requests |
| Downstream databases | Storage, connections, and query workload |
| CloudWatch | Metrics, alarms, dashboards, and logs |
| Data transfer | Applicable regional and cross-Region transfer charges |

For shared throughput, adding consumers does not add shared shard read capacity.

For enhanced fan-out, each registered consumer receives dedicated throughput, but additional charges apply.

Estimate costs using:
- Number of shards.
- Number of consumers.
- Average record size.
- Records per second.
- Consumer processing duration.
- Retention period.
- Downstream storage and compute requirements.

Do not scale consumer count without evaluating both Kinesis and downstream service costs.

## Common Mistakes and Production Pitfalls

### Sharing one checkpoint across consumers

A fast consumer can advance the checkpoint beyond records that another consumer has not processed.

**Better approach:** Maintain independent checkpoint state for each consumer and shard.

### Assuming Kinesis behaves like a competing-consumer queue

Kinesis does not remove records when one consumer reads them.

**Better approach:** Design each consumer around independent stream positions and retention.

### Using shared throughput for too many high-volume consumers

Consumers compete for the same shard read capacity.

**Better approach:** Evaluate enhanced fan-out when independent read throughput is required.

### Assuming enhanced fan-out removes all bottlenecks

Dedicated Kinesis throughput does not increase PostgreSQL, Redis, or external API capacity.

**Better approach:** Monitor and isolate downstream dependencies.

### Starting from `LATEST` after every restart

A consumer may skip records produced while it was unavailable.

**Better approach:** Resume from durable checkpoints or use a managed checkpointing solution.

### Processing the same shard from multiple workers without coordination

This can cause duplicate work and conflicting checkpoint updates.

**Better approach:** Use KCL or a reliable shard assignment and lease mechanism.

### Assuming multiple consumers provide exactly-once processing

Consumers can replay records after failures.

**Better approach:** Use stable event IDs, transactional persistence, and idempotent business operations.

### Filtering events at the wrong layer

A consumer's local filtering does not prevent other consumers from reading the same record.

**Better approach:** Use explicit routing or separate streams when filtering requirements justify it.

### Ignoring enhanced fan-out lifecycle

A registered consumer must be active and its subscriptions must be renewed appropriately.

**Better approach:** Monitor registration state, subscription health, and reconnection behavior.

## Production Best Practices

- Give each independent consumer a distinct identity and checkpoint namespace.
- Use enhanced fan-out when shared read throughput causes contention or consumer isolation is required.
- Use KCL when shard coordination, checkpointing, and worker failover become complex.
- Design all consumers for replay and at-least-once processing.
- Use database uniqueness constraints and idempotent event handlers.
- Monitor consumer lag and processing success independently.
- Isolate downstream dependencies when consumer workloads have different resource requirements.
- Use separate IAM roles with least-privilege permissions.
- Implement graceful shutdown and controlled reconnection.
- Validate consumer capacity under realistic ingestion and failure scenarios.
- Review enhanced fan-out and downstream infrastructure costs as the number of consumers grows.

## Key Takeaways

- Multiple Kinesis consumers independently read the same records and maintain separate processing progress; reading a record does not remove it from the stream.
- Shared-throughput consumers use `GetRecords` and compete for shard read capacity, while enhanced fan-out consumers use `SubscribeToShard` and receive dedicated read throughput.
- Every consumer requires independent checkpointing and idempotent processing to recover safely from failures and replay.
- KCL is useful when shard assignment, lease management, checkpointing, and worker coordination become operationally complex.
- Enhanced fan-out isolates Kinesis read throughput, but downstream databases, APIs, and compute resources must still be monitored and scaled independently.