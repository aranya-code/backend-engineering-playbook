# 12- Firehose Delivery Failures

## Overview

Amazon Data Firehose (formerly Kinesis Data Firehose) is a managed service for delivering streaming data to destinations such as Amazon S3, Amazon Redshift, Amazon OpenSearch Service, Splunk, and supported HTTP endpoints.

Firehose handles buffering, batching, delivery retries, optional transformation, compression, encryption, and destination integration. Applications can publish records without managing consumer processes, shard assignment, or checkpointing.

Delivery failures occur when Firehose cannot successfully write records to the configured destination or when records are delayed, rejected, transformed incorrectly, or routed to a backup location.

Common production symptoms include:

- Records are missing from the destination.
- Delivery latency increases.
- Records accumulate in Firehose buffers.
- S3 backup objects contain failed records.
- Redshift or OpenSearch delivery reports errors.
- Transformation Lambda invocations fail.
- Destination throttling causes repeated delivery attempts.
- Data appears in the destination but is incomplete or malformed.

A reliable troubleshooting process must distinguish between ingestion failures, transformation failures, destination failures, and delivery configuration problems.

## Firehose Delivery Architecture

A typical Firehose delivery pipeline consists of a producer, a delivery stream, optional transformation, buffering, and a destination.

```mermaid
flowchart TD
    A[Application or Producer] --> B[Firehose Delivery Stream]
    B --> C[Record Buffering]
    C --> D{Transformation Enabled?}
    D -->|Yes| E[Lambda Transformation]
    D -->|No| F[Destination Delivery]
    E --> G{Transformation Result}
    G -->|Success| F
    G -->|Failure| H[Transformation Error Backup]
    F --> I{Destination Result}
    I -->|Success| J[Destination Storage]
    I -->|Failure| K[Retry and Delivery Buffer]
    K -->|Retry| F
    K -->|Backup Configured| L[Failed Delivery Backup]
```

The exact delivery lifecycle depends on the destination type and delivery-stream configuration.

### Delivery stages

| Stage | Responsibility | Common failure |
|---|---|---|
| Producer ingestion | Accept records from applications or AWS services | Invalid requests, access denied, throttling |
| Buffering | Accumulate records before delivery | Excessive latency, buffer configuration |
| Transformation | Invoke Lambda to modify records | Timeout, malformed response, execution error |
| Destination delivery | Write records to the configured destination | Permissions, throttling, unavailable destination |
| Retry | Attempt delivery again after transient failures | Persistent destination errors |
| Backup | Preserve failed or original records | Missing permissions, incorrect backup configuration |

Troubleshooting should identify the failing stage before changing retry policies or destination settings.

## Understanding Firehose Delivery Failures

### Ingestion failures versus delivery failures

These are different failure categories.

**Ingestion failure** means Firehose did not successfully accept a record from the producer.

**Delivery failure** means Firehose accepted the record but could not successfully deliver it to the configured destination.

For example:

- A producer receives an authorization error from `PutRecord`: ingestion failure.
- A producer successfully submits a record, but Firehose cannot write to S3: delivery failure.
- A Lambda transformation returns an invalid response: transformation failure.

This distinction matters because producer-side retries cannot repair a destination configuration problem, and destination retries cannot recover records that were never accepted.

### Common failure categories

| Category | Symptoms | Typical cause |
|---|---|---|
| IAM permissions | Access denied errors | Missing destination or KMS permissions |
| Destination availability | Delivery errors and increased latency | Destination unavailable |
| Destination throttling | Repeated delivery failures | Request or throughput limits exceeded |
| Transformation | Lambda invocation errors | Timeout, invalid output, execution exception |
| Network connectivity | Connection or endpoint failures | VPC, endpoint, DNS, or routing configuration |
| Data format | Rejected records or malformed output | Invalid JSON, incompatible schema |
| Buffering | Unexpected delivery delay | Large buffer thresholds or low incoming volume |
| Encryption | KMS-related errors | Incorrect key policy or grants |
| Resource configuration | Persistent delivery failure | Incorrect bucket, index, database, or endpoint settings |

## Diagnosing Delivery Failures

Start with the delivery stream's configuration, CloudWatch metrics, and error logs. Avoid changing multiple configuration settings before identifying the failing component.

### Inspect the delivery stream

Use the AWS CLI to inspect the delivery stream:

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name orders-delivery-stream
```

Important configuration fields include:

- Delivery destination type.
- Destination ARN and resource configuration.
- IAM role ARN.
- Buffering hints.
- Compression configuration.
- Encryption settings.
- Processing configuration.
- S3 backup configuration.
- VPC configuration, where applicable.

Inspect the stream status and destination configuration before investigating application code.

### Check delivery stream status

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name orders-delivery-stream \
    --query 'DeliveryStreamDescription.{
        Status:DeliveryStreamStatus,
        Type:DeliveryStreamType,
        Destinations:Destinations
    }'
```

A delivery stream can be active while its destination delivery is failing. An active stream status does not guarantee successful delivery.

### Inspect CloudWatch metrics

Firehose publishes metrics to Amazon CloudWatch.

Important metrics include:

| Metric | What it indicates | Troubleshooting use |
|---|---|---|
| `IncomingBytes` | Incoming data volume | Verify producer traffic |
| `IncomingRecords` | Number of incoming records | Detect ingestion interruptions |
| `DeliveryToS3.Records` | Records delivered to S3 | Identify delivery gaps |
| `DeliveryToS3.Bytes` | Bytes delivered to S3 | Compare incoming and delivered volume |
| `DeliveryToS3.Success` | Successful S3 delivery operations | Identify delivery degradation |
| `DeliveryToS3.DataFreshness` | Age of the oldest record in the delivery stream | Detect delivery backlog |
| `DeliveryToS3.Success` | S3 delivery success behavior | Correlate successful delivery with errors |
| `ExecuteProcessing.Success` | Successful transformation processing | Diagnose Lambda transformation |
| `ExecuteProcessing.Duration` | Transformation execution duration | Identify slow transformations |
| `ThrottledRecords` | Records affected by throttling | Investigate throughput constraints |
| `BytesPerSecondLimit` | Configured throughput limit | Identify throughput-related constraints |

Metric availability and dimensions depend on the destination and stream configuration. Some metrics are destination-specific and should not be assumed to exist for every delivery stream.

A rising `DeliveryToS3.DataFreshness` indicates that records are becoming older before delivery. It is a useful signal for delivery delay, but it does not independently identify the root cause.

Example CloudWatch metric query:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Firehose \
    --metric-name DeliveryToS3.DataFreshness \
    --dimensions \
        Name=DeliveryStreamName,Value=orders-delivery-stream \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Maximum
```

Use a time range that covers the actual incident. Metric names and dimensions must match the selected destination and delivery stream.

### Inspect Firehose error logs

Enable CloudWatch error logging for the delivery stream.

A typical configuration includes:

- CloudWatch log group.
- CloudWatch log stream.
- IAM permissions to publish logs.
- Error logging enabled in destination configuration.

Example CLI inspection:

```bash
aws logs describe-log-streams \
    --log-group-name /aws/kinesisfirehose/orders-delivery-stream \
    --order-by LastEventTime \
    --descending
```

Retrieve recent events:

```bash
aws logs filter-log-events \
    --log-group-name /aws/kinesisfirehose/orders-delivery-stream \
    --start-time 1795305600000
```

Firehose error logs can expose destination-specific error information, including permission failures, invalid records, and endpoint errors.

Do not assume that every unsuccessful delivery produces a detailed error message. Correlate logs with metrics, destination health, and backup records.

## IAM Permission Failures

IAM permission problems are among the most common causes of persistent Firehose delivery failures.

Firehose uses an IAM role to access destination resources and supporting services.

For example, an S3 delivery stream may need permissions to:

- Write objects to the destination bucket.
- Read bucket configuration.
- Use a customer-managed KMS key.
- Publish CloudWatch logs.
- Invoke a transformation Lambda function.

### Inspect the Firehose role

Retrieve the configured role ARN:

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name orders-delivery-stream \
    --query 'DeliveryStreamDescription.Destinations[*].ExtendedS3DestinationDescription.RoleARN'
```

Inspect the role:

```bash
aws iam get-role \
    --role-name FirehoseDeliveryRole
```

Inspect attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name FirehoseDeliveryRole
```

Inspect inline policies:

```bash
aws iam list-role-policies \
    --role-name FirehoseDeliveryRole
```

### Example S3 delivery policy

The following is an illustrative policy for writing delivery objects to a specific S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:AbortMultipartUpload",
        "s3:GetBucketLocation",
        "s3:GetObject",
        "s3:ListBucket",
        "s3:ListBucketMultipartUploads",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::company-firehose-data",
        "arn:aws:s3:::company-firehose-data/*"
      ]
    }
  ]
}
```

The exact permissions depend on the destination configuration and delivery behavior. Use the AWS-managed or documented destination-specific permission requirements as the baseline.

### Cross-account S3 delivery

Cross-account delivery requires compatible permissions on both sides:

- The Firehose execution role must permit the required S3 actions.
- The destination bucket policy must allow the role.
- KMS key policies must permit the required cryptographic operations when SSE-KMS is used.

A role policy alone does not guarantee cross-account access.

### Trust relationship

The Firehose service must be able to assume the configured IAM role.

An illustrative trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "firehose.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

For production, apply the appropriate confused-deputy protections, including supported source-account and source-ARN conditions.

### Common IAM mistakes

- Granting S3 permissions to the application role instead of the Firehose role.
- Forgetting the bucket policy in cross-account delivery.
- Allowing S3 writes but omitting required bucket-level actions.
- Using a KMS key whose key policy does not permit Firehose.
- Removing permissions required by CloudWatch error logging.
- Using an overly broad `Resource: "*"` policy to resolve an access issue.

Prefer least-privilege policies scoped to the required destination resources.

## S3 Delivery Failures

Amazon S3 is a common Firehose destination for event archives, logs, analytics data, and data lake ingestion.

S3 delivery failures can result from permission problems, KMS configuration, bucket configuration, destination throttling, or incorrect resource references.

### Verify the destination bucket

Inspect the configured bucket ARN:

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name orders-delivery-stream \
    --query 'DeliveryStreamDescription.Destinations[*].ExtendedS3DestinationDescription.BucketARN'
```

Verify that the bucket exists:

```bash
aws s3api head-bucket \
    --bucket company-firehose-data
```

Check its encryption configuration:

```bash
aws s3api get-bucket-encryption \
    --bucket company-firehose-data
```

### Check S3 delivery configuration

Important settings include:

| Setting | Purpose | Operational consideration |
|---|---|---|
| Bucket ARN | Destination bucket | Must reference the correct bucket |
| Prefix | Object key organization | Must support downstream consumers |
| Error output prefix | Failed-record organization | Enables investigation and recovery |
| Buffering interval | Maximum time before delivery based on buffering | Affects delivery latency |
| Buffering size | Buffer size threshold | Affects object size and request frequency |
| Compression | Reduces stored data size | Consumers must support the chosen format |
| Encryption | Protects stored objects | Firehose must have required KMS access |

### Inspect delivered objects

```bash
aws s3 ls \
    s3://company-firehose-data/ \
    --recursive
```

Check the error prefix separately:

```bash
aws s3 ls \
    s3://company-firehose-data/failed/ \
    --recursive
```

The presence of objects under an error prefix does not necessarily mean the entire stream is failing. Investigate the error category and affected records.

### Understand S3 backup configuration

Firehose supports S3 backup for supported destination configurations.

For example, when delivering to an extended S3 destination, S3 is the primary destination. For destinations such as Redshift, OpenSearch, or HTTP endpoints, S3 backup can preserve source records or records that could not be delivered, depending on the configuration.

Backup configuration should distinguish:

- All-record backup.
- Failed-record backup.
- Transformation failure output.
- Destination-specific error output.

Do not assume that every backup mode contains the same record representation.

A backup prefix should be designed for downstream recovery and should not overlap with normal ingestion prefixes in a way that causes accidental reprocessing.

## Transformation Lambda Failures

Firehose can invoke an AWS Lambda function to transform records before delivery.

Typical transformations include:

- JSON normalization.
- Enrichment.
- Filtering.
- Data format conversion preparation.
- PII masking.
- Schema adaptation.

A transformation failure can prevent records from reaching the destination.

### Transformation lifecycle

```mermaid
sequenceDiagram
    participant P as Producer
    participant F as Firehose
    participant L as Lambda
    participant S as Destination

    P->>F: Submit records
    F->>L: Invoke transformation
    L->>L: Decode and transform records
    L-->>F: Return transformed records
    alt Valid response
        F->>S: Deliver transformed records
        S-->>F: Delivery result
    else Transformation error
        L-->>F: Error or invalid response
        F->>F: Apply processing failure handling
        F->>F: Write configured backup output
    end
```

### Expected Lambda response format

Firehose transformation functions receive a batch of records and must return the expected response structure.

Example Python Lambda:

```python
import base64
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    output = []

    for record in event["records"]:
        record_id = record["recordId"]

        try:
            raw_data = base64.b64decode(
                record["data"],
                validate=True,
            )

            payload = json.loads(raw_data)

            transformed = {
                "event_id": payload["event_id"],
                "event_type": payload["event_type"],
                "processed": True,
            }

            encoded_data = base64.b64encode(
                json.dumps(transformed).encode("utf-8")
            ).decode("utf-8")

            output.append({
                "recordId": record_id,
                "result": "Ok",
                "data": encoded_data,
            })

        except (ValueError, KeyError, TypeError):
            logger.exception(
                "Record transformation failed: %s",
                record_id,
            )

            output.append({
                "recordId": record_id,
                "result": "ProcessingFailed",
                "data": record["data"],
            })

    return {"records": output}
```

The example preserves failed input data for downstream error handling. Production implementations should also validate payload size, schema versions, required fields, and transformation output constraints.

### Transformation response statuses

| Result | Meaning |
|---|---|
| `Ok` | Transformation succeeded |
| `Dropped` | Record is intentionally removed from delivery |
| `ProcessingFailed` | Transformation failed |

The returned `recordId` must match the corresponding input record. The output must follow the Firehose transformation response contract.

Returning an invalid status, omitting records, or returning malformed data can cause processing failures.

### Lambda timeout and memory problems

Common causes include:

- Expensive JSON parsing.
- External API calls during transformation.
- Large batch processing.
- Inefficient Python loops.
- Insufficient memory.
- Lambda timeout configuration that is too low.
- Downstream dependencies that respond slowly.

Recommended practices:

- Keep transformations deterministic and stateless.
- Avoid synchronous calls to external services unless strictly necessary.
- Set memory and timeout based on measured workload.
- Validate input and output sizes.
- Use structured logs with record identifiers.
- Monitor Lambda duration, errors, throttles, and concurrency.
- Keep transformation code compatible with the Firehose invocation contract.

### Monitor transformation metrics

Inspect:

- `ExecuteProcessing.Success`
- `ExecuteProcessing.Failures`
- `ExecuteProcessing.Duration`
- Lambda `Errors`
- Lambda `Duration`
- Lambda `Throttles`
- Lambda `ConcurrentExecutions`

Metric availability and dimensions depend on the Firehose configuration.

A high transformation duration can increase delivery latency even when the function does not fail.

## Destination-Specific Delivery Failures

Different destinations have different delivery requirements and failure modes.

### Amazon Redshift

Firehose typically delivers data to Redshift through an intermediate S3 location and a Redshift `COPY` operation.

```mermaid
flowchart LR
    A[Firehose] --> B[S3 Staging Bucket]
    B --> C[Redshift COPY]
    C --> D[Redshift Table]
    C --> E[Load Error]
```

Common failures include:

- Invalid Redshift credentials or IAM permissions.
- Incorrect cluster or workgroup configuration.
- Invalid database, schema, or table names.
- Incorrect column mappings.
- Data type mismatches.
- Redshift capacity or availability problems.
- S3 staging bucket permission errors.
- KMS access failures.

Inspect Redshift load errors:

```sql
SELECT
    starttime,
    filename,
    line_number,
    colname,
    type,
    err_reason
FROM stl_load_errors
ORDER BY starttime DESC
LIMIT 50;
```

For Redshift Serverless or environments where the traditional system tables are not the appropriate interface, use the supported system views and monitoring facilities for the deployment.

Operational recommendations:

- Validate the target table schema.
- Use compatible data formats.
- Monitor load failures and staging objects.
- Ensure the Firehose role can access the staging bucket.
- Verify Redshift network connectivity.
- Avoid changing table schemas without coordinating the producer and transformation contracts.

### Amazon OpenSearch Service

Common failure causes include:

- Missing IAM permissions.
- Incorrect domain or collection configuration.
- Index mapping conflicts.
- Invalid document structure.
- Cluster health problems.
- Write throttling.
- Insufficient indexing capacity.
- VPC connectivity problems.

Inspect cluster health:

```bash
curl -X GET \
    "https://search-example-domain.region.es.amazonaws.com/_cluster/health?pretty"
```

Inspect index statistics:

```bash
curl -X GET \
    "https://search-example-domain.region.es.amazonaws.com/orders-*/_stats?pretty"
```

Operational recommendations:

- Monitor cluster health and indexing pressure.
- Review rejected indexing requests.
- Use compatible document mappings.
- Avoid uncontrolled dynamic mapping.
- Validate document identifiers and timestamp formats.
- Ensure the Firehose role has the required domain or collection permissions.
- Verify network access for VPC-based domains.

### HTTP endpoints

Firehose can deliver records to supported HTTP endpoints.

Common failures include:

- HTTP 4xx responses.
- HTTP 5xx responses.
- Endpoint timeouts.
- Invalid authentication tokens.
- TLS certificate problems.
- Request payload rejection.
- Rate limiting.
- Incorrect endpoint configuration.

HTTP response behavior matters:

| Response category | Typical interpretation | Recommended action |
|---|---|---|
| 2xx | Request accepted | Verify downstream persistence |
| 4xx | Request or authorization rejected | Correct payload or authentication |
| 429 | Rate limit exceeded | Review endpoint capacity and retry behavior |
| 5xx | Server-side failure | Investigate endpoint availability |
| Timeout | Delivery outcome may be uncertain | Check endpoint idempotency and retry behavior |

A successful HTTP response does not necessarily prove that the endpoint durably persisted the data. The endpoint should acknowledge delivery only after the required persistence guarantees are satisfied.

For custom endpoints, implement:

- Idempotent record handling.
- Authentication and token rotation.
- Request-size validation.
- Rate limiting with controlled backpressure.
- Durable persistence before acknowledging.
- Structured error responses.
- Monitoring for request failures and latency.

## Buffering and Delivery Latency

Firehose buffers records before writing them to the destination.

Buffering is controlled by size and interval hints, subject to destination-specific behavior.

A record may be accepted successfully but not appear immediately in the destination because the buffer has not yet been flushed.

### Buffering configuration

An illustrative Terraform configuration for an extended S3 destination:

```hcl
resource "aws_kinesis_firehose_delivery_stream" "orders" {
  name        = "orders-delivery-stream"
  destination = "extended_s3"

  extended_s3_configuration {
    role_arn   = aws_iam_role.firehose.arn
    bucket_arn = aws_s3_bucket.delivery.arn

    buffering_size     = 5
    buffering_interval = 60

    compression_format = "GZIP"

    prefix = "orders/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/"

    error_output_prefix = "errors/!{firehose:error-output-type}/"
  }
}
```

Buffering values are hints, not exact delivery schedules. Firehose may deliver earlier or later depending on destination behavior and service constraints.

### Buffer size versus interval

| Configuration | Increasing the value | Trade-off |
|---|---|---|
| Buffer size | Larger delivery batches | Fewer objects or requests, potentially higher latency |
| Buffer interval | Longer buffering period | More batching, slower delivery |

For low-volume streams, the interval threshold may determine delivery timing because the size threshold is not reached.

For high-volume streams, the size threshold may be reached frequently.

### Choosing buffering settings

Consider:

- Destination request limits.
- Expected event volume.
- Object size requirements.
- Consumer latency requirements.
- Compression overhead.
- Downstream processing frequency.
- Cost of small objects or frequent requests.

Do not reduce buffering intervals blindly to solve missing-record symptoms. First verify whether the records were accepted and whether delivery is actually failing.

## Retry Behavior and Failed Record Recovery

Firehose automatically retries certain delivery failures. Retry behavior and duration depend on the destination and configuration.

Transient failures may recover without application intervention. Persistent failures can cause records to remain undelivered until recovery, expiry, or backup handling applies.

### Transient versus permanent failures

| Failure | Retry suitability | Action |
|---|---|---|
| Temporary destination outage | Retry | Restore destination availability |
| Temporary throttling | Retry | Reduce pressure or increase capacity |
| Invalid record format | Retry will not fix it | Correct transformation or producer schema |
| Access denied | Retry will not fix it | Correct IAM or resource policy |
| Missing destination resource | Retry will not fix it | Restore or correct the resource |
| KMS authorization failure | Retry will not fix it | Correct key policy or permissions |

### Delivery backup and recovery

For supported destinations, configure S3 backup to preserve records that cannot be delivered.

A recovery workflow should:

1. Identify the affected time range.
2. Inspect Firehose error logs and delivery metrics.
3. Locate the relevant backup objects.
4. Determine whether the backup contains original or transformed records.
5. Identify the failure category.
6. Correct the destination or transformation problem.
7. Validate the recovered data format.
8. Replay records through a controlled process.
9. Verify record counts and business-level completeness.

Do not replay backup records directly into production without understanding their format and whether they have already been delivered.

### Avoid duplicate processing during recovery

A delivery failure can have an uncertain outcome when the destination accepted a request but Firehose did not receive a successful acknowledgment.

Replaying the record may therefore create duplicates.

Use stable application event identifiers and idempotent downstream writes.

For example, PostgreSQL can enforce event uniqueness:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type TEXT NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A consumer can use an insert with conflict handling:

```sql
INSERT INTO processed_events (event_id, event_type)
VALUES (%s, %s)
ON CONFLICT (event_id) DO NOTHING;
```

For business operations, the deduplication record and associated business update should be committed in the same transaction.

## Networking and VPC Connectivity

Firehose delivery streams configured for VPC destinations require correct networking, security group, subnet, and endpoint configuration.

Failures may occur even when the destination service itself is healthy.

### Common network failure points

- Incorrect subnet selection.
- Security groups blocking required traffic.
- Network ACL restrictions.
- Incorrect route tables.
- DNS resolution failures.
- Missing VPC endpoints where required.
- Destination resources inaccessible from the configured network.
- Incorrect endpoint or port configuration.

### Troubleshooting checklist

| Component | What to verify |
|---|---|
| Subnets | Correct VPC and subnet selection |
| Security groups | Required outbound and destination inbound traffic |
| Network ACLs | Return traffic and service ports |
| Route tables | Valid route to the destination |
| DNS | Correct endpoint resolution |
| VPC endpoints | Correct endpoint and policy, when applicable |
| Destination | Correct endpoint, port, and network accessibility |

For VPC-based OpenSearch domains, verify that the domain is reachable from the configured Firehose network path.

Do not assume that a successful connection from an application running in a different subnet proves that Firehose has equivalent network access.

## KMS and Encryption Failures

Firehose supports encryption for data at rest and can deliver to destinations encrypted with customer-managed KMS keys.

A KMS configuration problem can prevent successful delivery even when S3 or another destination is available.

### Common KMS failures

- The Firehose role lacks required KMS permissions.
- The key policy does not allow the Firehose role.
- The key is disabled.
- The key is pending deletion.
- The configured key ARN is incorrect.
- Cross-account key access is not configured correctly.
- Encryption context or grant restrictions prevent access.

Inspect the key:

```bash
aws kms describe-key \
    --key-id alias/firehose-delivery-key
```

Inspect key policy:

```bash
aws kms get-key-policy \
    --key-id alias/firehose-delivery-key \
    --policy-name default
```

The exact required KMS actions depend on the encryption configuration and destination. Grant only the permissions required by the documented Firehose integration.

### Production recommendations

- Prefer customer-managed keys when centralized key governance is required.
- Restrict key usage to the required Firehose role and destination context.
- Monitor KMS authorization failures.
- Review key rotation and deletion policies.
- Test cross-account delivery before production deployment.
- Avoid disabling or scheduling deletion of keys that protect active delivery pipelines.

## Monitoring and Alerting

A production Firehose pipeline needs monitoring across ingestion, transformation, delivery, and backup.

Monitoring only incoming records is insufficient because records can be accepted while destination delivery is failing.

### Recommended metrics

| Metric | Purpose | Alert condition |
|---|---|---|
| `IncomingRecords` | Producer traffic | Unexpected drop or interruption |
| `IncomingBytes` | Ingestion volume | Unexpected traffic change |
| `DeliveryToS3.DataFreshness` | S3 delivery age | Exceeds delivery SLO |
| `DeliveryToS3.Success` | S3 delivery success | Sustained degradation |
| `DeliveryToS3.Records` | Delivered record count | Delivery falls behind ingestion |
| `ExecuteProcessing.Failures` | Transformation failures | Any sustained increase |
| `ExecuteProcessing.Duration` | Transformation latency | Approaches configured timeout |
| `ThrottledRecords` | Throttling behavior | Sustained non-zero values |
| Destination-specific failure metrics | Destination delivery health | Errors exceed operational threshold |

Some metrics are destination-specific. For non-S3 destinations, use the relevant destination delivery metrics rather than assuming that S3 metric names apply.

### CloudWatch alarm example

The following Terraform example monitors S3 delivery freshness:

```hcl
resource "aws_cloudwatch_metric_alarm" "firehose_delivery_freshness" {
  alarm_name          = "orders-firehose-delivery-freshness"
  alarm_description   = "Firehose delivery freshness exceeds the expected threshold."
  namespace           = "AWS/Firehose"
  metric_name         = "DeliveryToS3.DataFreshness"
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 2
  datapoints_to_alarm = 2
  threshold           = 900
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    DeliveryStreamName = "orders-delivery-stream"
  }

  treat_missing_data = "notBreaching"
}
```

The threshold is illustrative. Set it according to the delivery latency SLO and expected buffering behavior.

For production, connect alarms to an SNS topic or an incident-management integration.

### Operational dashboards

A useful dashboard should show:

- Incoming record volume.
- Incoming byte volume.
- Delivered record volume.
- Delivery freshness.
- Transformation success and failure.
- Lambda duration and throttles.
- Destination-specific errors.
- Backup object creation.
- Destination service health.

Correlate metrics across the same time window. A drop in delivered records is more meaningful when compared with incoming volume and destination error metrics.

### Missing metrics and low traffic

Some metrics may not be emitted continuously, especially when a stream is idle.

Configure CloudWatch alarms with appropriate missing-data behavior. Do not automatically interpret missing metrics as a successful delivery pipeline.

Use producer-side heartbeats or synthetic test events when continuous delivery verification is required.

## Production Troubleshooting Runbook

Use the following sequence during an incident.

### Step 1: Establish the failure scope

Determine:

- Which delivery stream is affected?
- Which destination is configured?
- When did the issue begin?
- Are all records affected or only specific record types?
- Are producers still submitting records?
- Is the issue isolated to one AWS Region or account?

### Step 2: Verify ingestion

Check:

- `IncomingRecords`
- `IncomingBytes`
- Producer API responses.
- Producer-side retry and error logs.
- Application event identifiers.

If ingestion has stopped, investigate producer connectivity, authentication, and request validity.

### Step 3: Verify destination delivery

Check:

- Destination-specific delivery metrics.
- Delivery freshness.
- Firehose error logs.
- Destination health.
- Destination capacity and throttling.

If ingestion continues but delivery freshness increases, focus on transformation, destination, and networking.

### Step 4: Check transformation

If Lambda transformation is enabled:

- Inspect Lambda errors and duration.
- Check throttles and concurrency.
- Verify the returned response structure.
- Inspect failed-record backup output.
- Validate schema and payload sizes.

### Step 5: Verify permissions and encryption

Inspect:

- Firehose execution role.
- IAM trust relationship.
- Destination resource policy.
- S3 bucket policy.
- KMS key policy.
- CloudWatch logging permissions.

### Step 6: Inspect backup records

Check the configured S3 backup and error prefixes.

Determine whether records are:

- Original input records.
- Transformed records.
- Records rejected during transformation.
- Records that could not be delivered to the destination.

### Step 7: Restore delivery

Correct the underlying problem before attempting recovery.

Examples:

- Restore destination availability.
- Increase destination capacity.
- Correct IAM permissions.
- Fix transformation code.
- Restore KMS access.
- Correct network configuration.

### Step 8: Validate recovery

Verify:

- Delivery freshness returns to normal.
- Destination delivery metrics recover.
- Backup creation stops increasing unexpectedly.
- Record counts are consistent.
- Downstream consumers can read delivered objects.
- No unexpected duplicates or malformed records exist.

### Incident decision flow

```mermaid
flowchart TD
    A[Delivery issue reported] --> B{Incoming records present?}
    B -->|No| C[Investigate producer ingestion]
    B -->|Yes| D{Delivery freshness increasing?}
    D -->|No| E[Check destination data and monitoring]
    D -->|Yes| F{Transformation enabled?}
    F -->|Yes| G[Inspect Lambda errors and duration]
    F -->|No| H[Inspect destination delivery errors]
    G --> I{Transformation healthy?}
    I -->|No| J[Fix Lambda configuration or code]
    I -->|Yes| H
    H --> K{IAM or KMS failure?}
    K -->|Yes| L[Fix role, policy, or key access]
    K -->|No| M[Inspect destination health and networking]
    J --> N[Validate delivery recovery]
    L --> N
    M --> N
    C --> N
    E --> N
```

## Reliability and Architecture Best Practices

### Separate ingestion from downstream processing

Use Firehose when managed delivery and buffering are more important than application-controlled stream consumption.

For more complex processing, use a separate architecture:

```mermaid
flowchart LR
    A[Backend Services] --> B[Amazon Kinesis Data Streams]
    B --> C[Stream Consumers]
    C --> D[Business Processing]
    B --> E[Firehose]
    E --> F[S3 Data Lake]
    D --> G[PostgreSQL or Service APIs]
```

This separates operational event processing from analytical data delivery.

Kinesis Data Streams and Firehose serve different purposes:

| Capability | Kinesis Data Streams | Firehose |
|---|---|---|
| Primary purpose | Real-time stream processing | Managed data delivery |
| Consumer management | Application-managed or enhanced fan-out | Managed destination delivery |
| Checkpointing | Consumer responsibility or KCL | Managed internally |
| Destination control | Application-defined | Supported destination integrations |
| Replay | Within stream retention | Depends on retained source or backups |
| Transformation | Consumer application | Optional Lambda processing |
| Delivery model | Consumer-controlled | Managed buffering and delivery |

### Make downstream processing idempotent

Even when Firehose handles retries, downstream systems should tolerate duplicate data.

Use:

- Stable event identifiers.
- Unique constraints.
- Idempotent upserts.
- Deterministic object keys where appropriate.
- Replay-safe transformations.
- Version-aware updates for ordered business events.

Do not use timestamps alone as unique event identifiers.

### Design for destination backpressure

A destination may become slower than the incoming data rate.

Production systems should:

- Monitor destination capacity.
- Track delivery freshness.
- Avoid unnecessary transformation work.
- Configure backup paths.
- Scale destination resources before sustained saturation.
- Test recovery after destination outages.

### Keep transformations lightweight

Avoid treating Firehose transformation Lambda as a general-purpose workflow engine.

Use it for bounded record-level operations. Move complex enrichment, multi-service orchestration, and long-running processing into dedicated consumers or workflow systems.

### Use explicit schemas

Define and validate event schemas at producer boundaries.

For example, a backend event might use:

```json
{
  "event_id": "2fbbeb4b-4b89-4c7e-a3c8-4d7cbf02a5c9",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-23T10:30:00Z",
  "payload": {
    "order_id": "ORD-10025",
    "customer_id": "CUS-9021"
  }
}
```

Schema validation should happen before publishing whenever possible. This prevents malformed events from entering the delivery pipeline.

### Disaster recovery

A reliable recovery strategy should consider:

- S3 backup retention.
- Source event retention.
- Cross-Region replication for critical archives.
- KMS key recovery and access.
- Infrastructure-as-code deployment.
- Replay tooling.
- Destination restoration procedures.
- Verification of record completeness.

S3 backup is not a complete disaster recovery strategy by itself. It must be combined with retention, access controls, and a tested recovery process.

## Security Considerations

Firehose handles potentially sensitive application and business data.

Apply the following controls:

- Use dedicated IAM roles for each delivery stream.
- Scope destination permissions to required resources.
- Enable encryption at rest.
- Use TLS for supported network delivery paths.
- Restrict access to backup buckets.
- Enable S3 Block Public Access.
- Apply lifecycle policies to backup data.
- Avoid logging sensitive payloads.
- Protect transformation Lambda environment variables and secrets.
- Use Secrets Manager or another approved secret-management mechanism for destination credentials.
- Enable CloudTrail for relevant control-plane auditing.
- Review cross-account trust relationships.

### Protect backup data

Failed delivery records can contain the same sensitive data as successful records.

Apply equivalent controls to:

- Primary destination data.
- Transformation failure output.
- Delivery failure backup.
- CloudWatch logs.
- Replay staging locations.

Do not assume that error prefixes contain harmless diagnostic information.

## Cost Considerations

Firehose costs depend on ingestion volume, destination type, optional processing, data format conversion, and related AWS services.

Important cost drivers include:

| Cost area | Engineering consideration |
|---|---|
| Data ingestion | Avoid publishing unnecessary or duplicate records |
| Data transformation | Keep Lambda execution efficient |
| S3 storage | Use compression and lifecycle policies |
| Small objects | Tune buffering to avoid excessive object creation |
| Destination requests | Reduce unnecessary delivery operations |
| CloudWatch | Control log volume and retention |
| KMS | Consider request volume and key configuration |
| Cross-Region transfer | Account for replication and data transfer |

Cost optimization should not compromise delivery reliability or recovery capability.

For example, increasing the buffering interval can reduce the number of S3 objects but may increase delivery latency. Choose settings based on the application's delivery SLO.

## Common Mistakes and Interview Traps

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Treating an active stream as a healthy stream | Active status does not prove destination delivery success | Monitor delivery metrics and freshness |
| Investigating only producer logs | Producers may successfully submit records while delivery fails | Inspect Firehose and destination metrics |
| Assuming all failures are retried forever | Retry behavior depends on destination and configuration | Understand destination-specific retry and backup behavior |
| Increasing buffer intervals to fix delivery failures | Buffering changes do not repair permissions or destination errors | Identify the failing stage first |
| Ignoring transformation response validation | Invalid Lambda output can prevent successful processing | Validate every returned record |
| Using broad IAM permissions | Increases security exposure | Apply least privilege |
| Assuming S3 backup contains transformed records | Backup representation depends on configuration | Verify backup mode and record format |
| Replaying all backup objects blindly | Can introduce duplicates or malformed data | Use controlled, idempotent replay |
| Ignoring destination throttling | Backlog and delivery freshness can increase | Monitor destination capacity and throttling |
| Treating successful HTTP delivery as durable persistence | Endpoint acknowledgment may precede actual storage | Require durable acknowledgment and idempotency |

### Interview questions

**Why can Firehose accept records while destination delivery fails?**

Ingestion and delivery are separate stages. Firehose can accept producer requests and buffer records successfully while encountering IAM, KMS, networking, transformation, or destination errors later.

**Does an active Firehose delivery stream guarantee successful delivery?**

No. Stream status describes the delivery stream resource, not the success of every destination write. Delivery metrics, freshness, error logs, and destination health must be monitored separately.

**What is the purpose of Firehose buffering?**

Buffering groups incoming records before delivery. It reduces small writes and destination request overhead, but introduces a latency trade-off.

**How should transformation failures be handled?**

Validate the Lambda response contract, monitor invocation errors and duration, preserve failed records through configured backup handling, and correct the transformation before replaying affected data.

**Can Firehose guarantee exactly-once delivery to a destination?**

Do not design downstream systems around an exactly-once assumption. Retries and uncertain delivery outcomes can create duplicates. Use stable event identifiers and idempotent destination writes.

**How does Firehose differ from Kinesis Data Streams?**

Kinesis Data Streams provides a stream that applications consume and process. Firehose is a managed delivery service that buffers and writes records to supported destinations.

**What does increasing `DeliveryToS3.DataFreshness` indicate?**

It indicates that the age of records being delivered to S3 is increasing. Investigate destination availability, throttling, transformation latency, and delivery errors.

**Why is S3 backup important for Firehose?**

It provides a recovery path for records that cannot be delivered or for configured source-record backup. Its usefulness depends on backup mode, retention, permissions, and tested replay procedures.

## Key Takeaways

- Separate ingestion, transformation, and destination delivery failures before troubleshooting; successful ingestion does not guarantee successful delivery.
- Monitor destination-specific delivery metrics, especially delivery freshness, errors, and transformation failures.
- Verify IAM, KMS, destination configuration, and VPC connectivity before changing buffering or retry settings.
- Configure and test S3 backup and recovery workflows, including controlled replay and downstream idempotency.
- Treat Firehose as a managed delivery service, not an exactly-once processing system; design consumers to tolerate duplicate records.