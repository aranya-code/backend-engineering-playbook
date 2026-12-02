# 01- Troubleshooting Methodology

## Overview

Amazon Simple Notification Service (Amazon SNS) is a fully managed pub/sub messaging service used to distribute messages from publishers to multiple subscribers.

SNS is commonly used in event-driven backend architectures to decouple microservices, distribute notifications, trigger asynchronous workflows, and integrate AWS services.

A typical architecture may use SNS to distribute events from a Django or FastAPI application to:

- Amazon SQS queues.
- AWS Lambda functions.
- HTTPS endpoints.
- Email and SMS subscribers.
- Other supported AWS service integrations.

Production failures can occur at several stages of the notification lifecycle:

- Publishers cannot publish messages.
- SNS rejects messages because of IAM or resource policies.
- Subscriptions are not confirmed.
- Messages are filtered out by subscription policies.
- Subscribers cannot receive or process messages.
- HTTP endpoints return errors.
- SQS or Lambda integrations fail.
- Delivery retries increase latency.
- Messages reach a configured dead-letter queue.
- Encryption or cross-account permissions prevent delivery.

A reliable troubleshooting methodology must distinguish publishing failures from subscription, delivery, and subscriber-processing failures.

## SNS Messaging Architecture

SNS uses a topic-based publish/subscribe model.

A publisher sends a message to an SNS topic. SNS evaluates the topic's subscriptions and delivers the message to eligible endpoints.

```mermaid
flowchart TD
    A[Backend Application] --> B[SNS Topic]
    B --> C{Subscription Filter}
    C -->|Match| D[SQS Queue]
    C -->|Match| E[Lambda Function]
    C -->|Match| F[HTTPS Endpoint]
    C -->|Match| G[Email or SMS]
    C -->|No Match| H[Message Not Delivered to Subscription]
    D --> I[Queue Consumer]
    E --> J[Lambda Processing]
    F --> K[HTTP Subscriber]
```

### Core components

| Component | Responsibility | Common failure |
|---|---|---|
| Publisher | Sends messages to a topic | Invalid request, IAM denial, throttling |
| Topic | Distributes published messages | Incorrect topic ARN or policy |
| Subscription | Connects a topic to an endpoint | Unconfirmed or deleted subscription |
| Filter policy | Determines which messages reach a subscriber | Attribute mismatch or invalid policy |
| Delivery mechanism | Sends messages to the endpoint | Endpoint unavailable or authorization failure |
| Subscriber | Processes delivered messages | Application exception or timeout |
| Dead-letter queue | Preserves messages that cannot be delivered after configured retries | Missing permissions or incorrect configuration |
| KMS key | Protects encrypted messages | Key policy or authorization failure |

## Troubleshooting Methodology

Use a stage-based investigation rather than changing topic policies, subscription settings, or retry configuration without evidence.

The primary diagnostic stages are:

1. Verify AWS account, Region, and identity.
2. Inspect topic configuration and status.
3. Verify publisher permissions and message publication.
4. Inspect subscription configuration and confirmation status.
5. Validate filter policies.
6. Investigate endpoint delivery.
7. Inspect subscriber processing.
8. Verify IAM, KMS, and resource policies.
9. Inspect retry behavior and dead-letter queues.
10. Validate end-to-end message delivery.

### End-to-end troubleshooting workflow

```mermaid
flowchart TD
    A[SNS Incident Reported] --> B[Verify AWS Account and Region]
    B --> C[Inspect Topic Configuration]
    C --> D{Publisher Can Publish?}
    D -->|No| E[Inspect Publisher IAM and API Errors]
    D -->|Yes| F{Subscription Exists and Is Confirmed?}
    F -->|No| G[Inspect Subscription Configuration]
    F -->|Yes| H{Filter Policy Matches?}
    H -->|No| I[Inspect Message Attributes and Filter Policy]
    H -->|Yes| J{Delivery Successful?}
    J -->|No| K[Inspect Endpoint and Delivery Logs]
    J -->|Yes| L{Subscriber Processing Successful?}
    L -->|No| M[Inspect Consumer Application]
    L -->|Yes| N[Validate Business-Level Outcome]
    E --> O[Correct Root Cause]
    G --> O
    I --> O
    K --> O
    M --> O
    O --> P[Verify Recovery]
    N --> P
```

## Establish the Diagnostic Environment

### Verify AWS CLI

```bash
aws --version
```

Use AWS CLI v2 for production diagnostics.

### Verify the active AWS identity

```bash
aws sts get-caller-identity
```

Confirm:

- AWS account ID.
- Assumed role or IAM user.
- Expected production identity.
- Access to the intended environment.

### Configure the target Region

```bash
export AWS_REGION="ap-south-1"
export AWS_DEFAULT_REGION="$AWS_REGION"
```

Set the topic ARN:

```bash
export SNS_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:orders-events"
```

For repeatable diagnostics, use an explicit AWS profile:

```bash
aws sts get-caller-identity \
    --profile production \
    --region ap-south-1
```

Do not assume that a topic is missing simply because a command executed against the wrong account or Region.

### Required diagnostic permissions

A read-only diagnostic role may require permissions such as:

| Permission | Purpose |
|---|---|
| `sns:ListTopics` | List topics |
| `sns:GetTopicAttributes` | Inspect topic configuration |
| `sns:ListSubscriptionsByTopic` | Inspect topic subscriptions |
| `sns:GetSubscriptionAttributes` | Inspect subscription configuration |
| `sns:ListSubscriptions` | List account subscriptions |
| `sns:ListTagsForResource` | Inspect resource tags |
| `cloudwatch:GetMetricData` | Retrieve SNS metrics |
| `cloudwatch:DescribeAlarms` | Inspect alarms |
| `logs:FilterLogEvents` | Inspect delivery logs where configured |
| `sqs:GetQueueAttributes` | Inspect an SQS subscriber or DLQ |
| `lambda:GetFunctionConfiguration` | Inspect Lambda subscribers |
| `kms:DescribeKey` | Inspect encryption keys |

Additional permissions may be required for destination-specific diagnostics.

Separate diagnostic access from permissions that modify production resources.

## Inspect SNS Resources

### List topics

```bash
aws sns list-topics
```

The response contains topic ARNs visible to the current identity in the selected Region.

### Inspect topic attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN"
```

Important attributes include:

- `TopicArn`
- `DisplayName`
- `Owner`
- `SubscriptionsConfirmed`
- `SubscriptionsPending`
- `SubscriptionsDeleted`
- `Policy`
- `KmsMasterKeyId`
- `FifoTopic`
- `ContentBasedDeduplication`

Not every attribute applies to every topic type.

### Inspect selected topic attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes.{
        TopicArn:TopicArn,
        Owner:Owner,
        Confirmed:SubscriptionsConfirmed,
        Pending:SubscriptionsPending,
        Deleted:SubscriptionsDeleted,
        KmsKey:KmsMasterKeyId,
        FifoTopic:FifoTopic,
        ContentBasedDeduplication:ContentBasedDeduplication
    }'
```

### Inspect topic tags

```bash
aws sns list-tags-for-resource \
    --resource-arn "$SNS_TOPIC_ARN"
```

Tags help identify ownership, environment, application, and operational responsibility.

### Verify topic type

SNS supports standard and FIFO topics.

| Feature | Standard topic | FIFO topic |
|---|---|---|
| Delivery ordering | Best-effort ordering | Ordering within a message group |
| Deduplication | No SNS FIFO deduplication guarantee | Deduplication support |
| Throughput | High throughput with best-effort ordering | FIFO throughput constraints apply |
| Message group ID | Not applicable | Required for FIFO publishing |
| Typical use | Notifications and independent events | Ordered event workflows |

A mismatch between publisher assumptions and topic type can cause unexpected behavior.

## Diagnose Publishing Failures

Publishing failures occur when the application cannot successfully submit a message to SNS.

Common causes include:

- Incorrect topic ARN.
- Wrong AWS account or Region.
- Missing `sns:Publish` permission.
- Topic resource policy restrictions.
- KMS authorization failures.
- Invalid message structure.
- Message size limits.
- FIFO-specific publishing requirements.
- AWS service throttling or transient errors.

### Test publishing permissions

Verify the publisher identity:

```bash
aws sts get-caller-identity
```

Inspect the topic policy:

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text
```

The publisher must have permission to publish to the topic through the applicable identity and resource policies.

### Publish a diagnostic message

Use a dedicated test event or a topic explicitly intended for diagnostics:

```bash
aws sns publish \
    --topic-arn "$SNS_TOPIC_ARN" \
    --subject "SNS diagnostic event" \
    --message '{"event_id":"diagnostic-001","event_type":"health.check"}'
```

A successful response returns a `MessageId`.

This confirms that SNS accepted the publish request. It does not prove that subscribers received or processed the message.

Avoid sending test events into production business workflows unless subscribers can safely identify and ignore them.

### Inspect publisher exceptions

| Error | Meaning | Investigation |
|---|---|---|
| `AuthorizationError` | Publisher is not authorized | Inspect IAM and topic policy |
| `NotFound` or invalid resource error | Topic ARN is incorrect or unavailable | Verify account, Region, and ARN |
| `InvalidParameter` | Request parameters are invalid | Inspect message and publishing attributes |
| `KMSAccessDenied` | Encryption access is denied | Inspect KMS key policy and permissions |
| `Throttling` | Request rate exceeds applicable limits | Review publish rate and quotas |
| `InternalError` | Transient service-side failure | Apply bounded retry with backoff |

Exact error codes depend on the API operation and failure condition.

### Inspect publisher application logs

For Python applications using Boto3, log:

- Topic ARN.
- Application event identifier.
- SNS message ID when available.
- AWS request ID when available.
- Exception type.
- Retry attempt.
- Publication timestamp.

Do not log sensitive message payloads.

## Diagnose Subscription Problems

A topic can accept messages successfully while subscribers receive nothing.

Subscription configuration is therefore a separate diagnostic stage.

### List topic subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN"
```

Inspect subscription endpoints and protocols:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Subscriptions[*].{
        Protocol:Protocol,
        Endpoint:Endpoint,
        SubscriptionArn:SubscriptionArn
    }'
```

### Inspect subscription status

SNS subscriptions can be:

| State | Meaning |
|---|---|
| Confirmed | Endpoint has confirmed the subscription |
| Pending confirmation | Endpoint has not completed confirmation |
| Deleted | Subscription has been removed |

A pending subscription cannot be treated as an active delivery destination.

### Inspect subscription attributes

```bash
aws sns get-subscription-attributes \
    --subscription-arn "arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id"
```

Important attributes include:

- `SubscriptionArn`
- `TopicArn`
- `Protocol`
- `Endpoint`
- `Owner`
- `RawMessageDelivery`
- `FilterPolicy`
- `FilterPolicyScope`
- `RedrivePolicy`
- `DeliveryPolicy`

Not all attributes are relevant to every subscription protocol.

### Check pending subscriptions

```bash
aws sns list-subscriptions \
    --query 'Subscriptions[?SubscriptionArn==`PendingConfirmation`]'
```

Common reasons for pending confirmation include:

- An email recipient has not confirmed the subscription.
- An HTTP or HTTPS endpoint has not processed the confirmation request.
- Confirmation messages are being rejected or ignored.
- The endpoint is unavailable during confirmation.

For HTTP/S subscriptions, the endpoint must correctly handle SNS subscription confirmation requests before notifications can be delivered.

## Diagnose Subscription Filter Policies

SNS subscription filter policies determine which published messages are delivered to a subscriber.

A valid subscription can receive no messages when its filter policy does not match the published message attributes or body.

### Inspect filter policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.{
        FilterPolicy:FilterPolicy,
        FilterPolicyScope:FilterPolicyScope
    }'
```

### Understand filter policy scope

SNS supports filtering based on message attributes or message body, depending on the configured filter policy scope.

| Scope | Filtering behavior |
|---|---|
| `MessageAttributes` | Evaluates message attributes |
| `MessageBody` | Evaluates the JSON message body |

The publisher and subscription must agree on the expected message structure.

### Example message attributes

A publisher may send:

```json
{
  "event_id": "evt-10025",
  "event_type": "order.created",
  "order_id": "ORD-10025"
}
```

With message attributes:

```json
{
  "event_type": {
    "DataType": "String",
    "StringValue": "order.created"
  }
}
```

A subscription filter policy can match the event type:

```json
{
  "event_type": [
    "order.created",
    "order.updated"
  ]
}
```

If the publisher omits `event_type`, the filter does not match.

### Common filter policy mistakes

- Publishing an attribute with a different name.
- Using a different data type.
- Expecting body filtering while the scope remains `MessageAttributes`.
- Sending invalid JSON when using body filtering.
- Assuming unmatched messages are automatically placed in a DLQ.

Unmatched messages are not delivered to that subscription. A subscription DLQ is intended for supported delivery failures, not messages intentionally excluded by filtering.

## Diagnose Subscriber Delivery Failures

SNS delivery behavior depends on the subscription protocol.

Different subscriber types have different failure signals and recovery mechanisms.

| Subscriber | Typical failure | Diagnostic focus |
|---|---|---|
| SQS | Queue policy denies SNS | Queue resource policy and message metrics |
| Lambda | Invocation rejected or function errors | Lambda permissions, concurrency, logs |
| HTTP/S | Endpoint timeout or non-success response | Endpoint health, TLS, authentication |
| Email | Invalid address or delivery rejection | Subscription confirmation and delivery status |
| SMS | Invalid destination or carrier rejection | Destination number, account configuration, delivery status |

### SQS subscriber

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue" \
    --attribute-names All
```

Important attributes include:

- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `RedrivePolicy`
- `VisibilityTimeout`
- `Policy`

Verify that the SQS queue policy allows the SNS topic to call `sqs:SendMessage`.

An illustrative queue policy statement:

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

The policy should be integrated into the queue's complete resource policy rather than replacing unrelated statements.

### Lambda subscriber

Inspect Lambda permissions:

```bash
aws lambda get-policy \
    --function-name orders-notification-handler
```

SNS requires permission to invoke the function.

Inspect function configuration:

```bash
aws lambda get-function-configuration \
    --function-name orders-notification-handler
```

Inspect recent logs:

```bash
aws logs tail \
    "/aws/lambda/orders-notification-handler" \
    --since 1h
```

Distinguish SNS delivery to Lambda from successful business processing inside the function.

A successful invocation does not guarantee that the function completed the intended business operation.

### HTTP/S subscriber

For HTTP/S endpoints, inspect:

- Endpoint availability.
- TLS certificate validity.
- DNS resolution.
- Authentication.
- Request processing latency.
- HTTP response codes.
- SNS confirmation handling.
- Endpoint rate limits.

A subscriber should return a successful HTTP response only after it has accepted responsibility for the notification according to its durability requirements.

For asynchronous processing, a common design is to persist the notification or enqueue it into a durable queue before acknowledging SNS.

### Email and SMS subscribers

For email subscriptions:

- Verify subscription confirmation.
- Check recipient address validity.
- Inspect delivery status logging where configured.
- Check recipient mail filtering and provider rejection.

For SMS:

- Verify the destination number and country code.
- Inspect account-level SMS settings and spending limits.
- Review delivery status and carrier errors where available.
- Check applicable messaging restrictions and regional requirements.

A confirmed email or SMS subscription does not guarantee that the recipient's provider successfully delivers the notification to the end user.

## Inspect SNS CloudWatch Metrics

CloudWatch metrics provide visibility into publishing and delivery behavior.

SNS metrics are published in the `AWS/SNS` namespace.

### Important metrics

| Metric | Purpose | Diagnostic use |
|---|---|---|
| `NumberOfMessagesPublished` | Messages published to a topic | Verify publisher activity |
| `NumberOfNotificationsDelivered` | Notifications delivered successfully | Identify delivery degradation |
| `NumberOfNotificationsFailed` | Failed notification deliveries | Investigate endpoint failures |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by filtering | Verify filter policy behavior |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Messages excluded due to invalid attributes | Inspect message attributes |
| `NumberOfNotificationsFilteredOut-NoMessageAttributes` | Messages excluded because required attributes are missing | Inspect publisher payload |
| `PublishSize` | Published message size | Investigate message-size problems |
| `SMSMonthToDateSpentUSD` | Month-to-date SMS spending | Monitor SMS spending |
| `SMSSuccessRate` | SMS delivery success rate | Investigate SMS delivery quality |

Metric availability and dimensions vary by protocol, feature, and monitoring configuration.

### Inspect published messages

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

### Inspect failed notifications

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

### Inspect successful deliveries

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

Use the same time window and aggregation period when comparing published, delivered, filtered, and failed notifications.

These metrics do not necessarily form a simple arithmetic reconciliation. Subscription-level behavior, protocol differences, filtering, and metric dimensions must be considered.

## Inspect Delivery Status Logging

SNS can publish delivery status logs for supported protocols.

Delivery status logging helps diagnose whether SNS successfully delivered notifications to endpoints.

Depending on protocol and configuration, logs can include:

- Message ID.
- Endpoint.
- Delivery attempt information.
- Delivery response.
- Failure reason.
- Delivery latency.

### Inspect topic delivery logging configuration

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes'
```

Review delivery status logging configuration and the IAM role used for logging.

### Inspect CloudWatch log groups

```bash
aws logs describe-log-groups \
    --log-group-name-prefix "sns/"
```

The exact log group names depend on the SNS delivery status logging configuration.

### Search delivery failures

```bash
aws logs filter-log-events \
    --log-group-name "/aws/sns/ap-south-1/123456789012/orders-events" \
    --filter-pattern "FAILURE"
```

Use the actual configured log group rather than assuming a fixed naming convention.

Delivery status logging is especially useful for HTTP/S, Lambda, and platform endpoint integrations where delivery attempts and endpoint responses need investigation.

## IAM and Resource Policy Diagnostics

SNS authorization involves identity-based policies, topic resource policies, and destination resource policies.

A publisher may have `sns:Publish` permission but still be blocked by a topic policy or an explicit deny.

### Inspect topic policy

```bash
aws sns get-topic-attributes \
    --topic-arn "$SNS_TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text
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

List inline policies:

```bash
aws iam list-role-policies \
    --role-name OrdersPublisherRole
```

### Verify cross-account publishing

Cross-account publishing requires compatible authorization on the topic and publisher identity.

Check:

- Topic policy principal.
- Publisher role identity policy.
- Explicit deny statements.
- Organization service control policies.
- Permissions boundaries.
- Session policies.
- Correct account and Region.

Do not resolve cross-account access failures by making the topic public.

### Inspect CloudTrail events

CloudTrail can help investigate SNS API calls and control-plane changes.

Search event history:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
    --max-results 50
```

Inspect relevant events for:

- `Publish`
- `Subscribe`
- `ConfirmSubscription`
- `Unsubscribe`
- `SetTopicAttributes`
- `SetSubscriptionAttributes`
- `AddPermission`
- `RemovePermission`

CloudTrail event availability and retention depend on the configured trail and event history.

## KMS and Encryption Diagnostics

SNS supports server-side encryption for supported topic configurations.

When encryption is enabled, publishing and delivery can depend on KMS authorization.

### Inspect topic encryption configuration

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

- Publisher lacks required KMS permissions.
- KMS key policy does not authorize the relevant service or principal.
- Key is disabled or pending deletion.
- Cross-account key access is incomplete.
- Key ARN references the wrong Region.
- Key rotation or policy changes affect existing integrations.

KMS requirements vary by SNS operation and integration. Validate the documented permissions for the actual publishing and subscription architecture.

## Retry and Dead-Letter Queue Diagnostics

SNS delivery retries depend on the subscription protocol.

HTTP/S delivery uses delivery policies and retry behavior. Other protocols have their own service-specific delivery semantics.

A subscription can also be configured with a dead-letter queue for supported delivery failures.

### Inspect subscription redrive policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn "SUBSCRIPTION_ARN" \
    --query 'Attributes.RedrivePolicy'
```

### Inspect the DLQ

```bash
aws sqs get-queue-attributes \
    --queue-url "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-notification-dlq" \
    --attribute-names All
```

Check:

- Approximate message count.
- Queue policy.
- Redrive configuration.
- Encryption settings.
- Retention period.
- Visibility timeout.

### Distinguish SNS delivery DLQ from SQS consumer DLQ

These solve different problems.

| DLQ type | Captures | Typical failure |
|---|---|---|
| SNS subscription DLQ | Notifications SNS could not successfully deliver to a supported subscriber | Endpoint delivery failure |
| SQS consumer DLQ | Messages received by SQS but repeatedly failed during consumer processing | Application processing failure |

For an SNS-to-SQS architecture, both may be useful.

```mermaid
flowchart TD
    A[Publisher] --> B[SNS Topic]
    B --> C[SQS Queue]
    B --> D[SNS Subscription DLQ]
    C --> E[Consumer]
    E -->|Processing Failure| F[SQS Consumer DLQ]
```

Do not assume that a message in the SQS consumer DLQ represents an SNS delivery failure.

## Production Incident Investigation

### Establish the incident scope

Record:

- AWS account and Region.
- Topic ARN.
- Subscription ARN.
- Subscriber protocol.
- Affected endpoint.
- Incident start time.
- Application event identifiers.
- Whether publishing is failing or delivery is failing.
- Whether the issue affects all subscribers or only one.

### Compare publisher and subscriber behavior

Use the following interpretation:

| Observation | Likely investigation area |
|---|---|
| Publish requests fail | Publisher IAM, topic policy, KMS, request validation |
| Publish succeeds but no subscribers receive messages | Subscription status, filters, delivery configuration |
| One subscriber fails while others work | Subscriber-specific policy, endpoint, or protocol |
| Notifications are filtered out | Filter policy and message attributes |
| SNS reports delivery failure | Endpoint availability, authorization, retry behavior |
| Subscriber receives messages but business operation fails | Consumer application and downstream dependencies |
| Messages reach a DLQ | Delivery or processing failure, depending on DLQ type |

### Incident decision flow

```mermaid
flowchart TD
    A[Notification Missing] --> B{SNS Publish Successful?}
    B -->|No| C[Inspect Publisher and Topic Authorization]
    B -->|Yes| D{Subscription Confirmed?}
    D -->|No| E[Resolve Subscription Confirmation]
    D -->|Yes| F{Filter Policy Matches?}
    F -->|No| G[Inspect Attributes and Message Body]
    F -->|Yes| H{SNS Delivery Successful?}
    H -->|No| I[Inspect Delivery Logs and Endpoint]
    H -->|Yes| J{Subscriber Processed Message?}
    J -->|No| K[Inspect Consumer Logs and DLQ]
    J -->|Yes| L[Validate Business Outcome]
    C --> M[Correct Root Cause]
    E --> M
    G --> M
    I --> M
    K --> M
    M --> N[Verify End-to-End Recovery]
    L --> N
```

### Recovery validation

After correcting the failure:

- Publish a controlled diagnostic event.
- Verify SNS returns a message ID.
- Confirm the expected subscription receives the notification.
- Verify the subscriber acknowledges or persists the message.
- Inspect application processing results.
- Check DLQ counts and delivery metrics.
- Confirm no unexpected duplicate business operations occurred.
- Record the incident timeline and root cause.

## Production Best Practices

### Use durable subscriber architectures

For important asynchronous workflows, prefer SNS fan-out to SQS rather than relying exclusively on direct HTTP delivery.

```mermaid
flowchart LR
    A[Backend Services] --> B[SNS Topic]
    B --> C[Orders SQS Queue]
    B --> D[Analytics SQS Queue]
    B --> E[Notifications SQS Queue]
    C --> F[Orders Worker]
    D --> G[Analytics Worker]
    E --> H[Notification Worker]
```

Benefits include:

- Independent subscriber scaling.
- Durable buffering.
- Consumer-controlled processing.
- Visibility timeout and retry management.
- SQS dead-letter queues.
- Reduced coupling between publisher and consumers.

### Make subscribers idempotent

SNS standard topics provide at-least-once delivery behavior. Subscribers must tolerate duplicate notifications.

Use:

- Stable event identifiers.
- Database unique constraints.
- Idempotent updates.
- Transactional deduplication.
- Safe retry handling.

Do not use SNS `MessageId` as a substitute for a stable business event identifier when the publisher may republish the same logical event.

### Keep publisher retries bounded

Transient publishing failures should use exponential backoff with jitter.

Avoid infinite retry loops that can overload SNS or create large duplicate volumes.

For critical event publication, consider a transactional outbox:

1. Commit the business transaction and an outbox event in the same database transaction.
2. Publish pending events asynchronously.
3. Mark successfully published events.
4. Retry failures with bounded backoff.
5. Allow subscribers to process duplicates idempotently.

### Monitor each subscription independently

Topic-level metrics alone may hide problems affecting one subscriber.

Use delivery status logging and subscriber-specific metrics to identify the failing endpoint.

### Protect sensitive data

- Use least-privilege topic and subscription policies.
- Encrypt topics where required.
- Restrict access to delivery logs.
- Avoid sensitive payloads in subjects and logs.
- Validate HTTPS endpoint certificates.
- Protect webhook authentication credentials.
- Use private SQS queues for internal asynchronous workflows.
- Audit cross-account topic policies.

### Design for operational recovery

- Configure appropriate DLQs for supported delivery paths.
- Monitor DLQ message counts.
- Define replay procedures.
- Preserve event identifiers.
- Validate message schemas.
- Establish delivery latency and success SLOs.
- Test endpoint outages and retry behavior.
- Document subscription ownership and escalation paths.

## Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Checking only the publish response | A successful publish does not guarantee subscriber delivery | Inspect subscription and delivery metrics |
| Assuming every subscription is confirmed | Pending subscriptions do not receive normal notifications | Inspect subscription ARN and confirmation state |
| Ignoring filter policies | Valid messages can be intentionally excluded | Compare message attributes and filter scope |
| Treating all DLQs as equivalent | SNS and SQS DLQs capture different failure stages | Identify which component owns the DLQ |
| Granting broad topic permissions | Creates unnecessary access exposure | Scope permissions to trusted publishers |
| Assuming Lambda invocation means business success | Function execution can fail after invocation | Validate application-level processing |
| Ignoring HTTP response behavior | Endpoint acknowledgments control delivery retry decisions | Acknowledge only after durable acceptance |
| Retrying every error indefinitely | Permanent failures create unnecessary load | Classify errors and use bounded retries |
| Ignoring duplicate notifications | Repeated delivery can duplicate business operations | Implement idempotent consumers |
| Using topic-level metrics alone | One subscription may fail while others remain healthy | Monitor delivery at subscriber level |

## Key Takeaways

- Troubleshoot SNS publishing, subscription configuration, filtering, delivery, and subscriber processing as separate stages.
- A successful `Publish` response confirms SNS accepted the message, not that subscribers processed it.
- Verify subscription confirmation and filter policies before investigating downstream application code.
- Use delivery status logs, CloudWatch metrics, and appropriate DLQs to identify and recover from delivery failures.
- Design publishers and subscribers for retries, duplicate notifications, least-privilege access, and controlled recovery.