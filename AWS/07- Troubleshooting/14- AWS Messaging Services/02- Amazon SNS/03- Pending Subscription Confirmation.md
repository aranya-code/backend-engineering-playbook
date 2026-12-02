# 03- Pending Subscription Confirmation

## Overview

An Amazon SNS subscription must be confirmed before SNS can deliver notifications to its endpoint. When a subscription is created using a confirmation-based protocol, SNS sends a confirmation request to the endpoint. The subscription remains in a pending state until the confirmation handshake is completed.

A pending subscription is not an active delivery destination. Publishing messages to the topic can succeed while the intended subscriber receives no notifications.

This issue commonly affects:

- HTTP and HTTPS endpoints that have not processed the confirmation request.
- Email and email-JSON subscriptions whose confirmation link has not been accepted.
- Cross-account subscriptions where the endpoint owner has not authorized the subscription.
- Automated infrastructure deployments that create subscriptions but do not complete confirmation.
- Endpoints that reject, time out, or incorrectly process SNS confirmation requests.

The objective of this troubleshooting procedure is to identify why confirmation is pending, complete the handshake safely, and prevent the issue from recurring.

## Subscription Confirmation Lifecycle

SNS uses a confirmation handshake for protocols that require endpoint ownership or authorization verification.

The lifecycle is:

1. A publisher or infrastructure deployment creates a subscription.
2. SNS creates the subscription in a pending state.
3. SNS sends a confirmation request to the endpoint.
4. The endpoint receives the request and processes the confirmation.
5. The endpoint or authorized operator follows the confirmation URL or uses the confirmation token.
6. SNS activates the subscription.
7. SNS can deliver notifications to the confirmed endpoint.

```mermaid
sequenceDiagram
    participant App as Application
    participant SNS as Amazon SNS
    participant Endpoint as Subscriber Endpoint
    participant Operator as Endpoint Owner

    App->>SNS: Subscribe to topic
    SNS-->>App: Subscription ARN or pending status
    SNS->>Endpoint: SubscriptionConfirmation
    Endpoint->>Endpoint: Validate and process request
    Endpoint-->>Operator: Confirmation link or token
    Operator->>SNS: Confirm subscription
    SNS-->>Operator: Subscription confirmed
    SNS->>SNS: Activate subscription
    SNS-->>App: Subscription is active
```

The confirmation request contains fields such as:

| Field | Purpose |
|---|---|
| `Type` | Identifies the message as `SubscriptionConfirmation`. |
| `MessageId` | Unique identifier for the SNS message. |
| `TopicArn` | ARN of the topic associated with the subscription. |
| `Token` | Token used to confirm the subscription. |
| `SubscribeURL` | URL that can be used to complete confirmation. |
| `Timestamp` | Time at which SNS generated the message. |
| `Signature` | SNS signature used to authenticate the message. |
| `SigningCertURL` | URL identifying the certificate used to verify the signature. |

The exact payload should be treated as untrusted input until its authenticity has been verified.

## Identify a Pending Subscription

### Inspect subscriptions for a topic

Use the AWS CLI to list subscriptions associated with a topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

A pending subscription can appear with the ARN value:

```text
PendingConfirmation
```

Example response:

```json
{
  "Subscriptions": [
    {
      "SubscriptionArn": "PendingConfirmation",
      "Owner": "123456789012",
      "Protocol": "https",
      "Endpoint": "https://api.example.com/sns/notifications",
      "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

This indicates that SNS has created the subscription but has not completed its confirmation.

### Inspect all subscriptions

For a broader view:

```bash
aws sns list-subscriptions \
    --region ap-south-1
```

Use this when the topic ARN is unknown or when investigating multiple subscriptions in an account.

### Inspect subscription attributes

For a confirmed subscription, inspect its configuration:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:subscription-id \
    --region ap-south-1
```

A pending subscription does not have a normal active subscription ARN, so this command cannot be used as a substitute for identifying pending entries.

### Verify the topic exists

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

Check:

- The topic ARN and region.
- The AWS account that owns the topic.
- The topic policy.
- Whether the topic is encrypted.
- Whether the deployment created the intended topic.

## Common Causes of Pending Confirmation

| Cause | Symptoms | Investigation |
|---|---|---|
| Confirmation email not accepted | Email subscription remains pending | Check the endpoint mailbox and confirmation link. |
| HTTP endpoint unavailable | Confirmation request fails or times out | Inspect application and load balancer logs. |
| Incorrect HTTP response | Endpoint returns an error or does not acknowledge the request | Inspect HTTP status codes and request handling. |
| Confirmation request rejected | Endpoint receives the request but does not confirm | Inspect application validation and confirmation logic. |
| Cross-account authorization missing | Subscription creation or confirmation cannot complete | Inspect topic and endpoint account permissions. |
| Confirmation URL blocked | Confirmation link cannot be reached | Check outbound network and proxy restrictions. |
| Invalid or unsafe confirmation handling | Application refuses or mishandles the request | Review signature validation and URL handling. |
| Infrastructure automation gap | Subscription repeatedly remains pending after deployment | Inspect deployment workflow and confirmation ownership. |

## Troubleshoot HTTP and HTTPS Subscriptions

HTTP and HTTPS subscriptions require the endpoint to receive and process SNS confirmation requests.

This is particularly important for backend services deployed behind:

- Nginx.
- Application Load Balancers.
- API gateways.
- Kubernetes ingress controllers.
- FastAPI or Django application servers.
- Web application firewalls.

### Verify endpoint reachability

Check whether the endpoint is reachable from outside the application network.

```bash
curl -i https://api.example.com/sns/notifications
```

A `405 Method Not Allowed` response to this manual GET request does not necessarily indicate a problem. SNS sends HTTP POST requests, so the endpoint must be tested with the correct request method and payload.

Check the following:

- DNS resolution.
- TLS certificate validity.
- HTTPS listener configuration.
- Firewall and security group rules.
- WAF rules.
- Reverse proxy routing.
- Application availability.
- Request body size and parsing.
- HTTP POST handling.

SNS cannot complete the handshake if the confirmation request cannot reach the endpoint or is rejected before application processing.

### Inspect application logs

For a FastAPI service, inspect the logs around the time SNS created the subscription.

```bash
docker logs --since 30m orders-api
```

For Kubernetes:

```bash
kubectl logs deployment/orders-api \
    -n production \
    --since=30m
```

Look for:

- Incoming POST requests.
- HTTP `400`, `401`, `403`, `404`, and `5xx` responses.
- Request timeouts.
- JSON parsing failures.
- Signature validation failures.
- Unexpected redirects.
- Reverse proxy rejection.
- Application exceptions.

### Verify the confirmation request handler

An HTTP/S SNS endpoint should distinguish between message types:

- `SubscriptionConfirmation`
- `Notification`
- `UnsubscribeConfirmation`

A confirmation request must not be treated as an ordinary business notification.

Example FastAPI handler:

```python
from fastapi import FastAPI, HTTPException, Request

app = FastAPI()


@app.post("/sns/notifications")
async def sns_notifications(request: Request):
    try:
        payload = await request.json()
    except Exception as exc:
        raise HTTPException(
            status_code=400,
            detail="Invalid SNS request payload",
        ) from exc

    message_type = payload.get("Type")

    if message_type == "SubscriptionConfirmation":
        return await handle_subscription_confirmation(payload)

    if message_type == "Notification":
        return await handle_notification(payload)

    if message_type == "UnsubscribeConfirmation":
        return await handle_unsubscribe_confirmation(payload)

    raise HTTPException(
        status_code=400,
        detail="Unsupported SNS message type",
    )


async def handle_subscription_confirmation(payload: dict):
    # Signature verification and confirmation handling
    # must be implemented before trusting the request.
    raise HTTPException(
        status_code=501,
        detail="Confirmation handler is not configured",
    )


async def handle_notification(payload: dict):
    # Persist the event or enqueue it for asynchronous processing.
    return {"status": "accepted"}


async def handle_unsubscribe_confirmation(payload: dict):
    # Record the subscription state change.
    return {"status": "accepted"}
```

This example intentionally does not implement confirmation. Production code must authenticate the SNS request and use a controlled confirmation mechanism before accepting it.

### Validate SNS message signatures

SNS messages should be authenticated before their contents are trusted.

A secure validation implementation should:

1. Parse the SNS message using a strict schema.
2. Validate the message type.
3. Validate the signature using the SNS signing certificate.
4. Validate that the certificate URL belongs to an approved AWS SNS certificate domain and expected HTTPS path.
5. Validate the expected topic ARN against application configuration.
6. Reject malformed or unexpected requests.
7. Prevent arbitrary URL fetching based on untrusted payload fields.

The `SigningCertURL` field must not be fetched blindly. Allowing arbitrary certificate URLs can introduce server-side request forgery (SSRF) vulnerabilities.

Use the official SNS message-signature verification approach or a maintained AWS-supported implementation. Do not implement cryptographic verification by simply trusting the `Signature` field.

### Confirm the subscription safely

SNS provides a `SubscribeURL` in the confirmation payload. It can be used to complete the subscription handshake.

However, the application should not automatically request arbitrary URLs supplied by an unauthenticated HTTP request.

A safe confirmation workflow is:

```mermaid
flowchart TD
    A[SNS confirmation request] --> B[Parse request]
    B --> C[Validate message signature]
    C --> D{Signature valid?}
    D -->|No| E[Reject request]
    D -->|Yes| F[Validate TopicArn]
    F --> G{Expected topic?}
    G -->|No| E
    G -->|Yes| H[Validate confirmation URL]
    H --> I[Controlled confirmation request]
    I --> J[Record confirmation result]
    J --> K[Subscription becomes active]
```

The confirmation URL should be accepted only after validating the request and its expected topic. Restrict outbound requests to the expected SNS endpoint and region.

For environments where automated confirmation is not appropriate, expose the confirmation URL or token to an authorized operator through a controlled workflow.

## Confirm a Subscription Manually

Manual confirmation is useful when:

- The subscription was created outside infrastructure automation.
- An endpoint owner must explicitly approve the subscription.
- The confirmation message was received but not processed automatically.
- A controlled operational recovery is required.

### Email subscriptions

For email and email-JSON subscriptions:

1. Open the mailbox configured as the subscription endpoint.
2. Locate the SNS subscription confirmation email.
3. Verify that the message relates to the expected topic.
4. Follow the confirmation link.
5. Recheck the subscription state using the AWS CLI.

Email confirmation is an explicit action by the recipient. SNS cannot activate the subscription merely because the email was successfully sent.

### HTTP/S subscriptions

For HTTP/S subscriptions, an authorized operator can use the confirmation URL from a validated SNS confirmation request.

Do not copy an unverified URL from arbitrary logs, user input, or an untrusted HTTP request.

If using the AWS CLI, the confirmation operation requires the subscription token and topic ARN:

```bash
aws sns confirm-subscription \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --token "<VALIDATED_CONFIRMATION_TOKEN>" \
    --region ap-south-1
```

The token must come from a legitimate SNS confirmation request. Treat it as sensitive operational data and do not expose it in application logs, tickets, or shell history.

The command confirms the subscription when the token is valid and the caller has the required permissions.

### Verify confirmation

List the topic subscriptions again:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --region ap-south-1
```

The subscription should now have a real subscription ARN instead of `PendingConfirmation`.

Inspect its attributes:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-topic:subscription-id \
    --region ap-south-1
```

## Troubleshoot Cross-Account Subscriptions

Cross-account subscriptions require coordination between the topic owner and endpoint owner.

For example:

- Account A owns the SNS topic.
- Account B owns the receiving resource.
- An application in Account B requests a subscription to Account A's topic.

The topic policy must authorize the intended cross-account operation. The endpoint owner may also need to confirm the subscription, depending on the protocol and authorization workflow.

### Inspect the topic policy

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:111111111111:orders-topic \
    --query 'Attributes.Policy' \
    --output text \
    --region ap-south-1
```

Check whether the policy permits the intended principal to subscribe.

A policy should follow least-privilege principles and avoid broad wildcard access unless there is a justified requirement.

### Verify the endpoint account

For an SNS-to-SQS integration, inspect the receiving queue policy in the endpoint account.

```bash
aws sqs get-queue-attributes \
    --queue-url https://sqs.ap-south-1.amazonaws.com/222222222222/orders-queue \
    --attribute-names Policy \
    --region ap-south-1
```

The queue policy must authorize the SNS service principal to send messages from the expected topic.

Example resource policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExpectedSnsTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:111111111111:orders-topic"
        }
      }
    }
  ]
}
```

This policy controls SNS delivery to the queue. It does not replace the topic subscription confirmation process.

### Distinguish authorization from confirmation

A cross-account authorization failure and a pending confirmation are different conditions.

| Condition | Meaning | Action |
|---|---|---|
| Subscription creation denied | Caller cannot create the subscription | Inspect topic policy and caller IAM permissions. |
| Subscription pending | Confirmation handshake is incomplete | Complete the endpoint confirmation workflow. |
| Delivery denied | Subscription exists but endpoint rejects SNS delivery | Inspect endpoint resource policy and delivery logs. |
| Endpoint processing failure | SNS delivered the message, but application processing failed | Inspect endpoint application logs and retry behavior. |

Do not repeatedly recreate subscriptions to resolve an authorization or confirmation problem. Identify the failing stage first.

## Troubleshoot Subscription Confirmation in Terraform

Infrastructure-as-code deployments can create subscriptions without completing the confirmation handshake.

For example:

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-topic"
}

resource "aws_sns_topic_subscription" "orders_https" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "https"
  endpoint  = "https://api.example.com/sns/notifications"
}
```

For protocols that require endpoint confirmation, creating the Terraform resource does not guarantee that the subscription has become active.

### Inspect Terraform state

```bash
terraform state show aws_sns_topic_subscription.orders_https
```

Compare the Terraform state with the actual AWS subscription:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$(terraform output -raw orders_topic_arn)" \
    --region ap-south-1
```

Do not assume that a successful Terraform apply proves the endpoint completed confirmation.

### Avoid confirmation race conditions

A common deployment sequence is:

1. Terraform creates the SNS topic.
2. Terraform creates the subscription.
3. SNS sends the confirmation request.
4. The application is not yet deployed or reachable.
5. Confirmation fails or remains incomplete.

Use deployment ordering that ensures the endpoint is ready before creating the subscription.

For example:

```text
Deploy infrastructure prerequisites
        |
        v
Deploy application endpoint
        |
        v
Verify endpoint health
        |
        v
Create SNS subscription
        |
        v
Complete confirmation
        |
        v
Verify active subscription
        |
        v
Enable publishers
```

For email subscriptions, include an explicit operator approval step in the deployment procedure.

For HTTP/S subscriptions, implement a secure confirmation handler and verify the resulting subscription state as part of deployment validation.

### Do not use Terraform state as the only source of truth

Terraform tracks the desired infrastructure configuration and the provider's resource state. It does not prove that an external endpoint has completed its confirmation workflow or that notifications are being processed successfully.

Validate the live SNS subscription and test the complete delivery path.

## Monitoring and Observability

Pending subscriptions can cause silent notification loss from the application's perspective.

SNS can accept published messages even when a subscriber is not active. Therefore, publisher-side success metrics alone are insufficient.

### Useful diagnostics

| Signal | What it helps identify |
|---|---|
| `list-subscriptions-by-topic` | Pending and active subscriptions. |
| `NumberOfMessagesPublished` | Whether publishers are publishing messages. |
| `NumberOfNotificationsDelivered` | Whether SNS successfully delivered notifications. |
| `NumberOfNotificationsFailed` | Delivery failures for supported subscription configurations. |
| Delivery status logs | Protocol-specific delivery attempts and failures. |
| Application access logs | Whether the endpoint received confirmation requests. |
| Application error logs | Why confirmation processing failed. |
| Deployment logs | Whether the endpoint was available when the subscription was created. |

CloudWatch metric availability and dimensions depend on the subscription protocol and configuration. Do not assume every metric is emitted for every endpoint type.

### Monitor pending subscriptions

For critical topics, periodically inspect subscription state and alert when an expected subscription remains pending beyond its confirmation window.

A basic inspection script:

```python
import boto3


def find_pending_subscriptions(topic_arn: str, region: str) -> list[dict]:
    sns = boto3.client("sns", region_name=region)

    pending = []
    paginator = sns.get_paginator("list_subscriptions_by_topic")

    for page in paginator.paginate(TopicArn=topic_arn):
        for subscription in page.get("Subscriptions", []):
            if subscription.get("SubscriptionArn") == "PendingConfirmation":
                pending.append({
                    "protocol": subscription.get("Protocol"),
                    "endpoint": subscription.get("Endpoint"),
                    "topic_arn": subscription.get("TopicArn"),
                    "owner": subscription.get("Owner"),
                })

    return pending


if __name__ == "__main__":
    topic = "arn:aws:sns:ap-south-1:123456789012:orders-topic"

    pending = find_pending_subscriptions(
        topic_arn=topic,
        region="ap-south-1",
    )

    if pending:
        for subscription in pending:
            print(
                "Pending SNS subscription:",
                subscription["protocol"],
                subscription["endpoint"],
            )
    else:
        print("No pending subscriptions found.")
```

For production monitoring:

- Run the check from a scheduled operational job.
- Use IAM roles rather than static AWS credentials.
- Compare results against an expected subscription inventory.
- Avoid logging confirmation tokens or confirmation URLs.
- Send alerts through an independent monitoring channel.
- Include topic ARN, protocol, endpoint identifier, and subscription age where available.

A periodic check is useful, but deployment-time validation should also verify that required subscriptions are active before enabling critical publishers.

## Security Considerations

Subscription confirmation is a security boundary because it establishes which endpoint is authorized to receive topic notifications.

### Protect confirmation tokens

Treat confirmation tokens and confirmation URLs as sensitive values.

Avoid:

- Logging full confirmation URLs.
- Storing tokens in plaintext application logs.
- Sharing confirmation links in public tickets or chat channels.
- Including tokens in monitoring labels.
- Persisting tokens longer than operationally necessary.

### Prevent SSRF

Do not automatically fetch an arbitrary `SubscribeURL` supplied in an incoming request.

An attacker could send a fabricated confirmation payload containing an internal network URL. If the application fetches it, the endpoint may become an SSRF primitive.

Use strict URL validation, HTTPS-only requests, approved SNS domains, expected topic validation, and network-level egress restrictions.

### Apply least-privilege IAM permissions

The principal confirming a subscription should have only the permissions required for the operation.

For example, an operator role may require:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConfirmExpectedSnsSubscription",
      "Effect": "Allow",
      "Action": [
        "sns:ConfirmSubscription"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
    }
  ]
}
```

Validate the required permissions against the actual AWS workflow and account configuration.

Do not grant broad `sns:*` permissions merely to make confirmation work.

### Audit subscription changes

Use AWS CloudTrail to investigate subscription creation and confirmation-related API activity.

Review:

- The principal that initiated the subscription.
- The topic ARN.
- The AWS account and region.
- The time of the operation.
- Whether an unexpected principal modified the subscription configuration.

Keep subscription management restricted to authorized deployment roles and operators.

## Production Troubleshooting Runbook

Use this sequence when an expected subscriber is not receiving notifications and its subscription may be pending.

| Step | Action | Expected result |
|---|---|---|
| Identify | List subscriptions for the topic | Find the intended endpoint. |
| Inspect | Check `SubscriptionArn` | Determine whether it is pending. |
| Verify endpoint | Check DNS, TLS, routing, and application health | Endpoint is reachable. |
| Inspect logs | Review endpoint logs around subscription creation | Confirmation request is visible. |
| Validate request | Check message type, signature, and topic ARN | Request is authentic and expected. |
| Confirm | Use the approved confirmation workflow | SNS activates the subscription. |
| Verify | List subscriptions again | A real subscription ARN is returned. |
| Test | Publish a controlled test notification | Endpoint receives and processes the message. |
| Monitor | Check delivery metrics and application logs | No continuing delivery failures. |

### Test notification delivery

After confirmation, publish a controlled test message:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-topic \
    --subject "SNS Subscription Verification" \
    --message '{"event_id":"test-001","event_type":"subscription.test"}' \
    --region ap-south-1
```

A successful publish response confirms that SNS accepted the message. It does not prove that the subscriber received or processed it.

Verify the endpoint logs or destination queue to confirm delivery.

### Recovery precautions

Before deleting and recreating a subscription:

- Check whether the existing subscription is still pending.
- Determine whether the original confirmation request was delivered.
- Verify that the endpoint is healthy.
- Check for duplicate subscriptions.
- Confirm that the correct topic and endpoint are being used.
- Coordinate with the endpoint owner if confirmation requires manual approval.

Repeatedly recreating subscriptions can produce duplicate endpoints and complicate operational recovery.

## Common Mistakes and Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Assuming `Subscribe` means active | Subscription creation and confirmation are separate stages. | Inspect the subscription ARN and verify activation. |
| Assuming Terraform apply proves confirmation | Infrastructure provisioning does not prove endpoint ownership confirmation. | Add an explicit confirmation validation step. |
| Treating publisher success as delivery success | SNS can accept a message without delivering it to the intended subscriber. | Verify subscriber delivery independently. |
| Automatically fetching every `SubscribeURL` | Untrusted URLs can introduce SSRF vulnerabilities. | Authenticate requests and strictly validate URLs. |
| Ignoring email confirmation | Email subscriptions require recipient action. | Include an explicit mailbox confirmation procedure. |
| Recreating subscriptions repeatedly | Can create duplicate subscriptions and obscure the original failure. | Diagnose the existing subscription first. |
| Logging confirmation tokens | Exposes sensitive confirmation material. | Redact tokens and confirmation URLs. |
| Returning errors for valid confirmation requests | Prevents SNS from completing the handshake. | Implement the correct request lifecycle and acknowledgment behavior. |
| Ignoring cross-account permissions | Authorization failures can be mistaken for endpoint failures. | Inspect topic and endpoint resource policies separately. |
| Treating confirmation as message processing | Confirmation activates the subscription but does not validate business processing. | Test the complete notification path. |

## Key Takeaways

- SNS subscriptions that require confirmation remain inactive until the endpoint owner or an authorized workflow completes the confirmation handshake.
- `PendingConfirmation` in `list-subscriptions-by-topic` is the primary CLI indicator of an unconfirmed subscription.
- HTTP/S endpoints must authenticate SNS requests, validate the expected topic, and handle confirmation requests separately from business notifications.
- Terraform resource creation and successful SNS publishing do not prove that a subscription is active or that notifications are processed.
- Protect confirmation tokens and URLs, prevent SSRF, and monitor subscription state as part of production deployment validation.