# 05- Security and Access Control Questions

## Overview

Security and access control in Amazon Simple Notification Service (SNS) determine who can publish messages, manage topics and subscriptions, subscribe endpoints, and receive notifications.

SNS security is based primarily on AWS Identity and Access Management (IAM), SNS topic resource policies, subscription authorization, and encryption through AWS Key Management Service (KMS).

For production backend systems, security must cover the entire message lifecycle:

- Publisher authentication and authorization.
- Topic-level access control.
- Subscription creation and endpoint ownership.
- Cross-account publishing and subscription access.
- Encryption at rest and in transit.
- Protection against unauthorized or spoofed HTTP/S notifications.
- Auditability and operational monitoring.

A secure SNS architecture uses least-privilege permissions and separates publishing, subscription management, and message consumption responsibilities.

## SNS Security Architecture

SNS security operates across multiple layers.

| Security layer | Responsibility |
|---|---|
| IAM identity policies | Control what an AWS identity can do with SNS resources |
| Topic resource policies | Control which principals can access a topic |
| Subscription confirmation | Verify ownership or authorization of subscription endpoints |
| KMS | Encrypt topic messages at rest and control encryption key usage |
| TLS | Protect communication between publishers, SNS, and supported endpoints |
| SNS message signature validation | Verify that HTTP/S notifications originated from SNS |
| CloudTrail | Audit supported SNS API activity |
| CloudWatch | Monitor delivery failures and operational anomalies |

### Security request lifecycle

```mermaid
flowchart TD
    A[Backend Publisher] --> B[IAM Authentication]
    B --> C{IAM Authorization}
    C -->|Denied| D[Reject Request]
    C -->|Allowed| E[SNS Topic]
    E --> F{Topic Resource Policy}
    F -->|Denied| D
    F -->|Allowed| G[Encrypt Message with KMS]
    G --> H[Subscription Evaluation]
    H --> I[Deliver Notification]
    I --> J[Subscriber Authentication and Validation]
    J --> K[Process Message]
    E --> L[CloudTrail and CloudWatch]
```

IAM authorization and topic resource policies are separate controls. A successful publisher authentication does not automatically authorize publishing to every SNS topic.

## IAM Identity Policies

### What is an IAM identity policy?

An IAM identity policy is attached to an IAM user, group, or role and defines which AWS actions that identity can perform.

For SNS, identity policies commonly control operations such as:

- `sns:Publish`
- `sns:Subscribe`
- `sns:Unsubscribe`
- `sns:CreateTopic`
- `sns:DeleteTopic`
- `sns:SetTopicAttributes`
- `sns:ListTopics`
- `sns:GetTopicAttributes`

### Why does SNS use IAM?

SNS is a managed AWS service. Publishers and administrators need authenticated and authorized access to perform operations.

IAM provides centralized authorization without requiring applications to embed AWS credentials in source code.

### Example: Allow publishing to one topic

A backend application should receive permission to publish only to the topic it owns.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublishToOrdersTopic",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

This policy does not grant permission to create topics, delete topics, or modify subscriptions.

### Example: Allow subscription management

A deployment role may need permission to create and manage subscriptions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOrdersSubscriptions",
      "Effect": "Allow",
      "Action": [
        "sns:Subscribe",
        "sns:Unsubscribe",
        "sns:ListSubscriptionsByTopic",
        "sns:GetSubscriptionAttributes",
        "sns:SetSubscriptionAttributes"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

The deployment role should be separate from the application publishing role.

### Advantages

- Centralized permission management.
- Fine-grained access control.
- Integration with EC2 instance profiles, ECS task roles, Lambda execution roles, and EKS workload identities.
- Reduced need for long-lived credentials.
- Easier auditing and permission reviews.

### Production considerations

- Use IAM roles instead of hardcoded access keys.
- Restrict actions to the minimum required.
- Restrict resources to specific topic ARNs wherever supported.
- Separate publishing and administrative permissions.
- Review wildcard permissions regularly.
- Avoid granting `sns:*` to application workloads.

### Common interview question

**Q: Does granting `sns:Publish` allow a role to publish to every SNS topic?**

No. The effective permission depends on the applicable identity policies, resource policies, permission boundaries, service control policies, and other authorization controls. A policy granting `sns:Publish` on one topic ARN does not authorize publishing to unrelated topics.

## SNS Topic Resource Policies

### What is a topic resource policy?

An SNS topic resource policy is a resource-based policy attached directly to an SNS topic.

It defines which AWS principals can perform operations on that topic.

Unlike an identity policy, which is attached to an identity, a resource policy is attached to the topic.

### Why are resource policies important?

Resource policies are particularly important for:

- Cross-account publishing.
- Cross-account subscription management.
- Allowing specific AWS services to publish events.
- Restricting access based on AWS organization or account conditions.

### Example: Allow another AWS account to publish

Suppose:

- Account A owns the SNS topic.
- Account B runs a backend application.
- Account B must publish order events to Account A's topic.

The topic owner can attach the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalAccountPublishing",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::987654321098:root"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

The external account must also authorize its publishing identity through its own applicable IAM permissions.

### Resource policy vs identity policy

| Feature | Identity policy | Resource policy |
|---|---|---|
| Attached to | IAM identity | SNS topic |
| Defines | What an identity can access | Who can access a topic |
| Common use | Application publishing permissions | Cross-account access |
| Principal | Implicitly the attached identity | Explicitly specified |
| Cross-account access | Usually insufficient by itself | Commonly required |
| Administration | IAM | SNS topic attributes |

### Important authorization distinction

For cross-account access, the topic owner and the external account must establish compatible permissions.

A topic resource policy alone does not automatically grant the external account's application permission to use the topic.

The external identity must have the required identity-based authorization, and the topic policy must permit the external principal.

AWS Organizations service control policies, permissions boundaries, explicit denies, and other applicable controls can further restrict access.

### Common mistakes

- Assuming an IAM policy in the publisher account is sufficient for cross-account publishing.
- Using `"Principal": "*"` without restrictive conditions.
- Granting `sns:*` instead of the required actions.
- Forgetting to update the topic resource policy when changing account ownership.
- Confusing topic permissions with KMS key permissions.

## Cross-Account SNS Access

### What is cross-account SNS access?

Cross-account access allows an AWS principal in one account to interact with an SNS topic owned by another account.

A common architecture uses a central messaging account that owns shared SNS topics while multiple application accounts publish events.

### Architecture

```mermaid
flowchart LR
    subgraph AccountA["Account A - Messaging"]
        T[SNS Topic]
        Q[SQS Queue]
        T --> Q
    end

    subgraph AccountB["Account B - Orders"]
        P[Orders Backend]
    end

    subgraph AccountC["Account C - Payments"]
        C[Payments Backend]
    end

    P -->|Publish| T
    C -->|Publish| T
    T -->|Notification| Q
```

### Required configuration

Cross-account publishing generally requires:

1. An identity policy in the publisher account allowing `sns:Publish`.
2. A topic resource policy allowing the external principal.
3. KMS key permissions if the topic uses a customer-managed KMS key.
4. Appropriate network connectivity and valid AWS credentials.

### Example: Publisher identity policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishToCentralTopic",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:central-events"
    }
  ]
}
```

### Production considerations

- Use specific account IDs or IAM role ARNs instead of unrestricted principals.
- Prefer dedicated cross-account publishing roles.
- Restrict access to required topics.
- Review trust relationships and resource policies during account changes.
- Include KMS permissions in the cross-account design.
- Audit access through CloudTrail.

### Interview question

**Q: What is required for cross-account publishing to SNS?**

The publishing identity needs permission to call `sns:Publish`, and the topic resource policy must allow that external principal. If the topic uses a customer-managed KMS key, the relevant KMS authorization must also permit the required encryption operations.

## Subscription Authorization and Confirmation

### Why does SNS require subscription confirmation?

SNS supports multiple endpoint types, including HTTP/S endpoints, email addresses, and SQS queues.

A subscription confirmation mechanism helps prevent unauthorized subscriptions to endpoints that the requester does not control.

For supported subscription protocols, SNS sends a confirmation request to the endpoint. The subscription becomes active after the confirmation process is completed.

### Subscription lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingConfirmation
    PendingConfirmation --> Confirmed: ConfirmSubscription
    PendingConfirmation --> Deleted: Confirmation not completed
    Confirmed --> Active: Notifications enabled
    Active --> Unsubscribed: Unsubscribe
    Unsubscribed --> [*]
```

### Example: HTTP/S subscription confirmation

When an HTTP/S endpoint subscribes to an SNS topic, SNS sends a confirmation notification containing a confirmation URL or token.

The endpoint must validate the confirmation request and complete the confirmation process.

The subscription confirmation URL should not be blindly followed from arbitrary incoming HTTP requests.

### Example: Subscription using AWS CLI

```bash
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --protocol https \
  --notification-endpoint https://api.example.com/webhooks/sns
```

The returned subscription ARN may initially be `PendingConfirmation`.

### Production considerations

- Restrict who can call `sns:Subscribe`.
- Validate endpoint ownership.
- Confirm subscriptions through controlled deployment workflows.
- Monitor pending subscriptions.
- Avoid accepting arbitrary confirmation URLs from untrusted request bodies.
- Protect subscription management permissions separately from publishing permissions.

### Interview question

**Q: Why does SNS use subscription confirmation?**

It verifies that the endpoint owner or an authorized party agrees to receive notifications. This reduces unauthorized subscriptions and unwanted message delivery.

## Encryption at Rest with AWS KMS

### What is SNS encryption at rest?

SNS supports server-side encryption (SSE) using AWS Key Management Service.

When encryption is enabled, SNS encrypts messages at rest using an AWS KMS key.

This helps protect message contents stored within the service's infrastructure.

### Why is KMS required?

Messages may contain sensitive business information such as:

- Customer identifiers.
- Order metadata.
- Transaction references.
- Internal workflow details.
- Business event payloads.

Encryption at rest reduces exposure if underlying storage media or service infrastructure is accessed outside the authorized service boundary.

### Encryption flow

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as SNS
    participant K as AWS KMS
    participant Q as Subscriber

    P->>S: Publish message
    S->>K: Request data key
    K-->>S: Encrypted data key and plaintext data key
    S->>S: Encrypt message
    S->>S: Store encrypted message
    S->>Q: Deliver notification
    Note over S,Q: Delivery uses the configured endpoint protocol
```

SNS uses envelope encryption. KMS protects the data key, while message encryption and decryption operations are performed as part of the service's encryption workflow.

### Customer-managed KMS keys

A customer-managed key provides additional control over:

- Key policies.
- Key rotation settings.
- Administrative access.
- Key usage permissions.
- Cross-account authorization.
- Key lifecycle management.

### Example: Enable topic encryption

```bash
aws sns set-topic-attributes \
  --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
  --attribute-name KmsMasterKeyId \
  --attribute-value arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

### KMS permissions

SNS may need permissions to use the configured KMS key.

For a customer-managed key, the key policy and applicable IAM permissions must allow the required operations.

Common KMS actions involved in SNS encryption include:

- `kms:GenerateDataKey`
- `kms:Decrypt`

The exact authorization requirements depend on the publisher, subscriber, and service integration.

### Example: KMS key policy statement

A simplified key policy statement allowing the SNS service to use a key under a restricted account and Region context might look like:

```json
{
  "Sid": "AllowSNSUseOfKey",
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
      "aws:SourceAccount": "123456789012"
    },
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  }
}
```

Validate the exact KMS key policy requirements for the intended SNS integration and account configuration before deployment.

### Advantages

- Encryption at rest.
- Centralized key administration.
- Auditability through AWS KMS events.
- Customer-managed key control.
- Integration with AWS security and compliance controls.

### Limitations

- KMS permissions can introduce configuration complexity.
- Key disablement or deletion can disrupt encryption-dependent operations.
- Cross-account integrations require careful key authorization.
- Encryption does not replace application-level authorization or data minimization.

### Production considerations

- Prefer customer-managed keys when key ownership and policy control are required.
- Restrict key administration to a dedicated security role.
- Enable key rotation where appropriate.
- Monitor key usage and policy changes.
- Avoid disabling or scheduling deletion of keys still required by production workloads.
- Test cross-account publishing and subscription delivery with the actual KMS configuration.

### Interview question

**Q: Does enabling SNS encryption at rest encrypt messages in transit?**

No. Server-side encryption protects messages at rest. TLS protects network communication in transit. These are separate security controls.

## Encryption in Transit

### What is encryption in transit?

Encryption in transit protects messages while they travel between publishers, SNS, and supported subscriber endpoints.

SNS API communication should use HTTPS with TLS.

HTTP/S subscriptions should also use HTTPS endpoints to protect notifications between SNS and the receiving application.

### Production recommendations

- Use HTTPS for all publisher API calls.
- Use HTTPS endpoints for webhook subscriptions.
- Require modern TLS configurations at application ingress.
- Avoid exposing internal webhook endpoints publicly without additional controls.
- Do not transmit credentials or sensitive tokens in message payloads.
- Apply network restrictions where supported by the endpoint architecture.

### Interview question

**Q: Is an encrypted SNS topic sufficient for end-to-end encryption?**

No. SNS server-side encryption protects messages at rest within the service. It does not automatically provide application-controlled end-to-end encryption. If subscribers must be the only parties able to decrypt sensitive payloads, implement application-level encryption using an appropriate key-management design.

## HTTP/S Notification Signature Validation

### Why is signature validation important?

An SNS HTTP/S subscription exposes an endpoint that receives notification requests.

Without request validation, an attacker could send forged HTTP requests to the endpoint and impersonate SNS.

SNS notification signature validation allows the receiver to verify that a notification was signed by SNS.

### Notification types

An SNS HTTP/S endpoint may receive different message types:

| Message type | Purpose |
|---|---|
| `SubscriptionConfirmation` | Requests confirmation of a subscription |
| `Notification` | Contains a published message |
| `UnsubscribeConfirmation` | Confirms an unsubscribe operation |

### HTTP notification validation lifecycle

```mermaid
sequenceDiagram
    participant SNS as Amazon SNS
    participant API as FastAPI Webhook
    participant V as Signature Validator

    SNS->>API: HTTPS notification
    API->>API: Parse notification envelope
    API->>V: Validate signature and certificate
    V-->>API: Valid or invalid
    alt Valid notification
        API->>API: Validate topic ARN and message type
        API->>API: Persist event to durable inbox
        API-->>SNS: Successful HTTP response
    else Invalid notification
        API-->>SNS: Reject request
    end
```

### Validation requirements

A production receiver should:

1. Parse the notification envelope safely.
2. Validate the SNS message signature using a trusted AWS SNS certificate.
3. Validate the certificate URL before retrieving the certificate.
4. Verify the notification's expected topic ARN.
5. Validate the expected AWS Region and message type.
6. Reject malformed or unexpected requests.
7. Persist accepted events before returning a successful response.

Use the official AWS SNS SDK or documented signature-verification implementation rather than implementing cryptographic validation manually.

### Certificate URL validation

A signature-validation implementation must not blindly fetch an arbitrary certificate URL supplied in the request.

An attacker could use a forged request to make the application retrieve an internal or malicious URL.

Restrict certificate retrieval to the expected AWS SNS certificate hostnames and supported Region-specific URL patterns. Use HTTPS and validate the certificate chain.

### Example: FastAPI webhook structure

The following example illustrates the endpoint's processing boundary. The `validate_sns_notification` function represents a trusted implementation based on AWS's documented signature-validation procedure.

```python
from fastapi import FastAPI, HTTPException, Request, status

app = FastAPI()

EXPECTED_TOPIC_ARN = (
    "arn:aws:sns:ap-south-1:123456789012:orders-events"
)


def validate_sns_notification(payload: dict) -> bool:
    """
    Delegate to a trusted AWS SNS signature-validation
    implementation that validates the signature and certificate.
    """
    raise NotImplementedError


async def persist_notification(payload: dict) -> None:
    """
    Persist the notification in a durable inbox before acknowledging it.
    """
    raise NotImplementedError


@app.post("/webhooks/sns")
async def receive_sns_notification(request: Request):
    try:
        payload = await request.json()
    except ValueError as exc:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid JSON",
        ) from exc

    if not isinstance(payload, dict):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid notification envelope",
        )

    if not validate_sns_notification(payload):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid SNS signature",
        )

    if payload.get("TopicArn") != EXPECTED_TOPIC_ARN:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Unexpected SNS topic",
        )

    message_type = payload.get("Type")

    if message_type not in {
        "Notification",
        "SubscriptionConfirmation",
        "UnsubscribeConfirmation",
    }:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Unsupported SNS message type",
        )

    await persist_notification(payload)

    return {"status": "accepted"}
```

This is an architectural example, not a complete signature-validation implementation. The confirmation and unsubscribe workflows should be handled explicitly using the validated notification data and controlled application logic.

### Production considerations

- Never trust the request body merely because it contains an SNS-looking envelope.
- Validate signatures before processing business events.
- Validate the topic ARN against an allowlist.
- Persist notifications before acknowledging successful delivery.
- Make notification processing idempotent.
- Apply request-size limits and rate controls at the ingress layer.
- Avoid logging sensitive message bodies.
- Use a durable inbox and asynchronous workers for expensive processing.

### Common mistakes

- Validating only the `TopicArn` without validating the signature.
- Trusting a `SigningCertURL` without restricting its hostname.
- Following confirmation URLs from untrusted requests.
- Processing the business operation before durable persistence.
- Returning HTTP success before the event is safely stored.

## SNS-to-SQS Access Control

### Why does SNS-to-SQS require additional permissions?

When SNS delivers a message to an SQS queue, SNS must be authorized to send messages to that queue.

The SQS queue policy controls whether SNS can call `sqs:SendMessage`.

This is separate from the permissions used by an application consuming messages from SQS.

### Architecture

```mermaid
flowchart LR
    P[Publisher] --> T[SNS Topic]
    T -->|sqs:SendMessage| Q[SQS Queue]
    W[Worker IAM Role] -->|sqs:ReceiveMessage| Q
    W -->|sqs:DeleteMessage| Q
```

### Example: SQS queue resource policy

The following policy allows one SNS topic to deliver messages to a queue.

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

The `aws:SourceArn` condition restricts delivery to the intended topic and helps prevent unauthorized service-mediated access.

### Separate publisher and consumer permissions

| Component | Required responsibility |
|---|---|
| Backend publisher | Publish to the SNS topic |
| SNS service | Send messages to the SQS queue |
| Worker role | Receive and delete messages from SQS |
| Queue administrator | Manage queue configuration and policies |

The worker should not need `sns:Publish` simply because it consumes notifications from an SQS queue.

### Production considerations

- Restrict the queue policy to the exact topic ARN.
- Use `aws:SourceAccount` where appropriate.
- Keep publisher and consumer roles separate.
- Configure encryption for the SQS queue independently.
- If the queue uses a customer-managed KMS key, authorize the required SNS and consumer key operations.
- Monitor SNS delivery failures separately from SQS processing failures.

### Interview question

**Q: Does SNS need `sqs:ReceiveMessage` permission to deliver messages to SQS?**

No. SNS needs permission to send messages to the queue through `sqs:SendMessage`. The consumer requires `sqs:ReceiveMessage` and usually `sqs:DeleteMessage` to process messages.

## IAM Roles for AWS Services Publishing to SNS

### What is service-to-service authorization?

AWS services such as EventBridge, CloudWatch, and other supported integrations can publish notifications to SNS topics.

The topic resource policy must authorize the relevant service principal and should restrict the source resource.

### Example: Allow EventBridge to publish

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEventBridgePublishing",
      "Effect": "Allow",
      "Principal": {
        "Service": "events.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:system-alerts",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:events:ap-south-1:123456789012:rule/production-alerts"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

The service principal and source ARN must match the actual AWS service integration.

### Why restrict the source ARN?

A broad service-principal permission may allow unintended resources using the same service to publish to the topic.

Restricting the source ARN limits the authorization to the expected rule or resource.

### Production recommendations

- Use the exact service principal.
- Restrict access using source ARN and source account conditions where supported.
- Avoid wildcard source resources.
- Review service integration documentation for required permissions.
- Test delivery after policy changes.

## Preventing Confused Deputy Problems

### What is the confused deputy problem?

A confused deputy problem occurs when a trusted service is tricked into using its permissions on behalf of an unauthorized party.

For SNS integrations, overly broad service-principal policies can allow unintended resources to publish through an authorized AWS service.

### Example

A topic policy allows EventBridge to publish without restricting the source rule.

Another account or resource may be able to exploit the broad authorization under certain configurations.

### Mitigation

Use conditions such as:

- `aws:SourceArn`
- `aws:SourceAccount`

Where supported, these conditions bind service-mediated access to the expected resource and account.

### Interview question

**Q: How do you prevent the confused deputy problem when allowing AWS services to publish to SNS?**

Restrict the service principal using the expected source ARN and source account conditions. Avoid unrestricted service-principal permissions.

## Protecting Sensitive Data in SNS Messages

### Why is data minimization important?

SNS distributes messages to multiple subscribers. Each subscription creates another destination where message data may be stored, processed, logged, or exposed.

Publishing unnecessary sensitive data increases the impact of a compromised subscriber.

### Recommended event design

Prefer publishing identifiers and non-sensitive metadata rather than complete database records.

Example:

```json
{
  "event_id": "evt-8f12a4",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-27T08:30:00Z",
  "data": {
    "order_id": "ord-10293",
    "customer_id": "cus-8821",
    "status": "created"
  }
}
```

A subscriber that needs additional details can retrieve them through an authenticated internal API.

### Security recommendations

- Do not publish passwords, access tokens, or API keys.
- Avoid publishing payment card data or unnecessary personal information.
- Use references to protected data where appropriate.
- Encrypt sensitive fields at the application level when required.
- Restrict subscriber access to the minimum required data.
- Apply retention and deletion policies to downstream storage.
- Avoid logging complete notification payloads.

### SNS encryption vs application-level encryption

| Feature | SNS server-side encryption | Application-level encryption |
|---|---|---|
| Protects data at rest | Yes | Depends on storage and implementation |
| Publisher controls plaintext | Yes | Yes |
| Subscriber requires decryption key | Not necessarily for normal delivery | Yes |
| Protects data from authorized service processing | No | Can protect selected payload fields |
| Key management | AWS KMS | Application-managed or KMS-backed |
| Typical use | Encryption at rest | Sensitive fields and end-to-end confidentiality requirements |

## CloudTrail Auditing and Monitoring

### Why is auditing important?

SNS security is not complete without visibility into changes to topics, policies, subscriptions, and permissions.

AWS CloudTrail records supported SNS API activity, helping teams investigate configuration changes and suspicious access patterns.

### Operations worth auditing

| Operation | Security significance |
|---|---|
| `CreateTopic` | New messaging resource creation |
| `DeleteTopic` | Topic deletion |
| `SetTopicAttributes` | Topic policy and configuration changes |
| `Subscribe` | New endpoint registration |
| `Unsubscribe` | Subscription removal |
| `ConfirmSubscription` | Subscription activation |
| `Publish` | Message publishing activity |
| `AddPermission` | Topic permission changes |
| `RemovePermission` | Topic permission removal |

CloudTrail event availability and recording behavior depend on the API and event configuration. Verify the required event types in the account's CloudTrail configuration.

### CloudWatch monitoring

Useful SNS metrics include:

| Metric | Operational purpose |
|---|---|
| `NumberOfMessagesPublished` | Publishing volume |
| `NumberOfNotificationsDelivered` | Successful notification delivery |
| `NumberOfNotificationsFailed` | Delivery failures |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to a subscription DLQ |
| `NumberOfNotificationsDeliveredToDlq` | Notifications successfully delivered to a subscription DLQ |

Metric availability and dimensions vary by protocol and integration.

### Security monitoring recommendations

- Alert on unexpected topic policy changes.
- Monitor unusual publishing volume.
- Monitor subscription creation and deletion.
- Detect repeated delivery failures.
- Monitor KMS key policy changes and key disablement.
- Review CloudTrail events for unexpected principals.
- Correlate SNS delivery metrics with downstream consumer metrics.

### Production consideration

SNS delivery success does not guarantee successful business processing.

For SNS-to-SQS architectures, monitor both:

1. SNS delivery to the SQS queue.
2. SQS message processing by application workers.

This distinction is essential for detecting failures beyond the SNS boundary.

## Infrastructure as Code Security

### Why manage SNS security through Infrastructure as Code?

Manual security configuration can introduce inconsistent permissions across environments.

Infrastructure as Code makes topic policies, subscriptions, encryption, and queue permissions reviewable and reproducible.

### Terraform example

```hcl
resource "aws_sns_topic" "orders" {
  name              = "orders-events"
  kms_master_key_id = aws_kms_key.sns.arn

  tags = {
    Environment = "production"
    Service     = "orders"
    ManagedBy   = "terraform"
  }
}

resource "aws_sns_topic_policy" "orders" {
  arn = aws_sns_topic.orders.arn

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrdersPublisher"
        Effect = "Allow"

        Principal = {
          AWS = "arn:aws:iam::123456789012:role/orders-api-role"
        }

        Action = [
          "sns:Publish"
        ]

        Resource = aws_sns_topic.orders.arn
      }
    ]
  })
}

resource "aws_sqs_queue" "orders" {
  name = "orders-notifications"
}

resource "aws_sqs_queue_policy" "orders" {
  queue_url = aws_sqs_queue.orders.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowSNSDelivery"
        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.orders.arn

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.orders.arn
          }

          StringEquals = {
            "aws:SourceAccount" = "123456789012"
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic_subscription" "orders_to_sqs" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders.arn
}
```

The example assumes that the referenced KMS key is defined separately and that the deployment identity has the required permissions.

### CI/CD security checks

Include the following checks in infrastructure pipelines:

- Reject wildcard principals unless explicitly approved.
- Detect unrestricted `sns:*` permissions.
- Validate topic resource policies.
- Verify source ARN restrictions for AWS service principals.
- Check KMS key policy configuration.
- Detect unencrypted production topics where encryption is required.
- Review cross-account access changes.
- Require approval for production security-policy changes.

Tools such as Checkov, tfsec, and policy-as-code frameworks can help enforce these controls.

## Common Security Mistakes

| Mistake | Why it is dangerous | Recommended approach |
|---|---|---|
| Using wildcard principals | Allows broader access than intended | Restrict principals to specific roles, accounts, or services |
| Granting `sns:*` to application roles | Gives unnecessary administrative permissions | Grant only required actions |
| Ignoring topic resource policies | Cross-account and service access may be misconfigured | Review identity and resource policies together |
| Skipping HTTP/S signature validation | Allows forged notification requests | Validate signatures and topic ARN |
| Trusting arbitrary certificate URLs | Can create SSRF vulnerabilities | Restrict certificate retrieval to trusted SNS URLs |
| Enabling SSE without checking KMS policies | Delivery or publishing may fail | Validate KMS permissions for the full workflow |
| Exposing sensitive payloads | Increases downstream data exposure | Minimize event payloads |
| Using broad service principals | Can create confused deputy risks | Restrict source ARN and account |
| Sharing publishing and administrative roles | Increases the impact of credential compromise | Separate responsibilities |
| Ignoring CloudTrail | Security changes become harder to investigate | Audit configuration and access events |

## Senior-Level Interview Questions

### Q: What is the difference between IAM policies and SNS topic policies?

IAM policies are identity-based policies attached to users or roles. SNS topic policies are resource-based policies attached to topics. Both participate in authorization, and topic policies are particularly important for cross-account access and service-to-service publishing.

### Q: Can an IAM role publish to an SNS topic in another AWS account?

Yes. The publisher role needs an identity policy allowing `sns:Publish`, and the destination topic's resource policy must allow that role or its account. KMS permissions must also be configured if a customer-managed key is used.

### Q: How do you secure an SNS HTTP/S endpoint?

Use HTTPS, validate SNS message signatures, restrict accepted topic ARNs, validate notification types, protect confirmation workflows, persist notifications before acknowledging them, and process events idempotently.

### Q: Does SNS SSE protect message contents from subscribers?

No. SSE protects messages at rest within SNS. Subscribers receive the notification through the configured delivery protocol. Use application-level encryption if subscribers must not be able to read certain payload fields.

### Q: What happens if the KMS key used by an SNS topic is disabled?

Operations that require the key may fail, including publishing or delivery workflows that depend on encryption or decryption. Key availability and permissions must therefore be treated as production dependencies.

### Q: How would you secure a central SNS topic used by multiple AWS accounts?

Use a dedicated messaging account, explicit cross-account publisher roles, restrictive topic resource policies, KMS authorization, source-account restrictions for service principals, CloudTrail auditing, and separate subscriptions for independent consumers.

### Q: How do you prevent unauthorized AWS services from publishing to an SNS topic?

Restrict the service principal in the topic policy and use conditions such as `aws:SourceArn` and `aws:SourceAccount` where supported. Avoid unrestricted service-principal access.

### Q: Is subscription confirmation a replacement for endpoint authentication?

No. Subscription confirmation verifies authorization to receive notifications during subscription setup. It does not authenticate every subsequent HTTP/S notification. Receivers must validate incoming notifications independently.

### Q: How would you investigate an unexpected SNS message?

Inspect CloudTrail publishing events where available, identify the publishing principal, review topic resource policies and IAM permissions, verify the message's origin and expected topic, and correlate timestamps with application logs and downstream processing records.

### Q: How would you design least-privilege SNS permissions for microservices?

Assign each service a dedicated IAM role. Grant only the required SNS actions on specific topic ARNs. Keep publishing, subscription administration, and consumer permissions separate. Use resource policies for cross-account or service access and review the resulting permissions through automated infrastructure checks.

## Key Takeaways

- Secure SNS through least-privilege IAM policies, restrictive topic resource policies, and separate application responsibilities.
- Cross-account publishing requires compatible identity and resource permissions; customer-managed KMS keys introduce additional authorization requirements.
- Use KMS for encryption at rest, TLS for encryption in transit, and application-level encryption when subscriber confidentiality requires it.
- Validate SNS HTTP/S signatures, certificate URLs, topic ARNs, and notification types before accepting webhook events.
- Audit security changes with CloudTrail and monitor delivery independently from downstream message processing.