# 02- Message Delivery Failures

## Overview

Amazon Simple Notification Service (SNS) distributes messages from publishers to subscribers through a managed publish/subscribe model. A successful publish request confirms that SNS accepted the message, but it does not guarantee that every subscriber received or processed it.

Message delivery failures occur when SNS cannot successfully deliver a published notification to a subscription endpoint. They can result from endpoint unavailability, authorization problems, invalid subscription configuration, throttling, network failures, or subscriber-specific errors.

Common production symptoms include:

- Messages are published successfully but subscribers receive nothing.
- One subscription fails while other subscribers continue receiving messages.
- HTTP/S endpoints return errors or time out.
- SNS delivery failure metrics increase.
- Notifications accumulate in a configured subscription dead-letter queue.
- Lambda subscribers receive invocations but fail to complete processing.
- SQS queues receive fewer messages than expected.
- Delivery latency increases during downstream service degradation.

The investigation must distinguish between SNS accepting a message, SNS delivering it to an endpoint, and the subscriber completing its business operation.

## SNS Message Delivery Lifecycle

SNS evaluates subscriptions after accepting a published message. Each subscription is handled independently according to its protocol, filter policy, delivery configuration, and endpoint permissions.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as SNS Topic
    participant F as Subscription Filter
    participant E as Subscriber Endpoint
    participant D as Subscription DLQ

    P->>S: Publish message
    S-->>P: MessageId
    S->>F: Evaluate subscription
    alt Filter matches
        F->>E: Deliver notification
        alt Delivery succeeds
            E-->>S: Success response
        else Delivery fails
            E-->>S: Failure or timeout
            S->>E: Retry according to delivery policy
            opt Delivery retries exhausted
                S->>D: Preserve failed notification
            end
        end
    else Filter does not match
        F-->>S: Exclude subscription
    end
```

### Delivery stages

| Stage | Responsibility | Possible failure |
|---|---|---|
| Publishing | Accept the message into SNS | IAM denial, invalid request, throttling |
| Subscription evaluation | Identify eligible subscribers | Missing or deleted subscription |
| Filtering | Determine whether a subscription matches | Attribute or body mismatch |
| Endpoint delivery | Send the notification | Timeout, authorization, endpoint rejection |
| Retry | Retry eligible delivery failures | Persistent endpoint outage |
| Dead-letter handling | Preserve failed notifications | Missing SQS permissions or incorrect configuration |
| Subscriber processing | Execute business logic | Application exception or downstream failure |

A message can be successfully published while one or more subscriptions fail independently.

## Identify the Failure Scope

Before investigating endpoint code, determine whether the issue affects the entire topic or only specific subscriptions.

### Inspect the topic

```bash
export AWS_REGION="ap-south-1"
export SNS_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:orders-events"

aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN"
```

Check:

- Topic ARN and account.
- Topic policy.
- Confirmed subscription count.
- Pending subscription count.
- Encryption configuration.
- Topic type.

### List subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN"
```

Extract the relevant fields:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Subscriptions[*].{
        Protocol:Protocol,
        Endpoint:Endpoint,
        SubscriptionArn:SubscriptionArn
    }'
```

### Interpret the results

| Observation | Likely cause |
|---|---|
| No messages published | Publisher or application failure |
| Messages published but no subscriptions receive them | Subscription, filtering, or topic configuration |
| Only one subscriber fails | Endpoint-specific delivery problem |
| All subscribers fail | Topic policy, encryption, publishing, or broader service issue |
| Messages are filtered out | Filter policy mismatch |
| SNS delivery succeeds but business operation fails | Subscriber application problem |
| Failed notifications appear in a DLQ | Delivery failure requiring investigation and recovery |

Do not assume that a topic-wide failure exists because one endpoint is unavailable.

## Inspect SNS Delivery Metrics

CloudWatch provides metrics for SNS publishing, filtering, and notification delivery.

SNS metrics are available in the `AWS/SNS` namespace.

### Important metrics

| Metric | Purpose | Diagnostic use |
|---|---|---|
| `NumberOfMessagesPublished` | Messages accepted for publication | Verify publisher activity |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered | Identify successful delivery activity |
| `NumberOfNotificationsFailed` | Failed notification deliveries | Detect endpoint delivery failures |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by filtering | Investigate filter behavior |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Notifications excluded due to invalid attributes | Inspect publisher attributes |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Notifications excluded because required attributes are missing | Inspect message attributes |
| `PublishSize` | Published message size | Investigate message-size issues |

Metric availability and dimensions depend on the subscription protocol and monitoring configuration.

### Check published message count

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfMessagesPublished \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

### Check delivery failures

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

### Check successful deliveries

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsDelivered \
    --dimensions Name=TopicName,Value=orders-events \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Sum
```

Compare metrics over the same time window. Do not assume published, delivered, filtered, and failed counts will always reconcile through simple subtraction. Subscription protocols, filtering, and metric aggregation semantics differ.

### Inspect metric dimensions

Use CloudWatch metric discovery:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed
```

Verify the actual dimensions before creating alarms or automating incident queries.

## Inspect SNS Delivery Status Logs

SNS supports delivery status logging for supported subscription protocols.

Delivery logs provide more detailed information about notification attempts and endpoint responses than aggregate CloudWatch metrics.

Depending on the protocol and configuration, logs can include:

- Notification message ID.
- Endpoint.
- Delivery attempt information.
- Response status.
- Failure reason.
- Delivery latency.

### Inspect topic attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN"
```

Review the delivery status logging configuration and the IAM roles configured for logging.

### Inspect CloudWatch log groups

```bash
aws logs describe-log-groups \
    --log-group-name-prefix "sns/"
```

Use the actual configured log group rather than assuming a fixed naming convention.

### Search for delivery failures

```bash
aws logs filter-log-events \
    --log-group-name "/aws/sns/ap-south-1/123456789012/orders-events" \
    --filter-pattern "FAILURE"
```

Inspect the relevant failure records and correlate them with:

- Topic ARN.
- Subscription endpoint.
- Message ID.
- Incident timestamp.
- Endpoint response.
- Retry attempt.

Delivery status logging should be enabled before an incident when detailed delivery diagnostics are required.

## HTTP and HTTPS Endpoint Delivery Failures

HTTP/S subscriptions are commonly used to integrate SNS with REST APIs, webhooks, and external services.

SNS sends an HTTP request to the subscribed endpoint. The endpoint must respond successfully within the delivery timeout.

### Common failure causes

- Endpoint unavailable.
- DNS resolution failure.
- TLS certificate problems.
- Authentication failure.
- HTTP 4xx responses.
- HTTP 5xx responses.
- Endpoint request timeout.
- Reverse proxy or load balancer rejection.
- Rate limiting.
- Incorrect SNS subscription confirmation handling.

### Inspect endpoint connectivity

From an appropriate diagnostic host:

```bash
nslookup api.example.com
```

Check HTTPS connectivity:

```bash
curl -I \
    --connect-timeout 5 \
    --max-time 15 \
    https://api.example.com/webhooks/sns
```

Inspect TLS certificate details:

```bash
openssl s_client \
    -connect api.example.com:443 \
    -servername api.example.com
```

These commands validate connectivity from the diagnostic host. They do not prove that SNS has equivalent network access.

### HTTP response interpretation

| Response | Typical meaning | Investigation |
|---|---|---|
| 2xx | Endpoint accepted the request | Verify durable acceptance |
| 400 | Invalid request | Inspect payload parsing and validation |
| 401 | Authentication required or invalid | Review endpoint authentication design |
| 403 | Request forbidden | Inspect authorization and request validation |
| 404 | Endpoint path unavailable | Verify subscription URL and routing |
| 429 | Rate limit exceeded | Review endpoint capacity and throttling |
| 5xx | Server-side failure | Investigate application and dependencies |
| Timeout | Endpoint did not respond within the delivery window | Investigate latency and availability |

The exact retry behavior depends on the protocol and SNS delivery policy.

### Verify SNS subscription confirmation

HTTP/S endpoints must process SNS subscription confirmation requests.

The endpoint receives a subscription confirmation notification and must complete the confirmation flow before normal notifications can be delivered.

A common failure is implementing only notification handling while ignoring subscription confirmation requests.

### Validate SNS notification requests

For production webhook endpoints:

- Validate SNS message signatures using the documented verification process.
- Validate certificate URLs before retrieving signing certificates.
- Use HTTPS.
- Handle subscription confirmation securely.
- Avoid trusting arbitrary request bodies.
- Implement bounded request processing.
- Persist notifications before returning success.
- Log message identifiers and request metadata without exposing sensitive payloads.

Do not implement signature validation by trusting a certificate URL supplied by an untrusted request without validating its origin and scheme.

### Recommended HTTP subscriber architecture

```mermaid
flowchart LR
    A[SNS] --> B[HTTPS Endpoint]
    B --> C[Validate SNS Signature]
    C --> D[Validate Notification]
    D --> E[Persist Notification]
    E --> F[Return HTTP 2xx]
    E --> G[Background Worker]
    G --> H[Business Processing]
    H --> I[PostgreSQL or External Service]
```

Persisting the notification before acknowledgment prevents an application process crash from losing a notification after SNS considers delivery successful.

## SQS Subscription Delivery Failures

SNS commonly delivers messages to SQS queues for durable asynchronous processing.

The most common delivery failures involve queue policies, encryption, and incorrect subscription configuration.

### Inspect the subscription

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN"
```

Identify the SQS endpoint and subscription ARN.

### Inspect the queue policy

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue" \
    --attribute-names Policy
```

The queue policy must permit the SNS service to send messages from the expected topic.

Illustrative policy statement:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": "sqs:SendMessage",
  "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  }
}
```

This statement must be integrated into the existing queue policy. Do not replace unrelated policy statements.

### Inspect queue metrics and attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue" \
    --attribute-names All
```

Important attributes include:

- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `VisibilityTimeout`
- `RedrivePolicy`
- `Policy`
- `KmsMasterKeyId`

If SNS delivery succeeds but messages are not processed, investigate the SQS consumer separately.

### Raw message delivery

SNS subscriptions to SQS can use raw message delivery.

Inspect the setting:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.RawMessageDelivery'
```

When raw delivery is disabled, the SQS message body contains an SNS notification envelope.

When raw delivery is enabled, the message body contains the published message directly, and SNS metadata is not included in the same envelope.

A consumer that assumes the wrong format may appear to have a delivery problem even when SNS and SQS are functioning correctly.

## Lambda Subscription Delivery Failures

SNS can invoke Lambda functions directly.

There are two separate failure stages:

1. SNS cannot successfully invoke the Lambda function.
2. Lambda accepts the invocation, but function execution fails.

These failures require different diagnostics.

### Inspect Lambda permissions

```bash
aws lambda get-policy \
    --function-name orders-notification-handler
```

The Lambda resource policy must permit SNS to invoke the function.

An illustrative permission statement can be created with:

```bash
aws lambda add-permission \
    --function-name orders-notification-handler \
    --statement-id AllowOrdersSnsInvocation \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn "$SNS_TOPIC_ARN"
```

Do not add duplicate statements with the same statement ID. Verify existing permissions before changing the function policy.

### Inspect function configuration

```bash
aws lambda get-function-configuration \
    --function-name orders-notification-handler
```

Review:

- Execution role.
- Timeout.
- Memory.
- Reserved concurrency.
- VPC configuration.
- Runtime.
- Last update status.

### Inspect Lambda logs

```bash
aws logs tail \
    "/aws/lambda/orders-notification-handler" \
    --since 1h
```

Search for errors:

```bash
aws logs filter-log-events \
    --log-group-name "/aws/lambda/orders-notification-handler" \
    --filter-pattern "ERROR"
```

### Inspect Lambda metrics

Important metrics include:

- `Invocations`
- `Errors`
- `Duration`
- `Throttles`
- `ConcurrentExecutions`

A function can be invoked successfully by SNS and still fail during business processing.

For asynchronous Lambda invocation, inspect Lambda's retry and failure-destination configuration as well. SNS delivery success and Lambda execution success are not equivalent.

## Subscription Filter Policy Failures

A filter policy determines whether a published message is eligible for delivery to a subscription.

A filter mismatch is not a transport failure. SNS intentionally excludes messages that do not satisfy the configured policy.

### Inspect the filter policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.{
        FilterPolicy:FilterPolicy,
        FilterPolicyScope:FilterPolicyScope
    }'
```

### Example attribute-based filter

Subscription policy:

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ]
}
```

Publisher attributes:

```json
{
  "event_type": {
    "DataType": "String",
    "StringValue": "order.created"
  }
}
```

The attribute name, type, and value must match the policy.

### Example message-body filter

A subscription configured with `FilterPolicyScope` set to `MessageBody` can filter JSON message content.

Example message:

```json
{
  "event_type": "order.created",
  "region": "ap-south-1",
  "payload": {
    "order_id": "ORD-10025"
  }
}
```

Example filter:

```json
{
  "event_type": [
    "order.created"
  ],
  "region": [
    "ap-south-1"
  ]
}
```

### Common filter failures

- Publisher omits required message attributes.
- Attribute names differ from filter keys.
- Attribute data types do not match.
- Filter scope is configured incorrectly.
- Message body is not valid JSON.
- A policy change excludes previously accepted event types.

Monitor filtered notification metrics and test filter changes with representative production-shaped messages.

## IAM and Cross-Account Delivery Failures

SNS delivery to another AWS service often requires authorization at both the source and destination.

Examples include:

- SNS publishing to an SQS queue.
- SNS invoking a Lambda function.
- Cross-account topic subscriptions.
- Encrypted SQS destinations.

### Inspect topic policy

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text
```

### Inspect subscription attributes

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN"
```

### Inspect the publisher role

```bash
aws iam get-role \
    --role-name OrdersPublisherRole
```

List attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name OrdersPublisherRole
```

### Common authorization problems

| Problem | Required investigation |
|---|---|
| Publisher cannot publish | Identity policy and topic resource policy |
| SNS cannot send to SQS | SQS queue resource policy |
| SNS cannot invoke Lambda | Lambda resource-based policy |
| Cross-account subscription fails | Topic policy, destination ownership, confirmation |
| Encrypted destination rejects delivery | KMS key policy and service permissions |
| Explicit deny overrides allow | SCPs, permissions boundaries, identity and resource policies |

Use least-privilege permissions and scope service principals to the expected source topic where supported.

## KMS Encryption Failures

SNS supports server-side encryption for supported topic configurations. Encrypted destinations can introduce additional authorization requirements.

### Inspect topic encryption

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId'
```

### Inspect the KMS key

```bash
aws kms describe-key \
    --key-id alias/sns-topic-key
```

Inspect key policy:

```bash
aws kms get-key-policy \
    --key-id alias/sns-topic-key \
    --policy-name default
```

Inspect grants:

```bash
aws kms list-grants \
    --key-id alias/sns-topic-key
```

### Common encryption failures

- Key policy does not permit the required principal.
- Publisher lacks required KMS permissions.
- Key is disabled or pending deletion.
- Cross-account key access is incomplete.
- Encrypted SQS destination permissions are incorrect.
- Key ARN references the wrong Region.

SNS encryption and encrypted destination integrations have distinct permission requirements. Validate both the topic's encryption configuration and the destination's encryption policy.

## Retry Behavior and Dead-Letter Queues

SNS retries delivery failures according to the subscription protocol and its delivery policy.

Retry behavior is not identical across HTTP/S, Lambda, SQS, email, and other protocols.

### Inspect subscription delivery policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.{
        DeliveryPolicy:DeliveryPolicy,
        RedrivePolicy:RedrivePolicy
    }'
```

### HTTP/S retry behavior

For HTTP/S subscriptions, delivery policies control retry behavior, including supported retry stages and backoff configuration.

Review:

- Retry frequency.
- Backoff behavior.
- Maximum retry duration.
- Endpoint capacity.
- Endpoint timeout behavior.

Avoid overly aggressive retry configurations that can amplify an endpoint outage.

### Inspect subscription DLQ configuration

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.RedrivePolicy'
```

A subscription DLQ is an SQS queue configured to retain notifications that SNS cannot successfully deliver after its applicable delivery attempts.

### Inspect DLQ messages

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-notification-dlq" \
    --attribute-names All
```

Inspect:

- Approximate message count.
- Queue policy.
- Retention period.
- Encryption configuration.
- Redrive configuration.

### Distinguish delivery DLQ from consumer DLQ

```mermaid
flowchart TD
    A[SNS Topic] --> B[SQS Subscription Queue]
    A --> C[SNS Subscription DLQ]
    B --> D[Application Consumer]
    D -->|Repeated Processing Failure| E[SQS Consumer DLQ]
```

| Queue | Captures | Failure stage |
|---|---|---|
| SNS subscription DLQ | Notifications SNS could not deliver to the subscription endpoint | SNS-to-endpoint delivery |
| SQS consumer DLQ | Messages received by SQS but repeatedly rejected or failed by the consumer | Application processing |

A message in an SQS consumer DLQ does not necessarily indicate an SNS delivery failure.

## Duplicate Notifications and Delivery Recovery

SNS delivery is at-least-once for standard topics. Duplicate notifications can occur and must be handled by subscriber applications.

A delivery timeout can also produce an uncertain outcome: the subscriber may have persisted the notification but failed to return a successful response before the timeout.

SNS may retry the notification, resulting in duplicate processing attempts.

### Use stable business event identifiers

Example event:

```json
{
  "event_id": "2fbbeb4b-4b89-4c7e-a3c8-4d7cbf02a5c9",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-23T10:30:00Z",
  "payload": {
    "order_id": "ORD-10025"
  }
}
```

The `event_id` should identify the logical business event and remain unchanged across retries.

### Enforce idempotency in PostgreSQL

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type TEXT NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Use a transaction to insert the event identifier and apply the business update atomically:

```sql
INSERT INTO processed_events (
    event_id,
    event_type
)
VALUES (
    %s,
    %s
)
ON CONFLICT (event_id) DO NOTHING;
```

If the insert indicates that the event was already processed, skip the duplicate business operation.

The deduplication record and business update must share the same database transaction.

### Controlled recovery procedure

1. Identify the affected subscription and incident time window.
2. Inspect SNS delivery logs and failure metrics.
3. Locate the subscription DLQ or other configured recovery source.
4. Determine whether each notification was already processed.
5. Correct the endpoint or authorization problem.
6. Validate the notification format.
7. Replay only eligible failed notifications.
8. Verify subscriber processing and business-level outcomes.
9. Confirm that duplicate side effects were not introduced.

Do not blindly replay all DLQ messages into production.

## Monitoring and Alerting

A production SNS integration should monitor both topic-level publishing and subscription-level delivery.

### Recommended monitoring signals

| Signal | Purpose | Alert condition |
|---|---|---|
| Published message count | Verify publishing activity | Unexpected drop |
| Failed notification count | Detect delivery failures | Sustained increase |
| Successful delivery count | Verify delivery activity | Unexpected decline |
| Filtered notification count | Detect filter behavior changes | Unexpected increase |
| Delivery status logs | Identify endpoint-specific errors | Repeated failures |
| Subscription DLQ depth | Detect exhausted delivery attempts | Non-zero or increasing count |
| SQS queue depth | Detect consumer backlog | Exceeds processing SLO |
| Lambda errors | Detect subscriber execution failures | Sustained increase |
| Endpoint latency | Detect slow webhook processing | Approaches delivery timeout |

### CloudWatch alarm example

The following Terraform configuration monitors failed SNS notifications.

```hcl
resource "aws_cloudwatch_metric_alarm" "sns_delivery_failures" {
  alarm_name          = "orders-sns-delivery-failures"
  alarm_description   = "SNS notification delivery failures detected."

  namespace           = "AWS/SNS"
  metric_name         = "NumberOfNotificationsFailed"

  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 2
  datapoints_to_alarm = 2

  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"

  dimensions = {
    TopicName = "orders-events"
  }

  treat_missing_data = "notBreaching"
}
```

The threshold is illustrative. Configure alarms according to the delivery SLO and expected notification volume.

A topic-level alarm may not isolate the failing subscriber. Use delivery status logging and endpoint-specific telemetry for detailed diagnosis.

### Operational dashboards

A useful SNS dashboard should include:

- Published message count.
- Successful notification deliveries.
- Failed notification deliveries.
- Filtered notification counts.
- Subscription DLQ depth.
- SQS consumer backlog.
- Lambda invocation errors.
- Subscriber processing latency.
- HTTP endpoint availability and response codes.

Correlate these signals with application event identifiers and timestamps.

## Production Troubleshooting Runbook

Use this sequence during a message delivery incident.

### Step 1: Establish the failure scope

Determine:

- Which topic is affected?
- Which subscription is affected?
- Which protocol is used?
- When did the failure begin?
- Are all subscribers affected?
- Are publisher requests succeeding?

### Step 2: Verify publishing

Check:

- Publisher API responses.
- `NumberOfMessagesPublished`.
- Publisher IAM role.
- Topic resource policy.
- KMS authorization.
- Application logs.

If publishing fails, investigate the publisher and topic before inspecting subscribers.

### Step 3: Verify subscription configuration

Check:

- Subscription ARN.
- Confirmation status.
- Endpoint.
- Protocol.
- Filter policy.
- Raw message delivery, where applicable.

### Step 4: Inspect delivery failures

Check:

- `NumberOfNotificationsFailed`.
- `NumberOfNotificationsDelivered`.
- Delivery status logs.
- Endpoint response codes.
- Endpoint latency.
- DNS and TLS configuration.

### Step 5: Inspect destination authorization

For SQS:

- Queue policy.
- SNS source ARN condition.
- Queue encryption permissions.

For Lambda:

- Lambda resource policy.
- Function configuration.
- Concurrency.
- Execution logs.

For HTTP/S:

- Endpoint authentication.
- Signature validation.
- Request handling.
- Reverse proxy and application logs.

### Step 6: Inspect retries and DLQ

Determine:

- Whether delivery retries are active.
- Whether the configured delivery policy is appropriate.
- Whether a subscription DLQ exists.
- Whether failed notifications are accumulating.
- Whether recovery is safe.

### Step 7: Restore delivery

Correct the underlying problem:

- Restore endpoint availability.
- Fix IAM or resource policies.
- Correct filter policies.
- Restore KMS access.
- Increase endpoint capacity.
- Correct application request handling.

### Step 8: Validate recovery

Verify:

- Controlled notification delivery succeeds.
- Expected subscribers receive the notification.
- Subscriber processing completes.
- Delivery failure metrics return to normal.
- DLQ depth stops increasing.
- Business operations remain idempotent.

### Incident decision flow

```mermaid
flowchart TD
    A[Notification Delivery Failure] --> B{Publish Successful?}
    B -->|No| C[Inspect Publisher IAM and Topic Policy]
    B -->|Yes| D{Subscription Confirmed?}
    D -->|No| E[Resolve Subscription Confirmation]
    D -->|Yes| F{Filter Policy Matches?}
    F -->|No| G[Correct Filter or Publisher Attributes]
    F -->|Yes| H{Endpoint Delivery Successful?}
    H -->|No| I[Inspect Endpoint, Permissions and Delivery Logs]
    H -->|Yes| J{Subscriber Processing Successful?}
    J -->|No| K[Inspect Application Logs and Consumer DLQ]
    J -->|Yes| L[Validate Business Outcome]
    C --> M[Apply Remediation]
    E --> M
    G --> M
    I --> M
    K --> M
    M --> N[Verify Recovery]
    L --> N
```

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Treating a successful publish as successful delivery | SNS publishing and endpoint delivery are separate operations | Monitor delivery metrics and logs |
| Investigating only topic-level metrics | One subscription can fail independently | Inspect each subscriber |
| Ignoring subscription confirmation | Pending subscriptions cannot receive normal notifications | Verify subscription state |
| Assuming filtered messages are failed deliveries | Filtering intentionally excludes unmatched messages | Inspect filter metrics and policy |
| Returning HTTP success before persistence | Subscriber crashes can lose notifications after acknowledgment | Persist before returning 2xx |
| Ignoring SNS signature validation | Untrusted requests can impersonate SNS notifications | Validate signatures and certificate origins |
| Using broad SQS policies | Untrusted principals may send messages to internal queues | Restrict access to the expected topic |
| Treating Lambda invocation as business success | Function execution can fail after invocation | Validate application processing |
| Assuming all retries are identical | Retry semantics vary by protocol | Review protocol-specific delivery behavior |
| Replaying DLQ messages without deduplication | Business operations can execute more than once | Use stable event IDs and idempotent processing |
| Increasing retries without endpoint capacity analysis | Can amplify an outage | Fix capacity and use controlled retry policies |
| Logging full notification payloads | Sensitive data can leak into logs | Log identifiers and redacted metadata |

## Key Takeaways

- SNS publishing success does not guarantee subscriber delivery; investigate publishing, subscription evaluation, endpoint delivery, and application processing separately.
- Use CloudWatch delivery metrics and SNS delivery status logs to identify endpoint-specific failures.
- Verify subscription confirmation, filter policies, IAM permissions, KMS access, and destination resource policies before changing retry settings.
- Configure appropriate dead-letter queues and controlled replay procedures for recoverable delivery failures.
- Design subscribers for at-least-once delivery using durable acknowledgment, stable event identifiers, and transactional idempotency.