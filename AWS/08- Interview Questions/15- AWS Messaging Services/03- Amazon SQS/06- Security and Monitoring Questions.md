# 06- Security and Monitoring Questions

## Overview

Amazon Simple Queue Service (SQS) is a managed message queuing service used to decouple distributed application components. In production systems, securing queues and monitoring their operational behavior are essential for protecting sensitive data, maintaining reliable message delivery, and detecting processing failures.

SQS security and monitoring involve several interconnected areas:

- **Identity and access management:** Controlling which users, applications, and AWS services can interact with queues.
- **Network security:** Restricting access through VPC endpoints and endpoint policies.
- **Data protection:** Encrypting messages at rest and protecting data in transit.
- **Monitoring:** Tracking queue depth, message age, processing failures, and consumer behavior.
- **Alerting:** Detecting conditions that require operational intervention.
- **Auditing:** Recording API activity and investigating unexpected access.

A secure SQS implementation should follow least-privilege access, encryption by default, explicit resource policies, and continuous operational monitoring.

## SQS Security Architecture

SQS security is implemented through multiple AWS security layers rather than a single configuration.

| Security layer | AWS mechanism | Responsibility |
|---|---|---|
| Identity | IAM policies | Controls which principals can perform SQS operations |
| Resource access | Queue policies | Controls access to individual queues |
| Network | VPC endpoints and endpoint policies | Restricts private network access |
| Encryption at rest | SSE-SQS or SSE-KMS | Protects stored messages |
| Encryption in transit | TLS | Protects API communication |
| Auditing | AWS CloudTrail | Records API activity |
| Operational visibility | Amazon CloudWatch | Tracks queue metrics and alarms |

### Security request flow

```mermaid
flowchart TD
    A[Application or AWS Service] --> B[IAM Authentication and Authorization]
    B --> C[Network Access and VPC Endpoint Policy]
    C --> D[SQS Queue Resource Policy]
    D --> E[SQS API Operation]
    E --> F[Encrypted Message Storage]
    F --> G[CloudWatch Metrics]
    E --> H[CloudTrail API Events]
```

The effective access decision depends on applicable identity policies, resource policies, permission boundaries, service control policies, VPC endpoint policies, and explicit denies.

A successful IAM authorization does not automatically guarantee access if another applicable policy denies the request.

## IAM Security for SQS

### What is IAM-based SQS authorization?

AWS Identity and Access Management (IAM) controls which principals can perform operations against SQS resources.

Principals can include:

- IAM users.
- IAM roles.
- EC2 instance profiles.
- ECS task roles.
- Lambda execution roles.
- EKS workload identities.
- Other AWS services acting through authorized service roles.

IAM policies define permitted actions and the resources on which those actions can be performed.

### Common SQS IAM actions

| IAM action | Purpose |
|---|---|
| `sqs:SendMessage` | Send messages |
| `sqs:ReceiveMessage` | Receive messages |
| `sqs:DeleteMessage` | Delete processed messages |
| `sqs:ChangeMessageVisibility` | Change message visibility timeout |
| `sqs:GetQueueAttributes` | Retrieve queue attributes |
| `sqs:GetQueueUrl` | Retrieve queue URL |
| `sqs:ListQueues` | List queues |
| `sqs:PurgeQueue` | Delete all messages from a queue |
| `sqs:SetQueueAttributes` | Modify queue configuration |
| `sqs:CreateQueue` | Create a queue |
| `sqs:DeleteQueue` | Delete a queue |

Production applications should receive only the actions required by their responsibilities.

### Least-privilege policy

Consider a FastAPI application that publishes messages to an SQS queue.

Its execution role should not have permission to receive or delete messages if it only publishes events.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublishToOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:GetQueueUrl"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

A consumer role can use a separate policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowConsumeFromOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Separating producer and consumer permissions reduces the impact of compromised application components.

### IAM role-based access

For applications running on AWS, use temporary credentials provided by IAM roles.

Examples:

| Runtime | Recommended identity mechanism |
|---|---|
| EC2 | Instance profile |
| ECS | Task role |
| Lambda | Execution role |
| EKS | EKS Pod Identity or IAM Roles for Service Accounts |
| External application | IAM Roles Anywhere or an appropriate federation mechanism |

Avoid embedding AWS access keys in application configuration, Docker images, source code, or environment files.

### Cross-account SQS access

A queue can be accessed by an application running in another AWS account.

Cross-account access generally requires:

1. A queue resource policy allowing the external principal.
2. An identity policy permitting the required SQS operations.
3. Appropriate KMS permissions if the queue uses a customer-managed KMS key.

Example queue resource policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalAccountPublisher",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::987654321098:role/OrderPublisherRole"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

The external role must also have an identity policy permitting `sqs:SendMessage` on the target queue.

**Production considerations:**

- Specify individual role ARNs rather than entire AWS accounts where practical.
- Avoid wildcard principals.
- Restrict permitted actions.
- Review cross-account access periodically.
- Include KMS key permissions in the access design.
- Use organization-level controls where appropriate.

## SQS Queue Policies

### What is an SQS queue policy?

An SQS queue policy is a resource-based IAM policy attached directly to a queue.

It defines which principals can access the queue and which operations they can perform.

Queue policies are particularly useful for:

- Cross-account access.
- Allowing SNS topics to publish messages.
- Allowing EventBridge rules to send messages.
- Restricting access to specific AWS services.
- Enforcing conditions such as source account or source ARN.

### Restricting access to an SNS topic

When an SNS topic publishes to an SQS queue, the queue policy must authorize the SNS service principal.

Example:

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
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

The `aws:SourceArn` condition restricts publishing to the specified SNS topic. The source account condition provides an additional boundary.

This helps prevent the confused deputy problem, where an AWS service could otherwise be used by an unintended source to access a resource.

### Restricting access to HTTPS

A queue policy can deny requests that do not use secure transport.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "sqs:*",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

This enforces TLS for requests to the queue.

### Queue policy vs IAM identity policy

| Feature | IAM identity policy | SQS queue policy |
|---|---|---|
| Attached to | IAM user, role, or group | SQS queue |
| Primary purpose | Defines what a principal can access | Defines who can access the queue |
| Cross-account access | Cannot independently grant access to another account's resource | Can grant access to external principals |
| Service principals | Can be used in supported service-role scenarios | Commonly used for service-to-queue access |
| Resource restriction | Uses resource ARNs | Uses the queue resource ARN |

An explicit deny in an applicable policy overrides an allow.

## Encryption in SQS

SQS supports encryption at rest and encryption in transit.

Encryption protects message confidentiality, but it does not replace authorization controls.

### Server-Side Encryption

Server-Side Encryption (SSE) encrypts message data at rest.

SQS supports two primary encryption options:

- SSE-SQS: Encryption managed by Amazon SQS.
- SSE-KMS: Encryption using AWS Key Management Service.

| Feature | SSE-SQS | SSE-KMS |
|---|---|---|
| Key management | Managed by SQS | Managed through KMS |
| Customer-managed keys | No | Yes |
| Key policy customization | No | Yes |
| Auditability through KMS events | No customer-managed key events | Available |
| Operational complexity | Lower | Higher |
| Use case | Standard encryption requirements | Customer-controlled key management and audit requirements |

### SSE-SQS

SSE-SQS uses AWS-owned encryption keys managed by SQS.

It provides encryption at rest without requiring the application to manage KMS keys.

Enable it when encryption at rest is required but customer-managed key control is unnecessary.

Example CLI:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attributes SqsManagedSseEnabled=true
```

### SSE-KMS

SSE-KMS integrates SQS with AWS KMS.

It allows organizations to use customer-managed KMS keys and define key policies controlling encryption and decryption access.

Example CLI:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attributes '{
    "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
    "KmsDataKeyReusePeriodSeconds": "300"
  }'
```

The data key reuse period controls how long SQS can reuse a data key before requesting another one from KMS. The permitted value is between 60 and 86,400 seconds.

A shorter reuse period increases KMS request frequency. A longer period can reduce KMS costs and request volume but changes the frequency of key usage.

### KMS permissions

SSE-KMS requires appropriate KMS permissions in addition to SQS permissions.

Typical permissions include:

| Operation | Relevant KMS permission |
|---|---|
| Send encrypted messages | `kms:GenerateDataKey` and `kms:Decrypt` |
| Receive encrypted messages | `kms:Decrypt` |
| Configure queue encryption | Appropriate KMS key-management permissions |

The exact permission requirements depend on the operation, key policy, and principal.

A customer-managed key policy must authorize the relevant principals and service usage. Merely specifying a KMS key ARN in the queue configuration does not guarantee that producers and consumers can use it.

Example IAM statement for an application using a customer-managed key:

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

**Important production considerations:**

- KMS key policies and IAM policies must work together.
- Cross-account producers and consumers require appropriate key access.
- KMS key deletion or disabling can interrupt message processing.
- Monitor KMS throttling and access-denied errors.
- Consider the impact of key rotation and key lifecycle management.
- Validate DLQ and redrive permissions when customer-managed keys are involved.

### Encryption in transit

SQS API communication should use HTTPS.

AWS SDKs and CLI clients use HTTPS by default.

Example Python producer:

```python
import boto3
import json

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

response = sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue",
    MessageBody=json.dumps({
        "order_id": "ORD-1001",
        "event_type": "order.created"
    })
)

print(response["MessageId"])
```

For production systems, use IAM roles and avoid manually supplying long-lived credentials.

## VPC Endpoints and Network Security

### What is an SQS VPC endpoint?

An SQS VPC endpoint allows applications inside a VPC to communicate with SQS without requiring traffic to traverse an internet gateway or NAT gateway.

For SQS, use an interface VPC endpoint powered by AWS PrivateLink.

This is useful for:

- Private application environments.
- Workloads without internet access.
- Regulated environments.
- Reducing NAT gateway dependency.
- Restricting queue access to private network paths.

### Request flow

```mermaid
flowchart LR
    A[Application in Private Subnet] --> B[Private DNS]
    B --> C[Interface VPC Endpoint]
    C --> D[AWS PrivateLink]
    D --> E[Amazon SQS]
```

The application uses the standard regional SQS endpoint. With private DNS enabled, DNS resolution directs requests through the interface endpoint.

### Creating an interface endpoint

Example AWS CLI:

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0123456789abcdef0 \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.ap-south-1.sqs \
  --subnet-ids subnet-0123456789abcdef0 subnet-abcdef0123456789 \
  --security-group-ids sg-0123456789abcdef0 \
  --private-dns-enabled
```

The endpoint security group should allow inbound TCP traffic on port 443 from the application security group.

### VPC endpoint policy

An endpoint policy controls which SQS resources and actions can be accessed through the endpoint.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersQueueAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

An endpoint policy does not independently grant access. The caller must still satisfy IAM and queue resource policy authorization.

**Production considerations:**

- Deploy endpoint network interfaces across appropriate Availability Zones.
- Restrict endpoint security group ingress.
- Enable private DNS where appropriate.
- Apply endpoint policies to reduce the resources accessible through the endpoint.
- Ensure DNS and routing configurations are correct.
- Account for interface endpoint hourly and data processing charges.

## AWS CloudTrail for SQS Auditing

### What is CloudTrail?

AWS CloudTrail records AWS API activity, including supported SQS management and data events.

It helps answer questions such as:

- Who changed a queue policy?
- Which principal deleted a queue?
- Who modified encryption settings?
- Which application accessed a queue?
- When was a message sent or received?

### Management events vs data events

| Event category | Examples | Default behavior |
|---|---|---|
| Management events | CreateQueue, DeleteQueue, SetQueueAttributes | Logged by CloudTrail event history for supported management operations |
| Data events | SendMessage, ReceiveMessage, DeleteMessage | Must be explicitly configured for the relevant resources |

SQS message API operations are data events and are not automatically included in ordinary CloudTrail event history.

### Enabling SQS data events

A CloudTrail trail can be configured to record SQS data events for selected queues.

Example event selector:

```json
{
  "AdvancedEventSelectors": [
    {
      "Name": "SQSMessageOperations",
      "FieldSelectors": [
        {
          "Field": "eventCategory",
          "Equals": [
            "Data"
          ]
        },
        {
          "Field": "resources.type",
          "Equals": [
            "AWS::SQS::Queue"
          ]
        },
        {
          "Field": "resources.ARN",
          "StartsWith": [
            "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
          ]
        }
      ]
    }
  ]
}
```

This selector can be supplied when creating or updating a CloudTrail trail through the appropriate CloudTrail API or CLI operation.

### CloudTrail operational considerations

- Enable data events only for queues where the audit value justifies the cost.
- Restrict access to CloudTrail log destinations.
- Use S3 bucket encryption and appropriate bucket policies.
- Enable log file validation where required.
- Use centralized logging for multi-account environments.
- Avoid treating CloudTrail as a real-time queue monitoring system.

CloudTrail records API activity; CloudWatch provides operational metrics.

## SQS Monitoring with Amazon CloudWatch

### Why monitor SQS?

SQS is asynchronous infrastructure. A queue can continue accepting messages while consumers are failing or falling behind.

Monitoring should detect:

- Consumer failures.
- Growing queue backlogs.
- Delayed message processing.
- Poison messages.
- Insufficient consumer capacity.
- Unexpected traffic spikes.
- Queue configuration or throughput problems.

CloudWatch automatically publishes SQS metrics for supported queues.

Most SQS metrics are approximate because the service uses distributed infrastructure.

### Important SQS CloudWatch metrics

| Metric | Description | Operational significance |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval | Indicates backlog |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently being processed or temporarily invisible | Indicates in-flight workload |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting for their delay period | Indicates delayed workload |
| `ApproximateAgeOfOldestMessage` | Approximate age of the oldest eligible message | Detects processing delays |
| `NumberOfMessagesSent` | Messages successfully sent | Measures producer activity |
| `NumberOfMessagesReceived` | Messages received by consumers | Measures consumption activity |
| `NumberOfMessagesDeleted` | Messages deleted after processing | Helps assess completed consumption |
| `NumberOfEmptyReceives` | Receive requests that return no messages | Helps identify polling inefficiency |

Metric availability and behavior can vary by queue type and configuration.

### Visible messages

`ApproximateNumberOfMessagesVisible` measures messages currently available for consumers.

A sustained increase indicates that incoming traffic may exceed processing capacity.

Example:

- Producers publish 1,000 messages per minute.
- Consumers process 700 messages per minute.
- The backlog grows by approximately 300 messages per minute.

This may indicate a need to scale consumers, improve processing efficiency, or reduce incoming traffic.

### Not-visible messages

`ApproximateNumberOfMessagesNotVisible` measures messages that have been received but are not currently available for retrieval.

These messages may be:

- Actively processed.
- Waiting for visibility timeout expiration.
- Abandoned by a consumer that crashed before deleting them.

A high value is not automatically a problem. Compare it with consumer concurrency, processing duration, and deletion rates.

### Approximate age of oldest message

`ApproximateAgeOfOldestMessage` is a particularly important operational metric.

It indicates how long the oldest eligible message has been waiting in the queue.

A growing age can reveal processing delays even when queue depth is not exceptionally high.

For Standard queues, repeatedly received messages that are moved to the back of the queue can affect which message is considered the oldest. Poison messages can also complicate interpretation.

### Queue depth vs processing rate

Queue depth alone does not provide enough information about consumer health.

Consider these metrics together:

- Visible messages.
- Not-visible messages.
- Messages received.
- Messages deleted.
- Oldest message age.
- Consumer errors.
- Consumer processing latency.

For example, a high number of received messages combined with a low number of deleted messages may indicate repeated processing attempts or failures.

## CloudWatch Alarms for SQS

### Why use CloudWatch alarms?

CloudWatch alarms evaluate metric thresholds over configured periods and can trigger notifications or automated actions.

Common integrations include:

- Amazon SNS notifications.
- AWS Lambda.
- Auto Scaling policies where supported by the workload architecture.
- Incident management integrations.

### Example alarm: Queue backlog

A queue with a sustained backlog may require additional consumer capacity.

Example:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-backlog \
  --alarm-description "Orders queue has a sustained message backlog" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-queue \
  --statistic Average \
  --period 300 \
  --evaluation-periods 3 \
  --threshold 1000 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching
```

This alarm evaluates the average visible message count over three consecutive five-minute periods.

The threshold is workload-specific and should be derived from acceptable processing latency and consumer capacity.

### Example alarm: Oldest message age

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-queue-message-age \
  --alarm-description "Oldest order message exceeds processing SLA" \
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

This example alerts when the oldest message age exceeds 600 seconds for two consecutive periods.

### Example alarm: DLQ backlog

A non-empty DLQ can indicate messages that repeatedly failed processing.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-dlq-messages \
  --alarm-description "Messages detected in orders dead-letter queue" \
  --namespace AWS/SQS \
  --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=orders-dlq \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching
```

For many business-critical systems, even one DLQ message deserves investigation.

### Alarm design recommendations

| Condition | Suggested monitoring strategy |
|---|---|
| Growing backlog | Visible message count |
| Delayed processing | Oldest message age |
| Consumer instability | Not-visible messages and application errors |
| Poison messages | DLQ message count |
| Inefficient polling | Empty receives |
| Unexpected producer activity | Messages sent |
| Processing throughput | Messages deleted and application-level completion metrics |

Avoid configuring alarms using arbitrary thresholds without understanding normal traffic patterns.

For bursty workloads, use sustained thresholds, anomaly detection, or multiple related metrics.

## SQS Monitoring with Python and Boto3

Applications should monitor both AWS queue metrics and application-level processing behavior.

CloudWatch provides infrastructure-level metrics. Application instrumentation provides business and processing context.

### Reading queue attributes

```python
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

queue_url = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders-queue"
)

response = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=[
        "ApproximateNumberOfMessages",
        "ApproximateNumberOfMessagesNotVisible",
        "ApproximateNumberOfMessagesDelayed",
        "VisibilityTimeout",
        "MessageRetentionPeriod"
    ]
)

attributes = response["Attributes"]

print({
    "visible": int(attributes.get("ApproximateNumberOfMessages", 0)),
    "in_flight": int(
        attributes.get("ApproximateNumberOfMessagesNotVisible", 0)
    ),
    "delayed": int(attributes.get("ApproximateNumberOfMessagesDelayed", 0)),
    "visibility_timeout": int(attributes["VisibilityTimeout"]),
    "retention_period": int(attributes["MessageRetentionPeriod"])
})
```

Queue attributes are approximate and should not be treated as an exact transactional count.

### Publishing application metrics

A consumer can publish processing metrics to CloudWatch.

```python
import boto3
import time

cloudwatch = boto3.client(
    "cloudwatch",
    region_name="ap-south-1"
)


def publish_processing_metric(
    duration_seconds: float,
    success: bool
) -> None:
    cloudwatch.put_metric_data(
        Namespace="Backend/OrdersConsumer",
        MetricData=[
            {
                "MetricName": "ProcessingDuration",
                "Value": duration_seconds,
                "Unit": "Seconds"
            },
            {
                "MetricName": "ProcessingSuccess",
                "Value": 1 if success else 0,
                "Unit": "Count"
            }
        ]
    )


def process_message(message: dict) -> None:
    started_at = time.perf_counter()
    success = False

    try:
        # Execute application-specific processing.
        order_id = message["order_id"]
        print(f"Processing order: {order_id}")

        success = True
    finally:
        duration = time.perf_counter() - started_at
        publish_processing_metric(duration, success)
```

For high-throughput consumers, avoid making one CloudWatch API request per message. Batch metric data, aggregate locally, or use a telemetry pipeline to reduce overhead and API costs.

Use bounded metric dimensions. Avoid dimensions such as unique order IDs or message IDs because they can create excessive custom metric cardinality and cost.

## Application-Level Observability

Infrastructure metrics cannot explain every application failure.

A production consumer should expose application-level metrics and structured logs.

### Recommended metrics

| Metric | Purpose |
|---|---|
| `messages_processed_total` | Total successfully processed messages |
| `messages_failed_total` | Total failed processing attempts |
| `message_processing_duration_seconds` | Processing latency |
| `message_retry_total` | Number of retry attempts |
| `message_acknowledgement_total` | Successful message deletions |
| `consumer_active_workers` | Current worker utilization |
| `consumer_poll_duration_seconds` | Time spent polling SQS |
| `consumer_batch_size` | Messages received per poll |

Use a monitoring platform such as CloudWatch, Prometheus, or an OpenTelemetry-compatible backend according to the deployment architecture.

### Structured logging

Log enough information to investigate failures without exposing sensitive message content.

Example:

```python
import logging

logger = logging.getLogger(__name__)


def log_message_processing(
    message_id: str,
    order_id: str,
    status: str,
    duration_ms: float
) -> None:
    logger.info(
        "SQS message processed",
        extra={
            "message_id": message_id,
            "order_id": order_id,
            "status": status,
            "duration_ms": duration_ms
        }
    )
```

Production logging should include:

- Message ID.
- Business correlation ID.
- Queue name.
- Processing status.
- Retry count where available.
- Processing duration.
- Exception category.

Avoid logging:

- Authentication tokens.
- Payment card data.
- Passwords.
- Personally identifiable information unless explicitly required and protected.
- Complete message payloads containing sensitive data.

### Distributed tracing

A message queue introduces an asynchronous boundary between services.

Traditional request tracing does not automatically guarantee trace continuity across that boundary.

A producer should propagate trace context through message attributes. A consumer should extract the context and create a processing span linked to the producer trace.

Example producer:

```python
import boto3

sqs = boto3.client("sqs")

sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue",
    MessageBody='{"order_id": "ORD-1001"}',
    MessageAttributes={
        "traceparent": {
            "DataType": "String",
            "StringValue": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
        }
    }
)
```

The example uses a W3C Trace Context-formatted value. In a real application, obtain it from the active tracing SDK rather than hardcoding it.

The consumer should extract and validate the context before creating the processing span.

For batch processing, create appropriate links or child spans for individual messages rather than assuming every message in a batch belongs to the same trace.

## Monitoring Dead-Letter Queues

A dead-letter queue is an important operational diagnostic mechanism.

Messages are moved to a DLQ after exceeding the source queue's configured receive count.

A DLQ should be monitored continuously because messages in it represent work that was not successfully completed through normal processing.

### Recommended DLQ metrics

- Approximate number of visible messages.
- Approximate age of oldest message.
- Number of messages moved to the DLQ.
- Application processing failures.
- Redrive activity.
- Time since the first message entered the DLQ.

### DLQ investigation workflow

```mermaid
flowchart TD
    A[DLQ Message Detected] --> B[Inspect Message Metadata]
    B --> C[Identify Failure Category]
    C --> D{Failure Type}
    D -->|Transient| E[Fix Dependency or Retry Strategy]
    D -->|Permanent| F[Correct Payload or Business Data]
    D -->|Unknown| G[Investigate Logs and Traces]
    E --> H[Validate Consumer]
    F --> H
    G --> H
    H --> I[Controlled Redrive]
    I --> J[Monitor Processing Results]
```

### Important DLQ considerations

- Do not automatically redrive all messages without understanding the failure.
- Fix the underlying issue before redriving.
- Validate message schema compatibility.
- Preserve correlation IDs and relevant diagnostic metadata.
- Use controlled redrive rates to avoid overwhelming downstream services.
- Make consumers idempotent to handle duplicate processing.
- Establish a retention and investigation policy for failed messages.

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ. Configure retention accordingly.

## SQS Security and Monitoring in FastAPI

A FastAPI service may publish messages to SQS while a separate worker processes them.

The API service should have producer-only permissions, while the worker should have consumer permissions.

### Example architecture

```mermaid
flowchart TD
    A[Client] --> B[FastAPI Service]
    B --> C[PostgreSQL]
    B --> D[SQS Orders Queue]
    D --> E[Consumer Worker]
    E --> F[PostgreSQL]
    E --> G[Downstream Service]
    D --> H[CloudWatch Metrics]
    E --> I[Application Logs and Traces]
    H --> J[CloudWatch Alarms]
    J --> K[SNS Notifications]
```

### Producer implementation

```python
import json
import boto3

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1"
)

QUEUE_URL = (
    "https://sqs.ap-south-1.amazonaws.com/"
    "123456789012/orders-queue"
)


class OrderEvent(BaseModel):
    order_id: str
    customer_id: str
    event_type: str


@app.post("/orders/events", status_code=202)
def publish_order_event(event: OrderEvent):
    try:
        response = sqs.send_message(
            QueueUrl=QUEUE_URL,
            MessageBody=json.dumps(event.model_dump())
        )

        return {
            "status": "accepted",
            "message_id": response["MessageId"]
        }

    except Exception as exc:
        raise HTTPException(
            status_code=503,
            detail="Unable to publish order event"
        ) from exc
```

The example demonstrates queue publishing, but a production implementation should use a dedicated service layer, bounded SDK retries, structured error handling, and appropriate request timeouts.

For workflows that require atomic database updates and event publication, consider the transactional outbox pattern. A database transaction can persist both the business change and an outbox record, which a separate publisher reliably forwards to SQS.

### Production security checklist

- Use an IAM role for the FastAPI runtime.
- Restrict the role to `sqs:SendMessage` on the required queue.
- Enable encryption at rest.
- Enforce TLS.
- Store queue configuration outside source code.
- Avoid exposing queue URLs or AWS credentials unnecessarily.
- Apply a queue resource policy where service-level or cross-account access is required.
- Enable CloudTrail auditing for relevant API activity.
- Monitor queue depth, oldest message age, and DLQ activity.
- Avoid logging complete event payloads.

## SQS Security and Monitoring in Docker and Kubernetes

Containerized workloads should use workload identity rather than embedding static AWS credentials.

### Docker on AWS

For ECS:

- Assign an IAM task role to the consumer or producer task.
- Use separate task roles for different responsibilities.
- Avoid passing long-lived credentials through Docker environment variables.
- Restrict network access through security groups and VPC endpoints where appropriate.

For local development, use an AWS profile or another controlled credential mechanism rather than embedding credentials in the image.

### Kubernetes on AWS

For EKS workloads, use EKS Pod Identity or IAM Roles for Service Accounts.

This allows individual Kubernetes workloads to receive scoped IAM permissions.

Example deployment configuration using a Kubernetes service account associated with a workload identity:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders-consumer
  namespace: backend
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/orders-consumer-role
```

The annotation shown is used with IAM Roles for Service Accounts. EKS Pod Identity uses a different association mechanism.

A Kubernetes deployment can reference the service account:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-consumer
  namespace: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-consumer
  template:
    metadata:
      labels:
        app: orders-consumer
    spec:
      serviceAccountName: orders-consumer
      containers:
        - name: consumer
          image: example/orders-consumer:1.0.0
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "512Mi"
```

**Production considerations:**

- Scope permissions to the required queue.
- Avoid sharing one IAM role across unrelated workloads.
- Scale workers based on backlog and processing latency.
- Ensure visibility timeout accounts for processing duration.
- Use graceful shutdown to avoid abandoning messages unnecessarily.
- Monitor consumer restarts and processing failures.
- Protect observability endpoints and log access.

## Security and Monitoring Best Practices

### Security best practices

| Area | Recommendation |
|---|---|
| IAM | Apply least-privilege permissions |
| Credentials | Use temporary role-based credentials |
| Queue policies | Restrict principals, actions, and source resources |
| Encryption | Enable SSE-SQS or SSE-KMS |
| Transport | Require HTTPS |
| KMS | Restrict key usage and monitor key administration |
| Networking | Use VPC endpoints for private workloads |
| Auditing | Enable CloudTrail for relevant management and data events |
| Sensitive data | Minimize message payloads and avoid logging secrets |
| Governance | Review policies and permissions periodically |

### Monitoring best practices

| Area | Recommendation |
|---|---|
| Backlog | Monitor visible messages |
| Latency | Monitor oldest message age |
| Consumer health | Track failures, throughput, and processing latency |
| In-flight messages | Monitor not-visible messages |
| DLQ | Alert on unexpected messages |
| Polling | Track empty receives and polling behavior |
| Tracing | Propagate trace context across asynchronous boundaries |
| Alerting | Use workload-specific thresholds |
| Cost | Monitor custom metric cardinality and CloudTrail data event volume |
| Operations | Establish dashboards and incident runbooks |

### High availability and disaster recovery

SQS is a regional managed service designed for high availability within an AWS Region. Production architecture should still account for regional failures and dependent-service availability.

Consider:

- Deploying producers and consumers across multiple Availability Zones.
- Keeping queue infrastructure in the same Region as its primary consumers where practical.
- Using infrastructure as code to reproduce queue configuration.
- Defining queue retention and DLQ policies.
- Replicating required application data and message state through an explicit recovery design.
- Planning how producers and consumers behave during regional outages.
- Testing recovery procedures rather than assuming queue configuration alone provides disaster recovery.

SQS does not automatically replicate a queue and its messages across Regions. Cross-Region recovery requires an application-level or infrastructure-level design.

## Cost Considerations

Security and monitoring introduce additional operational costs.

| Component | Cost consideration |
|---|---|
| SQS API requests | Requests are billed according to the applicable SQS pricing model |
| SSE-KMS | KMS API requests and key usage may incur charges |
| VPC interface endpoints | Hourly endpoint and data processing charges |
| CloudTrail data events | Additional event logging charges may apply |
| CloudWatch custom metrics | Custom metric and API usage costs |
| CloudWatch alarms | Alarm charges depend on the pricing model |
| Log storage | S3 or CloudWatch Logs storage and ingestion charges |
| SNS notifications | Notification delivery may incur charges |

Cost optimization should not weaken essential security controls.

For example, reducing KMS data key reuse periods can increase KMS request volume. Enabling CloudTrail data events for every queue can increase audit costs. Custom metrics with unbounded dimensions can create unnecessary monitoring expenses.

Define monitoring requirements based on business criticality and operational risk.

## Common Security and Monitoring Mistakes

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Using `sqs:*` for application roles | Grants unnecessary permissions | Scope actions to application responsibilities |
| Using wildcard principals in queue policies | Can expose queues to unintended access | Specify trusted principals and conditions |
| Hardcoding AWS credentials | Increases credential exposure risk | Use IAM roles and temporary credentials |
| Assuming IAM alone controls all access | Resource and other applicable policies also affect authorization | Review the complete policy evaluation path |
| Enabling SSE-KMS without validating permissions | Producers or consumers may receive KMS access errors | Test IAM and key policies together |
| Assuming SSE provides authorization | Encryption does not control who can access the queue | Apply IAM and queue policies |
| Monitoring only queue depth | Does not reveal processing delays or failures | Monitor age, in-flight messages, and application metrics |
| Ignoring DLQ metrics | Failed messages can accumulate unnoticed | Alert on DLQ activity |
| Treating CloudTrail as real-time monitoring | CloudTrail is an audit service, not a queue health dashboard | Use CloudWatch for operational metrics |
| Logging entire messages | May expose sensitive data | Log identifiers and sanitized metadata |
| Using unbounded metric dimensions | Can increase cost and reduce metric usability | Use stable, bounded dimensions |
| Redriving a DLQ without investigation | Can reproduce failures and overload dependencies | Fix the cause and redrive gradually |
| Ignoring KMS key lifecycle | Key disabling or deletion can interrupt access | Apply key governance and recovery procedures |

## Interview Questions and Answers

### What are the main security mechanisms available for Amazon SQS?

SQS security uses multiple AWS mechanisms:

- IAM policies for identity-based authorization.
- Queue policies for resource-based access control.
- SSE-SQS and SSE-KMS for encryption at rest.
- TLS for encryption in transit.
- VPC endpoints for private connectivity.
- CloudTrail for API auditing.

These mechanisms work together. Encryption does not replace authorization, and a VPC endpoint does not independently grant queue permissions.

### What is the difference between an IAM policy and an SQS queue policy?

An IAM policy is attached to an identity such as a role or user and defines which actions that identity can perform.

An SQS queue policy is attached to the queue and defines which principals can access that resource.

Queue policies are particularly useful for cross-account access and allowing AWS services such as SNS to publish messages.

### What is the difference between SSE-SQS and SSE-KMS?

SSE-SQS uses encryption keys managed by SQS and requires minimal key-management configuration.

SSE-KMS integrates with AWS KMS and supports customer-managed keys, key policies, and KMS audit events.

Use SSE-KMS when customer control over key usage and key governance is required. Use SSE-SQS when managed encryption meets the security requirements.

### Does SQS encryption protect messages while they travel over the network?

SSE protects message data at rest. Encryption in transit is provided through TLS when communicating with SQS over HTTPS.

Both controls should be enabled or enforced as appropriate.

### What happens if a consumer has SQS permissions but lacks KMS permissions?

The consumer may be able to authenticate and pass SQS authorization checks but still fail when attempting to decrypt messages encrypted with a customer-managed KMS key.

The solution is to review the IAM policy and KMS key policy and grant the required KMS permissions to the consumer.

### How do you restrict an SQS queue to a specific SNS topic?

Attach a queue policy that allows the `sns.amazonaws.com` service principal to perform `sqs:SendMessage`.

Use conditions such as `aws:SourceArn` and `aws:SourceAccount` to restrict publishing to the intended topic and account.

### What is the purpose of an SQS VPC endpoint?

A VPC endpoint provides private connectivity from a VPC to SQS through AWS PrivateLink.

It avoids the need for public internet routing or NAT gateway access for SQS traffic and can be combined with endpoint policies and security groups.

### How do you audit who accessed an SQS queue?

Use AWS CloudTrail.

Management events capture supported queue configuration operations. SQS message operations such as `SendMessage`, `ReceiveMessage`, and `DeleteMessage` require appropriate CloudTrail data event configuration.

### Which CloudWatch metric is most useful for identifying delayed message processing?

`ApproximateAgeOfOldestMessage` is particularly useful because it measures how long the oldest eligible message has been waiting.

It should be considered alongside visible messages, in-flight messages, consumer throughput, and application processing latency.

### What does a high `ApproximateNumberOfMessagesNotVisible` indicate?

It indicates that many messages have been received but are currently unavailable for retrieval.

They may be actively processed or waiting for their visibility timeout to expire.

Investigate consumer concurrency, processing duration, message deletion rates, and worker failures before deciding whether the metric represents a problem.

### How would you detect a failing SQS consumer?

Monitor several signals together:

- Growing visible message count.
- Increasing oldest message age.
- Unexpected changes in not-visible messages.
- Low successful deletion rate.
- Increasing application exceptions.
- Consumer process restarts.
- DLQ activity.

A consumer can be running without successfully processing messages, so process health alone is insufficient.

### Why should DLQ metrics be monitored?

A DLQ contains messages that exceeded the source queue's configured receive count.

Monitoring it helps detect poison messages, schema incompatibilities, downstream failures, and application defects that prevent successful processing.

### Is CloudTrail sufficient for monitoring SQS?

No.

CloudTrail is intended for auditing API activity. CloudWatch provides queue metrics and alarms for operational monitoring.

Application-level metrics and distributed tracing provide additional visibility into processing behavior.

### How would you secure an SQS-based microservice architecture?

A production design should:

1. Assign separate IAM roles to producers and consumers.
2. Apply least-privilege queue permissions.
3. Use queue policies to restrict service and cross-account access.
4. Enable encryption at rest and TLS in transit.
5. Use VPC endpoints where private connectivity is required.
6. Audit relevant operations through CloudTrail.
7. Monitor queue depth, message age, in-flight messages, and DLQ activity.
8. Propagate correlation and trace identifiers.
9. Avoid logging sensitive message payloads.
10. Test failure recovery and redrive procedures.

## Scenario-Based Interview Questions

### Scenario: An SQS consumer receives AccessDenied errors after SSE-KMS is enabled. How would you investigate?

**Investigation:**

1. Confirm that the consumer has the required SQS permissions.
2. Identify the KMS key configured on the queue.
3. Inspect the key policy.
4. Verify that the consumer role has the required KMS permissions.
5. Check whether the key is enabled and available.
6. Review CloudTrail for KMS access-denied events.
7. Verify cross-account key permissions if applicable.

**Expected resolution:** Correct the KMS authorization configuration without granting broad permissions such as unrestricted `kms:*`.

### Scenario: Queue depth remains high even though consumers are running. What would you investigate?

**Investigation:**

1. Compare message publishing and deletion rates.
2. Inspect `ApproximateNumberOfMessagesVisible`.
3. Inspect `ApproximateNumberOfMessagesNotVisible`.
4. Check `ApproximateAgeOfOldestMessage`.
5. Review application exceptions and downstream dependency latency.
6. Check consumer concurrency and processing duration.
7. Inspect the DLQ for repeatedly failing messages.

**Possible causes:**

- Insufficient consumer capacity.
- Slow database queries.
- Downstream API timeouts.
- Visibility timeout misconfiguration.
- Repeated processing failures.
- Consumer deletion failures.

Scale consumers only after identifying whether the bottleneck is compute, database capacity, or a downstream dependency.

### Scenario: Messages are being processed, but CloudTrail does not show SendMessage events. What is wrong?

The most likely explanation is that SQS data events have not been configured for the queue.

Management events and data events have different logging behavior. Configure a CloudTrail advanced event selector for the required SQS queue resources and verify the destination and trail configuration.

### Scenario: The DLQ suddenly contains thousands of messages. How would you respond?

**Response procedure:**

1. Alert the responsible service team.
2. Identify when the DLQ backlog started growing.
3. Inspect representative messages and failure metadata.
4. Correlate failures with application deployments and dependency incidents.
5. Determine whether the cause is transient or permanent.
6. Restore the consumer or downstream dependency.
7. Validate processing with a small controlled sample.
8. Redrive messages at a controlled rate.
9. Monitor the source queue and DLQ during recovery.

Do not immediately redrive the entire DLQ into an unhealthy consumer system.

### Scenario: A producer in another AWS account cannot publish to an SQS queue.

Check:

- The queue resource policy.
- The producer role's identity policy.
- The exact queue ARN.
- Cross-account trust and principal configuration.
- KMS key policy and permissions if SSE-KMS is enabled.
- Applicable service control policies and explicit denies.
- VPC endpoint policies if the producer uses an endpoint.

Cross-account access requires the relevant resource-side and identity-side authorization.

### Scenario: The application team wants private SQS access without NAT gateway traffic.

Create an SQS interface VPC endpoint using AWS PrivateLink.

Enable private DNS if appropriate, configure endpoint security groups, and apply an endpoint policy restricting access to required queues and actions.

Validate DNS resolution and connectivity from the application subnets.

### Scenario: Queue depth is low, but customers report delayed order processing.

Queue depth alone may hide latency problems.

Investigate:

- `ApproximateAgeOfOldestMessage`.
- Consumer processing duration.
- Database query latency.
- Downstream API response times.
- Worker scheduling delays.
- Message retry behavior.
- Application-level timestamps and trace spans.

A small backlog can still produce unacceptable latency when processing is slow or consumers are intermittently unavailable.

## Key Takeaways

- Secure SQS through least-privilege IAM policies, restrictive queue policies, TLS, and encryption at rest.
- SSE-KMS provides customer-managed key control but requires correct KMS key policies and application permissions.
- Use VPC endpoints for private SQS connectivity and CloudTrail for API auditing, including explicitly configured data events.
- Monitor queue depth, oldest message age, in-flight messages, consumer performance, and DLQ activity together.
- Combine CloudWatch metrics with structured logs, distributed tracing, and controlled recovery procedures for production observability.