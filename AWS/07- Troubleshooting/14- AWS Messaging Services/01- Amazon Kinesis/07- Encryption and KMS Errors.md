# 07- Encryption and KMS Errors

## Overview

Amazon Kinesis Data Streams supports server-side encryption (SSE) to protect records at rest. Encryption can use an AWS-owned key, an AWS-managed KMS key, or a customer-managed AWS KMS key.

Encryption failures can prevent producers from writing records and consumers from retrieving them. They can also interrupt stream creation, key rotation, application deployment, and disaster recovery.

Common symptoms include:

- `KMSAccessDeniedException` during `PutRecord` or `PutRecords`.
- `KMSAccessDeniedException` during `GetRecords`.
- `DisabledException` when the configured KMS key is disabled.
- `KMSInvalidStateException` when the key is not in a usable state.
- `NotFoundException` when the referenced KMS key cannot be found.
- Stream creation failures caused by invalid encryption configuration.
- Cross-account access failures involving KMS key policies.
- Consumer failures after a key policy or IAM policy change.

Kinesis encryption troubleshooting requires examining both Kinesis authorization and KMS authorization. A role may have permission to publish to a stream but still fail because it cannot use the KMS key protecting that stream.

This document covers Kinesis server-side encryption, KMS key policies, IAM permissions, encryption configuration, common failure scenarios, Python and CLI diagnostics, Terraform implementation, monitoring, and production recovery.

## Understanding Kinesis Server-Side Encryption

### What Server-Side Encryption Does

Server-side encryption protects Kinesis records at rest by encrypting data before it is stored and decrypting it when authorized consumers retrieve it.

The application sends and receives records through the normal Kinesis APIs. Kinesis and AWS KMS handle the encryption operations.

The application does not need to implement record-level encryption and decryption when using Kinesis SSE.

### Encryption Architecture

```mermaid
flowchart TD
    P[Producer Application] --> K[Kinesis Data Stream]
    K --> E[Encryption Layer]
    E --> S[Encrypted Records at Rest]
    E <--> M[AWS KMS]
    S --> D[Authorized Consumer]
    D --> K
    K --> M
```

Kinesis uses envelope encryption. KMS protects data keys, while the data keys are used to encrypt stream data.

The application interacts with Kinesis rather than directly encrypting each record with KMS.

### Why Encryption Matters

Kinesis streams frequently contain:

- Customer information.
- Financial transactions.
- Application events.
- Authentication and audit events.
- Personally identifiable information.
- Internal business events.

Encryption at rest helps protect stored data if underlying storage media or infrastructure is accessed outside the intended service authorization boundary.

It does not replace:

- TLS for data in transit.
- IAM authorization.
- Resource policies.
- Application-level data protection.
- Data classification and retention controls.

## KMS Key Options

Kinesis supports different key-management options for server-side encryption.

| Key type | Ownership | Key policy management | Typical use |
|---|---|---|---|
| AWS-owned key | AWS | Managed by AWS | Encryption without customer-managed key administration |
| AWS-managed KMS key | AWS service-managed | Limited customer control | Standard encryption with AWS-managed lifecycle |
| Customer-managed KMS key | Customer account | Customer controlled | Custom access control, auditing, and key lifecycle requirements |

### AWS-Owned Keys

AWS-owned keys are managed by AWS and are not directly controlled by the customer.

Advantages:

- No customer key-policy administration.
- No need to manage key rotation.
- Simplified operational setup.

Limitations:

- Limited visibility and control over key management.
- Cannot customize key policies as with customer-managed keys.

### AWS-Managed KMS Keys

AWS-managed keys are created and managed by AWS services on behalf of the customer.

Advantages:

- Reduced key-management overhead.
- Integration with AWS service encryption.
- No need to create and maintain a customer-managed key.

Limitations:

- Limited control over key policy.
- Cannot customize the key policy in the same way as a customer-managed key.
- Less flexibility for specialized cross-account authorization.

### Customer-Managed KMS Keys

Customer-managed keys provide direct control over key policies, grants, rotation, and administrative permissions.

Use them when requirements include:

- Explicit key access control.
- Separation of key administration and application permissions.
- Cross-account encryption workflows.
- Detailed key usage auditing.
- Customer-controlled key lifecycle.
- Compliance requirements requiring customer-managed keys.

They introduce additional operational responsibilities. A disabled, deleted, or incorrectly configured key can interrupt Kinesis operations.

## Envelope Encryption

Kinesis uses envelope encryption to avoid encrypting every record through a direct KMS encryption operation.

### How It Works

1. Kinesis obtains a data key protected by the configured KMS key.
2. The data key is used to encrypt stream data.
3. Encrypted data is stored in Kinesis.
4. The protected data key is retained as required by the service.
5. Authorized read operations use the corresponding decryption workflow.

KMS operations are not necessarily performed for every individual record. Kinesis uses data-key caching to reduce the frequency of KMS calls.

### Benefits

- Efficient encryption for high-volume streams.
- Reduced direct KMS API usage.
- Centralized key-management controls.
- Separation between data encryption and key protection.

### Production Considerations

KMS availability, key state, key policies, and applicable KMS quotas can still affect Kinesis operations.

Do not assume that Kinesis SSE removes all KMS dependencies after stream creation.

## Inspecting Kinesis Encryption Configuration

### Describe Stream Encryption

Use:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect encryption-related fields:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.{
    StreamName:StreamName,
    EncryptionType:EncryptionType,
    KeyId:KeyId,
    Status:StreamStatus
  }'
```

Important fields:

| Field | Meaning |
|---|---|
| `EncryptionType` | Encryption configuration, such as `KMS` or `NONE` |
| `KeyId` | KMS key identifier associated with the stream |
| `StreamStatus` | Current stream lifecycle state |

If encryption is configured with a customer-managed key, verify that the key exists in the correct Region and is enabled.

### Inspect KMS Key Metadata

```bash
aws kms describe-key \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Inspect:

- Key state.
- Key manager.
- Key usage.
- Key specification.
- Key ARN.
- Multi-Region configuration, if relevant.

A KMS key must be in a usable state for the required cryptographic operations.

## Common KMS Errors

| Error | Possible cause | Investigation |
|---|---|---|
| `KMSAccessDeniedException` | Missing KMS permission or key-policy denial | Inspect IAM and key policy |
| `DisabledException` | KMS key is disabled | Inspect key state |
| `KMSInvalidStateException` | Key is in an incompatible lifecycle state | Inspect key state and pending operations |
| `NotFoundException` | Incorrect or unavailable key identifier | Verify key ARN and Region |
| `KMSInvalidGrantTokenException` | Invalid or unusable grant token | Inspect grant configuration |
| `DependencyTimeoutException` | KMS dependency timed out | Investigate transient service or network conditions |
| `ThrottlingException` | KMS request rate exceeded applicable limits | Inspect request volume and retry behavior |

The exact error code and message should guide the investigation. Do not assume every encryption failure is caused by a missing `kms:Decrypt` permission.

## KMSAccessDeniedException

### What It Means

`KMSAccessDeniedException` indicates that the required KMS operation was denied.

Common causes include:

- Missing `kms:GenerateDataKey` permission.
- Missing `kms:Decrypt` permission.
- KMS key policy does not allow the principal or service.
- IAM policy references the wrong key ARN.
- Cross-account authorization is incomplete.
- An explicit deny applies.
- The key is configured with restrictive conditions.

### Identify the Failing Operation

Determine whether the failure occurred during:

- Stream creation.
- Record publishing.
- Record retrieval.
- Consumer subscription.
- Key configuration changes.

The required KMS permissions depend on the operation and the service integration.

### Inspect the KMS Key Policy

```bash
aws kms get-key-policy \
  --key-id <kms-key-arn> \
  --policy-name default \
  --region ap-south-1
```

Inspect:

- Principal.
- Action.
- Resource.
- Conditions.
- Explicit deny statements.
- Administrative permissions.

A customer-managed KMS key policy is a critical part of the authorization model. An IAM policy alone may not be sufficient if the key policy does not enable the required access.

## Required KMS Permissions

### Producer Permissions

A producer using a customer-managed KMS key may require permission to generate data keys.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseKinesisEncryptionKeyForPublishing",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

### Consumer Permissions

A consumer may require permission to decrypt data keys:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseKinesisEncryptionKeyForReading",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The exact permission requirements depend on the Kinesis operation and integration. Review the AWS Kinesis encryption documentation and the relevant service authorization requirements before finalizing a production policy.

### Avoid Broad KMS Permissions

Avoid granting:

```json
{
  "Effect": "Allow",
  "Action": "kms:*",
  "Resource": "*"
}
```

This grants excessive access and makes it harder to separate application usage from key administration.

Grant only the cryptographic operations required by the workload.

## KMS Key Policy Configuration

### Key Policy and IAM Policy Relationship

KMS uses key policies as the primary authorization mechanism for customer-managed keys.

An IAM policy granting a KMS operation does not automatically guarantee access unless the key policy permits the relevant authorization path.

A key policy can:

- Grant access directly to IAM principals.
- Enable IAM policies in the account to control key access.
- Grant access to AWS services.
- Restrict key usage through conditions.

### Example Key Policy

The following example enables the account to use IAM policies to control access to the key and provides a separate administrative statement.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountIAMPermissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowKinesisKeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/kms-administrator-role"
      },
      "Action": [
        "kms:DescribeKey",
        "kms:GetKeyPolicy",
        "kms:PutKeyPolicy",
        "kms:EnableKey",
        "kms:DisableKey",
        "kms:EnableKeyRotation",
        "kms:DisableKeyRotation"
      ],
      "Resource": "*"
    }
  ]
}
```

The first statement enables IAM policies in the account to delegate key usage permissions. The second statement separates key administration from application usage.

Do not replace a production key policy without reviewing its existing administrative recovery path. A poorly configured key policy can prevent administrators from managing the key.

### Inspect IAM Policies

List attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name orders-consumer-role
```

List inline policies:

```bash
aws iam list-role-policies \
  --role-name orders-consumer-role
```

Inspect a policy:

```bash
aws iam get-role-policy \
  --role-name orders-consumer-role \
  --policy-name KinesisKmsAccess
```

Also inspect permissions boundaries, session policies, and organization-level restrictions.

## Key State Errors

### Disabled KMS Key

A disabled key cannot perform cryptographic operations.

Inspect key state:

```bash
aws kms describe-key \
  --key-id <kms-key-arn> \
  --region ap-south-1 \
  --query 'KeyMetadata.KeyState' \
  --output text
```

Enable the key when it is safe and authorized to do so:

```bash
aws kms enable-key \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Before enabling it, verify:

- The key is the intended key.
- The key has not been scheduled for deletion.
- The key is approved for the workload.
- The change is authorized.
- No security incident requires the key to remain disabled.

Do not automatically re-enable a key disabled as part of a security response.

### Key Pending Deletion

A key scheduled for deletion is not suitable for normal encryption operations.

Inspect:

```bash
aws kms describe-key \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

If deletion is pending and the key must remain available, cancel the scheduled deletion:

```bash
aws kms cancel-key-deletion \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

After cancellation, the key must be enabled if it is still disabled.

Key deletion is a high-impact operation. Permanent deletion of a key can make encrypted data unrecoverable.

Never schedule deletion of a key without verifying all dependent resources, retention requirements, and recovery obligations.

### Key Not Found

A missing key can result from:

- Incorrect key ARN.
- Wrong AWS Region.
- Wrong account.
- Deleted key.
- Incorrect Terraform output or environment configuration.
- Using a key alias that resolves differently than expected.

List keys:

```bash
aws kms list-keys \
  --region ap-south-1
```

Inspect aliases:

```bash
aws kms list-aliases \
  --region ap-south-1
```

Resolve an alias:

```bash
aws kms describe-key \
  --key-id alias/orders-kinesis-key \
  --region ap-south-1
```

Prefer explicit key ARNs in critical cross-account configurations where ambiguity would create operational risk.

## Cross-Account KMS Access

Cross-account Kinesis access with customer-managed encryption requires authorization in both accounts.

For example:

- Account A owns the Kinesis stream and KMS key.
- Account B runs the producer or consumer.
- Account B needs permission to access the stream.
- Account A must permit the required KMS operations.

### Cross-Account Authorization Flow

```mermaid
flowchart TD
    A[Account B Application Role] --> B[Identity IAM Policy]
    B --> C[Kinesis Stream Resource Policy]
    C --> D[Kinesis Service]
    D --> E[KMS Key Policy in Account A]
    E --> F{KMS operation authorized?}
    F -->|Yes| G[Encrypted stream operation succeeds]
    F -->|No| H[KMS access denied]
```

### Account A: KMS Key Policy

The key policy must permit the intended external principal or establish an appropriate authorization path.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountBConsumerDecrypt",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::210987654321:role/orders-consumer-role"
      },
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "*"
    }
  ]
}
```

This is an illustrative key-policy statement. The complete policy must retain appropriate key-administration permissions and should be reviewed against the exact Kinesis integration and cross-account authorization model.

### Account B: IAM Policy

The external role also needs an identity policy allowing the required KMS operation against the key ARN in Account A.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptOrdersStreamKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

For cross-account KMS usage, both the key policy and the external principal's IAM policy must authorize the operation.

### Cross-Account Considerations

- Use exact role principals.
- Avoid wildcard principals.
- Validate both account IDs.
- Verify the key and stream Regions.
- Review the stream resource policy separately.
- Check whether the application assumes a role.
- Inspect any conditions in the key policy.
- Confirm that the key remains enabled.

Cross-account KMS authorization and cross-account Kinesis authorization are separate checks.

## KMS Grants

A KMS grant provides delegated permissions to a principal or AWS service.

Grants are useful when services need controlled access to a key without repeatedly modifying the full key policy.

### Inspect Grants

```bash
aws kms list-grants \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Inspect a specific grant:

```bash
aws kms list-grants \
  --key-id <kms-key-arn> \
  --region ap-south-1 \
  --query 'Grants[].{
    GrantId:GrantId,
    GranteePrincipal:GranteePrincipal,
    Operations:Operations,
    Name:Name
  }'
```

### Revoke a Grant

```bash
aws kms revoke-grant \
  --key-id <kms-key-arn> \
  --grant-id <grant-id> \
  --region ap-south-1
```

Revoking a grant can interrupt workloads that depend on it.

Before revocation:

1. Identify the grantee.
2. Inspect the allowed operations.
3. Determine which services use the grant.
4. Confirm that another authorization path exists.
5. Coordinate the change with the workload owner.

Do not revoke grants merely because they are unfamiliar.

## Kinesis Encryption Configuration Changes

### Enable Encryption

Enable KMS encryption using a customer-managed key:

```bash
aws kinesis start-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

The stream encryption operation is asynchronous. Inspect the stream status and encryption configuration after the operation.

### Disable Encryption

```bash
aws kinesis stop-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Disabling encryption is a security-sensitive operation. Do not use it as a routine workaround for KMS authorization failures.

### Change the KMS Key

A stream can be configured to use another KMS key through the encryption configuration operation.

Before changing keys:

- Verify the new key is enabled.
- Validate its key policy.
- Grant required producer and consumer permissions.
- Confirm cross-account authorization where applicable.
- Coordinate the change with application owners.
- Monitor encryption and decryption operations.

Do not disable or schedule deletion of the old key until all dependent data and recovery requirements have been evaluated.

### Verify Encryption After Changes

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.{
    EncryptionType:EncryptionType,
    KeyId:KeyId,
    Status:StreamStatus
  }'
```

Confirm the expected encryption type and key identifier.

## Python and Boto3 Troubleshooting

### Inspect Stream Encryption

```python
import boto3


def describe_stream_encryption(
    stream_name: str,
    region: str,
) -> dict:
    client = boto3.client("kinesis", region_name=region)

    response = client.describe_stream_summary(
        StreamName=stream_name
    )

    summary = response["StreamDescriptionSummary"]

    return {
        "stream_name": summary["StreamName"],
        "stream_status": summary["StreamStatus"],
        "encryption_type": summary.get("EncryptionType"),
        "key_id": summary.get("KeyId"),
    }
```

### Inspect KMS Key State

```python
import boto3


def describe_kms_key(
    key_id: str,
    region: str,
) -> dict:
    kms = boto3.client("kms", region_name=region)

    response = kms.describe_key(KeyId=key_id)
    metadata = response["KeyMetadata"]

    return {
        "key_id": metadata["KeyId"],
        "key_arn": metadata["Arn"],
        "key_state": metadata["KeyState"],
        "key_manager": metadata["KeyManager"],
        "key_usage": metadata["KeyUsage"],
        "enabled": metadata["Enabled"],
    }
```

### Handle Encryption Errors

```python
import logging

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)


def publish_order_event(
    stream_name: str,
    partition_key: str,
    payload: bytes,
) -> str:
    try:
        response = kinesis.put_record(
            StreamName=stream_name,
            PartitionKey=partition_key,
            Data=payload,
        )

        return response["SequenceNumber"]

    except ClientError as exc:
        error = exc.response.get("Error", {})
        code = error.get("Code", "Unknown")

        if code in {
            "KMSAccessDeniedException",
            "KMSDisabledException",
            "KMSInvalidStateException",
        }:
            logger.error(
                "Kinesis encryption operation failed",
                extra={
                    "error_code": code,
                    "stream_name": stream_name,
                },
            )
            raise

        logger.exception(
            "Kinesis publish operation failed",
            extra={"error_code": code},
        )
        raise
```

Do not retry permanent KMS authorization or key-state failures indefinitely.

For transient failures, use bounded retries with exponential backoff and jitter. Ensure SDK-level retries and application-level retries do not multiply unexpectedly.

## Terraform: Kinesis Stream with Customer-Managed KMS Key

Infrastructure as code provides a repeatable way to manage encryption configuration and key permissions.

### Create a KMS Key

```hcl
resource "aws_kms_key" "kinesis" {
  description             = "KMS key for orders Kinesis stream"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  tags = {
    Environment = "production"
    Application = "orders"
  }
}
```

### Create a KMS Alias

```hcl
resource "aws_kms_alias" "kinesis" {
  name          = "alias/orders-kinesis-key"
  target_key_id = aws_kms_key.kinesis.key_id
}
```

### Create the Kinesis Stream

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-stream"
  shard_count      = 2
  retention_period = 48

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  tags = {
    Environment = "production"
    Application = "orders"
  }
}
```

The AWS provider version and resource schema should be pinned and validated as part of the infrastructure repository.

### Grant Producer Access

```hcl
data "aws_iam_policy_document" "producer_kms" {
  statement {
    sid    = "GenerateDataKeyForKinesis"
    effect = "Allow"

    actions = [
      "kms:GenerateDataKey"
    ]

    resources = [
      aws_kms_key.kinesis.arn
    ]
  }
}

resource "aws_iam_policy" "producer_kms" {
  name   = "orders-kinesis-producer-kms"
  policy = data.aws_iam_policy_document.producer_kms.json
}

resource "aws_iam_role_policy_attachment" "producer_kms" {
  role       = aws_iam_role.orders_producer.name
  policy_arn = aws_iam_policy.producer_kms.arn
}
```

### Grant Consumer Access

```hcl
data "aws_iam_policy_document" "consumer_kms" {
  statement {
    sid    = "DecryptKinesisRecords"
    effect = "Allow"

    actions = [
      "kms:Decrypt"
    ]

    resources = [
      aws_kms_key.kinesis.arn
    ]
  }
}

resource "aws_iam_policy" "consumer_kms" {
  name   = "orders-kinesis-consumer-kms"
  policy = data.aws_iam_policy_document.consumer_kms.json
}

resource "aws_iam_role_policy_attachment" "consumer_kms" {
  role       = aws_iam_role.orders_consumer.name
  policy_arn = aws_iam_policy.consumer_kms.arn
}
```

The key policy must also permit the intended authorization path. The IAM policies above do not independently override a restrictive key policy.

### Validate Terraform

```bash
terraform fmt -check
```

```bash
terraform validate
```

```bash
terraform plan
```

Review the plan carefully, especially changes involving:

- Key replacement.
- Key deletion scheduling.
- Key policy replacement.
- Stream encryption configuration.
- IAM role attachments.

A KMS key replacement can have significant data recovery implications.

## Monitoring and Auditing

### CloudWatch Metrics

Monitor Kinesis metrics related to record ingestion, retrieval, and throttling:

| Metric | Purpose |
|---|---|
| `IncomingRecords` | Incoming record volume |
| `IncomingBytes` | Incoming data volume |
| `GetRecords.Records` | Records retrieved |
| `GetRecords.Bytes` | Bytes retrieved |
| `ReadProvisionedThroughputExceeded` | Read throttling |
| `WriteProvisionedThroughputExceeded` | Write throttling |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag |

These metrics do not replace KMS-specific diagnostics.

### CloudTrail KMS Events

CloudTrail records KMS API activity and can help identify authorization failures.

Investigate events such as:

- `GenerateDataKey`
- `Decrypt`
- `DescribeKey`
- `CreateGrant`
- `RevokeGrant`
- `PutKeyPolicy`
- `DisableKey`
- `EnableKey`
- `ScheduleKeyDeletion`

Example:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
  --max-results 50 \
  --region ap-south-1
```

Inspect:

- Event name.
- Principal identity.
- Key ARN.
- Error code.
- Error message.
- Event time.
- Request context.

CloudTrail Event History is useful for management and KMS API investigation. For high-volume workloads, use an appropriately configured trail and centralized logging strategy.

### KMS CloudWatch Metrics

KMS publishes service metrics that can help identify request volume, throttling, and operational issues.

Monitor relevant metrics and correlate them with:

- Kinesis producer failures.
- Consumer read failures.
- Stream encryption changes.
- Key policy updates.
- Application deployment events.

### Audit Key Usage

Use CloudTrail to investigate which principals and services are using a key.

Review:

- Unexpected principals.
- Unusual cryptographic request volume.
- Key policy modifications.
- Grant creation and revocation.
- Key state changes.
- Cross-account key usage.

Do not log sensitive record payloads as part of encryption troubleshooting.

## Production Security Best Practices

### Separate Key Administration and Usage

Use separate IAM roles for:

- KMS key administrators.
- Kinesis producers.
- Kinesis consumers.
- Infrastructure deployment.
- Security auditing.

Application roles should not be able to disable keys, change key policies, or schedule key deletion.

### Enable Key Rotation

For customer-managed symmetric encryption keys, enable automatic key rotation where supported and appropriate.

```bash
aws kms enable-key-rotation \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Rotation changes the backing key material while preserving the logical KMS key identity.

It does not require application code to change its key ARN.

### Protect Key Policies

- Restrict `kms:PutKeyPolicy`.
- Preserve a reliable administrative recovery path.
- Review policy changes through code review.
- Avoid wildcard principals.
- Avoid broad cryptographic permissions.
- Monitor unexpected grants.

### Use Encryption in Transit

Kinesis API calls should use HTTPS/TLS.

Encryption at rest does not protect records while they travel between producers, Kinesis, and consumers.

### Avoid Logging Sensitive Data

Log:

- Error code.
- Stream name.
- Key identifier where appropriate.
- Operation.
- AWS request ID.
- Timestamp.
- Application identity.

Avoid logging:

- Access keys.
- Secret keys.
- Session tokens.
- Full event payloads.
- Sensitive customer information.

## High Availability and Disaster Recovery

### Key Availability Is a Data Availability Dependency

A stream encrypted with a customer-managed KMS key depends on that key remaining usable.

A key that is disabled, deleted, or inaccessible can interrupt Kinesis operations.

Treat KMS as a critical dependency in the stream's operational architecture.

### Recovery Planning

Define:

- Key ownership.
- Key administrators.
- Key policy recovery procedures.
- Key deletion safeguards.
- Cross-account access requirements.
- Stream recovery procedures.
- Data retention requirements.
- Event archival strategy.

### Cross-Region Recovery

KMS keys are Region-specific resources unless configured as multi-Region keys.

A Kinesis stream in another Region requires an appropriate key in that Region.

Do not assume that a key ARN from one Region can be used directly for a stream in another Region.

For disaster recovery:

1. Provision the destination Kinesis stream.
2. Configure the destination encryption key.
3. Establish destination key policies.
4. Configure producer and consumer permissions.
5. Validate encryption operations.
6. Test event replay and downstream recovery.

A multi-Region KMS key does not automatically replicate a Kinesis stream or its records.

### Key Deletion Risk

Permanent key deletion can make encrypted data unrecoverable.

Before deleting a key:

- Identify all dependent streams and applications.
- Check retention and archival requirements.
- Verify migration to another key where necessary.
- Confirm that no historical encrypted data still depends on the key.
- Obtain the required approval.
- Preserve an auditable change record.

## Troubleshooting Runbook

Use this sequence when Kinesis reports an encryption or KMS error.

### Identify the Failure

- Record the exact Kinesis API operation.
- Capture the KMS error code.
- Identify the application role.
- Record the stream ARN and Region.
- Determine whether the issue affects producers, consumers, or both.

### Inspect the Stream

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Confirm the encryption type and key ID.

### Inspect the KMS Key

```bash
aws kms describe-key \
  --key-id <kms-key-arn> \
  --region ap-south-1
```

Confirm that the key exists and is enabled.

### Inspect Authorization

Review:

- Producer or consumer IAM policy.
- KMS key policy.
- KMS grants.
- Permissions boundary.
- Session policy.
- SCP.
- Cross-account authorization.

### Inspect CloudTrail

Search for the failed KMS operation and identify the denied principal and key.

### Apply the Minimum Required Correction

Examples:

- Add a missing cryptographic permission.
- Correct the key ARN.
- Enable an approved disabled key.
- Repair a key policy.
- Correct cross-account authorization.
- Resolve a KMS service or throttling issue.

### Validate Recovery

- Publish a test record.
- Retrieve a test record.
- Confirm the expected application role is used.
- Confirm CloudTrail shows successful KMS activity.
- Verify consumer progress.
- Monitor application errors and iterator age.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Granting `kms:*` to application roles | Excessive key access | Grant only required cryptographic operations |
| Assuming IAM allow is sufficient | KMS key policy may still deny access | Inspect both IAM and key policy |
| Disabling encryption to fix access denied | Weakens data protection without resolving root cause | Correct KMS authorization |
| Disabling a key without impact analysis | Can interrupt producers and consumers | Treat key state changes as controlled operations |
| Scheduling key deletion without dependency checks | Can make encrypted data unrecoverable | Perform a dependency and retention review |
| Ignoring cross-account key authorization | Stream access may succeed while KMS access fails | Validate both authorization paths |
| Sharing key administration permissions with consumers | Increases blast radius | Separate administration and usage roles |
| Assuming KMS is called for every record | Leads to incorrect performance and cost assumptions | Understand envelope encryption and data-key caching |
| Rotating or replacing keys without testing | Can disrupt dependent workloads | Validate policies and recovery before changes |
| Logging full event payloads during failures | Can expose sensitive information | Log metadata and request identifiers |
| Ignoring KMS throttling | Can cause intermittent encryption failures | Monitor usage and apply bounded retries |

## Troubleshooting Checklist

### Kinesis Configuration

- [ ] Confirmed stream name and ARN.
- [ ] Confirmed AWS account and Region.
- [ ] Verified stream status.
- [ ] Verified encryption type.
- [ ] Verified configured KMS key identifier.

### KMS Key

- [ ] Confirmed the key exists.
- [ ] Confirmed the key is enabled.
- [ ] Checked pending deletion state.
- [ ] Verified key usage and specification.
- [ ] Inspected the key policy.
- [ ] Inspected KMS grants.
- [ ] Confirmed the key is in the correct Region.

### Authorization

- [ ] Identified the actual application role.
- [ ] Checked producer or consumer KMS permissions.
- [ ] Checked explicit deny statements.
- [ ] Checked permissions boundaries.
- [ ] Checked session policies.
- [ ] Checked organization SCPs.
- [ ] Validated cross-account authorization.

### Operations

- [ ] Inspected CloudTrail KMS events.
- [ ] Checked for KMS throttling or service errors.
- [ ] Avoided retrying permanent authorization failures.
- [ ] Validated publishing and reading.
- [ ] Confirmed downstream processing recovery.
- [ ] Documented the corrective action.

## Interview Questions

### What is server-side encryption in Kinesis?

It is encryption of stream data at rest using AWS-managed or customer-managed KMS keys. Kinesis handles encryption and decryption without requiring applications to encrypt every record themselves.

### What is envelope encryption?

Envelope encryption uses a data key to encrypt data and protects that data key using a master key in KMS. It reduces the need to invoke KMS for every individual record.

### Why can a producer have Kinesis permissions but still receive `KMSAccessDeniedException`?

The producer may be authorized to call Kinesis but not authorized to use the KMS key protecting the stream. Kinesis and KMS authorization must both succeed.

### What is the difference between an IAM policy and a KMS key policy?

An IAM policy grants permissions to an identity. A KMS key policy controls access to a specific KMS key and determines which principals or IAM authorization paths can use it.

### What happens if a KMS key is disabled?

Operations that require the key can fail. Producers and consumers may be unable to complete encryption or decryption operations until the key is restored to a usable state.

### Why should key administration and application usage be separated?

It limits the impact of compromised application credentials and prevents runtime services from modifying or deleting the encryption keys protecting their data.

### Does enabling multi-Region KMS keys replicate Kinesis data?

No. Multi-Region KMS keys provide related cryptographic keys across Regions. They do not replicate Kinesis streams or records.

### How do you investigate a KMS access denied error?

Identify the failing operation and principal, inspect the stream encryption configuration, verify the key state, review IAM and key policies, inspect grants and CloudTrail events, and correct the minimum required permission.

## Key Takeaways

- Kinesis server-side encryption uses envelope encryption, with KMS protecting data keys rather than directly encrypting every record through an individual KMS request.
- Kinesis permissions and KMS permissions are separate authorization requirements; inspect IAM policies, key policies, grants, and cross-account access together.
- Disabled, deleted, or incorrectly configured customer-managed keys can interrupt both producers and consumers.
- Separate key administration from application usage, enable appropriate key rotation, and protect key policies against unauthorized changes.
- Treat KMS keys as critical data-availability dependencies and validate encryption, recovery, and key lifecycle procedures before production changes.