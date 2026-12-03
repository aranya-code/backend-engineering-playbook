# 07- Troubleshooting Scenario Questions

## Overview

Troubleshooting Amazon Simple Notification Service (SNS) requires understanding the complete message lifecycle, from publishing through subscription evaluation and endpoint delivery.

An SNS publishing operation can succeed while downstream processing still fails. Similarly, a subscription can be active while notifications are being filtered, throttled, rejected, or delivered to an endpoint that cannot process them.

Production troubleshooting should isolate failures by boundary:

- Publisher authentication and authorization.
- Topic configuration and publishing.
- Message filtering.
- Subscription configuration.
- Endpoint delivery and retry behavior.
- SQS buffering and consumer processing.
- Dead-letter queues.
- Encryption and KMS permissions.
- Monitoring and operational visibility.

The most effective approach is to correlate SNS metrics, CloudTrail events, application logs, SQS metrics, and stable event identifiers rather than treating every messaging failure as an SNS problem.

## SNS Troubleshooting Workflow

### General diagnostic flow

```mermaid
flowchart TD
    A[Message Not Processed] --> B{Was Publish Successful?}
    B -->|No| C[Inspect IAM, Topic ARN, KMS and API Errors]
    B -->|Yes| D{Does Subscription Exist?}
    D -->|No| E[Inspect Subscription Configuration]
    D -->|Yes| F{Does Filter Match?}
    F -->|No| G[Inspect Filter Policy and Message Attributes]
    F -->|Yes| H{Was Notification Delivered?}
    H -->|No| I[Inspect Delivery Metrics, Retry Policy and DLQ]
    H -->|Yes| J{Is Consumer Processing It?}
    J -->|No| K[Inspect SQS Backlog, Worker Logs and Consumer DLQ]
    J -->|Yes| L[Verify Business Outcome]
```

### Recommended investigation sequence

| Layer | What to inspect |
|---|---|
| Publisher | API response, credentials, IAM permissions, topic ARN |
| Topic | Topic type, encryption, resource policy, attributes |
| Subscription | Protocol, endpoint, confirmation status, filter policy |
| Delivery | Delivery metrics, endpoint response, retry policy |
| SQS | Queue depth, visibility timeout, redrive policy |
| Consumer | Application logs, database errors, idempotency |
| Security | IAM, resource policies, KMS key policy, TLS |
| Operations | CloudWatch alarms, CloudTrail, correlation IDs |

## SNS Publish Operation Returns AccessDenied

### Scenario

A Django application publishes an order event to SNS, but the API returns:

```text
An error occurred (AuthorizationError) when calling the Publish operation:
User is not authorized to perform: SNS:Publish
```

### Possible causes

- The IAM role does not have `sns:Publish`.
- The policy references the wrong topic ARN.
- The topic resource policy explicitly denies the publisher.
- The application is using an unexpected IAM identity.
- An AWS Organizations SCP or permissions boundary restricts access.
- The publisher is accessing a topic in another account without the required resource policy.

### Troubleshooting

First, identify the credentials used by the application.

```bash
aws sts get-caller-identity
```

Inspect the topic ARN:

```bash
aws sns list-topics
```

Inspect the topic attributes and resource policy:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events
```

Check the application's IAM permissions and verify that the role has an appropriate policy.

### Example least-privilege policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

### Production recommendations

- Verify the actual runtime identity, not just the developer's AWS CLI identity.
- Check both identity-based and resource-based policies.
- Review explicit denies, SCPs, and permissions boundaries.
- Avoid granting `sns:*` to resolve a publishing permission issue.
- Test permissions using the same role and environment as the application.

### Interview question

**Q: The developer can publish from the AWS CLI, but the application receives AccessDenied. Why?**

The CLI and application may use different AWS identities. The application could be using an EC2 instance profile, ECS task role, Lambda execution role, or EKS workload identity with different permissions.

## SNS Publish Succeeds but Subscribers Do Not Receive Messages

### Scenario

The publisher receives a successful response from `sns:Publish`, but subscribers report that no messages are arriving.

### Important distinction

A successful SNS publish confirms that SNS accepted the publishing request. It does not guarantee that every subscriber successfully received or processed the notification.

### Possible causes

- No active subscriptions exist.
- The subscription is pending confirmation.
- A filter policy excludes the event.
- The endpoint is unavailable.
- The endpoint rejects notifications.
- SNS delivery is failing.
- The application is observing the wrong topic or Region.

### Troubleshooting

List subscriptions for the topic:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events
```

Inspect subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id
```

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events
```

Review CloudWatch metrics:

- `NumberOfMessagesPublished`
- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`
- `NumberOfNotificationsFilteredOut`

### Diagnostic interpretation

| Observation | Possible explanation |
|---|---|
| Published increases, delivered does not | Delivery failure, filtering, or subscription issue |
| Filtered-out metrics increase | Filter policy does not match published events |
| Delivery failures increase | Endpoint or delivery configuration problem |
| SNS delivery succeeds, SQS backlog increases | Consumer processing is delayed |
| No subscription exists | Topic has no configured destination |

Metric interpretation depends on subscription protocol and available dimensions. Do not assume that one metric alone identifies the failure.

### Production recommendation

Trace one event using its `event_id` through publisher logs, SNS publishing metrics, subscriber delivery, and downstream consumer logs.

## SNS Subscription Remains PendingConfirmation

### Scenario

An HTTP/S subscription is created, but its status remains:

```text
PendingConfirmation
```

Notifications are not delivered to the endpoint.

### Possible causes

- The endpoint did not receive the confirmation request.
- The endpoint returned an unsuccessful HTTP response.
- The confirmation message was not handled correctly.
- The confirmation URL was not processed.
- The subscription was created with an incorrect endpoint.
- Network or firewall rules prevent SNS from reaching the endpoint.

### Troubleshooting

Inspect the subscription:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events
```

Check the endpoint's application logs and reverse-proxy logs.

Verify:

- The endpoint is publicly reachable where required.
- HTTPS configuration is valid.
- The application accepts the SNS confirmation request.
- The confirmation workflow uses validated SNS data.
- The subscription endpoint is correct.

### Confirmation lifecycle

```mermaid
sequenceDiagram
    participant A as Application
    participant SNS as SNS
    participant API as HTTP Endpoint

    A->>SNS: Subscribe
    SNS-->>A: PendingConfirmation
    SNS->>API: SubscriptionConfirmation
    API->>API: Validate SNS signature
    API->>SNS: ConfirmSubscription
    SNS-->>API: Subscription confirmed
```

### Production recommendations

- Handle subscription confirmation as a separate message type.
- Validate the signature before trusting confirmation data.
- Do not blindly follow arbitrary confirmation URLs.
- Monitor subscriptions that remain pending.
- Automate confirmation through controlled infrastructure workflows where appropriate.

### Interview question

**Q: Does creating an SNS subscription immediately make it active?**

Not necessarily. Protocols requiring endpoint confirmation remain pending until the confirmation process completes.

## SNS Filter Policy Is Excluding Valid Messages

### Scenario

The publisher sends order events, but the Notification Service receives none of them.

The subscription is active and SNS publishing succeeds.

### Possible causes

- Filter policy uses the wrong attribute name.
- Attribute values have different capitalization.
- Publisher omits required message attributes.
- The filter policy uses an unsupported value type.
- The subscription uses the wrong filter scope.
- The filter policy was recently changed.

### Example publisher

```python
import json

sns_client.publish(
    TopicArn=topic_arn,
    Message=json.dumps({
        "event_id": "evt-1001",
        "order_id": "ord-2001",
    }),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created",
        }
    },
)
```

### Example filter policy

```json
{
  "event_type": [
    "order.created"
  ]
}
```

The attribute name and value must match the published message attribute.

### Inspect subscription attributes

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

Update the filter policy if necessary:

```bash
aws sns set-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN" \
  --attribute-name FilterPolicy \
  --attribute-value '{"event_type":["order.created"]}'
```

### Check filter scope

SNS supports filtering based on message attributes or the message body.

Inspect the `FilterPolicyScope` subscription attribute.

Typical values are:

- `MessageAttributes`
- `MessageBody`

The default behavior is message-attribute filtering.

### Important operational behavior

Filter policy changes are eventually consistent. Allow time for the configuration change to propagate before concluding that the updated policy is ineffective.

### Monitoring

Review:

- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsFilteredOut-InvalidAttributes`
- `NumberOfNotificationsFilteredOut-NoMessageAttributes`

The exact metrics available depend on the filtering configuration.

### Common mistake

Assuming that JSON fields inside the message body are automatically evaluated as message attributes.

They are not. The subscription must use the appropriate filter scope, and the publisher must provide the expected message structure.

## SNS-to-SQS Delivery Is Failing

### Scenario

An SNS topic publishes messages successfully, but its SQS subscription does not receive them.

### Possible causes

- The SQS queue policy does not allow SNS to send messages.
- The policy references the wrong topic ARN.
- The queue belongs to another account.
- KMS permissions are insufficient.
- The subscription endpoint references the wrong queue ARN.
- The queue or topic configuration is incorrect.

### Inspect the queue policy

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names Policy
```

### Example queue policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificSNSTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

### Troubleshooting checklist

1. Confirm the SNS subscription endpoint matches the SQS queue ARN.
2. Confirm the queue policy allows `sqs:SendMessage`.
3. Verify the `aws:SourceArn` condition.
4. Verify the source account.
5. Inspect the queue's encryption configuration.
6. Verify the KMS key policy and required permissions.
7. Inspect SNS delivery failure metrics and subscription DLQ.

### Important distinction

SNS needs permission to send messages to SQS. It does not need `sqs:ReceiveMessage` or `sqs:DeleteMessage` to perform delivery.

Those permissions belong to the consumer.

## SNS Messages Are Delivered but Not Processed by SQS Workers

### Scenario

SNS reports successful delivery, but messages accumulate in the SQS queue.

### Possible causes

- Worker deployment is unavailable.
- Worker IAM permissions are insufficient.
- Database connectivity is failing.
- Message deserialization fails.
- Visibility timeout is too short.
- Consumer concurrency is insufficient.
- External APIs are slow or unavailable.
- Messages repeatedly fail and return to the queue.

### Troubleshooting

Inspect queue attributes and metrics.

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names All
```

Review these metrics:

| Metric | Interpretation |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be received |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message |
| `NumberOfMessagesReceived` | Messages received by consumers |
| `NumberOfMessagesDeleted` | Messages successfully deleted |

### Diagnostic scenarios

**Visible messages increase continuously**

Consumers may be unavailable or processing more slowly than messages arrive.

**Not-visible messages remain high**

Consumers may be processing slowly, stuck, or receiving messages without deleting them.

**Messages repeatedly reappear**

The worker may fail before deletion, or the visibility timeout may expire while processing is still in progress.

**Messages reach the DLQ**

The configured receive threshold has been reached.

### Production recommendations

- Compare message arrival rate with consumer processing rate.
- Check worker logs and exception traces.
- Set visibility timeout based on actual processing duration.
- Use bounded worker concurrency.
- Configure consumer DLQs.
- Monitor oldest-message age.
- Verify that messages are deleted only after successful processing.

## SNS HTTP/S Endpoint Receives Notifications but Rejects Them

### Scenario

An SNS HTTP/S subscription exists, but delivery failures increase.

The webhook endpoint returns HTTP 403.

### Possible causes

- SNS signature validation fails.
- The endpoint expects a different notification format.
- The topic ARN is not allowlisted.
- Reverse-proxy authentication blocks SNS.
- The certificate URL validation logic is incorrect.
- The application rejects the message type.

### Troubleshooting

Inspect:

- Application request logs.
- Nginx access and error logs.
- SNS delivery failure metrics.
- Signature validation errors.
- HTTP response codes.
- Topic ARN and message type.

### Example Nginx diagnostic commands

```bash
sudo tail -f /var/log/nginx/access.log
```

```bash
sudo tail -f /var/log/nginx/error.log
```

### Common HTTP response causes

| HTTP response | Possible cause |
|---|---|
| 400 | Invalid JSON or unsupported notification structure |
| 403 | Signature validation or authorization failure |
| 404 | Incorrect webhook route |
| 429 | Application rate limiting |
| 500 | Internal application failure |
| 502 | Reverse proxy cannot reach application |
| 503 | Application unavailable |
| 504 | Upstream timeout |

The actual SNS retry behavior depends on the endpoint protocol and configured delivery policy.

### Production recommendations

- Validate SNS signatures using a trusted implementation.
- Restrict certificate URL retrieval to trusted SNS endpoints.
- Allow legitimate SNS requests through the ingress layer.
- Keep webhook response times short.
- Persist accepted events before acknowledging them.
- Avoid processing expensive business operations synchronously.

## SNS Notifications Are Delivered More Than Once

### Scenario

The same order event is processed twice, creating duplicate records.

### Possible causes

- SNS Standard provides at-least-once delivery.
- The publisher retries after an uncertain response.
- An outbox publisher republishes an event after a crash.
- An SQS consumer fails before deleting the message.
- The visibility timeout expires during processing.
- A downstream operation succeeds but the consumer crashes before recording completion.

### Recommended solution

Use a stable application-level event ID and durable idempotency.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Process the event and record its ID in the same database transaction.

### Troubleshooting checklist

- Compare event IDs across duplicate records.
- Inspect publisher retry logs.
- Check outbox publication state.
- Inspect SQS receive counts.
- Review visibility timeout settings.
- Check consumer crashes and deployment restarts.
- Verify external API idempotency behavior.

### Important distinction

SNS FIFO deduplication is bounded and does not replace consumer-side idempotency.

A consumer must remain safe when the same business event is delivered again.

## SNS FIFO Messages Are Not Processed in the Expected Order

### Scenario

A consumer expects order events to arrive in sequence, but events appear out of order.

### Possible causes

- The application uses an SNS Standard topic.
- Different events use different message group IDs.
- Multiple message groups are being processed concurrently.
- The publisher sends events in the wrong order.
- Consumer processing is asynchronous.
- The downstream system completes operations in a different order.
- The architecture assumes global ordering across message groups.

### Troubleshooting

Verify that:

1. The SNS topic is FIFO.
2. The subscription uses a compatible FIFO endpoint, such as an SQS FIFO queue.
3. Each event has the intended `MessageGroupId`.
4. The producer publishes events in the required order.
5. The consumer preserves processing order within a group.
6. Failed messages are handled without violating business sequence requirements.

### Example publishing request

```python
sns_client.publish(
    TopicArn=fifo_topic_arn,
    Message=json.dumps({
        "event_id": "evt-1003",
        "event_type": "order.shipped",
        "order_id": "ord-2001",
    }),
    MessageGroupId="ord-2001",
    MessageDeduplicationId="evt-1003",
)
```

### Common mistake

Using a unique message group ID for every event.

This removes the intended per-order ordering relationship because each event belongs to a different ordering group.

### Production recommendation

Use a stable business identifier as the group ID, such as `order_id` or `account_id`, and validate event sequence numbers in the consumer when business correctness depends on event order.

## SNS FIFO Messages Are Being Deduplicated Unexpectedly

### Scenario

A publisher sends two messages, but the subscriber receives only one.

### Possible causes

- Both messages use the same `MessageDeduplicationId`.
- Content-based deduplication is enabled and both message bodies are identical.
- The publisher retries with the same deduplication ID within the deduplication interval.

### Troubleshooting

Inspect the topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn "$FIFO_TOPIC_ARN"
```

Review:

- `FifoTopic`
- `ContentBasedDeduplication`

Check the publisher's `MessageDeduplicationId` values.

### Important behavior

SNS FIFO deduplication uses a five-minute deduplication interval.

Content-based deduplication calculates a hash from the message body, not message attributes. An explicit deduplication ID takes precedence when supplied.

### Production recommendations

- Use stable event IDs for retries of the same logical event.
- Use distinct IDs for distinct business events.
- Do not assume that changing only message attributes creates a different content-based deduplication hash.
- Keep consumer idempotency even when FIFO deduplication is enabled.

## SNS Publishing Fails Because of KMS Permissions

### Scenario

SNS publishing worked before encryption was enabled. After configuring a customer-managed KMS key, the application receives a KMS authorization error.

### Possible causes

- The KMS key policy does not authorize required SNS operations.
- The key is disabled.
- The key is scheduled for deletion.
- The key belongs to another account without appropriate permissions.
- The application or service integration lacks the required KMS permissions.
- The topic references the wrong KMS key ARN.

### Troubleshooting

Inspect the topic's encryption configuration:

```bash
aws sns get-topic-attributes \
  --topic-arn "$TOPIC_ARN"
```

Inspect the key:

```bash
aws kms describe-key \
  --key-id "$KMS_KEY_ARN"
```

Inspect the key policy:

```bash
aws kms get-key-policy \
  --key-id "$KMS_KEY_ARN" \
  --policy-name default
```

Review CloudTrail for KMS authorization failures.

### Common KMS permissions

Depending on the integration, SNS encryption workflows can require:

- `kms:GenerateDataKey`
- `kms:Decrypt`

The precise requirements depend on the principal, key policy, and service integration.

### Production recommendations

- Verify key state and Region.
- Review both key policy and applicable IAM permissions.
- Validate cross-account key authorization.
- Monitor KMS access failures.
- Avoid disabling keys used by production topics.
- Test publishing and delivery after encryption changes.

### Interview question

**Q: Why can SNS publishing fail immediately after enabling SSE-KMS?**

The topic now depends on KMS authorization. If the relevant key policy or IAM permissions do not allow the required encryption operations, SNS cannot complete the publishing workflow.

## SNS Messages Are Larger Than the Supported Limit

### Scenario

A backend publishes a large JSON document to SNS and receives a message-size validation error.

### Cause

SNS supports messages up to 256 KiB.

Large payloads may exceed this limit because of:

- Large nested JSON documents.
- Base64-encoded binary content.
- Embedded files.
- Large arrays.
- Excessive metadata.

### Recommended solution: S3 pointer pattern

Store the large payload in S3 and publish a small reference event.

```mermaid
flowchart TD
    P[Backend Publisher] --> S3[S3 Object]
    P --> SNS[SNS Topic]
    SNS --> SQS[SQS Queue]
    SQS --> W[Consumer Worker]
    W --> S3
    W --> DB[(Business Processing)]
```

### Example event

```json
{
  "event_id": "evt-2001",
  "event_type": "document.uploaded",
  "bucket": "production-documents",
  "object_key": "orders/ord-2001/document.json",
  "content_type": "application/json"
}
```

### Production considerations

- Restrict S3 object access through IAM.
- Avoid embedding long-lived credentials or public object URLs.
- Define object retention and cleanup policies.
- Ensure consumers can retrieve the object during replay.
- Consider object versioning when event reproducibility is important.
- Make object creation and event publication reliable through an appropriate outbox or workflow design.

## SNS Delivery Failures Are Increasing

### Scenario

The application publishes events normally, but the SNS dashboard shows an increase in notification failures.

### Possible causes

- Subscriber endpoint is unavailable.
- HTTP/S endpoint returns errors.
- SQS queue policy blocks SNS.
- KMS permissions prevent delivery.
- Endpoint throttling.
- Network or DNS issues.
- Subscriber configuration is incorrect.

### Troubleshooting metrics

| Metric | What it helps identify |
|---|---|
| `NumberOfMessagesPublished` | Publishing activity |
| `NumberOfNotificationsDelivered` | Successful delivery |
| `NumberOfNotificationsFailed` | Failed delivery |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to subscription DLQ |
| `NumberOfNotificationsDeliveredToDlq` | Successful delivery to subscription DLQ |

### Investigation procedure

1. Identify the affected topic and subscription.
2. Determine which endpoint protocol is failing.
3. Inspect the subscription attributes and delivery policy.
4. Check the endpoint's logs and health.
5. Review SQS queue policies or HTTP response codes.
6. Inspect KMS permissions where applicable.
7. Check the subscription DLQ.
8. Verify recovery after fixing the underlying issue.

### Production recommendations

- Alert on sustained delivery failures rather than isolated transient errors.
- Configure subscription DLQs for supported endpoint integrations where appropriate.
- Monitor endpoint availability independently.
- Test failure recovery periodically.
- Avoid assuming SNS retries every endpoint protocol identically.

## SNS Subscription DLQ Is Not Receiving Failed Notifications

### Scenario

SNS delivery failures increase, but the configured subscription DLQ remains empty.

### Possible causes

- The subscription DLQ is not configured.
- The DLQ is not a supported endpoint type.
- The DLQ resource policy does not allow SNS.
- The configured queue ARN is incorrect.
- The failure has not exhausted the delivery retry policy.
- The subscription DLQ configuration is incorrect.

### Troubleshooting

Inspect the subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

Review the `RedrivePolicy` attribute.

Check the DLQ queue policy:

```bash
aws sqs get-queue-attributes \
  --queue-url "$DLQ_URL" \
  --attribute-names Policy
```

### Important distinction

An SNS subscription DLQ captures notification delivery failures after SNS exhausts the configured delivery attempts for a supported subscription protocol.

It does not capture:

- Messages excluded by subscription filters.
- Business processing failures after successful delivery.
- SQS consumer failures after a message reaches the primary queue.

### Production recommendation

Monitor the subscription DLQ and investigate failed deliveries. Do not treat the DLQ as a substitute for endpoint health monitoring.

## Unexpected Cross-Account Publishing Failures

### Scenario

An application in Account B previously published to an SNS topic in Account A, but publishing now fails with an authorization error.

### Possible causes

- The topic policy no longer allows the external role or account.
- The external IAM policy was changed.
- The role ARN changed.
- An SCP or permissions boundary was updated.
- The topic was recreated with a different ARN.
- KMS cross-account permissions are incomplete.

### Troubleshooting

Inspect the topic policy:

```bash
aws sns get-topic-attributes \
  --topic-arn "$TOPIC_ARN"
```

Verify the publishing identity:

```bash
aws sts get-caller-identity
```

Review:

- External account identity policy.
- Topic resource policy.
- Explicit denies.
- KMS key policy.
- Role trust relationships.
- CloudTrail authorization events.

### Production recommendations

- Use dedicated cross-account publisher roles.
- Avoid broad account-wide access when specific role access is sufficient.
- Review policy changes through CI/CD.
- Include cross-account publishing in integration tests.
- Monitor policy changes and unexpected access failures.

## SNS Topic or Subscription Configuration Has Drifted

### Scenario

A topic works in development but fails in production. The topic policies, filter policies, and subscription configuration differ between environments.

### Possible causes

- Manual console changes.
- Incomplete Terraform deployment.
- Environment-specific topic ARNs.
- Missing subscriptions.
- Different KMS keys or permissions.
- Configuration drift.

### Troubleshooting

Inspect topic attributes:

```bash
aws sns get-topic-attributes \
  --topic-arn "$TOPIC_ARN"
```

List subscriptions:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "$TOPIC_ARN"
```

Inspect individual subscription attributes:

```bash
aws sns get-subscription-attributes \
  --subscription-arn "$SUBSCRIPTION_ARN"
```

Compare the actual configuration with the version-controlled infrastructure definition.

### Production recommendations

- Manage topics and subscriptions through Terraform or CloudFormation.
- Avoid manual production changes.
- Use environment-specific variables for account IDs and ARNs.
- Review infrastructure plans before deployment.
- Detect drift regularly.
- Test the deployed configuration rather than relying only on static configuration review.

## SNS Troubleshooting with AWS CLI

### Useful commands

| Task | AWS CLI command |
|---|---|
| Identify active AWS identity | `aws sts get-caller-identity` |
| List topics | `aws sns list-topics` |
| Inspect topic | `aws sns get-topic-attributes --topic-arn "$TOPIC_ARN"` |
| List topic subscriptions | `aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN"` |
| Inspect subscription | `aws sns get-subscription-attributes --subscription-arn "$SUBSCRIPTION_ARN"` |
| Publish test message | `aws sns publish --topic-arn "$TOPIC_ARN" --message "test"` |
| Inspect SQS queue | `aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names All` |
| Inspect SQS policy | `aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names Policy` |
| Inspect KMS key | `aws kms describe-key --key-id "$KMS_KEY_ARN"` |
| Inspect KMS key policy | `aws kms get-key-policy --key-id "$KMS_KEY_ARN" --policy-name default` |

### Publishing a structured test event

```bash
aws sns publish \
  --topic-arn "$TOPIC_ARN" \
  --message '{
    "event_id": "evt-debug-1001",
    "event_type": "order.created",
    "order_id": "ord-debug-1001"
  }'
```

For subscriptions that use message-attribute filtering, publish the required attributes as well. A test message without the expected attributes may be filtered out.

### CLI troubleshooting recommendations

- Specify the correct Region explicitly when diagnosing environment differences.
- Verify the active AWS identity.
- Avoid publishing sensitive production data in test messages.
- Use a controlled test event with a unique event ID.
- Record the test timestamp and topic ARN.
- Inspect delivery and consumer metrics after publishing.

## Production Incident: Messages Are Published but Business Events Are Missing

### Scenario

Customers report that some orders are not triggering payment processing. SNS publishing logs show successful responses.

The engineering team needs to identify whether events were lost, filtered, delivered but not consumed, or processed incorrectly.

### Recommended investigation

```mermaid
flowchart TD
    A[Missing Business Event] --> B[Find event_id]
    B --> C[Check Outbox Record]
    C -->|Missing| D[Investigate Database Transaction]
    C -->|Present| E[Check Publication Status]
    E -->|Not Published| F[Inspect Publisher Retry]
    E -->|Published| G[Check SNS Subscription]
    G --> H[Check Filter Policy]
    H --> I[Check Delivery Metrics]
    I --> J[Check SQS Queue]
    J --> K[Check Consumer Logs]
    K --> L[Check Idempotency and Business State]
```

### Evidence to collect

| Evidence | Why it matters |
|---|---|
| Event ID | Correlates the same logical event |
| Outbox record | Confirms event persistence |
| Publication timestamp | Establishes publishing timeline |
| SNS topic ARN | Identifies the destination |
| Subscription ARN | Identifies the delivery path |
| Filter policy | Explains possible filtering |
| SNS delivery metrics | Shows aggregate delivery behavior |
| SQS message attributes and body | Helps identify received events |
| Consumer logs | Shows application processing |
| Database state | Confirms business outcome |

### Recovery strategy

- Republish missing events from the durable outbox or event archive.
- Preserve original event IDs.
- Use idempotent consumers to prevent duplicate side effects.
- Avoid manually reconstructing business events without validating source data.
- Record replay operations for auditability.
- Confirm business state after recovery.

### Senior-level consideration

SNS CloudWatch metrics are aggregate operational signals. They generally cannot prove that one specific application event reached and completed processing in every subscriber.

Per-event traceability requires application-level event IDs, durable publication records, consumer processing records, and structured logs.

## Troubleshooting Checklist

### Publisher

- [ ] Confirm the correct AWS account and Region.
- [ ] Verify the active IAM identity.
- [ ] Check `sns:Publish` permissions.
- [ ] Validate the topic ARN.
- [ ] Inspect KMS authorization errors.
- [ ] Check SDK exceptions and retry behavior.
- [ ] Confirm the event is persisted in the outbox.

### Topic and subscription

- [ ] Confirm the topic exists.
- [ ] Verify the topic type.
- [ ] Confirm subscriptions exist.
- [ ] Check subscription confirmation status.
- [ ] Inspect filter policies and filter scope.
- [ ] Verify topic resource policies.
- [ ] Check subscription endpoint configuration.

### Delivery

- [ ] Inspect notification delivery metrics.
- [ ] Check endpoint availability.
- [ ] Review HTTP response codes where applicable.
- [ ] Verify SQS queue policies.
- [ ] Inspect subscription retry configuration.
- [ ] Check the SNS subscription DLQ.
- [ ] Validate KMS permissions.

### Consumer

- [ ] Inspect queue depth and oldest-message age.
- [ ] Review worker logs.
- [ ] Verify visibility timeout.
- [ ] Check receive counts.
- [ ] Inspect the SQS consumer DLQ.
- [ ] Verify idempotency.
- [ ] Confirm business state in the database.

### Operations and security

- [ ] Review CloudTrail events.
- [ ] Check IAM and resource policy changes.
- [ ] Inspect KMS key state and policies.
- [ ] Verify CloudWatch alarms.
- [ ] Correlate logs using event IDs.
- [ ] Document replay and recovery actions.

## Senior-Level Troubleshooting Interview Questions

### Q: SNS returns a successful publish response, but the consumer does not receive the event. How would you investigate?

Start by confirming the topic ARN and subscription configuration. Check confirmation status, filter policies, delivery metrics, and endpoint permissions. If the subscriber is SQS, inspect its queue policy and backlog. If delivery succeeded, investigate the consumer rather than the publisher.

### Q: How would you distinguish an SNS delivery failure from an SQS consumer failure?

SNS delivery failures occur before a notification is accepted by the subscriber endpoint. SQS consumer failures occur after the message has reached the queue. Inspect SNS delivery metrics and subscription DLQs separately from SQS receive counts, processing logs, and consumer DLQs.

### Q: Why can a message disappear from an SQS queue without successful business processing?

A consumer may receive the message and delete it prematurely, or the application may acknowledge success before committing its business transaction. Ensure that deletion happens only after durable processing or after safely transferring the event into another durable processing mechanism.

### Q: What would you investigate if SNS delivery failures started immediately after a security deployment?

Review topic resource policies, SQS queue policies, KMS key policies, IAM role changes, endpoint authentication, and network restrictions. Compare the deployed policies with the previous working configuration.

### Q: How would you recover events after a consumer outage?

Restore the consumer, inspect the primary queue and DLQ, and process retained messages using idempotent handlers. If messages have expired or been deleted, recover from a durable outbox or event archive and replay them using their original event IDs.

### Q: How do you investigate intermittent duplicate processing?

Compare event IDs, publisher retry records, outbox publication timestamps, SQS receive counts, visibility timeout settings, and consumer crash logs. Check whether external operations support idempotency keys.

### Q: Why might a filter policy appear correct but still exclude events?

The publisher may be using different attribute names or values, message attributes may be missing, the subscription may use the wrong filter scope, or the updated filter policy may not have fully propagated.

### Q: How would you troubleshoot an SNS FIFO ordering issue?

Verify the FIFO topic and compatible FIFO subscription endpoint, inspect `MessageGroupId`, confirm producer publication order, and examine consumer concurrency. Check whether the application incorrectly assumes global ordering across different message groups.

### Q: What is the difference between SNS subscription DLQ and SQS consumer DLQ?

The SNS subscription DLQ captures notification delivery failures from SNS to a supported endpoint. The SQS consumer DLQ captures messages that repeatedly fail during consumer processing after reaching the queue.

### Q: How would you make SNS-based incident recovery safe?

Use durable event records, stable event IDs, idempotent consumers, controlled replay procedures, and audit logs. Validate business state after replay rather than assuming that successful message delivery means recovery is complete.

## Key Takeaways

- Troubleshoot SNS by isolating publisher, topic, subscription, filtering, delivery, queue, and consumer failure boundaries.
- A successful `Publish` response does not prove subscriber delivery or business processing.
- Distinguish SNS subscription delivery failures from SQS consumer failures; each requires its own retry and DLQ strategy.
- Use stable event IDs, durable outbox records, idempotent consumers, and structured logs to make incident investigation and replay reliable.
- Combine CloudWatch metrics, CloudTrail, AWS CLI inspection, and application-level observability instead of relying on a single metric.