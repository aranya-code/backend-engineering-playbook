# README

## Overview

This directory contains command-line documentation for managing Amazon Simple Notification Service (SNS) using the AWS CLI.

It focuses on practical SNS administration and operational workflows, including topic management, subscriptions, message publishing, filtering, encryption, access control, and CloudWatch monitoring.

The documentation is intended for backend engineers managing event-driven architectures built with AWS services such as SNS, SQS, Lambda, and API-based microservices.

AWS CLI commands are useful for:

- Provisioning and inspecting SNS resources.
- Publishing and troubleshooting application events.
- Managing subscriptions and delivery configuration.
- Applying message filtering policies.
- Enforcing encryption and access controls.
- Monitoring message delivery and operational health.
- Automating SNS configuration through scripts and CI/CD pipelines.


## Documentation Structure

The directory is organized around SNS command-line operations and operational concerns.

| File | Topic | Description |
|---|---|---|
| [01- AWS CLI and Boto3 Configuration.md](./01-%20AWS%20CLI%20and%20Boto3%20Configuration.md) | CLI and Boto3 Setup | Configure AWS CLI profiles, credentials, regions, Boto3 sessions, clients, and SDK operational settings for SNS. |
| [02- Topic Management Commands.md](./02-%20Topic%20Management%20Commands.md) | Topic Management | Create, list, describe, update, and delete SNS topics using CLI and Boto3. |
| [03- Topic Attributes and Policy Commands.md](./03-%20Topic%20Attributes%20and%20Policy%20Commands.md) | Topic Attributes and Policies | Manage topic configuration attributes and resource-based access policies. |
| [04- Message Publishing Commands.md](./04-%20Message%20Publishing%20Commands.md) | Message Publishing | Publish messages to topics using CLI and Boto3, with attributes and structured payloads. |
| [05- Subscription Management Commands.md](./05-%20Subscription%20Management%20Commands.md) | Subscription Management | Create, list, inspect, update, and delete SNS subscriptions across supported protocols. |
| [06- FIFO Topic Commands.md](./06-%20FIFO%20Topic%20Commands.md) | FIFO Topics | Create and manage FIFO topics, message groups, ordering, and deduplication via CLI. |
| [07- Message Filtering Commands.md](./07-%20Message%20Filtering%20Commands.md) | Message Filtering | Subscription filter policies, message attribute filtering, body filtering, filter operators, and policy management. |
| [08- Encryption and Security Commands.md](./08-%20Encryption%20and%20Security%20Commands.md) | Encryption and Security | Server-side encryption, KMS keys, IAM permissions, topic policies, HTTPS subscriptions, VPC endpoints, and CloudTrail auditing. |
| [09- CloudWatch Monitoring Commands.md](./09-%20CloudWatch%20Monitoring%20Commands.md) | CloudWatch Monitoring | SNS CloudWatch metrics, alarms, dashboards, delivery feedback, DLQ monitoring, and downstream observability. |


## Amazon SNS CLI Overview

Amazon SNS is a managed publish-subscribe messaging service. Producers publish messages to topics, and SNS distributes those messages to subscribed endpoints.

A topic can have multiple subscriptions using different protocols.

```mermaid
flowchart TD
    P[Backend Producer] --> T[SNS Topic]
    T --> S1[SQS Subscription]
    T --> S2[Lambda Subscription]
    T --> S3[HTTPS Subscription]
    T --> S4[Email Subscription]

    S1 --> Q[Queue Consumer]
    S2 --> L[Lambda Function]
    S3 --> API[External Backend API]
```

### Core SNS Components

| Component | Responsibility |
|---|---|
| Topic | Logical messaging channel that receives published messages |
| Publisher | Application or AWS service that sends messages to a topic |
| Subscription | Defines an endpoint that receives topic notifications |
| Endpoint | Destination such as SQS, Lambda, HTTPS, email, or SMS |
| Message attributes | Metadata used for filtering and routing |
| Filter policy | Determines which messages a subscription receives |
| Dead-letter queue | Stores notifications that cannot be delivered to a subscription endpoint |
| KMS key | Provides encryption for SNS message data at rest |
| CloudWatch | Provides metrics, dashboards, and alarms for monitoring SNS |

## Prerequisites

### Install and Configure AWS CLI

Install AWS CLI v2 and verify the installation:

```bash
aws --version
```

Configure credentials:

```bash
aws configure
```

The interactive configuration requests:

- AWS access key ID.
- AWS secret access key.
- Default Region.
- Default output format.

For production workloads, prefer IAM roles, workload identity, or AWS IAM Identity Center instead of long-lived access keys.

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

Example output:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/backend-developer"
}
```

### Configure Reusable Variables

Define common values to avoid repeatedly typing resource identifiers.

```bash
export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="123456789012"
export TOPIC_NAME="backend-events"

export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${AWS_ACCOUNT_ID}:${TOPIC_NAME}"
```

For scripts, validate required variables before executing commands.

```bash
: "${AWS_REGION:?AWS_REGION is required}"
: "${TOPIC_ARN:?TOPIC_ARN is required}"
```

Do not commit credentials or environment-specific secrets to source control.


## Core AWS SNS CLI Command Reference

The following commands provide a quick reference for common SNS operations.

### Topic Management

| Operation | AWS CLI command |
|---|---|
| Create topic | `aws sns create-topic` |
| List topics | `aws sns list-topics` |
| Inspect topic | `aws sns get-topic-attributes` |
| Update topic | `aws sns set-topic-attributes` |
| Delete topic | `aws sns delete-topic` |

Example:

```bash
aws sns create-topic \
    --name backend-events \
    --region "$AWS_REGION"
```

List topics:

```bash
aws sns list-topics \
    --region "$AWS_REGION"
```

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

### Subscription Management

| Operation | AWS CLI command |
|---|---|
| Subscribe endpoint | `aws sns subscribe` |
| List subscriptions | `aws sns list-subscriptions` |
| List topic subscriptions | `aws sns list-subscriptions-by-topic` |
| Inspect subscription | `aws sns get-subscription-attributes` |
| Update subscription | `aws sns set-subscription-attributes` |
| Unsubscribe endpoint | `aws sns unsubscribe` |

Example SQS subscription:

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "arn:aws:sqs:${AWS_REGION}:${AWS_ACCOUNT_ID}:orders-queue" \
    --region "$AWS_REGION"
```

List subscriptions for a topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

### Message Publishing

| Operation | AWS CLI command |
|---|---|
| Publish message | `aws sns publish` |

Example:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"evt-1001","event_type":"order.created","order_id":"ORD-1001"}' \
    --region "$AWS_REGION"
```

Publish with message attributes:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"order_id":"ORD-1001"}' \
    --message-attributes '{
      "event_type": {
        "DataType": "String",
        "StringValue": "order.created"
      },
      "environment": {
        "DataType": "String",
        "StringValue": "production"
      }
    }' \
    --region "$AWS_REGION"
```

### Message Filtering

SNS filtering is configured independently for each subscription.

| Operation | Attribute |
|---|---|
| Configure filter policy | `FilterPolicy` |
| Configure filter scope | `FilterPolicyScope` |
| Inspect filter configuration | `get-subscription-attributes` |
| Remove filtering restrictions | Set `FilterPolicy` to `{}` |

Example:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value file://message-filter.json \
    --region "$AWS_REGION"
```

Refer to [07- Message Filtering Commands](./07-%20Message%20Filtering%20Commands.md) for complete filtering workflows.

### Encryption and Security

Important security-related operations include:

- Configuring SNS server-side encryption.
- Creating and managing customer-managed KMS keys.
- Configuring KMS key policies.
- Applying IAM identity policies.
- Managing SNS topic resource policies.
- Restricting cross-account access.
- Enforcing secure transport.
- Auditing SNS and KMS API operations.

Example: inspect encryption configuration.

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region "$AWS_REGION"
```

Refer to [08- Encryption and Security Commands](./08-%20Encryption%20and%20Security%20Commands.md) for detailed security commands.

### CloudWatch Monitoring

Important monitoring operations include:

- Listing SNS metrics.
- Retrieving metric statistics.
- Querying multiple metrics.
- Creating and inspecting CloudWatch alarms.
- Managing dashboards.
- Monitoring delivery failures.
- Monitoring subscription DLQs.

Example: retrieve publication metrics.

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --start-time "2026-11-23T00:00:00Z" \
    --end-time "2026-11-23T01:00:00Z" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

Refer to [09- CloudWatch Monitoring Commands](./09-%20CloudWatch%20Monitoring%20Commands.md) for monitoring and alerting workflows.

## Production SNS Architecture

A typical backend architecture uses SNS for event distribution and SQS for reliable asynchronous processing.

```mermaid
flowchart TD
    API[FastAPI / Django API] --> DB[(PostgreSQL)]
    DB --> O[Transactional Outbox]
    O --> PUB[Python Event Publisher]
    PUB --> SNS[SNS Topic]

    SNS --> Q1[SQS Orders Queue]
    SNS --> Q2[SQS Analytics Queue]
    SNS --> L[Lambda Subscriber]

    Q1 --> W1[Order Worker]
    Q2 --> W2[Analytics Worker]

    W1 --> DB1[(Order Database)]
    W2 --> DB2[(Analytics Storage)]

    Q1 -. Failed Processing .-> D1[Orders DLQ]
    Q2 -. Failed Processing .-> D2[Analytics DLQ]
```

### Recommended Responsibilities

| Component | Responsibility |
|---|---|
| Django / FastAPI API | Accepts business requests |
| PostgreSQL | Stores transactional business data |
| Transactional outbox | Records events atomically with business changes |
| Python publisher | Publishes pending events to SNS |
| SNS topic | Distributes events to subscribers |
| SQS | Buffers messages for asynchronous consumers |
| Worker | Processes messages with retries and idempotency |
| DLQ | Retains messages that cannot be processed successfully |
| CloudWatch | Monitors delivery, backlog, and processing health |

SNS is a fan-out mechanism, not a replacement for durable application-level event storage. Use a transactional outbox when database changes and event publication must remain consistent.

## Operational Workflow

A typical SNS administration workflow follows this sequence:

```mermaid
flowchart TD
    A[Verify AWS Identity] --> B[Create or Inspect Topic]
    B --> C[Configure Topic Security]
    C --> D[Create Subscriptions]
    D --> E[Configure Filtering]
    E --> F[Test Message Publishing]
    F --> G[Verify Subscriber Delivery]
    G --> H[Configure Monitoring and Alarms]
    H --> I[Audit Production Configuration]
```

### Recommended Execution Sequence

1. Verify the AWS account, IAM identity, and Region.
2. Create or inspect the SNS topic.
3. Configure topic access policies and encryption.
4. Create the required subscriptions.
5. Configure subscription filtering and DLQ behavior.
6. Publish representative test messages.
7. Verify that each subscriber receives the expected events.
8. Configure CloudWatch dashboards and alarms.
9. Review CloudTrail events and access permissions.
10. Store the final configuration in infrastructure-as-code.

## Reliability and Production Considerations

SNS provides managed message distribution, but applications remain responsible for reliable event processing.

### Message Delivery

- Design consumers to tolerate duplicate notifications.
- Use stable event IDs and durable idempotency records.
- Configure retry and DLQ behavior appropriate to each subscription.
- Monitor downstream queue depth and processing latency.
- Avoid assuming that a successful publish means business processing completed.

### Security

- Apply least-privilege IAM permissions.
- Restrict topic resource policies to trusted principals.
- Enable server-side encryption for sensitive workloads.
- Use customer-managed KMS keys when explicit key control is required.
- Validate HTTPS notification signatures in external consumers.
- Avoid publishing credentials or unnecessary sensitive information.

### Scalability

- Use SQS subscriptions to buffer work during traffic spikes.
- Scale consumers independently of publishers.
- Use filter policies to avoid unnecessary downstream processing.
- Monitor message throughput and consumer capacity.
- Keep message payloads within service limits.

### High Availability and Disaster Recovery

- Understand that SNS topics are regional resources.
- Design cross-Region publishing and consumption explicitly when required.
- Use infrastructure-as-code to reproduce topic and subscription configuration.
- Document recovery procedures for KMS keys and subscription endpoints.
- Test failover and event replay procedures.

### Monitoring

- Monitor published and delivered message counts.
- Alert on delivery failures.
- Monitor filtered notification patterns.
- Track SQS queue depth and oldest message age.
- Monitor Lambda errors and throttles.
- Alert on DLQ accumulation.
- Correlate service metrics with application-level event processing metrics.

## Common CLI Mistakes

| Mistake | Impact | Prevention |
|---|---|---|
| Using a topic ARN where a subscription ARN is required | Subscription operations fail | Retrieve the correct ARN from subscription listing commands |
| Running commands in the wrong Region | Resources appear missing | Specify `--region` consistently |
| Replacing a topic policy without preserving existing statements | Breaks integrations or administrative access | Retrieve and review the complete policy before updating |
| Publishing attributes with inconsistent names or types | Filter policies do not match | Standardize producer event contracts |
| Assuming SNS delivery means consumer processing succeeded | Downstream failures remain undetected | Monitor SQS, Lambda, and application metrics |
| Granting broad IAM permissions | Expands the security boundary unnecessarily | Use resource-scoped least-privilege policies |
| Ignoring DLQ growth | Failed notifications accumulate without recovery | Configure DLQ alarms and operational runbooks |
| Storing credentials in shell scripts | Credentials may leak through source control or logs | Use IAM roles and secure credential providers |

## Best Practices

- Use environment variables for reusable resource identifiers.
- Specify the AWS Region explicitly in automation.
- Prefer IAM roles and temporary credentials.
- Manage production topics and subscriptions through Terraform or another infrastructure-as-code tool.
- Keep topic and KMS policies under version control.
- Validate JSON policy files before applying them.
- Use separate topics or clearly defined event contracts for distinct domains.
- Use message attributes for routing metadata when appropriate.
- Use subscription filter policies to reduce unnecessary deliveries.
- Use SQS for buffering and independent consumer scaling.
- Implement idempotent consumers.
- Monitor delivery failures, backlog, and DLQs.
- Review access policies and encryption configuration regularly.

## Key Takeaways

- AWS SNS CLI provides operational control over topics, subscriptions, publishing, filtering, security, and monitoring.
- SNS supports event fan-out across SQS, Lambda, HTTPS, and other subscription protocols.
- Production SNS architectures should combine least-privilege access, encryption, filtering, retries, and dead-letter queues.
- CloudWatch and CloudTrail provide operational visibility and auditability, but application-level monitoring is still required.
- Use infrastructure-as-code and repeatable CLI workflows to keep SNS configuration consistent across environments.