# 01- Troubleshooting Methodology

## Overview

Amazon Kinesis troubleshooting requires a systematic approach across producers, streams, shards, consumers, checkpoints, and downstream systems. A failure that appears to originate in Kinesis may actually be caused by producer throttling, shard capacity constraints, consumer lag, incorrect checkpoint handling, IAM permissions, networking, or downstream processing bottlenecks.

The objective is to identify the failing component, establish the scope and impact, isolate the root cause, and restore reliable data processing without introducing data loss or duplicate side effects.

This methodology applies primarily to **Amazon Kinesis Data Streams**, including applications built with:

- AWS SDK for Python (Boto3)
- Kinesis Client Library (KCL)
- Kinesis Data Firehose integrations
- AWS Lambda event source mappings
- ECS and Kubernetes-based consumers
- Downstream systems such as PostgreSQL, Redis, S3, OpenSearch, and Kafka

Kinesis Data Streams, Data Firehose, and Data Analytics have different operational models. Troubleshooting should begin by identifying which service is involved rather than applying the same diagnostic procedure to every Kinesis workload.

## Kinesis Troubleshooting Architecture

A typical event-streaming architecture contains multiple independently failing components.

```mermaid
flowchart LR
    A[Backend API / Event Producer] --> B[Kinesis Data Stream]
    B --> C[Shard Processing]
    C --> D[Consumer Application]
    D --> E[Validation and Transformation]
    E --> F[PostgreSQL / Redis / S3]
    D --> G[Checkpoint Storage]
    B --> H[CloudWatch Metrics]
    D --> I[Application Logs]
    H --> J[Monitoring and Alerting]
    I --> J
```

A useful troubleshooting model divides the system into the following layers:

| Layer | Responsibility | Typical failure |
|---|---|---|
| Producer | Publishes records | Throttling, authorization errors, serialization failures |
| Stream | Stores records temporarily | Insufficient capacity, incorrect retention |
| Shards | Partition and serve records | Hot shards, throughput exhaustion |
| Consumer | Reads and processes records | Processing exceptions, throttling, lag |
| Checkpointing | Tracks processing progress | Stalled checkpoints, incorrect recovery |
| Downstream | Persists or forwards records | Database saturation, connection failures |
| Infrastructure | Provides networking and permissions | IAM denial, endpoint or DNS failures |
| Observability | Exposes operational state | Missing metrics, incomplete logs, ineffective alarms |

## Establish the Scope of the Incident

Before changing infrastructure or restarting consumers, establish what is failing and how widely the issue is affecting the workload.

### Identify the affected operation

Determine whether the failure occurs during:

- Stream creation or configuration.
- Producer initialization.
- Record publishing.
- Shard discovery.
- Record retrieval.
- Consumer processing.
- Checkpoint persistence.
- Downstream writes.
- Stream retention or data retrieval.

### Classify the impact

| Impact | Symptoms | Priority |
|---|---|---|
| Producer outage | Events are not entering the stream | Critical |
| Partial producer throttling | Some records fail or retry | High |
| Consumer outage | Records accumulate without processing | Critical |
| Consumer lag | Processing continues but falls behind | High |
| Downstream outage | Records are read but not persisted | High |
| Duplicate processing | Business operations execute repeatedly | High |
| Delayed processing | Records are processed outside the expected latency | Medium to high |
| Monitoring failure | Workload health cannot be established | Depends on workload |

### Capture incident context

Record the following information before modifying the system:

- AWS account and Region.
- Stream name and ARN.
- Stream mode: provisioned or on-demand.
- Number of shards, if provisioned.
- Producer and consumer deployment versions.
- Consumer application name.
- Approximate incident start time.
- Recent deployments or configuration changes.
- Relevant CloudWatch metrics.
- Representative error messages and request IDs.
- Downstream database or service health.

Use UTC timestamps when correlating CloudWatch metrics, application logs, and AWS API events.

## Initial Diagnostic Workflow

Start with AWS identity, Region, stream state, and stream configuration. These checks establish whether the correct environment is being investigated.

```mermaid
flowchart TD
    A[Incident Reported] --> B[Verify AWS Identity and Region]
    B --> C[Inspect Stream State]
    C --> D{Stream Active?}
    D -->|No| E[Investigate Provisioning or Configuration]
    D -->|Yes| F[Inspect CloudWatch Metrics]
    F --> G{Producer or Consumer Issue?}
    G -->|Producer| H[Inspect Publishing and Throttling]
    G -->|Consumer| I[Inspect Read Throughput and Lag]
    G -->|Both| J[Inspect Shared Capacity and Configuration]
    H --> K[Correlate Logs and AWS API Errors]
    I --> K
    J --> K
    E --> K
    K --> L[Identify Root Cause]
    L --> M[Apply Controlled Remediation]
    M --> N[Verify Recovery]
```

### Verify AWS identity

```bash
aws sts get-caller-identity
```

Confirm that the caller is using the intended account and role.

### Verify the Region

```bash
aws configure get region
```

Or specify it explicitly:

```bash
export AWS_REGION=ap-south-1
```

A stream can exist in multiple Regions with different names or configurations. Always verify the Region before investigating or changing resources.

### Describe the stream

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Inspect the full stream description:

```bash
aws kinesis describe-stream \
    --stream-name orders-events \
    --region ap-south-1
```

Important fields include:

| Field | Purpose |
|---|---|
| `StreamStatus` | Current stream lifecycle state |
| `StreamModeDetails` | Provisioned or on-demand mode |
| `OpenShardCount` | Number of open shards |
| `RetentionPeriodHours` | Record retention configuration |
| `StreamARN` | Resource identity |
| `EncryptionType` | Encryption configuration |
| `EnhancedMonitoring` | Enabled shard-level metrics |

A stream that is not `ACTIVE` may still be undergoing a lifecycle operation. Avoid issuing conflicting configuration changes while the stream is transitioning.

## Inspect CloudWatch Metrics

CloudWatch is the primary source for identifying Kinesis Data Streams capacity and processing problems.

The namespace for Kinesis Data Streams is:

```text
AWS/Kinesis
```

### Important stream metrics

| Metric | What it indicates | Troubleshooting use |
|---|---|---|
| `IncomingBytes` | Incoming data volume | Producer throughput |
| `IncomingRecords` | Incoming record count | Producer activity |
| `PutRecord.Success` | Successful single-record writes | Producer publishing health |
| `PutRecords.Success` | Successful records in batch writes | Batch publishing health |
| `PutRecords.FailedRecords` | Failed records in batch writes | Partial publishing failures |
| `WriteProvisionedThroughputExceeded` | Write throttling | Write capacity exhaustion |
| `ReadProvisionedThroughputExceeded` | Read throttling | Read capacity exhaustion |
| `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned | Consumer processing lag |
| `GetRecords.Bytes` | Bytes returned by reads | Consumer throughput |
| `GetRecords.Records` | Records returned by reads | Consumer throughput |
| `SubscribeToShard.RateExceeded` | Enhanced fan-out subscription throttling | Consumer subscription behavior |

Metric availability and dimensions depend on the metric and monitoring configuration. Enhanced shard-level monitoring may be required for detailed diagnosis.

### List available metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

### Retrieve incoming record metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Retrieve write throttling metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Retrieve consumer iterator age

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Maximum \
    --region ap-south-1
```

Use `Maximum` when investigating spikes in iterator age. Average values can hide short periods of severe consumer lag.

### Interpret metrics together

Do not diagnose a stream using a single metric.

| Observation | Likely investigation area |
|---|---|
| Incoming records increase while write throttling increases | Producer throughput and shard capacity |
| Incoming records are normal but iterator age increases | Consumer processing capacity |
| Read throttling increases | Consumer read throughput and shard contention |
| Consumer lag increases with downstream latency | Database or external service bottleneck |
| Producer errors increase but incoming records remain low | Producer connectivity, IAM, serialization, or API failures |
| DLQ or application failure counts increase | Consumer business logic and retry behavior |

CloudWatch metrics can be delayed or aggregated. Correlate them with application-level timestamps and request-level errors.

## Troubleshoot Producer Failures

Producers publish records using operations such as `PutRecord` and `PutRecords`.

Common producer problems include:

- Provisioned throughput exceeded.
- Incorrect partition keys.
- Invalid request payloads.
- IAM authorization failures.
- Network timeouts.
- SDK retry exhaustion.
- Partial failures in batch publishing.

### Inspect producer errors

Capture the AWS SDK error code, message, and request ID.

Example Boto3 logging:

```python
import logging
import os

import boto3
from botocore.exceptions import ClientError, BotoCoreError


logger = logging.getLogger(__name__)

kinesis = boto3.client(
    "kinesis",
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)


def publish_event(
    stream_name: str,
    partition_key: str,
    payload: str,
) -> dict:
    try:
        response = kinesis.put_record(
            StreamName=stream_name,
            PartitionKey=partition_key,
            Data=payload.encode("utf-8"),
        )

        logger.info(
            "Kinesis record published",
            extra={
                "stream_name": stream_name,
                "shard_id": response["ShardId"],
                "sequence_number": response["SequenceNumber"],
            },
        )

        return response

    except ClientError as exc:
        error = exc.response.get("Error", {})

        logger.exception(
            "Kinesis publishing failed",
            extra={
                "stream_name": stream_name,
                "error_code": error.get("Code"),
                "error_message": error.get("Message"),
            },
        )
        raise

    except BotoCoreError:
        logger.exception("Kinesis SDK or transport failure")
        raise
```

Do not log sensitive event payloads by default. Use event identifiers and request metadata for correlation.

### Investigate write throttling

For provisioned streams, write capacity is distributed across shards. A hot shard can be throttled even when the overall stream appears to have spare capacity.

Investigate:

- Incoming bytes and records.
- Partition-key distribution.
- Write throttling metrics.
- Record size distribution.
- Producer retry behavior.
- Batch publishing success and failure counts.

### Validate `PutRecords` partial failures

`PutRecords` is a batch API, but it does not provide all-or-nothing semantics.

A successful HTTP response can contain failed records. The producer must inspect `FailedRecordCount` and each corresponding response entry.

```python
def publish_batch(
    client,
    stream_name: str,
    records: list[dict],
) -> None:
    response = client.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_count = response.get("FailedRecordCount", 0)

    if failed_count:
        failed_records = []

        for original, result in zip(
            records,
            response["Records"],
        ):
            if "ErrorCode" in result:
                failed_records.append(
                    {
                        "partition_key": original["PartitionKey"],
                        "error_code": result["ErrorCode"],
                        "error_message": result.get("ErrorMessage"),
                    }
                )

        raise RuntimeError(
            f"{failed_count} Kinesis records failed: {failed_records}"
        )
```

In production, retry only failed records, use bounded exponential backoff with jitter, and preserve event identity. Do not blindly resend the entire batch because successful records may be duplicated.

### Investigate partition-key skew

A partition key determines the shard to which a record is assigned.

If a small number of keys receive most of the traffic, one or more shards may become hot.

For example, this key strategy can create skew:

```python
partition_key = "orders"
```

A higher-cardinality strategy may distribute traffic more evenly:

```python
partition_key = f"customer-{customer_id}"
```

However, partition-key design must preserve required ordering semantics. Randomizing keys can improve distribution but may break per-entity ordering.

## Troubleshoot Shard Capacity and Throttling

In provisioned mode, each shard has fixed read and write capacity limits. A stream can be throttled when traffic exceeds the capacity of an individual shard.

### Inspect shard inventory

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

Inspect stream mode:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.{Mode:StreamModeDetails,Shards:OpenShardCount,Status:StreamStatus}' \
    --region ap-south-1
```

### Understand capacity distribution

A provisioned shard supports up to:

- 1 MiB per second of write throughput.
- 1,000 records per second of writes.
- 2 MiB per second of shared read throughput for standard consumers.

Enhanced fan-out consumers have dedicated read throughput per shard, subject to service limits.

These limits should be considered at the shard level, not only at the stream level. Verify current AWS service quotas and limits before capacity planning.

### Remediation options

| Problem | Possible remediation |
|---|---|
| Overall write capacity insufficient | Increase shard count or evaluate on-demand mode |
| Hot shard | Redesign partition-key distribution |
| Excessive record count | Batch events where appropriate |
| Large records | Reduce payload size or store large objects in S3 and publish references |
| Shared read throughput contention | Reduce consumer polling or use enhanced fan-out |
| Sustained consumer backlog | Scale consumers and optimize processing |

Adding shards does not automatically solve partition-key skew. A key that maps disproportionately to one shard can remain a bottleneck.

## Troubleshoot Consumer Failures

Consumers retrieve records and process them independently of the producer.

A consumer failure can originate from:

- Incorrect shard iterator handling.
- Read throttling.
- Expired iterators.
- Application exceptions.
- Slow downstream writes.
- Excessive processing concurrency.
- Incorrect checkpoint behavior.
- IAM or network failures.

### Validate shard iteration

A basic consumer uses `GetShardIterator` followed by repeated `GetRecords` calls.

```python
import boto3


kinesis = boto3.client("kinesis", region_name="ap-south-1")


def read_shard(
    stream_name: str,
    shard_id: str,
    max_records: int = 100,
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
            Limit=max_records,
        )

        records = response.get("Records", [])

        for record in records:
            process_record(record)

        iterator = response.get("NextShardIterator")

        if not records:
            break


def process_record(record: dict) -> None:
    payload = record["Data"].decode("utf-8")
    print(payload)
```

This example illustrates the read lifecycle. It is not a complete production consumer because it does not persist checkpoints, manage retries, coordinate shard ownership, or handle graceful recovery.

### Understand shard iterator types

| Iterator type | Behavior | Typical use |
|---|---|---|
| `TRIM_HORIZON` | Starts at the oldest retained record | Replay and recovery |
| `LATEST` | Starts with records arriving after iterator creation | Near-real-time processing |
| `AT_SEQUENCE_NUMBER` | Starts at a specific sequence number | Controlled recovery |
| `AFTER_SEQUENCE_NUMBER` | Starts after a specified sequence number | Resume processing |

A common mistake is using `LATEST` during recovery when older unprocessed records must be replayed. This can skip data that arrived before the new iterator was created.

### Investigate iterator expiration

Shard iterators expire after a limited period. Consumers should obtain a new iterator when the previous iterator is no longer valid.

Do not treat iterator expiration as proof of data loss. The correct recovery position depends on the last safely committed checkpoint.

### Investigate consumer lag

Use `GetRecords.IteratorAgeMilliseconds` to understand how far behind the consumer is.

Common causes include:

- Slow database transactions.
- Synchronous calls to external APIs.
- Excessive per-record processing overhead.
- Too few consumer workers.
- Read throttling.
- Large payload deserialization costs.
- Repeated retries of poison records.

Measure processing latency separately from iterator age. Iterator age shows the age of records returned by the consumer, not the complete duration of downstream business processing.

## Troubleshoot Checkpointing and Duplicate Processing

Checkpointing records the consumer's processing progress.

For applications using KCL, checkpoint state is managed through the KCL coordination and lease mechanism, commonly backed by DynamoDB.

A checkpoint should advance only after the corresponding records have been processed successfully and their required side effects have been committed.

### Common checkpoint failures

| Symptom | Possible cause |
|---|---|
| Records replay after restart | Checkpoint was not persisted |
| Records appear to be skipped | Checkpoint advanced before processing completed |
| Checkpoint errors | DynamoDB permissions, throttling, or lease issues |
| Multiple workers process the same shard | Lease coordination or deployment problem |
| Duplicate database writes | Consumer is not idempotent |

### Use idempotent processing

Kinesis delivery and consumer processing should be designed to tolerate retries and replay.

For a PostgreSQL-backed application, use a durable event identifier and a uniqueness constraint.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A processing transaction can insert the event ID and apply the business update atomically:

```python
from sqlalchemy import text


def process_event(connection, event_id: str, order_id: str) -> bool:
    with connection.begin():
        result = connection.execute(
            text(
                """
                INSERT INTO processed_events (event_id)
                VALUES (:event_id)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """
            ),
            {"event_id": event_id},
        )

        if result.scalar_one_or_none() is None:
            return False

        connection.execute(
            text(
                """
                UPDATE orders
                SET event_count = event_count + 1
                WHERE order_id = :order_id
                """
            ),
            {"order_id": order_id},
        )

    return True
```

The event deduplication record and business update must participate in the same database transaction. Otherwise, a crash between the two operations can create inconsistent state.

For KCL consumers, checkpoint only after processing and committing the relevant batch. For custom consumers, persist the last safely processed sequence position using a recovery design that accounts for partial batches and replay.

## Troubleshoot Lambda Event Source Mappings

Lambda can consume Kinesis records through an event source mapping.

Inspect mappings:

```bash
aws lambda list-event-source-mappings \
    --function-name orders-stream-consumer \
    --region ap-south-1
```

Inspect a specific mapping:

```bash
aws lambda get-event-source-mapping \
    --uuid EVENT_SOURCE_MAPPING_UUID \
    --region ap-south-1
```

Important fields include:

- `State`
- `StateTransitionReason`
- `LastProcessingResult`
- `BatchSize`
- `MaximumBatchingWindowInSeconds`
- `ParallelizationFactor`
- `StartingPosition`
- `BisectBatchOnFunctionError`
- `MaximumRetryAttempts`
- `MaximumRecordAgeInSeconds`
- `DestinationConfig`

### Common Lambda consumer failures

| Symptom | Investigation |
|---|---|
| Mapping is disabled | Inspect mapping state and transition reason |
| Function receives no records | Check stream ARN, starting position, and permissions |
| Repeated invocation failures | Inspect Lambda logs and function errors |
| Processing lag increases | Inspect duration, concurrency, and batch size |
| One bad record blocks progress | Review retry and partial batch response configuration |
| Records expire before processing | Review retention and consumer recovery |

### Inspect Lambda logs

```bash
aws logs tail \
    /aws/lambda/orders-stream-consumer \
    --since 30m \
    --follow \
    --region ap-south-1
```

For Kinesis event source mappings, understand the interaction between batch retries, checkpointing, and partial batch response support. Without an appropriate partial batch response strategy, a single failed record can cause a larger batch to be retried.

Do not assume that increasing Lambda concurrency always improves throughput. Kinesis partitioning, shard-level parallelism, downstream capacity, and ordering requirements constrain effective parallelism.

## Troubleshoot Downstream Processing

Kinesis may be operating correctly while the consumer is unable to persist records.

Typical downstream bottlenecks include:

- PostgreSQL connection pool exhaustion.
- Slow SQL queries.
- Redis timeouts.
- External API rate limits.
- S3 upload latency.
- Network packet loss.
- DNS resolution failures.
- Application thread or worker exhaustion.

### Diagnose PostgreSQL bottlenecks

Inspect active sessions:

```sql
SELECT
    state,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY state
ORDER BY connection_count DESC;
```

Inspect long-running queries:

```sql
SELECT
    pid,
    now() - query_start AS duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;
```

Correlate database latency with Kinesis iterator age and consumer processing duration.

### Diagnose Redis connectivity

From the application environment:

```bash
redis-cli -h "$REDIS_HOST" -p 6379 PING
```

For production deployments, verify:

- Security group rules.
- Subnet routing.
- DNS resolution.
- TLS settings.
- Authentication.
- Connection pool limits.
- Redis CPU and memory utilization.

### Diagnose external API throttling

If consumers call external services, inspect:

- HTTP status codes.
- Rate-limit headers.
- Request duration.
- Retry count.
- Connection timeout.
- Read timeout.
- Circuit-breaker state.

Use bounded retries and backpressure. Unbounded retries can cause consumer lag to grow while increasing pressure on an already unhealthy dependency.

## Troubleshoot IAM and Networking

### Inspect the effective AWS identity

```bash
aws sts get-caller-identity
```

### Inspect IAM policies

Check that the producer has the necessary write permissions and the consumer has the necessary read permissions.

Common Kinesis actions include:

| Action | Purpose |
|---|---|
| `kinesis:PutRecord` | Publish one record |
| `kinesis:PutRecords` | Publish a batch |
| `kinesis:DescribeStreamSummary` | Inspect stream metadata |
| `kinesis:ListShards` | Discover shards |
| `kinesis:GetShardIterator` | Obtain a shard iterator |
| `kinesis:GetRecords` | Read records |
| `kinesis:SubscribeToShard` | Use enhanced fan-out |

KCL applications may also require DynamoDB permissions for lease and checkpoint management, along with CloudWatch permissions for metrics.

### Check VPC connectivity

For workloads running in ECS, EC2, or Kubernetes, verify:

- Route table configuration.
- Security group egress.
- Network ACL rules.
- VPC endpoint configuration.
- DNS resolution.
- NAT gateway routing when using public service endpoints.
- Endpoint policies where interface endpoints are used.

Kinesis Data Streams supports interface VPC endpoints through AWS PrivateLink. A VPC endpoint can provide private connectivity without requiring public internet routing.

### Test DNS resolution

```bash
nslookup kinesis.ap-south-1.amazonaws.com
```

### Test HTTPS connectivity

```bash
curl -I https://kinesis.ap-south-1.amazonaws.com
```

A successful HTTPS connection does not prove that the caller is authorized. IAM authorization and API-level validation must still be performed.

## Troubleshoot Retention and Data Availability

Kinesis Data Streams retains records for a configurable period.

A consumer cannot retrieve records that have expired from the stream's retention window.

Inspect retention:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.RetentionPeriodHours'
```

Increase retention when required:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 168 \
    --region ap-south-1
```

Decrease retention only after evaluating replay and recovery requirements:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 24 \
    --region ap-south-1
```

Reducing retention can permanently remove records that consumers have not yet processed.

Before changing retention, establish:

- Maximum expected consumer outage.
- Recovery time objective.
- Backlog size.
- Expected replay duration.
- Downstream recovery capacity.
- Whether records are archived independently in S3.

For workloads requiring long-term replay, archive records to S3 or another durable storage system. Stream retention should not be treated as permanent data storage.

## Use CloudTrail for API-Level Investigation

CloudTrail records supported AWS API activity and helps identify configuration changes, access denials, and unexpected administrative operations.

Investigate:

- Stream creation and deletion.
- Shard-count changes.
- Retention changes.
- Encryption configuration changes.
- IAM policy updates.
- Changes to consumer infrastructure.

Example lookup:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kinesis.amazonaws.com \
    --max-results 50 \
    --region ap-south-1
```

CloudTrail is useful for identifying who changed infrastructure and when. It is not a replacement for application logs or Kinesis data-plane metrics.

## Structured Logging and Correlation

A production Kinesis application should log enough context to correlate a record across the producer, stream, consumer, and downstream services.

Recommended fields:

| Field | Purpose |
|---|---|
| `event_id` | Stable business event identifier |
| `stream_name` | Source stream |
| `shard_id` | Source shard |
| `sequence_number` | Record position |
| `partition_key` | Partitioning context |
| `consumer_name` | Consumer identity |
| `processing_attempt` | Retry context |
| `processing_duration_ms` | Application latency |
| `correlation_id` | Cross-service trace correlation |
| `error_code` | Failure classification |

Example structured log:

```json
{
  "level": "ERROR",
  "event": "kinesis_record_processing_failed",
  "event_id": "evt-10001",
  "stream_name": "orders-events",
  "shard_id": "shardId-000000000001",
  "sequence_number": "49678901234567890123456789012345678901234567890",
  "consumer_name": "orders-worker",
  "processing_attempt": 3,
  "error_code": "DATABASE_TIMEOUT"
}
```

Avoid logging full payloads when they contain personal, financial, or confidential data.

## Production Incident Response

A production response should prioritize restoring safe processing over making broad infrastructure changes.

### Recommended response sequence

1. Confirm the affected stream, account, Region, and application.
2. Determine whether records are still being published.
3. Inspect write and read throttling.
4. Check consumer lag and downstream processing latency.
5. Inspect recent deployments and configuration changes.
6. Identify whether the failure is capacity-related, application-related, or infrastructure-related.
7. Apply the smallest safe remediation.
8. Verify that new records are being processed.
9. Confirm that the backlog is decreasing.
10. Preserve evidence and document the root cause.

### Recovery considerations

| Incident | Recovery approach |
|---|---|
| Producer throttling | Reduce burst traffic, correct partition skew, or increase capacity |
| Consumer crash | Restore the consumer and resume from a valid checkpoint |
| Database outage | Restore database connectivity and resume idempotent processing |
| Poison records | Isolate failures and use a controlled quarantine or recovery process |
| Expired records | Recover from an independent archive if available |
| Incorrect checkpoint | Reconcile the last safe processing position and replay |
| IAM change | Restore the intended least-privilege policy |
| Network failure | Restore routing, DNS, endpoint, or security configuration |

Do not advance checkpoints merely to remove consumer lag. Doing so can permanently skip records that have not been processed.

## Reliability and Scalability Considerations

### Backpressure

Backpressure prevents producers or consumers from overwhelming downstream systems.

Useful techniques include:

- Bounded worker concurrency.
- Queueing within the consumer process.
- Rate-limited downstream requests.
- Circuit breakers.
- Exponential backoff with jitter.
- Batch database writes.
- Controlled producer retries.

A consumer that reads faster than it can persist records may create memory pressure and increase the risk of data loss during process failure.

### Consumer scaling

Scaling depends on the consumer model.

| Consumer model | Scaling consideration |
|---|---|
| `GetRecords` polling | Shared read throughput and shard distribution |
| Enhanced fan-out | Dedicated read throughput per registered consumer |
| KCL | Lease assignment and worker coordination |
| Lambda event source mapping | Shard-level concurrency, batch settings, and parallelization factor |

Adding application instances does not guarantee additional useful throughput. Shard ownership, read limits, ordering requirements, and downstream capacity must be considered.

### High availability

- Deploy consumers across multiple Availability Zones.
- Use durable checkpoint storage.
- Keep consumer processing idempotent.
- Monitor shard and consumer health.
- Maintain sufficient retention for recovery.
- Archive critical events independently.
- Define recovery procedures for regional failures.

Kinesis Data Streams replicates data across Availability Zones within a Region. Cross-Region disaster recovery requires a separate architecture, such as replication into another Region and independent consumer recovery.

## Troubleshooting Common Mistakes

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Increasing shard count without checking partition keys | Hot shards can remain hot | Inspect partition-key distribution |
| Retrying an entire `PutRecords` batch | Successful records can be duplicated | Retry only failed records |
| Using `LATEST` for recovery | Earlier unprocessed records may be skipped | Resume from a valid checkpoint or use an intentional replay position |
| Checkpointing before database commit | Records may be skipped after a crash | Commit business effects before advancing checkpoints |
| Assuming successful API calls mean successful batch writes | `PutRecords` supports partial failure | Inspect every record result |
| Increasing consumer concurrency without downstream analysis | Database or API saturation can worsen | Measure end-to-end processing capacity |
| Using average iterator age only | Lag spikes can be hidden | Inspect maximum iterator age |
| Treating Kinesis as permanent storage | Retention is limited | Archive records independently |
| Logging entire event payloads | Sensitive data may be exposed | Log identifiers and structured metadata |
| Restarting all consumers immediately | Can increase load and duplicate processing | Diagnose checkpoints, leases, and capacity first |

## Troubleshooting Checklist

### Initial investigation

- [ ] Correct AWS account and Region verified.
- [ ] Stream name and ARN confirmed.
- [ ] Stream status checked.
- [ ] Stream mode identified.
- [ ] Incident start time established.
- [ ] Recent deployments and configuration changes reviewed.

### Producer

- [ ] Producer logs inspected.
- [ ] `PutRecord` and `PutRecords` errors classified.
- [ ] Partial batch failures handled.
- [ ] Write throttling metrics inspected.
- [ ] Partition-key distribution evaluated.
- [ ] Retry and timeout behavior reviewed.

### Stream and shards

- [ ] Open shard count checked.
- [ ] Provisioned capacity reviewed where applicable.
- [ ] Retention period verified.
- [ ] Encryption configuration checked.
- [ ] Shard-level metrics inspected when available.

### Consumer

- [ ] Consumer deployment health checked.
- [ ] Read throttling inspected.
- [ ] Iterator age evaluated.
- [ ] Shard iterator handling reviewed.
- [ ] Checkpoint progress verified.
- [ ] Duplicate processing behavior tested.
- [ ] Downstream latency and errors investigated.

### Infrastructure and recovery

- [ ] IAM permissions verified.
- [ ] VPC and endpoint connectivity checked.
- [ ] CloudTrail events reviewed.
- [ ] CloudWatch alarms evaluated.
- [ ] Backlog recovery capacity estimated.
- [ ] Data retention and replay requirements confirmed.
- [ ] Remediation verified with metrics and application logs.

## Interview Questions

**Why can a Kinesis stream experience throttling even when its overall capacity appears sufficient?**

Throughput is distributed across shards. A heavily used partition key can concentrate traffic on one shard, exhausting its capacity while other shards remain underutilized.

**What does `GetRecords.IteratorAgeMilliseconds` indicate?**

It indicates the age of the last record returned by a `GetRecords` call relative to the current time. It is a useful indicator of consumer lag, but it does not measure the complete duration of downstream business processing.

**Why is `PutRecords` partial failure handling important?**

`PutRecords` can successfully accept some records while rejecting others. Producers must inspect individual results and retry only failed records to avoid unnecessary duplicates and request amplification.

**Why should a consumer checkpoint only after successful processing?**

A checkpoint represents progress. Advancing it before committing the corresponding business operation can cause records to be skipped after a crash or restart.

**How do you investigate increasing Kinesis consumer lag?**

Correlate iterator age with read throttling, consumer processing duration, application errors, and downstream latency. Determine whether the bottleneck is Kinesis read capacity, consumer compute, or an external dependency.

**When should enhanced fan-out be considered?**

Enhanced fan-out is useful when multiple independent consumers require dedicated read throughput and low-latency delivery without competing for the shared `GetRecords` read throughput.

## Key Takeaways

- Troubleshoot Kinesis systematically across producers, streams, shards, consumers, checkpointing, and downstream dependencies.
- Correlate CloudWatch metrics with structured application logs instead of relying on a single metric or API response.
- Treat partition-key distribution, partial batch failures, retries, and checkpoint ordering as core reliability concerns.
- Design consumers for duplicate delivery and replay using durable idempotency and safe checkpoint management.
- Preserve sufficient retention and independent event archives so outages and recovery operations do not result in permanent data loss.