# 02- Topic Management Commands

## Overview

Amazon Simple Notification Service (SNS) topics are logical communication channels that implement the publish-subscribe messaging pattern.

A topic decouples message producers from subscribers. Producers publish messages to a topic without needing to know which applications, queues, or endpoints consume those messages.

SNS distributes published messages to configured subscriptions, enabling event-driven architectures and asynchronous communication between backend services.

Topic management through AWS CLI covers the complete topic lifecycle:

- Create Standard and FIFO topics.
- Retrieve topic attributes.
- Configure topic delivery and encryption settings.
- Modify topic policies.
- Manage topic tags.
- Inspect subscriptions.
- Delete topics.

These operations are commonly used in microservices architectures, notification systems, event-driven workflows, and distributed backend applications.

## SNS Topic Architecture

A topic acts as a distribution point between producers and subscribers.

```mermaid
flowchart TD
    A[Payment Service] --> D[SNS Topic]
    B[Order Service] --> D
    C[Notification Service] --> D

    D --> E[SQS Queue]
    D --> F[Lambda Function]
    D --> G[HTTP Endpoint]
    D --> H[Email Subscription]

    E --> I[Background Worker]
```

Each subscriber receives messages independently according to its subscription configuration.

For example, when a payment is processed:

- An order service can receive the event through SQS.
- A notification service can trigger a Lambda function.
- An analytics service can receive the event through another queue.

The producer remains independent of these downstream implementations.

## Topic Types

SNS supports Standard and FIFO topics.

| Feature | Standard | FIFO |
|---|---|---|
| Ordering | Best effort | Strict ordering within a message group |
| Delivery | At-least-once | FIFO-specific delivery and deduplication guarantees |
| Throughput | High and scalable | Subject to FIFO throughput quotas |
| Message groups | Not supported | Required |
| Deduplication | No built-in deduplication | Supported |
| Topic suffix | Any valid topic name | `.fifo` required |
| Typical use case | Notifications and event fan-out | Ordered event processing |

### Standard Topics

Standard topics are suitable for workloads where high throughput and flexible subscriber integration are more important than strict ordering.

Typical use cases:

- Application notifications.
- Microservice event distribution.
- Monitoring alerts.
- Email and mobile notifications.
- Event fan-out to multiple SQS queues.

Standard SNS delivery is at-least-once. Consumers must tolerate duplicate messages and should implement idempotent processing.

### FIFO Topics

FIFO topics provide ordering within message groups and deduplication within a five-minute deduplication interval.

Use FIFO when processing order matters, such as:

- Account balance events.
- Order state transitions.
- Inventory updates.
- Sequential business workflows.

FIFO topics require a `.fifo` suffix.

Example:

```text
payment-events.fifo
```

FIFO ordering is maintained within a message group, not globally across every message published to the topic.

## Create SNS Topics

### Create a Standard Topic

Use `create-topic` to create a Standard topic.

```bash
aws sns create-topic \
    --name payment-events \
    --region ap-south-1
```

Example response:

```json
{
    "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
}
```

The Topic ARN uniquely identifies the topic within its AWS account and Region.

Store the ARN in deployment configuration rather than repeatedly resolving it by name.

### Create a FIFO Topic

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes FifoTopic=true \
    --region ap-south-1
```

Enable content-based deduplication during creation:

```bash
aws sns create-topic \
    --name payment-events.fifo \
    --attributes \
        FifoTopic=true,ContentBasedDeduplication=true \
    --region ap-south-1
```

Content-based deduplication generates a deduplication identifier using a SHA-256 hash of the message body.

Message attributes are excluded from the generated hash.

If messages have identical bodies but different message attributes, content-based deduplication can treat them as duplicates.

For business events, consider explicit deduplication identifiers derived from stable event IDs.

### Create an Encrypted Topic

SNS supports server-side encryption using AWS KMS.

```bash
aws sns create-topic \
    --name payment-events \
    --attributes \
        KmsMasterKeyId=alias/aws/sns \
    --region ap-south-1
```

For production environments requiring customer-managed key policies, use a dedicated KMS key.

```bash
aws sns create-topic \
    --name payment-events \
    --attributes \
        KmsMasterKeyId=arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

The KMS key policy and IAM permissions must permit the required SNS encryption operations.

## List Topics

### List All Topics

```bash
aws sns list-topics \
    --region ap-south-1
```

Example response:

```json
{
    "Topics": [
        {
            "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        },
        {
            "TopicArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        }
    ]
}
```

### Extract Topic ARNs

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query 'Topics[].TopicArn' \
    --output text
```

### Filter Topics by Name

SNS topic listing returns ARNs rather than separate topic-name fields.

Use JMESPath to filter topic ARNs:

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query "Topics[?contains(TopicArn, 'payment')].TopicArn" \
    --output text
```

### Pagination

`list-topics` supports pagination through `NextToken`.

The AWS CLI automatically follows pagination unless pagination is disabled.

For scripts, avoid assuming that one response contains every topic.

Use:

```bash
aws sns list-topics \
    --region ap-south-1 \
    --no-cli-pager
```

The CLI paginator still handles service pagination.

## Retrieve Topic Attributes

SNS provides topic attributes that control configuration and behavior.

### Get All Topic Attributes

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events",
        "DisplayName": "Payment Events",
        "Owner": "123456789012",
        "SubscriptionsConfirmed": "3",
        "SubscriptionsPending": "0",
        "SubscriptionsDeleted": "0",
        "EffectiveDeliveryPolicy": "{}",
        "Policy": "{}"
    }
}
```

The exact attributes depend on topic type and configuration.

### Retrieve a Specific Attribute

Extract the topic policy:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --query 'Attributes.Policy' \
    --output text \
    --region ap-south-1
```

Retrieve subscription counts:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --query 'Attributes.{Confirmed:SubscriptionsConfirmed,Pending:SubscriptionsPending,Deleted:SubscriptionsDeleted}' \
    --output table \
    --region ap-south-1
```

Use topic attributes to inspect resource configuration and subscription state during troubleshooting.

## Modify Topic Attributes

Use `set-topic-attributes` to update supported topic configuration attributes.

The command requires:

- Topic ARN.
- Attribute name.
- Attribute value.

### Set Display Name

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --attribute-name DisplayName \
    --attribute-value "Payment Events" \
    --region ap-south-1
```

Display names are primarily relevant to supported notification protocols.

### Configure Delivery Policy

A delivery policy controls retry behavior for supported endpoint protocols.

Example:

```json
{
    "http": {
        "defaultHealthyRetryPolicy": {
            "minDelayTarget": 20,
            "maxDelayTarget": 20,
            "numRetries": 3,
            "numMaxDelayRetries": 0,
            "numNoDelayRetries": 0,
            "numMinDelayRetries": 0,
            "backoffFunction": "linear"
        }
    }
}
```

Save the policy as `delivery-policy.json`.

Apply it:

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --attribute-name DeliveryPolicy \
    --attribute-value file://delivery-policy.json \
    --region ap-south-1
```

Delivery policy behavior depends on the supported endpoint protocol. It does not replace application-level retries or consumer idempotency.

### Configure KMS Encryption

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --attribute-name KmsMasterKeyId \
    --attribute-value alias/aws/sns \
    --region ap-south-1
```

Changing the encryption key requires validating KMS key permissions and the impact on publishing and delivery integrations.

Do not disable encryption merely to troubleshoot an authorization failure.

## Topic Policy Management

SNS topics support resource-based policies.

A topic policy determines which AWS principals can perform operations against the topic.

Typical use cases include:

- Allowing another AWS account to publish messages.
- Restricting publishing to specific IAM roles.
- Allowing supported AWS services to publish events.
- Enforcing organizational access boundaries.

### Retrieve the Topic Policy

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --query 'Attributes.Policy' \
    --output text \
    --region ap-south-1
```

### Configure a Topic Policy

Create `topic-policy.json`:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPaymentServicePublish",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:role/PaymentServiceRole"
            },
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

Apply the policy:

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --attribute-name Policy \
    --attribute-value file://topic-policy.json \
    --region ap-south-1
```

A topic policy is a resource-based policy. It complements identity-based IAM permissions rather than replacing the need to evaluate both policy layers.

Avoid broad wildcard principals or unrestricted publishing permissions in production.

## Topic Encryption and KMS Configuration

SNS supports encryption at rest using AWS KMS.

Encryption protects message contents stored by SNS. It does not eliminate the need for TLS or secure endpoint configuration.

### Inspect Encryption Configuration

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region ap-south-1
```

### Use a Customer-Managed Key

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --attribute-name KmsMasterKeyId \
    --attribute-value arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Production considerations:

- Configure the KMS key policy for SNS usage.
- Grant required permissions to publishing principals where applicable.
- Review key rotation and lifecycle settings.
- Monitor KMS key state.
- Avoid disabling or deleting keys while encrypted data still depends on them.
- Validate integrations with AWS services that publish to encrypted topics.

## Topic Tag Management

Tags provide metadata for resource organization, ownership, cost allocation, and governance.

### Add Tags

```bash
aws sns tag-resource \
    --resource-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --tags \
        Key=Environment,Value=Production \
        Key=Application,Value=payment-processing \
        Key=Owner,Value=platform-engineering \
    --region ap-south-1
```

### List Tags

```bash
aws sns list-tags-for-resource \
    --resource-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

### Remove Tags

```bash
aws sns untag-resource \
    --resource-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --tag-keys Owner CostCenter \
    --region ap-south-1
```

Recommended tags:

| Key | Example |
|---|---|
| `Environment` | `Production` |
| `Application` | `payment-processing` |
| `Owner` | `platform-engineering` |
| `CostCenter` | `CC-1001` |
| `ManagedBy` | `terraform` |

Do not store credentials, personal information, or secrets in tags.

## Topic Subscription Inspection

A topic's operational state depends on its subscriptions.

### List Topic Subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

Example:

```json
{
    "Subscriptions": [
        {
            "SubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:payment-events:subscription-id",
            "Protocol": "sqs",
            "Endpoint": "arn:aws:sqs:ap-south-1:123456789012:payment-worker"
        }
    ]
}
```

### Inspect Subscription Counts

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --query 'Attributes.{Confirmed:SubscriptionsConfirmed,Pending:SubscriptionsPending,Deleted:SubscriptionsDeleted}' \
    --output table \
    --region ap-south-1
```

A pending subscription may indicate that endpoint confirmation has not completed.

For SQS subscriptions, also inspect the queue policy to verify that SNS is authorized to deliver messages.

## Delete SNS Topics

Deleting a topic permanently removes the topic and its subscriptions.

### Delete a Topic

```bash
aws sns delete-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

Important considerations:

- Deleting a topic removes its subscriptions.
- Messages already delivered to SQS queues are not deleted by deleting the topic.
- Independent subscriber resources are not automatically deleted.
- Producers using the deleted ARN will fail to publish.
- Recreating a topic with the same name produces a topic resource with a new ARN.

Before deletion, verify that no production publisher or subscriber depends on the topic.

### Verify Deletion

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query "Topics[?TopicArn=='arn:aws:sns:ap-south-1:123456789012:payment-events']"
```

An empty result indicates that the topic is no longer present in the listing.

## Boto3 Topic Management

The AWS CLI is useful for operational commands. Boto3 is preferable when topic management must be integrated into Python automation or backend services.

### Initialize the SNS Client

```python
import boto3
from botocore.config import Config


session = boto3.Session(
    region_name="ap-south-1",
)

sns = session.client(
    "sns",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        },
    ),
)
```

### Create a Topic

```python
def create_standard_topic(
    sns_client,
    topic_name: str,
) -> str:
    response = sns_client.create_topic(
        Name=topic_name,
    )

    return response["TopicArn"]
```

### Create a FIFO Topic

```python
def create_fifo_topic(
    sns_client,
    topic_name: str,
) -> str:
    if not topic_name.endswith(".fifo"):
        raise ValueError("FIFO topic names must end with .fifo")

    response = sns_client.create_topic(
        Name=topic_name,
        Attributes={
            "FifoTopic": "true",
            "ContentBasedDeduplication": "true",
        },
    )

    return response["TopicArn"]
```

### Retrieve Topic Attributes

```python
def get_topic_attributes(
    sns_client,
    topic_arn: str,
) -> dict:
    response = sns_client.get_topic_attributes(
        TopicArn=topic_arn,
    )

    return response["Attributes"]
```

### List All Topics

```python
def list_topics(sns_client) -> list[str]:
    topic_arns = []

    paginator = sns_client.get_paginator("list_topics")

    for page in paginator.paginate():
        topic_arns.extend(
            topic["TopicArn"]
            for topic in page.get("Topics", [])
        )

    return topic_arns
```

### Update Topic Attributes

```python
def update_topic_display_name(
    sns_client,
    topic_arn: str,
    display_name: str,
) -> None:
    sns_client.set_topic_attributes(
        TopicArn=topic_arn,
        AttributeName="DisplayName",
        AttributeValue=display_name,
    )
```

### Delete a Topic

```python
def delete_topic(
    sns_client,
    topic_arn: str,
) -> None:
    sns_client.delete_topic(
        TopicArn=topic_arn,
    )
```

Use explicit environment configuration and deployment approvals for destructive operations.

## Production Architecture Considerations

Topic management should be integrated into the application's infrastructure lifecycle.

### Infrastructure as Code

For production systems, manage topics through Terraform, CloudFormation, or AWS CDK.

Example Terraform configuration:

```hcl
resource "aws_sns_topic" "payment_events" {
  name              = "payment-events"
  kms_master_key_id = "alias/aws/sns"

  tags = {
    Environment = "Production"
    Application = "payment-processing"
    Owner       = "platform-engineering"
    ManagedBy   = "terraform"
  }
}
```

For a FIFO topic:

```hcl
resource "aws_sns_topic" "ordered_payment_events" {
  name                        = "payment-events.fifo"
  fifo_topic                  = true
  content_based_deduplication = true

  tags = {
    Environment = "Production"
    Application = "payment-processing"
    ManagedBy   = "terraform"
  }
}
```

Do not use manual CLI modifications as the long-term source of truth for resources managed by Terraform.

### Multi-Account and Multi-Region Design

SNS topics are regional resources.

A topic in `ap-south-1` is independent of a topic with the same name in `us-east-1`.

For multi-account architectures:

- Use topic resource policies for controlled cross-account access.
- Restrict publishing principals.
- Configure subscriber resource policies where required.
- Verify KMS key permissions for encrypted topics.
- Deploy regional topics independently.
- Design cross-Region event distribution explicitly.

SNS does not automatically replicate topics, subscriptions, or messages across Regions.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| `AccessDenied` during topic creation | Missing `sns:CreateTopic` permission | Review IAM identity policy |
| Topic not found | Incorrect account, Region, or ARN | Verify caller identity and Region |
| FIFO topic creation fails | Missing `.fifo` suffix | Use a valid FIFO topic name |
| FIFO publish fails | Missing message group or deduplication identifier | Supply required FIFO publish parameters |
| Subscription remains pending | Endpoint confirmation incomplete | Complete the endpoint confirmation workflow |
| SQS subscriber receives no messages | Queue policy denies SNS delivery | Allow `sqs:SendMessage` from the exact topic ARN |
| Encrypted topic publish fails | KMS authorization issue | Inspect KMS key policy and IAM permissions |
| Topic policy update causes access failures | Incorrect principal or policy scope | Review resource policy statements |
| Topic deletion breaks producers | Active dependencies were not migrated | Perform dependency checks before deletion |
| Duplicate messages appear | Standard delivery or retry behavior | Implement consumer-side idempotency |

### Topic Management Troubleshooting Workflow

```mermaid
flowchart TD
    A[Topic Operation Fails] --> B{Correct Account and Region?}
    B -->|No| C[Verify STS Identity and Region]
    B -->|Yes| D{Topic Exists?}
    D -->|No| E[Check Topic ARN and Lifecycle]
    D -->|Yes| F{IAM Permission Available?}
    F -->|No| G[Review Identity Policy]
    F -->|Yes| H{Resource Policy Allows Operation?}
    H -->|No| I[Review Topic Policy]
    H -->|Yes| J{Encrypted Topic?}
    J -->|Yes| K[Check KMS Permissions]
    J -->|No| L[Inspect Operation Parameters]
    K --> L
```

## Operational Checklist

Before creating or modifying an SNS topic, verify:

- [ ] The AWS account and Region are correct.
- [ ] The topic type matches ordering and throughput requirements.
- [ ] FIFO topics use the `.fifo` suffix.
- [ ] Deduplication behavior is understood.
- [ ] Topic policies restrict publishing to approved principals.
- [ ] KMS encryption is configured where required.
- [ ] Subscriber endpoints and subscription states are verified.
- [ ] SQS queue policies permit the intended SNS topic.
- [ ] Topic tags follow organizational standards.
- [ ] Monitoring and delivery-failure handling are configured.
- [ ] Infrastructure-as-code configuration reflects the intended state.
- [ ] Destructive operations have been reviewed for active dependencies.

## Key Takeaways

- SNS topics provide a publish-subscribe distribution layer that decouples producers from downstream consumers.
- Standard topics support flexible, high-throughput event distribution, while FIFO topics provide ordering within message groups and deduplication within a five-minute interval.
- Use `create-topic`, `list-topics`, `get-topic-attributes`, and `set-topic-attributes` to manage topic lifecycle and configuration.
- Topic policies, KMS encryption, subscription permissions, and resource tags are essential parts of production topic governance.
- Manage production topics through infrastructure as code and design consumers for duplicate delivery, independent failures, and regional isolation.