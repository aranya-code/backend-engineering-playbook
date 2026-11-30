# 06- Retention and Encryption Commands

## Overview

Amazon Kinesis Data Streams provides configuration options for controlling how long records remain available and how stream data is encrypted.

Two operational areas are particularly important:

- **Data retention:** Determines how long consumers can retrieve records after ingestion.
- **Encryption:** Protects stream data at rest using AWS-owned or customer-managed AWS KMS keys, while TLS protects data in transit.

These configurations affect replay capabilities, disaster recovery, compliance, security, and operating cost.

AWS CLI provides commands to inspect and modify retention settings, enable or disable server-side encryption, and inspect stream encryption configuration.

## Data Retention Fundamentals

### What Is Data Retention?

Kinesis retains records for a configurable period. Consumers can retrieve records while they remain within the stream's retention window.

The default retention period is 24 hours. Kinesis Data Streams supports retention periods from 24 hours up to 365 days.

| Configuration | Retention |
|---|---:|
| Default | 24 hours |
| Minimum | 24 hours |
| Maximum | 365 days |

Retention is important when consumers need to recover from outages, replay events, or process historical records.

### Why Retention Matters

Consider an order-processing stream:

```mermaid
flowchart TD
    A[Order Service] --> B[Kinesis Stream]
    B --> C[Order Consumer]
    C --> D[PostgreSQL]

    C -. Consumer Failure .-> E[Recovery]
    E --> B
    B --> F[Replay Retained Records]
    F --> C
```

If a consumer is unavailable for several hours, retained records can be processed after recovery.

If the outage exceeds the retention period, records that have expired are no longer available through the stream.

Retention should therefore be aligned with:

- Maximum expected consumer outage.
- Recovery-time objectives.
- Replay requirements.
- Regulatory requirements.
- Disaster recovery strategy.
- Storage and retention cost.

## Describe Retention Configuration

### Inspect Stream Summary

Use `describe-stream-summary` to retrieve the configured retention period.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Example response:

```json
{
    "StreamDescriptionSummary": {
        "StreamName": "orders-stream",
        "StreamStatus": "ACTIVE",
        "RetentionPeriodHours": 24,
        "StreamModeDetails": {
            "StreamMode": "PROVISIONED"
        }
    }
}
```

Retrieve only the retention period:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.RetentionPeriodHours' \
    --output text
```

### Inspect Detailed Stream Configuration

```bash
aws kinesis describe-stream \
    --stream-name orders-stream \
    --region ap-south-1
```

The response includes stream metadata and shard information.

For routine operational checks, prefer `describe-stream-summary` because it returns a smaller response.

## Increase Retention Period

### IncreaseStreamRetentionPeriod

Use `increase-stream-retention-period` to extend the period for which records remain available.

For example, increase retention from 24 hours to 72 hours:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-stream \
    --retention-period-hours 72 \
    --region ap-south-1
```

Increase retention to 30 days:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-stream \
    --retention-period-hours 720 \
    --region ap-south-1
```

Increase retention to the maximum supported period:

```bash
aws kinesis increase-stream-retention-period \
    --stream-name orders-stream \
    --retention-period-hours 8760 \
    --region ap-south-1
```

### When to Increase Retention

Use a longer retention period when:

- Consumers may experience extended outages.
- Historical event replay is required.
- Downstream systems need recovery time.
- Operational incidents require reprocessing.
- Compliance requirements demand a longer stream availability window.

Increasing retention does not replace a dedicated archival strategy.

For long-term storage, use a durable archive such as Amazon S3.

### Verify the Change

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.{Status:StreamStatus,RetentionHours:RetentionPeriodHours}'
```

Verify the resulting configuration after the update operation.

## Decrease Retention Period

### DecreaseStreamRetentionPeriod

Use `decrease-stream-retention-period` to reduce the configured retention window.

For example, reduce retention to 24 hours:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-stream \
    --retention-period-hours 24 \
    --region ap-south-1
```

Reduce retention to 48 hours:

```bash
aws kinesis decrease-stream-retention-period \
    --stream-name orders-stream \
    --retention-period-hours 48 \
    --region ap-south-1
```

### Production Risks

Reducing retention can make older records unavailable.

Before decreasing retention:

- Confirm consumer lag is within acceptable limits.
- Check whether any consumer depends on historical replay.
- Review incident recovery requirements.
- Verify that required records have been archived.
- Confirm compliance and data-retention policies.
- Communicate the change to downstream application owners.

Do not reduce retention simply to lower storage costs without understanding the recovery impact.

## Retention and Consumer Recovery

### Retention Window vs Consumer Lag

Consumer lag represents how far behind the latest records a consumer is.

The retention window defines how long those records remain available.

A consumer can recover only while the required records remain retained.

Example:

| Scenario | Retention | Consumer outage | Recovery |
|---|---:|---:|---|
| Short outage | 24 hours | 2 hours | Records remain available |
| Extended outage | 24 hours | 30 hours | Some records may have expired |
| Extended retention | 72 hours | 30 hours | Records remain available if within the retention window |
| Long outage | 72 hours | 5 days | Older records may have expired |

### Retention Planning

A practical retention target should account for:

\[
Retention \geq MaximumOutage + RecoveryTime + SafetyMargin
\]

For example:

- Maximum expected outage: 12 hours.
- Consumer recovery and catch-up: 8 hours.
- Operational safety margin: 4 hours.

A retention period of at least 24 hours would be required for this scenario.

Use a longer period if replay, investigation, or recovery requirements demand it.

## Archive Records to Amazon S3

Kinesis retention is designed for stream consumption and replay within a bounded period.

For long-term retention, archive records to Amazon S3.

A common architecture uses Amazon Data Firehose or a dedicated consumer.

```mermaid
flowchart TD
    A[Application Producers] --> B[Kinesis Data Streams]
    B --> C[Business Consumers]
    B --> D[Amazon Data Firehose]
    D --> E[Amazon S3]
    E --> F[Amazon Athena]
    E --> G[Data Lake Processing]
```

### Benefits of S3 Archival

- Long-term storage.
- Lower-cost storage classes.
- Lifecycle-based retention.
- Historical analysis with Athena.
- Independent replay and reprocessing.
- Integration with data lake architectures.

### Important Considerations

- S3 archival is not automatically equivalent to stream replay.
- Preserve event IDs and timestamps.
- Store enough metadata to reconstruct processing context.
- Define object partitioning and file formats.
- Validate delivery failures and incomplete archives.
- Test replay procedures independently.

Amazon Data Firehose delivery is managed and can introduce buffering latency. Do not assume each accepted stream record is immediately available as an S3 object.

## Encryption Fundamentals

### Encryption at Rest

Kinesis Data Streams supports server-side encryption using AWS KMS.

When enabled, records are encrypted at rest using the configured KMS key.

Supported key options include:

| Key type | Description |
|---|---|
| AWS-owned key | Managed by AWS; no customer key administration |
| AWS-managed KMS key | Managed by AWS for the service in the customer's account |
| Customer-managed KMS key | Customer controls key policies, lifecycle, and administration |

Use customer-managed keys when requirements include:

- Fine-grained key access control.
- Key rotation management.
- Key usage auditing.
- Separation of administrative responsibilities.
- Specific compliance or governance controls.

### Encryption at Rest Flow

```mermaid
flowchart TD
    A[Producer] --> B[Kinesis API]
    B --> C[Encryption Using KMS]
    C --> D[Encrypted Stream Data]
    D --> E[Consumer Read Request]
    E --> F[Decryption]
    F --> G[Consumer Application]
```

Kinesis manages encryption and decryption as part of the service workflow.

Consumers do not normally need to decrypt each record manually when reading from an encrypted stream.

### Encryption in Transit

Kinesis API communication uses TLS.

Use current AWS SDKs and CLI versions, and avoid disabling certificate verification or weakening TLS validation.

Encryption at rest and encryption in transit protect different parts of the data lifecycle. Both should be considered in a production security design.

## Describe Stream Encryption

Use `describe-stream-summary` to inspect the stream's encryption type and KMS key ARN.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

Relevant response fields include:

```json
{
    "StreamDescriptionSummary": {
        "EncryptionType": "KMS",
        "KeyId": "arn:aws:kms:ap-south-1:123456789012:key/..."
    }
}
```

Retrieve only encryption details:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.{EncryptionType:EncryptionType,KeyId:KeyId}'
```

Possible encryption types include:

| Encryption type | Meaning |
|---|---|
| `NONE` | Server-side encryption is not enabled |
| `KMS` | Server-side encryption using AWS KMS is enabled |

## Enable Server-Side Encryption

### StartStreamEncryption

Use `start-stream-encryption` to enable server-side encryption.

Example using an AWS-managed KMS key:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-stream \
    --encryption-type KMS \
    --key-id alias/aws/kinesis \
    --region ap-south-1
```

Example using a customer-managed key:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-stream \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

The key must be valid for the stream's Region and accessible to the Kinesis service under the applicable IAM and KMS key policy configuration.

### When to Enable Encryption

Enable server-side encryption when:

- Stream records contain sensitive application data.
- Organizational security policies require encryption at rest.
- Compliance controls require managed encryption.
- Customer-managed key governance is required.

### Verify Encryption

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.{EncryptionType:EncryptionType,KeyId:KeyId}'
```

Confirm that the encryption type is `KMS` and that the expected key is configured.

## Disable Server-Side Encryption

### StopStreamEncryption

Use `stop-stream-encryption` to disable server-side encryption.

```bash
aws kinesis stop-stream-encryption \
    --stream-name orders-stream \
    --encryption-type KMS \
    --key-id alias/aws/kinesis \
    --region ap-south-1
```

For a customer-managed key:

```bash
aws kinesis stop-stream-encryption \
    --stream-name orders-stream \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Disabling encryption should be treated as a security-sensitive configuration change.

Before executing it:

- Verify organizational security requirements.
- Confirm that encryption is not mandatory.
- Obtain the required operational approval.
- Document the reason for the change.
- Verify the resulting configuration.

Do not disable encryption as a troubleshooting shortcut for KMS permission errors.

## AWS KMS Key Management

### Customer-Managed Key

A customer-managed KMS key provides control over key policies, grants, rotation, and lifecycle.

Example key ARN:

```text
arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

You can inspect the key:

```bash
aws kms describe-key \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

List aliases:

```bash
aws kms list-aliases \
    --region ap-south-1
```

### KMS Permissions

Kinesis encryption operations require appropriate permissions.

Commonly relevant KMS actions include:

| Action | Purpose |
|---|---|
| `kms:DescribeKey` | Inspect key metadata |
| `kms:GenerateDataKey` | Generate data keys for encryption |
| `kms:Decrypt` | Decrypt encrypted data keys |
| `kms:CreateGrant` | Create grants where required by the service integration |

The exact permission requirements depend on the operation, key configuration, and service integration.

Review the Kinesis and KMS documentation before constructing production policies.

### Example KMS IAM Policy

A simplified policy for a workload interacting with a customer-managed key might look like:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "kms:DescribeKey",
                "kms:GenerateDataKey",
                "kms:Decrypt"
            ],
            "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
        }
    ]
}
```

Do not copy this policy blindly into a producer or consumer role. Kinesis performs server-side encryption operations, and the permissions required by producers, consumers, administrators, and the service integration differ.

Use the documented Kinesis KMS key policy pattern and grant only the permissions required by each principal.

### Key Rotation

For customer-managed symmetric KMS keys, automatic key rotation can be enabled where supported.

```bash
aws kms enable-key-rotation \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Inspect rotation status:

```bash
aws kms get-key-rotation-status \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Automatic rotation changes the backing key material while preserving the logical KMS key identity.

Do not disable or schedule deletion of a KMS key while streams or retained data depend on it.

## Changing the KMS Key

A stream can be configured to use a different KMS key by starting encryption with the new key.

Example:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-stream \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee \
    --region ap-south-1
```

Before changing keys:

- Verify that the new key is enabled.
- Validate its key policy.
- Confirm that Kinesis can use the key.
- Confirm that required producers and consumers continue to operate.
- Record the previous key configuration.
- Monitor KMS errors after the change.

Key changes are operational changes, not merely metadata updates. Existing data and key dependencies must be considered during migration and recovery planning.

## Retention and Encryption with Boto3

### Initialize the Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=30,
)

session = boto3.Session(
    region_name="ap-south-1",
)

kinesis = session.client(
    "kinesis",
    config=config,
)
```

### Inspect Retention and Encryption

```python
def get_stream_configuration(
    client,
    stream_name: str,
) -> dict:
    response = client.describe_stream_summary(
        StreamName=stream_name,
    )

    summary = response["StreamDescriptionSummary"]

    return {
        "status": summary["StreamStatus"],
        "retention_hours": summary["RetentionPeriodHours"],
        "encryption_type": summary.get("EncryptionType"),
        "key_id": summary.get("KeyId"),
    }


configuration = get_stream_configuration(
    kinesis,
    "orders-stream",
)

print(configuration)
```

### Increase Retention

```python
def increase_retention(
    client,
    stream_name: str,
    retention_hours: int,
) -> None:
    if not 24 <= retention_hours <= 8760:
        raise ValueError(
            "Retention must be between 24 and 8760 hours."
        )

    client.increase_stream_retention_period(
        StreamName=stream_name,
        RetentionPeriodHours=retention_hours,
    )
```

### Decrease Retention

```python
def decrease_retention(
    client,
    stream_name: str,
    retention_hours: int,
) -> None:
    if not 24 <= retention_hours <= 8760:
        raise ValueError(
            "Retention must be between 24 and 8760 hours."
        )

    client.decrease_stream_retention_period(
        StreamName=stream_name,
        RetentionPeriodHours=retention_hours,
    )
```

Before reducing retention, application-level checks should confirm that the new period is compatible with replay and recovery requirements.

### Enable Encryption

```python
def enable_encryption(
    client,
    stream_name: str,
    kms_key_id: str,
) -> None:
    client.start_stream_encryption(
        StreamName=stream_name,
        EncryptionType="KMS",
        KeyId=kms_key_id,
    )
```

### Disable Encryption

```python
def disable_encryption(
    client,
    stream_name: str,
    kms_key_id: str,
) -> None:
    client.stop_stream_encryption(
        StreamName=stream_name,
        EncryptionType="KMS",
        KeyId=kms_key_id,
    )
```

Use explicit approval and audit controls around encryption changes in production automation.

## Operational Automation

### Retention and Encryption Audit Script

A scheduled audit can verify that a stream matches the expected retention and encryption configuration.

```python
import boto3


EXPECTED_RETENTION_HOURS = 168
EXPECTED_ENCRYPTION = "KMS"


def audit_stream(
    client,
    stream_name: str,
) -> list[str]:
    response = client.describe_stream_summary(
        StreamName=stream_name,
    )

    summary = response["StreamDescriptionSummary"]

    findings = []

    actual_retention = summary["RetentionPeriodHours"]
    actual_encryption = summary.get(
        "EncryptionType",
        "NONE",
    )

    if actual_retention != EXPECTED_RETENTION_HOURS:
        findings.append(
            f"Unexpected retention: {actual_retention} hours"
        )

    if actual_encryption != EXPECTED_ENCRYPTION:
        findings.append(
            f"Unexpected encryption: {actual_encryption}"
        )

    return findings


client = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)

findings = audit_stream(
    client,
    "orders-stream",
)

if findings:
    for finding in findings:
        print(finding)
else:
    print("Stream configuration matches expectations.")
```

For multi-stream environments, maintain expected configuration in infrastructure-as-code or a centralized configuration inventory rather than embedding production policy in scripts.

## Monitoring and Auditing

### CloudWatch Monitoring

Monitor stream behavior after retention or encryption changes.

Useful metrics include:

| Metric | Operational purpose |
|---|---|
| `IncomingBytes` | Tracks ingestion volume |
| `IncomingRecords` | Tracks ingestion activity |
| `GetRecords.IteratorAgeMilliseconds` | Tracks consumer lag |
| `ReadProvisionedThroughputExceeded` | Identifies shared read throttling |
| `WriteProvisionedThroughputExceeded` | Identifies write throttling |

Retention changes should be evaluated alongside consumer lag. Encryption changes should be monitored for KMS-related failures and producer or consumer errors.

### CloudTrail Auditing

CloudTrail can record administrative API activity for Kinesis and KMS.

Relevant operations include:

- `IncreaseStreamRetentionPeriod`
- `DecreaseStreamRetentionPeriod`
- `StartStreamEncryption`
- `StopStreamEncryption`
- KMS key administration operations.

Use CloudTrail to identify who changed configuration, when the change occurred, and which resource was affected.

Do not assume CloudTrail management events contain Kinesis record payloads.

## Cost Considerations

### Retention Cost

Longer retention increases the amount of data stored by the stream and can increase Kinesis charges.

Estimate the storage impact using:

\[
RetainedData \approx IngestionRate \times RetentionDuration
\]

For example, at a sustained ingestion rate of 1 MiB/s:

\[
1 \times 3600 \times 24 = 86{,}400 \text{ MiB/day}
\]

That is approximately 84.4 GiB of data per day before accounting for service-specific billing details and variations in actual ingestion.

Use actual stream metrics and current AWS pricing when calculating costs.

### Encryption Cost

Customer-managed KMS keys can introduce additional KMS request and key-management costs.

Consider:

- KMS key pricing.
- KMS API request volume.
- Key rotation and administration.
- Monitoring and audit storage.
- Additional operational complexity.

Evaluate encryption configuration based on security requirements rather than removing encryption to reduce cost.

## Common Mistakes and Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Treating retention as a permanent archive | Records eventually expire | Archive long-term data to S3 |
| Reducing retention without checking consumer lag | Required records may expire | Validate recovery and replay requirements |
| Assuming increased retention restores expired records | Previously expired records are not recovered | Archive data before expiration |
| Using a customer-managed key without a valid key policy | Producers or consumers may encounter KMS errors | Validate key policies and grants |
| Disabling encryption to troubleshoot access errors | Weakens security controls | Fix IAM and KMS configuration |
| Deleting a KMS key too early | Encrypted data may become inaccessible | Preserve key availability for dependent data |
| Ignoring encryption changes during deployment | Workloads may fail after configuration changes | Test producer and consumer access |
| Assuming S3 archival is immediate | Firehose buffering and delivery delays may apply | Define and monitor archival latency |
| Confusing encryption at rest with TLS | One security control does not replace the other | Configure both appropriately |
| Hardcoding KMS key ARNs across environments | Creates deployment and maintenance problems | Manage keys through infrastructure configuration |

## Production Best Practices

### Retention Management

- Set retention based on recovery requirements.
- Include outage duration and consumer catch-up time.
- Monitor consumer lag continuously.
- Archive data independently for long-term retention.
- Require approval for retention reductions.
- Test replay procedures before production incidents.

### Encryption Management

- Enable server-side encryption for sensitive streams.
- Prefer customer-managed keys when governance requires key control.
- Keep KMS key policies narrow and explicit.
- Separate key administration from application access.
- Monitor key state and access failures.
- Avoid deleting or disabling keys with active dependencies.
- Use TLS for all API communication.

### Infrastructure as Code

Manage retention and encryption configuration through Terraform, CloudFormation, or AWS CDK.

This provides:

- Repeatable environment configuration.
- Reviewable security changes.
- Configuration drift detection.
- Consistent deployment behavior.
- Auditable infrastructure changes.

Avoid mixing unmanaged CLI changes with infrastructure-as-code ownership. If an emergency CLI change is necessary, reconcile it with the declared infrastructure configuration.

## Operational Checklist

Before changing retention:

- [ ] Confirm the current retention period.
- [ ] Review consumer lag and outage history.
- [ ] Validate replay and disaster recovery requirements.
- [ ] Confirm archival coverage.
- [ ] Review compliance requirements.
- [ ] Estimate storage cost impact.
- [ ] Apply the change.
- [ ] Verify the resulting retention configuration.

Before changing encryption:

- [ ] Confirm the current encryption type and KMS key.
- [ ] Validate the target key and Region.
- [ ] Review IAM permissions and key policy.
- [ ] Confirm the key is enabled.
- [ ] Verify application access requirements.
- [ ] Obtain required approval.
- [ ] Apply the change.
- [ ] Verify encryption configuration.
- [ ] Monitor producer and consumer errors.
- [ ] Preserve key availability for retained encrypted data.

## Command Reference

| Command | Purpose |
|---|---|
| `describe-stream-summary` | Inspect retention and encryption configuration |
| `describe-stream` | Inspect detailed stream metadata |
| `increase-stream-retention-period` | Increase retention |
| `decrease-stream-retention-period` | Decrease retention |
| `start-stream-encryption` | Enable KMS encryption or change the configured key |
| `stop-stream-encryption` | Disable server-side encryption |
| `kms describe-key` | Inspect KMS key metadata |
| `kms list-aliases` | List KMS key aliases |
| `kms enable-key-rotation` | Enable automatic key rotation |
| `kms get-key-rotation-status` | Inspect rotation configuration |

## Key Takeaways

- Kinesis retention controls how long records remain available for consumption and replay; it is not a substitute for long-term archival.
- Choose retention based on maximum outage duration, consumer recovery time, replay requirements, and cost.
- Server-side encryption protects stream data at rest through AWS KMS, while TLS protects data in transit.
- Customer-managed KMS keys require careful IAM, key-policy, rotation, and lifecycle management.
- Verify configuration changes, monitor consumer lag and KMS errors, and manage production settings through infrastructure as code.