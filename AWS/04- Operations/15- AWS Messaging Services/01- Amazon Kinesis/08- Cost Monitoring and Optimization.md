# 08- Cost Monitoring and Optimization

## Overview

Amazon Kinesis Data Streams cost management involves controlling stream capacity, data ingestion, retrieval, enhanced monitoring, and downstream processing expenses while maintaining required throughput, availability, and event-processing latency.

Kinesis costs are influenced by more than the number of records written. The capacity mode, data volume, consumer architecture, retention configuration, and observability setup all affect the total cost.

A production cost-management strategy should evaluate:

- Provisioned versus on-demand capacity.
- Incoming data volume and record sizes.
- Data retrieval patterns.
- Consumer count and enhanced fan-out usage.
- Extended data retention.
- Enhanced shard-level monitoring.
- CloudWatch metrics, dashboards, and alarms.
- Producer retries and inefficient API usage.
- Downstream Lambda, compute, database, and storage costs.

The objective is not simply to minimize Kinesis charges. It is to optimize the total cost of delivering and processing events at the required service level.

## Kinesis Cost Components

Kinesis Data Streams pricing depends on the selected capacity mode and the associated service features.

The main cost areas include:

| Cost component | Description | Optimization focus |
|---|---|---|
| Stream capacity | Provisioned shard capacity or on-demand usage | Match capacity to workload |
| Data ingestion | Incoming records and data volume | Optimize payload size and batching |
| Data retrieval | Consumer read activity and retrieval mode | Avoid unnecessary reads |
| Enhanced fan-out | Dedicated consumer read throughput | Enable only when justified |
| Extended retention | Retaining records beyond the default retention period | Align retention with recovery requirements |
| Enhanced monitoring | Additional shard-level CloudWatch metrics | Enable selectively |
| CloudWatch | Custom metrics, alarms, dashboards, and API usage | Control metric volume |
| Downstream services | Lambda, databases, compute, and storage | Optimize end-to-end processing |

Exact pricing varies by AWS Region, capacity mode, and selected features. Use the AWS Pricing Calculator and the current Kinesis pricing page for financial estimates.

## Provisioned Capacity Costs

Provisioned mode allows teams to control stream capacity through shard count.

Each shard provides a defined amount of write and shared-read throughput.

Commonly documented provisioned shard limits are:

| Operation | Per-shard throughput |
|---|---:|
| Write throughput | Up to 1 MiB/sec |
| Write records | Up to 1,000 records/sec |
| Shared-throughput reads | Up to 2 MiB/sec |

These are capacity limits, not recommended utilization targets.

Provisioned capacity is useful when traffic is relatively predictable and the engineering team can estimate the required shard count.

### Cost behavior

Provisioned capacity costs are primarily influenced by the shard-hours consumed and applicable usage charges.

A stream with unnecessarily high shard count can incur avoidable costs even when traffic is low.

For example, a stream provisioned with 20 shards but consistently using only 2 shards' worth of capacity may be overprovisioned.

Monitor:

- Current shard count.
- Average incoming bytes per second.
- Peak incoming bytes per second.
- Incoming records per second.
- Write throttling.
- Per-shard traffic distribution.
- Consumer read utilization.

### Create a provisioned stream

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --shard-count 5 \
  --region ap-south-1
```

Inspect stream capacity:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

### Reduce provisioned capacity

When workload demand decreases, reduce shard count through a controlled scaling operation.

```bash
aws kinesis update-shard-count \
  --stream-name orders-stream \
  --target-shard-count 3 \
  --scaling-type UNIFORM_SCALING \
  --region ap-south-1
```

Before reducing capacity:

- Verify peak traffic.
- Check shard-level utilization.
- Confirm partition-key distribution.
- Evaluate consumer recovery requirements.
- Validate service scaling constraints.
- Monitor throttling after the operation.

Reducing shard count without examining traffic distribution can create hot shards and production throttling.

## On-Demand Capacity Costs

On-demand mode reduces manual shard-capacity management by allowing Kinesis to adjust stream capacity based on traffic demand.

It is useful when traffic is variable or difficult to forecast.

### Cost behavior

On-demand pricing is based on applicable data ingestion and retrieval usage, rather than maintaining a manually selected provisioned shard count.

The exact pricing model and applicable limits should be checked for the target Region.

On-demand mode can reduce operational overhead, but it does not automatically guarantee the lowest cost.

A workload with consistently high and predictable traffic may be more economical in provisioned mode, depending on its usage profile and regional pricing.

### Create an on-demand stream

```bash
aws kinesis create-stream \
  --stream-name orders-events \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Inspect the capacity mode:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-events \
  --region ap-south-1
```

### Switch to on-demand mode

```bash
aws kinesis update-stream-mode \
  --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Capacity-mode transitions have service constraints. Plan transitions carefully and verify the resulting stream status.

### Provisioned versus on-demand cost considerations

| Factor | Provisioned | On-demand |
|---|---|---|
| Capacity management | Explicit shard count | Service-managed capacity |
| Cost basis | Provisioned capacity and applicable usage | Usage-based pricing |
| Traffic predictability | Works well with stable workloads | Useful for variable workloads |
| Underutilization | Can increase cost | Less manual capacity reservation |
| Operational effort | Requires capacity planning | Reduces routine shard management |
| Cost optimization | Requires utilization analysis | Requires usage and pricing analysis |

Do not select a capacity mode based only on traffic variability. Compare actual workload usage, consumer behavior, regional pricing, and operational requirements.

## Data Ingestion Cost Optimization

### Producer batching

Kinesis supports both single-record and batch write operations.

- `PutRecord` writes one record.
- `PutRecords` submits multiple records in one API request.

Batching can reduce API request overhead and improve producer efficiency.

Example:

```python
import boto3


kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_records(stream_name: str, records: list[dict]) -> int:
    if not records:
        return 0

    response = kinesis.put_records(
        StreamName=stream_name,
        Records=records,
    )

    failed_count = response["FailedRecordCount"]

    return failed_count
```

This example submits one batch and returns the number of failed records. A production implementation must inspect individual results, retry failed records with bounded backoff, and preserve the association between input records and responses.

Batching improves request efficiency but does not eliminate the underlying data-ingestion charges.

### Optimize record size

Smaller payloads reduce data volume and can improve throughput efficiency.

Review:

- Redundant JSON fields.
- Repeated metadata.
- Unnecessary nested structures.
- Large embedded documents.
- Repeated serialization overhead.
- Compression opportunities.

For example, instead of sending an entire customer object for every event, send only the information required by downstream consumers.

```json
{
  "event_id": "evt-10001",
  "customer_id": "cust-501",
  "event_type": "order_created",
  "order_id": "ord-9001",
  "created_at": "2026-11-26T10:15:00Z"
}
```

Avoid removing fields that downstream consumers require for independent processing, auditing, or schema evolution.

### Compression considerations

Compression can reduce payload size, but it introduces CPU overhead and additional processing complexity.

Evaluate:

- Compression ratio.
- Producer CPU utilization.
- Consumer decompression cost.
- Batch size.
- Maximum record size.
- Compatibility between producers and consumers.

Compression is particularly useful when records contain repetitive JSON structures.

Do not compress individual small records automatically. The metadata overhead and CPU cost may outweigh the bandwidth savings.

### Avoid unnecessary retries

Retries can increase API request volume and create additional pressure during capacity problems.

Use:

- Exponential backoff.
- Random jitter.
- Bounded retry attempts.
- Retry budgets.
- Durable recovery for records that cannot be delivered.
- Per-record retry handling for `PutRecords`.

A retry policy should distinguish transient throttling from permanent validation or authorization failures.

## Data Retrieval Cost Optimization

Consumers retrieve records using Kinesis read APIs.

The retrieval architecture affects both Kinesis cost and downstream infrastructure cost.

### Shared-throughput consumption

Consumers using `GetRecords` share the available read throughput of each shard.

This approach is suitable when a small number of consumers can efficiently share the available capacity.

Optimization opportunities include:

- Efficient batch retrieval.
- Avoiding unnecessarily frequent polling.
- Processing records in batches.
- Avoiding redundant consumers.
- Monitoring consumer lag.
- Reducing unnecessary replay operations.

### Enhanced fan-out

Enhanced fan-out provides dedicated read throughput for registered consumers.

It is useful when multiple independent consumers require predictable read capacity.

However, enhanced fan-out has additional pricing implications.

Use it when its performance and isolation benefits justify the additional cost.

| Consideration | Shared throughput | Enhanced fan-out |
|---|---|---|
| Read capacity | Shared among consumers | Dedicated per registered consumer |
| Consumer isolation | Limited by shared capacity | Better read-throughput isolation |
| Configuration | Simpler | Requires registered consumers |
| Cost | Depends on applicable retrieval pricing | Includes enhanced fan-out charges |
| Suitable workload | Fewer consumers | Multiple independent consumers |

Do not enable enhanced fan-out for every consumer by default. Measure shared-read contention and consumer latency first.

### Avoid unnecessary polling

Consumers that repeatedly poll without useful records can waste compute resources and generate unnecessary API activity.

Use appropriate polling intervals and batch sizes.

For long-running consumer applications, evaluate the Kinesis Client Library or enhanced fan-out where their operational characteristics justify the additional complexity.

Monitor:

- Empty read frequency.
- Records retrieved per request.
- Bytes retrieved per request.
- Consumer processing rate.
- Iterator age.
- Consumer API request volume.

The objective is to maximize useful processing per retrieval operation without violating latency requirements.

## Retention Cost Optimization

Kinesis retains records for a configurable period.

The default retention period is 24 hours. Extended retention can be configured up to the service's supported maximum, currently up to 365 days.

Longer retention increases the amount of stored data and can increase cost.

### When extended retention is justified

Extended retention is useful when:

- Consumers may remain unavailable for extended periods.
- Replay requirements are important.
- Recovery procedures require historical records.
- Regulatory or operational requirements justify longer availability.
- Downstream processing may need to be rebuilt.

However, retention should not be used as a substitute for reliable consumer processing.

### Increase retention

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 168 \
  --region ap-south-1
```

This example increases retention to seven days.

### Decrease retention

```bash
aws kinesis decrease-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 48 \
  --region ap-south-1
```

Before reducing retention, confirm that consumers can recover within the new retention window and that replay requirements remain satisfied.

### Retention planning

| Workload | Retention consideration |
|---|---|
| Real-time order processing | Usually driven by recovery objectives |
| Analytics pipelines | May require longer replay windows |
| Financial event processing | Depends on audit and recovery architecture |
| IoT telemetry | Depends on outage tolerance and replay requirements |
| High-volume operational events | Longer retention can significantly increase storage cost |

Kinesis retention is not a replacement for a long-term archival system. If historical data must be preserved for months or years, consider delivering records to Amazon S3.

## Enhanced Monitoring Costs

Kinesis supports enhanced shard-level monitoring through CloudWatch.

Basic monitoring provides aggregate visibility, while enhanced monitoring exposes additional shard-level metrics.

Enhanced monitoring is useful for diagnosing:

- Hot shards.
- Uneven partition-key distribution.
- Per-shard throughput pressure.
- Consumer behavior across individual shards.

However, additional CloudWatch metrics can increase monitoring costs.

### Monitoring strategy

Start with aggregate stream metrics:

- `IncomingRecords`
- `IncomingBytes`
- `WriteProvisionedThroughputExceeded`
- `ReadProvisionedThroughputExceeded`

Enable enhanced shard-level monitoring when aggregate metrics cannot identify the source of capacity problems.

Review the enabled metrics periodically and disable monitoring configurations that no longer provide operational value.

Do not confuse enhanced shard-level monitoring with enhanced fan-out. They solve different problems:

| Feature | Purpose |
|---|---|
| Enhanced shard-level monitoring | Provides additional CloudWatch visibility |
| Enhanced fan-out | Provides dedicated consumer read throughput |

## CloudWatch Cost Monitoring

CloudWatch costs can increase as monitoring becomes more detailed.

Common cost contributors include:

- Custom metrics.
- Enhanced Kinesis metrics.
- Dashboards.
- Alarms.
- Metric API requests.
- CloudWatch Logs ingestion and retention.
- High-frequency application telemetry.

### Avoid high-cardinality metrics

A metric dimension creates a distinct metric identity.

Avoid dimensions such as:

- Unique event IDs.
- Request IDs.
- Customer IDs with very high cardinality.
- Random UUIDs.
- Individual record identifiers.

These dimensions can create large numbers of custom metrics and increase cost.

Prefer stable dimensions:

- Stream name.
- Environment.
- Consumer group.
- Service name.
- Region.

For per-customer diagnostics, use structured logs or tracing rather than creating a separate CloudWatch metric for every customer.

### Batch custom metric publishing

Avoid making one CloudWatch API request per processed record.

Instead, aggregate measurements and publish them in batches.

Example:

```python
from datetime import datetime, timezone

import boto3


cloudwatch = boto3.client("cloudwatch", region_name="ap-south-1")


def publish_consumer_metrics(
    stream_name: str,
    processed_records: int,
    failed_records: int,
) -> None:
    timestamp = datetime.now(timezone.utc)

    cloudwatch.put_metric_data(
        Namespace="Application/KinesisConsumer",
        MetricData=[
            {
                "MetricName": "RecordsProcessed",
                "Dimensions": [
                    {
                        "Name": "StreamName",
                        "Value": stream_name,
                    }
                ],
                "Timestamp": timestamp,
                "Value": processed_records,
                "Unit": "Count",
            },
            {
                "MetricName": "RecordsFailed",
                "Dimensions": [
                    {
                        "Name": "StreamName",
                        "Value": stream_name,
                    }
                ],
                "Timestamp": timestamp,
                "Value": failed_records,
                "Unit": "Count",
            },
        ],
    )
```

This example publishes aggregated counts. Production implementations should handle API failures, respect metric publication limits, and avoid blocking critical record-processing paths.

For high-volume workloads, consider CloudWatch Embedded Metric Format or an established observability pipeline.

## Cost Monitoring with AWS Cost Explorer

AWS Cost Explorer helps identify spending trends and service-level cost changes.

Use it to review:

- Kinesis Data Streams charges.
- CloudWatch charges.
- Lambda processing costs.
- S3 archival costs.
- Related data transfer charges.
- Other downstream infrastructure expenses.

### Query costs using AWS CLI

The following command retrieves service costs for a monthly period:

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-10-01,End=2026-11-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --region us-east-1
```

Cost Explorer API requests are generally made through the billing endpoint and require appropriate permissions. The example uses the commonly used `us-east-1` endpoint.

### Filter for Kinesis costs

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-10-01,End=2026-11-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --filter '{
    "Dimensions": {
      "Key": "SERVICE",
      "Values": [
        "Amazon Kinesis"
      ]
    }
  }' \
  --region us-east-1
```

The exact service label should be verified against the account's Cost Explorer data.

### Cost allocation tags

Use consistent tags on streams and related infrastructure.

Recommended tags:

| Tag | Example |
|---|---|
| `Environment` | `production` |
| `Application` | `order-processing` |
| `Team` | `platform` |
| `CostCenter` | `engineering-001` |
| `Owner` | `backend-platform` |

Activate the required cost allocation tags in the AWS Billing console.

Tags help attribute costs to applications and teams, but they do not automatically guarantee that every associated charge can be allocated at the same resource granularity.

## Cost Allocation and FinOps

Cost optimization should be part of the service ownership model.

A useful approach is to measure cost against business or engineering output.

Examples:

- Cost per million records processed.
- Cost per gigabyte ingested.
- Cost per successfully processed event.
- Cost per active consumer.
- Cost per application environment.

These metrics help distinguish between increased cost caused by business growth and increased cost caused by inefficiency.

### Example cost efficiency metrics

Let:

- \(C\) = total Kinesis-related cost.
- \(N\) = successfully processed records.
- \(V\) = total data volume processed in GiB.

Then:

\[
\text{Cost per Million Records} =
\frac{C}{N} \times 1{,}000{,}000
\]

\[
\text{Cost per GiB} =
\frac{C}{V}
\]

These are internal cost-efficiency indicators, not AWS pricing units.

Include relevant downstream costs when calculating end-to-end processing efficiency.

### Example FinOps dashboard

| Indicator | Purpose |
|---|---|
| Monthly Kinesis cost | Track total stream spending |
| Cost per million records | Track processing efficiency |
| Cost per GiB ingested | Track ingestion efficiency |
| Shard utilization | Identify overprovisioning |
| Consumer retrieval cost | Identify inefficient read patterns |
| CloudWatch monitoring cost | Identify excessive observability spending |
| Downstream processing cost | Understand total pipeline expense |

## Downstream Cost Optimization

Kinesis is often only one component in an event-processing architecture.

A typical pipeline may include:

```mermaid
flowchart LR
    A[FastAPI Producers] --> B[Kinesis Data Streams]
    B --> C[Lambda or Consumer Workers]
    C --> D[PostgreSQL]
    C --> E[Redis]
    C --> F[Amazon S3]
    D --> G[Analytics and APIs]
    F --> G
```

Increasing Kinesis throughput may increase Lambda invocations, database writes, S3 requests, and data transfer.

Evaluate the total pipeline cost rather than optimizing only the stream.

### Lambda cost considerations

Review:

- Invocation count.
- Execution duration.
- Memory configuration.
- Provisioned concurrency, if used.
- Retry behavior.
- Batch size.
- Parallelization factor.

Larger batches can reduce invocation overhead, but they may increase execution duration and failure-recovery complexity.

### Database cost considerations

For PostgreSQL:

- Batch inserts where appropriate.
- Optimize indexes.
- Avoid unnecessary transactions.
- Use bounded connection pools.
- Monitor storage and I/O utilization.
- Prevent consumer concurrency from overwhelming the database.

For managed databases, evaluate instance sizing and storage costs alongside processing throughput.

### S3 archival

For long-term event retention, consider exporting Kinesis records to S3.

S3 can be more suitable for historical storage and analytics workloads than retaining all records in Kinesis for extended periods.

Evaluate:

- S3 storage class.
- Lifecycle transitions.
- Compression.
- File format.
- Object size.
- Retrieval frequency.
- Query requirements.

Amazon Data Firehose can simplify delivery to supported destinations, while custom consumers can provide more control over transformation and delivery behavior.

## Cost Optimization Strategies

### Producer optimization

- Use `PutRecords` batching.
- Reduce unnecessary payload fields.
- Evaluate compression for large repetitive records.
- Avoid excessive retries.
- Reuse SDK clients.
- Monitor producer failure rates.
- Buffer traffic when immediate delivery is not required.

### Stream optimization

- Select the appropriate capacity mode.
- Review shard utilization.
- Avoid unnecessary shard capacity.
- Fix hot partition keys.
- Use retention periods based on recovery requirements.
- Review enhanced monitoring configuration.

### Consumer optimization

- Avoid redundant consumers.
- Use efficient batch processing.
- Avoid excessive polling.
- Evaluate enhanced fan-out based on actual contention.
- Tune Lambda batch size and parallelization.
- Optimize downstream database operations.

### Observability optimization

- Avoid high-cardinality metrics.
- Batch custom metric publishing.
- Review unused dashboards and alarms.
- Set appropriate CloudWatch Logs retention.
- Enable enhanced monitoring selectively.
- Monitor CloudWatch costs as part of application cost reviews.

## Cost Optimization Workflow

A repeatable optimization process helps prevent cost changes from compromising reliability.

```mermaid
flowchart TD
    A[Collect Cost and Usage Data] --> B[Identify Expensive Components]
    B --> C[Analyze Throughput and Utilization]
    C --> D[Identify Inefficiencies]
    D --> E[Design Optimization]
    E --> F[Estimate Cost and Reliability Impact]
    F --> G[Deploy Controlled Change]
    G --> H[Monitor Performance and Cost]
    H --> I{Objectives Met?}
    I -->|Yes| J[Document and Retain Change]
    I -->|No| D
```

Recommended workflow:

1. Collect at least one representative billing and usage period.
2. Identify the highest-cost stream and downstream components.
3. Compare spending with traffic and processing volume.
4. Investigate overprovisioning, retries, redundant consumers, and monitoring overhead.
5. Estimate the cost and reliability impact of proposed changes.
6. Deploy changes through infrastructure as code.
7. Monitor throttling, lag, latency, and error rates.
8. Compare actual cost after the change.
9. Document the resulting configuration and operational trade-offs.

Never evaluate cost savings without checking whether throughput, recovery time, and service-level objectives remain acceptable.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Choosing capacity mode without workload analysis | The selected mode may be unnecessarily expensive | Compare actual usage with regional pricing |
| Overprovisioning shards | Idle capacity increases cost | Review utilization and scale safely |
| Underprovisioning to reduce cost | Throttling and consumer lag can affect business processing | Maintain sufficient operational headroom |
| Keeping extended retention without a recovery requirement | Increases storage-related charges | Define retention from recovery and replay objectives |
| Enabling enhanced fan-out for every consumer | Adds cost without necessarily improving performance | Measure shared-read contention first |
| Publishing one metric per event | Creates unnecessary API activity and metric volume | Aggregate metrics and batch publishing |
| Using high-cardinality dimensions | Can create large numbers of custom metrics | Use stable resource-level dimensions |
| Ignoring Lambda and database costs | Stream savings may be offset by downstream expenses | Measure total pipeline cost |
| Retrying failed writes indefinitely | Increases request pressure and operational cost | Use bounded retries and durable recovery |
| Treating compression as automatically beneficial | CPU overhead may outweigh data-volume savings | Benchmark compression and decompression costs |
| Reducing retention without checking replay needs | Records may expire before recovery completes | Validate recovery and retention objectives |
| Using cost alone to drive scaling decisions | Can compromise reliability and latency | Optimize against service-level objectives |

## Key Takeaways

- Kinesis cost depends on capacity mode, ingestion, retrieval, retention, enhanced fan-out, monitoring, and downstream processing.
- Provisioned capacity can be economical for predictable workloads, while on-demand mode reduces manual capacity management for variable workloads.
- Optimize producer batching, payload size, consumer retrieval, and partition-key distribution without compromising reliability or ordering.
- Treat CloudWatch metrics, extended retention, and enhanced fan-out as deliberate operational investments rather than enabling every feature by default.
- Measure end-to-end cost per successfully processed event and validate cost savings against throughput, latency, recovery, and service-level objectives.