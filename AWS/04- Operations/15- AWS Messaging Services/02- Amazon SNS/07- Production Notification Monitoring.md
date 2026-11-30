# 07- Production Notification Monitoring

## Overview

Amazon SNS is commonly used to distribute business events, operational notifications, and system alerts across distributed backend services. In production environments, monitoring must go beyond confirming that messages were published or delivered.

A reliable notification monitoring strategy should establish whether:

- Applications are publishing the expected events.
- SNS is delivering notifications to subscribed endpoints.
- Subscriptions are filtering messages as intended.
- Downstream consumers are processing notifications successfully.
- Failed deliveries are retained and recoverable.
- Notification latency remains within business requirements.
- Operational alerts reach the appropriate teams.

SNS provides delivery metrics and retry mechanisms, but it does not guarantee successful business processing. A notification can be successfully delivered to SQS or Lambda while the downstream business operation subsequently fails.

Production monitoring therefore requires multiple layers of observability: SNS metrics, endpoint metrics, application telemetry, structured logs, distributed tracing, and operational alerting.

## Production Notification Monitoring Architecture

A production notification pipeline typically includes producers, SNS topics, subscriptions, downstream consumers, and monitoring infrastructure.

```mermaid
flowchart TD
    A[Backend Services] --> B[Amazon SNS Topic]
    B --> C[SNS Subscription]

    C --> D[SQS Queue]
    C --> E[Lambda Function]
    C --> F[HTTP/S Endpoint]

    D --> G[Consumer Service]
    G --> H[Business Processing]

    E --> H
    F --> H

    B --> I[SNS CloudWatch Metrics]
    D --> J[SQS CloudWatch Metrics]
    E --> K[Lambda CloudWatch Metrics]
    G --> L[Application Metrics]

    I --> M[Monitoring Dashboard]
    J --> M
    K --> M
    L --> M

    M --> N[CloudWatch Alarms]
    N --> O[Operations SNS Topic]
    O --> P[Incident Management]
```

### Monitoring layers

| Layer | What to monitor | Primary purpose |
|---|---|---|
| Producer | Publish attempts, failures, latency, retries | Detect event-generation and publishing problems |
| SNS topic | Published messages, message size | Monitor publishing activity |
| SNS subscription | Delivery success, failures, filtering, redrive | Detect notification delivery problems |
| SQS | Queue depth, oldest message age, receives, deletes | Detect consumer backlog |
| Lambda | Invocations, errors, throttles, duration | Detect execution failures |
| HTTP/S endpoint | Availability, response codes, latency | Detect endpoint delivery problems |
| Business processing | Success, failure, processing duration | Verify actual business completion |
| Operations | Alarm state, incident delivery, recovery status | Coordinate incident response |

## Defining Notification Health

Notification health should be measured using operational signals rather than a single metric.

A production notification pipeline should have explicit health indicators.

### Publishing health

Publishing health measures whether the producer can submit events to SNS.

Important indicators:

- Publish success rate.
- Publish failure count.
- Publish latency.
- Retry count.
- Message volume.
- Unexpected publishing volume drops.

A successful SNS `Publish` API response indicates that SNS accepted the message for processing. It does not establish that every subscription received the notification.

### Delivery health

Delivery health measures whether SNS successfully delivers notifications to subscribed endpoints.

Important indicators:

- Successful notification deliveries.
- Failed notification deliveries.
- Delivery failure ratio.
- Subscription filtering activity.
- Dead-letter queue redrive activity.

SNS delivery metrics should be interpreted at the correct topic or subscription scope. Metrics and dimensions vary by protocol and metric.

### Processing health

Processing health measures whether downstream services successfully complete their work.

For example, an order event might be delivered successfully to SQS, but the consumer could fail because PostgreSQL is unavailable.

Monitor:

- Consumer processing success rate.
- Consumer processing failures.
- Processing latency.
- Retry count.
- Queue backlog.
- Oldest unprocessed message age.
- Duplicate event count.
- Business transaction completion.

### End-to-end health

End-to-end health measures the time between business event creation and successful business processing.

\[
T_{\text{end-to-end}} =
T_{\text{processing-complete}} -
T_{\text{event-created}}
\]

This measurement should use timestamps captured by the application rather than assuming that SNS delivery metrics represent complete business latency.

## Key SNS Metrics

SNS publishes metrics under the `AWS/SNS` CloudWatch namespace.

| Metric | Description | Monitoring purpose |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages published | Detect publishing volume changes |
| `PublishSize` | Size of published messages | Monitor message-size trends |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered | Monitor delivery activity |
| `NumberOfNotificationsFailed` | Notifications that failed delivery | Detect delivery problems |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by subscription filtering | Monitor filtering behavior |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered by message attributes | Diagnose attribute-based filtering |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered by message body | Diagnose body-based filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to subscription DLQs | Monitor failed delivery recovery |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to DLQs | Detect recovery-path failures |
| `SMSSuccessRate` | SMS delivery success rate | Monitor SMS delivery quality |

### Important metric interpretation

Do not assume that all SNS metrics use identical dimensions.

Common dimensions include `TopicName`, while subscription-level metrics may expose additional dimensions depending on the metric and protocol.

Inspect the actual metric series in CloudWatch before creating alarms.

Also distinguish between:

- Publishing activity.
- Subscription delivery.
- Filtering.
- Endpoint processing.
- Business completion.

For example, a high filtering count does not necessarily indicate a delivery failure. It may be expected behavior for a subscription with a restrictive filter policy.

## Monitoring Notification Delivery by Protocol

SNS supports multiple subscription protocols. Each protocol has different failure modes and operational requirements.

### SNS to SQS

SQS is commonly used when consumers require buffering, independent scaling, and controlled processing.

```mermaid
flowchart LR
    A[Producer] --> B[SNS Topic]
    B --> C[SQS Queue]
    C --> D[Consumer Service]
    D --> E[Database]
```

Monitor SNS delivery and SQS processing independently.

| Metric | Namespace | Purpose |
|---|---|---|
| `NumberOfNotificationsDelivered` | `AWS/SNS` | Monitor SNS delivery to the subscription |
| `ApproximateNumberOfMessagesVisible` | `AWS/SQS` | Monitor messages waiting for processing |
| `ApproximateNumberOfMessagesNotVisible` | `AWS/SQS` | Monitor messages currently being processed |
| `ApproximateAgeOfOldestMessage` | `AWS/SQS` | Detect processing delays |
| `NumberOfMessagesReceived` | `AWS/SQS` | Monitor consumer retrieval activity |
| `NumberOfMessagesDeleted` | `AWS/SQS` | Monitor successful queue removal |

Operational scenarios:

| Condition | Possible cause | Investigation |
|---|---|---|
| SNS delivery failures increase | Queue access policy or endpoint configuration problem | Inspect subscription configuration and SQS permissions |
| Visible messages increase | Consumer capacity is insufficient | Check consumer replicas and processing latency |
| Oldest message age increases | Consumers are slow or unavailable | Inspect application logs and dependencies |
| Received messages increase but deleted messages do not | Processing failures or repeated visibility-timeout expiration | Inspect consumer errors and retry behavior |
| DLQ depth increases | Messages repeatedly fail processing | Inspect failure reasons and replay procedures |

A successful SNS-to-SQS delivery does not prove that the consumer processed the message.

### SNS to Lambda

SNS can invoke Lambda functions directly.

```mermaid
flowchart LR
    A[Producer] --> B[SNS Topic]
    B --> C[Lambda Function]
    C --> D[Business Logic]
    D --> E[External API or Database]
```

Monitor SNS and Lambda separately.

| Metric | Namespace | Purpose |
|---|---|---|
| `NumberOfNotificationsDelivered` | `AWS/SNS` | Monitor notification delivery |
| `Invocations` | `AWS/Lambda` | Monitor function execution |
| `Errors` | `AWS/Lambda` | Detect function failures |
| `Throttles` | `AWS/Lambda` | Detect concurrency or quota constraints |
| `Duration` | `AWS/Lambda` | Monitor execution latency |
| `ConcurrentExecutions` | `AWS/Lambda` | Monitor concurrency utilization |

Investigate:

- Lambda execution errors.
- Concurrency exhaustion.
- Downstream database failures.
- External API timeouts.
- Function timeout configuration.
- Duplicate event processing.

SNS delivery and Lambda execution are different stages. A healthy delivery metric does not guarantee successful business processing.

### SNS to HTTP/S

SNS can deliver notifications to HTTP/S endpoints.

The endpoint must be reachable and correctly configured to receive and acknowledge notifications.

Monitor:

- HTTP response status codes.
- Endpoint availability.
- Request latency.
- Connection failures.
- Request timeouts.
- Subscription confirmation status.
- Signature verification failures.
- Application processing failures.

A typical backend endpoint might expose structured telemetry:

```json
{
  "service": "notification-api",
  "event_id": "evt-123456",
  "endpoint": "/internal/notifications/sns",
  "status": "failed",
  "error_type": "database_timeout",
  "processing_duration_ms": 3200
}
```

Avoid logging sensitive message content. Use event identifiers and correlation IDs to connect delivery attempts with application processing.

## Producer-Side Notification Monitoring

The producer is responsible for generating and publishing business events.

For a Python microservice using Boto3, instrument the publishing operation.

### Metrics to collect

| Metric | Type | Purpose |
|---|---|---|
| `sns_publish_attempts_total` | Counter | Total publish attempts |
| `sns_publish_success_total` | Counter | Successful API publish operations |
| `sns_publish_failures_total` | Counter | Failed publish operations |
| `sns_publish_latency_seconds` | Histogram | Publish API latency |
| `sns_publish_retries_total` | Counter | Number of retries |
| `sns_publish_message_size_bytes` | Histogram | Message-size distribution |

Use bounded dimensions such as:

- Service name.
- Environment.
- Topic category.
- Operation type.

Do not use event IDs, customer IDs, or request IDs as metric dimensions. These create high cardinality and increase monitoring costs.

### Python publishing instrumentation

The following example uses Boto3 and structured application logging.

```python
import json
import logging
import time
from typing import Any

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)


class NotificationPublisher:
    def __init__(
        self,
        topic_arn: str,
        region_name: str,
    ) -> None:
        self.topic_arn = topic_arn
        self.client = boto3.client(
            "sns",
            region_name=region_name,
        )

    def publish(
        self,
        event_id: str,
        event_type: str,
        payload: dict[str, Any],
    ) -> dict[str, Any]:
        started_at = time.perf_counter()

        message = json.dumps(
            {
                "event_id": event_id,
                "event_type": event_type,
                "payload": payload,
            },
            separators=(",", ":"),
        )

        try:
            response = self.client.publish(
                TopicArn=self.topic_arn,
                Message=message,
                MessageAttributes={
                    "event_type": {
                        "DataType": "String",
                        "StringValue": event_type,
                    }
                },
            )

            latency_ms = (
                time.perf_counter() - started_at
            ) * 1000

            logger.info(
                "SNS publish succeeded",
                extra={
                    "event_id": event_id,
                    "event_type": event_type,
                    "message_id": response["MessageId"],
                    "latency_ms": latency_ms,
                },
            )

            return response

        except (BotoCoreError, ClientError):
            latency_ms = (
                time.perf_counter() - started_at
            ) * 1000

            logger.exception(
                "SNS publish failed",
                extra={
                    "event_id": event_id,
                    "event_type": event_type,
                    "latency_ms": latency_ms,
                },
            )
            raise
```

Production considerations:

- Use IAM roles rather than hardcoded AWS credentials.
- Configure SDK timeouts and retry behavior deliberately.
- Avoid unbounded application retries.
- Preserve a stable event ID across retry attempts.
- Do not log sensitive message payloads.
- Separate publish acceptance from downstream processing success.
- Use a transactional outbox when publishing must remain consistent with database transactions.

### Transactional outbox monitoring

A transactional outbox helps prevent inconsistencies between database commits and event publication.

For example, an order service may commit an order to PostgreSQL and store an outbox event in the same transaction. A background publisher then sends the event to SNS.

Monitor:

- Pending outbox records.
- Oldest unpublished event age.
- Publishing attempts.
- Failed publication count.
- Retry backlog.
- Events that exceed the delivery SLA.

```mermaid
flowchart TD
    A[Order API] --> B[PostgreSQL Transaction]
    B --> C[Orders Table]
    B --> D[Outbox Table]

    D --> E[Outbox Publisher]
    E --> F[Amazon SNS]
    F --> G[Subscribers]

    E --> H[Publisher Metrics]
    D --> I[Outbox Backlog Monitoring]
```

This architecture makes event publication observable and recoverable without relying on an unreliable database-plus-network dual write.

## Consumer-Side Notification Monitoring

Consumer monitoring verifies that delivered events are processed successfully.

A consumer should expose metrics for:

- Processing attempts.
- Successful processing.
- Failed processing.
- Processing latency.
- Retry count.
- Duplicate detection.
- Permanently rejected messages.
- Business operation completion.

### Consumer processing lifecycle

```mermaid
sequenceDiagram
    participant SQS as SQS Queue
    participant C as Consumer
    participant DB as PostgreSQL
    participant M as Monitoring

    SQS->>C: Receive notification
    C->>M: Record processing attempt
    C->>DB: Execute business operation

    alt Processing succeeds
        DB-->>C: Commit transaction
        C->>SQS: Delete message
        C->>M: Record success
    else Processing fails
        DB-->>C: Return error
        C->>M: Record failure
        Note over SQS,C: Message becomes eligible for retry
    end
```

### Consumer metrics

| Metric | Purpose |
|---|---|
| `notification_processing_attempts_total` | Measures consumer activity |
| `notification_processing_success_total` | Measures successful processing |
| `notification_processing_failures_total` | Detects processing problems |
| `notification_processing_duration_seconds` | Measures processing latency |
| `notification_duplicate_events_total` | Detects duplicate processing |
| `notification_retry_attempts_total` | Tracks retry activity |
| `notification_dead_lettered_total` | Tracks messages moved to a DLQ |

### Idempotency and duplicate detection

SNS and downstream messaging integrations can produce duplicate processing attempts. Consumers should not assume that each notification is delivered or processed exactly once.

Use a stable event ID and an idempotency mechanism.

For example, a PostgreSQL consumer can maintain a table of processed event identifiers:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Within the same database transaction as the business operation:

```sql
INSERT INTO processed_events (event_id)
VALUES ('evt-123456')
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;
```

If the insert returns no row, the event has already been processed and the consumer can avoid repeating the operation.

The idempotency record and business update must be coordinated transactionally. Otherwise, a crash between the two operations can still create inconsistent processing behavior.

## Notification Latency Monitoring

Latency monitoring is important for event-driven systems with processing SLAs.

Measure latency at multiple stages:

| Measurement | Definition |
|---|---|
| Publish latency | Time taken by the producer's SNS API request |
| Delivery latency | Time between publishing and endpoint receipt, measured by application instrumentation |
| Queue latency | Time a message spends waiting in SQS |
| Processing latency | Time taken by the consumer to process a message |
| End-to-end latency | Time between event creation and business completion |

A useful application event envelope includes timestamps:

```json
{
  "event_id": "evt-123456",
  "event_type": "order.created",
  "occurred_at": "2026-11-26T10:00:00Z",
  "published_at": "2026-11-26T10:00:02Z",
  "payload": {
    "order_id": "order-789"
  }
}
```

The consumer can record `processed_at` when business processing completes.

Use UTC timestamps and synchronized system clocks. For accurate latency calculations, account for clock skew between distributed services.

### Latency objectives

Example operational targets:

| Metric | Example target |
|---|---|
| Producer publish API latency | p95 below 300 ms |
| Queue oldest-message age | Below 60 seconds |
| Consumer processing latency | p95 below 2 seconds |
| End-to-end event processing | p95 below 5 seconds |
| Critical notification recovery | Within defined recovery SLA |

These are illustrative targets. Actual thresholds should be derived from business requirements, traffic patterns, downstream capacity, and service-level objectives.

## Dead-Letter Queue Monitoring and Recovery

A dead-letter queue retains notifications that could not be delivered or processed successfully, depending on where the DLQ is configured.

SNS subscription DLQs and SQS consumer DLQs serve different purposes.

| DLQ type | Captures | Primary purpose |
|---|---|---|
| SNS subscription DLQ | Notifications SNS could not successfully deliver to a subscription endpoint | Recover endpoint delivery failures |
| SQS consumer DLQ | Messages repeatedly received but not successfully processed by consumers | Recover application processing failures |

### Monitoring SNS subscription DLQs

Important SNS metrics:

- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`

Also monitor the associated SQS DLQ:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateAgeOfOldestMessage`

### Monitoring SQS consumer DLQs

Monitor:

- DLQ message count.
- Oldest message age.
- Messages received.
- Redrive activity.
- Failed replay attempts.
- Replay processing results.

### DLQ recovery workflow

```mermaid
flowchart TD
    A[Notification Failure] --> B[Retry Delivery or Processing]
    B --> C{Successful?}

    C -->|Yes| D[Normal Processing]
    C -->|No| E[Move to DLQ]

    E --> F[Inspect Failure]
    F --> G[Correct Root Cause]
    G --> H[Validate Replay Safety]
    H --> I[Redrive or Replay]
    I --> J[Monitor Recovery]
```

Recovery procedures should include:

1. Identify the affected subscription or consumer.
2. Inspect the failure reason.
3. Determine whether the issue is transient or permanent.
4. Correct endpoint, permission, or application problems.
5. Verify that replay will not duplicate business operations.
6. Replay messages using a controlled process.
7. Monitor processing success and remaining DLQ depth.

Do not automatically replay every DLQ message without inspecting its failure reason.

## CloudWatch Dashboards for Production Notifications

A production dashboard should make it possible to identify the failing stage quickly.

Recommended dashboard widgets:

| Widget | Metrics | Purpose |
|---|---|---|
| Publishing volume | `NumberOfMessagesPublished` | Observe event traffic |
| Publishing failures | Application publish failures | Detect producer problems |
| Delivery failures | `NumberOfNotificationsFailed` | Detect subscription delivery problems |
| Delivery activity | `NumberOfNotificationsDelivered` | Observe successful delivery |
| Filtering activity | SNS filtering metrics | Detect unexpected filtering |
| DLQ activity | SNS redrive metrics and SQS DLQ depth | Monitor failed notification recovery |
| Queue backlog | SQS visible messages | Detect consumer saturation |
| Processing failures | Application consumer failure metrics | Detect business processing problems |
| Processing latency | Application processing latency | Detect slow consumers |
| End-to-end latency | Application event timestamps | Verify business SLA compliance |

### Example CloudWatch dashboard definition

The following dashboard monitors SNS publishing and delivery activity.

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
        "title": "SNS Publishing Volume",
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
        "title": "SNS Delivery Failures",
        "view": "timeSeries",
        "region": "ap-south-1",
        "period": 300,
        "stat": "Sum",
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
        "title": "SNS Delivery Success",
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
          ]
        ]
      }
    }
  ]
}
```

The example uses topic-level dimensions for illustration. Confirm that each selected metric is available with the specified dimensions in the target account.

Create the dashboard:

```bash
aws cloudwatch put-dashboard \
  --dashboard-name sns-production-notifications \
  --dashboard-body file://sns-dashboard.json \
  --region ap-south-1
```

Production recommendations:

- Separate publishing, delivery, and consumer processing widgets.
- Use consistent periods when comparing related metrics.
- Include endpoint-specific metrics.
- Display alarm states alongside metric graphs.
- Provide links to relevant runbooks.
- Separate production and non-production dashboards.
- Use infrastructure as code to manage dashboard definitions.

## Production Notification Alarms

CloudWatch alarms should detect actionable failures rather than every metric fluctuation.

### Recommended alarms

| Alarm | Signal | Example condition | Priority |
|---|---|---|---|
| SNS delivery failure | `NumberOfNotificationsFailed` | Failures exceed an operational threshold | High |
| Unexpected publishing drop | `NumberOfMessagesPublished` | Volume falls below expected baseline | Medium or high |
| DLQ redrive failure | `NumberOfNotificationsFailedToRedriveToDlq` | Any failed redrive activity | High |
| DLQ accumulation | SQS visible messages | DLQ depth exceeds an agreed threshold | High |
| Consumer backlog | `ApproximateNumberOfMessagesVisible` | Queue depth grows continuously | High |
| Consumer processing failures | Custom application metric | Failure rate exceeds SLO | High |
| Processing latency | Custom application metric | p95 exceeds the processing objective | Medium or high |
| Alert delivery failure | Operational alert processing metrics | Alert pipeline stops processing | High |

### Alarm for SNS delivery failures

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sns-order-events-delivery-failures \
  --alarm-description "SNS notification delivery failures exceeded threshold" \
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

### Alarm for SQS backlog

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name order-events-queue-backlog \
  --alarm-description "Order event queue backlog exceeded threshold" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=order-events-queue \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 1000 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:operations-alerts \
  --region ap-south-1
```

### Alarm configuration considerations

- Use thresholds derived from actual workload behavior.
- Configure evaluation periods to avoid excessive alert noise.
- Treat missing data according to whether the workload should be continuously active.
- Avoid relying on a single metric for end-to-end health.
- Test alarm actions and operational notification delivery.
- Use anomaly detection for workloads with highly variable traffic where appropriate.

A delivery failure alarm should not be confused with a business-processing failure alarm. They represent different stages of the notification lifecycle.

## Alert Routing and Incident Management

Operational alerts should be routed to the appropriate team based on service ownership and severity.

A dedicated operations SNS topic can distribute CloudWatch alarm notifications to incident-management systems.

```mermaid
flowchart TD
    A[CloudWatch Alarm] --> B[Operations SNS Topic]

    B --> C[Email]
    B --> D[SQS Alert Queue]
    B --> E[HTTP/S Incident Endpoint]

    D --> F[Alert Processing Service]
    E --> G[Incident Management Platform]

    F --> H[Deduplication and Enrichment]
    H --> G
```

### Alert payload requirements

An actionable notification should contain:

- Alarm name.
- Affected service.
- SNS topic or subscription identifier.
- AWS account and Region.
- Alarm state.
- Threshold and observed value.
- Timestamp.
- Dashboard link.
- Runbook link.
- Incident severity.

Avoid sending full message payloads or sensitive customer information in operational notifications.

### Alert severity

| Severity | Example condition | Response |
|---|---|---|
| Critical | Business-critical notifications are not being processed | Immediate incident response |
| High | Delivery failures or DLQ accumulation affect production | Prompt investigation |
| Medium | Processing latency approaches the SLA threshold | Monitor and investigate |
| Low | Noncritical metric deviation | Review during normal operations |

Severity should be determined by business impact, not solely by the number of failed notifications.

## Structured Logging and Distributed Tracing

Metrics indicate that a problem exists. Logs and traces help identify why it occurred.

### Structured logging

Every notification should carry a stable event identifier and relevant correlation metadata.

Example:

```json
{
  "timestamp": "2026-11-26T10:15:30Z",
  "level": "ERROR",
  "service": "order-consumer",
  "event_id": "evt-123456",
  "event_type": "order.created",
  "correlation_id": "req-987654",
  "operation": "process_notification",
  "error_type": "DatabaseTimeout",
  "processing_duration_ms": 3200
}
```

Use consistent field names across producers and consumers.

This allows operators to trace an event across multiple microservices.

### Distributed tracing

A distributed trace can connect:

1. REST API request.
2. Database transaction.
3. Outbox publisher.
4. SNS publishing operation.
5. Consumer processing.
6. Downstream database or external API call.

Use OpenTelemetry-compatible instrumentation where appropriate.

Do not assume that SNS automatically propagates your application's distributed tracing context across every subscription protocol. Include correlation metadata in the event envelope and explicitly propagate trace context through supported integration mechanisms.

### Correlation strategy

A practical event envelope:

```json
{
  "event_id": "evt-123456",
  "event_type": "order.created",
  "schema_version": 1,
  "correlation_id": "req-987654",
  "occurred_at": "2026-11-26T10:00:00Z",
  "producer": "order-service",
  "payload": {
    "order_id": "order-789"
  }
}
```

The event ID identifies the logical event. The correlation ID connects related operations across services.

Do not use correlation IDs as CloudWatch metric dimensions because they create high-cardinality time series.

## Monitoring Notification Reliability

Production notification systems must account for retries, duplicate delivery, transient failures, and downstream outages.

### Retry monitoring

Monitor:

- Publish retry count.
- Delivery failure count.
- Consumer retry attempts.
- Retry exhaustion.
- DLQ accumulation.
- Time spent waiting for recovery.

Unbounded retries can increase load on an already failing dependency.

Use bounded retries with exponential backoff and jitter in application-level retry logic.

### Duplicate notification monitoring

Duplicate notifications may occur due to retries or delivery behavior.

Monitor duplicate event detection and ensure consumers are idempotent.

A duplicate event should not cause:

- Duplicate payments.
- Repeated order creation.
- Multiple email notifications when only one is expected.
- Repeated external API operations.
- Inconsistent database state.

### Backpressure monitoring

Backpressure occurs when downstream consumers cannot process incoming notifications at the rate they arrive.

Monitor:

- Queue depth.
- Oldest message age.
- Consumer concurrency.
- Processing latency.
- Database connection pool utilization.
- External API latency.
- Retry rate.

For Kubernetes-based consumers, also monitor:

- Pod restarts.
- CPU and memory utilization.
- Horizontal Pod Autoscaler activity.
- Consumer replica count.
- Application readiness and liveness failures.

Scaling consumers without checking downstream database capacity can move the bottleneck rather than resolve it.

## High Availability and Disaster Recovery

Monitoring should cover regional and dependency failures.

For critical notification pipelines, evaluate:

- SNS topic availability and configuration.
- Regional service dependencies.
- SQS retention and DLQ recovery.
- Consumer deployment availability.
- Cross-Region recovery requirements.
- Infrastructure configuration backups.
- Replay and reconciliation procedures.

SNS topics and subscriptions are Region-specific resources. A multi-Region recovery strategy requires explicit provisioning and operational procedures in the secondary Region.

Do not assume that enabling a multi-Region CloudTrail trail or CloudWatch dashboard automatically provides notification failover.

### Recovery design

A practical recovery strategy includes:

- Infrastructure as code for recreating topics and subscriptions.
- Version-controlled topic policies and filter policies.
- Durable event storage where replay is required.
- Stable event identifiers.
- Idempotent consumers.
- Documented replay procedures.
- Monitoring for recovery completion.

For business-critical events, maintain a reconciliation process that can compare authoritative business records with downstream processing results.

## Security and Compliance Considerations

Notification monitoring frequently exposes operational metadata that may contain sensitive information.

Recommended controls:

- Use IAM roles for producer and consumer services.
- Apply least-privilege SNS topic policies.
- Encrypt SNS topics where required.
- Protect SQS queues and DLQs.
- Restrict access to CloudWatch dashboards and logs.
- Avoid logging message bodies containing sensitive data.
- Protect operational SNS topics against unauthorized publishing.
- Audit subscription and topic policy changes.
- Retain security logs according to organizational requirements.

Monitoring systems should not become an alternative path for exposing confidential business events.

## Cost and Performance Considerations

Observability introduces additional API calls, metric ingestion, log storage, dashboards, and alarms.

| Area | Cost or performance concern | Recommendation |
|---|---|---|
| Custom metrics | High-cardinality metrics increase cost | Use bounded dimensions |
| CloudWatch API calls | Per-event metric publishing creates overhead | Batch or buffer telemetry |
| Logging | Excessive payload logging increases storage cost | Use structured, selective logging |
| Dashboards | Excessive widgets complicate operations | Focus on actionable signals |
| Alarms | Large numbers of noisy alarms create alert fatigue | Use SLO-driven thresholds |
| Tracing | High sampling rates increase telemetry volume | Use appropriate sampling strategies |
| Consumer scaling | Excessive concurrency can overload dependencies | Scale according to downstream capacity |

Monitor observability costs alongside application infrastructure costs.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Monitoring only SNS publishing | Accepted messages may still fail downstream | Monitor delivery and business processing |
| Treating SNS delivery as business success | Endpoint acceptance does not prove business completion | Instrument consumer processing |
| Ignoring SQS backlog | Consumers may be unavailable while SNS remains healthy | Monitor queue depth and oldest-message age |
| Treating filtering as delivery failure | Filtering may be expected subscription behavior | Monitor filtering separately |
| Ignoring DLQ metrics | Failed notifications may accumulate without visibility | Monitor DLQ depth and redrive failures |
| Using unbounded retries | Retry storms increase pressure on failing systems | Use bounded backoff and jitter |
| Assuming exactly-once processing | Duplicate events can cause repeated business operations | Implement idempotent consumers |
| Using event IDs as metric dimensions | Creates high-cardinality metrics | Keep event identifiers in logs and traces |
| Alerting on every failure | Creates alert fatigue | Use rates, thresholds, and business impact |
| Ignoring downstream dependencies | Database or API failures may appear as consumer failures | Correlate consumer metrics with dependency health |
| Scaling consumers without capacity checks | Can overload databases and external APIs | Scale using end-to-end capacity signals |
| Replaying DLQ messages without validation | Can create duplicate or invalid business operations | Validate, correct, and replay safely |

## Production Notification Monitoring Checklist

### Producer monitoring

- [ ] Publish attempts, successes, and failures are instrumented.
- [ ] Publish latency is measured.
- [ ] Retry behavior is bounded and observable.
- [ ] Stable event IDs are included in event envelopes.
- [ ] Outbox backlog is monitored where the transactional outbox pattern is used.

### SNS monitoring

- [ ] Publishing volume is monitored.
- [ ] Notification delivery and failure metrics are monitored.
- [ ] Filtering metrics are interpreted separately.
- [ ] Subscription configuration is reviewed.
- [ ] Subscription DLQ activity is monitored.

### Consumer monitoring

- [ ] Processing attempts and outcomes are recorded.
- [ ] Processing latency is measured.
- [ ] Duplicate event detection is implemented.
- [ ] SQS backlog and oldest-message age are monitored.
- [ ] Consumer failures and retries are visible.
- [ ] Downstream dependency health is monitored.

### Operational monitoring

- [ ] Production dashboards cover the complete notification lifecycle.
- [ ] Alarms detect actionable delivery and processing failures.
- [ ] Alarm notifications reach an independently monitored operations path.
- [ ] Runbooks cover common delivery and processing failures.
- [ ] DLQ inspection and replay procedures are tested.
- [ ] Alert severity reflects business impact.

### Security and reliability

- [ ] IAM permissions follow least privilege.
- [ ] Topic policies restrict publishing and subscription management.
- [ ] Sensitive payloads are excluded from logs.
- [ ] Consumers are idempotent.
- [ ] Recovery procedures are documented.
- [ ] Monitoring configuration is deployed through infrastructure as code.

## Key Takeaways

- Production SNS monitoring must cover publishing, subscription delivery, endpoint health, and business processing as separate stages.
- Combine SNS metrics with SQS, Lambda, and application telemetry to establish end-to-end notification health.
- Stable event IDs, structured logs, distributed tracing, and idempotent consumers are essential for reliable event processing.
- Monitor retries, queue backlog, processing latency, and DLQ activity to detect failures before they become business incidents.
- Build dashboards, alarms, recovery procedures, and operational alert routing around business SLAs rather than isolated infrastructure metrics.