# 05- Enabling Encryption and Testing IAM Permissions

## Overview

Amazon Kinesis Data Streams provides server-side encryption and IAM-based authorization to protect streaming data and control access to stream operations.

Encryption protects records stored within a stream. IAM determines which identities can create streams, publish records, read records, inspect configuration, and manage encryption-related operations.

A production Kinesis security design should address multiple layers:

- **Encryption at rest:** Protects stream records using AWS Key Management Service (AWS KMS).
- **Encryption in transit:** Protects API communication using TLS.
- **Identity-based authorization:** Grants permissions to IAM users and roles.
- **Resource-level access control:** Restricts access to specific stream resources where supported.
- **KMS authorization:** Controls access to encryption keys independently of Kinesis permissions.
- **Operational verification:** Confirms that intended operations succeed and unauthorized operations fail.

This document covers enabling KMS encryption, configuring IAM permissions, testing producer and consumer access, and validating security behavior using AWS CLI and Python Boto3.

## Kinesis Security Architecture

Kinesis security involves separate authorization and encryption controls.

```mermaid
flowchart TD
    A["Producer Application"] --> B["IAM Role"]
    B --> C["IAM Authorization"]
    C --> D["Kinesis Data Stream"]
    D --> E["AWS KMS Encryption at Rest"]
    F["Consumer Application"] --> G["IAM Role"]
    G --> H["IAM Authorization"]
    H --> D
    E --> I["Encrypted Record Storage"]
```

The main security components are:

| Component | Responsibility |
|---|---|
| IAM identity policy | Grants permissions to users and roles |
| Kinesis stream | Stores and serves records |
| Kinesis resource policy | Controls supported resource-based access scenarios |
| AWS KMS key | Encrypts and decrypts stream data |
| KMS key policy | Defines which principals can use and manage the key |
| TLS | Protects API communication in transit |
| CloudTrail | Records supported API activity for auditing |

Kinesis permissions and KMS permissions are separate. A principal can have permission to publish records but still encounter an authorization failure involving the configured KMS key.

## Encryption at Rest

### Server-Side Encryption

Kinesis Data Streams supports server-side encryption using AWS KMS.

When server-side encryption is enabled, Kinesis encrypts records before storing them and decrypts them when authorized consumers retrieve them.

The application continues to use the normal Kinesis APIs. Encryption is handled by the service.

Supported key options include:

- AWS-owned KMS keys.
- Customer-managed KMS keys.

### AWS-Owned Key vs Customer-Managed Key

| Feature | AWS-owned key | Customer-managed key |
|---|---|---|
| Key administration | Managed by AWS | Managed by customer |
| Key policy customization | Not customer-managed | Supported |
| Key rotation control | Managed by AWS | Configurable |
| Key usage visibility | Limited customer control | Available through KMS and CloudTrail |
| Access control customization | Limited | Fine-grained |
| Suitable use | Standard encryption requirements | Custom compliance and access requirements |

Use an AWS-owned key when standard encryption is sufficient.

Use a customer-managed key when the organization requires explicit key policies, key administration, rotation control, or additional auditing capabilities.

## Inspect Current Encryption Configuration

Before enabling encryption, inspect the stream.

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

The response includes encryption-related information when configured.

Relevant fields include:

- `EncryptionType`
- `KeyId`

You can query the fields directly:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.{EncryptionType:EncryptionType,KeyId:KeyId}"
```

A stream without server-side encryption may report:

```json
{
    "EncryptionType": "NONE",
    "KeyId": null
}
```

## Enable Encryption with an AWS-Owned Key

Kinesis provides the AWS-managed alias:

```text
alias/aws/kinesis
```

Enable server-side encryption:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id alias/aws/kinesis \
    --region ap-south-1
```

Inspect the configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.{EncryptionType:EncryptionType,KeyId:KeyId}"
```

Expected configuration:

```json
{
    "EncryptionType": "KMS",
    "KeyId": "alias/aws/kinesis"
}
```

The operation is asynchronous. Verify the resulting encryption configuration before treating the change as complete.

## Enable Encryption with a Customer-Managed KMS Key

A customer-managed key provides additional control over key usage and administration.

### Create a KMS Key

Create a symmetric encryption key:

```bash
aws kms create-key \
    --description "KMS key for Kinesis orders stream" \
    --key-usage ENCRYPT_DECRYPT \
    --origin AWS_KMS \
    --region ap-south-1
```

Example response:

```json
{
    "KeyMetadata": {
        "KeyId": "example-key-id",
        "Arn": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id",
        "KeyState": "Enabled",
        "KeyUsage": "ENCRYPT_DECRYPT"
    }
}
```

Record the key ARN.

### Create a Key Alias

Aliases make key references easier to manage.

```bash
aws kms create-alias \
    --alias-name alias/orders-kinesis \
    --target-key-id example-key-id \
    --region ap-south-1
```

Inspect the alias:

```bash
aws kms list-aliases \
    --region ap-south-1
```

### Enable Kinesis Encryption

Use the customer-managed key ARN:

```bash
aws kinesis start-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/example-key-id \
    --region ap-south-1
```

Verify:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

The KMS key must be in the same AWS Region as the Kinesis stream.

## KMS Key Policies and Permissions

### Understand the Authorization Layers

A customer-managed KMS key has its own key policy.

Kinesis stream permissions do not automatically grant permission to use the KMS key.

Authorization can involve:

- IAM identity policies.
- KMS key policies.
- KMS grants.
- Service-mediated KMS access.

For a Kinesis stream using a customer-managed key, AWS Kinesis performs the encryption operations on behalf of the stream. The key policy must permit the service's required use of the key, and the relevant service integration and principal permissions must be configured correctly.

Do not assume that every producer and consumer must directly receive unrestricted KMS encrypt and decrypt permissions. Determine the required permissions for the specific Kinesis operation and integration.

### Inspect a KMS Key Policy

```bash
aws kms get-key-policy \
    --key-id alias/orders-kinesis \
    --policy-name default \
    --region ap-south-1
```

### Example Key Policy

The following is an illustrative policy structure for a customer-managed key. Adapt the account administration and service permissions to the deployment's authorization model.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EnableAccountKeyAdministration",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:root"
            },
            "Action": "kms:*",
            "Resource": "*"
        },
        {
            "Sid": "AllowKinesisKeyUsage",
            "Effect": "Allow",
            "Principal": {
                "Service": "kinesis.amazonaws.com"
            },
            "Action": [
                "kms:DescribeKey",
                "kms:GenerateDataKey",
                "kms:Decrypt"
            ],
            "Resource": "*"
        }
    ]
}
```

This example illustrates the service principal and common key-usage operations. It is not a universal drop-in key policy.

In production:

- Follow the Kinesis encryption documentation for the exact required KMS permissions.
- Scope service access using supported conditions where appropriate.
- Preserve a controlled key-administration path.
- Avoid replacing the default key policy without reviewing the consequences.
- Test encryption and decryption after policy changes.

### Inspect Key State

```bash
aws kms describe-key \
    --key-id alias/orders-kinesis \
    --region ap-south-1
```

A key must be enabled and usable for the required encryption operations.

A disabled or pending-deletion key can make encrypted stream data inaccessible.

## Disable Server-Side Encryption

Disable Kinesis server-side encryption:

```bash
aws kinesis stop-stream-encryption \
    --stream-name orders-events \
    --encryption-type KMS \
    --key-id alias/orders-kinesis \
    --region ap-south-1
```

Verify the configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

Disabling server-side encryption affects the stream's encryption configuration. It does not mean that previously stored data is automatically transformed into plaintext in every storage layer.

Before disabling encryption, review compliance requirements, data lifecycle, and the effect on existing records.

## Encryption in Transit

Kinesis API communication should use HTTPS.

AWS CLI and Boto3 use HTTPS by default.

Avoid disabling certificate verification or using insecure transport configurations.

Do not use:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --no-verify-ssl
```

For Python applications, avoid custom HTTP configurations that disable certificate validation.

TLS protects data while it travels between applications and AWS service endpoints. Server-side encryption protects data at rest. Both controls are required for a complete encryption strategy.

## IAM Authorization for Kinesis

IAM determines which identities can perform Kinesis operations.

Use separate roles for different application responsibilities.

| Identity | Typical permissions |
|---|---|
| Stream administrator | Create, update, describe, and delete streams |
| Producer | Publish records |
| Consumer | Discover shards and retrieve records |
| Monitoring role | Read stream and CloudWatch metrics |
| Deployment role | Manage infrastructure and configuration |

Avoid assigning administrative permissions to application workloads.

## Producer IAM Policy

A producer generally needs permission to publish records.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublishOrdersEvents",
            "Effect": "Allow",
            "Action": [
                "kinesis:PutRecord",
                "kinesis:PutRecords"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
        }
    ]
}
```

This policy allows the producer to publish individual records and batches to the specified stream.

It does not grant permission to create, delete, or modify the stream.

### Test Producer Access

Use the identity that will run the producer.

First, verify the identity:

```bash
aws sts get-caller-identity
```

Publish a test record:

```bash
aws kinesis put-record \
    --stream-name orders-events \
    --partition-key customer-1001 \
    --data '{"event_id":"evt-1001","event_type":"OrderCreated"}' \
    --region ap-south-1
```

A successful response includes:

- `ShardId`
- `SequenceNumber`

If the operation fails, inspect the error before modifying the policy.

Common causes include:

- Missing `kinesis:PutRecord`.
- Incorrect stream ARN.
- Incorrect AWS Region.
- Explicit deny in an identity or resource policy.
- KMS key authorization problems.
- Incorrect credentials or assumed role.

## Consumer IAM Policy

A polling consumer needs permissions to discover shards and read records.

Example identity policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadOrdersEvents",
            "Effect": "Allow",
            "Action": [
                "kinesis:DescribeStreamSummary",
                "kinesis:ListShards",
                "kinesis:GetShardIterator",
                "kinesis:GetRecords"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
        }
    ]
}
```

The consumer does not need stream administration permissions.

For KCL, enhanced fan-out, or other consumer implementations, additional permissions may be required.

### Test Consumer Access

Inspect the stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

List shards:

```bash
aws kinesis list-shards \
    --stream-name orders-events \
    --region ap-south-1
```

Obtain an iterator:

```bash
aws kinesis get-shard-iterator \
    --stream-name orders-events \
    --shard-id shardId-000000000001 \
    --shard-iterator-type TRIM_HORIZON \
    --region ap-south-1
```

Use the returned iterator to retrieve records:

```bash
aws kinesis get-records \
    --shard-iterator "SHARD_ITERATOR_VALUE" \
    --limit 100 \
    --region ap-south-1
```

Replace the shard ID and iterator with values returned by the preceding commands.

## Stream Administrator IAM Policy

A stream administrator may need permissions to create and manage streams.

Example policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ManageKinesisStreams",
            "Effect": "Allow",
            "Action": [
                "kinesis:CreateStream",
                "kinesis:DeleteStream",
                "kinesis:DescribeStream",
                "kinesis:DescribeStreamSummary",
                "kinesis:ListStreams",
                "kinesis:ListShards",
                "kinesis:UpdateShardCount",
                "kinesis:UpdateStreamMode",
                "kinesis:IncreaseStreamRetentionPeriod",
                "kinesis:DecreaseStreamRetentionPeriod",
                "kinesis:StartStreamEncryption",
                "kinesis:StopStreamEncryption"
            ],
            "Resource": "*"
        }
    ]
}
```

Some operations, such as listing streams, require wildcard resource scope because they do not support resource-level authorization in the same way as individual stream operations.

For production deployments, separate stream discovery permissions from stream modification permissions where practical.

## IAM Policy Scope and Least Privilege

Kinesis supports resource-level permissions for many stream operations.

Use a specific stream ARN whenever the action supports resource-level authorization.

Avoid:

```json
{
    "Effect": "Allow",
    "Action": "kinesis:*",
    "Resource": "*"
}
```

Prefer narrowly scoped permissions:

```json
{
    "Effect": "Allow",
    "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
    ],
    "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events"
}
```

For actions that require wildcard resources, isolate them in a separate statement and grant only the required action.

## Test IAM Permissions with AWS CLI

Testing should verify both allowed and denied operations.

A security policy is not validated merely because the intended operation succeeds. It must also reject operations that the identity should not perform.

### Verify the Active Identity

```bash
aws sts get-caller-identity
```

Example response:

```json
{
    "UserId": "AROAEXAMPLE:producer-session",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/orders-producer/producer-session"
}
```

Confirm that the expected IAM role is active.

### Test an Allowed Operation

For a producer role:

```bash
aws kinesis put-record \
    --stream-name orders-events \
    --partition-key customer-1001 \
    --data '{"event_id":"evt-1002","event_type":"OrderCreated"}' \
    --region ap-south-1
```

Expected result: successful record publication.

### Test a Denied Operation

A producer role should not normally be able to delete the stream.

```bash
aws kinesis delete-stream \
    --stream-name orders-events \
    --region ap-south-1
```

Expected result: an authorization failure.

Do not execute destructive permission tests against production streams. Use a dedicated test stream or a controlled non-production environment.

### Test Stream Isolation

If the producer role is intended to access only `orders-events`, attempt to publish to another test stream.

```bash
aws kinesis put-record \
    --stream-name payments-events \
    --partition-key test-key \
    --data '{"event_type":"PermissionTest"}' \
    --region ap-south-1
```

Expected result: access denied, assuming no other policy grants access.

## Use IAM Policy Simulator

The IAM policy simulator helps evaluate whether an identity policy allows or denies an action.

Example:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:role/orders-producer \
    --action-names \
        kinesis:PutRecord \
        kinesis:PutRecords \
        kinesis:DeleteStream \
    --resource-arns \
        arn:aws:kinesis:ap-south-1:123456789012:stream/orders-events
```

The response includes an evaluation decision for each action.

Possible decisions include:

- `allowed`
- `explicitDeny`
- `implicitDeny`

The simulator is useful for evaluating IAM policy logic, but it does not replace a real API request.

It may not fully represent every runtime condition, including service-mediated KMS behavior, resource policies, organization controls, endpoint policies, and all contextual conditions.

Always perform controlled integration tests using the actual role.

## Test Permissions with Python Boto3

Use Boto3 to validate that the application identity can perform the intended operations.

### Verify Identity

```python
import boto3

session = boto3.Session(
    region_name="ap-south-1",
)

sts = session.client("sts")

identity = sts.get_caller_identity()

print("Account:", identity["Account"])
print("ARN:", identity["Arn"])
```

### Test Producer Permissions

```python
import json

kinesis = session.client("kinesis")

response = kinesis.put_record(
    StreamName="orders-events",
    PartitionKey="permission-test",
    Data=json.dumps({
        "event_id": "evt-permission-test",
        "event_type": "PermissionTest",
    }).encode("utf-8"),
)

print("Shard:", response["ShardId"])
print("Sequence:", response["SequenceNumber"])
```

### Test Consumer Permissions

```python
response = kinesis.describe_stream_summary(
    StreamName="orders-events",
)

print(
    response["StreamDescriptionSummary"]["StreamStatus"]
)
```

Then retrieve shard metadata:

```python
shards_response = kinesis.list_shards(
    StreamName="orders-events",
)

shards = shards_response.get("Shards", [])

print("Shard count:", len(shards))
```

For production code, use pagination when listing shards.

### Test Unauthorized Operations

```python
from botocore.exceptions import ClientError


try:
    kinesis.delete_stream(
        StreamName="orders-events",
    )

except ClientError as exc:
    error_code = exc.response["Error"]["Code"]

    if error_code in {
        "AccessDeniedException",
        "AccessDenied",
    }:
        print("Delete permission correctly denied")
    else:
        raise
```

This example is intended for a dedicated test identity and non-production environment.

A successful denial test should be distinguished from unrelated failures such as incorrect resource names or invalid parameters.

## Troubleshoot Kinesis Authorization Errors

### AccessDeniedException

Possible causes:

- Missing IAM action.
- Incorrect resource ARN.
- Explicit deny in an identity policy.
- Resource policy denies access.
- AWS Organizations service control policy restrictions.
- Permissions boundary restrictions.
- Session policy restrictions.

Recommended investigation:

```bash
aws sts get-caller-identity
```

Confirm the active role and account before inspecting policies.

### KMS Access Denied

Possible causes:

- KMS key policy does not permit the required service access.
- The key is disabled.
- The key is pending deletion.
- Required KMS permissions are missing.
- The stream references an incorrect key.
- The key and stream are in different Regions.

Inspect the key:

```bash
aws kms describe-key \
    --key-id alias/orders-kinesis \
    --region ap-south-1
```

Inspect its policy:

```bash
aws kms get-key-policy \
    --key-id alias/orders-kinesis \
    --policy-name default \
    --region ap-south-1
```

Review the Kinesis encryption configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1
```

### Incorrect Stream ARN

A policy can be syntactically correct but reference the wrong resource.

Verify the stream ARN:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-events \
    --region ap-south-1 \
    --query "StreamDescriptionSummary.StreamARN"
```

Use the exact returned ARN in the identity policy.

### Region Mismatch

A stream and KMS key must be in the same Region.

Verify the configured Region:

```bash
aws configure get region
```

Also inspect the effective CLI configuration:

```bash
aws configure list
```

When using Boto3, explicitly configure the intended Region in the session or client.

## Audit Kinesis Access with CloudTrail

CloudTrail provides an audit trail for supported Kinesis API activity.

Relevant events include:

- `CreateStream`
- `DeleteStream`
- `PutRecord`
- `PutRecords`
- `GetRecords`
- `GetShardIterator`
- `StartStreamEncryption`
- `StopStreamEncryption`
- `UpdateShardCount`

Management events and data events have different logging behavior.

Do not assume that enabling a standard CloudTrail management-event trail automatically records every record-level Kinesis operation.

Configure the appropriate data-event selectors when record-level data-plane auditing is required and supported by the relevant event source.

### Inspect Recent CloudTrail Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kinesis.amazonaws.com \
    --max-results 20 \
    --region ap-south-1
```

For KMS activity:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --max-results 20 \
    --region ap-south-1
```

CloudTrail event availability depends on event type, trail configuration, and Region.

Avoid assuming that the absence of an event proves an API operation did not occur.

## Automate Security Validation

Security checks can be incorporated into CI/CD pipelines and infrastructure validation workflows.

A validation process should confirm:

- The stream exists.
- Encryption is enabled.
- The expected KMS key is configured.
- The producer can publish.
- The consumer can read.
- The producer cannot administer the stream.
- The consumer cannot delete the stream.
- Unexpected stream access is denied.

### Example Python Validation Script

```python
import boto3
from botocore.exceptions import ClientError


REGION = "ap-south-1"
STREAM_NAME = "orders-events"
EXPECTED_KEY_ALIAS = "alias/orders-kinesis"


def validate_stream_security() -> None:
    session = boto3.Session(
        region_name=REGION,
    )

    client = session.client("kinesis")

    response = client.describe_stream_summary(
        StreamName=STREAM_NAME,
    )

    summary = response["StreamDescriptionSummary"]

    if summary["StreamStatus"] != "ACTIVE":
        raise RuntimeError("Stream is not ACTIVE")

    if summary.get("EncryptionType") != "KMS":
        raise RuntimeError("Kinesis encryption is not enabled")

    key_id = summary.get("KeyId")

    if not key_id:
        raise RuntimeError("KMS key is not configured")

    kms = session.client("kms")

    key_response = kms.describe_key(
        KeyId=key_id,
    )

    key_metadata = key_response["KeyMetadata"]

    if key_metadata["KeyState"] != "Enabled":
        raise RuntimeError("Configured KMS key is not enabled")

    print("Stream security configuration validated")


if __name__ == "__main__":
    validate_stream_security()
```

This script validates the stream's encryption configuration and KMS key state. It does not prove that all producer and consumer identities have correct permissions.

IAM authorization should be tested separately using the actual application roles.

## Security Testing Strategy

Use separate identities and test streams to validate access boundaries.

| Test | Producer role | Consumer role | Administrator role |
|---|---|---|---|
| Publish records | Allow | Deny | Allow if required |
| Read records | Deny | Allow | Allow if required |
| Describe stream | Optional | Allow | Allow |
| Create stream | Deny | Deny | Allow |
| Delete stream | Deny | Deny | Allow |
| Change encryption | Deny | Deny | Allow |
| Change retention | Deny | Deny | Allow |

The table represents a recommended permission model. Actual permissions should reflect the responsibilities of each workload.

A useful integration test sequence is:

```mermaid
flowchart TD
    A["Assume Test Role"] --> B["Verify Caller Identity"]
    B --> C["Inspect Stream Encryption"]
    C --> D["Test Allowed Operation"]
    D --> E["Test Denied Operation"]
    E --> F["Validate KMS Configuration"]
    F --> G["Record Test Results"]
```

Run these tests after:

- IAM policy changes.
- KMS key-policy changes.
- Stream encryption changes.
- Application role changes.
- Infrastructure deployments.

## Production Best Practices

### Encryption

- Enable server-side encryption for sensitive streams.
- Use customer-managed KMS keys when explicit key administration is required.
- Keep KMS keys in the same Region as their streams.
- Protect key policies from accidental replacement.
- Monitor key state and pending deletion.
- Use TLS for API communication.
- Review key rotation and compliance requirements.

### IAM

- Use separate producer, consumer, and administrator roles.
- Grant only required Kinesis actions.
- Scope stream permissions to specific ARNs where supported.
- Separate wildcard-only actions into narrow policy statements.
- Avoid long-lived access keys in application environments.
- Review explicit denies, permissions boundaries, and organization policies.
- Test both allowed and denied operations.

### Operations

- Verify encryption after deployment.
- Validate access using the actual workload identity.
- Audit supported API activity through CloudTrail.
- Monitor KMS and Kinesis authorization failures.
- Keep security tests in CI/CD.
- Avoid destructive tests against production streams.
- Document key ownership and recovery procedures.

### Key Management and Disaster Recovery

A customer-managed KMS key is part of the stream's availability and recovery design.

If the key becomes disabled or unavailable, encrypted data access can be affected.

Define:

- Key administrators.
- Key usage principals.
- Key rotation requirements.
- Key deletion safeguards.
- Cross-account access requirements.
- Recovery procedures.
- Compliance and audit requirements.

Do not schedule KMS key deletion without verifying every dependent resource and application.

## Common Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming Kinesis permissions grant KMS access | KMS authorization is separate | Review KMS key policies and required permissions |
| Using `kinesis:*` for application roles | Grants unnecessary administrative access | Use narrowly scoped actions |
| Using wildcard resources for every action | Expands access beyond the intended stream | Scope resource-level actions to stream ARNs |
| Replacing a KMS key policy without review | Can remove required administrative or service access | Preserve necessary statements and test changes |
| Disabling KMS keys used by active streams | Can make encrypted data inaccessible | Validate dependencies before key changes |
| Testing only successful operations | Does not validate least privilege | Test expected denials as well |
| Treating IAM simulation as complete proof | Runtime authorization includes additional policy layers | Perform real API tests using workload roles |
| Assuming CloudTrail management events include all record operations | Data-plane events may require explicit selectors | Configure the required data-event logging |
| Disabling TLS verification | Exposes communication to interception risks | Use standard HTTPS certificate validation |
| Running destructive IAM tests in production | Can disrupt active streams | Use isolated test resources and identities |

## Security Validation Checklist

### Encryption

- [ ] Stream server-side encryption is enabled.
- [ ] Encryption type is `KMS`.
- [ ] The expected KMS key is configured.
- [ ] The key is in the same Region as the stream.
- [ ] The key is enabled and usable.
- [ ] KMS key policy supports the required service operations.
- [ ] TLS is used for API communication.

### IAM

- [ ] Producer role has only required publishing permissions.
- [ ] Consumer role has only required reading permissions.
- [ ] Administrator permissions are separated from application roles.
- [ ] Stream ARNs are scoped where supported.
- [ ] Wildcard permissions are limited to actions that require them.
- [ ] Actual application identities have been tested.
- [ ] Unauthorized operations are denied.

### Auditing and Operations

- [ ] CloudTrail captures required management events.
- [ ] Required data-event selectors are configured where supported.
- [ ] KMS access failures are monitored.
- [ ] Key lifecycle and recovery procedures are documented.
- [ ] Security validation runs after infrastructure changes.
- [ ] Destructive tests use isolated non-production resources.

## Key Takeaways

- Kinesis server-side encryption protects records at rest using AWS KMS, while TLS protects API communication in transit.
- Kinesis IAM permissions and KMS key authorization are separate controls and must be configured independently.
- Producer, consumer, and administrator roles should have distinct least-privilege permissions scoped to the required streams.
- IAM policy simulation is useful for analysis, but real API tests using application identities are necessary to validate runtime access.
- CloudTrail, KMS key lifecycle controls, and automated security tests provide operational visibility and help prevent unauthorized access.