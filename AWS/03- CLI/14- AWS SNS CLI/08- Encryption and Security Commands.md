# 08- Encryption and Security Commands

## Overview

Amazon Simple Notification Service (SNS) provides security controls for protecting messages, topics, subscriptions, and communication between producers and consumers. Its security model combines IAM permissions, topic resource policies, server-side encryption, AWS KMS key policies, TLS, and subscription-level access controls.

SNS security configuration is particularly important in event-driven backend architectures where multiple services, AWS accounts, and external endpoints exchange business events.

This document covers AWS CLI commands for:

- Enabling and inspecting SNS server-side encryption.
- Configuring AWS KMS customer-managed keys.
- Managing SNS topic access policies.
- Restricting publishing and subscription management.
- Enforcing HTTPS delivery.
- Auditing SNS security configuration.
- Validating encryption and access controls.

## SNS Security Architecture

SNS security operates across several independent boundaries.

```mermaid
flowchart TD
    P[Producer Application] --> IAM[IAM Identity Policy]
    IAM --> T[SNS Topic]
    T --> RP[Topic Resource Policy]
    T --> KMS[AWS KMS Encryption]
    T --> TLS[TLS Transport]
    TLS --> S[Subscription]
    S --> C[Consumer: SQS / Lambda / HTTPS]
    KMS --> KP[KMS Key Policy]
    A[CloudTrail] -.-> T
    A -.-> KMS
```

| Security control | Responsibility |
|---|---|
| IAM identity policy | Controls actions permitted to a producer or administrator |
| SNS topic policy | Controls access to a specific topic, including cross-account and service-principal access |
| AWS KMS key policy | Controls use and administration of the encryption key |
| Server-side encryption | Protects message data at rest within SNS |
| TLS | Protects data in transit |
| HTTPS subscription | Secures delivery to external HTTP-based consumers |
| CloudTrail | Records supported SNS and KMS API activity |

These controls are complementary. For example, enabling encryption does not grant a producer permission to publish, and a topic policy does not grant permission to use a customer-managed KMS key.

## Prerequisites

Configure the AWS CLI and select the target Region.

```bash
aws configure
```

Define reusable variables:

```bash
export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="123456789012"
export TOPIC_NAME="backend-events"

export TOPIC_ARN="arn:aws:sns:${AWS_REGION}:${AWS_ACCOUNT_ID}:${TOPIC_NAME}"
```

Verify the active AWS identity:

```bash
aws sts get-caller-identity
```

Inspect the topic:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

Use an IAM role or federated identity for production workloads instead of long-lived access keys.

## Server-Side Encryption

### What Server-Side Encryption Provides

SNS server-side encryption protects message data at rest using AWS Key Management Service (KMS).

When encryption is enabled, SNS encrypts messages before storing them and decrypts them when delivering them to authorized subscribers.

Encryption does not replace access control. A principal still needs the relevant SNS permissions, and customer-managed KMS keys introduce additional key authorization requirements.

### Enable Encryption with an AWS-Managed Key

SNS supports the AWS-managed KMS key for SNS, identified by:

```text
alias/aws/sns
```

Set the topic's `KmsMasterKeyId` attribute:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name KmsMasterKeyId \
    --attribute-value alias/aws/sns \
    --region "$AWS_REGION"
```

Verify the configuration:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region "$AWS_REGION"
```

The AWS-managed key simplifies key administration, but its policy cannot be customized by the account owner.

Use a customer-managed key when the application requires explicit key-policy control, cross-account key access, or independently managed key lifecycle and audit requirements.

### Disable Server-Side Encryption

Set the key attribute to an empty value:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name KmsMasterKeyId \
    --attribute-value "" \
    --region "$AWS_REGION"
```

Verify the result:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region "$AWS_REGION"
```

Disabling encryption changes the protection applied to newly handled messages. Treat this as a security-sensitive configuration change and review its impact before execution.

## Customer-Managed KMS Keys

### When to Use a Customer-Managed Key

A customer-managed KMS key provides control over:

- Key policies and grants.
- Key administrators and users.
- Key rotation configuration.
- Key lifecycle and scheduled deletion.
- Cross-account access.
- Key usage auditing through CloudTrail.

For regulated or multi-account systems, customer-managed keys make encryption permissions and lifecycle policies easier to govern independently of SNS topic permissions.

### Create a Customer-Managed KMS Key

Create a symmetric encryption key:

```bash
aws kms create-key \
    --description "KMS key for SNS backend events" \
    --key-usage ENCRYPT_DECRYPT \
    --key-spec SYMMETRIC_DEFAULT \
    --region "$AWS_REGION"
```

Example response:

```json
{
  "KeyMetadata": {
    "KeyId": "11112222-3333-4444-5555-666677778888",
    "Arn": "arn:aws:kms:ap-south-1:123456789012:key/11112222-3333-4444-5555-666677778888",
    "KeyUsage": "ENCRYPT_DECRYPT",
    "KeySpec": "SYMMETRIC_DEFAULT",
    "Enabled": true
  }
}
```

Store the returned key ARN:

```bash
export KMS_KEY_ARN="arn:aws:kms:ap-south-1:123456789012:key/11112222-3333-4444-5555-666677778888"
```

### Create a Key Alias

Aliases provide a stable, human-readable reference to a KMS key.

```bash
aws kms create-alias \
    --alias-name alias/backend-events-sns \
    --target-key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Use the alias when configuring SNS:

```bash
export KMS_ALIAS="alias/backend-events-sns"
```

### Enable Automatic Key Rotation

For eligible symmetric encryption keys, enable automatic rotation:

```bash
aws kms enable-key-rotation \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Verify rotation configuration:

```bash
aws kms get-key-rotation-status \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Automatic rotation changes the backing key material while preserving the logical KMS key. It does not replace key-policy reviews or key lifecycle management.

### Apply the Customer-Managed Key to SNS

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name KmsMasterKeyId \
    --attribute-value "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Verify:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.KmsMasterKeyId' \
    --output text \
    --region "$AWS_REGION"
```

The SNS service must be able to use the key. A successful topic configuration does not prove that all producers and consumers have the required KMS permissions.

## KMS Key Policy Configuration

### Inspect the Key Policy

```bash
aws kms get-key-policy \
    --key-id "$KMS_KEY_ARN" \
    --policy-name default \
    --query Policy \
    --output text \
    --region "$AWS_REGION"
```

A KMS key policy is a primary authorization mechanism for KMS keys. IAM permissions alone do not automatically grant access unless the key policy enables IAM-based authorization.

### Allow SNS to Use the Key

A customer-managed key policy must allow the SNS service to use the key for the required operations.

The following is an illustrative statement to incorporate into a carefully reviewed key policy:

```json
{
  "Sid": "AllowSNSUseOfKey",
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": [
    "kms:GenerateDataKey*",
    "kms:Decrypt"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:SourceAccount": "123456789012"
    },
    "ArnLike": {
      "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:backend-events"
    }
  }
}
```

This statement restricts use to SNS requests associated with the specified account and topic ARN.

The complete key policy must also preserve the appropriate key-administration and recovery permissions. Do not replace an existing key policy with a partial example.

### Apply a Key Policy

Save the complete reviewed policy as:

**sns-kms-key-policy.json**

Apply it:

```bash
aws kms put-key-policy \
    --key-id "$KMS_KEY_ARN" \
    --policy-name default \
    --policy file://sns-kms-key-policy.json \
    --region "$AWS_REGION"
```

KMS key policy updates can lock out administrators if the policy removes required permissions. Always preserve a controlled key-administration path.

### Inspect Key Metadata

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Check key state before using it:

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN" \
    --query 'KeyMetadata.{Arn:Arn,Enabled:Enabled,KeyState:KeyState,KeyUsage:KeyUsage,KeyManager:KeyManager}' \
    --output table \
    --region "$AWS_REGION"
```

A disabled key or a key scheduled for deletion can disrupt SNS encryption and publishing operations.

## IAM Security Commands

### Inspect the Current IAM Identity

```bash
aws sts get-caller-identity
```

This identifies the account and principal used by the current CLI session.

### Inspect an IAM Role

```bash
aws iam get-role \
    --role-name sns-producer-role
```

### Inspect an Attached Role Policy

```bash
aws iam list-attached-role-policies \
    --role-name sns-producer-role
```

### Inspect Inline Role Policies

```bash
aws iam list-role-policies \
    --role-name sns-producer-role
```

Retrieve an inline policy:

```bash
aws iam get-role-policy \
    --role-name sns-producer-role \
    --policy-name sns-publish-policy
```

### Least-Privilege Producer Policy

A producer generally needs `sns:Publish` on the specific topic.

Example identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishToBackendEvents",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:backend-events"
    }
  ]
}
```

Save the policy as:

**sns-producer-policy.json**

Create a managed policy:

```bash
aws iam create-policy \
    --policy-name SNSBackendEventsPublishPolicy \
    --policy-document file://sns-producer-policy.json
```

Attach it to a role:

```bash
aws iam attach-role-policy \
    --role-name sns-producer-role \
    --policy-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:policy/SNSBackendEventsPublishPolicy"
```

A producer using a customer-managed KMS key may also need appropriate KMS permissions for SNS's encryption workflow. Grant only the operations and resources required by the documented SNS integration.

### Validate IAM Permissions

Use IAM policy simulation to evaluate identity policies:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:role/sns-producer-role" \
    --action-names sns:Publish \
    --resource-arns "$TOPIC_ARN"
```

Policy simulation is useful for diagnosing identity-policy decisions, but it does not fully reproduce every authorization context. Resource policies, service conditions, KMS policies, permissions boundaries, SCPs, and runtime context can affect the final result.

## SNS Topic Resource Policies

### Inspect the Topic Policy

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text \
    --region "$AWS_REGION"
```

A topic policy controls which principals can access the topic. It can allow or deny actions independently of the caller's identity policy.

### Restrict Topic Publishing

A resource policy can explicitly allow a trusted producer role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowBackendProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/sns-producer-role"
      },
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:backend-events"
    }
  ]
}
```

Save it as:

**sns-topic-policy.json**

Apply the policy:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name Policy \
    --attribute-value file://sns-topic-policy.json \
    --region "$AWS_REGION"
```

**Important:** Setting the `Policy` attribute replaces the topic's existing policy. Preserve any required statements, including administrative access and service integrations, before applying a replacement.

Verify the result:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text \
    --region "$AWS_REGION"
```

### Restrict Topic Access to a Specific AWS Account

A topic policy can allow access from another AWS account.

Example statement:

```json
{
  "Sid": "AllowTrustedAccount",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::210987654321:root"
  },
  "Action": [
    "sns:Publish"
  ],
  "Resource": "arn:aws:sns:ap-south-1:123456789012:backend-events"
}
```

The trusted account's identity policy must also authorize the relevant action. Cross-account access requires both sides of the authorization relationship to be configured correctly.

### Restrict Service-to-Service Publishing

For integrations such as S3 publishing to SNS, use a service principal and source conditions.

Example statement:

```json
{
  "Sid": "AllowS3BucketNotifications",
  "Effect": "Allow",
  "Principal": {
    "Service": "s3.amazonaws.com"
  },
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:ap-south-1:123456789012:backend-events",
  "Condition": {
    "StringEquals": {
      "aws:SourceAccount": "123456789012"
    },
    "ArnLike": {
      "aws:SourceArn": "arn:aws:s3:::company-document-bucket"
    }
  }
}
```

Source conditions reduce the risk of unintended service-principal access and confused-deputy scenarios.

## Subscription Security Commands

### List Topic Subscriptions

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN" \
    --region "$AWS_REGION"
```

### Inspect Subscription Attributes

```bash
export SUBSCRIPTION_ARN="arn:aws:sns:ap-south-1:123456789012:backend-events:abcd1234-..."
```

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Review:

- Subscription protocol.
- Endpoint ARN or URL.
- Raw message delivery configuration.
- Filter policies.
- Redrive policy.
- Subscription confirmation state.

### Enforce HTTPS for External Endpoints

Use HTTPS endpoints for external subscribers:

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol https \
    --notification-endpoint "https://api.example.com/webhooks/sns" \
    --return-subscription-arn \
    --region "$AWS_REGION"
```

The endpoint must implement SNS subscription confirmation and notification handling.

An HTTPS subscription protects transport, but the receiving application must still validate SNS notification signatures, handle retries, and prevent duplicate processing.

### Inspect HTTPS Subscription Configuration

```bash
aws sns get-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --query 'Attributes.{Protocol:Protocol,Endpoint:Endpoint,PendingConfirmation:PendingConfirmation}' \
    --output json \
    --region "$AWS_REGION"
```

### Remove an Unused Subscription

```bash
aws sns unsubscribe \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --region "$AWS_REGION"
```

Unsubscribe only after confirming that the endpoint is no longer required. Removing a subscription changes message routing and can interrupt downstream workflows.

## Enforce Secure Transport

SNS uses TLS for communication with AWS service endpoints. Producers should use HTTPS endpoints and current AWS SDKs or CLI versions.

Inspect the topic policy for transport-related conditions:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query 'Attributes.Policy' \
    --output text \
    --region "$AWS_REGION"
```

A policy can deny requests that do not use secure transport.

Example statement to incorporate into a reviewed topic policy:

```json
{
  "Sid": "DenyInsecureTransport",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:ap-south-1:123456789012:backend-events",
  "Condition": {
    "Bool": {
      "aws:SecureTransport": "false"
    }
  }
}
```

For broader enforcement, evaluate the required SNS actions and service integrations before applying a deny statement. A narrowly scoped deny can leave other paths unprotected, while an overly broad deny can disrupt legitimate service-to-service integrations.

## VPC Endpoint Considerations

For private workloads, AWS PrivateLink interface endpoints can provide private connectivity to SNS without routing traffic through a public internet gateway.

Inspect available SNS interface endpoints:

```bash
aws ec2 describe-vpc-endpoints \
    --filters "Name=service-name,Values=com.amazonaws.${AWS_REGION}.sns" \
    --query 'VpcEndpoints[].{Id:VpcEndpointId,State:State,Service:ServiceName,VpcId:VpcId}' \
    --output table \
    --region "$AWS_REGION"
```

Inspect a specific endpoint policy:

```bash
aws ec2 describe-vpc-endpoints \
    --vpc-endpoint-ids vpce-0123456789abcdef0 \
    --query 'VpcEndpoints[0].PolicyDocument' \
    --output json \
    --region "$AWS_REGION"
```

A VPC endpoint policy controls which requests can pass through that endpoint. It does not replace IAM identity policies or SNS topic policies.

For private backend deployments:

- Use private DNS where appropriate.
- Restrict endpoint security groups to trusted workload networks.
- Apply least-privilege endpoint policies.
- Ensure DNS resolution and routing are configured correctly.
- Validate connectivity from the actual application environment.

## Message Data and Sensitive Information

SNS encryption protects message data at rest, but it does not make every message safe to expose to every subscriber.

Avoid publishing:

- Passwords and API secrets.
- Access tokens and refresh tokens.
- Database credentials.
- Payment card data.
- Unnecessary personal information.

Prefer publishing an identifier or reference to a protected record.

Example:

```json
{
  "event_id": "evt-1001",
  "event_type": "document.created",
  "document_id": "doc-1001",
  "storage_reference": "s3://private-documents/tenant-42/doc-1001"
}
```

The consumer should retrieve the referenced resource using its own least-privilege identity and independently authorize access.

For multi-tenant systems, include tenant context where required, but enforce tenant authorization in the consumer rather than relying on message metadata.

## CloudTrail Auditing

CloudTrail provides an audit trail for supported SNS and KMS API operations.

### Inspect Trail Configuration

```bash
aws cloudtrail describe-trails \
    --include-shadow-trails \
    --region "$AWS_REGION"
```

### Inspect Trail Status

```bash
aws cloudtrail get-trail-status \
    --name organization-security-trail \
    --region "$AWS_REGION"
```

### Inspect Event Selectors

```bash
aws cloudtrail get-event-selectors \
    --trail-name organization-security-trail \
    --region "$AWS_REGION"
```

### Look Up Recent SNS Management Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
    --max-results 50 \
    --region "$AWS_REGION"
```

### Look Up KMS Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --max-results 50 \
    --region "$AWS_REGION"
```

Use CloudTrail to investigate:

- Changes to topic policies.
- Changes to encryption configuration.
- Subscription creation and deletion.
- Changes to subscription attributes.
- KMS key policy changes.
- Key disabling and deletion scheduling.

CloudTrail Event History provides a limited management-event lookup window. Configure durable trail delivery to an appropriately protected S3 bucket for long-term audit retention.

SNS message publishing and delivery are data-plane activities. Where supported and required, configure CloudTrail data-event logging for the relevant SNS resources rather than assuming management-event logging captures every publish operation.

## Monitoring Security and Encryption

SNS CloudWatch metrics help detect delivery and operational problems.

Important metrics include:

| Metric | Operational purpose |
|---|---|
| `NumberOfMessagesPublished` | Tracks publishing activity |
| `NumberOfNotificationsDelivered` | Tracks successful delivery activity |
| `NumberOfNotificationsFailed` | Identifies delivery failures |
| `NumberOfNotificationsFilteredOut` | Tracks messages excluded by subscription filters |
| `NumberOfNotificationsFilteredOut-InvalidAttributes` | Identifies filtering failures associated with invalid message attributes |

Use CloudWatch alarms for delivery failures and unusual changes in publishing or delivery patterns.

Example:

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name sns-backend-events-delivery-failures \
    --namespace AWS/SNS \
    --metric-name NumberOfNotificationsFailed \
    --statistic Sum \
    --period 300 \
    --evaluation-periods 2 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --dimensions Name=TopicName,Value="$TOPIC_NAME" \
    --alarm-actions "$ALARM_TOPIC_ARN" \
    --region "$AWS_REGION"
```

Define the alarm destination:

```bash
export ALARM_TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:security-alerts"
```

The alarm action topic should have its own access controls and delivery configuration.

SNS metrics do not directly prove that encryption is correctly configured. Validate the KMS key association, key state, and key policy separately.

## KMS Key Lifecycle Commands

### Enable a Disabled Key

```bash
aws kms enable-key \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

### Disable a Key

```bash
aws kms disable-key \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Disabling a key used by an SNS topic can prevent operations that require the key. Coordinate key-state changes with application owners and review dependent resources before execution.

### Schedule Key Deletion

```bash
aws kms schedule-key-deletion \
    --key-id "$KMS_KEY_ARN" \
    --pending-window-in-days 30 \
    --region "$AWS_REGION"
```

### Cancel Scheduled Key Deletion

```bash
aws kms cancel-key-deletion \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Key deletion is a high-impact operation. A key that is pending deletion becomes unavailable for cryptographic operations during the waiting period. Do not schedule deletion until all dependent resources and retained data requirements have been reviewed.

### List Key Aliases

```bash
aws kms list-aliases \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

### List KMS Grants

```bash
aws kms list-grants \
    --key-id "$KMS_KEY_ARN" \
    --region "$AWS_REGION"
```

Grants provide delegated permissions to use a KMS key. Review them when investigating unexpected key usage or removing obsolete integrations.

## Infrastructure-as-Code Security Example

Production security settings should be managed through version-controlled infrastructure definitions rather than manual CLI changes.

Example Terraform configuration:

```hcl
resource "aws_kms_key" "sns" {
  description             = "Customer-managed key for backend SNS events"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  policy = data.aws_iam_policy_document.sns_kms.json

  tags = {
    Environment = "production"
    Service     = "backend-events"
  }
}

data "aws_iam_policy_document" "sns_kms" {
  statement {
    sid    = "EnableAccountKeyAdministration"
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
    sid    = "AllowSNSUse"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    actions = [
      "kms:GenerateDataKey*",
      "kms:Decrypt"
    ]

    resources = ["*"]

    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = ["123456789012"]
    }

    condition {
      test     = "ArnLike"
      variable = "aws:SourceArn"
      values   = [
        "arn:aws:sns:ap-south-1:123456789012:backend-events"
      ]
    }
  }
}

resource "aws_sns_topic" "backend_events" {
  name              = "backend-events"
  kms_master_key_id = aws_kms_key.sns.arn

  tags = {
    Environment = "production"
    Service     = "backend-events"
  }
}
```

This example establishes a customer-managed key, enables rotation, and associates it with the SNS topic. The key policy is intentionally limited to account administration and SNS use; extend it only with reviewed permissions required by the actual producer and consumer architecture.

The account principal statement enables the account to delegate key permissions through IAM. It does not mean every IAM principal automatically receives unrestricted key access.

## Production Security Checklist

Use this checklist before deploying an SNS topic into production.

- [ ] SNS server-side encryption is enabled.
- [ ] The selected KMS key is appropriate for the data classification.
- [ ] Customer-managed key policies restrict key usage to required principals and services.
- [ ] Key administration and key usage permissions are separated.
- [ ] Key rotation and deletion procedures are documented.
- [ ] Producer roles have only the required `sns:Publish` permissions.
- [ ] Topic resource policies restrict trusted principals and service integrations.
- [ ] Cross-account access is explicitly reviewed.
- [ ] External subscriptions use HTTPS.
- [ ] Webhook consumers validate SNS signatures and handle duplicate deliveries.
- [ ] Sensitive credentials and unnecessary personal data are excluded from messages.
- [ ] CloudTrail auditing is enabled and retained appropriately.
- [ ] CloudWatch alarms cover relevant delivery failures.
- [ ] VPC endpoint policies and network access are reviewed where applicable.
- [ ] Security configuration is managed through version-controlled infrastructure-as-code.

## Common Security Mistakes

| Mistake | Risk | Recommended approach |
|---|---|---|
| Assuming encryption grants access | Producers or consumers may still fail authorization | Configure SNS, IAM, and KMS permissions independently |
| Using broad `sns:*` permissions | Unnecessary topic administration and publishing access | Grant only required actions on specific resources |
| Replacing a topic policy without preserving existing statements | Breaks service integrations or administrative access | Retrieve, merge, review, and then apply the complete policy |
| Replacing a KMS key policy carelessly | Can lock out administrators or disrupt SNS | Preserve key administration and recovery access |
| Disabling a key without dependency analysis | SNS operations requiring the key can fail | Review dependencies before changing key state |
| Treating HTTPS as complete webhook security | Spoofed or replayed notifications may still be accepted | Validate signatures and implement idempotent processing |
| Treating encryption as authorization | Unauthorized subscribers may still receive messages if access controls are weak | Apply least-privilege IAM and resource policies |
| Logging complete message payloads | Sensitive information may leak into logs | Log event identifiers and safe metadata |
| Assuming CloudTrail management events capture all publishes | Publishing activity may not be fully audited | Configure supported data-event logging where required |

## Key Takeaways

- SNS security requires independent controls for IAM identities, topic resource policies, KMS keys, and transport encryption.
- Server-side encryption protects message data at rest, while TLS protects communication in transit.
- Customer-managed KMS keys provide explicit control over key policies, rotation, grants, and lifecycle operations.
- Topic and key policy changes are high-impact operations; retrieve, review, and preserve existing permissions before replacing policies.
- Use CloudTrail, CloudWatch, least-privilege access, and infrastructure-as-code to continuously audit and enforce SNS security.