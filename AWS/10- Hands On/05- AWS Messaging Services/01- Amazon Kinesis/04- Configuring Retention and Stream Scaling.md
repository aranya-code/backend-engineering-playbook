# 04- Configuring Retention and Stream Scaling

## Overview

Amazon Kinesis Data Streams provides configurable record retention and scalable stream capacity. These capabilities determine how long records remain available for consumption and how much data a stream can ingest and deliver.

Retention and scaling are closely related operational concerns:

- **Retention** determines the recovery window available to consumers.
- **Capacity mode** determines how stream throughput is managed.
- **Shard scaling** adjusts provisioned capacity and record distribution.
- **Partition-key distribution** determines whether available capacity is used efficiently.

A stream can have sufficient aggregate capacity but still experience throttling when traffic is concentrated on a small number of shards. Similarly, increasing retention does not solve consumer lag if records are not processed before they expire.

This document covers retention configuration, provisioned and on-demand capacity, shard splitting and merging, scaling strategies, monitoring, and production operational practices.

## Stream Retention

### What Is Retention?

Retention is the period for which Kinesis Data Streams stores records and makes them available to consumers.

The default retention period is 24 hours. It can be increased up to 365 days.

Retention allows consumers to recover from:

- Application outages.
- Consumer deployment failures.
- Temporary downstream database failures.
- Processing bugs.
- Delayed analytics workloads.
- Replay and backfill requirements.

Retention is not a permanent archival mechanism. If records must be preserved beyond the configured retention period, consumers should archive them to Amazon S3 or another durable storage system.

### Retention Characteristics

| Property | Value |
|---|---|
| Default retention | 24 hours |
| Minimum retention | 24 hours |
| Maximum retention | 365 days |
| Configuration scope | Individual stream |
| Effect | Determines how long records remain available |
| Storage behavior | Older records expire automatically |

Retention is configured at the stream level, not individually for each record.

### Retention Lifecycle

```mermaid
flowchart LR
    A["Producer Publishes Record"] --> B["Kinesis Stores Record"]
    B --> C["Consumer Reads Record"]
    C --> D["Consumer Processes Record"]
    B --> E["Retention Window"]
    E --> F["Record Expires"]
    F --> G["Record No Longer Available"]
```

A consumer that falls behind must catch up before the oldest required records expire.

For example, if a stream retains records for 24 hours and a consumer remains unavailable for 30 hours, records older than the retention window may no longer be available for replay.

## Inspect Retention Configuration

### Using AWS CLI

Inspect the stream's retention period:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.RetentionPeriodHours"
```

Example output:

```json
24
```

Inspect the complete stream summary:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Relevant fields include:

- `StreamName`
- `StreamStatus`
- `StreamModeDetails`
- `RetentionPeriodHours`
- `OpenShardCount`
- `StreamARN`

### Using Python Boto3

```python
import boto3

session = boto3.Session(
    region_name="ap-south-1",
)

kinesis = session.client("kinesis")

response = kinesis.describe_stream_summary(
    StreamName="orders-events",
)

summary = response["StreamDescriptionSummary"]

print("Stream:", summary["StreamName"])
print("Status:", summary["StreamStatus"])
print("Retention:", summary["RetentionPeriodHours"], "hours")
print("Open shards:", summary["OpenShardCount"])
```

Use `DescribeStreamSummary` for routine inspection. It returns summary information without requiring the application to retrieve the complete shard description.

## Increase Retention Period

Use `increase-stream-retention-period` to extend the retention window.

For example, increase retention to seven days:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 168 \
    --region ap-south-1
```

Common retention values:

| Retention period | Hours |
|---|---:|
| 1 day | 24 |
| 3 days | 72 |
| 7 days | 168 |
| 14 days | 336 |
| 30 days | 720 |
| 90 days | 2160 |
| 180 days | 4320 |
| 365 days | 8760 |

The operation is asynchronous. Verify the resulting configuration rather than assuming the change has completed immediately.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.RetentionPeriodHours"
```

### Boto3 Example

```python
def increase_retention(
    client,
    stream_name: str,
    retention_hours: int,
) -> None:
    if not 24 <= retention_hours <= 8760:
        raise ValueError(
            "Retention must be between 24 and 8760 hours"
        )

    client.increase_stream_retention_period(
        StreamName=stream_name,
        RetentionPeriodHours=retention_hours,
    )
```

Use this operation when the existing recovery window is insufficient for expected outages or replay workflows.

## Decrease Retention Period

Retention can also be reduced.

For example, restore the default 24-hour retention:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-events \
    --retention-period-hours 24 \
    --region ap-south-1
```

Reducing retention can make older records unavailable sooner. Evaluate consumer lag and recovery requirements before applying the change.

Do not reduce retention simply to lower storage costs without understanding the impact on recovery and replay.

### Boto3 Example

```python
def decrease_retention(
    client,
    stream_name: str,
    retention_hours: int,
) -> None:
    if not 24 <= retention_hours <= 8760:
        raise ValueError(
            "Retention must be between 24 and 8760 hours"
        )

    client.decrease_stream_retention_period(
        StreamName=stream_name,
        RetentionPeriodHours=retention_hours,
    )
```

The API operation must be selected according to the direction of the change. Use `IncreaseStreamRetentionPeriod` for an increase and `DecreaseStreamRetentionPeriod` for a decrease.

## Retention and Consumer Recovery

Retention determines how much time a consumer has to recover from an outage.

Consider an order-processing architecture:

```mermaid
flowchart TD
    A["Order Service"] --> B["Kinesis Stream"]
    B --> C["Order Consumer"]
    C --> D["PostgreSQL"]

    C -. "Temporary Failure" .-> E["Consumer Unavailable"]
    E --> F["Consumer Restart"]
    F --> B
    B --> C
```

If the consumer restarts within the retention period, it can resume from its durable checkpoint.

If required records have expired, Kinesis cannot provide them through normal stream reads.

### Calculate a Recovery Window

Retention should account for:

- Maximum expected consumer downtime.
- Detection and incident response time.
- Deployment rollback time.
- Database recovery time.
- Replay and reprocessing duration.
- Operational safety margin.

For example:

| Recovery consideration | Expected duration |
|---|---:|
| Incident detection | 30 minutes |
| Application recovery | 2 hours |
| Downstream database recovery | 3 hours |
| Consumer backlog processing | 4 hours |
| Safety margin | 6 hours |
| Total | 15.5 hours |

A 24-hour retention period may be sufficient for this scenario, but the final configuration should account for unexpected delays and business recovery requirements.

### Retention Is Not a Substitute for Archival

For long-term event storage, use an architecture that writes records to Amazon S3.

```mermaid
flowchart TD
    A["Producer"] --> B["Kinesis Data Stream"]
    B --> C["Application Consumer"]
    B --> D["Amazon Data Firehose"]
    C --> E["PostgreSQL"]
    D --> F["Amazon S3"]
    F --> G["Athena / Data Lake"]
```

Amazon Data Firehose can deliver streaming data to supported destinations, including Amazon S3.

Archival provides a separate recovery and analytics layer. It should not depend exclusively on the stream's retention period.

## Kinesis Capacity Modes

Kinesis Data Streams supports two capacity modes:

- Provisioned
- On-demand

The capacity mode determines how ingestion and read capacity are managed.

| Feature | Provisioned | On-demand |
|---|---|---|
| Capacity management | Explicit shard configuration | AWS-managed capacity |
| Scaling | Manual or automated shard changes | Automatic capacity management |
| Throughput planning | Shard-level planning required | Less manual capacity planning |
| Traffic predictability | Suitable for predictable workloads | Suitable for variable workloads |
| Operational effort | Higher | Lower |
| Cost model | Provisioned capacity-based | On-demand usage-based |

Choose a capacity mode based on traffic characteristics, throughput requirements, and cost expectations.

## Provisioned Capacity

### Shard Fundamentals

A shard is the basic unit of capacity in provisioned Kinesis streams.

Each shard provides approximately:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | 1 MB/second |
| Write records | 1,000 records/second |
| Shared read throughput | 2 MB/second |

These limits apply at the shard level.

For a stream with four shards:

- Aggregate write throughput is approximately 4 MB/second.
- Aggregate write record capacity is approximately 4,000 records/second.
- Aggregate shared read throughput is approximately 8 MB/second.

Actual application throughput depends on record size, partition-key distribution, and competing consumers.

### Calculate Required Shards

For provisioned streams, estimate the required shard count using both byte throughput and record throughput.

Let:

- \(W_b\) = incoming write throughput in bytes per second.
- \(W_r\) = incoming records per second.
- \(S\) = required shard count.

The minimum shard count based on byte throughput is:

\[
S_b = \left\lceil \frac{W_b}{1\text{ MB/s}} \right\rceil
\]

The minimum shard count based on record throughput is:

\[
S_r = \left\lceil \frac{W_r}{1000} \right\rceil
\]

The initial estimate is:

\[
S = \max(S_b, S_r)
\]

Add capacity headroom for traffic spikes, uneven partition-key distribution, and operational growth.

### Example Capacity Calculation

Assume an application produces:

- 2,500 records per second.
- Average record size of 2 KB.

Approximate write throughput:

\[
2500 \times 2048 = 5,120,000\text{ bytes/s}
\]

This is approximately 4.88 MiB/s.

The estimated shard requirements are:

\[
S_b = \lceil 4.88 \rceil = 5
\]

\[
S_r = \lceil 2.5 \rceil = 3
\]

The initial estimate is five shards.

With 30% headroom:

\[
S_{\text{target}} = \lceil 5 \times 1.3 \rceil = 7
\]

A seven-shard configuration provides additional capacity, assuming traffic is distributed reasonably across shards.

This is a planning estimate, not a guarantee of uniform throughput. A hot partition key can overload one shard even when aggregate stream capacity is sufficient.

## Create a Provisioned Stream

Create a stream with a specified shard count:

```bash
aws kinesis create-stream \
    --stream-name orders-events \
    --shard-count 7 \
    --region ap-south-1
```

Wait for the stream to become active:

```bash
aws kinesis wait stream-exists \
    --stream-name orders-events \
    --region ap-south-1
```

Inspect the stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

The stream should report:

```json
{
    "StreamName": "orders-events",
    "StreamStatus": "ACTIVE",
    "StreamModeDetails": {
        "StreamMode": "PROVISIONED"
    },
    "OpenShardCount": 7
}
```

## Scale Provisioned Streams

Provisioned streams can be scaled by changing their shard count.

There are two primary shard scaling operations:

- Split a shard.
- Merge two adjacent shards.

These operations change shard topology and should be planned carefully.

### Update Shard Count

The `update-shard-count` API can adjust the stream to a target number of open shards.

Example:

```bash
aws kinesis update-shard-count \
    --stream-name orders-events \
    --target-shard-count 10 \
    --scaling-type UNIFORM_SCALING \
    --region ap-south-1
```

`UNIFORM_SCALING` distributes the new shard configuration across the stream's hash-key space.

The operation is asynchronous. Inspect the stream status and shard count after the update.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

### Important Considerations

- Shard-count changes can create new shard IDs.
- Existing shards may be split or merged.
- Consumers must handle shard lifecycle changes.
- Parent shards may need to be fully processed before child shards are processed when preserving shard-lineage ordering.
- Resharding does not automatically fix poor partition-key design.
- Scaling operations are subject to service quotas and API constraints.

For complex scaling operations, review the current Kinesis service quotas and API constraints before deployment.

## Split a Shard

Splitting increases the number of shards by dividing an existing shard's hash-key range.

It is useful when a particular shard experiences high write throughput.

```mermaid
flowchart TD
    A["Parent Shard"] --> B["Child Shard 1"]
    A --> C["Child Shard 2"]
```

A shard split requires:

- The stream to be active.
- A valid target shard.
- A valid hash-key boundary within the target shard's hash-key range.

### Inspect Shard Hash-Key Range

```bash
aws kinesis describe-stream \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescription.Shards"
```

Example shard metadata:

```json
{
    "ShardId": "shardId-000000000001",
    "HashKeyRange": {
        "StartingHashKey": "0",
        "EndingHashKey": "170141183460469231731687303715884105727"
    }
}
```

The actual hash-key ranges are large numeric intervals. Use the returned values when calculating split boundaries.

### Split a Shard Using AWS CLI

```bash
aws kinesis split-shard \
    --stream-name orders-events \
    --shard-to-split shardId-000000000001 \
    --new-starting-hash-key 85070591730234615865843651857942052864 \
    --region ap-south-1
```

The supplied hash-key boundary must fall within the selected shard's valid range.

### When to Split

Split a shard when:

- A shard experiences sustained write throttling.
- A shard receives disproportionately high traffic.
- A specific hash-key range requires additional capacity.
- A provisioned stream needs more capacity in a targeted region.

Before splitting, investigate partition-key distribution. If one key generates most of the traffic, splitting may not provide the expected improvement because all records with that key continue to route to the same child shard.

## Merge Shards

Merging combines two adjacent shards into one shard.

It reduces the number of open shards and can lower provisioned capacity costs when traffic decreases.

```mermaid
flowchart TD
    A["Shard 1"] --> C["Merged Shard"]
    B["Shard 2"] --> C
```

### Merge Using AWS CLI

```bash
aws kinesis merge-shards \
    --stream-name orders-events \
    --shard-to-merge shardId-000000000001 \
    --adjacent-shard-to-merge shardId-000000000002 \
    --region ap-south-1
```

The shards must be adjacent in the stream's hash-key space.

### When to Merge

Merge shards when:

- Traffic has decreased.
- Existing shard capacity is underutilized.
- A provisioned stream has more capacity than required.
- Cost optimization justifies reducing shard count.

Do not merge shards solely because average traffic is low. Check peak traffic, burst behavior, and consumer read capacity before reducing capacity.

## On-Demand Capacity Mode

On-demand mode automatically manages stream capacity based on traffic.

It removes the need to calculate and maintain a fixed shard count.

Create an on-demand stream:

```bash
aws kinesis create-stream \
    --stream-name application-events \
    --stream-mode-details StreamMode=ON_DEMAND \
    --region ap-south-1
```

Inspect its capacity mode:

```bash
aws kinesis describe-stream-summary \
    --stream-name application-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.StreamModeDetails"
```

### Advantages

- No routine manual shard-count management.
- Reduced operational effort.
- Suitable for workloads with unpredictable traffic.
- Capacity adjusts automatically within service scaling behavior and quotas.

### Limitations

- Pricing differs from provisioned mode.
- Sudden traffic increases still require consideration of service scaling behavior.
- Hot partition keys can remain a bottleneck.
- Consumer processing capacity is not automatically scaled by stream capacity.
- Service quotas still apply.

On-demand capacity does not remove the need for traffic monitoring, consumer scaling, and partition-key design.

### On-Demand Scaling Considerations

On-demand streams automatically scale based on observed traffic. However, applications should not assume unlimited immediate capacity for arbitrary traffic spikes.

Evaluate:

- Historical peak throughput.
- Expected traffic growth.
- Burst magnitude and duration.
- Partition-key distribution.
- Consumer processing capacity.
- Service quotas and scaling limits.

For predictable high-volume workloads, compare provisioned and on-demand costs using realistic traffic data.

## Change Capacity Mode

Kinesis supports switching between provisioned and on-demand modes, subject to service restrictions and mode-switch quotas.

### Switch to On-Demand

```bash
aws kinesis update-stream-mode \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events \
    --stream-mode-details StreamMode=ON_DEMAND \
    --region ap-south-1
```

### Switch to Provisioned

```bash
aws kinesis update-stream-mode \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events \
    --stream-mode-details StreamMode=PROVISIONED \
    --region ap-south-1
```

Inspect the result:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Mode changes are asynchronous. Monitor stream status and verify the resulting configuration before relying on the new capacity mode.

Before switching modes:

- Review current service quotas.
- Understand the capacity behavior of the target mode.
- Evaluate pricing.
- Confirm that deployment automation supports the transition.
- Monitor ingestion and consumer lag during the change.

## Partition-Key Distribution and Scaling

Shard scaling increases aggregate capacity, but partition-key distribution determines how effectively that capacity is used.

Kinesis hashes each partition key and routes records to the shard responsible for that hash-key range.

### Example: Hot Partition Key

```python
response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey="orders",
    Data=payload,
)
```

Every record uses the same partition key. This can concentrate traffic on one shard.

Increasing the stream from four to ten shards does not distribute records that share the same partition key across all ten shards.

### Better Partition-Key Design

```python
response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey=customer_id,
    Data=payload,
)
```

This distributes traffic across customers while keeping records for a given customer associated with the same partition key.

For a high-volume customer, a single partition key may still create a hot shard.

A composite partition key can distribute traffic more evenly:

```python
partition_key = f"{customer_id}#{bucket_id}"
```

However, adding a suffix can distribute one customer's records across multiple shards and weaken per-customer ordering guarantees.

The correct design depends on the business ordering requirement.

## Monitor Stream Capacity and Scaling

Kinesis publishes CloudWatch metrics under the `AWS/Kinesis` namespace.

Monitoring should cover both stream-level capacity and shard-level utilization.

### Important Metrics

| Metric | Purpose |
|---|---|
| `IncomingRecords` | Measures incoming record volume |
| `IncomingBytes` | Measures incoming data volume |
| `WriteProvisionedThroughputExceeded` | Indicates write throttling |
| `ReadProvisionedThroughputExceeded` | Indicates read throttling |
| `OutgoingRecords` | Measures records retrieved |
| `OutgoingBytes` | Measures bytes retrieved |
| `GetRecords.IteratorAgeMilliseconds` | Measures consumer lag |
| `OpenShardCount` | Tracks open shard count |

Metric availability and dimensions depend on the stream mode, operation, and monitoring configuration.

### Inspect Available Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

### Monitor Incoming Bytes

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingBytes \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-21T01:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Monitor Write Throttling

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-21T01:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

### Shard-Level Monitoring

Stream-level averages can hide hot shards.

Enable enhanced shard-level monitoring when per-shard visibility is required.

It helps identify:

- Shards receiving disproportionate traffic.
- Uneven partition-key distribution.
- Shard-level write throttling.
- Read throughput bottlenecks.

Enhanced monitoring can incur additional CloudWatch charges. Enable only the metrics needed for operational decisions.

## Scaling Consumers Alongside Streams

Increasing stream capacity does not automatically increase consumer processing capacity.

A stream may ingest records faster than consumers can process them.

```mermaid
flowchart TD
    A["Producers"] --> B["Kinesis Stream"]
    B --> C["Shard 1"]
    B --> D["Shard 2"]
    B --> E["Shard 3"]
    C --> F["Consumer Workers"]
    D --> F
    E --> F
    F --> G["PostgreSQL"]
    G --> H["Processing Backlog"]
```

When consumer capacity is insufficient:

- Iterator age increases.
- Records remain unprocessed for longer.
- Retention becomes more important.
- Downstream recovery time increases.

### Consumer Scaling Strategies

| Strategy | Suitable use case | Consideration |
|---|---|---|
| One worker per shard | Simple workloads | Worker count grows with shard count |
| Thread-based processing | I/O-bound workloads | Requires safe checkpoint coordination |
| Process-based workers | CPU-intensive workloads | Adds process and coordination overhead |
| Kinesis Client Library | Multi-worker production consumers | Provides leases and checkpoint management |
| Enhanced fan-out | Multiple consumers with dedicated read throughput | Adds consumer-related cost |

When scaling consumers, preserve the ordering and checkpoint guarantees required by the application.

Do not increase worker concurrency without checking database connection limits, downstream API quotas, and processing idempotency.

## Automate Scaling Decisions

Provisioned stream scaling can be automated using CloudWatch metrics and deployment workflows.

A basic operational approach is:

1. Monitor incoming bytes and records.
2. Detect sustained throughput pressure.
3. Check shard-level distribution.
4. Evaluate partition-key skew.
5. Calculate the required capacity.
6. Apply a controlled shard-count change.
7. Verify stream health and consumer lag.

Avoid scaling solely from a single short-lived metric spike.

### Example Scaling Decision

```python
def estimate_required_shards(
    records_per_second: int,
    average_record_size_bytes: int,
    headroom: float = 0.30,
) -> int:
    if records_per_second < 0:
        raise ValueError("records_per_second cannot be negative")

    if average_record_size_bytes <= 0:
        raise ValueError("average_record_size_bytes must be positive")

    if headroom < 0:
        raise ValueError("headroom cannot be negative")

    bytes_per_second = (
        records_per_second * average_record_size_bytes
    )

    shards_by_bytes = (
        bytes_per_second + 1_000_000 - 1
    ) // 1_000_000

    shards_by_records = (
        records_per_second + 999
    ) // 1000

    minimum_shards = max(
        shards_by_bytes,
        shards_by_records,
        1,
    )

    return int(
        minimum_shards * (1 + headroom) + 0.999999
    )
```

This is a planning helper, not a complete autoscaling controller.

A production scaling controller should also consider:

- Existing shard count.
- Current scaling operations.
- Service quotas.
- Minimum and maximum capacity policies.
- Partition-key skew.
- Scaling cooldown periods.
- Cost thresholds.
- Consumer lag.
- Deployment and rollback behavior.

For production infrastructure, manage stream configuration through Terraform or AWS CloudFormation rather than relying exclusively on ad hoc CLI commands.

## Retention and Scaling with Infrastructure as Code

Terraform can manage stream capacity mode, shard count, and retention period.

### Provisioned Stream

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-events"
  shard_count      = 7
  retention_period = 168

  stream_mode_details {
    stream_mode = "PROVISIONED"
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

### On-Demand Stream

```hcl
resource "aws_kinesis_stream" "application_events" {
  name             = "application-events"
  retention_period = 72

  stream_mode_details {
    stream_mode = "ON_DEMAND"
  }

  tags = {
    Environment = "production"
    Service     = "platform"
    ManagedBy   = "terraform"
  }
}
```

Use one capacity configuration appropriate to the selected mode.

Review the AWS provider documentation for the exact resource schema and supported arguments in the provider version pinned by the project.

### Deployment Considerations

- Pin the Terraform AWS provider version.
- Review the generated plan before applying capacity changes.
- Avoid unmanaged manual changes that cause configuration drift.
- Separate stream creation from application deployment where appropriate.
- Validate retention and capacity after deployment.
- Protect production state and restrict infrastructure modification permissions.

## Cost Considerations

Retention and capacity mode both affect stream cost.

### Retention Cost

Longer retention increases the amount of data stored in the stream and can increase storage charges.

Evaluate:

- Average ingestion volume.
- Peak ingestion volume.
- Retention duration.
- Consumer replay requirements.
- Data archival strategy.

### Provisioned Capacity Cost

Provisioned mode charges for configured capacity over time.

Excessive shard counts can increase cost even when traffic is low.

### On-Demand Cost

On-demand mode uses usage-based pricing. It can be operationally simpler for variable traffic, but costs should be modeled using expected ingestion and retrieval patterns.

### Additional Cost Factors

- Extended retention.
- Enhanced shard-level monitoring.
- Enhanced fan-out consumers.
- KMS requests.
- CloudWatch alarms and dashboards.
- Data delivery and downstream storage.
- Data transfer where applicable.

Use AWS Cost Explorer and service-specific cost allocation to identify streams with excessive capacity or retention.

## Reliability and Disaster Recovery

Retention improves recovery options but does not provide complete disaster recovery.

A production strategy should consider:

- Consumer checkpoint durability.
- Stream retention.
- Long-term archival.
- Cross-Region recovery requirements.
- Replay procedures.
- Downstream database recovery.
- Infrastructure recreation.
- IAM and KMS recovery.

### Example Recovery Architecture

```mermaid
flowchart TD
    A["Primary Region"] --> B["Kinesis Stream"]
    B --> C["Consumer"]
    C --> D["Primary Database"]
    B --> E["S3 Archive"]
    E --> F["Recovery Region"]
    F --> G["Reprocessing Pipeline"]
    G --> H["Recovery Database"]
```

A cross-Region recovery design requires an explicit mechanism for replicating or delivering records to the recovery Region. Kinesis stream retention alone does not replicate records to another Region.

For critical event streams, define and test:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Archive availability.
- Replay throughput.
- Duplicate-processing behavior.
- Recovery-region infrastructure readiness.

## Common Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming retention is permanent storage | Records expire automatically | Archive required records to S3 |
| Reducing retention without checking consumer lag | Required records may expire before processing | Review recovery and replay requirements |
| Increasing shard count without analyzing partition keys | Hot shards can remain overloaded | Inspect shard-level traffic distribution |
| Assuming on-demand means unlimited capacity | Service quotas and scaling behavior still apply | Plan for bursts and monitor throughput |
| Scaling based only on average throughput | Peak traffic may exceed shard limits | Include peak load and safety headroom |
| Ignoring consumer capacity | Consumers may fall behind after stream scaling | Scale consumers and downstream systems together |
| Merging shards during peak traffic | Can reduce available capacity | Scale down during controlled low-traffic periods |
| Treating resharding as transparent | Shard IDs and lineage change | Ensure consumers handle shard lifecycle |
| Ignoring enhanced monitoring cost | Additional monitoring can increase spend | Enable only required shard-level metrics |
| Managing production streams only through CLI | Manual changes can create configuration drift | Use Terraform or CloudFormation |
| Assuming retention provides disaster recovery | It does not provide cross-Region replication | Implement archival and recovery architecture |

## Operational Checklist

### Retention

- [ ] Retention period matches recovery requirements.
- [ ] Consumer outage duration has been considered.
- [ ] Replay and backfill requirements are documented.
- [ ] Long-term archival is configured where required.
- [ ] Retention reductions require operational review.

### Capacity and Scaling

- [ ] Capacity mode matches workload characteristics.
- [ ] Provisioned shard count accounts for peak traffic.
- [ ] Partition-key distribution has been evaluated.
- [ ] Hot-shard monitoring is enabled where required.
- [ ] Scaling procedures account for shard lineage.
- [ ] Consumer capacity is aligned with ingestion throughput.
- [ ] Service quotas have been reviewed.
- [ ] Cost implications have been evaluated.

### Reliability and Operations

- [ ] Consumer checkpoints are durable.
- [ ] Consumer lag is monitored.
- [ ] Write and read throttling alarms are configured.
- [ ] Scaling changes are validated after execution.
- [ ] Infrastructure changes are managed through IaC.
- [ ] Recovery and replay procedures are tested.
- [ ] Cross-Region recovery requirements are documented.

## Key Takeaways

- Retention defines the recovery and replay window; archive records to S3 when they must outlive the stream's retention period.
- Provisioned capacity requires shard planning based on both bytes per second and records per second, with additional headroom for uneven traffic.
- Shard splitting and merging change stream topology, so consumers must handle shard lifecycle and parent-child dependencies.
- On-demand capacity reduces manual shard management but does not eliminate hot shards, service quotas, consumer bottlenecks, or cost considerations.
- Effective scaling requires coordinated monitoring and capacity planning across producers, Kinesis shards, consumers, and downstream systems.