# 13- Production Diagnostic Commands

## Overview

Amazon Kinesis Data Streams and Amazon Data Firehose are commonly used to build event-driven backend systems, streaming pipelines, and data ingestion architectures.

Production incidents involving Kinesis can originate from producers, stream capacity, shard distribution, consumers, IAM policies, KMS encryption, Lambda event source mappings, or Firehose destination delivery.

Diagnosing these incidents requires more than checking whether a stream is active. Engineers must correlate service configuration, CloudWatch metrics, application logs, consumer progress, and destination health.

This document provides practical AWS CLI, CloudWatch, Python, and SQL commands for investigating Kinesis production issues.

The commands are organized around operational workflows:

- Inspecting AWS resources and configuration.
- Diagnosing ingestion and throttling.
- Investigating shard distribution and consumer lag.
- Troubleshooting Lambda consumers.
- Diagnosing Firehose delivery failures.
- Inspecting IAM, KMS, and networking.
- Validating recovery and data completeness.

## Diagnostic Environment

### Required tools

| Tool | Purpose |
|---|---|
| AWS CLI v2 | Inspect and manage AWS resources |
| `jq` | Parse JSON responses |
| CloudWatch | Inspect metrics, alarms, and logs |
| Python and Boto3 | Programmatic diagnostics |
| PostgreSQL client | Validate downstream persistence |
| `curl` | Test supported HTTP endpoints |
| Terraform | Inspect infrastructure configuration |

Verify the AWS CLI installation:

```bash
aws --version
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

Inspect the configured region:

```bash
aws configure get region
```

Set the target region for subsequent commands:

```bash
export AWS_REGION="ap-south-1"
export AWS_DEFAULT_REGION="$AWS_REGION"
```

Set commonly used resource identifiers:

```bash
export STREAM_NAME="orders-stream"
export FIREHOSE_STREAM="orders-delivery-stream"
export FUNCTION_NAME="orders-stream-consumer"
export AWS_REGION="ap-south-1"
```

For production environments, explicitly specify the account, role, and region rather than relying on an ambiguous local AWS CLI profile.

### Use an explicit AWS profile

```bash
aws sts get-caller-identity \
    --profile production \
    --region ap-south-1
```

For repeatable incident-response scripts:

```bash
export AWS_PROFILE="production"
export AWS_REGION="ap-south-1"
```

Avoid embedding long-lived AWS access keys in scripts, shell history, CI/CD configuration, or diagnostic output.

### Verify required permissions

The diagnostic identity may need permissions for:

- `kinesis:DescribeStreamSummary`
- `kinesis:ListShards`
- `kinesis:DescribeStreamConsumer`
- `kinesis:DescribeLimits`
- `firehose:DescribeDeliveryStream`
- `lambda:GetFunctionConfiguration`
- `lambda:GetEventSourceMapping`
- `cloudwatch:GetMetricData`
- `cloudwatch:DescribeAlarms`
- `logs:FilterLogEvents`
- `iam:GetRole`
- `iam:ListAttachedRolePolicies`
- `kms:DescribeKey`

Additional permissions may be necessary for destination-specific diagnostics.

Use a read-only incident-response role where possible. Separate diagnostic permissions from permissions that modify production infrastructure.

## Kinesis Data Streams Resource Inspection

### List streams

List all streams visible in the configured region:

```bash
aws kinesis list-streams
```

Inspect a specific stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME"
```

This provides important resource information, including:

- Stream ARN.
- Stream status.
- Stream mode.
- Open shard count.
- Retention period.
- Encryption type.
- Stream creation timestamp.

### Inspect detailed stream configuration

```bash
aws kinesis describe-stream \
    --stream-name "$STREAM_NAME"
```

For a more focused response:

```bash
aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --query 'StreamDescriptionSummary.{
        Name:StreamName,
        Status:StreamStatus,
        Mode:StreamModeDetails.StreamMode,
        Shards:OpenShardCount,
        RetentionHours:RetentionPeriodHours,
        Encryption:EncryptionType,
        ARN:StreamARN
    }'
```

### Check stream status

```bash
aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --query 'StreamDescriptionSummary.StreamStatus'
```

| Status | Meaning | Operational action |
|---|---|---|
| `ACTIVE` | Stream is operational | Continue checking metrics and consumers |
| `CREATING` | Stream creation is in progress | Wait and monitor provisioning |
| `UPDATING` | Stream configuration is changing | Inspect the update operation |
| `DELETING` | Stream deletion is in progress | Verify whether deletion is intentional |

An `ACTIVE` stream does not guarantee that producers or consumers are functioning correctly.

### Inspect stream limits

```bash
aws kinesis describe-limits
```

This command provides account-level information about stream capacity limits.

Use it when investigating provisioning failures or account-level constraints.

### Inspect retention configuration

```bash
aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --query 'StreamDescriptionSummary.RetentionPeriodHours'
```

Increase retention when additional replay time is required:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name "$STREAM_NAME" \
    --retention-period-hours 168
```

Retention can be increased up to the service maximum of 365 days.

Decrease retention only after evaluating the impact on consumer recovery and replay requirements:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name "$STREAM_NAME" \
    --retention-period-hours 24
```

Increasing retention does not restore records that have already expired.

## Shard Diagnostics

Shards determine the capacity and ordering boundaries of a Kinesis Data Stream.

A stream can experience throttling even when its total capacity appears sufficient because traffic is unevenly distributed across partition keys.

### List shards

```bash
aws kinesis list-shards \
    --stream-name "$STREAM_NAME"
```

Extract shard identifiers:

```bash
aws kinesis list-shards \
    --stream-name "$STREAM_NAME" \
    --query 'Shards[*].ShardId'
```

Inspect shard hash-key ranges:

```bash
aws kinesis list-shards \
    --stream-name "$STREAM_NAME" \
    --query 'Shards[*].{
        ShardId:ShardId,
        StartingHashKey:HashKeyRange.StartingHashKey,
        EndingHashKey:HashKeyRange.EndingHashKey,
        StartingSequenceNumber:SequenceNumberRange.StartingSequenceNumber,
        EndingSequenceNumber:SequenceNumberRange.EndingSequenceNumber
    }'
```

Shard hash-key ranges help identify how partition keys are mapped to shards.

### Count open shards

```bash
aws kinesis list-shards \
    --stream-name "$STREAM_NAME" \
    --query 'length(Shards[?SequenceNumberRange.EndingSequenceNumber == `null`])'
```

This is useful when checking the currently open shard count after resharding.

### Inspect shard iterator

A shard iterator identifies a position from which records can be read.

Example:

```bash
aws kinesis get-shard-iterator \
    --stream-name "$STREAM_NAME" \
    --shard-id "shardId-000000000000" \
    --shard-iterator-type TRIM_HORIZON
```

Supported iterator types include:

| Iterator type | Purpose |
|---|---|
| `TRIM_HORIZON` | Read from the oldest available record |
| `LATEST` | Read records arriving after iterator creation |
| `AT_SEQUENCE_NUMBER` | Start at a specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Start after a specified sequence number |
| `AT_TIMESTAMP` | Start at a specified timestamp |

A shard iterator is temporary and expires. Retrieve a new iterator when required.

### Read records from a shard

First obtain an iterator:

```bash
ITERATOR=$(
    aws kinesis get-shard-iterator \
        --stream-name "$STREAM_NAME" \
        --shard-id "shardId-000000000000" \
        --shard-iterator-type TRIM_HORIZON \
        --query 'ShardIterator' \
        --output text
)
```

Read records:

```bash
aws kinesis get-records \
    --shard-iterator "$ITERATOR" \
    --limit 100
```

The response contains a new shard iterator. Use that iterator for subsequent reads.

This is useful for controlled inspection, but avoid using production consumers' positions or reading sensitive payloads unnecessarily.

`GetRecords` has per-shard throughput limits. Diagnostic reads consume read capacity and can interfere with shared-throughput consumers.

### Inspect record metadata without exposing payloads

```bash
aws kinesis get-records \
    --shard-iterator "$ITERATOR" \
    --limit 100 \
    --query '{
        Count:length(Records),
        Records:Records[*].{
            PartitionKey:PartitionKey,
            SequenceNumber:SequenceNumber,
            ApproximateArrivalTimestamp:ApproximateArrivalTimestamp
        },
        MillisBehindLatest:MillisBehindLatest
    }'
```

Use this to inspect record distribution and sequence progression without printing the record data.

## Producer Diagnostics

Producer problems commonly involve throttling, invalid requests, authentication, network failures, and partition-key distribution.

### Test producer permissions

Verify the identity:

```bash
aws sts get-caller-identity
```

Inspect the stream ARN:

```bash
aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --query 'StreamDescriptionSummary.StreamARN'
```

The producer identity requires the appropriate permissions, typically including `kinesis:PutRecord` or `kinesis:PutRecords`.

### Publish a diagnostic record

Use a non-sensitive test event and a dedicated diagnostic partition key:

```bash
aws kinesis put-record \
    --stream-name "$STREAM_NAME" \
    --partition-key "diagnostic-check" \
    --data '{"event_id":"diagnostic-001","event_type":"health.check"}'
```

The CLI expects the record data to be encoded appropriately for the API. For JSON payloads, AWS CLI handles the command input encoding for the request.

Inspect the response:

- `ShardId`
- `SequenceNumber`
- `EncryptionType`, when present

A successful response confirms that the API accepted the record. It does not prove that a downstream consumer processed it.

Avoid repeatedly publishing test events into business streams without a documented cleanup or filtering strategy.

### Inspect producer throttling

Important producer-side exceptions include:

| Exception | Meaning | Action |
|---|---|---|
| `ProvisionedThroughputExceededException` | Shard write capacity exceeded | Review partition-key distribution and capacity |
| `LimitExceededException` | Account or service limit exceeded | Inspect quotas and request limits |
| `ResourceNotFoundException` | Stream does not exist or is inaccessible | Verify stream ARN, account, and region |
| `AccessDeniedException` | IAM authorization failed | Inspect producer role and resource policies |
| `KMSAccessDeniedException` | Encryption access failed | Inspect KMS key policy and role permissions |

### Inspect incoming metrics

CloudWatch namespace:

```text
AWS/Kinesis
```

Important metrics include:

- `IncomingBytes`
- `IncomingRecords`
- `WriteProvisionedThroughputExceeded`
- `PutRecord.Success`
- `PutRecords.Success`
- `PutRecords.FailedRecords`
- `PutRecords.TotalRecords`

Use CloudWatch to determine whether failures are isolated to one producer or affect the entire stream.

### CloudWatch metric query

Retrieve incoming records:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name IncomingRecords \
    --dimensions Name=StreamName,Value="$STREAM_NAME" \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

Inspect write throttling:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Kinesis \
    --metric-name WriteProvisionedThroughputExceeded \
    --dimensions Name=StreamName,Value="$STREAM_NAME" \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

Metric availability and dimensions depend on the stream mode and monitoring configuration.

## Consumer Diagnostics

Consumer failures can result from throttling, application exceptions, checkpointing problems, slow processing, or expired records.

### List registered consumers

```bash
aws kinesis list-stream-consumers \
    --stream-arn "$(
        aws kinesis describe-stream-summary \
            --stream-name "$STREAM_NAME" \
            --query 'StreamDescriptionSummary.StreamARN' \
            --output text
    )"
```

Inspect consumer details:

```bash
aws kinesis describe-stream-consumer \
    --stream-arn "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream" \
    --consumer-name "orders-consumer"
```

For enhanced fan-out consumers, verify:

- Consumer registration status.
- Consumer ARN.
- Consumer name.
- Stream ARN.
- Registration lifecycle.

### Inspect consumer lag

For Kinesis Data Streams, `GetRecords` exposes `MillisBehindLatest`, which indicates how far a read operation is behind the latest available record.

Example:

```bash
aws kinesis get-records \
    --shard-iterator "$ITERATOR" \
    --limit 100 \
    --query '{
        RecordCount:length(Records),
        LagMillis:MillisBehindLatest
    }'
```

For application-level monitoring, track:

- Last successfully processed sequence number.
- Last committed checkpoint.
- Processing duration.
- Records processed per second.
- Retry count.
- Failed record count.

### Monitor consumer metrics

Useful CloudWatch metrics include:

| Metric | Purpose |
|---|---|
| `GetRecords.IteratorAgeMilliseconds` | Age of records returned by a `GetRecords` call |
| `ReadProvisionedThroughputExceeded` | Shared read throughput throttling |
| `SubscribeToShard.RateExceeded` | Enhanced fan-out subscription rate limiting |
| `SubscribeToShard.Success` | Enhanced fan-out subscription success |
| `GetRecords.Success` | Successful read operations |

Do not interpret iterator age as an exact count of pending records. Combine it with application-level processing and checkpoint metrics.

### Inspect KCL worker health

For Kinesis Client Library consumers, inspect:

- Worker registration.
- Lease ownership.
- Lease renewal failures.
- Checkpoint progression.
- Worker shutdown and initialization.
- Processing exceptions.
- DynamoDB lease-table throttling.

KCL uses a DynamoDB lease table to coordinate shard processing. A KCL consumer can fall behind because of lease-table problems even when the stream itself is healthy.

Inspect the lease table:

```bash
aws dynamodb describe-table \
    --table-name "orders-consumer-leases"
```

Inspect recent table metrics:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/DynamoDB \
    --metric-name ThrottledRequests \
    --dimensions Name=TableName,Value=orders-consumer-leases \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

The lease-table name and dimensions depend on the KCL application configuration.

## Lambda Consumer Diagnostics

Lambda can consume Kinesis Data Streams through an event source mapping.

The event source mapping polls the stream, batches records, invokes the function, and manages retry and checkpoint behavior.

### List event source mappings

```bash
aws lambda list-event-source-mappings \
    --function-name "$FUNCTION_NAME"
```

Inspect a specific mapping:

```bash
aws lambda get-event-source-mapping \
    --uuid "EVENT_SOURCE_MAPPING_UUID"
```

Important fields include:

- `State`
- `StateTransitionReason`
- `LastProcessingResult`
- `BatchSize`
- `MaximumBatchingWindowInSeconds`
- `MaximumRetryAttempts`
- `MaximumRecordAgeInSeconds`
- `ParallelizationFactor`
- `BisectBatchOnFunctionError`
- `FunctionResponseTypes`
- `DestinationConfig`

### Inspect mapping status

```bash
aws lambda list-event-source-mappings \
    --function-name "$FUNCTION_NAME" \
    --query 'EventSourceMappings[*].{
        UUID:UUID,
        State:State,
        LastResult:LastProcessingResult,
        BatchSize:BatchSize,
        RetryAttempts:MaximumRetryAttempts,
        RecordAge:MaximumRecordAgeInSeconds,
        Parallelization:ParallelizationFactor
    }'
```

A mapping in `Enabled` state does not guarantee that every batch is being processed successfully.

### Inspect Lambda configuration

```bash
aws lambda get-function-configuration \
    --function-name "$FUNCTION_NAME"
```

Focus on:

- Timeout.
- Memory size.
- Reserved concurrency.
- Execution role.
- Runtime.
- Environment variables.
- VPC configuration.
- Last update status.

### Inspect Lambda logs

Retrieve recent logs:

```bash
aws logs tail \
    "/aws/lambda/$FUNCTION_NAME" \
    --since 1h
```

Follow logs continuously:

```bash
aws logs tail \
    "/aws/lambda/$FUNCTION_NAME" \
    --follow
```

Search for errors:

```bash
aws logs filter-log-events \
    --log-group-name "/aws/lambda/$FUNCTION_NAME" \
    --filter-pattern "ERROR"
```

Avoid logging complete event payloads when they may contain credentials, PII, or confidential business data.

### Inspect Lambda metrics

Useful metrics include:

- `Invocations`
- `Errors`
- `Duration`
- `Throttles`
- `ConcurrentExecutions`
- `IteratorAge`

For a Kinesis event source mapping, iterator age is an important signal of processing lag.

### Inspect Lambda concurrency

```bash
aws lambda get-function-concurrency \
    --function-name "$FUNCTION_NAME"
```

A reserved concurrency limit can constrain processing capacity.

Review event source mapping concurrency settings separately from function-level concurrency.

### Inspect partial batch failure configuration

```bash
aws lambda get-event-source-mapping \
    --uuid "EVENT_SOURCE_MAPPING_UUID" \
    --query '{
        FunctionResponseTypes:FunctionResponseTypes,
        BisectBatchOnFunctionError:BisectBatchOnFunctionError,
        MaximumRetryAttempts:MaximumRetryAttempts,
        MaximumRecordAgeInSeconds:MaximumRecordAgeInSeconds
    }'
```

For partial batch responses, verify that `ReportBatchItemFailures` is enabled.

The function must return failed record sequence numbers in the expected response format. For ordered processing, stop processing after the first failed record in a batch to avoid advancing past an earlier failure.

## Firehose Diagnostics

Firehose handles managed buffering and delivery to supported destinations.

A stream can accept records successfully while delivery to S3, Redshift, OpenSearch, or an HTTP endpoint is failing.

### List delivery streams

```bash
aws firehose list-delivery-streams
```

### Inspect delivery stream configuration

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name "$FIREHOSE_STREAM"
```

Extract the important fields:

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name "$FIREHOSE_STREAM" \
    --query 'DeliveryStreamDescription.{
        Name:DeliveryStreamName,
        Status:DeliveryStreamStatus,
        Type:DeliveryStreamType,
        Version:VersionId,
        Destinations:Destinations
    }'
```

### Inspect S3 destination configuration

```bash
aws firehose describe-delivery-stream \
    --delivery-stream-name "$FIREHOSE_STREAM" \
    --query 'DeliveryStreamDescription.Destinations[*].ExtendedS3DestinationDescription.{
        Bucket:BucketARN,
        Role:RoleARN,
        Prefix:Prefix,
        ErrorPrefix:ErrorOutputPrefix,
        Buffering:BufferingHints,
        Compression:CompressionFormat
    }'
```

The destination structure differs for S3, Redshift, OpenSearch, and HTTP endpoints.

### Inspect Firehose metrics

CloudWatch namespace:

```text
AWS/Firehose
```

For an S3 destination:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Firehose \
    --metric-name DeliveryToS3.DataFreshness \
    --dimensions Name=DeliveryStreamName,Value="$FIREHOSE_STREAM" \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Maximum
```

Inspect incoming records:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Firehose \
    --metric-name IncomingRecords \
    --dimensions Name=DeliveryStreamName,Value="$FIREHOSE_STREAM" \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

Metric names and dimensions are destination-specific. Confirm the metric definition before automating alarms or incident scripts.

### Inspect Firehose error logs

List log groups:

```bash
aws logs describe-log-groups \
    --log-group-name-prefix "/aws/kinesisfirehose/"
```

Inspect recent events:

```bash
aws logs tail \
    "/aws/kinesisfirehose/$FIREHOSE_STREAM" \
    --since 1h
```

The actual log group and stream names depend on the configured error logging destination.

### Inspect S3 backup objects

```bash
aws s3 ls \
    "s3://company-firehose-data/" \
    --recursive
```

Inspect a specific error prefix:

```bash
aws s3 ls \
    "s3://company-firehose-data/errors/" \
    --recursive
```

Inspect bucket encryption:

```bash
aws s3api get-bucket-encryption \
    --bucket company-firehose-data
```

Inspect bucket policy:

```bash
aws s3api get-bucket-policy \
    --bucket company-firehose-data
```

Treat backup objects as potentially sensitive production data.

## CloudWatch Diagnostics

CloudWatch is the primary source for service metrics, alarms, and logs.

### List alarms

```bash
aws cloudwatch describe-alarms
```

Filter alarms by name:

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix "kinesis-"
```

Inspect alarm state:

```bash
aws cloudwatch describe-alarms \
    --state-value ALARM
```

### Inspect metric definitions

Use `list-metrics` to discover metrics and their dimensions:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Kinesis
```

For Firehose:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Firehose
```

For Lambda:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/Lambda
```

Metric discovery can be affected by recent activity and dimension combinations. Do not treat an empty result as proof that the service never emitted a metric.

### Use GetMetricData for multiple metrics

`GetMetricData` is more suitable than separate `GetMetricStatistics` calls when collecting multiple metrics for an incident dashboard or diagnostic script.

Example:

```bash
aws cloudwatch get-metric-data \
    --metric-data-queries '[
      {
        "Id": "incoming",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/Kinesis",
            "MetricName": "IncomingRecords",
            "Dimensions": [
              {
                "Name": "StreamName",
                "Value": "orders-stream"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      },
      {
        "Id": "throttled",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/Kinesis",
            "MetricName": "WriteProvisionedThroughputExceeded",
            "Dimensions": [
              {
                "Name": "StreamName",
                "Value": "orders-stream"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      }
    ]' \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z
```

Use metric statistics appropriate to each metric. For example, record counts generally use `Sum`, while latency or age metrics often require `Maximum` or `Average`.

### Inspect CloudWatch log groups

```bash
aws logs describe-log-groups
```

Search logs across a time range:

```bash
aws logs filter-log-events \
    --log-group-name "/aws/lambda/orders-stream-consumer" \
    --start-time 1795305600000 \
    --filter-pattern "Task timed out"
```

The `start-time` value is Unix epoch time in milliseconds.

### Use CloudWatch Logs Insights

For Lambda errors:

```sql
fields @timestamp, @message
| filter @message like /ERROR|Exception|Task timed out/
| sort @timestamp desc
| limit 100
```

For Lambda duration:

```sql
filter @type = "REPORT"
| fields @timestamp, @duration, @billedDuration, @memorySize, @maxMemoryUsed
| sort @timestamp desc
| limit 50
```

For repeated failures:

```sql
fields @message
| filter @message like /ProcessingFailed|AccessDenied|Throttling/
| stats count(*) as failure_count by bin(5m)
| sort bin(5m) desc
```

Adjust queries to match the actual log format.

## IAM and KMS Diagnostics

Permission failures can affect producers, consumers, Firehose, Lambda, and destination resources.

### Inspect the current identity

```bash
aws sts get-caller-identity
```

### Inspect an IAM role

```bash
aws iam get-role \
    --role-name FirehoseDeliveryRole
```

### List attached policies

```bash
aws iam list-attached-role-policies \
    --role-name FirehoseDeliveryRole
```

### Inspect inline policies

```bash
aws iam list-role-policies \
    --role-name FirehoseDeliveryRole
```

Retrieve a specific inline policy:

```bash
aws iam get-role-policy \
    --role-name FirehoseDeliveryRole \
    --policy-name FirehoseS3Access
```

### Inspect a managed policy

```bash
aws iam get-policy \
    --policy-arn "arn:aws:iam::123456789012:policy/FirehoseDeliveryPolicy"
```

Inspect the default policy version:

```bash
aws iam get-policy-version \
    --policy-arn "arn:aws:iam::123456789012:policy/FirehoseDeliveryPolicy" \
    --version-id "v1"
```

### Inspect KMS key details

```bash
aws kms describe-key \
    --key-id alias/kinesis-stream-key
```

Inspect the key policy:

```bash
aws kms get-key-policy \
    --key-id alias/kinesis-stream-key \
    --policy-name default
```

List grants:

```bash
aws kms list-grants \
    --key-id alias/kinesis-stream-key
```

Inspect key rotation:

```bash
aws kms get-key-rotation-status \
    --key-id alias/kinesis-stream-key
```

A successful `DescribeKey` call does not prove that the application role can use the key. Verify the effective key policy, IAM policy, grants, and encryption context.

## Networking Diagnostics

Networking problems commonly affect Firehose VPC destinations, private OpenSearch domains, and custom HTTP endpoints.

### Inspect VPC configuration

For a Lambda function:

```bash
aws lambda get-function-configuration \
    --function-name "$FUNCTION_NAME" \
    --query 'VpcConfig'
```

For a VPC:

```bash
aws ec2 describe-vpcs
```

Inspect subnets:

```bash
aws ec2 describe-subnets \
    --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect security groups:

```bash
aws ec2 describe-security-groups \
    --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
    --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

### Inspect VPC endpoints

```bash
aws ec2 describe-vpc-endpoints \
    --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Verify endpoint state, service name, subnet associations, and endpoint policy.

### Test DNS resolution

From an EC2 instance, container, or other appropriate diagnostic host:

```bash
nslookup search-example-domain.region.es.amazonaws.com
```

Or:

```bash
dig search-example-domain.region.es.amazonaws.com
```

### Test HTTPS connectivity

```bash
curl -I \
    --connect-timeout 5 \
    --max-time 15 \
    https://search-example-domain.region.es.amazonaws.com
```

A `401` or `403` response may still confirm network connectivity while indicating an authentication or authorization problem.

Do not interpret a successful TCP or TLS connection as proof that Firehose has the same network access. Test from the relevant execution environment and verify service-specific connectivity.

## Data Integrity and Recovery Diagnostics

Successful API calls and delivery metrics do not guarantee business-level data completeness.

Validate record counts, event identifiers, and downstream persistence.

### Compare incoming and processed records

Use a consistent time window and account for:

- Producer retries.
- Duplicate records.
- Consumer retries.
- Intentional filtering.
- Failed-record backup.
- Stream retention.
- Delivery buffering.
- Cross-service metric delays.

Do not directly compare metrics with different semantics or aggregation intervals.

### Inspect PostgreSQL processing records

Example query for a consumer's processing table:

```sql
SELECT
    event_type,
    COUNT(*) AS processed_count,
    MIN(processed_at) AS first_processed,
    MAX(processed_at) AS last_processed
FROM processed_events
WHERE processed_at >= NOW() - INTERVAL '1 hour'
GROUP BY event_type
ORDER BY processed_count DESC;
```

Find duplicate business event identifiers:

```sql
SELECT
    event_id,
    COUNT(*) AS occurrences
FROM processed_events
GROUP BY event_id
HAVING COUNT(*) > 1;
```

This query assumes the schema permits duplicate event identifiers. A primary key or unique constraint would prevent such duplicates in the same table.

### Inspect failed records in S3

List objects:

```bash
aws s3api list-objects-v2 \
    --bucket company-firehose-data \
    --prefix errors/ \
    --query 'Contents[*].{
        Key:Key,
        Size:Size,
        LastModified:LastModified
    }'
```

Inspect object metadata:

```bash
aws s3api head-object \
    --bucket company-firehose-data \
    --key "errors/example-record.json"
```

Download a specific object for controlled analysis:

```bash
aws s3 cp \
    "s3://company-firehose-data/errors/example-record.json" \
    ./example-record.json
```

Validate the format before replay. Firehose backup objects may contain envelopes, metadata, compressed data, or destination-specific error information.

### Validate JSON files

```bash
jq empty example-record.json
```

Inspect a selected event identifier:

```bash
jq -r '.event_id' example-record.json
```

For compressed files, decompress using the corresponding format before parsing.

### Recovery verification checklist

- Confirm the original failure has been corrected.
- Confirm delivery metrics have recovered.
- Identify the exact records requiring replay.
- Preserve original event identifiers.
- Validate record format and schema.
- Use idempotent downstream processing.
- Avoid replaying records already committed successfully.
- Compare expected and actual record counts.
- Record the recovery window and outcome.

## Python Boto3 Diagnostic Utilities

Boto3 can automate read-only checks and produce structured diagnostic output.

### Inspect a stream

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


def describe_stream(stream_name: str, region: str) -> dict:
    client = boto3.client("kinesis", region_name=region)

    try:
        response = client.describe_stream_summary(
            StreamName=stream_name
        )

        summary = response["StreamDescriptionSummary"]

        return {
            "stream_name": summary["StreamName"],
            "status": summary["StreamStatus"],
            "mode": summary.get("StreamModeDetails", {}).get(
                "StreamMode"
            ),
            "open_shards": summary["OpenShardCount"],
            "retention_hours": summary["RetentionPeriodHours"],
            "encryption_type": summary["EncryptionType"],
            "stream_arn": summary["StreamARN"],
        }

    except (BotoCoreError, ClientError) as exc:
        raise RuntimeError(
            f"Unable to inspect stream {stream_name}"
        ) from exc


if __name__ == "__main__":
    result = describe_stream(
        stream_name="orders-stream",
        region="ap-south-1",
    )

    print(result)
```

### List open shards

```python
import boto3


def list_open_shards(stream_name: str, region: str) -> list[dict]:
    client = boto3.client("kinesis", region_name=region)
    paginator = client.get_paginator("list_shards")

    shards = []

    for page in paginator.paginate(StreamName=stream_name):
        for shard in page.get("Shards", []):
            sequence_range = shard["SequenceNumberRange"]

            if sequence_range.get("EndingSequenceNumber") is None:
                shards.append({
                    "shard_id": shard["ShardId"],
                    "starting_hash_key": shard["HashKeyRange"][
                        "StartingHashKey"
                    ],
                    "ending_hash_key": shard["HashKeyRange"][
                        "EndingHashKey"
                    ],
                    "starting_sequence_number": sequence_range[
                        "StartingSequenceNumber"
                    ],
                })

    return shards
```

For large streams, use pagination and consider the service's shard-listing limits. Do not assume a single API response contains every shard.

### Inspect Firehose configuration

```python
import boto3


def describe_firehose(
    delivery_stream_name: str,
    region: str,
) -> dict:
    client = boto3.client("firehose", region_name=region)

    response = client.describe_delivery_stream(
        DeliveryStreamName=delivery_stream_name
    )

    description = response["DeliveryStreamDescription"]

    return {
        "name": description["DeliveryStreamName"],
        "status": description["DeliveryStreamStatus"],
        "type": description["DeliveryStreamType"],
        "version": description["VersionId"],
        "destinations": description.get("Destinations", []),
    }
```

Avoid printing complete destination configurations into shared incident channels because they may expose resource identifiers or sensitive configuration details.

### Inspect CloudWatch metrics

```python
import boto3
from datetime import datetime, timedelta, timezone


def get_stream_metric(
    stream_name: str,
    metric_name: str,
    statistic: str,
    region: str,
) -> list[dict]:
    client = boto3.client("cloudwatch", region_name=region)

    end_time = datetime.now(timezone.utc)
    start_time = end_time - timedelta(hours=1)

    response = client.get_metric_statistics(
        Namespace="AWS/Kinesis",
        MetricName=metric_name,
        Dimensions=[
            {
                "Name": "StreamName",
                "Value": stream_name,
            }
        ],
        StartTime=start_time,
        EndTime=end_time,
        Period=300,
        Statistics=[statistic],
    )

    return sorted(
        response.get("Datapoints", []),
        key=lambda item: item["Timestamp"],
    )
```

Example:

```python
datapoints = get_stream_metric(
    stream_name="orders-stream",
    metric_name="IncomingRecords",
    statistic="Sum",
    region="ap-south-1",
)

for datapoint in datapoints:
    print(datapoint)
```

Metric queries should use the statistic appropriate to the metric and the dimensions actually published by the service.

## Production Incident Diagnostic Workflow

A consistent diagnostic workflow reduces investigation time and prevents unnecessary production changes.

```mermaid
flowchart TD
    A[Production incident] --> B[Identify account, region and resource]
    B --> C[Inspect resource configuration]
    C --> D[Check CloudWatch metrics]
    D --> E{Producer ingestion healthy?}
    E -->|No| F[Investigate producer and IAM]
    E -->|Yes| G{Consumer or delivery progressing?}
    G -->|No| H[Inspect consumer lag or Firehose freshness]
    G -->|Yes| I[Validate downstream data]
    H --> J{Transformation involved?}
    J -->|Yes| K[Inspect Lambda and processing errors]
    J -->|No| L[Inspect destination and networking]
    K --> M[Correct identified failure]
    L --> M
    F --> M
    I --> N[Check completeness and duplicates]
    M --> N
    N --> O[Verify recovery and document incident]
```

### Initial incident checklist

| Check | Command or source | Expected result |
|---|---|---|
| AWS identity | `aws sts get-caller-identity` | Correct account and role |
| Region | `aws configure get region` | Expected production region |
| Stream status | `describe-stream-summary` | `ACTIVE` |
| Stream capacity | `describe-limits`, shard inspection | Within service limits |
| Producer activity | CloudWatch incoming metrics | Expected traffic |
| Producer throttling | `WriteProvisionedThroughputExceeded` | No sustained throttling |
| Consumer progress | Iterator age and application metrics | Within processing SLO |
| Lambda mapping | `get-event-source-mapping` | Enabled and healthy |
| Firehose delivery | Delivery freshness and error logs | Within delivery SLO |
| IAM | Role and policy inspection | Required permissions present |
| KMS | Key and policy inspection | Key usable by service role |
| Destination | Service-specific health checks | Available and accepting writes |
| Data integrity | Database and S3 validation | Expected records present |

### Safe diagnostic practices

Production diagnostics can affect the system being investigated.

Follow these practices:

- Prefer read-only AWS CLI commands.
- Use narrow time windows for log and metric queries.
- Avoid consuming substantial shard read capacity during incidents.
- Do not expose full production payloads in terminal output.
- Avoid publishing repeated test records into business streams.
- Do not modify retention, shard count, or event source mappings without impact analysis.
- Avoid deleting or recreating consumers during an incident without understanding checkpoint implications.
- Preserve error logs and backup objects before cleanup.
- Record command output and timestamps for incident evidence.
- Use approved incident-response roles and audited access.

Commands that modify resources, such as retention changes, resharding, or event source mapping updates, should follow the production change-management process.

## Common Diagnostic Mistakes

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Checking only stream status | An active stream can still have throttling or consumer failures | Inspect metrics and consumer progress |
| Using the wrong AWS region | The command may inspect a different resource or return not found | Specify account, profile, and region |
| Ignoring pagination | Shard or resource listings may be incomplete | Use paginators or CLI pagination |
| Reading records during a production incident without planning | Diagnostic reads consume shared throughput | Prefer metrics and application telemetry |
| Treating iterator age as backlog count | It measures record age, not the number of pending records | Combine it with checkpoint and throughput metrics |
| Comparing unrelated metric periods | Different aggregation windows distort conclusions | Use aligned timestamps and periods |
| Assuming an enabled Lambda mapping is healthy | Function errors and retries can continue | Inspect `LastProcessingResult`, logs, and iterator age |
| Treating successful Firehose ingestion as successful delivery | Destination writes can fail independently | Inspect destination delivery metrics |
| Printing complete payloads | Sensitive information can leak into terminal history and incident reports | Inspect metadata and redact payloads |
| Replaying all backup objects | Already-delivered records may be duplicated | Use event IDs and controlled replay |
| Making configuration changes before collecting evidence | Root-cause evidence can disappear | Capture resource state, metrics, and logs first |

## Key Takeaways

- Confirm AWS account, role, and region before running production diagnostics; incorrect context can lead to misleading results.
- Diagnose ingestion, shard capacity, consumer progress, transformation, and destination delivery as separate stages.
- Use CloudWatch metrics and logs together with resource configuration to identify the actual failure rather than relying on resource status alone.
- Prefer read-only commands, controlled record inspection, and idempotent recovery procedures to minimize incident impact.
- Validate business-level data completeness and duplicate handling after service metrics indicate recovery.