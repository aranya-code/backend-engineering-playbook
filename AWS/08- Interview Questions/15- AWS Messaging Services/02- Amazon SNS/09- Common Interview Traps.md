# 09- Common Interview Traps

## Overview

Amazon Simple Notification Service (SNS) is a fully managed publish-subscribe messaging service used to distribute messages from publishers to multiple subscribers. Although its basic model is straightforward, SNS interviews frequently test the differences between message delivery guarantees, subscription behavior, filtering, ordering, security, and its integration with other AWS messaging services.

Many interview mistakes come from treating SNS as a queue, assuming delivery is exactly once, confusing FIFO ordering with global ordering, or overlooking the operational responsibilities of subscribers.

This document covers common SNS interview traps, explains why seemingly reasonable answers are incorrect, and provides the production engineering perspective expected from a senior backend engineer.

## SNS Is Not a Message Queue

**Interview trap:** "SNS stores messages until consumers retrieve them."

This describes a queue-oriented consumption model, not the normal SNS delivery model.

SNS is a publish-subscribe service. Publishers send messages to topics, and SNS attempts to deliver each published message to eligible subscriptions.

| Characteristic | SNS | SQS |
|---|---|---|
| Messaging model | Publish-subscribe | Message queue |
| Delivery model | Push to subscribers | Consumers poll |
| Primary purpose | Broadcast and fan-out | Decouple producers and workers |
| Message retention | Not a general-purpose consumer retention mechanism | Configurable retention |
| Consumer behavior | Receives notifications | Retrieves messages |
| Competing consumers | Not the normal topic subscription model | Supported |
| Replay | Not a general-purpose replay facility | Messages remain available until consumed or expired |

**Correct answer:**

SNS distributes messages to subscribers. If consumers require independent buffering, retries, and controlled processing, integrate SNS with separate SQS queues.

### Production example

A payment service publishes an event to SNS. Three independent services need to process it:

- Notification service sends an email.
- Analytics service updates reporting data.
- Audit service records the event.

Use one SQS queue per consumer.

```mermaid
flowchart TD
    P[Payment Service] --> T[SNS Topic]
    T --> Q1[Notification SQS]
    T --> Q2[Analytics SQS]
    T --> Q3[Audit SQS]
    Q1 --> C1[Notification Worker]
    Q2 --> C2[Analytics Worker]
    Q3 --> C3[Audit Worker]
```

Each consumer gets an independent copy and controls its own processing lifecycle.

**Interview distinction:** Multiple workers consuming one SQS queue compete for messages. Multiple SQS queues subscribed to one SNS topic provide independent fan-out.

## SNS Does Not Guarantee Exactly-Once Business Processing

**Interview trap:** "SNS FIFO guarantees that my application processes every business event exactly once."

This confuses message deduplication with business-level processing guarantees.

SNS Standard provides at-least-once delivery semantics. Duplicate notifications are possible.

SNS FIFO supports deduplication within a bounded five-minute interval, but this does not guarantee that downstream business operations execute exactly once.

Duplicates can still occur because of:

- Consumer retries.
- Network failures.
- Application crashes.
- Database transaction failures.
- Downstream API retries.
- Re-publication after the deduplication interval.

### Correct implementation

Use a stable business event ID and persist processed event IDs.

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The consumer should claim the event and perform the business operation in one database transaction.

```python
from django.db import IntegrityError, transaction

def process_payment_event(event: dict) -> None:
    event_id = event["event_id"]

    with transaction.atomic():
        try:
            ProcessedEvent.objects.create(event_id=event_id)
        except IntegrityError:
            return

        payment_id = event["data"]["payment_id"]

        payment = Payment.objects.select_for_update().get(
            id=payment_id
        )

        payment.mark_processed()
        payment.save(update_fields=["status"])
```

The unique constraint prevents concurrent duplicate processing from claiming the same event successfully.

If the business operation includes external side effects, such as calling a payment provider, use the provider's idempotency mechanism or another durable workflow. A database transaction cannot atomically commit an unrelated external API operation.

**Senior-level point:** Exactly-once processing is not a property that should be inferred from SNS delivery semantics. Design idempotent business operations.

## FIFO Does Not Mean Global Ordering

**Interview trap:** "SNS FIFO guarantees that all messages arrive in the exact order they were published."

FIFO ordering is scoped to a message group.

SNS FIFO uses `MessageGroupId` to define the ordering boundary.

Messages belonging to the same group preserve their order. Different groups can be processed independently.

### Example

Consider an order-processing system:

| Message | MessageGroupId | Meaning |
|---|---|---|
| Event 1 | order-100 | Order created |
| Event 2 | order-100 | Payment completed |
| Event 3 | order-200 | Order created |
| Event 4 | order-100 | Order shipped |

The ordering requirement applies to messages in `order-100`. There is no global ordering guarantee between `order-100` and `order-200`.

### Correct design

Use a business entity identifier as the message group ID.

```python
sns.publish(
    TopicArn=topic_arn,
    Message=event_json,
    MessageGroupId=f"order-{order_id}",
    MessageDeduplicationId=event_id,
)
```

This preserves the intended ordering boundary for each order.

**Common mistake:** Using one constant message group ID for every message.

This creates a single ordering group and can restrict parallelism.

## SNS FIFO Requires Compatible FIFO Subscribers

**Interview trap:** "An SNS FIFO topic can deliver ordered messages to any SQS queue."

SNS FIFO requires compatible FIFO subscription endpoints. An SQS FIFO queue is the normal queue-based subscriber for ordered delivery.

A Standard SQS queue does not provide the FIFO ordering contract required by an SNS FIFO subscription.

| Topic type | SQS subscriber | Ordering |
|---|---|---|
| SNS Standard | SQS Standard | Best-effort |
| SNS Standard | SQS FIFO | No SNS FIFO ordering guarantee |
| SNS FIFO | SQS FIFO | FIFO ordering within message groups |

Do not assume that a Standard topic can be converted into an end-to-end FIFO pipeline merely by changing the queue type.

**Production recommendation:** Choose the topic and queue types together, based on the required ordering and throughput characteristics.

## Deduplication Is Not Permanent

**Interview trap:** "SNS remembers a deduplication ID forever."

SNS FIFO deduplication is bounded to a five-minute interval.

Within that interval, messages with the same deduplication ID are treated as duplicates according to the FIFO deduplication mechanism.

After the interval, the same ID can be accepted again.

### Example

A publisher sends:

```python
sns.publish(
    TopicArn=topic_arn,
    Message=payload,
    MessageGroupId="account-123",
    MessageDeduplicationId="event-456",
)
```

If the publisher retries the same event within the deduplication interval, SNS can suppress the duplicate publication.

However, a retry after the interval may be accepted.

**Correct engineering approach:**

- Generate a stable event ID.
- Reuse it when retrying publication.
- Persist event IDs in the consumer.
- Enforce uniqueness in the database.
- Make external side effects idempotent.

Do not use SNS deduplication as a replacement for durable application-level idempotency.

## Content-Based Deduplication Does Not Include Message Attributes

**Interview trap:** "SNS content-based deduplication hashes the complete message, including attributes."

Content-based deduplication uses the message body to generate the deduplication identifier. Message attributes are not included in that hash.

This matters when two messages have identical bodies but different attributes.

For example:

```python
sns.publish(
    TopicArn=topic_arn,
    Message='{"order_id": "1001"}',
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "OrderCreated",
        }
    },
)
```

A second publication with the same body but a different `event_type` attribute can still have the same content-based deduplication hash.

**Production recommendation:** Use an explicit `MessageDeduplicationId` when the logical identity of an event cannot be represented by its body alone.

## SNS Filtering Is Not Authorization

**Interview trap:** "A subscription filter policy prevents unauthorized subscribers from receiving messages."

A filter policy controls which published messages are delivered to a subscription. It does not establish whether a principal is authorized to publish, subscribe, or access the topic.

These are separate responsibilities.

| Requirement | Mechanism |
|---|---|
| Restrict publishing | IAM policies and topic resource policies |
| Restrict subscription management | IAM policies and topic resource policies |
| Restrict cross-account access | Topic resource policies and identity policies |
| Restrict message delivery by attributes | Subscription filter policies |
| Encrypt messages at rest | AWS KMS |
| Protect transport | HTTPS/TLS |

### Example filter policy

```json
{
  "event_type": [
    "OrderCreated",
    "OrderCancelled"
  ],
  "environment": [
    "production"
  ]
}
```

This controls which messages match the subscription.

It does not prevent another authorized publisher from publishing a different event type.

**Senior-level point:** Filtering is a routing mechanism, not a security boundary.

## Filter Policies Do Not Automatically Match Every Message Field

**Interview trap:** "SNS can filter on any field in the published JSON."

Filtering depends on the configured filter policy scope.

SNS supports filtering using message attributes or message body fields. The subscription must be configured with the appropriate scope.

| Filter scope | Evaluates |
|---|---|
| `MessageAttributes` | SNS message attributes |
| `MessageBody` | Supported fields in a JSON message body |

For body filtering, the published message must contain valid JSON in the expected structure.

### Example

Message body:

```json
{
  "event_type": "OrderCreated",
  "data": {
    "region": "ap-south-1",
    "order_id": "1001"
  }
}
```

A body filter policy can match supported fields in this JSON structure.

**Common mistakes:**

- Publishing attributes but configuring body filtering.
- Configuring body filtering but publishing non-JSON messages.
- Using inconsistent attribute names or data types.
- Assuming a missing field matches a filter that requires it.
- Treating filtering as a replacement for publisher-side validation.

**Production recommendation:** Define a versioned event contract and test representative messages against every important subscription filter.

## SNS-to-SQS Fan-Out Requires a Queue Policy

**Interview trap:** "Subscribing an SQS queue to an SNS topic is sufficient for message delivery."

The subscription establishes the relationship, but SNS must also be authorized to send messages to the queue.

The SQS queue policy should allow the SNS service principal to call `sqs:SendMessage`, restricted to the intended topic ARN.

### Example queue policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificSnsTopic",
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

The queue policy is an important part of the integration.

For cross-account integrations, verify the topic resource policy, queue resource policy, and relevant identity permissions.

If the queue uses a customer-managed KMS key, verify that the required key permissions are also configured.

**Common mistake:** Debugging only the SNS subscription while overlooking the SQS resource policy.

## SNS Subscription DLQ Is Different from SQS Consumer DLQ

**Interview trap:** "The DLQ configured for an SQS subscriber handles every failure in the messaging pipeline."

There are two distinct failure boundaries.

### SNS subscription DLQ

This captures notifications that SNS could not successfully deliver to a subscription after applicable delivery attempts.

It is configured on the subscription.

### SQS consumer DLQ

This captures messages that an SQS consumer repeatedly receives without successfully deleting.

It is configured through the source queue's redrive policy.

```mermaid
flowchart TD
    P[Publisher] --> T[SNS Topic]
    T -->|Delivery failure| SD[Subscription DLQ]
    T --> Q[Main SQS Queue]
    Q --> W[Consumer Worker]
    W -->|Repeated processing failure| Q
    Q -->|maxReceiveCount exceeded| QD[Consumer DLQ]
```

| Failure | Relevant DLQ |
|---|---|
| SNS cannot deliver to SQS | SNS subscription DLQ |
| SNS cannot deliver to HTTP/S endpoint | SNS subscription DLQ |
| SQS consumer repeatedly fails | SQS consumer DLQ |
| Application business operation fails after receiving an SQS message | SQS consumer DLQ, if redrive conditions are reached |

**Production recommendation:** Monitor both DLQs independently. They represent different failure boundaries and require different recovery procedures.

## HTTP/S Subscription Confirmation Is Not Optional

**Interview trap:** "SNS can immediately deliver messages to any HTTPS endpoint after subscription creation."

HTTP/S subscriptions generally require endpoint ownership confirmation.

SNS sends a confirmation request to the endpoint. The endpoint must process the confirmation workflow before the subscription becomes active.

An unconfirmed subscription remains in `PendingConfirmation`.

### Production considerations

- Implement the subscription confirmation endpoint.
- Validate incoming SNS notifications.
- Handle confirmation messages correctly.
- Verify the expected topic ARN.
- Use HTTPS.
- Avoid exposing confirmation tokens in application logs.
- Monitor subscriptions that remain unconfirmed.

A successful subscription API response does not necessarily mean that the endpoint is already receiving notifications.

## HTTP/S Notifications Must Be Authenticated

**Interview trap:** "SNS notifications are trusted because they originate from AWS."

An internet-facing webhook should not trust arbitrary incoming requests based only on their JSON structure or claimed SNS message type.

SNS HTTP/S notifications include signature information. Applications should validate the SNS signature using the supported verification procedure.

### Validation considerations

- Verify the signature using the appropriate SNS signing certificate.
- Validate the certificate URL against the expected AWS SNS HTTPS certificate location and trusted region.
- Validate the expected topic ARN.
- Validate message structure and type.
- Reject malformed or unexpected requests.
- Protect against replay at the business-processing layer using stable event IDs.

A robust webhook should acknowledge a notification only after it has durably accepted the message.

### Recommended architecture

```mermaid
sequenceDiagram
    participant SNS
    participant API as FastAPI Webhook
    participant DB as PostgreSQL
    participant W as Background Worker

    SNS->>API: HTTPS notification
    API->>API: Validate signature and topic ARN
    API->>DB: Persist event in inbox
    DB-->>API: Commit
    API-->>SNS: HTTP success
    W->>DB: Claim pending event
    W->>W: Execute idempotent business operation
    W->>DB: Mark processed
```

Do not perform long-running business processing inside the webhook request. Persist first, acknowledge after durable acceptance, and process asynchronously.

## Raw Message Delivery Does Not Change Delivery Guarantees

**Interview trap:** "Enabling raw message delivery makes SNS messages more reliable."

Raw message delivery changes the message format delivered to supported endpoints. It does not change SNS delivery guarantees.

Without raw message delivery, an SQS subscriber typically receives an SNS notification envelope containing metadata and the original message.

With raw message delivery enabled, the endpoint receives the message payload without the SNS envelope.

| Behavior | Raw delivery disabled | Raw delivery enabled |
|---|---|---|
| Message format | SNS envelope | Original message payload |
| SNS metadata in body | Present | Not included in the envelope |
| Consumer parsing | Parse SNS envelope | Parse original payload |
| Delivery guarantee | Unchanged | Unchanged |

### Common mistake

Changing raw message delivery without updating consumers can break deserialization.

**Production recommendation:** Treat a change in raw delivery configuration as a message contract change. Deploy compatible consumers and test the actual delivered payload.

## SNS Message Attributes Are Not Automatically Part of the Message Body

**Interview trap:** "SNS message attributes are included in the JSON payload."

Message attributes are separate metadata fields associated with an SNS message.

They can be used for filtering and downstream processing where the protocol supports them.

Example:

```python
sns.publish(
    TopicArn=topic_arn,
    Message='{"order_id": "1001"}',
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "OrderCreated",
        },
        "source": {
            "DataType": "String",
            "StringValue": "payment-service",
        },
    },
)
```

The message body contains the order data. The attributes carry additional metadata.

**Common mistakes:**

- Expecting attributes to appear inside the JSON body.
- Assuming every subscription protocol exposes attributes identically.
- Using inconsistent attribute names.
- Relying on attributes as the only source of essential business data.

**Production recommendation:** Put required business information in the versioned event body. Use attributes primarily for routing and supplemental metadata.

## SNS Message Size Is Not Unlimited

**Interview trap:** "SNS can publish arbitrarily large JSON payloads."

SNS supports messages up to 256 KiB.

Large payloads can exceed this limit, especially when publishing document metadata, large API responses, or serialized business objects.

### Recommended S3 pointer pattern

1. Store the large payload in Amazon S3.
2. Publish a compact SNS event.
3. Include the bucket, object key, and version information.
4. Allow consumers to retrieve the object using appropriate IAM permissions.
5. Apply object retention and lifecycle policies based on replay requirements.

Example:

```json
{
  "event_id": "evt-123",
  "event_type": "DocumentUploaded",
  "schema_version": 1,
  "data": {
    "bucket": "application-documents",
    "key": "uploads/2026/11/document-123.pdf",
    "version_id": "3Lg...",
    "content_type": "application/pdf"
  }
}
```

**Important:** A pointer does not guarantee that the object will remain available. Ensure object retention, access permissions, encryption, and lifecycle policies support the full processing and replay window.

## A Successful Publish Does Not Mean Every Subscriber Completed Processing

**Interview trap:** "If `Publish` returns a message ID, all subscribers have processed the message."

A successful publish response confirms that SNS accepted the publication request. It does not prove that every subscriber completed its business operation.

The downstream path can still fail because of:

- Subscription configuration errors.
- Endpoint unavailability.
- Delivery retries being exhausted.
- SQS permission failures.
- Consumer crashes.
- Application validation errors.
- Downstream database or API failures.

### Correct observability model

Monitor the entire pipeline:

| Layer | What to monitor |
|---|---|
| Publisher | Publish errors, latency, rejected events |
| SNS topic | Published messages, delivery attempts |
| Subscription | Delivery failures, filtered messages |
| Subscription DLQ | Undelivered notifications |
| SQS queue | Visible messages, in-flight messages, oldest message age |
| Consumer | Processing failures, retries, latency |
| Consumer DLQ | Poison messages and exhausted retries |
| Business layer | Event completion, duplicate processing, failed operations |

**Senior-level point:** Infrastructure delivery metrics and business completion metrics measure different things. Both are necessary.

## Filtering Can Hide Messages Without Producing Delivery Failures

**Interview trap:** "If a subscriber does not receive a message, SNS delivery must have failed."

A subscription filter policy can intentionally prevent a message from being delivered.

A message that does not match the filter policy is not the same as a message that failed delivery.

For example:

```json
{
  "event_type": [
    "InvoiceCreated"
  ]
}
```

A message with `event_type = PaymentCompleted` will not match this subscription.

This is expected routing behavior, not necessarily a delivery failure.

### Troubleshooting approach

1. Inspect the subscription filter policy.
2. Verify the configured filter policy scope.
3. Inspect the published message body and attributes.
4. Confirm field names and data types.
5. Check SNS filtered-message metrics.
6. Publish a known matching test message.

Do not change retry policies to fix a filter mismatch.

## SNS Filtering Is Not a Replacement for Separate Topics in Every Architecture

**Interview trap:** "One SNS topic with many complex filters is always the best design."

Subscription filtering can reduce the number of topics required, but an excessively complex shared topic can create operational coupling.

Consider separate topics when:

- Domains have different ownership boundaries.
- Security policies differ significantly.
- Retention or compliance requirements differ.
- Publishers and subscribers need independent lifecycle management.
- Event contracts have fundamentally different responsibilities.

Use filtering when events belong to a shared domain and subscribers need different subsets.

**Production recommendation:** Choose topic boundaries based on ownership, security, lifecycle, and event contracts rather than minimizing the number of resources.

## Cross-Account SNS Access Requires More Than an IAM Policy

**Interview trap:** "Giving a role `sns:Publish` permission is sufficient for cross-account publishing."

Cross-account access typically requires coordinated permissions.

The publishing identity needs permission to publish, and the topic resource policy must allow the external principal or account to access the topic.

For cross-account SNS-to-SQS delivery, the queue policy must also permit the SNS topic to send messages.

### Permissions to verify

| Integration | Permissions to verify |
|---|---|
| External account publishes to SNS | Publisher identity policy and SNS topic resource policy |
| SNS delivers to external SQS | SNS subscription configuration and SQS queue resource policy |
| SNS uses customer-managed KMS key | KMS key policy and relevant IAM permissions |
| Application subscribes to topic | Identity policy and topic resource policy |

Use restrictive principals and conditions such as `aws:SourceArn` and `aws:SourceAccount` where appropriate.

**Common mistake:** Applying broad wildcard permissions to make cross-account integration work.

## Encryption at Rest Does Not Replace Transport Security

**Interview trap:** "Enabling SNS encryption protects the entire communication path."

SNS server-side encryption using AWS KMS protects supported message data at rest. It does not replace transport security or application-level security.

| Security requirement | Appropriate control |
|---|---|
| Encryption at rest | SNS KMS encryption |
| Encryption in transit | HTTPS/TLS |
| Publisher authorization | IAM and topic resource policies |
| Subscriber authorization | IAM and endpoint-specific resource policies |
| Webhook authenticity | SNS signature validation |
| Sensitive field protection | Data minimization and application-level encryption where required |

When using a customer-managed KMS key, verify key policy permissions and integration requirements.

**Production recommendation:** Apply defense in depth. Encryption, authorization, endpoint validation, and data minimization solve different security problems.

## SNS and EventBridge Are Not Interchangeable

**Interview trap:** "SNS and EventBridge are both event services, so they provide the same capabilities."

They overlap in some use cases but have different strengths.

| Capability | SNS | EventBridge |
|---|---|---|
| Primary model | Pub-sub topic | Event bus and routing rules |
| Routing | Subscription filters | Event patterns and rules |
| Fan-out | Native topic subscriptions | Multiple rule targets |
| Event archive and replay | Not a general-purpose native archive/replay model | Supported through archive and replay features |
| Schema discovery | Not its primary responsibility | Schema Registry support |
| Common use case | Broadcast notifications and fan-out | Event-driven integration and content-based routing |

Use SNS when straightforward broadcast and fan-out are central requirements.

Use EventBridge when event-pattern routing, AWS service integration, schema discovery, or archive and replay capabilities are important.

They can also be combined when an architecture needs both capabilities.

## SNS Is Not a Stream Processing Platform

**Interview trap:** "SNS can replace Kafka or Kinesis for high-volume event processing."

SNS is designed for managed message distribution. It is not a retained, partitioned event log for consumers to independently replay from offsets.

| Requirement | SNS | Kinesis Data Streams | Kafka |
|---|---|---|---|
| Pub-sub distribution | Yes | Yes | Yes |
| Retained partitioned log | No | Yes, within configured retention | Yes, within configured retention |
| Consumer offsets | No general consumer offset model | Consumer checkpointing | Yes |
| Replay | Not a general-purpose stream replay model | Within retention | Within retention |
| Partition-based ordering | FIFO message groups for FIFO topics | Shard ordering | Partition ordering |
| Stream processing | Not its primary role | Supported through integrations | Supported through ecosystem |

**Interview answer:** SNS is appropriate for distributing notifications and events to subscribers. Kinesis or Kafka is more suitable when consumers need retained streams, offset-based consumption, replay, and stream-processing capabilities.

## SNS Does Not Automatically Replicate Topics Across Regions

**Interview trap:** "SNS is managed by AWS, so a topic is automatically available in every Region."

SNS topics are regional resources. A topic in one Region is not automatically replicated to another Region as a complete disaster recovery solution.

A multi-Region design must explicitly address:

- Topic creation and configuration.
- Subscription recreation.
- Cross-Region publication or event forwarding.
- IAM and KMS permissions.
- Subscriber availability.
- Duplicate handling.
- Replay and recovery procedures.

**Production recommendation:** Define the recovery model explicitly. Replicate the infrastructure and required event data, and test failover rather than assuming that a second topic alone provides disaster recovery.

## SNS Retry Policies Are Endpoint-Specific

**Interview trap:** "SNS retries every subscriber using the same retry schedule."

SNS delivery behavior depends on the subscription protocol.

HTTP/S delivery supports configurable delivery policies. Other endpoint types have their own delivery behavior and service-specific integration semantics.

Do not assume that an HTTP/S retry policy applies to SQS, Lambda, email, SMS, or every other protocol.

### Correct approach

- Understand the retry behavior of each subscription protocol.
- Configure HTTP/S delivery policies according to endpoint capacity and recovery characteristics.
- Use subscription DLQs where supported and appropriate.
- Make consumers idempotent.
- Monitor delivery failures.
- Ensure subscriber endpoints can tolerate bursts and retries.

**Common mistake:** Treating the SNS retry policy as a replacement for SQS visibility timeout, SQS redrive policy, or Lambda event source mapping configuration.

## SNS Delivery and Consumer Processing Need Separate Backpressure Controls

**Interview trap:** "SNS automatically protects every subscriber from overload."

SNS can distribute messages to subscribers, but it does not automatically make downstream application capacity unlimited.

For an SQS subscriber, the queue provides buffering. The consumer controls its own processing rate.

For an HTTP/S subscriber, endpoint capacity and delivery retry behavior must be considered directly.

### Recommended architecture for variable workloads

```mermaid
flowchart TD
    P[API or Microservice] --> T[SNS Topic]
    T --> Q[SQS Buffer]
    Q --> W[Worker Pool]
    W --> DB[(PostgreSQL)]
    W --> R[Redis Cache]
```

Use:

- SQS buffering for independently scalable consumers.
- Bounded worker concurrency.
- Visibility timeout aligned with processing duration.
- Autoscaling based on queue depth and message age.
- Database connection-pool limits.
- Rate limits for downstream APIs.
- Dead-letter queues for repeated failures.

**Senior-level point:** Messaging decouples components, but it does not eliminate capacity planning.

## SNS Message Order Does Not Guarantee Completion Order Across Subscribers

**Interview trap:** "If SNS delivers events in order, every downstream service finishes processing them in the same order."

Even when SNS FIFO preserves ordering within a message group, downstream processing and completion are separate concerns.

For example, two subscribers may receive the same ordered events but process them at different speeds.

One service might finish event 2 before another service finishes event 1.

If a business workflow requires ordering across multiple independent services, model the workflow explicitly.

Possible approaches include:

- FIFO topic and FIFO queue integration.
- Stable message group IDs.
- Sequential processing per entity.
- Database sequence numbers.
- Optimistic locking or version checks.
- Saga orchestration where cross-service state transitions are required.

Do not confuse message delivery order with global workflow completion order.

## SNS Does Not Provide Transactional Database Publishing

**Interview trap:** "I can update PostgreSQL and publish to SNS in the same application request, so the operation is atomic."

A database transaction cannot atomically commit a PostgreSQL update and an SNS publication without a distributed transaction protocol.

This creates a dual-write problem.

### Failure scenario

1. The application commits an order to PostgreSQL.
2. The SNS publish request fails.
3. The order exists, but subscribers never receive the event.

The reverse ordering can also create inconsistencies if publication succeeds but the database transaction rolls back.

### Recommended solution: Transactional outbox

```mermaid
flowchart TD
    API[Backend API] --> TX[Database Transaction]
    TX --> O[(Orders Table)]
    TX --> OB[(Outbox Table)]
    OB --> P[Outbox Publisher]
    P --> SNS[SNS Topic]
    SNS --> SQS[SQS Queue]
    SQS --> C[Consumer]
```

Write the business change and outbox event in the same database transaction. A separate publisher retries unsent events.

The publisher should use a stable event ID and mark an outbox record as published only after successful publication.

The consumer must still be idempotent because the publisher can crash after SNS accepts an event but before the outbox record is marked as published.

**Interview answer:** SNS does not participate in the application's database transaction. Use the transactional outbox pattern to avoid losing events during dual writes.

## Common SNS Interview Questions and Correct Answers

| Interview question | Incorrect assumption | Correct answer |
|---|---|---|
| Is SNS a queue? | SNS stores messages for consumers to poll | SNS is a pub-sub delivery service |
| Does SNS guarantee exactly-once processing? | FIFO means exactly once | FIFO deduplication is bounded; business idempotency remains necessary |
| Does FIFO provide global ordering? | All topic messages are globally ordered | Ordering is scoped to message groups |
| Is deduplication permanent? | SNS remembers IDs forever | FIFO deduplication uses a bounded five-minute interval |
| Does content-based deduplication include attributes? | The entire message is hashed | The message body is used |
| Is filtering an authorization mechanism? | Nonmatching subscribers are unauthorized | Filtering is message routing, not access control |
| Does publishing successfully mean consumers completed processing? | Publish response confirms business completion | It confirms SNS accepted the publication |
| Does every subscription use the same retry policy? | Retry behavior is universal | Delivery behavior is protocol-specific |
| Are subscription DLQs and SQS DLQs identical? | Both capture the same failures | They protect different delivery and processing boundaries |
| Does raw delivery improve reliability? | Removing the envelope changes delivery guarantees | It changes payload format only |
| Does SNS automatically replicate across Regions? | Managed services are globally replicated | SNS topics are regional resources |
| Can SNS replace Kafka? | Both distribute messages | Kafka provides retained partitioned logs and offset-based consumption |
| Does SNS support large payloads without limits? | Payload size is unrestricted | SNS messages are limited to 256 KiB |
| Does a filter policy inspect every JSON field automatically? | Any field is automatically filterable | Filter scope and policy structure must match the published message |
| Does SNS provide a database transaction? | Publish and database commit are atomic | Use an outbox pattern for reliable publication |

## Production Review Checklist

Use this checklist when reviewing an SNS architecture or preparing a senior-level interview answer.

### Messaging design

- [ ] Topic boundaries align with domain ownership and event contracts.
- [ ] Standard or FIFO topic selection matches ordering requirements.
- [ ] FIFO message groups use appropriate business identifiers.
- [ ] Subscribers that need independent processing have independent queues.
- [ ] Event schemas include stable event IDs and schema versions.
- [ ] Large payloads use an appropriate S3 pointer pattern.

### Reliability

- [ ] Publishers handle transient publication failures.
- [ ] Transactional outbox is used where database-to-SNS reliability is required.
- [ ] Consumers implement durable idempotency.
- [ ] Subscription delivery failures are monitored.
- [ ] Subscription DLQs are configured where appropriate.
- [ ] SQS consumer DLQs are configured independently.
- [ ] Recovery and replay procedures are documented and tested.

### Security

- [ ] Publisher IAM permissions follow least privilege.
- [ ] Topic resource policies restrict access appropriately.
- [ ] SQS queue policies allow only intended SNS topics.
- [ ] Customer-managed KMS permissions are validated.
- [ ] HTTP/S endpoints validate SNS signatures.
- [ ] Sensitive information is not unnecessarily included in messages.
- [ ] Cross-account permissions are reviewed.

### Operations

- [ ] SNS delivery and filtering metrics are monitored.
- [ ] SQS queue depth and oldest-message age are monitored.
- [ ] Consumer failures and processing latency are tracked.
- [ ] DLQs have alerting and recovery ownership.
- [ ] Subscriber capacity and downstream rate limits are understood.
- [ ] Multi-Region recovery procedures are tested.
- [ ] Event publication and business completion are observable separately.

## Key Takeaways

- SNS is a pub-sub delivery service, not a durable consumer queue; use SNS with independent SQS queues for reliable fan-out and buffering.
- FIFO ordering is scoped to message groups, and five-minute deduplication does not provide exactly-once business processing.
- Subscription filtering controls message routing, not authorization; use IAM, resource policies, and KMS for security.
- SNS delivery failures and SQS consumer failures occur at different boundaries and require separate DLQ and monitoring strategies.
- Production-grade SNS architectures require durable event contracts, idempotent consumers, transactional outbox publishing, and end-to-end observability.