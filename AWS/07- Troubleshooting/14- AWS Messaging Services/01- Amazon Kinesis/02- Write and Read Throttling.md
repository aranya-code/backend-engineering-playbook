# 02- Write and Read Throttling

## Overview

Amazon Kinesis Data Streams enforces throughput limits to protect stream resources and maintain predictable data ingestion and consumption. Write throttling occurs when producers exceed the available write capacity. Read throttling occurs when consumers exceed the available read capacity.

Throttling is not necessarily a stream-wide capacity problem. In provisioned mode, throughput is distributed across shards. A single hot shard can experience throttling even when the aggregate stream capacity appears sufficient.

In production systems, throttling can cause:

- Failed or delayed event publishing.
- Increased producer retry volume.
- Consumer lag and delayed event processing.
- Increased application latency.
- Duplicate processing caused by retries.
- Downstream recovery pressure.
- Increased operational costs.

Effective troubleshooting requires identifying the throttled operation, understanding the affected shard, inspecting producer and consumer behavior, and selecting a remediation that addresses the actual bottleneck.

This document focuses on Kinesis Data Streams write and read throttling.

## Understand Kinesis Throughput Limits

Kinesis Data Streams distributes records across shards using partition keys. Each shard provides a defined amount of write and read capacity.

### Provisioned capacity

In provisioned mode, each shard supports the following baseline limits:

| Operation | Per-shard limit |
|---|---:|
| Write throughput | Up to 1 MiB/second |
| Write record rate | Up to 1,000 records/second |
| Shared read throughput | Up to 2 MiB/second |

These limits apply at the shard level. Stream-level capacity is approximately the sum of the capacities of its open shards, but traffic distribution determines whether that capacity is usable by a particular workload.

For example, a stream with five shards has approximately 5 MiB/second of aggregate write capacity. However, if most records map to one shard, that shard can be throttled while other shards remain underutilized.

### Enhanced fan-out

Enhanced fan-out provides dedicated read throughput to registered consumers.

| Consumer model | Read capacity behavior |
|---|---|
| Shared throughput | Consumers share shard read capacity |
| Enhanced fan-out | Each registered consumer receives dedicated per-shard throughput |

Enhanced fan-out is useful when multiple independent consumers need predictable read throughput and low-latency delivery.

It does not increase write capacity.

### Provisioned versus on-demand mode

| Characteristic | Provisioned | On-demand |
|---|---|---|
| Capacity management | Application or operator manages shard count | AWS manages capacity |
| Throughput distribution | Based on provisioned shards | Based on on-demand capacity behavior |
| Capacity planning | Explicit shard calculations | Based on traffic patterns and service scaling behavior |
| Hot partition keys | Can cause hot-shard throttling | Partition-key distribution can still affect throughput |
| Cost model | Shard-hour and data-related charges | On-demand throughput pricing |

On-demand mode reduces manual shard-capacity management, but it does not remove every throughput constraint. Sudden traffic increases, service quotas, partition-key skew, and consumer limitations still require investigation.

## Understand Write Throttling

Write throttling occurs when producers attempt to publish records faster than the affected shard can accept them.

Kinesis supports two primary publishing operations:

- `PutRecord`: Publishes one record.
- `PutRecords`: Publishes multiple records in one request.

Both operations are subject to write capacity constraints.

### Write request lifecycle

```mermaid
sequenceDiagram
    participant P as Producer
    participant K as Kinesis
    participant S as Target Shard
    participant C as CloudWatch

    P->>K: PutRecord / PutRecords
    K->>S: Route using partition key
    S->>S: Evaluate write capacity
    alt Capacity available
        S-->>K: Accept record
        K-->>P: Success response
    else Capacity exceeded
        S-->>K: Throttling response
        K-->>P: ProvisionedThroughputExceededException
    end
    K-->>C: Publish throughput metrics
```

### Common causes

| Cause | Explanation |
|---|---|
| Insufficient shard count | Aggregate provisioned write capacity is too low |
| Hot partition key | Too much traffic maps to one shard |
| High record frequency | Record rate exceeds the shard's limit |
| Large records | Byte throughput is exhausted |
| Traffic bursts | Short-term publishing spikes exceed available capacity |
| Inefficient retries | Repeated requests amplify traffic |
| Batch retry mistakes | Successful records are resent unnecessarily |

### Identify write throttling

Inspect the stream's write throttling metric:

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

A nonzero value indicates write requests that exceeded provisioned throughput.

Also inspect:

- `IncomingBytes`
- `IncomingRecords`
- `PutRecord.Success`
- `PutRecords.Success`
- `PutRecords.FailedRecords`

Metric availability and dimensions depend on the operation and monitoring configuration.

### Inspect shard-level metrics

Stream-level metrics can hide uneven traffic distribution.

Enable enhanced shard-level monitoring when detailed diagnosis is required:

```bash
aws kinesis enable-enhanced-monitoring \
    --stream-name orders-events \
    --shard-level-metrics IncomingBytes IncomingRecords \
    --region ap-south-1
```

Inspect available monitoring configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Shard-level metrics help identify whether a small number of shards are receiving disproportionate traffic.

## Understand Read Throttling

Read throttling occurs when consumers exceed the available read capacity of a shard or invoke read operations too frequently.

Common causes include:

- Too many consumers sharing read throughput.
- Excessive `GetRecords` polling.
- Consumers requesting large amounts of data.
- Multiple workers independently reading the same shards.
- Inefficient polling loops.
- Insufficient consumer coordination.
- Slow downstream processing causing repeated reads or poor checkpoint behavior.

### Read request lifecycle

```mermaid
sequenceDiagram
    participant C as Consumer
    participant K as Kinesis
    participant S as Shard
    participant D as Downstream

    C->>K: GetShardIterator
    K-->>C: ShardIterator
    loop Consumer polling
        C->>K: GetRecords
        K->>S: Read records
        alt Read capacity available
            S-->>K: Records
            K-->>C: Records and next iterator
            C->>D: Process records
            D-->>C: Processing result
        else Read capacity exceeded
            K-->>C: Read throttling error
            C->>C: Backoff and retry
        end
    end
```

### Shared read throughput

Consumers using `GetRecords` share read throughput for each shard.

For example, multiple applications independently polling the same shard can collectively exceed its read capacity.

This is especially common when:

- Several microservices consume the same stream.
- Multiple application replicas create independent readers.
- A custom consumer does not coordinate shard ownership.
- A monitoring or debugging application reads production records aggressively.

### Enhanced fan-out

Enhanced fan-out uses `SubscribeToShard` and provides dedicated throughput to registered consumers.

It is appropriate when independent consumers need predictable throughput without competing for the shared read capacity.

It introduces additional considerations:

- Consumer registration and lifecycle management.
- Subscription connectivity.
- Consumer-specific monitoring.
- Additional service charges.
- Consumer deployment and recovery coordination.

## Diagnose Write Throttling Step by Step

### Inspect stream configuration

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Check:

- Stream status.
- Stream mode.
- Open shard count.
- Stream ARN.
- Encryption configuration.

### Inspect shard inventory

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

For provisioned streams, inspect shard distribution and identify whether traffic is concentrated in a small number of shards.

### Inspect write metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis \
    --dimensions Name=StreamName,Value=orders-events \
    --region ap-south-1
```

Retrieve the relevant write metrics over the incident period.

Compare incoming bytes and record counts with throttling.

### Inspect partition-key distribution

Review the producer's partition-key generation logic.

A partition key such as:

```python
partition_key = "orders"
```

routes all records using the same key to the same shard while that key maps to that shard.

A more distributed key might be:

```python
partition_key = f"customer-{customer_id}"
```

However, this should be chosen based on the required ordering boundary.

If the application requires ordering per order, customer, or account, partition keys should preserve that relationship.

### Calculate approximate write demand

Assume:

- Average record size: 2 KiB.
- Incoming rate: 1,500 records/second.
- Provisioned shard count: 4.

Total incoming throughput:

\[
1500 \times 2\text{ KiB} = 3000\text{ KiB/s}
\]

Approximate aggregate throughput:

\[
\frac{3000}{1024} \approx 2.93\text{ MiB/s}
\]

Four provisioned shards provide approximately 4 MiB/second of aggregate write throughput.

The aggregate capacity appears sufficient. However, if most records map to one shard, that shard may still exceed its write limit.

Capacity calculations must consider both bytes per second and records per second, as well as actual partition-key distribution.

## Diagnose Read Throttling Step by Step

### Identify consumer type

Determine whether the application uses:

- `GetRecords` polling.
- Kinesis Client Library (KCL).
- Enhanced fan-out.
- Lambda event source mapping.
- Another managed integration.

The remediation depends on the consumer model.

### Inspect read throttling metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name ReadProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --start-time 2026-11-22T10:00:00Z \
    --end-time 2026-11-22T11:00:00Z \
    --period 60 \
    --statistics Sum \
    --region ap-south-1
```

Also inspect:

- `GetRecords.Bytes`
- `GetRecords.Records`
- `GetRecords.IteratorAgeMilliseconds`

### Inspect consumer count

For registered enhanced fan-out consumers:

```bash
aws kinesis list-stream-consumers \
    --stream-arn STREAM_ARN \
    --region ap-south-1
```

For shared-throughput consumers, inspect application deployments, worker replicas, and shard ownership.

### Inspect polling frequency

A consumer that continuously calls `GetRecords` without an appropriate delay can generate excessive read requests.

An empty response does not mean the consumer should immediately issue another request in a tight loop.

Use controlled polling, backoff, or enhanced fan-out based on the application requirements.

### Inspect iterator age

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

A rising iterator age indicates that the consumer is falling behind.

Correlate it with read throttling and downstream processing latency to determine whether the bottleneck is Kinesis capacity or application processing.

## Remediate Write Throttling

### Increase shard count

For provisioned streams, increasing shard count can increase aggregate write capacity.

```bash
aws kinesis update-shard-count \
    --stream-name orders-events \
    --target-shard-count 8 \
    --scaling-type UNIFORM_SCALING \
    --region ap-south-1
```

The operation is subject to service constraints and scaling limits. Inspect the stream state and applicable AWS quotas before making changes.

Increasing shard count does not guarantee that a hot partition key will be distributed differently enough to eliminate throttling.

### Improve partition-key distribution

A good partition key balances two requirements:

- Distribute traffic across shards.
- Preserve ordering for the required business entity.

Examples:

| Partition key | Distribution | Ordering behavior |
|---|---|---|
| Constant value | Poor | All records share one key |
| Customer ID | Depends on customer distribution | Preserves per-customer ordering |
| Order ID | Often high cardinality | Preserves per-order ordering |
| Random UUID | Usually distributed | Does not preserve entity-level ordering |
| Composite business key | Depends on cardinality | Can preserve a defined ordering boundary |

Avoid adding random suffixes to partition keys without considering ordering requirements. A record stream that previously preserved entity ordering may become distributed across multiple shards.

### Use producer batching

`PutRecords` reduces the number of API calls needed to publish multiple records.

Example:

```python
import boto3
from botocore.config import Config


kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
    config=Config(
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
        connect_timeout=5,
        read_timeout=30,
    ),
)


def publish_batch(
    stream_name: str,
    records: list[dict],
) -> dict:
    response = kinesis.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_records = []

    for original, result in zip(
        records,
        response["Records"],
    ):
        if "ErrorCode" in result:
            failed_records.append(
                {
                    "original": original,
                    "error_code": result["ErrorCode"],
                    "error_message": result.get("ErrorMessage"),
                }
            )

    return {
        "successful_count": len(records) - len(failed_records),
        "failed_records": failed_records,
    }
```

Batching improves API efficiency but does not remove shard throughput limits.

Production publishers should retry only failed records with bounded exponential backoff and jitter. They should also preserve stable event IDs so downstream consumers can handle duplicate delivery.

### Use on-demand capacity where appropriate

On-demand mode can reduce manual capacity planning for workloads with variable traffic.

Check the current stream mode:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Update the stream mode:

```bash
aws kinesis update-stream-mode \
    --stream-arn STREAM_ARN \
    --stream-mode-details StreamMode=ON_DEMAND \
    --region ap-south-1
```

Before switching modes, evaluate:

- Existing traffic patterns.
- Recent peak throughput.
- Partition-key distribution.
- Service quotas.
- Expected scaling behavior.
- Cost implications.

On-demand mode should not be treated as a substitute for good partition-key design.

## Remediate Read Throttling

### Reduce unnecessary polling

Use a controlled polling interval for empty responses.

```python
import time


def poll_shard(client, iterator: str) -> None:
    while iterator:
        response = client.get_records(
            ShardIterator=iterator,
            Limit=500,
        )

        records = response.get("Records", [])

        for record in records:
            process_record(record)

        iterator = response.get("NextShardIterator")

        if not records:
            time.sleep(0.5)
```

This is a simplified polling example. Production consumers should account for API limits, iterator expiration, checkpointing, retries, and graceful shutdown.

### Use enhanced fan-out

Enhanced fan-out is useful when multiple independent consumers need dedicated read throughput.

Register a consumer:

```bash
aws kinesis register-stream-consumer \
    --stream-arn STREAM_ARN \
    --consumer-name orders-analytics-consumer \
    --region ap-south-1
```

Inspect registered consumers:

```bash
aws kinesis list-stream-consumers \
    --stream-arn STREAM_ARN \
    --region ap-south-1
```

Deregister a consumer when it is no longer required:

```bash
aws kinesis deregister-stream-consumer \
    --consumer-arn CONSUMER_ARN \
    --region ap-south-1
```

Use enhanced fan-out when the additional throughput isolation justifies its cost and operational complexity.

### Optimize consumer processing

A consumer that spends most of its time waiting for a database or external API may not use available Kinesis read capacity effectively.

Consider:

- Batch database inserts.
- Reusing database connections.
- Reducing unnecessary deserialization.
- Moving slow external calls to separate processing stages.
- Bounded worker concurrency.
- Asynchronous I/O where appropriate.
- Backpressure between reading and processing.
- Idempotent batch processing.

Do not increase worker concurrency without measuring downstream capacity.

## Implement Retry and Backoff Correctly

Retries are necessary for transient throttling, but aggressive retries can amplify the original problem.

A robust retry strategy should include:

- Exponential backoff.
- Random jitter.
- Maximum retry attempts or elapsed time.
- Retry classification.
- Stable event identifiers.
- Dead-letter or durable failure handling.
- Metrics for retry volume and exhaustion.

Example:

```python
import random
import time

from botocore.exceptions import ClientError


RETRYABLE_ERRORS = {
    "ProvisionedThroughputExceededException",
    "LimitExceededException",
}


def publish_with_retry(
    client,
    stream_name: str,
    partition_key: str,
    payload: bytes,
    max_attempts: int = 6,
) -> dict:
    for attempt in range(max_attempts):
        try:
            return client.put_record(
                StreamName=stream_name,
                PartitionKey=partition_key,
                Data=payload,
            )

        except ClientError as exc:
            error_code = exc.response.get("Error", {}).get("Code")

            if error_code not in RETRYABLE_ERRORS:
                raise

            if attempt == max_attempts - 1:
                raise

            base_delay = min(0.5 * (2 ** attempt), 10)
            delay = random.uniform(0, base_delay)

            time.sleep(delay)

    raise RuntimeError("Publishing retry loop exhausted")
```

The retry policy should be aligned with the AWS SDK retry configuration. Avoid implementing multiple overlapping retry layers that multiply attempts and latency.

For batch publishing, apply retry logic only to failed records. A retry of the complete batch can duplicate records that were already accepted.

## Python Producer and Consumer Considerations

### Producer

A production producer should:

- Use a reusable Boto3 client.
- Generate stable event IDs.
- Use an appropriate partition key.
- Inspect partial batch failures.
- Apply bounded retries.
- Emit structured logs.
- Expose publish latency and failure metrics.

For critical database-to-stream publishing, use a transactional outbox pattern to avoid losing events between committing a database transaction and publishing to Kinesis.

### Consumer

A production consumer should:

- Coordinate shard ownership.
- Track processing checkpoints.
- Process records idempotently.
- Limit in-flight work.
- Handle downstream failures.
- Avoid unbounded polling.
- Monitor iterator age.
- Recover from expired iterators safely.

KCL is generally preferable to implementing shard coordination and checkpoint management from scratch for distributed consumers.

## Troubleshoot Lambda Read Throttling

Lambda event source mappings introduce additional scaling and batching behavior.

Inspect the mapping:

```bash
aws lambda list-event-source-mappings \
    --function-name orders-stream-consumer \
    --region ap-south-1
```

Inspect its configuration:

```bash
aws lambda get-event-source-mapping \
    --uuid EVENT_SOURCE_MAPPING_UUID \
    --region ap-south-1
```

Review:

- Batch size.
- Maximum batching window.
- Parallelization factor.
- Function timeout.
- Reserved concurrency.
- Retry configuration.
- Maximum record age.
- Partial batch response behavior.

Increasing the parallelization factor can increase processing concurrency, but it does not remove shard read limits or downstream bottlenecks.

For ordered processing, ensure that concurrency changes do not violate the application's ordering requirements.

## Monitoring and Alerting

Throttling should be detected before it becomes a sustained processing outage.

### Important metrics

| Metric | Purpose | Suggested response |
|---|---|---|
| `WriteProvisionedThroughputExceeded` | Detect write throttling | Inspect producer rate and hot shards |
| `ReadProvisionedThroughputExceeded` | Detect read throttling | Inspect consumers and shared read capacity |
| `IncomingBytes` | Track incoming byte volume | Compare with capacity |
| `IncomingRecords` | Track record volume | Identify traffic spikes |
| `GetRecords.IteratorAgeMilliseconds` | Track consumer lag | Investigate consumer throughput |
| `PutRecords.FailedRecords` | Track batch failures | Inspect failed records and retry behavior |
| `SubscribeToShard.RateExceeded` | Detect enhanced fan-out subscription throttling | Inspect consumer subscription behavior |

### Create a CloudWatch alarm for write throttling

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-events-write-throttling \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --statistic Sum \
    --period 60 \
    --evaluation-periods 2 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

### Create a CloudWatch alarm for read throttling

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-events-read-throttling \
    --namespace AWS/Kinesis \
    --metric-name ReadProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value=orders-events \
    --statistic Sum \
    --period 60 \
    --evaluation-periods 2 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
    --region ap-south-1
```

Thresholds should be based on workload behavior and operational objectives. A single throttling event may be recoverable, while sustained throttling combined with increasing consumer lag may require immediate intervention.

## Production Troubleshooting Scenarios

### Scenario: Producer requests are throttled

**Symptoms**

- `ProvisionedThroughputExceededException`.
- Increasing write throttling metrics.
- Producer retry volume increases.
- Incoming records are lower than expected.

**Investigation**

1. Inspect write throttling metrics.
2. Check shard count.
3. Inspect shard-level incoming traffic.
4. Review partition-key distribution.
5. Measure record size and publishing frequency.

**Remediation**

- Correct partition-key skew.
- Increase provisioned capacity where appropriate.
- Evaluate on-demand mode.
- Batch records.
- Implement bounded retries with jitter.

### Scenario: One consumer falls behind

**Symptoms**

- Iterator age increases.
- Read throttling may increase.
- Consumer processing latency grows.
- Downstream writes become slower.

**Investigation**

1. Inspect read throttling.
2. Inspect consumer polling behavior.
3. Measure processing duration.
4. Check database connection pools.
5. Review worker concurrency and checkpoint progress.

**Remediation**

- Optimize downstream processing.
- Reduce unnecessary polling.
- Use enhanced fan-out when consumers compete for shared throughput.
- Scale processing capacity within shard and downstream limits.

### Scenario: Multiple consumers compete for read capacity

**Symptoms**

- Several consumers experience throttling.
- Each consumer has independent polling loops.
- Stream-level read throughput appears saturated.

**Investigation**

1. Identify all consumers.
2. Determine which use shared throughput.
3. Compare aggregate read activity with shard capacity.
4. Inspect consumer-specific processing requirements.

**Remediation**

- Coordinate shared consumers.
- Reduce unnecessary reads.
- Introduce enhanced fan-out for independent high-throughput consumers.
- Avoid duplicate consumer deployments.

### Scenario: Throttling continues after increasing shard count

**Symptoms**

- Stream capacity increases.
- Some throttling remains.
- A small number of shards receive most records.

**Likely cause**

Partition-key skew.

**Remediation**

- Inspect partition-key cardinality.
- Identify high-volume keys.
- Redesign partitioning while preserving ordering requirements.
- Validate distribution using shard-level metrics.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Increasing shard count immediately | Does not necessarily resolve hot shards | Inspect partition-key distribution first |
| Assuming aggregate capacity guarantees throughput | Capacity is distributed across shards | Analyze shard-level traffic |
| Retrying every failed batch | Successful records may be duplicated | Retry only failed records |
| Using zero-delay polling | Generates unnecessary read requests | Apply controlled polling and backoff |
| Increasing consumer replicas blindly | Can increase shared read contention | Coordinate shard ownership |
| Ignoring downstream latency | Consumer lag may be caused outside Kinesis | Measure end-to-end processing |
| Switching to on-demand without analysis | Does not eliminate all service constraints | Evaluate workload and partitioning |
| Using random partition keys everywhere | Can break entity-level ordering | Select keys based on business ordering |
| Ignoring retry exhaustion | Records may be lost from the application workflow | Persist failed events durably |
| Treating throttling as harmless | Sustained retries can increase latency and backlog | Monitor throttling rate and recovery time |

## Security and Operational Considerations

Throttling remediation often involves changes to stream configuration and producer or consumer permissions.

Apply these controls:

- Use least-privilege IAM policies.
- Restrict stream configuration changes to authorized operational roles.
- Avoid logging sensitive record payloads during diagnosis.
- Use CloudTrail to audit capacity and configuration changes.
- Apply infrastructure changes through reviewed IaC pipelines.
- Validate the target AWS account and Region before modifying streams.
- Preserve encryption settings during stream updates.
- Use controlled rollout procedures for producer and consumer changes.

Capacity changes should be observable and reversible where possible. Record the previous configuration, the reason for the change, the expected impact, and the post-change validation results.

## Troubleshooting Checklist

### Write throttling

- [ ] Confirm stream mode.
- [ ] Inspect `WriteProvisionedThroughputExceeded`.
- [ ] Inspect incoming bytes and record counts.
- [ ] Review shard count.
- [ ] Inspect shard-level traffic distribution.
- [ ] Review partition-key cardinality and skew.
- [ ] Check record sizes and publishing bursts.
- [ ] Validate `PutRecords` partial failure handling.
- [ ] Review retry policy and retry exhaustion.

### Read throttling

- [ ] Identify consumer type.
- [ ] Inspect `ReadProvisionedThroughputExceeded`.
- [ ] Review `GetRecords` polling frequency.
- [ ] Inspect iterator age.
- [ ] Identify consumers sharing read throughput.
- [ ] Check shard ownership and consumer coordination.
- [ ] Evaluate enhanced fan-out.
- [ ] Measure downstream processing latency.
- [ ] Review checkpoint and recovery behavior.

### Recovery validation

- [ ] Confirm throttling has stopped or returned to an acceptable level.
- [ ] Verify producer publishing success.
- [ ] Confirm consumer lag is decreasing.
- [ ] Verify downstream persistence.
- [ ] Check for duplicate processing.
- [ ] Confirm retry queues or failure stores are healthy.
- [ ] Document the root cause and remediation.

## Interview Questions

**Why can a Kinesis stream experience write throttling even when it has sufficient aggregate capacity?**

Because write capacity is distributed across shards. If partition-key distribution is uneven, one shard can exceed its throughput limits while other shards remain underutilized.

**What is the difference between write and read throttling?**

Write throttling occurs when producers exceed shard write capacity. Read throttling occurs when consumers exceed available read throughput or request limits.

**Does increasing shard count always solve write throttling?**

No. It increases aggregate provisioned capacity, but a hot partition key can continue concentrating traffic on a particular shard.

**How does enhanced fan-out help with read throttling?**

It provides dedicated read throughput to registered consumers, reducing competition among independent consumers sharing standard `GetRecords` throughput.

**Why should producers retry only failed records from `PutRecords`?**

The API supports partial success. Retrying successful records can create duplicate events and unnecessary load.

**What is the relationship between iterator age and consumer throttling?**

Iterator age measures how far behind the consumer is. Read throttling can contribute to increasing iterator age, but slow processing and downstream bottlenecks can also cause lag.

**Does on-demand mode eliminate throttling?**

No. It reduces manual shard-capacity management but does not eliminate partition-key skew, service quotas, scaling constraints, or consumer-side bottlenecks.

## Key Takeaways

- Kinesis throughput is distributed across shards, so aggregate capacity alone cannot identify or explain throttling.
- Write throttling requires analysis of producer rate, record size, partition-key distribution, and shard capacity.
- Read throttling requires analysis of consumer polling, shared throughput, enhanced fan-out, iterator age, and downstream processing.
- Use bounded retries with exponential backoff and jitter, and retry only failed records from `PutRecords`.
- Treat throttling as an end-to-end capacity problem involving producers, shards, consumers, and downstream dependencies rather than simply increasing shard count.