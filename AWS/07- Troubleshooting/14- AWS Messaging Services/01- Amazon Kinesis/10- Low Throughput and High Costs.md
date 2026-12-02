# 10- Low Throughput and High Costs

## Overview

Amazon Kinesis Data Streams provides scalable, durable streaming ingestion. However, poorly configured streams and consumers can experience low throughput, inefficient resource utilization, and unexpectedly high operating costs.

These problems often share the same underlying causes:

- Incorrect stream capacity configuration.
- Uneven partition-key distribution.
- Producer-side batching inefficiencies.
- Consumer polling overhead.
- Excessive retries and throttling.
- Unnecessary enhanced fan-out consumers.
- Extended retention without a recovery requirement.
- Inefficient downstream processing.
- Excessive CloudWatch monitoring and data transfer.

Low throughput and high costs should be investigated together. Increasing capacity may improve throughput but increase expenses. Reducing capacity may lower costs but introduce throttling, consumer lag, and data loss risk when records exceed retention.

A production optimization strategy must balance throughput, latency, reliability, and cost rather than optimizing any one metric independently.

## Understanding Kinesis Capacity Models

Kinesis Data Streams supports two capacity modes:

- Provisioned mode.
- On-demand mode.

The capacity model determines how stream throughput is managed and billed.

### Provisioned mode

In provisioned mode, capacity is configured through the number of shards.

Each shard provides a defined read and write capacity.

Typical shard limits are:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | Up to 1 MB/second |
| Write records | Up to 1,000 records/second |
| Shared read throughput | Up to 2 MB/second |

These limits apply to standard shard operations. Enhanced fan-out consumers use a separate per-consumer read throughput model.

A stream with ten shards has an aggregate nominal write capacity of approximately:

```text
10 shards × 1 MB/second = 10 MB/second
```

However, this does not guarantee that every producer can use the full aggregate capacity. Partition-key distribution, record size, and traffic patterns affect actual utilization.

#### Advantages

- Predictable shard capacity.
- Direct control over shard count.
- Suitable for relatively stable workloads.
- Capacity can be planned against known ingestion requirements.

#### Limitations

- Requires capacity planning.
- Incorrect shard counts can cause throttling or overprovisioning.
- Uneven partition-key distribution can leave capacity unused.
- Capacity changes require operational management.

#### When to use

Provisioned mode is appropriate when:

- Traffic is relatively predictable.
- Capacity requirements are well understood.
- Cost and throughput need explicit capacity planning.
- The application has stable ingestion patterns.

### On-demand mode

On-demand mode automatically manages stream capacity based on traffic.

Applications do not need to provision a fixed number of shards for normal capacity management.

It is useful for workloads with variable or unpredictable traffic.

#### Advantages

- Less manual shard management.
- Automatically adapts to traffic changes within service scaling behavior.
- Useful for unpredictable workloads.
- Reduces operational overhead associated with shard capacity planning.

#### Limitations

- Pricing differs from provisioned mode.
- Sudden traffic increases can still encounter scaling-related throttling.
- Partition-key distribution remains important.
- It does not remove record-size or service quota constraints.

#### When to use

On-demand mode is appropriate when:

- Traffic is unpredictable.
- Workloads have significant spikes.
- Capacity planning is difficult.
- Operational simplicity is important.

### Provisioned versus on-demand

| Factor | Provisioned | On-demand |
|---|---|---|
| Capacity management | Manual shard configuration | Automatic capacity management |
| Traffic predictability | Best suited to predictable workloads | Suitable for variable workloads |
| Operational effort | Higher | Lower |
| Capacity planning | Required | Reduced |
| Cost planning | Based on provisioned capacity and usage | Based on on-demand pricing |
| Hot partition keys | Still possible | Still possible |
| Throughput guarantees | Subject to shard limits and quotas | Subject to service scaling and quotas |

Do not choose a capacity mode based only on traffic volume. Evaluate traffic variability, shard distribution, pricing, and operational requirements.

## Diagnosing Low Throughput

### Common symptoms

Low throughput can appear in several ways:

- Producers publish fewer records than expected.
- `PutRecord` or `PutRecords` calls experience throttling.
- Consumers process records slowly.
- Iterator age increases.
- Shards remain underutilized.
- Downstream systems cannot keep up.
- CPU and network utilization are low despite processing delays.

The first step is identifying which stage limits throughput.

### End-to-end data flow

```mermaid
flowchart LR
    A[Backend Producers] --> B[Kinesis Stream]
    B --> C[Consumer]
    C --> D[Business Processing]
    D --> E[PostgreSQL or External API]
    E --> F[Completed Event]

    A -.-> G[Producer Metrics]
    B -.-> H[Stream Metrics]
    C -.-> I[Consumer Metrics]
    E -.-> J[Downstream Metrics]
```

Throughput can be limited by any component in this pipeline.

For example, increasing Kinesis shard count does not improve throughput if PostgreSQL is already the bottleneck.

### Identify the bottleneck

| Layer | Possible problem | Diagnostic |
|---|---|---|
| Producer | Slow serialization or network calls | Producer latency and CPU |
| Producer | Excessive individual requests | Request rate and batching efficiency |
| Kinesis | Insufficient shard capacity | Write throttling metrics |
| Kinesis | Hot partition key | Per-shard traffic distribution |
| Consumer | Insufficient polling or concurrency | Iterator age and processing rate |
| Consumer | Slow application logic | Processing duration |
| Database | Connection or query bottleneck | Database performance metrics |
| External API | Rate limiting or latency | HTTP status codes and response time |

## Hot Partition Keys and Uneven Distribution

### What is a hot partition key?

Kinesis uses partition keys to determine which shard receives a record.

Records with the same partition key are mapped to the same shard at a given point in the stream's topology.

If a small number of partition keys receive most of the traffic, some shards can become overloaded while others remain underutilized.

Example:

```text
Stream: orders-events

Shard 0:
  customer-100 -> 8 MB/s
  customer-200 -> 0.1 MB/s

Shard 1:
  customer-300 -> 0.2 MB/s

Shard 2:
  customer-400 -> 0.3 MB/s

Shard 3:
  customer-500 -> 0.2 MB/s
```

The stream may have sufficient aggregate capacity, but one shard can still exceed its write limit.

### Why it happens

Common causes include:

- Using a constant partition key.
- Using a tenant ID when one tenant generates most traffic.
- Using a small set of customer identifiers.
- Using a timestamp with low cardinality.
- Generating partition keys from a limited set of categories.

### Better partition-key design

Use a key with sufficient cardinality and distribution.

For example:

```python
import hashlib


def partition_key_for_order(order_id: str) -> str:
    digest = hashlib.sha256(
        order_id.encode("utf-8")
    ).hexdigest()

    return digest
```

A hash does not automatically guarantee a perfectly balanced workload, but it can distribute high-cardinality identifiers more evenly.

For workloads that require ordering by aggregate, keep related events on the same partition key.

Do not randomly distribute records if the application depends on per-order or per-customer ordering.

### Salting partition keys

For a single extremely hot logical key, a producer can append a controlled suffix:

```text
customer-100#0
customer-100#1
customer-100#2
customer-100#3
```

This spreads writes across multiple partition keys.

However, it also distributes the customer's events across multiple shards, which can break ordering.

Use salting only when the application can tolerate or reconstruct ordering.

### Partition-key design considerations

| Strategy | Benefit | Limitation |
|---|---|---|
| Customer ID | Preserves customer-level ordering | Large tenants can become hot |
| Order ID | Preserves order-level ordering | Distribution depends on order volume |
| Random UUID | High cardinality | Does not preserve aggregate ordering |
| Hash of aggregate ID | Distributes high-cardinality aggregates | Does not solve a single hot aggregate |
| Salted aggregate ID | Spreads a hot key | Requires ordering and aggregation logic |

## Producer-Side Throughput Optimization

Producer inefficiencies can reduce ingestion throughput and increase API request costs.

### Use PutRecords for batching

`PutRecord` publishes one record per API request.

For high-volume producers, repeated individual requests can create unnecessary request overhead.

`PutRecords` allows multiple records to be submitted in one API request.

The maximum request batch size is subject to the Kinesis API limits, including:

- Up to 500 records per request.
- Up to 10 MiB per request.
- Individual record data up to 1 MiB.

The aggregate request size includes record data and partition-key overhead. Validate the current service limits when designing batch construction.

Example:

```python
import json
import logging

import boto3

logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis")


def publish_events(
    stream_name: str,
    events: list[dict],
) -> list[dict]:
    records = [
        {
            "Data": json.dumps(event).encode("utf-8"),
            "PartitionKey": event["order_id"],
        }
        for event in events
    ]

    response = kinesis.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_records = []

    for event, result in zip(events, response["Records"]):
        if "ErrorCode" in result:
            failed_records.append(
                {
                    "event_id": event.get("event_id"),
                    "error_code": result["ErrorCode"],
                    "error_message": result.get("ErrorMessage"),
                }
            )

    if failed_records:
        logger.warning(
            "Kinesis batch contains failed records",
            extra={"failed_count": len(failed_records)},
        )

    return failed_records
```

A successful `PutRecords` API response does not mean every record succeeded. Inspect `FailedRecordCount` and individual record results.

### Retry only failed records

Retrying an entire batch when only a subset failed wastes capacity and can publish duplicates.

Use the returned per-record results to retry only failed entries.

```python
import random
import time

import boto3

kinesis = boto3.client("kinesis")


def put_records_with_retry(
    stream_name: str,
    records: list[dict],
    max_attempts: int = 5,
) -> None:
    pending = records

    for attempt in range(max_attempts):
        if not pending:
            return

        response = kinesis.put_records(
            StreamName=stream_name,
            Records=pending,
        )

        failed = []

        for record, result in zip(
            pending,
            response["Records"],
        ):
            if "ErrorCode" in result:
                failed.append(record)

        pending = failed

        if pending and attempt < max_attempts - 1:
            delay = min(2 ** attempt, 10)
            time.sleep(random.uniform(0, delay))

    if pending:
        raise RuntimeError(
            f"{len(pending)} Kinesis records failed after retries"
        )
```

This example retries failed records but should be extended with:

- Error classification.
- Maximum elapsed time.
- Structured retry metrics.
- Durable buffering for exhausted records.
- Stable application event IDs.

Producer retries can create duplicate logical events when the original request outcome is uncertain. Consumers must remain idempotent.

### Use aggregation where appropriate

Kinesis Producer Library (KPL) supports record aggregation and batching.

Aggregation combines multiple user records into a single Kinesis record before transmission.

This can improve throughput for workloads containing many small events.

Distinguish between:

- Batching: Multiple Kinesis records in one API request.
- Aggregation: Multiple user records packed into one Kinesis record.

Aggregation reduces the number of Kinesis records and can improve utilization of per-shard record limits.

However, consumers must understand the aggregation format and deaggregate records where necessary.

Do not enable aggregation without validating compatibility with the consumer implementation.

### Use asynchronous publishing

A synchronous producer that waits for every Kinesis request can become a throughput bottleneck.

For suitable workloads, use:

- Bounded asynchronous publishing.
- Controlled producer concurrency.
- Batch accumulation.
- Reusable SDK clients.
- Backpressure.
- Retry queues.

Avoid unbounded asynchronous tasks. They can increase memory consumption and overwhelm the stream or downstream dependencies.

## Consumer-Side Throughput Optimization

### Understand consumer read models

Kinesis provides different consumption approaches.

| Consumer model | Read capacity model | Characteristics |
|---|---|---|
| Shared throughput consumer | Shared shard read capacity | Multiple consumers share available read throughput |
| Enhanced fan-out | Dedicated per-consumer read throughput | Isolated read capacity and push-based delivery |
| Lambda event source mapping | Managed polling and invocation | AWS-managed integration |
| KCL application | Distributed shard processing | Lease coordination and checkpoint management |

### Shared throughput consumers

Consumers using `GetRecords` share the shard's read throughput.

A consumer can experience throttling when multiple applications read the same shard heavily.

Use shared throughput when:

- Consumer count is limited.
- Read volume is moderate.
- Dedicated consumer isolation is unnecessary.

### Enhanced fan-out

Enhanced fan-out provides dedicated read throughput for registered consumers.

Each enhanced fan-out consumer receives dedicated throughput per shard, with service-defined delivery behavior.

Use it when:

- Multiple consumers independently read the same stream.
- Shared throughput causes contention.
- Low-latency delivery is important.
- Consumer workloads have different throughput requirements.

Enhanced fan-out has additional costs. It should not be enabled automatically for every consumer.

### Consumer polling efficiency

Repeatedly polling without useful records can create unnecessary requests.

Use appropriate polling intervals and batch sizes.

For example, a consumer using `GetRecords` can retrieve multiple records per request:

```python
import boto3

kinesis = boto3.client("kinesis")


def read_records(
    stream_name: str,
    shard_iterator: str,
) -> dict:
    return kinesis.get_records(
        ShardIterator=shard_iterator,
        Limit=1000,
    )
```

A production consumer must also:

- Handle empty responses.
- Follow `NextShardIterator`.
- Respect read limits.
- Handle expired iterators.
- Detect shard closure and resharding.
- Implement checkpointing.
- Apply backpressure.
- Use appropriate retry policies.

Do not repeatedly poll at the maximum possible rate when the stream is idle.

### Lambda batch optimization

For Lambda consumers, tune:

- `BatchSize`.
- `MaximumBatchingWindowInSeconds`.
- `ParallelizationFactor`.
- Function memory and CPU allocation.
- Function timeout.
- Reserved concurrency.
- Downstream connection pools.

Example:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --batch-size 500 \
  --maximum-batching-window-in-seconds 2 \
  --parallelization-factor 2
```

The configured values must comply with event source mapping limits and the function's processing requirements.

Larger batches can improve efficiency but increase:

- Memory usage.
- Invocation duration.
- Retry cost.
- Failure isolation complexity.

Tune using production-like load tests rather than assuming the largest batch is always optimal.

## Shard Capacity Planning

### Estimate required shard count

For provisioned mode, shard planning should consider both incoming bytes and incoming record count.

A simplified estimate is:

\[
S_{write} =
\max\left(
\frac{B}{1\text{ MB/s}},
\frac{R}{1000}
\right)
\]

Where:

- \(B\) is incoming bytes per second.
- \(R\) is incoming records per second.

The result must be rounded up to a whole number of shards.

Example:

```text
Incoming data:     4 MB/second
Incoming records:  2,500 records/second

Byte-based requirement:
4 / 1 = 4 shards

Record-based requirement:
2,500 / 1,000 = 2.5 shards

Minimum write capacity:
max(4, 2.5) = 4 shards
```

This is a simplified estimate. It does not account for hot partition keys, burst traffic, service quotas, or operational headroom.

### Include headroom

Do not provision exactly at expected peak utilization.

Allow capacity for:

- Traffic spikes.
- Retries.
- Batch variation.
- Deployment activity.
- Producer growth.
- Recovery and replay workloads.

A capacity plan should be validated against actual shard distribution, not just aggregate stream throughput.

### Resharding

Provisioned streams can change shard count through splitting and merging.

Splitting a shard increases available capacity for the affected hash-key range.

Merging shards reduces capacity and can reduce cost.

Resharding should be performed with awareness of:

- Current shard utilization.
- Partition-key distribution.
- Parent-child shard relationships.
- Consumer checkpoint behavior.
- KCL lease management.
- Temporary operational restrictions.

Do not assume that increasing shard count will fix a hot partition key if the same key continues to route to a single shard.

## Diagnosing High Kinesis Costs

### Cost components

Kinesis Data Streams costs depend on capacity mode and usage.

Typical cost drivers include:

- Provisioned shard capacity.
- On-demand ingestion and retrieval.
- Data retention.
- Enhanced fan-out.
- Extended data retention.
- Additional monitoring.
- Data transfer.
- Related services such as Lambda, DynamoDB, S3, and Firehose.

The exact pricing model and rates depend on AWS Region, capacity mode, usage, and current AWS pricing.

### Common causes of high costs

| Cause | Why costs increase | Optimization |
|---|---|---|
| Too many provisioned shards | Capacity remains allocated when unused | Right-size shard count |
| Unpredictable workload using unsuitable capacity mode | Pricing may not match traffic behavior | Compare provisioned and on-demand costs |
| Excessive retention | More data remains stored | Align retention with recovery requirements |
| Unnecessary enhanced fan-out | Additional consumer charges | Use only where justified |
| Inefficient polling | More requests and consumer activity | Improve batching and polling |
| Excessive retries | Repeated requests and processing | Fix failure causes and use bounded retries |
| High-cardinality monitoring | Increased metric volume and complexity | Use bounded metric dimensions |
| Excessive downstream processing | Higher Lambda, database, or compute costs | Optimize application processing |

## Provisioned Capacity Cost Optimization

### Identify underutilized shards

A stream can have more shards than its workload requires.

For example:

```text
Provisioned capacity:
  20 shards

Incoming throughput:
  2 MB/second

Approximate aggregate write capacity:
  20 MB/second

Average utilization:
  10%
```

This may indicate overprovisioning, but aggregate utilization alone is insufficient.

One shard may be saturated while the others are mostly idle.

Inspect shard-level utilization before reducing capacity.

### Reduce shard count carefully

Use the AWS CLI to inspect stream details:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events
```

For provisioned streams, inspect shard information:

```bash
aws kinesis list-shards \
  --stream-name orders-events
```

Before reducing shard count:

- Inspect per-shard throughput.
- Check consumer lag.
- Review peak traffic.
- Verify partition-key distribution.
- Estimate recovery capacity.
- Confirm account and stream quotas.
- Evaluate the impact on ordering and consumer processing.

Do not reduce shard count during an active traffic spike or while consumers are already behind.

### Monitor shard utilization

Use CloudWatch metrics such as:

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming data volume |
| `IncomingRecords` | Measures incoming record count |
| `WriteProvisionedThroughputExceeded` | Detects write throttling |
| `ReadProvisionedThroughputExceeded` | Detects shared read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Indicates consumer lag |

For detailed shard-level analysis, configure enhanced shard-level monitoring where supported.

Metric availability and dimensions depend on the stream and monitoring configuration.

## On-Demand Cost Optimization

On-demand mode reduces manual capacity management but does not eliminate the need to understand traffic patterns.

Evaluate:

- Average ingestion volume.
- Peak ingestion volume.
- Traffic variability.
- Retrieval volume.
- Number of consumers.
- Retention duration.
- Regional pricing.

For stable workloads, compare the cost of on-demand mode with provisioned capacity.

For unpredictable workloads, include the operational cost of manually managing capacity when comparing alternatives.

Do not switch capacity modes based on a single day's traffic.

Use representative historical usage and expected growth.

## Retention and Storage Cost Optimization

Longer retention provides a larger recovery window but increases storage costs.

For example:

```text
Average incoming data:  20 GB/day
Retention period:       7 days

Approximate retained data:
20 × 7 = 140 GB
```

This is a simplified estimate. Actual storage billing depends on the stream's capacity mode and AWS metering rules.

### Separate replay requirements from archival requirements

Use Kinesis retention for operational replay.

Use Amazon S3 for long-term archival.

```mermaid
flowchart TD
    A[Backend Services] --> B[Kinesis Data Streams]
    B --> C[Real-Time Consumers]
    B --> D[Amazon Data Firehose]
    D --> E[S3 Archive]
    E --> F[Long-Term Recovery]
```

This architecture allows the stream retention period to be selected for operational recovery while S3 stores historical records for longer periods.

### S3 lifecycle policies

Archived data can transition to lower-cost storage classes based on access patterns.

Example lifecycle configuration:

```json
{
  "Rules": [
    {
      "ID": "ArchiveOldEvents",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "orders-events/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

Select storage classes based on recovery latency and retrieval cost requirements.

Glacier Flexible Retrieval and other archival classes may have retrieval delays and minimum storage-duration charges.

Validate lifecycle behavior against compliance and disaster recovery requirements before deployment.

## Enhanced Fan-Out Cost Optimization

Enhanced fan-out provides dedicated read throughput to registered consumers.

It is useful when multiple consumers compete for shared shard read capacity.

However, every registered consumer can introduce additional costs.

Before enabling enhanced fan-out:

1. Identify actual shared read throttling.
2. Measure consumer read volume.
3. Evaluate consumer latency requirements.
4. Compare enhanced fan-out cost with shared consumption.
5. Confirm that downstream systems can handle the additional delivery rate.

Use enhanced fan-out when its isolation and latency benefits justify the additional cost.

Do not register consumers that are no longer used.

## Monitoring and Cost Analysis

### CloudWatch monitoring

Monitor both throughput and utilization.

| Metric | Diagnostic purpose |
|---|---|
| `IncomingBytes` | Incoming data volume |
| `IncomingRecords` | Incoming record volume |
| `OutgoingBytes` | Data read from the stream |
| `OutgoingRecords` | Records read from the stream |
| `WriteProvisionedThroughputExceeded` | Write capacity exhaustion |
| `ReadProvisionedThroughputExceeded` | Shared read capacity exhaustion |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag |
| Lambda `Duration` | Consumer execution time |
| Lambda `Errors` | Processing failures |
| Lambda `Throttles` | Lambda capacity constraints |

Metric names, dimensions, and availability depend on the selected monitoring and consumer configuration.

### Cost Explorer

Use AWS Cost Explorer to identify cost trends.

Filter by:

- AWS service.
- Region.
- Usage type.
- Linked account.
- Environment tags.
- Time period.

Compare cost changes against:

- Stream traffic.
- Provisioned shard count.
- Retention changes.
- Consumer count.
- Enhanced fan-out usage.
- Deployment activity.

### Cost allocation tags

Apply consistent tags to streams and related resources.

```hcl
tags = {
  Environment = "production"
  Service     = "orders"
  Team        = "platform"
  CostCenter  = "backend-platform"
}
```

Tags improve cost allocation and make it easier to identify the workloads responsible for increased spending.

## Practical Troubleshooting Workflow

Use the following workflow when a Kinesis stream has low throughput or unexpectedly high costs.

### Identify the capacity mode

Determine whether the stream uses provisioned or on-demand mode.

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events \
  --query 'StreamDescriptionSummary.{Mode:StreamModeDetails.StreamMode,Retention:RetentionPeriodHours,Shards:OpenShardCount}'
```

Review the output and identify whether the stream is operating under the expected capacity configuration.

### Inspect throughput metrics

Review:

- Incoming bytes.
- Incoming records.
- Write throttling.
- Read throttling.
- Iterator age.
- Per-shard utilization where available.

Determine whether the bottleneck is ingestion, consumption, or downstream processing.

### Inspect producer behavior

Check:

- API request rate.
- Batch size.
- Failed record count.
- Retry attempts.
- Serialization cost.
- Network latency.
- Partition-key cardinality.

### Inspect consumer behavior

Check:

- Records processed per second.
- Batch size.
- Polling frequency.
- Consumer count.
- Enhanced fan-out usage.
- Processing duration.
- Downstream latency.
- Retry volume.

### Inspect cost drivers

Review:

- Provisioned shard count.
- Retention period.
- Enhanced fan-out consumers.
- On-demand usage.
- Monitoring configuration.
- Related Lambda and DynamoDB costs.
- Firehose and S3 costs.

### Apply targeted optimizations

Avoid changing several capacity and consumer settings simultaneously.

A controlled optimization process should:

1. Establish a baseline.
2. Identify the dominant bottleneck or cost driver.
3. Change one major variable.
4. Run representative load tests.
5. Compare throughput, latency, errors, and cost.
6. Verify that reliability requirements remain satisfied.
7. Document the resulting configuration.

## Infrastructure as Code

### Terraform example

A provisioned stream can be configured explicitly:

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-events"
  shard_count      = 4
  retention_period = 168

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Service     = "orders"
    ManagedBy   = "terraform"
  }
}
```

For an on-demand stream:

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

Do not configure `shard_count` for an on-demand stream.

Pin and test the AWS provider version used by the project. Validate the resource schema and capacity-mode transition behavior for that version.

### Infrastructure management recommendations

- Keep capacity configuration in Terraform.
- Review shard-count changes through code review.
- Monitor configuration drift.
- Separate development and production capacity settings.
- Use representative load tests before production changes.
- Avoid manual changes that are immediately reverted by Terraform.
- Review retention and monitoring costs together with stream capacity.

## Security and Reliability Considerations

Throughput optimization should not weaken security or reliability.

### Security

- Use least-privilege IAM policies.
- Encrypt streams with AWS KMS where required.
- Restrict access to consumer registration and stream configuration.
- Protect archived records in S3.
- Avoid logging sensitive event payloads.
- Use secure network paths for downstream systems.
- Monitor unauthorized API access.

### Reliability

- Preserve idempotent consumer processing.
- Use bounded producer and consumer retries.
- Maintain sufficient retention for recovery.
- Archive critical events independently.
- Avoid uncontrolled concurrency.
- Use backpressure when downstream systems are overloaded.
- Test resharding and consumer recovery.
- Monitor throttling and iterator age.

### High availability

For critical workloads:

- Deploy consumers across multiple Availability Zones where supported.
- Use KCL or another suitable coordination strategy for distributed consumption.
- Maintain independent archives.
- Test consumer failover.
- Plan for downstream database outages.
- Define recovery procedures for expired records.

Increasing shard count alone does not provide complete application-level high availability.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Increasing shard count immediately | May not solve downstream bottlenecks | Identify the limiting component first |
| Using a constant partition key | Concentrates traffic on one shard | Use high-cardinality partition keys |
| Assuming aggregate capacity is evenly distributed | Individual shards can become hot | Inspect shard-level utilization |
| Using `PutRecord` for every small event | Creates unnecessary request overhead | Batch or aggregate where appropriate |
| Retrying every record in a failed batch | Reprocesses successful records | Retry only failed `PutRecords` entries |
| Ignoring `FailedRecordCount` | Records can be silently lost by the producer | Inspect per-record results |
| Increasing Lambda parallelism without database planning | Can overload downstream systems | Scale end-to-end |
| Enabling enhanced fan-out for every consumer | Adds cost without guaranteed benefit | Measure shared read contention first |
| Keeping maximum retention unnecessarily | Increases storage costs | Separate replay from archival requirements |
| Reducing shards based only on average utilization | A hot shard may still be saturated | Analyze per-shard traffic |
| Polling continuously when the stream is idle | Creates unnecessary request activity | Use suitable polling and batching |
| Optimizing cost without checking retention headroom | Can increase record-expiration risk | Include recovery objectives in cost decisions |

## Production Best Practices

- Select provisioned or on-demand mode based on traffic characteristics and cost analysis.
- Design partition keys for balanced distribution while preserving required ordering.
- Use `PutRecords` for efficient producer batching.
- Inspect individual `PutRecords` failures and retry only failed records.
- Evaluate KPL aggregation for high-volume small-record workloads.
- Use bounded asynchronous publishing and backpressure.
- Tune consumer batch sizes and concurrency through load testing.
- Use enhanced fan-out only when dedicated read throughput is justified.
- Monitor shard-level utilization and consumer lag.
- Keep retention aligned with operational recovery requirements.
- Archive long-term data to S3.
- Review Kinesis and downstream service costs together.
- Apply infrastructure changes through Terraform.
- Test capacity changes, resharding, and consumer recovery before production deployment.

## Interview Questions and Answers

### What are the two capacity modes in Kinesis Data Streams?

Provisioned mode uses explicitly configured shard capacity. On-demand mode manages capacity automatically based on traffic, subject to service scaling behavior and quotas.

### What is the write capacity of a Kinesis shard?

A shard supports up to 1 MB per second or 1,000 records per second for writes, subject to the service's record and request constraints.

### What causes a hot shard?

A hot shard occurs when a disproportionate amount of traffic maps to one shard, usually because of poor partition-key distribution.

### How do you estimate the number of provisioned shards?

Calculate the shard requirement using both incoming bytes per second and incoming records per second. Take the larger value, round up, and include capacity headroom.

### What is the difference between batching and aggregation?

Batching sends multiple Kinesis records in one API request. Aggregation packs multiple application records into one Kinesis record, reducing the number of Kinesis records written.

### Does increasing shard count always improve throughput?

No. It can increase aggregate capacity, but a hot partition key may continue to overload a single shard. Downstream processing can also remain the bottleneck.

### When should enhanced fan-out be used?

Use it when multiple consumers compete for shared read capacity or require dedicated read throughput and lower-latency delivery. Evaluate its additional cost before enabling it.

### How do you optimize Kinesis costs?

Analyze capacity utilization, retention, consumer count, enhanced fan-out usage, request patterns, and related services. Optimize each cost driver without compromising throughput or recovery requirements.

### Why can Kinesis have high costs despite low incoming traffic?

Possible causes include excessive provisioned shards, long retention, unnecessary enhanced fan-out consumers, monitoring configuration, and related consumer or archival service costs.

### How do you troubleshoot low throughput?

Inspect producer request rates, shard utilization, throttling, partition-key distribution, consumer processing rates, iterator age, and downstream latency. Optimize the component that limits end-to-end throughput.

## Key Takeaways

- Low throughput and high costs should be diagnosed across producers, shards, consumers, and downstream systems.
- Partition-key distribution determines how effectively aggregate shard capacity can be used.
- Batching, aggregation, controlled concurrency, and appropriate consumer models improve throughput efficiency.
- Optimize shard capacity, retention, enhanced fan-out, and related service usage without weakening recovery requirements.
- Measure throughput, latency, throttling, and cost together before applying production capacity changes.