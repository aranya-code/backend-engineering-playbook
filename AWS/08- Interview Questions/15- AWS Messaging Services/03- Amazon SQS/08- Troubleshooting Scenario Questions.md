# 08- Troubleshooting Scenario Questions

## Overview

Amazon Simple Queue Service (SQS) is a distributed messaging service used to decouple application components and process workloads asynchronously.

Although SQS manages message storage, delivery, and infrastructure availability, application-level failures can still occur. Common production problems include:

- Messages accumulating without being processed.
- Consumers receiving duplicate messages.
- Messages repeatedly becoming visible.
- Messages disappearing unexpectedly.
- Consumers receiving empty responses.
- Access denied and KMS authorization errors.
- Dead-letter queues accumulating messages.
- FIFO queues experiencing processing bottlenecks.
- Lambda consumers repeatedly retrying batches.
- Unexpected processing delays and increased costs.

Troubleshooting SQS requires correlating queue metrics, message attributes, consumer logs, application behavior, IAM policies, and downstream dependencies.

The objective is not merely to identify an SQS configuration problem. It is to determine which component in the asynchronous processing pipeline is failing and restore reliable message processing without creating additional failures.

## SQS Troubleshooting Workflow

Start with a consistent investigation process rather than changing queue configuration immediately.

### Initial investigation

```mermaid
flowchart TD
    A[Production Issue Detected] --> B[Identify Affected Queue]
    B --> C[Inspect CloudWatch Metrics]
    C --> D[Inspect Consumer Logs]
    D --> E[Check Queue Configuration]
    E --> F[Check IAM and KMS Permissions]
    F --> G[Check Database and Dependencies]
    G --> H[Identify Root Cause]
    H --> I[Apply Controlled Fix]
    I --> J[Verify Recovery]
```

### Initial diagnostic checklist

| Area | What to inspect |
|---|---|
| Queue depth | Visible message count |
| In-flight messages | Not-visible message count |
| Processing latency | Approximate age of oldest message |
| Consumer health | Worker availability and restart count |
| Application errors | Exceptions and failed operations |
| Visibility timeout | Processing duration versus timeout |
| DLQ | Failed message accumulation |
| IAM | Identity and queue resource policies |
| KMS | Encryption and decryption permissions |
| Networking | DNS, VPC endpoint, security group, and connectivity |
| Downstream services | Database and external API health |
| Queue type | Standard or FIFO behavior |

### Useful AWS CLI commands

Retrieve the queue URL:

```bash
aws sqs get-queue-url \
  --queue-name orders-queue \
  --region ap-south-1
```

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names All
```

Inspect a queue policy:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names Policy
```

Retrieve approximate queue statistics:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names \
    ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible \
    ApproximateNumberOfMessagesDelayed
```

These attributes are approximate. Use CloudWatch metrics and application-level telemetry for operational trend analysis.

## Scenario: Messages Are Accumulating in the Queue

### Problem statement

A production application publishes order events to an SQS queue.

Producers are functioning normally, but the number of visible messages continues increasing.

Customers report that orders remain in the `PENDING` state for several minutes.

### Symptoms

- `ApproximateNumberOfMessagesVisible` is increasing.
- `NumberOfMessagesSent` is higher than `NumberOfMessagesDeleted`.
- `ApproximateAgeOfOldestMessage` is increasing.
- Consumer pods are running.
- No obvious producer-side errors exist.

### Possible root causes

| Root cause | Explanation |
|---|---|
| Insufficient consumers | Processing capacity is lower than incoming traffic |
| Consumer exceptions | Messages repeatedly fail before completion |
| Database bottleneck | Workers spend too much time waiting for database operations |
| External API latency | Downstream services slow down processing |
| Incorrect polling logic | Consumers are not retrieving messages efficiently |
| Concurrency limits | Worker configuration restricts parallel processing |
| Visibility timeout issues | Messages are repeatedly delivered or held in flight |

### Investigation

Compare incoming and outgoing message rates.

If:

\[
\text{Incoming Rate} > \text{Processing Rate}
\]

the queue backlog will grow.

Inspect these CloudWatch metrics:

- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`
- `NumberOfMessagesSent`
- `NumberOfMessagesDeleted`

Check consumer deployment health:

```bash
kubectl get pods -n backend
kubectl get deployments -n backend
kubectl describe deployment orders-consumer -n backend
```

Inspect application logs:

```bash
kubectl logs deployment/orders-consumer \
  -n backend \
  --since=30m
```

### Resolution

Depending on the root cause:

- Increase consumer replicas if the workload is compute-bound.
- Optimize database queries.
- Increase connection pool capacity within database limits.
- Reduce unnecessary downstream API calls.
- Apply bounded concurrency.
- Fix message processing exceptions.
- Use batch receiving where appropriate.

### Production consideration

Do not automatically scale consumers to the maximum possible replica count.

If PostgreSQL supports only a limited number of concurrent connections, scaling workers aggressively may overload the database and make queue processing slower.

Consumer scaling must account for downstream capacity.

## Scenario: Messages Are Received but Not Deleted

### Problem statement

A consumer receives messages successfully, but the visible message count does not decrease as expected.

Messages become available again after some time.

### Symptoms

- `NumberOfMessagesReceived` increases.
- `NumberOfMessagesDeleted` remains low.
- `ApproximateNumberOfMessagesNotVisible` increases and decreases periodically.
- Consumers repeatedly receive the same messages.
- Processing logs show successful operations for some messages.

### Possible root causes

1. The consumer crashes before deleting messages.
2. `DeleteMessage` is never called.
3. The wrong receipt handle is used.
4. Message processing completes but deletion fails.
5. The consumer deletes before durable processing completes.
6. The visibility timeout expires before processing finishes.

### Understanding receipt handles

Every successful `ReceiveMessage` operation returns a receipt handle for each received message.

The receipt handle identifies a particular receipt of the message.

It is not the same as the message ID.

Use the receipt handle from the latest receive operation when deleting the message.

### Incorrect implementation

```python
sqs.delete_message(
    QueueUrl=QUEUE_URL,
    ReceiptHandle=message["MessageId"]
)
```

This uses the message ID instead of the receipt handle.

### Correct implementation

```python
sqs.delete_message(
    QueueUrl=QUEUE_URL,
    ReceiptHandle=message["ReceiptHandle"]
)
```

### Recommended processing sequence

```mermaid
sequenceDiagram
    participant C as Consumer
    participant S as SQS
    participant D as Database

    C->>S: ReceiveMessage
    S-->>C: Message and ReceiptHandle
    C->>D: Process and Commit Transaction
    D-->>C: Transaction Successful
    C->>S: DeleteMessage using ReceiptHandle
    S-->>C: Delete Successful
```

If processing fails, the consumer should not delete the message.

### Investigation commands

Check whether the consumer role has deletion permission:

```json
{
  "Effect": "Allow",
  "Action": [
    "sqs:DeleteMessage"
  ],
  "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
}
```

Inspect application logs for:

- `ReceiptHandleIsInvalid`
- `AccessDenied`
- Network timeouts
- Consumer process termination
- Database transaction failures

### Production consideration

A successful database operation followed by a failed message deletion can cause duplicate delivery.

Use database-level idempotency to prevent duplicate business operations.

## Scenario: Messages Are Processed Multiple Times

### Problem statement

A payment consumer receives an event and successfully charges a customer.

The consumer crashes before deleting the SQS message.

After the visibility timeout expires, another worker receives the same event and charges the customer again.

### Root cause

SQS Standard queues provide at-least-once delivery.

Duplicate delivery is possible even when the consumer implementation appears correct.

### Resolution: Idempotent processing

Assign a stable event identifier to each business event.

Store successfully processed event identifiers in the database using a unique constraint.

Example schema:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Example implementation:

```python
import psycopg


def process_event(
    connection: psycopg.Connection,
    event: dict
) -> bool:
    with connection.transaction():
        with connection.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (event_id)
                VALUES (%s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event["event_id"],)
            )

            inserted = cursor.fetchone()

            if inserted is None:
                return False

            cursor.execute(
                """
                UPDATE orders
                SET status = 'CONFIRMED'
                WHERE id = %s
                """,
                (event["order_id"],)
            )

    return True
```

The event record and business update are committed in one transaction.

For external payment providers, also use their idempotency mechanisms where available. A local database transaction cannot atomically commit an external payment and a PostgreSQL update.

### Additional investigation

Check:

- Whether the same event ID appears multiple times.
- Whether the consumer deletes messages after successful processing.
- Whether the visibility timeout is appropriate.
- Whether workers process the same message concurrently.
- Whether the producer retries requests after ambiguous network timeouts.

### Common mistake

Switching from Standard to FIFO solely to eliminate duplicate business operations.

FIFO deduplication helps prevent duplicate sends within its deduplication interval, but it does not remove the need for idempotent consumers.

## Scenario: Messages Become Visible Before Processing Completes

### Problem statement

A document-processing consumer takes approximately five minutes to process a message.

The queue visibility timeout is configured to 60 seconds.

The message becomes visible again while the original worker is still processing it.

Another worker receives the same message.

### Root cause

Visibility timeout is shorter than the actual processing duration.

When the timeout expires, SQS makes the message available again unless it has been deleted or its visibility has been extended.

### Investigation

Retrieve the visibility timeout:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/documents-queue \
  --attribute-names VisibilityTimeout
```

Measure actual processing duration using application metrics.

Do not rely only on average duration. Consider high-percentile processing time and workload variability.

### Resolution

Set an appropriate visibility timeout.

For predictable processing, configure the timeout to accommodate the expected maximum processing duration.

For variable-duration processing, extend visibility periodically using `ChangeMessageVisibility`.

### Example

```python
sqs.change_message_visibility(
    QueueUrl=QUEUE_URL,
    ReceiptHandle=message["ReceiptHandle"],
    VisibilityTimeout=300
)
```

This sets the visibility timeout to 300 seconds from the time of the operation.

### Important constraints

- The maximum visibility timeout is 12 hours from the initial receive operation.
- Extending visibility does not guarantee exclusive business execution.
- A worker can lose visibility if its heartbeat fails.
- The consumer must remain idempotent.
- Processing deadlines and graceful shutdown behavior should be defined.

### Production recommendation

Use a heartbeat mechanism for long-running jobs and monitor visibility extension failures.

If processing regularly approaches the 12-hour limit, consider a job orchestration design where SQS triggers work and durable job state is maintained separately.

## Scenario: Consumers Receive Empty Responses

### Problem statement

A consumer continuously calls `ReceiveMessage`, but many requests return no messages even though messages are being published.

Application logs show a large number of empty receive responses.

### Possible root causes

- Short polling is being used.
- The queue is temporarily empty.
- The consumer is polling the wrong queue.
- Messages are delayed.
- Messages are currently invisible.
- The consumer is using the wrong AWS Region.
- Queue URL configuration is incorrect.

### Short polling vs long polling

| Behavior | Short polling | Long polling |
|---|---|---|
| Wait duration | Returns quickly | Waits for messages or timeout |
| Empty responses | More likely | Reduced |
| API request frequency | Potentially higher | Often lower |
| Cost efficiency | May be less efficient for sparse traffic | Usually more efficient for sparse workloads |
| Maximum wait | No configured long-poll wait | 20 seconds |

### Resolution: Enable long polling

Set `WaitTimeSeconds` to a value greater than zero, up to 20 seconds.

```python
response = sqs.receive_message(
    QueueUrl=QUEUE_URL,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20
)
```

Alternatively, configure the queue-level attribute:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attributes ReceiveMessageWaitTimeSeconds=20
```

### Additional checks

Verify the queue URL and Region:

```bash
aws sqs get-queue-url \
  --queue-name orders-queue \
  --region ap-south-1
```

Inspect:

- `ApproximateNumberOfMessages`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesDelayed`
- `NumberOfEmptyReceives`

### Production consideration

The HTTP client read timeout must exceed the configured long-poll wait duration, with sufficient additional time for network latency.

Otherwise, the HTTP request may time out before SQS returns its response.

## Scenario: SQS AccessDenied Error

### Problem statement

A FastAPI service running on ECS attempts to publish a message.

The application receives:

```text
botocore.exceptions.ClientError:
An error occurred (AccessDenied) when calling the SendMessage operation
```

### Possible root causes

- ECS task role does not have `sqs:SendMessage`.
- Incorrect queue ARN in the IAM policy.
- Queue resource policy contains an explicit deny.
- VPC endpoint policy blocks the operation.
- AWS Organizations service control policy blocks access.
- The application is using credentials from an unexpected identity.
- Cross-account access is not configured correctly.

### Investigation

Check the identity used by the application:

```bash
aws sts get-caller-identity
```

Inspect the task role's IAM permissions.

Example required permission:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Inspect the queue policy:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names Policy
```

### Resolution

Verify the complete authorization path:

1. Confirm the active IAM role.
2. Verify the identity policy.
3. Inspect the queue resource policy.
4. Check for explicit denies.
5. Inspect VPC endpoint policies.
6. Check applicable organization policies.
7. Verify cross-account trust and resource permissions.

### Production recommendation

Do not solve `AccessDenied` by granting `sqs:*` on every queue.

Identify the exact missing permission and grant only the required action on the required resource.

## Scenario: KMS AccessDenied When Sending or Receiving Messages

### Problem statement

An application worked before SSE-KMS was enabled.

After queue encryption was configured with a customer-managed KMS key, producers or consumers started receiving access-denied errors.

### Symptoms

- SQS operations fail after encryption configuration changes.
- CloudTrail contains KMS access-denied events.
- The application role has SQS permissions.
- KMS key policy does not authorize the application role or required service usage.

### Root cause

SQS authorization and KMS authorization are separate concerns.

The application may have permission to access the queue but lack permission to use the encryption key.

### Investigation

Retrieve queue encryption attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names KmsMasterKeyId KmsDataKeyReusePeriodSeconds
```

Inspect the key policy:

```bash
aws kms get-key-policy \
  --key-id 11111111-2222-3333-4444-555555555555 \
  --policy-name default \
  --region ap-south-1
```

### Resolution

Review:

- IAM permissions for the producer.
- IAM permissions for the consumer.
- KMS key policy.
- Cross-account key access.
- Whether the key is enabled.
- Whether the key is pending deletion.
- Whether the required KMS operations are permitted.

Typical application permissions include:

```json
{
  "Effect": "Allow",
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
}
```

Actual permissions depend on the principal, operation, key policy, and service integration.

### Important consideration

Do not disable encryption to bypass an authorization issue in production.

Correct the KMS policy and verify access with controlled producer and consumer tests.

## Scenario: Dead-Letter Queue Is Filling Up

### Problem statement

An order-processing DLQ suddenly contains thousands of messages.

The source queue continues receiving messages, but failed events are no longer being processed normally.

### Symptoms

- DLQ visible message count increases.
- Source queue processing failures increase.
- Consumer logs show repeated exceptions.
- Messages have high receive counts.
- Customer orders remain in incomplete states.

### Possible root causes

| Cause | Example |
|---|---|
| Invalid payload | Incorrect JSON or missing required fields |
| Schema incompatibility | Producer deployed a new event version |
| Database outage | PostgreSQL unavailable |
| Downstream failure | Payment provider returns repeated errors |
| Incorrect permissions | Consumer cannot access a required resource |
| Application defect | New deployment introduced a processing bug |
| Visibility configuration | Processing repeatedly expires before completion |

### Investigation

Inspect DLQ attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-dlq \
  --attribute-names All
```

Receive a sample message for investigation:

```bash
aws sqs receive-message \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-dlq \
  --max-number-of-messages 1 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All
```

Do not delete the message during initial investigation.

### Recovery procedure

1. Identify the first failure timestamp.
2. Correlate the timestamp with deployments and dependency incidents.
3. Inspect representative failed messages.
4. Determine whether the failure is transient or permanent.
5. Fix the underlying cause.
6. Validate processing with a controlled test.
7. Redrive messages gradually.
8. Monitor the source queue and DLQ.

### Redrive considerations

Use the SQS message movement task APIs for managed redrive where appropriate.

Example:

```bash
aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:orders-dlq
```

The destination is determined by the source queue's redrive configuration. A custom destination can also be supplied where supported.

Monitor the task:

```bash
aws sqs list-message-move-tasks \
  --source-arn arn:aws:sqs:ap-south-1:123456789012:orders-dlq
```

### Production recommendation

Do not redrive thousands of messages immediately after fixing a dependency.

A sudden replay can overload the recovered service and create another incident.

Use a controlled redrive velocity and monitor downstream capacity.

## Scenario: FIFO Queue Is Processing Messages Slowly

### Problem statement

An application uses an SQS FIFO queue.

The queue contains a large backlog, but throughput remains low despite increasing the number of consumer workers.

### Possible root causes

- All messages use the same `MessageGroupId`.
- A single message group is processing sequentially.
- A consumer holds a message for a long time.
- A failed message blocks later messages in its group.
- Consumer concurrency is restricted.
- Batch processing is not configured appropriately.

### Root cause: Message group serialization

FIFO ordering is maintained within each message group.

Messages in the same group are processed in order. Increasing worker count does not create parallelism within one group.

### Example of a bottleneck

```python
sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody=message_body,
    MessageGroupId="orders"
)
```

All messages belong to one group.

This can serialize processing across the queue.

### Resolution

Use meaningful message group identifiers.

```python
sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody=message_body,
    MessageGroupId=order_id
)
```

This allows independent orders to be processed concurrently while preserving order within each order.

### Investigation

Inspect producer configuration and verify:

- Number of distinct message groups.
- Message processing duration.
- Consumer concurrency.
- Batch receive settings.
- FIFO high-throughput configuration where relevant.
- Whether one message group contains a poison message.

### Production consideration

The number of consumer workers is not the only determinant of FIFO throughput.

The number of active message groups and their processing characteristics are important.

## Scenario: Lambda SQS Integration Repeatedly Retries Messages

### Problem statement

A Lambda function consumes messages from SQS.

One malformed message causes repeated Lambda invocation failures.

Other valid messages in the same batch are processed again.

### Root cause

By default, an unsuccessful Lambda invocation can cause the entire batch to be retried.

This creates unnecessary reprocessing when only one message failed.

### Resolution: Partial batch responses

Enable the `ReportBatchItemFailures` response type on the event source mapping.

Example Lambda handler:

```python
import json
import logging

logger = logging.getLogger(__name__)


def lambda_handler(event, context):
    failures = []

    for record in event["Records"]:
        message_id = record["messageId"]

        try:
            payload = json.loads(record["body"])
            process_message(payload)

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={"message_id": message_id}
            )

            failures.append({
                "itemIdentifier": message_id
            })

    return {
        "batchItemFailures": failures
    }


def process_message(payload: dict) -> None:
    logger.info(
        "Processing event",
        extra={"event_type": payload.get("event_type")}
    )
```

Configure the event source mapping:

```bash
aws lambda update-event-source-mapping \
  --uuid YOUR_EVENT_SOURCE_MAPPING_UUID \
  --function-response-types ReportBatchItemFailures
```

### Investigation checklist

- Verify that the function returns the correct response structure.
- Confirm partial batch response support is enabled.
- Check Lambda timeout.
- Check queue visibility timeout.
- Inspect Lambda concurrency and throttling.
- Review DLQ and redrive configuration.
- Verify that successful messages are not reported as failures.

### Production recommendation

Use partial batch responses for workloads where messages can fail independently.

Keep the function idempotent because successful processing can still be repeated after certain failure conditions.

## Scenario: SQS Consumer Has High CPU or Memory Usage

### Problem statement

A Python consumer deployment experiences high CPU and memory utilization.

Queue backlog increases despite running multiple workers.

### Possible root causes

- Excessive worker concurrency.
- Large message payloads.
- Expensive JSON deserialization.
- CPU-intensive processing.
- Memory leaks.
- Unbounded in-memory buffering.
- Large database result sets.
- Repeated processing due to message failures.

### Investigation

Inspect Kubernetes resource usage:

```bash
kubectl top pods -n backend
kubectl describe pod orders-consumer-xxxxx -n backend
```

Inspect container logs:

```bash
kubectl logs orders-consumer-xxxxx \
  -n backend \
  --since=30m
```

Review:

- CPU and memory requests and limits.
- Worker process count.
- Thread count.
- Batch size.
- Message body size.
- Processing duration.
- Garbage collection behavior.
- Downstream response size.

### Resolution

- Reduce unbounded concurrency.
- Process messages in controlled batches.
- Stream large objects from S3 instead of placing large content in messages.
- Optimize serialization and database access.
- Profile CPU-intensive operations.
- Set resource limits based on measured workload.
- Separate CPU-intensive tasks from I/O-bound consumers where appropriate.

### Production consideration

SQS messages have a maximum message size of 1 MiB.

For large payloads, store the content in S3 and publish a reference containing the bucket, key, and required metadata.

Protect the referenced object using appropriate IAM permissions and encryption.

## Scenario: SQS Consumer Cannot Connect Through a Private VPC Endpoint

### Problem statement

A consumer running in a private subnet cannot communicate with SQS.

The application reports connection timeouts.

The same application works from an environment with internet connectivity.

### Possible root causes

- Interface endpoint does not exist.
- Endpoint is configured in the wrong VPC.
- Endpoint security group blocks HTTPS.
- Private DNS is disabled or misconfigured.
- Network ACL blocks traffic.
- DNS resolution is incorrect.
- Application uses the wrong Region.
- Endpoint policy denies the required action.

### Investigation

Inspect VPC endpoints:

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=service-name,Values=com.amazonaws.ap-south-1.sqs
```

Check endpoint security group rules.

The endpoint security group should allow inbound TCP port 443 from the application security group or appropriate private network range.

From the application container, test DNS resolution:

```bash
getent hosts sqs.ap-south-1.amazonaws.com
```

Test HTTPS connectivity:

```bash
curl -I https://sqs.ap-south-1.amazonaws.com
```

An HTTP response or authorization-related response can demonstrate network reachability. It does not prove that the application has valid SQS permissions.

### Resolution

- Create the SQS interface endpoint.
- Enable private DNS where appropriate.
- Correct endpoint security group rules.
- Verify subnet and route configuration.
- Review network ACLs.
- Inspect endpoint policy.
- Confirm application Region and queue URL.

### Production recommendation

Deploy interface endpoint network interfaces across appropriate Availability Zones and consider endpoint availability during infrastructure maintenance.

## Scenario: Messages Are Delayed Unexpectedly

### Problem statement

A producer sends messages successfully, but consumers receive them much later than expected.

### Possible root causes

- Queue-level delay configured.
- Per-message delay configured.
- Messages are currently invisible.
- Consumers are not polling frequently enough.
- Consumer capacity is insufficient.
- FIFO message group is blocked.
- Downstream processing is slow.

### Investigation

Inspect queue attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names \
    DelaySeconds \
    ReceiveMessageWaitTimeSeconds \
    VisibilityTimeout
```

Check the delayed-message metric:

`ApproximateNumberOfMessagesDelayed`

Inspect producer code for:

```python
sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody=payload,
    DelaySeconds=300
)
```

### Resolution

- Remove unintended delay configuration.
- Correct per-message delay settings.
- Check visibility timeout behavior.
- Improve consumer capacity.
- Investigate FIFO message group blocking.
- Check downstream dependencies.

### Important distinction

Delayed messages, invisible messages, and messages waiting in the visible queue represent different states.

Do not change `DelaySeconds` when the actual problem is a consumer backlog.

## Scenario: SQS Queue Metrics Do Not Match Application Counts

### Problem statement

The application reports 10,000 messages published, but CloudWatch shows a different number of messages sent or deleted.

The operations team assumes messages are missing.

### Why can this happen?

SQS CloudWatch metrics and approximate queue attributes do not represent an exact transactional inventory.

Possible explanations include:

- Metrics are approximate.
- Metrics are aggregated over time periods.
- Messages are received more than once.
- Messages are deleted after retries.
- Messages are moved to a DLQ.
- Producer retries create duplicates.
- Metrics are delayed or published at different times.
- Different queues or Regions are being compared.

### Investigation

Verify:

1. Queue name and Region.
2. CloudWatch metric dimensions.
3. Time range and aggregation period.
4. Producer event IDs.
5. Consumer processing records.
6. DLQ activity.
7. Application retry behavior.

### Recommended approach

Maintain business-level event tracking in the application.

For example:

```sql
CREATE TABLE order_events (
    event_id UUID PRIMARY KEY,
    order_id UUID NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ
);
```

Use the database as the authoritative source for business processing state.

Use CloudWatch for infrastructure-level operational visibility.

## Scenario: SQS API Requests Are Being Throttled

### Problem statement

A high-throughput producer or consumer receives throttling-related errors.

Messages are not published or retrieved at the expected rate.

### Possible root causes

- API request volume exceeds applicable throughput quotas.
- FIFO queue throughput configuration is insufficient.
- Too many individual API calls are being made.
- Application retry behavior creates request amplification.
- Consumer concurrency increases request volume unexpectedly.
- A downstream service is causing repeated message retrieval.

### Investigation

Inspect:

- SQS API error responses.
- CloudWatch request and queue metrics.
- Producer request rate.
- Consumer polling frequency.
- Batch sizes.
- FIFO message group distribution.
- AWS service quotas.
- SDK retry behavior.

### Resolution

- Use batch operations where appropriate.
- Enable long polling.
- Use exponential backoff with jitter.
- Review FIFO high-throughput configuration.
- Distribute messages across meaningful message groups.
- Request quota increases where applicable.
- Avoid retry storms.

### Python retry configuration

Boto3 uses botocore retry configuration.

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "total_max_attempts": 5
    },
    connect_timeout=5,
    read_timeout=30
)

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    config=config
)
```

The read timeout should exceed the configured long-poll wait duration.

### Production consideration

SDK retries should be bounded.

Excessive retries can amplify an existing outage and increase queue processing latency.

## Scenario: Consumer Receives Invalid or Unexpected Message Payloads

### Problem statement

A consumer expects this event:

```json
{
  "event_id": "7b5d12f8-45e7-4f65-a99a-6f0c5a8a1c11",
  "event_type": "order.created",
  "order_id": "ORD-1001"
}
```

A producer deployment starts publishing:

```json
{
  "event_id": "7b5d12f8-45e7-4f65-a99a-6f0c5a8a1c11",
  "type": "order.created",
  "data": {
    "order": "ORD-1001"
  }
}
```

The consumer fails because the event schema changed.

### Root cause

The producer and consumer have incompatible message contracts.

SQS transports messages but does not enforce application-level schemas.

### Resolution

Introduce explicit schema versioning.

Example:

```json
{
  "event_id": "7b5d12f8-45e7-4f65-a99a-6f0c5a8a1c11",
  "event_type": "order.created",
  "schema_version": 2,
  "payload": {
    "order_id": "ORD-1001"
  }
}
```

The consumer should validate the schema version and support compatible versions during deployment transitions.

### Recommended practices

- Define event contracts.
- Use schema validation.
- Introduce backward-compatible changes.
- Avoid renaming fields without migration.
- Maintain contract tests.
- Include stable event identifiers.
- Route unsupported messages to a controlled failure path.

### Production consideration

Deploy consumers that support the new schema before producers begin publishing it.

This avoids a deployment window in which new messages cannot be processed.

## Scenario: Queue Retention Period Is Expiring Before Processing

### Problem statement

A queue contains a large backlog after a prolonged downstream outage.

Some messages are no longer available when the consumer recovers.

### Root cause

SQS message retention period expired before the messages were processed.

SQS retention can be configured from 60 seconds up to 14 days.

### Investigation

Inspect the retention period:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names MessageRetentionPeriod
```

Check:

- Queue backlog growth.
- Oldest message age.
- Outage duration.
- Retention configuration.
- Whether messages were moved to a DLQ.
- Whether the application requires long-term event retention.

### Resolution

- Configure a retention period appropriate for recovery requirements.
- Restore consumer capacity.
- Persist critical business events outside SQS.
- Use an event archive when long-term replay is required.
- Define an explicit recovery and reconciliation process.

### Important consideration

SQS is not a long-term event store.

Increasing message retention does not replace durable business event storage.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. For FIFO queues, the enqueue timestamp resets when moved to a DLQ. Configure source and DLQ retention periods accordingly.

## Scenario: Messages Disappear After Being Received

### Problem statement

A consumer receives a message, but the message is no longer visible to other consumers.

The original consumer crashes before completing processing.

The operations team assumes the message has been permanently deleted.

### Explanation

Receiving a message does not delete it.

SQS temporarily hides the message using the visibility timeout.

If the message is not deleted, it should become available again after the visibility timeout expires, subject to message retention and other queue behavior.

### Investigation

Check:

- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateNumberOfMessagesVisible`
- `VisibilityTimeout`
- Consumer process health
- Message deletion logs
- Queue retention period

### Common causes of actual message loss

- Consumer deletes before durable processing.
- A consumer deletes the message after an incorrect success condition.
- Message retention expires.
- Queue is purged.
- Queue is deleted.
- A message is moved to a DLQ and the team is monitoring only the source queue.

### Resolution

Ensure the consumer follows this sequence:

1. Receive the message.
2. Validate the message.
3. Perform business processing.
4. Commit durable state.
5. Delete the message.

Never delete a message before the required business operation has completed successfully.

## Scenario: Application Works Locally but Fails in AWS

### Problem statement

A Python application processes SQS messages successfully on a developer workstation.

After deployment to ECS or EKS, it receives credential or connectivity errors.

### Possible causes

| Category | Potential issue |
|---|---|
| Credentials | Incorrect task role or workload identity |
| IAM | Missing SQS permissions |
| KMS | Missing encryption key permissions |
| Region | Wrong AWS Region |
| Network | VPC endpoint or security group configuration |
| DNS | Private DNS resolution failure |
| Configuration | Incorrect queue URL |
| Runtime | Different SDK version or environment configuration |
| Container | Missing CA certificates or incompatible dependencies |

### Investigation

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

Inspect environment configuration without printing credentials:

```bash
python -c "import os; print(os.getenv('AWS_REGION'))"
```

Check the configured queue URL and Region.

Test basic SQS access:

```bash
aws sqs get-queue-attributes \
  --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn
```

### Resolution

- Assign the correct workload IAM role.
- Remove static credential dependencies.
- Verify Region and queue URL.
- Check endpoint connectivity.
- Validate KMS permissions.
- Compare local and production configuration.
- Confirm the application uses the expected AWS SDK and retry configuration.

### Production recommendation

Avoid troubleshooting production credential issues by printing environment variables or dumping complete process configuration.

Never expose access keys, session tokens, or secrets in logs.

## Scenario: SQS Queue Was Accidentally Purged

### Problem statement

An operator executes:

```bash
aws sqs purge-queue \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue
```

The queue becomes empty and the application loses pending messages.

### Explanation

`PurgeQueue` removes messages from the queue, including messages currently available and messages in flight.

The operation is asynchronous and can take up to 60 seconds to complete.

SQS does not provide a general-purpose undo operation for a queue purge.

### Investigation

Check:

- CloudTrail management events.
- Operator identity.
- Time of the purge.
- Application event records.
- Downstream business database state.
- Event archives or outbox records.
- Related DLQ activity.

### Recovery options

If durable event records exist, reconstruct and republish the missing events.

If an event archive or another durable source exists, replay the affected events.

Otherwise, perform business-level reconciliation to identify incomplete operations.

### Prevention

- Restrict `sqs:PurgeQueue` through IAM.
- Require change approval for production queue operations.
- Use separate permissions for operators and applications.
- Audit destructive actions through CloudTrail.
- Prefer controlled message processing over queue purging.

## Scenario: Queue Configuration Changes Cause Processing Failures

### Problem statement

An infrastructure deployment changes:

- Visibility timeout.
- Queue policy.
- Encryption settings.
- Redrive policy.
- Message retention.

After deployment, consumers start failing.

### Possible root causes

- Visibility timeout is too short.
- Consumer role no longer matches queue policy.
- KMS key permissions are incomplete.
- DLQ ARN references the wrong queue.
- Source and DLQ types are incompatible.
- Retention period is insufficient.
- Queue policy contains an unintended explicit deny.

### Investigation

Retrieve all queue attributes:

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names All
```

Compare the deployed configuration with the previous known-good infrastructure state.

Review:

- CloudFormation or Terraform plan.
- IAM policy changes.
- KMS key policy changes.
- Queue resource policy changes.
- Application deployment timestamps.
- CloudTrail configuration events.

### Resolution

1. Identify the exact configuration change.
2. Confirm its impact on producers and consumers.
3. Restore the previous safe configuration if necessary.
4. Validate permissions and message processing.
5. Apply the corrected infrastructure change.
6. Test the complete producer-to-consumer flow.

### Production recommendation

Manage SQS infrastructure through Terraform, CloudFormation, or AWS CDK.

Review infrastructure changes before applying them to production.

Avoid making undocumented manual configuration changes that create drift.

## Scenario: High SQS Costs Despite Low Business Traffic

### Problem statement

An application processes relatively few business events but has unexpectedly high SQS request costs.

### Possible root causes

- Short polling generates many empty receives.
- Consumers poll continuously when queues are empty.
- Messages are repeatedly received because processing fails.
- Visibility timeout is too short.
- Batch APIs are not used where appropriate.
- Producers retry unnecessarily.
- Large message payloads or high data transfer volumes increase costs.

### Investigation

Review:

- `NumberOfEmptyReceives`
- `NumberOfMessagesReceived`
- `NumberOfMessagesSent`
- `NumberOfMessagesDeleted`
- Producer retry metrics
- Consumer polling frequency
- Message size distribution

### Resolution

- Enable long polling.
- Use batch receive and delete operations.
- Fix repeated processing failures.
- Configure appropriate visibility timeout.
- Bound retry behavior.
- Avoid unnecessary polling workers.
- Store large payloads in S3 and publish references.

### Important consideration

A high receive count relative to successful deletions may indicate processing instability rather than simply high traffic.

Do not optimize request costs without checking message delivery and processing behavior.

## Scenario: Troubleshooting SQS with CloudWatch Metrics

CloudWatch metrics provide the first level of operational diagnosis.

### Important metrics

| Metric | What it indicates | Troubleshooting use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Available messages | Detect backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently unavailable for retrieval | Detect high in-flight workload |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting for delay expiration | Detect intentional or accidental delays |
| `ApproximateAgeOfOldestMessage` | Age of the oldest eligible message | Detect processing latency |
| `NumberOfMessagesSent` | Successfully sent messages | Monitor producer activity |
| `NumberOfMessagesReceived` | Messages received | Monitor consumer activity |
| `NumberOfMessagesDeleted` | Messages deleted | Monitor completed consumption |
| `NumberOfEmptyReceives` | Receive requests returning no messages | Detect inefficient polling |

### Diagnostic patterns

| Metric pattern | Possible explanation |
|---|---|
| Visible messages increasing continuously | Consumers cannot keep up |
| Not-visible messages remain high | Long processing, high concurrency, or stuck workers |
| Received messages increase but deleted messages do not | Processing failures or deletion problems |
| Oldest message age increases | Processing delay |
| Empty receives are high | Short polling or low queue utilization |
| DLQ messages increase | Repeated processing failures |
| Visible count is low but age is high | A small number of messages are delayed or stuck in a processing bottleneck |

### Example CloudWatch alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-oldest-message-age \
  --namespace AWS/SQS \
  --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Maximum \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 600 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching
```

Choose thresholds based on the business processing SLA rather than arbitrary values.

## Scenario: Troubleshooting SQS with Python and Boto3

A small diagnostic utility can retrieve queue configuration and approximate message counts.

```python
import boto3
from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError


def inspect_queue(
    queue_url: str,
    region: str = "ap-south-1"
) -> dict:
    sqs = boto3.client(
        "sqs",
        region_name=region,
        config=Config(
            retries={
                "mode": "standard",
                "total_max_attempts": 3
            },
            connect_timeout=5,
            read_timeout=30
        )
    )

    try:
        response = sqs.get_queue_attributes(
            QueueUrl=queue_url,
            AttributeNames=[
                "QueueArn",
                "VisibilityTimeout",
                "MessageRetentionPeriod",
                "ReceiveMessageWaitTimeSeconds",
                "ApproximateNumberOfMessages",
                "ApproximateNumberOfMessagesNotVisible",
                "ApproximateNumberOfMessagesDelayed"
            ]
        )

        attributes = response["Attributes"]

        return {
            "queue_arn": attributes.get("QueueArn"),
            "visibility_timeout": int(
                attributes["VisibilityTimeout"]
            ),
            "retention_period": int(
                attributes["MessageRetentionPeriod"]
            ),
            "long_poll_wait": int(
                attributes["ReceiveMessageWaitTimeSeconds"]
            ),
            "visible_messages": int(
                attributes["ApproximateNumberOfMessages"]
            ),
            "in_flight_messages": int(
                attributes["ApproximateNumberOfMessagesNotVisible"]
            ),
            "delayed_messages": int(
                attributes["ApproximateNumberOfMessagesDelayed"]
            )
        }

    except (ClientError, BotoCoreError):
        raise


if __name__ == "__main__":
    queue_url = (
        "https://sqs.ap-south-1.amazonaws.com/"
        "123456789012/orders-queue"
    )

    print(inspect_queue(queue_url))
```

This utility retrieves approximate queue attributes, not an exact message inventory.

For production diagnostic tools:

- Avoid logging credentials or sensitive message content.
- Handle AWS API errors explicitly at the command-line boundary.
- Use IAM roles.
- Add CloudWatch metric retrieval when historical trends are needed.
- Export results in structured JSON for automation.
- Avoid repeatedly polling queue attributes at very high frequency.

## Production Incident Response Runbook

When an SQS-based system experiences an incident, use a controlled response process.

### Identify impact

Determine:

- Which queue is affected.
- Whether producers are still publishing.
- Whether consumers are running.
- Whether messages are accumulating.
- Whether business transactions are incomplete.
- Whether messages are entering the DLQ.
- Whether the issue affects one service or multiple services.

### Stabilize the system

Depending on the failure:

- Restore the consumer deployment.
- Stop a faulty deployment.
- Reduce consumer concurrency if downstream services are overloaded.
- Apply temporary rate limits.
- Correct IAM or KMS permissions.
- Restore database or external dependency availability.
- Pause unsafe redrive operations.

### Preserve evidence

Capture:

- CloudWatch metrics.
- Relevant CloudTrail events.
- Application logs.
- Consumer deployment versions.
- Queue attributes.
- Sample message metadata.
- DLQ state.
- Infrastructure changes.

Do not purge queues or delete DLQ messages during initial investigation.

### Recover processing

1. Fix the root cause.
2. Validate with a controlled message.
3. Restore normal consumer capacity.
4. Monitor processing latency and error rates.
5. Redrive failed messages gradually.
6. Reconcile business records.
7. Confirm that no duplicate business operations occurred.

### Post-incident review

Document:

- Root cause.
- Customer impact.
- Detection gap.
- Recovery actions.
- Data consistency issues.
- Missing alarms.
- Required code or infrastructure changes.
- Preventive tests.

## Troubleshooting Decision Matrix

| Symptom | First metric or component to inspect | Likely cause |
|---|---|---|
| Queue backlog growing | Visible messages and oldest message age | Insufficient processing capacity |
| Messages repeatedly delivered | Not-visible messages and consumer logs | Visibility timeout or processing failure |
| Duplicate business operations | Event IDs and database state | Missing idempotency |
| Messages not deleted | Delete API logs and receipt handles | Missing permission or incorrect deletion logic |
| Empty receive responses | Empty receives and long-poll settings | Short polling or wrong queue |
| AccessDenied | IAM and queue policy | Authorization failure |
| KMS AccessDenied | KMS key policy and CloudTrail | Encryption permission failure |
| DLQ growing | DLQ depth and consumer exceptions | Persistent processing failures |
| FIFO throughput low | Message group distribution | Insufficient message group parallelism |
| Lambda batch repeatedly fails | Lambda errors and batch response | Missing partial batch failure handling |
| Private connectivity timeout | VPC endpoint and security group | Network or DNS misconfiguration |
| Messages delayed | Delayed-message count and queue attributes | Delay configuration |
| Queue counts appear inconsistent | CloudWatch dimensions and event records | Approximate metrics or duplicate delivery |
| SQS API throttling | API errors and request rate | Throughput or retry amplification |
| Messages disappear | Retention, deletion, and purge events | Premature deletion or expiration |

## Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Increasing visibility timeout without measuring processing duration | Can hide failures and delay recovery | Measure processing latency and configure appropriately |
| Scaling consumers immediately | Can overload downstream services | Identify the bottleneck first |
| Assuming every duplicate is an SQS defect | Duplicate delivery is part of at-least-once processing | Implement idempotency |
| Deleting failed messages manually | Can permanently lose business work | Preserve evidence and use controlled recovery |
| Redriving the entire DLQ immediately | Can recreate the incident | Fix the root cause and control redrive velocity |
| Monitoring only visible messages | Misses in-flight and latency problems | Monitor multiple metrics together |
| Granting `sqs:*` to fix AccessDenied | Introduces excessive permissions | Identify the missing action |
| Disabling SSE-KMS to fix errors | Weakens security without fixing authorization | Correct KMS policies |
| Assuming a running consumer is healthy | The process may not be completing work | Monitor successful processing and deletion |
| Treating CloudWatch counts as exact inventory | SQS metrics are approximate | Maintain business-level event tracking |
| Ignoring receipt handles | Can cause deletion failures | Use the latest receipt handle |
| Purging queues during investigation | Destroys pending work | Preserve queue state and investigate first |
| Retrying all failures indefinitely | Creates poison-message loops | Classify failures and configure DLQs |

## Senior-Level Troubleshooting Interview Questions

### A queue has 50,000 visible messages, but all consumer pods are healthy. What would you investigate?

Check whether consumers are actually receiving and deleting messages.

Compare:

- Messages sent.
- Messages received.
- Messages deleted.
- Visible message count.
- Not-visible message count.
- Oldest message age.

Then inspect consumer logs, processing latency, database connections, and downstream dependencies.

A healthy Kubernetes pod does not guarantee successful message processing.

### Messages are being deleted, but some orders are missing from PostgreSQL. What could be wrong?

The consumer may be deleting messages before the database transaction commits.

Other possibilities include:

- Incorrect transaction boundaries.
- Database errors being swallowed.
- Processing logic returning success incorrectly.
- Acknowledgement occurring before durable persistence.
- An incorrect event-to-order mapping.

Ensure that message deletion occurs only after the required database transaction commits successfully.

### A message appears in the DLQ even though the consumer logs show successful processing. Why?

Possible causes include:

- The consumer completed processing but failed to delete the message.
- The deletion request failed.
- The visibility timeout expired before deletion.
- The consumer used an outdated receipt handle.
- The message was processed successfully but repeatedly delivered due to a failure after processing.

Use event IDs and application state to correlate processing attempts with queue delivery behavior.

### A Standard queue has a growing backlog, but the consumer count is already high. What is your next step?

Investigate downstream capacity and worker utilization.

Check:

- Database connection saturation.
- Query latency.
- External API throttling.
- CPU and memory pressure.
- Worker concurrency.
- Message processing duration.

Increasing consumers further may worsen the problem.

### A FIFO queue stops processing messages for one order, but other orders continue normally. What is the likely cause?

A message in that order's message group may be failing or remaining in flight.

FIFO ordering prevents later messages in the same group from being processed ahead of earlier messages.

Inspect the affected message group, visibility timeout, consumer failures, and DLQ configuration.

### How would you troubleshoot messages that disappear after a deployment?

Check:

- Whether the consumer deletes messages before committing business changes.
- Whether graceful shutdown is implemented.
- Whether active processing is interrupted during termination.
- Whether visibility timeout expires.
- Whether deployment code changes acknowledgement behavior.
- Whether the messages were moved to a DLQ.

Compare deployment timestamps with message processing and deletion logs.

### How would you distinguish an SQS issue from a database bottleneck?

Compare queue metrics with database metrics and application traces.

If visible messages and oldest message age increase while database latency and connection utilization also increase, the database may be the bottleneck.

If the database remains healthy but consumers are not receiving messages, investigate polling, permissions, networking, and queue configuration.

### What would you do if a DLQ contains messages that must never be lost?

Preserve the messages and their metadata.

Investigate the failure, maintain a durable record of affected event IDs, and correct the consumer before recovery.

Use controlled redrive and verify each business operation through application-level reconciliation.

For critical workflows, maintain durable business event records outside SQS so messages can be reconstructed if necessary.

## Key Takeaways

- Troubleshoot SQS by correlating CloudWatch metrics, consumer logs, queue attributes, IAM policies, and downstream dependency health.
- Duplicate delivery and visibility timeout expiration are expected distributed-system behaviors; use idempotent processing and delete messages only after durable success.
- Investigate DLQ messages before redriving, and restore downstream capacity before replaying large backlogs.
- Treat approximate queue metrics as operational indicators rather than exact business transaction counts.
- Preserve evidence during incidents, apply controlled recovery, and use post-incident reviews to improve reliability and monitoring.