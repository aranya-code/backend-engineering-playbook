# 11- Lambda Consumer Failures

## Overview

AWS Lambda can consume records from Amazon Kinesis Data Streams through an event source mapping. Lambda polls the stream, retrieves records in batches, and invokes the configured function to process them.

This integration removes the need to operate a dedicated polling application, but it introduces specific failure modes involving batch processing, retries, checkpoint progression, concurrency, and record expiration.

A Lambda consumer failure can affect more than one record. Depending on the event source mapping configuration, a single failed record can cause an entire batch to be retried, increasing duplicate processing and consumer lag.

Common symptoms include:

- Lambda invocation errors.
- Increasing iterator age.
- Repeated processing of the same records.
- Throttled Lambda invocations.
- Records reaching their maximum processing age.
- Poison records repeatedly failing.
- Downstream database or API overload.
- Records expiring before successful processing.

Reliable Lambda consumers require appropriate event source mapping configuration, idempotent processing, controlled retries, sufficient concurrency, and a recovery strategy for records that cannot be processed.

## Understanding Lambda and Kinesis Integration

### Event source mapping

An event source mapping connects a Kinesis stream to a Lambda function.

Lambda manages the polling process and invokes the function with batches of records.

The event source mapping is responsible for:

- Reading records from Kinesis.
- Constructing Lambda invocation batches.
- Managing polling and processing progress.
- Applying retry and failure-handling configuration.
- Handling shard concurrency and ordering constraints.

The Lambda function is responsible for validating records, executing business logic, and reporting failures according to the configured response protocol.

### Processing architecture

```mermaid
flowchart TD
    A[Backend Producers] --> B[Kinesis Data Stream]
    B --> C[Lambda Event Source Mapping]
    C --> D[Lambda Invocation]
    D --> E[Deserialize Records]
    E --> F[Validate and Process]
    F --> G{Processing Result}
    G -->|Success| H[Progress Advances]
    G -->|Failure| I[Retry or Failure Handling]
    I --> D
    I --> J[On-Failure Destination]
```

### Request lifecycle

A typical processing lifecycle is:

1. A producer publishes records to Kinesis.
2. The event source mapping polls the stream.
3. Lambda retrieves records from available shards.
4. Lambda constructs a batch.
5. The function receives the batch.
6. The function processes individual records.
7. The function returns success or a partial batch failure response.
8. The event source mapping advances processing progress according to the result.
9. Failed records may be retried or routed to a configured failure destination.

The event source mapping does not provide exactly-once business processing. A record can be delivered again when processing or progress reporting fails.

## Common Lambda Consumer Failure Types

| Failure | Typical cause | Operational impact |
|---|---|---|
| Function error | Unhandled exception | Batch retry |
| Timeout | Processing exceeds configured timeout | Failed invocation and possible replay |
| Throttling | Insufficient Lambda concurrency | Increased iterator age |
| Invalid payload | Malformed JSON or unexpected schema | Repeated processing failure |
| Downstream failure | Database or API unavailable | Consumer lag |
| KMS access denied | Incorrect encryption permissions | Record retrieval or processing failure |
| Batch failure | One record fails in a batch | Successful records may be processed again |
| Record expiration | Processing exceeds retention | Original records become unavailable |
| Iterator expiration | Consumer progress is too old | Consumer cannot continue from the expired position |

Identify the failure category before changing event source mapping settings. Increasing retry attempts does not fix invalid payloads, incorrect IAM policies, or persistent downstream failures.

## Batch Processing and Failure Behavior

### Default batch failure behavior

Lambda processes Kinesis records in batches.

Without partial batch failure reporting, an invocation error causes the batch to be treated as failed.

Consider this batch:

```text
Record 1 -> Success
Record 2 -> Success
Record 3 -> Failure
Record 4 -> Not processed
Record 5 -> Not processed
```

If the invocation fails, the batch can be retried. Records 1 and 2 may therefore be processed again.

This is one reason Lambda consumers must be idempotent.

### Why batch retries are expensive

Repeatedly processing successful records can cause:

- Duplicate database updates.
- Repeated external API calls.
- Additional Lambda execution time.
- Increased downstream traffic.
- Higher processing costs.
- Increased iterator age.

For high-volume streams, unnecessary batch retries can significantly reduce effective throughput.

## Enable Partial Batch Failure Reporting

### What is partial batch failure reporting?

Partial batch failure reporting allows a Lambda function to identify failed records using their Kinesis sequence numbers.

Instead of treating the entire batch as failed, the event source mapping uses the reported failure position to determine where processing should resume.

Enable the `ReportBatchItemFailures` response type on the event source mapping.

### Configure through AWS CLI

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --function-response-types ReportBatchItemFailures
```

Verify the configuration:

```bash
aws lambda get-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --query 'FunctionResponseTypes'
```

Expected response:

```json
[
  "ReportBatchItemFailures"
]
```

### Python Lambda implementation

The following implementation processes records sequentially and reports the first failed record.

```python
import base64
import json
import logging

logger = logging.getLogger(__name__)


def process_event(event: dict) -> None:
    event_id = event["event_id"]
    event_type = event["event_type"]

    if event_type == "order.created":
        process_order_created(event)
    elif event_type == "order.shipped":
        process_order_shipped(event)
    else:
        raise ValueError(
            f"Unsupported event type: {event_type}"
        )


def lambda_handler(event, context):
    records = event.get("Records", [])

    for record in records:
        sequence_number = record["kinesis"]["sequenceNumber"]

        try:
            payload = base64.b64decode(
                record["kinesis"]["data"],
                validate=True,
            )

            message = json.loads(payload)
            process_event(message)

        except Exception:
            logger.exception(
                "Kinesis record processing failed",
                extra={
                    "sequence_number": sequence_number,
                    "request_id": context.aws_request_id,
                },
            )

            return {
                "batchItemFailures": [
                    {
                        "itemIdentifier": sequence_number
                    }
                ]
            }

    return {
        "batchItemFailures": []
    }
```

This example stops at the first failure. It is appropriate when later records must not be processed beyond a failed record.

The `event_id` should be used for application-level idempotency. The Kinesis sequence number identifies the source record and is used by the partial batch failure protocol.

### Ordering considerations

Kinesis preserves ordering within a shard.

If a consumer processes records sequentially, stopping at the first failure avoids applying later records before an earlier failed record.

If the function processes records concurrently, it must ensure that:

- Failed records are reported correctly.
- Later records are not committed out of order when ordering matters.
- Side effects are idempotent.
- Retry behavior is compatible with the application's ordering requirements.

Do not assume that parallel processing within a Lambda invocation preserves completion order.

### Partial batch response limitations

Partial batch failure reporting does not mean that every record can be independently retried without ordering implications.

For Kinesis, the failure response identifies a sequence position. The event source mapping uses that position when managing progress.

When multiple failures are reported, the earliest failed sequence position is important for determining retry behavior.

For workloads that require strict ordering, report the first failure and stop processing later records in that batch.

## Configure Retry and Record Age Limits

Lambda event source mappings provide controls for limiting retries and record age.

These settings help prevent a poison record or persistent dependency failure from blocking a consumer indefinitely.

### Maximum retry attempts

`MaximumRetryAttempts` controls how many times Lambda retries a failed record or batch before applying the configured failure-handling behavior.

A bounded retry policy prevents repeated processing from consuming resources indefinitely.

Example:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --maximum-retry-attempts 5
```

### Maximum record age

`MaximumRecordAgeInSeconds` limits how long Lambda attempts to process a record.

For Kinesis event source mappings, the configured value can range from 60 seconds to 604800 seconds, or seven days, with `-1` representing unlimited age within the stream's retention constraints.

Example:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --maximum-record-age-in-seconds 86400
```

This sets the maximum processing age to 24 hours.

The maximum record age cannot extend the underlying Kinesis retention period.

### Retry configuration comparison

| Setting | Purpose | Production consideration |
|---|---|---|
| `MaximumRetryAttempts` | Limits retry attempts | Prevents indefinite retries |
| `MaximumRecordAgeInSeconds` | Limits record processing age | Must fit within retention and recovery requirements |
| `BisectBatchOnFunctionError` | Splits failed batches | Helps isolate problematic records |
| `FunctionResponseTypes` | Enables partial batch failure reporting | Required for `ReportBatchItemFailures` |
| `DestinationConfig` | Configures an on-failure destination | Supports failed-record recovery |

### Configure multiple failure controls

Example:

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --maximum-retry-attempts 5 \
  --maximum-record-age-in-seconds 86400 \
  --bisect-batch-on-function-error \
  --function-response-types ReportBatchItemFailures
```

These controls should be selected together with the stream retention period and the application's recovery strategy.

A low retry limit can discard records from normal processing too quickly. An unlimited retry policy can allow a poison record to block progress until the record expires.

## Bisect Batches on Function Error

### What is batch bisection?

`BisectBatchOnFunctionError` instructs Lambda to split a failed batch into smaller batches.

The objective is to isolate the record responsible for an invocation-level failure.

For example:

```text
Initial batch:
  [A, B, C, D, E, F, G, H]

Invocation fails.

Lambda bisects:
  [A, B, C, D]
  [E, F, G, H]

If one half fails:
  [A, B]
  [C, D]
```

This continues until the failure can be isolated or the configured failure-handling behavior takes effect.

### Enable batch bisection

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --bisect-batch-on-function-error
```

### When to use it

Batch bisection is useful when:

- A batch contains a malformed record.
- The failure is record-specific.
- The function fails without identifying the problematic record.
- Manual isolation would be expensive.

### Limitations

- It can increase invocation count.
- It does not eliminate duplicate processing.
- It does not fix permanent application defects.
- It can increase processing latency.
- It should be combined with idempotent business operations.

Partial batch responses and batch bisection can be configured together. Their behavior should be tested with the deployed function's actual error and response patterns.

## Handle Poison Records

### What is a poison record?

A poison record is a record that repeatedly causes processing failures.

Common causes include:

- Malformed JSON.
- Missing required fields.
- Unsupported event types.
- Invalid schema versions.
- Unexpected data types.
- Business validation failures.
- Payloads that trigger application bugs.

A poison record can repeatedly fail while the consumer makes little or no progress.

### Failure handling strategy

Classify failures into two categories.

| Failure | Example | Recommended behavior |
|---|---|---|
| Transient | Database timeout | Retry with bounded backoff or event source retry behavior |
| Permanent | Invalid event schema | Quarantine or route to an on-failure destination |
| Authorization | Access denied | Fix IAM or KMS configuration |
| Programming defect | Unhandled exception | Fix application code and deploy |
| Downstream throttling | HTTP 429 | Apply controlled retries and backpressure |

Do not treat every exception as transient.

Repeatedly retrying malformed records wastes execution capacity and can delay valid records.

### Quarantine malformed records

A quarantine system should preserve:

- Original payload.
- Application event ID, if available.
- Stream ARN.
- Shard ID.
- Sequence number.
- Failure category.
- Error message.
- Failure timestamp.
- Function version or deployment identifier.

Avoid logging sensitive payload fields unnecessarily.

### Example validation

```python
import json


def decode_and_validate(record: dict) -> dict:
    import base64

    raw_data = base64.b64decode(
        record["kinesis"]["data"],
        validate=True,
    )

    event = json.loads(raw_data)

    required_fields = {
        "event_id",
        "event_type",
        "aggregate_id",
        "data",
    }

    missing = required_fields - event.keys()

    if missing:
        raise ValueError(
            f"Missing required fields: {sorted(missing)}"
        )

    if not isinstance(event["data"], dict):
        raise ValueError("Event data must be an object")

    return event
```

For complex event contracts, use explicit schema validation with Pydantic, JSON Schema, or a schema registry.

## Configure an On-Failure Destination

### Why use an on-failure destination?

An on-failure destination provides a way to retain records that Lambda can no longer process through normal retries.

For Kinesis event source mappings, supported destination types include Amazon SQS and Amazon SNS.

The destination is configured through `DestinationConfig`.

### Configure an SQS destination

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --destination-config \
    '{"OnFailure":{"Destination":"arn:aws:sqs:ap-south-1:123456789012:orders-consumer-failures"}}'
```

The destination queue should have:

- Appropriate encryption.
- Restricted access.
- Monitoring.
- Retention suitable for investigation and replay.
- A documented recovery process.

The Lambda execution role and event source mapping configuration must have the permissions required for the selected destination and failure-handling behavior.

### Failure destination architecture

```mermaid
flowchart TD
    A[Kinesis Stream] --> B[Lambda Event Source Mapping]
    B --> C[Lambda Consumer]
    C --> D{Processing Successful?}
    D -->|Yes| E[Progress Advances]
    D -->|No| F[Retry and Batch Handling]
    F --> G{Retry or Age Limit Reached?}
    G -->|No| C
    G -->|Yes| H[SQS On-Failure Destination]
    H --> I[Failure Investigation]
    I --> J[Corrected Replay]
```

### Important behavior

The on-failure destination is not a replacement for application-level error handling.

It is a final failure-handling mechanism for records that exhaust the configured processing policy.

The destination payload contains failure metadata and the original records. The consumer of the destination must understand this structure when implementing replay.

Do not assume that the destination receives a simple copy of the original JSON event.

## Handle Downstream Dependency Failures

Lambda consumers frequently interact with databases and external services.

Examples include:

- PostgreSQL.
- MySQL.
- Redis.
- Internal REST APIs.
- gRPC services.
- Payment gateways.
- Notification services.

A downstream outage can cause repeated Lambda failures and increasing iterator age.

### Database connection failures

Common causes include:

- Database unavailable.
- Connection pool exhaustion.
- Too many concurrent Lambda executions.
- Network or security group misconfiguration.
- Database connection timeout.
- Long-running transactions.

Recommended controls:

- Use bounded database connection pools.
- Set connection and statement timeouts.
- Keep transactions short.
- Use RDS Proxy where appropriate for supported database workloads.
- Limit Lambda concurrency based on database capacity.
- Monitor connection count and query latency.

### External API failures

Use explicit timeouts and classify HTTP status codes.

```python
import requests


def call_inventory_service(
    event: dict,
) -> dict:
    response = requests.post(
        "https://inventory.internal/api/reservations",
        json=event["data"],
        headers={
            "Idempotency-Key": event["event_id"],
        },
        timeout=(3.05, 10),
    )

    if response.status_code in {429, 500, 502, 503, 504}:
        response.raise_for_status()

    response.raise_for_status()
    return response.json()
```

The downstream service must enforce the idempotency key for it to prevent duplicate business operations.

Do not retry non-idempotent operations blindly after a timeout. The remote service may have completed the operation even if the response was lost.

### Concurrency and backpressure

Increasing Lambda concurrency can improve processing throughput, but it can also overload downstream dependencies.

Control concurrency using:

- Reserved concurrency.
- Event source mapping maximum concurrency where supported.
- `ParallelizationFactor`.
- Database connection limits.
- Downstream API rate limits.

For provisioned mode, Lambda event source mapping concurrency should be designed around shard count and parallelization settings.

Do not assume that increasing `ParallelizationFactor` creates unlimited processing capacity. Ordering and per-shard execution constraints still apply.

## Lambda Concurrency and Throttling

### Why throttling occurs

Lambda throttling happens when the function cannot obtain execution capacity.

Common causes include:

- Account concurrency limits.
- Reserved concurrency limits.
- Other functions consuming shared concurrency.
- Excessive event source mapping parallelism.
- Sudden traffic spikes.

Throttling can prevent Kinesis records from being processed promptly and increase iterator age.

### Inspect function concurrency

Use CloudWatch metrics:

- `ConcurrentExecutions`.
- `Throttles`.
- `Invocations`.
- `Errors`.
- `Duration`.

Review reserved concurrency:

```bash
aws lambda get-function-concurrency \
  --function-name orders-consumer
```

Inspect the event source mapping:

```bash
aws lambda get-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID"
```

### Configure reserved concurrency

Reserved concurrency guarantees a concurrency allocation for the function and limits its maximum concurrency.

```bash
aws lambda put-function-concurrency \
  --function-name orders-consumer \
  --reserved-concurrent-executions 50
```

Use this carefully.

A low reserved concurrency value can throttle the event source mapping. A high value can overwhelm downstream systems.

For Kinesis event source mappings, also evaluate the mapping's `ParallelizationFactor` and maximum concurrency settings where supported.

## Tune Batch Size and Batching Window

### Batch size

`BatchSize` controls the maximum number of records delivered in a Lambda invocation.

A larger batch can reduce invocation overhead but may increase processing duration and memory consumption.

### Maximum batching window

`MaximumBatchingWindowInSeconds` controls how long Lambda waits to collect records before invoking the function.

A longer batching window can improve batch efficiency at the expense of processing latency.

### Configuration example

```bash
aws lambda update-event-source-mapping \
  --uuid "$EVENT_SOURCE_MAPPING_UUID" \
  --batch-size 500 \
  --maximum-batching-window-in-seconds 2
```

Kinesis event source mappings support a maximum batch size of 10,000 records, subject to payload and invocation limits. The actual invocation payload must also remain within Lambda's supported payload size.

### Tuning guidelines

| Workload | Batch strategy |
|---|---|
| Low-latency events | Smaller batch and short batching window |
| High-volume ingestion | Larger batch where payload limits permit |
| Expensive database operations | Batch database writes where safe |
| Variable record sizes | Tune using payload bytes, not only record count |
| Poison-record-prone workloads | Partial batch reporting and bisection |
| Strict ordering workloads | Sequential processing within ordering boundaries |

Do not select a batch size based only on maximum service limits.

Benchmark with realistic payload sizes and downstream dependencies.

## Idempotency and Duplicate Processing

Lambda and Kinesis can deliver records more than once.

Duplicate processing can occur when:

- The function completes business processing but fails before progress is committed.
- An invocation times out after a downstream operation succeeds.
- A batch is retried because one record fails.
- The event source mapping retries records after throttling.
- A deployment interrupts processing.

### Use stable event IDs

Every business event should include a stable identifier.

```json
{
  "event_id": "evt_01JQ8M4K7T2P",
  "event_type": "order.created",
  "aggregate_id": "order_12345",
  "data": {
    "customer_id": "customer_789",
    "total_amount": 2499.00
  }
}
```

### Database-backed idempotency

Use a unique constraint to prevent repeated business execution.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert the event ID and execute the business update in the same transaction.

```python
def process_idempotently(connection, event: dict) -> bool:
    with connection.transaction():
        with connection.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (event_id)
                VALUES (%s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event["event_id"],),
            )

            if cursor.fetchone() is None:
                return False

            cursor.execute(
                """
                UPDATE orders
                SET status = %s
                WHERE order_id = %s
                """,
                (
                    "CREATED",
                    event["aggregate_id"],
                ),
            )

    return True
```

The event ID and business operation must be committed atomically.

If the business update fails, the transaction rolls back the idempotency insert.

For external APIs, use downstream idempotency keys when supported.

## IAM and KMS Permission Failures

Lambda consumers can fail because the execution role or event source mapping lacks required permissions.

### Common permissions

Depending on the integration and configuration, permissions may be required for:

- Reading Kinesis records.
- Describing streams and shards.
- Managing enhanced fan-out consumers.
- Decrypting KMS-encrypted records.
- Writing to an on-failure destination.
- Writing logs to CloudWatch Logs.

The required permissions differ between standard polling and enhanced fan-out configurations.

### Example execution role policy

A simplified policy for a standard Kinesis event source mapping may include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStream",
        "kinesis:DescribeStreamSummary",
        "kinesis:GetRecords",
        "kinesis:GetShardIterator",
        "kinesis:ListShards"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

This is an illustrative policy, not a complete universal policy.

AWS-managed event source mappings can require additional actions, including permissions for enhanced fan-out registration or polling. Validate the exact permissions required by the selected integration and AWS configuration.

For KMS-encrypted streams, verify the relevant KMS key policy and IAM permissions.

### Diagnostic commands

Inspect the Lambda execution role:

```bash
aws lambda get-function-configuration \
  --function-name orders-consumer \
  --query 'Role'
```

Inspect the event source mapping:

```bash
aws lambda list-event-source-mappings \
  --function-name orders-consumer
```

Review CloudWatch Logs for `AccessDeniedException`, `KMSAccessDeniedException`, and other authorization errors.

Fix authorization failures rather than repeatedly retrying them.

## Monitoring Lambda Consumer Health

Monitoring should combine Lambda metrics, Kinesis metrics, event source mapping configuration, and application-level telemetry.

### CloudWatch metrics

| Metric | Purpose | Diagnostic use |
|---|---|---|
| Lambda `Errors` | Failed invocations | Detect processing failures |
| Lambda `Throttles` | Rejected invocations | Identify concurrency constraints |
| Lambda `Duration` | Execution duration | Detect slow processing |
| Lambda `ConcurrentExecutions` | Active executions | Understand concurrency |
| Lambda `IteratorAge` | Age of records being processed | Detect consumer lag |
| Kinesis `GetRecords.IteratorAgeMilliseconds` | Age of the last record returned by `GetRecords` | Diagnose read-side lag |
| Kinesis `ReadProvisionedThroughputExceeded` | Shared read throttling | Identify read contention |
| Kinesis `WriteProvisionedThroughputExceeded` | Write throttling | Identify ingestion capacity issues |

Metric names and dimensions vary by service integration and monitoring configuration.

### Application-level metrics

Instrument the function with:

| Metric | Purpose |
|---|---|
| `records_received_total` | Records received by the function |
| `records_processed_total` | Successfully processed records |
| `records_failed_total` | Failed records |
| `partial_batch_failures_total` | Partial batch failures |
| `duplicate_events_total` | Events skipped by idempotency checks |
| `downstream_errors_total` | Database or API failures |
| `processing_duration_seconds` | Per-record processing duration |
| `retry_exhausted_total` | Records reaching retry limits |

Use bounded labels. Avoid event IDs, customer IDs, and sequence numbers as metric dimensions.

### Structured logging

Log record metadata and processing outcomes.

```python
logger.info(
    "Kinesis record processed",
    extra={
        "event_id": event["event_id"],
        "event_type": event["event_type"],
        "aggregate_id": event["aggregate_id"],
        "sequence_number": sequence_number,
        "request_id": context.aws_request_id,
        "status": "SUCCESS",
    },
)
```

For failures, include:

- Stream ARN.
- Shard ID.
- Sequence number.
- Event ID.
- Error category.
- Retry context.
- Downstream dependency.
- Lambda request ID.

Avoid logging complete payloads unless explicitly required and protected.

### Recommended alarms

| Condition | Suggested response |
|---|---|
| Iterator age increasing continuously | Investigate processing capacity |
| Lambda errors increase | Inspect exceptions and downstream dependencies |
| Lambda throttles increase | Review concurrency allocation |
| Function duration approaches timeout | Optimize processing or increase timeout |
| DLQ message count increases | Investigate permanent failures |
| Checkpoint progress stops | Inspect event source mapping and shard health |

Use sustained alarm periods and thresholds based on the stream's retention and business latency requirements.

## Deployment and Configuration Management

Manage event source mapping settings through infrastructure as code.

### Terraform example

```hcl
resource "aws_lambda_event_source_mapping" "orders" {
  event_source_arn = aws_kinesis_stream.orders.arn
  function_name    = aws_lambda_function.orders_consumer.arn

  starting_position = "LATEST"

  batch_size                         = 500
  maximum_batching_window_in_seconds = 2
  parallelization_factor             = 2

  maximum_retry_attempts         = 5
  maximum_record_age_in_seconds  = 86400
  bisect_batch_on_function_error = true

  function_response_types = [
    "ReportBatchItemFailures"
  ]

  destination_config {
    on_failure {
      destination_arn = aws_sqs_queue.orders_failures.arn
    }
  }
}
```

The example assumes the referenced stream, function, and SQS queue already exist.

`LATEST` starts processing from records arriving after the event source mapping begins consuming. For production deployments, choose the starting position deliberately:

| Starting position | Behavior |
|---|---|
| `LATEST` | Starts with records arriving after consumption begins |
| `TRIM_HORIZON` | Starts from the oldest available retained record |
| `AT_TIMESTAMP` | Starts from a specified timestamp |

The starting position is relevant when creating a new mapping. It is not a general-purpose mechanism for resetting an existing mapping's checkpoint.

### Deployment considerations

- Use staged deployments for consumer changes.
- Validate event source mapping configuration before release.
- Preserve idempotency across function versions.
- Test partial batch response behavior.
- Verify failure destination permissions.
- Monitor iterator age during deployment.
- Avoid creating overlapping consumers without understanding duplicate processing and capacity implications.
- Plan replay when changing event schemas or business logic.

## Troubleshooting Runbook

Use this workflow when a Lambda Kinesis consumer stops processing records or repeatedly fails.

### Inspect event source mapping state

```bash
aws lambda list-event-source-mappings \
  --function-name orders-consumer
```

Inspect:

- `State`.
- `StateTransitionReason`.
- `LastProcessingResult`.
- `EventSourceArn`.
- `BatchSize`.
- `ParallelizationFactor`.
- `MaximumRetryAttempts`.
- `MaximumRecordAgeInSeconds`.
- `FunctionResponseTypes`.

A disabled or failed mapping may require configuration correction before processing can resume.

### Inspect Lambda errors

Review CloudWatch Logs for:

- Unhandled exceptions.
- Timeouts.
- JSON decoding errors.
- Validation failures.
- Database connection errors.
- HTTP failures.
- KMS authorization errors.

Classify the dominant failure before modifying retry settings.

### Inspect iterator age

Determine whether the consumer is falling behind.

If iterator age is increasing:

- Check invocation errors.
- Check throttling.
- Inspect function duration.
- Review downstream service latency.
- Compare incoming and processed record rates.

### Inspect retry configuration

Verify:

- Partial batch response is enabled when required.
- Maximum retry attempts are appropriate.
- Maximum record age fits within the recovery objective.
- Batch bisection is configured appropriately.
- An on-failure destination is configured and operational.

### Validate downstream dependencies

Check:

- Database connectivity.
- Database connection limits.
- Query latency.
- External API availability.
- Network access.
- Security groups.
- DNS resolution.
- KMS permissions.

### Recover safely

1. Fix the underlying application or infrastructure issue.
2. Verify that new records can be processed.
3. Confirm that idempotency is functioning.
4. Inspect records routed to the failure destination.
5. Test replay with a small sample.
6. Monitor iterator age and downstream load.
7. Reconcile business state after recovery.

Do not delete and recreate the event source mapping as the first troubleshooting step. Doing so can change starting-position behavior and introduce duplicate processing or gaps if the recovery procedure is not carefully planned.

## Testing Lambda Consumer Failures

A production consumer should be tested against failure scenarios before deployment.

### Essential test cases

| Scenario | Expected behavior |
|---|---|
| Valid record | Business operation succeeds |
| Duplicate event ID | Business operation is not repeated |
| Invalid JSON | Record is reported or quarantined according to policy |
| Unsupported event type | Permanent failure handling |
| Database timeout | Transient failure handling |
| External API timeout | Safe retry using idempotency |
| Lambda timeout | Record is retried according to mapping configuration |
| Partial batch failure | Failed sequence position is reported |
| Multiple failed records | Earliest required retry position is handled correctly |
| Concurrency exhaustion | Throttling is detected and recovered |
| KMS permission failure | Authorization issue is identified |
| Retry exhaustion | Record reaches configured failure handling |
| Record age exceeded | Recovery path is activated |

### Local testing

Use unit tests for:

- Deserialization.
- Schema validation.
- Business processing.
- Idempotency.
- Error classification.
- Partial batch response construction.

Use integration tests with AWS test resources to verify:

- Event source mapping behavior.
- Retry semantics.
- Failure destination payloads.
- KMS permissions.
- Concurrency behavior.
- Consumer recovery.

Local emulators can help test application logic, but they should not be treated as authoritative validation of AWS event source mapping semantics.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Treating a Lambda batch as one business transaction | One failure can cause successful records to be retried | Use partial batch responses and idempotency |
| Not enabling `ReportBatchItemFailures` | Returned failure details are not applied as intended | Configure the event source mapping |
| Reporting an incorrect sequence number | Lambda may retry from an unintended position | Use the source record's exact sequence number |
| Processing later records after an ordered failure | Can violate shard-level ordering | Stop at the first failure when ordering matters |
| Retrying permanent failures indefinitely | Wastes capacity and delays valid records | Classify failures and bound retries |
| Increasing concurrency without database planning | Overloads downstream dependencies | Apply backpressure and concurrency limits |
| Assuming batch bisection prevents duplicates | Successful records can still be delivered again | Keep processing idempotent |
| Ignoring maximum record age | Records may stop being processed before recovery | Align record age with retention and recovery requirements |
| Assuming a DLQ receives a plain event payload | Failure destination records include integration metadata | Implement a destination-aware recovery consumer |
| Blindly recreating the event source mapping | Can introduce gaps or duplicate processing | Preserve and understand checkpoint behavior |
| Logging complete event payloads | Can expose sensitive information | Log identifiers and diagnostic metadata |
| Using `LATEST` without deployment planning | Existing retained records may not be consumed by a new mapping | Select the starting position deliberately |

## Production Best Practices

- Treat Lambda Kinesis processing as at-least-once delivery.
- Make business operations idempotent using stable event IDs.
- Enable partial batch failure reporting where appropriate.
- Stop processing after the first failed record when shard ordering must be preserved.
- Use batch bisection to isolate invocation-level poison records.
- Configure bounded retries and maximum record age.
- Use an on-failure destination for exhausted records.
- Tune batch size and batching window using realistic load tests.
- Set concurrency limits based on downstream capacity.
- Monitor iterator age, errors, throttles, duration, and failure destination volume.
- Validate IAM and KMS permissions during deployment.
- Preserve event metadata for investigation and replay.
- Test consumer failures, timeouts, duplicate delivery, and recovery.
- Keep retention and Lambda retry policies aligned with business recovery objectives.

## Interview Questions and Answers

### How does Lambda consume Kinesis records?

A Lambda event source mapping polls the Kinesis stream, retrieves records, groups them into batches, and invokes the configured function. It manages processing progress and retry behavior based on the mapping configuration and function response.

### What happens when one record in a Lambda batch fails?

Without partial batch failure reporting, the invocation failure can cause the batch to be retried. With `ReportBatchItemFailures`, the function can report failed sequence positions so Lambda can retry from the appropriate failure point.

### What is `ReportBatchItemFailures`?

It is a Lambda event source mapping response type that enables a function to identify failed records using their sequence numbers.

### What is `BisectBatchOnFunctionError`?

It instructs Lambda to split failed batches into smaller batches to isolate problematic records.

### What is a poison record?

A poison record is a record that repeatedly fails processing because of malformed data, unsupported schema, invalid business state, or an application defect.

### How do you prevent duplicate processing in Lambda consumers?

Use stable application event IDs and a durable idempotency mechanism. For database operations, insert the event ID and execute the business update in the same transaction.

### What is the purpose of `MaximumRecordAgeInSeconds`?

It limits how long Lambda attempts to process a Kinesis record. It helps prevent indefinite retries but does not extend the stream's retention period.

### How do you prevent Lambda concurrency from overwhelming PostgreSQL?

Use reserved concurrency, event source mapping concurrency controls where supported, bounded database connection pools, query optimization, and backpressure.

### What is an on-failure destination?

It is a configured destination, such as SQS or SNS, that receives information about records that Lambda could not process after the configured failure policy is exhausted.

### Why should an event source mapping not be recreated casually?

A new mapping has its own starting-position behavior. Recreating it without understanding the previous processing position can result in duplicate processing or missed records.

## Key Takeaways

- Lambda Kinesis consumers use event source mappings that manage polling, batching, and processing progress.
- Partial batch failure reporting reduces unnecessary batch retries, but idempotency is still required.
- Configure bounded retries, maximum record age, batch bisection, and on-failure destinations to handle persistent failures.
- Control Lambda concurrency and batch settings based on downstream capacity and ordering requirements.
- Monitor iterator age, invocation errors, throttles, and failure destinations to detect and recover from consumer failures.