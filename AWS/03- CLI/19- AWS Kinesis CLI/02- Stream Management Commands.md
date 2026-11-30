# 02- Stream Management Commands

## Overview

Amazon Kinesis Data Streams provides AWS CLI commands for managing the lifecycle, configuration, capacity, retention, encryption, monitoring, and registered consumers of a stream.

Stream management is an operational responsibility that directly affects application availability, throughput, data retention, and processing continuity.

The AWS CLI is useful for:

- Creating and deleting streams.
- Inspecting stream status and configuration.
- Managing provisioned shard capacity.
- Switching between provisioned and on-demand modes.
- Configuring record retention.
- Managing server-side encryption.
- Registering enhanced fan-out consumers.
- Configuring enhanced shard-level monitoring.
- Managing resource tags.

For production environments, use Infrastructure as Code as the authoritative resource-management mechanism. AWS CLI commands are particularly useful for inspection, troubleshooting, controlled operational changes, and automation.

## Prerequisites

Install AWS CLI v2 and configure access to the target AWS account.

Verify the installation:

```bash
aws --version
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

Set the Region:

```bash
aws configure set region ap-south-1
```

For commands in this document, the following example configuration is used:

| Parameter | Value |
|---|---|
| Region | `ap-south-1` |
| Stream name | `orders-stream` |
| Initial shard count | `2` |
| AWS account | `111122223333` |
| Consumer name | `orders-analytics` |

Use environment-specific values in actual deployments.

For a named profile:

```bash
aws kinesis list-streams \
  --profile development \
  --region ap-south-1
```

## Stream Lifecycle

A Kinesis stream moves through several states during its lifecycle.

```mermaid
stateDiagram-v2
    [*] --> CREATING
    CREATING --> ACTIVE
    ACTIVE --> UPDATING
    UPDATING --> ACTIVE
    ACTIVE --> DELETING
    DELETING --> [*]
```

| State | Meaning |
|---|---|
| `CREATING` | Stream creation is in progress |
| `ACTIVE` | Stream is available for normal operations |
| `UPDATING` | A configuration or capacity operation is in progress |
| `DELETING` | Stream deletion is in progress |

Some operations are asynchronous. A successful CLI response means AWS accepted the request, not necessarily that the operation has completed.

Always inspect the stream status before performing dependent operations.

## Creating Streams

Kinesis Data Streams supports two capacity modes:

- Provisioned mode: You explicitly configure the number of shards.
- On-demand mode: Kinesis manages stream capacity based on traffic patterns.

### Create a provisioned stream

Create a stream with two shards:

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --shard-count 2 \
  --region ap-south-1
```

The command initiates stream creation.

Check the stream:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

### Create an on-demand stream

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

On-demand mode removes the need to specify an initial shard count.

It is useful when traffic is variable or capacity management should be handled by the service.

### Wait for stream activation

Stream creation is asynchronous. Use the AWS CLI waiter:

```bash
aws kinesis wait stream-exists \
  --stream-name orders-stream \
  --region ap-south-1
```

The waiter polls the stream until it reaches the active state or the waiter times out.

For deployment automation, verify the final state explicitly:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.StreamStatus' \
  --output text \
  --region ap-south-1
```

Expected result:

```text
ACTIVE
```

### Create stream using JSON input

For repeatable automation, use a JSON input file.

`create-stream.json`:

```json
{
  "StreamName": "orders-stream",
  "ShardCount": 2,
  "StreamModeDetails": {
    "StreamMode": "PROVISIONED"
  }
}
```

Execute:

```bash
aws kinesis create-stream \
  --cli-input-json file://create-stream.json \
  --region ap-south-1
```

For on-demand mode, use:

```json
{
  "StreamName": "orders-stream",
  "StreamModeDetails": {
    "StreamMode": "ON_DEMAND"
  }
}
```

## Listing Streams

List streams in the configured Region:

```bash
aws kinesis list-streams \
  --region ap-south-1
```

Example response:

```json
{
  "StreamNames": [
    "orders-stream",
    "payments-stream",
    "analytics-stream"
  ],
  "HasMoreStreams": false
}
```

### Extract stream names

```bash
aws kinesis list-streams \
  --query 'StreamNames' \
  --output json \
  --region ap-south-1
```

### List streams with a named profile

```bash
aws kinesis list-streams \
  --profile production \
  --region ap-south-1
```

The CLI automatically handles pagination for normal paginated commands unless pagination is disabled.

Do not assume that one response represents every stream in an account when working directly with low-level API responses or disabling pagination.

## Describing Streams

Stream description commands provide information about stream configuration and operational state.

### Describe stream summary

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

The summary includes information such as:

- Stream ARN.
- Stream status.
- Stream mode.
- Retention period.
- Encryption configuration.
- Open shard count.
- Enhanced monitoring configuration.
- Creation timestamp.

### Extract specific fields

Retrieve the stream ARN:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.StreamARN' \
  --output text \
  --region ap-south-1
```

Retrieve the stream status:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.StreamStatus' \
  --output text \
  --region ap-south-1
```

Retrieve the stream mode:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.StreamModeDetails.StreamMode' \
  --output text \
  --region ap-south-1
```

### Describe stream details

```bash
aws kinesis describe-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

This operation returns detailed stream information, including shard descriptions.

Use the summary operation when shard-level details are unnecessary.

## Managing Shards

A shard is the fundamental throughput and ordering unit of a provisioned Kinesis stream.

Each shard supports:

- Write throughput of up to 1 MB per second or 1,000 records per second.
- Shared read throughput of up to 2 MB per second.
- Up to five `GetRecords` transactions per second for shared-throughput reads.

These are per-shard service limits. Actual application throughput also depends on partition-key distribution, record sizes, consumer behavior, and applicable service quotas.

### List shards

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1
```

Example response:

```json
{
  "Shards": [
    {
      "ShardId": "shardId-000000000000",
      "HashKeyRange": {
        "StartingHashKey": "0",
        "EndingHashKey": "170141183460469231731687303715884105727"
      },
      "SequenceNumberRange": {
        "StartingSequenceNumber": "496..."
      }
    }
  ]
}
```

A shard contains:

- A shard identifier.
- A hash key range.
- A sequence number range.

The hash key range determines which partition keys map to the shard.

### Count shards

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --query 'length(Shards)' \
  --output text \
  --region ap-south-1
```

For large streams, use the API's pagination behavior correctly. Avoid interpreting a single low-level paginated response as the complete shard count.

### Update shard count

Provisioned streams allow explicit shard capacity management.

Increase the shard count:

```bash
aws kinesis update-shard-count \
  --stream-name orders-stream \
  --target-shard-count 4 \
  --scaling-type UNIFORM_SCALING \
  --region ap-south-1
```

The command requests uniform scaling to four shards.

Check the operation:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

The stream may temporarily enter `UPDATING` state.

### Important scaling considerations

- Shard count affects aggregate write and shared-read capacity.
- A larger shard count does not automatically eliminate hot partition keys.
- Uniform scaling redistributes hash key ranges.
- Scaling operations are subject to service quotas and operational constraints.
- Consumers must handle shard topology changes.
- Existing records remain associated with their original shard history.

Shard splits and merges can create new shard identifiers. Consumers must not assume shard identifiers remain unchanged after scaling.

### Provisioned versus on-demand capacity

| Characteristic | Provisioned | On-demand |
|---|---|---|
| Capacity management | Explicit shard configuration | Managed by AWS |
| Initial capacity | Shard count | No shard count required |
| Scaling | Explicit scaling operations | Automatic capacity adjustment |
| Cost model | Provisioned capacity | On-demand throughput and storage |
| Best suited for | Predictable workloads | Variable workloads |

Choose capacity mode based on traffic characteristics, throughput requirements, cost, and operational ownership.

## Changing Stream Mode

Kinesis supports switching between provisioned and on-demand capacity modes, subject to service restrictions and transition limits.

### Switch to on-demand mode

```bash
aws kinesis update-stream-mode \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

### Switch to provisioned mode

```bash
aws kinesis update-stream-mode \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --stream-mode-details StreamMode=PROVISIONED \
  --region ap-south-1
```

When switching to provisioned mode, shard capacity must be configured through the supported scaling operation.

### Verify stream mode

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.StreamModeDetails.StreamMode' \
  --output text \
  --region ap-south-1
```

### Production considerations

- Review current service restrictions before changing modes.
- Plan for capacity behavior during and after the transition.
- Monitor write and read throttling.
- Evaluate partition-key distribution.
- Avoid frequent mode changes as a substitute for proper capacity planning.
- Validate consumer behavior after the transition.

## Managing Retention Period

Kinesis Data Streams retains records for a configurable period.

The default retention period is 24 hours. Retention can be increased up to 365 days or decreased according to supported service limits.

Retention determines how long consumers can replay records from the stream.

### Increase retention

Increase retention to 72 hours:

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 72 \
  --region ap-south-1
```

### Increase retention to one year

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 8760 \
  --region ap-south-1
```

### Decrease retention

```bash
aws kinesis decrease-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 24 \
  --region ap-south-1
```

Reducing retention can make older records unavailable earlier than expected.

### Verify retention

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.RetentionPeriodHours' \
  --output text \
  --region ap-south-1
```

### Retention planning

Consider:

- Maximum expected consumer downtime.
- Replay and recovery requirements.
- Data reprocessing windows.
- Storage cost.
- Downstream processing capacity.
- Regulatory retention requirements.

Longer Kinesis retention is not a substitute for long-term archival. Use Amazon S3 when records must be retained beyond the stream's operational replay window.

## Managing Stream Encryption

Kinesis Data Streams supports server-side encryption using AWS KMS.

Encryption protects records at rest.

### Enable KMS encryption

```bash
aws kinesis start-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id arn:aws:kms:ap-south-1:111122223333:key/EXAMPLE-KEY-ID \
  --region ap-south-1
```

The key can be an appropriate KMS key identifier, key ARN, alias, or alias ARN.

### Use the AWS-managed Kinesis key

```bash
aws kinesis start-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id alias/aws/kinesis \
  --region ap-south-1
```

### Disable KMS encryption

```bash
aws kinesis stop-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id arn:aws:kms:ap-south-1:111122223333:key/EXAMPLE-KEY-ID \
  --region ap-south-1
```

### Verify encryption

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.EncryptionType' \
  --output text \
  --region ap-south-1
```

### Encryption considerations

- Ensure the KMS key is enabled.
- Configure appropriate KMS key policies.
- Grant required permissions to producers and consumers.
- Monitor KMS authorization failures.
- Avoid disabling or deleting a key while records still depend on it.
- Use customer-managed keys when explicit key-level governance is required.

Encryption at rest does not replace TLS for API communication.

## Managing Enhanced Monitoring

Kinesis provides enhanced shard-level monitoring through CloudWatch.

Basic monitoring provides stream-level metrics. Enhanced monitoring provides additional shard-level visibility.

### Enable enhanced monitoring

Enable selected metrics:

```bash
aws kinesis enable-enhanced-monitoring \
  --stream-name orders-stream \
  --shard-level-metrics \
    IncomingBytes \
    IncomingRecords \
    OutgoingBytes \
    OutgoingRecords \
    WriteProvisionedThroughputExceeded \
    ReadProvisionedThroughputExceeded \
  --region ap-south-1
```

### Disable enhanced monitoring

```bash
aws kinesis disable-enhanced-monitoring \
  --stream-name orders-stream \
  --shard-level-metrics \
    IncomingBytes \
    IncomingRecords \
    OutgoingBytes \
    OutgoingRecords \
  --region ap-south-1
```

### Available metric categories

| Metric | Purpose |
|---|---|
| `IncomingBytes` | Incoming data volume |
| `IncomingRecords` | Incoming record count |
| `OutgoingBytes` | Outgoing data volume |
| `OutgoingRecords` | Outgoing record count |
| `WriteProvisionedThroughputExceeded` | Write throttling |
| `ReadProvisionedThroughputExceeded` | Read throttling |
| `IteratorAgeMilliseconds` | Consumer lag |
| `ALL` | All supported enhanced shard-level metrics |

Enhanced monitoring can increase CloudWatch costs. Enable metrics based on operational requirements rather than enabling every metric without a monitoring plan.

### Verify enhanced monitoring

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --query 'StreamDescriptionSummary.EnhancedMonitoring' \
  --output json \
  --region ap-south-1
```

## Managing Enhanced Fan-Out Consumers

Enhanced fan-out provides dedicated read throughput for registered consumers.

Each registered consumer can receive up to 2 MB per second per shard through its dedicated enhanced fan-out connection.

### Register a consumer

```bash
aws kinesis register-stream-consumer \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --consumer-name orders-analytics \
  --region ap-south-1
```

Consumer registration is asynchronous.

Wait for the consumer to become active before subscribing.

### Describe a consumer

```bash
aws kinesis describe-stream-consumer \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --consumer-name orders-analytics \
  --region ap-south-1
```

The response contains:

- Consumer name.
- Consumer ARN.
- Consumer status.
- Associated stream ARN.
- Registration timestamp.

### List consumers

```bash
aws kinesis list-stream-consumers \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --region ap-south-1
```

### Deregister a consumer

```bash
aws kinesis deregister-stream-consumer \
  --consumer-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream/consumer/orders-analytics:1234567890 \
  --region ap-south-1
```

Use the actual consumer ARN returned by AWS.

### Consumer lifecycle considerations

- Wait for `ACTIVE` before using a registered consumer.
- Handle subscription reconnects.
- Persist processing checkpoints independently.
- Monitor consumer lag.
- Deregister consumers that are no longer required.
- Respect service quotas for registered consumers.

Enhanced fan-out does not automatically provide exactly-once business processing.

## Managing Stream Tags

Tags help organize resources and support cost allocation, automation, and governance.

### Add tags

```bash
aws kinesis add-tags-to-stream \
  --stream-name orders-stream \
  --tags \
    Environment=production \
    Application=orders \
    Owner=platform-team \
  --region ap-south-1
```

### List tags

```bash
aws kinesis list-tags-for-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

### Remove tags

```bash
aws kinesis remove-tags-from-stream \
  --stream-name orders-stream \
  --tag-keys \
    Owner \
    Environment \
  --region ap-south-1
```

Recommended tag structure:

| Tag | Example |
|---|---|
| `Environment` | `production` |
| `Application` | `orders` |
| `Owner` | `platform-team` |
| `CostCenter` | `engineering` |
| `ManagedBy` | `terraform` |

Do not store credentials, secrets, or sensitive personal information in tags.

## Deleting Streams

Stream deletion permanently removes the stream resource and its retained records.

Before deletion:

- Confirm that no producers depend on the stream.
- Confirm that consumers have stopped processing.
- Verify whether enhanced fan-out consumers must be deregistered.
- Check downstream integrations.
- Confirm that required records have been archived or otherwise preserved.
- Ensure the correct AWS account and Region are selected.

### Delete a stream

```bash
aws kinesis delete-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

If registered enhanced fan-out consumers prevent deletion, deregister them first or use the supported consumer-deletion enforcement option:

```bash
aws kinesis delete-stream \
  --stream-name orders-stream \
  --enforce-consumer-deletion \
  --region ap-south-1
```

### Verify deletion

```bash
aws kinesis wait stream-not-exists \
  --stream-name orders-stream \
  --region ap-south-1
```

The stream is unavailable after deletion completes.

Deletion is irreversible. Use IAM restrictions, change approvals, and infrastructure lifecycle controls to protect production streams.

## Operational Command Reference

| Operation | CLI command |
|---|---|
| Create stream | `create-stream` |
| List streams | `list-streams` |
| Describe summary | `describe-stream-summary` |
| Describe details | `describe-stream` |
| Wait for active stream | `wait stream-exists` |
| List shards | `list-shards` |
| Update shard count | `update-shard-count` |
| Change capacity mode | `update-stream-mode` |
| Increase retention | `increase-stream-retention-period` |
| Decrease retention | `decrease-stream-retention-period` |
| Enable encryption | `start-stream-encryption` |
| Disable encryption | `stop-stream-encryption` |
| Enable enhanced monitoring | `enable-enhanced-monitoring` |
| Disable enhanced monitoring | `disable-enhanced-monitoring` |
| Register consumer | `register-stream-consumer` |
| Describe consumer | `describe-stream-consumer` |
| List consumers | `list-stream-consumers` |
| Deregister consumer | `deregister-stream-consumer` |
| Add tags | `add-tags-to-stream` |
| List tags | `list-tags-for-stream` |
| Remove tags | `remove-tags-from-stream` |
| Delete stream | `delete-stream` |

## Automation with AWS CLI

Stream management commands can be integrated into shell scripts and deployment pipelines.

Example Bash script that verifies a stream exists and is active:

```bash
#!/usr/bin/env bash

set -euo pipefail

STREAM_NAME="${KINESIS_STREAM_NAME:?KINESIS_STREAM_NAME is required}"
AWS_REGION="${AWS_REGION:-ap-south-1}"

echo "Checking Kinesis stream: ${STREAM_NAME}"

if ! aws kinesis describe-stream-summary \
    --stream-name "${STREAM_NAME}" \
    --region "${AWS_REGION}" \
    >/dev/null 2>&1; then
    echo "Stream does not exist or cannot be accessed."
    exit 1
fi

STATUS=$(
    aws kinesis describe-stream-summary \
        --stream-name "${STREAM_NAME}" \
        --query 'StreamDescriptionSummary.StreamStatus' \
        --output text \
        --region "${AWS_REGION}"
)

if [[ "${STATUS}" != "ACTIVE" ]]; then
    echo "Stream is not active: ${STATUS}"
    exit 1
fi

echo "Stream is active."
```

The script deliberately distinguishes resource accessibility from stream readiness.

For production deployment, extend validation to include:

- Expected stream mode.
- Expected retention period.
- Encryption configuration.
- Required tags.
- Expected shard capacity.
- Enhanced monitoring configuration.
- Registered consumer requirements.

## Troubleshooting Common Management Errors

| Error or condition | Likely cause | Recommended action |
|---|---|---|
| `ResourceNotFoundException` | Incorrect stream name, account, or Region | Verify identity, Region, and stream ARN |
| `ResourceInUseException` | Conflicting operation or resource transition | Wait for the current operation to finish |
| `LimitExceededException` | Service quota or scaling constraint | Review current quotas and operation limits |
| `AccessDeniedException` | Missing IAM or KMS permission | Inspect identity policy, key policy, and organization controls |
| Stream remains `CREATING` | Creation has not completed | Wait and inspect stream status |
| Stream remains `UPDATING` | Configuration operation is still running | Avoid issuing conflicting updates |
| Consumer is not `ACTIVE` | Registration is incomplete | Poll consumer status |
| Encryption operation fails | KMS key or permissions issue | Verify key state and authorization |
| Stream deletion fails | Registered consumers or dependent operations | Deregister consumers and retry safely |

### Inspect AWS CLI debugging output

For troubleshooting:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --debug
```

Debug output can contain sensitive request metadata and credential-related information.

Do not publish raw debug logs in tickets or shared channels without reviewing and redacting them.

## Production Best Practices

### Resource lifecycle

- Manage long-lived streams through Terraform, CloudFormation, or CDK.
- Use CLI commands primarily for controlled operations and inspection.
- Verify stream status after asynchronous changes.
- Protect deletion and retention changes.
- Maintain consistent resource tags.

### Capacity management

- Choose provisioned or on-demand mode based on traffic patterns.
- Monitor shard-level throttling.
- Analyze partition-key distribution.
- Scale before sustained capacity exhaustion.
- Validate consumers after shard topology changes.

### Retention and recovery

- Set retention based on replay and recovery requirements.
- Archive long-term data to S3.
- Test consumer recovery after extended downtime.
- Document the impact of retention reductions.

### Security

- Use least-privilege IAM policies.
- Restrict stream administration to dedicated roles.
- Enable encryption at rest.
- Protect KMS key lifecycle operations.
- Audit configuration changes through CloudTrail.
- Avoid exposing sensitive information in tags or CLI logs.

### Monitoring and cost

- Monitor incoming and outgoing throughput.
- Track read and write throttling.
- Monitor consumer iterator age.
- Enable enhanced monitoring where shard-level visibility is needed.
- Review retention and monitoring costs.
- Alert on unexpected stream state changes.

## Production Validation Checklist

- [ ] Stream exists in the intended AWS account and Region.
- [ ] Stream status is `ACTIVE`.
- [ ] Capacity mode matches workload requirements.
- [ ] Provisioned shard count is appropriate, where applicable.
- [ ] Partition-key distribution has been evaluated.
- [ ] Retention period meets replay requirements.
- [ ] Encryption is enabled according to security requirements.
- [ ] KMS permissions and key policies are validated.
- [ ] Enhanced monitoring is configured where required.
- [ ] Enhanced fan-out consumers are registered and active where required.
- [ ] Resource tags follow organizational standards.
- [ ] Stream deletion permissions are restricted.
- [ ] Configuration is managed through Infrastructure as Code.
- [ ] Recovery and replay procedures have been tested.

## Key Takeaways

- AWS CLI provides operational commands for managing the complete Kinesis stream lifecycle, including creation, inspection, scaling, encryption, monitoring, and deletion.
- Provisioned streams require explicit shard capacity management, while on-demand streams delegate capacity management to AWS.
- Retention, encryption, and enhanced monitoring changes affect operational behavior, cost, and recovery requirements.
- Enhanced fan-out consumers have an independent registration lifecycle and should be monitored and managed explicitly.
- Use Infrastructure as Code for authoritative production configuration and AWS CLI for controlled operations, validation, and troubleshooting.