# 07- Security and Access Management Best Practices

## Overview

Amazon SNS is a managed publish/subscribe messaging service that distributes messages to subscribed endpoints such as Amazon SQS queues, AWS Lambda functions, HTTP/S endpoints, and other supported protocols.

SNS security must protect the complete message lifecycle:

- Publishers must be authorized to publish to topics.
- Subscribers must be authorized to receive messages.
- Topic policies must restrict access to trusted principals.
- Encryption must protect messages at rest and in transit.
- Subscription endpoints must be protected against unauthorized delivery.
- Cross-account integrations must use explicit trust boundaries.
- Administrative operations must be auditable.

A secure SNS architecture combines AWS Identity and Access Management (IAM), resource-based topic policies, AWS Key Management Service (KMS), endpoint-specific permissions, and monitoring through AWS CloudTrail and CloudWatch.

Security should be designed around least privilege and explicit ownership rather than relying on broad account-level permissions.

## SNS Security Model

SNS uses multiple security mechanisms because access to a topic and access to its subscribers are separate concerns.

### Core security components

| Component | Responsibility |
|---|---|
| IAM identity policies | Control what IAM users, roles, and federated identities can do |
| SNS topic policies | Control access to individual SNS topics |
| AWS KMS key policies | Control access to encrypted topic data keys and cryptographic operations |
| SQS queue policies | Control which principals can send messages to or consume from queues |
| Lambda resource policies | Control which services and accounts can invoke Lambda functions |
| HTTPS endpoint validation | Protect HTTP/S subscriptions against unauthorized requests |
| AWS CloudTrail | Record supported SNS API activity |
| AWS CloudWatch | Monitor delivery failures and operational behavior |

### SNS authorization flow

```mermaid
flowchart TD
    A[Publisher Identity] --> B[IAM Identity Policy]
    B --> C[SNS Topic Resource Policy]
    C --> D{Publish Authorized?}
    D -->|No| E[Access Denied]
    D -->|Yes| F[SNS Topic]
    F --> G[Subscription Endpoint]
    G --> H[Endpoint Resource Policy]
    H --> I[Subscriber Processing]
    J[KMS Key Policy] --> F
```

Authorization depends on the principal, requested action, resource, applicable policies, and any relevant organization-level controls.

For cross-account access, both the caller's identity permissions and the target resource's policy must permit the operation.

## IAM Least-Privilege Access

IAM controls which identities can interact with SNS.

Common SNS permissions include:

| IAM action | Purpose |
|---|---|
| `sns:Publish` | Publish messages to a topic |
| `sns:Subscribe` | Create subscriptions |
| `sns:Unsubscribe` | Remove subscriptions |
| `sns:GetTopicAttributes` | Read topic configuration |
| `sns:SetTopicAttributes` | Modify topic configuration |
| `sns:ListSubscriptionsByTopic` | List subscriptions |
| `sns:DeleteTopic` | Delete a topic |
| `sns:CreateTopic` | Create a topic |
| `sns:TagResource` | Add or update resource tags |

Production publishers generally need `sns:Publish`, not administrative permissions.

### Publisher IAM policy

A publisher should be allowed to publish only to the required topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrdersEvents",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

This policy avoids granting access to every SNS topic in the account.

### Subscriber permissions

For SNS-to-SQS integration, the consumer normally receives messages from the SQS queue rather than directly from SNS.

A consumer role may require:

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
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

The exact permissions depend on the consumer implementation. For example, a worker that does not extend visibility timeouts may not need `sqs:ChangeMessageVisibility`.

### Separate publishing and administration roles

Avoid using one application role for publishing, subscription management, and topic administration.

A practical separation is:

| Role | Responsibilities |
|---|---|
| `orders-publisher-role` | Publish order events |
| `orders-consumer-role` | Consume messages from the order queue |
| `sns-deployment-role` | Create topics and subscriptions through CI/CD |
| `sns-operations-role` | Inspect and manage messaging resources |
| `security-audit-role` | Read security configuration and audit records |

This reduces the impact of compromised application credentials.

## SNS Topic Resource Policies

SNS topic policies are resource-based policies attached directly to topics.

They define which principals can access a topic and under what conditions.

Use topic policies to:
- Allow trusted publisher roles.
- Permit cross-account publishing.
- Restrict subscription creation.
- Control administrative operations.
- Enforce organization or network-related conditions where supported.

### Restrict publishing to a specific IAM role

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderServicePublisher",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/orders-publisher-role"
      },
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

This allows the designated role to publish while avoiding broad account-wide access.

### Restrict subscription creation

Subscription creation is a sensitive operation because it can expose topic messages to additional endpoints.

A topic policy should explicitly control who can create subscriptions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowTrustedSubscriptionManagement",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/sns-deployment-role"
      },
      "Action": [
        "sns:Subscribe",
        "sns:Unsubscribe",
        "sns:ListSubscriptionsByTopic"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

Subscription permissions should be granted only to trusted deployment or operations roles.

### Restrict access using AWS account conditions

When appropriate, use conditions to constrain access to trusted accounts or organizations.

For example, an organization-based condition can restrict access to principals associated with a specified AWS Organization:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrganizationPublishing",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-exampleorgid"
        }
      }
    }
  ]
}
```

Use broad principals only when the condition provides an intentional and verified trust boundary. Test the policy with the actual publishing identities.

## Cross-Account SNS Access

Cross-account messaging allows services in different AWS accounts to exchange events without sharing long-lived credentials.

A common architecture separates environments or business domains:

- Account A owns the SNS topic.
- Account B hosts the publisher.
- Account C hosts the subscriber queue.

### Cross-account publishing

The topic owner must authorize the external publisher through its topic policy.

The publisher's IAM identity policy must also permit `sns:Publish` on the target topic.

```mermaid
flowchart LR
    subgraph A[Publisher Account]
        P[Application]
        R[Publisher IAM Role]
        P --> R
    end

    subgraph B[Messaging Account]
        T[SNS Topic]
    end

    R -->|Publish| T
```

### Cross-account publisher identity policy

Attach this policy to the publishing role in the external account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishToCentralTopic",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:222222222222:central-orders-topic"
    }
  ]
}
```

### Topic policy in the owning account

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalPublisher",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/external-orders-publisher"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:222222222222:central-orders-topic"
    }
  ]
}
```

Both policies must permit the operation.

### Cross-account SNS-to-SQS subscriptions

When an SNS topic delivers messages to an SQS queue in another account, the queue owner must authorize the SNS topic to send messages.

Example queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCentralTopicDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:333333333333:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:222222222222:central-orders-topic"
        }
      }
    }
  ]
}
```

The subscription must also be configured with the correct topic and queue ARNs. Cross-account subscription confirmation and ownership requirements must be handled during deployment.

For encrypted queues, the KMS key policy must also permit the required SNS encryption and decryption operations.

## Server-Side Encryption with AWS KMS

SNS supports server-side encryption (SSE) using AWS KMS.

SSE protects message data at rest within the SNS service.

When a publisher sends a message to an encrypted topic:
1. SNS obtains or reuses an appropriate data key.
2. The data key is used to encrypt message content.
3. KMS protects the data key.
4. SNS stores encrypted message data.
5. Authorized delivery operations use the required cryptographic permissions.

SNS uses envelope encryption rather than requiring a separate KMS encryption operation for every message.

### AWS-managed key versus customer-managed key

| Feature | AWS-managed KMS key | Customer-managed KMS key |
|---|---|---|
| Key administration | Managed by AWS | Managed by the customer |
| Key policy customization | Limited | Full policy control |
| Rotation control | Managed by AWS | Configurable |
| Cross-account key access | Limited | Can be explicitly configured |
| Audit and access control | Less granular | More granular |
| Operational responsibility | Lower | Higher |
| Suitable use case | Standard encryption requirements | Strict security and compliance requirements |

Use a customer-managed KMS key when the application needs explicit key policies, controlled access, auditability, or cross-account encryption permissions.

### Enable SNS encryption with Terraform

```hcl
resource "aws_kms_key" "sns_key" {
  description             = "KMS key for SNS topic encryption"
  enable_key_rotation     = true
  deletion_window_in_days = 30
}

resource "aws_sns_topic" "orders" {
  name              = "orders-topic"
  kms_master_key_id = aws_kms_key.sns_key.arn
}
```

The key policy must also authorize the required principals and service operations. Creating a KMS key without a suitable key policy does not establish a working encryption configuration.

### KMS permissions

Depending on the publisher, subscriber, key configuration, and integration, relevant permissions may include:

| KMS action | Purpose |
|---|---|
| `kms:GenerateDataKey*` | Generate data keys for encryption |
| `kms:Decrypt` | Decrypt protected data keys |
| `kms:DescribeKey` | Inspect key metadata |

Do not grant these permissions indiscriminately to every application role.

SNS encryption permissions must be configured according to the service integration and AWS KMS policy requirements. For example, an SQS queue encrypted with a customer-managed key needs a key policy that supports the SNS delivery path.

### KMS key policy considerations

A customer-managed key policy should:
- Preserve appropriate key administration access.
- Allow required SNS service operations.
- Restrict use to the intended topic and account where supported.
- Permit required publisher and subscriber operations.
- Account for cross-account access when applicable.
- Avoid broad wildcard principals and unrestricted cryptographic actions.

KMS key policies are a frequent source of SNS delivery failures. Validate encryption and delivery together rather than testing topic publication alone.

## Encryption in Transit

SNS API requests should use HTTPS.

AWS SDKs and CLI tools use TLS when communicating with AWS service endpoints.

For HTTP/S subscriptions:
- Prefer HTTPS endpoints.
- Use valid certificates from trusted certificate authorities.
- Require modern TLS configurations.
- Validate SNS message signatures.
- Restrict access to trusted application endpoints.
- Avoid exposing subscription confirmation URLs in logs.

For SNS-to-SQS and SNS-to-Lambda integrations, AWS manages the service-to-service delivery path. Application security must still protect the destination resources and their permissions.

## Secure SNS-to-SQS Integration

SNS-to-SQS is a common architecture for reliable asynchronous processing.

The SNS topic distributes events, while SQS provides durable buffering and independent consumer processing.

Security requires both topic and queue permissions.

### Recommended access model

| Principal | Required access |
|---|---|
| Publisher role | `sns:Publish` on the topic |
| SNS service principal | `sqs:SendMessage` on the subscribed queue |
| Consumer role | Receive and delete messages from the queue |
| Deployment role | Create topic, queue, policies, and subscription |
| Operations role | Inspect queue and topic configuration |

### Restrict the queue policy

Do not allow every SNS topic in the account to send messages to a queue.

Use the exact source topic ARN:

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
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

This prevents unrelated SNS topics from publishing to the queue through this policy statement.

### Additional controls

- Enable SQS server-side encryption.
- Restrict consumer permissions to the required queue.
- Configure a DLQ for repeated processing failures.
- Monitor unauthorized access and delivery failures.
- Use VPC endpoints where private service access is required and supported by the relevant service configuration.
- Apply appropriate KMS permissions when using customer-managed encryption keys.

## Secure SNS-to-Lambda Integration

SNS can invoke Lambda functions directly.

The Lambda function's resource-based policy must allow SNS to invoke it.

Example:

```bash
aws lambda add-permission \
  --function-name orders-event-handler \
  --statement-id AllowOrdersTopic \
  --action lambda:InvokeFunction \
  --principal sns.amazonaws.com \
  --source-arn arn:aws:sns:ap-south-1:123456789012:orders-topic
```

The `--source-arn` restriction ensures that the permission applies to the intended topic.

Avoid granting unrestricted Lambda invocation permissions to the SNS service principal.

### Lambda execution role

The Lambda execution role is separate from the resource-based permission that allows SNS invocation.

The execution role controls what the function can access after invocation.

For example, a function that writes order data to DynamoDB should receive only the required DynamoDB permissions.

Do not confuse:
- Lambda resource policy: who can invoke the function.
- Lambda execution role: what the function can access.

## Securing HTTP/S Subscriptions

SNS supports HTTP and HTTPS endpoints.

HTTP/S subscriptions introduce additional security responsibilities because SNS sends messages to an externally reachable endpoint.

### Subscription confirmation

When an HTTP/S endpoint subscribes to an SNS topic, SNS sends a subscription confirmation request.

The endpoint must process the confirmation workflow before receiving regular notifications.

A secure implementation should:
- Validate the SNS message signature.
- Verify the expected topic ARN.
- Validate the message type.
- Avoid accepting arbitrary subscription confirmation requests.
- Protect confirmation tokens and subscription URLs.
- Avoid logging sensitive confirmation data.

### Signature verification

SNS notifications contain signature-related fields, including:
- `SigningCertURL`
- `Signature`
- `SignatureVersion`
- `TopicArn`
- `Message`
- `Timestamp`

The receiver must verify the signature using the official SNS signature verification procedure or a maintained AWS-supported verification implementation.

Do not trust a request simply because it contains an SNS-looking JSON structure.

Also validate that:
- The topic ARN matches an expected topic.
- The signing certificate URL belongs to an allowed AWS domain and expected HTTPS endpoint pattern.
- The certificate is retrieved securely.
- The message type is valid for the endpoint's workflow.

Avoid writing custom cryptographic verification unless there is a strong reason and the implementation has been thoroughly reviewed.

### Endpoint authentication

Where possible, use HTTPS with a secure endpoint architecture.

Additional controls may include:
- Network-level restrictions where supported.
- Reverse proxy authentication.
- Request rate limiting.
- Strict request parsing.
- Protection against replay where required by the application.
- Separate endpoints for different trust boundaries.

SNS signature validation authenticates the message origin. It does not replace application-level authorization or business validation.

## Preventing the Confused Deputy Problem

A confused deputy occurs when a service with legitimate permissions is tricked into performing an operation on behalf of an unauthorized principal.

For SNS integrations, this can occur when resource policies allow overly broad service principals without sufficiently restricting the source resource.

For example, an SQS queue policy that allows `sns.amazonaws.com` to send messages without a source restriction may permit unintended topics to deliver messages.

Use conditions such as:
- `aws:SourceArn`
- `aws:SourceAccount`

Where appropriate, combine them to restrict the source resource and account.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RestrictSNSDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        },
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Use the exact source ARN whenever possible. Conditions must match the actual service integration and resource configuration.

## Private Network Access

SNS is a regional AWS service. Applications running in private subnets can access SNS through supported private connectivity options.

An SNS interface VPC endpoint allows supported SNS API traffic to use AWS PrivateLink rather than requiring internet gateway or NAT-based access.

### Architecture

```mermaid
flowchart TD
    A[Application in Private Subnet] --> B[Interface VPC Endpoint]
    B --> C[PrivateLink]
    C --> D[Amazon SNS]
    D --> E[Subscription Endpoint]
```

### VPC endpoint considerations

- Configure the SNS interface endpoint in the required VPC.
- Enable private DNS where appropriate.
- Restrict endpoint access using security groups.
- Use endpoint policies to restrict permitted SNS actions and resources.
- Keep IAM and topic policies aligned with the intended access model.
- Ensure DNS resolution and routing are configured correctly.

An endpoint policy is an additional access control layer. It does not replace IAM identity policies or SNS topic policies.

Private connectivity also does not automatically make subscribers private. Each subscription endpoint must have its own appropriate network and security configuration.

## Secrets and Credential Management

Applications publishing to SNS should use temporary AWS credentials obtained through IAM roles.

Avoid:
- Hardcoding access keys in Python source code.
- Storing AWS credentials in Docker images.
- Committing credentials to Git repositories.
- Passing long-lived credentials through environment variables without a justified requirement.
- Reusing administrator credentials for application workloads.

### Recommended credential sources

| Environment | Recommended approach |
|---|---|
| EC2 | Instance profile IAM role |
| ECS | Task IAM role |
| EKS | EKS Pod Identity or IAM Roles for Service Accounts |
| Lambda | Execution role |
| Local development | AWS IAM Identity Center or an approved developer credential workflow |
| CI/CD | OIDC federation with an IAM role where supported |

### Python Boto3 example

Boto3 supports the standard AWS credential provider chain.

```python
import boto3


sns = boto3.client(
    "sns",
    region_name="ap-south-1",
)


def publish_event(topic_arn: str, message: str) -> str:
    response = sns.publish(
        TopicArn=topic_arn,
        Message=message,
    )

    return response["MessageId"]
```

The application should obtain credentials through its assigned IAM role or approved credential provider rather than embedding access keys in the code.

## Auditing with AWS CloudTrail

CloudTrail records supported SNS API activity and helps identify who performed administrative and configuration operations.

Examples of useful SNS events include:
- `CreateTopic`
- `DeleteTopic`
- `SetTopicAttributes`
- `Subscribe`
- `Unsubscribe`
- `AddPermission`
- `RemovePermission`
- `Publish`

CloudTrail event availability depends on the operation and event configuration. Do not assume that every message-delivery or consumer-processing action is represented as a CloudTrail event.

### Audit use cases

| Activity | Security value |
|---|---|
| Topic policy changes | Detect unexpected access expansion |
| Subscription creation | Identify unauthorized subscribers |
| Topic deletion | Investigate service disruption |
| Publish operations | Trace supported API activity |
| KMS configuration changes | Identify encryption policy modifications |
| IAM role changes | Detect privilege escalation paths |

For sensitive environments:
- Enable organization-level CloudTrail where appropriate.
- Protect log storage with restrictive bucket policies.
- Enable log file integrity validation where required.
- Use appropriate retention and lifecycle policies.
- Monitor security-relevant API events.
- Integrate findings with the organization's security monitoring platform.

## Monitoring Security and Delivery Failures

CloudWatch metrics and alarms help detect operational failures that may indicate security or configuration problems.

Useful SNS metrics include:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Track publishing volume |
| `NumberOfNotificationsDelivered` | Track successful delivery |
| `NumberOfNotificationsFailed` | Detect failed notification delivery |

Also monitor:
- SQS access and processing failures.
- Lambda invocation errors.
- KMS authorization failures through relevant service logs and CloudTrail records.
- Unexpected topic policy changes.
- Subscription creation and deletion.
- DLQ growth.
- Application-level authorization failures.

A failed notification is not automatically a security incident. Correlate service metrics, CloudTrail records, IAM changes, and application logs before classifying it.

## Infrastructure as Code Security

Manage SNS topics, subscriptions, IAM policies, queue policies, and KMS configuration through Terraform or another approved infrastructure-as-code system.

Benefits include:
- Version-controlled security policies.
- Repeatable deployments.
- Reviewable permission changes.
- Consistent environments.
- Automated policy validation.
- Reduced manual configuration drift.

### Terraform security example

```hcl
resource "aws_sns_topic" "orders" {
  name              = "orders-topic"
  kms_master_key_id = aws_kms_key.sns_key.arn

  tags = {
    Environment = "production"
    Application = "orders"
    ManagedBy   = "terraform"
  }
}

data "aws_iam_policy_document" "orders_topic" {
  statement {
    sid    = "AllowOrdersPublisher"
    effect = "Allow"

    principals {
      type        = "AWS"
      identifiers = [
        aws_iam_role.orders_publisher.arn
      ]
    }

    actions = [
      "sns:Publish"
    ]

    resources = [
      aws_sns_topic.orders.arn
    ]
  }
}

resource "aws_sns_topic_policy" "orders" {
  arn    = aws_sns_topic.orders.arn
  policy = data.aws_iam_policy_document.orders_topic.json
}
```

The example assumes that the KMS key and publisher role are defined elsewhere and that their policies grant the required permissions.

### CI/CD validation

Include security checks in the infrastructure pipeline:

- Terraform formatting and validation.
- IAM policy analysis.
- Static infrastructure security scanning.
- Policy checks for wildcard principals and actions.
- Detection of public or unintended access.
- KMS key policy review.
- Plan review for permission expansion.
- Drift detection where appropriate.

Tools such as IAM Access Analyzer and infrastructure security scanners can help identify unintended access paths.

Do not treat a successful Terraform plan as proof that the complete authorization workflow is correct. Test the actual publisher, subscriber, and encryption paths.

## Common Security Mistakes

| Mistake | Risk | Recommended approach |
|---|---|---|
| Granting `sns:*` to application roles | Excessive privileges | Grant only required SNS actions |
| Using wildcard topic resources | Access to unrelated topics | Restrict permissions to exact topic ARNs |
| Allowing unrestricted `sns:Subscribe` | Unauthorized message exposure | Restrict subscription management |
| Using broad topic policies | Unintended cross-account access | Use explicit principals and conditions |
| Omitting `aws:SourceArn` from service resource policies | Confused deputy risk | Restrict the source resource |
| Ignoring KMS key policies | Publish or delivery failures | Configure required service and principal permissions |
| Assuming IAM policy alone grants cross-account access | Authorization remains incomplete | Configure both identity and resource permissions |
| Allowing public HTTP endpoints without signature validation | Forged notification requests | Verify SNS signatures and topic identity |
| Storing AWS keys in application code | Credential compromise | Use IAM roles and temporary credentials |
| Logging complete event payloads | Sensitive data exposure | Log identifiers and metadata |
| Treating VPC endpoints as complete authorization | Other policy layers may still allow or deny access | Combine endpoint, IAM, and resource policies |
| Giving operators unrestricted replay access | Accidental or unauthorized business operations | Use controlled, audited recovery permissions |

## Production Security Checklist

### Identity and access management
- [ ] Publishers have only the required `sns:Publish` permissions.
- [ ] Consumer roles are restricted to their own queues.
- [ ] Topic administration is separated from application permissions.
- [ ] Subscription management is restricted to trusted roles.
- [ ] Wildcard principals and resources are avoided unless explicitly justified.
- [ ] Cross-account access uses explicit principals and resource policies.

### Encryption
- [ ] SNS server-side encryption is enabled where required.
- [ ] KMS key policies support the required service operations.
- [ ] SQS and other downstream resources meet encryption requirements.
- [ ] HTTP/S subscriptions use HTTPS.
- [ ] Sensitive data is minimized in event payloads.
- [ ] KMS key lifecycle and access are reviewed.

### Network and endpoint security
- [ ] Private workloads use approved network connectivity.
- [ ] VPC endpoint policies are appropriately restricted.
- [ ] HTTP/S subscriptions validate SNS signatures.
- [ ] Subscription endpoints validate the expected topic ARN.
- [ ] Public endpoint exposure is minimized.

### Monitoring and auditing
- [ ] CloudTrail records are retained and protected.
- [ ] Topic policy changes are monitored.
- [ ] Subscription creation and deletion are audited.
- [ ] Delivery failures are monitored.
- [ ] DLQ growth triggers alerts.
- [ ] Security-sensitive administrative operations are reviewed.

### Deployment and operations
- [ ] SNS infrastructure is managed through IaC.
- [ ] IAM and resource policies are reviewed in CI/CD.
- [ ] KMS permissions are tested with real integration paths.
- [ ] Credential rotation and role lifecycle are governed.
- [ ] Security incidents have documented response procedures.

## Key Takeaways

- SNS security requires coordinated IAM identity policies, topic resource policies, endpoint permissions, and KMS key policies.
- Use least-privilege roles, exact topic ARNs, and source restrictions to prevent unintended publishing and subscription access.
- Protect encrypted SNS topics with correctly configured KMS permissions and secure downstream integrations.
- Cross-account access requires explicit authorization on both the caller identity and target resource.
- Use CloudTrail, CloudWatch, infrastructure-as-code reviews, and endpoint validation to maintain an auditable production security boundary.