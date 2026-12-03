# 03- Producers and Consumers Questions

## Overview

Producers and consumers are the two primary application components interacting with Amazon Kinesis Data Streams.

Producers publish records into a stream, while consumers retrieve and process those records. Their design determines ingestion reliability, throughput, ordering, processing latency, recovery behavior, and overall system scalability.

For backend engineers, understanding producer and consumer behavior is essential when designing event-driven microservices, telemetry pipelines, transaction-processing systems, and real-time analytics platforms.

This document covers common interview questions, Boto3 implementation patterns, consumer architectures, checkpointing, retries, concurrency, and production considerations.

## Producer Fundamentals

### What Is a Kinesis Producer?

A producer is an application or service that publishes records to a Kinesis Data Stream.

Common producer implementations include:
- Python backend services using Boto3.
- Java applications using the Kinesis Producer Library (KPL).
- AWS Lambda functions.
- Containerized applications running on ECS or Kubernetes.
- IoT devices and telemetry agents.
- Application services publishing domain events.

A producer typically performs the following operations:

1. Creates or serializes an event.
2. Selects a partition key.
3. Publishes the record using the Kinesis API.
4. Handles throttling and transient failures.
5. Records the result for monitoring and troubleshooting.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant P as Producer
    participant K as Kinesis Stream
    participant S as Shard

    API->>P: Create business event
    P->>P: Serialize event
    P->>P: Select partition key
    P->>K: PutRecord
    K->>S: Route using partition key
    S-->>K: Store record
    K-->>P: Sequence number and shard ID
    P-->>API: Publish result
```

### What Is a Kinesis Record?

A Kinesis record contains:

| Field | Description |
|---|---|
| `Data` | Binary payload containing the application event |
| `PartitionKey` | Application-provided key used for shard routing |
| `SequenceNumber` | Sequence assigned to the stored record |
| `ShardId` | Shard where the record was stored |
| `ExplicitHashKey` | Optional hash value used for explicit routing |
| `ApproximateArrivalTimestamp` | Approximate timestamp associated with record arrival |

The producer supplies the record data and partition key. Kinesis assigns the sequence number and shard placement.

### What Is the Difference Between PutRecord and PutRecords?

Kinesis provides two primary APIs for publishing records.

| Feature | PutRecord | PutRecords |
|---|---|---|
| Records per request | One | Multiple |
| Batch publishing | No | Yes |
| Partial batch failure | Not applicable | Possible |
| Per-record result | One result | Result for each entry |
| Ordering behavior | Supports ordering through the individual record operation | Does not guarantee ordering of records in the batch |
| Typical usage | Individual event publishing | High-volume ingestion |

**PutRecord** is useful when:
- Records are published individually.
- Simpler per-record error handling is preferred.
- Ordering requirements influence publishing behavior.

**PutRecords** is useful when:
- Ingestion volume is high.
- Batching can reduce request overhead.
- The application can handle partial failures.

Neither API provides arbitrary exactly-once business processing.

### How Does PutRecord Work?

The producer sends a request containing the stream name, partition key, and record payload.

Kinesis:
1. Validates the request.
2. Calculates the partition-key hash unless an explicit hash key is supplied.
3. Determines the target shard.
4. Stores the record.
5. Returns the shard ID and sequence number.

Python example:

```python
import json
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)


def publish_event(event: dict) -> dict:
    response = kinesis.put_record(
        StreamName="order-events",
        Data=json.dumps(event).encode("utf-8"),
        PartitionKey=str(event["order_id"]),
    )

    return {
        "shard_id": response["ShardId"],
        "sequence_number": response["SequenceNumber"],
    }
```

The sequence number identifies the record's position within its shard. It should not be treated as a global sequence across the stream.

### What Is the Difference Between Sequence Number and Partition Key?

| Partition Key | Sequence Number |
|---|---|
| Supplied by the producer | Assigned by Kinesis |
| Determines record placement | Identifies record position within a shard |
| Influences ordering scope | Supports reading and checkpointing |
| Usually represents a business grouping | Represents stream-level record progression |

A partition key is an input to routing. A sequence number is part of the stored record's metadata.

## Producer Reliability

### How Do You Handle Producer Failures?

Producer failures can occur because of:
- Network interruptions.
- AWS service throttling.
- Temporary service errors.
- Invalid stream configuration.
- Incorrect IAM permissions.
- Payload size violations.
- Application serialization failures.

A production producer should classify errors and apply appropriate retry behavior.

| Failure type | Recommended handling |
|---|---|
| Network timeout | Retry with bounded backoff |
| Throttling | Retry with exponential backoff and jitter |
| Temporary service error | Retry according to policy |
| Invalid request | Fix the request; do not retry unchanged |
| Access denied | Correct IAM or resource policy |
| Stream not found | Verify deployment and configuration |
| Serialization error | Reject or quarantine the invalid event |

### How Do You Implement Retry Logic?

Retries should use exponential backoff with jitter.

The delay can be calculated as:

\[
delay = random(0, \min(cap, base \times 2^{attempt}))
\]

This prevents many producers from retrying simultaneously after a shared failure.

Python example:

```python
import random
import time
import boto3
from botocore.exceptions import (
    ClientError,
    ConnectionClosedError,
    EndpointConnectionError,
    ReadTimeoutError,
)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)

RETRYABLE_CODES = {
    "ProvisionedThroughputExceededException",
    "InternalFailure",
    "ServiceUnavailable",
}

RETRYABLE_EXCEPTIONS = (
    ConnectionClosedError,
    EndpointConnectionError,
    ReadTimeoutError,
)


def publish_with_retry(
    stream_name: str,
    event: dict,
    partition_key: str,
    max_attempts: int = 5,
) -> dict:
    import json

    payload = json.dumps(event).encode("utf-8")

    for attempt in range(max_attempts):
        try:
            return kinesis.put_record(
                StreamName=stream_name,
                Data=payload,
                PartitionKey=partition_key,
            )

        except ClientError as exc:
            error_code = exc.response["Error"]["Code"]

            if error_code not in RETRYABLE_CODES:
                raise

        except RETRYABLE_EXCEPTIONS:
            pass

        if attempt == max_attempts - 1:
            raise RuntimeError(
                "Unable to publish event after retries"
            )

        delay = min(10.0, 0.5 * (2 ** attempt))
        time.sleep(random.uniform(0, delay))

    raise RuntimeError("Unexpected publishing failure")
```

This example demonstrates application-level retries. Production implementations should also:
- Configure SDK retry behavior deliberately.
- Set appropriate connection and read timeouts.
- Bound total retry duration.
- Emit retry metrics.
- Preserve the same application event ID across attempts.
- Avoid unbounded retries in request-serving threads.

A critical issue is ambiguous publication outcomes. If the service stores a record but the producer loses the response, retrying can publish a duplicate. Consumers must therefore support idempotent processing.

### What Happens When PutRecords Partially Fails?

`PutRecords` is not an atomic batch operation.

Some records may succeed while others fail.

The response includes:
- `FailedRecordCount`.
- A result entry for each submitted record.
- Sequence numbers and shard IDs for successful entries.
- Error codes and messages for failed entries.

The producer must inspect individual results and retry only failed entries.

Example:

```python
def publish_batch(kinesis, stream_name, records):
    response = kinesis.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_records = []

    for record, result in zip(records, response["Records"]):
        if "ErrorCode" in result:
            failed_records.append({
                "record": record,
                "error_code": result["ErrorCode"],
                "error_message": result.get("ErrorMessage"),
            })

    return {
        "failed_count": response["FailedRecordCount"],
        "failed_records": failed_records,
    }
```

A production retry implementation should preserve the original record-to-result association and use bounded retries.

Do not resend the entire batch blindly. Successfully published records could be duplicated.

### Does Kinesis Guarantee Exactly-Once Publishing?

No general exactly-once business-processing guarantee exists.

Consider this sequence:

1. Producer sends a record.
2. Kinesis stores the record.
3. The response is lost because of a network interruption.
4. Producer retries.
5. The same logical event is stored again.

The stream can contain duplicate logical events.

Use a stable application-generated event ID:

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "order_id": "ORD-10025",
  "schema_version": 1
}
```

Consumers should use this identifier to detect duplicate business events.

### What Is the Transactional Outbox Pattern?

The transactional outbox pattern addresses the dual-write problem between a database transaction and event publication.

Without an outbox:

```text
Update PostgreSQL
       |
       v
Publish to Kinesis
```

If the database transaction succeeds but publishing fails, the system can lose the event.

With an outbox:

```mermaid
flowchart TD
    A[Backend API] --> B[Database Transaction]
    B --> C[Business Data Update]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[Kinesis Data Stream]
    G --> H[Consumers]
```

The business update and outbox insertion occur in the same database transaction.

A separate publisher reads pending outbox records and publishes them to Kinesis.

The publisher marks records as delivered only after successful publication.

This provides durable publication intent, but duplicate publication remains possible if the publisher crashes after publishing and before marking the outbox record as delivered.

Consumers must remain idempotent.

## Producer Implementation Patterns

### How Would You Integrate Kinesis with Django?

A Django application can publish events through a dedicated service layer.

Avoid embedding Kinesis publishing logic directly inside model methods or database signals.

Example:

```python
import json
import boto3

from django.conf import settings


class KinesisEventPublisher:
    def __init__(self):
        self.client = boto3.client(
            "kinesis",
            region_name=settings.AWS_REGION,
        )

    def publish(self, event: dict) -> dict:
        return self.client.put_record(
            StreamName=settings.KINESIS_STREAM_NAME,
            Data=json.dumps(event).encode("utf-8"),
            PartitionKey=str(event["order_id"]),
        )
```

For critical business events, use a transactional outbox rather than relying on a direct publish call inside a request transaction.

### Should a REST API Publish Directly to Kinesis?

It depends on the application's reliability and latency requirements.

**Direct publishing:**

```text
Client
  |
  v
FastAPI / Django
  |
  v
Kinesis
  |
  v
Response
```

Advantages:
- Simple architecture.
- Immediate publication result.
- Fewer components.

Limitations:
- API latency depends on Kinesis availability.
- A timeout can create ambiguous publication outcomes.
- Database updates and event publication may not be atomic.

**Outbox-based publishing:**

```text
Client
  |
  v
Backend API
  |
  v
PostgreSQL Transaction
  |
  +---- Business Record
  |
  +---- Outbox Record
             |
             v
       Background Publisher
             |
             v
          Kinesis
```

This is preferable when the business transaction must not succeed without durable event-publication intent.

## Consumer Fundamentals

### What Is a Kinesis Consumer?

A consumer retrieves records from a Kinesis Data Stream and processes them.

Typical consumer responsibilities include:
- Discovering stream shards.
- Retrieving records.
- Deserializing payloads.
- Validating event schemas.
- Executing business logic.
- Handling failures.
- Maintaining processing progress.
- Recovering after restarts.

Common consumer implementations include:
- Python applications using Boto3.
- Java applications using KCL.
- AWS Lambda event source mappings.
- Managed analytics services.
- Custom containerized applications.

### How Does a Kinesis Consumer Read Records?

A low-level consumer commonly follows this sequence:

1. Discover available shards.
2. Obtain a shard iterator.
3. Call `GetRecords`.
4. Process returned records.
5. Save processing progress.
6. Request subsequent records using the returned iterator.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant K as Kinesis
    participant S as Shard

    C->>K: GetShardIterator
    K-->>C: ShardIterator
    C->>K: GetRecords
    K->>S: Read records
    S-->>K: Records
    K-->>C: Records + NextShardIterator
    C->>C: Process records
    C->>C: Persist checkpoint
    C->>K: GetRecords using next iterator
```

A consumer must manage the iterator lifecycle and checkpoint strategy correctly.

### What Is a Shard Iterator?

A shard iterator identifies the position from which a consumer reads records in a shard.

Kinesis supports different iterator types.

| Iterator type | Starting position |
|---|---|
| `TRIM_HORIZON` | Oldest available record within retention |
| `LATEST` | Records arriving after the iterator position is established |
| `AT_SEQUENCE_NUMBER` | Record with the specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Record immediately after the specified sequence number |
| `AT_TIMESTAMP` | Record at or after a specified timestamp |

Example:

```python
response = kinesis.get_shard_iterator(
    StreamName="order-events",
    ShardId="shardId-000000000000",
    ShardIteratorType="TRIM_HORIZON",
)

shard_iterator = response["ShardIterator"]
```

The iterator is used to retrieve records from the shard.

Shard iterators expire after a limited period. Consumers should obtain a new iterator when necessary.

### What Is the Difference Between TRIM_HORIZON and LATEST?

| TRIM_HORIZON | LATEST |
|---|---|
| Starts from the oldest available record | Starts near the current end of the stream |
| Useful for historical processing | Useful for processing newly arriving records |
| Can create substantial initial backlog | Can skip records that arrived before iterator establishment |
| Supports replay within retention | Does not provide historical replay |

Choose the iterator type according to the consumer's recovery and processing requirements.

A consumer that must process all retained events should not blindly use `LATEST` after a restart.

### What Is GetRecords?

`GetRecords` retrieves records from a shard using a shard iterator.

Example:

```python
response = kinesis.get_records(
    ShardIterator=shard_iterator,
    Limit=100,
)

records = response["Records"]
next_iterator = response.get("NextShardIterator")
```

Important considerations:
- The API can return fewer records than requested.
- An empty response does not necessarily indicate that the stream is finished.
- Consumers should continue polling while the shard remains open.
- The response provides a new iterator for subsequent reads.
- Consumers must respect read-throughput limits.

For shared-throughput consumption, read capacity is shared among consumers.

### How Do You Build a Basic Python Consumer?

```python
import json
import time
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)


def process_event(event: dict) -> None:
    event_type = event.get("event_type")

    if event_type == "order.created":
        print(f"Processing order: {event['order_id']}")


def consume_shard(
    stream_name: str,
    shard_id: str,
) -> None:
    iterator_response = kinesis.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType="TRIM_HORIZON",
    )

    iterator = iterator_response["ShardIterator"]

    while iterator:
        response = kinesis.get_records(
            ShardIterator=iterator,
            Limit=100,
        )

        for record in response["Records"]:
            try:
                event = json.loads(
                    record["Data"].decode("utf-8")
                )
                process_event(event)

            except Exception:
                # Production code should quarantine or otherwise
                # durably handle poison records before advancing.
                raise

        iterator = response.get("NextShardIterator")

        if not response["Records"]:
            time.sleep(1)
```

This is a basic polling example, not a complete production consumer.

It does not implement:
- Durable checkpointing.
- Shard discovery.
- Parent and child shard coordination.
- Idempotency.
- Retry classification.
- Poison-record handling.
- Graceful shutdown.
- Dynamic polling based on lag.

A production implementation should address these responsibilities explicitly or use KCL.

## Consumer Checkpointing and Recovery

### What Is Checkpointing?

Checkpointing records the consumer's processing progress.

A checkpoint allows a consumer to resume from a known position after:
- Application restart.
- Worker crash.
- Deployment.
- Network interruption.
- Consumer reassignment.

Kinesis itself does not automatically maintain an application's business-processing checkpoint when using the low-level APIs.

The consumer application or consumer library must manage progress.

### Why Is Checkpointing Important?

Consider a consumer processing 1,000 records.

If it crashes after processing 700 records, it needs a reliable recovery position.

Without checkpointing, it may:
- Reprocess all 1,000 records.
- Skip records if progress is incorrectly maintained.
- Lose track of partially completed work.

A durable checkpoint reduces unnecessary replay, but it must never advance beyond work that has been safely completed.

### When Should a Consumer Checkpoint?

The safe sequence is:

```text
Read Records
     |
     v
Process Records
     |
     v
Persist Business Changes
     |
     v
Commit Checkpoint
```

Do not checkpoint before durable business processing.

Otherwise, a crash can cause records to be skipped permanently from the application's processing perspective.

### What Happens If a Consumer Crashes After Processing but Before Checkpointing?

The consumer may read the same records again after recovery.

This creates duplicate processing.

The correct solution is idempotent business processing.

For example, use a database table with a unique event ID:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Within one database transaction:
1. Insert the event ID.
2. If the ID already exists, skip duplicate business processing.
3. Apply the business update.
4. Commit the transaction.
5. Advance the checkpoint only after durable completion.

The idempotency record and business update should be committed atomically.

### What Happens If a Consumer Checkpoints Before Processing?

This creates a data-loss risk.

Example:

```text
Read Event
    |
    v
Checkpoint Event
    |
    v
Application Crashes
    |
    v
Event Is Not Reprocessed
```

The consumer has advanced its progress without completing the business operation.

The correct approach is to persist business effects before checkpointing.

## Consumer Architectures

### What Is the Difference Between Shared Throughput and Enhanced Fan-Out?

Kinesis supports multiple consumer models.

| Feature | Shared Throughput | Enhanced Fan-Out |
|---|---|---|
| Read capacity | Shared among consumers | Dedicated throughput per registered consumer |
| Consumption API | `GetRecords` | `SubscribeToShard` |
| Consumer isolation | Limited by shared capacity | Better read-throughput isolation |
| Typical usage | Small number of consumers | Multiple independent high-throughput consumers |
| Cost | Included in applicable stream consumption model | Additional enhanced fan-out charges |

Enhanced fan-out provides dedicated read throughput per registered consumer per shard, subject to service limits.

It is useful when several applications independently consume the same stream and shared throughput becomes a bottleneck.

### What Is the Kinesis Client Library?

The Kinesis Client Library (KCL) is a library for building distributed Kinesis consumers.

It handles important consumer coordination responsibilities, including:
- Shard discovery.
- Shard processing coordination.
- Lease management.
- Checkpointing.
- Worker coordination.
- Shard lifecycle handling.

KCL commonly uses a lease coordination mechanism backed by a DynamoDB table.

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[Shard Discovery]
    B --> C[KCL Workers]

    C --> D[Worker 1]
    C --> E[Worker 2]
    C --> F[Worker 3]

    D --> G[DynamoDB Lease Table]
    E --> G
    F --> G

    D --> H[Business Processing]
    E --> H
    F --> H
```

**Advantages:**
- Reduces custom shard-management code.
- Supports distributed worker coordination.
- Provides checkpointing facilities.
- Handles shard topology changes.

**Limitations:**
- Introduces additional configuration and operational complexity.
- Requires lease coordination infrastructure.
- Does not automatically guarantee idempotent business processing.
- Requires understanding of lease ownership and checkpoint behavior.

Use KCL when consumer lifecycle and distributed coordination justify the additional abstraction.

### What Is the Difference Between KCL and Boto3 Polling?

| Boto3 polling | KCL |
|---|---|
| Low-level API integration | Higher-level consumer library |
| Application manages shard discovery | Library manages shard discovery |
| Application manages checkpoints | Library provides checkpointing mechanisms |
| Application coordinates workers | Library provides distributed coordination |
| More implementation flexibility | Less custom lifecycle code |
| Suitable for controlled, simpler consumers | Suitable for distributed production consumers |

Boto3 is useful for understanding the underlying APIs and implementing specialized consumers.

KCL is generally preferable when a distributed application needs robust shard coordination and checkpoint management.

### What Is the Difference Between Kinesis Consumers and SQS Consumers?

| Kinesis | SQS |
|---|---|
| Streaming data model | Message queue model |
| Records remain available during retention | Messages are deleted after successful processing |
| Multiple independent consumers can read the same records | Consumers generally compete for messages in a queue |
| Consumer manages sequence/checkpoint progress | Queue manages visibility and deletion |
| Ordering is shard-scoped | Standard queue has best-effort ordering; FIFO supports message-group ordering |
| Suitable for event streams and replay | Suitable for asynchronous task distribution |

Kinesis is not a direct replacement for SQS.

Use Kinesis when independent consumers need access to a retained event stream. Use SQS when the primary requirement is asynchronous work distribution.

## Consumer Reliability and Failure Handling

### How Do You Handle Consumer Processing Failures?

Classify failures before deciding how to recover.

| Failure | Recommended strategy |
|---|---|
| Temporary database outage | Retry with bounded backoff |
| Network timeout | Retry according to policy |
| Invalid event schema | Quarantine and alert |
| Business validation failure | Apply domain-specific rejection handling |
| Downstream rate limit | Backoff and control concurrency |
| Application bug | Stop unsafe processing, deploy a fix, replay where appropriate |

Kinesis does not provide a native SQS-style dead-letter queue for arbitrary consumer failures.

The application must implement a quarantine or failure-handling mechanism.

Possible destinations include:
- Amazon SQS.
- Amazon S3.
- A separate Kinesis stream.
- A durable database table.

A record should not be checkpointed until it has been successfully processed or durably transferred to an approved failure-handling destination.

### What Is a Poison Pill Record?

A poison pill is a record that repeatedly causes consumer processing to fail.

Examples:
- Invalid JSON.
- Missing required fields.
- Unsupported schema version.
- Malformed data.
- Unexpected business state.

A single poison record can block progress if the consumer repeatedly retries it without a recovery strategy.

Recommended handling:

1. Capture the record's event ID and metadata.
2. Record the failure reason.
3. Persist the record to a quarantine destination.
4. Confirm that quarantine storage succeeded.
5. Advance processing progress according to the application's recovery policy.
6. Alert the responsible team.

Never silently discard a poison record.

### How Do You Prevent Duplicate Processing?

Use application-level idempotency.

A consumer should not assume that each record is processed only once.

A robust pattern uses:
- Stable event IDs.
- Database uniqueness constraints.
- Atomic business updates.
- Durable processing records.
- Provider idempotency keys for external side effects.

Example:

```python
from django.db import transaction, IntegrityError

from myapp.models import Order, ProcessedEvent


def process_order_event(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(
                event_id=event_id,
            )
        except IntegrityError:
            return

        Order.objects.filter(
            external_id=event["order_id"],
        ).update(
            status=event["data"]["status"],
        )
```

The uniqueness constraint on `ProcessedEvent.event_id` must exist in the database.

The event marker and business update must be part of the same transaction.

For external APIs, use the provider's idempotency mechanism where available. A database transaction cannot atomically commit an external HTTP request.

### How Do You Handle Consumer Backpressure?

Backpressure prevents consumers from overwhelming downstream systems.

For example, a consumer may read records faster than PostgreSQL can process them.

Without backpressure:

```text
Kinesis
   |
   v
Consumer
   |
   v
Unbounded Task Queue
   |
   v
PostgreSQL Overloaded
```

With bounded processing:

```text
Kinesis
   |
   v
Consumer
   |
   v
Bounded Worker Pool
   |
   v
PostgreSQL
```

Recommended practices:
- Limit worker concurrency.
- Bound in-memory queues.
- Monitor database connection pool utilization.
- Reduce polling when downstream processing is saturated.
- Use batching where appropriate.
- Separate ingestion from expensive business processing when necessary.

Backpressure should be designed across the entire pipeline, not only at the consumer.

## Lambda-Based Consumers

### How Does AWS Lambda Consume Kinesis Records?

AWS Lambda can consume Kinesis Data Streams through an event source mapping.

Lambda polls the stream and invokes the configured function with batches of records.

```mermaid
flowchart TD
    A[Producer] --> B[Kinesis Data Stream]
    B --> C[Lambda Event Source Mapping]
    C --> D[Lambda Function]
    D --> E[Business Processing]
    E --> F[Database or Downstream API]
```

The event source mapping manages polling and invocation.

The Lambda function does not normally call `GetRecords` itself when using this integration.

### What Is the Difference Between Lambda and KCL Consumers?

| Lambda event source mapping | KCL |
|---|---|
| Managed integration with Lambda | Consumer library for application-managed workers |
| AWS manages polling and invocation | Application operates KCL workers |
| Scaling controlled through event source mapping configuration | Worker capacity and coordination managed through KCL |
| Partial batch response supported | Application defines processing and checkpoint behavior |
| Suitable for event-driven serverless processing | Suitable for long-running distributed consumers |

Choose based on execution model, workload duration, scaling requirements, and operational control.

### What Are Partial Batch Failures in Lambda?

A Lambda invocation may receive multiple Kinesis records.

If one record fails, retrying the entire batch can cause already processed records to be processed again.

Partial batch failure reporting allows the function to identify the failed record position so the event source mapping can retry from the appropriate point.

For Kinesis, the response uses `batchItemFailures` with a sequence number.

Example:

```python
def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        sequence_number = (
            record["kinesis"]["sequenceNumber"]
        )

        try:
            process_record(record)

        except Exception:
            failures.append({
                "itemIdentifier": sequence_number,
            })

    return {
        "batchItemFailures": failures,
    }
```

Configure the event source mapping with:

```text
FunctionResponseTypes:
  - ReportBatchItemFailures
```

Important considerations:
- The response must follow the expected Lambda schema.
- Failed records can cause later records in the same shard to be retried.
- Idempotency remains necessary.
- A poison record can block shard progress if it is not handled appropriately.
- Batch size, retry policy, and bisect behavior should be configured deliberately.

### How Does Lambda Concurrency Relate to Kinesis Shards?

Lambda concurrency for Kinesis event source mappings is influenced by shard count, batching configuration, parallelization settings, and the event source mapping's execution model.

A single shard does not automatically mean that every possible Lambda processing pattern is limited to one invocation in all configurations.

However, records from a shard have ordering and checkpoint dependencies that affect safe parallel processing.

Tune:
- Batch size.
- Maximum batching window.
- Parallelization factor.
- Function timeout.
- Event source mapping retry behavior.
- Stream retention.
- Downstream capacity.

For ordered workloads, increasing parallelization must be evaluated carefully.

## Performance and Scaling

### How Do You Improve Producer Throughput?

Common approaches include:
- Use `PutRecords` when batching is appropriate.
- Use KPL where aggregation and high-throughput publishing justify it.
- Reuse SDK clients.
- Use asynchronous publishing where suitable.
- Distribute partition keys effectively.
- Monitor write throttling.
- Apply bounded retries.
- Avoid unnecessary serialization overhead.

KPL can aggregate multiple user records into Kinesis records, reducing the number of service records used for ingestion. Consumer applications must support deaggregation when required.

### What Is Kinesis Producer Library?

The Kinesis Producer Library (KPL) is a library designed to improve producer performance.

It supports:
- Record aggregation.
- Asynchronous publishing.
- Batching.
- Retry handling.
- Metrics.
- Efficient ingestion at high volume.

KPL is particularly useful for high-throughput producer workloads.

However, it adds deployment and runtime dependencies. Evaluate its compatibility with the application language and operational environment.

### How Do You Improve Consumer Throughput?

Possible approaches:
- Increase the number of processing workers.
- Use enhanced fan-out when shared throughput is insufficient.
- Process records in batches.
- Reduce expensive serialization and deserialization.
- Optimize database operations.
- Use bulk inserts or updates where appropriate.
- Apply bounded concurrency.
- Avoid excessive checkpoint frequency.
- Monitor consumer lag.

Increasing consumer concurrency without controlling downstream capacity can make the system less reliable.

### What Is Consumer Lag?

Consumer lag represents the delay between records arriving in the stream and the consumer processing them.

A common Kinesis metric is:

`GetRecords.IteratorAgeMilliseconds`

A high value indicates that the consumer is reading records significantly behind the stream's latest records.

Possible causes:
- Insufficient worker capacity.
- Slow business processing.
- Database bottlenecks.
- Downstream API latency.
- Consumer crashes.
- Read throttling.
- Poor batching configuration.

Consumer lag should be monitored alongside application-level processing latency and error rates.

## Security and Operational Considerations

### What IAM Permissions Does a Producer Need?

A producer commonly requires:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/order-events"
    }
  ]
}
```

Grant only the publishing operations required by the application.

Do not use wildcard stream permissions when a specific stream ARN is sufficient.

### What IAM Permissions Does a Consumer Need?

A low-level consumer commonly requires permissions such as:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/order-events"
    }
  ]
}
```

Additional permissions may be required for:
- Enhanced fan-out registration and subscription.
- KCL lease management in DynamoDB.
- CloudWatch metrics.
- Checkpoint storage.
- Quarantine destinations.
- KMS encryption.

The exact permissions depend on the consumer architecture.

### How Should Producers and Consumers Be Deployed?

For containerized workloads, producers and consumers can run independently.

Example:

```text
Kubernetes Cluster
    |
    +---- Producer Deployment
    |         |
    |         v
    |      Kinesis
    |
    +---- Consumer Deployment
              |
              v
        Processing Workers
              |
              v
          PostgreSQL
```

Recommended practices:
- Use IAM roles for service accounts or an equivalent workload identity mechanism.
- Avoid embedding AWS access keys in images.
- Configure graceful shutdown.
- Use readiness and liveness probes appropriately.
- Set CPU and memory requests and limits.
- Apply bounded concurrency.
- Scale consumers using lag and processing metrics.
- Ensure shutdown does not advance checkpoints beyond completed work.

### What Should You Monitor?

| Component | Metrics and signals |
|---|---|
| Producer | Incoming records, incoming bytes, publish latency, retries, throttling |
| Stream | Shard-level throughput, write throttling, read throttling |
| Consumer | Iterator age, processing latency, processed records, failures |
| Database | Connection pool usage, transaction latency, query failures |
| External APIs | Request latency, throttling, error rates |
| Recovery | Checkpoint progress, replay volume, quarantined records |

Kinesis CloudWatch metrics should be combined with application-level metrics.

A stream can report successful record ingestion while the consumer is failing to process the events.

### What Are the Main Cost Considerations?

Costs depend on:
- Capacity mode.
- Data ingestion volume.
- Data retrieval.
- Enhanced fan-out usage.
- Retention configuration.
- Optional long-term archival.
- Lambda invocations.
- CloudWatch monitoring.
- KCL coordination resources.

Batching and aggregation can reduce request overhead, but should not compromise ordering, observability, or failure handling.

## Scenario-Based Interview Questions

### Scenario: Your Producer Receives a Timeout After Publishing an Event. What Do You Do?

**Expected answer:**

I would treat the outcome as potentially ambiguous because Kinesis may have stored the record even though the producer did not receive the response.

I would apply a bounded retry policy with exponential backoff and jitter, preserve the same application event ID, and ensure that consumers are idempotent.

For business-critical publication, I would use a transactional outbox so that publication intent is durably recorded.

### Scenario: Your Consumer Processes a Record but Crashes Before Checkpointing. What Happens?

The record may be read again after recovery.

The consumer must use idempotent processing to prevent duplicate business effects.

The business transaction should commit before the checkpoint advances.

### Scenario: Your Consumer Is Falling Behind. How Would You Troubleshoot It?

I would investigate:
1. `GetRecords.IteratorAgeMilliseconds`.
2. Per-shard read throughput and throttling.
3. Consumer processing duration.
4. Worker concurrency and CPU utilization.
5. Database connection pool saturation.
6. Downstream API latency.
7. Retry and error rates.

I would scale workers only after identifying whether the bottleneck is in reading, processing, or downstream dependencies.

### Scenario: One Invalid Record Keeps Blocking Your Consumer. How Would You Handle It?

I would classify it as a poison record.

The consumer would capture the record and failure details, persist it to a quarantine destination, verify durable storage, and then advance progress according to the defined recovery policy.

I would alert the owning team and provide a controlled replay mechanism.

### Scenario: Two Applications Need to Consume the Same Stream Independently. What Would You Use?

I would create independent consumer applications.

If shared read throughput becomes a bottleneck, I would evaluate enhanced fan-out to provide dedicated read throughput to registered consumers.

Each application would maintain independent processing progress.

### Scenario: Would You Use Celery or Kinesis for Background Processing?

They solve different problems.

- Kinesis is suitable for retained event streams with multiple independent consumers and replay requirements.
- Celery is suitable for distributing asynchronous application tasks through a broker.
- SQS is suitable for durable asynchronous work distribution and competing consumers.

The choice depends on whether the workload is event streaming, task execution, or queue-based work distribution.

## Best Practices

- Use stable application-generated event IDs.
- Select partition keys based on business ordering and traffic distribution.
- Prefer the transactional outbox pattern for critical database-to-stream publication.
- Use `PutRecords` when batching improves ingestion efficiency.
- Inspect every `PutRecords` response entry and retry only failures.
- Use bounded exponential backoff with jitter.
- Reuse Boto3 clients rather than creating one for every record.
- Use durable checkpoints and advance them only after successful processing.
- Make consumers idempotent.
- Quarantine poison records instead of silently skipping them.
- Use KCL when distributed shard coordination justifies it.
- Evaluate enhanced fan-out for independent high-throughput consumers.
- Apply backpressure to protect databases and external services.
- Monitor producer throttling, consumer lag, processing latency, and failure rates.
- Test producer retries, consumer restarts, duplicate events, partial batch failures, and replay procedures.

## Key Takeaways

- Producers publish records using partition keys; Kinesis determines shard placement and assigns sequence numbers.
- `PutRecords` supports batching but can partially fail, so producers must inspect and retry individual failed entries.
- Consumers retrieve records through shard iterators and must manage processing progress through reliable checkpointing.
- Checkpoint only after durable business processing, and use idempotency to handle duplicate delivery and recovery.
- Production consumer reliability depends on shard coordination, bounded concurrency, backpressure, failure handling, and monitoring.