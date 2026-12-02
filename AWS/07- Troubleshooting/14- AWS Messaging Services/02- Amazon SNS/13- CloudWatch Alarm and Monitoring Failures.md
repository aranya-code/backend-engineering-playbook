# 13- CloudWatch Alarm and Monitoring Failures

## Overview

Amazon SNS integrates with Amazon CloudWatch to expose operational metrics, support alarm notifications, and provide visibility into message publishing and delivery behavior.

Monitoring failures can be as disruptive as messaging failures. A topic may continue accepting messages while subscribers stop receiving them, delivery latency increases, or consumers accumulate backlogs without triggering an operational alert.

Common monitoring problems include:

- CloudWatch alarms remaining in `INSUFFICIENT_DATA`.
- Alarms not transitioning to `ALARM` when expected.
- Missing SNS metrics or unexpected metric dimensions.
- Alarm actions not delivering notifications.
- SNS delivery failures going unnoticed.
- Incorrect thresholds causing false positives or missed incidents.
- Missing dashboards and insufficient operational visibility.

A reliable monitoring strategy must cover the complete messaging lifecycle:

1. Publisher activity and publish failures.
2. SNS subscription delivery.
3. Destination availability.
4. Consumer processing.
5. Dead-letter queues and message backlogs.
6. Alarm notification delivery.

CloudWatch metrics alone do not establish that business events were successfully processed. Application-level instrumentation and destination-specific monitoring are necessary.

## Understanding SNS and CloudWatch Monitoring

CloudWatch collects metrics emitted by AWS services and applications. SNS publishes service metrics that can be used to build dashboards and configure alarms.

An SNS topic can distribute messages successfully at the service level while a downstream application experiences failures.

For example:

- SNS accepts messages from a publisher.
- An SQS subscription receives messages.
- The consumer service is unavailable.
- SQS messages accumulate.
- SNS metrics may show successful delivery even though business processing is delayed.

This is why monitoring must distinguish delivery from processing.

### Monitoring architecture

```mermaid
flowchart TD
    A[Backend Publisher] --> B[SNS Topic]
    B --> C[SQS Subscription]
    B --> D[Lambda Subscription]
    B --> E[HTTP/S Subscription]

    B --> F[CloudWatch SNS Metrics]
    C --> G[CloudWatch SQS Metrics]
    D --> H[CloudWatch Lambda Metrics]
    E --> I[SNS Delivery Status Logs]

    F --> J[CloudWatch Alarms]
    G --> J
    H --> J
    I --> K[CloudWatch Logs Metrics and Alarms]

    J --> L[Alarm Notification Topic]
    L --> M[Operations Email or Incident System]
```

Each component provides a different operational signal.

| Component | Monitoring responsibility |
|---|---|
| SNS topic | Publish activity and subscription delivery behavior |
| SQS queue | Message backlog, age, visibility, and deletion behavior |
| Lambda | Invocation errors, throttles, duration, and concurrency |
| HTTP/S endpoint | Delivery status, latency, and endpoint failures |
| Application | Business processing success, duplicate events, and failures |
| CloudWatch | Metrics, dashboards, alarms, and logs |
| Alarm notification topic | Delivering operational notifications |

## SNS CloudWatch Metrics

SNS publishes metrics to the `AWS/SNS` namespace.

The metrics help identify publishing and delivery behavior.

### Important SNS metrics

| Metric | Meaning | Operational use |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic | Detect publishing activity and unexpected drops |
| `NumberOfNotificationsDelivered` | Number of notifications successfully delivered to subscribed endpoints | Monitor successful delivery |
| `NumberOfNotificationsFailed` | Number of notifications that SNS failed to deliver | Detect subscription delivery failures |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out by subscription filter policies | Understand filtering behavior |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Notifications filtered because required message attributes were absent | Detect publisher contract problems |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Notifications filtered because message attributes were invalid | Detect attribute configuration issues |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered by message body filter policies | Diagnose body-filter behavior |
| `PublishSize` | Published message size | Monitor message payload growth |
| `SMSSuccessRate` | Successful SMS delivery rate | Monitor SMS delivery where applicable |
| `SMSMonthToDateSpentUSD` | Month-to-date SMS spending | Monitor SMS costs |
| `SMSMonthToDateDeliveredCount` | Month-to-date SMS delivery count | Track SMS delivery volume |

Metric availability depends on topic type, subscription protocol, and service behavior. Some metrics are emitted only when the corresponding activity occurs.

Do not assume every metric is continuously available for every topic.

### Metric dimensions

SNS metrics can be published with dimensions such as:

- `TopicName`
- `Application`
- `Country`
- `Platform`

The applicable dimensions depend on the metric and SNS feature.

For topic-level monitoring, use the `TopicName` dimension when supported.

A common alarm failure occurs when the metric is queried using an incorrect dimension combination. CloudWatch treats different dimension combinations as different metric identities.

For example, a metric queried with `TopicName=orders-events` is not interchangeable with the same metric queried without dimensions.

Inspect the available metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --region ap-south-1
```

Inspect a specific topic metric:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time 2026-11-24T00:00:00Z \
    --end-time 2026-11-24T01:00:00Z \
    --period 300 \
    --statistics Sum \
    --region ap-south-1
```

Use a time range that contains actual traffic. An empty result does not necessarily indicate a monitoring failure.

## Understanding CloudWatch Alarm States

CloudWatch alarms evaluate metric data against configured thresholds.

An alarm can have three primary states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric breached the configured threshold |
| `INSUFFICIENT_DATA` | CloudWatch does not have enough data to evaluate the alarm |

An alarm can also be configured with different missing-data treatment.

### Why alarms enter INSUFFICIENT_DATA

Common causes include:

- The topic has not emitted the metric recently.
- The metric name is incorrect.
- The namespace is incorrect.
- The dimension combination does not match the emitted metric.
- The selected region is incorrect.
- The alarm period is inappropriate.
- The metric is sparse or activity-dependent.
- The alarm was created before the metric had data.

For example, an alarm monitoring `NumberOfNotificationsFailed` may not receive data during periods when no delivery failures occur.

Depending on the metric and missing-data configuration, the alarm may enter `INSUFFICIENT_DATA` rather than remaining in `OK`.

### Inspect alarm state

```bash
aws cloudwatch describe-alarms \
    --alarm-names orders-sns-delivery-failures \
    --region ap-south-1
```

Inspect alarm history:

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name orders-sns-delivery-failures \
    --history-item-type StateUpdate \
    --max-records 20 \
    --region ap-south-1
```

Review:

- Metric namespace.
- Metric name.
- Dimensions.
- Statistic.
- Period.
- Evaluation periods.
- Threshold.
- Comparison operator.
- Missing-data treatment.
- Alarm actions.

## Diagnosing Missing SNS Metrics

Missing metrics are frequently caused by incorrect metric configuration rather than a CloudWatch outage.

### Verify the namespace

SNS metrics use:

```text
AWS/SNS
```

A typo or custom namespace can cause an alarm to query a metric that SNS never publishes.

### Verify the region

CloudWatch metrics are regional.

A topic in `ap-south-1` must be monitored through CloudWatch in the same region unless the architecture explicitly aggregates metrics across regions.

Check the region:

```bash
aws configure get region
```

Specify it explicitly when querying:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --region ap-south-1
```

### Verify metric dimensions

List available metrics before creating or modifying alarms:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --region ap-south-1
```

A dimension mismatch can produce an empty metric graph even when SNS is publishing data.

### Verify statistic and period

SNS metrics are generally operational counters. Use `Sum` when measuring total events over a period.

For example:

- `Sum` for total messages published.
- `Sum` for total notifications delivered.
- `Sum` for total notifications failed.
- `Average` for rate-like or percentage metrics where appropriate.

Do not use `Maximum` or `Minimum` without understanding the metric's semantics.

The period must also align with the expected traffic volume and evaluation requirements.

## Monitoring SNS Publishing Failures

`NumberOfMessagesPublished` measures messages successfully published to an SNS topic.

A successful `Publish` API response means SNS accepted the message. It does not prove subscriber delivery or business processing.

SNS publishing failures can originate from:

- IAM authorization errors.
- Invalid topic ARNs.
- Deleted topics.
- KMS authorization failures.
- Invalid message parameters.
- Region or account mismatches.
- Application-side exceptions.
- SDK timeouts and retry exhaustion.

### Application-level publisher metrics

Instrument publisher applications to record attempted and successful publishing operations.

For example, a Python publisher can emit structured logs and application metrics:

```python
import json
import logging
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sns = boto3.client("sns")


def publish_event(topic_arn: str, event: dict) -> str:
    started_at = time.monotonic()

    try:
        response = sns.publish(
            TopicArn=topic_arn,
            Message=json.dumps(event),
        )

        logger.info(
            "SNS publish succeeded",
            extra={
                "event_id": event["event_id"],
                "sns_message_id": response["MessageId"],
                "duration_seconds": time.monotonic() - started_at,
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        logger.exception(
            "SNS publish failed",
            extra={"event_id": event["event_id"]},
        )
        raise
```

In production, publish success and failure counters should be exported through an application metrics system such as CloudWatch Embedded Metric Format, OpenTelemetry, or a Prometheus-compatible pipeline.

Avoid logging complete sensitive event payloads.

### Important distinction

Do not create an alarm based only on `NumberOfMessagesPublished` being zero unless zero publishing activity is actually abnormal.

A service that publishes only when business events occur may legitimately have long periods without messages.

For scheduled or continuous workloads, compare publishing activity against expected traffic and business schedules.

## Monitoring SNS Delivery Failures

`NumberOfNotificationsFailed` is useful for detecting SNS subscription delivery failures.

However, it does not provide a complete view of downstream application processing.

Consider SNS-to-SQS:

1. SNS publishes a message to SQS.
2. SQS accepts the message.
3. SNS records successful delivery.
4. The consumer application fails to process the message.
5. The message remains in SQS or eventually moves to its DLQ.

SNS delivery can be healthy while the application is failing.

For this reason, monitor destination metrics independently.

### Enable delivery status logging

SNS supports delivery status logging for certain protocols.

For HTTP/S subscriptions, relevant topic attributes include:

- `HTTPSuccessFeedbackRoleArn`
- `HTTPFailureFeedbackRoleArn`
- `HTTPSuccessFeedbackSampleRate`

For Lambda and SQS subscriptions, corresponding feedback role attributes are available for supported delivery logging configurations.

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN"
```

Delivery status logging can provide details about successful and failed delivery attempts.

The IAM role used for logging must have the required CloudWatch Logs permissions and a trust policy that permits SNS to assume it.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Example permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

For production, scope permissions to the required log groups and resources where supported.

Delivery logging provides diagnostic evidence, but it does not replace application-level observability.

## Monitoring SQS Subscribers

For SNS-to-SQS architectures, monitor both SNS delivery and SQS consumption.

Important SQS metrics include:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting for delivery |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages deleted after processing |

### Backlog monitoring

A growing visible-message count can indicate:

- Consumer service outage.
- Insufficient worker concurrency.
- Slow database queries.
- Downstream API latency.
- Processing failures.
- Incorrect visibility timeout.
- Poison messages.

Monitor the age of the oldest message as well as the visible count.

A backlog of 10,000 messages may be acceptable for a high-throughput batch system but critical for a payment workflow with a strict processing SLA.

### SQS backlog alarm example

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-queue-backlog \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-events \
    --statistic Average \
    --period 300 \
    --evaluation-periods 2 \
    --threshold 1000 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --treat-missing-data notBreaching \
    --region ap-south-1
```

The threshold is workload-specific. Use a threshold that reflects processing capacity and acceptable queue delay.

For operationally sensitive systems, combine backlog count with oldest-message age.

## Monitoring Lambda Subscribers

For SNS-to-Lambda integrations, SNS delivery success and Lambda execution success are separate concerns.

SNS invokes Lambda asynchronously. Once Lambda accepts the invocation, Lambda manages asynchronous execution and retry behavior.

Monitor these Lambda metrics:

| Metric | Purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed executions |
| `Throttles` | Invocations rejected due to concurrency limits |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Current concurrent execution count |
| `AsyncEventsDropped` | Events discarded after asynchronous processing limits or failures |
| `AsyncEventAge` | Age of events waiting for asynchronous processing |

Use the `AWS/Lambda` namespace and the appropriate function dimensions.

Example Lambda error alarm:

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-lambda-errors \
    --namespace AWS/Lambda \
    --metric-name Errors \
    --dimensions Name=FunctionName,Value=orders-event-handler \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --treat-missing-data notBreaching \
    --region ap-south-1
```

A zero-error threshold detects any reported error in the evaluation period. For low-volume functions, account for sparse metric publication and alarm evaluation behavior.

Configure Lambda asynchronous failure destinations or DLQs where appropriate. Monitor their delivery and processing behavior independently.

## Monitoring HTTP/S Subscribers

For HTTP/S subscriptions, monitor delivery status logs and endpoint application metrics.

Relevant failure causes include:

- DNS resolution failures.
- TCP connection failures.
- TLS certificate problems.
- Load balancer errors.
- WAF restrictions.
- HTTP timeout.
- Retryable HTTP response codes.
- Endpoint overload.
- Application exceptions.

Monitor:

- SNS delivery failures.
- Endpoint request rate.
- HTTP status codes.
- Request latency.
- Application error rate.
- Database connection saturation.
- Internal queue backlog.

A successful HTTP acknowledgment means the endpoint accepted the notification according to its HTTP response. It does not prove that downstream asynchronous business processing completed.

The endpoint should acknowledge only after durable acceptance, such as committing an inbox record or successfully enqueueing the event.

## Creating SNS CloudWatch Alarms

CloudWatch alarms evaluate metrics and invoke configured actions when their state changes.

The following example creates an alarm for SNS delivery failures.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-sns-delivery-failures \
    --alarm-description "Detect SNS subscription delivery failures" \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value=orders-events \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --treat-missing-data notBreaching \
    --region ap-south-1
```

Before using this configuration:

- Confirm that the metric is emitted for the topic and subscription types being monitored.
- Confirm that the dimension combination matches the available metric.
- Verify that the alarm notification topic exists.
- Ensure the alarm has permission to publish to the notification topic.
- Test the alarm notification path.

### Alarm configuration reference

| Parameter | Purpose |
|---|---|
| `--namespace` | Metric namespace |
| `--metric-name` | Metric to monitor |
| `--dimensions` | Metric identity |
| `--statistic` | Aggregation method |
| `--period` | Evaluation interval |
| `--evaluation-periods` | Number of periods considered |
| `--datapoints-to-alarm` | Number of breaching datapoints required |
| `--threshold` | Metric threshold |
| `--comparison-operator` | Threshold comparison |
| `--alarm-actions` | Action executed when the alarm enters `ALARM` |
| `--treat-missing-data` | Missing-data evaluation behavior |

### Missing-data strategies

CloudWatch supports several missing-data treatments.

| Setting | Behavior | Typical use |
|---|---|---|
| `notBreaching` | Treat missing data as within threshold | Sparse failure metrics where no failures are expected |
| `breaching` | Treat missing data as threshold breach | Workloads where missing telemetry itself indicates failure |
| `ignore` | Maintain the current alarm state | Avoid state changes from temporary gaps |
| `missing` | Treat missing data as missing | Allow CloudWatch to determine whether the alarm enters `INSUFFICIENT_DATA` |

Do not use `notBreaching` universally. It can hide telemetry outages if the absence of data should itself trigger investigation.

For sparse metrics, select missing-data treatment based on the operational meaning of missing measurements.

## Alarm Notification Failures

An alarm can correctly transition to `ALARM` while the notification is never received.

The notification path is independent of the monitored metric.

A typical alarm notification flow is:

```mermaid
sequenceDiagram
    participant CW as CloudWatch Alarm
    participant SNS as Alarm SNS Topic
    participant S as Subscriber
    participant O as Operations Team

    CW->>SNS: Publish alarm notification
    SNS->>S: Deliver notification
    S-->>SNS: Acknowledge delivery
    S->>O: Send email or incident notification
```

Failures can occur at each stage.

### Common causes

- Alarm action references the wrong SNS topic ARN.
- Alarm and notification topic are in different unsupported regions.
- Notification topic was deleted.
- CloudWatch lacks permission to publish to a customer-managed notification topic.
- Email subscription is unconfirmed.
- HTTP/S endpoint is unavailable.
- Notification subscriber has incorrect permissions.
- The alarm has actions disabled.
- The alarm is already in `ALARM` and no new state transition occurs.

### Inspect alarm actions

```bash
aws cloudwatch describe-alarms \
    --alarm-names orders-sns-delivery-failures \
    --region ap-south-1
```

Verify:

- `AlarmActions`
- `OKActions`
- `InsufficientDataActions`
- `ActionsEnabled`
- Current state
- State transition history

### Verify the notification topic

```bash
aws sns get-topic-attributes \
    --topic-arn "$ALARM_TOPIC_ARN"
```

Check subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$ALARM_TOPIC_ARN"
```

For email subscriptions, verify that the confirmation process has completed.

For HTTP/S subscriptions, verify endpoint availability and subscription confirmation.

### Topic policy for CloudWatch alarms

A customer-managed SNS topic policy may need to authorize CloudWatch to publish notifications.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudWatchAlarms",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudwatch.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:operations-alerts",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

For stronger restriction, use an appropriate source ARN condition for the alarm resources in the account and region. Validate the supported condition context for the specific CloudWatch integration.

Do not grant unrestricted publishing access to the notification topic.

## Testing CloudWatch Alarm Notifications

A monitoring system should be tested deliberately rather than waiting for a real production failure.

### Set an alarm state for testing

CloudWatch supports setting an alarm state for testing purposes:

```bash
aws cloudwatch set-alarm-state \
    --alarm-name orders-sns-delivery-failures \
    --state-value ALARM \
    --state-reason "Testing alarm notification delivery" \
    --region ap-south-1
```

This operation changes the alarm state temporarily and can invoke configured actions.

It does not create a real metric breach. CloudWatch's next evaluation can replace the manually set state based on metric data.

Use a dedicated test alarm or an approved maintenance window to avoid triggering unnecessary production incidents.

### Validate the full notification path

Test each stage:

1. Alarm enters the expected state.
2. Alarm action is enabled.
3. CloudWatch can publish to the notification topic.
4. SNS accepts the notification.
5. The notification subscription is confirmed.
6. The destination receives the notification.
7. The incident-management workflow records the alert.
8. Operators can identify the affected topic and service.

A test that verifies only the alarm state is incomplete.

## Composite Alarms and Metric Math

Large systems can generate excessive alerts when multiple related metrics breach thresholds.

CloudWatch supports metric math and composite alarms to reduce alert noise.

### Composite alarm example

A service-level alarm can combine an SNS delivery failure alarm and a consumer backlog alarm.

```bash
aws cloudwatch put-composite-alarm \
    --alarm-name orders-messaging-health \
    --alarm-description "Combined messaging health alarm" \
    --alarm-rule \
        "ALARM(orders-sns-delivery-failures) OR ALARM(orders-queue-backlog)" \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region ap-south-1
```

This provides one higher-level alert when either underlying alarm indicates a problem.

Composite alarms do not replace the individual alarms. Keep the underlying metrics and alarm history available for diagnosis.

### Metric math considerations

Metric math can help calculate:

- Delivery failure ratios.
- Publish-to-delivery differences.
- Consumer throughput.
- Backlog growth.
- Error rates.

For example, a failure ratio can be calculated from failed and attempted deliveries when the required metrics are available and have compatible dimensions and periods.

Be careful when combining sparse metrics. Missing values, different publication intervals, and incompatible dimensions can produce misleading results.

## CloudWatch Dashboards

Dashboards provide a consolidated view of messaging health.

A useful SNS dashboard should include:

| Dashboard section | Metrics or signals |
|---|---|
| Publishing | Messages published and application publish failures |
| Delivery | Notifications delivered and failed |
| Filtering | Notifications filtered out |
| SQS consumers | Visible messages and oldest message age |
| Lambda consumers | Errors, throttles, duration, and async event age |
| HTTP/S endpoints | Delivery failures and endpoint latency |
| Dead-letter queues | Visible messages and oldest message age |
| Business processing | Successfully processed events and application failures |

Example dashboard widget:

```json
{
  "type": "metric",
  "width": 12,
  "height": 6,
  "properties": {
    "title": "SNS Published Messages",
    "view": "timeSeries",
    "region": "ap-south-1",
    "metrics": [
      [
        "AWS/SNS",
        "NumberOfMessagesPublished",
        "TopicName",
        "orders-events",
        {
          "stat": "Sum",
          "period": 300
        }
      ]
    ]
  }
}
```

Create or update the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name orders-messaging-health \
    --dashboard-body file://dashboard.json \
    --region ap-south-1
```

Use consistent dashboard naming and include service ownership information.

## Infrastructure as Code for Monitoring

Define alarms and notification infrastructure through Terraform to make monitoring reproducible.

### Terraform SNS delivery alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "sns_delivery_failures" {
  alarm_name        = "orders-sns-delivery-failures"
  alarm_description = "SNS delivery failures for orders events"

  namespace   = "AWS/SNS"
  metric_name = "NumberOfNotificationsFailed"

  dimensions = {
    TopicName = aws_sns_topic.orders.name
  }

  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 1
  datapoints_to_alarm = 1

  threshold           = 0
  comparison_operator = "GreaterThanThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.operations_alerts.arn
  ]
}
```

### Terraform alarm notification topic

```hcl
resource "aws_sns_topic" "operations_alerts" {
  name = "operations-alerts"
}

resource "aws_sns_topic_subscription" "operations_email" {
  topic_arn = aws_sns_topic.operations_alerts.arn
  protocol  = "email"
  endpoint  = "operations@example.com"
}
```

The email subscription requires confirmation before notifications can be delivered.

The email address is an example configuration value. Use an approved operational distribution address.

### Deployment considerations

- Deploy alarm topics before alarms that reference them.
- Confirm notification subscriptions after deployment.
- Validate metric dimensions against emitted metrics.
- Keep alarm thresholds environment-specific.
- Avoid creating duplicate alarms across deployment pipelines.
- Use Terraform state and code review for monitoring changes.
- Test alarm notifications in a non-production environment.
- Ensure alarm actions are enabled after deployment.

## Application-Level Monitoring

AWS service metrics cannot determine whether the business operation represented by a message completed successfully.

For example, SNS may successfully deliver an `order.created` event to SQS while the consumer fails to update the order database.

Instrument business processing separately.

Useful application metrics include:

| Metric | Purpose |
|---|---|
| `events_received_total` | Total events received by the consumer |
| `events_processed_total` | Successfully processed events |
| `events_failed_total` | Processing failures |
| `events_duplicate_total` | Duplicate events ignored |
| `event_processing_duration_seconds` | Processing latency |
| `event_validation_failures_total` | Invalid event payloads |
| `consumer_retry_total` | Consumer retry volume |
| `outbox_unpublished_events` | Events waiting to be published |

Use stable dimensions such as:

- Service name.
- Environment.
- Event type.
- Consumer name.

Avoid using event IDs, customer IDs, order IDs, or request IDs as CloudWatch metric dimensions. High-cardinality dimensions can create excessive metric volume and cost.

Keep high-cardinality identifiers in structured logs and traces instead.

### Correlation and tracing

Include the following fields in structured logs:

- `event_id`
- `correlation_id`
- `sns_message_id`
- `consumer_name`
- `event_type`
- `processing_status`
- `duration_ms`

This makes it possible to trace an event from publisher to subscriber without relying exclusively on CloudWatch service metrics.

## Operational Troubleshooting Runbook

Use this procedure when SNS monitoring or alarm notifications fail.

### Alarm remains in INSUFFICIENT_DATA

1. Verify the metric namespace and name.
2. Verify the region.
3. Verify all metric dimensions.
4. Confirm the metric is emitted for the topic.
5. Check the selected time range.
6. Review the period and statistic.
7. Review missing-data treatment.
8. Inspect alarm history.

### Alarm does not trigger

1. Query the underlying metric directly.
2. Confirm that the metric exceeds the configured threshold.
3. Verify evaluation periods and datapoints-to-alarm.
4. Check the comparison operator.
5. Verify that the alarm is enabled.
6. Inspect alarm history for state transitions.
7. Check whether the alarm was already in `ALARM`.

### Alarm triggers but no notification arrives

1. Inspect `AlarmActions`.
2. Confirm that the notification topic exists.
3. Verify the SNS topic policy.
4. Confirm that the subscription is active.
5. Inspect SNS delivery status logs where available.
6. Verify the destination endpoint.
7. Test the notification path using a dedicated test alarm.

### SNS delivery alarm does not detect consumer failures

1. Verify whether SNS successfully delivered to the destination.
2. Inspect destination-specific metrics.
3. Check SQS backlog and oldest-message age.
4. Inspect Lambda execution errors and throttles.
5. Review HTTP/S application logs.
6. Add business-level processing metrics.
7. Configure consumer DLQs and recovery alerts.

### Monitoring stops unexpectedly

1. Check recent infrastructure deployments.
2. Inspect CloudTrail for topic or alarm changes.
3. Verify that notification subscriptions remain confirmed.
4. Check whether IAM or KMS policies changed.
5. Verify CloudWatch logging roles.
6. Confirm that dashboards and alarms still reference valid resources.
7. Test the complete alerting path.

## Common Mistakes

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Monitoring only SNS publishing metrics | Messages can be accepted while subscriber processing fails | Monitor destination and application metrics |
| Using incorrect metric dimensions | CloudWatch queries a different metric identity | Inspect emitted dimensions before creating alarms |
| Assuming missing data means zero failures | Missing telemetry may indicate an instrumentation problem | Choose missing-data treatment deliberately |
| Using an overly sensitive threshold | Normal traffic variation triggers alerts | Set thresholds based on workload behavior and SLAs |
| Monitoring only queue message count | A small backlog can still contain very old messages | Monitor oldest-message age as well |
| Assuming alarm state proves notification delivery | Alarm actions can fail independently | Test the notification path end to end |
| Ignoring subscription confirmation | Email or HTTP/S notifications may never be delivered | Verify subscription status |
| Using high-cardinality metric dimensions | Increases cost and makes monitoring harder to manage | Keep identifiers in logs and traces |
| Assuming SNS delivery means business processing succeeded | Delivery acknowledgment and business completion are different | Instrument consumer processing |
| Testing only with manually changed alarm state | Does not validate actual metric evaluation | Test both metric breaches and notification delivery |
| Relying on one notification channel | A failed notification destination can hide incidents | Use an independently monitored escalation path |
| Ignoring alarm history | State transitions and action failures become harder to diagnose | Retain and inspect alarm history during incidents |

## Production Best Practices

### Define service-level indicators

Measure the outcomes that matter to the business:

- Percentage of published events successfully processed.
- End-to-end event processing latency.
- Oldest unprocessed event age.
- Consumer failure rate.
- Dead-letter queue growth.
- Event publication delay.

SNS delivery success is an infrastructure signal, not a complete business SLI.

### Build layered alarms

Use separate alarms for:

- SNS delivery failures.
- Publisher errors.
- SQS backlog and message age.
- Lambda execution failures and throttles.
- HTTP/S endpoint failures.
- Dead-letter queue activity.
- Application processing failures.

Use composite alarms where multiple signals should represent a single service-level incident.

### Avoid alert fatigue

- Alert on actionable conditions.
- Use appropriate evaluation periods.
- Distinguish warning thresholds from critical thresholds.
- Use composite alarms for related failures.
- Suppress known maintenance noise through controlled operational procedures.
- Assign clear ownership to each alarm.

### Secure monitoring infrastructure

- Use least-privilege IAM policies.
- Restrict SNS notification topic publishing permissions.
- Protect dashboards and logs from unauthorized access.
- Avoid exposing sensitive event payloads in logs.
- Encrypt log groups where required.
- Retain operational logs according to compliance and incident-response requirements.

### Control monitoring costs

CloudWatch costs can increase through:

- Custom metrics.
- High-cardinality metric dimensions.
- Excessive log ingestion.
- High-resolution metrics.
- Large numbers of alarms.
- Frequent dashboard queries.
- Excessive delivery status logging.

Use sampling where supported, retain only useful telemetry, and avoid creating metrics for every individual event.

### Test monitoring continuously

Include monitoring validation in deployment and operational testing:

- Verify metric publication.
- Verify alarm configuration.
- Verify notification delivery.
- Verify subscription confirmation.
- Test DLQ alarms.
- Test missing-data behavior.
- Test recovery after a simulated subscriber outage.

Monitoring should be treated as production infrastructure, not an optional dashboard added after deployment.

## Key Takeaways

- SNS CloudWatch metrics describe publishing and delivery behavior, but they do not prove successful downstream business processing.
- Incorrect namespaces, regions, dimensions, statistics, and missing-data settings are common causes of ineffective alarms.
- Monitor SNS, destination services, and application processing independently to identify failures across the complete messaging lifecycle.
- An alarm entering `ALARM` does not guarantee that its SNS notification reaches the operations team; validate the notification path end to end.
- Use layered alarms, application-level metrics, structured logs, and tested recovery procedures to maintain reliable production observability.