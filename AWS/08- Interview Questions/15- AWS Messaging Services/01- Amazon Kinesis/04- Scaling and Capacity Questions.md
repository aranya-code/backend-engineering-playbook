# 04- Scaling and Capacity Questions

## Overview

Scaling and capacity management are critical aspects of Amazon Kinesis Data Streams architecture. They determine how much data a stream can ingest, how quickly consumers can process records, and how the system responds to traffic spikes.

A production streaming system must account for more than aggregate throughput. Partition-key distribution, shard-level limits, consumer read capacity, processing latency, downstream dependencies, and retention requirements all influence the system's effective capacity.

This document covers common interview questions and practical engineering considerations related to shard capacity, scaling strategies, throughput calculations, consumer scaling, backpressure, monitoring, and cost optimization.

## Kinesis Capacity Fundamentals

### What Determines Kinesis Data Stream Capacity?

Kinesis capacity depends on several factors:

- Number of shards or configured on-demand capacity.
- Incoming records per second.
- Average record size.
- Partition-key distribution.
- Number of consumers.
- Consumer read model.
- Downstream processing capacity.
- Retention and retrieval requirements.

In provisioned capacity mode, each shard traditionally provides approximately:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | 1 MiB/second |
| Write record rate | 1,000 records/second |
| Shared read throughput | 2 MiB/second |

These are baseline provisioned-mode limits. Current service quotas, capacity mode, and configuration must be checked before production capacity planning.

The effective throughput of a stream is constrained by both aggregate capacity and individual shard utilization.

### How Do You Calculate the Required Number of Shards?

Calculate shard requirements using both incoming bandwidth and record rate.

Let:

- \(B\) = incoming bytes per second.
- \(R\) = incoming records per second.
- \(W_b\) = write bandwidth per shard.
- \(W_r\) = write record capacity per shard.

The estimated shard requirement is:

\[
S = \max\left(
\left\lceil \frac{B}{W_b} \right\rceil,
\left\lceil \frac{R}{W_r} \right\rceil
\right)
\]

For traditional provisioned shard limits:

\[
W_b = 1,048,576 \text{ bytes/second}
\]

\[
W_r = 1,000 \text{ records/second}
\]

**Example**

Assume an application generates:

- 5 MiB of data per second.
- 3,500 records per second.

Bandwidth requirement:

\[
S_b = \left\lceil \frac{5}{1} \right\rceil = 5
\]

Record-rate requirement:

\[
S_r = \left\lceil \frac{3500}{1000} \right\rceil = 4
\]

The theoretical minimum is:

\[
S = \max(5,4) = 5
\]

Five shards are the theoretical minimum under evenly distributed traffic.

In production, additional capacity may be needed for:
- Traffic bursts.
- Uneven partition-key distribution.
- Growth.
- Retry traffic.
- Operational headroom.

This calculation does not guarantee that five shards will handle the workload if traffic is concentrated on one or more shards.

### Why Must You Calculate Both Record Rate and Data Volume?

A workload can exceed either the record-rate limit or bandwidth limit independently.

Consider two workloads:

| Workload | Records/second | Average record size | Approximate bandwidth |
|---|---:|---:|---:|
| A | 1,500 | 100 bytes | 146.5 KiB/s |
| B | 200 | 10 KiB | 1.95 MiB/s |

Workload A has a high record rate but relatively low bandwidth.

Workload B has a low record rate but high bandwidth.

Capacity planning based only on records per second or only on bytes per second can underestimate requirements.

### What Is the Difference Between Aggregate Capacity and Shard Capacity?

Aggregate capacity represents the combined capacity of all shards.

Shard capacity represents the limit of an individual shard.

For example, a stream with eight provisioned shards has approximately:

- 8 MiB/second aggregate write bandwidth.
- 8,000 records/second aggregate write capacity.

However, a single shard still has its own capacity limits.

If one shard receives 2 MiB/second while the remaining shards are mostly idle, the stream can experience throttling despite having sufficient aggregate capacity.

This is why partition-key distribution is as important as total shard count.

## Provisioned and On-Demand Capacity

### What Is Provisioned Capacity Mode?

Provisioned mode requires the application owner to configure shard capacity.

Each shard contributes a defined amount of write and shared-read capacity.

**Advantages:**
- Predictable shard-based capacity planning.
- Direct control over shard count.
- Suitable for relatively predictable workloads.
- Useful when capacity requirements are well understood.

**Limitations:**
- Requires capacity planning.
- Shard scaling introduces operational work.
- Overprovisioning increases cost.
- Underprovisioning can cause throttling.

Use provisioned mode when workload patterns are sufficiently predictable and direct capacity management is desirable.

### What Is On-Demand Capacity Mode?

On-demand mode allows Kinesis to manage stream capacity based on traffic.

The application does not need to manually calculate and provision a fixed shard count in the same way as provisioned mode.

**Advantages:**
- Reduces manual shard management.
- Suitable for variable workloads.
- Simplifies capacity operations.
- Can accommodate changing ingestion demand within service behavior and quotas.

**Limitations:**
- Does not eliminate partition-key skew.
- Does not remove service quotas.
- Does not guarantee that every sudden traffic spike can be absorbed without throttling.
- Cost behavior differs from provisioned mode.

On-demand mode is not a substitute for workload testing, partition-key design, or consumer capacity planning.

### Provisioned vs On-Demand

| Aspect | Provisioned | On-demand |
|---|---|---|
| Capacity management | Application configures shards | AWS manages stream capacity |
| Scaling | Explicit shard scaling | Managed capacity adjustment |
| Planning | Requires shard estimates | Requires traffic and quota awareness |
| Operational effort | Higher shard-management responsibility | Reduced capacity-management responsibility |
| Cost model | Provisioned shard capacity | On-demand usage model |
| Partition-key skew | Can cause hot shards | Can still cause uneven distribution and bottlenecks |
| Best suited for | Predictable workloads | Variable or less predictable workloads |

### Which Capacity Mode Would You Choose for a Variable Workload?

I would evaluate:

- Traffic predictability.
- Burst frequency and magnitude.
- Required ingestion latency.
- Cost sensitivity.
- Existing service quotas.
- Operational capability.
- Consumer scaling requirements.

For a workload with unpredictable traffic, on-demand mode can reduce manual capacity management.

For a stable workload with predictable demand, provisioned mode may provide more direct capacity and cost control.

The choice should be validated through workload testing and cost analysis.

## Shard Scaling

### What Is Shard Splitting?

Shard splitting divides an existing shard's hash-key range into smaller ranges, increasing the number of shards.

```text
Before:

+----------------------------+
|          Shard 1           |
+----------------------------+

After:

+---------------+------------+
|    Shard 2    |   Shard 3  |
+---------------+------------+
```

In provisioned mode, splitting can increase available aggregate throughput.

**When to use it:**
- Sustained write throttling.
- Increased ingestion volume.
- Need for additional processing parallelism.
- Insufficient shard capacity.

A shard split does not automatically distribute a single hot partition key across the resulting shards. The key's hash value still maps to one hash-key range.

### What Is Shard Merging?

Shard merging combines adjacent shards into a single shard.

```text
Before:

+---------------+---------------+
|    Shard 1    |    Shard 2    |
+---------------+---------------+

After:

+-------------------------------+
|            Shard 3            |
+-------------------------------+
```

It reduces provisioned shard capacity and can help optimize costs when workloads decrease.

### What Happens During a Shard Split or Merge?

Shard topology changes affect both producers and consumers.

Important considerations include:

- New shard hash-key ranges.
- Parent and child shard relationships.
- Consumer shard discovery.
- Checkpoint management.
- Worker coordination.
- Processing continuity.

A consumer should not rely on hardcoded shard IDs.

For distributed consumers, KCL can simplify shard discovery, lease management, and checkpoint coordination.

### Does Increasing Shard Count Always Improve Throughput?

No.

Increasing shard count improves aggregate provisioned capacity, but it does not necessarily solve:
- Hot partition keys.
- Producer bottlenecks.
- Consumer processing bottlenecks.
- Downstream database saturation.
- Network limitations.
- Application-level concurrency restrictions.

Before scaling, identify the actual bottleneck.

### What Is a Hot Shard?

A hot shard receives disproportionately high traffic compared with other shards.

Common causes include:

- Constant partition keys.
- Low-cardinality partition keys.
- Highly skewed entity traffic.
- A small number of high-volume producers.
- Poor partition-key selection.

Example:

```text
Incoming Traffic
       |
       v
Partition Key Distribution
       |
       +----------------------+
       |                      |
       v                      v
  customer-001           customer-002
   80% traffic             20% traffic
       |                      |
       v                      v
    Shard 1                Shard 2
    HOT                    NORMAL
```

A hot shard can exceed its individual capacity even when the stream has sufficient aggregate capacity.

### How Would You Fix a Hot Shard?

I would investigate the partition keys responsible for the traffic concentration.

Possible solutions:

1. Use a higher-cardinality partition key.
2. Distribute traffic more evenly.
3. Introduce deterministic key salting when ordering requirements allow it.
4. Separate exceptionally high-volume workloads into dedicated streams.
5. Reduce unnecessary event generation.
6. Reevaluate the business ordering requirements.

Splitting a shard alone is not a reliable solution when one partition key remains responsible for most traffic.

## Producer Scaling

### How Do You Scale Kinesis Producers?

Producer scaling depends on application throughput, publishing latency, record size, and shard capacity.

Common approaches include:

- Horizontal scaling of producer instances.
- Batching with `PutRecords`.
- Kinesis Producer Library (KPL).
- Asynchronous publishing.
- Efficient serialization.
- Reusing AWS SDK clients.
- Partition-key distribution.
- Bounded retries.

A producer architecture might look like:

```mermaid
flowchart TD
    A[Backend Services] --> B[Producer Instances]
    B --> C[Batching and Serialization]
    C --> D[Partition Key Selection]
    D --> E[Kinesis Data Stream]
    E --> F[Shard Distribution]
```

### How Does PutRecords Improve Producer Throughput?

`PutRecords` allows multiple records to be submitted in one API request.

It reduces request overhead when publishing many records.

However:
- A batch can partially fail.
- The response must be inspected entry by entry.
- Retrying successful records can create duplicates.
- Batch submission does not guarantee record ordering.

Use bounded batch sizes and retry only failed entries.

### What Is Kinesis Producer Library?

Kinesis Producer Library (KPL) is a producer library designed for high-throughput publishing.

It provides:
- Record aggregation.
- Batching.
- Asynchronous publishing.
- Retry handling.
- Metrics.

Aggregation combines multiple user records into a Kinesis record, reducing the number of Kinesis records used for ingestion.

Consumer applications must support deaggregation when KPL aggregation is used.

KPL is useful when high-volume ingestion justifies the additional library and runtime complexity.

### How Does Producer Concurrency Affect Throughput?

Multiple producer instances can publish concurrently to a stream.

However, producer concurrency does not create unlimited shard capacity.

For example:

```text
Producer 1 ----+
Producer 2 ----+
Producer 3 ----+----> Kinesis Stream
Producer 4 ----+
```

If all producers use the same partition key, they can still concentrate traffic on one shard.

Producer scaling must be combined with appropriate partition-key distribution and capacity planning.

### How Would You Handle Producer Throttling?

I would:

1. Identify the affected stream and shard.
2. Inspect `WriteProvisionedThroughputExceeded`.
3. Check partition-key distribution.
4. Verify whether the workload exceeds aggregate or per-shard capacity.
5. Apply bounded exponential backoff with jitter.
6. Evaluate shard scaling or a capacity-mode change.
7. Reassess producer batching and aggregation.

Retries alone do not solve sustained capacity shortages.

## Consumer Scaling

### How Do You Scale Kinesis Consumers?

Consumer scaling depends on:
- Number of shards.
- Consumer read model.
- Record-processing duration.
- Worker concurrency.
- Downstream capacity.
- Consumer lag.

A typical architecture:

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Shard 1]
    A --> C[Shard 2]
    A --> D[Shard 3]
    A --> E[Shard N]

    B --> F[Consumer Workers]
    C --> F
    D --> F
    E --> F

    F --> G[Bounded Processing Pool]
    G --> H[PostgreSQL]
    G --> I[Redis]
    G --> J[External APIs]
```

The application should distribute shard processing across workers while preserving required ordering semantics.

### Does Adding More Consumer Workers Always Improve Throughput?

No.

Consumer workers can only improve throughput when there is sufficient independent work and downstream capacity.

Adding workers may increase:
- Database connections.
- Lock contention.
- API request volume.
- Memory consumption.
- Retry traffic.
- Operational complexity.

A worker pool should be sized according to processing capacity and downstream limits.

### What Is Consumer Lag?

Consumer lag measures how far behind the consumer is relative to incoming stream records.

Kinesis provides the CloudWatch metric:

`GetRecords.IteratorAgeMilliseconds`

A high iterator age indicates that the consumer is processing records behind the stream's current ingestion point.

Possible causes include:
- Insufficient workers.
- Slow business processing.
- Database saturation.
- External API latency.
- Read throttling.
- Consumer crashes.
- Inefficient polling.

Monitor iterator age together with application-level processing latency and backlog indicators.

### How Do You Scale Consumers Based on Lag?

A consumer deployment can scale using operational metrics.

For example, a Kubernetes deployment could use an autoscaling mechanism that considers:
- Iterator age.
- Records processed per second.
- Processing duration.
- Worker utilization.
- Downstream dependency capacity.

However, scaling must respect shard ownership and coordination.

For KCL applications, worker coordination and lease management influence how shards are assigned to workers.

Adding more workers than useful shard-processing parallelism may provide little benefit.

### What Is Enhanced Fan-Out?

Enhanced fan-out provides dedicated read throughput for registered Kinesis consumers.

With shared-throughput consumption, consumers share the shard's read capacity.

With enhanced fan-out, each registered consumer receives dedicated read throughput per shard, subject to service limits.

| Feature | Shared Throughput | Enhanced Fan-Out |
|---|---|---|
| Read API | `GetRecords` | `SubscribeToShard` |
| Read capacity | Shared | Dedicated per registered consumer |
| Consumer isolation | Lower | Higher |
| Suitable for | Fewer or lower-throughput consumers | Multiple independent high-throughput consumers |
| Cost | Shared consumption model | Additional charges |

Enhanced fan-out is useful when independent consumers compete for shared read capacity.

It does not fix slow business processing or downstream bottlenecks.

## Backpressure and Throughput Management

### What Is Backpressure?

Backpressure is a mechanism that prevents upstream components from overwhelming downstream components.

For example, a consumer might retrieve records faster than PostgreSQL can process them.

Without backpressure:

```text
Kinesis
   |
   v
Consumer
   |
   v
Unbounded In-Memory Queue
   |
   v
PostgreSQL Overloaded
```

With backpressure:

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

### Why Is Backpressure Important?

Without backpressure:
- Memory usage can grow continuously.
- Database connection pools can become exhausted.
- External APIs can be throttled.
- Processing latency can increase.
- Consumer failures can become more frequent.

Backpressure helps stabilize the entire processing pipeline.

### How Would You Implement Backpressure in Python?

Use bounded queues and controlled worker concurrency.

```python
from concurrent.futures import ThreadPoolExecutor
from queue import Queue


def process_record(record: dict) -> None:
    # Perform bounded business processing.
    pass


def process_records(records: list[dict], workers: int = 8) -> None:
    if workers < 1:
        raise ValueError("workers must be greater than zero")

    with ThreadPoolExecutor(max_workers=workers) as executor:
        futures = [
            executor.submit(process_record, record)
            for record in records
        ]

        for future in futures:
            future.result()
```

For a complete streaming consumer, the application should also control how many records it reads while processing is saturated.

A bounded in-memory queue is preferable to unlimited task submission.

For CPU-bound Python processing, threads may not provide useful parallelism because of the GIL. Consider processes or external workers when CPU parallelism is required.

### How Does Backpressure Affect Checkpointing?

When processing records concurrently, checkpointing must account for completion order.

For example:

```text
Record 1 -> Completed
Record 2 -> Still Processing
Record 3 -> Completed
Record 4 -> Completed
```

The consumer must not checkpoint beyond Record 2 if doing so could cause it to skip unfinished work after recovery.

Checkpoint progress should reflect the highest contiguous sequence of successfully completed records.

This is particularly important when parallelizing work within a shard.

## Capacity Planning and Performance Calculations

### How Would You Estimate Consumer Processing Capacity?

Let:

- \(R\) = incoming records per second.
- \(T\) = average processing time per record in seconds.
- \(C\) = number of concurrent workers.

A simplified estimate of processing capacity is:

\[
P = \frac{C}{T}
\]

For example:

- 8 workers.
- Average processing time of 0.2 seconds.

\[
P = \frac{8}{0.2} = 40
\]

The estimated processing capacity is 40 records per second.

This assumes each worker processes one record at a time and ignores scheduling overhead, batching, contention, and downstream limitations.

For stable operation:

\[
P > R
\]

The consumer should have sufficient capacity to process incoming traffic and recover from temporary backlogs.

### How Do You Estimate Backlog Recovery Time?

Assume:
- Current backlog = 100,000 records.
- Incoming rate = 500 records/second.
- Consumer processing rate = 700 records/second.

Net backlog reduction:

\[
700 - 500 = 200
\]

Estimated recovery time:

\[
\frac{100000}{200} = 500 \text{ seconds}
\]

The backlog should take approximately 500 seconds to clear if the rates remain stable.

This is a simplified model. Actual recovery depends on record sizes, shard distribution, processing variability, and downstream capacity.

### What Happens When Consumer Throughput Is Lower Than Producer Throughput?

The consumer falls behind.

```text
Producer Rate: 1,000 records/second
Consumer Rate:   700 records/second

Backlog Growth:  300 records/second
```

The backlog continues to grow while incoming traffic exceeds processing capacity.

Eventually, the consumer may approach the stream's retention boundary and lose the ability to read older records.

Possible solutions:
- Increase processing capacity.
- Optimize business logic.
- Improve batching.
- Add independent consumers where the architecture requires them.
- Increase read capacity where applicable.
- Reduce incoming workload.
- Scale downstream dependencies.

### How Does Record Size Affect Capacity?

Record size affects bandwidth consumption.

For example:

| Average record size | Records/second | Approximate bandwidth |
|---|---:|---:|
| 1 KiB | 500 | 500 KiB/s |
| 2 KiB | 500 | 1,000 KiB/s |
| 4 KiB | 500 | 2,000 KiB/s |
| 10 KiB | 500 | 5,000 KiB/s |

Large records can exhaust bandwidth capacity even when record count is relatively low.

For large event payloads, consider storing the payload in S3 and publishing a reference through Kinesis.

The reference design must account for object retention, access control, and replay requirements.

## Monitoring and Troubleshooting

### Which Metrics Should You Monitor for Capacity Planning?

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Incoming data volume |
| `IncomingRecords` | Incoming record rate |
| `OutgoingBytes` | Outgoing data volume |
| `OutgoingRecords` | Outgoing record rate |
| `WriteProvisionedThroughputExceeded` | Write throttling |
| `ReadProvisionedThroughputExceeded` | Read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag |
| `ReadProvisionedThroughputExceeded` | Shared read-capacity pressure |

Use enhanced shard-level monitoring when aggregate metrics are insufficient to identify individual shard bottlenecks.

### How Do You Troubleshoot Write Throttling?

Follow this process:

```mermaid
flowchart TD
    A[Write Throttling Detected] --> B[Inspect CloudWatch Metrics]
    B --> C{Traffic Skewed?}

    C -->|Yes| D[Analyze Partition Keys]
    C -->|No| E[Check Aggregate Capacity]

    D --> F[Redesign Partitioning]
    E --> G[Evaluate Shard Capacity]

    F --> H[Load Test]
    G --> H

    H --> I[Validate Throughput]
```

Check:
- Per-shard incoming bytes.
- Per-shard incoming records.
- Partition-key frequency.
- Producer retry behavior.
- Stream capacity mode.
- Service quotas.

### How Do You Troubleshoot Consumer Lag?

Investigate:

1. `GetRecords.IteratorAgeMilliseconds`.
2. Consumer processing duration.
3. Worker concurrency.
4. Read throughput throttling.
5. Database connection utilization.
6. External API latency.
7. Failed records and retries.
8. Checkpoint progress.

Increasing worker count without identifying the bottleneck can worsen downstream saturation.

### What Is the Difference Between Stream Throughput and Application Throughput?

| Stream throughput | Application throughput |
|---|---|
| Data accepted or retrieved by Kinesis | Business records successfully processed |
| Measured through stream metrics | Measured through application metrics |
| Depends on stream capacity | Depends on application and downstream capacity |
| Does not prove business completion | Reflects actual processing progress |

A stream can successfully ingest one million records while a consumer processes only half of them.

Both measurements are required for production observability.

## Cost Optimization

### What Factors Influence Kinesis Costs?

Costs depend on:
- Capacity mode.
- Provisioned shard count or on-demand usage.
- Data ingestion volume.
- Data retrieval.
- Enhanced fan-out consumers.
- Extended retention.
- Optional archival and analytics services.
- CloudWatch monitoring.

The exact billing model and rates depend on AWS Region and current pricing.

### How Do You Reduce Kinesis Costs?

Recommended approaches:

- Right-size provisioned shard capacity.
- Merge underutilized shards where appropriate.
- Evaluate on-demand mode for variable workloads.
- Use batching and aggregation when suitable.
- Avoid unnecessary duplicate ingestion.
- Select appropriate retention periods.
- Use S3 for long-term archival when appropriate.
- Monitor enhanced fan-out usage.
- Avoid excessive polling and unnecessary retrieval.
- Review CloudWatch monitoring costs.

Do not reduce capacity so aggressively that routine traffic bursts cause sustained throttling or unacceptable consumer lag.

### When Should You Archive Kinesis Data to S3?

Kinesis retention is finite and should not be treated as a permanent archive.

Use S3 when:
- Long-term event retention is required.
- Historical analytics are needed.
- Compliance requires durable archival.
- Large-scale replay must extend beyond stream retention.
- Data must be queried through analytics services.

Amazon Data Firehose can deliver streaming data to S3 as part of an archival or data-lake architecture.

## Reliability and Disaster Recovery

### How Does Scaling Affect Reliability?

Scaling changes can affect:
- Shard topology.
- Consumer ownership.
- Checkpoint progression.
- Processing parallelism.
- Cost.
- Failure recovery.

A reliable architecture should handle scaling without losing processing progress.

Use:
- Durable checkpoints.
- Idempotent consumers.
- Dynamic shard discovery.
- Bounded retries.
- Quarantine handling.
- Controlled replay.

### How Would You Handle a Consumer Falling Behind Retention?

Kinesis records are retained for a configured period.

If a consumer falls behind beyond the available retention window, older records may no longer be available for retrieval.

Recovery options depend on the architecture:
- Replay from an S3 archive.
- Rebuild the consumer's derived state from another durable source.
- Restore from application-level snapshots.
- Reprocess retained records and reconcile missing data.

Define recovery procedures before production deployment.

### Does Kinesis Automatically Replicate Data Across Regions?

Do not assume that a stream automatically provides cross-Region replication.

A multi-Region architecture requires an explicit replication and recovery strategy.

Consider:
- Cross-Region replication.
- Independent stream capacity.
- Consumer recovery.
- S3 archival.
- Regional IAM and KMS configuration.
- RTO and RPO.
- Duplicate processing across regions.
- Failover and failback procedures.

Test the recovery design rather than assuming that regional redundancy guarantees application recovery.

## Common Scaling Mistakes

| Mistake | Impact | Better approach |
|---|---|---|
| Calculating capacity only from records per second | Bandwidth bottlenecks remain unnoticed | Calculate both bytes and records |
| Increasing shards without analyzing partition keys | Hot shards continue to throttle | Measure traffic distribution |
| Scaling consumers without checking databases | Downstream systems become overloaded | Apply backpressure |
| Ignoring consumer lag | Backlog can approach retention limits | Alert on iterator age |
| Using unlimited retries | Retry storms and resource exhaustion | Apply bounded retries with jitter |
| Assuming on-demand eliminates all throttling | Quotas and skew still matter | Validate service limits and traffic behavior |
| Overprovisioning shards | Unnecessary costs | Review utilization and growth |
| Treating aggregate metrics as sufficient | Individual hot shards remain hidden | Enable shard-level monitoring |
| Ignoring record size | Bandwidth estimates become inaccurate | Measure serialized payload sizes |
| Scaling workers without checkpoint coordination | Records may be skipped or duplicated | Maintain contiguous completed progress |

## Scenario-Based Interview Questions

### Scenario: Your Stream Receives 10,000 Records per Second. How Many Shards Do You Need?

**Expected answer:**

I would not calculate shard count from record rate alone.

I would first determine average serialized record size and calculate incoming bandwidth.

For example, if records average 500 bytes:

\[
10,000 \times 500 = 5,000,000 \text{ bytes/second}
\]

The bandwidth requirement is approximately 4.77 MiB/second.

The record-rate requirement is:

\[
\frac{10,000}{1,000} = 10
\]

The bandwidth requirement is approximately five shards, while the record-rate requirement is ten shards.

The theoretical minimum is therefore ten shards under traditional provisioned limits, assuming even distribution.

I would then add operational headroom and validate partition-key distribution.

### Scenario: Your Stream Has 20 Shards, but One Shard Is Throttling. What Would You Do?

**Expected answer:**

I would inspect shard-level metrics and identify the partition keys responsible for the concentrated traffic.

If the issue is a hot partition key, I would redesign the partitioning strategy rather than simply increasing the total shard count.

I would evaluate salting, workload isolation, and business ordering requirements before changing the key.

### Scenario: Your Consumer Processes 500 Records per Second, but Producers Publish 800 Records per Second. What Happens?

**Expected answer:**

The backlog grows by approximately 300 records per second.

I would identify the consumer bottleneck, inspect iterator age, processing latency, and downstream dependencies.

I would improve processing efficiency or increase safe concurrency until consumer throughput exceeds incoming traffic.

### Scenario: Your Consumer Lag Suddenly Increases After a Deployment. How Would You Investigate?

**Expected answer:**

I would compare pre-deployment and post-deployment processing metrics.

I would inspect:
- CPU and memory utilization.
- Processing duration.
- Database query latency.
- External API failures.
- Retry counts.
- Worker concurrency.
- Iterator age.
- Checkpoint progression.

If the deployment introduced a regression, I would roll back or fix the issue while ensuring that replay remains safe.

### Scenario: Would You Use On-Demand Mode for Every Kinesis Stream?

**Expected answer:**

No.

I would select the capacity mode based on traffic predictability, cost, service quotas, and operational requirements.

On-demand simplifies capacity management for variable workloads, while provisioned mode can be appropriate for stable and predictable ingestion patterns.

Neither mode removes the need for partition-key design and consumer capacity planning.

### Scenario: Your Consumer Has 50 Workers but Processes No Faster Than Before. Why?

Possible explanations:
- The stream has fewer independently processable shards.
- Worker coordination limits useful parallelism.
- The database is saturated.
- Processing is serialized by business ordering requirements.
- External APIs are throttling.
- The application is CPU-bound.
- Lock contention is increasing.

I would profile the pipeline before adding more workers.

## Best Practices

- Calculate shard requirements using both record rate and bandwidth.
- Account for partition-key skew when estimating capacity.
- Choose provisioned or on-demand mode based on workload characteristics.
- Monitor shard-level throughput and throttling.
- Use batching and aggregation where they improve ingestion efficiency.
- Scale consumers according to lag and actual processing capacity.
- Apply bounded concurrency and backpressure.
- Protect downstream databases and APIs from excessive parallelism.
- Keep consumer checkpoints consistent with durable processing.
- Define retention and replay strategies.
- Archive records to S3 when long-term retention is required.
- Test scaling operations and failure recovery under realistic traffic.
- Review capacity and cost regularly rather than relying on initial estimates.

## Key Takeaways

- Kinesis capacity planning must consider both records per second and bytes per second.
- Aggregate stream capacity does not prevent hot-shard throttling caused by uneven partition-key distribution.
- Provisioned and on-demand modes simplify different capacity-management problems but do not eliminate service quotas or application bottlenecks.
- Consumer scaling must account for shard parallelism, checkpoint coordination, downstream capacity, and backpressure.
- Production scaling requires shard-level monitoring, retention-aware recovery, controlled retries, and regular cost optimization.