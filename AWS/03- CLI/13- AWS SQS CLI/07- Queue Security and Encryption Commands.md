# 07- Queue Security and Encryption Commands

## Overview

Amazon SQS security protects messages, queue configuration, and service-to-service communication against unauthorized access, disclosure, and modification.

A production SQS security design typically combines several independent controls:

- **IAM identity policies** control what an AWS identity can do.
- **Queue resource policies** control which principals can access a queue.
- **Server-side encryption (SSE)** protects message data at rest.
- **TLS** protects messages while they travel between clients and SQS.
- **VPC endpoints and endpoint policies** control private network access to SQS.
- **CloudTrail and CloudWatch** support auditing and operational monitoring.

Encryption alone does not provide authorization. An encrypted queue can still be accessed by an unauthorized principal if its IAM and resource policies permit access.

## SQS Security Architecture

A backend service running on ECS, EKS, EC2, or Lambda typically accesses SQS using an IAM role and an AWS SDK.

```mermaid
flowchart TD
    APP[Backend Service]
    IAM[IAM Role and Identity Policy]
    VPCE[VPC Endpoint]
    TLS[TLS Connection]
    SQS[SQS Queue]
    KMS[AWS KMS Key]
    CT[CloudTrail]
    CW[CloudWatch]

    APP --> IAM
    APP --> VPCE
    VPCE --> TLS
    TLS --> SQS
    SQS --> KMS
    APP --> CT
    SQS --> CT
    SQS --> CW
```

A message operation follows this security flow:

1. The application obtains temporary credentials from its IAM role.
2. The AWS SDK signs the request using those credentials.
3. The request travels over TLS.
4. AWS evaluates IAM identity policies, queue resource policies, and applicable endpoint policies.
5. SQS performs the requested operation if authorization succeeds.
6. For an encrypted queue, SQS uses the configured encryption mechanism to protect message data.
7. CloudTrail records supported API activity, while CloudWatch provides operational metrics.

For SSE-KMS, the relevant KMS key policy and IAM permissions must also permit the required cryptographic operations.

## Inspect Queue Security Configuration

Start by inspecting the queue's attributes and resource policy.

### Retrieve Queue Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

Important security-related attributes:

| Attribute | Purpose |
|---|---|
| `QueueArn` | Identifies the queue resource |
| `Policy` | Queue resource-based access policy |
| `SqsManagedSseEnabled` | Indicates SQS-managed encryption |
| `KmsMasterKeyId` | Configured customer-managed or AWS-managed KMS key |
| `KmsDataKeyReusePeriodSeconds` | Data key reuse period for SSE-KMS |
| `RedrivePolicy` | DLQ destination and receive-count threshold |
| `RedriveAllowPolicy` | Controls which source queues can use the DLQ |

### Retrieve Queue ARN

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region ap-south-1
```

### Inspect Queue Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy \
    --query 'Attributes.Policy' \
    --output text \
    --region ap-south-1
```

The queue policy is a JSON resource policy. It can grant access to AWS principals and services, subject to applicable authorization rules.

Do not assume that an absent queue policy means the queue is publicly accessible. IAM identity policies and other applicable authorization controls still determine access.

## IAM Permissions for SQS

IAM identity policies define which SQS operations an application or operator can perform.

Use separate roles for producers, consumers, and administrative operations instead of granting broad SQS permissions to every service.

### Common SQS IAM Actions

| Action | Purpose |
|---|---|
| `sqs:SendMessage` | Publish messages |
| `sqs:SendMessageBatch` | Publish messages in batches |
| `sqs:ReceiveMessage` | Retrieve messages |
| `sqs:DeleteMessage` | Delete processed messages |
| `sqs:DeleteMessageBatch` | Delete messages in batches |
| `sqs:ChangeMessageVisibility` | Modify message visibility |
| `sqs:GetQueueAttributes` | Inspect queue attributes |
| `sqs:GetQueueUrl` | Retrieve a queue URL |
| `sqs:SetQueueAttributes` | Modify queue configuration |
| `sqs:PurgeQueue` | Remove all messages from a queue |
| `sqs:CreateQueue` | Create queues |
| `sqs:DeleteQueue` | Delete queues |
| `sqs:ListQueues` | List queues |

### Producer IAM Policy

A producer should receive only the permissions required to publish messages.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrders",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:SendMessageBatch",
        "sqs:GetQueueUrl"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

### Consumer IAM Policy

A consumer requires permissions to receive, process, and delete messages.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrders",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:DeleteMessageBatch",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

### Administrative IAM Policy

Administrative roles may need queue configuration permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:GetQueueAttributes",
        "sqs:SetQueueAttributes",
        "sqs:TagQueue",
        "sqs:UntagQueue"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

Queue creation and deletion should generally be handled by infrastructure deployment roles rather than application runtime roles.

### List Queues Permission

`ListQueues` does not support resource-level permissions. It generally requires `"Resource": "*"`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:ListQueues",
      "Resource": "*"
    }
  ]
}
```

Avoid combining this permission with unrelated administrative actions in a broad wildcard statement.

## Queue Resource Policies

An SQS queue resource policy controls access to the queue from AWS principals and services.

Resource policies are particularly important for:

- Cross-account access.
- SNS-to-SQS subscriptions.
- Service-to-service integrations.
- Explicitly restricting access to trusted principals.
- Enforcing transport security.

### Retrieve the Existing Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy \
    --region ap-south-1
```

### Create a Queue Policy

Create `queue-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApplicationRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/orders-worker-role"
      },
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes file://queue-policy-attributes.json \
    --region ap-south-1
```

The attributes file must wrap the policy as a string:

```json
{
  "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"AllowApplicationRole\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"arn:aws:iam::123456789012:role/orders-worker-role\"},\"Action\":[\"sqs:ReceiveMessage\",\"sqs:DeleteMessage\",\"sqs:GetQueueAttributes\"],\"Resource\":\"arn:aws:sqs:ap-south-1:123456789012:orders\"}]}"
}
```

For maintainability, generate the serialized policy using a deployment tool rather than manually escaping large JSON documents.

**Important:** Setting the `Policy` attribute replaces the existing queue policy. It does not merge the new statements with the existing policy. Always retrieve and preserve required statements before updating it.

## Cross-Account Queue Access

Cross-account access requires authorization from both sides:

- The caller's identity policy must allow the requested SQS action.
- The queue resource policy must allow the external principal or account.

For example, an application in account `111111111111` needs to publish to a queue in account `222222222222`.

Queue policy in the resource-owning account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/external-orders-producer"
      },
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders"
    }
  ]
}
```

The external producer role must also have an identity policy allowing `sqs:SendMessage` on the target queue ARN.

For cross-account SSE-KMS queues, the KMS key policy and caller permissions must also authorize the required KMS operations.

Prefer granting access to a specific IAM role rather than an entire external account when possible.

## Enforce HTTPS Transport

SQS API requests should use HTTPS. AWS SDKs and AWS CLI normally use HTTPS by default.

A queue resource policy can explicitly deny requests that do not use secure transport.

### Create a Secure Transport Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "sqs:*",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

Add this statement to the existing queue policy rather than replacing other required access statements.

The explicit deny prevents requests using insecure transport, even if another applicable policy grants access.

### Verify CLI HTTPS Configuration

```bash
aws configure list
```

The AWS CLI uses HTTPS by default. Do not use `--no-verify-ssl` in production.

### TLS Considerations

- Use supported TLS configurations in application runtimes.
- Keep AWS SDKs and system certificate bundles updated.
- Do not disable certificate validation.
- Avoid logging signed request headers or temporary credentials.
- Use private connectivity through VPC endpoints where required.

TLS protects data in transit. It does not replace encryption at rest or IAM authorization.

## Server-Side Encryption in SQS

SQS server-side encryption protects message data at rest.

SQS supports two primary encryption approaches:

| Encryption mode | Key management | Typical use |
|---|---|---|
| SSE-SQS | SQS-managed encryption keys | Standard encryption with minimal key administration |
| SSE-KMS | AWS KMS keys | Centralized key control, auditability, and customer-managed key policies |

SSE protects message payloads at rest. It does not encrypt every aspect of queue metadata, message attributes, or operational information in the same way.

For sensitive workloads, evaluate the complete data exposure surface, including logs, tracing systems, application databases, and downstream consumers.

## Enable SSE-SQS

SSE-SQS uses SQS-managed encryption.

It is suitable when encryption at rest is required without managing a customer-managed KMS key.

### Enable Encryption During Queue Creation

```bash
aws sqs create-queue \
    --queue-name orders \
    --attributes '{
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

For a FIFO queue:

```bash
aws sqs create-queue \
    --queue-name orders.fifo \
    --attributes '{
        "FifoQueue": "true",
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

### Enable Encryption on an Existing Queue

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

### Verify SSE-SQS

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names SqsManagedSseEnabled \
    --region ap-south-1
```

Expected attribute:

```json
{
  "Attributes": {
    "SqsManagedSseEnabled": "true"
  }
}
```

### Disable SSE-SQS

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "SqsManagedSseEnabled": "false"
    }' \
    --region ap-south-1
```

Do not disable encryption simply to troubleshoot a permission issue. Diagnose the actual authorization or configuration failure first.

## Enable SSE-KMS

SSE-KMS uses AWS Key Management Service to protect SQS message data.

Use it when the application requires:

- Customer-managed encryption keys.
- Centralized key lifecycle management.
- Explicit key policies.
- Key rotation controls.
- KMS audit events.
- Separation of duties between application and security teams.

### AWS-Managed and Customer-Managed KMS Keys

| Key type | Description | Control |
|---|---|---|
| AWS-managed SQS key (`alias/aws/sqs`) | Key managed by AWS for SQS | Limited customer control over key policy and lifecycle |
| Customer-managed KMS key | Key created and administered in the account | Customer controls policy, rotation, grants, and lifecycle |

A customer-managed key is appropriate when security requirements demand explicit control over key access and lifecycle.

### Inspect Available KMS Keys

```bash
aws kms list-keys \
    --region ap-south-1
```

Retrieve aliases:

```bash
aws kms list-aliases \
    --region ap-south-1
```

Inspect a specific key:

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ID" \
    --region ap-south-1
```

Confirm that the key is enabled and suitable for the intended encryption use.

The KMS key must be in the same Region as the SQS queue.

### Configure SSE-KMS During Queue Creation

```bash
aws sqs create-queue \
    --queue-name orders \
    --attributes '{
        "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
        "KmsDataKeyReusePeriodSeconds": "300"
    }' \
    --region ap-south-1
```

`KmsDataKeyReusePeriodSeconds` controls how long SQS can reuse a data key before requesting a new one.

The supported range is 60 to 86,400 seconds.

A shorter reuse period results in more frequent KMS calls and can increase KMS request volume and cost. A longer period reduces KMS activity but changes the data-key reuse window.

### Configure SSE-KMS on an Existing Queue

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
        "KmsDataKeyReusePeriodSeconds": "300"
    }' \
    --region ap-south-1
```

When switching from SSE-SQS to SSE-KMS, configure the KMS key and verify the resulting queue attributes.

Do not configure both encryption modes simultaneously. Use the appropriate encryption configuration for the queue.

### Verify SSE-KMS

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names KmsMasterKeyId KmsDataKeyReusePeriodSeconds \
    --region ap-south-1
```

Expected attributes:

```json
{
  "Attributes": {
    "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
    "KmsDataKeyReusePeriodSeconds": "300"
  }
}
```

### Disable SSE-KMS

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "KmsMasterKeyId": "",
        "KmsDataKeyReusePeriodSeconds": "300"
    }' \
    --region ap-south-1
```

Disabling SSE-KMS changes the queue's encryption configuration. It does not retroactively re-encrypt messages already stored in the queue.

Plan encryption changes carefully, particularly when the queue contains messages that must remain protected under an established security policy.

## KMS Key Permissions for SQS

SSE-KMS introduces an additional authorization dependency.

The application principal and the KMS key policy must permit the required cryptographic operations.

Typical permissions include:

| KMS action | Purpose |
|---|---|
| `kms:GenerateDataKey` | Generate data keys for encryption |
| `kms:Decrypt` | Decrypt data keys for message access |
| `kms:DescribeKey` | Inspect key metadata when required |

The exact permissions depend on the SQS operation and integration. Producers and consumers may require different KMS permissions.

### Example Producer KMS Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSQSDataKeyGeneration",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

### Example Consumer KMS Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSQSDataKeyDecryption",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

These are illustrative identity policies. The KMS key policy must also permit the relevant principal or delegate authorization appropriately through IAM policies.

Do not copy these statements blindly into every workload. Validate the exact permissions required for the producer, consumer, and service integration.

### Inspect KMS Key Policy

```bash
aws kms get-key-policy \
    --key-id "$KMS_KEY_ID" \
    --policy-name default \
    --region ap-south-1
```

### Update KMS Key Policy

Create `kms-key-policy.json` containing the complete intended key policy.

```bash
aws kms put-key-policy \
    --key-id "$KMS_KEY_ID" \
    --policy-name default \
    --policy file://kms-key-policy.json \
    --region ap-south-1
```

`put-key-policy` replaces the key policy. It does not merge statements.

Be especially careful not to remove the permissions required by administrators or key-management automation. An incorrect key policy can make key administration difficult or prevent intended applications from using the key.

## Key Rotation and Lifecycle Management

Customer-managed KMS keys support key rotation controls.

### Enable Automatic Rotation

```bash
aws kms enable-key-rotation \
    --key-id "$KMS_KEY_ID" \
    --region ap-south-1
```

### Verify Rotation Status

```bash
aws kms get-key-rotation-status \
    --key-id "$KMS_KEY_ID" \
    --region ap-south-1
```

### Disable Rotation

```bash
aws kms disable-key-rotation \
    --key-id "$KMS_KEY_ID" \
    --region ap-south-1
```

Automatic rotation changes the backing key material while preserving the logical KMS key identity.

It does not require replacing the SQS queue's configured key ARN.

### Key Deletion Considerations

Before scheduling deletion of a customer-managed KMS key:

- Identify every queue and application using it.
- Verify whether retained messages still depend on it.
- Confirm that no redrive or recovery process requires access.
- Review cross-account integrations.
- Establish a migration plan.
- Ensure key deletion will not make retained encrypted data inaccessible.

Disabling or deleting a KMS key can make encrypted messages unavailable for decryption.

## Restrict Queue Access by Source

For service-to-service integrations, restrict access to the expected source rather than trusting an entire service principal without conditions.

### Allow SNS to Publish to SQS

When an SNS topic delivers messages to an SQS queue, the queue policy should authorize the SNS service principal and restrict the source topic.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

The `aws:SourceArn` condition restricts publishing to the intended SNS topic. `aws:SourceAccount` provides an additional account-level constraint where supported and appropriate.

Do not grant `sqs:SendMessage` to `sns.amazonaws.com` without restricting the expected source.

For an SSE-KMS queue receiving SNS messages, verify that the KMS key policy also permits the required SNS integration operations.

## VPC Endpoints for Private SQS Access

A VPC endpoint allows workloads in a VPC to access SQS without requiring public internet routing through a NAT gateway or internet gateway.

SQS supports interface VPC endpoints powered by AWS PrivateLink.

Use an interface endpoint when private connectivity and network-level restrictions are required.

### Inspect VPC Endpoints

```bash
aws ec2 describe-vpc-endpoints \
    --filters Name=service-name,Values=com.amazonaws.ap-south-1.sqs \
    --region ap-south-1
```

### Create an Interface VPC Endpoint

```bash
aws ec2 create-vpc-endpoint \
    --vpc-id "$VPC_ID" \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.ap-south-1.sqs \
    --subnet-ids subnet-11111111 subnet-22222222 \
    --security-group-ids "$ENDPOINT_SECURITY_GROUP_ID" \
    --private-dns-enabled \
    --region ap-south-1
```

The endpoint security group should allow inbound HTTPS traffic from the application security group on TCP port 443.

The application security group must also allow outbound traffic to the endpoint security group.

### Endpoint Policy

A VPC endpoint policy restricts which SQS resources and operations can be accessed through that endpoint.

Example endpoint policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersQueueOperations",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

An endpoint policy is an additional access boundary. It does not grant IAM permissions by itself.

### Network Security Considerations

- Deploy endpoint network interfaces across multiple Availability Zones.
- Restrict endpoint security groups to application security groups.
- Use private DNS where appropriate.
- Review endpoint policies independently from IAM and queue policies.
- Confirm that DNS and routing resolve to the intended endpoint.
- Monitor endpoint availability and application connection failures.

Interface endpoints have hourly and data-processing costs. Compare those costs with the operational and security requirements of the workload.

## Audit SQS Access with CloudTrail

CloudTrail records supported AWS API activity, including SQS management and data events when configured.

Management events can capture operations such as:

- `CreateQueue`
- `DeleteQueue`
- `SetQueueAttributes`
- `GetQueueAttributes`
- `TagQueue`

Message operations such as `SendMessage`, `ReceiveMessage`, and `DeleteMessage` are data events and require explicit data-event selectors when they are to be recorded.

### Inspect CloudTrail Trails

```bash
aws cloudtrail describe-trails \
    --region ap-south-1
```

### Inspect Event Selectors

```bash
aws cloudtrail get-event-selectors \
    --trail-name orders-audit-trail \
    --region ap-south-1
```

### Configure SQS Data Events

Create `sqs-data-events.json`:

```json
{
  "TrailName": "orders-audit-trail",
  "AdvancedEventSelectors": [
    {
      "Name": "SQS message activity",
      "FieldSelectors": [
        {
          "Field": "eventCategory",
          "Equals": [
            "Data"
          ]
        },
        {
          "Field": "resources.type",
          "Equals": [
            "AWS::SQS::Queue"
          ]
        },
        {
          "Field": "resources.ARN",
          "Equals": [
            "arn:aws:sqs:ap-south-1:123456789012:orders"
          ]
        }
      ]
    }
  ]
}
```

Apply the configuration:

```bash
aws cloudtrail put-event-selectors \
    --cli-input-json file://sqs-data-events.json \
    --region ap-south-1
```

Advanced event selectors replace the existing event selector configuration for the trail. Preserve any required selectors for other services before applying the update.

### CloudTrail Security Considerations

- Data events can generate substantial event volume.
- CloudTrail data event logging can incur additional charges.
- Message bodies should not be assumed to appear in CloudTrail event records.
- Protect log storage with restrictive IAM and bucket policies.
- Enable log file validation where required.
- Use a centralized audit account for organization-wide visibility.

CloudTrail provides API audit evidence, not a complete record of application-level business processing.

## Verify Queue Security Configuration

A simple security review can inspect encryption, queue policy, and key configuration.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        QueueArn \
        Policy \
        SqsManagedSseEnabled \
        KmsMasterKeyId \
        KmsDataKeyReusePeriodSeconds \
    --region ap-south-1
```

For automated checks, evaluate the actual configuration rather than relying on the presence of one attribute.

A queue using SSE-KMS should not be treated as secure merely because `KmsMasterKeyId` is populated. The key policy, application permissions, queue policy, and transport controls must also be reviewed.

## Python and Boto3 Security Configuration

Backend services should use IAM roles and the standard AWS credential provider chain.

Avoid embedding access keys in source code, Docker images, environment files committed to Git, or application configuration.

### Create an SQS Client

```python
import boto3
from botocore.config import Config


def create_sqs_client():
    return boto3.client(
        "sqs",
        region_name="ap-south-1",
        config=Config(
            retries={
                "mode": "standard",
                "total_max_attempts": 5,
            },
            connect_timeout=5,
            read_timeout=30,
        ),
    )
```

Boto3 automatically resolves credentials from supported providers, including environment credentials, shared configuration, IAM Identity Center sessions, and workload roles.

In production:

- EC2 workloads should use instance profiles.
- ECS workloads should use task roles.
- EKS workloads should use EKS Pod Identity or IRSA.
- Lambda functions should use execution roles.

### Send a Message

```python
import json

import boto3


def publish_order(queue_url: str, order: dict) -> str:
    sqs = boto3.client("sqs", region_name="ap-south-1")

    response = sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(order),
    )

    return response["MessageId"]
```

The application role must have `sqs:SendMessage` on the target queue.

For SSE-KMS queues, ensure that the role and KMS key policy allow the required KMS operations.

### Handle Access Denied Errors

```python
import boto3
from botocore.exceptions import ClientError


def inspect_queue(queue_url: str) -> dict:
    sqs = boto3.client("sqs", region_name="ap-south-1")

    try:
        return sqs.get_queue_attributes(
            QueueUrl=queue_url,
            AttributeNames=["All"],
        )
    except ClientError as exc:
        error_code = exc.response["Error"]["Code"]

        if error_code in {
            "AccessDenied",
            "AccessDeniedException",
        }:
            raise PermissionError(
                "The current AWS identity cannot inspect this queue"
            ) from exc

        raise
```

Do not log credentials, authorization headers, or sensitive message payloads when diagnosing permission errors.

## Docker and Kubernetes Security

### Docker

Do not copy AWS access keys into an image.

Avoid:

```dockerfile
ENV AWS_ACCESS_KEY_ID=...
ENV AWS_SECRET_ACCESS_KEY=...
```

Instead, inject credentials through a secure runtime identity mechanism or a local development profile.

For local development, mount AWS configuration files read-only when needed:

```yaml
services:
  worker:
    build: .
    environment:
      AWS_PROFILE: development
      AWS_REGION: ap-south-1
    volumes:
      - ~/.aws:/root/.aws:ro
```

This example is intended for local development, not production deployment.

### Kubernetes

For workloads running on EKS:

- Prefer EKS Pod Identity or IRSA.
- Assign a dedicated IAM role to each workload.
- Restrict the role to the required SQS queue ARN.
- Avoid sharing broad node instance roles with every pod.
- Rotate and monitor credentials through the AWS-managed identity mechanism.
- Keep Kubernetes secrets free of long-lived AWS access keys wherever possible.

A dedicated workload identity limits the impact of a compromised application container.

## Encryption and Security Troubleshooting

| Error or symptom | Likely cause | Investigation |
|---|---|---|
| `AccessDenied` | Missing IAM or queue resource policy permission | Inspect caller identity and both policy layers |
| `KMS.AccessDeniedException` | Missing KMS permission or key policy authorization | Inspect KMS key policy and IAM permissions |
| `InvalidAttributeValue` | Invalid queue attribute or policy format | Validate JSON and supported attribute values |
| Queue policy update removes existing access | Policy replacement behavior | Retrieve and restore required statements |
| SNS cannot publish to encrypted queue | Queue policy or KMS integration permissions | Inspect SNS source conditions and KMS policy |
| Application cannot reach SQS privately | Endpoint, DNS, route, or security group issue | Inspect VPC endpoint and network configuration |
| Messages are encrypted but application cannot process them | Consumer authorization or application issue | Inspect receive permissions and KMS access |
| KMS key disabled | Key is unavailable for cryptographic operations | Review key state and recovery procedure |

### Verify the Current AWS Identity

```bash
aws sts get-caller-identity
```

This confirms which AWS identity is executing the command.

### Inspect IAM Policy Simulation

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:role/orders-worker-role \
    --action-names sqs:ReceiveMessage sqs:DeleteMessage \
    --resource-arns arn:aws:sqs:ap-south-1:123456789012:orders \
    --region ap-south-1
```

Policy simulation is useful for diagnosing identity policy evaluation, but it does not fully reproduce every authorization dependency, including all resource-policy, endpoint-policy, and KMS integration behavior.

## Security Best Practices

### Identity and Access Management

- Use workload roles instead of long-lived IAM user access keys.
- Separate producer, consumer, and administrative permissions.
- Scope policies to exact queue ARNs wherever supported.
- Avoid wildcard SQS actions and resources.
- Restrict cross-account access to specific principals.
- Review permissions regularly.

### Encryption

- Enable SSE-SQS or SSE-KMS according to data classification.
- Use customer-managed KMS keys when explicit key control is required.
- Restrict KMS key usage to trusted roles.
- Enable automatic rotation where appropriate.
- Protect key policies against accidental replacement.
- Do not disable encryption to work around authorization errors.

### Network Security

- Use HTTPS for every AWS API request.
- Use interface VPC endpoints when private connectivity is required.
- Restrict endpoint security groups and endpoint policies.
- Keep TLS certificate validation enabled.
- Avoid exposing credentials in network logs.

### Auditing and Monitoring

- Enable CloudTrail management event logging.
- Configure SQS data events when message API auditing is required.
- Protect audit logs from unauthorized modification.
- Monitor authorization failures and unexpected queue configuration changes.
- Alert on unusual queue access patterns.
- Review KMS key usage and policy changes.

### Deployment and Configuration Management

- Manage queue policies and encryption settings through infrastructure as code.
- Review policy changes before deployment.
- Validate complete JSON policy documents in CI/CD.
- Separate deployment roles from application roles.
- Test producer and consumer access after permission changes.
- Maintain a documented key rotation and recovery procedure.

## Common Security Mistakes

| Mistake | Risk | Prevention |
|---|---|---|
| Using `sqs:*` for application roles | Excessive queue access | Grant only required actions |
| Storing AWS keys in source code | Credential exposure | Use workload identities |
| Assuming encryption grants authorization | Unauthorized access remains possible | Configure IAM and resource policies |
| Replacing the queue policy without merging statements | Existing integrations can break | Preserve the complete policy |
| Allowing SNS without `aws:SourceArn` restrictions | Unintended service publishing | Restrict the expected topic |
| Ignoring KMS key policies | Encrypted messages become inaccessible | Validate both IAM and key policy |
| Disabling TLS certificate verification | Susceptibility to interception | Keep certificate validation enabled |
| Treating VPC endpoint policies as IAM grants | Requests still fail authorization | Configure identity and resource policies too |
| Logging full message payloads | Sensitive data exposure | Use structured, redacted logging |
| Enabling CloudTrail management events only | Message API activity may not be audited | Configure data event selectors |
| Deleting or disabling a KMS key without dependency review | Retained messages may become unreadable | Inventory dependencies before key lifecycle changes |

## Production Security Checklist

- [ ] Use IAM roles for all production workloads.
- [ ] Separate producer, consumer, and administrative permissions.
- [ ] Restrict IAM policies to required SQS actions and queue ARNs.
- [ ] Review queue resource policies for unintended principals.
- [ ] Restrict cross-account access to approved roles.
- [ ] Enforce secure transport using HTTPS and an explicit deny policy where appropriate.
- [ ] Enable SSE-SQS or SSE-KMS according to data classification.
- [ ] Validate KMS key policies and required application permissions.
- [ ] Enable key rotation where appropriate.
- [ ] Protect KMS keys against accidental deletion or disabling.
- [ ] Use VPC endpoints when private SQS access is required.
- [ ] Review endpoint security groups and endpoint policies.
- [ ] Enable CloudTrail management events.
- [ ] Configure SQS data events when message API auditing is required.
- [ ] Protect logs and redact sensitive message data.
- [ ] Validate policy changes in CI/CD before deployment.
- [ ] Test producer, consumer, and service integration access after security changes.

## Key Takeaways

- SQS security requires multiple independent controls: IAM authorization, queue resource policies, transport security, encryption, and network restrictions.
- SSE-SQS provides SQS-managed encryption, while SSE-KMS provides additional control over key policies, lifecycle, and auditing.
- SSE-KMS requires correct authorization across IAM and KMS key policies; encryption configuration alone does not guarantee application access.
- Queue policies and KMS key policies are replaced when updated, so preserve existing statements before deploying changes.
- Use workload identities, private connectivity where required, CloudTrail auditing, and least-privilege permissions for production systems.