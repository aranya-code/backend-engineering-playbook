# 07- Troubleshooting Scenario Questions

## Overview

Troubleshooting Amazon Kinesis Data Streams requires understanding how records move through the streaming pipeline, how partitioning affects throughput, how consumers maintain progress, and how failures propagate across distributed components.

In production environments, Kinesis-related incidents commonly involve:

- Write throttling and hot shards.
- Consumer lag and processing backlogs.
- Duplicate event processing.
- Missing or delayed records.
- Checkpointing and shard coordination failures.
- Consumer application crashes.
- Downstream database bottlenecks.
- Record serialization and payload errors.
- Cross-Region recovery problems.

A strong troubleshooting approach starts with identifying the failing layer rather than immediately increasing shard count or restarting consumers.

The typical investigation flow is:

```mermaid
flowchart TD
    A[Incident Detected] --> B{Which Pipeline Stage?}
    B -->|Producer| C[Inspect Write Errors and Throttling]
    B -->|Kinesis Stream| D[Inspect Shard Capacity and Metrics]
    B -->|Consumer| E[Inspect Iterator Age and Processing]
    B -->|Downstream| F[Inspect Database and External Dependencies]

    C --> G[Identify Root Cause]
    D --> G
    E --> G
    F --> G

    G --> H[Apply Controlled Remediation]
    H --> I[Verify Recovery]
    I --> J[Document Root Cause and Prevention]
```

---

## Producer Troubleshooting

## Records Are Being Throttled During Publishing

### Scenario

A Python producer publishes transaction events to Kinesis. Traffic increases significantly during peak hours.

The application starts receiving `ProvisionedThroughputExceededException` errors.

Some records are published successfully, while others fail.

### Possible Causes

- Insufficient write capacity.
- Uneven partition-key distribution.
- Hot shards.
- Excessive record size.
- Producer concurrency exceeding available capacity.
- Incorrect retry implementation.

In traditional provisioned capacity mode, a shard supports approximately:

- 1 MiB/sec or 1,000 records/sec for writes.
- These limits are subject to service quotas and operating-mode differences.

Aggregate stream capacity does not guarantee that every shard has sufficient capacity.

### Investigation

Inspect stream configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name transaction-events \
    --region ap-south-1
```

Inspect CloudWatch metrics:

- `WriteProvisionedThroughputExceeded`
- `IncomingBytes`
- `IncomingRecords`

Where available, use enhanced monitoring to inspect shard-level throughput and identify uneven traffic distribution.

### Root Cause Analysis

Consider this partition-key implementation:

```python
partition_key = "transactions"
```

Every record uses the same partition key, concentrating traffic on the same shard under a stable shard topology.

A better approach is to select a key with sufficient cardinality:

```python
partition_key = str(transaction["account_id"])
```

This preserves account-level ordering under a stable topology while distributing different accounts across the stream.

However, unusually active accounts can still create hot shards.

### Remediation

1. Inspect partition-key distribution.
2. Identify hot shards.
3. Correct partition-key selection where possible.
4. Evaluate provisioned capacity or on-demand mode.
5. Apply bounded producer concurrency.
6. Implement exponential backoff with jitter.
7. Monitor write throttling after deployment.

### Production Retry Example

```python
import random
import time

import boto3
from botocore.exceptions import ClientError

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_record(
    stream_name: str,
    partition_key: str,
    payload: bytes,
    max_attempts: int = 5,
) -> dict:
    for attempt in range(max_attempts):
        try:
            return kinesis.put_record(
                StreamName=stream_name,
                PartitionKey=partition_key,
                Data=payload,
            )
        except ClientError as exc:
            error_code = exc.response["Error"]["Code"]

            retryable = error_code in {
                "ProvisionedThroughputExceededException",
                "ThrottlingException",
                "InternalFailure",
            }

            if not retryable or attempt == max_attempts - 1:
                raise

            delay = min(0.5 * (2 ** attempt), 10.0)
            time.sleep(random.uniform(0, delay))

    raise RuntimeError("Record publication failed")
```

This example handles selected retryable errors. Production systems should also account for SDK retry configuration, request timeouts, ambiguous outcomes, and application-level idempotency.

A timeout does not necessarily mean that the service failed to accept the record. Retrying an ambiguously completed request can publish a duplicate.

### Interview Follow-up

**Question: Does increasing the shard count solve producer throttling?**

Not always. It increases aggregate capacity, but a hot partition key can continue sending traffic to one shard.

First investigate partition-key distribution. Increase capacity only when aggregate or per-shard capacity is genuinely insufficient.

---

## PutRecords Reports Partial Failures

### Scenario

A producer uses `PutRecords` to publish a batch of 100 events.

The API request succeeds, but the response contains failed records.

The application incorrectly assumes that the entire batch was published.

### Why This Happens

`PutRecords` is not an atomic operation.

Individual records can succeed or fail independently. A successful API response does not mean every record was accepted.

### Correct Implementation

Inspect the response and retry only failed entries.

```python
import random
import time

import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_batch(stream_name: str, records: list[dict]) -> None:
    pending = records

    for attempt in range(5):
        if not pending:
            return

        response = kinesis.put_records(
            StreamName=stream_name,
            Records=pending,
        )

        failed_records = []

        for original, result in zip(
            pending,
            response["Records"],
            strict=True,
        ):
            if result.get("ErrorCode"):
                failed_records.append(original)

        pending = failed_records

        if pending:
            delay = min(0.5 * (2 ** attempt), 10.0)
            time.sleep(random.uniform(0, delay))

    if pending:
        raise RuntimeError(
            f"{len(pending)} records failed after retry attempts"
        )
```

The example retries failed entries but does not provide durable recovery if the process exits. Production producers should persist pending events or use an outbox so that failed publication does not result in data loss.

### Investigation Checklist

- Inspect `FailedRecordCount`.
- Inspect individual record error codes.
- Check producer logs for throttling.
- Verify that retry logic does not resend successful records unnecessarily.
- Check whether ambiguous retries create duplicates.
- Verify that records are not silently discarded after retry exhaustion.

### Common Mistake

Retrying the entire original batch after partial failure.

This can publish duplicates for records that were already accepted.

---

## Records Are Missing from the Stream

### Scenario

A backend service reports that some transaction events never reach Kinesis consumers.

The producer logs indicate that publication requests completed successfully.

### Possible Causes

- Producer incorrectly interprets partial batch success.
- Events are lost before publication.
- Application retries are incomplete.
- Producer serialization or validation failures.
- Consumer starts from an unexpected iterator position.
- Records expire before consumption.
- Consumer checkpoint advances incorrectly.
- Monitoring compares different event populations.

### Investigation

First establish whether the records were accepted by Kinesis.

Inspect producer logs for:

- Application event ID.
- Stream name.
- Partition key.
- Publication timestamp.
- Sequence number.
- Shard ID.
- API response or error.

For successful `PutRecord` requests, retain the returned shard ID and sequence number as diagnostic metadata.

For `PutRecords`, inspect every individual result.

Next, inspect the consumer's starting position and checkpoint history.

Kinesis does not provide a general-purpose query API to search arbitrary records by application event ID. Reliable investigation therefore requires application-level event tracking and, where necessary, a separate archival or indexing mechanism.

### Recommended Event Tracking

```json
{
  "event_id": "evt-10001",
  "event_type": "transaction_created",
  "producer": "payment-service",
  "published_at": "2026-11-27T14:30:00Z",
  "stream": "transaction-events",
  "partition_key": "account-501",
  "shard_id": "shardId-000000000001",
  "sequence_number": "496..."
}
```

### Prevention

- Use a transactional outbox.
- Persist publication attempts.
- Track failed and pending events.
- Validate every `PutRecords` response entry.
- Use stable application event IDs.
- Monitor producer publication failures.
- Maintain an archival strategy for important event streams.

### Interview Follow-up

**Question: If `PutRecord` returns successfully, does that prove the consumer processed the event?**

No. It confirms that Kinesis accepted the record. Consumer processing is a separate operation with independent failure and recovery behavior.

---

## Consumer Troubleshooting

## Consumer Lag Is Continuously Increasing

### Scenario

A Kinesis consumer processes customer events.

Initially, processing is healthy. After traffic increases, the consumer falls behind.

The `GetRecords.IteratorAgeMilliseconds` metric rises continuously.

### Possible Causes

- Consumer processing capacity is insufficient.
- Downstream database queries are slow.
- External API calls block processing.
- Excessive sequential processing.
- Shared read throughput is exhausted.
- Consumer concurrency is incorrectly configured.
- Records are repeatedly failing and retrying.
- Checkpoint progress is stalled.

### Investigation

Inspect:

- `GetRecords.IteratorAgeMilliseconds`
- `ReadProvisionedThroughputExceeded`
- `IncomingRecords`
- `IncomingBytes`
- Application processing duration.
- Database query latency.
- Consumer error rate.
- Checkpoint advancement.

A rising iterator age indicates that the consumer is falling behind the stream's latest records.

### Root Cause Analysis

Consider a consumer that processes every record sequentially:

```python
for record in records:
    process_record(record)
```

If each record takes 200 milliseconds, the theoretical processing rate is approximately five records per second per processing sequence.

At 500 incoming records per second, this design cannot keep up.

### Remediation

- Optimize slow processing operations.
- Batch downstream database writes where appropriate.
- Use bounded concurrency for independent records.
- Avoid unnecessary synchronous external API calls.
- Evaluate enhanced fan-out if shared read throughput is the bottleneck.
- Scale consumer capacity while respecting shard-level constraints.
- Increase stream capacity if ingestion capacity is insufficient.

### Important Consideration

Increasing worker count does not automatically increase Kinesis read throughput.

For standard shared-throughput consumers, consumers share read capacity within each shard. Enhanced fan-out provides dedicated read throughput for registered consumers.

Also, parallel processing must preserve any ordering guarantees required by the application.

### Interview Follow-up

**Question: What is the first metric you inspect when a consumer falls behind?**

`GetRecords.IteratorAgeMilliseconds` is a primary signal for consumer lag.

It should be correlated with read throttling, application processing duration, and downstream dependency latency to identify the actual bottleneck.

---

## Consumer Is Stuck on the Same Record

### Scenario

A consumer repeatedly receives a record but does not make progress.

The iterator age increases, and later records are delayed.

### Possible Causes

- Malformed event payload.
- Schema incompatibility.
- Database constraint violation.
- External API failure.
- Unhandled exception.
- Invalid business state.
- Consumer retries indefinitely.
- Checkpoint logic never advances.

### Investigation

Identify the exact record using:

- Stream name.
- Shard ID.
- Sequence number.
- Application event ID.
- Consumer version.
- Error category.

Inspect the original payload and processing logs using secure diagnostic access.

Determine whether the failure is transient or permanent.

### Recommended Failure Handling

| Failure type | Recommended behavior |
|---|---|
| Temporary database outage | Retry with bounded backoff |
| Network timeout | Retry with bounded backoff |
| Invalid JSON | Quarantine |
| Unsupported schema | Compatibility handler or quarantine |
| Business validation failure | Business rejection workflow |
| Missing external reference | Retry if transient; otherwise quarantine |

### Quarantine Architecture

Kinesis does not provide a native SQS-style dead-letter queue for arbitrary consumer processing failures.

A consumer can persist failed records to S3 or another durable quarantine destination.

```mermaid
flowchart TD
    STREAM[Kinesis Stream]
    CONSUMER[Consumer]
    PROCESS[Process Record]
    QUARANTINE[Quarantine Handler]
    S3[(S3 Quarantine)]
    CHECKPOINT[Checkpoint]

    STREAM --> CONSUMER
    CONSUMER --> PROCESS

    PROCESS -->|Success| CHECKPOINT
    PROCESS -->|Permanent Failure| QUARANTINE

    QUARANTINE --> S3
    S3 --> CHECKPOINT
```

Checkpoint advancement after failure is safe only when the failed record has been durably captured and the business failure policy explicitly permits moving forward.

### Common Mistake

Catching every exception and continuing without preserving the failed record.

This hides data loss and makes recovery difficult.

---

## Consumer Processes Duplicate Records

### Scenario

A consumer updates an order database.

After a deployment restart, some records are processed again, causing duplicate order updates.

### Why This Happens

Kinesis consumer processing is not automatically an exactly-once business transaction.

A common sequence is:

1. Consumer reads a record.
2. Business operation succeeds.
3. Consumer crashes before checkpointing.
4. The record is read again after recovery.

This is expected behavior in a retryable distributed processing system.

### Recommended Solution: Durable Idempotency

Use a stable application-generated event ID.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Process the event and record its completion in the same database transaction.

```python
from django.db import transaction


def process_order_event(event: dict) -> None:
    with transaction.atomic():
        _, created = ProcessedEvent.objects.get_or_create(
            event_id=event["event_id"]
        )

        if not created:
            return

        order = Order.objects.select_for_update().get(
            id=event["order_id"]
        )

        order.status = event["status"]
        order.save(update_fields=["status"])
```

The unique event ID prevents duplicate application of the same event when the idempotency record and business update are committed atomically.

For production systems, ensure that concurrent processing cannot create an incorrect business outcome. Handle database uniqueness conflicts and transaction retries appropriately.

### Important Distinction

| Identifier | Purpose |
|---|---|
| Application event ID | Business-level deduplication |
| Kinesis sequence number | Position within a shard |
| Shard ID | Identifies a stream shard |
| Partition key | Controls record routing |
| Consumer checkpoint | Tracks durable processing progress |

Do not use the partition key as an idempotency key. Multiple legitimate events can share the same partition key.

### Interview Follow-up

**Question: Does Kinesis sequence numbering prevent duplicate business processing?**

No. Sequence numbers identify record positions within shards. They do not provide transactional deduplication across application databases and external services.

---

## Consumer Checkpoint Is Not Advancing

### Scenario

A consumer reads records successfully, but monitoring shows that its checkpoint remains unchanged.

After restarting the application, the consumer processes many records again.

### Possible Causes

- Checkpoint operation fails.
- Checkpoint is written before processing completes and then rejected.
- KCL lease coordination problems.
- DynamoDB permissions are insufficient.
- Consumer crashes before checkpoint persistence.
- Application incorrectly manages shard progress.
- Multiple workers conflict over checkpoint ownership.

### Investigation

For a Kinesis Client Library (KCL) application, inspect:

- Lease table availability.
- DynamoDB permissions.
- Lease ownership.
- Worker logs.
- Checkpoint exceptions.
- Shard assignment and reassignment.
- Consumer application configuration.

KCL uses DynamoDB for coordination and checkpoint state. A custom consumer may use a different checkpoint mechanism.

### Correct Processing Order

```mermaid
sequenceDiagram
    participant C as Consumer
    participant K as Kinesis
    participant DB as Database
    participant CP as Checkpoint Store

    C->>K: Read records
    K-->>C: Return records
    C->>DB: Process and commit
    DB-->>C: Commit successful
    C->>CP: Persist checkpoint
    CP-->>C: Checkpoint successful
```

The checkpoint should represent the last durably completed record in the shard.

### Critical Rule

Never checkpoint beyond a record whose business processing has not completed.

If records are processed concurrently, checkpoint only through the highest contiguous sequence of successfully completed records.

For example, if records 1, 2, 3, 4 are processed concurrently and record 3 fails while record 4 succeeds, the checkpoint must not advance past record 2.

### Interview Follow-up

**Question: Why can concurrent processing cause checkpoint data loss?**

Because a checkpoint represents progress through an ordered sequence.

If a consumer checkpoints record 4 while record 3 is still incomplete, recovery may resume after record 4 and permanently skip record 3.

---

## Consumer Crashes During Processing

### Scenario

A consumer runs in a Kubernetes deployment.

The pod restarts unexpectedly while processing a batch of records.

After restart, some records are processed again.

### Possible Causes

- Container memory limit exceeded.
- Unhandled exception.
- Liveness probe failure.
- Deployment termination during processing.
- Network failure.
- Downstream timeout.
- Incorrect shutdown handling.

### Investigation

Inspect:

```bash
kubectl get pods -n payments

kubectl describe pod <pod-name> -n payments

kubectl logs <pod-name> -n payments --previous
```

Check:

- Container restart count.
- Exit code.
- OOMKilled status.
- CPU and memory utilization.
- Application exceptions.
- Shutdown logs.
- Checkpoint state.

### Recommended Remediation

**Graceful shutdown**

When Kubernetes terminates a consumer:

1. Stop accepting new processing work.
2. Allow in-flight work to complete within the termination grace period.
3. Persist safe checkpoints.
4. Release resources.
5. Exit cleanly.

Configure an appropriate termination grace period and ensure that processing operations have bounded timeouts.

### Example Kubernetes Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kinesis-consumer
spec:
  replicas: 2
  selector:
    matchLabels:
      app: kinesis-consumer
  template:
    metadata:
      labels:
        app: kinesis-consumer
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: consumer
          image: company/kinesis-consumer:latest
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2"
              memory: "2Gi"
```

The number of replicas must be compatible with the consumer coordination model. For KCL, workers coordinate shard ownership through leases.

### Common Mistake

Assuming that a Kubernetes restart resumes from the exact point of the last business operation.

Recovery depends on checkpoint correctness and idempotent processing.

---

## Shard-Level and Scaling Troubleshooting

## One Shard Receives Most of the Traffic

### Scenario

A stream has multiple shards, but one shard receives substantially more traffic than the others.

Producer throttling occurs even though aggregate stream utilization appears low.

### Possible Causes

- Constant partition key.
- Low-cardinality partition keys.
- Highly skewed customer activity.
- A few large tenants dominate traffic.
- Partition-key salting was not considered.

### Investigation

Inspect enhanced shard-level metrics where enabled.

Analyze producer traffic by partition key using application telemetry.

Do not assume aggregate `IncomingBytes` and `IncomingRecords` metrics reveal the distribution across individual shards.

### Remediation

- Choose a higher-cardinality partition key.
- Use deterministic salting if ordering requirements permit.
- Reassess shard capacity.
- Evaluate on-demand capacity mode.
- Monitor traffic distribution after changes.

### Interview Follow-up

**Question: Can shard splitting permanently eliminate a hot shard?**

No. Splitting increases the number of hash-key ranges, but a single heavily used partition key still maps to one shard under the resulting topology.

Fix the partition-key strategy when the root cause is skew.

---

## Consumer Throughput Is Low Despite Increasing Worker Count

### Scenario

A team increases the number of consumer workers from two to ten, but processing throughput barely improves.

### Possible Causes

- Shared read throughput is the bottleneck.
- Workers are not assigned independent shards.
- Application processing is sequential.
- Database connection pool is exhausted.
- Workers compete over the same checkpoint.
- CPU or memory is saturated.
- External API rate limits restrict throughput.

### Investigation

Measure throughput at each stage:

```text
Kinesis records read/sec
        |
        v
Records processed/sec
        |
        v
Database transactions/sec
        |
        v
External API requests/sec
```

Identify the first stage where throughput decreases.

### Remediation

- Confirm shard assignment and consumer coordination.
- Evaluate enhanced fan-out for read throughput isolation.
- Optimize database queries and connection pooling.
- Apply bounded parallel processing.
- Batch database operations where appropriate.
- Respect downstream rate limits.
- Avoid unnecessary worker duplication.

### Interview Follow-up

**Question: Is consumer scaling always proportional to worker count?**

No. Scaling is constrained by shard-level read capacity, application concurrency, downstream dependencies, coordination overhead, and ordering requirements.

---

## Consumer Falls Behind After Shard Splitting

### Scenario

An operator increases stream capacity by splitting a shard.

The consumer experiences unexpected processing delays or shard lifecycle errors.

### Possible Causes

- Consumer does not correctly handle parent and child shard relationships.
- Custom checkpoint implementation ignores shard lineage.
- New shards are not discovered.
- Worker coordination is incomplete.
- Processing assumes a fixed number of shards.

### Investigation

Inspect:

- Stream shard topology.
- Parent and child shard metadata.
- Consumer shard discovery logs.
- KCL lease records.
- Checkpoint restoration behavior.
- Worker reassignment events.

### Recommended Approach

Use KCL or another supported consumer framework when shard lifecycle management becomes complex.

A custom consumer must correctly handle:

- Shard discovery.
- Shard closure.
- Parent-child relationships.
- Lease coordination.
- Checkpoint recovery.
- Resharding.

### Common Mistake

Hardcoding shard IDs in application configuration.

Shard topology changes over time. Consumers should discover and manage the current topology.

---

## Data and Serialization Troubleshooting

## Consumer Cannot Deserialize Records

### Scenario

A producer publishes events successfully, but the consumer raises JSON decoding exceptions.

### Possible Causes

- Producer and consumer use different serialization formats.
- Payload is not UTF-8 encoded.
- Producer publishes invalid JSON.
- Schema changes are incompatible.
- Consumer expects fields that are missing.
- Compression is not handled correctly.

### Investigation

Inspect the original record bytes and serialization metadata.

Kinesis record data is a byte payload. The application defines the serialization format.

### Recommended Producer

```python
import json

event = {
    "event_id": "evt-1001",
    "event_type": "order_created",
    "schema_version": 1,
    "order_id": "order-501",
}

payload = json.dumps(
    event,
    separators=(",", ":"),
).encode("utf-8")
```

### Recommended Consumer Validation

```python
import json


def deserialize_record(record: dict) -> dict:
    raw_data = record["Data"]

    try:
        event = json.loads(raw_data.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ValueError("Invalid event payload") from exc

    required_fields = {
        "event_id",
        "event_type",
        "schema_version",
    }

    if not required_fields.issubset(event):
        raise ValueError("Event is missing required fields")

    return event
```

### Prevention

- Define an event contract.
- Version event schemas.
- Validate payloads before publication.
- Maintain backward-compatible changes where possible.
- Test producer-consumer compatibility.
- Quarantine permanently invalid records.
- Avoid silently defaulting required business fields.

---

## Consumer Receives Old or Unexpected Records

### Scenario

A newly deployed consumer starts processing records that were published hours earlier.

The team expected it to receive only newly published events.

### Root Cause

The consumer's starting position determines which records it reads.

Common iterator types include:

| Iterator type | Behavior |
|---|---|
| `TRIM_HORIZON` | Starts at the oldest available record |
| `LATEST` | Starts at the latest position when the iterator is requested |
| `AT_SEQUENCE_NUMBER` | Starts at a specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Starts after a specified sequence number |
| `AT_TIMESTAMP` | Starts at a specified timestamp |

The behavior also depends on consumer checkpoint state and the consumer framework.

### Investigation

Inspect:

- Consumer application identity.
- Existing checkpoints.
- Iterator type.
- Stream retention.
- Deployment configuration.
- Whether the consumer is new or recovering.

### Remediation

Choose the starting position explicitly.

For a new consumer that should process only new records, `LATEST` may be appropriate.

For a new consumer that must process retained historical records, use `TRIM_HORIZON` or an appropriate timestamp-based starting position.

Do not change the starting position of an existing consumer without understanding its checkpoint and replay implications.

### Common Mistake

Assuming that restarting a consumer always starts from the latest record.

A framework such as KCL generally resumes from its stored checkpoint rather than blindly applying the initial iterator configuration.

---

## Downstream Dependency Troubleshooting

## Kinesis Consumer Is Healthy but Database Updates Are Delayed

### Scenario

Kinesis metrics show that records are being read, but application users report delayed transaction updates.

### Possible Causes

- Database connection pool exhaustion.
- Slow SQL queries.
- Lock contention.
- Excessive transaction duration.
- Database CPU or storage pressure.
- Too many concurrent consumer workers.
- Retry storms during database degradation.

### Investigation

Inspect:

- Database CPU and memory.
- Active connections.
- Connection wait time.
- Query latency.
- Lock waits.
- Transaction duration.
- Consumer processing duration.
- Iterator age.

For PostgreSQL:

```sql
SELECT
    state,
    COUNT(*) AS connection_count
FROM pg_stat_activity
GROUP BY state
ORDER BY connection_count DESC;
```

Inspect long-running queries:

```sql
SELECT
    pid,
    now() - query_start AS duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;
```

### Remediation

- Optimize expensive queries.
- Add appropriate indexes.
- Reduce transaction duration.
- Tune connection pools.
- Apply bounded concurrency.
- Batch writes when transaction semantics permit.
- Implement backpressure.
- Avoid retrying every failed database request immediately.

### Important Design Principle

Consumer throughput should not exceed sustainable downstream processing capacity for extended periods.

A fast stream consumer connected to an overloaded database can make the incident worse.

---

## External API Failures Cause Consumer Backlog

### Scenario

A consumer calls a third-party REST API for every Kinesis record.

The external API becomes slow and starts returning HTTP 429 and 503 responses.

The consumer falls behind.

### Possible Causes

- External API rate limits.
- Long request timeouts.
- Missing retry backoff.
- Excessive concurrency.
- No circuit breaker.
- Sequential processing blocked by external calls.

### Recommended Remediation

- Set explicit connection and read timeouts.
- Retry transient errors with exponential backoff and jitter.
- Respect `Retry-After` when provided.
- Apply a concurrency limit.
- Use a circuit breaker where appropriate.
- Persist work for later execution if the operation can be decoupled.
- Monitor external dependency latency and error rates.

### Architecture Improvement

Instead of performing every external API operation directly in the stream consumer, the consumer can durably enqueue work into a dedicated processing queue or database-backed workflow.

```mermaid
flowchart TD
    STREAM[Kinesis Data Stream]
    CONSUMER[Stream Consumer]
    DB[(Durable Work Database)]
    WORKER[API Worker]
    API[External REST API]

    STREAM --> CONSUMER
    CONSUMER --> DB
    DB --> WORKER
    WORKER --> API
```

The stream consumer should checkpoint only after the work has been durably recorded.

This separates stream ingestion from slow external operations.

---

## Monitoring and Operational Troubleshooting

## CloudWatch Metrics Show Healthy Stream Throughput but Users Report Delays

### Scenario

The Kinesis stream appears healthy, with no significant write throttling.

However, users report delayed updates in the application.

### Root Cause

Stream-level health does not necessarily represent end-to-end processing health.

A record can be successfully ingested while consumer processing is delayed.

### Monitoring Layers

| Layer | Signals |
|---|---|
| Producer | Publish errors, retries, latency, failed records |
| Stream | Incoming records, incoming bytes, write throttling |
| Consumer | Iterator age, read throttling, checkpoint progress |
| Application | Processing duration, exceptions, duplicate count |
| Database | Query latency, connections, lock contention |
| External APIs | Latency, timeouts, HTTP 429/5xx |
| Business | Pending orders, delayed payments, incomplete transactions |

### Recommended CloudWatch Investigation

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name GetRecords.IteratorAgeMilliseconds \
    --dimensions Name=StreamName,Value=transaction-events \
    --start-time 2026-11-27T13:00:00Z \
    --end-time 2026-11-27T15:00:00Z \
    --period 60 \
    --statistics Average Maximum \
    --region ap-south-1
```

The metric dimensions and availability depend on the monitoring configuration and consumer implementation. Enhanced monitoring and application telemetry may be needed for deeper diagnosis.

### Production Recommendation

Build dashboards that correlate stream metrics with application and dependency metrics.

Do not use queue-depth-style metrics alone to determine whether a Kinesis pipeline is healthy.

---

## IAM Permission Errors Prevent Producers or Consumers from Working

### Scenario

A newly deployed producer cannot publish records.

The application receives an `AccessDeniedException`.

### Possible Causes

- Missing `kinesis:PutRecord`.
- Missing `kinesis:PutRecords`.
- Incorrect stream ARN.
- Incorrect IAM role attached to the workload.
- Resource policy restrictions.
- Cross-account access configuration.
- Permission boundary or service control policy restrictions.

### Investigation

Inspect the active identity:

```bash
aws sts get-caller-identity
```

Inspect the application's role and attached policies.

A producer generally needs the relevant write permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/transaction-events"
    }
  ]
}
```

A consumer using polling APIs may require permissions such as:

- `kinesis:DescribeStreamSummary`
- `kinesis:ListShards`
- `kinesis:GetShardIterator`
- `kinesis:GetRecords`

Enhanced fan-out consumers may also require registration and subscription permissions.

KCL applications need additional permissions for their coordination resources, commonly DynamoDB, and possibly CloudWatch.

### Remediation

- Verify the runtime identity.
- Check the exact resource ARN.
- Apply least-privilege permissions.
- Inspect cross-account policies.
- Validate permissions in the deployment environment.
- Avoid using administrator credentials to bypass the issue.

### Interview Follow-up

**Question: Does granting `kinesis:*` solve the problem?**

It may remove the immediate permission error, but it creates excessive privileges.

Identify the exact API operation and grant only the required actions on the intended resources.

---

## KMS Encryption Errors Prevent Record Access

### Scenario

A consumer can discover the stream but receives access errors when reading encrypted records.

### Possible Causes

- Missing KMS permissions.
- Incorrect KMS key policy.
- Key disabled or unavailable.
- Cross-account KMS policy misconfiguration.
- Consumer role lacks access to the encryption key.

### Investigation

Inspect:

- Stream encryption configuration.
- KMS key status.
- Key policy.
- IAM permissions.
- CloudTrail events.
- Runtime role identity.

### Remediation

Grant the required KMS permissions to the appropriate producer and consumer identities according to the encryption configuration and service integration.

Do not assume that Kinesis permissions automatically grant access to a customer-managed KMS key.

### Production Considerations

- Use customer-managed keys when key-policy control is required.
- Avoid unnecessarily broad KMS permissions.
- Monitor key usage and access-denied events.
- Document key ownership and rotation responsibilities.
- Do not disable or schedule deletion of a key while encrypted stream data still requires it.

---

## Troubleshooting Decision Matrix

| Symptom | Likely cause | First investigation |
|---|---|---|
| `ProvisionedThroughputExceededException` | Write capacity or hot shard | Partition-key distribution and write throttling |
| `PutRecords` partial failures | Per-record publication errors | `FailedRecordCount` and individual results |
| Missing records | Producer loss, incorrect checkpoint, or retention | Producer event tracking and consumer progress |
| Increasing iterator age | Consumer cannot keep up | Processing throughput and dependency latency |
| Same record repeatedly fails | Poison record or permanent error | Record payload and exception details |
| Duplicate business operations | Non-idempotent processing | Event ID and transaction boundaries |
| Checkpoint not advancing | Checkpoint failure or stalled processing | Consumer and checkpoint-store logs |
| Low throughput after scaling workers | Read capacity or downstream bottleneck | Shard assignment and database metrics |
| Consumer crashes repeatedly | Memory, CPU, or application failure | Container exit reason and logs |
| Old records appear after deployment | Starting position or checkpoint behavior | Iterator type and checkpoint state |
| Access denied | IAM or resource policy issue | Runtime identity and exact API permission |
| KMS access failure | Key policy or IAM permissions | KMS key configuration and CloudTrail |
| Delayed database updates | Downstream saturation | PostgreSQL query and connection metrics |
| Multi-Region recovery failure | Missing replication or recovery design | Replication lag and recovery dependencies |

---

## Production Troubleshooting Runbook

Use a consistent incident response process to avoid introducing additional failures during recovery.

### Initial Triage

1. Identify the affected stream and consumer application.
2. Determine whether producers, Kinesis, consumers, or downstream systems are failing.
3. Establish the incident start time.
4. Compare current metrics with the normal operating baseline.
5. Identify whether data loss, delayed processing, or duplicate processing is possible.

### Producer Investigation

Check:

- Publication error rate.
- `PutRecords` partial failures.
- Retry exhaustion.
- Partition-key distribution.
- Stream capacity.
- Application outbox backlog.

### Stream Investigation

Check:

- Stream status.
- Provisioned or on-demand capacity configuration.
- Incoming bytes and records.
- Write throttling.
- Shard-level traffic distribution.
- Retention settings.

### Consumer Investigation

Check:

- Iterator age.
- Read throttling.
- Checkpoint progress.
- Worker health.
- Shard assignment.
- Processing duration.
- Retry and quarantine volume.

### Downstream Investigation

Check:

- Database latency.
- Connection pool saturation.
- External API timeouts.
- Rate limits.
- Application exception rates.
- Backpressure and work queues.

### Recovery Verification

Before closing the incident:

- Confirm producer publication is healthy.
- Confirm consumer lag is decreasing.
- Confirm all required records are processed or durably quarantined.
- Check for duplicate business operations.
- Verify downstream data consistency.
- Confirm alarms have returned to expected levels.
- Document the root cause and preventive actions.

---

## Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Increasing shard count immediately | May not fix hot partition keys | Inspect shard-level traffic first |
| Restarting consumers repeatedly | Can increase duplicate processing | Diagnose checkpoint and processing failures |
| Retrying entire `PutRecords` batches | Successfully published records may be duplicated | Retry only failed entries |
| Ignoring iterator age | Consumer backlog may grow unnoticed | Alert on consumer lag |
| Checkpointing before database commit | Records can be skipped after recovery | Commit business work before checkpointing |
| Using unlimited retries | Poison records can block progress | Classify failures and quarantine permanent errors |
| Increasing worker count without limits | Can overload databases and APIs | Apply bounded concurrency |
| Treating sequence numbers as event IDs | Sequence numbers are shard-specific positions | Use stable application event IDs |
| Assuming stream health means pipeline health | Downstream processing may still be delayed | Monitor end-to-end business metrics |
| Logging full sensitive payloads | Creates data exposure risk | Log metadata and correlation identifiers |
| Changing iterator type without review | Can cause unintended replay or skipped records | Review existing checkpoints and replay requirements |
| Assuming automatic cross-Region recovery | Kinesis is regional | Implement and test an explicit DR strategy |

## Key Takeaways

- Diagnose the failing pipeline layer before changing shard capacity, restarting consumers, or increasing concurrency.
- Investigate partition-key distribution for hot shards and inspect individual `PutRecords` results for partial failures.
- Use `GetRecords.IteratorAgeMilliseconds`, checkpoint progress, and application processing metrics to identify consumer bottlenecks.
- Implement durable idempotency, safe checkpointing, bounded retries, and application-managed quarantine to handle distributed processing failures.
- Monitor producers, streams, consumers, databases, and external dependencies together to maintain end-to-end pipeline reliability.