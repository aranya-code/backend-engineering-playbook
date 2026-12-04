# 06- Enabling Server-Side Encryption

## Overview

Amazon Simple Notification Service (SNS) supports server-side encryption (SSE) to protect message data at rest. When SSE is enabled, SNS encrypts published messages before storing them and decrypts them when delivering them to authorized subscribers.

SNS uses AWS Key Management Service (AWS KMS) customer-managed keys or supported AWS-managed keys to protect message data. Encryption is transparent to publishers and subscribers: applications continue using the normal SNS publishing and subscription APIs.

SSE is important when messaging systems handle:

- Customer information and personal data.
- Financial and payment-related events.
- Healthcare or other regulated information.
- Internal business events containing confidential data.
- Data subject to organizational encryption-at-rest requirements.

Encryption at rest is only one part of message security. It does not replace TLS, IAM authorization, topic and queue policies, payload minimization, or consumer-side access controls.

## How SNS Server-Side Encryption Works

SNS integrates with AWS KMS to generate and manage encryption keys. When a publisher sends a message to an encrypted topic, SNS obtains the data key material needed to encrypt the message.

The message is encrypted before SNS stores it. When SNS delivers the message to a subscriber, SNS decrypts the stored message as part of the delivery process.

The application does not need to encrypt or decrypt the message itself when using SNS SSE.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant SNS as SNS Topic
    participant KMS as AWS KMS
    participant S as SNS Storage
    participant Q as Subscriber Queue

    P->>SNS: Publish message over TLS
    SNS->>KMS: Generate data key
    KMS-->>SNS: Plaintext and encrypted data key
    SNS->>SNS: Encrypt message using data key
    SNS->>S: Store encrypted message
    SNS->>KMS: Decrypt data key when required
    KMS-->>SNS: Plaintext data key
    SNS->>SNS: Decrypt message
    SNS->>Q: Deliver message over service integration
```

The diagram illustrates the logical encryption lifecycle. SNS manages data-key caching and KMS interactions internally; it does not necessarily make a separate KMS API call for every message.

### Encryption components

| Component | Responsibility |
|---|---|
| SNS topic | Accepts messages and manages encrypted message storage |
| AWS KMS key | Protects the data keys used for message encryption |
| Data key | Encrypts and decrypts message data |
| Publisher IAM role | Authorizes publishing to the topic |
| KMS key policy | Controls which principals and AWS services can use the key |
| Subscriber | Receives messages through the configured delivery protocol |

## Encryption at Rest vs Encryption in Transit

SNS SSE protects message data at rest. Communication security is handled separately.

| Security layer | Protection mechanism |
|---|---|
| Publisher to SNS | TLS |
| SNS message storage | SNS server-side encryption |
| SNS to SQS subscriber | AWS service integration and configured encryption controls |
| SQS message storage | SQS server-side encryption, if enabled |
| Consumer to SQS | TLS |
| Application database | Database encryption configuration |

Enabling SNS SSE does not automatically enable SSE for an SQS subscription queue. If messages are stored in SQS, configure encryption on the queue independently.

For a backend architecture using SNS and SQS, review the encryption configuration of every service that stores a copy of the message.

## AWS KMS Key Options

SNS SSE uses AWS KMS keys to protect message data.

The main key choices are:

| Key type | Description | Operational considerations |
|---|---|---|
| AWS-managed key | Key managed by AWS for the service | Limited key-policy customization |
| Customer-managed key | Key managed in the customer's AWS account | Greater control over policy, rotation, auditing, and lifecycle |

The key choice affects governance and operational responsibility.

### AWS-managed keys

AWS-managed keys are created and managed by AWS for supported services.

Advantages:

- Minimal key-management overhead.
- No need to create and maintain a dedicated customer-managed key.
- Suitable for workloads with less restrictive key-control requirements.

Limitations:

- Limited control over key policy.
- Less flexibility for cross-account and specialized access requirements.
- Customer-controlled key lifecycle and policy management are not available in the same way as customer-managed keys.

### Customer-managed keys

A customer-managed KMS key provides control over key policies, grants, rotation settings, and administrative access.

Use a customer-managed key when requirements include:

- Explicit control over encryption permissions.
- Separation of duties between application and security teams.
- Cross-account service integration.
- Auditable key administration.
- Controlled key lifecycle and rotation.
- Compliance requirements that mandate customer-managed encryption keys.

Customer-managed keys introduce additional responsibilities. Incorrect key policies, disabled keys, or scheduled key deletion can interrupt message publishing or delivery.

## Creating a Customer-Managed KMS Key

Create a symmetric encryption key for SNS message encryption.

```bash
aws kms create-key \
  --description "KMS key for SNS message encryption" \
  --key-usage ENCRYPT_DECRYPT \
  --origin AWS_KMS
```

The response includes a key ARN and key ID.

Example:

```json
{
  "KeyMetadata": {
    "KeyId": "12345678-abcd-1234-abcd-123456789012",
    "Arn": "arn:aws:kms:ap-south-1:123456789012:key/12345678-abcd-1234-abcd-123456789012",
    "KeyUsage": "ENCRYPT_DECRYPT",
    "KeyState": "Enabled",
    "KeySpec": "SYMMETRIC_DEFAULT"
  }
}
```

Store the key ARN in infrastructure configuration.

Set a human-readable alias:

```bash
aws kms create-alias \
  --alias-name alias/sns-message-encryption \
  --target-key-id 12345678-abcd-1234-abcd-123456789012
```

An alias improves operational readability, but the SNS topic encryption configuration should reference the appropriate KMS key identifier or ARN.

### Enable automatic key rotation

For a customer-managed symmetric encryption key:

```bash
aws kms enable-key-rotation \
  --key-id 12345678-abcd-1234-abcd-123456789012
```

Verify rotation configuration:

```bash
aws kms get-key-rotation-status \
  --key-id 12345678-abcd-1234-abcd-123456789012
```

Automatic rotation changes the backing key material while preserving the logical KMS key. It does not require applications to re-encrypt existing SNS messages manually.

Rotation does not protect against key deletion or disabling. Those operations require separate controls.

## KMS Permissions for SNS

SNS needs permission to use the configured KMS key.

The key policy must authorize the relevant AWS service integration and principals according to the SNS SSE model.

There are two important permission categories:

- Publisher-side permissions that allow publishing to an encrypted topic.
- SNS service permissions that allow SNS to use the KMS key for encryption and decryption.

For customer-managed keys, ensure that the key policy permits the required KMS operations and that the publisher's IAM role has the necessary permissions.

Typical KMS actions involved in SNS SSE include:

- `kms:GenerateDataKey`
- `kms:Decrypt`

The exact permissions depend on the integration, key policy, and publishing workflow. Do not assume that granting `sns:Publish` alone is sufficient for every customer-managed key configuration.

### Example key policy statement

The following statement illustrates granting the SNS service permission to use a key for a specific topic. Validate the supported condition keys and service-principal behavior for the target Region and integration before deploying.

```json
{
  "Sid": "AllowSNSForSpecificTopic",
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:aws:sns:topicArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  }
}
```

A key policy is a resource-based policy attached to the KMS key. The `"Resource": "*"` value in a KMS key policy statement refers to the key to which the policy is attached; it does not grant access to every KMS key.

The encryption-context condition restricts use to the specified SNS topic when that context is supported for the operation.

### Publisher IAM permissions

A publisher using a customer-managed key may need KMS permissions in addition to `sns:Publish`.

Example identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishToOrderEvents",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    },
    {
      "Sid": "UseSNSMessageEncryptionKey",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/12345678-abcd-1234-abcd-123456789012"
    }
  ]
}
```

This is an example permission set, not a universal policy template. Confirm the exact permissions required by the SNS SSE integration and the configured key policy. Prefer granting access only to the required key and topic.

## Enabling SSE on an SNS Topic

SNS SSE is configured through the topic's `KmsMasterKeyId` attribute.

The attribute identifies the KMS key SNS uses for message encryption.

### Create an encrypted SNS topic

```bash
aws sns create-topic \
  --name order-events \
  --attributes KmsMasterKeyId=alias/sns-message-encryption
```

The topic is created with the configured KMS key.

For a FIFO topic:

```bash
aws sns create-topic \
  --name order-events.fifo \
  --attributes \
    FifoTopic=true,KmsMasterKeyId=alias/sns-message-encryption
```

### Enable SSE on an existing topic

```bash
aws sns set-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events \
  --attribute-name KmsMasterKeyId \
  --attribute-value alias/sns-message-encryption
```

The topic can continue to use the normal SNS publishing API. Publishers do not need to change their message serialization or add application-level encryption.

### Verify encryption configuration

```bash
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:order-events
```

Inspect the `KmsMasterKeyId` attribute.

A configured key identifier confirms the topic's SSE configuration. It does not prove that every publisher and delivery path has the required permissions.

## Publishing Messages to an Encrypted Topic

Publishing to an encrypted topic uses the standard SNS API.

The application does not provide an encryption key or encrypt the message body itself.

Example using Boto3:

```python
import json
import os

import boto3


sns = boto3.client(
    "sns",
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)


def publish_order_event(
    topic_arn: str,
    event: dict,
) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
        Message=json.dumps(event),
    )

    return response["MessageId"]
```

The publisher needs:

- Permission to call `sns:Publish` on the topic.
- Required KMS permissions when using a customer-managed key, according to the configured SNS SSE integration.
- Network access to the SNS endpoint.

The application should not log sensitive message contents merely because SNS encrypts them at rest.

## SNS and SQS Encryption Together

In a common backend architecture, SNS distributes messages to multiple SQS queues.

SNS encryption protects the message while SNS stores it. Each SQS queue has its own encryption configuration.

```mermaid
flowchart TD
    P[Backend Publisher] --> T[SNS Topic]
    K1[AWS KMS Key A] -.-> T
    T --> Q1[SQS Queue A]
    T --> Q2[SQS Queue B]
    K2[AWS KMS Key B] -.-> Q1
    K3[AWS KMS Key C] -.-> Q2
    Q1 --> C1[Consumer A]
    Q2 --> C2[Consumer B]
```

The queues can use separate customer-managed keys to enforce different security boundaries.

For example:

- SNS topic key: protects the topic's stored messages.
- Billing queue key: protects billing events stored in SQS.
- Inventory queue key: protects inventory events stored in SQS.

This separation allows different teams to manage queue encryption independently.

### Configure SQS encryption

Create an encrypted SQS queue using a customer-managed key:

```bash
aws sqs create-queue \
  --queue-name billing-events \
  --attributes \
    KmsMasterKeyId=alias/sqs-billing-encryption
```

For a FIFO queue:

```bash
aws sqs create-queue \
  --queue-name billing-events.fifo \
  --attributes \
    FifoQueue=true,KmsMasterKeyId=alias/sqs-billing-encryption
```

Review the SQS key policy and queue configuration separately from the SNS topic.

### KMS permissions for SQS consumers

Consumers reading from a queue encrypted with a customer-managed key may require KMS permissions, depending on the queue configuration and data-key reuse behavior.

Review the relevant SQS SSE permissions, including:

- `kms:Decrypt` for consumers that need to decrypt encrypted queue messages.
- Permissions for the service integration to use the configured key.
- Appropriate key policies and grants.

Do not assume that SNS topic encryption automatically configures SQS encryption or grants consumer access to the queue's KMS key.

## Cross-Account SNS Encryption

Cross-account SNS subscriptions require coordination between the topic owner, subscriber account, and KMS key owner.

For example:

- Account A owns the SNS topic.
- Account B owns the SQS queue.
- Account A uses a customer-managed KMS key for SNS SSE.
- Account B's consumer role reads from the queue.

The design must account for:

- SNS topic resource policy.
- SQS queue resource policy.
- KMS key policy.
- Publisher identity permissions.
- Subscriber identity permissions.
- Cross-account service integration requirements.

A cross-account subscription that works without encryption may fail after SSE is enabled if the required KMS permissions are missing.

For cross-account deployments, test the complete publish-and-deliver path using the actual IAM roles and resource policies. Do not validate only the topic's encryption attribute.

## Infrastructure as Code with Terraform

Terraform can manage the KMS key, alias, SNS topic, and key policy.

The following example creates a customer-managed key and an encrypted SNS topic.

```hcl
resource "aws_kms_key" "sns" {
  description             = "KMS key for SNS message encryption"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  policy = data.aws_iam_policy_document.sns_key.json
}

resource "aws_kms_alias" "sns" {
  name          = "alias/sns-message-encryption"
  target_key_id = aws_kms_key.sns.key_id
}

data "aws_iam_policy_document" "sns_key" {
  statement {
    sid    = "EnableAccountAdministration"
    effect = "Allow"

    principals {
      type = "AWS"
      identifiers = [
        "arn:aws:iam::123456789012:root"
      ]
    }

    actions   = ["kms:*"]
    resources = ["*"]
  }

  statement {
    sid    = "AllowSNSServiceUse"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "kms:GenerateDataKey",
      "kms:Decrypt"
    ]

    resources = ["*"]

    condition {
      test     = "StringEquals"
      variable = "kms:EncryptionContext:aws:sns:topicArn"

      values = [
        "arn:aws:sns:ap-south-1:123456789012:order-events"
      ]
    }
  }
}

resource "aws_sns_topic" "order_events" {
  name              = "order-events"
  kms_master_key_id = aws_kms_key.sns.arn

  depends_on = [
    aws_kms_alias.sns
  ]
}
```

The example uses a topic-specific encryption-context condition. Ensure that the policy's encryption context and service-principal requirements match the actual SNS integration.

The account-root statement enables IAM policies in the account to delegate permissions, subject to the key policy. In production, separate key administration from application key usage and avoid giving application roles broad administrative permissions.

### Terraform publisher permissions

An application role can receive narrowly scoped permissions:

```hcl
data "aws_iam_policy_document" "publisher" {
  statement {
    sid       = "PublishOrderEvents"
    effect    = "Allow"
    actions   = ["sns:Publish"]
    resources = [aws_sns_topic.order_events.arn]
  }

  statement {
    sid    = "UseSNSKmsKey"
    effect = "Allow"

    actions = [
      "kms:GenerateDataKey",
      "kms:Decrypt"
    ]

    resources = [
      aws_kms_key.sns.arn
    ]
  }
}
```

This policy is illustrative. Verify whether the publisher principal requires these KMS operations for the chosen SNS SSE configuration and ensure that the key policy also permits the intended use.

## Integrating Encryption into Django and FastAPI

Application frameworks do not need to implement SNS SSE themselves. Encryption is configured at the AWS resource level.

Django and FastAPI applications should focus on:

- Using workload IAM roles.
- Publishing only to authorized topic ARNs.
- Avoiding static AWS credentials.
- Keeping event payloads free of unnecessary sensitive data.
- Handling KMS access failures as infrastructure or authorization errors.
- Using transactional outbox publishing for durable event delivery.

### Workload identity

For workloads running on AWS:

| Runtime | Recommended identity mechanism |
|---|---|
| Amazon ECS | Task IAM role |
| Amazon EKS | EKS Pod Identity or IAM Roles for Service Accounts |
| AWS Lambda | Execution role |
| EC2 | Instance profile |
| Local development | AWS IAM Identity Center or another approved credential provider |

Do not place KMS credentials or AWS access keys in Django settings, FastAPI environment files, Docker images, or source control.

### Error handling

A publisher should distinguish between authorization errors and transient service failures.

Examples include:

| Failure | Likely cause | Response |
|---|---|---|
| `AccessDenied` | IAM or KMS key policy denies an operation | Correct permissions; do not retry indefinitely |
| `KMSDisabledException` | Key is disabled | Restore the key through an authorized operational process |
| `KMSInvalidStateException` | Key is not usable in its current state | Investigate key state and lifecycle |
| Throttling | Request rate exceeds a service limit | Use bounded exponential backoff with jitter |
| Network timeout | Request outcome may be unknown | Retry safely using stable event identity |

A timeout does not always mean SNS rejected the request. The message may have been accepted even though the publisher did not receive the response. Use stable event IDs and idempotent consumers to handle ambiguous outcomes.

## Key Rotation and Lifecycle Management

Customer-managed KMS keys can use automatic rotation.

Rotation changes the key material used for new cryptographic operations while preserving the logical key identity.

Important operational considerations:

- Existing encrypted data remains decryptable through the KMS key.
- Applications continue referencing the same logical key.
- Rotation does not remove old key material needed for decryption.
- Disabling the key can interrupt SNS encryption or decryption operations.
- Scheduling key deletion can make encrypted data permanently inaccessible after deletion completes.

Do not delete a key merely because a topic has been migrated to another key. Verify that no retained data, backups, subscriptions, or other integrations still depend on it.

### Key replacement

When replacing a customer-managed key:

1. Create the new key.
2. Configure its key policy.
3. Validate the required service and publisher permissions.
4. Update the SNS topic's KMS key attribute.
5. Publish test messages.
6. Verify delivery to all subscriptions.
7. Monitor KMS and SNS failures.
8. Retain the old key until its dependencies and retention requirements are resolved.

Key replacement is an operational migration, not simply a configuration edit.

## Monitoring and Auditing

Use CloudWatch and AWS CloudTrail to monitor encryption-related operations.

### CloudWatch

Monitor:

- SNS publishing failures.
- SNS delivery failures.
- SQS queue backlog.
- Consumer processing failures.
- KMS throttling and service errors where corresponding metrics are available.

SNS and KMS metrics provide service-level signals. Application logs should provide event IDs and correlation IDs so operators can trace a message through the publishing and consumption pipeline.

### CloudTrail

CloudTrail records supported KMS API activity and SNS management operations.

Use it to investigate:

- KMS key policy changes.
- Key disabling and deletion scheduling.
- Key rotation configuration changes.
- SNS topic encryption configuration changes.
- Access-denied events involving KMS operations.

CloudTrail management events do not automatically provide a complete record of every application message payload. Avoid treating CloudTrail as a message audit archive.

For sensitive event systems, maintain a separate application-level audit record containing event identity, actor, timestamp, and relevant business metadata without unnecessarily duplicating confidential payloads.

## Reliability and Disaster Recovery

SNS SSE introduces a dependency on KMS key availability and permissions.

A topic may be correctly configured but fail to publish or deliver messages if its KMS key is disabled, inaccessible, or incorrectly configured.

Production recommendations:

- Keep customer-managed keys enabled.
- Restrict key administration to authorized roles.
- Monitor key state and policy changes.
- Protect against accidental key deletion.
- Use tested infrastructure deployment procedures.
- Document key recovery and replacement operations.
- Include KMS dependencies in disaster recovery plans.

For cross-Region recovery, plan for the regional scope of SNS topics and KMS keys. A KMS key in one Region cannot simply be assumed to serve an SNS topic in another Region.

If a multi-Region architecture is required, design the encryption and key-management strategy for each Region and test failover independently.

## Cost Considerations

SNS SSE can introduce KMS-related costs in addition to SNS usage.

Costs may include:

- KMS key storage or management charges where applicable.
- KMS API requests.
- SNS publishing and delivery requests.
- SQS requests and encryption operations.
- CloudWatch monitoring.
- CloudTrail logging and storage.

SNS manages data-key caching internally, so KMS request volume is not necessarily equal to SNS message volume.

Estimate costs using actual publishing patterns, subscription count, key configuration, and current AWS pricing.

Do not disable encryption solely to reduce KMS costs without evaluating the security and compliance requirements.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Enabling SNS SSE but not SQS SSE | Queue copies have separate encryption configuration | Configure encryption for every storage destination |
| Granting `sns:Publish` without reviewing KMS access | Customer-managed key use may be denied | Validate IAM and key policies together |
| Using overly broad KMS permissions | Increases the impact of compromised roles | Restrict access to required keys and operations |
| Disabling a key during deployment cleanup | SNS may fail to encrypt or decrypt messages | Validate dependencies before key lifecycle changes |
| Assuming rotation re-encrypts all data immediately | Rotation changes backing key material, not the logical key | Understand KMS rotation and retention behavior |
| Assuming SSE protects data in transit | SSE addresses encryption at rest | Use TLS and secure service integrations |
| Assuming SNS SSE encrypts SQS storage | Each service has independent encryption configuration | Enable SQS SSE separately |
| Logging full event payloads | Sensitive data can leak through application logs | Log event IDs and approved metadata |
| Ignoring cross-account KMS policies | Subscription delivery can fail despite a valid topic policy | Test the complete cross-account delivery path |
| Deleting an old key immediately after migration | Retained encrypted data may become inaccessible | Retain keys until all dependencies are resolved |

## Production Security Checklist

### KMS configuration

- [ ] Customer-managed key selected where required.
- [ ] Key policy reviewed.
- [ ] Key administration separated from application usage.
- [ ] Automatic rotation enabled where appropriate.
- [ ] Key deletion protection and recovery procedures documented.
- [ ] Required SNS service permissions validated.

### SNS configuration

- [ ] `KmsMasterKeyId` configured.
- [ ] Topic resource policy follows least privilege.
- [ ] Publisher roles have only required permissions.
- [ ] Test publication succeeds.
- [ ] Delivery to every subscriber is verified.

### Subscriber configuration

- [ ] SQS encryption configured independently.
- [ ] Queue policy permits only intended SNS topics.
- [ ] Consumer roles have required permissions.
- [ ] KMS permissions for encrypted queue access are validated.
- [ ] Sensitive payloads are not unnecessarily logged.

### Operations

- [ ] KMS and SNS failures are monitored.
- [ ] Key lifecycle changes are audited.
- [ ] Key replacement procedures are tested.
- [ ] Disaster recovery includes KMS dependencies.
- [ ] Cross-account access is tested where applicable.
- [ ] Encryption configuration is managed through reviewed infrastructure changes.

## Key Takeaways

- SNS server-side encryption protects message data at rest using AWS KMS and is transparent to normal SNS publishers and subscribers.
- Customer-managed keys provide greater control over key policies, rotation, auditing, and lifecycle, but require careful IAM and KMS permission management.
- SNS and SQS encryption are independent configurations; enable and validate encryption for every service that stores a message copy.
- Key disabling, deletion, or incorrect policies can interrupt publishing and delivery, so key lifecycle management must be part of production operations and disaster recovery.
- Use TLS, least-privilege IAM, secure logging, CloudTrail auditing, and application-level data protection alongside server-side encryption.