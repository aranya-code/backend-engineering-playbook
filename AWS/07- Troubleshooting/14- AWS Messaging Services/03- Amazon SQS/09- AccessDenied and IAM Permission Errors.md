# 09- AccessDenied and IAM Permission Errors

## Overview

Amazon Simple Queue Service (SQS) uses AWS Identity and Access Management (IAM), resource-based policies, and AWS Key Management Service (KMS) permissions to control access to queues and messages.

An `AccessDenied` error indicates that an AWS request was rejected because the effective permissions did not authorize the requested operation. The rejection may originate from the IAM identity policy, queue policy, permissions boundary, service control policy (SCP), VPC endpoint policy, session policy, or KMS key policy.

SQS authorization failures commonly affect:

- Application producers publishing messages.
- Consumer workers receiving and deleting messages.
- Services such as SNS and Lambda integrating with SQS.
- Queue administration and configuration automation.
- Dead-letter queue (DLQ) redrive operations.
- Applications accessing queues encrypted with customer-managed KMS keys.

A reliable troubleshooting process must identify the principal making the request, the exact API operation, the target resource, and every applicable authorization layer.

## Understanding SQS Authorization

### Identity-Based Policies

Identity-based policies are attached to IAM users, groups, and roles. They define which SQS operations an identity can perform on specified resources.

Example: Allow an application role to send messages to a specific queue.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderPublishing",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

**When to use it:**
- Backend applications running on EC2.
- Containers running on ECS or EKS.
- Lambda execution roles.
- CI/CD deployment roles.
- Dedicated producer and consumer services.

Use the minimum required actions rather than granting broad permissions such as `sqs:*`.

### Resource-Based Queue Policies

SQS queue policies are resource-based policies attached directly to a queue. They control which AWS principals can access the queue.

They are particularly important for cross-account access and service integrations.

Example: Allow an SNS topic to send messages to an SQS queue.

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

The `aws:SourceArn` condition restricts access to the intended SNS topic and helps prevent unauthorized service principals from using the permission.

**Production considerations:**
- Restrict service principals using source ARN conditions.
- Avoid wildcard principals unless explicitly required.
- Review queue policies during infrastructure changes.
- Validate the queue policy independently from the application's IAM policy.

### Explicit Deny and Permission Boundaries

An explicit `Deny` overrides an applicable `Allow`.

An IAM role may have an identity policy allowing `sqs:ReceiveMessage`, but another applicable policy can still deny the operation.

Important authorization controls include:

| Policy or control | Purpose |
|---|---|
| Identity-based policy | Grants permissions to an IAM identity |
| Resource-based policy | Controls access to the SQS queue |
| Permissions boundary | Limits the maximum permissions an identity can receive |
| Service control policy | Restricts permissions available to accounts or organizational units |
| Session policy | Restricts permissions for a particular role session |
| VPC endpoint policy | Restricts requests passing through an SQS VPC endpoint |
| KMS key policy | Controls access to encrypted queue data keys |

Do not assume that attaching an additional `Allow` policy resolves an authorization failure. Identify the policy layer imposing the restriction.

## SQS API Operations and Required Permissions

A common source of `AccessDenied` errors is an incomplete IAM policy.

SQS permissions are action-specific. A role that can receive messages may not be able to delete them or inspect queue attributes.

| Operation | IAM action | Typical purpose |
|---|---|---|
| Send message | `sqs:SendMessage` | Publish a message |
| Receive messages | `sqs:ReceiveMessage` | Retrieve messages |
| Delete message | `sqs:DeleteMessage` | Acknowledge successful processing |
| Delete message batch | `sqs:DeleteMessageBatch` | Delete multiple messages |
| Send message batch | `sqs:SendMessageBatch` | Publish multiple messages |
| Change visibility | `sqs:ChangeMessageVisibility` | Extend or modify visibility timeout |
| Change visibility batch | `sqs:ChangeMessageVisibilityBatch` | Modify visibility for multiple messages |
| Get queue attributes | `sqs:GetQueueAttributes` | Inspect queue configuration and metrics |
| Get queue URL | `sqs:GetQueueUrl` | Resolve a queue URL |
| List queues | `sqs:ListQueues` | Discover queues |
| Set queue attributes | `sqs:SetQueueAttributes` | Modify queue configuration |
| Purge queue | `sqs:PurgeQueue` | Remove all messages |
| Tag queue | `sqs:TagQueue` | Add resource tags |
| Untag queue | `sqs:UntagQueue` | Remove resource tags |

Some operations use `Resource: "*"`, while message and queue-specific operations generally support queue-level resource ARNs. Check the IAM service authorization reference for the resource and condition-key requirements of each action.

### Producer Permission Example

A producer generally needs `sqs:SendMessage`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderProducer",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

If the application uses `SendMessageBatch`, include `sqs:SendMessageBatch`.

### Consumer Permission Example

A consumer that receives, processes, deletes, and extends message visibility needs additional permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderConsumer",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:DeleteMessageBatch",
        "sqs:ChangeMessageVisibility",
        "sqs:ChangeMessageVisibilityBatch",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

If the application resolves the queue URL dynamically, it may also need `sqs:GetQueueUrl`.

### Queue Administration Permissions

Administrative operations should be separated from application runtime permissions.

For example, a deployment role may need:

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Avoid granting queue administration permissions to every application worker.

## Common AccessDenied Scenarios

### Producer Cannot Send Messages

**Typical error:**

```text
An error occurred (AccessDenied) when calling the SendMessage operation:
User is not authorized to perform: sqs:SendMessage
```

**Possible causes:**
- Missing `sqs:SendMessage`.
- Incorrect queue ARN in the IAM policy.
- IAM policy attached to the wrong role.
- Explicit deny in another policy.
- Queue policy denying the principal.
- Incorrect AWS account or Region.
- VPC endpoint policy blocking the request.

**Troubleshooting:**

1. Identify the principal used by the application.
2. Verify the role's attached and inline policies.
3. Check the queue ARN.
4. Inspect the queue resource policy.
5. Review permissions boundaries and organization policies.
6. Check the VPC endpoint policy if traffic uses an endpoint.

Use the AWS CLI to inspect the queue policy:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names Policy \
  --region ap-south-1
```

### Consumer Cannot Receive Messages

**Typical error:**

```text
An error occurred (AccessDenied) when calling the ReceiveMessage operation
```

Verify that the consumer role has:

- `sqs:ReceiveMessage`
- `sqs:GetQueueAttributes` when queue attributes are retrieved
- `sqs:GetQueueUrl` when resolving the queue URL dynamically

Also verify that the role is authorized for the correct queue ARN.

A consumer may successfully initialize its AWS client but fail when it attempts to receive messages. Client initialization does not prove that the role has permission to access the queue.

### Consumer Cannot Delete Messages

**Typical error:**

```text
An error occurred (AccessDenied) when calling the DeleteMessage operation
```

This commonly happens when a consumer policy grants receive permission but omits delete permission.

The processing lifecycle is:

```mermaid
sequenceDiagram
    participant W as Worker
    participant S as SQS

    W->>S: ReceiveMessage
    S-->>W: Message + ReceiptHandle
    W->>W: Process message
    W->>S: DeleteMessage
    S-->>W: Delete response
```

The worker needs `sqs:DeleteMessage` to acknowledge successful processing.

For batch deletion, it needs `sqs:DeleteMessageBatch`.

**Production impact:**

If deletion is denied, the message remains in the queue. Once its visibility timeout expires, it becomes available again and may be processed repeatedly.

This can cause:
- Duplicate business operations.
- Increased receive counts.
- DLQ movement.
- Queue backlog growth.
- Repeated downstream API calls.

Implement idempotent processing even when permissions are correctly configured.

### AccessDenied for ChangeMessageVisibility

A worker may need to extend a message's visibility timeout when processing takes longer than expected.

The required permissions are:

- `sqs:ChangeMessageVisibility`
- `sqs:ChangeMessageVisibilityBatch` for batch operations.

Without these permissions, long-running tasks may become visible to other consumers before processing completes.

Ensure the consumer role has the required action and that the queue URL belongs to the expected account and Region.

### AccessDenied When Reading Queue Attributes

Applications often inspect queue attributes to validate configuration or monitor queue health.

The relevant permission is:

```text
sqs:GetQueueAttributes
```

This is separate from `sqs:ReceiveMessage`.

Do not grant message-consumption permissions merely to support queue configuration inspection.

### AccessDenied During DLQ Redrive

Managed DLQ redrive uses SQS message movement operations.

Relevant API operations include:

- `StartMessageMoveTask`
- `ListMessageMoveTasks`
- `CancelMessageMoveTask`

Corresponding IAM actions include:

```text
sqs:StartMessageMoveTask
sqs:ListMessageMoveTasks
sqs:CancelMessageMoveTask
```

Depending on the operation and configuration, the principal may also require permissions to inspect source and destination queues and access encrypted messages.

Check:

- Source queue ARN.
- DLQ ARN.
- Destination queue ARN.
- Queue type compatibility.
- Source queue redrive configuration.
- DLQ `RedriveAllowPolicy`.
- IAM permissions.
- KMS key permissions.

A successful redrive task does not prove that downstream application processing succeeded.

## Cross-Account SQS AccessDenied

Cross-account access requires authorization from both the requesting identity and the target resource.

For example:

- Account A owns the application role.
- Account B owns the SQS queue.
- The application in Account A sends messages to the queue in Account B.

The role in Account A needs an identity-based policy allowing the operation. The queue in Account B must also permit that principal through its resource policy.

### Identity Policy in Account A

Attach this policy to the application role in Account A:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountQueuePublishing",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders-queue"
    }
  ]
}
```

### Queue Policy in Account B

Attach this policy to the queue in Account B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountAProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/order-producer-role"
      },
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders-queue"
    }
  ]
}
```

The account IDs, Region, queue ARN, and role ARN must match the actual deployment.

### Cross-Account Troubleshooting Checklist

| Check | Expected condition |
|---|---|
| Producer IAM policy | Allows the required SQS action |
| Queue resource policy | Allows the external principal |
| Queue ARN | References the target account |
| Region | Matches the queue's Region |
| Explicit denies | No applicable policy denies access |
| SCP | Does not restrict the operation |
| Permissions boundary | Allows the required permission |
| KMS key policy | Allows required encryption operations |
| VPC endpoint policy | Allows the destination queue and action |

Cross-account access is not granted simply because the application role has an identity-based `Allow`.

## KMS Permission Errors with Encrypted Queues

SQS supports server-side encryption using AWS-managed or customer-managed KMS keys.

When a queue uses a customer-managed KMS key, producers and consumers may require additional KMS permissions.

### Common KMS Errors

```text
AccessDeniedException:
User is not authorized to perform kms:GenerateDataKey
```

```text
AccessDeniedException:
User is not authorized to perform kms:Decrypt
```

These errors may appear during SQS operations even when the role has the required SQS permissions.

### Producer KMS Permissions

A producer using a customer-managed key may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowQueueEncryption",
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

### Consumer KMS Permissions

A consumer may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowQueueDecryption",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

These are illustrative identity-policy permissions. The actual authorization also depends on the KMS key policy, grants, encryption configuration, and principal making the request.

### Inspect Queue Encryption Configuration

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names KmsMasterKeyId KmsDataKeyReusePeriodSeconds \
  --region ap-south-1
```

### Inspect the KMS Key Policy

```bash
aws kms get-key-policy \
  --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
  --policy-name default \
  --region ap-south-1
```

**Production considerations:**
- Verify both IAM permissions and KMS key policy authorization.
- Ensure the key is enabled and available in the correct Region.
- Avoid granting broad KMS access.
- Review key rotation and lifecycle management.
- Ensure service integrations have the required KMS permissions where applicable.

## SQS AccessDenied in SNS and Lambda Integrations

### SNS Cannot Publish to SQS

When SNS delivers messages to an SQS subscription, the queue policy must authorize SNS to call `sqs:SendMessage`.

A missing or incorrect queue policy can cause delivery failures even when the SNS topic itself is configured correctly.

Example queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

For cross-account SNS-to-SQS delivery, validate the topic and queue account relationship, queue policy, and encryption configuration.

### Lambda Cannot Read from SQS

When Lambda polls an SQS queue, its execution role needs permissions to consume messages.

Common permissions include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowLambdaQueueConsumption",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

For encrypted queues, verify the relevant KMS permissions and key policy.

Also distinguish Lambda execution-role permissions from event source mapping configuration. The role authorizes queue operations; the event source mapping controls the polling integration.

## VPC Endpoint Policy Restrictions

Applications running inside private subnets may access SQS through an interface VPC endpoint.

A VPC endpoint policy can restrict which queues and actions are accessible through that endpoint.

Even if the IAM role permits `sqs:SendMessage`, the endpoint policy may reject the request.

Example endpoint policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersQueueAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

This example assumes IAM and queue policies provide the remaining authorization controls. The wildcard principal should not be interpreted as a replacement for identity-level least privilege.

Inspect endpoint configuration:

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=service-name,Values=com.amazonaws.ap-south-1.sqs \
  --region ap-south-1
```

Inspect the endpoint policy:

```bash
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids vpce-0123456789abcdef0 \
  --query "VpcEndpoints[0].PolicyDocument" \
  --region ap-south-1
```

Verify:
- The application uses the expected endpoint.
- The endpoint is associated with the correct VPC.
- Security groups permit the required network traffic.
- The endpoint policy permits the target queue and operation.
- DNS resolution directs traffic to the intended endpoint.

## Troubleshooting IAM with AWS CLI

### Identify the Current AWS Principal

The first step is determining which identity the application is actually using.

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AROAXXXXXXXXXXXXX:application-session",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/order-worker-role/application-session"
}
```

For an assumed role, identify the underlying IAM role rather than treating the temporary STS session ARN as the role ARN.

### Inspect Queue Attributes and Policy

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names All \
  --region ap-south-1
```

Inspect the queue policy, encryption configuration, redrive policy, and other attributes relevant to the failure.

### Inspect Attached Role Policies

```bash
aws iam list-attached-role-policies \
  --role-name order-worker-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
  --role-name order-worker-role
```

Retrieve a managed policy's default version:

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::123456789012:policy/order-worker-policy
```

Then inspect the relevant policy version:

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::123456789012:policy/order-worker-policy \
  --version-id v1
```

### Simulate IAM Permissions

The IAM policy simulator helps determine whether identity-based policies allow a particular action.

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/order-worker-role \
  --action-names sqs:ReceiveMessage sqs:DeleteMessage \
  --resource-arns arn:aws:sqs:ap-south-1:123456789012:orders-queue
```

Inspect:
- `EvalDecision`
- `MatchedStatements`
- `MissingContextValues`
- `OrganizationsDecisionDetail`
- `PermissionsBoundaryDecisionDetail`

The simulator is useful for diagnosing identity-policy evaluation, but it does not replace verification of every real request authorization layer. Resource policies, SCPs, endpoint policies, session context, and KMS authorization must be considered separately where applicable.

### Verify the Queue URL and ARN

A queue URL and queue ARN are different identifiers.

Example:

```text
Queue URL:
https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue

Queue ARN:
arn:aws:sqs:ap-south-1:123456789012:orders-queue
```

IAM resource policies generally reference the queue ARN, while SQS API operations typically use the queue URL.

Retrieve the queue URL:

```bash
aws sqs get-queue-url \
  --queue-name orders-queue \
  --region ap-south-1
```

Do not accidentally use a queue URL in an IAM `Resource` field.

## Debugging AccessDenied in Python Applications

Python backend applications commonly use Boto3 to interact with SQS.

### Inspect the Active Credentials

```python
import boto3


def inspect_aws_identity() -> dict:
    session = boto3.Session()
    sts = session.client("sts")

    return sts.get_caller_identity()


if __name__ == "__main__":
    identity = inspect_aws_identity()
    print(identity)
```

This helps identify the principal selected by Boto3's credential provider chain.

Boto3 may obtain credentials from:
- Environment variables.
- Shared AWS configuration and credentials files.
- IAM roles attached to EC2 instances.
- ECS task roles.
- EKS workload identity mechanisms.
- Lambda execution roles.
- Other supported credential providers.

Do not hardcode AWS access keys in application source code.

### Capture SQS Client Errors

```python
import logging

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)


def publish_message(queue_url: str, payload: str) -> str:
    sqs = boto3.client("sqs", region_name="ap-south-1")

    try:
        response = sqs.send_message(
            QueueUrl=queue_url,
            MessageBody=payload,
        )

        return response["MessageId"]

    except ClientError as exc:
        error = exc.response.get("Error", {})
        metadata = exc.response.get("ResponseMetadata", {})

        logger.exception(
            "SQS message publishing failed",
            extra={
                "aws_error_code": error.get("Code"),
                "aws_error_message": error.get("Message"),
                "http_status": metadata.get("HTTPStatusCode"),
                "request_id": metadata.get("RequestId"),
            },
        )
        raise
```

**Implementation considerations:**
- Preserve the original exception so callers can handle failures appropriately.
- Log AWS request IDs for correlation with AWS support and service diagnostics.
- Avoid logging message bodies containing sensitive data.
- Do not automatically retry authorization failures as if they were transient network errors.
- Alert on repeated permission failures.

### Django and FastAPI Integration

In Django or FastAPI applications, keep SQS access behind a dedicated service or repository layer.

Example service structure:

```text
app/
├── integrations/
│   └── aws/
│       ├── sqs_client.py
│       └── exceptions.py
├── services/
│   └── order_publisher.py
├── api/
│   └── routes/
└── settings.py
```

This separation provides:
- Centralized AWS client configuration.
- Consistent exception handling.
- Easier unit testing.
- Clear separation between business logic and infrastructure.
- Independent IAM policies for producers and consumers.

Do not expose raw AWS authorization errors directly through REST API responses. Translate infrastructure failures into appropriate application-level errors while preserving diagnostic details in internal logs.

## AccessDenied in Docker, ECS, and Kubernetes

### Docker Containers

A container does not automatically receive the IAM role of the machine running Docker.

For local development, credentials may be provided through a supported AWS profile or credential mechanism.

Example:

```bash
docker run --rm \
  -e AWS_PROFILE=development \
  -v "$HOME/.aws:/root/.aws:ro" \
  order-worker:latest
```

Use this only for controlled local development. Avoid mounting developer credentials into production containers.

### Amazon ECS

For ECS workloads, use task IAM roles.

Distinguish:
- Task execution role: Used by ECS infrastructure for operations such as image pulling and log delivery.
- Task role: Used by the application code inside the container.

If the application receives `AccessDenied` while accessing SQS, inspect the task role rather than assuming the execution role controls application permissions.

### Amazon EKS

For Kubernetes workloads, use workload identity rather than distributing long-lived AWS credentials to pods.

Depending on the cluster configuration, this may use EKS Pod Identity or IAM Roles for Service Accounts (IRSA).

Verify:
- The pod uses the expected service account.
- The service account is associated with the intended IAM role.
- The role trust policy allows the workload identity.
- The IAM role grants the required SQS permissions.
- The pod is not unexpectedly using another credential provider.

## CloudTrail and Authorization Diagnostics

AWS CloudTrail provides an audit trail for supported AWS API activity.

For SQS authorization investigations, inspect relevant events such as:

- `SendMessage`
- `ReceiveMessage`
- `DeleteMessage`
- `SetQueueAttributes`
- `GetQueueAttributes`
- `StartMessageMoveTask`

Event availability and recorded details depend on the operation and CloudTrail event configuration. Do not assume every message-level SQS API call is recorded as a CloudTrail management event.

Example lookup:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=SendMessage \
  --max-results 20 \
  --region ap-south-1
```

For a failed request, inspect:
- Event name.
- Event time.
- AWS Region.
- Account ID.
- User identity.
- Resource information.
- Error code and error message, when recorded.
- Request parameters.

For authorization failures, correlate CloudTrail evidence with application logs and AWS request IDs where available.

### IAM Access Analyzer

IAM Access Analyzer can help identify unintended external access to supported resources and validate IAM policies.

Use policy validation to identify:
- Invalid policy syntax.
- Overly broad permissions.
- Incorrect action or resource combinations.
- Security findings.

It complements runtime troubleshooting but does not prove that a particular request will succeed.

## Infrastructure as Code: Terraform IAM Configuration

Manage SQS permissions through infrastructure as code to maintain consistent and reviewable access controls.

Example:

```hcl
data "aws_iam_policy_document" "order_worker" {
  statement {
    sid    = "ConsumeOrders"
    effect = "Allow"

    actions = [
      "sqs:ReceiveMessage",
      "sqs:DeleteMessage",
      "sqs:DeleteMessageBatch",
      "sqs:ChangeMessageVisibility",
      "sqs:ChangeMessageVisibilityBatch",
      "sqs:GetQueueAttributes"
    ]

    resources = [
      aws_sqs_queue.orders.arn
    ]
  }
}

resource "aws_iam_policy" "order_worker" {
  name   = "order-worker-sqs-policy"
  policy = data.aws_iam_policy_document.order_worker.json
}

resource "aws_iam_role_policy_attachment" "order_worker" {
  role       = aws_iam_role.order_worker.name
  policy_arn = aws_iam_policy.order_worker.arn
}
```

### Terraform Queue Policy for SNS

```hcl
data "aws_iam_policy_document" "orders_queue" {
  statement {
    sid    = "AllowOrdersTopic"
    effect = "Allow"

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.orders.arn
    ]

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values = [
        aws_sns_topic.orders.arn
      ]
    }
  }
}

resource "aws_sqs_queue_policy" "orders" {
  queue_url = aws_sqs_queue.orders.id
  policy    = data.aws_iam_policy_document.orders_queue.json
}
```

### Infrastructure Deployment Considerations

- Keep producer and consumer policies separate.
- Use dedicated roles for deployment and runtime workloads.
- Review policy changes through pull requests.
- Validate resource ARNs and account boundaries.
- Avoid broad wildcard actions and resources.
- Test cross-account policies in the target account.
- Ensure KMS key policies and queue policies are managed consistently.
- Avoid replacing an existing queue policy without merging required statements.

## Production Troubleshooting Workflow

Use a consistent sequence rather than changing policies randomly.

```mermaid
flowchart TD
    A["SQS AccessDenied"] --> B["Identify failing API operation"]
    B --> C["Run sts get-caller-identity"]
    C --> D["Identify IAM principal"]
    D --> E["Inspect identity policy"]
    E --> F["Inspect queue resource policy"]
    F --> G["Check permissions boundary and SCP"]
    G --> H["Check session and VPC endpoint policies"]
    H --> I{"Queue encrypted with customer-managed KMS key?"}
    I -->|Yes| J["Inspect KMS IAM and key policy"]
    I -->|No| K["Validate Region, account, queue ARN"]
    J --> K
    K --> L["Simulate identity permissions"]
    L --> M["Inspect CloudTrail and application logs"]
    M --> N["Apply least-privilege correction"]
    N --> O["Retest the exact operation"]
```

### Investigation Checklist

| Step | Investigation | Expected result |
|---|---|---|
| 1 | Identify failing API | Exact denied operation is known |
| 2 | Inspect caller identity | Correct IAM role or principal is identified |
| 3 | Verify AWS Region | Application targets the intended Region |
| 4 | Verify queue ARN | Correct account and queue are referenced |
| 5 | Inspect identity policy | Required action is allowed |
| 6 | Inspect queue policy | Resource-based access is correct |
| 7 | Inspect permission restrictions | No applicable boundary, SCP, or session deny |
| 8 | Inspect endpoint policy | Network path permits the operation |
| 9 | Inspect KMS configuration | Required encryption permissions exist |
| 10 | Retest operation | Request succeeds with least privilege |

### Production Alerting

Monitor authorization failures at the application and infrastructure levels.

Useful signals include:
- Count of SQS API authorization failures.
- Producer publishing failures.
- Consumer receive and delete failures.
- Queue backlog growth.
- Age of oldest message.
- DLQ message count.
- Repeated worker exceptions.
- KMS authorization failures.

Use structured logs containing:
- Service name.
- Environment.
- AWS Region.
- Queue identifier.
- API operation.
- AWS error code.
- AWS request ID.
- Correlation ID.

Avoid logging credentials, authorization headers, message bodies containing sensitive data, or other secrets.

## Security and Operational Best Practices

### Apply Least Privilege

Assign only the actions required by each workload.

A producer should not receive queue deletion, purge, or administrative permissions unless explicitly required.

A consumer should not receive queue configuration permissions merely because it processes messages.

### Separate IAM Roles by Workload

Prefer separate roles for:

- Message producers.
- Message consumers.
- Queue administrators.
- Deployment pipelines.
- DLQ operators.
- Monitoring services.

This reduces the impact of compromised workloads and makes permission failures easier to diagnose.

### Avoid Wildcard Permissions

Avoid policies such as:

```json
{
  "Effect": "Allow",
  "Action": "sqs:*",
  "Resource": "*"
}
```

This grants unnecessarily broad access and increases the impact of credential compromise.

Use explicit actions and queue ARNs wherever supported.

### Avoid Blind Policy Changes

Do not resolve every `AccessDenied` by attaching `AdministratorAccess` or broad SQS permissions.

Instead:
1. Identify the denied operation.
2. Identify the principal.
3. Determine which authorization layer rejected the request.
4. Add the smallest required permission.
5. Validate the change with a real request.

### Test IAM Policies in CI/CD

Policy validation should be part of infrastructure deployment.

Useful checks include:
- JSON policy syntax validation.
- IAM Access Analyzer policy validation.
- Terraform plan review.
- Least-privilege checks.
- Integration tests using dedicated test roles.
- Cross-account policy verification.

### Handle Permission Errors Correctly in Applications

Authorization failures are generally configuration or security problems, not transient failures.

Do not continuously retry `AccessDenied` with exponential backoff. Repeated retries increase noise and can obscure the actual cause.

Use retries for transient failures such as throttling and temporary service errors, with bounded attempts and appropriate backoff.

## Common Mistakes and Interview Traps

| Mistake | Why it fails | Correct approach |
|---|---|---|
| Granting `ReceiveMessage` but not `DeleteMessage` | Messages cannot be acknowledged | Grant the complete consumer permission set |
| Using a queue URL in IAM `Resource` | IAM policies require the resource ARN | Use the queue ARN |
| Updating only the IAM role | Queue resource policy may still deny access | Inspect both identity and resource policies |
| Assuming an IAM `Allow` always wins | Explicit denies and policy restrictions take precedence | Inspect all applicable authorization controls |
| Ignoring KMS permissions | SQS access may fail during encryption or decryption | Inspect KMS IAM and key policies |
| Using the ECS execution role for application access | Application calls use the task role | Configure the ECS task role |
| Using broad `sqs:*` permissions | Violates least privilege | Grant action-specific permissions |
| Retrying `AccessDenied` indefinitely | Authorization failures are not normally transient | Fix the policy and fail fast |
| Ignoring VPC endpoint policies | Requests can be denied even with IAM permissions | Inspect the endpoint policy |
| Assuming successful receipt means successful processing | Delete permission or application processing may still fail | Monitor the entire message lifecycle |

Important interview distinction: **IAM identity policies, resource-based queue policies, and KMS key policies solve different authorization problems.** A successful permission check at one layer does not guarantee that the complete SQS request will be authorized.

## Key Takeaways

- Diagnose `AccessDenied` by identifying the exact API operation, caller identity, queue ARN, and applicable authorization layers.
- SQS producers and consumers require different action-specific permissions; receiving a message does not imply permission to delete it.
- Cross-account access requires appropriate authorization from both the requesting identity and the target queue policy.
- Encrypted queues may require additional KMS permissions and compatible key policies.
- Use least-privilege IAM roles, structured diagnostics, CloudTrail evidence, and repeatable policy validation instead of granting broad permissions.