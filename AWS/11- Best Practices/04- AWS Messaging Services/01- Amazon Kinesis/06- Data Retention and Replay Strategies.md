# 06- Data Retention and Replay Strategies

## Overview

Amazon Kinesis Data Streams retains records for a configurable period, allowing consumers to process events independently and recover from temporary failures. Retention also enables historical replay, application recovery, and rebuilding downstream data projections.

Retention and replay are important architectural decisions because consumer failures, deployment defects, data corruption, and downstream outages can require events to be processed again.

A production Kinesis architecture should define:

- How long records remain available in the stream.
- Whether events must be archived beyond stream retention.
- How consumers recover from processing failures.
- How historical events are replayed safely.
- How replay workloads affect production consumers.
- How duplicate processing is prevented.
- How recovery objectives are measured.

Kinesis retention is not a replacement for long-term archival or backup. It provides a bounded recovery window. Applications requiring longer historical access should implement an independent archival strategy.

## Understand Kinesis Data Retention

Data retention determines how long Kinesis keeps records available for retrieval.

When a producer publishes a record, Kinesis stores it in the stream. Consumers can retrieve that record while it remains within the configured retention period.

After the retention period expires, the record is no longer available through normal stream consumption.

### Default and Extended Retention

Kinesis Data Streams supports configurable retention.

| Retention configuration | Duration |
|---|---|
| Default retention | 24 hours |
| Minimum configurable retention | 24 hours |
| Maximum configurable retention | 365 days |

Extended retention is useful when consumers may need to recover from long outages or replay historical events.

However, longer retention increases storage costs and does not replace an independent archival strategy.

### Configure Retention Using AWS CLI

Inspect the current stream configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name application-events
```

Update retention to seven days:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name application-events \
    --retention-period-hours 168
```

Update retention to the maximum supported period:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name application-events \
    --retention-period-hours 8760
```

Reduce retention when appropriate:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name application-events \
    --retention-period-hours 24
```

Retention changes should be treated as operational changes because reducing retention can permanently remove records that consumers have not yet processed.

### Configure Retention with Terraform

```hcl
resource "aws_kinesis_stream" "application_events" {
  name             = "application-events"
  retention_period = 168

  stream_mode_details {
    stream_mode = "ON_DEMAND"
  }

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Application = "event-processing"
  }
}
```

The `retention_period` value is expressed in hours.

Use environment-specific configuration rather than hardcoding retention values across every deployment.

## Design a Retention Policy

Retention should be based on recovery requirements, not simply the default service configuration.

Consider the following factors:

- Maximum expected consumer outage.
- Deployment rollback requirements.
- Time required to identify and repair processing defects.
- Historical replay requirements.
- Downstream database recovery time.
- Regulatory and business retention requirements.
- Cost of retaining records.
- Availability of an independent archive.

### Calculate the Required Retention Window

A practical retention policy should cover the maximum expected recovery duration with additional operational headroom.

For example:

| Recovery requirement | Duration |
|---|---:|
| Expected outage detection | 2 hours |
| Incident investigation | 4 hours |
| Application repair and deployment | 6 hours |
| Consumer recovery and catch-up | 8 hours |
| Operational headroom | 4 hours |
| Required retention | 24 hours |

This example illustrates a one-day recovery window. Actual retention should reflect measured recovery times and business requirements.

For critical systems, a seven-day or longer retention window may be appropriate.

### Retention vs Archival

These mechanisms solve different problems.

| Consideration | Kinesis retention | S3 archival |
|---|---|---|
| Primary purpose | Stream consumption and short-term recovery | Long-term storage |
| Retrieval | Stream consumer APIs | S3 object retrieval |
| Retention period | Configurable up to 365 days | Configurable through lifecycle policies |
| Replay | Consumer checkpoint or iterator management | Custom replay pipeline |
| Cost characteristics | Stream retention charges | S3 storage, requests, and retrieval charges |
| Historical analytics | Requires consumption or export | Integrates with Athena and other analytics services |
| Independent backup | Not a substitute | Can provide an independent retained copy |

A common production architecture uses Kinesis for active event distribution and S3 for long-term event storage.

## Archive Kinesis Records to Amazon S3

Archiving records to S3 allows applications to retain events beyond the stream retention period.

It also supports:

- Historical data analysis.
- Regulatory retention.
- Disaster recovery.
- Consumer rebuilding.
- Offline processing.
- Data migration.
- Large-scale event replay.

### Reference Architecture

```mermaid
flowchart TD
    A[Backend Services] --> B[Kinesis Data Stream]

    B --> C[Live Consumer]
    B --> D[Archive Consumer]

    C --> E[Operational Database]
    D --> F[S3 Event Archive]

    F --> G[Athena]
    F --> H[Historical Replay Job]
    H --> I[Replay Stream or Recovery Consumer]
```

The archive consumer should operate independently of the primary business consumer.

This prevents application processing failures from automatically stopping archival.

### Archive Design Considerations

A production archive should preserve enough metadata to support reliable replay.

Recommended fields include:

- Original event ID.
- Event type and schema version.
- Original event timestamp.
- Source stream identifier.
- Shard ID.
- Sequence number.
- Partition key.
- Archive timestamp.
- Original event payload.

Preserving the original event ID is particularly important because replayed events must remain identifiable to downstream idempotency mechanisms.

### S3 Object Organization

Use a predictable partitioning structure.

Example:

```text
s3://application-event-archive/
    environment=production/
        stream=application-events/
            year=2026/
                month=11/
                    day=26/
                        hour=10/
                            part-00001.jsonl
                            part-00002.jsonl
```

Time-based partitioning makes it easier to locate historical records and run targeted replay jobs.

For large archives, consider Parquet for analytical workloads. JSON Lines can be convenient for debugging and replay pipelines.

Avoid creating one tiny S3 object for every individual Kinesis record. Excessive small objects increase request overhead and complicate downstream processing.

### Use Kinesis Data Firehose for Archival

Amazon Data Firehose can deliver streaming data to destinations such as Amazon S3.

It manages buffering and delivery, reducing the amount of custom archive infrastructure required.

Typical architecture:

```mermaid
flowchart LR
    A[Producer] --> B[Kinesis Data Stream]
    B --> C[Kinesis Data Firehose]
    C --> D[Buffering and Transformation]
    D --> E[S3 Archive]
```

Use Firehose when managed delivery and buffering are more valuable than implementing a custom archive consumer.

Considerations:

- Delivery is asynchronous.
- Buffering introduces delivery latency.
- Delivery failures require monitoring and recovery.
- Transformation configuration must preserve replay-required fields.
- Delivery configuration and backup behavior should be validated.
- Firehose and S3 introduce additional cost.

For applications requiring custom archive formats, precise metadata handling, or specialized recovery logic, a dedicated Kinesis consumer may be more appropriate.

## Understand Kinesis Shard Iterators

A shard iterator identifies a position from which a consumer reads records.

The `GetShardIterator` API supports several iterator types.

| Iterator type | Behavior | Typical use |
|---|---|---|
| `TRIM_HORIZON` | Starts from the oldest available record | Full replay within retention |
| `LATEST` | Starts near the current end of the shard | Process newly arriving records |
| `AT_SEQUENCE_NUMBER` | Starts at a specific sequence number | Resume from a known position |
| `AFTER_SEQUENCE_NUMBER` | Starts after a specific sequence number | Continue after a completed record |
| `AT_TIMESTAMP` | Starts at or after a specified timestamp | Time-based replay |

### Use TRIM_HORIZON

`TRIM_HORIZON` is useful when a consumer needs to read all records still available in a shard.

Example:

```bash
aws kinesis get-shard-iterator \
    --stream-name application-events \
    --shard-id shardId-000000000001 \
    --shard-iterator-type TRIM_HORIZON
```

This starts from the oldest available record in the shard.

It does not retrieve records that have already expired from retention.

### Use LATEST

`LATEST` starts reading from the current end of the shard.

It is appropriate when a new consumer should process newly arriving records without replaying historical records.

However, it should not be used when the consumer must recover unprocessed records from before its startup.

### Use AT_TIMESTAMP

Timestamp-based replay is useful when an incident affects a specific time range.

Example:

```bash
aws kinesis get-shard-iterator \
    --stream-name application-events \
    --shard-id shardId-000000000001 \
    --shard-iterator-type AT_TIMESTAMP \
    --timestamp "2026-11-26T10:00:00Z"
```

The timestamp must be supplied in the format expected by the API.

Timestamp-based replay should account for:

- Timestamp precision.
- Event creation time versus Kinesis arrival time.
- Records with identical timestamps.
- Duplicate events at replay boundaries.
- The possibility that the requested timestamp is outside retention.

Use stable event IDs to deduplicate records when replay boundaries overlap.

## Implement Replay with Python and Boto3

A replay consumer can read records from a selected shard and process them through a recovery pipeline.

The following example demonstrates retrieving records from a shard using a timestamp-based iterator.

```python
import base64
import json
from datetime import datetime, timezone

import boto3


def replay_shard(
    stream_name: str,
    shard_id: str,
    start_time: datetime,
) -> None:
    client = boto3.client("kinesis")

    response = client.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType="AT_TIMESTAMP",
        Timestamp=start_time,
    )

    iterator = response["ShardIterator"]

    while iterator:
        result = client.get_records(
            ShardIterator=iterator,
            Limit=1000,
        )

        for record in result["Records"]:
            payload = json.loads(
                base64.b64decode(
                    record["Data"]
                )
            )

            process_replay_event(
                payload=payload,
                sequence_number=record["SequenceNumber"],
                partition_key=record["PartitionKey"],
                shard_id=shard_id,
            )

        iterator = result.get("NextShardIterator")

        if not result["Records"]:
            break


def process_replay_event(
    payload: dict,
    sequence_number: str,
    partition_key: str,
    shard_id: str,
) -> None:
    event_id = payload["event_id"]

    print(
        {
            "event_id": event_id,
            "sequence_number": sequence_number,
            "partition_key": partition_key,
            "shard_id": shard_id,
        }
    )

    # Invoke an idempotent recovery processor here.
```

This is an illustrative replay loop, not a complete production replay service.

A production implementation must also handle:

- Iterator expiration.
- Throttling and transient errors.
- Shard closure and child shard discovery.
- Checkpoint persistence.
- Bounded processing concurrency.
- Retry and quarantine policies.
- Graceful shutdown.
- Replay progress reporting.
- Rate limiting.
- Idempotent downstream writes.

The example stops when a polling response contains no records. A production consumer should not treat an empty response as proof that the shard has been fully replayed. It must continue polling or determine completion using an explicit end-position strategy.

## Replay from a Specific Sequence Number

Sequence numbers identify records within a shard.

They are useful when recovering from a known processing position.

For example:

```bash
aws kinesis get-shard-iterator \
    --stream-name application-events \
    --shard-id shardId-000000000001 \
    --shard-iterator-type AFTER_SEQUENCE_NUMBER \
    --starting-sequence-number 49600000000000000000000000000000000000000000000000000000
```

Use `AFTER_SEQUENCE_NUMBER` when the last successfully processed record is known and the consumer must continue after it.

Use `AT_SEQUENCE_NUMBER` when the specified record itself must be processed again.

Important considerations:

- Sequence numbers are scoped to a shard.
- Do not compare sequence numbers from unrelated shards as global positions.
- A sequence number may no longer be available after retention expires.
- Checkpoints should include the stream and shard context.
- Shard topology changes must be handled during long-running replay.

## Design a Safe Replay Architecture

Replay should not directly interfere with the primary production consumer unless that behavior is intentional.

A safer design separates replay processing from live processing.

### Separate Replay Consumer

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Live Consumer]
    A --> C[Replay Consumer]

    B --> D[Production Database]

    C --> E[Replay Validation]
    E --> F[Idempotency Layer]
    F --> G[Recovery Database or Projection]
```

Benefits:

- Replay workloads can be throttled independently.
- Production consumer latency remains easier to control.
- Recovery can be tested without changing the live consumer checkpoint.
- Replay failures can be isolated.
- Different destinations can be used for validation.

For some recovery scenarios, publishing selected historical events into a separate recovery stream is preferable to having a replay job directly update production databases.

### Replay into the Same Database

Replaying events into the same production database requires strict idempotency.

A replay can otherwise:

- Apply financial transactions twice.
- Trigger duplicate notifications.
- Recreate deleted records.
- Overwrite newer entity state.
- Repeat external API calls.

Use event IDs, unique constraints, business version checks, and explicit replay modes.

### Replay into a Separate Database

A separate target is useful for:

- Rebuilding read models.
- Reconstructing analytics projections.
- Testing new consumer versions.
- Validating historical data transformations.
- Comparing old and new processing logic.

After replay, validate the reconstructed state before promoting it to production.

## Control Replay Throughput

Historical replay can generate a large workload in a short period.

If a replay job reads records faster than the downstream system can process them, it may overload PostgreSQL, Redis, or external APIs.

Replay should have independent throughput controls.

### Apply Rate Limiting

Consider:

- Maximum records per second.
- Maximum bytes per second.
- Maximum concurrent workers.
- Database connection limits.
- External API rate limits.
- Maximum in-flight records.
- Processing latency targets.

Example configuration:

```python
REPLAY_CONFIG = {
    "max_records_per_batch": 500,
    "max_records_per_second": 1000,
    "max_concurrent_workers": 4,
    "max_retries": 5,
    "max_in_flight_batches": 8,
}
```

These values are illustrative and must be tuned through load testing.

### Prioritize Live Traffic

When live and replay workloads share downstream dependencies, live processing should normally receive priority.

Possible strategies:

- Separate worker pools.
- Separate database connection pools.
- Dedicated replay infrastructure.
- Queue-based rate limiting.
- Separate recovery databases.
- Workload-specific resource limits.

Do not allow a historical replay to consume all available database connections.

### Monitor Replay Progress

Track:

- Records discovered.
- Records processed.
- Records skipped as duplicates.
- Records failed.
- Records quarantined.
- Replay throughput.
- Replay start and end positions.
- Estimated remaining work.
- Downstream latency.

A replay job should have an explicit completion condition and a durable progress record.

## Use Checkpoints for Replay Recovery

Long-running replay jobs should persist their progress.

Without checkpoints, a replay job may need to restart from the beginning after a failure.

A replay checkpoint should include enough information to identify its exact processing position.

Example:

```json
{
  "replay_id": "replay-20261126-001",
  "stream_name": "application-events",
  "shard_id": "shardId-000000000001",
  "sequence_number": "49600000000000000000000000000000000000000000000000000000",
  "status": "RUNNING",
  "updated_at": "2026-11-26T10:45:00Z"
}
```

A checkpoint store can be implemented using:

- DynamoDB.
- PostgreSQL.
- A dedicated coordination store.
- KCL checkpointing mechanisms.

### Checkpoint After Successful Processing

The replay sequence should be:

1. Retrieve records.
2. Process records successfully.
3. Commit downstream changes.
4. Persist replay progress.

If the replay job fails after committing business changes but before saving progress, the same records may be processed again.

Therefore, replay consumers must use the same idempotency mechanisms as live consumers.

## Handle Shard Splits and Merges During Replay

Kinesis supports shard splitting and merging.

These operations change the shard topology and affect how records are consumed.

When a shard is split, child shards inherit hash-key ranges from the parent.

A replay system that scans shards must account for shard lineage and closed-shard relationships.

Important considerations:

- A closed shard may still contain records that must be processed.
- Child shards should be processed according to the required parent-child ordering semantics.
- Shard IDs and sequence numbers must be tracked together.
- A replay job must not assume the original shard topology remains unchanged.
- KCL can simplify shard discovery, lease management, and checkpoint coordination.

For custom replay systems, use shard metadata and lineage information rather than relying on a static list of shard IDs.

## Use S3 for Long-Term Replay

Kinesis retention is bounded. S3 provides a separate storage layer for longer-term historical events.

A robust architecture archives events continuously and uses a dedicated replay job to retrieve historical data.

### S3 Replay Workflow

```mermaid
sequenceDiagram
    participant O as Operator
    participant R as Replay Service
    participant S as Amazon S3
    participant P as Processing Pipeline
    participant D as Database

    O->>R: Start replay request
    R->>S: Read selected archive partitions
    S-->>R: Archived events
    R->>P: Submit bounded batches
    P->>D: Idempotent processing
    D-->>P: Transaction committed
    P-->>R: Batch completed
    R->>R: Persist replay checkpoint
    R-->>O: Report replay progress
```

A replay service should support:

- Date and time range selection.
- Event type filtering.
- Tenant or aggregate filtering where appropriate.
- Dry-run validation.
- Rate limits.
- Checkpoint recovery.
- Retry and quarantine.
- Replay audit records.
- Explicit operator authorization.

### Use Athena for Archive Analysis

When events are stored in structured formats such as Parquet, Athena can query historical data without loading the entire archive into an application.

Example:

```sql
SELECT
    event_type,
    COUNT(*) AS event_count
FROM event_archive
WHERE year = '2026'
  AND month = '11'
  AND day = '26'
GROUP BY event_type;
```

This is useful for:

- Estimating replay volume.
- Identifying affected event types.
- Investigating incidents.
- Validating archive completeness.
- Preparing targeted recovery jobs.

Athena is an analytical query service, not a replacement for a controlled event replay processor.

## Manage Retention and Replay Costs

Retention and archival choices affect infrastructure cost.

### Kinesis Retention Costs

Extended retention increases the amount of data stored in the stream and can increase retention-related charges.

Evaluate:

- Stream ingestion volume.
- Average record size.
- Retention period.
- Stream mode.
- Number of streams.
- Regional pricing.
- Applicable service charges.

### S3 Archival Costs

S3 archival costs depend on:

- Storage class.
- Data volume.
- Number of objects.
- PUT and GET requests.
- Lifecycle transitions.
- Retrieval requests and retrieval volume.
- Replication configuration.
- Data transfer.

Use lifecycle policies to move older data into appropriate storage classes when access patterns permit.

Be aware that archival storage classes can introduce retrieval latency and additional retrieval costs.

### Cost Optimization Recommendations

- Keep only the required recovery window in Kinesis.
- Archive records continuously to S3.
- Use compressed formats for large archives.
- Batch records into appropriately sized objects.
- Apply S3 lifecycle policies.
- Avoid unnecessary replay of unaffected event ranges.
- Throttle replay to avoid expensive downstream scaling.
- Monitor storage and retrieval costs separately.

## Secure Retained and Replayed Data

Archived records may contain sensitive application data long after their original processing.

Security controls should apply to both active streams and historical archives.

Recommended controls:

- Encrypt Kinesis streams using AWS KMS where required.
- Use S3 server-side encryption.
- Apply least-privilege IAM policies.
- Restrict archive access to approved roles.
- Enable S3 Block Public Access.
- Use bucket policies and organization-level controls.
- Enable appropriate audit logging.
- Protect replay job credentials.
- Apply data retention and deletion requirements.
- Avoid exposing sensitive payloads in replay logs.

Replay operations should be auditable because they can repeat business actions or expose historical data to additional processing systems.

Record:

- Operator identity.
- Replay job ID.
- Source stream or archive location.
- Requested time range.
- Target system.
- Start and completion timestamps.
- Records processed and failed.
- Approval reference where applicable.

## Monitor Retention and Replay Operations

Retention and replay require both service-level and application-level observability.

### Important Metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Detect consumer lag |
| Consumer processing rate | Measure records processed per second |
| Consumer failure rate | Detect processing instability |
| Archive delivery latency | Measure delay between ingestion and archival |
| Archive object count | Monitor archive creation |
| Oldest unarchived event age | Detect archival gaps |
| Replay records processed | Track replay progress |
| Replay failure count | Detect recovery problems |
| Replay duplicate count | Measure idempotent skips |
| Replay throughput | Monitor recovery speed |
| S3 storage usage | Monitor archival growth |

CloudWatch service metrics should be supplemented with application-level metrics for replay and archival jobs.

### Alerting Recommendations

Configure alerts for:

- Consumer lag approaching the retention boundary.
- Archive delivery failures.
- Increasing archive delivery latency.
- Replay jobs with no progress.
- Unexpected replay failure rates.
- Quarantine growth.
- Storage growth beyond expected capacity.
- Retention configuration changes.
- Replay jobs exceeding their expected duration.

A consumer that falls behind the retention boundary risks losing access to records before they can be processed.

This should be treated as a critical operational condition.

## Common Retention and Replay Mistakes

| Mistake | Why it is dangerous | Recommended approach |
|---|---|---|
| Relying only on default retention | Recovery time may exceed the retention window | Define retention from recovery requirements |
| Treating Kinesis as permanent storage | Records expire | Archive to S3 when longer retention is required |
| Reducing retention without checking consumer lag | Unprocessed records may expire | Verify consumer progress before reducing retention |
| Using `LATEST` for historical recovery | Older records are skipped | Select an appropriate iterator type |
| Replaying directly into production without deduplication | Business operations may execute twice | Enforce stable event IDs and idempotency |
| Running replay at unrestricted speed | Downstream systems may become overloaded | Apply rate limits and bounded concurrency |
| Assuming an empty polling response means replay is complete | Additional records may become available | Use an explicit replay completion strategy |
| Ignoring shard lineage | Records in closed or child shards may be missed | Track shard lifecycle and parent-child relationships |
| Archiving one record per S3 object | Excessive small-object overhead | Buffer and write appropriately sized objects |
| Treating S3 archival as automatically complete | Delivery can fail or fall behind | Monitor archive delivery and verify completeness |
| Replaying without an audit trail | Recovery operations become difficult to investigate | Persist replay job metadata and outcomes |

## Production Retention and Replay Checklist

### Retention

- [ ] Define retention based on recovery requirements.
- [ ] Include outage detection, investigation, and repair time.
- [ ] Validate the configured retention period.
- [ ] Monitor consumer lag against the retention boundary.
- [ ] Review retention changes before deployment.
- [ ] Document retention-related cost assumptions.

### Archival

- [ ] Archive events independently of primary business processing.
- [ ] Preserve event IDs and original metadata.
- [ ] Use predictable S3 partitioning.
- [ ] Avoid excessive small objects.
- [ ] Configure encryption and access controls.
- [ ] Monitor delivery latency and archive failures.
- [ ] Test historical archive retrieval.

### Replay

- [ ] Define replay scope and target.
- [ ] Use stable event IDs.
- [ ] Verify idempotency before production replay.
- [ ] Persist replay checkpoints.
- [ ] Handle shard splits and merges.
- [ ] Apply bounded concurrency and rate limits.
- [ ] Protect live processing capacity.
- [ ] Record replay audit metadata.
- [ ] Validate replay completion and business state.

### Disaster Recovery

- [ ] Define recovery point objective (RPO).
- [ ] Define recovery time objective (RTO).
- [ ] Maintain an independent archive when required.
- [ ] Test restoration and replay procedures.
- [ ] Document replay permissions and operational ownership.
- [ ] Validate downstream capacity during recovery.
- [ ] Perform periodic recovery exercises.

## Key Takeaways

- Kinesis retention provides a bounded recovery window, so retention must be designed around outage duration and recovery requirements.
- Use S3 archival for long-term storage, historical analysis, and replay beyond the Kinesis retention period.
- Select shard iterators according to the recovery position: `TRIM_HORIZON`, `LATEST`, `AT_SEQUENCE_NUMBER`, `AFTER_SEQUENCE_NUMBER`, or `AT_TIMESTAMP`.
- Replay must use stable event IDs, idempotent processing, durable checkpoints, and bounded throughput to avoid duplicate business effects.
- Treat archival, replay, and disaster recovery as independently monitored and tested production workflows.