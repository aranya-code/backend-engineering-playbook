# 09- Monitoring and Infrastructure as Code

## Overview

Amazon Simple Queue Service (SQS) is a distributed message queuing service. Production reliability depends not only on queue configuration but also on continuous monitoring, controlled infrastructure changes, and operational recovery procedures.

Monitoring provides visibility into message flow, consumer capacity, processing failures, queue accumulation, and delivery latency. Infrastructure as Code (IaC) makes queue configuration reproducible, reviewable, and consistent across environments.

A production SQS implementation should treat the queue, dead-letter queue (DLQ), access policies, encryption, alarms, dashboards, and consumer configuration as one operational system.

This document covers:

- SQS metrics and CloudWatch monitoring.
- Queue health indicators and alarm design.
- Consumer-level observability.
- Logging, tracing, and operational diagnostics.
- Infrastructure provisioning with Terraform.
- Infrastructure deployment with AWS CDK.
- Configuration management across environments.
- Reliability, security, cost, and disaster recovery considerations.

## SQS Monitoring Architecture

Monitoring should cover both the AWS-managed queue and the application consuming messages.

SQS metrics describe queue-level behavior, but they do not provide complete visibility into business processing. For example, a message can be successfully received and deleted even if the application performed an incorrect business operation.

A complete monitoring architecture combines:

- CloudWatch metrics for queue behavior.
- CloudWatch alarms for operational thresholds.
- Application metrics for processing outcomes.
- Structured logs for debugging.
- Distributed tracing for cross-service visibility.
- DLQ monitoring for failed-message detection.

```mermaid
flowchart TD
    P[Producer Service] --> Q[SQS Queue]
    Q --> C[Consumer Service]
    Q --> DLQ[Dead Letter Queue]

    C --> DB[(Application Database)]
    C --> M[Application Metrics]
    C --> L[Structured Logs]
    C --> T[Distributed Tracing]

    Q --> CW[CloudWatch Metrics]
    DLQ --> CW
    CW --> A[CloudWatch Alarms]
    M --> A

    A --> N[SNS Notification Topic]
    N --> O[Operations / On-call Team]

    L --> LOG[Centralized Log Platform]
    T --> TRACE[Tracing Platform]
```

## CloudWatch Metrics for SQS

Amazon SQS publishes queue metrics to Amazon CloudWatch. These metrics help identify message accumulation, consumer bottlenecks, unusual traffic patterns, and processing failures.

Most SQS queue metrics are approximate because SQS is a distributed service. They should be interpreted as operational indicators rather than exact transactional counters.

### Important Queue Metrics

| Metric | Description | Operational Significance |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Approximate number of messages available for retrieval | Identifies queue backlog |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently in flight | Indicates active consumer processing |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of messages delayed and not yet available | Helps diagnose intentional or configured delays |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Identifies processing latency and backlog risk |
| `NumberOfMessagesSent` | Number of messages added to the queue | Measures incoming traffic |
| `NumberOfMessagesReceived` | Number of messages returned by receive operations | Indicates consumer polling activity |
| `NumberOfMessagesDeleted` | Number of messages deleted after processing | Indicates successful acknowledgement activity |
| `NumberOfEmptyReceives` | Number of receive requests that returned no messages | Helps evaluate polling efficiency |

### Understanding Queue Depth

`ApproximateNumberOfMessagesVisible` represents messages currently available for consumers.

A continuously increasing queue depth usually indicates that incoming traffic exceeds processing capacity or that consumers are failing.

For example:

```text
Incoming messages:       1,000 messages/second
Processing capacity:       700 messages/second
Net backlog growth:        300 messages/second
```

The queue absorbs the temporary difference, but sustained imbalance causes backlog growth.

Monitor queue depth together with message age. A large backlog may be acceptable during a short traffic spike if it drains quickly. An increasing age of the oldest message indicates that messages are waiting longer for processing.

### Understanding In-Flight Messages

`ApproximateNumberOfMessagesNotVisible` represents messages received by consumers that have not yet been deleted or become visible again.

A high value can indicate:

- High consumer concurrency.
- Long-running message processing.
- Consumers not deleting successfully processed messages.
- Visibility timeouts that are too long.
- Stuck or unhealthy workers.

A high in-flight count is not automatically a failure. Compare it with consumer concurrency, processing duration, and queue depth.

### Understanding Message Age

`ApproximateAgeOfOldestMessage` is one of the most useful indicators of queue health.

It measures how long the oldest available message has been waiting.

Increasing message age can indicate:

- Insufficient consumer capacity.
- Consumer deployment failures.
- Downstream database or API latency.
- Poison messages repeatedly failing.
- Excessive retry activity.
- A sudden increase in producer traffic.

For Standard queues, repeatedly received messages can affect which message SQS reports as the oldest. Therefore, message age should be interpreted alongside DLQ activity and application-level failure metrics.

## Monitoring Queue Health

A queue should be monitored using multiple signals rather than a single metric.

### Queue Backlog

Monitor:

- Visible messages.
- Age of the oldest message.
- Incoming message rate.
- Deleted message rate.
- Consumer processing throughput.

A growing backlog with stable incoming traffic generally indicates insufficient processing capacity or a consumer-side problem.

### Consumer Saturation

Monitor:

- In-flight message count.
- Active worker count.
- Worker utilization.
- Processing duration.
- Database connection pool utilization.
- Downstream API latency.
- Visibility timeout extensions.

A consumer may be receiving messages successfully but processing them too slowly because a downstream dependency is saturated.

### DLQ Activity

A non-empty DLQ should trigger investigation.

Monitor:

- Visible messages in the DLQ.
- Age of the oldest DLQ message.
- Messages sent to the DLQ.
- Redrive activity.
- Application failure categories.

A DLQ alarm should generally be configured to detect any unexpected message accumulation.

Do not automatically delete DLQ messages to clear an alarm. Investigate the failure, correct the underlying issue, and perform controlled recovery.

## CloudWatch Alarm Design

CloudWatch alarms convert operational metrics into actionable notifications.

An alarm should represent a condition that requires investigation or intervention, not merely a metric exceeding an arbitrary threshold.

### Recommended Alarm Categories

| Condition | Metric | Example Trigger | Operational Response |
|---|---|---|---|
| Queue backlog | `ApproximateNumberOfMessagesVisible` | Sustained backlog above capacity threshold | Investigate consumer capacity |
| Processing latency | `ApproximateAgeOfOldestMessage` | Age exceeds business latency objective | Investigate throughput and dependencies |
| DLQ accumulation | DLQ `ApproximateNumberOfMessagesVisible` | Greater than zero | Investigate failed messages |
| In-flight saturation | `ApproximateNumberOfMessagesNotVisible` | Approaches operational capacity | Inspect worker concurrency and acknowledgement behavior |
| Empty polling | `NumberOfEmptyReceives` | Unexpectedly high rate | Review polling configuration and traffic |
| Processing failures | Application metric | Failure rate exceeds threshold | Inspect application logs and dependencies |

Thresholds should be based on workload behavior, service quotas, processing objectives, and historical baselines.

### Creating an Alarm with AWS CLI

Create an alarm for queue backlog:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-backlog \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Average \
  --period 60 \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 10000 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts
```

This configuration triggers when the metric exceeds 10,000 messages for at least three of five one-minute evaluation periods.

The threshold is illustrative. Production thresholds should be derived from queue capacity and business latency requirements.

### Creating a DLQ Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-dlq-not-empty \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts
```

A DLQ alarm should notify the responsible operations or development team.

### Alarm Design Considerations

Avoid alerting on every temporary metric fluctuation.

Use:

- Multiple evaluation periods for transient backlog conditions.
- Immediate or short evaluation windows for critical DLQ accumulation.
- Separate warning and critical thresholds.
- Missing-data behavior appropriate to the workload.
- Notification routing based on service ownership.
- Alarm descriptions containing investigation guidance.

CloudWatch metrics can be delayed or approximate. Do not design alarms that assume every individual message operation is reflected immediately.

## CloudWatch Dashboards

A CloudWatch dashboard provides a consolidated view of queue and consumer health.

A production dashboard should include:

| Dashboard Section | Metrics |
|---|---|
| Queue traffic | Messages sent, received, deleted |
| Queue backlog | Visible messages, oldest message age |
| Consumer activity | In-flight messages, application worker count |
| Reliability | DLQ message count, processing failures |
| Performance | Processing duration, throughput, downstream latency |
| Cost indicators | Request volume, empty receives, workload trends |

For multiple queues, use consistent naming and dashboard organization.

Example dashboard layout:

```text
Orders Processing
├── orders-queue
│   ├── Visible Messages
│   ├── In-Flight Messages
│   ├── Oldest Message Age
│   └── Sent / Received / Deleted
│
├── orders-dlq
│   ├── Visible Messages
│   └── Oldest Message Age
│
└── Consumer Application
    ├── Active Workers
    ├── Processing Duration
    ├── Processing Failures
    └── Database Latency
```

## Application-Level Observability

SQS metrics describe queue operations. They do not reveal whether the application successfully completed its business transaction.

For example:

1. A consumer receives an order-processing message.
2. The application starts processing.
3. The database transaction fails.
4. The consumer does not delete the message.
5. SQS makes the message visible again after the visibility timeout.

SQS can expose the receive activity, but application metrics are required to understand the database failure.

### Recommended Application Metrics

| Metric | Type | Purpose |
|---|---|---|
| `messages_processed_total` | Counter | Successfully processed messages |
| `messages_failed_total` | Counter | Failed processing attempts |
| `messages_duplicate_total` | Counter | Duplicate events detected |
| `message_processing_duration_seconds` | Histogram | Processing latency |
| `message_retry_total` | Counter | Application-level retry attempts |
| `consumer_active_workers` | Gauge | Active consumer workers |
| `consumer_processing_in_progress` | Gauge | Currently processing messages |
| `consumer_external_api_errors_total` | Counter | Downstream API failures |
| `consumer_database_errors_total` | Counter | Database-related failures |

Use bounded metric labels. Avoid labels containing message IDs, customer IDs, order IDs, or other unbounded values.

### Structured Logging

Use structured logs to correlate message processing across services.

Example:

```json
{
  "timestamp": "2026-11-27T10:30:00Z",
  "level": "INFO",
  "service": "order-consumer",
  "event": "message_processed",
  "event_id": "evt-123456",
  "sqs_message_id": "sqs-987654",
  "queue": "orders-queue",
  "correlation_id": "req-456",
  "processing_duration_ms": 145,
  "result": "success"
}
```

Useful fields include:

- Application event ID.
- SQS message ID.
- Queue name.
- Correlation ID.
- Trace ID.
- Consumer instance or task identifier.
- Processing duration.
- Attempt or receive count where available.
- Processing outcome.
- Error category.

Never log credentials, access tokens, complete sensitive payloads, or unnecessary personal information.

### Correlation IDs and Distributed Tracing

A message may pass through several services before reaching its final consumer.

Propagate correlation and tracing context through message attributes or the event envelope.

```text
REST API
   |
   v
Order Service
   |
   | Publish event
   v
SQS Queue
   |
   | Receive event
   v
Payment Consumer
   |
   v
Payment Service
   |
   v
PostgreSQL
```

A correlation ID helps connect logs across services. Distributed tracing provides timing and dependency information across the processing path.

Do not assume SQS automatically preserves or creates your application's tracing context. Instrument the producer and consumer explicitly using a compatible tracing approach.

## Python Consumer Instrumentation

A consumer should record processing outcomes and durations independently of queue-level metrics.

Example using Python's standard logging and timing facilities:

```python
import json
import logging
import time
from typing import Any

import boto3

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

sqs = boto3.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"


def process_event(event: dict[str, Any]) -> None:
    event_id = event["event_id"]

    # Perform an idempotent business operation.
    logger.debug("Processing event_id=%s", event_id)


def consume_once() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageAttributeNames=["All"],
        AttributeNames=["ApproximateReceiveCount"],
    )

    for message in response.get("Messages", []):
        started_at = time.perf_counter()

        try:
            event = json.loads(message["Body"])
            process_event(event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"],
            )

            logger.info(
                "Message processed successfully",
                extra={
                    "sqs_message_id": message["MessageId"],
                    "event_id": event.get("event_id"),
                    "queue": "orders-queue",
                    "processing_duration_seconds": (
                        time.perf_counter() - started_at
                    ),
                },
            )

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={
                    "sqs_message_id": message["MessageId"],
                    "queue": "orders-queue",
                },
            )
            # Do not delete the message.
            # SQS will make it visible again after the visibility timeout.
```

Production implementations should additionally include:

- Durable idempotency.
- Explicit transient and permanent error classification.
- Controlled concurrency.
- Visibility timeout management.
- Application metrics.
- Graceful shutdown handling.
- Configuration through environment variables or a configuration service.
- A clear DLQ and redrive strategy.

The example intentionally leaves failed messages undeleted. Repeated failures should be controlled through the queue redrive policy rather than unlimited application retries.

## Infrastructure as Code for SQS

Infrastructure as Code defines SQS resources declaratively rather than relying on manual console configuration.

A typical SQS deployment includes:

- Main queue.
- Dead-letter queue.
- Redrive policy.
- Queue encryption.
- Queue resource policy.
- CloudWatch alarms.
- Optional dashboards.
- IAM permissions.
- Environment-specific configuration.

IaC provides:

- Reproducible deployments.
- Version-controlled infrastructure.
- Code review for configuration changes.
- Consistent environments.
- Easier disaster recovery.
- Reduced configuration drift.

Terraform and AWS CDK are common choices for managing SQS infrastructure.

## Terraform: Production-Oriented SQS Infrastructure

The following example creates an encrypted Standard queue, a DLQ, a redrive policy, and CloudWatch alarms.

### Define the DLQ

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true

  tags = {
    Environment = var.environment
    Service     = "orders"
    ManagedBy   = "terraform"
  }
}
```

The retention period is 14 days, which is the maximum SQS retention period.

### Define the Main Queue

```hcl
resource "aws_sqs_queue" "orders" {
  name                       = "orders-queue"
  visibility_timeout_seconds = 120
  message_retention_seconds  = 345600
  receive_wait_time_seconds  = 20

  sqs_managed_sse_enabled = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })

  tags = {
    Environment = var.environment
    Service     = "orders"
    ManagedBy   = "terraform"
  }
}
```

Important configuration choices:

| Setting | Purpose | Production Consideration |
|---|---|---|
| `visibility_timeout_seconds` | Controls how long received messages remain invisible | Align with processing duration and retry behavior |
| `message_retention_seconds` | Controls message retention | Choose based on recovery and business requirements |
| `receive_wait_time_seconds` | Enables queue-level long polling | Reduces empty receive requests |
| `redrive_policy` | Configures automatic DLQ movement | Choose `maxReceiveCount` based on failure behavior |
| `sqs_managed_sse_enabled` | Enables SQS-managed server-side encryption | Consider KMS requirements for stricter key control |

The visibility timeout must be compatible with the consumer's maximum processing duration. Long-running workloads may need heartbeat-based visibility extensions.

### Add a Queue Policy

A queue policy can restrict access to a specific publisher, such as an SNS topic.

```hcl
data "aws_iam_policy_document" "orders_queue_policy" {
  statement {
    sid    = "AllowOrdersTopic"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.orders.arn
    ]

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
  policy    = data.aws_iam_policy_document.orders_queue_policy.json
}
```

This policy is appropriate for an SNS-to-SQS integration. It is not a general producer policy for applications publishing directly to SQS.

### Add CloudWatch Alarms

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_queue_backlog" {
  alarm_name          = "orders-queue-backlog"
  alarm_description   = "Orders queue backlog is above the configured threshold."
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Average"
  period              = 60
  evaluation_periods  = 5
  datapoints_to_alarm = 3
  threshold           = 10000
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  alarm_actions = [
    var.alert_topic_arn
  ]

  treat_missing_data = "notBreaching"
}

resource "aws_cloudwatch_metric_alarm" "orders_dlq_messages" {
  alarm_name          = "orders-dlq-not-empty"
  alarm_description   = "Orders DLQ contains messages requiring investigation."
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 1
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    QueueName = aws_sqs_queue.orders_dlq.name
  }

  alarm_actions = [
    var.alert_topic_arn
  ]

  treat_missing_data = "notBreaching"
}
```

The `notBreaching` missing-data setting avoids treating absent metric samples as an alarm condition. Choose missing-data behavior according to the operational meaning of the metric and whether missing telemetry itself should trigger investigation.

### Define Variables

```hcl
variable "environment" {
  description = "Deployment environment."
  type        = string

  validation {
    condition = contains(
      ["dev", "staging", "prod"],
      var.environment
    )

    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "alert_topic_arn" {
  description = "SNS topic ARN used for CloudWatch alarm notifications."
  type        = string
}
```

### Export Queue Attributes

```hcl
output "orders_queue_arn" {
  description = "ARN of the orders queue."
  value       = aws_sqs_queue.orders.arn
}

output "orders_queue_url" {
  description = "URL of the orders queue."
  value       = aws_sqs_queue.orders.id
}

output "orders_dlq_arn" {
  description = "ARN of the orders dead-letter queue."
  value       = aws_sqs_queue.orders_dlq.arn
}
```

### Terraform Deployment Workflow

```bash
terraform init

terraform fmt -recursive

terraform validate

terraform plan -out=tfplan

terraform apply tfplan
```

For production deployments:

- Review the plan before applying.
- Store state remotely with encryption and locking.
- Restrict access to state files.
- Use separate state or clearly isolated workspaces for environments.
- Pin provider versions and review upgrades.
- Run policy and security checks in CI/CD.
- Avoid hardcoding credentials or sensitive values.

## AWS CDK: SQS Infrastructure

AWS CDK allows infrastructure to be defined using familiar programming languages such as Python and TypeScript.

It is useful when infrastructure requires reusable constructs, application-level configuration, or integration with existing backend deployment code.

### Python CDK Example

```python
from aws_cdk import (
    Stack,
    Duration,
    aws_sqs as sqs,
)
from constructs import Construct


class OrdersQueueStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        dlq = sqs.Queue(
            self,
            "OrdersDLQ",
            queue_name="orders-dlq",
            retention_period=Duration.days(14),
            encryption=sqs.QueueEncryption.SQS_MANAGED,
        )

        orders_queue = sqs.Queue(
            self,
            "OrdersQueue",
            queue_name="orders-queue",
            visibility_timeout=Duration.seconds(120),
            retention_period=Duration.days(4),
            receive_message_wait_time=Duration.seconds(20),
            encryption=sqs.QueueEncryption.SQS_MANAGED,
            dead_letter_queue=sqs.DeadLetterQueue(
                queue=dlq,
                max_receive_count=5,
            ),
        )

        self.orders_queue = orders_queue
        self.orders_dlq = dlq
```

### CDK Deployment Commands

```bash
cdk synth
cdk diff
cdk deploy
```

Use `cdk diff` to inspect infrastructure changes before deployment.

For production environments, use explicit account and Region configuration, deployment roles, environment-specific settings, and controlled approval workflows.

## Terraform vs AWS CDK

| Area | Terraform | AWS CDK |
|---|---|---|
| Language | HCL | Python, TypeScript, Java, and others |
| Execution model | Declarative resource configuration | Code compiled into CloudFormation templates |
| State management | Terraform state | CloudFormation stack state |
| Reusability | Modules | Constructs and libraries |
| Planning | `terraform plan` | `cdk diff` |
| Deployment | `terraform apply` | `cdk deploy` |
| Multi-cloud support | Strong | Primarily AWS-focused |
| Best fit | Platform-wide infrastructure management | AWS infrastructure closely integrated with application code |

Choose one primary infrastructure management approach for a resource. Avoid managing the same SQS queue independently through Terraform and CDK.

## Managing Infrastructure Across Environments

Development, staging, and production should use consistent infrastructure definitions with environment-specific configuration.

Example configuration:

```hcl
locals {
  queue_config = {
    dev = {
      visibility_timeout = 60
      retention_seconds  = 86400
      max_receive_count  = 3
    }

    staging = {
      visibility_timeout = 120
      retention_seconds  = 345600
      max_receive_count  = 5
    }

    prod = {
      visibility_timeout = 120
      retention_seconds  = 1209600
      max_receive_count  = 5
    }
  }

  selected_config = local.queue_config[var.environment]
}
```

Use the selected configuration when defining resources.

```hcl
resource "aws_sqs_queue" "orders" {
  name                       = "orders-${var.environment}"
  visibility_timeout_seconds = local.selected_config.visibility_timeout
  message_retention_seconds  = local.selected_config.retention_seconds

  sqs_managed_sse_enabled = true
}
```

Environment configuration should account for:

- Expected traffic volume.
- Consumer concurrency.
- Message processing duration.
- Retention and recovery requirements.
- Encryption and access controls.
- Alarm thresholds.
- Cost constraints.

Production should not simply inherit development settings without workload analysis.

## CI/CD Integration for SQS Infrastructure

Infrastructure changes should be validated and reviewed through CI/CD.

A typical Terraform pipeline:

```mermaid
flowchart TD
    A[Developer Changes IaC] --> B[Pull Request]
    B --> C[Formatting and Validation]
    C --> D[Security and Policy Checks]
    D --> E[Terraform Plan]
    E --> F[Code Review and Approval]
    F --> G[Terraform Apply]
    G --> H[Post-Deployment Verification]
    H --> I[CloudWatch Monitoring]
```

### Recommended Pipeline Stages

| Stage | Checks |
|---|---|
| Formatting | `terraform fmt -check -recursive` |
| Validation | `terraform validate` |
| Static analysis | TFLint or equivalent |
| Security scanning | Checkov, tfsec, or equivalent |
| Policy validation | Validate encryption, IAM, and public access restrictions |
| Plan | Generate and review Terraform plan |
| Approval | Require approval for production |
| Apply | Deploy approved infrastructure |
| Verification | Check queue attributes, policies, alarms, and application connectivity |

### GitHub Actions Example

```yaml
name: SQS Infrastructure Validation

on:
  pull_request:
    paths:
      - "infrastructure/terraform/**"
  push:
    branches:
      - main
    paths:
      - "infrastructure/terraform/**"

permissions:
  contents: read

jobs:
  terraform:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: infrastructure/terraform

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Format Check
        run: terraform fmt -check -recursive

      - name: Initialize
        run: terraform init -backend=false

      - name: Validate
        run: terraform validate
```

This workflow validates configuration syntax. A separate deployment workflow should use an authenticated AWS role, generate a plan, and apply only after the required approval.

Prefer GitHub Actions OIDC federation with AWS IAM roles instead of long-lived AWS access keys stored as repository secrets.

## Post-Deployment Verification

A successful IaC deployment does not guarantee that the application can use the queue correctly.

Verify the deployed configuration.

### Inspect Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All
```

Review:

- Queue ARN.
- Visibility timeout.
- Message retention period.
- Receive message wait time.
- Redrive policy.
- Encryption configuration.
- Queue policy.

### Inspect CloudWatch Alarms

```bash
aws cloudwatch describe-alarms \
  --alarm-name-prefix orders-
```

Check that:

- Expected alarms exist.
- Alarm dimensions reference the correct queue names.
- Notification actions are configured.
- Alarm states are understood.
- Dashboard widgets use the correct environment.

### Verify Producer and Consumer Access

Test that:

- Authorized producers can send messages.
- Unauthorized principals cannot publish.
- Authorized consumers can receive and delete messages.
- Unauthorized consumers cannot access the queue.
- SNS subscriptions can deliver messages when applicable.
- KMS permissions support the intended operations.

Use non-production queues for functional tests that publish, receive, and delete messages.

## Operational Runbooks

Monitoring is useful only when alerts have clear operational responses.

Maintain runbooks for recurring SQS incidents.

### Queue Backlog Increasing

**Symptoms:**
- Visible message count continuously increases.
- Oldest message age increases.
- Consumer throughput remains below incoming traffic.

**Investigation:**
1. Check consumer deployment health.
2. Inspect active worker count and processing duration.
3. Check database connection pool saturation.
4. Inspect downstream API latency and errors.
5. Check throttling and resource limits.
6. Compare producer arrival rate with consumer throughput.

**Remediation:**
- Restore unhealthy consumers.
- Scale consumers within downstream capacity limits.
- Resolve database or API bottlenecks.
- Reduce producer traffic if necessary.
- Reassess queue and worker capacity after recovery.

### In-Flight Messages Remain High

**Symptoms:**
- High `ApproximateNumberOfMessagesNotVisible`.
- Low delete activity.
- Repeated message processing.

**Investigation:**
1. Inspect consumer logs.
2. Check message processing duration.
3. Review visibility timeout configuration.
4. Identify workers that receive messages but do not acknowledge them.
5. Check whether downstream operations are blocked.

**Remediation:**
- Correct consumer processing failures.
- Adjust visibility timeout based on actual processing behavior.
- Implement visibility extensions for long-running tasks.
- Ensure successful processing is followed by deletion.
- Preserve idempotency to handle redelivery safely.

### DLQ Contains Messages

**Symptoms:**
- DLQ visible message count is greater than zero.
- DLQ alarm enters the alarm state.

**Investigation:**
1. Inspect representative DLQ messages.
2. Identify the application error category.
3. Check receive counts and original event identifiers where available.
4. Determine whether the failure is transient, permanent, or caused by an invalid event.
5. Confirm whether the original consumer deployment introduced a regression.

**Remediation:**
- Fix the underlying defect.
- Validate the correction using a controlled test.
- Replay messages through an approved recovery process.
- Monitor the source queue and DLQ during recovery.
- Maintain an audit trail of redrive activity.

Do not redrive messages blindly. A replay can repeat external side effects unless consumers implement durable idempotency.

## Reliability and High Availability Considerations

SQS is a regional managed service designed for high availability, but application-level availability still depends on producers, consumers, databases, and downstream dependencies.

Production systems should address:

### Consumer Availability

- Run multiple consumer instances where appropriate.
- Distribute workloads across Availability Zones.
- Use health checks and graceful shutdown.
- Configure bounded concurrency.
- Ensure workers stop receiving new messages during shutdown.
- Allow in-flight processing to complete or safely redeliver.

### Backpressure

Do not scale consumers without considering downstream capacity.

For example, increasing worker count can overload PostgreSQL or an external payment API.

Use:

- Concurrency limits.
- Connection pool limits.
- Rate limiting.
- Queue-based workload isolation.
- Autoscaling based on backlog and processing capacity.

### Disaster Recovery

SQS queues are regional resources. Do not assume that messages are automatically replicated to another AWS Region.

A disaster recovery design should define:

- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Queue reconstruction procedures.
- Producer failover behavior.
- Consumer deployment in the recovery Region.
- Required IAM and KMS configuration.
- Message archival and replay strategy.
- Dependency recovery order.

For workloads requiring cross-Region recovery, consider explicit application-level replication or durable event archival in Amazon S3.

A recovery design must account for messages that were already processed in the primary Region. Replayed events require idempotent consumers.

## Security and Compliance Considerations

Monitoring and IaC must preserve the same security standards as the application.

### Infrastructure Security

- Encrypt queues at rest.
- Use least-privilege IAM policies.
- Restrict queue resource policies.
- Use TLS for API communication.
- Apply `aws:SecureTransport` restrictions where appropriate.
- Restrict access to Terraform state.
- Avoid hardcoded AWS credentials.
- Protect KMS keys and their policies.
- Review cross-account permissions.

### Monitoring Security

- Avoid logging complete message payloads.
- Redact personal and financial information.
- Restrict access to CloudWatch logs and dashboards.
- Define log retention according to compliance requirements.
- Audit infrastructure changes.
- Restrict permissions to modify alarms and queue policies.

### IAM Separation

Use separate roles for:

| Role | Typical Permissions |
|---|---|
| Producer | `sqs:SendMessage` |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes` |
| Infrastructure deployment | Required SQS, CloudWatch, IAM, and KMS provisioning permissions |
| Operations | Read-only monitoring and approved recovery permissions |

Do not give application roles broad infrastructure administration permissions.

## Cost Optimization

SQS cost is influenced by API requests, payload size, queue type, and associated infrastructure.

Monitoring and infrastructure design can reduce unnecessary costs.

### Long Polling

Long polling reduces empty receive requests.

Configure `WaitTimeSeconds` up to 20 seconds when appropriate.

### Batch Operations

Use batch APIs to reduce request overhead:

- `SendMessageBatch`
- `DeleteMessageBatch`
- `ChangeMessageVisibilityBatch`

Each batch operation supports up to 10 entries. Batch operations are not atomic, so inspect successful and failed entries individually.

### Consumer Efficiency

- Avoid excessive polling.
- Use bounded worker concurrency.
- Tune batch sizes.
- Avoid repeatedly receiving messages that cannot be processed.
- Scale workers based on workload demand.
- Prevent unnecessary visibility timeout extensions.

### Monitoring Cost

CloudWatch metrics, custom metrics, logs, dashboards, and alarms can contribute to operational cost.

Avoid:

- High-cardinality custom metrics.
- Excessive log volume.
- Unnecessary detailed delivery logging.
- Duplicate dashboards and alarms.
- Unbounded log retention.

## Common Monitoring and IaC Anti-Patterns

| Anti-Pattern | Why It Is Problematic | Better Approach |
|---|---|---|
| Monitoring only queue depth | Does not reveal message latency or consumer health | Monitor backlog, age, in-flight count, and application metrics |
| Treating SQS metrics as exact | Metrics are approximate and may be delayed | Use metrics as operational signals |
| No DLQ alarm | Failed messages can accumulate unnoticed | Alert on unexpected DLQ messages |
| Monitoring receive count as success | Receiving a message does not mean business processing succeeded | Track application processing outcomes |
| Hardcoded alarm thresholds everywhere | Different environments and workloads have different capacities | Use environment-specific configuration |
| Manual console provisioning | Creates configuration drift | Manage resources through IaC |
| Multiple IaC tools managing one queue | Creates conflicting ownership and deployment behavior | Assign one IaC owner per resource |
| Applying infrastructure without reviewing plans | Can introduce destructive or security-sensitive changes | Review plans and require production approval |
| Logging full message bodies | Can expose sensitive data and increase cost | Log identifiers and sanitized metadata |
| No post-deployment verification | Infrastructure may deploy successfully but remain unusable | Validate policies, alarms, and application access |
| Uncontrolled consumer autoscaling | Can overload downstream systems | Use bounded concurrency and backpressure |
| Blind DLQ redrive | Can repeat business side effects | Fix the defect and replay idempotently |

## Production Readiness Checklist

### Monitoring

- [ ] Queue depth is monitored.
- [ ] Oldest message age is monitored.
- [ ] In-flight messages are monitored.
- [ ] DLQ accumulation triggers an alarm.
- [ ] Message throughput is visible.
- [ ] Consumer processing duration is measured.
- [ ] Application failures and duplicate events are tracked.
- [ ] Dashboards provide queue and consumer visibility.
- [ ] Alerts route to the responsible team.
- [ ] Alarm thresholds reflect workload requirements.

### Infrastructure as Code

- [ ] Main queue and DLQ are provisioned through IaC.
- [ ] Redrive policy is configured.
- [ ] Visibility timeout matches processing requirements.
- [ ] Message retention is configured.
- [ ] Encryption is enabled.
- [ ] Queue policies follow least privilege.
- [ ] Environment-specific configuration is managed consistently.
- [ ] Infrastructure changes are reviewed through CI/CD.
- [ ] Terraform state or CloudFormation access is protected.
- [ ] Destructive changes require appropriate approval.

### Operations and Reliability

- [ ] Consumer concurrency is bounded.
- [ ] Backpressure protects downstream services.
- [ ] Idempotency is implemented.
- [ ] Retry behavior is documented.
- [ ] DLQ inspection and replay procedures exist.
- [ ] Graceful shutdown is implemented.
- [ ] Disaster recovery requirements are documented.
- [ ] Queue and consumer runbooks are maintained.
- [ ] Post-deployment verification is automated.

## Key Takeaways

- Monitor queue depth, oldest message age, in-flight messages, and DLQ accumulation together; no single SQS metric provides complete operational visibility.
- Combine CloudWatch metrics with application-level metrics, structured logs, and distributed tracing to observe actual business processing.
- Manage queues, policies, encryption, alarms, and dashboards through version-controlled Infrastructure as Code.
- Design alarm thresholds, consumer concurrency, and recovery procedures around workload capacity and business latency requirements.
- Treat DLQ recovery and disaster recovery as controlled operational workflows backed by durable idempotency and auditable replay procedures.