# 05- Invalid Topic ARN and Configuration Errors

## Overview

Amazon Simple Notification Service (SNS) uses Amazon Resource Names (ARNs) to identify topics, subscriptions, and other AWS resources. An invalid topic ARN or incorrect topic configuration can prevent publishers from sending messages, subscribers from receiving notifications, or infrastructure deployments from completing successfully.

These failures commonly occur in multi-environment deployments, cross-account architectures, multi-Region systems, and applications where topic ARNs are configured through environment variables or deployment pipelines.

Troubleshooting requires distinguishing between:

- A malformed ARN.
- A valid ARN referencing a nonexistent topic.
- A topic in the wrong AWS account or Region.
- An IAM permission failure.
- An incorrect topic configuration.
- A stale or incorrectly deployed application configuration.

A successful `CreateTopic` or Terraform deployment does not guarantee that an application is publishing to the intended topic. The ARN used at runtime must match the actual resource and the application's intended environment.

## SNS Topic ARN Structure

An SNS topic ARN follows this structure:

```text
arn:partition:sns:region:account-id:topic-name
```

Example:

```text
arn:aws:sns:ap-south-1:123456789012:orders-events
```

| Component | Example | Description |
|---|---|---|
| Partition | `aws` | AWS partition identifier. |
| Service | `sns` | AWS service name. |
| Region | `ap-south-1` | Region where the topic exists. |
| Account ID | `123456789012` | AWS account owning the topic. |
| Resource name | `orders-events` | SNS topic name. |

Common partitions include:

| Partition | Usage |
|---|---|
| `aws` | Standard AWS commercial Regions. |
| `aws-us-gov` | AWS GovCloud. |
| `aws-cn` | AWS China Regions. |

The partition must match the environment in which the resource exists.

## Common Error Categories

| Error or symptom | Likely cause |
|---|---|
| `InvalidParameter` | Malformed ARN or invalid API parameter. |
| `NotFound` or topic-not-found response | Topic does not exist in the specified account and Region. |
| `AuthorizationError` | Missing IAM or resource-based permission. |
| `AccessDenied` | Caller is not authorized to perform the operation. |
| `InvalidParameterValue` | Invalid topic attribute or configuration value. |
| Application publishes to the wrong topic | Incorrect environment variable or deployment configuration. |
| Terraform creates an unexpected topic | Incorrect provider Region, account, or resource configuration. |
| Subscription references the wrong topic | Stale or incorrect topic ARN. |

Exact error codes and messages can vary by API operation and SDK version. Diagnose the underlying request and AWS response rather than relying exclusively on an application-level exception message.

## Troubleshooting Workflow

Use a consistent sequence to isolate the failure.

```mermaid
flowchart TD
    A["SNS operation fails"] --> B["Capture the exact topic ARN"]
    B --> C["Validate ARN structure"]
    C --> D{"ARN structurally valid?"}
    D -->|No| E["Correct ARN configuration"]
    D -->|Yes| F["Verify AWS identity"]
    F --> G["Verify account and Region"]
    G --> H["Check topic existence"]
    H --> I{"Topic exists?"}
    I -->|No| J["Correct environment or create intended topic"]
    I -->|Yes| K["Inspect IAM and topic policies"]
    K --> L["Inspect topic attributes and encryption"]
    L --> M["Verify application runtime configuration"]
    M --> N["Retry controlled operation and monitor"]
```

Recommended investigation order:

1. Capture the exact ARN passed to the SNS API.
2. Validate its partition, service, Region, account ID, and resource name.
3. Confirm the AWS identity used by the application.
4. Confirm the topic exists in the expected account and Region.
5. Inspect IAM permissions and topic resource policies.
6. Inspect topic attributes and encryption settings.
7. Verify application configuration and deployment artifacts.
8. Test with a controlled publish operation.

## Invalid or Malformed Topic ARN

### Symptoms

Typical symptoms include:

- SNS API calls fail immediately.
- `Publish` returns a parameter validation error.
- Topic lookup fails.
- The application constructs an ARN dynamically and produces an unexpected value.
- The ARN contains an incorrect service name, Region, or account ID.

### Common Causes

**Incorrect ARN format**

An ARN may contain missing components, extra separators, or an invalid service identifier.

Incorrect:

```text
arn:aws:sqs:ap-south-1:123456789012:orders-events
```

This is an SQS ARN, not an SNS topic ARN.

Correct:

```text
arn:aws:sns:ap-south-1:123456789012:orders-events
```

**Incorrect Region**

The topic ARN may reference a Region different from the actual topic location.

**Incorrect account ID**

A topic ARN may contain an account ID belonging to another AWS account.

**Incorrect resource name**

SNS topic names are case-sensitive. A configuration that references `Orders-Events` does not identify the same topic as `orders-events`.

### Validation Using AWS CLI

Inspect the configured AWS identity:

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/application-user"
}
```

Inspect the topic:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --region ap-south-1
```

A successful response confirms that the caller can retrieve the topic attributes. It does not prove that the caller can publish messages.

### Python ARN Validation

Validate application configuration before constructing an SNS client request.

```python
import re


SNS_TOPIC_ARN_PATTERN = re.compile(
    r"^arn:(?P<partition>aws|aws-us-gov|aws-cn):"
    r"sns:(?P<region>[a-z0-9-]+):"
    r"(?P<account_id>\d{12}):"
    r"(?P<topic_name>[A-Za-z0-9_-]{1,256})$"
)


def validate_sns_topic_arn(topic_arn: str) -> dict[str, str]:
    match = SNS_TOPIC_ARN_PATTERN.fullmatch(topic_arn)

    if not match:
        raise ValueError(
            f"Invalid SNS topic ARN format: {topic_arn!r}"
        )

    return match.groupdict()
```

Usage:

```python
topic_arn = (
    "arn:aws:sns:ap-south-1:123456789012:orders-events"
)

components = validate_sns_topic_arn(topic_arn)

print(components["region"])
print(components["account_id"])
print(components["topic_name"])
```

This validates the expected ARN format only. It does not establish that the topic exists, that the account is correct, or that the caller has permission to access it.

## Topic Does Not Exist

### Symptoms

- `GetTopicAttributes` fails for the configured ARN.
- Publishing fails even though the ARN appears valid.
- A deployment references a topic created in another environment.
- A topic was deleted and the application continues using its previous ARN.

### Investigation

List topics in the expected Region:

```bash
aws sns list-topics \
  --region ap-south-1
```

The command returns topics visible to the caller in the selected Region.

Inspect a specific topic:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --region ap-south-1
```

If the topic cannot be found, verify:

- The selected AWS account.
- The selected Region.
- The topic name.
- Whether the topic was deleted.
- Whether the application is using an outdated ARN.
- Whether the deployment pipeline created the topic in a different environment.

### Topic Creation

Create a topic only after confirming that the intended resource does not already exist.

```bash
aws sns create-topic \
  --name orders-events \
  --region ap-south-1
```

The response contains the ARN:

```json
{
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
}
```

Use the returned ARN as the deployment output or configuration value rather than manually constructing it.

Avoid automatically creating topics from application startup code. Doing so can hide infrastructure provisioning errors and create inconsistent ownership between application deployments and infrastructure management.

## Wrong AWS Account or Region

SNS topics are regional resources. An ARN identifies both the account and Region in which the topic exists.

A common failure occurs when the application uses credentials for one account while its configuration references a topic in another account.

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

### Verify Region

```bash
aws configure get region
```

The CLI Region can be overridden by:

- An explicit `--region` argument.
- SDK client configuration.
- Environment variables.
- AWS profile configuration.

### Compare ARN and Runtime Configuration

| Configuration | Expected value |
|---|---|
| AWS account | `123456789012` |
| Topic Region | `ap-south-1` |
| SNS service | `sns` |
| Topic name | `orders-events` |
| Application environment | `production` |

Do not assume that the Region used by the SDK automatically matches the Region encoded in the topic ARN.

For a cross-Region publishing architecture, explicitly configure the SNS client for the intended endpoint and verify that the topic ARN references the target Region.

### Python Region Configuration

```python
import boto3
import os


def create_sns_client():
    region = os.environ["AWS_REGION"]

    return boto3.client(
        "sns",
        region_name=region,
    )


sns_client = create_sns_client()
```

The client Region and topic ARN Region should be consistent for the intended publishing workflow.

## IAM Permission and Topic Policy Errors

A structurally valid ARN can still fail because the caller is not authorized to access the topic.

SNS authorization involves two distinct policy layers:

- Identity-based IAM policies attached to the calling principal.
- Resource-based topic policies attached to the SNS topic.

For cross-account access, both sides must be configured appropriately.

### Verify IAM Permissions

A publisher typically requires `sns:Publish` on the intended topic.

Example identity-based policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrdersEvents",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

### Inspect Topic Policy

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --attribute-names Policy \
  --region ap-south-1
```

Check whether the topic policy:

- Allows the intended AWS principal.
- Restricts access to an unexpected account.
- Contains an incorrect topic ARN.
- Contains restrictive conditions.
- Has an explicit deny statement.

An explicit deny overrides an applicable allow.

### Cross-Account Publishing

Suppose an application in account `111111111111` publishes to a topic owned by account `123456789012`.

The topic owner must allow the external principal through the topic policy, and the publisher must have an identity-based permission to publish.

Example topic policy statement:

```json
{
  "Sid": "AllowExternalPublisher",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::111111111111:role/orders-publisher"
  },
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
}
```

Use narrowly scoped principals and conditions. Avoid granting access to `"Principal": "*"` unless the public-access requirement is explicitly justified and protected by appropriate conditions.

## Incorrect Topic Configuration

A valid topic ARN does not guarantee that the topic has the configuration required by the application.

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --region ap-south-1
```

Important attributes include:

| Attribute | Purpose | Troubleshooting concern |
|---|---|---|
| `DisplayName` | Optional display name for SMS-related notifications | Usually unrelated to topic identity or publishing authorization. |
| `Policy` | Resource-based access policy | May deny the intended publisher. |
| `KmsMasterKeyId` | KMS key used for server-side encryption | Key policy or IAM permissions may prevent publishing. |
| `SubscriptionsConfirmed` | Number of confirmed subscriptions | A topic can accept messages even when no subscriber is confirmed. |
| `SubscriptionsPending` | Number of pending subscriptions | Indicates subscriptions awaiting confirmation. |
| `FifoTopic` | Identifies a FIFO topic | Publishing requirements differ from standard topics. |
| `ContentBasedDeduplication` | Controls FIFO content-based deduplication | Relevant only to FIFO topics. |

### Standard and FIFO Topic Mismatch

SNS standard and FIFO topics have different publishing requirements.

| Feature | Standard topic | FIFO topic |
|---|---|---|
| Topic name | Ordinary name | Must end with `.fifo` |
| Ordering | No ordering guarantee | Ordered within a message group |
| Deduplication | No FIFO deduplication | Deduplication supported |
| Message group ID | Not required | Required |
| Message deduplication ID | Not required | Required unless content-based deduplication is enabled |

A FIFO topic publish requires the appropriate parameters:

```python
import json
import boto3


sns = boto3.client("sns", region_name="ap-south-1")

response = sns.publish(
    TopicArn=(
        "arn:aws:sns:ap-south-1:123456789012:"
        "orders-events.fifo"
    ),
    Message=json.dumps({
        "event_id": "evt-10001",
        "event_type": "order.created",
        "order_id": "ord-10001",
    }),
    MessageGroupId="customer-123",
    MessageDeduplicationId="evt-10001",
)
```

Do not send FIFO-only parameters to standard topics. Conversely, do not omit required FIFO publishing parameters when content-based deduplication is disabled.

## Encryption and KMS Configuration Errors

SNS topics can use server-side encryption with AWS KMS.

A topic may exist and have a valid ARN while publishing fails because the caller or SNS service cannot use the configured KMS key.

### Investigation

Inspect the encryption attribute:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --attribute-names KmsMasterKeyId \
  --region ap-south-1
```

Verify:

- The KMS key exists and is enabled.
- The key belongs to the intended account and Region.
- The publisher has the required KMS permissions where applicable.
- The KMS key policy permits the required usage.
- The SNS service can use the key according to the encryption configuration.
- The key has not been disabled, scheduled for deletion, or otherwise made unavailable.

KMS permissions are separate from SNS permissions. Granting `sns:Publish` does not automatically grant permission to use a customer-managed KMS key.

Do not remove encryption as a quick production fix without evaluating data protection requirements.

## Application Configuration Errors

Incorrect environment configuration is a frequent cause of SNS publishing failures.

Typical problems include:

- Production application uses a development topic ARN.
- Docker container has an outdated environment variable.
- Kubernetes ConfigMap contains an incorrect ARN.
- CI/CD pipeline deploys a stale configuration artifact.
- Application uses a different AWS profile than expected.
- Configuration values contain leading or trailing whitespace.

### Inspect Environment Variables

Linux:

```bash
printenv SNS_TOPIC_ARN
printenv AWS_REGION
```

Docker:

```bash
docker exec <container_name> printenv SNS_TOPIC_ARN
```

Kubernetes:

```bash
kubectl describe deployment <deployment_name>
```

Inspect the relevant ConfigMap or Secret without exposing sensitive values in shared logs or terminal recordings.

### Python Configuration Validation

```python
import os


def load_sns_configuration() -> tuple[str, str]:
    topic_arn = os.getenv("SNS_TOPIC_ARN", "").strip()
    region = os.getenv("AWS_REGION", "").strip()

    if not topic_arn:
        raise RuntimeError("SNS_TOPIC_ARN is not configured")

    if not region:
        raise RuntimeError("AWS_REGION is not configured")

    if ":sns:" not in topic_arn:
        raise RuntimeError("SNS_TOPIC_ARN is not an SNS ARN")

    arn_region = topic_arn.split(":")[3]

    if arn_region != region:
        raise RuntimeError(
            "SNS topic ARN Region does not match AWS_REGION"
        )

    return topic_arn, region
```

This is a lightweight configuration check. Use a complete ARN parser or a dedicated validation function when validating multiple AWS partitions or more complex resource configurations.

### Django and FastAPI Deployment Guidance

For Django or FastAPI services:

- Load topic ARNs from environment-specific configuration.
- Validate required configuration during application startup.
- Keep infrastructure identifiers outside source code.
- Use IAM roles rather than static AWS access keys.
- Avoid logging credentials or sensitive message payloads.
- Ensure the deployed container receives the intended environment configuration.

For Kubernetes deployments, update the ConfigMap or Secret and trigger a controlled rollout when configuration changes.

## Terraform Configuration Errors

Terraform can create an SNS topic successfully while an application continues to reference an incorrect ARN.

Use Terraform outputs to expose the actual resource ARN.

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events"

  tags = {
    Environment = var.environment
    Application = "orders-service"
  }
}

output "orders_topic_arn" {
  description = "SNS topic ARN for order events"
  value       = aws_sns_topic.orders.arn
}
```

Retrieve the deployed ARN:

```bash
terraform output orders_topic_arn
```

Verify the selected provider configuration:

```hcl
provider "aws" {
  region = var.aws_region
}
```

Common Terraform problems include:

- Deploying into the wrong AWS account.
- Using an unexpected provider Region.
- Referencing a topic from another workspace.
- Hardcoding an ARN that differs from the deployed resource.
- Managing the same topic through both Terraform and manual console changes.
- Referencing a resource before its creation when using externally managed configuration.

Prefer resource references over manually constructed ARNs:

```hcl
resource "aws_iam_policy" "sns_publisher" {
  name = "orders-sns-publisher"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["sns:Publish"]
        Resource = aws_sns_topic.orders.arn
      }
    ]
  })
}
```

This keeps the IAM policy aligned with the actual resource created by Terraform.

## Diagnostic Commands

The following commands provide a practical investigation sequence.

| Purpose | Command |
|---|---|
| Verify AWS identity | `aws sts get-caller-identity` |
| Check configured Region | `aws configure get region` |
| List topics | `aws sns list-topics --region ap-south-1` |
| Inspect topic attributes | `aws sns get-topic-attributes --topic-arn <topic-arn> --region ap-south-1` |
| Inspect topic policy | `aws sns get-topic-attributes --topic-arn <topic-arn> --attribute-names Policy --region ap-south-1` |
| Inspect subscriptions | `aws sns list-subscriptions-by-topic --topic-arn <topic-arn> --region ap-south-1` |
| Inspect encryption key | `aws sns get-topic-attributes --topic-arn <topic-arn> --attribute-names KmsMasterKeyId --region ap-south-1` |

For a controlled publishing test:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --message '{"event_id":"diagnostic-001","event_type":"diagnostic.test"}' \
  --region ap-south-1
```

This command publishes a real message. Use a dedicated diagnostic topic or a clearly identified test event when testing production infrastructure. Confirm that subscribers will not interpret the diagnostic message as a real business event.

## Production Diagnostic Procedure

Follow this procedure when an SNS publishing failure occurs in a deployed backend service.

### Capture the Actual Request Configuration

Record the following non-sensitive information:

- SNS operation name.
- Topic ARN.
- AWS Region.
- AWS account ID.
- Application environment.
- SDK exception type and AWS error code.
- AWS request ID, when available.

Do not log AWS credentials or unrestricted message payloads.

### Verify the Runtime Identity

Use the same execution environment and IAM role as the failing application.

For workloads running on ECS, EC2, or EKS, inspect the configured role and credential provider chain. A successful CLI command from a developer workstation does not prove that the deployed workload has the same permissions.

### Verify Resource Existence

Call `GetTopicAttributes` using the exact ARN from the application configuration.

If it fails, investigate the account, Region, resource name, and permissions before changing application code.

### Verify Authorization

Check:

- Identity-based IAM policy.
- Topic resource policy.
- Explicit deny statements.
- Permission boundaries.
- Service control policies.
- KMS key policy and grants, if encryption is enabled.

Do not assume that a missing topic is the only explanation for a failed topic lookup. Authorization and resource-existence errors must be distinguished using the actual response and available audit evidence.

### Verify Deployment Configuration

Compare the runtime ARN with the infrastructure output for the same environment.

Check for stale containers, outdated Kubernetes ConfigMaps, incorrect CI/CD variables, and configuration drift.

### Perform a Controlled Publish

Publish a diagnostic event only after confirming that it cannot trigger unintended business processing.

Verify the SNS response and inspect subscriber-side behavior separately. SNS accepting a message does not prove successful downstream processing.

## Python Error Handling

Use explicit handling for AWS service errors instead of catching every exception and reporting it as an invalid ARN.

```python
import logging

import boto3
from botocore.exceptions import (
    BotoCoreError,
    ClientError,
)


logger = logging.getLogger(__name__)

sns = boto3.client("sns", region_name="ap-south-1")


def publish_event(topic_arn: str, message: str) -> str:
    try:
        response = sns.publish(
            TopicArn=topic_arn,
            Message=message,
        )

        return response["MessageId"]

    except ClientError as exc:
        error = exc.response.get("Error", {})
        metadata = exc.response.get("ResponseMetadata", {})

        logger.exception(
            "SNS publish failed",
            extra={
                "aws_error_code": error.get("Code"),
                "aws_request_id": metadata.get("RequestId"),
                "topic_arn": topic_arn,
            },
        )

        raise

    except BotoCoreError:
        logger.exception("SNS SDK or transport failure")
        raise
```

In production:

- Avoid logging sensitive message bodies.
- Classify errors before deciding whether to retry.
- Do not repeatedly retry malformed ARN or authorization failures.
- Use bounded retries with backoff for transient failures.
- Avoid generating a new business event ID on each retry.
- Monitor publish failures independently from consumer processing failures.

## Monitoring and Observability

Use CloudWatch, CloudTrail, and application logs together.

| Source | What to investigate |
|---|---|
| CloudWatch SNS metrics | Publish activity, failed deliveries, and subscriber delivery behavior. |
| CloudTrail | SNS API calls, caller identity, API errors, and configuration changes where recorded. |
| Application logs | Actual configured ARN, SDK error code, request ID, and environment. |
| Infrastructure state | Deployed topic ARN, account, Region, and policy configuration. |
| Deployment logs | Configuration changes and infrastructure provisioning outputs. |

Useful SNS metrics include:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`

Metric availability and dimensions depend on the SNS metric and integration type. Inspect the actual metric dimensions before creating alarms.

A publishing failure should not be diagnosed solely from subscriber delivery metrics. Publishing and subscriber delivery represent separate stages of the messaging lifecycle.

## Common Mistakes and Prevention

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Hardcoding topic ARNs | Environments can reference the wrong resource. | Use environment-specific configuration or infrastructure outputs. |
| Assuming the CLI Region is always used | SDK configuration can override the CLI default. | Explicitly configure and verify the SDK Region. |
| Confusing SNS and SQS ARNs | The service component identifies a different resource type. | Validate the ARN service component. |
| Assuming a valid ARN proves resource existence | ARN syntax does not establish that the resource exists. | Call `GetTopicAttributes`. |
| Assuming topic existence proves authorization | IAM and topic policies are independent checks. | Inspect both policy layers. |
| Treating every failure as an invalid ARN | Authorization, KMS, and configuration failures have different causes. | Inspect the AWS error code and request context. |
| Automatically creating topics at application startup | Infrastructure drift and unexpected resource creation can occur. | Manage topics through infrastructure provisioning. |
| Logging complete message payloads | Sensitive business data may leak into logs. | Log metadata and correlation identifiers. |
| Testing with real production events | Subscribers may execute actual business workflows. | Use isolated diagnostic topics or explicitly handled test events. |
| Ignoring deployment configuration drift | A correct infrastructure resource may coexist with a stale application ARN. | Compare runtime configuration with deployed infrastructure outputs. |

## Key Takeaways

- An SNS topic ARN identifies a resource by partition, service, Region, account, and topic name; validate every component.
- A valid ARN does not prove that the topic exists or that the caller has permission to access it.
- Diagnose account, Region, IAM, topic policy, encryption, and runtime configuration independently.
- Use Terraform outputs and environment-specific configuration instead of hardcoding topic ARNs.
- Separate publishing failures from subscriber delivery failures and use application logs, CloudTrail, and CloudWatch for diagnosis.