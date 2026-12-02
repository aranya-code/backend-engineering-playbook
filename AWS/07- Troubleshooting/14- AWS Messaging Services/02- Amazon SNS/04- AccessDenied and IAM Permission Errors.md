# 04- AccessDenied and IAM Permission Errors

## Overview

Amazon SNS access errors occur when an AWS principal, service, or destination resource does not have the permissions required to perform an operation. These failures can occur during topic creation, subscription management, message publishing, subscription confirmation, encryption, or notification delivery.

The most common error is:

```text
AccessDenied
```

Other variations include:

```text
AccessDeniedException
AuthorizationError
AuthorizationErrorException
NotAuthorizedToUseKMS
KMSAccessDeniedException
```

An SNS authorization failure is not necessarily caused by an IAM identity policy. Access can be affected by multiple authorization layers:

- IAM identity-based policies.
- SNS topic resource policies.
- AWS Organizations service control policies (SCPs).
- Permissions boundaries.
- IAM session policies.
- VPC endpoint policies.
- AWS KMS key policies and grants.
- Destination resource policies, such as SQS queue policies.
- Service-specific resource-based permissions, such as Lambda permissions.

Troubleshooting requires identifying the principal, API operation, resource, and authorization layer responsible for the denial.

## SNS Authorization Model

SNS uses AWS authorization mechanisms to control who can manage topics, publish messages, create subscriptions, and receive notifications.

A request is evaluated using the applicable identity-based and resource-based policies, organizational controls, and service-specific authorization requirements.

### Identity-based policies

Identity-based policies are attached to IAM users, groups, or roles.

They define which SNS actions a principal can perform.

For example, an application running under an IAM role may require permission to publish messages to an orders topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrdersNotifications",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

This policy allows the principal to publish messages to the specified topic. It does not grant permission to create subscriptions, modify topic attributes, or delete the topic.

### Resource-based policies

SNS topics support resource-based policies.

A topic policy defines which AWS principals can access the topic and under what conditions.

For example, an application in another AWS account may need permission to publish to a topic.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalPublisher",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/orders-publisher"
      },
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:111111111111:orders-topic"
    }
  ]
}
```

The topic policy grants the specified external role permission to publish. The external role must also have an applicable identity-based permission allowing it to make the request.

### Authorization layers

| Layer | Purpose | Common failure |
|---|---|---|
| IAM identity policy | Grants permissions to the calling principal | Missing `sns:Publish` |
| SNS topic policy | Controls access to a topic | External account principal not authorized |
| SCP | Restricts permissions across an AWS organization | SNS actions explicitly denied |
| Permissions boundary | Limits the maximum permissions of an IAM principal | Required action excluded from boundary |
| Session policy | Restricts permissions for an assumed role session | Role session has narrower permissions |
| VPC endpoint policy | Controls requests passing through an interface endpoint | SNS action blocked by endpoint policy |
| KMS key policy | Controls access to an encryption key | Publisher cannot use the configured key |
| Destination resource policy | Authorizes SNS to deliver to a destination | SQS queue rejects SNS service principal |
| Lambda resource policy | Authorizes SNS to invoke a function | Missing `lambda:InvokeFunction` permission |

An explicit `Deny` overrides an applicable `Allow`. Adding another broad `Allow` policy does not resolve an explicit denial.

## Identify the Failing Operation

Start by identifying the exact SNS operation that failed.

Different operations require different permissions.

| Operation | IAM action |
|---|---|
| Create topic | `sns:CreateTopic` |
| Delete topic | `sns:DeleteTopic` |
| List topics | `sns:ListTopics` |
| Get topic attributes | `sns:GetTopicAttributes` |
| Set topic attributes | `sns:SetTopicAttributes` |
| Publish message | `sns:Publish` |
| Create subscription | `sns:Subscribe` |
| Confirm subscription | `sns:ConfirmSubscription` |
| List subscriptions | `sns:ListSubscriptions` |
| List subscriptions by topic | `sns:ListSubscriptionsByTopic` |
| Get subscription attributes | `sns:GetSubscriptionAttributes` |
| Set subscription attributes | `sns:SetSubscriptionAttributes` |
| Unsubscribe | `sns:Unsubscribe` |
| Add permission | `sns:AddPermission` |
| Remove permission | `sns:RemovePermission` |
| Tag resource | `sns:TagResource` |
| Remove resource tags | `sns:UntagResource` |

Do not assume that permission to publish also grants permission to manage subscriptions.

### Capture the AWS identity

Run:

```bash
aws sts get-caller-identity
```

Example:

```json
{
  "UserId": "AROAEXAMPLE:orders-api",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/orders-api-role/orders-api"
}
```

Identify:

- AWS account ID.
- IAM role or user.
- Assumed-role session.
- Whether the request is running under the expected deployment or application identity.

This is particularly important when the application runs in ECS, EKS, Lambda, EC2, or another environment using temporary credentials.

### Verify the region and resource ARN

```bash
aws configure get region
```

Inspect the topic:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

Verify that:

- The topic belongs to the expected account.
- The region is correct.
- The ARN is correct.
- The application is not using credentials from another AWS account.

A request targeting the wrong region or account can appear to be an authorization or resource-access problem.

## Troubleshoot SNS Publish Access Denied

Publishing messages requires `sns:Publish` permission on the target topic.

### Inspect the publisher identity

For an assumed role:

```bash
aws sts get-caller-identity
```

If the application uses an EC2 instance profile, ECS task role, EKS IAM role, or Lambda execution role, verify that the runtime is using the intended role.

Avoid relying on local AWS CLI credentials as proof that production permissions are correct.

### Inspect the topic policy

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --query 'Attributes.Policy' \
    --output text \
    --region ap-south-1
```

Check whether the policy:

- Allows the publisher principal.
- Allows `sns:Publish`.
- References the correct topic ARN.
- Contains restrictive conditions.
- Contains an explicit `Deny`.

### Add a least-privilege publisher policy

Attach a policy similar to the following to the application's IAM role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrdersTopic",
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

Do not use `Resource: "*"` when the application only needs to publish to a known topic.

### Test publishing

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --message '{"event_id":"order-1001","event_type":"order.created"}' \
    --region ap-south-1
```

A successful response includes a message ID.

```json
{
  "MessageId": "example-message-id"
}
```

This confirms that SNS accepted the publish request. It does not prove that subscribers successfully received or processed the message.

## Troubleshoot Subscription Creation Errors

Creating an SNS subscription requires `sns:Subscribe` permission.

For example:

```bash
aws sns subscribe \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --protocol sqs \
    --notification-endpoint arn:aws:sqs:ap-south-1:123456789012:orders-queue \
    --region ap-south-1
```

If the operation returns `AuthorizationError`, inspect the caller's IAM permissions and the topic resource policy.

### IAM policy for subscription management

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOrdersSubscription",
      "Effect": "Allow",
      "Action": [
        "sns:Subscribe",
        "sns:ListSubscriptionsByTopic",
        "sns:GetSubscriptionAttributes"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

The policy is scoped to the topic. The caller may need additional permissions for related operations, depending on the deployment workflow.

### Cross-account subscription permissions

For cross-account subscriptions, inspect both the topic owner's resource policy and the subscriber's identity policy.

For example:

- Account A owns the SNS topic.
- Account B owns the application role.
- The application role in Account B subscribes to the topic in Account A.

The topic owner must authorize the external principal to subscribe.

Example topic policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalAccountSubscription",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/orders-consumer"
      },
      "Action": [
        "sns:Subscribe"
      ],
      "Resource": "arn:aws:sns:ap-south-1:111111111111:orders-topic"
    }
  ]
}
```

The external role also needs an identity policy allowing `sns:Subscribe` on the topic.

For confirmation-based protocols, successful subscription creation does not necessarily mean the subscription is active. Complete the confirmation handshake separately.

## Troubleshoot SNS-to-SQS Access Denied

SNS-to-SQS delivery involves two independent authorization paths:

1. The publisher must be authorized to publish to the SNS topic.
2. SNS must be authorized to send messages to the SQS queue.

A successful publish does not guarantee that SNS can deliver to the queue.

### Inspect the SQS queue policy

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
    --attribute-names Policy \
    --region ap-south-1
```

The queue policy should authorize the SNS service principal to call `sqs:SendMessage`.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersTopicDelivery",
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

The `aws:SourceArn` condition restricts delivery to the expected topic.

### Check cross-account delivery

If the queue belongs to another account:

- Verify the queue policy permits the SNS service principal.
- Verify the `aws:SourceArn` condition references the correct topic.
- Verify the topic and queue regions are compatible with the integration.
- Inspect the queue's encryption configuration.
- Check the KMS key policy if the queue uses SSE-KMS.

Do not grant the SNS service principal unrestricted access to all queues.

### Distinguish delivery failures from consumer failures

| Failure | Responsible component | Investigation |
|---|---|---|
| SNS cannot send to SQS | SNS-to-SQS authorization | Queue policy and KMS permissions |
| SQS receives messages but consumer cannot read | Consumer IAM role | `sqs:ReceiveMessage` and related permissions |
| Consumer reads but cannot delete | Consumer IAM role | `sqs:DeleteMessage` |
| Application processing fails | Consumer application | Logs, retries, visibility timeout, DLQ |
| SNS accepts publish but queue receives nothing | SNS delivery path | Subscription, queue policy, filters, delivery logs |

The consumer's SQS permissions do not authorize SNS to deliver messages to the queue.

## Troubleshoot SNS-to-Lambda Access Denied

SNS invokes Lambda using the function's resource-based policy.

The Lambda execution role is used when the function code accesses AWS services. It does not authorize SNS to invoke the function.

### Inspect the Lambda resource policy

```bash
aws lambda get-policy \
    --function-name orders-notification-handler \
    --region ap-south-1
```

Check for a statement that allows the SNS service principal to invoke the function.

### Add SNS invocation permission

```bash
aws lambda add-permission \
    --function-name orders-notification-handler \
    --statement-id AllowOrdersTopicInvocation \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

The `--statement-id` must be unique within the function's resource policy. Inspect the existing policy before adding another statement.

The source ARN restriction prevents unrelated SNS topics from invoking the function.

### Verify the subscription

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

A Lambda subscription should reference the expected function ARN.

### Separate invocation from application execution

There are two distinct permission and failure domains:

| Stage | Permission or configuration |
|---|---|
| SNS invokes Lambda | Lambda resource-based policy |
| Lambda code publishes to SNS | Lambda execution role with `sns:Publish` |
| Lambda code writes to S3 | Lambda execution role with applicable S3 permissions |
| Lambda code accesses KMS | Lambda execution role and KMS key policy |
| Lambda execution fails | Function code, dependencies, timeout, memory, runtime |

SNS delivery to Lambda and successful execution of the Lambda business logic are separate concerns. Inspect Lambda metrics, logs, and asynchronous failure handling independently.

## Troubleshoot KMS Access Denied

SNS supports server-side encryption using AWS KMS.

When a topic is encrypted, publishing and delivery operations may require additional KMS permissions.

An SNS request can fail even when the caller has `sns:Publish` permission if the required KMS authorization is missing.

### Inspect topic encryption settings

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --query 'Attributes.{KmsMasterKeyId:KmsMasterKeyId}' \
    --region ap-south-1
```

If `KmsMasterKeyId` is configured, inspect the associated KMS key.

```bash
aws kms describe-key \
    --key-id alias/orders-sns-key \
    --region ap-south-1
```

### Understand KMS authorization

KMS authorization involves:

- IAM identity policies.
- KMS key policies.
- KMS grants.
- Encryption context and service-specific conditions.
- AWS service integration requirements.

The exact permissions depend on the service principal, publisher, destination, and encryption configuration.

For an encrypted SNS topic, publishers commonly need permission to use the configured key, including the required `kms:GenerateDataKey*` and `kms:Decrypt` operations for the relevant SNS publishing workflow.

Example identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseOrdersSnsKey",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey*",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

This identity policy is not sufficient by itself if the KMS key policy does not authorize the principal or otherwise enable the applicable IAM permissions.

### Inspect the key policy

```bash
aws kms get-key-policy \
    --key-id alias/orders-sns-key \
    --policy-name default \
    --region ap-south-1
```

Review:

- Whether the publisher principal is authorized.
- Whether the SNS service integration is authorized.
- Whether conditions restrict the expected account or service.
- Whether an explicit deny exists.
- Whether the key is enabled and available in the correct region.

### Encrypted SQS destinations

An encrypted SQS queue can introduce a second KMS authorization boundary.

The SNS delivery integration must be able to use the queue's KMS key according to the supported SQS encryption configuration.

Inspect the queue:

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
    --attribute-names KmsMasterKeyId \
    --region ap-south-1
```

Review the KMS key policy and required service permissions for the SNS-to-SQS delivery path.

Do not solve encryption errors by replacing a customer-managed key with an unrestricted key policy. Determine which principal or service integration is being denied.

## Troubleshoot Explicit Deny and Organization Restrictions

An IAM policy can contain an `Allow` while another policy layer explicitly denies the operation.

Common sources include:

- AWS Organizations SCPs.
- IAM permissions boundaries.
- STS session policies.
- Identity-based policies.
- Resource-based policies.
- VPC endpoint policies.

### Inspect the effective role configuration

For an IAM role:

```bash
aws iam get-role \
    --role-name orders-api-role
```

Inspect attached managed policies:

```bash
aws iam list-attached-role-policies \
    --role-name orders-api-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
    --role-name orders-api-role
```

Retrieve an inline policy:

```bash
aws iam get-role-policy \
    --role-name orders-api-role \
    --policy-name OrdersPublisherPolicy
```

Inspect the role's permissions boundary in the `get-role` response.

These commands show policy configuration, but they do not independently calculate every effective permission for a particular request.

### Inspect AWS Organizations SCPs

If the account belongs to AWS Organizations, an SCP may restrict SNS actions.

An administrator with appropriate Organizations permissions can inspect policies attached to the account:

```bash
aws organizations list-policies-for-target \
    --target-id 123456789012 \
    --filter SERVICE_CONTROL_POLICY
```

Inspect a specific policy:

```bash
aws organizations describe-policy \
    --policy-id p-example123
```

Check whether the relevant SNS or KMS action is explicitly denied or excluded from the permitted action set.

SCPs define maximum available permissions for principals in member accounts. They do not grant permissions by themselves.

### Inspect VPC endpoint policies

Applications accessing SNS through an interface VPC endpoint may be subject to an endpoint policy.

List endpoints:

```bash
aws ec2 describe-vpc-endpoints \
    --filters Name=service-name,Values=com.amazonaws.ap-south-1.sns \
    --region ap-south-1
```

Inspect the endpoint policy:

```bash
aws ec2 describe-vpc-endpoints \
    --vpc-endpoint-ids vpce-0123456789abcdef0 \
    --query 'VpcEndpoints[].PolicyDocument' \
    --output text \
    --region ap-south-1
```

Verify that the endpoint policy allows the required SNS actions and resources.

A restrictive endpoint policy can block requests even when the IAM identity policy allows them.

## Use IAM Policy Simulation Carefully

The IAM policy simulator can help evaluate identity-based permissions.

Example:

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:role/orders-api-role \
    --action-names sns:Publish \
    --resource-arns arn:aws:sns:ap-south-1:123456789012:orders-topic
```

Inspect:

- `EvalDecision`
- `MatchedStatements`
- `MissingContextValues`
- `OrganizationsDecisionDetail`
- `PermissionsBoundaryDecisionDetail`

The simulator is useful for diagnosing identity policy evaluation, but it is not a complete substitute for testing the real request.

Important limitations:

- Not every resource-based policy scenario is represented by a simple simulation.
- Service-specific authorization behavior may require separate inspection.
- KMS key policy and grant behavior must be examined independently.
- Session policies and runtime credentials may differ from the role configuration being simulated.
- VPC endpoint policy restrictions must be checked separately.

Use the simulator as one diagnostic input, not as proof that the complete production request will succeed.

## Use CloudTrail to Identify Authorization Failures

CloudTrail records AWS API activity and is useful for investigating denied SNS operations.

Search CloudTrail Event history for relevant events, including:

- `Publish`
- `Subscribe`
- `CreateTopic`
- `SetTopicAttributes`
- `ConfirmSubscription`
- `AddPermission`
- `RemovePermission`

Example lookup:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=Publish \
    --max-results 20 \
    --region ap-south-1
```

Inspect the event's:

- `eventSource`
- `eventName`
- `awsRegion`
- `userIdentity`
- `requestParameters`
- `errorCode`
- `errorMessage`
- `resources`

A denied event may identify the API operation and principal involved.

CloudTrail Event history is regional and has a limited retention window. For longer retention and centralized analysis, configure a trail or CloudTrail Lake according to organizational requirements.

Do not assume that every internal service-to-service delivery failure appears as a normal caller-originated SNS API event. Combine CloudTrail with SNS delivery status logs, CloudWatch metrics, and destination service logs.

## Production Example: FastAPI Publisher

A FastAPI application may publish order events to SNS using an IAM role assigned to its runtime environment.

The application should use the AWS SDK credential provider chain instead of storing long-lived access keys in application configuration.

Install Boto3:

```bash
pip install boto3
```

Example publisher:

```python
import json
import os
from typing import Any

import boto3
from botocore.exceptions import ClientError


class SnsPublisher:
    def __init__(self) -> None:
        topic_arn = os.environ["ORDERS_TOPIC_ARN"]
        region = os.environ.get("AWS_REGION", "ap-south-1")

        self.topic_arn = topic_arn
        self.client = boto3.client("sns", region_name=region)

    def publish(self, event: dict[str, Any]) -> str:
        try:
            response = self.client.publish(
                TopicArn=self.topic_arn,
                Message=json.dumps(event),
                MessageAttributes={
                    "event_type": {
                        "DataType": "String",
                        "StringValue": event["event_type"],
                    }
                },
            )

            return response["MessageId"]

        except ClientError as exc:
            error = exc.response.get("Error", {})
            error_code = error.get("Code", "Unknown")

            if error_code in {
                "AccessDenied",
                "AccessDeniedException",
                "AuthorizationError",
            }:
                raise RuntimeError(
                    "The application is not authorized to publish "
                    "to the configured SNS topic."
                ) from exc

            raise
```

The application should not silently retry authorization failures indefinitely.

A practical error-handling strategy is:

| Error category | Handling |
|---|---|
| Access denied | Alert and investigate IAM or resource policy |
| Invalid topic ARN | Correct application configuration |
| Invalid message | Fix serialization or message validation |
| Throttling | Retry with exponential backoff and jitter |
| Transient service error | Retry within a bounded policy |
| KMS authorization failure | Inspect key policy and required KMS permissions |

Avoid logging credentials, authorization headers, or sensitive message contents when reporting errors.

## Infrastructure-as-Code Considerations

IAM and resource policies should be managed consistently through Terraform, CloudFormation, or AWS CDK.

### Terraform publisher role policy

```hcl
resource "aws_iam_policy" "orders_sns_publish" {
  name        = "orders-sns-publish"
  description = "Allows the orders application to publish notifications"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "PublishOrdersTopic"
        Effect   = "Allow"
        Action   = ["sns:Publish"]
        Resource = aws_sns_topic.orders.arn
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "orders_sns_publish" {
  role       = aws_iam_role.orders_api.name
  policy_arn = aws_iam_policy.orders_sns_publish.arn
}
```

### Terraform SQS queue policy

```hcl
data "aws_iam_policy_document" "orders_queue" {
  statement {
    sid    = "AllowOrdersTopicDelivery"
    effect = "Allow"

    actions = [
      "sqs:SendMessage"
    ]

    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }

    resources = [
      aws_sqs_queue.orders.arn
    ]

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_sns_topic.orders.arn]
    }
  }
}

resource "aws_sqs_queue_policy" "orders" {
  queue_url = aws_sqs_queue.orders.id
  policy    = data.aws_iam_policy_document.orders_queue.json
}
```

### Infrastructure deployment recommendations

- Scope permissions to specific topic and destination ARNs.
- Keep publisher permissions separate from subscription-management permissions.
- Manage topic policies and destination policies as code.
- Review policy changes through CI/CD.
- Avoid wildcard principals and wildcard actions.
- Validate cross-account ARNs and conditions.
- Include KMS policies in infrastructure reviews.
- Detect policy drift between Terraform state and AWS.
- Test the deployed role using its actual runtime identity.

## Monitoring and Alerting

Authorization failures can interrupt notification workflows even when SNS and the destination service are healthy.

Monitor authorization failures alongside delivery and application-level metrics.

| Signal | Purpose |
|---|---|
| CloudTrail denied API events | Identify denied management and publishing operations |
| SNS delivery status logs | Diagnose endpoint delivery authorization failures |
| `NumberOfNotificationsFailed` | Observe notification delivery failures where supported |
| Application error rate | Identify publishing failures in backend services |
| KMS error logs and events | Investigate encryption authorization problems |
| SQS queue metrics | Determine whether messages reach the destination |
| Lambda invocation metrics | Detect failures in SNS-to-Lambda integration |

For critical applications, emit structured logs containing:

- AWS operation.
- Topic ARN.
- AWS account and region.
- Runtime role identifier.
- AWS error code.
- Correlation or event ID.
- Retry attempt.
- Application service name.

Do not log secret keys, session tokens, or sensitive payloads.

Authorization failures should normally trigger an operational alert rather than an unlimited retry loop. IAM configuration changes generally require remediation, not repeated requests.

## Production Troubleshooting Workflow

Use the following sequence when an SNS operation returns an access-denied error.

```mermaid
flowchart TD
    A[AccessDenied from SNS workflow] --> B[Identify failing API operation]
    B --> C[Get caller identity]
    C --> D[Verify account, region, and resource ARN]
    D --> E[Inspect IAM identity policy]
    E --> F{Explicit deny or missing allow?}
    F -->|Yes| G[Inspect boundaries, SCPs, and session policies]
    F -->|No| H[Inspect SNS topic policy]
    G --> I[Inspect endpoint and VPC policies]
    H --> J{Cross-account or service delivery?}
    I --> J
    J -->|Yes| K[Inspect destination resource policy]
    J -->|No| L[Inspect CloudTrail event]
    K --> M[Inspect KMS permissions if encrypted]
    L --> M
    M --> N[Apply least-privilege correction]
    N --> O[Retest using actual runtime identity]
    O --> P[Monitor delivery and application processing]
```

### Operational checklist

| Check | Expected result |
|---|---|
| Caller identity | Expected IAM role or user |
| AWS account | Correct account |
| AWS region | Correct topic and destination region |
| Resource ARN | Correct topic, queue, or function |
| Identity policy | Required action is allowed |
| Resource policy | Principal and action are authorized |
| Explicit deny | No applicable explicit denial |
| Permissions boundary | Required action is within the boundary |
| SCP | Organization policy permits the operation |
| Session policy | Assumed-role session has required permissions |
| VPC endpoint policy | Required SNS action and resource are allowed |
| KMS | Required key permissions are available |
| Destination policy | SNS can access the destination |
| CloudTrail | Denied operation and principal are identified |
| Runtime test | Actual application identity can perform the operation |

## Common Mistakes and Pitfalls

| Mistake | Why it fails | Better approach |
|---|---|---|
| Granting `sns:*` to resolve an error | Hides the actual missing permission and expands the attack surface | Grant only the required actions on specific resources |
| Assuming `sns:Publish` grants subscription permissions | IAM actions are evaluated independently | Add the specific subscription-management permissions required |
| Fixing only the IAM role | Resource policies or organization restrictions may still deny access | Inspect every applicable authorization layer |
| Ignoring explicit denies | An explicit deny overrides an allow | Find and remove or appropriately scope the denying policy |
| Confusing Lambda execution role with invocation permission | SNS invokes Lambda through its resource-based policy | Add the required Lambda resource permission |
| Confusing SQS consumer permissions with SNS delivery permissions | SNS requires permission on the destination queue | Update the queue resource policy |
| Ignoring KMS permissions | SNS operations may require additional encryption authorization | Inspect the key policy, grants, and identity permissions |
| Testing with administrator credentials | Administrator access hides missing runtime permissions | Test with the actual application role |
| Assuming policy simulation proves access | The simulator does not represent every service-specific authorization condition | Combine simulation with live testing and CloudTrail |
| Retrying AccessDenied indefinitely | Policy failures are generally persistent until configuration changes | Stop or limit retries and alert operators |
| Using wildcard resource policies | Unnecessarily broadens access | Restrict principals, actions, resources, and conditions |
| Ignoring cross-account ownership | Both accounts may need appropriate authorization configuration | Coordinate identity and resource policies across accounts |

## Key Takeaways

- SNS authorization failures can originate from IAM policies, topic policies, SCPs, permissions boundaries, session policies, VPC endpoint policies, KMS policies, or destination resource policies.
- Identify the failing API operation and actual runtime principal before changing permissions.
- SNS-to-SQS and SNS-to-Lambda integrations require destination-side resource permissions in addition to publisher permissions.
- Encrypted SNS topics and destinations introduce KMS authorization requirements that must be investigated independently.
- Use CloudTrail, policy inspection, and tests with the actual application identity to resolve access errors without granting excessive permissions.