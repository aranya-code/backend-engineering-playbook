# 07- HTTP and HTTPS Endpoint Delivery Failures

## Overview

Amazon Simple Notification Service (SNS) supports HTTP and HTTPS endpoints as subscription destinations. SNS delivers notifications by sending HTTP POST requests to the subscribed endpoint whenever a message is published to the topic.

HTTP/S delivery failures occur when SNS cannot successfully establish a connection, complete the HTTP request, or receive an acceptable response from the endpoint within the delivery constraints.

These failures are particularly important in event-driven backend architectures where SNS connects services such as:

- Django and FastAPI applications.
- Microservices running on Amazon ECS or EKS.
- Public REST APIs behind Application Load Balancers or Nginx.
- Webhook receivers.
- External partner integrations.
- Serverless applications exposed through API Gateway.

A successful `Publish` operation does not guarantee successful HTTP/S delivery. SNS accepts the message independently of whether the subscribed endpoint eventually processes it.

Troubleshooting requires examining the complete delivery path: DNS resolution, network connectivity, TLS negotiation, HTTP response behavior, SNS subscription configuration, and application-level processing.

## HTTP/S Delivery Architecture

An SNS HTTP/S subscription follows this general flow:

1. An application publishes a message to an SNS topic.
2. SNS evaluates the subscription filter policy, if configured.
3. SNS attempts to establish an HTTP connection with the subscribed endpoint.
4. SNS sends an HTTP POST request containing the notification.
5. The endpoint validates and processes the notification.
6. The endpoint returns an HTTP response.
7. SNS evaluates the response and determines whether delivery succeeded.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as Amazon SNS
    participant D as DNS
    participant E as HTTP/S Endpoint
    participant A as Backend Application

    P->>S: Publish message
    S->>D: Resolve endpoint hostname
    D-->>S: IP address
    S->>E: Establish TCP connection
    S->>E: TLS handshake (HTTPS)
    S->>E: HTTP POST notification
    E->>A: Process notification
    A-->>E: Processing result
    E-->>S: HTTP response
    S-->>P: Publish accepted
```

The publisher receives confirmation that SNS accepted the message. It does not receive the final delivery result from the HTTP/S subscriber.

## Understanding SNS HTTP/S Delivery Semantics

SNS HTTP/S delivery is asynchronous and retry-based.

A delivery attempt can fail for several reasons:

- The endpoint hostname cannot be resolved.
- The endpoint is unreachable.
- A firewall or security control blocks the connection.
- TLS negotiation fails.
- The endpoint returns an unsuccessful HTTP status.
- The endpoint takes too long to respond.
- The endpoint is temporarily overloaded.
- The endpoint returns a response that SNS does not recognize as successful.

SNS retries eligible failed deliveries according to its delivery policy.

### HTTP response handling

For HTTP/S endpoints, the endpoint should return an HTTP success response after accepting responsibility for the notification.

| Response or condition | Expected interpretation |
|---|---|
| HTTP 200 | Successful delivery |
| HTTP 201 | Successful HTTP response |
| HTTP 202 | Successful HTTP response |
| HTTP 204 | Successful HTTP response |
| HTTP 400 | Endpoint rejected the request |
| HTTP 401 | Authentication failure |
| HTTP 403 | Authorization or access restriction |
| HTTP 404 | Incorrect endpoint path or missing route |
| HTTP 408 | Request timeout |
| HTTP 429 | Rate limiting or throttling |
| HTTP 500 | Internal server error |
| HTTP 502 | Gateway or upstream failure |
| HTTP 503 | Service unavailable |
| HTTP 504 | Gateway timeout |
| Connection timeout | Delivery attempt failed |
| TLS handshake failure | Secure connection could not be established |

Treat non-success responses as delivery failures. Exact retry behavior depends on the configured SNS delivery policy and the endpoint's response.

An endpoint should not return HTTP 200 before it has durably accepted the notification. Otherwise, SNS considers the delivery successful even if the application later loses the event.

## Diagnose the Delivery Failure

Troubleshooting should begin with the subscription configuration and delivery logs rather than immediately changing network or IAM policies.

### Identify the subscription

Retrieve subscriptions associated with the topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Inspect:

- Subscription ARN.
- Protocol.
- Endpoint.
- Subscription confirmation status.
- Delivery configuration.
- Filter policy.
- Redrive policy.

For a specific subscription:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Important attributes include:

| Attribute | Purpose |
|---|---|
| `Protocol` | Subscription protocol, such as `https` |
| `Endpoint` | Destination URL |
| `PendingConfirmation` | Whether subscription confirmation is incomplete |
| `DeliveryPolicy` | Retry configuration |
| `RedrivePolicy` | Delivery dead-letter queue configuration |
| `FilterPolicy` | Subscription-level message filtering |
| `FilterPolicyScope` | Whether filtering uses message attributes or message body |
| `RawMessageDelivery` | Whether SNS removes its notification envelope |

An unconfirmed HTTP/S subscription cannot receive normal notifications. Verify that `PendingConfirmation` is not `true`.

### Inspect SNS delivery status logging

SNS can publish delivery status information to CloudWatch Logs for supported subscription protocols.

For HTTP/S subscriptions, configure successful and failed delivery logging using the topic's delivery status attributes.

Inspect the topic attributes:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Relevant attributes include:

- `HTTPSuccessFeedbackRoleArn`
- `HTTPFailureFeedbackRoleArn`
- `HTTPSuccessFeedbackSampleRate`

The feedback roles allow SNS to publish delivery status information to CloudWatch Logs.

Configure the success and failure feedback roles through topic attributes:

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --attribute-name HTTPSuccessFeedbackRoleArn \
    --attribute-value arn:aws:iam::123456789012:role/SNSSuccessFeedbackRole
```

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --attribute-name HTTPFailureFeedbackRoleArn \
    --attribute-value arn:aws:iam::123456789012:role/SNSFailureFeedbackRole
```

Configure a success sampling rate when successful delivery telemetry is required:

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --attribute-name HTTPSuccessFeedbackSampleRate \
    --attribute-value 100
```

The sampling rate is expressed as a percentage.

The feedback roles must trust SNS and have the required CloudWatch Logs permissions.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

A corresponding permissions policy should allow the role to create log streams and publish log events to the required CloudWatch Logs resources.

Delivery status logs can help identify:

- HTTP response codes.
- Delivery latency.
- Endpoint connection failures.
- Retry attempts.
- Failure reasons.

Do not assume that enabling delivery logging automatically creates application-level processing visibility. SNS delivery telemetry and endpoint application logs serve different purposes.

## DNS Resolution Failures

SNS must resolve the endpoint hostname before it can establish a connection.

Consider this subscription endpoint:

```text
https://api.example.com/webhooks/sns
```

The hostname `api.example.com` must resolve to an address reachable by SNS.

### Common DNS problems

| Problem | Impact | Recommended action |
|---|---|---|
| Missing DNS record | Hostname cannot be resolved | Create or correct the DNS record |
| Incorrect CNAME | Requests resolve to the wrong destination | Verify the DNS chain |
| Stale DNS configuration | SNS reaches an outdated destination | Review DNS changes and TTL |
| Private DNS record | Public SNS delivery cannot reach the private endpoint | Expose a supported reachable endpoint |
| Incorrect hosted zone | Domain resolves incorrectly | Verify authoritative DNS configuration |

### Verify DNS resolution

From a machine with access to the relevant DNS environment:

```bash
nslookup api.example.com
```

Or:

```bash
dig api.example.com
```

Inspect the resolved address:

```bash
dig +short api.example.com
```

Verify the complete DNS chain:

```bash
dig api.example.com CNAME
```

A local DNS lookup confirms only what that resolver sees. It does not prove that SNS can resolve or reach the endpoint.

### Private endpoints and VPC networking

A common architecture mistake is subscribing SNS to an endpoint that is only accessible inside a VPC.

For example:

```text
https://internal-api.example.local/webhooks/sns
```

A private DNS name or private IP address is not automatically reachable by the public SNS delivery infrastructure.

A typical HTTP/S SNS endpoint must be reachable through a supported network path.

Possible solutions include:

- Exposing a public HTTPS endpoint through an Application Load Balancer.
- Using API Gateway with an appropriate public endpoint configuration.
- Deploying a publicly reachable reverse proxy that forwards requests to private services.
- Replacing direct HTTP/S delivery with an SNS-to-SQS integration when the consumer should remain private.

Do not expose an internal application directly to the internet merely to make SNS delivery work. Use a controlled ingress layer with authentication, rate limiting, and network restrictions.

## TCP Connection and Network Failures

After DNS resolution, SNS must establish a TCP connection to the endpoint.

For HTTPS, this normally uses TCP port 443.

For HTTP, it normally uses TCP port 80.

### Common causes

- Security groups reject inbound traffic.
- Network ACLs block required traffic.
- Firewall rules reject the connection.
- A load balancer has no healthy targets.
- The endpoint listens on a different port.
- The application is bound to localhost rather than an externally reachable interface.
- Reverse proxy configuration is incorrect.
- The endpoint is overloaded and stops accepting connections.

### Validate endpoint reachability

Use `curl` to inspect the endpoint:

```bash
curl -v \
    --connect-timeout 5 \
    --max-time 15 \
    https://api.example.com/webhooks/sns
```

This command sends a GET request by default. It is useful for checking DNS, TCP connectivity, TLS negotiation, and basic HTTP behavior, but it does not reproduce an SNS notification POST.

Test a POST request separately:

```bash
curl -v \
    --request POST \
    --header "Content-Type: application/json" \
    --data '{"test": true}' \
    https://api.example.com/webhooks/sns
```

A successful request from your workstation does not prove that SNS can reach the endpoint. Your workstation may have different DNS resolution, routing, firewall permissions, or source IP restrictions.

### Load balancer health

If the endpoint is behind an Application Load Balancer, inspect target health:

```bash
aws elbv2 describe-target-health \
    --target-group-arn arn:aws:elasticloadbalancing:ap-south-1:123456789012:targetgroup/sns-api/abcdef123456 \
    --region ap-south-1
```

Investigate:

- Unhealthy targets.
- Health check path mismatches.
- Incorrect target ports.
- Security group restrictions.
- Container startup failures.
- Application process crashes.

The load balancer may accept connections while all backend targets are unhealthy. This can result in HTTP 5xx responses even though the public endpoint is reachable.

## TLS and Certificate Failures

HTTPS delivery requires a valid TLS connection.

SNS must be able to establish a secure connection with the endpoint before sending the notification.

### Common TLS problems

| Problem | Impact | Resolution |
|---|---|---|
| Expired certificate | TLS validation fails | Renew the certificate |
| Self-signed certificate | Certificate trust validation fails | Use a certificate trusted by clients |
| Hostname mismatch | Certificate does not match endpoint hostname | Correct the certificate SAN entries |
| Incomplete certificate chain | Client cannot build a trusted chain | Configure intermediate certificates |
| Unsupported TLS configuration | Handshake cannot complete | Use compatible TLS settings |
| Incorrect SNI configuration | Wrong certificate may be presented | Configure the virtual host correctly |
| Broken certificate rotation | Endpoint serves an invalid certificate | Validate deployment and renewal procedures |

### Inspect the certificate

Use OpenSSL:

```bash
openssl s_client \
    -connect api.example.com:443 \
    -servername api.example.com \
    -showcerts
```

Inspect certificate details:

```bash
echo | openssl s_client \
    -connect api.example.com:443 \
    -servername api.example.com 2>/dev/null \
    | openssl x509 -noout -subject -issuer -dates
```

Verify:

- Certificate expiration.
- Subject Alternative Names.
- Certificate chain.
- Issuer.
- Server Name Indication configuration.

Check the certificate with hostname verification:

```bash
curl -v \
    --fail \
    https://api.example.com/webhooks/sns
```

Avoid disabling certificate validation as a production workaround.

For example, `curl -k` may help isolate certificate validation issues during controlled diagnostics, but it should not be used to establish that the endpoint is correctly configured.

### Certificate rotation

Automated certificate renewal does not guarantee that every proxy or load balancer immediately serves the renewed certificate.

After rotation:

1. Inspect the certificate served by the public endpoint.
2. Verify the certificate chain.
3. Test hostname validation.
4. Confirm the load balancer or reverse proxy has loaded the new certificate.
5. Monitor SNS delivery failures.

Use automated certificate-expiration monitoring to detect problems before they interrupt notification delivery.

## HTTP Endpoint Configuration Problems

An endpoint may be reachable but still reject SNS requests.

### Incorrect route

SNS sends notifications to the exact configured subscription endpoint.

For example:

```text
https://api.example.com/webhooks/sns
```

The following routes are not interchangeable:

```text
/webhook/sns
/webhooks/sns
/api/webhooks/sns
```

Verify the subscription endpoint and the application routing configuration.

### HTTP method mismatch

SNS delivers notifications using HTTP POST.

An endpoint that accepts only GET requests will reject delivery.

Example FastAPI route:

```python
from fastapi import FastAPI, Request, Response, status

app = FastAPI()


@app.post("/webhooks/sns")
async def receive_sns_notification(request: Request) -> Response:
    payload = await request.json()

    # Validate and durably accept the notification here.
    print(payload.get("Type"))

    return Response(status_code=status.HTTP_200_OK)
```

The example demonstrates the HTTP method and route. A production implementation must also validate SNS authenticity and durably accept the event before returning success.

### Reverse proxy configuration

A reverse proxy such as Nginx may introduce delivery failures even when the backend application is healthy.

Example configuration:

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/privkey.pem;

    location = /webhooks/sns {
        proxy_pass http://fastapi_backend;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_connect_timeout 5s;
        proxy_read_timeout 15s;
    }
}
```

Review:

- Exact route matching.
- Upstream service availability.
- Proxy connection timeouts.
- Request body limits.
- HTTP method restrictions.
- WAF rules.
- Request filtering.
- TLS configuration.

Avoid setting very long proxy timeouts as a substitute for fixing slow application processing.

## SNS Notification Format and Raw Message Delivery

By default, SNS wraps published messages in a JSON notification envelope.

An HTTP/S endpoint receives a payload similar to:

```json
{
  "Type": "Notification",
  "MessageId": "11111111-2222-3333-4444-555555555555",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
  "Subject": "Order created",
  "Message": "{\"event_id\":\"evt-1001\",\"order_id\":\"ord-9001\"}",
  "Timestamp": "2026-11-23T10:30:00.000Z",
  "SignatureVersion": "1",
  "Signature": "example-signature",
  "SigningCertURL": "https://sns.ap-south-1.amazonaws.com/SimpleNotificationService-example.pem",
  "UnsubscribeURL": "https://sns.ap-south-1.amazonaws.com/?Action=Unsubscribe&SubscriptionArn=example"
}
```

The `Message` property contains the original published message. If the publisher sends JSON as a string, the consumer may need to parse the nested JSON separately.

### Raw message delivery

SNS supports raw message delivery for supported subscription protocols.

When enabled, SNS removes its normal notification envelope and delivers the published message directly.

Inspect the subscription attribute:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

Enable raw message delivery:

```bash
aws sns set-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --attribute-name RawMessageDelivery \
    --attribute-value true
```

Raw delivery changes the payload contract. An application expecting `Type`, `Message`, and `TopicArn` will fail if it receives the original message instead.

Choose one delivery format deliberately and version the consumer contract.

## SNS Message Validation and Security

An HTTP/S endpoint exposed to the internet must not trust incoming requests merely because they resemble SNS notifications.

A malicious client can send a forged HTTP POST containing:

```json
{
  "Type": "Notification",
  "Message": "malicious payload",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
}
```

Checking only the `TopicArn` or `Type` field is not sufficient to authenticate the sender.

### Validate SNS signatures

SNS notification messages contain signature-related fields, including:

- `SignatureVersion`
- `Signature`
- `SigningCertURL`
- `Message`
- `MessageId`
- `Timestamp`
- `TopicArn`

The endpoint should validate the SNS message signature using the official SNS message structure and trusted certificate.

For production implementations:

- Use an AWS-supported SNS message validation library or a carefully maintained implementation.
- Validate the signature before trusting notification contents.
- Restrict accepted message types.
- Verify the expected topic ARN after signature validation.
- Validate timestamps and apply replay protections appropriate to the application.
- Avoid logging sensitive notification contents.

### Protect against SSRF

Do not blindly fetch the `SigningCertURL` supplied in an incoming request.

An attacker could submit a forged URL targeting an internal service or cloud metadata endpoint.

A secure validation implementation should:

1. Parse the certificate URL.
2. Require HTTPS.
3. Validate the hostname against the documented SNS certificate hostnames for the relevant AWS partition and region.
4. Reject unexpected ports and URL structures.
5. Prevent redirects to untrusted destinations.
6. Cache validated certificates safely.
7. Verify the signature using the certificate.

Do not accept arbitrary certificate URLs simply because they appear in a notification envelope.

### Restrict accepted topics

A valid SNS signature proves that SNS signed the message. It does not automatically mean that the application should process every topic.

Maintain an allowlist of expected topic ARNs:

```python
ALLOWED_TOPIC_ARNS = {
    "arn:aws:sns:ap-south-1:123456789012:orders-events",
}
```

After signature validation, verify that the notification's `TopicArn` belongs to the allowlist.

For multi-tenant applications, map each trusted topic to an explicit tenant or event-processing policy. Do not derive authorization solely from fields inside the message body.

## Durable Acknowledgment and Application Processing

One of the most important design decisions is when the endpoint returns HTTP success.

SNS interprets a successful HTTP response as successful delivery. It does not know whether the backend completed the business operation.

Consider this unsafe implementation:

```python
@app.post("/webhooks/sns")
async def receive_notification(request: Request):
    payload = await request.json()

    return {"status": "accepted"}
```

If the application acknowledges the request and then crashes before storing the event, SNS will not retry the notification.

A production endpoint should acknowledge only after the notification has been durably accepted.

### Recommended architecture

```mermaid
flowchart TD
    A[Amazon SNS] --> B[HTTPS Endpoint]
    B --> C[Validate SNS Signature]
    C --> D{Valid Notification?}
    D -- No --> E[Reject Request]
    D -- Yes --> F[Validate Topic and Payload]
    F --> G[Persist Event to Durable Storage]
    G --> H{Persistence Successful?}
    H -- No --> I[Return Retryable Error]
    H -- Yes --> J[Return HTTP 200]
    J --> K[Background Worker]
    K --> L[Execute Business Logic]
    L --> M[Update Processing Status]
```

Possible durable acceptance mechanisms include:

- PostgreSQL transaction.
- Amazon SQS queue.
- DynamoDB conditional write.
- Another durable event-ingestion system.

The HTTP endpoint should remain lightweight. Expensive business processing should happen asynchronously.

### FastAPI with PostgreSQL-backed event acceptance

The following example demonstrates a simplified durable-ingestion pattern. It assumes that the SNS signature has already been validated by a trusted validation layer and that the database session is configured correctly.

```python
from datetime import datetime, timezone
from typing import Any

from fastapi import FastAPI, HTTPException, Request, status
from pydantic import BaseModel, ValidationError
from sqlalchemy import DateTime, String, Text, UniqueConstraint
from sqlalchemy.dialects.postgresql import insert
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

app = FastAPI()


class Base(DeclarativeBase):
    pass


class SNSNotification(Base):
    __tablename__ = "sns_notifications"

    __table_args__ = (
        UniqueConstraint("message_id", name="uq_sns_message_id"),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    message_id: Mapped[str] = mapped_column(String(128), nullable=False)
    topic_arn: Mapped[str] = mapped_column(String(512), nullable=False)
    message: Mapped[str] = mapped_column(Text, nullable=False)
    received_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        nullable=False,
    )


class SNSNotificationPayload(BaseModel):
    Type: str
    MessageId: str
    TopicArn: str
    Message: str


async def get_db_session() -> AsyncSession:
    """Return an application-configured async SQLAlchemy session."""
    raise NotImplementedError


async def validate_sns_request(payload: dict[str, Any]) -> bool:
    """
    Validate the SNS signature using a trusted validation implementation.

    This placeholder must be replaced with actual signature validation.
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
            detail="Expected a JSON object",
        )

    if not await validate_sns_request(payload):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid SNS signature",
        )

    try:
        notification = SNSNotificationPayload.model_validate(payload)
    except ValidationError as exc:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid SNS notification structure",
        ) from exc

    allowed_topics = {
        "arn:aws:sns:ap-south-1:123456789012:orders-events",
    }

    if notification.TopicArn not in allowed_topics:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Unexpected SNS topic",
        )

    session = await get_db_session()

    try:
        statement = (
            insert(SNSNotification)
            .values(
                message_id=notification.MessageId,
                topic_arn=notification.TopicArn,
                message=notification.Message,
                received_at=datetime.now(timezone.utc),
            )
            .on_conflict_do_nothing(
                index_elements=["message_id"],
            )
        )

        await session.execute(statement)
        await session.commit()

    except Exception as exc:
        await session.rollback()

        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail="Unable to persist notification",
        ) from exc

    return {"status": "accepted"}
```

Important production considerations:

- The signature-validation function is intentionally an integration boundary, not a working validator.
- Use a managed database session dependency with correct lifecycle handling.
- Ensure the unique constraint matches the actual deduplication scope. For multi-topic systems, a composite uniqueness constraint on topic ARN and message ID may be more appropriate.
- Do not expose internal database exceptions to external callers.
- Apply request size limits and schema validation.
- Persist enough metadata to support investigation and replay.
- Use a background worker to process accepted notifications.
- Keep the transaction short.

The database commit is the acknowledgment boundary. If persistence fails, return a retryable server error rather than acknowledging an event that was not stored.

## Retry Policies and Delivery Dead-Letter Queues

SNS retries failed HTTP/S deliveries according to the subscription delivery policy.

The retry policy determines how SNS handles temporary endpoint failures.

Important considerations include:

- Retry frequency.
- Backoff behavior.
- Maximum retry attempts or delivery duration.
- Endpoint response classification.
- Dead-letter queue configuration.

A temporary 503 response may be recoverable, while a persistent 404 caused by an incorrect endpoint path is unlikely to recover without configuration changes.

### Configure a delivery policy

Inspect the current delivery policy:

```bash
aws sns get-subscription-attributes \
    --subscription-arn arn:aws:sns:ap-south-1:123456789012:orders-events:subscription-id \
    --region ap-south-1
```

A delivery policy can be configured through the subscription's `DeliveryPolicy` attribute.

Example policy structure:

```json
{
  "healthyRetryPolicy": {
    "minDelayTarget": 20,
    "maxDelayTarget": 20,
    "numRetries": 3,
    "numMaxDelayRetries": 0,
    "numNoDelayRetries": 0,
    "numMinDelayRetries": 0,
    "backoffFunction": "linear"
  }
}
```

This is an illustrative retry policy, not a universal production recommendation. SNS delivery-policy constraints and supported retry behavior depend on the protocol and service configuration. Validate the policy against the current SNS API requirements before deployment.

Avoid increasing retry duration without understanding the endpoint's recovery characteristics. Excessive retries can increase delivery latency and contribute to traffic spikes during recovery.

### Configure a delivery dead-letter queue

A subscription delivery dead-letter queue captures messages that SNS could not successfully deliver after exhausting the applicable retry policy.

This is different from an application-level processing dead-letter queue.

```mermaid
flowchart TD
    A[Publisher] --> B[SNS Topic]
    B --> C[HTTP/S Subscription]
    C --> D{Delivery Successful?}
    D -- Yes --> E[Endpoint Accepts Event]
    D -- No --> F[Retry According to Delivery Policy]
    F --> G{Retries Exhausted?}
    G -- No --> C
    G -- Yes --> H[SNS Delivery DLQ]
```

A delivery DLQ is useful when:

- An endpoint experiences prolonged downtime.
- A DNS or TLS problem prevents delivery.
- An endpoint remains unavailable after retries.
- An operator needs to inspect and recover undelivered messages.

The DLQ is an SQS queue configured through the subscription redrive policy.

Example Terraform:

```hcl
resource "aws_sqs_queue" "sns_http_delivery_dlq" {
  name                      = "orders-sns-http-delivery-dlq"
  message_retention_seconds = 1209600

  sqs_managed_sse_enabled = true
}

resource "aws_sns_topic_subscription" "orders_http" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "https"
  endpoint  = "https://api.example.com/webhooks/sns"

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.sns_http_delivery_dlq.arn
  })
}

resource "aws_sqs_queue_policy" "sns_http_delivery_dlq" {
  queue_url = aws_sqs_queue.sns_http_delivery_dlq.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowSNSDeliveryFailureMessages"
        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action   = "sqs:SendMessage"
        Resource = aws_sqs_queue.sns_http_delivery_dlq.arn

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = aws_sns_topic.orders.arn
          }
        }
      }
    ]
  })
}
```

The queue policy restricts delivery to the intended SNS topic.

Operationally:

- Alarm on DLQ message count.
- Inspect failed messages and their metadata.
- Fix the endpoint before replaying messages.
- Replay through a controlled process.
- Preserve event identifiers and idempotency.
- Monitor DLQ retention and message age.

A subscription delivery DLQ does not capture messages that were successfully delivered to the endpoint but later failed during business processing.

For that case, implement a separate application-level retry and dead-letter mechanism.

## Application-Level Idempotency

SNS delivery can be retried, and consumers must tolerate duplicate notifications.

Even if SNS successfully delivers a notification, the endpoint or network may fail before SNS receives the acknowledgment. SNS can retry the notification.

This creates a common scenario:

1. SNS sends a notification.
2. The application persists and processes it.
3. The application returns HTTP 200.
4. The response is lost or the connection closes.
5. SNS retries the notification.
6. The application receives the same notification again.

Use the SNS `MessageId` as a delivery identifier when appropriate.

For business-level idempotency, also consider an event ID generated by the publisher.

Example database constraint:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    topic_arn TEXT NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A worker can use a transaction to ensure that duplicate events do not repeat business operations.

```python
async def process_event(session, event_id: str, payload: dict) -> None:
    async with session.begin():
        inserted = await insert_event_if_new(
            session=session,
            event_id=event_id,
        )

        if not inserted:
            return

        await apply_business_operation(session, payload)
```

The event insertion and business database changes should occur in the same transaction whenever possible.

For external side effects, such as payment requests or third-party API calls, database transactions alone are insufficient. Use downstream idempotency keys, an outbox pattern, or a durable workflow.

## HTTP Endpoint Performance and Capacity

SNS can deliver notifications concurrently. An endpoint must be designed to handle bursts rather than assuming a fixed request rate.

### Common capacity bottlenecks

- Too few application workers.
- Synchronous database operations.
- Slow third-party API calls.
- Excessive connection establishment.
- Database connection pool exhaustion.
- Large request bodies.
- Expensive signature verification.
- CPU-heavy event processing.
- Reverse proxy connection limits.

### Separate ingestion from processing

A robust endpoint should perform only the work required to validate and durably accept the event.

Avoid performing long-running business operations in the HTTP request lifecycle.

Recommended design:

```text
SNS
 |
 v
HTTPS Ingress
 |
 v
Signature Validation
 |
 v
Durable Event Store / Queue
 |
 v
HTTP 200
 |
 v
Background Workers
 |
 +--> Business Logic
 +--> Database Updates
 +--> External API Calls
```

For higher throughput, consider using SQS as the durable ingestion boundary.

An alternative architecture is to publish to an SNS topic with an SQS subscription and let private workers consume messages from SQS. This avoids requiring a publicly reachable HTTP endpoint and provides independent consumer scaling.

### Rate limiting

Rate limiting protects the application from unexpected traffic, but aggressive limits can cause SNS delivery failures.

For example, an API gateway or WAF that returns HTTP 429 for valid SNS requests can trigger retries.

Recommendations:

- Set limits based on expected SNS delivery volume.
- Monitor throttling responses.
- Ensure burst capacity is sufficient.
- Avoid global limits that affect unrelated API traffic.
- Use a dedicated webhook route or ingress policy.
- Scale consumers independently from the HTTP ingestion layer.

Do not assume that increasing SNS retries will solve a capacity problem. It may amplify the load during recovery.

## Django HTTP/S Endpoint Example

A Django endpoint can receive SNS notifications through a CSRF-exempt webhook route.

SNS does not submit a browser CSRF token, so the endpoint needs an appropriate CSRF strategy. Exempting the route does not remove the need for SNS signature validation.

```python
import json

from django.http import HttpRequest, JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_POST


@csrf_exempt
@require_POST
def sns_webhook(request: HttpRequest) -> JsonResponse:
    try:
        payload = json.loads(request.body)
    except (json.JSONDecodeError, UnicodeDecodeError):
        return JsonResponse(
            {"error": "Invalid JSON"},
            status=400,
        )

    if not isinstance(payload, dict):
        return JsonResponse(
            {"error": "Expected a JSON object"},
            status=400,
        )

    # Validate the SNS signature and expected TopicArn here.
    # Persist the notification before acknowledging it.

    return JsonResponse(
        {"status": "accepted"},
        status=200,
    )
```

Production implementation requirements:

- Validate the SNS signature.
- Restrict accepted topic ARNs.
- Validate the notification type.
- Persist the event before returning HTTP 200.
- Use idempotency controls.
- Apply request size limits.
- Avoid logging sensitive payloads.
- Monitor response latency and error rates.

The example is an endpoint skeleton, not a complete secure SNS receiver.

## Subscription Confirmation and Unsubscribe Requests

HTTP/S endpoints receive more than normal notification messages.

SNS can send control messages, including:

- `SubscriptionConfirmation`
- `UnsubscribeConfirmation`
- `Notification`

The endpoint must handle these message types according to the subscription lifecycle.

A common failure occurs when the application accepts only `Notification` messages and rejects the initial subscription confirmation request.

### Handle subscription confirmation

When a new HTTP/S subscription is created, SNS sends a confirmation message containing a `SubscribeURL`.

The endpoint must process the confirmation according to the SNS subscription confirmation protocol.

A typical flow is:

1. SNS sends a `SubscriptionConfirmation` request.
2. The endpoint validates the SNS signature.
3. The endpoint verifies that the topic and subscription are expected.
4. The endpoint safely processes the confirmation URL or uses the appropriate confirmation API.
5. SNS marks the subscription as confirmed.

Never fetch an arbitrary URL from an unvalidated request. Apply the same URL validation and SSRF protections described for certificate retrieval.

### Inspect subscription status

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Look for:

```text
PendingConfirmation
```

A pending subscription indicates that the confirmation lifecycle has not completed.

Also verify that the application does not accidentally unsubscribe itself by mishandling `UnsubscribeConfirmation` or user-controlled unsubscribe workflows.

## Web Application Firewall and Security Controls

A Web Application Firewall (WAF), reverse proxy, or API gateway can reject SNS requests before they reach the application.

Inspect security controls when:

- The load balancer is reachable but the application sees no request.
- SNS receives HTTP 403 responses.
- Requests fail only for certain payloads.
- Delivery works from `curl` but fails from SNS.
- Failures began after a WAF rule deployment.

Potential causes include:

- IP allowlists that do not include the delivery source.
- Bot protection rules.
- Request body inspection rules.
- Header validation rules.
- Method restrictions.
- Rate-based rules.
- Geo restrictions.
- Managed rules that block notification payloads.

Do not rely on static SNS source IP allowlists as the only authentication mechanism. Delivery infrastructure can change, and IP filtering is not a replacement for cryptographic message validation.

Use signature validation as the primary authenticity control and apply network controls as defense in depth.

## Observability and Monitoring

HTTP/S delivery failures should be visible at both the SNS and application layers.

### SNS delivery metrics

Monitor SNS CloudWatch metrics relevant to the topic and subscription.

| Metric | Operational value |
|---|---|
| `NumberOfMessagesPublished` | Messages accepted by the topic |
| `NumberOfNotificationsDelivered` | Notifications successfully delivered |
| `NumberOfNotificationsFailed` | Failed notification delivery attempts |
| `NumberOfNotificationsFilteredOut` | Notifications excluded by subscription filtering |
| `NumberOfNotificationsRedrivenToDlq` | Notifications moved to a delivery DLQ |
| `NumberOfNotificationsFailedToRedriveToDlq` | Failures while sending notifications to the DLQ |

Metric availability and dimensions vary by protocol and configuration. Verify the metrics emitted for the actual topic and subscription rather than assuming every metric is available with the same dimensions.

### Application metrics

Instrument the endpoint with:

- Request count.
- HTTP response status.
- Request latency.
- Signature validation failures.
- Invalid payload count.
- Durable persistence failures.
- Duplicate notification count.
- Queue insertion failures.
- Background processing failures.
- Database connection pool utilization.

Useful dimensions include:

- Environment.
- Service.
- Topic.
- Notification type.
- Endpoint route.
- Deployment version.

Avoid using message IDs, customer IDs, or other high-cardinality values as metric dimensions.

### Structured logging

Example log event:

```json
{
  "timestamp": "2026-11-23T10:30:00Z",
  "service": "orders-api",
  "event": "sns_notification_received",
  "topic_arn": "arn:aws:sns:ap-south-1:123456789012:orders-events",
  "message_id": "11111111-2222-3333-4444-555555555555",
  "notification_type": "Notification",
  "status": "accepted",
  "duration_ms": 42
}
```

Log enough information to correlate SNS delivery attempts with application processing without exposing secrets or sensitive business data.

### CloudWatch alarms

Useful alarms include:

- Increase in failed notifications.
- Increase in delivery DLQ message count.
- Oldest DLQ message age.
- Sustained endpoint 5xx responses.
- Increased endpoint latency.
- Elevated 429 responses.
- High application CPU or memory utilization.
- Database connection pool exhaustion.

An alarm on `NumberOfNotificationsFailed` should be interpreted in the context of retries and delivery outcomes. A transient failed attempt does not necessarily mean the notification was permanently lost.

## Production Troubleshooting Runbook

Use the following sequence to isolate the failure.

| Step | Check | Expected result | If unsuccessful |
|---|---|---|---|
| 1 | Subscription exists | Correct subscription ARN | Verify topic and subscription creation |
| 2 | Subscription status | Confirmed | Complete confirmation |
| 3 | Endpoint URL | Correct HTTPS URL and route | Correct subscription endpoint |
| 4 | DNS resolution | Hostname resolves correctly | Fix DNS records |
| 5 | TCP connectivity | Port 443 reachable | Inspect ingress and firewall rules |
| 6 | TLS handshake | Valid certificate and chain | Fix certificate configuration |
| 7 | HTTP POST | Endpoint accepts POST | Correct routing and method handling |
| 8 | HTTP response | Successful response | Inspect application and proxy logs |
| 9 | Signature validation | Valid SNS signature | Fix trusted certificate and validation logic |
| 10 | Durable acceptance | Event persisted | Inspect database or queue failures |
| 11 | DLQ | No unexpected messages | Investigate and recover failed deliveries |
| 12 | Application processing | Event processed successfully | Inspect worker and business logic |

### End-to-end diagnostic test

Publish a controlled test message:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --message '{"event_id":"evt-test-001","order_id":"ord-test-001","event_type":"order.created"}' \
    --subject "SNS HTTP delivery test" \
    --region ap-south-1
```

Then verify:

1. SNS accepted the publish request.
2. The subscription was eligible to receive the message.
3. SNS attempted delivery.
4. The endpoint received the POST request.
5. Signature validation succeeded.
6. The event was persisted.
7. The endpoint returned a successful HTTP response.
8. The background worker processed the event.

A successful `publish` command validates only the publisher-to-SNS interaction. It does not establish successful HTTP/S delivery.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Returning HTTP 200 before persistence | SNS considers the event delivered even if the application later loses it | Acknowledge after durable acceptance |
| Processing business logic synchronously | Slow operations increase delivery latency and timeout risk | Persist and process asynchronously |
| Accepting requests based only on `TopicArn` | Attackers can forge notification payloads | Validate SNS signatures |
| Trusting arbitrary `SigningCertURL` values | Can introduce SSRF vulnerabilities | Restrict certificate URLs to trusted SNS hosts |
| Using a private endpoint URL | SNS cannot reach private-only network destinations | Use supported public ingress or SQS |
| Ignoring TLS expiration | Delivery fails when the certificate becomes invalid | Monitor certificate expiration |
| Rejecting POST requests | SNS uses HTTP POST | Implement a POST route |
| Ignoring confirmation messages | Subscription remains pending | Handle SNS control messages |
| Returning 429 for normal traffic | Valid notifications are rejected and retried | Size rate limits for expected delivery volume |
| Treating `curl` success as proof of SNS connectivity | Local network access differs from SNS delivery connectivity | Combine external tests with SNS delivery logs |
| Assuming retries guarantee processing | Retry policies cannot correct permanent endpoint errors | Fix the root cause and configure a DLQ |
| Omitting idempotency | Retries can repeat business operations | Deduplicate using stable event identifiers |
| Treating a delivery DLQ as an application DLQ | Successfully delivered but unsuccessfully processed events are not captured there | Implement a separate processing failure mechanism |
| Logging complete notification bodies | Can expose sensitive data | Use structured, redacted logs |
| Allowing WAF rules to block webhook traffic | Requests may be rejected before reaching the application | Review WAF decisions and maintain explicit webhook controls |

## Key Takeaways

- SNS HTTP/S delivery depends on a reachable endpoint, valid DNS resolution, successful TCP connectivity, compatible TLS configuration, and an acceptable HTTP response.
- A successful SNS `Publish` operation confirms topic acceptance, not successful subscriber delivery or business processing.
- Validate SNS signatures, restrict accepted topic ARNs, and protect certificate retrieval against SSRF; never trust notification JSON alone.
- Persist notifications before returning HTTP success, then process them asynchronously with idempotency controls.
- Configure delivery retries, a subscription DLQ, and application-level monitoring to make endpoint failures observable and recoverable.