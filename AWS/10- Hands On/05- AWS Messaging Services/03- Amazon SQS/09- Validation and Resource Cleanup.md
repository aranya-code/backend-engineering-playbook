# 09- Validation and Resource Cleanup

## Overview

Validation and resource cleanup are essential parts of an Amazon SQS hands-on project lifecycle. Validation confirms that queues, policies, permissions, message flows, and failure-handling mechanisms behave as expected. Resource cleanup removes temporary AWS resources after testing to prevent unnecessary costs, security exposure, and resource sprawl.

A reliable SQS validation workflow should verify more than whether a queue was created successfully. It should test the complete message lifecycle:

- Queue creation and configuration
- Producer permissions and message publishing
- Consumer permissions and message retrieval
- Message deletion and visibility behavior
- Dead-letter queue (DLQ) handling
- Encryption and resource policies
- Monitoring and operational metrics
- Cleanup of queues, subscriptions, IAM policies, and supporting resources

Validation and cleanup should be repeatable, automated where possible, and safe to execute in shared AWS environments.

## Validation Architecture

An SQS validation workflow should exercise both the control plane and the data plane.

- **Control plane:** Queue configuration, attributes, IAM policies, resource policies, encryption, redrive configuration, and monitoring.
- **Data plane:** Message publishing, receiving, processing, visibility timeout, deletion, and dead-letter handling.

```mermaid
flowchart TD
    A[Start Validation] --> B[Validate AWS Identity and Region]
    B --> C[Validate Queue Configuration]
    C --> D[Validate IAM and Resource Policies]
    D --> E[Validate Encryption]
    E --> F[Publish Test Message]
    F --> G[Receive Test Message]
    G --> H[Validate Message Payload]
    H --> I[Delete Test Message]
    I --> J[Validate DLQ Behavior]
    J --> K[Validate Monitoring]
    K --> L[Generate Validation Report]
    L --> M{Cleanup Required?}
    M -->|Yes| N[Delete Temporary Resources]
    M -->|No| O[Retain Resources]
    N --> P[Verify Cleanup]
    O --> Q[End]
    P --> Q
```

## Prerequisites

Install and configure AWS CLI and Boto3.

```bash
aws --version
python --version
```

Install the Python dependencies:

```bash
pip install boto3 pytest python-dotenv
```

Configure an AWS profile:

```bash
aws configure --profile sqs-lab
```

Verify the active identity:

```bash
aws sts get-caller-identity --profile sqs-lab
```

Set the Region:

```bash
aws configure set region ap-south-1 --profile sqs-lab
```

Use an isolated AWS account or dedicated lab environment for destructive validation and cleanup operations.

## Define the Validation Scope

Before running validation, identify the resources owned by the project.

Example resource inventory:

| Resource | Example name | Validation purpose |
|---|---|---|
| Standard queue | `orders-validation-queue` | Message publishing and consumption |
| Dead-letter queue | `orders-validation-dlq` | Failed-message handling |
| IAM role | `sqs-validation-role` | Producer and consumer permissions |
| KMS key | Customer-managed key | Encryption validation |
| CloudWatch alarm | `sqs-validation-alarm` | Operational monitoring |
| CloudWatch dashboard | `sqs-validation-dashboard` | Metrics visibility |

Use environment-specific naming to avoid collisions.

```text
sqs-lab-dev-orders-queue
sqs-lab-dev-orders-dlq
sqs-lab-dev-validation-role
```

For automated environments, maintain a resource manifest containing:

- AWS account ID
- AWS Region
- Resource ARN
- Resource name
- Environment
- Creation timestamp
- Ownership or project identifier
- Cleanup eligibility

Do not identify resources for deletion solely by broad name patterns in shared accounts.

## Validate AWS Identity and Configuration

Confirm that the CLI is using the expected account, profile, and Region.

```bash
aws sts get-caller-identity \
    --profile sqs-lab
```

Inspect the active configuration:

```bash
aws configure list \
    --profile sqs-lab
```

Check the configured Region:

```bash
aws configure get region \
    --profile sqs-lab
```

The expected account ID and Region should be checked before any destructive operation.

A useful preflight check is to compare the current account ID with an explicitly configured expected value.

```bash
export AWS_PROFILE=sqs-lab
export AWS_REGION=ap-south-1
export EXPECTED_AWS_ACCOUNT_ID=123456789012
```

Retrieve the account ID:

```bash
aws sts get-caller-identity \
    --query Account \
    --output text
```

Never assume that a configured profile points to the intended account. Credential sources can change because of environment variables, role assumption, or shared configuration.

## Validate Queue Existence and Configuration

### List queues

```bash
aws sqs list-queues \
    --profile sqs-lab \
    --region ap-south-1
```

Filter by queue name:

```bash
aws sqs list-queues \
    --queue-name-prefix sqs-lab-dev \
    --profile sqs-lab \
    --region ap-south-1
```

### Retrieve a queue URL

```bash
aws sqs get-queue-url \
    --queue-name sqs-lab-dev-orders-queue \
    --profile sqs-lab \
    --region ap-south-1
```

Store the URL:

```bash
QUEUE_URL=$(aws sqs get-queue-url \
    --queue-name sqs-lab-dev-orders-queue \
    --query QueueUrl \
    --output text \
    --profile sqs-lab \
    --region ap-south-1)
```

### Inspect queue attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --profile sqs-lab \
    --region ap-south-1
```

Important attributes include:

| Attribute | Validation purpose |
|---|---|
| `VisibilityTimeout` | Confirm the processing visibility window |
| `MessageRetentionPeriod` | Confirm message retention |
| `ReceiveMessageWaitTimeSeconds` | Confirm long-polling configuration |
| `MaximumMessageSize` | Confirm payload-size limit |
| `DelaySeconds` | Confirm delivery delay |
| `RedrivePolicy` | Verify DLQ configuration |
| `KmsMasterKeyId` | Verify customer-managed KMS encryption |
| `SqsManagedSseEnabled` | Verify SQS-managed encryption |
| `FifoQueue` | Verify queue type |
| `ContentBasedDeduplication` | Verify FIFO deduplication configuration |

A successful `get-queue-attributes` response confirms that the queue is accessible, but it does not prove that its configuration matches the application's requirements.

### Validate required attributes

Use a small validation script to compare actual attributes with expected values.

```python
import json
import os

import boto3


session = boto3.Session(
    profile_name=os.getenv("AWS_PROFILE", "sqs-lab"),
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)

sqs = session.client("sqs")

queue_url = os.environ["SQS_QUEUE_URL"]

response = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=["All"],
)

attributes = response["Attributes"]

expected = {
    "VisibilityTimeout": "60",
    "ReceiveMessageWaitTimeSeconds": "20",
}

errors = []

for attribute, expected_value in expected.items():
    actual_value = attributes.get(attribute)

    if actual_value != expected_value:
        errors.append(
            f"{attribute}: expected={expected_value}, actual={actual_value}"
        )

if errors:
    raise AssertionError(
        "Queue configuration validation failed:\n"
        + "\n".join(errors)
    )

print(
    json.dumps(
        {
            "queue_url": queue_url,
            "validation": "passed",
            "checked_attributes": expected,
        },
        indent=2,
    )
)
```

Use environment variables for queue URLs and other deployment-specific values rather than embedding them in source code.

## Validate IAM Permissions

SQS access is controlled through IAM identity policies, queue resource policies, and, where applicable, AWS KMS key policies.

A producer generally needs:

- `sqs:SendMessage`

A consumer generally needs:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`

A consumer that resolves queue URLs dynamically may also need:

- `sqs:GetQueueUrl`

Administrative operations such as queue deletion require additional permissions and should be separated from application permissions.

### Inspect queue resource policies

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names Policy \
    --profile sqs-lab \
    --region ap-south-1
```

Validate that the policy:

- Grants access only to intended principals.
- Restricts cross-account access where applicable.
- Does not unintentionally allow public access.
- Uses appropriate conditions for service integrations.
- Does not grant destructive actions to application roles.

### Validate IAM policies

Inspect the role:

```bash
aws iam get-role \
    --role-name sqs-validation-role \
    --profile sqs-lab
```

List attached managed policies:

```bash
aws iam list-attached-role-policies \
    --role-name sqs-validation-role \
    --profile sqs-lab
```

List inline policies:

```bash
aws iam list-role-policies \
    --role-name sqs-validation-role \
    --profile sqs-lab
```

For a role with a customer-managed policy, inspect the policy document:

```bash
aws iam get-policy \
    --policy-arn arn:aws:iam::123456789012:policy/sqs-validation-policy \
    --profile sqs-lab
```

Retrieve the default policy version:

```bash
aws iam get-policy-version \
    --policy-arn arn:aws:iam::123456789012:policy/sqs-validation-policy \
    --version-id v1 \
    --profile sqs-lab
```

Use IAM policy simulation to evaluate permissions:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:role/sqs-validation-role \
    --action-names sqs:SendMessage sqs:ReceiveMessage sqs:DeleteMessage \
    --resource-arns "$QUEUE_ARN" \
    --profile sqs-lab
```

Policy simulation is useful, but it does not fully reproduce every runtime authorization condition. Validate actual operations using the intended role as well.

## Validate Message Publishing

Publish a test message:

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{
        "event_id": "validation-001",
        "event_type": "order.created",
        "order_id": "ORD-1001"
    }' \
    --profile sqs-lab \
    --region ap-south-1
```

A successful response contains a `MessageId`.

For FIFO queues, provide a message group ID:

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{"event_id":"validation-002"}' \
    --message-group-id orders \
    --message-deduplication-id validation-002 \
    --profile sqs-lab \
    --region ap-south-1
```

For FIFO queues with content-based deduplication enabled, an explicit deduplication ID can be omitted. Otherwise, provide one.

### Validate message attributes

```bash
aws sqs send-message \
    --queue-url "$QUEUE_URL" \
    --message-body '{"event_id":"validation-003"}' \
    --message-attributes '{
        "event_type": {
            "DataType": "String",
            "StringValue": "order.created"
        },
        "source": {
            "DataType": "String",
            "StringValue": "validation-suite"
        }
    }' \
    --profile sqs-lab \
    --region ap-south-1
```

Message attributes should be validated separately from the message body. They are useful for routing, filtering, and metadata propagation.

## Validate Message Consumption

Receive a message using long polling:

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --visibility-timeout 60 \
    --attribute-names All \
    --message-attribute-names All \
    --profile sqs-lab \
    --region ap-south-1
```

Verify:

- The message body is valid JSON if the application expects JSON.
- Required event fields exist.
- Message attributes contain expected values.
- The message ID is present.
- The receipt handle is returned.
- The receive count is consistent with the test scenario.

The receipt handle is required for deletion. It is not interchangeable with the message ID.

### Delete a successfully processed message

```bash
aws sqs delete-message \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "RECEIPT_HANDLE_FROM_RECEIVE_MESSAGE" \
    --profile sqs-lab \
    --region ap-south-1
```

The receipt handle changes when a message is received again. Always use the receipt handle from the most recent receive operation.

### Verify visibility timeout behavior

A received message becomes temporarily invisible to other consumers. If it is not deleted before the visibility timeout expires, it can become visible again.

Test this behavior in an isolated queue:

1. Publish a test message.
2. Receive it with a short visibility timeout.
3. Do not delete it.
4. Wait for the timeout.
5. Receive again.
6. Confirm that the message can be delivered again.

This validates the queue's retry behavior and reinforces the need for idempotent consumers.

Do not use a production queue for destructive visibility-timeout tests.

## Validate Dead-Letter Queue Configuration

A DLQ captures messages that repeatedly fail processing.

Inspect the source queue's redrive policy:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --profile sqs-lab \
    --region ap-south-1
```

Example redrive policy:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:sqs-lab-dev-orders-dlq",
  "maxReceiveCount": "5"
}
```

Validate the following:

- The DLQ exists.
- The source queue references the correct DLQ ARN.
- The `maxReceiveCount` value matches the retry policy.
- The DLQ type is compatible with the source queue type.
- The DLQ retention period is appropriate.
- The consumer and operator roles have only the permissions they need.

### Test redrive behavior

Use a dedicated test queue configured with a low `maxReceiveCount`.

1. Publish a deliberately invalid test message.
2. Receive it repeatedly without deleting it.
3. Allow the visibility timeout to expire between receives.
4. Confirm that the message is moved to the DLQ after the configured receive threshold.
5. Inspect the message in the DLQ.
6. Verify that the original payload and relevant message attributes are preserved.

Read the DLQ:

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --attribute-names All \
    --message-attribute-names All \
    --profile sqs-lab \
    --region ap-south-1
```

Do not assume that moving a message to a DLQ means the underlying problem has been resolved. DLQ processing should include alerting, diagnosis, controlled redrive, and permanent rejection where appropriate.

## Validate Encryption

SQS supports server-side encryption using SQS-managed encryption or AWS KMS keys.

Inspect encryption attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names SqsManagedSseEnabled KmsMasterKeyId KmsDataKeyReusePeriodSeconds \
    --profile sqs-lab \
    --region ap-south-1
```

Validate that:

- The expected encryption mode is enabled.
- The correct KMS key is configured when using customer-managed encryption.
- Producer and consumer roles have the required KMS permissions.
- The KMS key policy permits the intended usage.
- Key rotation and key lifecycle policies meet organizational requirements.

For customer-managed keys, SQS may require permissions such as `kms:GenerateDataKey` and `kms:Decrypt`, depending on the operation and integration.

A queue can be correctly configured for SSE-KMS while message publishing still fails because the producer's authorization path does not permit key usage.

## Validate CloudWatch Monitoring

SQS publishes queue metrics to CloudWatch.

Inspect available metrics:

```bash
aws cloudwatch list-metrics \
    --namespace AWS/SQS \
    --dimensions Name=QueueName,Value=sqs-lab-dev-orders-queue \
    --profile sqs-lab \
    --region ap-south-1
```

Important metrics include:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before becoming visible |
| `NumberOfMessagesSent` | Messages published |
| `NumberOfMessagesReceived` | Messages received |
| `NumberOfMessagesDeleted` | Messages deleted |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest available message |

These metrics are operational indicators, not exact transactional counters. SQS queue counts are approximate and may take time to reflect recent activity.

### Retrieve queue metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=sqs-lab-dev-orders-queue \
    --start-time 2026-11-22T00:00:00Z \
    --end-time 2026-11-23T00:00:00Z \
    --period 300 \
    --statistics Average Maximum \
    --profile sqs-lab \
    --region ap-south-1
```

Use a time range appropriate to the validation run.

### Validate alarm configuration

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix sqs-lab \
    --profile sqs-lab \
    --region ap-south-1
```

Check that alarms exist for operational conditions such as:

- Growing visible-message backlog
- Increasing age of the oldest message
- DLQ messages becoming visible
- Sustained consumer processing delays
- Unexpected queue activity

A metric existing in CloudWatch does not prove that the application is healthy. Correlate queue metrics with consumer logs, processing latency, database failures, and application-level success rates.

## Automate Validation with Python

A reusable validation script should:

- Resolve the queue URL.
- Check required queue attributes.
- Publish a uniquely identifiable test message.
- Receive the message.
- Validate the payload.
- Delete the message using its receipt handle.
- Report failures with actionable context.

The following implementation validates a Standard queue.

```python
import json
import os
import time
import uuid

import boto3
from botocore.config import Config


AWS_PROFILE = os.getenv("AWS_PROFILE", "sqs-lab")
AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
QUEUE_NAME = os.environ["SQS_QUEUE_NAME"]

session = boto3.Session(
    profile_name=AWS_PROFILE,
    region_name=AWS_REGION,
)

sqs = session.client(
    "sqs",
    config=Config(
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
        connect_timeout=5,
        read_timeout=30,
    ),
)


def validate_queue_configuration(queue_url: str) -> None:
    response = sqs.get_queue_attributes(
        QueueUrl=queue_url,
        AttributeNames=["All"],
    )

    attributes = response["Attributes"]

    required = {
        "ReceiveMessageWaitTimeSeconds": "20",
    }

    for name, expected in required.items():
        actual = attributes.get(name)

        if actual != expected:
            raise AssertionError(
                f"{name} mismatch: expected={expected}, actual={actual}"
            )


def validate_message_flow(queue_url: str) -> None:
    event_id = str(uuid.uuid4())

    payload = {
        "event_id": event_id,
        "event_type": "validation.message",
        "created_at": int(time.time()),
    }

    send_response = sqs.send_message(
        QueueUrl=queue_url,
        MessageBody=json.dumps(payload),
    )

    if not send_response.get("MessageId"):
        raise AssertionError("SQS did not return a MessageId")

    deadline = time.monotonic() + 60

    while time.monotonic() < deadline:
        response = sqs.receive_message(
            QueueUrl=queue_url,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=10,
            VisibilityTimeout=60,
            AttributeNames=["All"],
        )

        for message in response.get("Messages", []):
            body = json.loads(message["Body"])

            if body.get("event_id") != event_id:
                continue

            receipt_handle = message["ReceiptHandle"]

            sqs.delete_message(
                QueueUrl=queue_url,
                ReceiptHandle=receipt_handle,
            )

            return

    raise TimeoutError(
        f"Test message {event_id} was not received before the deadline"
    )


def main() -> None:
    queue = sqs.get_queue_url(QueueName=QUEUE_NAME)
    queue_url = queue["QueueUrl"]

    validate_queue_configuration(queue_url)
    validate_message_flow(queue_url)

    print(
        json.dumps(
            {
                "queue": QUEUE_NAME,
                "status": "passed",
            },
            indent=2,
        )
    )


if __name__ == "__main__":
    main()
```

This script is intended for a dedicated validation queue. It receives batches of messages and ignores messages with unrelated event IDs. Do not run it against a shared production queue because receiving unrelated messages temporarily changes their visibility and can interfere with other consumers.

For production-grade validation, use a dedicated queue, dependency injection, structured logging, and a test-run identifier.

## Add Automated Tests with Pytest

Automated tests should validate both successful operations and expected failures.

Example project structure:

```text
sqs_validation/
├── __init__.py
├── validator.py
└── tests/
    ├── __init__.py
    └── test_validator.py
```

Example test:

```python
from unittest.mock import Mock

import pytest

from sqs_validation.validator import validate_queue_attributes


def test_queue_attributes_match_expected_configuration():
    sqs = Mock()

    sqs.get_queue_attributes.return_value = {
        "Attributes": {
            "VisibilityTimeout": "60",
            "ReceiveMessageWaitTimeSeconds": "20",
        }
    }

    validate_queue_attributes(
        sqs,
        queue_url="https://sqs.ap-south-1.amazonaws.com/123456789012/test",
        expected={
            "VisibilityTimeout": "60",
            "ReceiveMessageWaitTimeSeconds": "20",
        },
    )

    sqs.get_queue_attributes.assert_called_once()


def test_queue_attribute_mismatch_raises():
    sqs = Mock()

    sqs.get_queue_attributes.return_value = {
        "Attributes": {
            "VisibilityTimeout": "30",
        }
    }

    with pytest.raises(AssertionError):
        validate_queue_attributes(
            sqs,
            queue_url="https://sqs.ap-south-1.amazonaws.com/123456789012/test",
            expected={
                "VisibilityTimeout": "60",
            },
        )
```

The validator implementation:

```python
def validate_queue_attributes(
    sqs,
    queue_url: str,
    expected: dict[str, str],
) -> None:
    response = sqs.get_queue_attributes(
        QueueUrl=queue_url,
        AttributeNames=list(expected),
    )

    actual_attributes = response["Attributes"]

    mismatches = {
        name: {
            "expected": expected_value,
            "actual": actual_attributes.get(name),
        }
        for name, expected_value in expected.items()
        if actual_attributes.get(name) != expected_value
    }

    if mismatches:
        raise AssertionError(
            f"Queue configuration mismatch: {mismatches}"
        )
```

Run tests:

```bash
pytest -v
```

For integration tests, use a dedicated AWS test account or LocalStack where appropriate. LocalStack is useful for fast feedback, but it should not replace validation against AWS for IAM, KMS, service integrations, and other AWS-specific behavior.

## Resource Cleanup Strategy

Cleanup should remove only resources that are owned by the validation environment.

A typical cleanup sequence is:

1. Stop producers and consumers.
2. Stop scheduled jobs and test workers.
3. Confirm that no required messages remain.
4. Delete temporary queue subscriptions.
5. Delete source and dead-letter queues.
6. Delete temporary CloudWatch alarms and dashboards.
7. Detach and delete project-specific IAM policies and roles.
8. Delete customer-managed KMS keys only when explicitly approved and safe.
9. Verify that temporary resources have been removed.

The sequence matters. For example, an IAM role should not be deleted before dependent resources or services have been cleaned up. A KMS key should not be scheduled for deletion while it is still required by retained resources.

```mermaid
flowchart TD
    A[Start Cleanup] --> B[Stop Producers and Consumers]
    B --> C[Inspect Queue Backlog]
    C --> D{Messages Must Be Retained?}
    D -->|Yes| E[Export or Preserve Required Data]
    D -->|No| F[Continue Cleanup]
    E --> F
    F --> G[Delete Subscriptions]
    G --> H[Delete Source and DLQ Queues]
    H --> I[Delete Alarms and Dashboards]
    I --> J[Remove IAM Attachments and Roles]
    J --> K{Dedicated KMS Key?}
    K -->|Yes, Approved| L[Schedule Key Deletion]
    K -->|No| M[Retain Shared Key]
    L --> N[Verify Resource Removal]
    M --> N
    N --> O[End]
```

## Inspect Resources Before Cleanup

### Inspect queues

```bash
aws sqs list-queues \
    --queue-name-prefix sqs-lab-dev \
    --profile sqs-lab \
    --region ap-south-1
```

### Inspect subscriptions

If SNS is used to publish messages to SQS:

```bash
aws sns list-subscriptions \
    --profile sqs-lab \
    --region ap-south-1
```

Inspect a specific subscription:

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --profile sqs-lab \
    --region ap-south-1
```

### Inspect CloudWatch alarms

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix sqs-lab \
    --profile sqs-lab \
    --region ap-south-1
```

### Inspect IAM roles

```bash
aws iam list-roles \
    --path-prefix /sqs-lab/
```

IAM is a global service. Do not assume that changing the AWS Region changes the IAM resource inventory.

### Inspect KMS keys

```bash
aws kms list-aliases \
    --profile sqs-lab \
    --region ap-south-1
```

KMS aliases are useful for identifying keys, but a key should be deleted only after verifying its dependencies and ownership.

## Delete SQS Queues

Deleting a queue is destructive. Messages stored in the queue are permanently lost.

Delete the source queue:

```bash
aws sqs delete-queue \
    --queue-url "$QUEUE_URL" \
    --profile sqs-lab \
    --region ap-south-1
```

Delete the DLQ separately:

```bash
aws sqs delete-queue \
    --queue-url "$DLQ_URL" \
    --profile sqs-lab \
    --region ap-south-1
```

Important considerations:

- Deleting a queue deletes its messages.
- Queue deletion can take time to become fully effective.
- Recreating a queue with the same name immediately after deletion can fail.
- A queue URL should not be treated as valid after deletion.
- Deleting a source queue does not automatically delete its DLQ.
- Queue deletion does not remove associated IAM roles, CloudWatch alarms, or KMS keys.

SQS may return an error if a queue is deleted and recreated too quickly. Allow the service's deletion propagation interval before reusing the same queue name.

## Purge Messages Instead of Deleting the Queue

Sometimes the queue configuration must be retained while test messages are removed.

Use `purge-queue`:

```bash
aws sqs purge-queue \
    --queue-url "$QUEUE_URL" \
    --profile sqs-lab \
    --region ap-south-1
```

Purge removes all messages from the queue, including messages currently in flight. It does not delete the queue or its configuration.

Important limitations:

- Purging is irreversible.
- SQS restricts how frequently a queue can be purged.
- Purge completion is not instantaneous.
- Messages sent shortly before or during a purge can also be removed.
- Purge is not a selective message-deletion operation.

Use purge only when the entire queue is dedicated to the test or when an explicit operational approval has been obtained.

## Delete SNS Subscriptions and Topics

If an SNS topic publishes to an SQS queue, remove the subscription before deleting the topic.

Delete the subscription:

```bash
aws sns unsubscribe \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --profile sqs-lab \
    --region ap-south-1
```

Delete the SNS topic when it is owned by the validation environment:

```bash
aws sns delete-topic \
    --topic-arn "$TOPIC_ARN" \
    --profile sqs-lab \
    --region ap-south-1
```

Do not delete shared SNS topics used by other applications.

## Delete CloudWatch Alarms and Dashboards

Delete temporary alarms:

```bash
aws cloudwatch delete-alarms \
    --alarm-names sqs-lab-dev-visible-messages-alarm \
    sqs-lab-dev-dlq-alarm \
    --profile sqs-lab \
    --region ap-south-1
```

Delete a temporary dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names sqs-lab-dev-dashboard \
    --profile sqs-lab \
    --region ap-south-1
```

Delete only alarms and dashboards created for the validation environment. CloudWatch dashboards and alarms may contain shared operational monitoring configurations.

## Delete IAM Resources

IAM resources should be removed in dependency order.

For a project-specific role:

1. Remove attached managed policies.
2. Delete inline policies.
3. Remove instance-profile associations if applicable.
4. Delete the role.

List attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name sqs-validation-role
```

Detach a managed policy:

```bash
aws iam detach-role-policy \
    --role-name sqs-validation-role \
    --policy-arn arn:aws:iam::123456789012:policy/sqs-validation-policy
```

List inline policies:

```bash
aws iam list-role-policies \
    --role-name sqs-validation-role
```

Delete an inline policy:

```bash
aws iam delete-role-policy \
    --role-name sqs-validation-role \
    --policy-name sqs-validation-inline-policy
```

Delete the role:

```bash
aws iam delete-role \
    --role-name sqs-validation-role
```

Delete a customer-managed policy only after confirming that no other roles, users, or groups depend on it.

```bash
aws iam delete-policy \
    --policy-arn arn:aws:iam::123456789012:policy/sqs-validation-policy
```

Do not delete AWS-managed policies or shared IAM resources as part of project cleanup.

## Handle KMS Key Cleanup Safely

KMS keys require special treatment because they can protect data beyond the lifetime of a single queue.

Before scheduling deletion:

- Confirm that the key is owned by the validation project.
- Verify that no retained queue or other resource depends on it.
- Confirm that no encrypted data must remain accessible.
- Check whether the key is shared across environments.
- Obtain approval where required by organizational policy.

Schedule deletion:

```bash
aws kms schedule-key-deletion \
    --key-id "$KMS_KEY_ID" \
    --pending-window-in-days 30 \
    --profile sqs-lab \
    --region ap-south-1
```

The pending deletion window is a recovery period during which deletion can be canceled.

Cancel scheduled deletion if necessary:

```bash
aws kms cancel-key-deletion \
    --key-id "$KMS_KEY_ID" \
    --profile sqs-lab \
    --region ap-south-1
```

Do not use immediate KMS key deletion as a routine cleanup operation. A deleted encryption key can make dependent encrypted data permanently inaccessible.

## Implement a Safe Cleanup Script

A cleanup script should require explicit resource identifiers and verify the AWS account before performing destructive operations.

The following implementation deletes only explicitly supplied queues after checking the account and requiring an opt-in environment variable.

```python
import os
import sys

import boto3
from botocore.config import Config


EXPECTED_ACCOUNT_ID = os.environ["EXPECTED_AWS_ACCOUNT_ID"]
AWS_PROFILE = os.getenv("AWS_PROFILE", "sqs-lab")
AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")

if os.getenv("ALLOW_DESTRUCTIVE_CLEANUP") != "true":
    raise RuntimeError(
        "Set ALLOW_DESTRUCTIVE_CLEANUP=true to enable cleanup"
    )

session = boto3.Session(
    profile_name=AWS_PROFILE,
    region_name=AWS_REGION,
)

sts = session.client("sts")
sqs = session.client(
    "sqs",
    config=Config(
        retries={
            "mode": "standard",
            "max_attempts": 5,
        }
    ),
)

identity = sts.get_caller_identity()
actual_account_id = identity["Account"]

if actual_account_id != EXPECTED_ACCOUNT_ID:
    raise RuntimeError(
        "AWS account mismatch: "
        f"expected={EXPECTED_ACCOUNT_ID}, "
        f"actual={actual_account_id}"
    )


def delete_queue(queue_url: str) -> None:
    if not queue_url.startswith(
        f"https://sqs.{AWS_REGION}.amazonaws.com/"
    ):
        raise ValueError(
            f"Queue URL does not match expected Region: {queue_url}"
        )

    attributes = sqs.get_queue_attributes(
        QueueUrl=queue_url,
        AttributeNames=["QueueArn"],
    )

    queue_arn = attributes["Attributes"]["QueueArn"]

    if f":{EXPECTED_ACCOUNT_ID}:" not in queue_arn:
        raise RuntimeError(
            f"Queue belongs to an unexpected account: {queue_arn}"
        )

    confirmation = input(
        f"Delete queue {queue_arn}? Type DELETE to confirm: "
    )

    if confirmation != "DELETE":
        print(f"Skipped {queue_arn}")
        return

    sqs.delete_queue(QueueUrl=queue_url)

    print(f"Deletion requested for {queue_arn}")


def main() -> None:
    queue_urls = [
        value.strip()
        for value in os.getenv("SQS_QUEUE_URLS", "").split(",")
        if value.strip()
    ]

    if not queue_urls:
        print("No queue URLs supplied. Nothing to delete.")
        return

    for queue_url in queue_urls:
        try:
            delete_queue(queue_url)
        except Exception as exc:
            print(
                f"Failed to delete {queue_url}: {exc}",
                file=sys.stderr,
            )
            raise


if __name__ == "__main__":
    main()
```

Run the script only after reviewing the resource inventory:

```bash
export AWS_PROFILE=sqs-lab
export AWS_REGION=ap-south-1
export EXPECTED_AWS_ACCOUNT_ID=123456789012

export ALLOW_DESTRUCTIVE_CLEANUP=true

export SQS_QUEUE_URLS="https://sqs.ap-south-1.amazonaws.com/123456789012/sqs-lab-dev-orders-queue,https://sqs.ap-south-1.amazonaws.com/123456789012/sqs-lab-dev-orders-dlq"

python cleanup.py
```

The script intentionally does not discover and delete every queue matching a prefix. Explicit resource identifiers and confirmation reduce the risk of deleting shared or unrelated resources.

For unattended CI/CD cleanup, replace interactive confirmation with an approved resource manifest, strict ownership tags where supported, account and Region checks, and a dedicated cleanup role.

## Resource Cleanup with Terraform

Terraform is preferable when resources are provisioned and owned through infrastructure as code.

A typical project structure:

```text
infrastructure/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

Initialize the configuration:

```bash
terraform init
```

Inspect the current state:

```bash
terraform state list
```

Review the planned changes:

```bash
terraform plan -destroy
```

Execute destruction only after reviewing the plan:

```bash
terraform destroy
```

For non-interactive environments:

```bash
terraform destroy -auto-approve
```

Use `-auto-approve` only in controlled automation with an explicit target environment and approval process.

### Targeted destruction

Terraform supports targeted operations, but they should not be the default cleanup mechanism.

```bash
terraform destroy \
    -target=aws_sqs_queue.orders
```

Targeted destruction can leave dependent or related resources behind and may produce an incomplete infrastructure state.

Prefer destroying the complete isolated environment when its lifecycle is managed by a single Terraform configuration.

### Preserve shared resources

Use separate Terraform states for independent lifecycle boundaries.

For example:

```text
terraform/
├── shared/
│   ├── kms.tf
│   └── state/
└── sqs-lab/
    ├── queues.tf
    ├── iam.tf
    └── monitoring.tf
```

This prevents a temporary SQS lab teardown from unintentionally deleting shared KMS keys or shared IAM resources.

Never manually delete Terraform-managed resources without reconciling the Terraform state afterward.

## Validate Cleanup Completion

A cleanup command returning successfully does not prove that every dependent resource has been removed.

Verify each resource category independently.

### Verify queues

```bash
aws sqs list-queues \
    --queue-name-prefix sqs-lab-dev \
    --profile sqs-lab \
    --region ap-south-1
```

No matching queues should remain if all queues in that isolated environment were deleted.

### Verify SNS subscriptions

```bash
aws sns list-subscriptions \
    --profile sqs-lab \
    --region ap-south-1
```

Confirm that the project-specific subscription ARNs are absent.

### Verify CloudWatch alarms

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix sqs-lab \
    --profile sqs-lab \
    --region ap-south-1
```

### Verify IAM roles

```bash
aws iam get-role \
    --role-name sqs-validation-role
```

A deleted role should return a resource-not-found response.

### Verify KMS key state

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ID" \
    --profile sqs-lab \
    --region ap-south-1
```

If deletion was scheduled, verify that the key is pending deletion rather than assuming it has already been removed.

### Review resource inventory

For larger environments, use AWS Config, resource inventory tooling, or infrastructure state to identify resources that remain after cleanup.

Do not rely on `list-queues` alone. It does not report IAM roles, KMS keys, CloudWatch alarms, or SNS subscriptions.

## CI/CD Integration

Validation and cleanup can be integrated into a deployment pipeline.

A typical workflow:

```mermaid
flowchart TD
    A[Commit] --> B[Static Checks]
    B --> C[Unit Tests]
    C --> D[Provision Isolated SQS Resources]
    D --> E[Run Integration Validation]
    E --> F{Validation Passed?}
    F -->|No| G[Capture Logs and Diagnostics]
    F -->|Yes| H[Publish Validation Report]
    G --> I[Cleanup Temporary Resources]
    H --> I
    I --> J[Verify Cleanup]
    J --> K[Pipeline Complete]
```

Example GitHub Actions workflow:

```yaml
name: SQS Integration Validation

on:
  workflow_dispatch:
  pull_request:
    paths:
      - "sqs_validation/**"
      - ".github/workflows/sqs-validation.yml"

permissions:
  id-token: write
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    env:
      AWS_REGION: ap-south-1
      AWS_PROFILE: sqs-lab
      EXPECTED_AWS_ACCOUNT_ID: ${{ vars.AWS_ACCOUNT_ID }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_VALIDATION_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Verify AWS identity
        run: |
          ACCOUNT_ID=$(aws sts get-caller-identity \
            --query Account \
            --output text)

          test "$ACCOUNT_ID" = "$EXPECTED_AWS_ACCOUNT_ID"

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install boto3 pytest

      - name: Run unit tests
        run: pytest -v

      - name: Run SQS integration validation
        id: integration
        run: python -m sqs_validation.run

      - name: Cleanup temporary resources
        if: always()
        run: python -m sqs_validation.cleanup
```

This workflow illustrates the pipeline structure. The validation and cleanup modules must implement the resource ownership, account checks, and environment isolation described earlier.

For production CI/CD:

- Use GitHub Actions OIDC instead of long-lived AWS access keys.
- Restrict the assumed role to the validation environment.
- Use unique resource names per workflow run.
- Apply timeouts to integration tests.
- Capture logs and validation reports before cleanup.
- Ensure cleanup runs even when validation fails.
- Do not allow pull-request workflows from untrusted forks to assume privileged AWS roles.
- Use concurrency controls to avoid multiple runs deleting each other's resources.

## Security and Operational Best Practices

### Security

- Use separate IAM roles for validation, application runtime, and cleanup.
- Grant destructive permissions only to the cleanup role.
- Restrict cleanup to an isolated account or dedicated resource namespace.
- Verify AWS account and Region before destructive actions.
- Never store AWS access keys in source code or repository files.
- Use customer-managed KMS keys only where required by the security model.
- Preserve shared KMS keys and IAM policies.
- Audit destructive API calls through CloudTrail.

### Reliability

- Make validation repeatable and safe to rerun.
- Use unique event IDs for test messages.
- Avoid consuming unrelated messages from shared queues.
- Account for eventual consistency in queue metrics and resource deletion.
- Use bounded polling and explicit timeouts.
- Capture diagnostic information before cleanup.
- Ensure failed cleanup operations are visible and actionable.

### Scalability

- Run integration validation against isolated queues.
- Parallelize independent tests only when they do not share resources.
- Avoid excessive test-message publishing.
- Use dedicated test queues for visibility-timeout and DLQ scenarios.
- Keep cleanup operations scoped to the resources created by the current run.

### Cost Management

SQS validation can incur costs from more than queue storage.

Potential cost sources include:

- SQS API requests
- KMS API requests
- CloudWatch metrics, alarms, and dashboards
- Lambda invocations for event-driven consumers
- Supporting compute resources
- Cross-Region data transfer where applicable

Delete temporary resources after validation and avoid leaving unused queues, alarms, and dashboards running indefinitely.

### Disaster Recovery

Cleanup and disaster recovery have different objectives.

- Cleanup removes temporary or obsolete resources.
- Disaster recovery preserves or restores application capability after an incident.

Do not purge queues or delete DLQs as part of routine recovery without understanding message retention requirements.

For important workloads, define:

- Message retention policies
- DLQ retention and inspection procedures
- Replay and redrive procedures
- Queue configuration as code
- Regional recovery strategy
- Backup and restoration procedures for supporting data
- Ownership and approval for destructive operations

SQS queue deletion is not a backup strategy. If messages must survive an environment teardown, persist the business events in a durable system before deleting the queue.

## Common Mistakes and Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Validating only queue creation | Control-plane success is mistaken for application readiness | Test publishing, receiving, processing, and deletion |
| Using message ID for deletion | Message ID and receipt handle are confused | Delete with the latest receipt handle |
| Purging a shared queue | Test cleanup is treated as harmless | Use isolated queues and explicit approval |
| Deleting the source queue but retaining the DLQ | Queue dependencies are not tracked | Maintain an explicit resource inventory |
| Deleting a shared KMS key | Key ownership and dependencies are unclear | Separate shared and environment-specific keys |
| Running cleanup with an application role | Runtime and administrative permissions are mixed | Use a dedicated cleanup role |
| Trusting queue metrics as exact counts | SQS metrics are approximate | Use metrics for operational trends, not transactional assertions |
| Testing DLQ behavior in production | Destructive test messages affect real workloads | Use a dedicated test queue |
| Relying only on Terraform targeted destruction | Related resources may remain | Prefer isolated Terraform state and full environment teardown |
| Ignoring failed cleanup operations | Pipeline success is confused with cleanup success | Verify every resource category and report failures |

## Troubleshooting

### AccessDenied when publishing or receiving

Check:

- The active AWS identity.
- IAM identity policies.
- Queue resource policies.
- Cross-account access conditions.
- KMS key permissions when SSE-KMS is enabled.

Useful command:

```bash
aws sts get-caller-identity
```

### Queue not found

Check:

- Queue name.
- AWS account.
- Region.
- Queue URL.
- Whether the queue was deleted.

Retrieve the URL again:

```bash
aws sqs get-queue-url \
    --queue-name sqs-lab-dev-orders-queue \
    --profile sqs-lab \
    --region ap-south-1
```

### Test message is not received

Check:

- Whether the producer successfully published the message.
- Whether the message is delayed.
- Whether another consumer already received it.
- Whether the visibility timeout is active.
- Whether the test is using the correct queue.
- Whether the message was moved to the DLQ.

Use a dedicated queue to eliminate interference from other consumers.

### Queue deletion fails

Check:

- Whether the queue URL is correct.
- Whether the caller has `sqs:DeleteQueue`.
- Whether the queue belongs to the expected account.
- Whether the queue has already been deleted.
- Whether the CLI is using the correct Region.

### Cleanup leaves resources behind

Check:

- Whether resources were created outside Terraform.
- Whether SNS subscriptions were created independently.
- Whether IAM roles have attached policies.
- Whether CloudWatch alarms or dashboards use different naming conventions.
- Whether shared KMS keys were intentionally retained.
- Whether the cleanup script received the complete resource manifest.

Use AWS Config, CloudTrail, and infrastructure state to investigate resources that are not visible through the SQS queue inventory.

## Production Validation Checklist

### Configuration and access

- [ ] AWS account and Region verified.
- [ ] Expected queues exist.
- [ ] Queue attributes match the application requirements.
- [ ] Standard or FIFO queue type is correct.
- [ ] Visibility timeout and retention settings are correct.
- [ ] IAM policies follow least privilege.
- [ ] Queue resource policies are restricted.
- [ ] Encryption configuration is verified.

### Message lifecycle

- [ ] Producer can publish messages.
- [ ] Consumer can receive messages.
- [ ] Message payload and attributes are validated.
- [ ] Successful processing deletes messages.
- [ ] Receipt handles are used correctly.
- [ ] Visibility timeout behavior is tested.
- [ ] Duplicate delivery is handled idempotently.
- [ ] DLQ behavior is validated.

### Monitoring and reliability

- [ ] Queue metrics are available.
- [ ] Backlog alarms are configured.
- [ ] Oldest-message-age alarms are configured.
- [ ] DLQ alarms are configured.
- [ ] Application logs include event identifiers.
- [ ] Validation failures produce actionable diagnostics.

### Cleanup and governance

- [ ] Temporary producers and consumers are stopped.
- [ ] Required messages are retained or deliberately discarded.
- [ ] Temporary subscriptions are removed.
- [ ] Temporary queues are deleted.
- [ ] Temporary alarms and dashboards are removed.
- [ ] Project-specific IAM resources are removed.
- [ ] Shared KMS keys and policies are preserved.
- [ ] Cleanup completion is verified.
- [ ] Destructive actions are auditable.

## Interview Questions

**Why should SQS validation include both control-plane and data-plane checks?**

Control-plane checks verify that resources and permissions are configured correctly. Data-plane checks prove that real messages can be published, received, processed, and deleted. Both are required to establish application readiness.

**What is the difference between deleting a queue and purging a queue?**

Deleting a queue removes the queue resource and its messages. Purging removes messages while retaining the queue and its configuration.

**Why should cleanup use a dedicated IAM role?**

Cleanup requires destructive permissions such as `sqs:DeleteQueue`, `iam:DeleteRole`, and potentially KMS key-management actions. Separating these permissions from application runtime access reduces the impact of credential compromise or application defects.

**Why is a receipt handle required to delete an SQS message?**

A receipt handle identifies a specific receive operation. It is required for message deletion and changes when the message is received again. A message ID identifies the message but cannot be used as its receipt handle.

**Why should DLQ validation use a dedicated test queue?**

DLQ tests deliberately cause message processing failures and repeated receives. Running them against a production queue can disrupt real consumers and move legitimate business messages into the DLQ.

**Why should KMS keys not be deleted automatically during every cleanup?**

A KMS key may protect data outside the temporary SQS environment. Deleting it can make retained encrypted data permanently inaccessible. Key deletion must account for ownership, dependencies, and recovery requirements.

**Why is Terraform preferred over manually deleting infrastructure?**

Terraform maintains a declarative resource model and dependency graph. Using it for teardown keeps infrastructure state consistent and reduces the risk of leaving unmanaged resources behind.

## Key Takeaways

- Validate both SQS configuration and the complete message lifecycle, including publishing, receiving, deletion, visibility timeout, and DLQ behavior.
- Use isolated queues, unique test identifiers, and idempotent consumers to prevent validation from interfering with application workloads.
- Treat queue deletion, purging, IAM removal, and KMS key deletion as destructive operations requiring explicit ownership and authorization.
- Prefer Terraform-managed teardown and dedicated cleanup roles over broad, manually executed deletion scripts.
- Verify cleanup independently across SQS, SNS, IAM, CloudWatch, and KMS rather than assuming one successful command removed every resource.