# 03- Subscription Health Monitoring

## Overview

Amazon Simple Notification Service (SNS) subscription health monitoring focuses on ensuring that published messages are successfully delivered to their intended endpoints.

An SNS topic can accept messages successfully while one or more subscriptions experience delivery failures. Common causes include unavailable endpoints, incorrect permissions, invalid subscription configuration, throttling, network failures, and downstream service outages.

Monitoring only `NumberOfMessagesPublished` is insufficient. Production systems must distinguish between:

- Successful message publication.
- Subscription delivery attempts.
- Successful endpoint delivery.
- Failed delivery attempts.
- Messages filtered out by subscription policies.
- Messages delivered to subscription dead-letter queues.
- Successful business processing by downstream consumers.

This document covers subscription health, delivery monitoring, protocol-specific failure handling, CloudWatch metrics, alerting, troubleshooting, and production reliability practices.

## SNS Subscription Architecture

### How Subscription Delivery Works

An SNS topic distributes published messages to subscribed endpoints.

Supported subscription protocols include:

- Amazon SQS
- AWS Lambda
- HTTP/HTTPS
- Email
- SMS
- Mobile push notifications

Each subscription represents an independent delivery destination with its own configuration and operational characteristics.

```mermaid
flowchart TD
    A[Producer Application] --> B[SNS Topic]

    B --> C[SQS Subscription]
    B --> D[Lambda Subscription]
    B --> E[HTTP/S Subscription]
    B --> F[Email Subscription]

    C --> G[SQS Consumer]
    D --> H[Lambda Function]
    E --> I[External Service]

    G --> J[Business Processing]
    H --> J
    I --> J

    B --> K[CloudWatch Metrics]
    C --> K
    D --> K
    E --> K
```

SNS manages delivery attempts independently for each subscription. A failure at one endpoint does not necessarily prevent successful delivery to other subscriptions.

### Subscription Lifecycle

A subscription moves through several operational states.

| State or Condition | Meaning | Monitoring Requirement |
|---|---|---|
| Pending confirmation | Endpoint has not confirmed the subscription | Monitor confirmation status |
| Confirmed | Endpoint is registered and can receive messages | Monitor delivery |
| Delivery failure | SNS cannot successfully deliver a message | Inspect failure metrics and endpoint |
| Filtered | Message does not match subscription filter policy | Monitor filtering when unexpected |
| DLQ redrive | Failed message is moved to the configured DLQ | Monitor redrive metrics |
| Deleted | Subscription no longer exists | Audit configuration changes |

For HTTP/S and email subscriptions, confirmation behavior differs from protocols such as SQS and Lambda. Validate the protocol-specific subscription lifecycle.

## Subscription Health Metrics

### Important SNS CloudWatch Metrics

SNS publishes metrics in the `AWS/SNS` namespace.

Important metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Number of messages successfully published to the topic |
| `NumberOfNotificationsDelivered` | Number of notifications successfully delivered to subscribed endpoints |
| `NumberOfNotificationsFailed` | Number of notifications that failed delivery |
| `NumberOfNotificationsFilteredOut` | Number of notifications filtered out by subscription filter policies |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Messages filtered out because of message attribute filtering |
| `NumberOfNotificationsFilteredOut-MessageBody` | Messages filtered out because of message body filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications successfully moved to subscription DLQs |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that failed to move to subscription DLQs |
| `SMSSuccessRate` | SMS delivery success rate |

Metric availability and dimensions vary by protocol and metric. Inspect the actual CloudWatch metric series before configuring dashboards and alarms.

### Understanding Published vs Delivered Messages

`NumberOfMessagesPublished` and `NumberOfNotificationsDelivered` measure different stages of the messaging lifecycle.

For example:

| Metric | Count |
|---|---:|
| Messages published | 10,000 |
| Notifications delivered | 9,700 |
| Notifications failed | 200 |
| Notifications filtered out | 100 |

The difference between published and delivered messages should not automatically be classified as message loss.

Possible explanations include:

- Subscription filtering.
- Delivery failures.
- Different metric dimensions or aggregation windows.
- Multiple subscriptions receiving the same published message.

A single topic publication can produce multiple notification deliveries when the topic has multiple subscriptions.

Do not calculate a universal delivery success rate by dividing topic-level delivered notifications by published messages when multiple subscriptions exist.

For reliable subscription-level analysis, use the appropriate subscription dimensions and compare equivalent time periods.

### Monitoring Subscription-Level Metrics

Subscription-level monitoring helps identify individual endpoints experiencing problems.

Depending on the metric, SNS exposes dimensions such as:

- `TopicName`
- `Protocol`
- `Endpoint`
- `SubscriptionArn`

Not every metric supports every dimension. Use the dimensions available for the specific metric.

A useful monitoring strategy is:

1. Monitor topic-level publishing activity.
2. Monitor delivery success and failure.
3. Identify subscriptions with elevated failures.
4. Inspect protocol-specific endpoint health.
5. Validate downstream business processing.

## Monitoring Subscription Delivery

### Successful Delivery Monitoring

A successful SNS delivery indicates that SNS successfully delivered the notification according to the endpoint protocol.

It does not necessarily mean that the downstream application completed its business operation.

For example, an SNS-to-SQS delivery can succeed while the SQS consumer remains unavailable.

Similarly, an SNS-to-Lambda delivery can be accepted by the Lambda service while the function subsequently encounters processing errors.

Monitor delivery and business processing independently.

### Failed Delivery Monitoring

`NumberOfNotificationsFailed` indicates unsuccessful notification delivery attempts.

Common causes include:

- Endpoint unavailable.
- Invalid endpoint configuration.
- Missing IAM permissions.
- SQS queue policy denying SNS.
- Lambda resource policy denying SNS.
- HTTP endpoint returning unsuccessful responses.
- Endpoint throttling.
- KMS authorization failures.
- Network or DNS problems for HTTP/S endpoints.

A delivery failure does not always indicate permanent message loss. SNS may retry delivery according to the protocol-specific delivery policy.

### Delivery Health by Protocol

| Protocol | Important Health Signals | Common Failure Causes |
|---|---|---|
| SQS | SNS delivery metrics, queue depth, oldest message age | Queue policy, KMS permissions, queue availability |
| Lambda | SNS delivery metrics, Lambda errors and throttles | Resource policy, concurrency limits, function configuration |
| HTTP/S | Delivery failures, endpoint availability, response latency | HTTP errors, timeouts, TLS and DNS issues |
| Email | Delivery failures and subscription confirmation | Invalid address, unconfirmed subscription, provider restrictions |
| SMS | `SMSSuccessRate` and delivery-related reporting | Invalid number, carrier rejection, destination restrictions |

Monitoring should reflect the behavior of the actual endpoint rather than relying on one generic SNS health metric.

## SQS Subscription Health Monitoring

### SNS-to-SQS Delivery Architecture

SNS commonly distributes events to multiple SQS queues so independent microservices can process the same event.

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Topic]
    B --> C[SQS Billing Queue]
    B --> D[SQS Inventory Queue]
    B --> E[SQS Notification Queue]

    C --> F[Billing Consumer]
    D --> G[Inventory Consumer]
    E --> H[Notification Consumer]

    F --> I[CloudWatch]
    G --> I
    H --> I
```

Each queue should be monitored independently.

SNS delivery success only confirms that the message reached the queue. It does not prove that the consumer processed the message.

### Important SQS Metrics

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for consumption |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently being processed or hidden by visibility timeout |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesSent` | Messages sent to the queue |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages successfully deleted |

These metrics are approximate and should be interpreted together.

### Queue Policy Validation

SNS requires permission to send messages to the destination SQS queue.

Example queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSTopicDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

The `aws:SourceArn` condition restricts delivery to the intended SNS topic.

For cross-account delivery, validate the queue policy, topic configuration, and applicable account-level restrictions.

### Monitoring SQS Backlog

A growing queue backlog may indicate:

- Consumer downtime.
- Insufficient consumer concurrency.
- Slow database transactions.
- Downstream API failures.
- Excessive retry behavior.

Monitor queue depth and oldest message age independently for every subscription queue.

For critical workloads, configure alarms for both backlog growth and message age.

## Lambda Subscription Health Monitoring

### SNS-to-Lambda Delivery Architecture

SNS can invoke Lambda functions when messages are published to a subscribed topic.

```mermaid
sequenceDiagram
    participant P as Producer
    participant SNS as SNS Topic
    participant L as Lambda
    participant DB as PostgreSQL
    participant CW as CloudWatch

    P->>SNS: Publish message
    SNS->>L: Invoke function
    L->>DB: Execute transaction
    DB-->>L: Commit result
    L-->>SNS: Invocation result
    SNS->>CW: Delivery metrics
    L->>CW: Function metrics
```

SNS delivery metrics and Lambda execution metrics describe different stages.

Monitor both.

### Important Lambda Metrics

| Metric | Purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed function executions |
| `Throttles` | Number of invocations throttled by Lambda |
| `Duration` | Function execution time |
| `ConcurrentExecutions` | Number of concurrent executions |
| `DeadLetterErrors` | Failures delivering discarded asynchronous events to a configured destination, where applicable |

### Interpreting Lambda Failures

Consider the following scenarios:

| SNS Delivery | Lambda Execution | Interpretation |
|---|---|---|
| Successful | Successful | Message delivered and function completed |
| Failed | No invocation | Delivery or invocation authorization problem |
| Successful | Failed | Lambda received the event but processing failed |
| Successful | Throttled | Invocation was affected by Lambda concurrency limits |
| Successful | Slow | Function or downstream dependency is taking too long |

A successful SNS delivery metric should not be interpreted as proof of successful business processing.

### Lambda Permission Validation

SNS needs permission to invoke the Lambda function.

Example resource-based permission:

```bash
aws lambda add-permission \
  --function-name order-event-consumer \
  --statement-id AllowOrdersTopic \
  --action lambda:InvokeFunction \
  --principal sns.amazonaws.com \
  --source-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
  --region ap-south-1
```

Inspect the Lambda resource policy:

```bash
aws lambda get-policy \
  --function-name order-event-consumer \
  --region ap-south-1
```

Use restrictive source ARN conditions rather than granting unrestricted invocation permission.

## HTTP/S Subscription Health Monitoring

### HTTP/S Delivery Behavior

SNS can deliver notifications to publicly reachable HTTP or HTTPS endpoints.

A typical backend endpoint might be implemented using FastAPI or Django.

```mermaid
sequenceDiagram
    participant SNS as SNS
    participant API as HTTP Endpoint
    participant APP as Application
    participant DB as Database

    SNS->>API: POST notification
    API->>APP: Validate notification
    APP->>DB: Persist event
    DB-->>APP: Commit
    APP-->>API: Success
    API-->>SNS: HTTP 2xx
```

The endpoint should return a successful HTTP response only after the required acceptance or persistence operation has completed.

If the endpoint returns an error or times out, SNS may retry delivery according to the configured delivery policy.

### Important Monitoring Signals

Monitor:

- HTTP response status codes.
- Request latency.
- Timeout frequency.
- Endpoint availability.
- DNS resolution failures.
- TLS certificate validity.
- Application error rate.
- Database transaction failures.
- SNS delivery failures.

### HTTP Delivery Policy

SNS supports delivery retry policies for HTTP/S subscriptions.

A delivery policy controls retry behavior, including retry attempts and backoff behavior.

Review the policy against:

- Endpoint recovery characteristics.
- Expected traffic volume.
- Maximum acceptable delivery delay.
- Endpoint capacity.
- Downstream processing requirements.

Excessive retries can amplify traffic during an outage.

### Secure Endpoint Validation

SNS HTTP/S endpoints should validate message signatures before trusting notifications.

Recommended controls:

- Validate SNS message signatures using the documented SNS signature verification process.
- Restrict accepted message types.
- Validate topic identity and expected source.
- Use HTTPS.
- Avoid trusting arbitrary message headers or payload fields.
- Protect the endpoint against replay and duplicate processing.
- Persist events durably before acknowledging delivery when required.

Do not treat possession of a publicly reachable endpoint URL as sufficient authentication.

## Subscription Filter Policy Monitoring

### What Is a Filter Policy?

SNS subscription filter policies allow subscribers to receive only messages matching specified attributes or message body fields.

Filtering reduces unnecessary deliveries and lets independent consumers subscribe to relevant event categories.

Example message attributes:

```json
{
  "event_type": {
    "DataType": "String",
    "StringValue": "order.created"
  },
  "environment": {
    "DataType": "String",
    "StringValue": "production"
  }
}
```

Example filter policy:

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ],
  "environment": [
    "production"
  ]
}
```

The subscription receives messages matching the filter policy.

### Monitoring Filtered Messages

SNS provides filtering metrics, including:

- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsFilteredOut-MessageAttributes`
- `NumberOfNotificationsFilteredOut-MessageBody`

Filtering is not inherently a delivery failure.

However, unexpected increases can indicate:

- Incorrect filter configuration.
- Producer schema changes.
- Missing message attributes.
- Incorrect attribute types.
- Message body structure changes.
- Deployment configuration drift.

### Filter Policy Validation

Inspect subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --region ap-south-1
```

Review:

- `FilterPolicy`
- `FilterPolicyScope`
- `RawMessageDelivery`
- `DeliveryPolicy`
- `RedrivePolicy`

Treat filter policies as versioned infrastructure configuration.

When changing message schemas, validate compatibility with every affected subscription.

## Dead-Letter Queue Monitoring

### Why Subscription DLQs Matter

A subscription dead-letter queue stores messages that SNS cannot successfully deliver after exhausting the applicable delivery retry policy.

DLQs provide a recovery mechanism for failed deliveries.

A DLQ is configured on the subscription rather than being the same thing as a topic-level message archive.

### DLQ Delivery Flow

```mermaid
flowchart TD
    A[SNS Topic] --> B[Subscription Delivery]
    B --> C{Delivery Successful?}
    C -->|Yes| D[Endpoint Receives Message]
    C -->|No| E[Retry Delivery]
    E --> F{Retry Exhausted?}
    F -->|No| B
    F -->|Yes| G[Subscription DLQ]
    G --> H[Investigation and Redrive]
```

### DLQ Monitoring Metrics

| Metric | Purpose |
|---|---|
| `NumberOfNotificationsRedrivenToDlq` | Notifications successfully moved to subscription DLQs |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that failed to move to subscription DLQs |

Monitor both metrics.

A failure to redrive a message means the expected failure-handling path may itself be unavailable.

### Inspect Subscription Redrive Configuration

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --region ap-south-1
```

The `RedrivePolicy` attribute contains the configured DLQ information.

Validate:

- DLQ ARN.
- Queue existence.
- Queue policy.
- KMS permissions, if encryption is enabled.
- Retention period.
- Operational access for investigation and replay.

### DLQ Recovery Practices

Before replaying messages:

1. Identify the failure cause.
2. Confirm that the destination endpoint is healthy.
3. Validate the original message schema.
4. Check whether partial processing already occurred.
5. Ensure consumer idempotency.
6. Replay at a controlled rate.
7. Monitor downstream capacity.

A successful redrive does not guarantee successful business processing.

## CloudWatch Monitoring and Commands

### Discover SNS Metrics

List metrics in the SNS namespace:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --region ap-south-1
```

Inspect metrics for a topic:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --dimensions Name=TopicName,Value=orders-topic \
  --region ap-south-1
```

Subscription-level dimensions should be selected based on the actual metric series returned by CloudWatch.

### Query Delivery Failures

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

### Query Successful Deliveries

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsDelivered \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

### Query Filtered Notifications

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFilteredOut \
  --dimensions Name=TopicName,Value=orders-topic \
  --start-time 2026-11-25T10:00:00Z \
  --end-time 2026-11-25T11:00:00Z \
  --period 300 \
  --statistics Sum \
  --region ap-south-1
```

### Inspect Topic Subscriptions

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
  --region ap-south-1
```

Inspect an individual subscription:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:abcd1234 \
  --region ap-south-1
```

### Inspect Topic Attributes

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
  --region ap-south-1
```

Use these commands during incident investigation and configuration audits.

## CloudWatch Alarms

### Delivery Failure Alarm

Example alarm for SNS delivery failures:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-topic-delivery-failures \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailed \
  --dimensions Name=TopicName,Value=orders-topic \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

This example detects sustained delivery failures at the topic level.

For critical systems, create subscription-specific alarms when the metric supports the required dimensions.

### DLQ Redrive Failure Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-topic-dlq-redrive-failures \
  --namespace AWS/SNS \
  --metric-name NumberOfNotificationsFailedToRedriveToDlq \
  --dimensions Name=TopicName,Value=orders-topic \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:platform-alerts \
  --region ap-south-1
```

Verify the metric's actual dimensions before deploying the alarm. Metric dimensions can differ by metric and protocol.

### Alarm Design Recommendations

| Condition | Alert Priority | Response |
|---|---|---|
| Sustained delivery failures | High | Investigate endpoint and permissions |
| DLQ redrive failures | High | Restore DLQ delivery path |
| Unexpected filtering increase | Medium | Validate filter policy and producer schema |
| SQS oldest message age increasing | High | Investigate consumer throughput |
| Lambda throttling | High | Inspect concurrency and downstream limits |
| HTTP endpoint timeouts | High | Investigate application and network health |
| Subscription pending confirmation | Medium | Validate endpoint ownership and confirmation |

Set thresholds based on service-level objectives and expected workload.

## Application-Level Subscription Monitoring

### Why Application Metrics Are Necessary

SNS metrics provide service-level visibility, but they do not describe every stage of business processing.

For example, an SNS-to-SQS delivery can succeed while the application consumer repeatedly fails database transactions.

Application-level metrics should cover:

- Messages received.
- Messages validated.
- Messages processed successfully.
- Processing failures.
- Duplicate events.
- Retry attempts.
- Dead-lettered events.
- End-to-end processing latency.

### Python Instrumentation Example

A consumer can expose Prometheus metrics for processing outcomes.

```python
import logging
import time

from prometheus_client import Counter, Histogram

logger = logging.getLogger(__name__)

processed_messages = Counter(
    "sns_consumer_processed_messages_total",
    "Successfully processed SNS messages",
)

failed_messages = Counter(
    "sns_consumer_failed_messages_total",
    "Failed SNS message processing attempts",
)

processing_latency = Histogram(
    "sns_consumer_processing_latency_seconds",
    "SNS message processing latency",
)


def process_notification(message: dict) -> None:
    started_at = time.perf_counter()

    try:
        event = message["Message"]

        process_business_event(event)

        processed_messages.inc()

    except Exception:
        failed_messages.inc()

        logger.exception(
            "SNS notification processing failed"
        )

        raise

    finally:
        processing_latency.observe(
            time.perf_counter() - started_at
        )
```

This example assumes the application has already parsed and validated the SNS notification envelope.

For SQS subscriptions using raw message delivery, the consumer receives the message payload without the SNS envelope. Adapt parsing logic to the subscription configuration.

Avoid high-cardinality labels such as message IDs, customer IDs, and arbitrary event attributes.

### Correlation IDs and Event Identity

Include stable identifiers in published events.

Example:

```json
{
  "event_id": "evt-81a29d",
  "event_type": "order.created",
  "event_version": 1,
  "correlation_id": "req-9231ab",
  "source": "order-service",
  "occurred_at": "2026-11-25T10:30:00Z",
  "data": {
    "order_id": "ord-10293"
  }
}
```

Use these fields to correlate:

- Producer publication logs.
- SNS topic activity.
- Subscription delivery logs.
- SQS or Lambda processing logs.
- Database transactions.
- Downstream service calls.

SNS delivery retries and downstream retries can produce duplicate processing attempts. Consumers should implement idempotency using stable event identifiers.

## Security and Reliability Considerations

### IAM and Resource Policies

Subscription health depends on correct authorization across the delivery path.

Validate:

- SNS topic policies.
- SQS queue policies.
- Lambda resource-based policies.
- IAM identity policies.
- Permission boundaries and service control policies.
- KMS key policies and grants.

For encrypted SQS queues, SNS delivery may require appropriate KMS permissions and key policy configuration.

Avoid broad resource permissions and unrestricted service principals.

### KMS Encryption

When an SNS topic or destination queue uses AWS KMS encryption, verify that the relevant service principals and publishing or consuming roles have the required permissions.

Investigate:

- Key state.
- Key Region.
- Key policy.
- IAM permissions.
- Grants.
- Cross-account access.
- Encryption configuration.

A message delivery failure can originate from KMS authorization rather than the SNS subscription itself.

### Duplicate Delivery

SNS delivery should be designed with duplicate processing in mind.

A consumer may receive the same business event more than once due to retries or downstream failure scenarios.

Use:

- Stable event IDs.
- Database uniqueness constraints.
- Idempotent business operations.
- Transactional processing.
- Durable processing records.

Example PostgreSQL uniqueness constraint:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(128) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert the event identity and apply the business operation within the same transaction when possible.

### High Availability

Recommended practices:

- Deploy HTTP/S endpoints across multiple Availability Zones.
- Use durable SQS queues for asynchronous consumers.
- Configure subscription DLQs for supported failure-handling paths.
- Monitor Lambda concurrency and throttling.
- Maintain independent monitoring for each subscription.
- Test endpoint recovery and message replay.
- Define recovery procedures for unavailable destinations.

SNS provides managed delivery infrastructure, but endpoint availability and downstream processing remain application responsibilities.

### Cost Considerations

Subscription monitoring costs can increase with:

- High CloudWatch metric and alarm volume.
- Custom metric cardinality.
- Large log ingestion volume.
- Excessive retry attempts.
- High message delivery volume.
- Additional SQS storage and requests.
- Downstream processing overhead.

Aggregate metrics where appropriate and use targeted alarms for critical subscriptions.

## Production Troubleshooting

### Scenario: SNS Publishes Successfully but Delivery Fails

**Symptoms:**
- `NumberOfMessagesPublished` increases.
- `NumberOfNotificationsFailed` increases.
- Expected endpoint activity is missing.

**Investigation:**

1. Identify the affected subscription.
2. Inspect its protocol and endpoint.
3. Review `get-subscription-attributes`.
4. Validate endpoint permissions.
5. Inspect queue policies or Lambda resource policies.
6. Check KMS permissions if encryption is enabled.
7. Inspect CloudWatch delivery metrics and application logs.

**Resolution:**

- Correct the endpoint configuration.
- Restore missing permissions.
- Fix KMS authorization.
- Restore endpoint availability.
- Validate successful delivery after recovery.

### Scenario: Delivery Succeeds but Business Processing Fails

**Symptoms:**
- SNS delivery metrics appear healthy.
- SQS backlog increases or Lambda errors increase.
- Business operations remain incomplete.

**Investigation:**

1. Inspect SQS queue depth or Lambda errors.
2. Review consumer application logs.
3. Check database connectivity and transaction failures.
4. Inspect retry and DLQ behavior.
5. Correlate messages using event IDs.
6. Verify downstream completion.

**Resolution:**

- Restore downstream dependencies.
- Fix application processing failures.
- Apply bounded retries.
- Replay failed events safely.
- Verify idempotent processing.

### Scenario: Unexpected Filtering

**Symptoms:**
- Messages are published.
- Delivery counts are lower than expected.
- Filtering metrics increase.

**Investigation:**

1. Inspect subscription filter policies.
2. Check `FilterPolicyScope`.
3. Validate message attributes.
4. Verify message body structure when filtering by body.
5. Compare producer schema changes.
6. Test representative messages against the expected policy.

**Resolution:**

- Correct the filter policy.
- Restore required message attributes.
- Deploy schema-compatible producer changes.
- Verify delivery behavior after configuration updates.

### Scenario: Subscription DLQ Is Not Receiving Messages

**Symptoms:**
- Delivery failures increase.
- Expected DLQ messages are missing.
- `NumberOfNotificationsFailedToRedriveToDlq` increases.

**Investigation:**

1. Inspect the subscription `RedrivePolicy`.
2. Verify the DLQ exists.
3. Validate its queue policy.
4. Check KMS permissions.
5. Verify the queue is in the correct Region and account.
6. Inspect DLQ metrics and retention configuration.

**Resolution:**

- Restore queue permissions.
- Correct the redrive configuration.
- Resolve KMS authorization issues.
- Verify redrive behavior with a controlled test.

## Common Monitoring Mistakes

| Mistake | Impact | Better Approach |
|---|---|---|
| Monitoring only published messages | Hides endpoint delivery failures | Monitor delivery metrics |
| Treating delivery success as business success | Downstream failures remain undetected | Instrument consumer processing |
| Ignoring subscription-level behavior | One unhealthy endpoint can be hidden by aggregate metrics | Monitor subscriptions independently |
| Treating filtered messages as failures | Produces misleading alerts | Monitor filtering separately |
| Ignoring SQS backlog | Delivery can succeed while processing stalls | Monitor queue depth and oldest message age |
| Ignoring Lambda throttling | Processing delays may increase | Monitor concurrency and throttles |
| Not configuring a subscription DLQ | Failed delivery recovery becomes difficult | Configure and monitor DLQs |
| Ignoring endpoint authentication | Exposes HTTP/S subscriptions to untrusted requests | Validate SNS signatures and source |
| Replaying DLQ messages without idempotency | Can duplicate business operations | Use stable event IDs and deduplication |
| Assuming every metric supports subscription dimensions | Produces invalid or ineffective alarms | Inspect actual metric dimensions |

## Key Takeaways

- Monitor SNS publication, subscription delivery, filtering, and downstream processing as separate stages.
- Use subscription-level metrics where available to identify unhealthy endpoints instead of relying only on topic-level aggregates.
- Monitor SQS queues, Lambda execution, and HTTP/S endpoint health independently of SNS delivery metrics.
- Configure subscription DLQs, validate IAM and KMS permissions, and implement idempotent consumers.
- Build actionable CloudWatch alarms around delivery failures, filtering anomalies, DLQ failures, and business processing SLAs.