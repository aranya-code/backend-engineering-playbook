# 14- Lambda Message Processing Failures

## Overview

AWS Lambda can consume messages from Amazon SQS through an event source mapping. Lambda polls the queue, retrieves messages in batches, and invokes the configured function with those messages.

This integration is commonly used for asynchronous backend workloads such as:

- Order and payment processing.
- Document ingestion and transformation.
- Background task execution.
- Event-driven microservices.
- Data synchronization.
- Notification delivery.

Lambda message processing failures occur when a function cannot successfully process one or more messages, repeatedly times out, encounters downstream dependency failures, or fails to acknowledge messages through the event source mapping.

Unlike direct Lambda asynchronous invocation, an SQS event source mapping uses queue-based polling and visibility timeout behavior. Understanding this distinction is essential when diagnosing retries, duplicate processing, message deletion, and dead-letter queue behavior.

A reliable implementation must account for:

- At-least-once message delivery.
- Batch-level invocation failures.
- Partial batch failure handling.
- Visibility timeout configuration.
- Lambda execution timeout.
- Concurrency and throttling.
- SQS redrive policies and dead-letter queues.
- Idempotent business operations.

## Understanding Lambda and SQS Integration

An event source mapping connects an SQS queue to a Lambda function.

Lambda manages the polling infrastructure. It retrieves messages from SQS and invokes the function with a batch of messages.

```mermaid
flowchart TD
    A[Producer] --> B[Amazon SQS Queue]
    B --> C[Lambda Event Source Mapping]
    C --> D[Lambda Function]
    D --> E{Processing Successful?}
    E -->|Yes| F[Lambda Deletes Messages]
    E -->|No| G[Messages Become Visible Again]
    G --> C
    F --> H[Processing Complete]
```

The event source mapping manages polling and message acknowledgement. Application code does not normally call `DeleteMessage` when using the standard Lambda SQS integration.

### Message Processing Lifecycle

The processing lifecycle is:

1. A producer sends a message to SQS.
2. The message becomes available in the queue.
3. Lambda's event source mapping polls the queue.
4. SQS returns a batch of messages and makes them temporarily invisible.
5. Lambda invokes the function with the batch.
6. The function processes the messages.
7. If processing succeeds, Lambda deletes the messages.
8. If processing fails, messages become available again after the visibility timeout, subject to retry and redrive behavior.

The event source mapping controls message retrieval and acknowledgement. The function is responsible for implementing the business operation safely.

### Lambda SQS Integration vs Direct Invocation

These invocation models have different retry and failure semantics.

| Characteristic | SQS Event Source Mapping | Direct Asynchronous Invocation |
|---|---|---|
| Trigger | Lambda polls SQS | An AWS service or application invokes Lambda asynchronously |
| Buffer | SQS queue | Lambda asynchronous invocation queue |
| Message retrieval | Event source mapping | Not applicable |
| Retry behavior | SQS visibility and redrive behavior | Lambda asynchronous retry configuration |
| Partial batch response | Supported | Not applicable in the same way |
| DLQ configuration | SQS source queue redrive policy | Lambda asynchronous failure destination or DLQ |
| Message acknowledgement | Event source mapping deletes successfully processed messages | Lambda manages asynchronous invocation state |

Do not configure Lambda asynchronous failure destinations expecting them to handle messages consumed through an SQS event source mapping. Configure the SQS queue's redrive policy instead.

## Common Causes of Lambda Message Processing Failures

### Unhandled Application Exceptions

An unhandled exception causes the Lambda invocation to fail.

For example, a function may fail because:
- A required field is missing.
- JSON parsing fails.
- A database constraint is violated.
- An external API returns an error.
- A dependency raises an unexpected exception.
- Business validation rejects the message.

Example:

```python
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        payload = json.loads(record["body"])

        order_id = payload["order_id"]

        process_order(order_id)

    return {"statusCode": 200}
```

If `process_order()` raises an exception, the invocation fails. Without partial batch response handling, messages in the batch can be retried, including messages that were already processed successfully.

**Recommended approach:**

- Validate message structure before business processing.
- Classify transient and permanent failures.
- Handle expected exceptions explicitly.
- Use idempotency for operations that may be retried.
- Configure partial batch responses when messages can fail independently.

### Lambda Function Timeout

Lambda has a configurable execution timeout. If processing exceeds this limit, the invocation is terminated.

Example:

```text
Lambda timeout:       30 seconds
Processing duration:  45 seconds

Invocation starts
       |
       v
Function processes messages
       |
       v
30 seconds elapsed
       |
       v
Lambda terminates execution
       |
       v
Batch is not acknowledged
       |
       v
Messages can be retried
```

Common causes include:

- Slow database queries.
- External API timeouts.
- Large message batches.
- Excessive sequential processing.
- Connection pool exhaustion.
- Network latency.
- Inefficient application code.

Inspect the Lambda `Duration` and `Timeout` configuration.

```bash
aws lambda get-function-configuration \
    --function-name order-processor \
    --query '{Timeout:Timeout,MemorySize:MemorySize,State:State}'
```

The function timeout should be based on measured processing duration and workload variability.

Do not simply increase the timeout without investigating the underlying bottleneck.

### Visibility Timeout Is Too Short

SQS visibility timeout determines how long received messages remain unavailable to other consumers.

If the Lambda invocation takes longer than the visibility timeout, messages may become visible again while the original invocation is still running.

This can result in duplicate processing.

AWS recommends configuring the source queue visibility timeout to at least six times the Lambda function timeout, plus the maximum batching window when one is configured.

For example:

```text
Lambda timeout:          30 seconds
Maximum batching window:  5 seconds

Minimum recommended visibility timeout:

6 × 30 + 5 = 185 seconds
```

Configure the queue accordingly:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{"VisibilityTimeout":"185"}'
```

The value is an example. Calculate the timeout using the actual function timeout and batching window.

A longer visibility timeout reduces premature redelivery but can also delay recovery from failed processing. Choose it deliberately.

### Partial Batch Processing Failures

By default, if a Lambda invocation fails while processing an SQS batch, the messages in that batch are returned for retry after their visibility timeout.

Consider a batch containing five messages:

```text
Message 1: Successful
Message 2: Successful
Message 3: Failed
Message 4: Successful
Message 5: Successful
```

Without partial batch response handling, the entire batch can be retried.

This creates unnecessary duplicate processing for messages that already succeeded.

Enable the `ReportBatchItemFailures` response type to allow the function to report only failed messages.

### Downstream Dependency Failures

Lambda consumers commonly interact with other services:

```mermaid
flowchart LR
    SQS[Amazon SQS] --> L[Lambda Function]
    L --> DB[(PostgreSQL)]
    L --> API[External REST API]
    L --> R[Redis]
    L --> S3[Amazon S3]
```

A downstream failure can prevent message processing even when Lambda and SQS are healthy.

Examples:

- PostgreSQL connection failures.
- Database connection pool exhaustion.
- External API rate limiting.
- Redis unavailability.
- S3 access-denied errors.
- KMS authorization failures.
- Network or DNS problems.

Inspect the dependency that failed rather than assuming the problem is in the event source mapping.

Use bounded retries, connection timeouts, and circuit breakers where appropriate.

### Lambda Concurrency Throttling

Lambda concurrency determines how many function invocations can execute simultaneously.

If the function reaches its concurrency limit, new invocations may be throttled.

This can happen when:

- Reserved concurrency is too low.
- Account concurrency is exhausted.
- Other functions consume available concurrency.
- The event source mapping is configured with an unsuitable concurrency limit.
- Downstream dependencies cannot support the required processing rate.

Inspect concurrency configuration:

```bash
aws lambda get-function-concurrency \
    --function-name order-processor
```

Inspect Lambda metrics:

- `ConcurrentExecutions`
- `Throttles`
- `Invocations`
- `Errors`
- `Duration`

Increasing concurrency can improve throughput, but it can also overwhelm databases and external APIs.

Set concurrency according to the capacity of the complete processing pipeline.

## Enabling Partial Batch Responses

Partial batch response handling is one of the most important reliability improvements for Lambda SQS consumers.

It allows a function to report the identifiers of messages that failed processing.

The event source mapping then retries only those messages rather than retrying the entire batch.

### Configure the Event Source Mapping

Enable `ReportBatchItemFailures`:

```bash
aws lambda update-event-source-mapping \
    --uuid "$EVENT_SOURCE_MAPPING_UUID" \
    --function-response-types ReportBatchItemFailures
```

Inspect the configuration:

```bash
aws lambda get-event-source-mapping \
    --uuid "$EVENT_SOURCE_MAPPING_UUID"
```

The `FunctionResponseTypes` property should include:

```json
[
  "ReportBatchItemFailures"
]
```

### Python Implementation

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def process_order(payload: dict) -> None:
    order_id = payload["order_id"]

    # Perform an idempotent business operation.
    persist_order_processing_result(order_id, payload)


def lambda_handler(event, context):
    batch_item_failures = []

    for record in event["Records"]:
        message_id = record["messageId"]

        try:
            payload = json.loads(record["body"])
            process_order(payload)

        except Exception:
            logger.exception(
                "Message processing failed",
                extra={"message_id": message_id},
            )

            batch_item_failures.append(
                {"itemIdentifier": message_id}
            )

    return {
        "batchItemFailures": batch_item_failures
    }
```

The `itemIdentifier` must contain the SQS message ID from the event record.

If all messages succeed, return an empty failure list:

```json
{
  "batchItemFailures": []
}
```

If one message fails, return only that message:

```json
{
  "batchItemFailures": [
    {
      "itemIdentifier": "failed-message-id"
    }
  ]
}
```

### Important Partial Batch Response Behavior

| Function behavior | Result |
|---|---|
| Returns an empty failure list | Entire batch is acknowledged |
| Reports one failed message | Only the reported message is retried |
| Reports multiple failed messages | Only the reported messages are retried |
| Throws an unhandled exception | Entire batch is treated as failed |
| Returns an invalid response | Partial batch handling may not work as intended |

Do not catch an exception and return an empty failure list. That would tell Lambda that all messages succeeded, potentially deleting messages whose business operations failed.

### FIFO Queue Considerations

For FIFO queues, message ordering must be preserved.

When processing a FIFO batch and one message fails, stop processing subsequent messages in the same ordered sequence and report the failed and unprocessed messages as failures.

This prevents later messages from being acknowledged while an earlier message in the group has failed.

For example:

```text
Message 1: Successful
Message 2: Failed
Message 3: Not processed
Message 4: Not processed

Report failures:
    Message 2
    Message 3
    Message 4
```

For FIFO workloads, process messages according to their message group ordering requirements. Do not introduce concurrent processing that violates required ordering.

## Batch Size and Batching Window

Lambda event source mappings can retrieve multiple SQS messages in one batch.

The batch size controls the maximum number of messages delivered to one function invocation.

The batching window controls how long Lambda waits to collect messages before invoking the function, subject to the configured limits.

### Batch Size Considerations

| Batch size | Advantages | Limitations |
|---|---|---|
| Small | Lower per-invocation workload and simpler failure isolation | More Lambda invocations |
| Large | Better amortization of invocation overhead | More memory use and longer processing time |
| Excessively large | Potentially higher throughput for suitable workloads | Longer execution, greater failure impact, and more downstream pressure |

SQS event source mappings support different batch size limits depending on queue type and payload constraints. Standard queues support larger configured batch sizes than FIFO queues. The total invocation payload must also remain within Lambda's payload limit.

Do not assume that the configured batch size will always be returned. The actual number of messages can be lower.

### Batching Window Considerations

A longer batching window can improve batch utilization for low-volume queues.

However, it introduces additional message latency.

Use a batching window when:
- Messages arrive gradually.
- Throughput is more important than immediate processing.
- The application benefits from bulk operations.

Use a shorter window when:
- Processing latency is important.
- Messages should be handled quickly.
- The queue receives a steady stream of messages.

The batching window is separate from the function timeout. Both must be considered when configuring visibility timeout.

## Dead-Letter Queue Configuration

A dead-letter queue isolates messages that repeatedly fail processing.

For Lambda SQS consumers, configure the redrive policy on the source SQS queue.

The message is moved to the DLQ after its receive count exceeds the configured `maxReceiveCount`.

```mermaid
flowchart TD
    A[Source SQS Queue] --> B[Lambda Event Source Mapping]
    B --> C[Lambda Function]
    C --> D{Processing Successful?}
    D -->|Yes| E[Message Deleted]
    D -->|No| F[Message Becomes Visible Again]
    F --> G{Receive Count Exceeded?}
    G -->|No| B
    G -->|Yes| H[Dead-Letter Queue]
    H --> I[Investigate and Repair]
    I --> J[Controlled Redrive]
```

Example redrive policy:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123456789012:orders-dlq",
  "maxReceiveCount": "5"
}
```

Inspect the source queue:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy
```

Important considerations:

- Configure a DLQ for the source queue.
- Select `maxReceiveCount` based on expected transient failures.
- Ensure the DLQ queue type matches the source queue type.
- Monitor DLQ message counts.
- Investigate failures before replaying messages.
- Make replay operations idempotent.

Do not assume that Lambda's asynchronous invocation DLQ configuration controls SQS event source mapping failures.

## Retry Behavior and Failure Isolation

SQS event source mappings retry messages based on queue visibility and redrive configuration.

A failed message can be received again after it becomes visible.

Without partial batch responses, a single failed record can cause all records in the batch to be retried.

With partial batch responses, only explicitly reported failures are retried.

### Transient vs Permanent Failures

Not every failure should be handled identically.

| Failure type | Example | Recommended handling |
|---|---|---|
| Transient | Temporary database connection failure | Retry with bounded backoff |
| Throttling | External API rate limit | Respect retry guidance and apply backpressure |
| Permanent validation error | Missing required business field | Record failure and allow DLQ isolation |
| Authorization error | Missing IAM or KMS permission | Fix configuration; avoid repeated blind retries |
| Dependency outage | Database unavailable | Apply controlled retries and limit concurrency |
| Duplicate event | Previously processed event | Treat idempotently and acknowledge safely |

SQS redelivery does not provide application-level exponential backoff automatically for every failure pattern. If a workload needs delayed retries, implement an explicit retry strategy using delayed messages or a separate retry queue.

Avoid repeatedly retrying permanent errors without classification.

## IAM Permissions for Lambda SQS Consumers

The Lambda execution role needs permission to interact with the source queue.

Common permissions include:

| IAM action | Purpose |
|---|---|
| `sqs:ReceiveMessage` | Retrieve messages |
| `sqs:DeleteMessage` | Delete successfully processed messages |
| `sqs:GetQueueAttributes` | Inspect queue configuration and attributes |

A typical policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:orders-queue"
    }
  ]
}
```

The Lambda service principal also needs permission to assume the execution role through its trust policy.

When using customer-managed KMS encryption for the queue, verify the required KMS permissions and key policy authorization.

The Lambda execution role is distinct from the SQS queue resource policy. Both must be evaluated where applicable.

### Inspect the Lambda Execution Role

```bash
aws lambda get-function-configuration \
    --function-name order-processor \
    --query 'Role'
```

Inspect attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name lambda-orders-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
    --role-name lambda-orders-role
```

Also investigate:
- Permissions boundaries.
- Service control policies.
- Explicit denies.
- KMS key policies.
- VPC endpoint policies, if applicable.

Do not grant broad `sqs:*` or `kms:*` permissions merely to eliminate an authorization error.

## KMS Encryption Failures

SQS queues can use server-side encryption with SQS-managed keys or customer-managed KMS keys.

When a customer-managed key is used, Lambda's execution role may require KMS permissions to consume encrypted messages.

Investigate:

- Whether the queue uses SSE-SQS or SSE-KMS.
- The configured KMS key ARN.
- Whether the key is enabled.
- Whether the execution role is authorized.
- Whether the key policy allows the required usage.
- Whether the key is in the correct Region.
- Whether grants or organizational policies restrict access.

Inspect queue encryption attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names KmsMasterKeyId SqsManagedSseEnabled
```

Inspect the KMS key:

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN"
```

Do not assume that SQS IAM permissions automatically grant KMS access. KMS authorization is a separate layer.

## Lambda Concurrency and Event Source Mapping Configuration

Lambda event source mappings use polling infrastructure to retrieve messages and invoke functions.

Concurrency controls can limit the number of simultaneous function invocations.

### Reserved Concurrency

Reserved concurrency sets the maximum concurrency available to a function and reserves that capacity from the account's concurrency pool.

It can protect downstream dependencies by preventing unlimited scaling.

However, setting it too low can cause throttling and backlog growth.

### Event Source Mapping Maximum Concurrency

SQS event source mappings can also use a maximum concurrency setting to limit the number of concurrent Lambda invocations from that mapping.

Inspect the mapping:

```bash
aws lambda get-event-source-mapping \
    --uuid "$EVENT_SOURCE_MAPPING_UUID"
```

Review:
- `BatchSize`
- `MaximumBatchingWindowInSeconds`
- `FunctionResponseTypes`
- `ScalingConfig`
- `State`
- `LastProcessingResult`

Configure maximum concurrency where workload isolation and downstream protection require it.

Do not set event source mapping concurrency higher than the function's available concurrency in a way that causes persistent throttling.

### Scaling Considerations

For Standard queues, Lambda can increase polling and invocation concurrency as message demand grows, subject to service quotas and configured limits.

FIFO queue concurrency is constrained by the number of active message groups and ordering requirements.

A large number of messages in one FIFO message group does not provide the same parallelism as messages distributed across independent groups.

## Monitoring Lambda Message Processing

Monitor both Lambda and SQS metrics.

### Lambda Metrics

| Metric | Diagnostic purpose |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Number of failed invocations |
| `Throttles` | Number of throttled invocations |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Active concurrent invocations |
| `IteratorAge` | Not the primary backlog metric for SQS event source mappings |

`IteratorAge` is commonly associated with stream-based event sources such as Kinesis and DynamoDB Streams. Do not use it as the primary SQS queue latency indicator.

### SQS Metrics

| Metric | Diagnostic purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Measures visible backlog |
| `ApproximateNumberOfMessagesNotVisible` | Measures in-flight messages |
| `ApproximateAgeOfOldestMessage` | Indicates message processing delay |
| `NumberOfMessagesReceived` | Measures message retrieval |
| `NumberOfMessagesDeleted` | Indicates successful message deletion |
| `NumberOfEmptyReceives` | Helps identify polling inefficiency |

### Lambda Event Source Mapping Metrics

Where enabled and supported, event source mapping metrics can provide additional insight into polling and processing behavior.

Useful metrics include:
- `PolledEventCount`
- `InvokedEventCount`
- `FailedInvokeEventCount`
- `DeletedEventCount`
- `FilteredOutEventCount`
- `DroppedEventCount`

Availability depends on event source mapping configuration and metric settings. Verify the supported metrics and dimensions for the deployed mapping.

### CloudWatch Logs

Inspect Lambda logs:

```bash
aws logs tail \
    /aws/lambda/order-processor \
    --since 1h \
    --follow
```

Look for:
- Unhandled exceptions.
- Timeout messages.
- Database connection errors.
- External API failures.
- JSON parsing errors.
- Permission failures.
- Memory exhaustion.
- Repeated message identifiers.

Use structured logging and include the SQS message ID in application logs.

Avoid logging full message bodies when they contain personal, financial, or otherwise sensitive information.

## Practical Python Implementation

A production-oriented Lambda consumer should validate payloads, process messages independently where appropriate, report partial failures, and use idempotent business operations.

```python
import json
import logging
from typing import Any

logger = logging.getLogger()
logger.setLevel(logging.INFO)


class PermanentMessageError(Exception):
    pass


def validate_payload(payload: dict[str, Any]) -> None:
    if not isinstance(payload, dict):
        raise PermanentMessageError("Payload must be a JSON object")

    if not payload.get("order_id"):
        raise PermanentMessageError("Missing order_id")


def process_order(payload: dict[str, Any]) -> None:
    validate_payload(payload)

    order_id = payload["order_id"]

    # The operation must be idempotent.
    persist_order_if_not_already_processed(order_id, payload)


def lambda_handler(event, context):
    failures = []

    for record in event.get("Records", []):
        message_id = record["messageId"]

        try:
            payload = json.loads(record["body"])
            process_order(payload)

            logger.info(
                "Order message processed",
                extra={"message_id": message_id},
            )

        except PermanentMessageError:
            logger.exception(
                "Permanent message validation failure",
                extra={"message_id": message_id},
            )
            failures.append(
                {"itemIdentifier": message_id}
            )

        except Exception:
            logger.exception(
                "Transient message processing failure",
                extra={"message_id": message_id},
            )
            failures.append(
                {"itemIdentifier": message_id}
            )

    return {
        "batchItemFailures": failures
    }
```

This example reports failures for both permanent and transient errors. The source queue's redrive policy eventually moves repeatedly failing messages to its DLQ.

For more sophisticated workflows, permanent failures can be routed to a dedicated quarantine workflow. Do not silently acknowledge invalid messages unless the application has durably recorded and handled the rejection.

### Important Implementation Considerations

- Enable `ReportBatchItemFailures` on the event source mapping.
- Ensure the handler returns the expected response structure.
- Use the SQS `messageId` as `itemIdentifier`.
- Make business operations idempotent.
- Avoid holding database transactions open during slow external calls.
- Set function memory and timeout based on measured workload.
- Keep message processing within the visibility timeout.
- Use bounded concurrency and protect downstream services.

For FIFO queues, stop processing subsequent messages after a failure when required to preserve message group ordering, and report failed and unprocessed messages.

## Infrastructure Configuration with Terraform

The following example configures an SQS queue, a DLQ, and a Lambda event source mapping with partial batch response support.

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-dlq"
  message_retention_seconds = 1209600
}

resource "aws_sqs_queue" "orders" {
  name                       = "orders-queue"
  visibility_timeout_seconds = 185
  message_retention_seconds  = 345600

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_lambda_function" "order_processor" {
  function_name = "order-processor"
  role          = aws_iam_role.lambda_execution.arn
  handler       = "app.lambda_handler"
  runtime       = "python3.12"
  filename      = "deployment.zip"

  timeout     = 30
  memory_size = 512
}

resource "aws_lambda_event_source_mapping" "orders" {
  event_source_arn = aws_sqs_queue.orders.arn
  function_name    = aws_lambda_function.order_processor.arn

  batch_size                         = 10
  function_response_types            = ["ReportBatchItemFailures"]
  maximum_batching_window_in_seconds = 5

  depends_on = [
    aws_iam_role_policy_attachment.lambda_sqs_access
  ]
}
```

The example assumes the Lambda execution role, its SQS permissions, and the deployment package are defined elsewhere.

The queue visibility timeout is calculated using:

```text
6 × 30-second Lambda timeout + 5-second batching window
= 185 seconds
```

Additional considerations:

- The execution role must have the required SQS permissions.
- The role trust policy must allow Lambda to assume it.
- Customer-managed KMS encryption requires separate authorization.
- The DLQ must have the same queue type as the source queue.
- The Lambda function must return partial batch failures correctly.
- Event source mapping configuration must be validated after deployment.

A successful Terraform apply does not prove that messages can be processed. Test the deployed integration with controlled messages.

## Production Troubleshooting Workflow

Use the following workflow when Lambda-triggered SQS messages repeatedly fail.

```mermaid
flowchart TD
    A[Messages Not Processing] --> B{Event Source Mapping Enabled?}
    B -->|No| C[Inspect Mapping State and Permissions]
    B -->|Yes| D{Lambda Invocations Occurring?}
    D -->|No| E[Inspect SQS Polling and IAM]
    D -->|Yes| F{Function Errors or Timeouts?}
    F -->|Yes| G[Inspect Logs and Dependencies]
    F -->|No| H{Messages Being Deleted?}
    H -->|No| I[Inspect Partial Batch Response]
    H -->|Yes| J[Verify Business Processing]
    G --> K[Check Visibility Timeout and Retries]
    I --> K
    E --> K
    C --> K
    K --> L{DLQ Receiving Messages?}
    L -->|Yes| M[Inspect Failed Payloads and Receive Counts]
    L -->|No| N[Check Queue Backlog and Concurrency]
    M --> O[Fix Root Cause and Replay Safely]
    N --> P[Adjust Capacity and Configuration]
```

Recommended investigation sequence:

1. Inspect the event source mapping state.
2. Verify the mapping references the intended queue and function.
3. Check the Lambda execution role and SQS permissions.
4. Inspect Lambda invocations, errors, throttles, and duration.
5. Review CloudWatch logs for the first failure in the processing chain.
6. Inspect visible and in-flight message counts.
7. Verify the visibility timeout against function timeout and batching window.
8. Confirm `ReportBatchItemFailures` is configured when partial failures are returned.
9. Inspect the source queue redrive policy and DLQ.
10. Verify downstream dependency health.
11. Apply a controlled fix and test with representative messages.
12. Monitor backlog age, successful deletion, and DLQ activity.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Assuming Lambda deletes messages immediately after retrieval | Messages are acknowledged through successful processing and event source mapping behavior | Understand the complete invocation and acknowledgement lifecycle |
| Processing a batch without partial failure reporting | One failed message can cause successful messages to be retried | Enable `ReportBatchItemFailures` |
| Returning an empty failure list after an exception | Lambda treats the batch as successfully processed | Report every failed message |
| Setting visibility timeout too low | Messages can become visible while processing is still active | Follow the visibility timeout recommendation |
| Increasing Lambda concurrency without checking database capacity | Can overload downstream services | Scale against end-to-end capacity |
| Confusing Lambda asynchronous DLQs with SQS DLQs | They apply to different invocation models | Configure the source queue redrive policy |
| Ignoring FIFO message group ordering | Concurrent processing can violate ordering requirements | Preserve ordering within each message group |
| Using large batches without testing memory and duration | Can increase timeout and failure impact | Tune batch size using production-like workloads |
| Retrying permanent validation failures indefinitely | Wastes processing capacity | Classify failures and use DLQ isolation |
| Assuming SQS delivery is exactly once | Duplicate messages can trigger repeated business operations | Implement idempotent processing |
| Ignoring KMS authorization | Queue IAM permissions alone may not be sufficient | Inspect both IAM and KMS key policies |
| Treating a successful Lambda invocation as proof of business success | The handler may swallow errors or incorrectly acknowledge messages | Monitor durable business outcomes |

## Security and Reliability Best Practices

### Security

- Use a dedicated Lambda execution role.
- Grant only required SQS actions on the intended queue.
- Use customer-managed KMS keys only when required by security or compliance needs.
- Review KMS key policies independently from IAM policies.
- Avoid embedding AWS credentials in function code or environment variables.
- Validate incoming message payloads.
- Do not log sensitive message contents.
- Restrict access to CloudWatch logs and DLQ messages.

### Reliability

- Enable partial batch responses for independent message processing.
- Use idempotency for all operations that may be repeated.
- Configure visibility timeout based on function timeout and batching window.
- Set an appropriate source queue redrive policy.
- Monitor DLQ activity.
- Use bounded concurrency.
- Handle downstream dependency failures explicitly.
- Test retry behavior before production deployment.

### Operational Readiness

Before deploying a Lambda SQS consumer, verify:

- [ ] Event source mapping is enabled.
- [ ] Lambda execution role has required SQS permissions.
- [ ] KMS authorization is configured when required.
- [ ] Function timeout is appropriate.
- [ ] Queue visibility timeout is sufficiently long.
- [ ] Batch size and batching window are appropriate.
- [ ] Partial batch response is enabled when implemented.
- [ ] Source queue has an appropriate redrive policy.
- [ ] DLQ monitoring and replay procedures exist.
- [ ] Business operations are idempotent.
- [ ] CloudWatch alarms cover errors, throttles, backlog, and message age.
- [ ] Downstream database and API capacity can support expected concurrency.

## Key Takeaways

- Lambda consumes SQS messages through an event source mapping that manages polling and acknowledgement; this is different from direct asynchronous Lambda invocation.
- Enable `ReportBatchItemFailures` to isolate failed messages and avoid retrying successfully processed messages in the same batch.
- Configure SQS visibility timeout to at least six times the Lambda function timeout, plus the maximum batching window, and account for processing variability.
- Use an SQS redrive policy and DLQ for repeated failures, while applying idempotency to handle at-least-once delivery.
- Diagnose failures across the event source mapping, Lambda execution role, concurrency, application code, KMS authorization, and downstream dependencies.