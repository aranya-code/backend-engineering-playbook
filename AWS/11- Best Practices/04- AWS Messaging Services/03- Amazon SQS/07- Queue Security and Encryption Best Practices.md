# 07- Queue Security and Encryption Best Practices

## Overview

Amazon Simple Queue Service (Amazon SQS) is a managed messaging service used to exchange messages between distributed applications and backend services.

SQS queues frequently carry business-critical information such as order events, payment instructions, customer identifiers, document references, and operational tasks. Securing these messages requires more than enabling encryption.

A production SQS security architecture should address:

- Authentication and authorization.
- IAM roles and least-privilege permissions.
- Queue resource policies.
- Server-side encryption.
- AWS Key Management Service (AWS KMS).
- Cross-account access.
- Network access through VPC endpoints.
- Message and payload protection.
- Audit logging and security monitoring.
- Dead-letter queue access.
- Infrastructure configuration and policy validation.

The objective is to ensure that only authorized producers, consumers, and AWS services can access the intended queues and that message data remains protected throughout its lifecycle.

## SQS Security Architecture

SQS security operates across multiple layers.

```mermaid
flowchart TD
    A[Producer Application] --> B[IAM Role]
    B --> C[SQS Queue]
    C --> D[Consumer Application]

    E[Queue Resource Policy] --> C
    F[KMS Encryption Key] --> C
    G[VPC Endpoint Policy] --> C
    H[CloudTrail and CloudWatch] --> C

    C --> I[Dead Letter Queue]
    I --> J[Restricted Operational Access]
```

| Security layer | Responsibility |
|---|---|
| IAM identity policies | Control actions permitted to an application or user |
| Queue resource policies | Control which principals can access a queue |
| KMS key policies | Control access to encryption and decryption operations |
| VPC endpoint policies | Restrict SQS access through a particular VPC endpoint |
| Server-side encryption | Protect message data at rest |
| TLS | Protect data in transit |
| CloudTrail | Record supported AWS API activity |
| CloudWatch | Monitor operational and security-related metrics |

These controls are complementary. For example, enabling encryption does not authorize an application to receive messages, and granting IAM permissions does not automatically satisfy a customer-managed KMS key policy.

## IAM-Based Access Control

IAM is the primary mechanism for controlling access to SQS queues.

Applications should authenticate using AWS IAM identities and receive only the permissions required for their responsibilities.

### Producer permissions

A producer that only publishes messages generally requires:

- `sqs:SendMessage`

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderMessagePublishing",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue"
    }
  ]
}
```

The producer should not receive consumer permissions such as `sqs:ReceiveMessage` or `sqs:DeleteMessage` unless its responsibilities explicitly require them.

### Consumer permissions

A consumer generally requires:

| Permission | Purpose |
|---|---|
| `sqs:ReceiveMessage` | Retrieve messages |
| `sqs:DeleteMessage` | Delete successfully processed messages |
| `sqs:ChangeMessageVisibility` | Extend or modify message visibility |
| `sqs:GetQueueAttributes` | Read queue configuration and attributes |

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderMessageConsumption",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue"
    }
  ]
}
```

Avoid granting `sqs:*` unless a specific administrative role genuinely requires broad queue management permissions.

### Separate producer and consumer roles

Use separate IAM roles for independent application responsibilities.

```mermaid
flowchart TD
    A[Order Service] --> B[Producer IAM Role]
    B --> C[SQS Order Queue]

    C --> D[Consumer Worker]
    D --> E[Consumer IAM Role]

    E --> F[ReceiveMessage]
    E --> G[DeleteMessage]
    E --> H[ChangeMessageVisibility]
```

This separation provides:

- Reduced blast radius.
- Clear ownership of permissions.
- Easier auditing.
- Independent role rotation and policy changes.
- Better alignment with microservice boundaries.

A producer should not be able to delete messages, and a consumer should not be able to publish messages unless those capabilities are part of its intended responsibility.

## IAM Roles for Applications

Avoid storing long-term AWS access keys in application source code, Docker images, environment files, or CI/CD configuration.

Prefer temporary credentials obtained through IAM roles.

### Recommended credential sources

| Deployment environment | Recommended identity mechanism |
|---|---|
| Amazon EC2 | Instance profile |
| Amazon ECS | Task role |
| AWS Lambda | Execution role |
| Amazon EKS | EKS Pod Identity or IAM Roles for Service Accounts |
| Local development | AWS IAM Identity Center or an appropriate local credential profile |
| CI/CD | OIDC federation with a restricted IAM role |

Boto3 automatically uses its credential provider chain.

Example:

```python
import boto3

sqs = boto3.client("sqs")

response = sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue",
    MessageBody='{"event_type": "order.created"}'
)
```

No credentials are embedded in the application.

For production workloads, assign an IAM role to the runtime environment and restrict its permissions to the required queue resources.

### Temporary credentials

Temporary credentials reduce the risks associated with long-lived access keys.

Benefits include:

- Automatic credential rotation through the identity provider.
- Reduced exposure from accidental credential disclosure.
- Better integration with AWS workload identities.
- Easier access auditing.

Do not manually copy temporary credentials into application configuration when the runtime can obtain them through its assigned role.

## Queue Resource Policies

IAM identity policies define what a principal can do. SQS queue resource policies define which principals can access the queue.

Queue policies are particularly important for:

- Cross-account access.
- SNS-to-SQS subscriptions.
- Service-to-service delivery.
- Explicit restrictions on queue access.

### Restrict access to a specific principal

Example queue policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificProducerRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/order-service-role"
      },
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue"
    }
  ]
}
```

This allows the specified IAM role to publish messages to the queue.

The role's identity policy must also allow the operation where applicable.

### Restrict SNS delivery

When SNS publishes messages to SQS, the queue policy must authorize the SNS service principal.

Use `aws:SourceArn` to restrict delivery to the intended topic.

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:order-events"
        }
      }
    }
  ]
}
```

Do not use an unrestricted wildcard principal for queue access.

For service-to-service permissions, use source conditions where supported to prevent unintended cross-service access.

## Cross-Account Queue Access

SQS supports access from principals in other AWS accounts through IAM policies and queue resource policies.

Consider an architecture with:

- Account A: producer application.
- Account B: SQS queue.
- Account B: consumer application.

```mermaid
flowchart TD
    subgraph AccountA["AWS Account A"]
        A[Producer Application]
        B[Producer IAM Role]
        A --> B
    end

    subgraph AccountB["AWS Account B"]
        C[SQS Queue]
        D[Queue Resource Policy]
        E[Consumer Application]
        B --> C
        D --> C
        C --> E
    end
```

The queue resource policy in Account B must authorize the producer role from Account A.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/external-order-producer"
      },
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:444455556666:order-queue"
    }
  ]
}
```

The external role must also have an identity policy permitting `sqs:SendMessage` on the target queue.

For cross-account access, verify:

- The principal account and role ARN.
- Queue resource policy.
- Identity policy.
- AWS Region.
- KMS key policy when customer-managed encryption is used.
- Any organization-level or service control policies.
- VPC endpoint restrictions, if applicable.

Cross-account access should be granted to specific roles rather than entire accounts whenever possible.

## Encryption at Rest

SQS supports server-side encryption to protect message data at rest.

When server-side encryption is enabled, SQS encrypts message contents before storing them and decrypts them when authorized consumers retrieve them.

SQS supports two primary encryption approaches:

- SQS-owned encryption keys.
- AWS KMS keys, including AWS-managed and customer-managed keys.

### Encryption options

| Encryption option | Key ownership | Key policy control | Typical use |
|---|---|---|---|
| SQS-owned encryption | AWS-owned | No customer-managed key policy | Encryption with minimal key administration |
| AWS-managed KMS key | AWS-managed | Limited customer control | Standard encryption with AWS-managed key lifecycle |
| Customer-managed KMS key | Customer-controlled | Configurable key policy | Workloads requiring explicit key governance and access control |

SQS-owned encryption does not require customers to manage KMS keys.

For AWS KMS-based encryption, the queue's encryption configuration references a KMS key.

### Why encryption at rest matters

Encryption at rest helps protect message data against unauthorized access to underlying storage.

It is especially important for queues carrying:

- Financial transaction metadata.
- Customer information.
- Internal business events.
- Sensitive document references.
- Regulated application data.

Encryption does not replace IAM authorization. An application must still be authorized to access the queue.

## Configuring SQS Encryption

### Enable encryption using an AWS-managed KMS key

Example AWS CLI command:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue \
  --attributes '{
    "KmsMasterKeyId": "alias/aws/sqs",
    "KmsDataKeyReusePeriodSeconds": "300"
  }'
```

The data-key reuse period controls how long SQS can reuse a data key before requesting another one from KMS.

The supported reuse period ranges from 60 to 86,400 seconds.

A shorter period results in more frequent KMS requests. A longer period can reduce KMS request activity but changes the operational characteristics of data-key reuse.

### Enable encryption using a customer-managed KMS key

Example:

```bash
aws sqs set-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/order-queue \
  --attributes '{
    "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
    "KmsDataKeyReusePeriodSeconds": "300"
  }'
```

Use a customer-managed key when explicit key ownership, policy control, auditing, or lifecycle governance is required.

Before enabling customer-managed encryption, verify that the relevant producers, consumers, and AWS service integrations can use the key as required.

## AWS KMS Permissions

When a queue uses a customer-managed KMS key, applications and integrated AWS services may require additional KMS permissions.

Common permissions include:

| Permission | Purpose |
|---|---|
| `kms:GenerateDataKey` | Generate data keys for encryption |
| `kms:Decrypt` | Decrypt data keys and encrypted data as required |

The exact permission requirements depend on the operation and integration.

### Example KMS identity policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowQueueEncryptionOperations",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The IAM identity policy alone is not sufficient if the KMS key policy does not authorize the principal or delegate permission through IAM.

### KMS key policy considerations

A customer-managed KMS key policy should:

- Allow the required key administrators to manage the key.
- Authorize the required application roles.
- Permit required AWS service integrations.
- Avoid unrestricted principals.
- Preserve a recovery path for key administration.
- Follow the organization's key rotation and deletion policies.

For SNS-to-SQS encrypted delivery, the KMS key policy must also permit the SNS service to use the key as required by the integration.

An encrypted queue can reject otherwise valid message operations if KMS authorization is incomplete.

## Encryption in Transit

Encryption at rest protects stored messages. Encryption in transit protects communication between applications and AWS endpoints.

Use HTTPS/TLS for SQS API requests.

AWS SDKs and AWS CLI communicate with SQS through HTTPS endpoints by default.

Avoid disabling certificate verification or configuring custom HTTP clients that accept invalid certificates.

### Enforce TLS through a queue policy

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
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-queue",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

An explicit deny overrides conflicting allow permissions.

This policy protects the queue against requests made without secure transport.

## VPC Endpoints and Private Network Access

Applications running inside a VPC can access SQS through an AWS PrivateLink interface VPC endpoint.

This allows private connectivity to SQS without requiring the application to route API traffic through a public internet gateway or NAT gateway.

```mermaid
flowchart TD
    A[Application in Private Subnet] --> B[Interface VPC Endpoint]
    B --> C[AWS PrivateLink]
    C --> D[Amazon SQS]

    E[Endpoint Security Group] --> B
    F[VPC Endpoint Policy] --> B
```

### Benefits

- Private connectivity to SQS.
- Reduced dependence on public network routing.
- Centralized endpoint access control.
- Better alignment with private workload architectures.
- Potential reduction in NAT data-processing costs, depending on the network design.

### Endpoint security

Configure:

- Endpoint security groups.
- VPC endpoint policies.
- DNS resolution.
- IAM permissions.
- Queue resource policies where required.

A VPC endpoint policy controls which SQS actions and resources can be accessed through that endpoint. It does not independently grant IAM permissions.

A restrictive endpoint policy can block otherwise authorized requests.

### Example endpoint policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": [
        "arn:aws:sqs:ap-south-1:123456789012:order-queue"
      ]
    }
  ]
}
```

Use a policy that matches the intended workloads and queue boundaries. Avoid allowing access to every queue when the application only needs a specific set.

## Protecting Message Payloads

Encryption protects message data at rest and in transit, but applications must also control what information they place in messages.

Avoid including:

- Passwords.
- API keys.
- Database credentials.
- Long-lived access tokens.
- Payment card security codes.
- Unnecessary personal information.
- Complete confidential documents.

Prefer stable identifiers and references.

For example, instead of publishing a complete customer record:

```json
{
  "customer_id": "cus_12345",
  "event_type": "customer.updated"
}
```

The consumer can retrieve the required information through an authorized application service or database access layer.

For large documents, use S3 references with restricted IAM permissions and appropriate object encryption.

### Data minimization

Data minimization reduces the impact of:

- Unauthorized queue access.
- Accidental log exposure.
- DLQ inspection.
- Message replay.
- Cross-account delivery.
- Long retention periods.

A queue should carry only the information necessary for its intended processing responsibility.

## Dead-Letter Queue Security

Dead-letter queues often contain messages that failed repeatedly.

These messages can be particularly sensitive because they may represent:

- Failed payment operations.
- Customer records.
- Invalid business events.
- External API requests.
- Documents awaiting recovery.

Treat DLQs as production data stores rather than harmless debugging resources.

### DLQ security practices

- Apply encryption requirements to DLQs.
- Restrict access to operational roles.
- Avoid granting every consumer unrestricted DLQ access.
- Monitor message movement and redrive operations.
- Audit manual inspection and replay activity.
- Preserve message payload confidentiality.
- Apply appropriate retention policies.
- Use controlled redrive procedures.

The source queue and DLQ should have compatible queue types: Standard queues use Standard DLQs, and FIFO queues use FIFO DLQs.

### Redrive permissions

Operational roles may require permissions such as:

- `sqs:StartMessageMoveTask`
- `sqs:CancelMessageMoveTask`
- `sqs:ListMessageMoveTasks`

Grant these permissions only to authorized operational identities.

Redrive operations should be monitored and rate-controlled to avoid overwhelming consumers or downstream systems.

## Monitoring and Auditing

Security controls must be observable.

Use CloudTrail, CloudWatch, and application-level logging to understand queue access and operational behavior.

### CloudTrail

CloudTrail records supported AWS API activity, including relevant SQS management and data events when configured.

Review activity involving:

- Queue creation and deletion.
- Queue attribute changes.
- Queue policy changes.
- Encryption configuration changes.
- Access policy modifications.
- Message API operations when the required data-event logging is enabled.

Do not assume every SQS message operation is included in default CloudTrail event history. Configure and validate the appropriate data-event logging for the queues that require message-level API auditing.

### CloudWatch monitoring

Monitor:

| Metric or signal | Security or operational relevance |
|---|---|
| Unexpected receive activity | May indicate unintended consumer access |
| Unexpected delete activity | May indicate unauthorized message deletion |
| DLQ message growth | May indicate processing or integration failures |
| Queue policy changes | May indicate access-control modifications |
| KMS access failures | May indicate encryption permission problems |
| Queue backlog growth | May indicate consumer failure or resource exhaustion |

CloudWatch queue metrics are approximate operational indicators, not a complete security audit trail.

### Application-level logging

Log:

- Event ID.
- Queue name.
- Consumer identity or workload name.
- Processing outcome.
- Correlation ID.
- Authorization failures.
- KMS-related failures.
- Message replay activity.

Avoid logging complete message bodies, credentials, or sensitive business information.

## Infrastructure as Code Security

Security configuration should be version-controlled and reviewed alongside application code.

Terraform provides resources for queue encryption, queue policies, and KMS configuration.

### Terraform example

```hcl
resource "aws_kms_key" "sqs" {
  description             = "Customer-managed key for SQS encryption"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  tags = {
    Environment = "production"
    Service     = "order-processing"
  }
}

resource "aws_kms_alias" "sqs" {
  name          = "alias/order-queue-key"
  target_key_id = aws_kms_key.sqs.key_id
}

resource "aws_sqs_queue" "order" {
  name                       = "order-queue"
  kms_master_key_id          = aws_kms_key.sqs.arn
  kms_data_key_reuse_period_seconds = 300

  message_retention_seconds = 345600
  visibility_timeout_seconds = 60

  tags = {
    Environment = "production"
    Service     = "order-processing"
  }
}

resource "aws_sqs_queue_policy" "order" {
  queue_url = aws_sqs_queue.order.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "DenyInsecureTransport"
        Effect = "Deny"
        Principal = {
          AWS = "*"
        }
        Action   = "sqs:*"
        Resource = aws_sqs_queue.order.arn
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}
```

This example establishes a customer-managed KMS key, an encrypted queue, and a TLS enforcement policy.

A complete production deployment must also configure:

- KMS key policies.
- Producer and consumer IAM roles.
- Queue access policies.
- DLQ encryption and access controls.
- CloudTrail and CloudWatch monitoring.
- Key administration and recovery procedures.
- Appropriate lifecycle protection for critical resources.

### Infrastructure validation

Include security validation in CI/CD.

Recommended checks:

- Reject unrestricted queue resource policies.
- Detect wildcard permissions that are not justified.
- Verify encryption configuration.
- Validate KMS key policies.
- Check for public or unintended cross-account access.
- Ensure DLQs have appropriate security controls.
- Detect accidental removal of critical encryption settings.
- Review infrastructure changes before production deployment.

Use policy-as-code tools such as Checkov, tfsec, or AWS IAM Access Analyzer where appropriate.

## Key Rotation and Key Lifecycle Management

Customer-managed KMS keys require lifecycle management.

Important considerations include:

- Key administrators.
- Key usage permissions.
- Automatic rotation.
- Key deletion protection.
- Recovery procedures.
- Historical message accessibility.

AWS KMS supports automatic rotation for eligible symmetric customer-managed keys.

Rotation changes the backing key material while preserving the logical key identity. Applications continue referencing the same KMS key ARN.

Do not schedule a key for deletion while queues still contain messages encrypted under that key or while operational recovery may require decrypting those messages.

Before disabling or deleting a key:

1. Identify all queues and integrations using it.
2. Evaluate the impact on existing encrypted messages.
3. Confirm that no required recovery or replay process depends on it.
4. Coordinate queue encryption changes where necessary.
5. Verify the replacement key and permissions.
6. Follow the organization's key retirement policy.

Key deletion is a security and availability event, not merely a housekeeping operation.

## Common Security Misconfigurations

| Misconfiguration | Risk | Recommended approach |
|---|---|---|
| Using `sqs:*` for every application | Excessive permissions | Grant only required actions |
| Embedding AWS access keys in source code | Credential exposure | Use IAM roles and temporary credentials |
| Allowing wildcard principals in queue policies | Unintended access | Restrict principals and resources |
| Enabling encryption without validating KMS policies | Producers or consumers may fail | Test key authorization for all integrations |
| Assuming encryption grants authorization | Unauthorized access remains possible | Configure IAM and resource policies |
| Using public network access unnecessarily | Larger network exposure | Consider interface VPC endpoints |
| Omitting TLS enforcement | Insecure transport may be permitted | Deny requests without secure transport |
| Exposing complete messages in logs | Sensitive data leakage | Log identifiers and metadata |
| Giving developers unrestricted DLQ access | Sensitive failed messages may be exposed | Use restricted operational roles |
| Deleting KMS keys prematurely | Encrypted messages may become inaccessible | Follow controlled key retirement |
| Ignoring CloudTrail data events | Message API activity may not be audited | Enable the required data-event logging |
| Treating endpoint policies as IAM grants | Requests may still be unauthorized | Configure all applicable authorization layers |

## Production Security Checklist

### Identity and access

- [ ] Producers and consumers use separate IAM roles where appropriate.
- [ ] IAM policies grant only required SQS actions.
- [ ] Resource policies restrict access to intended principals.
- [ ] Cross-account access is explicitly authorized.
- [ ] Long-term credentials are not embedded in application code.
- [ ] Administrative permissions are separated from application permissions.

### Encryption and networking

- [ ] Encryption at rest is configured according to data requirements.
- [ ] Customer-managed KMS key policies authorize required principals.
- [ ] KMS key rotation and lifecycle policies are defined.
- [ ] TLS is used for SQS API communication.
- [ ] Insecure transport is denied where required.
- [ ] VPC endpoints are configured for private workloads where appropriate.
- [ ] Endpoint policies restrict access to intended resources.

### Message and payload protection

- [ ] Message payloads contain only required information.
- [ ] Credentials and sensitive tokens are never published.
- [ ] Large objects use appropriately secured S3 storage.
- [ ] S3 bucket and object permissions are restricted.
- [ ] DLQs have appropriate encryption and access controls.
- [ ] Application logs do not expose complete sensitive payloads.

### Monitoring and governance

- [ ] CloudTrail management events are reviewed.
- [ ] Required SQS data events are configured.
- [ ] CloudWatch alarms cover queue and failure behavior.
- [ ] IAM and queue policy changes are audited.
- [ ] KMS access failures are monitored.
- [ ] Infrastructure security checks run in CI/CD.
- [ ] Key deletion and queue deletion have appropriate safeguards.
- [ ] Security and recovery procedures are documented and tested.

## Key Takeaways

- SQS security requires coordinated IAM identity policies, queue resource policies, encryption, network controls, and auditing.
- Use separate least-privilege IAM roles for producers, consumers, and operational administrators.
- Server-side encryption protects messages at rest, while TLS protects API communication in transit; neither replaces authorization.
- Customer-managed KMS keys require correct key policies, lifecycle management, and permissions for all relevant application and AWS service integrations.
- Treat message payloads and DLQs as sensitive production data, and enforce data minimization, restricted access, and continuous security monitoring.