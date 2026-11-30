# 07- Scaling and Capacity Management

## Overview

Amazon Kinesis Data Streams scaling and capacity management involve ensuring that producers can write records and consumers can process them at the required rate without sustained throttling, excessive latency, or unnecessary infrastructure cost.

Capacity management is not limited to increasing the number of shards. It requires understanding:

- Incoming record volume and data size.
- Partition-key distribution.
- Per-shard throughput limits.
- Consumer read capacity.
- Consumer processing speed.
- Traffic bursts and growth patterns.
- Downstream database and API capacity.
- Retention requirements and recovery time.

A stream can have sufficient aggregate capacity and still experience throttling because traffic is unevenly distributed across shards. Similarly, increasing shard count may improve stream capacity without resolving a slow consumer or an overloaded PostgreSQL database.

A production scaling strategy should consider the complete event-processing pipeline rather than treating Kinesis as an isolated component.

## Kinesis Capacity Fundamentals

### Shard-based capacity

A shard is the fundamental unit of capacity in a provisioned Kinesis Data Stream.

Each shard supports bounded write and read throughput.

Commonly documented provisioned shard limits are:

| Operation | Per-shard capacity |
|---|---:|
| Write data | Up to 1 MiB/sec |
| Write records | Up to 1,000 records/sec |
| Shared-throughput reads | Up to 2 MiB/sec |

These are service limits, not recommended operating targets. Actual capacity planning must account for record sizes, traffic distribution, API constraints, and operational headroom.

A stream with multiple shards provides aggregate capacity across those shards.

For example, a provisioned stream with five shards has an aggregate write capacity of approximately:

- 5 MiB/sec.
- 5,000 records/sec.

This assumes traffic is distributed sufficiently evenly across all five shards.

A single hot shard can throttle even when the stream's aggregate capacity is not exhausted.

### Partition keys and shard distribution

Kinesis uses partition keys to determine which shard receives a record.

The partition key is hashed, and the resulting hash value is mapped to a shard's hash-key range.

Records with the same partition key are routed to the same shard, which supports ordering within that shard for records sharing the key.

Consider an order-processing stream:

```python
def get_partition_key(order_id: str) -> str:
    return order_id
```

This distributes records across shards based on order IDs. However, if a small number of orders generate unusually high event volume, individual shards may receive disproportionate traffic.

A tenant-based partition key can create an even more obvious hot-shard problem:

```python
def get_partition_key(tenant_id: str) -> str:
    return tenant_id
```

If one tenant generates 60% of all events, the shard receiving that tenant's partition key may become overloaded.

### Partition-key design strategies

| Strategy | Distribution behavior | Ordering implications |
|---|---|---|
| Customer ID | Groups events by customer | Preserves ordering within a customer |
| Order ID | Groups events by order | Preserves ordering within an order |
| Random identifier | Distributes records more broadly | Does not preserve entity-level ordering |
| Composite key | Distributes according to combined attributes | Depends on key construction |
| Key with controlled suffix | Splits a high-volume entity across multiple keys | Requires downstream ordering or aggregation strategy |

Choose a partition-key strategy based on both throughput and ordering requirements.

A highly distributed key may improve throughput but make ordered processing for a business entity more difficult.

## Capacity Planning

Capacity planning estimates the number of shards or the appropriate capacity mode required to support a workload.

It should use peak traffic and realistic record-size distributions rather than average traffic alone.

### Calculate write capacity

Let:

- \(R\) = incoming records per second.
- \(S\) = average record size in bytes.
- \(W\) = incoming data volume per second.
- \(N_r\) = shard count required by record rate.
- \(N_b\) = shard count required by byte throughput.

Calculate write bandwidth:

\[
W = R \times S
\]

Estimate shard count using the commonly documented provisioned shard write limits:

\[
N_r = \left\lceil \frac{R}{1000} \right\rceil
\]

\[
N_b = \left\lceil \frac{W}{1\text{ MiB}} \right\rceil
\]

The initial shard estimate is:

\[
N = \max(N_r, N_b)
\]

This is a baseline estimate. It does not include traffic imbalance, bursts, service quotas, or operational headroom.

### Capacity calculation example

Assume an order-processing platform generates:

- 3,000 records/sec.
- Average record size of 2 KiB.
- Peak traffic of 5,000 records/sec.

Average bandwidth:

\[
3000 \times 2\text{ KiB} \approx 5.86\text{ MiB/sec}
\]

Peak bandwidth:

\[
5000 \times 2\text{ KiB} \approx 9.77\text{ MiB/sec}
\]

The record-rate requirement is:

\[
N_r = \left\lceil \frac{5000}{1000} \right\rceil = 5
\]

The byte-throughput requirement is:

\[
N_b = \left\lceil \frac{9.77}{1} \right\rceil = 10
\]

The initial estimate is therefore ten provisioned shards before adding headroom.

The production shard count should be validated using realistic load tests and observed shard-level traffic distribution.

### Add operational headroom

Do not operate continuously at the theoretical maximum shard capacity.

Reserve capacity for:

- Unexpected traffic bursts.
- Uneven partition-key distribution.
- Producer retry activity.
- Seasonal traffic increases.
- Deployment-related traffic changes.
- Consumer recovery and replay workloads.

A practical planning approach is to estimate peak demand, calculate the required capacity, and then add a workload-specific safety margin.

The appropriate margin depends on traffic predictability, scaling lead time, business criticality, and cost constraints.

### Record-size distribution matters

Average record size can hide large records.

For example:

| Record size | Percentage of records |
|---|---:|
| 1 KiB | 80% |
| 5 KiB | 15% |
| 20 KiB | 5% |

A capacity estimate based on only the smallest record size would significantly underestimate bandwidth requirements.

Measure:

- Average record size.
- Maximum record size.
- Percentiles such as p95 and p99.
- Records per second.
- Bytes per second.

Use actual production distributions or representative load-test data.

## Provisioned Capacity Management

Provisioned mode allows teams to control the stream's shard count.

It is useful when traffic is relatively predictable and capacity planning can be performed in advance.

### Advantages

- Explicit shard-capacity management.
- Predictable capacity allocation.
- Direct control over resharding decisions.
- Suitable for stable, high-volume workloads.
- Supports deliberate capacity planning and cost optimization.

### Limitations

- Requires capacity planning.
- Traffic growth can cause throttling before scaling completes.
- Uneven partition-key distribution can create hot shards.
- Resharding requires operational coordination.
- Excessive provisioned capacity increases cost.

### Create a provisioned stream

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --shard-count 5 \
  --region ap-south-1
```

Check stream status:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect shard information:

```bash
aws kinesis describe-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

The stream must be active before normal producer and consumer operations can proceed.

### Update shard count

For provisioned streams, use `UpdateShardCount` to change the shard count.

```bash
aws kinesis update-shard-count \
  --stream-name orders-stream \
  --target-shard-count 10 \
  --scaling-type UNIFORM_SCALING \
  --region ap-south-1
```

The operation is asynchronous. Check the stream status and shard count after initiating the change.

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Operational considerations:

- Validate service quotas and scaling constraints.
- Ensure the stream is in an appropriate state.
- Avoid overlapping scaling operations.
- Monitor throttling during and after scaling.
- Verify that traffic distribution improves.
- Check consumer behavior when shard topology changes.

Do not assume that increasing shard count automatically distributes existing hot partition keys across shards. The result depends on partition-key hashes and the new shard hash-key ranges.

## Resharding

Resharding changes the number and hash-key ranges of shards in a provisioned stream.

Kinesis supports shard splitting and merging, while `UpdateShardCount` provides a higher-level way to adjust stream shard count.

### Split a shard

A shard split divides one shard's hash-key range into two child shards.

Use splitting when a particular shard experiences high traffic and the partition-key distribution allows traffic to spread across the resulting ranges.

Conceptually:

```mermaid
flowchart TD
    A[Parent Shard] --> B[Child Shard A]
    A --> C[Child Shard B]
    B --> D[New Consumer Processing]
    C --> E[New Consumer Processing]
```

A split does not guarantee an even traffic distribution. If a hot partition key remains concentrated within one child range, throttling may continue.

### Merge shards

A merge combines adjacent shards into a single shard.

Use merging when capacity is unnecessarily high and traffic can be served by fewer shards.

```mermaid
flowchart TD
    A[Shard A] --> C[Merged Shard]
    B[Shard B] --> C
    C --> D[Consumer Processing]
```

Merging reduces provisioned capacity but can increase the likelihood of throttling if traffic subsequently grows.

### Manual split example

First identify the shard and its hash-key range:

```bash
aws kinesis describe-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

Split a shard using its shard ID and an appropriate new starting hash key:

```bash
aws kinesis split-shard \
  --stream-name orders-stream \
  --shard-to-split shardId-000000000000 \
  --new-starting-hash-key 170141183460469231731687303715884105728 \
  --region ap-south-1
```

The example hash key is illustrative. Select a valid hash-key boundary based on the target shard's actual hash-key range.

Manual splitting requires understanding the shard topology and hash-key ranges. Prefer `UpdateShardCount` for straightforward uniform scaling.

### Resharding and consumer behavior

Resharding changes the shard topology and affects consumer coordination.

Consumers must handle:

- Parent shard completion.
- Child shard discovery.
- Shard iterator lifecycle.
- Checkpoint management.
- Lease reassignment.
- Processing continuity.

KCL manages shard discovery and lease coordination. Custom consumers must implement the required shard lifecycle behavior correctly.

Do not assume that a shard split or merge is transparent to every custom consumer implementation.

## On-Demand Capacity Management

On-demand mode reduces the need to manage shard counts manually.

Kinesis manages stream capacity based on traffic demand, subject to service quotas and scaling behavior.

It is useful when:

- Traffic is highly variable.
- Workload growth is difficult to predict.
- Manual shard management creates operational overhead.
- Traffic patterns include irregular bursts.

### Advantages

- Less manual capacity planning.
- Automatic capacity adjustment.
- Useful for variable workloads.
- Reduces operational effort associated with routine resharding.

### Limitations

- Does not mean unlimited throughput.
- Service quotas still apply.
- Traffic distribution can still create hot-shard behavior.
- Sudden traffic increases may require investigation.
- Cost behavior differs from provisioned mode.
- It does not solve consumer processing bottlenecks.

### Create an on-demand stream

```bash
aws kinesis create-stream \
  --stream-name orders-events \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Inspect stream capacity mode:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events \
  --region ap-south-1
```

### Switch an existing stream to on-demand mode

Use the stream-mode update operation:

```bash
aws kinesis update-stream-mode \
  --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Check the stream status after the update. Capacity-mode transitions have service constraints and should be planned rather than triggered repeatedly.

### Provisioned versus on-demand

| Characteristic | Provisioned | On-demand |
|---|---|---|
| Capacity management | Explicit shard count | Service-managed capacity |
| Operational effort | Higher | Lower for routine capacity changes |
| Predictable workloads | Suitable | Suitable |
| Highly variable traffic | Requires proactive planning | Often a better operational fit |
| Hot partition keys | Possible | Still possible |
| Cost optimization | Requires shard utilization management | Depends on usage and pricing model |
| Capacity control | Direct shard-count control | Less direct control |

Choose capacity mode based on workload characteristics, cost model, scaling requirements, and operational constraints.

## Consumer Capacity Management

Scaling producers and stream capacity is only one part of the system.

Consumers must process records at least as quickly as the workload requires.

A consumer that reads records but processes them slowly can accumulate lag even when Kinesis has sufficient read capacity.

### Shared-throughput consumers

Consumers using `GetRecords` share the available read throughput for a shard.

Commonly documented shared read capacity per shard is up to 2 MiB/sec.

Multiple consumers can compete for this capacity.

Increasing the number of consumers does not automatically increase the read throughput available from the shard.

### Enhanced fan-out

Enhanced fan-out provides dedicated read throughput for registered consumers.

It is useful when multiple independent consumers need predictable read capacity.

Consider enhanced fan-out when:

- Several applications consume the same stream.
- Shared read throughput becomes a bottleneck.
- Consumer latency requirements are strict.
- Independent consumer throughput is operationally important.

Enhanced fan-out introduces additional configuration and cost considerations. It also does not eliminate application-level processing bottlenecks.

### Consumer scaling options

| Scaling option | Benefit | Limitation |
|---|---|---|
| Increase worker capacity | More processing resources | Can overload downstream systems |
| Optimize batch processing | Better throughput per worker | Requires application changes |
| Increase Lambda parallelization factor | More concurrent processing per shard | Ordering and downstream pressure must be considered |
| Use enhanced fan-out | Dedicated consumer read throughput | Additional configuration and cost |
| Reduce downstream latency | Improves end-to-end processing speed | May require database or service changes |
| Improve checkpointing strategy | Reduces unnecessary reprocessing | Must preserve processing correctness |

### Lambda consumer scaling

For Lambda event source mappings, review:

- Batch size.
- Maximum batching window.
- Parallelization factor.
- Function timeout.
- Reserved and account concurrency.
- Retry behavior.
- Maximum record age.
- Bisect batch on function error.

Increasing the parallelization factor can improve throughput, but it may also increase concurrent database writes and API requests.

Preserve ordering requirements and ensure downstream systems can handle the resulting load.

### KCL consumer scaling

KCL manages shard processing through leases and checkpoints stored in DynamoDB.

When scaling KCL workers, consider:

- Number of active shards.
- Number of worker processes.
- Lease distribution.
- Checkpoint latency.
- DynamoDB capacity and throttling.
- Worker restarts and lease reassignment.

Adding more workers than necessary does not guarantee higher throughput. A worker fleet must have enough shards to distribute processing effectively.

## End-to-End Capacity Management

A production event pipeline includes several capacity boundaries.

For example:

```mermaid
flowchart LR
    A[FastAPI Producers] --> B[Kinesis Data Stream]
    B --> C[Consumer Workers]
    C --> D[PostgreSQL]
    C --> E[Redis]
    C --> F[External REST APIs]
```

Each component has independent capacity limits.

A producer may generate records faster than Kinesis can accept them. Kinesis may accept records faster than consumers can process them. Consumers may process records faster than PostgreSQL can commit transactions.

Scaling only one component can move the bottleneck elsewhere.

### Identify the actual bottleneck

| Symptom | Likely bottleneck | Investigation |
|---|---|---|
| Write throttling | Stream write capacity or hot shard | Incoming bytes and shard-level distribution |
| Read throttling | Shared read capacity | Consumer count and read behavior |
| Increasing iterator age | Consumer capacity or read constraints | Processing duration and read throttling |
| High consumer processing duration | Application or downstream dependency | CPU, database, and API latency |
| PostgreSQL connection saturation | Database capacity | Connection pool and query performance |
| Lambda throttles | Lambda concurrency | Account and function concurrency |
| KCL checkpoint delays | Coordination or DynamoDB performance | Lease and checkpoint metrics |

### Scale downstream dependencies

If Kinesis throughput increases, downstream systems may receive more concurrent work.

For PostgreSQL:

- Use bounded connection pools.
- Batch writes where appropriate.
- Optimize indexes and transaction size.
- Monitor lock contention.
- Apply backpressure when database capacity is exhausted.

For Redis:

- Monitor command latency and connection usage.
- Avoid unbounded pipelines.
- Use bounded concurrency.
- Review memory and eviction behavior.

For external APIs:

- Respect rate limits.
- Apply bounded retries.
- Use circuit breakers where appropriate.
- Buffer work when the dependency is temporarily unavailable.

A robust architecture prevents downstream saturation from turning into uncontrolled consumer retries and duplicate processing.

## Autoscaling and Capacity Automation

### Why autoscaling is useful

Manual capacity changes require operators to predict traffic and react to changing demand.

Autoscaling automates capacity adjustments based on metrics and policies.

For provisioned Kinesis streams, capacity automation can use:

- CloudWatch metrics.
- Application throughput metrics.
- Scheduled scaling.
- Event-driven scaling.
- AWS Lambda or other automation components.
- AWS Application Auto Scaling where supported for the selected stream configuration and resource.

The scaling mechanism must respect Kinesis service quotas and operation constraints.

### Scaling signals

Useful scaling inputs include:

- Incoming bytes per second.
- Incoming records per second.
- Write throttling.
- Per-shard traffic distribution.
- Consumer iterator age.
- Consumer processing rate.
- Expected traffic growth.

Do not use a single metric without considering the workload.

For example, scaling based only on incoming record count can underestimate capacity requirements when record sizes increase.

### Autoscaling architecture

```mermaid
flowchart TD
    A[Kinesis Data Stream] --> B[CloudWatch Metrics]
    B --> C[Scaling Policy]
    C --> D[Capacity Decision]
    D --> E[Scaling Automation]
    E --> F[UpdateShardCount]
    F --> A
    B --> G[Post-Scaling Monitoring]
    G --> H{Capacity Healthy?}
    H -->|Yes| I[Continue Monitoring]
    H -->|No| C
```

### Scaling automation considerations

A production scaling controller should include:

- Minimum and maximum shard limits.
- Scale-up and scale-down thresholds.
- Cooldown periods.
- Rate limits on scaling operations.
- Protection against conflicting operations.
- Retry handling for transient failures.
- Audit logging.
- Post-scaling verification.

Use asymmetric scaling policies where appropriate. Scaling up quickly can protect against overload, while scaling down should generally be more conservative to avoid repeated capacity oscillations.

### Avoid scaling oscillation

Scaling oscillation occurs when capacity repeatedly increases and decreases around a threshold.

It can happen when:

- Thresholds are too close.
- Evaluation windows are too short.
- Metrics fluctuate heavily.
- Scaling actions overlap.
- The controller reacts to delayed metrics.

Prevent oscillation through:

- Separate scale-up and scale-down thresholds.
- Longer scale-down evaluation windows.
- Cooldown periods.
- Minimum capacity requirements.
- Traffic forecasting where useful.

## Monitoring Scaling and Capacity

Capacity management requires continuous monitoring.

### Important CloudWatch metrics

| Metric | Namespace | Purpose |
|---|---|---|
| `IncomingRecords` | `AWS/Kinesis` | Incoming record rate |
| `IncomingBytes` | `AWS/Kinesis` | Incoming byte throughput |
| `WriteProvisionedThroughputExceeded` | `AWS/Kinesis` | Write capacity pressure |
| `ReadProvisionedThroughputExceeded` | `AWS/Kinesis` | Read capacity pressure |
| `GetRecords.IteratorAgeMilliseconds` | `AWS/Kinesis` | Shared-throughput consumer freshness |
| `SubscribeToShardEvent.MillisBehindLatest` | `AWS/Kinesis` | Enhanced fan-out consumer lag |
| `IteratorAge` | `AWS/Lambda` | Lambda consumer lag |

Metric availability and dimensions depend on monitoring configuration and consumer type.

### Recommended capacity dashboard

A capacity dashboard should include:

**Stream utilization**
- Incoming bytes per second.
- Incoming records per second.
- Provisioned shard count.
- Capacity mode.
- Peak traffic trends.

**Shard distribution**
- Per-shard incoming bytes.
- Per-shard incoming records.
- Shard-level throttling where available.
- Partition-key distribution indicators.

**Consumer health**
- Iterator age.
- Read throughput.
- Processing duration.
- Successful processing rate.
- Checkpoint progress.

**Scaling operations**
- Current shard count.
- Recent scaling operations.
- Scaling failures.
- Capacity changes over time.

### Alarm recommendations

| Alarm | Purpose |
|---|---|
| Sustained write throttling | Detect insufficient write capacity |
| Sustained read throttling | Detect shared read capacity pressure |
| High iterator age | Detect consumer freshness degradation |
| Increasing incoming traffic | Detect rapid demand growth |
| Consumer processing failures | Detect inability to process records |
| Scaling operation failure | Detect failed capacity changes |

Use workload-specific thresholds and evaluate both service-level and application-level signals.

## Capacity Management with Boto3

Boto3 can be used to inspect stream capacity and initiate controlled scaling operations.

### Retrieve stream capacity information

```python
import boto3


kinesis = boto3.client("kinesis", region_name="ap-south-1")


def get_stream_capacity(stream_name: str) -> dict:
    response = kinesis.describe_stream_summary(
        StreamName=stream_name
    )

    summary = response["StreamDescriptionSummary"]

    return {
        "stream_name": summary["StreamName"],
        "stream_status": summary["StreamStatus"],
        "open_shard_count": summary["OpenShardCount"],
        "stream_mode": summary["StreamModeDetails"]["StreamMode"],
    }


if __name__ == "__main__":
    print(get_stream_capacity("orders-stream"))
```

### Initiate shard scaling

```python
import boto3


kinesis = boto3.client("kinesis", region_name="ap-south-1")


def scale_stream(
    stream_name: str,
    target_shard_count: int,
) -> dict:
    if target_shard_count < 1:
        raise ValueError("Shard count must be positive")

    return kinesis.update_shard_count(
        StreamName=stream_name,
        TargetShardCount=target_shard_count,
        ScalingType="UNIFORM_SCALING",
    )
```

This function initiates a scaling operation. It does not wait for the stream to finish scaling.

A production automation workflow must also:

- Verify the stream is eligible for scaling.
- Check current and target shard counts.
- Enforce scaling limits and cooldowns.
- Handle service exceptions.
- Monitor the asynchronous operation.
- Confirm the final stream state.
- Record the scaling decision and outcome.

Avoid running capacity changes directly from application request handlers. Use a dedicated operations workflow or scaling controller.

## Cost Optimization

Kinesis capacity decisions affect both infrastructure cost and downstream processing cost.

### Provisioned mode

Provisioned streams incur costs based on provisioned capacity and applicable usage charges.

Potential waste occurs when shard capacity remains significantly underutilized.

Review:

- Average and peak throughput.
- Shard utilization.
- Traffic seasonality.
- Consumer requirements.
- Unnecessary capacity reservations.

### On-demand mode

On-demand streams have a different usage-based pricing model.

Review:

- Data ingestion volume.
- Data retrieval volume.
- Capacity growth patterns.
- Consumer architecture.
- Applicable service pricing and quotas.

### Cost optimization strategies

- Select the capacity mode based on actual workload behavior.
- Avoid excessive shard counts.
- Fix hot partition keys instead of repeatedly increasing capacity.
- Optimize record size and producer batching.
- Avoid unnecessary consumer polling.
- Use enhanced fan-out only when dedicated read throughput is justified.
- Review CloudWatch enhanced monitoring costs.
- Monitor downstream compute and database costs.

Always evaluate cost alongside latency, throughput, and reliability requirements.

## High Availability and Disaster Recovery

Scaling and capacity planning must account for failures and recovery workloads.

### Recovery capacity

A consumer that falls behind may need to process records faster than the incoming rate to restore its normal position.

Let:

- \(B\) = pending workload, expressed in records.
- \(P\) = consumer processing rate in records/sec.
- \(I\) = incoming rate in records/sec.

When \(P > I\), approximate recovery time is:

\[
T = \frac{B}{P-I}
\]

For example:

- Pending backlog: 600,000 records.
- Consumer processing rate: 4,000 records/sec.
- Incoming rate: 1,000 records/sec.

\[
T = \frac{600000}{4000-1000} = 200\text{ seconds}
\]

This is a simplified estimate. Real recovery time depends on record sizes, shard distribution, retries, downstream performance, and consumer coordination.

If processing capacity is equal to or below incoming traffic, the consumer cannot reduce its backlog.

### Retention considerations

Kinesis retention determines how long records remain available for consumption.

Capacity planning should ensure that consumers can recover before records expire.

Monitor:

- Consumer iterator age.
- Retention period.
- Recovery processing rate.
- Expected outage duration.
- Replay requirements.

Increasing retention provides a larger recovery window but does not solve insufficient processing capacity.

### Disaster recovery planning

Consider:

- Cross-Region stream replication architecture.
- Producer retry and buffering behavior.
- Consumer checkpoint recovery.
- KMS key availability.
- IAM permissions in recovery Regions.
- Capacity available in the recovery environment.
- Downstream database recovery capacity.

A recovery environment should be tested under realistic traffic. A standby stream with insufficient capacity may fail when production traffic is redirected.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Planning capacity using average traffic | Peak demand can exceed shard limits | Use peak and burst traffic estimates |
| Calculating capacity using record count only | Large records consume more bandwidth | Calculate both records/sec and bytes/sec |
| Assuming aggregate capacity guarantees availability | Hot shards can throttle independently | Inspect shard-level traffic distribution |
| Increasing shards without reviewing partition keys | Hot-key traffic may remain concentrated | Improve partition-key distribution where ordering permits |
| Scaling consumers without checking downstream systems | Databases and APIs may become overloaded | Apply bounded concurrency and backpressure |
| Assuming on-demand mode eliminates throttling | Service limits and uneven distribution still matter | Continue monitoring throughput and throttling |
| Scaling down too aggressively | Traffic increases can cause immediate capacity pressure | Use conservative scale-down policies |
| Ignoring shard lifecycle changes | Custom consumers may miss or mishandle child shards | Implement correct shard discovery and checkpointing |
| Increasing Lambda parallelization without capacity analysis | Downstream concurrency can grow unexpectedly | Validate database and API limits |
| Treating retention as a scaling mechanism | Retention increases recovery time but not processing throughput | Increase actual consumer capacity |
| Ignoring recovery throughput | Backlog may never return to normal before retention expires | Plan processing capacity above incoming rate |
| Running overlapping scaling operations | Capacity changes can conflict or fail | Serialize and monitor scaling operations |

## Key Takeaways

- Calculate provisioned capacity using both records per second and bytes per second, then add workload-specific operational headroom.
- Partition-key distribution is as important as aggregate shard count; hot shards can throttle even when total stream capacity appears sufficient.
- Provisioned mode provides explicit shard control, while on-demand mode reduces routine capacity management but does not eliminate service limits.
- Scale consumers and downstream dependencies together; increasing Kinesis capacity alone does not guarantee higher end-to-end processing throughput.
- Design scaling automation with cooldowns, limits, verification, and retention-aware recovery planning.