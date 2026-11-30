# 03- Topic Attributes and Policy Commands

## Overview

Amazon Simple Notification Service (SNS) topic attributes define the configuration and operational behavior of a topic. Topic policies define which AWS principals and services can perform actions on that topic.

These configurations control important aspects of an SNS-based messaging architecture:

- **Topic attributes:** Encryption, delivery policies, display names, FIFO behavior, content-based deduplication, and other topic-level settings.
- **Topic resource policies:** Cross-account access, service-to-service publishing, and restrictions on who can publish or subscribe.
- **Operational configuration:** Reading and updating attributes, inspecting policies, and validating changes through AWS CLI and Boto3.

Topic attributes and resource policies serve different purposes. Attributes configure the topic, while resource policies establish resource-based authorization.

For production systems, both should be managed through infrastructure as code wherever possible. AWS CLI commands are useful for inspection, troubleshooting, controlled operational changes, and automation.

## SNS Topic Attributes

### Understanding Topic Attributes

SNS topic attributes are key-value configuration properties associated with an SNS topic.

They determine how SNS handles messages, encryption, delivery, and topic behavior.

Retrieve the attributes of an existing topic:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:payment-events \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "TopicArn": "arn:aws:sns:ap-south-1:123456789012:payment-events",
        "DisplayName": "Payment Events",
        "SubscriptionsConfirmed": "4",
        "SubscriptionsPending": "0",
        "SubscriptionsDeleted": "1",
        "Policy": "{...}",
        "Owner": "123456789012",
        "KmsMasterKeyId": "alias/aws/sns"
    }
}
```

SNS returns topic attributes as strings, including numeric-looking values and JSON-encoded policies.

### Important Topic Attributes

| Attribute | Purpose | Operational consideration |
|---|---|---|
| `TopicArn` | Identifies the topic | Use the ARN in IAM policies and integrations |
| `DisplayName` | Human-readable topic name | Primarily useful for SMS-related notifications |
| `Policy` | Topic resource policy | Controls resource-based access |
| `KmsMasterKeyId` | Encryption key configuration | Requires appropriate KMS permissions and key policy |
| `DeliveryPolicy` | Delivery retry configuration | Relevant to supported HTTP/S delivery protocols |
| `SubscriptionsConfirmed` | Confirmed subscription count | Useful for operational inspection |
| `SubscriptionsPending` | Pending subscription count | Indicates subscriptions awaiting confirmation |
| `SubscriptionsDeleted` | Deleted subscription count | Historical subscription-related information |
| `FifoTopic` | Indicates FIFO topic behavior | Set during FIFO topic creation |
| `ContentBasedDeduplication` | Enables content-based deduplication | Applies to FIFO topics |

Not every attribute is available for every topic type or protocol. Attribute support should be validated against the SNS API documentation before automating configuration changes.

## Reading Topic Attributes

### Retrieve All Attributes

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region ap-south-1
```

Use this command when investigating a topic's complete configuration.

### Retrieve a Specific Attribute

AWS CLI does not provide a dedicated API operation to retrieve only one SNS topic attribute. Use JMESPath filtering against the returned response.

Retrieve the encryption key:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.KmsMasterKeyId" \
    --output text
```

Retrieve the display name:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.DisplayName" \
    --output text
```

Retrieve subscription counts:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.{Confirmed:SubscriptionsConfirmed,Pending:SubscriptionsPending,Deleted:SubscriptionsDeleted}" \
    --output table
```

These queries are useful in deployment validation scripts and operational runbooks.

### Inspect FIFO Configuration

```bash
aws sns get-topic-attributes \
    --topic-arn "$FIFO_TOPIC_ARN" \
    --query "Attributes.{FifoTopic:FifoTopic,ContentBasedDeduplication:ContentBasedDeduplication}" \
    --output table
```

A FIFO topic must have been created with the FIFO configuration. Do not treat FIFO behavior as a setting that can be freely enabled on an existing Standard topic.

## Updating Topic Attributes

### Using `set-topic-attributes`

The `set-topic-attributes` command updates a supported topic attribute.

Syntax:

```bash
aws sns set-topic-attributes \
    --topic-arn <topic-arn> \
    --attribute-name <attribute-name> \
    --attribute-value <attribute-value> \
    --region <region>
```

The operation does not return a detailed configuration response. Retrieve the attributes again to verify the change.

### Update Display Name

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name DisplayName \
    --attribute-value "Payment Events" \
    --region ap-south-1
```

The display name is primarily relevant to SMS notifications. It is not a replacement for the topic ARN or an application-level event identifier.

### Configure Server-Side Encryption

SNS supports server-side encryption using AWS KMS.

Use the AWS-managed SNS key:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name KmsMasterKeyId \
    --attribute-value alias/aws/sns \
    --region ap-south-1
```

Alternatively, use a customer-managed KMS key:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name KmsMasterKeyId \
    --attribute-value arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Verify the configuration:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.KmsMasterKeyId" \
    --output text \
    --region ap-south-1
```

Production considerations:

- Prefer customer-managed keys when key ownership, rotation controls, or audit requirements demand them.
- Ensure the KMS key is in the same Region as the SNS topic.
- Configure the KMS key policy and IAM permissions for the required SNS operations.
- Consider the impact of disabling or scheduling deletion of a key.
- Encryption at rest does not replace TLS for clients communicating with AWS APIs.

Changing encryption configuration does not remove the need to review permissions for publishers and subscribers.

### Configure HTTP/S Delivery Policy

SNS delivery policies control retry behavior for supported HTTP/S subscriptions.

A delivery policy can specify retry intervals and retry limits.

Example policy:

```json
{
    "healthyRetryPolicy": {
        "minDelayTarget": 2,
        "maxDelayTarget": 60,
        "numRetries": 5,
        "numMaxDelayRetries": 5,
        "numNoDelayRetries": 0,
        "backoffFunction": "exponential"
    }
}
```

Save the policy in `delivery-policy.json`, then apply it:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name DeliveryPolicy \
    --attribute-value file://delivery-policy.json \
    --region ap-south-1
```

Verify:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.DeliveryPolicy" \
    --output json \
    --region ap-south-1
```

Important considerations:

- Delivery policies apply to supported delivery protocols, not universally to every subscription type.
- Retry behavior is subject to SNS protocol-specific delivery constraints.
- Retries can cause duplicate application-level processing.
- HTTP endpoints should implement idempotency and return appropriate HTTP status codes.
- Configure application-side timeouts and capacity to tolerate retry bursts.

Do not assume that changing a topic delivery policy changes SQS queue visibility timeouts, Lambda event source mapping behavior, or consumer retry policies.

## SNS Topic Resource Policies

### Understanding Topic Policies

An SNS topic resource policy is a JSON document attached directly to the topic.

It determines which principals can access the topic and which actions they can perform.

A resource policy is especially important when:

- Another AWS account needs to publish to a topic.
- An AWS service needs permission to publish events.
- Access must be restricted to specific IAM principals.
- A topic must enforce conditions on publishing requests.

SNS authorization can involve multiple policy layers:

| Policy type | Purpose |
|---|---|
| IAM identity policy | Grants permissions to an IAM user, role, or group |
| SNS topic resource policy | Grants or restricts access to the SNS topic |
| AWS Organizations SCP | Sets organization-level permission boundaries |
| Permissions boundary | Limits the maximum permissions available to an IAM identity |
| KMS key policy | Controls access to the encryption key |

A successful SNS request must satisfy all applicable authorization requirements.

### Topic Policy Structure

A topic policy follows the standard AWS IAM policy structure.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowApplicationPublish",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:role/payment-service-role"
            },
            "Action": [
                "sns:Publish"
            ],
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

Important policy elements:

| Element | Description |
|---|---|
| `Version` | IAM policy language version |
| `Statement` | One or more permission statements |
| `Sid` | Optional statement identifier |
| `Effect` | `Allow` or `Deny` |
| `Principal` | Identity receiving the permission |
| `Action` | SNS API actions being authorized |
| `Resource` | SNS topic ARN |
| `Condition` | Optional request restrictions |

The `Resource` should identify the intended topic ARN rather than using a wildcard.

## Reading Topic Policies

### Retrieve the Current Policy

The topic policy is exposed through the `Policy` topic attribute.

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.Policy" \
    --output text \
    --region ap-south-1
```

For formatted JSON output:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.Policy" \
    --output text \
    --region ap-south-1 | jq .
```

This is useful when diagnosing authorization failures or reviewing existing access grants.

### Save the Policy to a File

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.Policy" \
    --output text \
    --region ap-south-1 > current-topic-policy.json
```

Review the policy before making changes.

Do not overwrite a policy without understanding the existing statements. A topic policy may contain permissions required by other applications, accounts, or AWS services.

## Updating Topic Policies

### Using `set-topic-attributes`

SNS topic policies are updated through the `Policy` attribute.

Create a policy file:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPaymentServicePublish",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:role/payment-service-role"
            },
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

Apply the policy:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name Policy \
    --attribute-value file://topic-policy.json \
    --region ap-south-1
```

Verify the updated policy:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --query "Attributes.Policy" \
    --output text \
    --region ap-south-1 | jq .
```

The `Policy` attribute represents the topic's resource policy. Treat an update as a replacement of the policy document, not as an automatic merge with existing statements.

### Policy Update Workflow

```mermaid
flowchart TD
    A[Retrieve current topic policy] --> B[Review existing statements]
    B --> C[Prepare updated policy JSON]
    C --> D[Validate principals, actions and resources]
    D --> E[Apply using set-topic-attributes]
    E --> F[Retrieve updated policy]
    F --> G[Run authorization tests]
    G --> H[Record change and audit evidence]
```

For production changes, preserve the previous policy and use version-controlled policy files.

## Practical Topic Policy Examples

### Allow a Specific IAM Role to Publish

Use this policy when a backend service should publish messages but should not administer the topic.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPaymentServicePublish",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:role/payment-service-role"
            },
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

The role should also have the necessary identity-based permission where required.

Avoid granting `sns:*` to an application role. Publishing and topic administration are separate responsibilities.

### Allow an AWS Service to Publish

AWS services such as Amazon S3 and Amazon EventBridge can publish events to SNS topics when the appropriate resource policy permits it.

Example: allow S3 to publish notifications from a specific bucket.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowS3BucketNotifications",
            "Effect": "Allow",
            "Principal": {
                "Service": "s3.amazonaws.com"
            },
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:document-events",
            "Condition": {
                "ArnEquals": {
                    "aws:SourceArn": "arn:aws:s3:::company-document-bucket"
                },
                "StringEquals": {
                    "aws:SourceAccount": "123456789012"
                }
            }
        }
    ]
}
```

The `aws:SourceArn` and `aws:SourceAccount` conditions restrict the publishing source and help prevent confused-deputy scenarios.

For S3 notification integrations, also ensure the bucket and topic are in compatible Regions and that the topic configuration meets S3 notification requirements.

### Allow Cross-Account Publishing

Suppose an application in account `111111111111` needs to publish to a topic owned by account `123456789012`.

The topic owner must grant the external principal access.

Example resource policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowExternalAccountPublisher",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::111111111111:role/external-payment-publisher"
            },
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events"
        }
    ]
}
```

The external role also needs an identity policy granting `sns:Publish` on the target topic.

Cross-account authorization therefore requires reviewing both sides:

1. The topic owner's resource policy.
2. The publisher's identity policy.

If the topic uses a customer-managed KMS key, verify that the publisher and SNS service have the required KMS permissions and that the key policy permits the required use.

## Restricting Topic Access with Conditions

IAM policy conditions provide additional controls over topic access.

Common condition keys include:

| Condition key | Purpose |
|---|---|
| `aws:SourceArn` | Restricts requests to a specified AWS resource |
| `aws:SourceAccount` | Restricts requests to a specific AWS account |
| `aws:PrincipalArn` | Matches the requesting principal ARN where supported |
| `aws:SecureTransport` | Controls requests based on secure transport |
| `aws:RequestedRegion` | Restricts requests to specified Regions where applicable |

Example: explicitly deny requests that do not use secure transport.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyInsecureTransport",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "sns:*",
            "Resource": "arn:aws:sns:ap-south-1:123456789012:payment-events",
            "Condition": {
                "Bool": {
                    "aws:SecureTransport": "false"
                }
            }
        }
    ]
}
```

Explicit denies override applicable allows. Test restrictive policies carefully to avoid blocking legitimate service integrations or administrative access.

Condition-key availability and behavior can vary by service action. Validate each condition against the SNS authorization reference before using it as a security boundary.

## Policy Management Best Practices

### Apply Least Privilege

Grant only the actions required by each principal.

| Workload | Typical permission |
|---|---|
| Backend publisher | `sns:Publish` |
| Subscription administration service | `sns:Subscribe`, `sns:Unsubscribe`, as required |
| Topic configuration automation | Specific topic-management actions |
| Monitoring role | Required read-only SNS and CloudWatch actions |
| External AWS service | `sns:Publish` with source restrictions |

Avoid using broad wildcard actions or principals unless there is a documented requirement.

### Avoid Broad Principals

Avoid policies such as:

```json
{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "sns:Publish",
    "Resource": "*"
}
```

This can expose the topic to unintended publishers.

Use explicit account IDs, role ARNs, service principals, and source conditions.

### Preserve Existing Policy Statements

SNS topic policy updates replace the policy document.

A common operational mistake is creating a new policy with one statement and unintentionally removing permissions required by existing integrations.

A safe update process should:

1. Retrieve the current policy.
2. Store the current version.
3. Merge the intended change with existing statements.
4. Validate the resulting policy.
5. Apply the complete document.
6. Verify all required integrations.

For larger environments, manage policies through Terraform or CloudFormation instead of manually editing them through CLI commands.

### Separate Publisher and Administrator Roles

Use separate IAM roles for application publishing and infrastructure management.

For example:

- `payment-service-role`: publishes payment events.
- `sns-topic-admin-role`: manages topic attributes and policies.
- `monitoring-role`: reads operational configuration and metrics.

This reduces the impact of compromised application credentials.

## Boto3: Topic Attributes and Policy Management

### Initialize the SNS Client

```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "mode": "standard",
        "max_attempts": 5,
    },
    connect_timeout=5,
    read_timeout=10,
)

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sns = session.client(
    "sns",
    config=config,
)
```

In production, prefer workload IAM roles or IAM Identity Center-based credentials rather than embedding access keys.

### Retrieve Topic Attributes

```python
def get_topic_attributes(topic_arn: str) -> dict:
    response = sns.get_topic_attributes(
        TopicArn=topic_arn
    )

    return response["Attributes"]
```

Usage:

```python
attributes = get_topic_attributes(
    "arn:aws:sns:ap-south-1:123456789012:payment-events"
)

print("Topic ARN:", attributes.get("TopicArn"))
print("Encryption:", attributes.get("KmsMasterKeyId"))
print("Confirmed subscriptions:", attributes.get("SubscriptionsConfirmed"))
```

### Update a Topic Attribute

```python
def set_topic_attribute(
    topic_arn: str,
    attribute_name: str,
    attribute_value: str,
) -> None:
    sns.set_topic_attributes(
        TopicArn=topic_arn,
        AttributeName=attribute_name,
        AttributeValue=attribute_value,
    )
```

Usage:

```python
set_topic_attribute(
    topic_arn="arn:aws:sns:ap-south-1:123456789012:payment-events",
    attribute_name="DisplayName",
    attribute_value="Payment Events",
)
```

The function deliberately accepts strings because SNS topic attribute values are supplied through the API as strings.

Validate the attribute name and value against the supported SNS API attributes before invoking this helper from an automated deployment workflow.

### Retrieve and Update a Topic Policy

```python
import json


def get_topic_policy(topic_arn: str) -> dict:
    response = sns.get_topic_attributes(
        TopicArn=topic_arn
    )

    policy_json = response["Attributes"]["Policy"]
    return json.loads(policy_json)


def set_topic_policy(
    topic_arn: str,
    policy: dict,
) -> None:
    policy_json = json.dumps(policy)

    sns.set_topic_attributes(
        TopicArn=topic_arn,
        AttributeName="Policy",
        AttributeValue=policy_json,
    )
```

Usage:

```python
topic_arn = (
    "arn:aws:sns:ap-south-1:123456789012:payment-events"
)

policy = get_topic_policy(topic_arn)

print(json.dumps(policy, indent=2))
```

When updating the policy, preserve existing statements:

```python
policy = get_topic_policy(topic_arn)

new_statement = {
    "Sid": "AllowPaymentServicePublish",
    "Effect": "Allow",
    "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/payment-service-role"
    },
    "Action": "sns:Publish",
    "Resource": topic_arn,
}

statements = policy.setdefault("Statement", [])

if not any(
    statement.get("Sid") == new_statement["Sid"]
    for statement in statements
):
    statements.append(new_statement)

set_topic_policy(
    topic_arn=topic_arn,
    policy=policy,
)
```

This example uses a statement identifier to avoid adding the same statement repeatedly. It is a simple automation pattern, not a complete IAM policy merge engine. Production tooling should validate duplicate SIDs, statement semantics, policy size, and concurrent updates.

### Production Considerations for Boto3

- Handle `AccessDenied` separately from missing resources and invalid parameters.
- Do not log credentials, sensitive policy data, or unnecessary account metadata.
- Treat a timeout during a policy update as an ambiguous outcome; retrieve the policy before retrying.
- Use version-controlled policy documents as the desired state.
- Avoid concurrent policy writers that can overwrite one another's changes.
- Use deployment roles with narrowly scoped permissions.
- Test policy changes in a non-production account before applying them to production.

## Infrastructure as Code

For stable production environments, manage topic attributes and policies through infrastructure as code.

### Terraform: SNS Topic Attributes

```hcl
resource "aws_sns_topic" "payment_events" {
  name = "payment-events"

  display_name = "Payment Events"

  kms_master_key_id = "alias/aws/sns"

  tags = {
    Environment = "production"
    Service     = "payments"
    ManagedBy   = "terraform"
  }
}
```

### Terraform: Topic Policy

```hcl
data "aws_iam_policy_document" "payment_events" {
  statement {
    sid    = "AllowPaymentServicePublish"
    effect = "Allow"

    principals {
      type = "AWS"

      identifiers = [
        "arn:aws:iam::123456789012:role/payment-service-role"
      ]
    }

    actions = [
      "sns:Publish"
    ]

    resources = [
      aws_sns_topic.payment_events.arn
    ]
  }
}

resource "aws_sns_topic_policy" "payment_events" {
  arn    = aws_sns_topic.payment_events.arn
  policy = data.aws_iam_policy_document.payment_events.json
}
```

This separates topic configuration from access-control configuration.

Operational recommendations:

- Keep topic and policy definitions in source control.
- Use separate state and deployment roles according to environment boundaries.
- Review Terraform plans before applying policy changes.
- Avoid managing the same topic policy through both Terraform and manual CLI automation.
- Detect configuration drift during CI/CD or scheduled infrastructure reviews.

## Operational Troubleshooting

### AccessDenied

Example:

```text
An error occurred (AuthorizationError) when calling the Publish operation:
User is not authorized to perform sns:Publish
```

Investigate:

- IAM identity policy attached to the calling principal.
- SNS topic resource policy.
- Explicit denies in IAM policies, SCPs, or permissions boundaries.
- Cross-account principal configuration.
- KMS key policy if encryption is enabled.
- Whether the request targets the correct account and Region.

### Invalid Parameter

Example:

```text
InvalidParameterException
```

Common causes:

- Unsupported attribute name.
- Invalid JSON policy.
- Incorrect topic ARN.
- Invalid principal ARN.
- Unsupported attribute for the selected topic type.
- Malformed delivery policy.

Validate JSON before applying it:

```bash
jq empty topic-policy.json
```

### Policy Update Removes Existing Permissions

If an integration stops working immediately after a policy update:

1. Retrieve the current policy.
2. Compare it with the previous version.
3. Identify missing statements.
4. Restore the required permissions.
5. Test the affected publisher or service integration.

Use version control and infrastructure-as-code plans to reduce the likelihood of accidental policy replacement.

### Encryption-Related Failures

When publishing to an encrypted topic, investigate:

- Whether the KMS key exists and is enabled.
- Whether the key belongs to the correct Region.
- Whether the relevant IAM principal has required permissions.
- Whether the KMS key policy permits the required use.
- Whether the AWS service integration supports the selected encryption configuration.

Do not resolve KMS authorization failures by granting unrestricted key access.

## Production Validation Checklist

| Area | Validation |
|---|---|
| Topic configuration | Confirm topic ARN and expected attributes |
| Encryption | Verify the configured KMS key |
| Resource policy | Confirm only approved principals are authorized |
| Cross-account access | Verify both identity and resource policies |
| Service integrations | Restrict service publishing with source conditions |
| Delivery behavior | Validate retry policy for supported protocols |
| Change management | Preserve previous policy versions |
| Infrastructure as code | Ensure one authoritative policy owner |
| Monitoring | Monitor SNS delivery failures and application-level processing |
| Testing | Validate both permitted and denied access paths |

## Key Takeaways

- SNS topic attributes configure topic behavior, while resource policies control resource-based access.
- `get-topic-attributes` retrieves configuration, and `set-topic-attributes` updates supported attributes, including the topic policy.
- Updating the `Policy` attribute replaces the complete policy document; preserve existing statements before applying changes.
- Cross-account access requires reviewing both the publisher's identity policy and the topic's resource policy, along with KMS permissions when encryption is enabled.
- Manage production topic attributes and policies through infrastructure as code, with least-privilege permissions, version control, and post-deployment verification.