# 09- Retention and Expired Records

## Overview

Amazon Kinesis Data Streams retains records for a configurable period. Consumers can read records while they remain within the stream's retention window, allowing applications to recover from failures, replay events, and process data asynchronously.

Retention becomes a critical reliability concern when consumers fall behind, remain unavailable, or experience prolonged downstream failures. If records expire before a consumer processes them, they are no longer available through the original stream.

For backend systems, this can result in:

- Lost business events from the consumer's perspective.
- Incomplete database synchronization.
- Missing audit or transaction records.
- Failed data-processing pipelines.
- Incomplete event-driven workflows.
- Inability to replay historical events from the original stream.

Retention is therefore not simply a storage configuration. It is part of the system's recovery, availability, and disaster recovery strategy.

This document covers Kinesis retention behavior, expired records, consumer lag, recovery strategies, extended retention, archival, monitoring, and production practices.

## Understanding Kinesis Data Retention

### What is retention?

Retention defines how long Kinesis keeps records available for consumption after they are written to a stream.

Kinesis Data Streams supports:

- Default retention of 24 hours.
- Configurable extended retention of up to 365 days.

Records become unavailable from the stream after their retention period expires.

Retention applies to records independently of whether a consumer has processed them.

Kinesis does not automatically extend a record's retention because a consumer is unavailable or has not checkpointed its progress.

### Why retention matters

Consider a stream with a 24-hour retention period.

A consumer becomes unavailable because its PostgreSQL database is experiencing an outage. The stream continues accepting records while the consumer remains unavailable.

If the outage lasts longer than the retention period, older records expire before the consumer recovers.

```mermaid
timeline
    title Kinesis Record Retention
    09:00 : Record published
    10:00 : Consumer becomes unavailable
    18:00 : Consumer remains unavailable
    Next day 09:00 : Original record reaches 24-hour retention limit
    Next day 12:00 : Consumer recovers
    Next day 12:00 : Expired record is no longer available
```

The consumer cannot recover the expired record by restarting from its previous checkpoint.

The record must be recovered from an independent archive or another source if one exists.

### Retention behavior

| Property | Behavior |
|---|---|
| Default retention | 24 hours |
| Maximum retention | 365 days |
| Configuration | Per stream |
| Consumer dependency | Records expire regardless of consumer progress |
| Checkpoint dependency | Checkpoints do not extend retention |
| Expired records | No longer available through normal stream reads |
| Extended retention | Can be configured for longer recovery windows |

Retention should be selected based on the maximum expected consumer outage, recovery time, and replay requirements.

## Configuring Retention Period

### Inspect current retention

Use the AWS CLI to inspect the retention period:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events \
  --query 'StreamDescriptionSummary.RetentionPeriodHours' \
  --output text
```

The result is expressed in hours.

### Increase retention

Use `increase-stream-retention-period` to increase the retention period.

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-events \
  --retention-period-hours 168
```

This configures seven days of retention.

### Decrease retention

Use `decrease-stream-retention-period` to reduce retention.

```bash
aws kinesis decrease-stream-retention-period \
  --stream-name orders-events \
  --retention-period-hours 48
```

Decreasing retention can cause records to expire earlier than they would under the previous configuration.

Treat retention reductions as potentially destructive operations.

### Verify the updated retention

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events \
  --query 'StreamDescriptionSummary.RetentionPeriodHours' \
  --output text
```

Retention updates are applied by the service. Verify the resulting configuration rather than assuming the change completed immediately.

### Operational considerations

Before changing retention:

- Confirm the required recovery window.
- Evaluate storage costs.
- Check whether consumers are currently behind.
- Confirm whether an independent archive exists.
- Review the impact of decreasing retention.
- Include retention changes in infrastructure change management.

## Understanding Expired Records

### How records expire

Kinesis retains records according to their age.

Once a record exceeds the configured retention period, it is no longer available for normal retrieval.

For example, consider a stream configured with 48 hours of retention:

```text
Current time:       2026-11-23 12:00
Retention period:   48 hours

Record A:           2026-11-21 10:00 -> Expired
Record B:           2026-11-21 13:00 -> Available
Record C:           2026-11-22 09:00 -> Available
Record D:           2026-11-23 11:00 -> Available
```

The exact expiration boundary depends on record age and service behavior. Applications should not rely on records remaining readable at the precise retention boundary.

### What happens to expired records?

Expired records are no longer available through Kinesis record retrieval APIs.

A consumer attempting to read from an old position can encounter an expired iterator or an error indicating that the requested position is no longer available.

For example, a consumer might encounter an error associated with an expired iterator when attempting to continue from an old sequence position.

The consumer must establish a valid recovery position or recover the missing records from an independent archive.

### Retention does not guarantee processing

A common misconception is that Kinesis keeps records until consumers acknowledge them.

That is not how Kinesis Data Streams works.

Kinesis retention is time-based, not acknowledgment-based.

A record can expire even if:

- No consumer has read it.
- A consumer has read it but not checkpointed it.
- A consumer has repeatedly failed processing it.
- A consumer is waiting for a downstream database.
- A consumer has been unavailable for several days.

This distinction is essential when designing recovery procedures.

## Consumer Lag and Retention Risk

### What is consumer lag?

Consumer lag represents how far a consumer is behind the latest records available in a stream.

For operational purposes, the age of the records being processed is especially important because it indicates how close the consumer is to the retention boundary.

For Kinesis, `GetRecords.IteratorAgeMilliseconds` measures the age of the last record returned by a `GetRecords` call.

It is useful for detecting lag, but it is not a complete measure of end-to-end business processing latency or the exact age of every unprocessed record.

### Relationship between lag and retention

Consider a stream with seven days of retention.

If the oldest records awaiting processing are six days old, the consumer has a limited recovery window.

A temporary slowdown can push the oldest records beyond retention.

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Consumer]
    B --> C{Consumer Processing Rate}
    C -->|Greater than Ingestion| D[Lag Decreases]
    C -->|Equal to Ingestion| E[Lag Remains Stable]
    C -->|Less than Ingestion| F[Lag Increases]
    F --> G{Oldest Required Record Within Retention?}
    G -->|Yes| H[Recover Consumer Capacity]
    G -->|No| I[Records May Expire]
    I --> J[Recover from Archive or Alternate Source]
```

### Monitor retention headroom

A useful operational metric is the estimated remaining retention headroom:

```text
Retention Headroom =
    Retention Period - Age of Oldest Required Unprocessed Record
```

For example:

```text
Retention period:                 168 hours
Oldest required unprocessed age:  120 hours

Retention headroom:                48 hours
```

This is an operational estimate, not a native Kinesis metric.

The oldest required unprocessed record must be determined from consumer progress and stream data. A single iterator-age metric should not automatically be treated as an exact measurement of the oldest unprocessed record across every shard.

### Recommended alert thresholds

For a seven-day retention period:

| Condition | Example threshold | Response |
|---|---:|---|
| Normal lag | Less than 24 hours | Monitor |
| Elevated lag | 24 hours | Investigate throughput |
| High lag | 72 hours | Increase recovery priority |
| Critical lag | 120 hours | Prepare recovery and scaling |
| Near expiration | 144 hours | Escalate immediately |
| Retention exceeded | 168 hours or more | Investigate missing data and archive recovery |

These are example operational thresholds, not AWS defaults.

Set alert thresholds according to the actual retention period and recovery objectives.

## Recovering Consumers Before Records Expire

The preferred recovery strategy is to restore normal consumer processing before records expire.

### Identify the bottleneck

Common causes of increasing consumer lag include:

- Consumer application crashes.
- Insufficient consumer concurrency.
- Database connection exhaustion.
- Slow database queries.
- Downstream API timeouts.
- Kinesis read throttling.
- Lambda invocation throttling.
- Excessive batch processing time.
- Unbounded retries.
- Poison records repeatedly failing processing.

Do not increase consumer capacity before identifying the bottleneck.

For example, increasing Lambda concurrency may increase pressure on an already overloaded PostgreSQL database.

### Estimate processing capacity

Let:

- \(R_i\) = incoming records per second.
- \(R_p\) = successfully processed records per second.
- \(B\) = current backlog in records.

If processing capacity exceeds ingestion:

\[
R_p > R_i
\]

The approximate time required to drain the backlog is:

\[
T = \frac{B}{R_p - R_i}
\]

Example:

```text
Incoming rate:       1,000 records/second
Processing rate:     1,500 records/second
Backlog:             18,000,000 records

Net recovery rate:     500 records/second

Recovery time:
18,000,000 / 500 = 36,000 seconds
                    = 10 hours
```

This estimate assumes stable rates and sufficient downstream capacity.

Actual recovery time can be higher because of retries, uneven shard distribution, variable record sizes, and downstream contention.

### Recovery actions

| Problem | Recommended action |
|---|---|
| Consumer application unavailable | Restore or redeploy the consumer |
| Database bottleneck | Optimize queries and restore database capacity |
| Insufficient processing concurrency | Increase concurrency within downstream limits |
| Kinesis read throttling | Review read capacity and consumer architecture |
| Lambda throttling | Review reserved concurrency and account limits |
| Repeated poison records | Isolate permanent failures and apply a DLQ strategy |
| Downstream API outage | Apply bounded retries and backpressure |
| Uneven shard workload | Investigate partition-key distribution |

### Recovery procedure

1. Identify affected streams and shards.
2. Determine the oldest required unprocessed record.
3. Calculate the remaining retention headroom.
4. Identify the bottleneck.
5. Restore downstream dependencies.
6. Increase consumer capacity carefully.
7. Monitor iterator age and processing throughput.
8. Verify that the backlog is decreasing.
9. Confirm that records are being processed before expiration.
10. Reconcile business data after recovery.

## Extended Retention

### When to use extended retention

Extended retention is useful when consumers may need more than 24 hours to recover or when applications require a longer replay window.

Common use cases include:

- Business-critical event processing.
- Delayed batch consumers.
- Financial event pipelines.
- Data processing workloads.
- Consumer deployments with long maintenance windows.
- Recovery from regional or infrastructure incidents.
- Applications requiring controlled event replay.

### Advantages

- Provides more time to recover failed consumers.
- Reduces the risk of losing access to unprocessed records.
- Supports longer replay windows.
- Helps recover from prolonged downstream outages.
- Provides flexibility for operational maintenance.

### Limitations

- Increases stream storage costs.
- Does not provide permanent archival.
- Does not prevent records from eventually expiring.
- Does not guarantee exactly-once processing.
- Does not replace independent backups or event archives.

### Retention planning

Choose a retention period based on recovery requirements rather than selecting the maximum by default.

| Workload | Example retention |
|---|---:|
| Low-risk real-time notifications | 24 hours |
| Standard microservice event processing | 48–72 hours |
| Business-critical event pipelines | 7 days |
| Data engineering workloads | 7–30 days |
| Extended recovery and replay requirements | 30–365 days |

These are illustrative planning ranges. Actual values should be derived from recovery objectives, traffic patterns, costs, and downstream dependencies.

## Archiving Records for Long-Term Recovery

### Why archival is necessary

Extended retention is still finite.

If records must remain available for months or years, use an independent archival strategy.

Amazon S3 is commonly used to store long-term event data.

A typical architecture uses Amazon Data Firehose to deliver records from Kinesis Data Streams to S3.

```mermaid
flowchart TD
    A[Backend Services] --> B[Kinesis Data Streams]
    B --> C[Real-Time Consumer]
    C --> D[PostgreSQL]
    B --> E[Amazon Data Firehose]
    E --> F[Amazon S3 Archive]
    F --> G[Replay or Recovery Pipeline]
    G --> H[Recovery Consumer]
    H --> D
```

The archive provides a recovery source independent of the original stream's retention window.

### Amazon Data Firehose integration

Amazon Data Firehose can consume records from Kinesis Data Streams and deliver them to destinations such as S3.

Example architecture:

- Backend services publish events to Kinesis.
- Real-time consumers process events.
- Firehose reads the stream.
- Firehose buffers records.
- Firehose delivers data to S3.
- Recovery pipelines read archived records when required.

Firehose delivery is asynchronous and buffered. It should not be treated as a synchronous backup confirmation for every individual Kinesis write.

The recovery design must account for delivery delay, failed delivery, and archive completeness.

### Configure an S3 delivery stream

Example AWS CLI command:

```bash
aws firehose create-delivery-stream \
  --delivery-stream-name orders-events-archive \
  --delivery-stream-type KinesisStreamAsSource \
  --kinesis-stream-source-configuration \
    RoleARN=arn:aws:iam::123456789012:role/firehose-kinesis-role,KinesisStreamARN=arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events \
  --extended-s3-destination-configuration \
    RoleARN=arn:aws:iam::123456789012:role/firehose-s3-role,BucketARN=arn:aws:s3:::company-event-archive,Prefix=orders-events/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/
```

This illustrates the source and destination configuration. Production deployments should use the current Firehose API schema and configure buffering, compression, encryption, logging, and error output explicitly.

### S3 archival considerations

Use a partitioned object layout:

```text
s3://company-event-archive/
    orders-events/
        year=2026/
            month=11/
                day=23/
                    ...
```

Consider:

- Server-side encryption.
- Bucket policies restricting access.
- Versioning where appropriate.
- Lifecycle transitions to lower-cost storage classes.
- Object retention requirements.
- Access logging and audit controls.
- Compression and data format.
- Schema versioning.
- Cross-account or cross-Region replication where required.

### Archive completeness

Do not assume that configuring Firehose automatically guarantees that every event has been archived successfully.

Monitor:

- Firehose delivery success and failure metrics.
- Delivery latency.
- S3 object creation.
- Failed delivery records.
- Source and destination volume reconciliation.

For critical workloads, periodically reconcile published event counts or other independently measurable source and archive indicators.

## Recovering Expired Records

### Can expired records be recovered from Kinesis?

No. Once records expire, they are no longer available through the original Kinesis stream.

The consumer cannot retrieve them by:

- Restarting the application.
- Reusing an old sequence number.
- Reusing an old checkpoint.
- Creating a new shard iterator.
- Increasing the retention period after expiration.

Increasing retention affects records that remain eligible for retention; it does not restore records that have already expired.

### Recovery sources

| Recovery source | Description | Consideration |
|---|---|---|
| Amazon S3 archive | Long-term event storage | Requires an archive pipeline |
| Database audit tables | Previously persisted business changes | May not contain the original event payload |
| Transactional outbox | Original events persisted by the producer | Depends on outbox retention |
| Source system | Original business data | Reconstructing events may not reproduce historical state |
| Replicated event stream | Independent copy of events | Requires replication and monitoring |

### Recovery from S3

A recovery application can read archived objects and republish events into a dedicated recovery stream or process them directly.

Example Python implementation for reading newline-delimited JSON from an S3 object:

```python
import json
from collections.abc import Iterator

import boto3

s3 = boto3.client("s3")


def read_archived_events(
    bucket: str,
    key: str,
) -> Iterator[dict]:
    response = s3.get_object(
        Bucket=bucket,
        Key=key,
    )

    body = response["Body"]

    for line in body.iter_lines():
        if not line:
            continue

        yield json.loads(line)
```

This example assumes the archive contains newline-delimited JSON.

The actual Firehose output format depends on its configuration. If records are compressed, transformed, or stored in Parquet, the recovery reader must handle that format.

### Republish recovered events

A recovery application can republish records to a dedicated Kinesis stream.

```python
import json

import boto3

kinesis = boto3.client("kinesis")


def publish_recovered_event(
    event: dict,
    stream_name: str,
) -> dict:
    return kinesis.put_record(
        StreamName=stream_name,
        PartitionKey=event["aggregate_id"],
        Data=json.dumps(event).encode("utf-8"),
    )
```

Preserve the original application event ID.

Do not replace it with a new ID during replay, because doing so can bypass downstream idempotency checks.

### Recovery safety

Before replaying archived records:

- Verify archive integrity.
- Confirm the target consumer supports the event schema.
- Preserve original event IDs.
- Preserve aggregate versions and timestamps.
- Avoid replaying events already applied successfully.
- Use a controlled replay rate.
- Monitor downstream capacity.
- Record replay progress.
- Reconcile final business state.

A recovery pipeline should be resumable. It should not restart from the beginning after every failure without tracking which archived objects and records have already been processed.

## Retention and Consumer Checkpoints

### How checkpoints interact with retention

A checkpoint records consumer progress, but it does not reserve records in Kinesis.

For example:

```text
Retention period: 7 days

Day 1:
  Consumer processes records through sequence 5000.
  Checkpoint is persisted.

Day 2:
  Consumer becomes unavailable.

Day 9:
  Consumer restarts using the old checkpoint.
```

Records older than the retention period may no longer be available.

The consumer cannot recover missing records solely from its checkpoint.

### KCL considerations

KCL stores coordination and checkpoint state in DynamoDB.

The checkpoint may remain available even when the corresponding Kinesis records have expired.

This can create a situation where the consumer has valid coordination state but cannot retrieve the required historical records.

A recovery procedure should distinguish between:

- Checkpoint state.
- Available stream records.
- Shard lineage.
- Expired sequence positions.
- Archived records.

Do not delete KCL lease or checkpoint state as an automatic response to an expired iterator. Doing so can create additional recovery problems and may cause unnecessary replay.

### Lambda considerations

Lambda event source mappings maintain their own processing progress.

If a consumer remains behind long enough, records can expire before successful processing.

Relevant configuration includes:

- `MaximumRecordAgeInSeconds`.
- `MaximumRetryAttempts`.
- `BisectBatchOnFunctionError`.
- `FunctionResponseTypes`.
- `DestinationConfig`.

These settings influence failure handling and retry behavior, but they do not extend Kinesis retention.

Configure them together with stream retention and an independent recovery strategy.

## Monitoring and Alerting

Retention monitoring should combine stream metrics, consumer progress, and archive health.

### CloudWatch metrics

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Measures age of the last record returned by a `GetRecords` call |
| `IncomingRecords` | Tracks incoming record volume |
| `IncomingBytes` | Tracks incoming data volume |
| `ReadProvisionedThroughputExceeded` | Detects read throttling |
| `WriteProvisionedThroughputExceeded` | Detects write throttling |
| Lambda `IteratorAge` | Tracks age of records processed by a Lambda event source mapping |
| Lambda `Errors` | Identifies failed invocations |
| Lambda `Throttles` | Identifies invocation throttling |

The exact metrics and dimensions available depend on the consumer type and monitoring configuration.

### Application-level metrics

Track additional metrics:

| Metric | Purpose |
|---|---|
| `consumer_oldest_unprocessed_age_seconds` | Estimates age of the oldest required unprocessed record |
| `consumer_checkpoint_age_seconds` | Measures time since the last successful checkpoint |
| `consumer_processing_rate` | Measures successful records per second |
| `consumer_backlog_estimate` | Estimates pending processing work |
| `consumer_recovery_time_estimate` | Estimates time required to drain the backlog |
| `archive_delivery_lag_seconds` | Tracks archive delivery delay |
| `archive_delivery_failures_total` | Counts archive delivery failures |
| `expired_record_recovery_total` | Tracks records recovered from independent archives |

These are application-defined metrics rather than native Kinesis metrics.

### Alerting recommendations

| Condition | Severity | Action |
|---|---|---|
| Iterator age increasing | Warning | Investigate consumer throughput |
| Consumer checkpoint not advancing | High | Inspect processing failures |
| Lag approaches retention window | Critical | Start recovery actions |
| Archive delivery failures | High | Investigate Firehose and S3 |
| Consumer outage exceeds recovery objective | Critical | Activate incident recovery procedure |
| Records confirmed expired | Critical | Identify missing data and recover from archive |

Alert thresholds should be based on the actual retention period and the application's recovery objectives.

### Example CloudWatch alarm

The following example creates an alarm for a consumer with a seven-day retention period.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-consumer-high-iterator-age \
  --namespace AWS/Kinesis \
  --metric-name GetRecords.IteratorAgeMilliseconds \
  --dimensions Name=StreamName,Value=orders-events \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 86400000 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts
```

This example assumes the metric is available with the specified dimensions for the consumer configuration.

The threshold is 24 hours, expressed in milliseconds.

For shard-level monitoring, configure the appropriate metric dimensions and enhanced monitoring as required.

## Infrastructure as Code

Retention should be managed through infrastructure as code to keep environments consistent.

### Terraform example

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-events"
  retention_period = 168

  stream_mode_details {
    stream_mode = "ON_DEMAND"
  }

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Service     = "orders"
    ManagedBy   = "terraform"
  }
}
```

This configures seven days of retention.

The KMS key resource and its policy must also be configured appropriately.

### Retention changes through Terraform

Changing `retention_period` updates the stream configuration.

Review the planned change before applying it:

```bash
terraform plan
terraform apply
```

A reduction in retention can make older records expire sooner.

Treat retention reductions as high-impact infrastructure changes.

### Configuration management recommendations

- Keep retention values in environment-specific variables.
- Use longer recovery windows for critical production workloads where justified.
- Review retention changes during code review.
- Apply policy checks to prevent accidental reductions.
- Monitor deployed configuration for drift.
- Keep archive configuration under infrastructure as code.
- Test retention and recovery behavior in non-production environments.

## Cost Considerations

Longer retention increases the amount of data stored by Kinesis.

The actual cost depends on:

- Incoming data volume.
- Record size.
- Retention period.
- Stream mode and applicable pricing.
- AWS Region.
- Additional monitoring and consumer costs.

For planning purposes, retained storage grows approximately with ingestion volume multiplied by retention duration.

For example:

```text
Average incoming data:  10 GB/day
Retention period:       7 days

Approximate retained data:
10 GB × 7 = 70 GB
```

This is a simplified estimate. Actual billed storage depends on AWS service metering and the stream configuration.

### Cost optimization

- Select retention based on recovery objectives.
- Archive long-term data to S3.
- Use appropriate S3 lifecycle transitions.
- Compress archived data where supported.
- Remove unnecessary duplicate archives.
- Monitor stream utilization.
- Avoid keeping maximum retention without a business requirement.

Do not reduce retention solely to minimize costs if doing so violates recovery objectives.

## Disaster Recovery Considerations

Retention is one component of disaster recovery, not a complete disaster recovery solution.

A robust architecture should define:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Maximum acceptable consumer outage.
- Stream retention period.
- Archive delivery objectives.
- Cross-Region recovery requirements.
- Replay procedures.
- Data reconciliation procedures.

### Example recovery architecture

```mermaid
flowchart TD
    A[Producer Services] --> B[Primary Kinesis Stream]
    B --> C[Primary Consumer]
    C --> D[Primary Database]

    B --> E[Firehose]
    E --> F[S3 Archive]

    F --> G[Recovery Pipeline]
    G --> H[Recovery Kinesis Stream]
    H --> I[Recovery Consumer]
    I --> J[Recovery Database]
```

For critical systems, consider independent recovery infrastructure in another AWS Region.

Cross-Region replication and archival should be designed to account for:

- Replication lag.
- IAM permissions.
- KMS key availability.
- Network connectivity.
- S3 replication configuration.
- Event ordering.
- Duplicate delivery.
- Recovery consumer idempotency.

A replicated stream or archive should not be assumed to be perfectly synchronized with the primary stream.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming records remain until acknowledged | Kinesis retention is time-based | Monitor consumer lag against retention |
| Increasing retention after records expire | Previously expired records cannot be restored | Use independent archives |
| Treating checkpoints as record backups | Checkpoints store progress, not event payloads | Maintain durable event archives |
| Setting retention to 24 hours without recovery analysis | Long outages can exceed the recovery window | Define retention from RTO and recovery requirements |
| Ignoring archive delivery failures | The archive may have gaps | Monitor and reconcile delivery |
| Assuming Firehose delivery is synchronous | Records are buffered and delivered asynchronously | Account for delivery latency |
| Increasing consumer concurrency without capacity planning | Downstream systems may become overloaded | Scale based on end-to-end capacity |
| Replaying records with new event IDs | Deduplication may fail | Preserve original event IDs |
| Decreasing retention without impact analysis | Records can expire earlier | Review changes and inspect current lag |
| Treating iterator age as exact backlog size | Iterator age is an age metric, not a record count | Combine it with application-level progress metrics |
| Relying only on stream retention for disaster recovery | Retention is finite and regional | Use independent archival and recovery procedures |

## Production Best Practices

- Configure retention according to recovery objectives and expected outage duration.
- Monitor consumer lag continuously.
- Alert before the oldest required records approach expiration.
- Ensure consumer processing capacity exceeds ingestion during recovery.
- Keep checkpoints aligned with successful durable processing.
- Archive critical events independently of stream retention.
- Monitor Firehose delivery and S3 archive completeness.
- Preserve original event IDs and aggregate versions during replay.
- Use idempotent consumers to tolerate duplicate delivery.
- Test recovery from expired records using archived data.
- Maintain documented replay procedures.
- Apply access controls and encryption to archives.
- Review retention changes through infrastructure as code.
- Reconcile business state after large-scale recovery operations.

## Interview Questions and Answers

### What is the default retention period of Kinesis Data Streams?

The default retention period is 24 hours. It can be extended up to 365 days.

### What happens when a Kinesis record expires?

The record becomes unavailable through normal Kinesis retrieval APIs. A consumer cannot recover it using an old sequence number or checkpoint.

### Does increasing retention restore already expired records?

No. Increasing retention affects the configured retention period but does not restore records that have already expired.

### Does Kinesis retain records until consumers process them?

No. Retention is time-based and independent of consumer acknowledgment or checkpoint progress.

### How do you prevent data loss during a prolonged consumer outage?

Configure sufficient retention, monitor consumer lag, restore processing capacity quickly, and maintain an independent archive such as Amazon S3 for long-term recovery.

### Is iterator age the same as consumer backlog size?

No. Iterator age measures the age of the last record returned by a `GetRecords` call. It does not directly provide the number of pending records or end-to-end processing latency.

### Why is S3 useful for Kinesis disaster recovery?

S3 provides durable, independent storage for long-term event archives. Archived records can be used to rebuild downstream state or replay events after the original Kinesis retention period has expired.

### Does Amazon Data Firehose guarantee immediate archival?

No. Firehose buffers records and delivers them asynchronously. Delivery latency and failures must be monitored.

### What is the difference between retention and archival?

Retention controls how long records remain available in the Kinesis stream. Archival stores records independently for longer-term access, audit, and recovery.

### How should a consumer recover after records have expired?

Identify the missing time range, locate the corresponding archived records, validate the archive, and replay them through a controlled recovery pipeline while preserving event IDs and business ordering.

## Key Takeaways

- Kinesis retention is time-based, with a default of 24 hours and a maximum of 365 days.
- Consumer checkpoints do not extend retention or protect records from expiration.
- Monitor consumer lag and retention headroom to recover before records expire.
- Use S3 archival and controlled replay pipelines for recovery beyond the stream retention window.
- Design recovery around idempotency, event ordering, archive completeness, and measurable RTO/RPO requirements.