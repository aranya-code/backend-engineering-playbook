# 05- Access Denied and IAM Permission Errors

## Overview

Access denied errors in Amazon Kinesis Data Streams usually indicate that an AWS identity, resource policy, or service integration does not have the permissions required to perform an operation.

These errors commonly occur when:

- A consumer cannot describe a stream or retrieve records.
- A producer cannot publish records.
- A Lambda function cannot read from a stream.
- A Kinesis consumer cannot subscribe to an enhanced fan-out consumer.
- A KCL application cannot access its DynamoDB checkpoint table.
- A cross-account application cannot access a stream.
- A customer-managed KMS key denies encryption or decryption operations.

IAM troubleshooting requires understanding the complete authorization path rather than simply attaching broader permissions to a role.

A successful Kinesis operation can depend on several independent authorization layers:

- IAM identity policies.
- Kinesis resource policies.
- AWS Organizations service control policies (SCPs).
- Permissions boundaries.
- Session policies.
- VPC endpoint policies.
- KMS key policies and grants.
- Service-specific execution and trust policies.

This document provides a systematic approach to diagnosing Kinesis access failures, identifying the responsible authorization layer, and implementing least-privilege permissions for production workloads.

## Understanding Kinesis Authorization

### IAM Authorization Model

AWS evaluates whether an identity is permitted to perform an operation on a resource.

For Kinesis, the authorization decision generally depends on:

1. The identity making the request.
2. The requested API operation.
3. The target stream or consumer.
4. Applicable identity and resource policies.
5. Explicit denies and organization-level restrictions.
6. Additional service-specific authorization requirements.

An explicit deny overrides an allow.

A policy that grants `kinesis:GetRecords` does not automatically grant `kinesis:GetShardIterator` or `kinesis:DescribeStreamSummary`.

Each required API operation must be authorized independently.

### Authorization Flow

```mermaid
flowchart TD
    A[Application makes Kinesis API request] --> B[AWS identifies caller]
    B --> C[Evaluate identity policies]
    C --> D[Evaluate resource policies]
    D --> E[Evaluate permissions boundary and session policies]
    E --> F[Evaluate organization SCPs]
    F --> G{Explicit deny or missing allow?}
    G -->|Yes| H[AccessDenied]
    G -->|No| I{Additional service authorization required?}
    I -->|Yes| J[Evaluate KMS, endpoint, or service permissions]
    J --> K{Authorized?}
    K -->|No| H
    K -->|Yes| L[Execute Kinesis operation]
    I -->|No| L
```

The exact authorization path depends on the operation and integration. For example, SSE-KMS introduces additional KMS authorization requirements, while a cross-account stream access can require a resource-based policy.

### Identity Policies vs Resource Policies

| Policy type | Attached to | Purpose |
|---|---|---|
| Identity policy | IAM user, group, or role | Defines what the identity can access |
| Resource policy | Supported AWS resource | Defines who can access the resource |
| Permissions boundary | IAM user or role | Limits maximum identity permissions |
| Session policy | Assumed-role session | Restricts permissions for that session |
| SCP | AWS Organizations account or OU | Defines maximum permissions available in member accounts |
| VPC endpoint policy | VPC endpoint | Restricts access through that endpoint |
| KMS key policy | KMS key | Controls access to cryptographic operations |

An identity policy granting access does not override an applicable explicit deny in another policy layer.

## Identify the Caller Before Changing Permissions

The first troubleshooting step is identifying the AWS identity used by the failing application.

A developer may have permission to access a stream through the AWS CLI while the deployed application uses a different IAM role.

### Check the Current Identity

Run:

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AROAXXXXXXXXXXXXX:orders-consumer",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/orders-consumer-role/orders-consumer"
}
```

Inspect:

- AWS account ID.
- Assumed role name.
- Session name.
- Whether the identity belongs to the expected environment.

### Check the Active AWS Profile

```bash
aws configure list
```

List available profiles:

```bash
aws configure list-profiles
```

Use an explicit profile when diagnosing local access:

```bash
aws sts get-caller-identity \
  --profile development \
  --region ap-south-1
```

A common mistake is testing permissions using a developer's personal credentials instead of the application's execution role.

### Check Environment Credentials

Boto3 can obtain credentials from multiple sources, including environment variables, shared credential files, container credentials, and instance or workload roles.

Inspect environment configuration without printing secret values:

```bash
env | grep '^AWS_' | sed -E 's/=.*/=<redacted>/'
```

For production workloads, prefer IAM roles and temporary credentials over static access keys.

## Common Kinesis Access Denied Errors

### Error Classification

| Error | Likely cause | Investigation |
|---|---|---|
| `AccessDeniedException` | Missing authorization or explicit deny | Inspect identity and resource policies |
| `AccessDenied` | Operation denied by an authorization layer | Identify caller and denied action |
| `AccessDeniedException` during `GetRecords` | Missing read permissions or stream access | Inspect consumer role |
| `AccessDeniedException` during `PutRecord` | Missing producer permissions | Inspect producer role |
| `KMSAccessDeniedException` | KMS key authorization failure | Inspect key policy and IAM permissions |
| `NotAuthorizedException` | Consumer subscription authorization failure | Inspect enhanced fan-out permissions |
| `ResourceNotFoundException` | Incorrect stream, consumer, account, or Region | Verify resource identifiers |
| `ExpiredTokenException` | Expired or invalid temporary credentials | Refresh credential provider |
| `InvalidSignatureException` | Signing, clock, or credential configuration issue | Inspect request signing and system time |

Do not treat every failed request as an IAM problem. Incorrect Regions, resource identifiers, expired credentials, and network restrictions can produce similar operational symptoms.

## Required Kinesis IAM Permissions

### Producer Permissions

A producer publishing records normally requires:

- `kinesis:PutRecord`
- `kinesis:PutRecords`

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrders",
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
    }
  ]
}
```

Use `PutRecords` for batch publishing where appropriate. Grant only the operations the application actually uses.

### Consumer Permissions

A consumer using the standard `GetRecords` API commonly requires:

- `kinesis:DescribeStreamSummary`
- `kinesis:DescribeStream`
- `kinesis:ListShards`
- `kinesis:GetShardIterator`
- `kinesis:GetRecords`

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersStream",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:DescribeStream",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
    }
  ]
}
```

The exact permissions depend on the SDK calls, consumer library, and stream-management operations used by the application.

For example, an application that creates or deletes streams requires additional permissions that should not be included in a read-only consumer policy.

### Enhanced Fan-Out Permissions

Enhanced fan-out consumers use the `SubscribeToShard` API.

Depending on the implementation, the consumer may require:

- `kinesis:DescribeStreamConsumer`
- `kinesis:SubscribeToShard`

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SubscribeToOrdersConsumer",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamConsumer",
        "kinesis:SubscribeToShard"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/orders-analytics:1234567890"
    }
  ]
}
```

Use the actual registered consumer ARN.

If the application also discovers the consumer or stream dynamically, it may need additional describe or list permissions.

### Stream Discovery Permissions

Applications that discover streams dynamically may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DiscoverKinesisStreams",
      "Effect": "Allow",
      "Action": [
        "kinesis:ListStreams"
      ],
      "Resource": "*"
    }
  ]
}
```

Some discovery and listing operations require wildcard resource scope because they do not support resource-level authorization in the same way as stream-specific operations.

Keep discovery permissions separate from permissions to publish or consume records.

## Troubleshooting Producer Access Denied

### Symptom

A Python application fails while publishing records:

```text
botocore.exceptions.ClientError:
An error occurred (AccessDeniedException) when calling
the PutRecord operation: User is not authorized to perform
kinesis:PutRecord on resource ...
```

### Step 1: Verify the Producer Identity

```bash
aws sts get-caller-identity
```

Confirm that the application uses the expected role.

### Step 2: Verify the Stream ARN

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Confirm:

- Stream name.
- Account ID.
- Region.
- Stream ARN.

### Step 3: Verify the IAM Policy

Inspect the role's attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name orders-producer-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
  --role-name orders-producer-role
```

Retrieve an inline policy:

```bash
aws iam get-role-policy \
  --role-name orders-producer-role \
  --policy-name KinesisProducerPolicy
```

Verify that the policy includes the correct action and resource ARN.

### Step 4: Test Publishing

```bash
aws kinesis put-record \
  --stream-name orders-stream \
  --partition-key order-1001 \
  --data '{"event_id":"evt-1001","type":"order.created"}' \
  --region ap-south-1
```

The AWS CLI `--data` parameter expects the appropriate encoded record data. For shell environments where JSON or binary encoding is involved, ensure that the payload is passed exactly as intended.

If the CLI succeeds but the application fails, compare the credentials, Region, stream ARN, and request configuration used by both.

## Troubleshooting Consumer Access Denied

### Symptom

A consumer fails during shard discovery or record retrieval:

```text
AccessDeniedException:
User is not authorized to perform:
kinesis:GetRecords
```

### Step 1: Verify the Consumer Role

```bash
aws sts get-caller-identity
```

### Step 2: Verify Stream Access

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

If this operation fails, inspect `DescribeStreamSummary` permissions before investigating record retrieval.

### Step 3: Verify Read Permissions

Check that the role has all required read actions.

A consumer may successfully describe a stream but fail at `GetShardIterator` because the two operations require separate permissions.

### Step 4: Test Shard Discovery

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1
```

### Step 5: Test Record Retrieval

Retrieve a shard iterator:

```bash
aws kinesis get-shard-iterator \
  --stream-name orders-stream \
  --shard-id shardId-000000000000 \
  --shard-iterator-type TRIM_HORIZON \
  --region ap-south-1
```

Use the returned iterator:

```bash
aws kinesis get-records \
  --shard-iterator "<shard-iterator>" \
  --limit 100 \
  --region ap-south-1
```

Avoid logging complete shard iterators in production. Treat them as sensitive operational values.

## IAM Resource ARN Mismatches

A frequent source of access failures is an incorrect resource ARN.

### Stream ARN Format

```text
arn:aws:kinesis:<region>:<account-id>:stream/<stream-name>
```

Example:

```text
arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream
```

### Enhanced Fan-Out Consumer ARN

```text
arn:aws:kinesis:<region>:<account-id>:stream/<stream-name>/consumer/<consumer-name>:<creation-timestamp>
```

Example:

```text
arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/orders-analytics:1234567890
```

### Common ARN Mistakes

| Mistake | Why it fails |
|---|---|
| Wrong Region | Policy does not match the target resource |
| Wrong account ID | Policy references another account |
| Missing `stream/` segment | ARN does not identify the stream |
| Using stream ARN for consumer-specific operations | Required consumer resource may not match |
| Using an outdated consumer ARN | Consumer may have been recreated |
| Incorrect wildcard placement | Resource pattern does not match the target |

Retrieve the actual ARN rather than constructing it from memory.

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.StreamARN' \
  --output text
```

## Explicit Deny and Policy Evaluation

An IAM policy can contain an explicit deny that overrides an allow.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowKinesisRead",
      "Effect": "Allow",
      "Action": "kinesis:GetRecords",
      "Resource": "*"
    },
    {
      "Sid": "DenyKinesisRead",
      "Effect": "Deny",
      "Action": "kinesis:GetRecords",
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/restricted-stream"
    }
  ]
}
```

The identity cannot read `restricted-stream`, even though another statement grants `kinesis:GetRecords`.

### Common Sources of Explicit Deny

- Identity policy deny statements.
- Resource policy deny statements.
- AWS Organizations SCPs.
- Permissions boundaries.
- Session policies.
- VPC endpoint policies.
- KMS key policies.

### Inspect Organizations SCPs

If the account belongs to AWS Organizations, inspect the policies attached to its account and parent organizational units.

```bash
aws organizations list-policies-for-target \
  --target-id 123456789012 \
  --filter SERVICE_CONTROL_POLICY
```

The caller needs permission to inspect organization policies.

An SCP defines the maximum available permissions for affected principals. It does not grant permissions by itself.

### Inspect the Permissions Boundary

```bash
aws iam get-role \
  --role-name orders-consumer-role \
  --query 'Role.PermissionsBoundary'
```

If a permissions boundary exists, verify that it allows the required Kinesis actions.

An identity policy cannot grant permissions beyond the permissions boundary.

### Inspect Role Session Policies

Applications may assume roles with session policies that further restrict permissions.

Review the `AssumeRole` call and its `Policy` or `PolicyArns` parameters.

A role may have a correct attached policy while a particular assumed-role session remains restricted.

## Using the IAM Policy Simulator

The IAM Policy Simulator helps evaluate whether a principal is allowed to perform a particular action on a resource.

Example:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/orders-consumer-role \
  --action-names \
    kinesis:DescribeStreamSummary \
    kinesis:GetShardIterator \
    kinesis:GetRecords \
  --resource-arns arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream
```

Inspect:

- `EvalDecision`.
- `MatchedStatements`.
- `MissingContextValues`.
- `OrganizationsDecisionDetail`, where available.
- `PermissionsBoundaryDecisionDetail`, where available.

Possible evaluation results include:

| Result | Meaning |
|---|---|
| `allowed` | The simulated request is allowed |
| `explicitDeny` | An explicit deny applies |
| `implicitDeny` | No applicable allow was found |
| `allowedByOrganizations` | Organization-level evaluation allows the action, where reported |
| `implicitDeny` from boundary evaluation | The permissions boundary does not permit the action |

The simulator is useful but not a complete substitute for testing the actual request. It may not reproduce every resource policy, service-specific condition, network restriction, or runtime context.

## Cross-Account Kinesis Access

Cross-account access requires coordination between the account that owns the stream and the account running the consumer or producer.

For example:

- Account A owns `orders-stream`.
- Account B runs the consumer application.
- Account B needs permission to read the stream in Account A.

### Cross-Account Authorization Flow

```mermaid
flowchart LR
    A[Account B consumer role] --> B[Identity policy]
    B --> C[Kinesis request]
    C --> D[Account A stream resource policy]
    D --> E{Authorization allowed?}
    E -->|Yes| F[Read records]
    E -->|No| G[AccessDenied]
```

### Configure the Stream Resource Policy

The stream owner can attach a resource policy:

```bash
aws kinesis put-resource-policy \
  --resource-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
  --policy file://cross-account-policy.json \
  --region ap-south-1
```

Example `cross-account-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountBConsumer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::210987654321:role/orders-consumer-role"
      },
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:DescribeStream",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
    }
  ]
}
```

The consumer role in Account B must also have an identity policy allowing the required actions against the stream ARN in Account A.

Both sides must be configured correctly.

### Inspect the Resource Policy

```bash
aws kinesis get-resource-policy \
  --resource-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
  --region ap-south-1
```

Use the supported Kinesis resource-policy APIs for the stream and consumer resources involved.

### Cross-Account Considerations

- Use exact role principals instead of broad account access where possible.
- Avoid wildcard principals.
- Restrict access to required actions.
- Validate both account IDs.
- Review external IDs and trust policies if role assumption is part of the design.
- Inspect KMS key authorization separately when the stream uses customer-managed encryption.

## KMS Access Denied Errors

Kinesis supports server-side encryption using AWS-managed or customer-managed KMS keys.

When a stream uses a customer-managed key, the producer or consumer may require additional KMS permissions.

### Common KMS Errors

```text
KMSAccessDeniedException
```

Possible causes include:

- Missing `kms:GenerateDataKey` permission.
- Missing `kms:Decrypt` permission.
- KMS key policy does not allow the principal.
- Key is disabled or pending deletion.
- Incorrect key ARN or Region.
- Cross-account KMS authorization is incomplete.

### Producer Permissions

A producer using a customer-managed KMS key may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseKinesisEncryptionKey",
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

A consumer may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptKinesisRecords",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The exact permissions depend on the Kinesis operation and encryption configuration.

### Inspect Stream Encryption

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.EncryptionType'
```

Inspect the KMS key associated with the stream where available:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.KeyId'
```

### Inspect the KMS Key Policy

```bash
aws kms get-key-policy \
  --key-id <kms-key-arn> \
  --policy-name default \
  --region ap-south-1
```

Verify that the key policy and IAM policies permit the required cryptographic operations.

Do not solve KMS errors by granting unrestricted `kms:*` permissions.

## Lambda Execution Role and Kinesis Permissions

When Lambda consumes a Kinesis stream, two different permission relationships are involved.

### Lambda Execution Role

The execution role is assumed by the Lambda service when the function runs.

It grants the function permissions to access resources such as:

- DynamoDB.
- S3.
- PostgreSQL through supported network connectivity.
- Secrets Manager.
- Other AWS services.

The execution role is not necessarily responsible for polling Kinesis when Lambda uses an event source mapping.

### Event Source Mapping Permissions

Lambda's event source mapping uses permissions associated with the function's execution role to poll the stream.

Typical Kinesis permissions include:

- `kinesis:DescribeStream`
- `kinesis:DescribeStreamSummary`
- `kinesis:GetRecords`
- `kinesis:GetShardIterator`
- `kinesis:ListShards`
- `kinesis:SubscribeToShard` when enhanced fan-out is used.

The exact requirements depend on the mapping configuration and consumption mode.

### Attach an AWS-Managed Policy

For initial setup or controlled environments, the AWS-managed `AWSLambdaKinesisExecutionRole` policy can provide the required Kinesis access.

For production, review its permissions and consider a custom policy restricted to the required stream and consumer resources.

### Verify the Event Source Mapping

```bash
aws lambda list-event-source-mappings \
  --function-name orders-consumer \
  --region ap-south-1
```

Inspect the mapping:

```bash
aws lambda get-event-source-mapping \
  --uuid <mapping-uuid> \
  --region ap-south-1
```

Check:

- Mapping state.
- Function ARN.
- Event source ARN.
- Starting position.
- Consumer configuration.
- Error information.
- Last processing result.

### Lambda Trust Policy

The Lambda execution role must trust the Lambda service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

A trust policy controls who can assume the role. It does not grant Kinesis permissions by itself.

## KCL and DynamoDB Permission Errors

The Kinesis Client Library uses DynamoDB to coordinate worker leases and checkpoint progress.

A KCL application can successfully access Kinesis but fail because it cannot read or write its lease table.

### Common DynamoDB Errors

- `AccessDeniedException`
- `ResourceNotFoundException`
- `ConditionalCheckFailedException`
- Throttling exceptions

### Required DynamoDB Permissions

Depending on KCL version and configuration, the application may need permissions such as:

- `dynamodb:CreateTable`
- `dynamodb:DescribeTable`
- `dynamodb:GetItem`
- `dynamodb:PutItem`
- `dynamodb:UpdateItem`
- `dynamodb:DeleteItem`
- `dynamodb:Scan`
- `dynamodb:Query`

If the table is provisioned separately, the runtime role should not necessarily have permission to create or delete it.

Separate infrastructure provisioning permissions from application runtime permissions.

Example runtime policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageKinesisLeases",
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeTable",
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Scan",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:123456789012:table/orders-consumer-leases"
    }
  ]
}
```

Review the permissions required by the specific KCL version and configured features before deploying the policy.

### Inspect the Lease Table

```bash
aws dynamodb describe-table \
  --table-name orders-consumer-leases \
  --region ap-south-1
```

Inspect the table's capacity, status, and throttling behavior.

A DynamoDB authorization failure can interrupt checkpointing and lease coordination, causing consumer recovery problems and increased lag.

## VPC Endpoint Policy Errors

Applications running in private subnets may access Kinesis through an interface VPC endpoint.

An endpoint policy can restrict which principals and resources are accessible through that endpoint.

Even when IAM policies allow an operation, an endpoint policy can deny it.

### Inspect VPC Endpoints

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=service-name,Values=com.amazonaws.ap-south-1.kinesis \
  --region ap-south-1
```

Inspect:

- Endpoint state.
- VPC ID.
- Subnet associations.
- Security groups.
- Private DNS configuration.
- Endpoint policy.

### Common Endpoint Problems

| Problem | Impact |
|---|---|
| Endpoint policy denies action | Access denied through endpoint |
| Private DNS disabled | Requests may use an unexpected network path |
| Incorrect security group | Connection failures |
| Incorrect subnet routing | Connectivity problems |
| Wrong endpoint Region | Requests target an incorrect service endpoint |

Differentiate authorization failures from connectivity failures.

A timeout or connection refusal is not the same as an IAM `AccessDeniedException`.

## Role Trust Policy Errors

An application may be unable to assume its intended IAM role.

Common causes include:

- Incorrect trusted service principal.
- Missing `sts:AssumeRole` permission for the calling identity.
- Incorrect external ID.
- Invalid role ARN.
- Trust policy condition mismatch.
- Organization or account restrictions.

### Inspect the Trust Policy

```bash
aws iam get-role \
  --role-name orders-consumer-role \
  --query 'Role.AssumeRolePolicyDocument'
```

Example trust policy for an EC2 workload:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

For an ECS task, EKS workload, or Lambda function, configure the appropriate trust relationship.

Do not reuse an EC2 trust policy for every workload type.

## Python and Boto3 Troubleshooting

### Inspect the Actual Runtime Identity

```python
import boto3


def get_runtime_identity() -> dict:
    sts = boto3.client("sts")
    return sts.get_caller_identity()


if __name__ == "__main__":
    identity = get_runtime_identity()

    print({
        "account": identity["Account"],
        "arn": identity["Arn"],
    })
```

Avoid logging access keys, secret keys, session tokens, or complete credential objects.

### Handle Access Denied Errors Explicitly

```python
import logging

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_event(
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
        message = error.get("Message", "")

        if code in {
            "AccessDeniedException",
            "AccessDenied",
            "KMSAccessDeniedException",
        }:
            logger.error(
                "Kinesis authorization failure",
                extra={
                    "error_code": code,
                    "error_message": message,
                    "stream_name": stream_name,
                },
            )
            raise

        logger.exception(
            "Kinesis publishing failed",
            extra={"error_code": code},
        )
        raise
```

Do not repeatedly retry authorization failures. IAM policy changes, resource-policy updates, and key-policy changes require corrective action rather than normal transient retry handling.

### Verify the Runtime Region

```python
import boto3


session = boto3.Session()

print("Region:", session.region_name)
```

A client configured for the wrong Region may target a different stream or fail to locate the intended resource.

## Infrastructure as Code: Terraform IAM Policy

Define permissions through infrastructure as code to maintain consistency across environments.

### Producer Policy

```hcl
data "aws_iam_policy_document" "kinesis_producer" {
  statement {
    sid    = "PublishOrders"
    effect = "Allow"

    actions = [
      "kinesis:PutRecord",
      "kinesis:PutRecords"
    ]

    resources = [
      aws_kinesis_stream.orders.arn
    ]
  }
}

resource "aws_iam_policy" "kinesis_producer" {
  name   = "orders-kinesis-producer"
  policy = data.aws_iam_policy_document.kinesis_producer.json
}

resource "aws_iam_role_policy_attachment" "kinesis_producer" {
  role       = aws_iam_role.orders_producer.name
  policy_arn = aws_iam_policy.kinesis_producer.arn
}
```

### Consumer Policy

```hcl
data "aws_iam_policy_document" "kinesis_consumer" {
  statement {
    sid    = "ReadOrdersStream"
    effect = "Allow"

    actions = [
      "kinesis:DescribeStreamSummary",
      "kinesis:DescribeStream",
      "kinesis:ListShards",
      "kinesis:GetShardIterator",
      "kinesis:GetRecords"
    ]

    resources = [
      aws_kinesis_stream.orders.arn
    ]
  }
}

resource "aws_iam_policy" "kinesis_consumer" {
  name   = "orders-kinesis-consumer"
  policy = data.aws_iam_policy_document.kinesis_consumer.json
}

resource "aws_iam_role_policy_attachment" "kinesis_consumer" {
  role       = aws_iam_role.orders_consumer.name
  policy_arn = aws_iam_policy.kinesis_consumer.arn
}
```

### Terraform Validation

Run:

```bash
terraform fmt -check
```

```bash
terraform validate
```

Review the planned changes:

```bash
terraform plan
```

Do not apply a broad permission change without reviewing its impact.

Use separate roles for producers, consumers, infrastructure deployment, and operational administration.

## CI/CD and IAM Permission Errors

Access denied errors frequently occur after deployment because the execution environment uses a different role from the developer's local environment.

### Common CI/CD Causes

- GitHub Actions role lacks Kinesis permissions.
- OIDC trust conditions do not match the repository or branch.
- Deployment role is confused with application runtime role.
- Incorrect AWS account or Region is configured.
- Terraform deployment role cannot create or attach IAM policies.
- Permission boundaries restrict newly attached policies.

### GitHub Actions OIDC Example

A deployment workflow can assume an IAM role using GitHub Actions OIDC.

```yaml
name: Deploy Kinesis Consumer

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-deployment
          aws-region: ap-south-1

      - name: Verify identity
        run: aws sts get-caller-identity

      - name: Validate AWS access
        run: |
          aws kinesis describe-stream-summary \
            --stream-name orders-stream
```

The workflow's deployment role should have only the permissions required by the deployment process.

The application runtime role should separately receive permissions required to publish or consume records.

Avoid granting production stream access to every CI/CD job.

## CloudTrail Investigation

CloudTrail can help identify denied API calls and the principal responsible for them.

Inspect:

- Event name.
- Event source.
- User identity.
- AWS account.
- Request parameters.
- Resource ARN.
- Error code.
- Error message.
- Event time.
- Source IP address.

### Query CloudTrail Events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=GetRecords \
  --max-results 50 \
  --region ap-south-1
```

For other operations, replace `GetRecords` with the relevant API operation.

CloudTrail Event History is useful for recent management events, but it does not provide a complete record of every Kinesis data-plane request.

For deeper investigations, verify that the required data events or other relevant logging mechanisms are configured and that the event type is supported.

### CloudTrail Investigation Workflow

```mermaid
flowchart TD
    A[Application reports AccessDenied] --> B[Identify failing API operation]
    B --> C[Identify principal and resource]
    C --> D[Search CloudTrail evidence]
    D --> E[Inspect applicable IAM policies]
    E --> F[Inspect resource and organization policies]
    F --> G[Inspect KMS or endpoint authorization]
    G --> H[Apply least-privilege correction]
    H --> I[Retest using application identity]
```

CloudTrail evidence should be correlated with application logs and deployment history.

## IAM Policy Debugging Checklist

### Identity

- [ ] Confirmed the actual AWS caller identity.
- [ ] Verified account ID and Region.
- [ ] Confirmed the expected IAM role is assumed.
- [ ] Checked credential expiration.
- [ ] Verified role trust policy.

### IAM Policies

- [ ] Confirmed the required Kinesis action.
- [ ] Confirmed the resource ARN.
- [ ] Checked attached role policies.
- [ ] Checked inline policies.
- [ ] Checked permissions boundaries.
- [ ] Checked role session policies.
- [ ] Checked explicit deny statements.

### Additional Authorization Layers

- [ ] Checked AWS Organizations SCPs.
- [ ] Checked Kinesis resource policies.
- [ ] Checked KMS key policies and grants.
- [ ] Checked VPC endpoint policies.
- [ ] Checked cross-account trust and resource authorization.

### Runtime and Infrastructure

- [ ] Verified the application uses the intended credentials.
- [ ] Verified the SDK Region.
- [ ] Verified the stream and consumer ARN.
- [ ] Checked Lambda event source mapping permissions where applicable.
- [ ] Checked KCL DynamoDB permissions where applicable.
- [ ] Checked CloudTrail evidence.
- [ ] Retested using the actual runtime role.

## Security and Operational Best Practices

### Apply Least Privilege

Use separate IAM roles for:

- Producers.
- Standard consumers.
- Enhanced fan-out consumers.
- Lambda execution.
- Infrastructure deployment.
- Monitoring and administration.

Avoid using a shared role for unrelated applications.

### Avoid Wildcard Permissions

Avoid policies such as:

```json
{
  "Effect": "Allow",
  "Action": "kinesis:*",
  "Resource": "*"
}
```

This grants far more access than a producer or consumer normally requires.

Use specific actions and resource ARNs.

### Separate Deployment and Runtime Permissions

Infrastructure deployment may require permission to create streams, configure encryption, manage policies, and provision supporting resources.

Runtime applications generally need only the permissions required to publish or consume records.

Keeping these roles separate reduces the impact of application compromise.

### Use Temporary Credentials

Prefer:

- EC2 instance profiles.
- ECS task roles.
- EKS workload identity through IAM Roles for Service Accounts or EKS Pod Identity.
- Lambda execution roles.
- GitHub Actions OIDC.
- STS role assumption.

Avoid embedding long-lived IAM access keys in Docker images, source code, or CI/CD variables.

### Monitor Authorization Failures

Track:

- Access denied exceptions.
- KMS authorization failures.
- Role assumption failures.
- Consumer startup failures.
- Lambda event source mapping errors.
- KCL lease and checkpoint failures.

Alert on sustained failures that affect record ingestion or consumption.

### Audit IAM Changes

Review:

- Policy modifications.
- Role trust changes.
- Resource-policy updates.
- KMS key-policy changes.
- Permission-boundary changes.
- Organization SCP modifications.

Use CloudTrail and infrastructure-as-code review to maintain an auditable permission history.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Adding `kinesis:*` to fix an error | Grants excessive permissions | Add only the missing action |
| Testing with personal credentials | Does not validate the runtime role | Use the application's actual identity |
| Ignoring resource ARN mismatches | Policy does not match the requested resource | Retrieve the actual ARN |
| Checking only identity policies | Another policy layer may deny access | Inspect the complete authorization path |
| Assuming an allow overrides a deny | Explicit deny takes precedence | Find and resolve the deny |
| Confusing trust and permission policies | A role may be assumable but unable to access Kinesis | Validate both policies |
| Ignoring KMS permissions | Stream access can still fail during encryption or decryption | Inspect key policy and IAM permissions |
| Reusing deployment permissions at runtime | Expands application attack surface | Separate deployment and runtime roles |
| Retrying AccessDenied indefinitely | Authorization failures are not normal transient errors | Correct the policy or configuration |
| Ignoring VPC endpoint policies | Endpoint can restrict otherwise permitted requests | Inspect endpoint policy |
| Using an outdated consumer ARN | Enhanced fan-out authorization may not match | Retrieve the current consumer ARN |
| Ignoring KCL DynamoDB permissions | Lease and checkpoint operations can fail | Validate the lease-table policy |

## Key Takeaways

- Identify the actual runtime principal and failing API operation before changing IAM policies.
- Kinesis authorization can involve identity policies, resource policies, SCPs, permissions boundaries, session policies, endpoint policies, and KMS key policies.
- Use exact stream and consumer ARNs with action-specific least-privilege permissions.
- Cross-account access requires the appropriate identity-side and resource-side authorization, while encrypted streams may require additional KMS permissions.
- Separate deployment and runtime roles, investigate denied requests through CloudTrail, and validate fixes using the application's actual execution identity.