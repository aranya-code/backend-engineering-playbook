# 02- Message Publishing and Delivery Monitoring

## Overview

Amazon Simple Notification Service (SNS) provides a publish-subscribe messaging model for distributing messages from publishers to multiple subscribers. In production backend systems, SNS commonly connects microservices, triggers asynchronous workflows, distributes domain events, and delivers notifications to external systems.

Monitoring message publishing and delivery requires understanding the complete message lifecycle:

- A publisher submits a message to an SNS topic.
- SNS validates the request and accepts or rejects it.
- SNS evaluates subscription filter policies.
- SNS attempts delivery to eligible subscriber endpoints.
- Failed deliveries may be retried according to the delivery protocol and policy.
- Notifications that exhaust supported delivery retries can be moved to a configured dead-letter queue (DLQ).
- Subscribers process accepted messages independently.

A successful publishing API response confirms that SNS accepted the publish request. It does not prove that every subscriber received the notification or completed its business operation.

Production monitoring must therefore distinguish:

1. **Publishing success:** SNS accepted the message.
2. **Delivery success:** SNS successfully delivered the notification to a subscriber endpoint.
3. **Processing success:** The subscriber completed the intended business operation.

These stages require separate metrics, logs, failure handling, and operational ownership.

## SNS Message Publishing Lifecycle

### Publishing request lifecycle

A publisher sends a message to an SNS topic using the `Publish` API.

The request can contain:

- Topic ARN.
- Message body.
- Optional subject.
- Message attributes.
- Optional message structure for protocol-specific delivery.

SNS validates the request, checks authorization, and accepts the message if the request satisfies the service requirements.

The API response includes a message identifier when publishing succeeds.

```mermaid
sequenceDiagram
    participant P as Publisher Service
    participant S as SNS Topic
    participant C as CloudWatch
    participant Q as Subscriber Endpoint

    P->>S: Publish(Message, Attributes)
    S->>S: Validate request and permissions
    alt Request accepted
        S-->>P: MessageId
        S->>C: Publish metrics
        S->>Q: Deliver notification
        alt Endpoint accepts notification
            Q-->>S: Successful response
            S->>C: Delivery success metric
        else Delivery fails
            Q-->>S: Failure or timeout
            S->>C: Delivery failure metric
            S->>S: Apply delivery retry behavior
        end
    else Request rejected
        S-->>P: API error
        P->>C: Application error telemetry
    end
```

### Publishing outcomes

| Outcome | Meaning | Monitoring responsibility |
|---|---|---|
| API success | SNS accepted the publish request | Publisher and SNS publishing metrics |
| API validation failure | Request contains invalid parameters or unsupported content | Publisher error logs |
| Authorization failure | Publisher lacks required permissions | IAM and application error monitoring |
| Throttling | Request exceeds an applicable service limit | Retry and throughput monitoring |
| Network timeout | Publisher did not receive a conclusive response | Retry handling and duplicate protection |
| Endpoint delivery failure | SNS could not successfully deliver a notification | SNS delivery metrics and endpoint monitoring |

A publisher timeout is particularly important. The application may not know whether SNS accepted the request before the connection failed.

Blindly retrying such requests can produce duplicate business events. Use stable event identifiers and idempotent consumers.

## Monitoring Message Publishing

SNS exposes publishing metrics through CloudWatch.

The namespace is:

```text
AWS/SNS
```

### Important publishing metrics

| Metric | Description | Monitoring purpose |
|---|---|---|
| `NumberOfMessagesPublished` | Number of messages successfully published to a topic | Measures accepted publishing activity |
| `PublishSize` | Size of published messages | Tracks payload characteristics |
| `NumberOfNotificationsDelivered` | Number of notifications successfully delivered to subscriber endpoints | Measures delivery activity |
| `NumberOfNotificationsFailed` | Number of notifications that failed delivery | Detects endpoint delivery problems |

The publishing and delivery metrics represent different stages and should not be treated as interchangeable.

### NumberOfMessagesPublished

This metric tracks successful message publishing activity.

Use it to identify:

- Unexpected drops in publishing volume.
- Abnormal traffic spikes.
- Changes in upstream event generation.
- Differences between expected and actual event throughput.

For example, an order service normally publishes approximately 5,000 order events every five minutes. A sudden reduction to 500 messages may indicate:

- A publisher deployment issue.
- Database transaction failures.
- An upstream integration outage.
- Incorrect topic configuration.
- A change in business traffic.

A publishing-volume alarm should account for expected traffic patterns. Low activity outside normal business hours may be healthy.

### PublishSize

`PublishSize` measures the size of published messages.

It helps identify changes in event payload size that can affect:

- Publishing performance.
- Message-size constraints.
- Data transfer.
- Downstream processing overhead.
- Messaging costs.

Avoid publishing large documents or binary objects directly through SNS.

A better design is to store large objects in S3 and publish an event containing the object location and relevant metadata.

Example:

```json
{
  "event_id": "evt-82a91",
  "event_type": "document_uploaded",
  "document_id": "doc-10021",
  "bucket": "application-documents",
  "object_key": "documents/2026/11/doc-10021.pdf",
  "content_type": "application/pdf"
}
```

Protect the referenced S3 object using IAM and bucket policies. Do not assume that an S3 object reference is automatically accessible to every subscriber.

### Inspect publishing metrics

List SNS metrics:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS
```

Inspect metrics for a particular topic:

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SNS \
  --dimensions Name=TopicName,Value=order-events
```

Retrieve recent publishing data:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/SNS \
  --metric-name NumberOfMessagesPublished \
  --dimensions Name=TopicName,Value=order-events \
  --start-time 2026-11-25T00:00:00Z \
  --end-time 2026-11-26T00:00:00Z \
  --period 300 \
  --statistics Sum
```

CloudWatch metric availability depends on activity, metric publication, and dimensions. Verify the metric series before relying on it in an alarm.

## Monitoring Publisher Application Behavior

Native SNS metrics do not provide complete visibility into publisher application behavior.

A backend service should capture:

- Publish request count.
- Publish API latency.
- Successful publish count.
- Failed publish count.
- Throttling errors.
- Retry count.
- Timeout count.
- Event creation-to-publish delay.

These are application-level monitoring signals.

### Python publisher instrumentation

The following example uses Boto3 to publish an order event while recording structured operational logs.

```python
import json
import logging
import time
from datetime import UTC, datetime

import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

aws_config = Config(
    connect_timeout=3,
    read_timeout=5,
    retries={
        "mode": "standard",
        "total_max_attempts": 4,
    },
)

sns_client = boto3.client("sns", config=aws_config)


def publish_order_event(
    topic_arn: str,
    event_id: str,
    order_id: str,
    customer_id: str,
) -> str:
    event = {
        "event_id": event_id,
        "event_type": "order_created",
        "occurred_at": datetime.now(UTC).isoformat(),
        "data": {
            "order_id": order_id,
            "customer_id": customer_id,
        },
    }

    started_at = time.perf_counter()

    try:
        response = sns_client.publish(
            TopicArn=topic_arn,
            Message=json.dumps(event),
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": "order_created",
                }
            },
        )

        latency_ms = (
            time.perf_counter() - started_at
        ) * 1000

        logger.info(
            "SNS message published",
            extra={
                "event_id": event_id,
                "order_id": order_id,
                "message_id": response["MessageId"],
                "publish_latency_ms": latency_ms,
                "status": "success",
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        latency_ms = (
            time.perf_counter() - started_at
        ) * 1000

        logger.exception(
            "SNS message publishing failed",
            extra={
                "event_id": event_id,
                "order_id": order_id,
                "publish_latency_ms": latency_ms,
                "status": "failed",
            },
        )
        raise
```

### Production considerations

- Use IAM roles instead of static AWS credentials.
- Keep topic ARNs in environment-specific configuration.
- Configure connection and read timeouts.
- Use bounded retries with exponential backoff and jitter where application-level retries are required.
- Avoid retrying indefinitely.
- Preserve stable event identifiers across retries.
- Record the SNS `MessageId` for operational correlation.
- Do not log sensitive message payloads.
- Monitor application-level publishing failures separately from SNS delivery failures.

The SDK retry configuration handles certain transient failures. Additional application-level retry logic should be designed carefully to avoid multiplying retries and creating duplicate events.

### Transactional outbox pattern

A common reliability problem occurs when an application commits a database transaction but fails to publish the corresponding SNS event.

For example:

```text
1. Order inserted into PostgreSQL.
2. Database transaction commits.
3. SNS publish request fails.
4. Order exists, but downstream services never receive the event.
```

The transactional outbox pattern addresses this by writing the business change and an outbox record in the same database transaction.

```mermaid
flowchart TD
    A[Order API] --> B[PostgreSQL Transaction]
    B --> C[Insert Order]
    B --> D[Insert Outbox Event]
    C --> E[Commit Transaction]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[SNS Topic]
    G --> H[Subscribers]
```

The publisher periodically reads unpublished outbox records, publishes them to SNS, and marks them as published after successful acknowledgement.

This provides durable recovery when SNS is temporarily unavailable.

The outbox publisher must still handle uncertain publish outcomes. A message may have been accepted by SNS even if the publisher failed to record the acknowledgement. Consumers must therefore remain idempotent.

## Monitoring SNS Message Delivery

SNS delivers notifications independently to eligible subscriptions.

A topic with multiple subscriptions can produce multiple delivery attempts for a single published message.

For example:

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Order Topic]
    B --> C[Inventory SQS Queue]
    B --> D[Payment Lambda]
    B --> E[Analytics HTTPS Endpoint]

    C --> F[Inventory Worker]
    D --> G[Payment Processing]
    E --> H[Analytics Service]
```

Each subscriber has its own delivery and processing behavior.

A successful delivery to the inventory queue does not imply that payment processing or analytics delivery succeeded.

### Important delivery metrics

| Metric | Description | Operational significance |
|---|---|---|
| `NumberOfNotificationsDelivered` | Notifications successfully delivered | Measures successful endpoint delivery |
| `NumberOfNotificationsFailed` | Notifications that failed delivery | Identifies endpoint or delivery problems |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by subscription filter policies | Distinguishes intentional filtering from failed delivery |
| `NumberOfNotificationsFilteredOut-MessageAttributes` | Notifications filtered based on message attributes | Diagnoses attribute-based filtering |
| `NumberOfNotificationsFilteredOut-MessageBody` | Notifications filtered based on message body properties | Diagnoses body-based filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications successfully moved to a subscription DLQ | Tracks persistent delivery failures |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to the configured DLQ | Detects recovery-path failures |

Metric availability and dimensions vary by metric and subscription configuration. Inspect the actual CloudWatch metric series before implementing subscription-level alarms.

### NumberOfNotificationsDelivered

This metric tracks successful notification delivery.

It is useful for:

- Monitoring subscriber endpoint availability.
- Measuring notification distribution activity.
- Identifying changes in delivery volume.
- Comparing delivery behavior across topics.

A successful delivery means the endpoint accepted the notification according to the relevant protocol.

It does not prove that the endpoint completed the intended business operation.

For an SQS subscriber, successful delivery means the message was accepted by the queue. The worker may still fail later.

For a Lambda subscriber, invocation delivery and successful function execution are different operational stages.

### NumberOfNotificationsFailed

This metric tracks failed notification delivery.

Common causes include:

- Endpoint unavailability.
- Network timeouts.
- HTTP endpoint errors.
- SQS authorization failures.
- Lambda invocation permission problems.
- Endpoint throttling.
- Invalid subscription configuration.

Investigate failures at the subscription level whenever the available metric dimensions support that granularity.

A topic-level failure metric may not identify which subscriber is affected when several subscriptions exist.

### Delivery failure rate

A useful application-level calculation is:

\[
FailureRate =
\frac{FailedNotifications}
{DeliveredNotifications + FailedNotifications}
\times 100
\]

For example:

- Successful deliveries: 9,900
- Failed deliveries: 100

\[
FailureRate =
\frac{100}{9900 + 100}
\times 100
= 1\%
\]

Use aligned time windows and comparable metric dimensions.

This calculation is not a universal message-loss rate. It does not account for filtering, delivery attempts still in progress, all retry states, or differences in metric aggregation.

For low-volume critical topics, an absolute failure-count alarm may be more useful than a percentage threshold.

## Subscription Filtering and Delivery Monitoring

SNS subscription filter policies control which messages are delivered to a subscriber.

Filtering is useful when multiple services subscribe to the same topic but require different event types.

Example message attributes:

```json
{
  "event_type": {
    "Type": "String",
    "Value": "order_created"
  },
  "environment": {
    "Type": "String",
    "Value": "production"
  }
}
```

A subscription filter policy can select only the required event types.

Example filter policy:

```json
{
  "event_type": [
    "order_created",
    "order_cancelled"
  ]
}
```

### Filtering versus delivery failure

These are different outcomes:

| Condition | Meaning |
|---|---|
| Message matches filter policy | SNS attempts delivery |
| Message does not match filter policy | SNS intentionally excludes the notification |
| Endpoint rejects notification | Delivery failure |
| Endpoint is unavailable | Delivery failure |
| Endpoint accepts notification | Delivery success |

A high filtering count is not necessarily a problem.

However, an unexpected increase can indicate:

- A publisher changed message attributes.
- An event schema changed.
- A subscription filter policy was modified.
- A consumer is no longer receiving expected event types.

Monitor filtering metrics alongside application-level event expectations.

### Inspect subscription configuration

List subscriptions:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

Retrieve a subscription's attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:order-events:subscription-id
```

Review:

- Protocol.
- Endpoint.
- Subscription confirmation status.
- Filter policy.
- Raw message delivery.
- Redrive policy.
- Delivery policy where supported.

A filter policy should be version-controlled and tested against representative event payloads.

## Delivery Monitoring by Subscriber Type

Different SNS subscriber protocols have different failure modes and monitoring requirements.

### SNS to SQS

SNS-to-SQS is a common architecture for asynchronous backend processing.

SNS delivers notifications to an SQS queue, and one or more workers consume messages independently.

```mermaid
flowchart LR
    A[Publisher] --> B[SNS Topic]
    B --> C[SQS Queue]
    C --> D[Worker]
    D --> E[PostgreSQL]
```

Monitor SNS delivery and SQS processing separately.

| Monitoring area | Metrics or signals |
|---|---|
| SNS delivery | `NumberOfNotificationsDelivered`, `NumberOfNotificationsFailed` |
| Queue backlog | `ApproximateNumberOfMessagesVisible` |
| In-flight messages | `ApproximateNumberOfMessagesNotVisible` |
| Queue age | `ApproximateAgeOfOldestMessage` |
| Message acceptance | `NumberOfMessagesSent` |
| Message consumption | `NumberOfMessagesReceived` |
| Successful deletion | `NumberOfMessagesDeleted` |
| Consumer application | Processing success, failures, latency |

A growing SQS backlog may indicate insufficient consumer capacity even when SNS delivery is completely healthy.

Production recommendations:

- Configure a queue DLQ for consumer processing failures.
- Set visibility timeout according to the maximum expected processing duration.
- Use long polling.
- Implement idempotent processing.
- Monitor the oldest message age.
- Ensure the queue policy permits the intended SNS topic to publish.
- Scale workers based on backlog and processing capacity.

### SNS to Lambda

SNS can invoke Lambda functions directly.

```mermaid
sequenceDiagram
    participant S as SNS
    participant L as Lambda
    participant D as Downstream Database

    S->>L: Invoke function
    L->>D: Execute business operation
    alt Operation succeeds
        D-->>L: Commit successful
        L-->>S: Invocation succeeds
    else Operation fails
        D-->>L: Error
        L-->>S: Invocation fails
        Note over S,L: SNS delivery retry behavior applies
    end
```

Monitor Lambda metrics alongside SNS metrics.

| Lambda metric | Purpose |
|---|---|
| `Invocations` | Function invocation volume |
| `Errors` | Failed executions |
| `Throttles` | Invocations rejected due to concurrency limits |
| `Duration` | Execution time |
| `ConcurrentExecutions` | Concurrent function executions |

Investigate both invocation delivery and function execution failures.

For example:

- SNS may be unable to invoke Lambda because of missing permissions.
- Lambda may accept an invocation but fail during execution.
- Lambda may execute successfully while a downstream API operation fails if the application incorrectly suppresses the error.

Configure an SNS subscription DLQ where supported and appropriate. Monitor DLQ redrive activity and Lambda application errors independently.

### SNS to HTTP/S endpoints

SNS can deliver notifications to HTTP/S endpoints using HTTP POST requests.

The receiving endpoint should:

1. Accept the SNS request.
2. Validate the notification according to the SNS signature-verification requirements.
3. Validate the message structure.
4. Persist or durably enqueue the notification.
5. Return an appropriate success response after durable acceptance.
6. Process expensive business operations asynchronously.

Monitor:

- HTTP delivery failures.
- Endpoint availability.
- Response status codes.
- Request latency.
- Network timeouts.
- Endpoint throttling.
- Application processing failures.

Do not acknowledge a notification before it has been durably accepted if the application requires reliable processing.

SNS delivery success does not prove that asynchronous processing behind the HTTP endpoint has completed.

## Delivery Retries and Failure Handling

SNS uses protocol-specific delivery retry behavior.

The retry strategy depends on the subscription protocol and endpoint type. Do not assume that every endpoint uses the same retry schedule or supports identical delivery-policy controls.

### Retry behavior

Retries exist to handle temporary delivery failures such as:

- Network interruptions.
- Endpoint timeouts.
- Temporary service unavailability.
- Subscriber throttling.
- Transient authorization or configuration issues after recovery.

However, retries cannot correct permanent configuration problems.

Examples include:

- A deleted endpoint.
- An invalid queue ARN.
- A permanently incorrect resource policy.
- An unconfirmed subscription.

### Delivery policy

For supported HTTP/S subscriptions, delivery policies control retry behavior.

A policy can include:

- Minimum delay between retries.
- Maximum delay.
- Retry backoff behavior.
- Maximum retry attempts or delivery time window, according to supported policy parameters.

Example HTTP/S delivery policy:

```json
{
  "healthyRetryPolicy": {
    "minDelayTarget": 10,
    "maxDelayTarget": 60,
    "numRetries": 5,
    "numMaxDelayRetries": 2,
    "numMinDelayRetries": 2,
    "numNoDelayRetries": 0,
    "backoffFunction": "exponential"
  }
}
```

This is an illustrative HTTP/S delivery policy. Validate policy values against the current SNS protocol-specific constraints before deployment.

Do not apply an HTTP/S delivery policy to other subscription protocols without verifying their supported configuration.

### Retry monitoring

Monitor:

- Delivery failure count.
- Failure duration.
- Repeated endpoint errors.
- DLQ redrive count.
- DLQ redrive failures.
- Recovery after endpoint restoration.

A temporary failure followed by successful delivery is different from a persistent endpoint outage.

Use incident alerts for sustained failures and immediate alerts for critical subscriber failures.

### Retry amplification

Retries can increase traffic during an outage.

For example:

```text
Endpoint becomes unavailable
        |
        v
SNS delivery attempts fail
        |
        v
Retry activity increases
        |
        v
Endpoint recovers
        |
        v
Retry traffic competes with new traffic
```

If the endpoint is already overloaded, a large retry backlog can delay recovery.

Design subscriber endpoints to recover under controlled load. Use rate limiting, bounded application concurrency, and durable buffering where appropriate.

## Dead-Letter Queue Monitoring

SNS subscriptions can be configured with an SQS dead-letter queue to retain notifications that cannot be delivered after the applicable retry behavior is exhausted.

The DLQ provides an operational recovery mechanism for persistent delivery failures.

```mermaid
flowchart TD
    A[SNS Topic] --> B[Subscriber Endpoint]
    B -->|Delivery succeeds| C[Normal Processing]
    B -->|Delivery repeatedly fails| D[Retry Attempts]
    D -->|Exhausted| E[SQS Dead-Letter Queue]
    E --> F[Alert and Investigation]
    F --> G[Controlled Replay]
```

### Important DLQ metrics

| Metric | Meaning |
|---|---|
| `NumberOfNotificationsRedrivenToDlq` | Notifications successfully moved to the subscription DLQ |
| `NumberOfNotificationsFailedToRedriveToDlq` | Notifications that could not be moved to the DLQ |

A growing redrive count indicates delivery failures that exhausted the configured retry behavior.

A failed redrive indicates that the recovery destination may itself be unavailable or incorrectly configured.

### Inspect DLQ messages

Receive messages:

```bash
aws sqs receive-message \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/order-events-dlq \
  --max-number-of-messages 10 \
  --wait-time-seconds 10
```

Inspect:

- Original message content.
- SNS message metadata.
- Event identifier.
- Original subscription.
- Failure context available in the message.
- Message age.
- Replay eligibility.

The exact message envelope depends on the SNS subscription and raw message delivery configuration.

### DLQ operational requirements

- Restrict queue access.
- Enable encryption where required.
- Configure appropriate retention.
- Monitor queue depth and oldest message age.
- Alert on redrive activity.
- Define replay ownership and procedures.
- Preserve idempotency during replay.
- Avoid automatically replaying poison messages without investigation.

A DLQ should have an explicit recovery process. Otherwise, it becomes an unmonitored accumulation of failed notifications.

## Measuring Delivery and End-to-End Latency

Delivery latency affects the responsiveness of asynchronous workflows.

Separate latency into distinct stages.

| Latency | Measurement |
|---|---|
| Event creation latency | Time required to create the business event |
| Publishing latency | Time taken by the publisher's SNS API operation |
| Delivery latency | Time from SNS acceptance to subscriber endpoint delivery |
| Queue delay | Time between SQS acceptance and consumer processing |
| Processing latency | Time spent executing consumer business logic |
| End-to-end latency | Time from event creation to successful business completion |

SNS does not provide one universal native metric for end-to-end processing latency across all subscription types.

Measure this using application instrumentation and event timestamps.

### Example: Consumer processing latency

```python
from datetime import UTC, datetime


def calculate_event_age(event: dict) -> float:
    occurred_at = datetime.fromisoformat(
        event["occurred_at"].replace("Z", "+00:00")
    )

    processed_at = datetime.now(UTC)

    return (
        processed_at - occurred_at
    ).total_seconds()
```

Production considerations:

- Validate incoming timestamps.
- Use UTC timestamps.
- Synchronize application host clocks.
- Monitor latency distributions.
- Track p95 and p99 latency.
- Distinguish event age from actual execution duration.
- Avoid treating producer and consumer timestamps as perfectly synchronized without clock-drift considerations.

For SQS subscribers, monitor `ApproximateAgeOfOldestMessage` as an additional queue-delay indicator.

## CloudWatch Dashboards and Alarms

A production dashboard should make it possible to identify whether publishing, delivery, or consumer processing is failing.

### Recommended dashboard layout

| Dashboard section | Metrics |
|---|---|
| Publishing | `NumberOfMessagesPublished`, `PublishSize` |
| Delivery | `NumberOfNotificationsDelivered`, `NumberOfNotificationsFailed` |
| Filtering | `NumberOfNotificationsFilteredOut` and available breakdowns |
| DLQ | `NumberOfNotificationsRedrivenToDlq`, `NumberOfNotificationsFailedToRedriveToDlq` |
| SQS subscribers | Queue depth, oldest message age, sent and deleted counts |
| Lambda subscribers | Invocations, errors, throttles, duration |
| Application | Publish failures, processing errors, end-to-end latency |

### Create a delivery failure alarm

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

The alarm monitors topic-level delivery failures over consecutive five-minute periods.

Validate the metric's dimensions in the target account. Where subscription-level metric series are available, use them to isolate individual subscribers.

### Alarm design

| Condition | Recommended approach |
|---|---|
| Critical subscriber delivery failure | Alert on absolute failure count |
| Sustained delivery degradation | Alert on failures across consecutive periods |
| Publishing volume unexpectedly drops | Compare against expected traffic baseline |
| DLQ redrive activity | Alert when unexpected messages are redriven |
| DLQ redrive failure | Alert immediately |
| SQS backlog grows | Alert on queue age and backlog |
| Lambda throttling increases | Alert on sustained throttling |
| Consumer processing latency increases | Alert against application SLO |

Treat missing data according to expected traffic. An inactive topic may legitimately publish no metrics during some periods.

For critical workflows, combine service metrics with application-level heartbeat or expected-event monitoring. A zero publishing count alone cannot distinguish an idle business workload from a broken publisher.

## Troubleshooting Publishing and Delivery Failures

A structured investigation should identify the first stage where the expected message flow stopped.

### Troubleshooting workflow

```mermaid
flowchart TD
    A[Expected Event Missing] --> B{Publisher API succeeded?}

    B -->|No| C[Inspect Publisher Logs and AWS Errors]
    B -->|Yes| D[Check SNS Published Metric]

    D --> E{Subscriber Eligible?}
    E -->|No| F[Inspect Filter Policy and Subscription]
    E -->|Yes| G[Check Delivery Metrics]

    G --> H{Delivery Successful?}
    H -->|No| I[Inspect Endpoint and Retry Behavior]
    H -->|Yes| J{Consumer Processed Message?}

    J -->|No| K[Inspect Queue, Lambda, or HTTP Consumer]
    J -->|Yes| L[Verify Business Operation]
```

### Common troubleshooting scenarios

| Symptom | Likely cause | Investigation |
|---|---|---|
| Publisher receives an error | IAM, validation, throttling, or service issue | Inspect AWS SDK error code and publisher logs |
| Publisher times out | Network problem or uncertain publish outcome | Inspect retry behavior and duplicate protection |
| Published metric increases but delivery does not | Filtering, subscription issue, or delivery delay | Inspect subscription configuration and delivery metrics |
| Delivery failures increase | Endpoint unavailable or permission denied | Inspect endpoint health and resource policies |
| Some subscribers work while others fail | Subscriber-specific configuration or availability issue | Compare subscription-level behavior |
| Unexpected filtering increases | Message attributes or filter policy changed | Inspect event schema and filter policy |
| DLQ starts receiving notifications | Persistent endpoint delivery failures | Inspect DLQ messages and delivery configuration |
| DLQ redrive failures occur | DLQ policy, encryption, or configuration problem | Inspect SQS access and KMS permissions |
| SQS backlog grows | Consumer throughput is insufficient | Inspect worker concurrency and downstream dependencies |
| Lambda errors increase | Function execution or dependency failures | Inspect Lambda logs and execution metrics |
| Duplicate business operations occur | Retry or uncertain publish outcomes | Verify idempotency implementation |

### Inspect topic attributes

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

### Inspect subscriptions

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

### Inspect a subscription

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:order-events:subscription-id
```

### Inspect CloudTrail activity

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
  --max-results 50
```

Use CloudTrail to investigate changes to topic policies, subscriptions, filter policies, and other supported SNS configuration operations.

## Production Reliability Best Practices

### Separate publishing and delivery monitoring

Do not use `NumberOfMessagesPublished` as proof that subscribers are healthy.

Monitor publishing and delivery independently, then monitor application processing separately.

### Make consumers idempotent

SNS delivery is not an exactly-once business-processing guarantee.

Consumers must tolerate duplicate notifications.

A common PostgreSQL design uses a unique event identifier:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should claim the event and perform the corresponding business operation within a transaction that preserves atomicity.

A unique constraint prevents concurrent workers from successfully claiming the same event more than once.

### Use bounded retries

Avoid unlimited publisher retries.

Use:

- Bounded retry attempts.
- Exponential backoff.
- Jitter.
- Explicit timeout configuration.
- Retryable versus non-retryable error classification.
- Durable recovery for events that cannot be published immediately.

Coordinate SDK retries and application retries to avoid retry amplification.

### Protect subscriber capacity

A subscriber that receives messages faster than it can process them may become overloaded.

For SQS workers:

- Scale based on queue age and backlog.
- Limit concurrent database operations.
- Use connection pooling.
- Apply backpressure.
- Keep visibility timeout aligned with processing duration.

For Lambda subscribers:

- Monitor concurrency and throttling.
- Set appropriate reserved concurrency where necessary.
- Monitor downstream dependency limits.
- Avoid uncontrolled concurrency increases.

For HTTP/S subscribers:

- Return promptly after durable acceptance.
- Apply request rate limits.
- Use asynchronous processing.
- Monitor endpoint latency and availability.

### Preserve event contracts

Changes to event structures can break subscribers even when SNS delivery succeeds.

Use explicit event versions:

```json
{
  "event_id": "evt-82a91",
  "event_type": "order_created",
  "event_version": 2,
  "occurred_at": "2026-11-25T18:30:00Z",
  "data": {
    "order_id": "ord-10021"
  }
}
```

Validate event schemas in publisher and consumer tests. Introduce backward-compatible changes where multiple independently deployed services consume the same topic.

### Secure publishing and delivery

- Restrict topic publishing permissions.
- Restrict subscriptions to approved endpoints.
- Use IAM roles for AWS workloads.
- Encrypt topics and subscriber queues where required.
- Protect SQS DLQs with appropriate policies.
- Validate SNS signatures for HTTP/S notification consumers.
- Avoid sensitive information in message attributes and logs.
- Monitor topic and subscription policy changes through CloudTrail.

## Production Monitoring Checklist

| Area | Requirement |
|---|---|
| Publisher | Capture publish success, failure, latency, and retry count |
| SNS topic | Monitor published messages and payload size |
| Delivery | Monitor delivered and failed notifications |
| Filtering | Monitor unexpected filtering changes |
| Subscriptions | Validate endpoint, protocol, and confirmation status |
| Retries | Review protocol-specific retry behavior |
| DLQ | Monitor redrive and redrive failure metrics |
| SQS | Monitor backlog, oldest message age, and consumer throughput |
| Lambda | Monitor errors, throttles, duration, and concurrency |
| HTTP/S | Monitor availability, response codes, and latency |
| Application | Track business processing success and end-to-end latency |
| Reliability | Implement idempotency and durable publishing where required |
| Alerting | Configure actionable alarms and escalation procedures |
| Security | Enforce least privilege and protect message data |
| Operations | Define DLQ inspection, replay, and incident recovery procedures |

## Key Takeaways

- SNS publishing success confirms message acceptance, not successful delivery or business processing.
- Monitor publishing, subscriber delivery, filtering, retries, and DLQ activity as separate operational stages.
- Use SQS, Lambda, and application metrics to identify failures occurring after SNS successfully delivers a notification.
- Implement bounded retries, stable event identifiers, idempotent consumers, and transactional outbox patterns where publishing reliability is critical.
- Build dashboards and alarms around delivery failures, subscriber health, queue age, processing latency, and recovery-path failures.