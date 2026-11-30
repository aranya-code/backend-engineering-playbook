# 05- CloudWatch Dashboards and Alarms

## Overview

Amazon SNS integrates with Amazon CloudWatch to expose metrics that help monitor message publishing, notification delivery, subscription filtering, and dead-letter queue activity. CloudWatch dashboards provide a centralized operational view, while alarms detect abnormal behavior and trigger notifications or automated responses.

For production systems, SNS monitoring should answer four operational questions:

- Are applications publishing messages successfully?
- Are notifications reaching their subscribed endpoints?
- Are subscriptions filtering messages as expected?
- Are delivery failures accumulating or being redriven to dead-letter queues?

SNS metrics alone do not provide complete end-to-end visibility. A successful SNS delivery does not necessarily mean that a downstream consumer completed its business operation. Monitoring should therefore combine SNS metrics with endpoint-specific metrics and application-level instrumentation.

## CloudWatch Monitoring Architecture

A typical monitoring architecture combines SNS metrics, endpoint metrics, application telemetry, dashboards, and alarms.

```mermaid
flowchart TD
    A[Backend Applications] --> B[Amazon SNS Topic]
    B --> C[SNS Subscriptions]
    C --> D[SQS]
    C --> E[Lambda]
    C --> F[HTTP/S Endpoint]

    B --> G[CloudWatch SNS Metrics]
    D --> H[CloudWatch SQS Metrics]
    E --> I[CloudWatch Lambda Metrics]
    F --> J[Application Metrics]

    G --> K[CloudWatch Dashboard]
    H --> K
    I --> K
    J --> K

    G --> L[CloudWatch Alarms]
    H --> L
    I --> L
    J --> L

    L --> M[Alarm Actions]
    M --> N[Operations Notification]
    M --> O[Incident Management]
```

### Monitoring responsibilities

| Component | Monitoring responsibility |
|---|---|
| SNS topic | Publishing volume, publish size, delivery activity |
| SNS subscription | Delivery failures, filtering, redrive activity |
| SQS endpoint | Queue depth, message age, consumer processing |
| Lambda endpoint | Invocations, errors, throttles, duration |
| HTTP/S endpoint | Availability, response codes, latency |
| Backend application | Publish errors, business processing, end-to-end latency |
| CloudWatch | Metrics, dashboards, alarms, anomaly detection |

A useful monitoring design separates infrastructure-level delivery from business-level processing.

For example, SNS may successfully deliver an event to an SQS queue while the consumer remains unavailable. SNS delivery metrics can appear healthy even though the queue is accumulating messages.

## SNS CloudWatch Metrics

SNS publishes metrics under the `AWS/SNS` namespace.

Important metrics include:

| Metric | Description | Operational use |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic | Detect publishing volume changes |
| `PublishSize` | Size of published messages | Observe message-size trends |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered | Monitor delivery activity |
| `NumberOfNotificationsFailed` | Notifications that failed delivery | Detect endpoint delivery problems |
| `NumberOfNotificationsFilteredOut` | Notifications filtered out by subscription policies | Observe filtering behavior |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered out based on message attributes | Diagnose attribute-based filtering |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered out based on message body | Diagnose body-based filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to subscription dead-letter queues | Monitor failed delivery recovery |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to the configured dead-letter queue | Detect recovery-path failures |
| `SMSSuccessRate` | Success rate for SMS message delivery | Monitor SMS delivery quality |

Metric availability and dimensions depend on the metric and subscription protocol. Inspect the actual CloudWatch metric series before configuring dashboards or alarms. Do not assume every metric supports the same dimensions.

### Metric dimensions

Common SNS dimensions include:

- `TopicName`
- Subscription-level dimensions where supported by the metric.

Dimensions identify the resource or operation associated with a metric. They also determine which time series CloudWatch stores.

For example, a topic-level metric can be queried using:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfMessagesPublished \
  --dimensions Name=TopicName,Value=order-events \
  --start-time <START_TIME> \
  --end-time <END_TIME> \
  --period 300 \
  --statistics Sum
```

Use the appropriate statistic for each metric:

| Metric behavior | Typical statistic | Reason |
|---|---|---|
| Message counts | `Sum` | Measures total activity during a period |
| Message size | `Average`, `Maximum` | Observes typical and peak sizes |
| Delivery success rate | `Average` | Evaluates a rate metric |
| Latency metrics | `Average`, `Maximum`, percentiles where supported | Identifies typical and tail latency |

For metrics that represent counts, `Sum` is generally more useful than `Average` when measuring total activity over an interval.

## Designing CloudWatch Dashboards

A CloudWatch dashboard should provide a fast view of SNS health and help operators identify where a failure is occurring.

Avoid building a dashboard that displays every available metric without operational context. Organize widgets around the lifecycle of a message.

### Recommended dashboard sections

| Dashboard section | Metrics and signals | Purpose |
|---|---|---|
| Publishing health | `NumberOfMessagesPublished`, application publish errors | Detect publishing problems |
| Delivery health | `NumberOfNotificationsDelivered`, `NumberOfNotificationsFailed` | Detect delivery degradation |
| Filtering behavior | Filtering metrics | Identify unexpected filtering |
| Dead-letter queue activity | Redriven and failed-to-redrive metrics | Monitor recovery failures |
| Endpoint health | SQS, Lambda, or HTTP/S metrics | Identify downstream problems |
| Business processing | Application success, failure, and latency metrics | Verify actual work completion |

### Publishing health

Publishing metrics help determine whether applications are successfully sending events to SNS.

Monitor:

- Publishing volume over time.
- Unexpected drops in message volume.
- Sudden traffic spikes.
- Application-level publish failures.
- Publish latency and retry counts.

SNS's `NumberOfMessagesPublished` metric indicates publishing activity, but it does not independently prove that every expected business event was generated.

For stronger observability, instrument the publishing application.

Example application metrics:

```text
sns_publish_attempts_total
sns_publish_success_total
sns_publish_failures_total
sns_publish_latency_seconds
sns_publish_retries_total
```

Use bounded labels such as topic, environment, and operation. Avoid event IDs, customer IDs, or other high-cardinality values as metric dimensions.

### Delivery health

Delivery metrics help identify whether SNS can deliver notifications to subscribed endpoints.

Important metrics:

- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`

A rising failure count may indicate:

- An unavailable HTTP/S endpoint.
- Endpoint timeouts.
- Insufficient downstream capacity.
- Invalid endpoint configuration.
- Permission or authorization problems.
- Protocol-specific delivery errors.

Do not interpret delivery counts without considering traffic volume. A failure count of 10 has a different operational meaning when the topic publishes 100 messages than when it publishes 10 million.

Where appropriate, calculate a delivery failure ratio:

\[
\text{Failure Ratio} =
\frac{\text{Failed Notifications}}
{\text{Delivered Notifications} + \text{Failed Notifications}}
\times 100
\]

This calculation is meaningful only when the selected metrics represent comparable delivery attempts and the relevant subscription scope is consistent. Filtering and other subscription behavior must be considered separately.

### Filtering health

Filtering metrics help determine whether subscriptions are excluding messages according to their filter policies.

Monitor:

- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsFilteredOut-MessageAttributes`
- `NumberOfNotificationsFilteredOut-MessageBody`

Filtering is not a delivery failure. A filtered notification is intentionally excluded from a subscription based on its configured policy.

Unexpected filtering increases can indicate:

- A producer changed message attributes.
- An event schema changed.
- A filter policy no longer matches the producer's payload.
- A subscription configuration was modified incorrectly.

For example, an order-processing subscription may expect:

```json
{
  "event_type": "order.created",
  "version": 1
}
```

If the producer changes the event type to `orders.created`, the subscription may stop receiving matching events.

Filtering metrics should therefore be interpreted alongside producer schema changes and subscription configuration.

### Dead-letter queue health

SNS subscriptions can use dead-letter queues to retain notifications that cannot be successfully delivered after the configured delivery attempts.

Monitor:

- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`
- The associated SQS dead-letter queue's message count.
- The age of the oldest message in the DLQ.

A rising redrive count indicates delivery problems that require investigation. A failed-to-redrive count indicates that the recovery path itself may be unhealthy.

A DLQ is not a complete recovery strategy. Messages must be inspected, corrected where necessary, and safely replayed.

## Building a CloudWatch Dashboard

CloudWatch dashboards can be created through the AWS Console, AWS CLI, CloudFormation, or Terraform.

For production environments, define dashboards through infrastructure as code so that monitoring configuration is version-controlled and reproducible.

### Dashboard JSON

The following example creates a dashboard with publishing and delivery metrics for an SNS topic.

```json
{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "SNS Message Publishing",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfMessagesPublished",
            "TopicName",
            "order-events"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "SNS Notification Delivery",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "stat": "Sum",
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfNotificationsDelivered",
            "TopicName",
            "order-events"
          ],
          [
            "AWS/SNS",
            "NumberOfNotificationsFailed",
            "TopicName",
            "order-events"
          ]
        ]
      }
    }
  ]
}
```

The example uses a topic-level dimension for illustration. Confirm that the selected metric is available with that dimension in the target account and Region before deployment.

### Create a dashboard using AWS CLI

Save the dashboard definition as `sns-dashboard.json`.

```bash
aws cloudwatch put-dashboard \
  --dashboard-name sns-production-dashboard \
  --dashboard-body file://sns-dashboard.json \
  --region ap-south-1
```

List dashboards:

```bash
aws cloudwatch list-dashboards \
  --dashboard-name-prefix sns-
```

Retrieve a dashboard:

```bash
aws cloudwatch get-dashboard \
  --dashboard-name sns-production-dashboard
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names sns-production-dashboard
```

### Dashboard design recommendations

- Use separate widgets for publishing, delivery, filtering, and DLQ activity.
- Display related metrics together so operators can correlate failures with traffic changes.
- Use consistent periods and statistics when comparing related metrics.
- Include application-level metrics where native SNS metrics cannot show business processing.
- Separate production and non-production dashboards.
- Use clear widget titles and meaningful units.
- Avoid excessive metric dimensions and high-cardinality custom metrics.
- Ensure dashboard Regions match the resources being monitored.

## CloudWatch Alarms for SNS

CloudWatch alarms evaluate metrics against configured thresholds and change state when the evaluation criteria are met.

An alarm can have three primary states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric breached the configured threshold |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough data to evaluate the alarm |

Alarms can trigger actions such as:

- Publishing notifications to an SNS topic.
- Invoking supported automation integrations.
- Triggering incident-management workflows through downstream integrations.

An important distinction is that an SNS monitoring alarm can publish to a separate operational SNS topic. Avoid routing an alarm back through the same failing notification path without an independent fallback.

### Recommended SNS alarms

| Alarm | Metric | Example condition | Severity |
|---|---|---|---|
| High notification failures | `NumberOfNotificationsFailed` | Failures exceed an operational threshold | High |
| Publishing volume drop | `NumberOfMessagesPublished` | Volume falls below expected baseline | Medium or high |
| Unexpected filtering | Filtering metrics | Filtered count exceeds expected behavior | Medium |
| DLQ redrive activity | `NumberOfNotificationsRedrivenToDlq` | Redriven notifications increase | High |
| DLQ redrive failure | `NumberOfNotificationsFailedToRedriveToDlq` | Any failed redrive activity | High |

Thresholds should reflect actual traffic patterns and business impact. A fixed threshold suitable for one topic may be inappropriate for another.

## Creating CloudWatch Alarms

### Alarm for notification delivery failures

The following command creates an alarm when the number of failed notifications exceeds the configured threshold during an evaluation period.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sns-order-events-delivery-failures \
  --alarm-description "SNS notification delivery failures exceeded the threshold" \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

This example assumes that the selected metric is available with the specified dimension.

The alarm requires two breaching datapoints across two evaluation periods before entering the `ALARM` state.

The `--treat-missing-data notBreaching` setting is suitable only when missing data should not be interpreted as a failure. For low-volume topics or expected continuous traffic, missing data may itself indicate a problem.

### Alarm for dead-letter queue redrive failures

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sns-order-events-dlq-redrive-failure \
  --alarm-description "SNS failed to redrive notifications to the configured DLQ" \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailedToRedriveToDlq \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

Validate the metric's dimensions before using this alarm definition. If the metric is unavailable with the specified dimension, use the actual dimensions exposed by CloudWatch.

### Alarm for unexpected publishing volume drops

A publishing-volume alarm can help detect a producer outage or an upstream workflow failure.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sns-order-events-low-publishing-volume \
  --alarm-description "SNS publishing volume is below the expected minimum" \
  --namespace AWS/SNS \
  --metric-name NumberOfMessagesPublished \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 3 \
  --threshold 10 \
  --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

This example assumes that the topic should continuously receive at least 10 messages per five-minute interval. Do not use this threshold for event-driven topics with naturally irregular traffic.

For workloads with variable traffic, consider anomaly detection or a custom expected-volume metric rather than a fixed threshold.

## Alarm Configuration and Evaluation

CloudWatch alarm behavior depends on several configuration parameters.

| Parameter | Purpose | Engineering consideration |
|---|---|---|
| `period` | Duration of each metric evaluation period | Select a period appropriate to traffic and detection requirements |
| `evaluation-periods` | Number of periods evaluated | Controls the observation window |
| `datapoints-to-alarm` | Number of breaching datapoints required | Reduces sensitivity to isolated spikes |
| `threshold` | Numeric boundary for comparison | Base on observed traffic and operational objectives |
| `comparison-operator` | Defines how the metric is compared | Choose according to the failure condition |
| `treat-missing-data` | Defines behavior when metric data is absent | Avoid silently treating unexpected gaps as healthy |
| `alarm-actions` | Actions executed when the alarm enters `ALARM` | Use a reliable notification path |

### Missing data behavior

CloudWatch supports the following missing-data treatments:

| Setting | Behavior |
|---|---|
| `breaching` | Missing data is treated as breaching |
| `notBreaching` | Missing data is treated as healthy |
| `ignore` | Maintains the current alarm state |
| `missing` | Missing data is treated as missing |

Choose the behavior based on workload characteristics.

Examples:

- A continuously active publishing pipeline may treat missing metrics as an operational concern.
- An event-driven topic may legitimately have periods with no messages.
- A delivery-failure alarm may use `notBreaching` when no failures are expected and no data is normal during idle periods.
- A monitoring pipeline may need a separate heartbeat metric to distinguish inactivity from missing telemetry.

Missing metric data should never automatically be interpreted as proof of system health.

## Monitoring SNS Subscription Endpoints

SNS delivers notifications to different endpoint protocols. Each endpoint requires additional monitoring beyond SNS topic metrics.

### SNS to SQS

```mermaid
flowchart LR
    A[Producer] --> B[SNS Topic]
    B --> C[SQS Queue]
    C --> D[Consumer Service]
    D --> E[Business Processing]
```

Monitor both SNS delivery and SQS processing.

| Metric | Namespace | Operational purpose |
|---|---|---|
| `NumberOfNotificationsDelivered` | `AWS/SNS` | Verify SNS delivery activity |
| `ApproximateNumberOfMessagesVisible` | `AWS/SQS` | Detect unprocessed messages |
| `ApproximateAgeOfOldestMessage` | `AWS/SQS` | Detect processing delays |
| `NumberOfMessagesReceived` | `AWS/SQS` | Observe consumer retrieval |
| `NumberOfMessagesDeleted` | `AWS/SQS` | Observe successful queue removal |

A growing queue depth or increasing oldest-message age can indicate consumer saturation or processing failures.

SNS delivery success does not prove that the consumer completed the business operation.

### SNS to Lambda

```mermaid
flowchart LR
    A[Producer] --> B[SNS Topic]
    B --> C[Lambda Function]
    C --> D[Business Logic]
    D --> E[Database or External API]
```

Monitor SNS delivery alongside Lambda metrics.

| Metric | Namespace | Operational purpose |
|---|---|---|
| `Invocations` | `AWS/Lambda` | Observe function execution |
| `Errors` | `AWS/Lambda` | Detect execution failures |
| `Throttles` | `AWS/Lambda` | Detect concurrency or quota constraints |
| `Duration` | `AWS/Lambda` | Observe execution latency |
| `ConcurrentExecutions` | `AWS/Lambda` | Monitor concurrency utilization |

A healthy SNS delivery metric does not guarantee successful Lambda execution.

### SNS to HTTP/S

For HTTP/S subscriptions, monitor:

- Endpoint availability.
- HTTP response status codes.
- Request latency.
- Connection and read timeouts.
- Request validation failures.
- Endpoint capacity.
- Application-level processing errors.

Instrument the endpoint itself. SNS delivery metrics cannot replace application-level observability.

## Custom Metrics for End-to-End Observability

Native SNS metrics provide infrastructure-level visibility. Backend applications should publish custom metrics for business-level behavior.

For a Python service publishing order events, useful metrics include:

```text
sns_publish_attempts_total
sns_publish_success_total
sns_publish_failures_total
sns_publish_latency_seconds
sns_consumer_processing_success_total
sns_consumer_processing_failures_total
sns_consumer_processing_latency_seconds
sns_event_end_to_end_latency_seconds
```

### Python example using Boto3 and CloudWatch metrics

The following example publishes an SNS message and records application-level publish success or failure.

```python
import time
from typing import Any

import boto3
from botocore.exceptions import BotoCoreError, ClientError


class SNSPublisher:
    def __init__(
        self,
        topic_arn: str,
        region_name: str,
        service_name: str,
    ) -> None:
        self.topic_arn = topic_arn
        self.service_name = service_name

        self.sns = boto3.client(
            "sns",
            region_name=region_name,
        )

        self.cloudwatch = boto3.client(
            "cloudwatch",
            region_name=region_name,
        )

    def _publish_metric(
        self,
        metric_name: str,
        value: float,
        unit: str,
    ) -> None:
        self.cloudwatch.put_metric_data(
            Namespace="Backend/SNS",
            MetricData=[
                {
                    "MetricName": metric_name,
                    "Dimensions": [
                        {
                            "Name": "Service",
                            "Value": self.service_name,
                        }
                    ],
                    "Value": value,
                    "Unit": unit,
                }
            ],
        )

    def publish(self, message: str, subject: str) -> dict[str, Any]:
        started_at = time.perf_counter()

        try:
            response = self.sns.publish(
                TopicArn=self.topic_arn,
                Message=message,
                Subject=subject,
            )

            elapsed_ms = (time.perf_counter() - started_at) * 1000

            self._publish_metric(
                "PublishSuccess",
                1,
                "Count",
            )
            self._publish_metric(
                "PublishLatency",
                elapsed_ms,
                "Milliseconds",
            )

            return response

        except (BotoCoreError, ClientError):
            self._publish_metric(
                "PublishFailure",
                1,
                "Count",
            )
            raise
```

Production considerations:

- Grant the application only the required SNS and CloudWatch permissions.
- Use IAM roles rather than static AWS credentials.
- Avoid high-cardinality metric dimensions.
- Do not allow a telemetry failure to silently change the business operation's outcome.
- Consider buffering and batching custom metric publication where appropriate.
- Use structured logs and correlation IDs for individual event diagnosis.
- Avoid recording message bodies or sensitive customer information in metrics.

For high-throughput applications, sending a CloudWatch API request for every published message can introduce latency, API overhead, and additional cost. Use a telemetry batching strategy or an observability agent where appropriate.

## Alarm Notifications and Operational Response

CloudWatch alarms can publish notifications to an operational SNS topic.

```mermaid
sequenceDiagram
    participant CW as CloudWatch Alarm
    participant SNS as Operations SNS Topic
    participant SQS as Alert Queue
    participant Ops as Incident System

    CW->>SNS: Publish alarm notification
    SNS->>SQS: Deliver notification
    SQS->>Ops: Process alert
    Ops-->>SQS: Acknowledge processing
```

A notification topic should be operationally independent from the application topic being monitored.

Recommended practices:

- Use a dedicated SNS topic for operational alerts.
- Restrict publishing permissions to authorized monitoring services and administrators.
- Subscribe appropriate incident-management systems or operations endpoints.
- Monitor the alert-processing path independently.
- Include alarm name, Region, affected resource, threshold, and dashboard link in incident notifications.
- Define runbooks for high-severity alarms.
- Prevent duplicate incident creation through alert deduplication.

### Example alarm notification workflow

When a delivery-failure alarm enters `ALARM`:

1. CloudWatch publishes an alarm notification.
2. The operational SNS topic distributes the notification.
3. An incident-management integration receives the alert.
4. The on-call engineer checks the SNS delivery metrics.
5. The engineer inspects the affected subscription and endpoint.
6. Failed notifications and DLQ messages are investigated.
7. Recovery is performed using an idempotent replay process where required.

## Infrastructure as Code

Monitoring configuration should be version-controlled alongside SNS infrastructure.

Terraform can create CloudWatch alarms and dashboards.

### Terraform alarm example

```hcl
resource "aws_cloudwatch_metric_alarm" "sns_delivery_failures" {
  alarm_name        = "sns-order-events-delivery-failures"
  alarm_description = "SNS notification delivery failures exceeded threshold"

  namespace   = "AWS/SNS"
  metric_name = "NumberOfNotificationsFailed"

  dimensions = {
    TopicName = aws_sns_topic.order_events.name
  }

  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 2
  datapoints_to_alarm = 2

  threshold           = 5
  comparison_operator = "GreaterThanOrEqualToThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}
```

### Terraform dashboard example

```hcl
resource "aws_cloudwatch_dashboard" "sns_production" {
  dashboard_name = "sns-production-dashboard"

  dashboard_body = jsonencode({
    widgets = [
      {
        type   = "metric"
        x      = 0
        y      = 0
        width  = 12
        height = 6

        properties = {
          title  = "SNS Message Publishing"
          region = var.aws_region
          period = 300
          stat   = "Sum"

          metrics = [
            [
              "AWS/SNS",
              "NumberOfMessagesPublished",
              "TopicName",
              aws_sns_topic.order_events.name
            ]
          ]
        }
      },
      {
        type   = "metric"
        x      = 12
        y      = 0
        width  = 12
        height = 6

        properties = {
          title  = "SNS Delivery Failures"
          region = var.aws_region
          period = 300
          stat   = "Sum"

          metrics = [
            [
              "AWS/SNS",
              "NumberOfNotificationsFailed",
              "TopicName",
              aws_sns_topic.order_events.name
            ]
          ]
        }
      }
    ]
  })
}
```

The examples assume the SNS topic and operations alert topic are defined elsewhere in the Terraform configuration.

### Deployment recommendations

- Keep alarm thresholds configurable through variables.
- Use consistent naming conventions across environments.
- Deploy dashboards and alarms through the same CI/CD workflow as infrastructure.
- Validate metric names and dimensions before deployment.
- Use separate monitoring configurations for development, staging, and production.
- Review alarm changes through pull requests.
- Test alarm actions in a non-production environment.
- Ensure the operational SNS topic has appropriate access policies.

## Security Considerations

CloudWatch dashboards and alarms are part of the production control plane and require appropriate access controls.

### IAM permissions

Separate permissions for monitoring and infrastructure administration.

Typical permissions include:

| Operation | Example IAM action |
|---|---|
| Read metric data | `cloudwatch:GetMetricData` |
| Read metric statistics | `cloudwatch:GetMetricStatistics` |
| List metrics | `cloudwatch:ListMetrics` |
| Create or update alarms | `cloudwatch:PutMetricAlarm` |
| Delete alarms | `cloudwatch:DeleteAlarms` |
| Create or update dashboards | `cloudwatch:PutDashboard` |
| Read dashboards | `cloudwatch:GetDashboard` |
| Delete dashboards | `cloudwatch:DeleteDashboards` |

Use least-privilege policies and restrict resource access where supported.

### Dashboard security

- Avoid exposing sensitive operational data to unauthorized users.
- Do not place secrets, access tokens, or customer information in dashboard labels.
- Restrict dashboard modification permissions.
- Review cross-account monitoring permissions.
- Protect alarm action topics with appropriate SNS topic policies.

### Alert-path security

Operational alert topics should have controlled publishers and subscribers.

Use encryption where required by organizational policy, enforce TLS for supported endpoint integrations, and avoid exposing incident notifications through publicly accessible endpoints.

## Reliability and High Availability

Monitoring must remain useful when the application or one of its dependencies fails.

Recommended practices:

- Use a dedicated operational alerting topic.
- Avoid relying exclusively on the application being monitored to publish its own health signals.
- Monitor the alert-delivery path independently.
- Configure alarms for critical downstream dependencies.
- Use multiple signals to distinguish idle workloads from telemetry failures.
- Maintain runbooks for recurring alarm conditions.
- Test recovery procedures, including DLQ inspection and replay.
- Use idempotency to prevent duplicate business operations during replay.

For critical event-driven systems, monitor the complete processing path:

```mermaid
flowchart TD
    A[Application Event Creation] --> B[SNS Publish]
    B --> C[SNS Delivery]
    C --> D[Endpoint Acceptance]
    D --> E[Consumer Processing]
    E --> F[Business Operation Completed]

    A -.-> G[Application Metrics]
    B -.-> H[SNS Metrics]
    C -.-> H
    D -.-> I[Endpoint Metrics]
    E -.-> J[Consumer Metrics]
    F -.-> K[Business Metrics]
```

This layered approach helps isolate whether a failure occurred during event creation, publishing, delivery, endpoint acceptance, or business processing.

## Cost Considerations

CloudWatch monitoring introduces costs through metric ingestion, dashboards, alarms, API requests, and log storage where applicable.

Important considerations:

- Standard AWS service metrics and custom metrics have different pricing models.
- High-cardinality custom metrics can increase metric costs.
- Additional dashboards and alarms can increase monitoring expenses.
- Frequent polling and excessive metric publication can increase API usage.
- Detailed logs and long retention periods increase observability costs.

Cost optimization should not remove metrics required to detect critical failures.

Prefer a small set of high-value operational metrics, meaningful alarm thresholds, and dashboards designed around actual incident-response needs.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Monitoring only `NumberOfMessagesPublished` | Publishing does not prove successful delivery | Monitor publishing and delivery separately |
| Treating filtered messages as failures | Filtering is expected subscription behavior | Monitor filtering as a separate signal |
| Ignoring endpoint metrics | SNS delivery does not prove business processing | Monitor SQS, Lambda, HTTP/S, and application health |
| Using fixed thresholds without traffic analysis | Normal traffic variation creates noisy alarms | Establish workload-specific baselines |
| Treating missing data as healthy everywhere | Monitoring gaps may remain undetected | Select missing-data behavior per workload |
| Ignoring DLQ redrive failures | Recovery may fail even when the original delivery failure is detected | Alarm on failed redrive activity |
| Creating too many alarms | Excessive notifications cause alert fatigue | Alert on actionable conditions |
| Using the application topic for operational alerts | A failure in the application notification path may affect alert delivery | Use a separate operations topic |
| Publishing custom metrics synchronously for every event | Adds latency and API overhead | Batch or buffer telemetry |
| Assuming a dashboard is an alerting mechanism | Dashboards require someone to inspect them | Configure alarms for actionable conditions |
| Ignoring alarm actions during deployment | An alarm may exist without a working notification path | Test the complete notification workflow |
| Replaying DLQ messages without idempotency | Duplicate events can trigger repeated business operations | Use stable event IDs and idempotent consumers |

## Production Monitoring Checklist

### SNS publishing

- [ ] Publishing volume is visible.
- [ ] Application publishing failures are instrumented.
- [ ] Publish latency and retry behavior are monitored.
- [ ] Unexpected traffic drops can be detected.

### SNS delivery

- [ ] Notification delivery and failure metrics are monitored.
- [ ] Subscription-level dimensions are validated where required.
- [ ] Filtering metrics are monitored separately.
- [ ] Endpoint-specific metrics are available.

### Dead-letter queues

- [ ] Redrive activity is monitored.
- [ ] Failed-to-redrive activity has an alarm.
- [ ] DLQ message count and oldest-message age are monitored.
- [ ] Replay procedures are documented and tested.

### CloudWatch dashboards and alarms

- [ ] Production dashboards are version-controlled.
- [ ] Alarm thresholds are based on workload behavior.
- [ ] Missing-data treatment is explicitly configured.
- [ ] Alarm actions reach the operational notification system.
- [ ] Alert delivery is tested independently.
- [ ] Runbooks exist for high-severity alarms.

### Security and operations

- [ ] IAM permissions follow least privilege.
- [ ] Operational alert topics have restricted access.
- [ ] Sensitive data is excluded from metrics and alert payloads.
- [ ] Monitoring costs and metric cardinality are reviewed.
- [ ] Monitoring configuration is deployed through CI/CD.

## Key Takeaways

- CloudWatch dashboards provide visibility into SNS publishing, delivery, filtering, and dead-letter queue activity.
- SNS delivery metrics must be combined with SQS, Lambda, HTTP/S, and application metrics to establish end-to-end health.
- Alarm thresholds and missing-data behavior must reflect actual workload characteristics.
- Operational alerts should use a dedicated, independently monitored notification path.
- Production dashboards, alarms, and recovery procedures should be version-controlled, tested, and maintained as infrastructure.