# 08- Monitoring and Infrastructure as Code

## Overview

Amazon SNS is a managed publish/subscribe messaging service used to distribute events and notifications across applications, microservices, and AWS services.

Production SNS deployments require more than creating a topic and attaching subscriptions. They need continuous monitoring, reliable alerting, repeatable infrastructure provisioning, and controlled configuration changes.

Monitoring helps identify:
- Publishing failures.
- Subscriber delivery failures.
- Unexpected changes in message volume.
- Subscription configuration problems.
- Downstream processing delays.
- Dead-letter queue growth.
- Security and authorization issues.

Infrastructure as Code (IaC) makes SNS infrastructure reproducible and reviewable. It allows teams to manage topics, subscriptions, access policies, encryption, delivery configuration, and monitoring through version-controlled definitions.

A production approach combines:
- Amazon CloudWatch metrics and alarms.
- CloudWatch dashboards.
- CloudTrail auditing.
- SNS and SQS dead-letter queues.
- Terraform or AWS CloudFormation.
- CI/CD validation and deployment.
- Operational runbooks and recovery procedures.

## SNS Monitoring Architecture

SNS monitoring should cover the complete event delivery lifecycle rather than only the publishing operation.

For an SNS-to-SQS architecture, the relevant stages are:

1. Publisher sends a message to SNS.
2. SNS accepts the message.
3. SNS attempts delivery to each subscription.
4. SQS receives the notification.
5. Consumer processes the message.
6. Consumer deletes the message after successful processing.

Each stage has different failure modes and observability requirements.

```mermaid
flowchart TD
    A[Publisher Service] --> B[SNS Topic]
    B --> C[SNS Delivery Metrics]
    B --> D[SQS Subscription]
    D --> E[SQS Queue Metrics]
    E --> F[Consumer Service]
    F --> G[Application Metrics and Logs]
    D -. Delivery Failure .-> H[SNS Subscription DLQ]
    F -. Processing Failure .-> I[SQS Consumer DLQ]
    C --> J[CloudWatch Dashboard]
    E --> J
    G --> J
    H --> J
    I --> J
    J --> K[CloudWatch Alarms]
    K --> L[SNS Alert Topic]
    L --> M[Operations Notification]
```

### Monitoring responsibilities

| Component | What to monitor |
|---|---|
| Publisher | Publish success, failure, latency, and payload validation |
| SNS topic | Published messages and subscription delivery outcomes |
| SNS subscription | Delivery failures and endpoint-specific behavior |
| SQS queue | Backlog, message age, and in-flight messages |
| Consumer | Processing success, failure, latency, and duplicate detection |
| SNS subscription DLQ | Failed endpoint deliveries |
| SQS consumer DLQ | Repeated processing failures |
| CloudTrail | Administrative and API activity |

SNS metrics alone cannot establish that a business operation completed successfully. Consumer-level metrics are required for end-to-end observability.

## CloudWatch Metrics for SNS

Amazon SNS publishes service metrics to CloudWatch.

These metrics provide visibility into publishing activity and notification delivery.

### Important SNS metrics

| Metric | Description | Operational use |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published to the topic | Track publishing volume |
| `NumberOfNotificationsDelivered` | Number of notifications successfully delivered | Monitor delivery success |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries | Detect delivery problems |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out by subscription policies | Understand filtering behavior |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Notifications filtered because required message attributes are invalid or unavailable for the policy | Investigate publisher metadata problems |
| `PublishSize` | Size of published messages | Observe payload-size trends |
| `SMSMonthToDateSpentUSD` | Month-to-date SMS spending | Monitor SMS costs where applicable |

Metric availability and dimensions vary by protocol and feature. Consult the current SNS CloudWatch metrics reference when designing alarms.

### Namespace and dimensions

SNS publishes metrics under:

```text
AWS/SNS
```

Metrics are commonly associated with the `TopicName` dimension. Subscription-specific metrics may use additional dimensions depending on the metric and protocol.

A metric query must use the correct namespace, metric name, and dimensions. A query with an incorrect dimension combination can return no data even when the service is operating normally.

### Querying SNS metrics with AWS CLI

Retrieve published-message metrics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfMessagesPublished \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-26T00:00:00Z \
  --end-time 2026-11-26T01:00:00Z \
  --period 300 \
  --statistics Sum
```

Retrieve failed-delivery metrics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-26T00:00:00Z \
  --end-time 2026-11-26T01:00:00Z \
  --period 300 \
  --statistics Sum
```

The timestamps are illustrative. Production automation should calculate the required time range dynamically.

For more flexible metric queries, use `get-metric-data` or CloudWatch metric math.

## Monitoring SNS-to-SQS Workloads

SNS-to-SQS architectures require monitoring both SNS delivery and SQS processing.

A successful SNS delivery means the message reached the SQS endpoint. It does not mean that a consumer processed the message successfully.

### Important SQS metrics

| Metric | Description | Operational significance |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Detect growing backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Identify processing activity or stuck messages |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message | Detect processing delays |
| `NumberOfMessagesSent` | Messages sent to the queue | Observe incoming traffic |
| `NumberOfMessagesReceived` | Messages received by consumers | Observe consumption activity |
| `NumberOfMessagesDeleted` | Messages deleted after processing | Track acknowledgment activity |

SQS metrics are approximate and may be affected by distributed queue behavior. Interpret them alongside application-level telemetry.

### Queue backlog

A continuously increasing visible-message count can indicate:
- Insufficient consumer capacity.
- Slow database operations.
- Downstream API latency.
- Consumer crashes.
- Incorrect visibility timeout configuration.
- Excessive message arrival rates.

A backlog is not necessarily a failure. Short-lived spikes may be normal during batch processing or traffic bursts.

### Message age

`ApproximateAgeOfOldestMessage` is particularly useful for detecting delayed processing.

For example, a payment event that remains in a queue for several minutes may violate a business processing objective even when consumers are technically healthy.

Use message age thresholds based on business requirements rather than arbitrary values.

### In-flight messages

A high number of messages not visible can indicate active processing. However, a persistently high value combined with low deletion rates may indicate:

- Slow consumers.
- Workers blocked on external dependencies.
- Visibility timeouts that are too long.
- Repeated processing failures.
- Insufficient worker capacity.

Investigate these metrics together instead of treating any single metric as proof of a problem.

## Monitoring Dead Letter Queues

SNS and SQS dead-letter queues capture failures at different stages.

| DLQ type | Failure boundary | What to monitor |
|---|---|---|
| SNS subscription DLQ | SNS cannot deliver to the subscription endpoint | Message count and delivery failures |
| SQS consumer DLQ | Consumer repeatedly fails processing | Message count, message age, and replay activity |

A nonzero DLQ count may represent a permanently invalid message, a temporary infrastructure problem, or a consumer regression.

### DLQ metrics

Monitor:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateAgeOfOldestMessage`
- `ApproximateNumberOfMessagesNotVisible`

For critical workflows, a DLQ message count greater than zero may justify an alert.

For high-volume systems, use thresholds and rate-of-change alerts to avoid excessive notifications.

### Example DLQ inspection

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    RedrivePolicy
```

### Recovery monitoring

When messages are moved back from a DLQ, monitor:
- Number of messages selected for replay.
- Redrive task status.
- Replay throughput.
- Consumer processing success.
- Repeated failures after replay.
- Downstream service capacity.

A replay operation should be treated as a controlled production change.

## CloudWatch Alarms

CloudWatch alarms evaluate metrics against configured thresholds and transition between states.

The primary alarm states are:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured condition |
| `ALARM` | Metric violates the configured condition |
| `INSUFFICIENT_DATA` | Not enough metric data is available to evaluate the alarm |

### Recommended alarm categories

| Alarm | Example condition | Response |
|---|---|---|
| SNS delivery failure | Failed notifications exceed expected threshold | Investigate endpoint availability and permissions |
| SNS publishing anomaly | Publishing volume deviates significantly | Investigate producer behavior |
| SQS backlog | Visible messages remain above threshold | Check consumer capacity |
| Message age | Oldest message exceeds processing objective | Investigate consumer latency |
| Consumer DLQ | DLQ contains messages | Investigate processing failures |
| SNS delivery DLQ | DLQ contains messages | Investigate endpoint delivery failures |

Thresholds should reflect traffic patterns, business criticality, and recovery objectives.

### Terraform SNS delivery alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "sns_delivery_failures" {
  alarm_name          = "orders-sns-delivery-failures"
  alarm_description   = "SNS notification delivery failures detected"
  namespace           = "AWS/SNS"
  metric_name         = "NumberOfNotificationsFailed"
  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 2
  datapoints_to_alarm = 2
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    TopicName = aws_sns_topic.orders.name
  }

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}
```

This example alerts when failed notifications are observed in two consecutive five-minute evaluation periods.

The threshold and missing-data behavior should be reviewed for the workload. Missing metrics do not always mean zero failures.

### Terraform SQS backlog alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_queue_backlog" {
  alarm_name          = "orders-queue-backlog"
  alarm_description   = "Orders queue backlog is above the expected threshold"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 3
  threshold           = 1000
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}
```

The threshold of 1,000 messages is illustrative. A production threshold should be derived from expected arrival rate, consumer throughput, and acceptable processing delay.

### Terraform message-age alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_queue_message_age" {
  alarm_name          = "orders-queue-oldest-message-age"
  alarm_description   = "Oldest order message exceeds processing objective"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateAgeOfOldestMessage"
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 2
  threshold           = 600
  comparison_operator = "GreaterThanThreshold"

  dimensions = {
    QueueName = aws_sqs_queue.orders.name
  }

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}
```

The 600-second threshold is an example. Use the service's actual processing objective.

## CloudWatch Dashboards

CloudWatch dashboards provide a centralized view of SNS and SQS operations.

A useful dashboard should answer:

- Are publishers successfully publishing messages?
- Are SNS notifications being delivered?
- Are queues accumulating messages?
- Are consumers processing messages fast enough?
- Are messages entering DLQs?
- Is processing latency increasing?
- Are failures isolated to one subscriber or affecting the entire system?

### Recommended dashboard sections

| Section | Metrics |
|---|---|
| Publishing | Messages published, publish size |
| SNS delivery | Notifications delivered and failed |
| Queue health | Visible messages, in-flight messages |
| Processing latency | Oldest message age, application processing duration |
| DLQ health | DLQ visible messages and age |
| Consumer health | Success rate, failure rate, retry count |
| Cost | Published message volume and relevant service usage |

### Terraform dashboard example

```hcl
resource "aws_cloudwatch_dashboard" "sns_operations" {
  dashboard_name = "sns-operations-dashboard"

  dashboard_body = jsonencode({
    widgets = [
      {
        type   = "metric"
        width  = 12
        height = 6

        properties = {
          title = "SNS Messages Published"

          metrics = [
            [
              "AWS/SNS",
              "NumberOfMessagesPublished",
              "TopicName",
              aws_sns_topic.orders.name
            ]
          ]

          period = 300
          stat   = "Sum"
          region = var.aws_region
        }
      },
      {
        type   = "metric"
        width  = 12
        height = 6

        properties = {
          title = "SNS Notification Delivery"

          metrics = [
            [
              "AWS/SNS",
              "NumberOfNotificationsDelivered",
              "TopicName",
              aws_sns_topic.orders.name
            ],
            [
              "AWS/SNS",
              "NumberOfNotificationsFailed",
              "TopicName",
              aws_sns_topic.orders.name
            ]
          ]

          period = 300
          stat   = "Sum"
          region = var.aws_region
        }
      },
      {
        type   = "metric"
        width  = 12
        height = 6

        properties = {
          title = "Orders Queue Backlog"

          metrics = [
            [
              "AWS/SQS",
              "ApproximateNumberOfMessagesVisible",
              "QueueName",
              aws_sqs_queue.orders.name
            ]
          ]

          period = 300
          stat   = "Maximum"
          region = var.aws_region
        }
      }
    ]
  })
}
```

This dashboard is a starting point. Add queue age, in-flight messages, DLQ metrics, and application-level metrics according to the system's operational requirements.

## Application-Level Observability

AWS service metrics provide infrastructure visibility. Application metrics explain whether business processing is succeeding.

For example, SNS can report successful delivery to SQS even when the consumer repeatedly fails to process the message.

Instrument the publisher and consumer separately.

### Recommended application metrics

| Metric | Purpose |
|---|---|
| `sns_publish_success_total` | Successful application publish operations |
| `sns_publish_failure_total` | Failed publish operations |
| `sns_publish_duration_seconds` | Publishing latency |
| `event_processing_success_total` | Successfully processed events |
| `event_processing_failure_total` | Failed processing attempts |
| `event_processing_duration_seconds` | Consumer processing latency |
| `event_duplicate_detected_total` | Duplicate event detection |
| `event_schema_validation_failure_total` | Invalid event payloads |
| `event_external_dependency_failure_total` | Downstream dependency failures |

Use counters for event totals and histograms for latency and payload-size distributions.

Avoid high-cardinality metric labels such as:
- Event IDs.
- Customer IDs.
- Order IDs.
- Correlation IDs.
- Arbitrary payload values.

Put these identifiers in structured logs or traces instead.

### Structured logging

A consumer should log enough context to investigate failures without exposing sensitive payloads.

```python
import logging


logger = logging.getLogger(__name__)


def log_event_failure(
    event_id: str,
    event_type: str,
    consumer_name: str,
    correlation_id: str | None,
    error: Exception,
) -> None:
    logger.exception(
        "Event processing failed",
        extra={
            "event_id": event_id,
            "event_type": event_type,
            "consumer_name": consumer_name,
            "correlation_id": correlation_id,
            "error_type": type(error).__name__,
        },
    )
```

Include event identifiers and correlation IDs consistently across publishers and consumers.

### Distributed tracing

For distributed event workflows, propagate correlation and tracing context where supported by the application architecture.

Useful identifiers include:
- `event_id`
- `correlation_id`
- `trace_id`
- `producer`
- `consumer`

SNS message attributes can carry selected tracing metadata when required by the integration.

Do not assume that SNS automatically provides end-to-end distributed tracing across every subscription protocol and consumer runtime.

## Infrastructure as Code for SNS

Infrastructure as Code describes AWS resources declaratively rather than creating them manually.

Terraform and AWS CloudFormation are commonly used to manage SNS infrastructure.

IaC is particularly valuable for messaging systems because topic policies, subscriptions, queue policies, KMS keys, and DLQs must remain consistent.

### Resources to manage

| Resource | Purpose |
|---|---|
| SNS topic | Event distribution boundary |
| SNS subscription | Connect topic to subscriber |
| SNS topic policy | Control topic access |
| SQS queue | Buffer messages for consumers |
| SQS queue policy | Authorize SNS delivery |
| SQS DLQ | Isolate repeated consumer failures |
| SNS subscription DLQ | Isolate endpoint delivery failures |
| KMS key | Encrypt supported messaging resources |
| CloudWatch alarm | Detect operational failures |
| CloudWatch dashboard | Visualize messaging health |
| IAM role and policy | Control application permissions |

### Recommended project structure

```text
infrastructure/
└── terraform/
    ├── environments/
    │   ├── dev/
    │   │   ├── main.tf
    │   │   ├── variables.tf
    │   │   ├── outputs.tf
    │   │   └── terraform.tfvars
    │   ├── staging/
    │   └── production/
    ├── modules/
    │   └── sns-messaging/
    │       ├── main.tf
    │       ├── variables.tf
    │       ├── outputs.tf
    │       └── versions.tf
    └── README.md
```

Keep reusable messaging infrastructure in modules and environment-specific configuration in separate environment directories.

Avoid duplicating the complete topic and subscription configuration across environments.

## Building a Reusable Terraform SNS Module

A reusable module should expose the configuration that application teams need without exposing unnecessary implementation details.

Typical inputs include:
- Topic name.
- FIFO configuration.
- Encryption key ARN.
- Publisher role ARNs.
- Subscription definitions.
- Delivery configuration.
- Tags.

### Example module implementation

```hcl
variable "topic_name" {
  description = "Name of the SNS topic"
  type        = string
}

variable "kms_master_key_id" {
  description = "Optional KMS key ARN for SNS encryption"
  type        = string
  default     = null
}

variable "publisher_role_arns" {
  description = "IAM role ARNs permitted to publish"
  type        = list(string)
  default     = []
}

variable "tags" {
  description = "Tags applied to the SNS topic"
  type        = map(string)
  default     = {}
}

resource "aws_sns_topic" "this" {
  name              = var.topic_name
  kms_master_key_id = var.kms_master_key_id
  tags              = var.tags
}

data "aws_iam_policy_document" "topic" {
  dynamic "statement" {
    for_each = length(var.publisher_role_arns) > 0 ? [1] : []

    content {
      sid    = "AllowConfiguredPublishers"
      effect = "Allow"

      principals {
        type        = "AWS"
        identifiers = var.publisher_role_arns
      }

      actions = [
        "sns:Publish"
      ]

      resources = [
        aws_sns_topic.this.arn
      ]
    }
  }
}

resource "aws_sns_topic_policy" "this" {
  count = length(var.publisher_role_arns) > 0 ? 1 : 0

  arn    = aws_sns_topic.this.arn
  policy = data.aws_iam_policy_document.topic.json
}
```

This module creates a topic and optionally grants publish access to specified roles.

It deliberately does not implement every possible SNS configuration. Add subscription, delivery, and monitoring resources when they are part of the module's defined responsibility.

### Module outputs

```hcl
output "topic_arn" {
  description = "ARN of the SNS topic"
  value       = aws_sns_topic.this.arn
}

output "topic_name" {
  description = "Name of the SNS topic"
  value       = aws_sns_topic.this.name
}
```

Outputs allow other Terraform modules and environment configurations to reference the topic without duplicating resource identifiers.

## Managing SNS Subscriptions with Terraform

Subscriptions should be declared explicitly.

Example SNS-to-SQS subscription:

```hcl
resource "aws_sns_topic_subscription" "orders" {
  topic_arn = var.topic_arn
  protocol  = "sqs"
  endpoint  = var.queue_arn

  raw_message_delivery = true
}
```

The destination queue must have a policy permitting the SNS topic to send messages.

A subscription resource alone does not establish the complete authorization configuration.

### Subscription filtering

Filtering policies can be managed through Terraform:

```hcl
resource "aws_sns_topic_subscription" "high_priority_orders" {
  topic_arn = var.topic_arn
  protocol  = "sqs"
  endpoint  = var.queue_arn

  filter_policy = jsonencode({
    priority = [
      "high"
    ]
  })

  filter_policy_scope = "MessageAttributes"
}
```

The publisher must include the corresponding message attribute for the filter to match.

Treat filter-policy changes as application behavior changes because they alter which subscribers receive events.

## Terraform State Management

Terraform state records the relationship between configuration and deployed infrastructure.

For production messaging infrastructure, state should be stored remotely rather than on an individual engineer's workstation.

Common backend choices include:
- Amazon S3 with appropriate state locking support.
- Terraform Cloud.
- Another approved remote state backend.

### S3 backend example

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "messaging/production/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The S3 bucket must already exist and be protected through appropriate access policies, encryption, versioning, and recovery controls.

The backend configuration should be compatible with the Terraform version and backend capabilities used by the team.

### State security

Terraform state may contain:
- Resource ARNs.
- Policy documents.
- Infrastructure configuration.
- Sensitive values from managed resources.

Protect it using:
- Restricted IAM access.
- Encryption at rest.
- TLS in transit.
- Versioning and recovery controls.
- State locking.
- Separate state boundaries for environments where appropriate.

Marking a Terraform variable as `sensitive` controls display behavior but does not guarantee that its value is absent from state.

## Terraform Deployment Workflow

A production deployment should validate changes before applying them.

```mermaid
flowchart TD
    A[Developer Changes Terraform] --> B[Format]
    B --> C[Validate]
    C --> D[Static Security Checks]
    D --> E[Terraform Plan]
    E --> F[Code Review and Approval]
    F --> G[Terraform Apply]
    G --> H[Post-Deployment Validation]
    H --> I[Monitoring and Drift Detection]
```

### Common Terraform commands

Format configuration:

```bash
terraform fmt -recursive
```

Initialize providers and backend:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Review infrastructure changes:

```bash
terraform plan -out=tfplan
```

Apply the reviewed plan:

```bash
terraform apply tfplan
```

Inspect deployed resources:

```bash
terraform state list
```

Use separate plans and state files for different environments.

Do not apply an unreviewed production plan generated from an unexpected configuration or provider version.

## CI/CD Integration

SNS infrastructure changes should be deployed through a controlled CI/CD workflow.

A typical pipeline performs:
- Formatting.
- Terraform validation.
- Static security analysis.
- Policy validation.
- Plan generation.
- Approval.
- Deployment.
- Post-deployment checks.

### GitHub Actions example

```yaml
name: SNS Infrastructure Validation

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
  validate:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: infrastructure/terraform

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Terraform Format Check
        run: terraform fmt -check -recursive

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate
```

This workflow validates Terraform configuration but does not deploy infrastructure.

For deployment:
- Use a separate protected workflow or job.
- Authenticate using GitHub Actions OIDC federation with an AWS IAM role.
- Restrict the role to the required environment and resources.
- Require production approvals.
- Generate and review a deployment plan.
- Protect state and deployment credentials.

Pin third-party GitHub Actions to reviewed versions or immutable commit SHAs according to the organization's supply-chain security policy.

## Infrastructure Testing

Terraform validation checks configuration structure and provider compatibility. It does not prove that the deployed SNS architecture works correctly.

Use multiple testing levels.

| Test type | Purpose |
|---|---|
| Formatting and validation | Detect syntax and configuration problems |
| Static security scanning | Identify risky IAM and infrastructure configuration |
| Terraform plan review | Inspect expected resource changes |
| Policy tests | Validate access-control boundaries |
| Integration tests | Verify actual publishing and subscription delivery |
| Operational tests | Validate alarms, DLQs, and recovery procedures |

### Integration test scenarios

Test the following in a non-production environment:

- Authorized publishers can publish.
- Unauthorized publishers are denied.
- SNS delivers messages to the intended SQS queue.
- Unrelated topics cannot publish to the queue.
- Subscription filters behave as expected.
- Encrypted topics and queues support the required delivery path.
- Consumer failures result in expected DLQ behavior.
- CloudWatch alarms transition when test conditions are met.
- Subscription and topic policies match the intended access model.

For production systems, use controlled synthetic events that do not trigger real payments, emails, or irreversible business operations.

## Infrastructure Drift Detection

Configuration drift occurs when deployed AWS resources differ from the expected IaC configuration.

It can happen when:
- Engineers modify resources manually.
- Emergency changes bypass the deployment pipeline.
- Console operations change topic policies.
- Subscription settings are modified outside Terraform.
- Resource tags or encryption settings are changed independently.

Run scheduled Terraform plans or approved drift-detection workflows to identify unexpected differences.

### Drift-management approach

1. Detect the configuration difference.
2. Identify the change source.
3. Determine whether the change was authorized.
4. Update IaC if the change is intended.
5. Restore the deployed resource if the change is unauthorized.
6. Review related IAM and CloudTrail activity.
7. Document the incident and corrective action.

Do not automatically apply every drift correction without reviewing its impact. An emergency production change may be intentional and require incorporation into the source configuration.

## Cost Monitoring and Optimization

SNS monitoring should include service usage and downstream processing costs.

Potential cost drivers include:
- Published message requests.
- Delivery requests.
- Message payload size.
- Protocol-specific delivery charges.
- SMS usage.
- Data transfer.
- KMS operations.
- CloudWatch metrics, alarms, dashboards, and logs.
- SQS requests and consumer compute resources.

### Cost optimization practices

- Keep event payloads compact.
- Use message filtering to avoid unnecessary deliveries.
- Avoid excessive topic and subscription duplication.
- Select appropriate monitoring granularity.
- Avoid high-cardinality custom metrics.
- Set log retention policies.
- Monitor SMS spending separately where applicable.
- Review downstream queue and compute utilization.

Filtering can reduce unnecessary subscriber deliveries, but it does not eliminate the cost of publishing the original SNS message.

Use AWS Cost Explorer, billing reports, and AWS Budgets to monitor actual costs.

## High Availability and Disaster Recovery

SNS is a regional service. Topics and subscriptions are regional resources, so regional disaster recovery requires explicit architecture.

A resilient design should consider:
- Infrastructure recreation in another Region.
- Topic and subscription configuration replication.
- IAM role and resource policy availability.
- KMS key availability and cross-Region key requirements.
- Subscriber readiness.
- Event replay and recovery.
- DNS and application failover.
- Duplicate handling during failover.

Do not assume SNS automatically replicates topic messages or subscription state across Regions.

### Multi-Region design

```mermaid
flowchart TD
    A[Application] --> B[Primary Region]
    B --> C[Primary SNS Topic]
    C --> D[Primary SQS Queue]
    D --> E[Primary Consumer]

    A --> F[Secondary Region]
    F --> G[Secondary SNS Topic]
    G --> H[Secondary SQS Queue]
    H --> I[Secondary Consumer]

    J[Replication or Recovery Workflow] --> C
    J --> G
```

The replication or recovery workflow must be explicitly implemented.

Possible approaches include:
- Application-level dual publishing with careful failure handling.
- Event replication through a separate durable transport.
- Database outbox-based recovery.
- Replaying retained events into the secondary Region.

Dual publishing introduces consistency and duplicate-delivery concerns. Use stable event identifiers and idempotent consumers.

### Recovery testing

Test:
- Topic recreation.
- Subscription recreation.
- Queue and DLQ provisioning.
- IAM and KMS policy restoration.
- Publisher failover.
- Consumer failover.
- Event replay.
- Duplicate handling.
- Operational alert delivery.

Document recovery time objectives and recovery point objectives according to business requirements.

## Common Monitoring and IaC Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Monitoring only SNS publishing | Subscriber failures remain undetected | Monitor delivery and consumer processing |
| Treating successful delivery as successful processing | Business failures are hidden | Instrument consumer outcomes |
| Ignoring DLQ metrics | Failed messages accumulate unnoticed | Alert on DLQ depth and age |
| Using arbitrary alarm thresholds | False positives or delayed detection | Derive thresholds from service objectives |
| Treating missing metric data as zero | Monitoring gaps may appear healthy | Choose missing-data behavior deliberately |
| Using high-cardinality metric dimensions | Increased cost and poor metric usability | Put unique identifiers in logs and traces |
| Managing production topics manually | Configuration drift | Use version-controlled IaC |
| Reusing one Terraform state across unrelated environments | Increased blast radius | Separate state boundaries |
| Storing Terraform state locally | Loss and collaboration risks | Use protected remote state |
| Applying plans without review | Unintended production changes | Use plan review and approval |
| Ignoring queue policies | Unauthorized or failed delivery | Manage topic and queue permissions together |
| Assuming Terraform validation proves delivery | Runtime integration failures remain undetected | Run integration tests |
| Automatically correcting all drift | Intended emergency changes may be overwritten | Review drift before remediation |
| Assuming regional replication is automatic | Recovery gaps during regional outages | Design and test explicit DR workflows |

## Production Readiness Checklist

### Monitoring
- [ ] SNS publishing metrics are monitored.
- [ ] SNS delivery success and failure metrics are monitored.
- [ ] SQS backlog and message age are monitored.
- [ ] In-flight messages are monitored.
- [ ] SNS subscription DLQs are monitored where configured.
- [ ] SQS consumer DLQs are monitored.
- [ ] Application-level processing metrics are available.
- [ ] Logs include event and correlation identifiers.
- [ ] CloudWatch alarms have actionable thresholds.
- [ ] Dashboards provide an end-to-end operational view.

### Infrastructure as Code
- [ ] SNS topics are managed through IaC.
- [ ] Subscriptions are declared explicitly.
- [ ] Topic and queue policies are version-controlled.
- [ ] Encryption configuration is managed.
- [ ] DLQs and redrive policies are defined.
- [ ] CloudWatch alarms and dashboards are managed.
- [ ] Terraform state is stored securely.
- [ ] Provider versions are controlled.
- [ ] CI/CD validates and reviews infrastructure changes.
- [ ] Drift detection is performed regularly.

### Reliability and operations
- [ ] Publishing and delivery failures have documented runbooks.
- [ ] DLQ inspection and replay procedures are tested.
- [ ] Consumer capacity is aligned with expected traffic.
- [ ] Alarm notifications reach the responsible team.
- [ ] Recovery procedures are documented.
- [ ] Multi-Region recovery assumptions are tested.
- [ ] Cost and usage trends are reviewed.

## Key Takeaways

- Monitor SNS publishing, subscription delivery, SQS queue health, and consumer processing independently to achieve end-to-end visibility.
- Use CloudWatch metrics, alarms, dashboards, and application telemetry to detect failures before they become business-impacting incidents.
- Manage SNS topics, subscriptions, policies, encryption, DLQs, and monitoring through version-controlled Infrastructure as Code.
- Validate actual authorization and message delivery through integration tests; Terraform validation alone cannot prove runtime correctness.
- Treat drift detection, cost monitoring, and multi-Region recovery as ongoing operational responsibilities.