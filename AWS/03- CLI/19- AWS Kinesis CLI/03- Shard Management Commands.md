# 03- Shard Management Commands

## Overview

Shard management is a core operational responsibility when running Amazon Kinesis Data Streams in provisioned capacity mode. Shards define the stream's ingestion and read capacity, partition-key distribution, and parallelism available to consumers.

AWS CLI provides commands to inspect shards, split and merge shard ranges, scale shard counts, and monitor capacity-related changes. These operations are important when stream traffic changes, partition keys become unevenly distributed, or consumers require additional parallelism.

Kinesis supports two capacity modes:

| Capacity mode | Shard management |
|---|---|
| Provisioned | Explicit shard capacity management, including shard count and scaling operations |
| On-demand | AWS manages stream capacity automatically; manual shard-count management is generally unnecessary |

This document focuses on shard management commands for provisioned streams, with relevant considerations for on-demand streams.

## Shard Fundamentals

### What Is a Shard?

A shard is a uniquely identified sequence of data records in a Kinesis stream. Each shard provides a portion of the stream's ingestion and read capacity.

A shard has:

- A unique shard ID.
- A starting hash key.
- An ending hash key.
- A sequence of records.
- An associated retention period.

Kinesis maps partition keys to hash keys and routes records to shards based on their hash-key ranges.

```text
Producer
   |
   | Partition Key
   v
Kinesis Stream
   |
   +------------------+
   |                  |
   v                  v
 Shard 1            Shard 2
 Hash Range A      Hash Range B
   |                  |
   v                  v
Consumer 1          Consumer 2
```

### Shard Capacity

For provisioned capacity, the commonly documented per-shard limits are:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | 1 MB/s |
| Write records | 1,000 records/s |
| Shared consumer read throughput | 2 MB/s |
| Shared consumer read transactions | 5 `GetRecords` calls/s |

These limits are subject to service quotas, stream configuration, and AWS Region. Verify current quotas before capacity planning.

Enhanced fan-out consumers receive dedicated read throughput, generally up to 2 MB/s per shard per registered consumer.

### Shard Hash-Key Ranges

Each shard owns a non-overlapping hash-key range. The ranges collectively cover the stream's hash-key space.

For example:

```text
Entire Hash-Key Space
+----------------------------------------------+
|                                              |
|                  Shard 1                     |
|                                              |
+----------------------------------------------+
|                                              |
|                  Shard 2                     |
|                                              |
+----------------------------------------------+
```

When a shard is split, its hash-key range is divided between two child shards. When two adjacent shards are merged, their ranges are combined into one shard.

## Inspecting Shards

### List Shards

Use `list-shards` to retrieve shard metadata.

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1
```

The response contains shard identifiers and hash-key ranges.

Example response:

```json
{
    "Shards": [
        {
            "ShardId": "shardId-000000000000",
            "HashKeyRange": {
                "StartingHashKey": "0",
                "EndingHashKey": "170141183460469231731687303715884105727"
            },
            "SequenceNumberRange": {
                "StartingSequenceNumber": "496..."
            }
        }
    ]
}
```

The actual hash-key ranges depend on the stream's shard configuration.

### List Shards Using a Stream ARN

For workflows that use stream ARNs, specify the ARN instead of the stream name.

```bash
aws kinesis list-shards \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

Use the ARN when working with cross-account or infrastructure automation that already resolves stream resources by ARN.

### Filter Shards by Status

Kinesis supports shard filters that help retrieve shards based on their lifecycle status.

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --shard-filter Type=AT_TRIM_HORIZON \
    --region ap-south-1
```

Common filter types include:

| Filter | Purpose |
|---|---|
| `AT_TRIM_HORIZON` | Returns shards available at the stream's oldest retained position |
| `FROM_TRIM_HORIZON` | Returns shards starting from the oldest retained position |
| `AT_LATEST` | Returns shards available at the latest position |
| `AT_TIMESTAMP` | Returns shards relevant to a specified timestamp |
| `FROM_TIMESTAMP` | Returns shards starting from a specified timestamp |
| `AT_SEQUENCE_NUMBER` | Filters using a sequence number |
| `FROM_SEQUENCE_NUMBER` | Filters from a sequence number |

Example using a timestamp:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --shard-filter \
        Type=AT_TIMESTAMP,Timestamp=2026-11-20T10:00:00Z \
    --region ap-south-1
```

Shard filtering is useful when building consumer recovery workflows and investigating historical stream topology.

### Pagination

`list-shards` is paginated. Large streams can return a continuation token.

Use the AWS CLI paginator to retrieve all results:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --no-cli-pager
```

The AWS CLI automatically handles pagination unless pagination is disabled or constrained.

For controlled pagination:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --max-items 100
```

Avoid treating a partial response as the complete shard topology.

## Describe Shards and Stream Capacity

### Describe Stream Summary

Use `describe-stream-summary` to inspect stream-level capacity configuration and status.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Relevant fields include:

- Stream status.
- Stream mode.
- Open shard count.
- Retention period.
- Encryption configuration.
- Creation timestamp.

Example response:

```json
{
    "StreamDescriptionSummary": {
        "StreamName": "orders-stream",
        "StreamARN": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream",
        "StreamStatus": "ACTIVE",
        "RetentionPeriodHours": 24,
        "StreamModeDetails": {
            "StreamMode": "PROVISIONED"
        },
        "OpenShardCount": 4
    }
}
```

`OpenShardCount` represents the current open shard count. It is not necessarily the same as the total number of shards ever created because closed shards remain part of the stream's historical topology.

### Describe Stream

For detailed stream information:

```bash
aws kinesis describe-stream \
    --stream-name orders-stream \
    --region ap-south-1
```

This command returns stream metadata and shard descriptions. For large streams, prefer `list-shards` when you need complete shard enumeration.

### Check Stream Status

A stream must be in an appropriate state before performing topology changes.

Typical states include:

| Status | Meaning |
|---|---|
| `CREATING` | Stream creation is in progress |
| `ACTIVE` | Stream is available |
| `UPDATING` | Stream configuration is being changed |
| `DELETING` | Stream deletion is in progress |

Check status before issuing scaling operations:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --query 'StreamDescriptionSummary.StreamStatus' \
    --output text
```

Wait for the stream to become active:

```bash
aws kinesis wait stream-exists \
    --stream-name orders-stream \
    --region ap-south-1
```

The waiter confirms that the stream exists and is active according to the waiter model. It does not guarantee that every downstream consumer has completed its own recovery or topology refresh.

## Split a Shard

### Purpose

Splitting a shard divides its hash-key range into two child shards.

Use shard splitting when:

- A shard consistently approaches write capacity.
- A partition-key range is receiving disproportionate traffic.
- Additional consumer parallelism is required.
- A stream needs more provisioned capacity.

A split increases the number of open shards by one.

### SplitShard Command

```bash
aws kinesis split-shard \
    --stream-name orders-stream \
    --shard-to-split shardId-000000000000 \
    --new-starting-hash-key 85070591730234615865843651857942052864 \
    --region ap-south-1
```

The `--new-starting-hash-key` value determines the boundary between the two child ranges.

It must be strictly greater than the parent's starting hash key and strictly less than its ending hash key.

### Choosing a Split Boundary

A balanced split divides the parent's hash-key range approximately in half.

However, equal hash ranges do not guarantee equal traffic.

Consider:

```text
Before Split

+--------------------------------------+
|              Shard A                 |
|              High Traffic            |
+--------------------------------------+

After Split

+-------------------+------------------+
|     Child A1      |     Child A2     |
|                   |                  |
+-------------------+------------------+
```

If the traffic distribution is uneven because of partition-key patterns, a mathematically balanced split may not resolve the hot-shard problem.

Use partition-key distribution analysis before selecting a split boundary.

### Verify the Split

After issuing the command, wait for the stream to return to `ACTIVE`.

```bash
aws kinesis wait stream-exists \
    --stream-name orders-stream \
    --region ap-south-1
```

List shards again:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].{ShardId:ShardId,Start:HashKeyRange.StartingHashKey,End:HashKeyRange.EndingHashKey}'
```

The parent shard becomes closed, and two child shards are created.

### Operational Considerations

- Do not assume the split immediately eliminates throttling.
- Existing records remain associated with the original shard history.
- Consumers must handle parent-child shard relationships.
- Shard splitting changes the stream topology and can affect consumer scheduling.
- Repeatedly splitting without measuring partition-key distribution can increase cost without resolving hot keys.

## Merge Two Shards

### Purpose

Merging combines two adjacent shards into one shard.

Use merging when:

- Traffic has decreased.
- Provisioned capacity is higher than required.
- Adjacent shards are consistently underutilized.
- Operating cost needs to be reduced.

A successful merge reduces the number of open shards by one.

### MergeShards Command

```bash
aws kinesis merge-shards \
    --stream-name orders-stream \
    --shard-to-merge shardId-000000000001 \
    --adjacent-shard-to-merge shardId-000000000002 \
    --region ap-south-1
```

The two shards must be adjacent in the hash-key space and eligible for merging.

### Verify the Merge

Wait for the stream to become active:

```bash
aws kinesis wait stream-exists \
    --stream-name orders-stream \
    --region ap-south-1
```

Inspect the current open shards:

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].ShardId'
```

The two parent shards become closed, and a new child shard is created.

### Merge Considerations

- Merging non-adjacent shards is not supported.
- The merged shard has a combined hash-key range.
- Reduced shard count means reduced provisioned ingestion capacity.
- Consumers must continue processing records from closed parent shards.
- Do not merge shards solely because average traffic is low; inspect peak traffic and burst behavior.

## Scale Shard Count

### Update Shard Count

Use `update-shard-count` to change the number of open shards in a provisioned stream.

```bash
aws kinesis update-shard-count \
    --stream-name orders-stream \
    --target-shard-count 8 \
    --scaling-type UNIFORM_SCALING \
    --region ap-south-1
```

The scaling operation adjusts shard capacity toward the requested target.

### Scaling Types

| Scaling type | Behavior |
|---|---|
| `UNIFORM_SCALING` | Distributes the scaling operation across the stream's hash-key space |
| `UNIFORM_SCALING` with target reduction | Reduces the shard count while maintaining a uniform distribution |

The CLI scaling operation is useful for changing overall stream capacity without manually specifying each shard boundary.

### Inspect Scaling Results

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.{Status:StreamStatus,OpenShards:OpenShardCount}'
```

Scaling is asynchronous. Do not assume the requested target is immediately available.

### Scaling Constraints

Shard-count updates are subject to service quotas and scaling restrictions. Review the current Kinesis quotas and API documentation before automating large changes.

Important considerations:

- The stream must use provisioned capacity.
- The target shard count must be valid for the stream and account.
- Scaling operations can take time.
- A scaling request can fail if another conflicting stream update is in progress.
- Scaling does not correct poor partition-key distribution by itself.

## Inspect Shard Topology

### Retrieve Shard IDs

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].ShardId' \
    --output text
```

### Retrieve Hash-Key Ranges

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].{ShardId:ShardId,Start:HashKeyRange.StartingHashKey,End:HashKeyRange.EndingHashKey}' \
    --output table
```

### Retrieve Parent Shard Relationships

Shard metadata can include parent shard IDs and, in some cases, an adjacent parent shard ID.

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[].{ShardId:ShardId,Parent:ParentShardId,AdjacentParent:AdjacentParentShardId}' \
    --output table
```

Parent relationships are important for consumers that need to preserve processing order across shard lineage.

### Why Shard Lineage Matters

When a shard is split or merged, the stream creates new child shards. Consumers must not treat the new topology as an unrelated set of independent shards.

A consumer that needs ordering guarantees should finish processing the relevant parent shard before processing its child shards.

```mermaid
flowchart TD
    P[Parent Shard] --> C1[Child Shard A]
    P --> C2[Child Shard B]

    C1 --> D1[Consumer Processing]
    C2 --> D2[Consumer Processing]
```

The exact processing strategy depends on the consumer implementation. Kinesis Client Library manages shard leases and parent-child dependencies, while custom consumers must implement appropriate coordination.

## Shard Management with AWS CLI and Bash

Operational automation should validate inputs, inspect stream state, execute the change, and verify the result.

### Retrieve Current Shard Count

```bash
#!/usr/bin/env bash
set -euo pipefail

STREAM_NAME="orders-stream"
AWS_REGION="ap-south-1"

SHARD_COUNT=$(
    aws kinesis describe-stream-summary \
        --stream-name "$STREAM_NAME" \
        --region "$AWS_REGION" \
        --query 'StreamDescriptionSummary.OpenShardCount' \
        --output text
)

echo "Current open shard count: $SHARD_COUNT"
```

### Scale a Stream

```bash
#!/usr/bin/env bash
set -euo pipefail

STREAM_NAME="orders-stream"
AWS_REGION="ap-south-1"
TARGET_SHARDS=8

STATUS=$(
    aws kinesis describe-stream-summary \
        --stream-name "$STREAM_NAME" \
        --region "$AWS_REGION" \
        --query 'StreamDescriptionSummary.StreamStatus' \
        --output text
)

if [[ "$STATUS" != "ACTIVE" ]]; then
    echo "Stream is not ACTIVE. Current status: $STATUS" >&2
    exit 1
fi

MODE=$(
    aws kinesis describe-stream-summary \
        --stream-name "$STREAM_NAME" \
        --region "$AWS_REGION" \
        --query 'StreamDescriptionSummary.StreamModeDetails.StreamMode' \
        --output text
)

if [[ "$MODE" != "PROVISIONED" ]]; then
    echo "Manual shard scaling requires a provisioned stream." >&2
    exit 1
fi

aws kinesis update-shard-count \
    --stream-name "$STREAM_NAME" \
    --target-shard-count "$TARGET_SHARDS" \
    --scaling-type UNIFORM_SCALING \
    --region "$AWS_REGION"

echo "Shard scaling request submitted."
```

This script submits the scaling request but does not claim that the scaling operation has completed. Production automation should poll stream status and verify the resulting shard count with bounded retries and operational timeouts.

### List Open Shards

```bash
aws kinesis list-shards \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'Shards[?SequenceNumberRange.EndingSequenceNumber==null].ShardId' \
    --output table
```

A missing ending sequence number indicates an open shard.

## Shard Management with Boto3

AWS SDK for Python provides programmatic access to the same Kinesis APIs.

### Initialize the Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=30,
)

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

kinesis = session.client(
    "kinesis",
    config=config,
)
```

In production, use the workload's IAM role or another supported credential provider rather than embedding static credentials.

### List All Shards

```python
from typing import Any


def list_all_shards(
    client: Any,
    stream_name: str,
) -> list[dict]:
    paginator = client.get_paginator("list_shards")

    shards: list[dict] = []

    for page in paginator.paginate(StreamName=stream_name):
        shards.extend(page.get("Shards", []))

    return shards


shards = list_all_shards(kinesis, "orders-stream")

for shard in shards:
    print(
        shard["ShardId"],
        shard["HashKeyRange"]["StartingHashKey"],
        shard["HashKeyRange"]["EndingHashKey"],
    )
```

Use paginators instead of manually managing continuation tokens. For very large streams, process pages incrementally rather than retaining all shard metadata in memory.

### Inspect Stream Summary

```python
def describe_stream_summary(client: Any, stream_name: str) -> dict:
    response = client.describe_stream_summary(
        StreamName=stream_name,
    )

    return response["StreamDescriptionSummary"]


summary = describe_stream_summary(kinesis, "orders-stream")

print("Status:", summary["StreamStatus"])
print("Mode:", summary["StreamModeDetails"]["StreamMode"])
print("Open shards:", summary["OpenShardCount"])
```

### Split a Shard

```python
def split_shard(
    client: Any,
    stream_name: str,
    shard_id: str,
    new_starting_hash_key: str,
) -> None:
    client.split_shard(
        StreamName=stream_name,
        ShardToSplit=shard_id,
        NewStartingHashKey=new_starting_hash_key,
    )


split_shard(
    kinesis,
    "orders-stream",
    "shardId-000000000000",
    "85070591730234615865843651857942052864",
)
```

Validate the hash-key boundary and stream state before invoking this operation.

### Merge Shards

```python
def merge_shards(
    client: Any,
    stream_name: str,
    shard_id: str,
    adjacent_shard_id: str,
) -> None:
    client.merge_shards(
        StreamName=stream_name,
        ShardToMerge=shard_id,
        AdjacentShardToMerge=adjacent_shard_id,
    )
```

The supplied shards must be adjacent and eligible for merging.

### Update Shard Count

```python
def update_shard_count(
    client: Any,
    stream_name: str,
    target_shard_count: int,
) -> dict:
    if target_shard_count < 1:
        raise ValueError("Target shard count must be positive.")

    return client.update_shard_count(
        StreamName=stream_name,
        TargetShardCount=target_shard_count,
        ScalingType="UNIFORM_SCALING",
    )


response = update_shard_count(
    kinesis,
    "orders-stream",
    8,
)

print("Scaling request submitted:", response["StreamName"])
```

A successful API response confirms that the request was accepted, not that the stream has finished scaling.

## Consumer Considerations During Shard Changes

Shard changes affect consumers as well as producers.

### Consumer Topology Refresh

Consumers need to discover newly created shards and process records according to their checkpoint and lineage strategy.

For KCL-based applications:

- KCL manages shard discovery.
- Shard leases coordinate worker ownership.
- Checkpoints record processing progress.
- Parent-child dependencies help preserve ordering.
- Application code remains responsible for idempotent business processing.

For custom consumers:

- Refresh shard metadata periodically.
- Track shard IDs and sequence numbers.
- Detect closed shards.
- Discover child shards.
- Preserve parent-child processing dependencies when ordering matters.
- Make checkpoint updates durable.

### Avoid Duplicate Business Processing

Shard changes do not eliminate at-least-once processing behavior.

A consumer may retry records after a failure or checkpoint interruption. Use stable event identifiers and durable idempotency controls.

For example, a Python consumer processing order events can use a PostgreSQL uniqueness constraint:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The business transaction should record the event ID atomically with the business update. A duplicate event should not repeat the business operation.

### Scaling and Consumer Parallelism

More shards can increase available consumer parallelism, but the actual throughput depends on:

- Consumer architecture.
- Number of worker processes.
- Processing duration per record.
- Database capacity.
- Downstream API limits.
- Shared versus enhanced fan-out consumption.

For example, increasing a stream from four to eight shards does not automatically double end-to-end application throughput if all workers write to a database that is already saturated.

## Monitoring Shard Capacity

Shard management should be driven by observed traffic and service metrics rather than fixed assumptions.

### Important CloudWatch Metrics

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming data volume |
| `IncomingRecords` | Measures incoming record count |
| `WriteProvisionedThroughputExceeded` | Indicates write throttling |
| `ReadProvisionedThroughputExceeded` | Indicates shared read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Measures consumer lag |
| `OutgoingBytes` | Measures outgoing data volume |
| `OutgoingRecords` | Measures outgoing record count |
| `ReadProvisionedThroughputExceeded` | Helps identify insufficient shared read capacity |

Metrics can be available at stream or shard dimensions depending on the metric and monitoring configuration.

### Enable Enhanced Monitoring

Enhanced shard-level monitoring provides more detailed metrics.

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name orders-stream \
    --shard-level-metrics \
        IncomingBytes \
        IncomingRecords \
        OutgoingBytes \
        OutgoingRecords \
        ReadProvisionedThroughputExceeded \
        WriteProvisionedThroughputExceeded \
    --region ap-south-1
```

Disable enhanced monitoring when it is no longer required:

```bash
aws kinesis disable-enhanced-monitoring \
    --stream-name orders-stream \
    --shard-level-metrics ALL \
    --region ap-south-1
```

Enhanced monitoring has additional cost implications. Enable only the metrics needed for capacity analysis and operational alerts.

### Capacity Management Strategy

A practical scaling workflow is:

```mermaid
flowchart TD
    A[Collect CloudWatch Metrics] --> B{Capacity Pressure?}
    B -->|No| C[Continue Monitoring]
    B -->|Yes| D[Identify Affected Shards]
    D --> E{Hot Partition Key?}
    E -->|Yes| F[Review Partition-Key Strategy]
    E -->|No| G[Evaluate Shard Scaling]
    F --> H[Deploy Producer Changes]
    G --> I[Scale Provisioned Capacity]
    H --> J[Validate Distribution]
    I --> J
    J --> K[Verify Consumer Lag and Throttling]
    K --> C
```

Do not use shard count as the only scaling signal. Consider traffic distribution, record size, consumer lag, downstream capacity, and peak demand.

## Security and IAM Permissions

Shard management operations require appropriate IAM permissions.

Common permissions include:

| Action | Purpose |
|---|---|
| `kinesis:ListShards` | Enumerate stream shards |
| `kinesis:DescribeStream` | Inspect stream and shard metadata |
| `kinesis:DescribeStreamSummary` | Inspect stream summary |
| `kinesis:SplitShard` | Split a shard |
| `kinesis:MergeShards` | Merge adjacent shards |
| `kinesis:UpdateShardCount` | Change provisioned shard count |
| `kinesis:EnableEnhancedMonitoring` | Enable shard-level metrics |
| `kinesis:DisableEnhancedMonitoring` | Disable shard-level metrics |

Example policy for an operations role:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kinesis:ListShards",
                "kinesis:DescribeStream",
                "kinesis:DescribeStreamSummary",
                "kinesis:SplitShard",
                "kinesis:MergeShards",
                "kinesis:UpdateShardCount",
                "kinesis:EnableEnhancedMonitoring",
                "kinesis:DisableEnhancedMonitoring"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
        }
    ]
}
```

Apply least privilege:

- Separate read-only inspection permissions from scaling permissions.
- Restrict operational roles to specific stream ARNs.
- Use IAM roles rather than long-lived access keys.
- Audit administrative changes through CloudTrail.
- Require approval for high-impact production scaling operations.

## Production Best Practices

### Capacity Planning

- Estimate peak bytes per second and records per second.
- Account for record-size distribution, not just average payload size.
- Include burst traffic and seasonal peaks.
- Validate shard-level throttling metrics.
- Review current regional service quotas.
- Account for consumer throughput separately from producer throughput.

### Partition-Key Distribution

- Choose partition keys that distribute traffic across the hash-key space.
- Avoid timestamps, constant values, or low-cardinality identifiers when they create hot shards.
- Use composite keys when appropriate.
- Measure distribution using representative production traffic.
- Do not assume splitting a shard will fix a hot partition key.

### Scaling Operations

- Perform scaling during controlled operational windows when possible.
- Verify stream status before changing topology.
- Avoid overlapping configuration changes.
- Record the current shard topology before a change.
- Verify the resulting shard count and hash-key ranges.
- Monitor producers and consumers after scaling.
- Maintain a rollback or remediation plan.

### Consumer Reliability

- Use KCL when managed shard coordination is beneficial.
- Persist checkpoints only after durable processing.
- Make business processing idempotent.
- Handle closed shards and child-shard discovery.
- Monitor iterator age and downstream processing latency.
- Ensure worker capacity grows with stream throughput.

### Cost Management

- Provisioned shard count affects recurring stream capacity cost.
- Enhanced monitoring can add charges.
- More shards can increase consumer coordination overhead.
- Unnecessary splitting increases capacity cost.
- Evaluate on-demand mode when traffic is unpredictable and manual capacity management is undesirable.

### Disaster Recovery

Kinesis Data Streams are regional resources. Shard splitting, merging, and scaling do not provide cross-Region replication.

For multi-Region recovery:

- Define a separate recovery stream.
- Replicate records through an application or managed integration.
- Preserve stable event identifiers.
- Define replay and checkpoint recovery procedures.
- Validate consumer idempotency across Regions.
- Test recovery capacity and regional quotas.
- Document how producers switch to the recovery Region.

## Common Mistakes and Pitfalls

| Mistake | Why it is a problem | Recommended approach |
|---|---|---|
| Splitting based only on total traffic | A hot partition key may remain concentrated | Analyze shard-level distribution |
| Merging during peak traffic | Reduces available write capacity | Evaluate peak and burst requirements |
| Assuming scaling is immediate | Stream updates are asynchronous | Poll status and verify capacity |
| Ignoring shard lineage | Can break ordered processing | Track parent-child relationships |
| Treating closed shards as deleted history | Historical records remain relevant to consumers | Process and checkpoint closed shards |
| Scaling consumers without checking dependencies | Database or API bottlenecks remain | Measure end-to-end throughput |
| Using fixed shard counts for variable traffic | Can cause throttling or unnecessary cost | Use metrics-driven capacity planning |
| Assuming on-demand streams need manual splitting | Manual shard-count management is not the normal on-demand workflow | Use the appropriate capacity mode |
| Ignoring API throttling | Automation can fail during operational changes | Use bounded retries and backoff |
| Treating a successful API response as completion | The operation may still be in progress | Verify final stream state |

## Operational Checklist

Before changing shard topology:

- [ ] Confirm the stream is in `ACTIVE` state.
- [ ] Confirm the stream uses provisioned capacity.
- [ ] Review current shard-level CloudWatch metrics.
- [ ] Identify hot shards and partition-key distribution.
- [ ] Verify current service quotas.
- [ ] Check consumer processing and checkpoint behavior.
- [ ] Confirm that downstream systems can handle increased throughput.
- [ ] Record the current shard topology.
- [ ] Execute the scaling operation with appropriate permissions.
- [ ] Wait for the stream update to complete.
- [ ] Verify the new shard topology.
- [ ] Monitor throttling, iterator age, and application errors.

## Key Takeaways

- Shards define provisioned Kinesis capacity and the parallelism available to consumers.
- `split-shard`, `merge-shards`, and `update-shard-count` support different capacity-management workflows.
- Equal hash-key ranges do not guarantee equal traffic; partition-key distribution determines practical load balance.
- Shard topology changes require consumers to handle shard lineage, checkpointing, and idempotent processing correctly.
- Use CloudWatch metrics, controlled scaling operations, and post-change verification to manage production streams reliably.