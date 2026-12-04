# 02- Scaling and Capacity Planning

## Overview

Amazon Kinesis Data Streams scaling and capacity planning involve matching stream throughput, shard capacity, partition-key distribution, and consumer processing capacity to the workload.

A production stream must handle more than average traffic. It must accommodate peak ingestion rates, bursty producers, variable record sizes, consumer lag, downstream bottlenecks, and recovery scenarios.

Capacity planning should consider the complete data pipeline:

- Producer throughput and request patterns.
- Stream ingestion capacity.
- Shard distribution and partition-key skew.
- Consumer read throughput and processing concurrency.
- Downstream database and service capacity.
- Retention and replay requirements.
- Scaling latency and operational cost.

Kinesis Data Streams supports provisioned and on-demand capacity modes. The appropriate choice depends on workload predictability, throughput requirements, scaling behavior, and operational constraints.

## Kinesis Capacity Model

A Kinesis stream consists of one or more shards. Each shard provides ingestion and consumption capacity.

### Shard Capacity

For provisioned capacity, the commonly used per-shard throughput limits are:

| Operation | Per-shard capacity |
|---|---:|
| Write throughput | 1 MB/s or 1,000 records/s |
| Read throughput using shared throughput | 2 MB/s |
| Maximum record size | 10 MiB |

These limits are service-level capacity constraints. Actual application throughput also depends on request patterns, record sizes, partition-key distribution, consumer behavior, and applicable AWS quotas.

A stream with four provisioned shards has the following theoretical aggregate ingestion capacity:

\[
4 \times 1\text{ MB/s} = 4\text{ MB/s}
\]

\[
4 \times 1000 = 4000\text{ records/s}
\]

The aggregate limit does not mean that every partition key can use the entire stream capacity. A hot partition key can concentrate traffic on one shard.

### Capacity Dimensions

| Dimension | What it measures | Why it matters |
|---|---|---|
| Incoming bytes | Total data written per second | Determines write bandwidth requirements |
| Incoming records | Number of records written per second | Determines record-rate requirements |
| Shard count | Number of provisioned shards | Determines aggregate provisioned capacity |
| Partition-key distribution | How records map to shards | Determines effective capacity utilization |
| Consumer throughput | Data read and processed per second | Determines backlog and consumer lag |
| Record size | Average and maximum payload size | Affects throughput and request efficiency |
| Consumer concurrency | Number of active processing workers | Determines parallel processing capacity |

## Provisioned and On-Demand Capacity

Kinesis Data Streams provides two capacity modes.

### Provisioned Mode

In provisioned mode, the application specifies the number of shards.

AWS provides capacity based on the configured shard count.

Use provisioned mode when:

- Traffic is reasonably predictable.
- Capacity requirements can be estimated.
- Fine-grained shard management is required.
- Workload utilization can be monitored and optimized.
- The application has established throughput requirements.

Advantages:

- Explicit capacity planning.
- Predictable shard allocation.
- Direct control over shard scaling.
- Suitable for steady, predictable workloads.

Limitations:

- Requires capacity management.
- Under-provisioning can cause throttling.
- Over-provisioning increases cost.
- Resharding requires operational planning.
- Increasing shard count does not eliminate hot partition keys.

### On-Demand Mode

On-demand mode manages stream capacity automatically based on workload activity, within the service's scaling behavior and quotas.

Use it when:

- Traffic is variable or unpredictable.
- Workload patterns change frequently.
- Operational simplicity is important.
- Manual shard management is undesirable.

Advantages:

- Reduces manual shard-capacity management.
- Accommodates changing traffic patterns.
- Suitable for workloads with unpredictable demand.

Limitations:

- Scaling behavior is subject to service limits and scaling characteristics.
- Sudden traffic increases can still require careful planning.
- A hot partition key remains a partitioning problem.
- Cost behavior differs from provisioned capacity.
- Account and stream quotas still apply.

### Capacity Mode Comparison

| Area | Provisioned | On-demand |
|---|---|---|
| Capacity management | Application manages shard count | AWS manages capacity |
| Traffic predictability | Best suited to predictable workloads | Suitable for variable workloads |
| Manual resharding | Required when changing shard count | Generally not required for routine capacity changes |
| Cost model | Provisioned shard capacity | On-demand throughput-based pricing |
| Hot partition keys | Must be addressed through partition design | Must still be addressed through partition design |
| Operational responsibility | Higher capacity-management responsibility | Lower routine capacity-management responsibility |

Do not assume on-demand mode provides unlimited throughput or removes the need for capacity testing. Validate current service quotas, scaling behavior, and regional availability before deployment.

## Capacity Estimation

Capacity planning should begin with measured or estimated traffic characteristics.

The two primary ingestion dimensions are:

- Records per second.
- Bytes per second.

Both must be evaluated because a workload can reach either limit independently.

### Estimate Required Write Shards

For provisioned streams, calculate capacity using both record rate and byte rate.

Let:

- \(R\) = incoming records per second.
- \(S\) = average record size in bytes.
- \(W\) = per-shard record capacity.
- \(B\) = per-shard byte capacity.

Then:

\[
\text{Record-based shards} =
\left\lceil \frac{R}{W} \right\rceil
\]

\[
\text{Byte-based shards} =
\left\lceil \frac{R \times S}{B} \right\rceil
\]

The minimum theoretical shard count is:

\[
N =
\max(
\text{Record-based shards},
\text{Byte-based shards}
)
\]

Using the commonly referenced provisioned limits:

- \(W = 1000\) records/s.
- \(B = 1,048,576\) bytes/s.

Example:

Assume an application produces:

- 2,500 records/s.
- Average record size of 2 KiB.

Record-based calculation:

\[
\left\lceil \frac{2500}{1000} \right\rceil = 3
\]

Byte-based calculation:

\[
\left\lceil
\frac{2500 \times 2048}{1,048,576}
\right\rceil = 5
\]

Therefore:

\[
N = \max(3,5) = 5
\]

The theoretical minimum is five shards.

Production capacity should include headroom for traffic spikes, uneven distribution, retries, and growth. The calculation also assumes that partition keys distribute traffic sufficiently across shards.

### Add Capacity Headroom

A practical initial planning target is to avoid operating continuously at the theoretical shard limit.

For example, with a target utilization of 70%:

\[
N_{\text{planned}} =
\left\lceil
\frac{N_{\text{theoretical}}}{0.70}
\right\rceil
\]

For five theoretical shards:

\[
N_{\text{planned}} =
\left\lceil
\frac{5}{0.70}
\right\rceil = 8
\]

This is an illustrative planning target, not an AWS requirement. Choose headroom based on workload burstiness, scaling latency, and the consequences of throttling.

## Burst Traffic and Peak Capacity

Average throughput is insufficient for production capacity planning.

Consider an application with:

- Average traffic: 500 records/s.
- Peak traffic: 3,000 records/s.
- Average record size: 1 KiB.

Provisioning only for average traffic can cause throttling during peak periods.

Capacity planning should account for:

- Daily traffic patterns.
- Scheduled batch jobs.
- Product launches.
- Campaign traffic.
- Backfills and replay operations.
- Retry storms.
- Consumer recovery after outages.

### Burst Capacity Strategy

- Measure peak traffic over short intervals.
- Identify predictable traffic spikes.
- Maintain sufficient capacity before known high-volume events.
- Use on-demand mode when workload variability justifies it.
- Implement producer-side backpressure.
- Use bounded retries with exponential backoff and jitter.
- Avoid replaying large historical datasets while normal production traffic is already near capacity.

A producer should not respond to throttling by immediately retrying every failed request. This can amplify load and create a retry storm.

## Partition Distribution and Effective Capacity

Aggregate stream capacity is useful only when traffic is distributed across shards.

Kinesis hashes partition keys and maps records to shard hash ranges. Records sharing the same partition key are routed to the same shard under the current hash-range configuration.

A workload can therefore exceed one shard's capacity even when the stream has substantial unused aggregate capacity.

### Hot Shard Example

Consider a stream with four provisioned shards:

| Shard | Incoming traffic |
|---|---:|
| Shard 1 | 0.4 MB/s |
| Shard 2 | 0.3 MB/s |
| Shard 3 | 0.2 MB/s |
| Shard 4 | 1.2 MB/s |

Shard 4 exceeds the commonly referenced 1 MB/s per-shard write capacity, while the other shards remain underutilized.

Increasing the shard count alone may not solve this problem if the hot partition key continues mapping to the same hash range.

### Mitigation

- Use sufficiently high-cardinality partition keys.
- Measure partition-key frequency.
- Identify high-volume entities.
- Use composite keys when independent ordering boundaries are acceptable.
- Consider key salting for exceptionally hot entities.
- Separate unrelated high-volume workloads into different streams when appropriate.

Refer to `01- Partition Key Design Best Practices.md` for partition-key selection, hot-key prevention, and ordering trade-offs.

## Resharding and Capacity Management

Resharding changes the number of shards in a provisioned stream.

The two primary operations are:

- Split shard: divides a shard's hash-key range into two child shards.
- Merge shards: combines two adjacent shard hash-key ranges.

### When to Split

Consider splitting when:

- A shard consistently approaches write capacity.
- Incoming records or bytes exceed shard capacity.
- A workload requires additional read capacity.
- Traffic growth justifies more shard capacity.

### When to Merge

Consider merging when:

- Traffic has decreased significantly.
- Multiple adjacent shards remain underutilized.
- Capacity can be reduced without violating workload requirements.
- Cost optimization justifies reducing shard count.

### Resharding Considerations

- Resharding is not an instantaneous capacity change.
- Shard topology changes must be handled by consumers.
- Parent and child shard relationships matter during processing.
- Consumers should discover and process newly created shards correctly.
- Existing partition-key distribution should be reviewed after resharding.
- Resharding does not automatically distribute a single hot partition key across multiple shards.

### AWS CLI

List shards:

```bash
aws kinesis list-shards \
  --stream-name "$STREAM_NAME" \
  --region "$AWS_REGION"
```

Describe stream summary:

```bash
aws kinesis describe-stream-summary \
  --stream-name "$STREAM_NAME" \
  --region "$AWS_REGION"
```

Split a shard:

```bash
aws kinesis split-shard \
  --stream-name "$STREAM_NAME" \
  --shard-to-split "$SHARD_ID" \
  --new-starting-hash-key "$NEW_HASH_KEY" \
  --region "$AWS_REGION"
```

Merge adjacent shards:

```bash
aws kinesis merge-shards \
  --stream-name "$STREAM_NAME" \
  --shard-to-merge "$SHARD_ID_1" \
  --adjacent-shard-to-merge "$SHARD_ID_2" \
  --region "$AWS_REGION"
```

These commands apply to provisioned capacity management. Validate shard state and hash ranges before performing topology changes.

## Consumer Capacity Planning

Producer-side capacity is only one part of the system.

Consumers must process records fast enough to prevent backlog and increasing iterator age.

A stream can accept records successfully while consumers fall behind.

### Consumer Throughput

Let:

- \(\lambda\) = incoming records per second.
- \(\mu\) = successful processing capacity per second.

For a stable workload:

\[
\mu > \lambda
\]

If:

\[
\mu < \lambda
\]

the consumer backlog grows over time.

For a simplified constant-rate workload:

\[
\text{Backlog Growth Rate} = \lambda - \mu
\]

Example:

- Incoming rate: 2,000 records/s.
- Processing rate: 1,500 records/s.

Backlog grows by approximately:

\[
2000 - 1500 = 500
\]

records per second.

This model is simplified. Actual consumer lag also depends on shard distribution, processing concurrency, retries, record sizes, and downstream latency.

### Consumer Scaling

For a workload where each worker can process \(P\) records per second:

\[
\text{Required Workers} =
\left\lceil
\frac{\lambda}{P \times U}
\right\rceil
\]

Where:

- \(\lambda\) = incoming records per second.
- \(P\) = measured worker processing throughput.
- \(U\) = target worker utilization.

Example:

- Incoming rate: 2,000 records/s.
- Worker throughput: 250 records/s.
- Target utilization: 80%.

\[
\text{Required Workers} =
\left\lceil
\frac{2000}{250 \times 0.8}
\right\rceil = 10
\]

This is a theoretical worker estimate. Actual concurrency must also account for shard assignment, ordering requirements, consumer API limits, and downstream capacity.

### Consumer Architecture

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Shard 1]
    A --> C[Shard 2]
    A --> D[Shard 3]
    B --> E[Consumer Worker]
    C --> F[Consumer Worker]
    D --> G[Consumer Worker]
    E --> H[Database]
    F --> H
    G --> H
    H --> I[Application Metrics]
```

The diagram represents a simplified one-worker-per-shard arrangement. Production consumers may use more sophisticated scheduling and processing architectures.

### Consumer Scaling Considerations

- Scale based on actual processing throughput and lag.
- Consider shard count when determining consumer parallelism.
- Preserve per-shard ordering where required.
- Avoid uncontrolled concurrency against PostgreSQL or external APIs.
- Use bounded worker pools.
- Monitor iterator age and processing latency.
- Ensure consumer checkpoints advance only after successful processing.
- Handle duplicate processing during retries and recovery.

## Shared Throughput and Enhanced Fan-Out

Kinesis supports different consumer read models.

### Shared Throughput

With shared-throughput consumption, consumers share the shard's read capacity.

This is suitable when:

- The stream has a small number of consumers.
- Consumers have moderate read requirements.
- Additional dedicated read throughput is unnecessary.

Limitations:

- Multiple consumers compete for available shard read throughput.
- One consumer's read activity can affect others.
- Consumer scaling must account for shared capacity.

### Enhanced Fan-Out

Enhanced fan-out provides registered consumers with dedicated read throughput per shard.

Use it when:

- Multiple independent applications consume the same stream.
- Consumers require predictable read throughput.
- Shared read capacity becomes a bottleneck.
- Low-latency streaming is important.

Limitations:

- Requires registered consumers.
- Introduces additional configuration and cost.
- Does not remove downstream processing bottlenecks.

| Consideration | Shared throughput | Enhanced fan-out |
|---|---|---|
| Read capacity | Shared across consumers | Dedicated per registered consumer |
| Consumer isolation | Limited | Better isolation |
| Configuration | Simpler | Requires registered consumers |
| Cost | Generally lower | Additional cost |
| Use case | Small or moderate consumer groups | Multiple high-throughput consumers |

## Producer Throughput Optimization

Producer implementation affects ingestion efficiency and request volume.

### PutRecord

`PutRecord` publishes one record per API request.

It is appropriate when:

- Individual record latency is important.
- Traffic volume is moderate.
- Simple producer behavior is sufficient.

However, sending every record individually can increase API request overhead.

### PutRecords

`PutRecords` publishes multiple records in one API request.

It supports up to 500 records per request, subject to the API's aggregate payload limits.

Advantages:

- Reduces request overhead.
- Improves producer efficiency.
- Supports higher-volume ingestion patterns.

Important behavior:

- Individual records can fail even when the API request succeeds.
- The response contains per-record results.
- Failed entries must be retried.
- Retry logic must avoid creating uncontrolled duplicate effects.

Example:

```python
import logging
import random
import time

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

client = boto3.client(
    "kinesis",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
    ),
)


def put_records_with_retries(
    stream_name: str,
    records: list[dict],
    max_attempts: int = 5,
) -> None:
    pending = records

    for attempt in range(max_attempts):
        if not pending:
            return

        response = client.put_records(
            StreamName=stream_name,
            Records=pending,
        )

        failed_records = []

        for record, result in zip(
            pending,
            response["Records"],
            strict=True,
        ):
            if "ErrorCode" in result:
                failed_records.append(record)

        if not failed_records:
            return

        pending = failed_records

        if attempt < max_attempts - 1:
            delay = min(2 ** attempt, 16)
            time.sleep(random.uniform(0, delay))

    logger.error(
        "Kinesis batch publishing exhausted retries",
        extra={
            "stream_name": stream_name,
            "failed_records": len(pending),
        },
    )

    raise RuntimeError(
        f"Failed to publish {len(pending)} Kinesis records"
    )
```

Production considerations:

- Validate records before batching.
- Keep batches within API limits.
- Inspect individual record failures.
- Use bounded retries with jitter.
- Preserve partition keys during retries.
- Make downstream processing idempotent.
- Avoid logging sensitive record payloads.
- Monitor failed record counts and publishing latency.

A network failure can create an ambiguous outcome: the producer may not know whether Kinesis accepted a request. Application-level event identifiers and consumer deduplication remain important.

## Consumer Throughput Optimization

Consumer throughput depends on read API choice, record processing efficiency, and downstream service performance.

### GetRecords

`GetRecords` retrieves records from a shard iterator.

Important considerations:

- The API can return up to 10 MiB per call.
- A single call can return up to 10,000 records.
- Shared-throughput read limits apply per shard.
- Consumers must respect API throttling.
- The application must manage iterator progression.

### SubscribeToShard

Enhanced fan-out consumers use `SubscribeToShard` to receive records through a subscription-based model.

It is useful when:

- Dedicated read throughput is required.
- Consumers need low-latency delivery.
- Multiple independent consumers read the same stream.

### Processing Optimization

- Process records efficiently without unnecessary serialization.
- Use bounded concurrency.
- Batch database writes when business semantics allow.
- Avoid one database transaction per small record when batching is safe.
- Use connection pooling.
- Apply backpressure when downstream services slow down.
- Separate CPU-intensive processing from I/O-bound operations.
- Avoid unbounded in-memory queues.
- Track processing latency and consumer lag.

## Downstream Capacity Planning

The stream may have sufficient capacity while the database or external service becomes the bottleneck.

For example, a consumer may read 3,000 records/s but PostgreSQL may safely sustain only 1,000 business updates/s for that workload.

Increasing consumer concurrency in this situation can make the system less reliable.

### Downstream Constraints

| Dependency | Capacity concern | Mitigation |
|---|---|---|
| PostgreSQL | Connection exhaustion and write contention | Connection pooling, batching, transaction optimization |
| Redis | Command throughput and memory pressure | Bounded operations and capacity monitoring |
| REST APIs | Rate limits and latency | Request throttling, retries, and circuit breakers |
| gRPC services | Concurrent request pressure | Bounded concurrency and deadlines |
| S3 | Request patterns and object-processing latency | Batch orchestration and controlled concurrency |

### Backpressure

Backpressure prevents consumers from overwhelming downstream systems.

A production consumer should:

- Limit concurrent processing tasks.
- Bound in-memory queues.
- Respect downstream API rate limits.
- Apply timeouts to external calls.
- Retry transient failures with bounded backoff.
- Stop increasing concurrency when downstream saturation is detected.
- Monitor database connection utilization and error rates.

```mermaid
flowchart TD
    A[Kinesis Consumer] --> B[Bounded Worker Pool]
    B --> C{Downstream Capacity Available?}
    C -->|Yes| D[Process Record]
    C -->|No| E[Apply Backpressure]
    E --> F[Pause or Reduce Processing]
    F --> C
    D --> G[Commit Business Result]
```

## Monitoring and Capacity Alerts

Capacity planning must be supported by continuous monitoring.

### Key CloudWatch Metrics

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Measures incoming data volume |
| `IncomingRecords` | Measures incoming record volume |
| `PutRecords.Success` | Tracks successful records published through `PutRecords` |
| `WriteProvisionedThroughputExceeded` | Detects provisioned write throughput throttling |
| `ReadProvisionedThroughputExceeded` | Detects provisioned read throughput throttling |
| `GetRecords.IteratorAgeMilliseconds` | Measures consumer processing lag |
| `GetRecords.Records` | Tracks records returned by `GetRecords` |
| `GetRecords.Bytes` | Tracks bytes returned by `GetRecords` |
| `ReadBytes` | Measures read data volume |
| `ReadRecords` | Measures read record volume |

Metric availability and dimensions depend on the API and monitoring configuration. Review the actual CloudWatch metric series before creating alarms.

### Monitoring Checklist

- [ ] Monitor incoming records and bytes.
- [ ] Monitor write throttling.
- [ ] Monitor read throttling.
- [ ] Monitor iterator age.
- [ ] Monitor per-shard throughput.
- [ ] Monitor producer publishing failures.
- [ ] Monitor consumer processing failures.
- [ ] Monitor downstream database and API latency.
- [ ] Track consumer worker utilization.
- [ ] Compare actual throughput against capacity assumptions.

### Recommended Alarm Categories

| Alarm | Condition | Response |
|---|---|---|
| Write throttling | Provisioned write capacity exceeded | Inspect shard utilization and partition-key distribution |
| Read throttling | Consumer read capacity exceeded | Review read model and consumer count |
| High iterator age | Consumer lag exceeds workload SLA | Inspect processing throughput and downstream latency |
| High incoming bytes | Traffic approaches planned capacity | Evaluate scaling requirements |
| Producer failures | Publishing failures increase | Inspect retries, API errors, and network conditions |
| Consumer failures | Processing failures increase | Inspect application logs and dependencies |

Do not use stream-level aggregate metrics alone to diagnose a hot shard. Investigate shard-level metrics and application partition-key distribution.

## Scaling Strategies by Workload

Different workloads require different capacity-management approaches.

| Workload | Recommended approach |
|---|---|
| Predictable event ingestion | Provisioned capacity with measured headroom |
| Variable traffic | Evaluate on-demand capacity |
| Large scheduled imports | Controlled batching and preplanned capacity |
| IoT telemetry | High-cardinality device keys and shard-level monitoring |
| Multiple independent consumers | Evaluate enhanced fan-out |
| High-volume entity events | Review hot-key distribution and ordering requirements |
| Historical replay | Isolated replay capacity or controlled ingestion rate |
| Latency-sensitive processing | Monitor iterator age and downstream processing latency |

### Historical Replay

Replaying historical data can create a large temporary increase in ingestion or consumer load.

Checklist:

- Estimate replay volume.
- Calculate expected ingestion rate.
- Avoid competing with normal production traffic.
- Use controlled replay rates.
- Monitor write throttling and consumer lag.
- Ensure downstream systems can handle replay traffic.
- Implement idempotency.
- Define how replay completion is verified.

For large replay workloads, consider a separate stream or an isolated processing pipeline when operational isolation is important.

## Infrastructure as Code

Provisioned stream capacity should be managed through infrastructure as code to make capacity changes reviewable and repeatable.

Example Terraform configuration:

```hcl
resource "aws_kinesis_stream" "application_events" {
  name             = "application-events"
  shard_count      = 8
  retention_period = 48

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Service     = "application-events"
    ManagedBy   = "terraform"
  }
}
```

For on-demand capacity:

```hcl
resource "aws_kinesis_stream" "application_events" {
  name             = "application-events"
  retention_period = 48

  stream_mode_details {
    stream_mode = "ON_DEMAND"
  }

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Service     = "application-events"
    ManagedBy   = "terraform"
  }
}
```

Production considerations:

- Do not configure `shard_count` as an active capacity setting for on-demand mode.
- Review current Terraform provider support and AWS service constraints.
- Protect critical streams from accidental deletion.
- Review retention changes carefully.
- Use separate configurations for development, staging, and production.
- Validate infrastructure plans in CI/CD.
- Monitor capacity after deployment.
- Coordinate resharding with consumer lifecycle behavior.

## Cost Optimization

Kinesis costs depend on capacity mode, ingestion and retrieval volume, retention, enhanced fan-out, monitoring, and related infrastructure.

### Cost Optimization Checklist

- [ ] Choose capacity mode based on measured workload behavior.
- [ ] Avoid unnecessary provisioned shards.
- [ ] Avoid operating continuously near shard limits.
- [ ] Use `PutRecords` when batching is appropriate.
- [ ] Review enhanced fan-out requirements and costs.
- [ ] Review retention requirements.
- [ ] Optimize consumer processing efficiency.
- [ ] Avoid unnecessary historical replay.
- [ ] Monitor CloudWatch metric and alarm costs.
- [ ] Review regional pricing and quotas using AWS pricing resources.

Do not reduce capacity below the level required for reliable ingestion. Throttling, retries, and growing consumer lag can create operational costs that exceed the savings from aggressive capacity reduction.

## Common Scaling and Capacity Mistakes

| Mistake | Consequence | Recommended approach |
|---|---|---|
| Planning only for average traffic | Peak traffic causes throttling | Plan using peak and burst traffic |
| Ignoring record size | Byte throughput becomes the bottleneck | Calculate both record and byte capacity |
| Increasing shard count without checking key distribution | Hot shards remain hot | Analyze partition-key skew |
| Scaling consumers without downstream limits | Database and API saturation | Apply bounded concurrency and backpressure |
| Ignoring iterator age | Consumers silently fall behind | Alert on consumer lag |
| Retrying every failure immediately | Retry storms and additional throttling | Use bounded exponential backoff with jitter |
| Assuming on-demand is unlimited | Workload can still encounter quotas or scaling constraints | Validate service limits and traffic behavior |
| Treating shard count as consumer count | Consumer parallelism may be incorrectly configured | Consider shard assignment and read model |
| Ignoring resharding lifecycle | Consumers can miss or mishandle shard transitions | Handle parent-child shard relationships |
| Replaying historical data without isolation | Production traffic and dependencies become overloaded | Control replay rate and isolate workloads |

## Production Capacity Planning Checklist

Before deploying or scaling a production stream, validate the following.

### Ingestion

- [ ] Average and peak record rates are measured.
- [ ] Average and maximum record sizes are known.
- [ ] Byte and record throughput calculations are documented.
- [ ] Partition-key distribution has been evaluated.
- [ ] Hot-key risks have been tested.
- [ ] Producer retry and batching behavior is defined.

### Stream Capacity

- [ ] Provisioned or on-demand mode is selected deliberately.
- [ ] Capacity headroom is documented.
- [ ] Applicable service quotas have been reviewed.
- [ ] Resharding procedures are documented where applicable.
- [ ] Retention meets replay requirements.
- [ ] Encryption and IAM permissions are configured.

### Consumer Capacity

- [ ] Consumer processing throughput is measured.
- [ ] Consumer lag is monitored.
- [ ] Concurrency limits are defined.
- [ ] Read throughput requirements are understood.
- [ ] Shared throughput or enhanced fan-out is selected appropriately.
- [ ] Downstream capacity has been validated.
- [ ] Duplicate processing and checkpoint behavior are handled.

### Operations

- [ ] CloudWatch alarms are configured.
- [ ] Per-shard throughput can be investigated.
- [ ] Throttling response procedures are documented.
- [ ] Replay procedures are tested.
- [ ] Capacity assumptions are reviewed after traffic changes.
- [ ] Cost estimates are validated against actual AWS pricing.

## Key Takeaways

- Calculate Kinesis capacity using both records per second and bytes per second; the more restrictive dimension determines the shard requirement.
- Plan for peak traffic, workload bursts, partition-key skew, and operational headroom rather than average throughput alone.
- Resharding increases aggregate provisioned capacity but does not automatically resolve hot partition keys.
- Scale consumers according to processing throughput and iterator age while protecting downstream dependencies through bounded concurrency and backpressure.
- Monitor ingestion, throttling, per-shard utilization, consumer lag, and cost continuously to validate capacity assumptions.