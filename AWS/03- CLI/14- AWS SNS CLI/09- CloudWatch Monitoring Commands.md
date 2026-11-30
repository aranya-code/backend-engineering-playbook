# 09- CloudWatch Monitoring Commands

## Overview

Amazon CloudWatch provides monitoring and observability for Amazon Simple Notification Service (SNS). It collects SNS metrics, supports dashboards and alarms, and integrates with notification workflows for operational alerting.

SNS monitoring is essential in event-driven backend architectures because successful message publication does not necessarily mean successful downstream processing. A producer can publish successfully while an endpoint is unavailable, an SQS queue accumulates messages, or a Lambda consumer repeatedly fails.

This document covers AWS CLI commands for inspecting SNS metrics, creating CloudWatch alarms, querying metric data, configuring dashboards, and monitoring delivery failures.

## SNS Monitoring Architecture

SNS monitoring should cover both the messaging layer and downstream processing components.

```mermaid
flowchart TD
    P[Backend Producer] --> SNS[SNS Topic]
    SNS --> S1[SQS Subscription]
    SNS --> S2[Lambda Subscription]
    SNS --> S3[HTTPS Subscription]

    SNS --> CW[CloudWatch Metrics]
    CW --> A[CloudWatch Alarms]
    A --> ALERT[SNS Alert Topic]
    ALERT --> OPS[Operations Team]

    S1 --> SQSM[SQS Metrics]
    S2 --> LAM[Lambda Metrics]
    S3 --> DL[Delivery Failure Metrics]

    SQSM --> DASH[CloudWatch Dashboard]
    LAM --> DASH
    DL --> DASH
    CW --> DASH
```

Monitor the complete event-processing lifecycle:

- Publication success and volume.
- Subscription delivery success and failures.
- Messages filtered out by subscription policies.
- Downstream SQS queue depth and message age.
- Lambda invocation errors, throttling, and duration.
- Application-level processing failures and event completion.

## Prerequisites

Configure AWS CLI:

```bash
aws configure
```

Define the monitoring variables:

```bash
export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="123456789012"
export TOPIC_NAME="backend-events"

export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${AWS_ACCOUNT_ID}:${TOPIC_NAME}"
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

Verify that the topic exists:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

## SNS CloudWatch Metrics

SNS publishes metrics to the `AWS/SNS` CloudWatch namespace.

Important metrics include:

| Metric | Meaning | Operational use |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic | Publication volume and traffic trends |
| `NumberOfNotificationsDelivered` | Number of successful notification deliveries | Delivery throughput |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries | Delivery reliability |
| `NumberOfNotificationsFilteredOut` | Number of notifications excluded by subscription filtering | Routing behavior |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Notifications filtered because of invalid or missing attributes | Producer and filter-policy diagnostics |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Notifications filtered because required message attributes were absent | Producer contract validation |
| `NumberOfNotificationsRedrivenToDlq` | Notifications redriven to a subscription DLQ | Failed delivery recovery |
| `NumberOfNotificationsFailedToRedriveToDlq` | Failed attempts to redrive notifications to a DLQ | DLQ delivery reliability |

Metric availability depends on the SNS feature and subscription configuration. Some metrics are emitted only for applicable protocols or features.

SNS metrics are generally published at one-minute intervals. CloudWatch metric data can be delayed, so avoid treating a single missing datapoint as proof that the topic is inactive.

## List Available SNS Metrics

Use `list-metrics` to discover metrics currently available for a topic.

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --region "$AWS_REGION"
```

Filter by metric name:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --region "$AWS_REGION"
```

Filter by topic dimension:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --region "$AWS_REGION"
```

List failed notification metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --region "$AWS_REGION"
```

`list-metrics` returns metrics with recent data. A metric that has not emitted data recently might not appear in the results.

## Retrieve SNS Metric Statistics

Use `get-metric-statistics` to retrieve aggregated metric data over a specified period.

### Published Messages

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

This retrieves five-minute publication totals for the previous hour.

### Successful Deliveries

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsDelivered \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

### Failed Deliveries

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

### Filtered Notifications

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFilteredOut \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

Filtered messages are not necessarily failures. A message excluded by a subscription filter policy is behaving as configured.

### Important Metric Interpretation

| Metric type | Recommended statistic | Reason |
|---|---|---|
| Message counts | `Sum` | Measures total activity in the interval |
| Delivery failures | `Sum` | Measures total failures |
| Delivery latency | `Average`, `Maximum`, or percentile where supported | Measures delay characteristics |
| Queue depth | `Average` or `Maximum` | Measures backlog |
| Lambda duration | `Average` or percentile | Measures processing latency |

Use `Sum` for count metrics. Using `Average` for message counts can obscure actual traffic and failure volumes.

## Query Metrics with GetMetricData

`get-metric-data` supports querying multiple metrics in one request and is generally more suitable for operational dashboards and automation.

### Retrieve Multiple SNS Metrics

```bash
aws cloudwatch get-metric-data \
    --metric-data-queries '[
      {
        "Id": "published",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SNS",
            "MetricName": "NumberOfMessagesPublished",
            "Dimensions": [
              {
                "Name": "TopicName",
                "Value": "backend-events"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      },
      {
        "Id": "delivered",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SNS",
            "MetricName": "NumberOfNotificationsDelivered",
            "Dimensions": [
              {
                "Name": "TopicName",
                "Value": "backend-events"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      },
      {
        "Id": "failed",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SNS",
            "MetricName": "NumberOfNotificationsFailed",
            "Dimensions": [
              {
                "Name": "TopicName",
                "Value": "backend-events"
              }
            ]
          },
          "Period": 300,
          "Stat": "Sum"
        },
        "ReturnData": true
      }
    ]' \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --region "$AWS_REGION"
```

This retrieves publication, delivery, and failure counts in one request.

### Calculate a Delivery Failure Rate

A failure rate can provide more context than an absolute failure count.

Conceptually:

\[
\text{Failure Rate} =
\frac{\text{Failed Deliveries}}
{\text{Successful Deliveries} + \text{Failed Deliveries}}
\times 100
\]

Interpret this carefully:

- A low failure count can still be serious for a low-volume critical system.
- A high failure count may be expected during a traffic spike.
- SNS delivery metrics do not measure business-level consumer completion.
- Missing datapoints should not automatically be treated as zero.

For reliable alerting, combine absolute failure thresholds with traffic context and application-level health signals.

## Create CloudWatch Alarms

CloudWatch alarms evaluate metric data and transition between states:

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold |
| `ALARM` | Metric breached the configured threshold |
| `INSUFFICIENT_DATA` | Not enough metric data is available to evaluate the alarm |

### Create an SNS Delivery Failure Alarm

Define an alert destination:

```bash
export ALARM_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:operations-alerts"
```

Create an alarm:

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-backend-events-delivery-failures \
    --alarm-description "Detect SNS notification delivery failures" \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 2 \
    --datapoints-to-alarm 2 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

This configuration triggers when at least one failed notification is recorded in both of two consecutive five-minute evaluation periods.

The alert destination must be an SNS topic with the appropriate subscriptions and permissions.

### Create a Low Publication Volume Alarm

A sudden decrease in publication volume can indicate a producer outage or an upstream workflow failure.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-backend-events-low-publication \
    --alarm-description "Detect unusually low SNS publication volume" \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 3 \
    --threshold 10 \
    --comparison-operator LessThanThreshold \
    --treat-missing-data breaching \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

Use this type of alarm only when the workload has a known minimum publication expectation.

For event-driven systems with irregular traffic, a low-volume alarm can generate false positives. Consider business-hours schedules, expected traffic windows, or anomaly detection instead.

### Create a Filtered Notification Alarm

Unexpected increases in filtered notifications can indicate a producer contract change or an incorrectly configured subscription policy.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-backend-events-filtered-notifications \
    --alarm-description "Monitor unexpectedly high filtered notification volume" \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFilteredOut \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 2 \
    --threshold 1000 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

Filtered notifications are often normal. Set thresholds based on expected routing behavior rather than assuming every filtered message represents a problem.

## Inspect CloudWatch Alarms

List alarms:

```bash
aws cloudwatch describe-alarms \
    --region "$AWS_REGION"
```

Filter alarms by name:

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix sns-backend-events \
    --region "$AWS_REGION"
```

Retrieve one alarm:

```bash
aws cloudwatch describe-alarms \
    --alarm-names sns-backend-events-delivery-failures \
    --region "$AWS_REGION"
```

Display selected fields:

```bash
aws cloudwatch describe-alarms \
    --alarm-names sns-backend-events-delivery-failures \
    --query 'MetricAlarms[].{Name:AlarmName,State:StateValue,Reason:StateReason,Metric:MetricName,Threshold:Threshold}' \
    --output table \
    --region "$AWS_REGION"
```

## Inspect Alarm History

Alarm history helps identify when an alarm changed state and why.

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name sns-backend-events-delivery-failures \
    --history-item-type StateUpdate \
    --max-records 20 \
    --region "$AWS_REGION"
```

Inspect configuration changes:

```bash
aws cloudwatch describe-alarm-history \
    --alarm-name sns-backend-events-delivery-failures \
    --history-item-type ConfigurationUpdate \
    --max-records 20 \
    --region "$AWS_REGION"
```

Use alarm history during incident investigations to correlate metric changes with deployment or infrastructure events.

## Configure Alarm Actions

CloudWatch alarms can invoke actions when they transition into configured states.

### Set Alarm Actions

```bash
aws cloudwatch enable-alarm-actions \
    --alarm-names sns-backend-events-delivery-failures \
    --region "$AWS_REGION"
```

### Disable Alarm Actions

```bash
aws cloudwatch disable-alarm-actions \
    --alarm-names sns-backend-events-delivery-failures \
    --region "$AWS_REGION"
```

### Set an OK Action

An OK action can notify operations when an alarm returns to a healthy state.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-backend-events-delivery-failures \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 2 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --ok-actions "$ALARM_TOPIC_ARN" \
    --treat-missing-data notBreaching \
    --region "$AWS_REGION"
```

`put-metric-alarm` creates or updates the alarm. When updating an existing alarm, include all intended configuration fields because omitted settings may be reset to defaults.

## Create a CloudWatch Dashboard

A CloudWatch dashboard provides a consolidated view of SNS topic health.

Create a dashboard definition:

**sns-dashboard.json**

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
        "title": "SNS Published Messages",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfMessagesPublished",
            "TopicName",
            "backend-events",
            {
              "stat": "Sum"
            }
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
        "title": "SNS Delivery Success and Failure",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfNotificationsDelivered",
            "TopicName",
            "backend-events",
            {
              "stat": "Sum"
            }
          ],
          [
            "AWS/SNS",
            "NumberOfNotificationsFailed",
            "TopicName",
            "backend-events",
            {
              "stat": "Sum"
            }
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 0,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "SNS Filtered Notifications",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfNotificationsFilteredOut",
            "TopicName",
            "backend-events",
            {
              "stat": "Sum"
            }
          ]
        ]
      }
    }
  ]
}
```

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
    --dashboard-name backend-sns-monitoring \
    --dashboard-body file://sns-dashboard.json \
    --region "$AWS_REGION"
```

List dashboards:

```bash
aws cloudwatch list-dashboards \
    --region "$AWS_REGION"
```

Retrieve dashboard details:

```bash
aws cloudwatch get-dashboard \
    --dashboard-name backend-sns-monitoring \
    --region "$AWS_REGION"
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names backend-sns-monitoring \
    --region "$AWS_REGION"
```

Dashboards are regional. Include the correct Region in each metric widget when monitoring resources across multiple Regions.

## Monitor Subscription-Level Delivery

Topic-level metrics provide an overall view, but subscription-level investigation may require examining the relevant endpoint and delivery logs.

List subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Inspect a subscription:

```bash
export SUBSCRIPTION_ARN="arn:aws:sns:ap-south-1:123456789012:backend-events:abcd1234-..."
```

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Review the endpoint, protocol, filter policy, and redrive configuration.

For SQS subscriptions, also inspect the destination queue:

```bash
export QUEUE_NAME="orders-queue"
export QUEUE_URL=$(aws sqs get-queue-url \
    --queue-name "$QUEUE_NAME" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)
```

Retrieve queue metrics:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value="$QUEUE_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Average Maximum \
    --region "$AWS_REGION"
```

Monitor the age of the oldest message:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateAgeOfOldestMessage \
    --dimensions Name=QueueName,Value="$QUEUE_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Maximum \
    --region "$AWS_REGION"
```

A growing queue backlog or message age can indicate that consumers are slower than producers, even when SNS delivery succeeds.

## Monitor Lambda Subscribers

For SNS-to-Lambda integrations, SNS delivery success and Lambda business-processing success are separate concerns.

SNS successfully delivering a message to Lambda does not prove that the Lambda function completed its asynchronous execution successfully.

Inspect Lambda metrics:

```bash
export FUNCTION_NAME="process-order-events"
```

Retrieve invocation errors:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Lambda \
    --metric-name Errors \
    --dimensions Name=FunctionName,Value="$FUNCTION_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

Retrieve throttles:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Lambda \
    --metric-name Throttles \
    --dimensions Name=FunctionName,Value="$FUNCTION_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Sum \
    --region "$AWS_REGION"
```

Retrieve duration:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/Lambda \
    --metric-name Duration \
    --dimensions Name=FunctionName,Value="$FUNCTION_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Average Maximum \
    --region "$AWS_REGION"
```

For Lambda subscribers, monitor:

- Invocation errors.
- Throttling.
- Duration and timeout frequency.
- Concurrent executions.
- Asynchronous event age.
- Configured failure destinations or DLQs.
- Application-level processing outcomes.

## Inspect SNS Delivery Status Logging

SNS can publish delivery status logs for supported endpoint protocols, including Lambda, SQS, and HTTP/S.

Delivery status logging is configured through topic attributes. Availability and supported attributes depend on the protocol and AWS service configuration.

Inspect the topic:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Relevant attributes can include protocol-specific success and failure logging settings, such as:

- `LambdaSuccessFeedbackRoleArn`
- `LambdaFailureFeedbackRoleArn`
- `LambdaSuccessFeedbackSampleRate`
- `SQSFailureFeedbackRoleArn`
- `HTTPSuccessFeedbackRoleArn`
- `HTTPFailureFeedbackRoleArn`

Configure the appropriate delivery feedback IAM role and topic attributes according to the endpoint protocol.

Example for SQS failure feedback:

```bash
export FEEDBACK_ROLE_ARN="arn:aws:iam::123456789012:role/sns-delivery-feedback-role"
```

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name SQSFailureFeedbackRoleArn \
    --attribute-value "$FEEDBACK_ROLE_ARN" \
    --region "$AWS_REGION"
```

Delivery feedback logging provides useful diagnostic information, but it is not a replacement for CloudWatch metrics or consumer application logs.

## Monitor DLQ Activity

A subscription redrive policy can send notifications that cannot be delivered to the configured dead-letter queue.

Inspect subscription attributes:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Inspect the DLQ queue attributes:

```bash
export DLQ_NAME="sns-delivery-dlq"
```

```bash
export DLQ_URL=$(aws sqs get-queue-url \
    --queue-name "$DLQ_NAME" \
    --region "$AWS_REGION" \
    --query QueueUrl \
    --output text)
```

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Monitor the DLQ's visible message count:

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value="$DLQ_NAME" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 300 \
    --statistics Maximum \
    --region "$AWS_REGION"
```

An increasing DLQ count should trigger investigation. Redrive messages only after identifying and correcting the underlying delivery problem.

SNS subscription delivery DLQs and Lambda asynchronous failure destinations represent different failure boundaries. Monitor both when the architecture uses SNS-to-Lambda delivery.

## Create a DLQ Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-delivery-dlq-messages \
    --alarm-description "Detect messages accumulating in the SNS subscription DLQ" \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value="$DLQ_NAME" \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 1 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

This alarm detects visible messages in the DLQ. For critical systems, consider separate alarms for message age and repeated redrive failures.

## Composite Monitoring Strategy

A production SNS monitoring strategy should combine service metrics with downstream and business-level signals.

| Layer | Signals | Purpose |
|---|---|---|
| Producer | Publish errors, request latency, event creation rate | Detect upstream failures |
| SNS | Published messages, delivery failures, filtered notifications | Detect messaging-layer problems |
| SQS | Visible messages, in-flight messages, oldest message age | Detect consumer backlog |
| Lambda | Errors, throttles, duration, concurrency | Detect execution problems |
| Application | Processing success, duplicate events, business failures | Detect functional failures |
| DLQ | Message count, message age, redrive failures | Detect unrecovered delivery problems |

For example, a high publication rate combined with increasing SQS message age suggests consumer capacity is insufficient. A normal SNS delivery metric does not rule out this downstream bottleneck.

## Cost and Performance Considerations

CloudWatch monitoring has operational and cost implications.

- Custom dashboards, alarms, metric queries, and log ingestion can incur charges.
- Avoid creating redundant alarms for every metric and subscription without a clear operational purpose.
- Use metric math or dashboards to combine related signals where appropriate.
- Use longer evaluation periods for noisy metrics when immediate response is not required.
- Use shorter periods for critical failure detection, considering metric publication frequency.
- Avoid excessive high-cardinality custom metrics.
- Set log retention policies for delivery feedback and application logs.
- Monitor cross-service costs, including SQS requests, Lambda invocations, and CloudWatch ingestion.

SNS standard service metrics are generally available without requiring application instrumentation. Custom application metrics are useful when business-level processing visibility is required.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Resolution |
|---|---|---|
| No SNS metrics appear | Wrong Region, topic dimension, or no recent activity | Verify Region and metric dimensions |
| Alarm remains in `INSUFFICIENT_DATA` | No datapoints or incorrect dimensions | Inspect metric availability and missing-data configuration |
| Delivery failures are zero but consumers fail | SNS delivery succeeded while downstream processing failed | Monitor SQS, Lambda, and application metrics |
| Filtered messages trigger incident alerts | Expected filter-policy behavior | Establish expected filtering baselines |
| Alarm never triggers | Incorrect threshold, period, or statistic | Validate metric data and alarm evaluation settings |
| Dashboard is empty | Incorrect metric namespace, dimension, or Region | Compare widget configuration with `list-metrics` |
| DLQ grows without SNS failures | Consumer processing failure rather than SNS delivery failure | Inspect consumer failure handling and its own DLQ |
| Too many alarms fire | Thresholds do not account for normal traffic patterns | Tune thresholds and evaluation periods |
| No delivery feedback logs | Missing IAM role or protocol-specific feedback configuration | Review topic attributes and role permissions |

### Troubleshoot Missing Metrics

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --region "$AWS_REGION"
```

Verify the exact metric name and dimensions before querying statistics.

### Troubleshoot Alarm State

```bash
aws cloudwatch describe-alarms \
    --alarm-names sns-backend-events-delivery-failures \
    --query 'MetricAlarms[].{State:StateValue,Reason:StateReason,Metric:MetricName,Dimensions:Dimensions}' \
    --output json \
    --region "$AWS_REGION"
```

### Troubleshoot Delivery Failures

Use the following investigation sequence:

1. Check `NumberOfNotificationsFailed`.
2. Inspect topic subscriptions and endpoint configuration.
3. Review subscription delivery feedback logs where configured.
4. Check the destination service's health and permissions.
5. Inspect SQS, Lambda, or external endpoint logs.
6. Review subscription DLQ metrics.
7. Correlate failures with recent deployments and policy changes.

## Operational Best Practices

- Monitor publication, delivery, filtering, and downstream processing independently.
- Use `Sum` for SNS count metrics.
- Configure alarms based on actual workload expectations.
- Treat missing metric data deliberately rather than assuming it means zero failures.
- Monitor SQS backlog and Lambda execution health for downstream subscribers.
- Configure delivery feedback logging where protocol support and diagnostic requirements justify it.
- Alert on DLQ accumulation and investigate before redriving.
- Use dashboards to correlate producer, SNS, and consumer behavior.
- Retain CloudWatch logs according to operational and compliance requirements.
- Manage dashboards and alarms through infrastructure-as-code.
- Include monitoring configuration in CI/CD validation and production readiness reviews.

## Key Takeaways

- SNS CloudWatch metrics expose publication, delivery, failure, and filtering behavior, but do not prove downstream business processing succeeded.
- Use `list-metrics`, `get-metric-statistics`, and `get-metric-data` to inspect and analyze SNS activity.
- Configure alarms with appropriate statistics, thresholds, evaluation periods, and missing-data behavior.
- Monitor SQS, Lambda, application processing, and DLQs alongside SNS to identify failures across the complete event lifecycle.
- Use dashboards, delivery feedback logs, and infrastructure-as-code to make monitoring consistent and operationally maintainable.