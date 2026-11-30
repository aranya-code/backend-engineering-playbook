# 01- SNS Monitoring Architecture and Metrics

## Overview

Amazon Simple Notification Service (SNS) is a fully managed publish-subscribe messaging service used to distribute messages from publishers to multiple subscribers. In production backend architectures, SNS commonly handles event distribution, application notifications, fan-out workflows, and asynchronous communication between microservices.

Monitoring SNS requires visibility into more than whether a message was published successfully. A production monitoring strategy must cover:

- Message publishing success and failure.
- Subscription delivery success and failure.
- Delivery latency and retry behavior.
- Dead-letter queue activity.
- Subscription and endpoint health.
- Throttling and service quotas.
- Downstream consumer availability.
- Message-processing outcomes and end-to-end delivery latency.

SNS provides CloudWatch metrics for service-level observability. CloudWatch Logs, CloudTrail, AWS X-Ray, application telemetry, and SQS metrics provide additional context when diagnosing failures across the complete messaging pipeline.

The central operational principle is to distinguish **message acceptance by SNS**, **delivery to a subscriber endpoint**, and **successful business processing by the consumer**. These are separate stages and require separate monitoring signals.

## SNS Monitoring Architecture

A production SNS monitoring architecture combines native service metrics, subscriber metrics, application-level telemetry, and operational alerting.

### Monitoring architecture

```mermaid
flowchart TD
    A[Backend Publisher] --> B[SNS Topic]
    B --> C[CloudWatch SNS Metrics]
    B --> D[SNS Subscriptions]

    D --> E[SQS Queue]
    D --> F[Lambda Function]
    D --> G[HTTPS Endpoint]

    E --> H[Consumer Service]
    F --> I[Application Processing]
    G --> J[Webhook Service]

    E --> K[SQS CloudWatch Metrics]
    F --> L[Lambda CloudWatch Metrics]
    H --> M[Application Metrics]
    I --> M
    J --> M

    C --> N[CloudWatch Dashboard]
    K --> N
    L --> N
    M --> N

    N --> O[CloudWatch Alarms]
    O --> P[SNS Alert Topic]
    P --> Q[Operations Notification]

    R[CloudTrail] --> S[Audit and Configuration Monitoring]
    S --> N
```

### Monitoring layers

| Layer | Monitoring responsibility | Primary signals |
|---|---|---|
| Publisher | Message submission | Publish success, failures, latency |
| SNS topic | Message distribution | Published messages, size, delivery failures |
| Subscription | Endpoint delivery | Delivery success, failures, retries |
| SQS subscriber | Queue acceptance and backlog | Visible messages, oldest message age, queue errors |
| Lambda subscriber | Function invocation and execution | Errors, throttles, duration, concurrency |
| HTTP/S subscriber | Endpoint availability | Delivery failures, response behavior |
| Application | Business processing | Processing success, failures, latency |
| Infrastructure | Configuration and service changes | CloudTrail events, alarms, resource changes |

Monitoring each layer independently helps identify where a message stopped progressing.

For example, a successful SNS publish does not prove that an SQS consumer processed the message. SNS may have delivered the message to SQS while the consumer is failing or accumulating backlog.

## CloudWatch Metrics for SNS

Amazon SNS publishes service metrics to the CloudWatch namespace:

```text
AWS/SNS
```

These metrics provide visibility into topic-level publishing and subscription delivery behavior.

### Important SNS metrics

| Metric | Description | Operational significance |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages successfully published to a topic | Measures accepted publishing activity |
| `NumberOfNotificationsDelivered` | Number of notifications successfully delivered to subscribed endpoints | Measures successful delivery |
| `NumberOfNotificationsFailed` | Number of notifications that could not be delivered | Detects delivery problems |
| `NumberOfNotificationsFilteredOut` | Notifications filtered out by subscription filter policies | Helps distinguish intentional filtering from delivery failures |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered because message attributes did not satisfy the subscription filter policy | Diagnoses attribute-based filtering |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered because message body properties did not satisfy the filter policy | Diagnoses body-based filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to a subscription's dead-letter queue | Detects persistent delivery failures |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to the configured dead-letter queue | Detects DLQ redrive problems |
| `PublishSize` | Size of published messages | Helps understand message-size distribution and traffic characteristics |
| `SMSSuccessRate` | Success rate of SMS message delivery | Monitors SMS delivery performance |

Metric availability and dimensions depend on the SNS feature, endpoint type, and monitoring configuration. Verify the exact metric and dimensions exposed for the resource before building alarms.

### Message publishing metrics

#### NumberOfMessagesPublished

This metric measures messages successfully published to an SNS topic.

It is useful for:

- Measuring publishing throughput.
- Identifying unexpected traffic drops.
- Comparing publishing activity with downstream delivery.
- Detecting abnormal traffic spikes.

A sudden reduction may indicate:

- Publisher application failures.
- Authentication or authorization problems.
- Network connectivity issues.
- Incorrect topic configuration.
- Reduced upstream business activity.

A low message count is not necessarily an SNS failure. It must be compared with expected application traffic.

#### PublishSize

`PublishSize` measures the size of published messages.

It helps identify changes in payload size that may affect:

- Publishing costs.
- Network transfer.
- Downstream processing.
- Message-size limits.
- Application serialization overhead.

Large payloads should be evaluated carefully. For event-driven systems, publishing a reference to an object stored in S3 is often preferable to distributing large documents through SNS.

### Notification delivery metrics

#### NumberOfNotificationsDelivered

This metric measures successful notification delivery to subscribed endpoints.

It helps determine whether SNS is successfully distributing published messages.

For example, an SNS topic may publish 10,000 messages, but only 9,800 notifications may be delivered during the observed period.

The difference requires investigation, but it should not automatically be interpreted as message loss. Possible explanations include:

- Subscription filter policies.
- Delivery retries.
- Different metric aggregation periods.
- Endpoint failures.
- Subscription configuration changes.

SNS delivery success means the endpoint accepted the notification according to the relevant protocol. It does not guarantee that the consumer completed its business operation.

#### NumberOfNotificationsFailed

This metric measures notification delivery failures.

Potential causes include:

- Unavailable HTTP/S endpoints.
- SQS authorization failures.
- Invalid or deleted endpoints.
- Lambda invocation permission problems.
- Endpoint throttling.
- Delivery timeouts.

A sustained increase is a strong signal that the messaging pipeline requires investigation.

### Filtering metrics

SNS subscription filter policies allow subscribers to receive only messages matching specified attributes or message-body properties.

Filtering metrics help distinguish intentional message exclusion from failed delivery.

For example, an order topic may publish events for multiple event types:

```json
{
  "event_type": "order_created",
  "order_id": "ord-1001",
  "customer_id": "cust-204"
}
```

A subscription interested only in `order_created` events should not receive unrelated events.

A high filtering count may be expected. However, an unexpected increase can indicate:

- A publisher changed message attributes.
- A filter policy was modified incorrectly.
- Message-body structure changed.
- Consumers are using outdated filter assumptions.

Do not treat filtered notifications as delivery failures. Monitor them as a separate signal.

### Dead-letter queue metrics

SNS subscriptions can use SQS dead-letter queues to retain notifications that cannot be delivered after the configured retry policy is exhausted.

Important metrics include:

- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`

The first identifies notifications successfully moved to the DLQ. The second identifies failures while attempting to move notifications to the DLQ.

A nonzero DLQ count should trigger investigation when the subscription is expected to deliver reliably.

A failed redrive is especially important because the configured recovery path is itself unavailable or misconfigured.

## Metric Dimensions and Granularity

CloudWatch metrics are identified by their namespace, metric name, and dimensions.

SNS commonly exposes metrics with a `TopicName` dimension. Subscription delivery metrics can also be associated with subscription-level dimensions where supported.

Example dimensions:

```text
Namespace: AWS/SNS
MetricName: NumberOfMessagesPublished
Dimensions:
  TopicName: order-events
```

For subscription-level monitoring, use the dimensions actually published for the relevant metric and endpoint.

### Why dimensions matter

Suppose an account has three topics:

- `order-events`
- `payment-events`
- `notification-events`

An account-wide view can hide a failure affecting only one topic.

Topic-level dimensions allow independent monitoring and alerting.

Subscription-level metrics are useful when multiple subscribers have different reliability requirements.

### Inspect available metrics with AWS CLI

List metrics in the SNS namespace:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS
```

Filter for a specific topic:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --dimensions Name=TopicName,Value=order-events
```

Inspect a specific metric:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed
```

A metric may not appear if it has not recently been published or if the selected dimensions do not match the available metric series.

Avoid assuming that every SNS metric is available with every possible dimension combination.

## Measuring Delivery Reliability

A useful operational indicator is the relationship between published messages, delivered notifications, and failed notifications.

However, these metrics must be interpreted carefully because SNS supports multiple subscriptions, filtering, retries, and different delivery protocols.

### Delivery failure rate

A practical failure-rate calculation is:

\[
FailureRate =
\frac{FailedNotifications}
{DeliveredNotifications + FailedNotifications}
\times 100
\]

This is an application-level monitoring calculation, not a native SNS metric.

For example:

- Delivered notifications: 9,900
- Failed notifications: 100

\[
FailureRate =
\frac{100}{9900 + 100}
\times 100
= 1\%
\]

A sustained increase may indicate endpoint instability or configuration problems.

Do not use this calculation as a universal message-loss rate. It does not account for filtering, retries still in progress, metric aggregation differences, or every subscription-specific delivery state.

### Published-to-delivered comparison

Comparing published and delivered metrics helps identify changes in distribution behavior.

However, the following values are not necessarily equal:

```text
NumberOfMessagesPublished
NumberOfNotificationsDelivered
```

A single published message can generate multiple notifications when a topic has multiple subscriptions.

A subscription filter policy can also intentionally exclude a notification.

For meaningful comparisons:

- Compare metrics over aligned periods.
- Account for the number of subscriptions.
- Consider subscription filtering.
- Inspect delivery failures separately.
- Monitor individual subscriber endpoints.
- Avoid treating aggregate metric differences as proof of message loss.

## Monitoring SNS Delivery to Different Endpoints

SNS supports multiple subscriber protocols. Each endpoint has different operational characteristics and monitoring requirements.

### SNS to SQS

SNS-to-SQS is a common pattern for asynchronous backend processing.

```mermaid
flowchart LR
    A[Publisher Service] --> B[SNS Topic]
    B --> C[SQS Queue]
    C --> D[Worker Service]
    D --> E[PostgreSQL]
```

Monitor SNS delivery and SQS consumption independently.

| Component | Important signals |
|---|---|
| SNS topic | Published messages, notifications delivered, failures |
| SQS queue | Visible messages, not-visible messages, oldest message age |
| Worker | Processing success, errors, execution duration |
| Database | Connection failures, query latency, transaction errors |

Important SQS metrics include:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`
- `NumberOfMessagesSent`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`

A growing SQS backlog does not necessarily indicate SNS delivery failure. SNS may be delivering successfully while workers cannot process messages quickly enough.

Production considerations:

- Configure an SQS dead-letter queue for failed message processing.
- Set visibility timeout according to processing duration.
- Make consumers idempotent.
- Monitor queue age, not only queue depth.
- Ensure the SQS queue policy permits the intended SNS topic to send messages.
- Use long polling to reduce unnecessary empty receives.

### SNS to Lambda

SNS can invoke Lambda functions directly.

```mermaid
flowchart LR
    A[Publisher] --> B[SNS Topic]
    B --> C[Lambda Function]
    C --> D[Business Logic]
    D --> E[External Service or Database]
```

Monitor both SNS delivery metrics and Lambda execution metrics.

| Lambda metric | Purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Failed function executions |
| `Throttles` | Invocations rejected because concurrency limits were reached |
| `Duration` | Function execution time |
| `ConcurrentExecutions` | Concurrent function executions |

A Lambda invocation failure may be associated with SNS delivery behavior, function execution errors, permissions, or downstream dependencies.

SNS retries delivery for supported Lambda endpoints when invocation fails. Configure an SNS subscription DLQ where appropriate and monitor redrive metrics.

Do not assume that successful invocation means successful business processing. Application-level metrics must capture downstream transaction and processing outcomes.

### SNS to HTTP/S endpoints

SNS can send notifications to public HTTP/S endpoints.

A typical request lifecycle is:

1. SNS receives a published message.
2. SNS selects eligible subscriptions.
3. SNS sends an HTTP POST request to the endpoint.
4. The endpoint returns an HTTP response.
5. SNS considers the response when determining delivery success or retry behavior.

Monitor:

- Delivery failures.
- Endpoint availability.
- HTTP response codes.
- Request processing latency.
- Network timeouts.
- Endpoint throttling.
- Application-level processing failures.

The receiving application should validate SNS message authenticity using the appropriate SNS signature-verification mechanism before trusting the notification.

For webhook consumers, acknowledge delivery only after the notification has been durably accepted. If processing is expensive, persist the message and process it asynchronously.

## Application-Level Monitoring

Native SNS metrics provide service-level visibility, but they do not describe the complete business-processing lifecycle.

A production backend should publish application-level metrics around publishing and consumption.

### Recommended custom metrics

| Metric | Description | Why it matters |
|---|---|---|
| `SNSPublishLatency` | Time taken by the publisher operation | Detects publishing performance degradation |
| `SNSPublishErrors` | Application-observed publishing failures | Detects publisher-side problems |
| `SNSMessagesProcessed` | Successfully processed notifications | Measures business processing throughput |
| `SNSMessageProcessingErrors` | Failed business processing operations | Detects consumer failures |
| `SNSMessageProcessingLatency` | Time taken to process a notification | Measures consumer performance |
| `SNSMessageEndToEndLatency` | Time from event creation to successful processing | Measures overall pipeline latency |
| `SNSDuplicateMessages` | Duplicate events detected by consumers | Tracks duplicate delivery impact |

These are recommended application-defined metrics, not native `AWS/SNS` metrics.

### Example: Python publisher instrumentation

A FastAPI service can instrument publishing operations using structured logs and application metrics.

```python
import json
import logging
import time
from datetime import UTC, datetime

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sns = boto3.client("sns")


def publish_order_event(
    topic_arn: str,
    order_id: str,
    customer_id: str,
) -> str:
    event = {
        "event_id": f"order:{order_id}:created",
        "event_type": "order_created",
        "order_id": order_id,
        "customer_id": customer_id,
        "occurred_at": datetime.now(UTC).isoformat(),
    }

    started_at = time.perf_counter()

    try:
        response = sns.publish(
            TopicArn=topic_arn,
            Message=json.dumps(event),
            Subject="Order Created",
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "order_created",
                }
            },
        )

        latency_ms = (time.perf_counter() - started_at) * 1000

        logger.info(
            "SNS publish succeeded",
            extra={
                "event_id": event["event_id"],
                "topic_arn": topic_arn,
                "message_id": response["MessageId"],
                "publish_latency_ms": latency_ms,
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        latency_ms = (time.perf_counter() - started_at) * 1000

        logger.exception(
            "SNS publish failed",
            extra={
                "event_id": event["event_id"],
                "topic_arn": topic_arn,
                "publish_latency_ms": latency_ms,
            },
        )
        raise
```

Production considerations:

- Store the topic ARN in configuration rather than hardcoding it.
- Use IAM roles instead of static AWS credentials.
- Configure bounded retries and appropriate timeouts.
- Avoid logging sensitive message payloads.
- Use stable event identifiers for deduplication and tracing.
- Instrument application-level success and failure counters.
- Consider a transactional outbox when publishing must remain consistent with database transactions.

The SNS `MessageId` identifies the published SNS message. It should not be treated as a business event identifier or a universal deduplication key.

### End-to-end correlation

A distributed messaging workflow should carry a stable correlation identifier across services.

Example event:

```json
{
  "event_id": "evt-8d92f3",
  "correlation_id": "req-4a2c91",
  "event_type": "payment_completed",
  "occurred_at": "2026-11-25T18:30:00Z",
  "data": {
    "payment_id": "pay-10021",
    "order_id": "ord-20015"
  }
}
```

Use these identifiers in:

- Publisher logs.
- SNS message attributes.
- Consumer logs.
- Database audit records.
- Distributed traces.
- Failure and retry diagnostics.

This makes it possible to trace an event across independently deployed microservices.

## CloudWatch Dashboards

A CloudWatch dashboard provides a consolidated view of SNS topic health and subscriber behavior.

A production dashboard should separate publishing, delivery, and downstream processing.

### Recommended dashboard sections

| Dashboard section | Metrics |
|---|---|
| Publishing activity | `NumberOfMessagesPublished`, `PublishSize` |
| Delivery health | `NumberOfNotificationsDelivered`, `NumberOfNotificationsFailed` |
| Filtering | `NumberOfNotificationsFilteredOut` and available filtering breakdowns |
| DLQ activity | `NumberOfNotificationsRedrivenToDlq`, `NumberOfNotificationsFailedToRedriveToDlq` |
| Subscriber health | SQS, Lambda, or HTTP endpoint metrics |
| Application processing | Custom success, error, and latency metrics |
| Operational health | Alarm states and recent configuration changes |

### Example: CloudWatch dashboard using AWS CLI

The following example creates a dashboard for an SNS topic.

```bash
aws cloudwatch put-dashboard \
  --dashboard-name SNS-OrderEvents \
  --dashboard-body file://sns-dashboard.json
```

Example `sns-dashboard.json`:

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
        "title": "SNS Messages Published",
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
        "title": "SNS Delivery Failures",
        "view": "timeSeries",
        "region": "ap-south-1",
        "stat": "Sum",
        "period": 300,
        "metrics": [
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
        "title": "SNS Notifications Delivered",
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
        "title": "SNS Notifications Redriven to DLQ",
        "view": "timeSeries",
        "region": "ap-south-1",
        "stat": "Sum",
        "period": 300,
        "metrics": [
          [
            "AWS/SNS",
            "NumberOfNotificationsRedrivenToDlq",
            "TopicName",
            "order-events"
          ]
        ]
      }
    }
  ]
}
```

The example uses topic-level dimensions. Confirm that the selected metric series is available with those dimensions in the target account and region.

### Dashboard design recommendations

- Separate topic-level and subscription-level views.
- Use `Sum` for event counts over a period.
- Use `Average`, `Maximum`, or percentiles where appropriate for latency metrics.
- Include SQS and Lambda metrics when those services are subscribers.
- Use consistent periods when comparing related metrics.
- Avoid dashboards containing only aggregate account-wide metrics.
- Include deployment and configuration-change context when investigating sudden metric changes.

## CloudWatch Alarms

CloudWatch alarms detect abnormal metric behavior and initiate operational notifications or automated responses.

SNS monitoring should prioritize actionable failure conditions rather than creating alarms for every available metric.

### Recommended alarm candidates

| Alarm | Metric | Example condition | Operational response |
|---|---|---|---|
| SNS delivery failures | `NumberOfNotificationsFailed` | Greater than zero over consecutive periods | Inspect endpoint health and delivery configuration |
| DLQ redrive activity | `NumberOfNotificationsRedrivenToDlq` | Greater than zero | Investigate failed notifications |
| DLQ redrive failure | `NumberOfNotificationsFailedToRedriveToDlq` | Greater than zero | Check DLQ permissions and availability |
| Publishing drop | `NumberOfMessagesPublished` | Below expected baseline | Inspect publisher and upstream workload |
| Unexpected filtering | `NumberOfNotificationsFilteredOut` | Above expected baseline | Review subscription filter policies |
| Consumer backlog | `ApproximateAgeOfOldestMessage` | Above processing SLO | Investigate consumer capacity and dependencies |
| Lambda failures | `Errors` | Above acceptable threshold | Inspect function logs and dependencies |
| Lambda throttling | `Throttles` | Greater than zero during sustained traffic | Review concurrency and scaling |

Thresholds should reflect service-level objectives, traffic patterns, and business impact.

For example, a payment-event subscription may require immediate attention when delivery failures occur, while a low-priority analytics subscription may tolerate temporary delivery delays.

### Example: Create an SNS delivery failure alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name SNS-OrderEvents-DeliveryFailures \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=order-events \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts
```

The alarm publishes notifications to an operational SNS topic when its state changes to `ALARM`.

The notification topic must have an appropriate subscription, and the receiving principal must be authorized to publish to it.

### Alarm design considerations

**Missing data**

SNS metrics may not be emitted continuously when a topic is inactive. Treating missing data as breaching can create false alarms for low-volume topics.

Possible policies include:

- `notBreaching`: appropriate when missing data is expected during inactivity.
- `breaching`: appropriate when the metric is expected continuously and absence indicates a failure.
- `ignore`: retain the previous alarm state.
- `missing`: allow CloudWatch to evaluate the alarm as having insufficient data.

Choose the behavior based on expected traffic and the monitoring objective.

**Low-volume topics**

A single failure can be operationally important even when the total failure rate is low. Use absolute failure-count alarms for critical workflows and evaluate sustained rates for high-volume workloads.

**Composite alarms**

Composite alarms combine multiple alarm states into a higher-level operational condition.

For example, a service-level alarm might combine:

- SNS delivery failures.
- SQS backlog growth.
- Consumer application errors.

This reduces alert noise when several related signals describe the same incident.

## Monitoring Delivery Latency

SNS delivery latency is an important part of asynchronous application performance.

However, native SNS metrics should not be confused with end-to-end business latency.

A complete latency measurement can be divided into:

```text
Event creation
    |
    v
Publisher processing
    |
    v
SNS publishing
    |
    v
SNS endpoint delivery
    |
    v
Consumer execution
    |
    v
Business operation completed
```

### Latency categories

| Latency | Measurement point |
|---|---|
| Publisher latency | Time taken by the application to publish |
| SNS delivery latency | Time between SNS acceptance and endpoint delivery |
| Consumer queue delay | Time between queue acceptance and consumer processing |
| Consumer processing latency | Time spent executing business logic |
| End-to-end latency | Time between event creation and successful business completion |

SNS does not provide one universal native metric representing the complete end-to-end latency of every subscription workflow.

Measure end-to-end latency through event timestamps and consumer instrumentation.

### Example: Measure processing latency

```python
from datetime import UTC, datetime


def calculate_processing_latency(event: dict) -> float:
    occurred_at = datetime.fromisoformat(
        event["occurred_at"].replace("Z", "+00:00")
    )

    processed_at = datetime.now(UTC)

    return (processed_at - occurred_at).total_seconds()
```

Validate timestamps and account for clock synchronization. If producers and consumers have inconsistent clocks, timestamp-based latency measurements can become misleading.

For accurate operational analysis:

- Synchronize host clocks.
- Preserve event creation timestamps.
- Record consumer processing timestamps.
- Track latency distributions rather than averages alone.
- Monitor p95 and p99 latency where the telemetry system supports them.

## Logging and Distributed Tracing

CloudWatch metrics indicate that a problem exists. Logs and traces help identify its cause.

### CloudWatch Logs

SNS itself does not provide a universal message-payload logging facility for all delivery protocols.

Use the logging capabilities of publishers and subscribers.

Recommended publisher log fields:

```json
{
  "timestamp": "2026-11-25T18:30:00Z",
  "level": "INFO",
  "service": "order-api",
  "event_id": "evt-8d92f3",
  "topic": "order-events",
  "sns_message_id": "sns-message-id",
  "operation": "publish",
  "status": "success"
}
```

Recommended consumer log fields:

```json
{
  "timestamp": "2026-11-25T18:30:02Z",
  "level": "INFO",
  "service": "order-worker",
  "event_id": "evt-8d92f3",
  "correlation_id": "req-4a2c91",
  "operation": "process_event",
  "status": "success",
  "processing_duration_ms": 125
}
```

Avoid logging:

- Credentials.
- Authentication tokens.
- Payment details.
- Sensitive personal information.
- Entire message payloads unless explicitly required and protected.

### AWS X-Ray and distributed tracing

Distributed tracing helps follow requests across publisher and consumer services.

SNS can participate in tracing workflows through supported AWS service integrations and trace-context propagation patterns.

For custom publisher and consumer services:

- Propagate trace context using supported message attributes.
- Instrument application code with OpenTelemetry or AWS X-Ray-compatible tracing.
- Create spans around publishing and message processing.
- Record event and correlation identifiers as trace attributes.
- Avoid assuming that trace context is automatically propagated through every SNS subscription protocol and consumer integration.

A trace should make it possible to distinguish publisher latency, message-delivery delay, and downstream processing time.

## CloudTrail and SNS Configuration Auditing

CloudTrail records SNS API activity and helps identify configuration changes that affect message delivery.

Important operations include:

| API operation | Operational significance |
|---|---|
| `CreateTopic` | New topic creation |
| `DeleteTopic` | Topic deletion |
| `Subscribe` | Subscription creation |
| `Unsubscribe` | Subscription removal |
| `SetSubscriptionAttributes` | Subscription configuration changes |
| `SetTopicAttributes` | Topic configuration changes |
| `Publish` | Message publishing activity |
| `AddPermission` | Topic permission changes |
| `RemovePermission` | Topic permission removal |

CloudTrail management events provide visibility into control-plane changes. SNS publishing activity should be monitored according to the event type and CloudTrail event classification supported by the service and trail configuration.

Do not assume every SNS API operation is a management event or that all publishing activity is automatically captured in the same way.

### Inspect recent SNS events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
  --max-results 50
```

Use CloudTrail Lake or an S3-backed trail with Athena for longer-term analysis and historical investigations.

### Audit important configuration changes

Monitor changes to:

- Topic access policies.
- Subscription protocols and endpoints.
- Subscription filter policies.
- Raw message delivery settings.
- Subscription DLQ configuration.
- Delivery retry policies.
- Encryption settings.
- Topic creation and deletion.

Restrict permissions for modifying production topics and subscriptions. Use infrastructure as code to make configuration changes reviewable and reproducible.

## Operational Troubleshooting

A structured investigation should identify whether the failure occurred during publishing, SNS delivery, or consumer processing.

### Troubleshooting workflow

```mermaid
flowchart TD
    A[Message Not Processed] --> B{Publisher received MessageId?}
    B -->|No| C[Inspect Publisher Errors and IAM]
    B -->|Yes| D{SNS Delivery Failure?}

    D -->|Yes| E[Inspect Subscription Endpoint and Retry Policy]
    D -->|No| F{Message Filtered?}

    F -->|Yes| G[Inspect Filter Policy and Message Attributes]
    F -->|No| H{Subscriber Received Message?}

    H -->|No| I[Inspect Subscription and Delivery Configuration]
    H -->|Yes| J{Business Processing Successful?}

    J -->|No| K[Inspect Consumer Logs and DLQ]
    J -->|Yes| L[Verify End-to-End Completion]
```

### Common failure scenarios

| Symptom | Possible cause | Investigation |
|---|---|---|
| No messages published | Publisher failure or inactive upstream workflow | Inspect publisher logs, IAM permissions, and upstream activity |
| Messages published but not delivered | Subscription failure or endpoint unavailability | Inspect notification delivery metrics and subscription configuration |
| Unexpectedly low delivery count | Filter policies or endpoint failures | Compare filtering and delivery metrics |
| SNS delivery failures increase | Endpoint timeout, permission issue, or throttling | Inspect subscriber health and delivery configuration |
| Messages appear in SQS but are not processed | Consumer failure or insufficient capacity | Inspect queue age, worker logs, and downstream dependencies |
| Lambda subscriber reports errors | Function execution failure | Inspect Lambda logs, duration, and downstream dependencies |
| Notifications accumulate in DLQ | Persistent delivery failures | Inspect original endpoint, retry configuration, and DLQ messages |
| DLQ redrive failures increase | DLQ permissions or configuration problem | Validate queue policy, encryption permissions, and DLQ availability |
| Duplicate business operations | At-least-once delivery or retry behavior | Implement idempotency and deduplication |
| No CloudWatch datapoints | Inactive topic, wrong dimensions, or metric not emitted | Verify metric availability and dimensions |

### Investigating an SNS topic

Retrieve topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

List subscriptions:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

Inspect subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:order-events:subscription-id
```

Check the subscription configuration for:

- Protocol and endpoint.
- Filter policy.
- Raw message delivery.
- Redrive policy.
- Delivery policy where supported.
- Subscription confirmation status.

Do not expose topic ARNs, endpoint URLs, or message content in public troubleshooting logs.

## Reliability and Monitoring Best Practices

### Monitor each stage independently

Use separate signals for:

- Publishing activity.
- SNS delivery.
- Subscription filtering.
- DLQ redrive.
- Subscriber processing.
- Business completion.

This prevents successful delivery from being mistaken for successful processing.

### Implement idempotent consumers

SNS delivery and retry behavior can result in duplicate notifications.

Consumers should use stable event identifiers and enforce idempotency at the business-operation boundary.

For example, a payment consumer can enforce a unique constraint on the event identifier or payment operation identifier in PostgreSQL.

Do not rely on SNS `MessageId` alone as the business-level deduplication key.

### Use dead-letter queues

Configure subscription DLQs for supported delivery protocols and monitor both successful and failed redrive operations.

DLQs require their own operational procedures:

- Retention configuration.
- Access control.
- Encryption.
- Alerting.
- Inspection tooling.
- Controlled replay.
- Duplicate-processing safeguards.

A DLQ without monitoring and recovery ownership is only a place where failures accumulate.

### Monitor downstream dependencies

SNS may deliver notifications successfully while consumers fail because of:

- PostgreSQL connection exhaustion.
- Redis outages.
- REST API timeouts.
- gRPC failures.
- External service throttling.
- Kubernetes resource pressure.

Monitor downstream systems alongside SNS.

### Control metric cardinality

Custom CloudWatch metrics can become expensive when dimensions have excessive cardinality.

Avoid using values such as these as metric dimensions:

- Individual customer IDs.
- Request IDs.
- Event IDs.
- Arbitrary message identifiers.

Use low-cardinality dimensions such as service, environment, topic, and event type. Put high-cardinality identifiers in structured logs and traces.

### Review monitoring costs

Monitoring itself contributes to operational costs.

Account for:

- Custom CloudWatch metrics.
- CloudWatch dashboards.
- Alarm usage.
- Log ingestion and retention.
- Trace ingestion and retention.
- Cross-account and cross-Region observability requirements.

Use retention policies and metric aggregation strategies appropriate to the operational value of the data.

## Security Considerations

Monitoring infrastructure can expose sensitive operational information if permissions are too broad.

Apply least-privilege access to:

- CloudWatch dashboards and metrics.
- CloudWatch Logs.
- CloudTrail trails and event data.
- SNS topics used for alert delivery.
- SQS dead-letter queues.
- Application telemetry systems.

Additional recommendations:

- Encrypt SNS topics and relevant SQS queues using AWS KMS where required.
- Restrict topic policies to approved publishers and subscribers.
- Protect CloudTrail log storage from unauthorized modification.
- Avoid sensitive payloads in logs and metric dimensions.
- Use IAM roles for applications running on EC2, ECS, EKS, or Lambda.
- Monitor unauthorized topic and subscription configuration changes.
- Validate SNS signatures for HTTP/S notification consumers.
- Ensure alert topics do not become publicly publishable or subscribable.

Monitoring permissions should be separated from permissions that allow changing production messaging resources.

## Production Monitoring Checklist

| Area | Production requirement |
|---|---|
| Publishing | Track successful publishes, failures, and latency |
| Delivery | Monitor delivered and failed notifications |
| Filtering | Monitor unexpected changes in filtered notifications |
| Subscriptions | Validate endpoint configuration and subscription health |
| SQS | Monitor backlog, oldest message age, and DLQ activity |
| Lambda | Monitor errors, throttling, duration, and concurrency |
| HTTP/S | Monitor endpoint availability, latency, and delivery failures |
| Application | Track business processing success and failure |
| Reliability | Implement idempotency and controlled retry behavior |
| Observability | Use structured logs and correlation identifiers |
| Alerting | Configure actionable alarms with appropriate missing-data treatment |
| Auditing | Monitor topic and subscription configuration changes |
| Security | Apply least-privilege policies and protect telemetry |
| Cost | Review metrics, alarms, dashboards, logs, and trace retention |

## Key Takeaways

- SNS monitoring must distinguish publishing success, endpoint delivery success, and successful business processing.
- CloudWatch metrics in `AWS/SNS` provide visibility into publishing, delivery failures, filtering, and DLQ activity.
- Monitor subscriber-specific services such as SQS and Lambda independently because SNS delivery does not guarantee consumer completion.
- Use application-level metrics, structured logs, and distributed tracing to measure end-to-end processing reliability and latency.
- Combine CloudWatch alarms, CloudTrail auditing, idempotent consumers, and monitored DLQs to build an operationally reliable messaging pipeline.