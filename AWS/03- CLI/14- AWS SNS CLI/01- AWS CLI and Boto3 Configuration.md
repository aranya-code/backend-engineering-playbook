# 01- AWS CLI and Boto3 Configuration

## Overview

AWS CLI and Boto3 provide command-line and Python interfaces for managing Amazon Simple Notification Service (SNS).

AWS CLI is useful for administrative operations, deployment scripts, troubleshooting, and CI/CD workflows. Boto3 provides programmatic access for backend services, automation tools, and operational applications.

SNS is a managed publish-subscribe messaging service. Applications publish messages to topics, and SNS distributes those messages to configured subscribers such as:

- Amazon SQS queues
- AWS Lambda functions
- HTTP and HTTPS endpoints
- Email endpoints
- SMS destinations
- Mobile push notification services
- Amazon Data Firehose delivery streams

A typical backend architecture uses SNS to distribute events to multiple independent consumers without requiring the producer to know their implementation details.

This document establishes the AWS CLI and Boto3 configuration required for managing SNS resources and integrating SNS into Python backend systems.

## AWS CLI Installation

AWS CLI v2 is the recommended command-line interface for AWS administration.

### Verify Installation

```bash
aws --version
```

Example:

```text
aws-cli/2.x.x Python/3.x.x Windows/10 exe/AMD64
```

The exact version and runtime details depend on the installed release.

### Install on Windows

Use the official AWS CLI v2 installer:

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Verify installation:

```powershell
aws --version
```

### Install on Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
    -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install
```

For ARM-based Linux systems, use the corresponding ARM64 installer.

### Install on macOS

Using Homebrew:

```bash
brew install awscli
```

Verify:

```bash
aws --version
```

## AWS CLI Configuration

AWS CLI needs credentials and a default Region to communicate with AWS services.

### Configure Credentials

For local development using an IAM user's access keys:

```bash
aws configure
```

The CLI prompts for:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example configuration:

```text
AWS Access Key ID: <ACCESS_KEY>
AWS Secret Access Key: <SECRET_KEY>
Default region name: ap-south-1
Default output format: json
```

The default configuration is stored in:

| File | Purpose |
|---|---|
| `~/.aws/credentials` | Access keys and credential profiles |
| `~/.aws/config` | Region, output format, and profile configuration |

On Windows, the default directory is:

```text
C:\Users\<USERNAME>\.aws\
```

Do not commit AWS credentials to Git repositories or include them in Docker images.

For production workloads, prefer IAM roles and temporary credentials.

### Inspect Configuration

```bash
aws configure list
```

Example:

```text
      Name                    Value             Type
      ----                    -----             ----
   profile                <not set>             None
access_key     ****************ABCD shared-credentials-file
secret_key     ****************WXYZ shared-credentials-file
    region                ap-south-1            config-file
```

This command helps identify which configuration source is supplying the current credentials and Region.

### Configure a Default Region

SNS resources are regional. A topic created in one Region is not automatically available in another Region.

Set the default Region:

```bash
aws configure set region ap-south-1
```

Alternatively, provide the Region for individual commands:

```bash
aws sns list-topics \
    --region ap-south-1
```

For production automation, explicitly configure the intended Region instead of relying on an interactive user's default configuration.

## Named Profiles

Named profiles allow developers and automation tools to work with multiple AWS accounts or environments.

### Create a Profile

```bash
aws configure --profile development
```

```bash
aws configure --profile production
```

Example configuration:

```ini
[profile development]
region = ap-south-1
output = json

[profile production]
region = ap-south-1
output = json
```

Credentials are configured separately in the credentials file.

### Use a Named Profile

```bash
aws sns list-topics \
    --profile development \
    --region ap-south-1
```

### Set the Profile Through an Environment Variable

Linux and macOS:

```bash
export AWS_PROFILE=development
```

Windows PowerShell:

```powershell
$env:AWS_PROFILE="development"
```

Remove the variable when switching back to the default profile:

```bash
unset AWS_PROFILE
```

PowerShell:

```powershell
Remove-Item Env:AWS_PROFILE
```

### Verify the Active Identity

```bash
aws sts get-caller-identity \
    --profile development
```

Example output:

```json
{
    "UserId": "AIDEXAMPLEUSER",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/development-user"
}
```

Run this command before performing administrative operations in environments where multiple AWS accounts are configured.

## Authentication and Credential Resolution

AWS CLI and Boto3 support multiple credential providers.

Common credential sources include:

- Environment variables.
- Shared credentials files.
- AWS IAM Identity Center.
- AssumeRole configurations.
- Web identity credentials.
- Container credentials.
- EC2 instance profile credentials.

### Environment-Based Credentials

For temporary local testing:

```bash
export AWS_ACCESS_KEY_ID="<ACCESS_KEY>"
export AWS_SECRET_ACCESS_KEY="<SECRET_KEY>"
export AWS_SESSION_TOKEN="<SESSION_TOKEN>"
```

PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID="<ACCESS_KEY>"
$env:AWS_SECRET_ACCESS_KEY="<SECRET_KEY>"
$env:AWS_SESSION_TOKEN="<SESSION_TOKEN>"
```

Temporary credentials require the session token.

Avoid placing credentials directly in shell scripts, source files, container images, or CI/CD configuration files.

### IAM Identity Center

For organizations using AWS IAM Identity Center, configure an SSO profile.

```bash
aws configure sso
```

Authenticate:

```bash
aws sso login --profile development
```

Verify the identity:

```bash
aws sts get-caller-identity \
    --profile development
```

IAM Identity Center is preferable to distributing long-lived IAM user credentials across developer machines.

### AssumeRole

A workload may need to access SNS resources in another AWS account.

Configure a role-based profile:

```ini
[profile sns-production]
role_arn = arn:aws:iam::123456789012:role/SNSAdministrationRole
source_profile = development
region = ap-south-1
```

Use the profile:

```bash
aws sns list-topics \
    --profile sns-production
```

The source identity must be allowed to assume the target role, and the target role's trust policy must allow the source principal.

### Production Credential Strategy

| Environment | Recommended authentication |
|---|---|
| Local development | IAM Identity Center |
| EC2 | Instance profile |
| ECS | Task role |
| EKS | EKS Pod Identity or IRSA |
| Lambda | Execution role |
| GitHub Actions | OIDC federation with an IAM role |
| Cross-account automation | AssumeRole |

Avoid hardcoded credentials and long-lived access keys wherever temporary role-based credentials are available.

## SNS Service and Resource Model

Before using SNS commands, understand the resources managed by the service.

| Resource | Description |
|---|---|
| Topic | Logical publish-subscribe resource |
| Subscription | Connection between a topic and an endpoint |
| Message | Payload published to a topic |
| Message attribute | Optional metadata associated with a message |
| Topic policy | Resource-based policy controlling topic access |
| Subscription filter policy | Rules controlling which messages a subscription receives |
| Dead-letter queue | SQS queue used to capture certain failed deliveries |

### Standard and FIFO Topics

SNS supports Standard and FIFO topics.

| Feature | Standard topic | FIFO topic |
|---|---|---|
| Delivery model | At-least-once | FIFO-specific deduplication and ordering guarantees |
| Ordering | Best effort | Per message group |
| Message groups | Not supported | Required |
| Deduplication | No built-in application-level deduplication | Deduplication within a five-minute interval |
| Typical use case | Notifications and event fan-out | Ordered event distribution |

FIFO topic creation requires a `.fifo` suffix.

Example:

```text
payment-events.fifo
```

FIFO topic subscriptions have endpoint and protocol constraints. Verify supported subscription types before choosing FIFO for an architecture.

## Verify SNS Access

Before managing SNS resources, verify that the configured identity can access the service.

### Verify AWS Identity

```bash
aws sts get-caller-identity \
    --region ap-south-1
```

### List SNS Topics

```bash
aws sns list-topics \
    --region ap-south-1
```

Example:

```json
{
    "Topics": [
        {
            "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

### Describe a Topic

SNS does not provide a general-purpose topic description operation equivalent to describing a Kinesis stream. Use the appropriate SNS APIs to inspect topic attributes and subscriptions.

Retrieve topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

List topic subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

## AWS CLI Output and Query Configuration

AWS CLI supports multiple output formats.

| Format | Description |
|---|---|
| `json` | Structured output suitable for automation |
| `table` | Human-readable tabular output |
| `text` | Tab-delimited output |
| `yaml` | YAML-formatted output |

Example:

```bash
aws sns list-topics \
    --region ap-south-1 \
    --output json
```

### Filter Topic ARNs

Use JMESPath queries to extract specific values.

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query 'Topics[].TopicArn' \
    --output text
```

### Extract a Topic Name

```bash
aws sns list-topics \
    --region ap-south-1 \
    --query 'Topics[].TopicArn' \
    --output text
```

Topic names can be extracted from ARNs in shell scripts, but avoid relying on fragile string parsing when the full ARN is already available.

### Disable the CLI Pager

For automation scripts:

```bash
aws sns list-topics \
    --region ap-south-1 \
    --no-cli-pager
```

The pager can interfere with scripts and CI/CD execution if interactive output is enabled.

## Boto3 Installation

Boto3 is the AWS SDK for Python.

It allows Python applications to interact with SNS programmatically without invoking AWS CLI subprocesses.

Install Boto3:

```bash
python -m pip install boto3
```

For reproducible deployments, pin and manage dependencies through the application's dependency-management workflow.

Example `requirements.txt`:

```text
boto3>=1.35,<2.0
```

Use a tested version range and update dependencies through controlled release processes.

Verify installation:

```bash
python -c "import boto3; print(boto3.__version__)"
```

## Boto3 Session and Client Configuration

A Boto3 session represents a configuration context containing credentials, Region, and other SDK settings.

A client exposes operations for a specific AWS service.

### Create a Session

```python
import boto3

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)
```

### Create an SNS Client

```python
sns = session.client("sns")
```

The client exposes SNS API operations such as:

- `create_topic`
- `delete_topic`
- `publish`
- `subscribe`
- `unsubscribe`
- `list_topics`
- `get_topic_attributes`
- `set_topic_attributes`
- `list_subscriptions_by_topic`

### Configure Retries and Timeouts

Production applications should configure connection timeouts, read timeouts, and retry behavior.

```python
import boto3

from botocore.config import Config


config = Config(
    connect_timeout=3,
    read_timeout=10,
    retries={
        "mode": "standard",
        "total_max_attempts": 4,
    },
    max_pool_connections=50,
)

session = boto3.Session(
    region_name="ap-south-1",
)

sns = session.client(
    "sns",
    config=config,
)
```

Important configuration options:

| Option | Purpose |
|---|---|
| `connect_timeout` | Maximum time allowed to establish a connection |
| `read_timeout` | Maximum time allowed to receive a response |
| `retries.mode` | Retry strategy |
| `total_max_attempts` | Maximum total attempts, including the initial request |
| `max_pool_connections` | Maximum retained connections in the connection pool |

SDK retries improve resilience against transient failures but do not guarantee exactly-once message publication.

If a publish request times out after SNS accepts it, retrying may result in duplicate delivery for Standard topics. Consumers should therefore be designed for idempotent processing.

## Boto3 Credential Resolution

Boto3 uses a credential provider chain to locate AWS credentials.

A typical resolution flow includes:

```mermaid
flowchart TD
    A[Boto3 Session] --> B{Explicit Credentials?}
    B -->|Yes| C[Use Explicit Credentials]
    B -->|No| D{Environment Credentials?}
    D -->|Yes| E[Use Environment Credentials]
    D -->|No| F{Shared Credentials or Config?}
    F -->|Yes| G[Use Profile Credentials]
    F -->|No| H{Role or Web Identity?}
    H -->|Yes| I[Retrieve Temporary Credentials]
    H -->|No| J[Container or Instance Credentials]
```

The exact provider order and behavior depend on the configured credential providers.

For production workloads, prefer role-based credentials supplied by the AWS execution environment.

### Use Default Credentials

```python
import boto3

sns = boto3.client(
    "sns",
    region_name="ap-south-1",
)
```

This allows Boto3 to resolve credentials from the configured provider chain.

### Use a Named Profile

```python
import boto3

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sns = session.client("sns")
```

Do not pass access keys directly to application code unless a specific external credential integration requires it.

## Basic SNS Operations with Boto3

### Create a Standard Topic

```python
import boto3

sns = boto3.client(
    "sns",
    region_name="ap-south-1",
)

response = sns.create_topic(
    Name="payment-events",
)

topic_arn = response["TopicArn"]

print(topic_arn)
```

SNS topic creation is idempotent for an existing topic with the same name and compatible attributes within the same account and Region.

### Create a FIFO Topic

```python
response = sns.create_topic(
    Name="payment-events.fifo",
    Attributes={
        "FifoTopic": "true",
        "ContentBasedDeduplication": "true",
    },
)

fifo_topic_arn = response["TopicArn"]
```

FIFO topics require a `.fifo` suffix.

Content-based deduplication uses a hash of the message body. Message attributes are not included in that hash. Explicit deduplication IDs can be supplied when publishing if content-based deduplication is not used.

### Publish a Message

```python
response = sns.publish(
    TopicArn=topic_arn,
    Subject="Payment Processed",
    Message=(
        '{"event_id":"evt-1001",'
        '"event_type":"payment.processed",'
        '"payment_id":"pay-1001"}'
    ),
)

message_id = response["MessageId"]

print(message_id)
```

SNS accepts the publish request and returns a message identifier. This does not mean every subscriber has successfully processed the message.

### Publish with Message Attributes

```python
response = sns.publish(
    TopicArn=topic_arn,
    Message='{"payment_id":"pay-1001"}',
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "payment.processed",
        },
        "environment": {
            "DataType": "String",
            "StringValue": "production",
        },
    },
)
```

Message attributes support subscription filtering and downstream message handling.

### List Topics

```python
response = sns.list_topics()

for topic in response.get("Topics", []):
    print(topic["TopicArn"])
```

For large topic inventories, use pagination.

```python
def list_all_topics(sns_client) -> list[str]:
    topic_arns = []

    paginator = sns_client.get_paginator("list_topics")

    for page in paginator.paginate():
        topic_arns.extend(
            topic["TopicArn"]
            for topic in page.get("Topics", [])
        )

    return topic_arns
```

### List Subscriptions

```python
paginator = sns.get_paginator("list_subscriptions")

for page in paginator.paginate():
    for subscription in page.get("Subscriptions", []):
        print(
            subscription["TopicArn"],
            subscription["Protocol"],
            subscription["Endpoint"],
        )
```

Use paginators for inventory and audit operations instead of assuming that a single API response contains every resource.

## SNS in Python Backend Applications

SNS is commonly used to publish domain events from backend applications.

A typical architecture:

```mermaid
flowchart TD
    A[FastAPI or Django API] --> B[PostgreSQL]
    B --> C[Outbox Publisher]
    C --> D[SNS Topic]
    D --> E[SQS Queue]
    D --> F[Lambda Consumer]
    D --> G[HTTP Subscriber]
    E --> H[Background Worker]
```

A transactional outbox is useful when a database transaction and message publication must remain consistent.

The application writes its business data and an outbox record in the same database transaction. A separate publisher reads pending outbox records and publishes them to SNS.

This avoids losing an event when the database transaction commits but the application crashes before publishing.

The publisher must still handle duplicate publication, because a crash can occur after SNS accepts a message but before the outbox record is marked as published.

### Reusable SNS Publisher

```python
import json

import boto3
from botocore.config import Config


class SNSPublisher:
    def __init__(
        self,
        topic_arn: str,
        region_name: str = "ap-south-1",
    ) -> None:
        self.topic_arn = topic_arn

        config = Config(
            connect_timeout=3,
            read_timeout=10,
            retries={
                "mode": "standard",
                "total_max_attempts": 4,
            },
        )

        self.client = boto3.client(
            "sns",
            region_name=region_name,
            config=config,
        )

    def publish_event(self, event: dict) -> str:
        response = self.client.publish(
            TopicArn=self.topic_arn,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": event["event_type"],
                }
            },
        )

        return response["MessageId"]
```

Example:

```python
publisher = SNSPublisher(
    topic_arn=(
        "arn:aws:sns:ap-south-1:"
        "123456789012:payment-events"
    )
)

message_id = publisher.publish_event(
    {
        "event_id": "evt-1001",
        "event_type": "payment.processed",
        "payment_id": "pay-1001",
    }
)
```

In production, validate event schemas, enforce message-size limits, and ensure consumers use stable event identifiers for idempotency.

## Docker Configuration

Applications running inside Docker containers should receive AWS credentials through their execution environment.

Do not copy `.aws/credentials` into the image.

A local development Compose configuration can mount the developer's AWS configuration directory:

```yaml
services:
  backend:
    build: .
    environment:
      AWS_PROFILE: development
      AWS_REGION: ap-south-1
    volumes:
      - ${HOME}/.aws:/root/.aws:ro
```

The mount path must match the container user's home directory.

For production:

- Use ECS task roles for ECS workloads.
- Use EKS Pod Identity or IRSA for Kubernetes workloads.
- Use Lambda execution roles for Lambda functions.
- Avoid mounting developer credential files into production containers.

## CI/CD Configuration

CI/CD pipelines need authenticated access to AWS when deploying or managing SNS resources.

Prefer OpenID Connect (OIDC) federation with an IAM role instead of storing long-lived AWS access keys as repository secrets.

A GitHub Actions workflow can authenticate using an AWS role:

```yaml
name: Deploy SNS Resources

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubSNSDeploymentRole
          aws-region: ap-south-1

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: List SNS Topics
        run: aws sns list-topics --no-cli-pager
```

Restrict the IAM role trust policy to the intended repository, branch, or deployment environment.

Pin third-party GitHub Actions to reviewed versions or immutable commit SHAs according to organizational supply-chain policy.

## IAM Permissions for SNS Administration

SNS operations require IAM permissions appropriate to the action and resource.

Common permissions include:

| Operation | IAM action |
|---|---|
| Create topic | `sns:CreateTopic` |
| Delete topic | `sns:DeleteTopic` |
| List topics | `sns:ListTopics` |
| Publish messages | `sns:Publish` |
| Subscribe endpoint | `sns:Subscribe` |
| Unsubscribe endpoint | `sns:Unsubscribe` |
| List subscriptions | `sns:ListSubscriptions` |
| List topic subscriptions | `sns:ListSubscriptionsByTopic` |
| Read topic attributes | `sns:GetTopicAttributes` |
| Modify topic attributes | `sns:SetTopicAttributes` |
| Add topic tags | `sns:TagResource` |
| Remove topic tags | `sns:UntagResource` |
| List topic tags | `sns:ListTagsForResource` |

Example policy for publishing to a specific topic:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublishPaymentEvents",
            "Effect": "Allow",
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

Keep publisher permissions separate from administrative permissions.

For cross-account publishing, the publisher's identity policy and the topic's resource policy must both allow the operation.

For encrypted topics using a customer-managed KMS key, configure the required KMS key permissions and key policy as well.

## Operational Best Practices

- Use AWS CLI v2 for administrative operations and Boto3 for Python automation.
- Prefer IAM roles and temporary credentials over long-lived access keys.
- Explicitly configure the AWS Region for deployment and automation workflows.
- Verify the active AWS identity before modifying production resources.
- Use separate AWS profiles and accounts for development, staging, and production.
- Configure SDK timeouts and bounded retries.
- Use paginators for resource inventory operations.
- Design consumers for duplicate delivery and idempotent processing.
- Use transactional outbox patterns when database consistency and event publication must be coordinated.
- Separate Standard and FIFO topic use cases according to ordering and deduplication requirements.
- Store topic ARNs and configuration in environment-specific deployment settings.
- Manage topics, policies, subscriptions, and tags through infrastructure as code.
- Monitor delivery failures and configure appropriate retry and dead-letter handling for supported subscription protocols.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| `Unable to locate credentials` | No valid credential provider configured | Configure a profile, SSO, or execution role |
| `AccessDenied` | Missing IAM permission or restrictive topic policy | Inspect identity and resource policies |
| Wrong topic returned | Incorrect AWS account or Region | Verify with `sts get-caller-identity` and explicit Region |
| Boto3 uses unexpected credentials | Credential provider precedence | Inspect environment variables and active profile |
| Publish request times out | Network issue or service response delay | Use bounded retries and consumer idempotency |
| Duplicate messages received | Standard SNS delivery semantics or publisher retry | Deduplicate using stable event identifiers |
| FIFO publish fails | Missing message group or deduplication configuration | Supply the required FIFO parameters |
| Subscription does not receive messages | Endpoint confirmation or filtering issue | Inspect subscription status and filter policy |
| SNS cannot publish to SQS | Queue resource policy denies the topic | Allow `sqs:SendMessage` from the exact topic ARN |
| Encrypted topic publish fails | KMS key policy or permissions issue | Verify KMS authorization and key state |

### Configuration Troubleshooting Workflow

```mermaid
flowchart TD
    A[Start SNS Operation] --> B[Verify AWS CLI or Boto3]
    B --> C[Verify Caller Identity]
    C --> D[Verify Region and Topic ARN]
    D --> E[Check IAM Identity Policy]
    E --> F[Check SNS Topic Policy]
    F --> G[Check KMS Permissions if Encrypted]
    G --> H[Verify Subscription Configuration]
    H --> I[Test Publish and Delivery]
```

When troubleshooting, distinguish between successful message publication and successful subscriber delivery. SNS accepting a message does not guarantee that every subscriber has processed it.

## Key Takeaways

- AWS CLI and Boto3 provide complementary interfaces for managing SNS resources and integrating publish-subscribe messaging into backend applications.
- Configure credentials through IAM Identity Center, role assumption, or workload identity rather than hardcoding access keys.
- SNS Standard and FIFO topics have different ordering and deduplication semantics that must influence application design.
- Production publishers should use bounded retries, stable event identifiers, and transactional outbox patterns where database consistency matters.
- Secure SNS integrations through least-privilege IAM policies, topic resource policies, appropriate KMS permissions, and infrastructure-as-code management.