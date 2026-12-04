# 07- Monitoring SNS with CloudWatch

## Overview

Amazon Simple Notification Service (SNS) integrates with Amazon CloudWatch to provide operational visibility into message publishing, subscription delivery, failures, and service activity.

Monitoring SNS is important because a successful `Publish` API response does not guarantee that subscribers have received or processed the message. Publication, endpoint delivery, and downstream processing are separate stages, each with different failure modes.

For production backend systems, monitoring should cover:

- Message publication volume and publishing failures.
- Successful and failed subscription deliveries.
- Delivery latency and endpoint health.
- SQS subscriber backlog and consumer processing.
- Dead-letter queue activity.
- Application-level event processing outcomes.

CloudWatch provides service metrics, alarms, dashboards, and log integration. CloudTrail complements these capabilities by recording SNS API activity for auditing and security investigations.

## SNS Monitoring Architecture

Consider an order-processing platform where an SNS topic distributes events to multiple SQS queues.

Monitoring must cover both SNS and SQS because SNS can successfully deliver a message while a downstream consumer may still fail to process it.

```mermaid
flowchart TD
    P["Order Service Publisher"]
    SNS["SNS Topic"]
    S1["Inventory SQS"]
    S2["Notification SQS"]
    S3["Analytics SQS"]
    W1["Inventory Worker"]
    W2["Notification Worker"]
    W3["Analytics Worker"]

    CW["Amazon CloudWatch"]
    ALARM["CloudWatch Alarms"]
    NOTIFY["Alerting SNS Topic"]
    OPS["Operations Team"]

    P --> SNS
    SNS --> S1
    SNS --> S2
    SNS --> S3

    S1 --> W1
    S2 --> W2
    S3 --> W3

    SNS -.->|"Service metrics"| CW
    S1 -.->|"Queue metrics"| CW
    S2 -.->|"Queue metrics"| CW
    S3 -.->|"Queue metrics"| CW

    W1 -.->|"Application metrics"| CW
    W2 -.->|"Application metrics"| CW
    W3 -.->|"Application metrics"| CW

    CW --> ALARM
    ALARM --> NOTIFY
    NOTIFY --> OPS
```

The monitoring architecture has three complementary layers:

| Layer | Responsibility | Examples |
|---|---|---|
| SNS service monitoring | Publication and endpoint delivery | Published messages, successful deliveries, failed deliveries |
| SQS service monitoring | Queue health and backlog | Visible messages, in-flight messages, oldest-message age |
| Application monitoring | Actual business processing | Processed events, duplicate events, processing failures |

CloudWatch service metrics alone cannot establish whether a business operation completed successfully. Application-level instrumentation is required for that.

## SNS CloudWatch Metrics

SNS publishes service metrics to the `AWS/SNS` CloudWatch namespace.

These metrics provide visibility into topic activity and subscription delivery behavior.

### Important SNS Metrics

| Metric | Description | Operational use |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published to a topic | Monitor publication volume |
| `NumberOfNotificationsDelivered` | Number of successful notification deliveries | Verify endpoint delivery activity |
| `NumberOfNotificationsFailed` | Number of failed notification deliveries | Detect delivery problems |
| `PublishSize` | Size of published messages | Identify message-size trends |
| `NumberOfNotificationsFilteredOut` | Notifications filtered out by subscription filter policies | Understand filtering behavior |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Notifications filtered because required message attributes were unavailable | Detect publisher/filter mismatches |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Notifications filtered because message attributes were invalid | Investigate attribute configuration |
| `NumberOfNotificationsFilteredOut-InvalidMessageBody` | Notifications filtered because the message body could not be evaluated under the configured filtering scope | Investigate JSON body filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to a subscription dead-letter queue | Detect endpoint delivery failures |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to a subscription DLQ | Detect DLQ delivery problems |

Metric availability and dimensions depend on the SNS protocol, subscription configuration, and service behavior. Some metrics are relevant only to particular endpoint types or filtering configurations.

### Understanding Metric Semantics

Metrics must be interpreted in the context of the publishing and delivery architecture.

For example:

- A high `NumberOfMessagesPublished` value indicates publication activity, not successful downstream processing.
- A low `NumberOfNotificationsDelivered` value may be expected if subscriptions filter out most messages.
- A non-zero `NumberOfNotificationsFailed` value requires investigation, but a single failure does not necessarily indicate a persistent outage.
- A high `NumberOfNotificationsFilteredOut` value may be normal when subscriptions intentionally receive only selected event types.
- A growing SQS backlog may indicate consumer saturation even when SNS delivery is successful.

Do not compare metrics without considering their dimensions, period, statistic, and subscription filtering configuration.

## Discover SNS Metrics Using AWS CLI

### List Available Metrics

Use `list-metrics` to discover SNS metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --region ap-south-1
```

Filter metrics by topic dimension:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --dimensions Name=TopicName,Value=order-events \
  --region ap-south-1
```

The `TopicName` dimension identifies the SNS topic.

For metrics that include subscription dimensions, inspect the returned dimension sets rather than assuming every metric uses the same dimensions.

### Inspect a Specific Metric

Retrieve published-message statistics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfMessagesPublished \
  --dimensions Name=TopicName,Value=order-events \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Retrieve successful delivery statistics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsDelivered \
  --dimensions Name=TopicName,Value=order-events \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Retrieve failed delivery statistics:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=order-events \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--namespace` | CloudWatch metric namespace |
| `--metric-name` | Metric being queried |
| `--dimensions` | Identifies the metric dimension set |
| `--start-time` | Beginning of the query interval |
| `--end-time` | End of the query interval |
| `--period` | Aggregation interval in seconds |
| `--statistics` | Aggregation statistic |
| `--region` | Region containing the metric |

For count metrics, `Sum` is generally appropriate when calculating the number of events during an interval.

For metrics such as message size, `Average`, `Maximum`, or percentile statistics may be more useful depending on the investigation.

CloudWatch metric periods must satisfy the metric's retention and resolution constraints.

## Query Multiple SNS Metrics

`get-metric-data` allows multiple metric queries in one request.

It is useful for dashboards and operational scripts that need to retrieve publication and delivery metrics together.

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
              "Value": "order-events"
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
              "Value": "order-events"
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
              "Value": "order-events"
            }
          ]
        },
        "Period": 300,
        "Stat": "Sum"
      },
      "ReturnData": true
    }
  ]' \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --region ap-south-1
```

This query retrieves three time series:

- Published messages.
- Successfully delivered notifications.
- Failed notifications.

The values should be interpreted according to the relevant metric dimensions and delivery protocol.

## Monitor SNS Delivery Failures

Delivery failures can occur when SNS cannot successfully deliver notifications to subscribed endpoints.

Common causes include:

- Invalid or unavailable HTTP/S endpoints.
- Endpoint throttling.
- Missing permissions.
- Incorrect SQS queue policies.
- Lambda invocation failures.
- Temporary downstream service outages.
- Network or endpoint configuration problems.

For SQS subscriptions, inspect the queue resource policy and confirm that SNS has permission to call `sqs:SendMessage`.

For HTTP/S subscriptions, inspect endpoint availability, response behavior, TLS configuration, and delivery retry settings.

### Create a Delivery Failure Alarm

Create a CloudWatch alarm for failed notifications:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name SNS-OrderEvents-DeliveryFailures \
  --alarm-description "Detect failed SNS deliveries for order-events" \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

This configuration triggers when at least one failed notification is recorded in each of two consecutive five-minute evaluation periods.

The alarm is intentionally conservative. A workload requiring immediate failure detection may use a different evaluation strategy.

### Configure an Alarm for Failed Delivery Redrive

If the subscription uses a DLQ, monitor messages that SNS cannot redrive:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name SNS-OrderEvents-DLQ-Redrive-Failures \
  --alarm-description "Detect failed SNS subscription DLQ redrive operations" \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailedToRedriveToDlq \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

This metric should be monitored separately from ordinary notification delivery failures.

A subscription DLQ must be configured and authorized correctly. Its existence alone does not guarantee that SNS can write to it.

## Monitor Subscription Filtering

Subscription filter policies can intentionally exclude messages.

Monitoring filtering metrics helps distinguish expected filtering from configuration mistakes.

For example, if the notification service should receive `order.created` events but its filter policy is incorrect, messages may be filtered out unexpectedly.

Inspect the subscription configuration:

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --region ap-south-1
```

Review:

- `FilterPolicy`.
- `FilterPolicyScope`.
- `RawMessageDelivery`.
- Subscription endpoint.
- Subscription protocol.

Retrieve the filtered-out metric:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --dimensions Name=TopicName,Value=order-events \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

A high filtered count is not automatically an error. Compare it with the expected event distribution and subscription requirements.

For production systems, track the expected event types at the application level so that an unexpected filtering increase can be identified.

## Monitor SQS Subscribers

SNS monitoring alone is insufficient for an SNS-to-SQS architecture.

SNS may successfully deliver messages while consumers are unavailable or unable to process them.

SQS publishes metrics in the `AWS/SQS` namespace.

### Important SQS Metrics

| Metric | Description | Operational use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Detect growing backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Detect processing pressure |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message | Detect processing delays |
| `NumberOfMessagesSent` | Messages added to the queue | Monitor incoming workload |
| `NumberOfMessagesReceived` | Messages returned by receive operations | Monitor consumer activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Monitor completed queue consumption |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming visible | Inspect configured delivery delays |

SQS metrics are approximate and may be emitted at different frequencies depending on the metric.

### Query Queue Backlog

Retrieve the visible-message count:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=order-inventory \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Average Maximum \
  --region ap-south-1
```

Retrieve the age of the oldest message:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SQS \
  --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=order-inventory \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --period 300 \
  --statistics Maximum \
  --region ap-south-1
```

The oldest-message age is particularly useful for detecting consumer lag.

A queue with a high message count may still be healthy if consumers are processing messages quickly. A steadily increasing oldest-message age indicates that the system is falling behind.

### Create an SQS Backlog Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name OrderInventory-Queue-Backlog \
  --alarm-description "Alert when inventory queue backlog grows" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=order-inventory \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 1000 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

The threshold is workload-specific. Establish it using normal traffic volume, processing capacity, and business latency requirements.

### Monitor the Dead-Letter Queue

Create a separate alarm for the consumer DLQ:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name OrderInventory-DLQ-Messages \
  --alarm-description "Alert when messages enter inventory DLQ" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=order-inventory-dlq \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

A DLQ alarm should generally trigger an investigation rather than automatic deletion or replay.

Preserve failed messages until their failure reason is understood.

## Create a CloudWatch Dashboard

A CloudWatch dashboard provides a consolidated view of SNS and SQS health.

For an SNS fan-out architecture, include:

- Messages published.
- Notifications delivered.
- Notifications failed.
- Messages filtered out.
- Queue backlog for each subscriber.
- Oldest-message age.
- DLQ message count.

Create a dashboard definition:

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
        "stat": "Sum",
        "period": 300,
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
        "title": "SNS Delivery Results",
        "view": "timeSeries",
        "region": "ap-south-1",
        "stat": "Sum",
        "period": 300,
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
    },
    {
      "type": "metric",
      "x": 0,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Inventory Queue Backlog",
        "view": "timeSeries",
        "region": "ap-south-1",
        "stat": "Maximum",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateNumberOfMessagesVisible",
            "QueueName",
            "order-inventory"
          ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 6,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "Inventory Queue Oldest Message Age",
        "view": "timeSeries",
        "region": "ap-south-1",
        "stat": "Maximum",
        "period": 300,
        "metrics": [
          [
            "AWS/SQS",
            "ApproximateAgeOfOldestMessage",
            "QueueName",
            "order-inventory"
          ]
        ]
      }
    }
  ]
}
```

Save it as `sns-dashboard.json`.

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name OrderMessagingDashboard \
  --dashboard-body file://sns-dashboard.json \
  --region ap-south-1
```

List dashboards:

```bash
aws cloudwatch list-dashboards \
  --region ap-south-1
```

Delete a dashboard:

```bash
aws cloudwatch delete-dashboards \
  --dashboard-names OrderMessagingDashboard \
  --region ap-south-1
```

Dashboards are useful for operational visibility, but alarms should independently detect conditions requiring intervention.

## Configure SNS Alarm Notifications

CloudWatch alarms can publish state changes to an SNS topic.

Use a dedicated alerting topic rather than reusing the application event topic. This keeps operational notifications separate from business events.

### Create an Alerting Topic

```bash
aws sns create-topic \
  --name infrastructure-alerts \
  --region ap-south-1
```

Store the returned ARN:

```bash
export ALERT_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:infrastructure-alerts"
```

### Subscribe an Email Endpoint

```bash
aws sns subscribe \
  --topic-arn "$ALERT_TOPIC_ARN" \
  --protocol email \
  --notification-endpoint operations@example.com \
  --region ap-south-1
```

The recipient must confirm the subscription through the confirmation email.

An unconfirmed email subscription does not receive notifications.

### Attach the Alert Topic to an Existing Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name SNS-OrderEvents-DeliveryFailures \
  --alarm-actions "$ALERT_TOPIC_ARN" \
  --region ap-south-1
```

When updating an existing alarm, provide its complete intended configuration. `put-metric-alarm` creates or updates the alarm configuration, so omitted settings may not preserve the configuration you intended.

Inspect the alarm:

```bash
aws cloudwatch describe-alarms \
  --alarm-names SNS-OrderEvents-DeliveryFailures \
  --region ap-south-1
```

## Metric Math for Delivery Analysis

Metric math can combine multiple CloudWatch time series into a calculated metric.

For example, an operational dashboard may need to compare successful deliveries with published messages.

However, the two metrics do not necessarily have a one-to-one relationship:

- A topic can have multiple subscriptions.
- Subscription filters can exclude messages.
- Different endpoint protocols have different delivery behavior.
- Metric dimensions may represent topic-level or subscription-level activity.

A simple delivery ratio should therefore be used only when the selected metrics represent comparable populations.

Example metric math query:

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
              "Value": "order-events"
            }
          ]
        },
        "Period": 300,
        "Stat": "Sum"
      },
      "ReturnData": false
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
              "Value": "order-events"
            }
          ]
        },
        "Period": 300,
        "Stat": "Sum"
      },
      "ReturnData": false
    },
    {
      "Id": "delivery_ratio",
      "Expression": "IF(published > 0, 100 * delivered / published, 0)",
      "Label": "Delivery Ratio (%)",
      "ReturnData": true
    }
  ]' \
  --start-time 2026-11-22T00:00:00Z \
  --end-time 2026-11-23T00:00:00Z \
  --region ap-south-1
```

This calculation is illustrative, not a universal SNS delivery success rate. A topic with multiple subscriptions can generate more deliveries than publications, and filtering changes the expected relationship.

For production analysis, compare metrics at compatible dimensions and build separate delivery indicators for each critical subscription where the available metric dimensions support it.

## Application-Level Monitoring with Python

CloudWatch service metrics do not reveal whether a consumer completed its business operation.

A Python worker should publish application-level metrics for:

- Successful event processing.
- Failed event processing.
- Duplicate event detection.
- Processing duration.
- Invalid event payloads.
- External dependency failures.

### Publish Custom Metrics Using Boto3

```python
import os
import time

import boto3

cloudwatch = boto3.client(
    "cloudwatch",
    region_name=os.environ["AWS_REGION"],
)


def publish_processing_metric(
    metric_name: str,
    value: float,
    unit: str = "Count",
) -> None:
    cloudwatch.put_metric_data(
        Namespace="OrderProcessing",
        MetricData=[
            {
                "MetricName": metric_name,
                "Dimensions": [
                    {
                        "Name": "Service",
                        "Value": "inventory-worker",
                    },
                    {
                        "Name": "Environment",
                        "Value": os.environ["ENVIRONMENT"],
                    },
                ],
                "Value": value,
                "Unit": unit,
            }
        ],
    )


def process_order(event: dict) -> None:
    start_time = time.perf_counter()

    try:
        # Execute the business operation.
        update_inventory(event)

    except Exception:
        publish_processing_metric(
            "ProcessingFailures",
            1,
        )
        raise

    else:
        publish_processing_metric(
            "ProcessingSuccesses",
            1,
        )

    finally:
        duration_ms = (
            time.perf_counter() - start_time
        ) * 1000

        publish_processing_metric(
            "ProcessingDuration",
            duration_ms,
            "Milliseconds",
        )
```

This example demonstrates custom metric publication. Calling CloudWatch for every individual message can add latency and API cost.

For high-throughput workers:

- Aggregate metrics locally.
- Publish batches using `put_metric_data`.
- Flush metrics periodically.
- Use a bounded buffer.
- Avoid unbounded metric dimensions.
- Consider embedded metric format or an observability agent for high-volume workloads.

Do not use event IDs, customer IDs, order IDs, or other high-cardinality values as CloudWatch metric dimensions. This can create excessive custom metric cardinality and cost.

### Measure Processing Duration

Use duration metrics to identify slow consumers.

For example:

- A sudden increase may indicate database contention.
- Increasing duration combined with queue growth may indicate worker saturation.
- Stable duration with growing backlog may indicate insufficient worker concurrency.
- High duration for a specific event type may indicate an expensive business operation.

Use percentiles where the metric ingestion method and CloudWatch statistic support them. Average latency alone can hide slow outliers.

## CloudWatch Logs Integration

CloudWatch Logs provides centralized storage and querying for application logs.

For SNS-backed workers, logs should include:

- Event ID.
- SNS message ID when available.
- SQS message ID.
- Consumer service name.
- Event type.
- Processing result.
- Processing duration.
- Error classification.

Avoid logging full payloads when they contain sensitive information.

### Example Structured Log

```python
import json
import logging

logger = logging.getLogger(__name__)


def log_event_processed(
    event_id: str,
    message_id: str,
    event_type: str,
) -> None:
    logger.info(
        json.dumps({
            "event": "message_processed",
            "event_id": event_id,
            "sqs_message_id": message_id,
            "event_type": event_type,
            "service": "inventory-worker",
        })
    )
```

Configure the application logging driver or CloudWatch agent to ship container logs to CloudWatch Logs.

For ECS and EKS workloads, use the appropriate log integration for the deployment platform. Ensure log retention, access permissions, and encryption are configured.

### CloudWatch Logs Insights

Query processing failures:

```sql
fields @timestamp, event_id, sqs_message_id, event_type, @message
| filter @message like /processing_failed/
| sort @timestamp desc
| limit 100
```

Find slow processing operations when duration is logged as a structured field:

```sql
fields @timestamp, event_id, processing_duration_ms
| filter ispresent(processing_duration_ms)
| filter processing_duration_ms > 5000
| sort processing_duration_ms desc
| limit 50
```

Find duplicate event handling:

```sql
fields @timestamp, event_id, @message
| filter @message like /duplicate_event/
| sort @timestamp desc
| limit 100
```

The queries depend on the application's log format. Emit structured JSON fields rather than relying on fragile free-text parsing.

## CloudTrail for SNS Auditing

CloudWatch monitors operational metrics. AWS CloudTrail records API activity for auditing and security investigations.

CloudTrail can help identify:

- Who created or deleted a topic.
- Who changed topic attributes.
- Who modified topic policies.
- Who created or removed subscriptions.
- Who published messages, when the relevant event is recorded.
- Which IAM role or user initiated an API operation.

Common SNS API event names include:

| Event name | Purpose |
|---|---|
| `CreateTopic` | Topic creation |
| `DeleteTopic` | Topic deletion |
| `Subscribe` | Subscription creation |
| `Unsubscribe` | Subscription removal |
| `Publish` | Message publication |
| `SetTopicAttributes` | Topic configuration changes |
| `SetSubscriptionAttributes` | Subscription configuration changes |
| `AddPermission` | Topic permission changes |
| `RemovePermission` | Topic permission removal |

CloudTrail event availability and request/response details vary by API operation and event category. Do not assume every event contains the complete message payload.

### Inspect SNS Events

Use CloudTrail event history:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
  --max-results 50 \
  --region ap-south-1
```

Filter by event name:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=Publish \
  --max-results 50 \
  --region ap-south-1
```

CloudTrail Event History provides recent management event history. For long-term centralized auditing, configure a trail or CloudTrail Lake according to organizational requirements.

SNS message publishing is a data event category for CloudTrail where supported and configured. Data events are not automatically included in every trail configuration and can incur additional charges.

### Enable SNS Data Event Logging

A trail can be configured to capture SNS data events for selected topics.

Example advanced event selector:

```json
[
  {
    "Name": "SNS topic data events",
    "FieldSelectors": [
      {
        "Field": "eventCategory",
        "Equals": [
          "Data"
        ]
      },
      {
        "Field": "resources.type",
        "Equals": [
          "AWS::SNS::Topic"
        ]
      },
      {
        "Field": "resources.ARN",
        "StartsWith": [
          "arn:aws:sns:ap-south-1:123456789012:order-events"
        ]
      }
    ]
  }
]
```

Apply the selector to an existing trail:

```bash
aws cloudtrail put-event-selectors \
  --trail-name application-audit-trail \
  --advanced-event-selectors file://sns-data-event-selector.json \
  --region ap-south-1
```

When changing selectors, review the complete intended selector configuration. Event selector updates replace the existing selector configuration rather than simply appending one rule.

## Alerting Strategy

A useful monitoring strategy distinguishes between immediate failures and gradual performance degradation.

| Condition | Severity | Recommended response |
|---|---|---|
| SNS delivery failures persist | High | Inspect endpoint availability and permissions |
| Subscription DLQ receives messages | High | Investigate failed endpoint deliveries |
| SQS consumer DLQ receives messages | High | Inspect poison messages and consumer errors |
| Oldest-message age increases | High | Investigate processing latency and worker capacity |
| Queue backlog grows continuously | Medium to high | Scale consumers or resolve downstream bottlenecks |
| Unexpected filtering increase | Medium | Validate publisher attributes and subscription policies |
| Publishing volume drops unexpectedly | Medium | Check publisher health and business traffic |
| Processing latency increases | Medium | Inspect database and downstream dependencies |

### Missing Data Behavior

CloudWatch alarms support different missing-data treatments.

| Setting | Behavior |
|---|---|
| `breaching` | Treat missing data as breaching |
| `notBreaching` | Treat missing data as healthy |
| `ignore` | Maintain the current alarm state |
| `missing` | Treat missing data as missing |

For SNS delivery failure metrics, `notBreaching` is often reasonable because no failures may produce no datapoints.

For a workload that must publish continuously, missing publication metrics may itself indicate a problem. In that case, use a separate heartbeat or expected-activity alarm rather than assuming a missing failure metric means the pipeline is healthy.

Choose alarm behavior based on the semantics of the metric and the workload.

## Infrastructure as Code with Terraform

Manage CloudWatch alarms and dashboards through infrastructure as code to keep monitoring configuration consistent across environments.

### SNS Delivery Failure Alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "sns_delivery_failures" {
  alarm_name        = "sns-order-events-delivery-failures"
  alarm_description = "Detect failed SNS deliveries"

  namespace   = "AWS/SNS"
  metric_name = "NumberOfNotificationsFailed"

  dimensions = {
    TopicName = "order-events"
  }

  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 2
  datapoints_to_alarm = 2

  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"

  treat_missing_data = "notBreaching"

  alarm_actions = [
    aws_sns_topic.infrastructure_alerts.arn
  ]
}
```

### SQS Backlog Alarm

```hcl
resource "aws_cloudwatch_metric_alarm" "inventory_queue_backlog" {
  alarm_name        = "order-inventory-queue-backlog"
  alarm_description = "Detect inventory queue backlog growth"

  namespace   = "AWS/SQS"
  metric_name = "ApproximateNumberOfMessagesVisible"

  dimensions = {
    QueueName = "order-inventory"
  }

  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 3
  datapoints_to_alarm = 2

  threshold           = 1000
  comparison_operator = "GreaterThanOrEqualToThreshold"

  treat_missing_data = "notBreaching"
}
```

### Alerting Topic

```hcl
resource "aws_sns_topic" "infrastructure_alerts" {
  name = "infrastructure-alerts"
}
```

### Email Subscription

```hcl
resource "aws_sns_topic_subscription" "operations_email" {
  topic_arn = aws_sns_topic.infrastructure_alerts.arn
  protocol  = "email"
  endpoint  = "operations@example.com"
}
```

The email recipient must confirm the subscription.

For production deployments, use environment-specific names and configuration, protect alerting resources from accidental deletion, and manage sensitive endpoints through appropriate configuration mechanisms.

## Security Considerations

CloudWatch monitoring resources can expose operational and security-sensitive information.

Apply least-privilege permissions to monitoring roles.

Typical read-only monitoring permissions include:

- `cloudwatch:ListMetrics`
- `cloudwatch:GetMetricData`
- `cloudwatch:GetMetricStatistics`
- `cloudwatch:DescribeAlarms`
- `cloudwatch:GetDashboard`
- `cloudwatch:ListDashboards`
- `logs:StartQuery`
- `logs:GetQueryResults`

Permissions for creating alarms, dashboards, and metric data require additional write actions.

For CloudTrail:

- Restrict access to audit logs.
- Enable log file validation where required.
- Use encrypted S3 storage.
- Apply appropriate retention policies.
- Consider S3 Object Lock for compliance requirements.
- Separate audit administration from application administration.

Do not expose CloudWatch dashboards publicly or grant broad log access to application roles.

## High Availability and Disaster Recovery

Monitoring should remain useful during partial service failures and regional incidents.

Recommended practices:

- Keep alarm definitions in infrastructure code.
- Use a separate alerting topic from application messaging topics.
- Ensure alerting subscriptions are confirmed and tested.
- Monitor DLQs independently.
- Retain application logs long enough to investigate delayed failures.
- Maintain a documented process for replaying failed messages.
- Test alarm delivery and escalation paths.
- Recreate monitoring resources through automation during regional recovery.

CloudWatch metrics and alarms are regional resources. A cross-Region recovery design should account for the location of topics, queues, dashboards, alarms, and audit storage.

Do not assume that monitoring resources are automatically replicated across Regions.

## Cost Considerations

Monitoring costs depend on:

- CloudWatch metric ingestion and retention.
- Custom metrics.
- Alarm count and alarm type.
- Dashboard usage.
- CloudWatch Logs ingestion and storage.
- Logs Insights query volume.
- CloudTrail management and data event configuration.
- S3 storage for CloudTrail logs.

Control costs by:

- Avoiding unnecessary high-cardinality custom metrics.
- Aggregating application metrics before publishing.
- Setting log retention periods deliberately.
- Querying focused time ranges in Logs Insights.
- Enabling only required CloudTrail data event selectors.
- Removing unused dashboards and alarms.
- Avoiding excessive alarm duplication.

Do not remove critical monitoring merely to reduce cost. Prioritize metrics and alerts that protect business availability and data integrity.

## Troubleshooting Monitoring Problems

| Problem | Likely cause | Investigation |
|---|---|---|
| SNS metrics are missing | Wrong Region, dimensions, or no recent activity | Inspect `list-metrics` and topic activity |
| Alarm remains in `INSUFFICIENT_DATA` | No datapoints or incompatible dimensions | Inspect metric availability and missing-data treatment |
| Delivery failures are not detected | Alarm uses incorrect metric or dimensions | Compare alarm configuration with actual metric dimensions |
| Dashboard displays no data | Incorrect namespace, metric name, Region, or dimensions | Inspect dashboard metric definitions |
| Email alerts are not received | Subscription is unconfirmed or endpoint delivery failed | Inspect subscription status |
| SQS backlog increases | Consumers are slow, unavailable, or failing | Inspect worker logs and queue metrics |
| DLQ alarm does not trigger | Wrong queue name or metric dimensions | Verify the DLQ's actual queue name and Region |
| CloudTrail does not show publish activity | SNS data events are not configured | Inspect trail event selectors |
| Logs Insights returns no results | Wrong log group, time range, or field names | Inspect raw log events and query syntax |

### Verify an Alarm State

```bash
aws cloudwatch describe-alarms \
  --alarm-names SNS-OrderEvents-DeliveryFailures \
  --region ap-south-1
```

### Inspect Alarm History

```bash
aws cloudwatch describe-alarm-history \
  --alarm-name SNS-OrderEvents-DeliveryFailures \
  --max-records 20 \
  --region ap-south-1
```

### Test Alarm Notification Delivery

CloudWatch alarms can be tested by temporarily adjusting a non-production alarm threshold or by using a controlled test metric.

Do not modify production alarm thresholds simply to generate a test notification. Use an isolated test alarm and verify that the alert reaches its intended destination.

## Production Monitoring Checklist

### SNS

- [ ] Monitor `NumberOfMessagesPublished`.
- [ ] Monitor `NumberOfNotificationsDelivered`.
- [ ] Monitor `NumberOfNotificationsFailed`.
- [ ] Review filtering metrics for unexpected changes.
- [ ] Monitor subscription DLQ activity.
- [ ] Validate topic and subscription dimensions.
- [ ] Test alarm notification delivery.

### SQS

- [ ] Monitor visible-message count.
- [ ] Monitor in-flight messages.
- [ ] Monitor oldest-message age.
- [ ] Monitor consumer DLQ depth.
- [ ] Review visibility timeout and redrive configuration.
- [ ] Correlate queue backlog with worker concurrency.

### Application

- [ ] Record successful and failed processing counts.
- [ ] Track processing duration.
- [ ] Detect duplicate event IDs.
- [ ] Log event and message identifiers.
- [ ] Monitor downstream dependency failures.
- [ ] Avoid sensitive payload logging.

### Security and Operations

- [ ] Restrict monitoring IAM permissions.
- [ ] Configure CloudTrail auditing.
- [ ] Protect audit logs.
- [ ] Set log retention policies.
- [ ] Manage alarms and dashboards through infrastructure as code.
- [ ] Document incident response and message replay procedures.

## Interview Questions

**What is the CloudWatch namespace for SNS?**

SNS publishes its service metrics under the `AWS/SNS` namespace.

**What is the difference between `NumberOfMessagesPublished` and `NumberOfNotificationsDelivered`?**

`NumberOfMessagesPublished` measures messages accepted for publication to a topic. `NumberOfNotificationsDelivered` measures successful notification deliveries to subscribers. Their values may differ because a topic can have multiple subscriptions and filter policies.

**Why monitor SQS when SNS metrics are already available?**

SNS metrics measure publication and endpoint delivery. SQS metrics reveal consumer backlog, in-flight messages, and processing delays. Both are required to understand the complete pipeline.

**What does `ApproximateAgeOfOldestMessage` indicate?**

It indicates the approximate age of the oldest available message in an SQS queue. It is useful for identifying consumer lag and delayed processing.

**What is the difference between CloudWatch and CloudTrail?**

CloudWatch provides operational metrics, logs, dashboards, and alarms. CloudTrail records API activity for auditing, governance, and security investigations.

**Why can a CloudWatch alarm remain in `INSUFFICIENT_DATA`?**

The alarm may not have received enough datapoints, the metric may not be emitted during the selected period, or its dimensions may not match an existing metric.

**Why should application-level metrics be added to SNS monitoring?**

SNS and SQS service metrics do not confirm that a business operation completed. Application metrics provide visibility into successful processing, failures, duplicates, and execution latency.

**Why should a delivery ratio not always be calculated by dividing delivered notifications by published messages?**

A topic can have multiple subscriptions, and each subscription can filter messages independently. The delivery and publication metrics may represent different populations.

## Key Takeaways

- CloudWatch SNS metrics monitor publication, subscription delivery, filtering, and delivery failures, but do not prove downstream business processing succeeded.
- Monitor SQS backlog, in-flight messages, oldest-message age, and DLQs alongside SNS metrics to identify consumer-side failures.
- Use CloudWatch alarms and dashboards for operational visibility, and CloudTrail for API auditing and security investigations.
- Add application-level metrics for successful processing, failures, duplicate events, and processing latency.
- Manage monitoring through infrastructure as code, least-privilege IAM, deliberate retention policies, and tested alerting procedures.