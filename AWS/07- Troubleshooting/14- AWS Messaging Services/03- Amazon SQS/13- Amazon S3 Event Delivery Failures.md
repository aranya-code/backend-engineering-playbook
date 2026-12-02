# 13- Amazon S3 Event Delivery Failures

## Overview

Amazon S3 event notifications allow applications to react to object-level operations such as object creation, deletion, restoration, and replication events.

S3 can deliver event notifications to supported destinations, including:

- Amazon SQS
- Amazon SNS
- AWS Lambda
- Amazon EventBridge

These notifications are commonly used to build asynchronous workflows such as document ingestion, image processing, data pipelines, and file synchronization.

Event delivery failures can interrupt downstream processing even when the original S3 operation succeeds. For example, an application may successfully upload a document to S3 while the notification intended to trigger its processing never reaches the consumer.

Troubleshooting requires examining the entire event delivery path:

1. Did the S3 event match the configured notification rules?
2. Was the notification destination configured correctly?
3. Did the destination resource policy authorize S3?
4. Were encryption and KMS permissions configured correctly?
5. Did the destination accept the event?
6. Did the downstream consumer successfully process it?

An important distinction is that S3 event notifications are designed for at-least-once delivery. Applications must tolerate duplicate and potentially out-of-order notifications.

## S3 Event Notification Architecture

An S3 event notification connects an object operation to a configured destination.

```mermaid
flowchart TD
    A[Application Uploads Object] --> B[Amazon S3 Bucket]
    B --> C{Event Notification Configuration}
    C -->|SQS| D[Amazon SQS Queue]
    C -->|SNS| E[Amazon SNS Topic]
    C -->|Lambda| F[AWS Lambda Function]
    C -->|EventBridge| G[Amazon EventBridge]
    D --> H[SQS Consumer]
    E --> I[SNS Subscribers]
    F --> J[Lambda Processing]
    G --> K[EventBridge Rules]
    K --> L[Downstream Targets]
```

The destination determines the authorization model and delivery behavior.

| Destination | Delivery mechanism | Important authorization requirement |
|---|---|---|
| SQS | S3 publishes notification messages to the queue | Queue resource policy must allow S3 |
| SNS | S3 publishes notifications to the topic | Topic resource policy must allow S3 |
| Lambda | S3 invokes the function | Lambda resource-based policy must allow S3 invocation |
| EventBridge | S3 sends events to EventBridge | Enable EventBridge delivery for the bucket and configure rules and target permissions |

S3 event notifications are asynchronous. A successful object upload does not mean that downstream event processing has completed.

## Understanding S3 Event Delivery Behavior

### At-Least-Once Delivery

S3 event notifications are delivered at least once, and duplicate notifications can occur.

A consumer may receive the same logical event more than once because of retries or distributed delivery behavior.

For example:

```text
Object uploaded to S3
        |
        v
S3 generates event
        |
        v
Notification delivered
        |
        v
Consumer processes event
        |
        v
Duplicate notification delivered
        |
        v
Consumer receives same logical event again
```

Consumers should use idempotent processing to prevent duplicate business operations.

### Event Ordering

S3 event notifications are not guaranteed to arrive in the same order as the corresponding object operations.

For example:

```text
Object version A created
Object version B created

Possible notification delivery:

Version B event
Version A event
```

Do not assume that notification arrival order represents the latest object state.

For versioned buckets, use the object version ID when the workflow requires processing a specific object version.

For workflows that must determine the latest state, validate the object version or use an application-controlled sequencing mechanism.

### Delivery Is Not the Same as Processing

A successful notification delivery only indicates that the destination accepted the event. It does not guarantee that a consumer completed its business operation.

For example:

```text
S3 --> SQS --> Python Worker --> PostgreSQL
```

If S3 successfully publishes to SQS but the Python worker fails to write to PostgreSQL, the S3 notification delivery itself may have succeeded.

Troubleshoot destination delivery separately from downstream consumer processing.

## Common Causes of S3 Event Delivery Failures

### Incorrect Event Notification Configuration

S3 notifications are configured with event types, destination resources, and optional object key filters.

A notification may not be generated for an operation that does not match the configured event types or filters.

Common mistakes include:

- Configuring `s3:ObjectCreated:Put` while expecting multipart upload completion events.
- Using an incorrect object key prefix.
- Configuring a suffix that does not match the uploaded object.
- Expecting deletion events without configuring the relevant deletion event types.
- Configuring notifications on the wrong bucket.
- Assuming that a notification applies to all object operations.

Inspect the bucket notification configuration:

```bash
aws s3api get-bucket-notification-configuration \
    --bucket my-document-bucket
```

A typical notification configuration for SQS:

```json
{
  "QueueConfigurations": [
    {
      "Id": "document-created-notification",
      "QueueArn": "arn:aws:sqs:us-east-1:123456789012:document-events",
      "Events": [
        "s3:ObjectCreated:*"
      ],
      "Filter": {
        "Key": {
          "FilterRules": [
            {
              "Name": "prefix",
              "Value": "uploads/"
            },
            {
              "Name": "suffix",
              "Value": ".pdf"
            }
          ]
        }
      }
    }
  ]
}
```

This configuration matches object creation events for keys under `uploads/` that end in `.pdf`.

S3 object key filters are case-sensitive. A filter for `.pdf` does not match `.PDF`.

### Unsupported or Incorrect Destination Configuration

S3 notification destinations have service-specific requirements.

Examples:

- An SQS destination must be a supported queue in the same Region as the S3 bucket.
- An SNS destination must be a supported topic in the same Region as the bucket.
- A Lambda destination must be configured with a compatible function and invocation permission.
- EventBridge must be enabled for the bucket before its events can be consumed through EventBridge rules.

Verify the destination ARN and Region.

```bash
aws s3api get-bucket-location \
    --bucket my-document-bucket
```

Inspect the configured notification destinations:

```bash
aws s3api get-bucket-notification-configuration \
    --bucket my-document-bucket
```

A destination ARN pointing to the wrong queue, topic, or function can prevent the expected workflow from executing.

### SQS Queue Policy Does Not Allow S3

When S3 publishes notifications to SQS, the queue resource policy must authorize the S3 service principal.

The required permission is generally `sqs:SendMessage`.

A typical queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3BucketNotifications",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-1:123456789012:document-events",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:s3:::my-document-bucket"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Important considerations:

- `Principal` identifies the S3 service.
- `Action` allows S3 to send messages.
- `Resource` identifies the destination queue.
- `aws:SourceArn` restricts access to the expected bucket.
- `aws:SourceAccount` helps prevent cross-account confused-deputy scenarios.

Inspect the queue policy:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy
```

If the policy does not authorize the expected bucket, S3 cannot publish notifications to that queue.

Avoid granting `sqs:SendMessage` to all principals.

### SNS Topic Policy Does Not Allow S3

For SNS destinations, the topic resource policy must allow S3 to publish.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3BucketNotifications",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "SNS:Publish",
      "Resource": "arn:aws:sns:us-east-1:123456789012:document-events",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:s3:::my-document-bucket"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Inspect the topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN"
```

Verify the `Policy` attribute and ensure that it authorizes the intended S3 bucket.

### Lambda Invocation Permission Is Missing

When S3 invokes Lambda directly, the function needs a resource-based policy that allows S3 to invoke it.

The Lambda execution role and Lambda resource-based policy serve different purposes.

| Permission | Purpose |
|---|---|
| Lambda resource-based policy | Allows S3 to invoke the function |
| Lambda execution role | Allows function code to access AWS resources |

Add invocation permission:

```bash
aws lambda add-permission \
    --function-name document-processor \
    --statement-id allow-s3-bucket-invocation \
    --action lambda:InvokeFunction \
    --principal s3.amazonaws.com \
    --source-arn arn:aws:s3:::my-document-bucket \
    --source-account 123456789012
```

Inspect the function policy:

```bash
aws lambda get-policy \
    --function-name document-processor
```

Check:
- Service principal is `s3.amazonaws.com`.
- Source ARN matches the bucket.
- Source account matches the expected account.
- Permission applies to the intended function or alias.
- The bucket and function are in compatible Regions.

Do not confuse Lambda execution-role permissions with S3 invocation permissions.

### KMS Encryption Permission Errors

S3 event delivery can involve encrypted destinations.

For example, an SQS queue may use a customer-managed AWS KMS key.

In this case, the queue policy alone may not be sufficient. The KMS key policy must also authorize the required service integration.

For an encrypted SQS destination, verify:

- The queue uses the intended KMS key.
- The key is enabled and available.
- The key policy permits the required S3 service integration.
- The queue and key configuration are compatible.
- There are no explicit denies or restrictive conditions blocking the operation.

Do not assume that the S3 bucket's encryption key is automatically used to encrypt SQS notification messages. Destination encryption is configured independently.

KMS authorization errors should be investigated separately from SQS resource-policy failures.

### Destination Resource Does Not Exist or Is Misconfigured

S3 notification delivery can fail when the destination is missing or incorrectly configured.

Examples:

- Queue was deleted.
- SNS topic was replaced.
- Lambda function was renamed or removed.
- Destination ARN points to the wrong account.
- Resource policy references an obsolete resource.
- Infrastructure deployment changed the destination without updating the bucket configuration.

Inspect the destination directly:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names QueueArn
```

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN"
```

```bash
aws lambda get-function \
    --function-name document-processor
```

Verify that the configured notification destination and actual deployed resource refer to the same resource.

## S3 Notification Configuration Conflicts

S3 supports multiple notification configurations for a bucket, but overlapping filters can create configuration conflicts.

For example, two notifications targeting the same event type may have overlapping object key filters.

Consider:

```text
Notification A:
Prefix = uploads/
Suffix = .pdf

Notification B:
Prefix = uploads/reports/
Suffix = .pdf
```

The second filter overlaps with the first because `uploads/reports/` is inside `uploads/`.

Overlapping configurations can be rejected when S3 detects conflicting notification rules for the same event types.

Use non-overlapping prefixes and suffixes where possible.

### Avoid Recursive Notification Loops

A common production mistake is configuring a bucket to trigger a Lambda function that writes processed files back into the same bucket.

For example:

```text
S3 uploads/
    |
    v
Lambda processor
    |
    v
S3 processed/
    |
    v
Lambda processor triggered again
```

If the notification filter matches both `uploads/` and `processed/`, the function can repeatedly invoke itself.

Prevent recursive processing by:

- Using separate input and output buckets.
- Configuring precise object key prefixes.
- Excluding output paths from the notification filter.
- Validating object keys inside the consumer.

Example:

```python
def should_process_object(object_key: str) -> bool:
    return (
        object_key.startswith("uploads/")
        and object_key.lower().endswith(".pdf")
    )
```

Application-level filtering is useful as an additional safeguard, but it does not replace correct S3 notification configuration.

## Troubleshooting S3-to-SQS Delivery

S3-to-SQS is a common architecture for asynchronous document processing.

```mermaid
sequenceDiagram
    participant App as Upload Service
    participant S3 as Amazon S3
    participant SQS as Amazon SQS
    participant Worker as Python Worker
    participant DB as PostgreSQL

    App->>S3: PutObject
    S3->>S3: Evaluate notification rules
    S3->>SQS: Send event notification
    SQS-->>Worker: ReceiveMessage
    Worker->>S3: GetObject
    Worker->>DB: Store processing result
    Worker->>SQS: DeleteMessage
```

### Verify Notification Configuration

```bash
aws s3api get-bucket-notification-configuration \
    --bucket my-document-bucket
```

Confirm that:
- The queue ARN is correct.
- The event type matches the operation.
- The object prefix and suffix match.
- The destination Region is correct.

### Verify Queue Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy
```

Confirm that the queue policy allows:

```text
Principal: s3.amazonaws.com
Action:    sqs:SendMessage
```

Also verify the source bucket ARN and source account conditions.

### Verify Destination Encryption

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names KmsMasterKeyId SqsManagedSseEnabled
```

If a customer-managed KMS key is used, inspect its policy and key state.

### Verify Messages at the Destination

Use queue attributes to inspect message counts:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
        ApproximateNumberOfMessagesDelayed
```

If messages are arriving, the S3-to-SQS delivery path is probably functioning. Investigate consumer behavior separately.

Do not use `ReceiveMessage` casually as a diagnostic command in production. It changes message visibility and can interfere with active consumers.

## Troubleshooting S3-to-Lambda Delivery

S3 can invoke Lambda directly when a matching event occurs.

Common failure areas include:
- Missing Lambda invocation permission.
- Incorrect bucket notification configuration.
- Incorrect object key filters.
- Region mismatch.
- Lambda concurrency exhaustion.
- Function throttling.
- Function execution failures.

Inspect the Lambda resource-based policy:

```bash
aws lambda get-policy \
    --function-name document-processor
```

Inspect Lambda metrics in CloudWatch:

| Metric | Diagnostic purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed invocations |
| `Throttles` | Number of throttled invocation attempts |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Concurrent function execution count |

S3 direct invocation and Lambda asynchronous invocation have different delivery and retry semantics. Do not assume that all Lambda event sources use the same retry mechanism.

S3 direct invocation does not provide the same configurable event source mapping controls as SQS-triggered Lambda processing.

For workflows requiring explicit queue buffering, independent consumer scaling, or SQS redrive behavior, consider using S3-to-SQS instead.

## Troubleshooting S3-to-EventBridge Delivery

S3 can send object-level events to EventBridge.

Unlike direct SQS, SNS, or Lambda notifications, EventBridge integration must first be enabled for the bucket.

Enable EventBridge notifications:

```bash
aws s3api put-bucket-notification-configuration \
    --bucket my-document-bucket \
    --notification-configuration '{
        "EventBridgeConfiguration": {}
    }'
```

This command replaces the bucket's notification configuration with the supplied configuration. Preserve existing SQS, SNS, and Lambda notification settings when updating the bucket.

Verify the configuration:

```bash
aws s3api get-bucket-notification-configuration \
    --bucket my-document-bucket
```

After enabling EventBridge, create rules that match the required S3 events.

Example event pattern:

```json
{
  "source": [
    "aws.s3"
  ],
  "detail-type": [
    "Object Created"
  ],
  "detail": {
    "bucket": {
      "name": [
        "my-document-bucket"
      ]
    },
    "object": {
      "key": [
        {
          "prefix": "uploads/"
        }
      ]
    }
  }
}
```

Inspect:
- Whether EventBridge is enabled on the bucket.
- Whether the rule is enabled.
- Whether the event pattern matches the actual event.
- Whether the target resource exists.
- Whether EventBridge has permission to invoke or publish to the target.
- Whether target delivery failures are being recorded.

For EventBridge targets, configure a dead-letter queue and retry policy where supported and appropriate.

## Understanding S3 Object Key Encoding

S3 event notifications encode object keys using URL-encoding conventions.

For example, spaces can appear as `+` in the event object key.

A consumer that uses the raw event key directly with `GetObject` may fail to retrieve the object.

Decode the key before accessing S3.

Python example:

```python
from urllib.parse import unquote_plus

def extract_object_details(event_record: dict) -> tuple[str, str]:
    bucket_name = event_record["s3"]["bucket"]["name"]
    object_key = unquote_plus(
        event_record["s3"]["object"]["key"]
    )

    return bucket_name, object_key
```

Use `unquote_plus` for S3 event notification object keys because the event encoding represents spaces using `+`.

Do not apply URL decoding repeatedly. Decode the event key once at the integration boundary.

## Implementing an Idempotent S3 Event Consumer

S3 notifications may be duplicated or delivered out of order. Consumers should use an idempotency strategy.

For versioned buckets, the combination of bucket, object key, and version ID can identify a specific object version.

For unversioned buckets, use the event's available identifiers and application-level processing records. Do not assume an ETag is a globally unique event identifier.

Example PostgreSQL table:

```sql
CREATE TABLE processed_s3_events (
    bucket_name TEXT NOT NULL,
    object_key TEXT NOT NULL,
    version_id TEXT NOT NULL DEFAULT '',
    event_name TEXT NOT NULL,
    sequencer TEXT NOT NULL DEFAULT '',
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (
        bucket_name,
        object_key,
        version_id,
        event_name,
        sequencer
    )
);
```

The exact idempotency key should reflect the business operation. Different event types for the same object may represent distinct operations.

Python processing example:

```python
import json
import logging
from urllib.parse import unquote_plus

logger = logging.getLogger(__name__)


def process_s3_event_record(record: dict, connection, s3_client) -> None:
    bucket = record["s3"]["bucket"]["name"]
    key = unquote_plus(record["s3"]["object"]["key"])

    version_id = record["s3"]["object"].get("versionId", "")
    event_name = record["eventName"]
    sequencer = record["s3"]["object"].get("sequencer", "")

    with connection.transaction():
        inserted = connection.execute(
            """
            INSERT INTO processed_s3_events (
                bucket_name,
                object_key,
                version_id,
                event_name,
                sequencer
            )
            VALUES (%s, %s, %s, %s, %s)
            ON CONFLICT DO NOTHING
            RETURNING bucket_name
            """,
            (bucket, key, version_id, event_name, sequencer),
        ).fetchone()

        if inserted is None:
            logger.info(
                "Duplicate S3 event ignored",
                extra={
                    "bucket": bucket,
                    "object_key": key,
                    "event_name": event_name,
                },
            )
            return

        response = s3_client.get_object(
            Bucket=bucket,
            Key=key,
            **({"VersionId": version_id} if version_id else {}),
        )

        object_content = response["Body"].read()

        persist_document_metadata(
            connection,
            bucket,
            key,
            object_content,
        )
```

This example illustrates the processing boundary, but production implementations should consider transaction duration and large-object handling.

Do not hold a database transaction open while downloading or processing a large S3 object.

A safer production sequence is:

1. Validate and decode the event.
2. Download or stream the required object.
3. Begin a database transaction.
4. Insert the idempotency record.
5. Persist the business result.
6. Commit the transaction.
7. Acknowledge or delete the source queue message.

The idempotency record and business state change must be committed atomically.

If processing includes external side effects, use an outbox, durable workflow state, or downstream idempotency key. A database transaction cannot atomically commit an unrelated HTTP API operation.

## S3 Event Sequencer and Out-of-Order Events

S3 event notifications include a `sequencer` value for supported object event types.

The sequencer can help determine the relative order of events for the same object key.

Important limitations:

- Sequencer values are meaningful only for events concerning the same object key.
- They must not be compared across unrelated keys.
- They are hexadecimal values and can have different lengths.
- They do not provide a global ordering mechanism across a bucket.

For comparison, normalize the hexadecimal strings to equal length before comparing them.

```python
def is_newer_sequencer(candidate: str, current: str) -> bool:
    width = max(len(candidate), len(current))

    return int(candidate, 16) > int(current, 16)
```

Store the last processed sequencer per object key when the application must reject stale events.

For versioned buckets, retrieving the specific version referenced by the event is generally safer than assuming the current object represents the event being processed.

## Monitoring and Observability

S3 event notification failures can be difficult to diagnose because the object upload may succeed while downstream processing fails.

Build observability across the complete event pipeline.

### S3 Event Notification Metrics

S3 publishes metrics for supported event notification destinations.

Relevant notification metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfNotificationsFailed` | Tracks failed notification delivery attempts |
| `NumberOfNotificationsDelivered` | Tracks successfully delivered notifications |
| `NumberOfNotificationsFilteredOut` | Tracks notifications excluded by configured filters |
| `NumberOfNotificationsFilteredOut-InvalidConfig` | Tracks notifications filtered because of invalid configuration |
| `NumberOfNotificationsFilteredOut-NoMatchingConfiguration` | Tracks events without a matching notification configuration |
| `NumberOfNotificationsFilteredOut-EventTypeMismatch` | Tracks events that do not match configured event types |

Metric availability depends on the notification configuration and destination. Verify the available metrics and dimensions in CloudWatch for the target bucket.

Do not interpret filtered-out notifications as delivery failures. A notification that does not match the configured event type or object key filter is intentionally excluded.

### Destination Metrics

Monitor destination-specific metrics as well.

For SQS:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`

For Lambda:

- `Invocations`
- `Errors`
- `Throttles`
- `Duration`
- `ConcurrentExecutions`

For EventBridge:
- Failed invocations.
- Retry attempts.
- Dead-letter queue activity.
- Target delivery failures.

### Application-Level Metrics

Instrument the consumer with:
- S3 events received.
- Events successfully processed.
- Duplicate events ignored.
- Object retrieval failures.
- Processing duration.
- Database persistence failures.
- Retry count.
- Events rejected due to invalid payloads.

Use correlation fields such as:
- Bucket name.
- Object key.
- Object version ID.
- Event name.
- Sequencer.
- SQS message ID, when applicable.
- Application processing identifier.

Avoid logging sensitive object contents or exposing presigned URLs in logs.

## CloudTrail Investigation

CloudTrail can help investigate changes to S3 notification configuration and related AWS resources.

Relevant management operations include:

| Operation | Investigation purpose |
|---|---|
| `PutBucketNotificationConfiguration` | Detect notification configuration changes |
| `GetBucketNotificationConfiguration` | Inspect configuration access where recorded |
| `SetQueueAttributes` | Identify SQS policy or attribute changes |
| `AddPermission` | Identify Lambda invocation permission changes |
| `RemovePermission` | Identify removed Lambda permissions |
| `SetTopicAttributes` | Identify SNS topic policy changes |

For KMS-related authorization problems, inspect relevant KMS events such as `GenerateDataKey` and `Decrypt` where applicable.

CloudTrail is useful for identifying configuration changes and authorization failures. It is not a complete per-event delivery trace for every S3 notification.

Correlate:
- Configuration changes.
- S3 object operation timestamps.
- Destination metrics.
- Consumer logs.
- SQS or Lambda failures.
- KMS authorization events.

## Terraform Configuration Example

The following example creates an S3-to-SQS notification with a least-privilege queue policy.

```hcl
resource "aws_sqs_queue" "document_events" {
  name                      = "document-events"
  message_retention_seconds = 345600
  visibility_timeout_seconds = 120
}

data "aws_iam_policy_document" "document_events" {
  statement {
    sid    = "AllowS3BucketNotifications"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["s3.amazonaws.com"]
    }

    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.document_events.arn]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_s3_bucket.documents.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [data.aws_caller_identity.current.account_id]
    }
  }
}

resource "aws_sqs_queue_policy" "document_events" {
  queue_url = aws_sqs_queue.document_events.id
  policy    = data.aws_iam_policy_document.document_events.json
}

resource "aws_s3_bucket_notification" "documents" {
  bucket = aws_s3_bucket.documents.id

  queue {
    queue_arn     = aws_sqs_queue.document_events.arn
    events        = ["s3:ObjectCreated:*"]
    filter_prefix = "uploads/"
    filter_suffix = ".pdf"
  }

  depends_on = [
    aws_sqs_queue_policy.document_events
  ]
}
```

The example assumes the S3 bucket resource and `aws_caller_identity` data source are defined elsewhere.

Important Terraform considerations:

- Ensure the SQS queue and S3 bucket are in the same Region.
- Create the queue policy before configuring the bucket notification.
- Avoid multiple independent `aws_s3_bucket_notification` resources for the same bucket.
- The bucket notification resource manages the bucket's notification configuration. Coordinate all SQS, SNS, Lambda, and EventBridge configurations in one authoritative resource definition.
- Avoid replacing existing notification configuration unintentionally.
- Validate the final deployed configuration and test an actual object upload.

Terraform successfully applying the configuration does not prove that downstream consumers can process events.

## Production Troubleshooting Workflow

Use this workflow when an S3 object operation succeeds but the expected notification is missing.

```mermaid
flowchart TD
    A[Object Operation Succeeded] --> B{Notification Configured?}
    B -->|No| C[Configure Notification]
    B -->|Yes| D{Event Type and Filters Match?}
    D -->|No| E[Correct Event Types or Filters]
    D -->|Yes| F{Destination Exists and Region Is Correct?}
    F -->|No| G[Correct Destination Configuration]
    F -->|Yes| H{Destination Policy Allows S3?}
    H -->|No| I[Fix Resource-Based Policy]
    H -->|Yes| J{KMS Authorization Required?}
    J -->|Yes| K[Inspect KMS Key Policy]
    J -->|No| L[Inspect Destination Metrics]
    K --> L
    L --> M{Notification Delivered?}
    M -->|No| N[Investigate Delivery Failure]
    M -->|Yes| O[Inspect Consumer Processing]
    O --> P[Validate Idempotency and Object Retrieval]
```

Recommended investigation sequence:

1. Confirm the object operation succeeded and identify the exact bucket and object key.
2. Inspect the bucket notification configuration.
3. Verify event types and object key filters.
4. Confirm the destination resource exists and is in the correct Region.
5. Inspect the destination resource policy.
6. Verify KMS permissions when customer-managed encryption is involved.
7. Inspect S3 notification metrics.
8. Inspect destination queue, topic, or Lambda metrics.
9. Review consumer logs and downstream processing failures.
10. Test with a controlled object upload using a known matching key.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Assuming successful upload guarantees notification delivery | Object storage and notification delivery are separate operations | Monitor the complete event pipeline |
| Granting broad destination permissions | Creates unnecessary security exposure | Restrict service access using source ARN and account conditions |
| Confusing Lambda execution role with invocation permission | S3 needs permission to invoke the function | Configure Lambda resource-based policy |
| Ignoring object key encoding | Spaces and special characters can cause retrieval failures | Decode event keys using `unquote_plus` |
| Assuming event ordering | Notifications can arrive out of order | Use version IDs and sequencer-aware processing |
| Assuming exactly-once delivery | Duplicate notifications are possible | Implement idempotent consumers |
| Configuring overlapping filters | Can create invalid notification configurations | Design non-overlapping event filters |
| Ignoring recursive triggers | Output writes can trigger the same workflow repeatedly | Separate input and output prefixes or buckets |
| Replacing notification configuration unintentionally | Existing destinations can be removed | Manage the complete bucket configuration centrally |
| Treating filtered events as delivery failures | Non-matching events are intentionally excluded | Inspect filtered-out notification metrics |
| Assuming Terraform apply proves delivery | Infrastructure deployment does not prove runtime processing | Test an actual matching object event |
| Assuming S3 event notifications are a complete audit log | Notification delivery is not a substitute for durable event history | Use CloudTrail and application-level audit records where required |

## Security and Reliability Best Practices

### Security

- Restrict SQS and SNS resource policies to the intended bucket ARN and source account.
- Grant Lambda invocation permission only to the intended bucket.
- Use least-privilege execution roles for consumers.
- Protect encrypted destinations with appropriate KMS key policies.
- Avoid logging object contents, credentials, or sensitive metadata.
- Validate bucket names and object keys before processing.
- Do not trust event payload fields as authorization decisions.

### Reliability

- Treat event notifications as at-least-once.
- Implement idempotent processing.
- Handle out-of-order notifications.
- Use object version IDs when processing specific versions.
- Configure DLQs and retry policies where supported.
- Monitor delivery failures and downstream processing latency.
- Maintain a reconciliation mechanism for critical workflows.

### Reconciliation Strategy

For business-critical workflows, do not depend exclusively on event notifications to establish that every object has been processed.

Maintain durable processing state in a database or workflow system.

A reconciliation process can periodically compare:
- Objects in the expected S3 prefix.
- Object versions requiring processing.
- Successfully processed object records.
- Failed or pending processing records.

This allows the application to identify objects that were uploaded but never reached a completed processing state.

Reconciliation should be designed carefully to avoid repeatedly processing large object inventories or creating duplicate business operations.

## Key Takeaways

- S3 event delivery failures can originate from notification filters, destination configuration, resource policies, KMS authorization, or downstream processing.
- S3 event notifications are at-least-once and can arrive out of order; consumers must implement idempotency and appropriate version or sequencer handling.
- SQS, SNS, Lambda, and EventBridge have different authorization and delivery models; diagnose each destination independently.
- Decode S3 event object keys with `unquote_plus` before retrieving objects, and prevent recursive notifications through precise filters.
- Monitor S3 notification metrics, destination metrics, and application processing state, and maintain reconciliation for critical event-driven workflows.