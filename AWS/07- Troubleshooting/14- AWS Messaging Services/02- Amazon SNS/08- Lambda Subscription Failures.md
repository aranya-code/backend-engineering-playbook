# 08- Lambda Subscription Failures

## Overview

Amazon Simple Notification Service (SNS) integrates with AWS Lambda through subscriptions. When a message is published to an SNS topic, SNS asynchronously invokes the subscribed Lambda function with the notification payload.

This integration is commonly used in event-driven backend architectures for:

- Processing business events.
- Triggering asynchronous workflows.
- Sending notifications.
- Running background jobs.
- Integrating independent microservices.
- Building serverless data-processing pipelines.

Lambda subscription failures occur when SNS cannot successfully invoke the subscribed function or when the function is invoked but fails to process the event.

These are two distinct failure categories:

1. **Invocation failures:** SNS cannot invoke Lambda because of permissions, configuration, or service-level problems.
2. **Function execution failures:** Lambda accepts the invocation, but the function returns an error, times out, or otherwise fails during execution.

The distinction matters because SNS delivery retries, Lambda asynchronous invocation retries, and Lambda destinations or dead-letter queues operate at different stages.

A successful SNS `Publish` operation does not guarantee that the Lambda function executed successfully.

## SNS-to-Lambda Architecture

SNS invokes Lambda asynchronously. The publisher does not wait for the Lambda function to finish processing.

```mermaid
flowchart TD
    A[Backend Publisher] --> B[SNS Topic]
    B --> C{Subscription Filter}
    C -->|Matches| D[SNS Lambda Integration]
    C -->|Does Not Match| E[Filtered Out]
    D --> F[Lambda Resource-Based Permission]
    F --> G[Lambda Asynchronous Invocation]
    G --> H[Lambda Function]
    H --> I{Execution Result}
    I -->|Success| J[Processing Complete]
    I -->|Failure| K[Lambda Retry Mechanism]
    K --> L{Retries Exhausted?}
    L -->|No| H
    L -->|Yes| M[Lambda DLQ or Failure Destination]
```

The important architectural detail is that SNS invokes Lambda asynchronously. Lambda accepts the event into its asynchronous invocation system and processes it separately.

The processing lifecycle is therefore:

1. The publisher sends a message to SNS.
2. SNS evaluates the subscription filter policy.
3. SNS invokes the Lambda function asynchronously.
4. Lambda accepts the event.
5. Lambda executes the handler.
6. Lambda retries eligible execution failures according to its asynchronous invocation configuration.
7. After the configured failure handling is exhausted, Lambda can route the event to a configured failure destination or dead-letter queue.

SNS delivery success and Lambda execution success are not equivalent.

## Understand the Permission Model

One of the most common causes of SNS-to-Lambda subscription failures is incorrect Lambda permissions.

SNS requires permission to invoke the Lambda function.

This permission is normally configured through the Lambda function's resource-based policy.

### Resource-based policy versus execution role

These two permission mechanisms solve different problems.

| Permission mechanism | Purpose | Principal |
|---|---|---|
| Lambda resource-based policy | Allows SNS to invoke the Lambda function | `sns.amazonaws.com` |
| Lambda execution role | Allows Lambda code to access AWS resources | IAM role assumed by Lambda |

The Lambda execution role does not grant SNS permission to invoke the function.

Similarly, granting SNS permission to invoke Lambda does not grant the function access to S3, DynamoDB, SQS, or other AWS services.

### Add SNS invocation permission

Use the AWS CLI:

```bash
aws lambda add-permission \
    --function-name process-orders \
    --statement-id AllowSNSToInvokeOrders \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

The important parameters are:

| Parameter | Purpose |
|---|---|
| `--function-name` | Target Lambda function |
| `--statement-id` | Unique identifier for the policy statement |
| `--action` | Lambda invocation action |
| `--principal` | SNS service principal |
| `--source-arn` | Restricts invocation to the intended SNS topic |

The `SourceArn` condition prevents unrelated SNS topics from invoking the function.

For production systems, avoid granting invocation permission to an unrestricted service principal without a source restriction.

### Inspect Lambda permissions

```bash
aws lambda get-policy \
    --function-name process-orders \
    --region ap-south-1
```

Example policy statement:

```json
{
  "Sid": "AllowSNSToInvokeOrders",
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:ap-south-1:123456789012:function:process-orders",
  "Condition": {
    "ArnLike": {
      "AWS:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  }
}
```

Verify:

- The principal is `sns.amazonaws.com`.
- The action includes `lambda:InvokeFunction`.
- The resource references the intended function or qualified resource.
- The source ARN matches the SNS topic.
- The permission is attached to the correct function or alias.

### Remove an incorrect permission

If a permission statement is incorrect:

```bash
aws lambda remove-permission \
    --function-name process-orders \
    --statement-id AllowSNSToInvokeOrders \
    --region ap-south-1
```

Then recreate it with the correct source ARN and statement identifier.

Do not remove permissions blindly from production functions. Inspect the policy first because other AWS services or event sources may depend on existing statements.

## Verify the SNS Subscription

A subscription can exist but still be misconfigured.

Inspect the topic subscriptions:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

A Lambda subscription should have:

```text
Protocol: lambda
Endpoint: arn:aws:lambda:ap-south-1:123456789012:function:process-orders
```

Inspect the subscription attributes:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Review:

- `Protocol`
- `Endpoint`
- `PendingConfirmation`
- `FilterPolicy`
- `FilterPolicyScope`
- `RedrivePolicy`

For Lambda subscriptions, verify that the endpoint references the correct function or qualified function ARN.

### Check whether the subscription exists

A subscription may have been created against:

- The wrong topic.
- The wrong AWS account.
- The wrong region.
- An outdated Lambda function ARN.
- An unintended Lambda alias or version.

Compare the topic and function ARNs rather than relying only on resource names.

SNS topics and Lambda functions are regional resources. An integration configured against the wrong region will not behave as expected.

## Create an SNS Lambda Subscription

Create the subscription using the AWS CLI:

```bash
aws sns subscribe \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --protocol lambda \
    --notification-endpoint arn:aws:lambda:ap-south-1:123456789012:function:process-orders \
    --region ap-south-1
```

The subscribing identity must have the required SNS subscription permissions, and the Lambda resource policy must allow SNS invocation.

For a reliable deployment, create the Lambda permission before creating the subscription.

This avoids an interval where the subscription exists but SNS does not yet have the required invocation permission.

### Verify the subscription

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Check that the endpoint ARN and protocol are correct.

## Cross-Account SNS-to-Lambda Integration

Cross-account integrations require additional attention.

Consider:

- Account A owns the SNS topic.
- Account B owns the Lambda function.

```mermaid
flowchart LR
    subgraph AccountA["AWS Account A"]
        P[Publisher]
        T[SNS Topic]
        P --> T
    end

    subgraph AccountB["AWS Account B"]
        L[Lambda Function]
        R[Lambda Resource Policy]
        R --> L
    end

    T -->|Cross-account invocation| R
```

The Lambda resource policy in Account B must allow the SNS service principal to invoke the function, restricted to the topic ARN in Account A.

Example:

```bash
aws lambda add-permission \
    --function-name process-orders \
    --statement-id AllowCrossAccountSNS \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn arn:aws:sns:ap-south-1:111111111111:orders-events \
    --region ap-south-1
```

The SNS subscription must reference the Lambda function ARN in Account B.

The identity creating the subscription must also have the necessary permissions and satisfy the applicable cross-account authorization requirements.

For cross-account integrations, verify both sides:

- SNS topic ownership and policy.
- Lambda function ownership and resource policy.
- Account IDs.
- Regions.
- Function ARN and optional qualifier.
- Subscription endpoint ARN.

Do not assume that a successful subscription creation proves that the Lambda function can be invoked.

## Lambda Function ARN and Alias Problems

Lambda functions can be invoked through:

- Unqualified function ARN.
- Version-qualified ARN.
- Alias-qualified ARN.

Example:

```text
arn:aws:lambda:ap-south-1:123456789012:function:process-orders
```

Version-qualified ARN:

```text
arn:aws:lambda:ap-south-1:123456789012:function:process-orders:12
```

Alias-qualified ARN:

```text
arn:aws:lambda:ap-south-1:123456789012:function:process-orders:production
```

A subscription targeting an alias invokes the function version associated with that alias.

This introduces additional failure possibilities:

- Permission attached to the unqualified function when the integration targets a qualified ARN.
- Alias points to an unexpected version.
- Alias points to a version with incompatible configuration.
- Deployment updates the alias before the function is ready.
- The subscription still references an older function ARN.

Inspect aliases:

```bash
aws lambda list-aliases \
    --function-name process-orders \
    --region ap-south-1
```

Inspect a specific alias:

```bash
aws lambda get-alias \
    --function-name process-orders \
    --name production \
    --region ap-south-1
```

For a qualified subscription, verify that invocation permission is configured for the intended qualified resource.

## SNS Message Filtering and Lambda Invocation

SNS filter policies determine whether a message is delivered to a particular subscription.

A Lambda function may appear to receive no events even though SNS successfully publishes messages.

The reason may be that the subscription filter excludes those messages.

### Inspect the filter policy

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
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

The message attributes must match the policy when `FilterPolicyScope` is `MessageAttributes`.

If the scope is `MessageBody`, SNS evaluates properties in the JSON message body instead.

The following differences can cause messages to be filtered out:

- Attribute name mismatch.
- Incorrect data type.
- Case-sensitive value mismatch.
- Missing required property.
- Incorrect filter policy scope.
- Incorrect nested JSON structure.

Filtered notifications are not Lambda execution failures and do not enter the Lambda failure destination or execution DLQ.

They are excluded before invocation.

### Inspect filtering metrics

Monitor SNS metrics such as:

- `NumberOfNotificationsFilteredOut`
- `NumberOfNotificationsDelivered`
- `NumberOfMessagesPublished`

Metric availability and dimensions vary by configuration. Confirm the actual metrics and dimensions for the subscription and topic.

A rising filtered-message count may be expected when filtering is intentional. Compare it with the publisher's event distribution before treating it as an incident.

## Distinguish Invocation Failures from Execution Failures

This distinction determines which service configuration and logs should be investigated.

| Failure category | Example | Primary investigation area |
|---|---|---|
| Invocation permission failure | SNS cannot invoke Lambda | Lambda resource-based policy |
| Invalid function ARN | Subscription targets an incorrect function | SNS subscription |
| Cross-account authorization failure | Resource policy does not allow the topic | Lambda policy and account configuration |
| Function execution error | Python exception | Lambda application logs |
| Function timeout | Handler exceeds configured timeout | Lambda runtime and downstream dependencies |
| Throttling | Function concurrency limit reached | Lambda concurrency configuration |
| Invalid event processing | Handler expects the wrong payload structure | Application code |
| Filtered notification | Filter policy excludes the event | SNS subscription filter policy |
| DLQ delivery failure | Failure destination cannot accept the event | Destination permissions and configuration |

SNS-to-Lambda uses asynchronous invocation. Once Lambda accepts the invocation, Lambda manages the execution and its retry behavior.

An invocation accepted by Lambda does not mean the handler completed successfully.

## Understand Lambda Asynchronous Retry Behavior

Lambda asynchronous invocation has its own retry mechanism.

For function errors, Lambda normally retries twice by default, with delays between attempts. The retry behavior can be configured using the function's asynchronous invocation settings.

Throttling and certain system errors follow different retry behavior and can be retried for longer, subject to the configured maximum event age.

Do not confuse these Lambda retries with SNS delivery retries.

### Configure asynchronous invocation settings

Inspect the current configuration:

```bash
aws lambda get-function-event-invoke-config \
    --function-name process-orders \
    --region ap-south-1
```

Configure retry attempts and maximum event age:

```bash
aws lambda put-function-event-invoke-config \
    --function-name process-orders \
    --maximum-retry-attempts 2 \
    --maximum-event-age-in-seconds 3600 \
    --region ap-south-1
```

The maximum retry attempts setting applies to function errors. The maximum event age controls how long Lambda retains an event for asynchronous processing before discarding or routing it according to the configured failure handling.

Important considerations:

- A low maximum event age can cause events to expire during prolonged outages.
- A high retry count can repeatedly execute failing code.
- Retries can create duplicate business operations.
- Long-running dependencies can increase event age.
- Retry behavior should reflect the business recovery requirements.

### Inspect asynchronous invocation configuration

```bash
aws lambda get-function-event-invoke-config \
    --function-name process-orders \
    --region ap-south-1
```

Important settings include:

| Setting | Purpose |
|---|---|
| `MaximumRetryAttempts` | Number of retries for function errors |
| `MaximumEventAgeInSeconds` | Maximum time Lambda retains an asynchronous event |
| `DestinationConfig` | Success and failure destinations |
| `LastModified` | Last configuration update |

A function can have an asynchronous invocation configuration that differs from another function in the same application. Verify the actual target function or alias.

## Lambda Dead-Letter Queues and Destinations

Lambda supports failure handling for asynchronous invocations.

Two commonly used mechanisms are:

- Lambda dead-letter queues.
- Lambda asynchronous destinations.

They are related but not interchangeable.

### Lambda dead-letter queue

A Lambda DLQ stores events that could not be successfully processed after the asynchronous invocation system exhausts its retry and event-age handling.

Supported DLQ destinations are Amazon SQS and Amazon SNS.

The DLQ contains the original event, with additional failure metadata provided through message attributes.

### Lambda asynchronous destinations

Lambda destinations provide richer invocation outcome information.

Supported destinations include:

- Amazon SQS.
- Amazon SNS.
- Amazon EventBridge.
- Another Lambda function.

A failure destination receives an invocation record containing information about the invocation, including the request payload and execution result metadata.

### Comparison

| Feature | Lambda DLQ | Lambda destination |
|---|---|---|
| Purpose | Store failed asynchronous events | Route invocation results |
| Success handling | Not supported | Supported |
| Failure handling | Supported | Supported |
| Supported targets | SQS, SNS | SQS, SNS, EventBridge, Lambda |
| Payload | Original event with failure metadata | Invocation record with request and response context |
| Operational flexibility | Basic failure storage | More detailed workflow integration |

For new event-driven architectures, destinations are often preferable when the system needs structured failure context or success routing.

Use a DLQ when a simple failure queue is sufficient or when existing operational tooling depends on it.

Do not configure both without understanding how they interact. Lambda asynchronous invocation configuration uses a single failure-handling destination configuration for a given function or qualifier.

### Configure an SQS failure destination

Example Terraform:

```hcl
resource "aws_sqs_queue" "lambda_failure_dlq" {
  name                      = "orders-lambda-failure-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_iam_role" "lambda_execution_role" {
  name = "orders-lambda-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Principal = {
          Service = "lambda.amazonaws.com"
        }

        Action = "sts:AssumeRole"
      }
    ]
  })
}

resource "aws_iam_role_policy" "lambda_failure_destination" {
  name = "lambda-failure-destination"
  role = aws_iam_role.lambda_execution_role.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"
        Action = [
          "sqs:SendMessage"
        ]
        Resource = aws_sqs_queue.lambda_failure_dlq.arn
      }
    ]
  })
}
```

Configure the Lambda asynchronous failure destination:

```hcl
resource "aws_lambda_function_event_invoke_config" "orders" {
  function_name = aws_lambda_function.orders.function_name

  maximum_retry_attempts       = 2
  maximum_event_age_in_seconds = 3600

  destination_config {
    on_failure {
      destination = aws_sqs_queue.lambda_failure_dlq.arn
    }
  }

  depends_on = [
    aws_iam_role_policy.lambda_failure_destination
  ]
}
```

The Lambda execution role needs permission to send messages to the SQS destination.

For encrypted destinations using customer-managed KMS keys, verify the relevant KMS permissions and key policy as well.

### Inspect failed events

Read messages from the DLQ:

```bash
aws sqs receive-message \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-lambda-failure-dlq \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --attribute-names All \
    --message-attribute-names All \
    --region ap-south-1
```

Inspect:

- Original SNS event.
- Lambda request identifier, when available.
- Function error information.
- Event age.
- Failure reason.
- Number of delivery attempts.

Build a controlled replay process. Do not blindly move all DLQ messages back into production because the original failure may still exist.

## Lambda Concurrency and Throttling

Lambda concurrency limits can prevent SNS notifications from being processed promptly.

This commonly occurs when:

- Reserved concurrency is too low.
- Account concurrency is exhausted.
- Another function consumes available concurrency.
- A sudden SNS traffic burst exceeds the function's processing capacity.
- Downstream dependencies slow down execution and increase concurrent invocations.

### Inspect concurrency configuration

```bash
aws lambda get-function-concurrency \
    --function-name process-orders \
    --region ap-south-1
```

Inspect account-level concurrency:

```bash
aws lambda get-account-settings \
    --region ap-south-1
```

Monitor:

- `ConcurrentExecutions`
- `Throttles`
- `Invocations`
- `Errors`
- `Duration`

### Reserved concurrency

Reserved concurrency sets the maximum concurrency available to a function and reserves that capacity from the account's regional concurrency pool.

Example:

```bash
aws lambda put-function-concurrency \
    --function-name process-orders \
    --reserved-concurrent-executions 50 \
    --region ap-south-1
```

Remove the reserved concurrency setting:

```bash
aws lambda delete-function-concurrency \
    --function-name process-orders \
    --region ap-south-1
```

Reserved concurrency can protect downstream databases by limiting the number of simultaneous executions.

However, an unnecessarily low value can create throttling and increase event age.

Choose concurrency based on:

- Expected event arrival rate.
- Average function duration.
- Downstream connection limits.
- Database capacity.
- External API rate limits.
- Required processing latency.

A useful initial estimate is:

\[
\text{Concurrency} \approx
\text{Request Rate} \times \text{Average Duration}
\]

For example, 100 events per second with an average execution duration of 0.2 seconds requires approximately 20 concurrent executions under steady-state conditions.

This is an estimate, not a capacity guarantee. Bursts, retries, duration variance, and downstream bottlenecks must also be considered.

## Lambda Execution Role Failures

A function may be invoked successfully but fail because its execution role lacks permissions.

For example, an order-processing Lambda might need to:

- Read an S3 object.
- Update a DynamoDB item.
- Write to CloudWatch Logs.
- Send a message to SQS.
- Retrieve a secret from AWS Secrets Manager.

Inspect the execution role:

```bash
aws lambda get-function-configuration \
    --function-name process-orders \
    --query 'Role' \
    --output text \
    --region ap-south-1
```

Inspect the role's attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name orders-lambda-execution-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
    --role-name orders-lambda-execution-role
```

Common errors include:

```text
AccessDeniedException
AccessDenied
ResourceNotFoundException
```

Investigate the actual AWS API operation that failed and the resource ARN involved.

Do not solve execution-role failures by granting broad permissions such as `s3:*` or `dynamodb:*`.

Use least-privilege policies scoped to the required resources and actions.

## Lambda Payload and Event Structure Problems

SNS sends Lambda an event containing the SNS notification envelope.

A typical event structure is:

```json
{
  "Records": [
    {
      "EventSource": "aws:sns",
      "EventVersion": "1.0",
      "EventSubscriptionArn": "arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id",
      "Sns": {
        "Type": "Notification",
        "MessageId": "11111111-2222-3333-4444-555555555555",
        "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
        "Subject": "Order created",
        "Message": "{\"event_id\":\"evt-1001\",\"order_id\":\"ord-9001\"}",
        "Timestamp": "2026-11-23T10:30:00.000Z",
        "MessageAttributes": {}
      }
    }
  ]
}
```

The Lambda handler receives an event with a `Records` array.

Each record contains an `Sns` object.

The original published message is stored in:

```python
record["Sns"]["Message"]
```

When the publisher sends JSON as a string, the handler must parse it separately.

### Python Lambda handler

```python
import json
import logging
from typing import Any

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event: dict[str, Any], context: Any) -> dict[str, Any]:
    records = event.get("Records", [])

    if not records:
        raise ValueError("SNS event contains no records")

    for record in records:
        if record.get("EventSource") != "aws:sns":
            raise ValueError("Unsupported event source")

        sns_data = record.get("Sns")

        if not isinstance(sns_data, dict):
            raise ValueError("Missing SNS event payload")

        message_id = sns_data.get("MessageId")
        topic_arn = sns_data.get("TopicArn")
        message = sns_data.get("Message")

        if not message_id or not topic_arn or not isinstance(message, str):
            raise ValueError("Invalid SNS notification structure")

        try:
            payload = json.loads(message)
        except json.JSONDecodeError as exc:
            logger.exception(
                "Invalid JSON in SNS message",
                extra={"message_id": message_id},
            )
            raise ValueError("SNS message is not valid JSON") from exc

        logger.info(
            "Processing SNS notification",
            extra={
                "message_id": message_id,
                "topic_arn": topic_arn,
                "event_id": payload.get("event_id"),
            },
        )

        process_order_event(payload)

    return {"status": "processed"}


def process_order_event(payload: dict[str, Any]) -> None:
    event_type = payload.get("event_type")

    if event_type != "order.created":
        logger.warning(
            "Unsupported event type",
            extra={"event_type": event_type},
        )
        raise ValueError("Unsupported event type")

    order_id = payload.get("order_id")

    if not order_id:
        raise ValueError("Missing order_id")

    # Execute the business operation using an idempotent implementation.
```

This example raises errors for invalid events so Lambda's asynchronous failure handling can take effect.

A production handler should also implement:

- Idempotency.
- Schema validation.
- Explicit event versioning.
- Structured logging.
- Bounded downstream retries.
- Appropriate timeouts.
- Durable processing state.

### Batch processing considerations

An SNS event can contain multiple records in its `Records` array.

Do not assume that every event contains exactly one record.

If processing multiple records, consider partial business failures carefully. A Lambda asynchronous invocation is considered successful when the handler returns successfully.

If one record fails after earlier records have already been processed, retrying the entire invocation can repeat those earlier operations.

Use idempotent processing or isolate records into independently retryable work items.

## Lambda Timeout and Memory Issues

A function may receive the event but fail during execution because it exceeds the configured timeout or runs out of memory.

Inspect the configuration:

```bash
aws lambda get-function-configuration \
    --function-name process-orders \
    --query '{Timeout:Timeout,MemorySize:MemorySize,Runtime:Runtime}' \
    --region ap-south-1
```

Common causes include:

- Slow database queries.
- Network timeouts.
- External API latency.
- Large payload processing.
- Excessive memory allocation.
- Cold-start overhead.
- Unbounded loops.
- Inefficient serialization.

Recommendations:

- Set explicit connection and request timeouts for downstream services.
- Use connection pooling carefully.
- Avoid unnecessary synchronous network calls.
- Keep event processing bounded.
- Measure memory and duration under realistic load.
- Increase memory only after understanding the resource bottleneck.

Increasing the Lambda timeout alone does not solve an overloaded downstream database or an unbounded processing operation.

## CloudWatch Logs and Metrics

CloudWatch is the primary starting point for diagnosing Lambda execution failures.

### Inspect Lambda logs

```bash
aws logs tail \
    /aws/lambda/process-orders \
    --since 1h \
    --follow \
    --region ap-south-1
```

Search for:

- `ERROR`
- `Task timed out`
- `AccessDeniedException`
- `ThrottlingException`
- `Runtime.ExitError`
- `Runtime.ImportModuleError`
- `Unable to import module`

A missing log stream may indicate that the function was never invoked, the execution role cannot create logs, or the function is configured to use a different log group.

### Lambda metrics

| Metric | What it indicates |
|---|---|
| `Invocations` | Number of function invocations |
| `Errors` | Failed function executions |
| `Throttles` | Invocation requests rejected due to concurrency limits |
| `Duration` | Function execution duration |
| `ConcurrentExecutions` | Simultaneous function executions |
| `AsyncEventsReceived` | Asynchronous events accepted by Lambda |
| `AsyncEventAge` | Age of events when Lambda invokes the function |
| `AsyncEventsDropped` | Events discarded from asynchronous processing |

Metric availability depends on the invocation type and configuration. Use the function's CloudWatch metrics to establish which signals are emitted.

### Interpret metrics together

| Observed pattern | Likely cause |
|---|---|
| SNS publishes increase, Lambda invocations remain zero | Subscription, filter, or invocation permission problem |
| Lambda invocations increase, errors increase | Function execution failure |
| Throttles increase | Concurrency exhaustion |
| Async event age increases | Processing backlog or repeated retries |
| Async events dropped increase | Events exhausted configured processing or age limits |
| Duration increases | Slow application code or downstream dependency |
| Filtered-out notifications increase | Filter policy excludes more events |

A single metric rarely identifies the root cause. Correlate SNS delivery metrics, Lambda metrics, CloudWatch Logs, and deployment changes.

## Terraform Configuration

Terraform should manage the SNS topic, Lambda function, invocation permission, subscription, and asynchronous failure handling as a coherent integration.

Example:

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events"
}

resource "aws_lambda_function" "orders" {
  function_name = "process-orders"
  role          = aws_iam_role.lambda_execution_role.arn

  filename         = "dist/process_orders.zip"
  source_code_hash = filebase64sha256("dist/process_orders.zip")

  handler = "app.lambda_handler"
  runtime = "python3.12"

  timeout     = 30
  memory_size = 512
}

resource "aws_lambda_permission" "allow_sns" {
  statement_id  = "AllowSNSInvokeOrders"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.orders.function_name
  principal     = "sns.amazonaws.com"
  source_arn    = aws_sns_topic.orders.arn
}

resource "aws_sns_topic_subscription" "orders_lambda" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "lambda"
  endpoint  = aws_lambda_function.orders.arn

  depends_on = [
    aws_lambda_permission.allow_sns
  ]
}

resource "aws_sqs_queue" "orders_failure_dlq" {
  name                      = "orders-lambda-failure-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_iam_role_policy" "allow_failure_destination" {
  name = "allow-lambda-failure-destination"
  role = aws_iam_role.lambda_execution_role.id

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"
        Action = [
          "sqs:SendMessage"
        ]
        Resource = aws_sqs_queue.orders_failure_dlq.arn
      }
    ]
  })
}

resource "aws_lambda_function_event_invoke_config" "orders" {
  function_name = aws_lambda_function.orders.function_name

  maximum_retry_attempts       = 2
  maximum_event_age_in_seconds = 3600

  destination_config {
    on_failure {
      destination = aws_sqs_queue.orders_failure_dlq.arn
    }
  }

  depends_on = [
    aws_iam_role_policy.allow_failure_destination
  ]
}
```

This example assumes that `aws_iam_role.lambda_execution_role` is defined elsewhere with the required Lambda trust policy and basic execution permissions.

Important deployment considerations:

- Create invocation permission before the SNS subscription.
- Use the exact function ARN intended by the subscription.
- Add an explicit dependency when Terraform cannot infer the permission ordering.
- Scope invocation permission to the intended topic ARN.
- Grant the execution role permission to publish to the failure destination.
- Configure KMS permissions if the destination uses a customer-managed key.
- Avoid replacing the Lambda function or topic unnecessarily.
- Test the complete integration after deployment.

Terraform apply success does not prove that the function can process events successfully. Perform an end-to-end publish test.

## Production Reliability and Operational Design

A production SNS-to-Lambda integration should be designed around asynchronous delivery, duplicate events, downstream failures, and recoverability.

### Recommended architecture

```mermaid
flowchart TD
    A[Backend Service] --> B[SNS Topic]
    B --> C[Subscription Filter]
    C --> D[Lambda Function]
    D --> E[Validate Event]
    E --> F[Idempotency Check]
    F --> G[Business Processing]
    G --> H{Processing Result}
    H -->|Success| I[Complete]
    H -->|Failure| J[Lambda Retry]
    J --> K{Retry Exhausted?}
    K -->|No| D
    K -->|Yes| L[Failure Destination]
    L --> M[SQS DLQ]
    M --> N[Alert and Controlled Replay]
```

### Idempotency

SNS and Lambda asynchronous processing can result in repeated executions.

Use a stable event identifier and persist processing state.

A common PostgreSQL design is:

```sql
CREATE TABLE event_processing (
    event_id VARCHAR(128) PRIMARY KEY,
    event_type VARCHAR(128) NOT NULL,
    status VARCHAR(32) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ
);
```

The event claim and business operation should be transactionally coordinated when both use the same database.

For external side effects, use downstream idempotency keys or an outbox-based workflow.

### Event versioning

SNS messages are contracts between independently deployed services.

Include fields such as:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "event_version": 1,
  "occurred_at": "2026-11-23T10:30:00Z",
  "order_id": "ord-9001"
}
```

Version the event schema deliberately.

A Lambda deployment should remain compatible with messages published by older service versions during rolling deployments and replay operations.

### Disaster recovery

For important business events:

- Retain failure destination messages long enough for operational recovery.
- Monitor event age and DLQ depth.
- Maintain a documented replay procedure.
- Preserve event IDs and original payloads.
- Test recovery in a non-production environment.
- Consider regional recovery requirements.
- Avoid assuming that an SNS topic automatically provides cross-region disaster recovery.

If cross-region resilience is required, design explicit replication, failover, and consumer recovery mechanisms.

## Troubleshooting Decision Matrix

| Symptom | Most likely cause | First action |
|---|---|---|
| Subscription exists but function receives nothing | Missing permission or filter mismatch | Inspect Lambda policy and subscription filter |
| SNS reports invocation failures | Lambda invocation authorization or target problem | Inspect Lambda resource policy |
| Lambda invocation count remains zero | Subscription, filter, or invocation issue | Compare SNS and Lambda metrics |
| Lambda logs show `AccessDeniedException` | Execution role lacks permission | Inspect the failing AWS API action |
| Lambda logs show timeout | Slow processing or dependency | Inspect duration and downstream latency |
| Lambda throttles increase | Concurrency exhaustion | Review reserved and account concurrency |
| Async event age increases | Processing backlog | Inspect function duration and concurrency |
| Messages reach failure destination | Lambda exhausted asynchronous processing | Inspect failure records and execution logs |
| Only some messages are processed | Filter policy or event validation issue | Compare event attributes and payload schema |
| Function processes duplicate events | Retry or repeated publication | Implement idempotency |
| Alias receives unexpected behavior | Incorrect alias target or permission | Inspect alias version and qualified policy |

## Common Mistakes and Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Adding permission to the execution role instead of the Lambda resource policy | SNS still cannot invoke the function | Add an SNS invocation permission |
| Using an unrestricted SNS principal | Unrelated topics may gain invocation access | Restrict with `SourceArn` |
| Assuming successful publish means successful processing | SNS accepts the message independently of Lambda execution | Monitor SNS and Lambda separately |
| Confusing SNS retries with Lambda retries | Troubleshooting targets the wrong failure stage | Identify whether Lambda accepted the invocation |
| Ignoring subscription filters | Valid messages may be excluded before invocation | Inspect filter policy and scope |
| Using the wrong function ARN | Subscription targets the wrong resource or alias | Verify exact function ARN |
| Ignoring cross-account permissions | Subscription creation may not establish valid invocation authorization | Inspect both account configurations |
| Setting reserved concurrency too low | Lambda throttles and event age increases | Capacity-plan concurrency |
| Returning success from a handler after partial processing | Lambda considers the invocation successful | Raise failures or persist retryable work |
| Not implementing idempotency | Retries can repeat business operations | Use stable event IDs and durable deduplication |
| Assuming a Lambda DLQ captures SNS filtering | Filtered events never reach Lambda | Monitor SNS filtering separately |
| Replaying all failed events without inspection | Persistent failures can create another backlog | Fix root causes and replay in controlled batches |
| Granting broad execution permissions | Increases the impact of a compromised function | Apply least-privilege IAM policies |
| Treating Terraform apply as an integration test | Infrastructure creation does not prove runtime behavior | Publish a test event and verify processing |

## Key Takeaways

- SNS requires a Lambda resource-based permission to invoke a function; the Lambda execution role serves a different purpose.
- Distinguish SNS invocation failures from Lambda execution failures because their retry and failure-handling mechanisms operate at different stages.
- Inspect subscription configuration, filter policies, function ARNs, aliases, and cross-account permissions when messages do not reach Lambda.
- Configure Lambda asynchronous retries and a failure destination or DLQ, and monitor event age, throttling, errors, and dropped events.
- Build idempotent handlers that validate event schemas, tolerate duplicate executions, and make business processing recoverable.