# 05- Message Size and Event Schema Design

## Overview

Amazon SNS distributes messages to multiple subscribers through a publish/subscribe model. Message size and event schema design directly affect how reliably those messages can be published, delivered, processed, stored, and evolved across distributed services.

A message is not merely a payload sent between services. It is an integration contract that defines:
- What happened in the producing service.
- Which consumers can understand the event.
- How consumers identify and process the event.
- How the event evolves without breaking existing integrations.
- How large payloads are transferred and retained.
- How failures, retries, and duplicate deliveries are handled.

Poor message design creates operational problems such as oversized payload failures, unnecessary data transfer, tightly coupled consumers, incompatible schema changes, and expensive message processing.

A production SNS event design should prioritize:
- Small, self-contained event envelopes.
- Stable event identifiers.
- Explicit schema versions.
- Backward-compatible schema evolution.
- Clear separation between event metadata and business data.
- External storage for large payloads.
- Idempotent consumer processing.

## SNS Message Size Limits

SNS imposes a maximum message size. The current maximum message size for SNS is **256 KiB (262,144 bytes)** for supported message publishing operations.

The limit applies to the message content, not simply the size of the business object before serialization. JSON serialization, Unicode encoding, metadata, and message formatting all contribute to the final payload size.

For example, a Python dictionary containing 200 KB of business data may produce a larger serialized JSON message because of:
- JSON property names.
- String escaping.
- Unicode encoding.
- Additional event metadata.
- Nested object structures.

Always measure the serialized message size before publishing.

### Message size considerations

| Factor | Impact |
|---|---|
| JSON property names | Increase serialized payload size |
| Nested objects | Add structural overhead |
| Unicode characters | May occupy multiple UTF-8 bytes |
| String escaping | Can increase serialized representation |
| Event metadata | Adds fields to the message envelope |
| Base64 encoding | Increases binary payload size |
| Message attributes | Have separate service constraints and should be considered when designing the complete message |

SNS message attributes are not a substitute for the message body. They are intended for routing and metadata, particularly subscription filtering.

### Measuring serialized message size in Python

Use the encoded JSON representation rather than Python's in-memory object size.

```python
import json
from typing import Any


def serialize_event(event: dict[str, Any]) -> bytes:
    return json.dumps(
        event,
        separators=(",", ":"),
        ensure_ascii=False,
    ).encode("utf-8")


def validate_message_size(
    payload: bytes,
    max_size_bytes: int = 256 * 1024,
) -> None:
    actual_size = len(payload)

    if actual_size > max_size_bytes:
        raise ValueError(
            f"SNS message exceeds the configured size limit: "
            f"{actual_size} bytes"
        )
```

Using compact JSON separators reduces unnecessary whitespace. `ensure_ascii=False` avoids expanding non-ASCII characters into Unicode escape sequences, although the actual UTF-8 byte count must still be measured.

This validation is an application-level guard. AWS remains authoritative for service-side message-size validation and other request constraints.

## Designing Small and Efficient Messages

The preferred SNS message contains the information consumers need to identify and process an event without unnecessarily duplicating large business objects.

A useful event envelope separates metadata from the event payload.

```json
{
  "event_id": "evt-8d7f1a2c",
  "event_type": "document.processed",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "producer": "document-service",
  "correlation_id": "req-92a1f4",
  "data": {
    "document_id": "doc-1042",
    "status": "processed",
    "storage_bucket": "application-documents",
    "storage_key": "processed/2026/11/doc-1042.json"
  }
}
```

The envelope provides stable metadata while allowing the business payload to evolve.

### What belongs in an event?

Include:
- Stable identifiers.
- Event type.
- Schema version.
- Event creation timestamp.
- Producer identity.
- Correlation or trace identifier where applicable.
- Business information required by consumers.
- References to externally stored data when appropriate.

Avoid including:
- Entire database records without a clear consumer requirement.
- Large binary content.
- Unnecessary nested objects.
- Sensitive information that consumers do not need.
- Internal ORM objects or framework-specific representations.
- Temporary URLs or credentials with uncontrolled lifetimes.

### Event payload versus database entity

An event should represent a business occurrence, not automatically mirror the producer's database schema.

For example, a Django application may contain an `Order` model with internal fields:

```python
class Order(models.Model):
    customer = models.ForeignKey(
        "Customer",
        on_delete=models.PROTECT,
    )
    internal_notes = models.TextField(blank=True)
    payment_gateway_response = models.JSONField(default=dict)
    status = models.CharField(max_length=30)
    total_amount = models.DecimalField(
        max_digits=12,
        decimal_places=2,
    )
```

Publishing the complete model representation creates unnecessary coupling between the producer's persistence layer and its consumers.

A purpose-built event is more stable:

```json
{
  "event_id": "evt-order-1042",
  "event_type": "order.confirmed",
  "schema_version": 1,
  "data": {
    "order_id": "order-1042",
    "customer_id": "customer-88",
    "total_amount": "1499.00",
    "currency": "INR"
  }
}
```

The event exposes the business contract rather than the database implementation.

## Large Payload Handling

Some business workflows naturally produce large data:

- Document ingestion.
- Image and video processing.
- Data exports.
- Machine learning artifacts.
- Reports and generated files.
- Large API responses.
- Batch processing results.

Sending the entire payload through SNS is usually the wrong design when the data approaches the message-size limit.

A common AWS architecture stores the payload in Amazon S3 and publishes a reference through SNS.

<AsyncImage query="AWS SNS S3 large message payload reference architecture diagram" aspectRatio="16:9" width="100%" />

### S3 reference pattern

The producer:
1. Generates or receives the large payload.
2. Validates the content.
3. Uploads it to an S3 object.
4. Publishes an SNS event containing the bucket, object key, and relevant metadata.
5. Consumers retrieve the object when processing the event.

The SNS message remains small while S3 handles large object storage and retrieval.

```mermaid
flowchart TD
    A[Producer Service] --> B[Generate Large Payload]
    B --> C[Upload Object to S3]
    C --> D[Publish SNS Event]
    D --> E[SNS Topic]
    E --> F[SQS Subscription]
    F --> G[Consumer Service]
    G --> H[Retrieve Object from S3]
    H --> I[Process Payload]
```

### Example event containing an S3 reference

```json
{
  "event_id": "evt-document-1042",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "producer": "document-service",
  "data": {
    "document_id": "doc-1042",
    "storage": {
      "provider": "aws-s3",
      "bucket": "application-documents",
      "key": "incoming/2026/11/doc-1042.pdf",
      "version_id": "3Lg...example"
    },
    "content_type": "application/pdf",
    "size_bytes": 5242880,
    "checksum_sha256": "example-checksum"
  }
}
```

The object reference should identify the exact object version where versioning is enabled and required for consistent processing.

### Benefits

| Benefit | Engineering impact |
|---|---|
| Smaller SNS messages | Reduces message-size failures |
| Independent object storage | Separates event distribution from binary storage |
| Reusable payload | Multiple consumers can retrieve the same object |
| Better storage lifecycle management | S3 lifecycle policies control retention |
| Lower message duplication | Avoids distributing large content to every subscriber |

### Limitations

The S3 reference pattern introduces additional operational dependencies:

- Consumers need permission to access the referenced object.
- The object must remain available for the required processing period.
- Object deletion or lifecycle expiration can break delayed consumers.
- Consumers must handle S3 retrieval failures independently.
- Object references must be validated to prevent unauthorized access.
- Publishing the event before the object is durably available can create processing failures.

Use S3 object versioning or immutable object keys when consumers must process the exact content associated with an event.

### Avoid publishing temporary access URLs as permanent references

Presigned URLs expire. A consumer that receives an event but processes it after URL expiration may be unable to retrieve the object.

Prefer publishing a bucket, object key, and version identifier. Let the consumer retrieve the object using its own IAM role.

Use presigned URLs only when a temporary delegated-access workflow is explicitly required.

## Handling the S3 and SNS Consistency Boundary

Uploading an object and publishing an SNS message are two independent operations. They do not participate in one atomic transaction.

A failure can occur between them:

| Failure point | Result |
|---|---|
| Before S3 upload | No object and no event |
| During S3 upload | Upload failure or incomplete multipart workflow |
| After successful upload but before SNS publish | Object exists without an event |
| After SNS accepts the message but before producer receives confirmation | Event may be published even though the producer observes a timeout |
| After successful publish | Consumers can retrieve the object, subject to permissions and retention |

The producer must account for these partial-failure scenarios.

### Recommended workflow

- Use deterministic or uniquely generated object keys.
- Validate successful object upload before publishing.
- Capture the S3 object version ID when applicable.
- Record upload and publication state.
- Use stable event IDs for retries.
- Implement reconciliation for objects uploaded without corresponding events.
- Make consumers idempotent.

For workflows requiring stronger coordination between a database transaction and event publication, use the transactional outbox pattern.

The outbox pattern records the event intent in the same database transaction as the business update. A separate publisher process sends the event to SNS and marks the outbox record as published.

The S3 upload still requires its own consistency and reconciliation strategy; a database outbox does not create a distributed transaction across PostgreSQL, S3, and SNS.

## Event Schema Design

An event schema defines the structure and meaning of messages exchanged between services.

A good schema is:
- Explicit.
- Versioned.
- Stable.
- Independently understandable.
- Backward-compatible where possible.
- Independent of the producer's internal database representation.

### Event envelope structure

A practical envelope separates event metadata from domain data.

| Field | Purpose | Example |
|---|---|---|
| `event_id` | Globally unique event identifier | `evt-1042` |
| `event_type` | Business event classification | `order.confirmed` |
| `schema_version` | Event schema version | `1` |
| `occurred_at` | Time the business event occurred | ISO 8601 timestamp |
| `producer` | Producing service | `order-service` |
| `correlation_id` | Groups related operations | `req-92a1f4` |
| `data` | Business event payload | Order details |

The envelope should remain consistent across event types wherever practical.

### Event identity

Every event should have a stable identifier.

Consumers use this identifier to:
- Detect duplicate deliveries.
- Maintain idempotency records.
- Trace processing.
- Correlate failures.
- Support controlled replay.

Do not use a timestamp alone as an event identifier. Multiple events can be generated at the same timestamp, and timestamps do not provide reliable uniqueness.

A UUID or another globally unique identifier is a suitable choice.

### Event type

Use explicit event names that describe business occurrences.

Examples:

```text
order.created
order.confirmed
order.cancelled
payment.authorized
payment.failed
document.uploaded
document.processed
customer.updated
```

Avoid vague names such as:

```text
order.event
data.updated
notification
message
```

Event names should represent something that happened rather than a command that a consumer must execute.

For example:

- `payment.authorized` describes an occurrence.
- `authorize.payment` describes an instruction.

This distinction helps prevent event-driven systems from becoming tightly coupled command-dispatch systems.

### Schema version

The schema version identifies the contract used to interpret the event.

```json
{
  "event_id": "evt-1042",
  "event_type": "order.confirmed",
  "schema_version": 1,
  "data": {
    "order_id": "order-1042",
    "total_amount": "1499.00"
  }
}
```

Versioning allows producers and consumers to evolve independently.

A schema version should change when a modification changes the contract in a way that existing consumers may not safely interpret.

Do not increment the version for every internal implementation change. Version changes should represent contract evolution.

## Backward-Compatible Schema Evolution

SNS subscribers may not deploy simultaneously. A producer can publish a new schema while older consumers are still running.

Schema evolution must therefore account for deployment order and mixed consumer versions.

### Compatible changes

Generally safer changes include:
- Adding an optional field.
- Adding a field with a documented default.
- Expanding an enum only when consumers tolerate unknown values.
- Adding optional metadata without changing existing field meaning.

Example:

Version 1:

```json
{
  "event_id": "evt-1042",
  "event_type": "order.confirmed",
  "schema_version": 1,
  "data": {
    "order_id": "order-1042",
    "total_amount": "1499.00"
  }
}
```

Version 1 with an additional optional field:

```json
{
  "event_id": "evt-1043",
  "event_type": "order.confirmed",
  "schema_version": 1,
  "data": {
    "order_id": "order-1043",
    "total_amount": "1499.00",
    "currency": "INR"
  }
}
```

Existing consumers can continue processing the event if they ignore unknown fields.

### Breaking changes

Examples include:
- Removing an existing field.
- Renaming a field.
- Changing a field's type.
- Changing the meaning of an existing field.
- Making an optional field mandatory.
- Changing units or currency interpretation without an explicit contract change.

For example, changing `total_amount` from a decimal string to an integer representing paise is a breaking semantic change even though both representations are numeric.

### Schema evolution strategy

For breaking changes:

1. Define the new contract.
2. Introduce a new schema version or event type.
3. Update consumers to support the new contract.
4. Deploy compatible consumers before switching producers where possible.
5. Validate processing against both versions during migration.
6. Switch producers to the new version.
7. Monitor old-version traffic.
8. Retire the old contract only after all consumers and replay requirements are addressed.

```mermaid
flowchart TD
    A[Define New Event Contract] --> B[Deploy Consumers Supporting Old and New Versions]
    B --> C[Publish New Schema Version]
    C --> D[Monitor Consumer Processing]
    D --> E{Old Version Still Required?}
    E -->|Yes| F[Continue Compatibility Support]
    E -->|No| G[Retire Old Version]
```

## Schema Validation

Schema validation catches malformed events before they enter the distribution pipeline or reach business processing logic.

Validation should occur at appropriate boundaries:
- Before publishing.
- When receiving an event.
- Before applying business changes.
- During contract tests.

For JSON-based event contracts, JSON Schema is a practical option.

### Example JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": [
    "event_id",
    "event_type",
    "schema_version",
    "occurred_at",
    "producer",
    "data"
  ],
  "properties": {
    "event_id": {
      "type": "string",
      "minLength": 1
    },
    "event_type": {
      "type": "string",
      "const": "order.confirmed"
    },
    "schema_version": {
      "type": "integer",
      "const": 1
    },
    "occurred_at": {
      "type": "string",
      "format": "date-time"
    },
    "producer": {
      "type": "string",
      "minLength": 1
    },
    "correlation_id": {
      "type": "string"
    },
    "data": {
      "type": "object",
      "required": [
        "order_id",
        "total_amount",
        "currency"
      ],
      "properties": {
        "order_id": {
          "type": "string"
        },
        "total_amount": {
          "type": "string",
          "pattern": "^[0-9]+(\\.[0-9]{1,2})?$"
        },
        "currency": {
          "type": "string",
          "minLength": 3,
          "maxLength": 3
        }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

This schema deliberately defines a strict contract. If consumers must tolerate additional fields for forward compatibility, adjust `additionalProperties` accordingly.

JSON Schema validation does not automatically guarantee business validity. For example, it can validate that an amount is a decimal string, but application logic must still enforce domain rules such as non-negative amounts.

### Python validation with Pydantic

Pydantic can validate event structures in Python services.

```python
from datetime import datetime, timezone
from decimal import Decimal
from typing import Literal
from uuid import UUID

from pydantic import BaseModel, ConfigDict, Field, field_validator


class OrderConfirmedData(BaseModel):
    model_config = ConfigDict(extra="forbid")

    order_id: str = Field(min_length=1)
    total_amount: Decimal
    currency: str = Field(min_length=3, max_length=3)

    @field_validator("total_amount")
    @classmethod
    def validate_total_amount(cls, value: Decimal) -> Decimal:
        if value < 0:
            raise ValueError("total_amount cannot be negative")
        return value


class OrderConfirmedEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: UUID
    event_type: Literal["order.confirmed"]
    schema_version: Literal[1]
    occurred_at: datetime
    producer: str = Field(min_length=1)
    correlation_id: str | None = None
    data: OrderConfirmedData

    @field_validator("occurred_at")
    @classmethod
    def require_timezone(cls, value: datetime) -> datetime:
        if value.tzinfo is None or value.utcoffset() is None:
            raise ValueError("occurred_at must include a timezone")
        return value


def validate_event(payload: bytes) -> OrderConfirmedEvent:
    return OrderConfirmedEvent.model_validate_json(payload)
```

Use strict validation when the producer and consumer share a tightly controlled contract. For independently deployed consumers, explicitly decide whether unknown fields should be ignored or rejected.

A strict consumer can reject an otherwise compatible event merely because the producer added an optional field. Validation policy must match the schema evolution strategy.

## SNS Message Attributes and Event Metadata

SNS message attributes provide structured metadata outside the message body.

They are useful for:
- Subscription filtering.
- Event classification.
- Routing.
- Lightweight metadata inspection.
- Consumer-specific delivery selection.

Example attributes:

```python
MessageAttributes={
    "event_type": {
        "DataType": "String",
        "StringValue": "order.confirmed",
    },
    "schema_version": {
        "DataType": "Number",
        "StringValue": "1",
    },
    "priority": {
        "DataType": "String",
        "StringValue": "high",
    },
}
```

### Attributes versus body fields

| Consideration | Message attributes | Message body |
|---|---|---|
| Primary purpose | Routing and filtering metadata | Event contract and business data |
| Subscription filtering | Supported | Supported with body-scoped filtering |
| Nested structures | Limited attribute model | Supports JSON structures |
| Consumer processing | Available separately from body | Requires parsing |
| Business payload | Not recommended | Preferred |
| Schema validation | Application-level validation | JSON Schema or typed model validation |

Do not duplicate every field in both attributes and the body. If the same value is represented in two places, the producer must ensure consistency.

A common design is to keep `event_type` and `schema_version` in the body while duplicating selected stable routing fields as message attributes when subscription filtering requires them.

Message attributes have their own size and count constraints. Consult current SNS quotas before designing large metadata sets.

## Publishing Versioned Events with Boto3

A production publisher should serialize the event consistently, validate its size, publish structured metadata, and handle errors.

```python
import json
import logging
from typing import Any
from uuid import uuid4

import boto3
from botocore.exceptions import BotoCoreError, ClientError


logger = logging.getLogger(__name__)

sns = boto3.client("sns")

MAX_MESSAGE_SIZE = 256 * 1024


def publish_order_confirmed(
    topic_arn: str,
    order_id: str,
    total_amount: str,
    currency: str,
    correlation_id: str,
) -> str:
    event: dict[str, Any] = {
        "event_id": str(uuid4()),
        "event_type": "order.confirmed",
        "schema_version": 1,
        "occurred_at": "2026-11-26T10:30:00Z",
        "producer": "order-service",
        "correlation_id": correlation_id,
        "data": {
            "order_id": order_id,
            "total_amount": total_amount,
            "currency": currency,
        },
    }

    message = json.dumps(
        event,
        separators=(",", ":"),
        ensure_ascii=False,
    )

    message_size = len(message.encode("utf-8"))

    if message_size > MAX_MESSAGE_SIZE:
        raise ValueError(
            f"Event exceeds SNS message size limit: {message_size} bytes"
        )

    try:
        response = sns.publish(
            TopicArn=topic_arn,
            Message=message,
            MessageAttributes={
                "event_type": {
                    "DataType": "String",
                    "StringValue": event["event_type"],
                },
                "schema_version": {
                    "DataType": "Number",
                    "StringValue": str(event["schema_version"]),
                },
            },
        )

        return response["MessageId"]

    except (ClientError, BotoCoreError):
        logger.exception(
            "Failed to publish order confirmation event",
            extra={
                "order_id": order_id,
                "correlation_id": correlation_id,
            },
        )
        raise
```

The timestamp is illustrative; production code should generate it from the actual business-event occurrence time using an aware UTC datetime.

Important production considerations:

- Obtain the SNS topic ARN from configuration, not hardcoded source code.
- Use IAM roles rather than static AWS credentials.
- Do not log complete payloads if they contain sensitive data.
- Use a stable event ID across retries of the same logical event.
- Treat a publish timeout as potentially ambiguous: SNS may have accepted the message even if the publisher did not receive the response.
- Use an outbox when event publication must reliably follow a database transaction.

The example demonstrates serialization and publishing. It does not provide transactional guarantees or exactly-once delivery.

## Consumer-Side Event Processing

Consumers should validate the event before applying business changes.

A reliable processing sequence is:

1. Receive the message.
2. Parse and validate the envelope.
3. Check the event type and schema version.
4. Check whether the event has already been processed.
5. Execute the business operation.
6. Record successful processing.
7. Acknowledge or delete the message according to the subscription transport.

For SNS-to-SQS, the consumer deletes the SQS message only after successful processing.

### Idempotency with event identifiers

SNS Standard delivery can produce duplicate notifications. Consumers must not assume that every delivery represents a new business event.

A PostgreSQL table can maintain processed event identifiers:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    event_type VARCHAR(150) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The event record and business update should be committed in the same database transaction.

```python
from sqlalchemy import text
from sqlalchemy.orm import Session


def process_order_event(
    session: Session,
    event: OrderConfirmedEvent,
) -> bool:
    with session.begin():
        result = session.execute(
            text("""
                INSERT INTO processed_events (
                    event_id,
                    event_type
                )
                VALUES (
                    :event_id,
                    :event_type
                )
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
            """),
            {
                "event_id": event.event_id,
                "event_type": event.event_type,
            },
        )

        inserted = result.scalar_one_or_none()

        if inserted is None:
            return False

        session.execute(
            text("""
                UPDATE orders
                SET status = 'confirmed'
                WHERE order_id = :order_id
            """),
            {
                "order_id": event.data.order_id,
            },
        )

    return True
```

The unique constraint prevents concurrent duplicate processing from creating multiple business effects within this database transaction.

External API calls cannot be made atomic with this transaction. Use an additional outbox, idempotency key, or compensating workflow when external side effects are involved.

## Message Size and SNS-to-SQS Integration

When SNS delivers messages to SQS, consider the combined behavior of both services.

SNS message-size limits do not replace SQS message-size limits. SQS has its own maximum message size, and the integration must satisfy the constraints of both services.

The SNS envelope and raw message delivery setting also affect what the SQS consumer receives.

| Configuration | Consumer receives |
|---|---|
| Raw message delivery disabled | SNS notification envelope containing the published message |
| Raw message delivery enabled | Published message body without the SNS envelope |

Raw message delivery can simplify consumer parsing, but it changes the delivery contract. Consumers should be designed for the selected configuration.

For large payloads, keep the S3 reference in the event body regardless of raw delivery configuration.

## Security and Data Protection

Event messages can cross service and account boundaries. Treat message content as data exposed to every authorized subscriber.

### Data minimization

Publish only the information required by consumers.

Avoid placing the following directly in SNS messages unless there is a justified and controlled requirement:

- Passwords.
- Access tokens.
- API keys.
- Database credentials.
- Unnecessary personal information.
- Full payment instrument details.
- Sensitive documents.
- Internal infrastructure secrets.

Sensitive data should be stored in appropriately protected systems, with access granted only to services that need it.

### S3 object access

When publishing object references:
- Restrict S3 access using least-privilege IAM policies.
- Use bucket policies to enforce access boundaries.
- Enable encryption at rest.
- Consider SSE-KMS when key-level access control and auditability are required.
- Use TLS for data in transit.
- Avoid public object access.
- Validate bucket and key references before retrieval.
- Define lifecycle policies that preserve objects for the full processing and replay window.

### SNS encryption

SNS supports server-side encryption using AWS KMS.

Consider:
- KMS key ownership and rotation.
- Key policies for publishers and service principals.
- Subscriber access requirements.
- Cross-account permissions.
- Operational impact when KMS access is unavailable.
- Encryption requirements for downstream SQS queues and S3 objects.

Encryption at rest does not replace application-level data minimization or access control.

## Monitoring and Operational Considerations

Message size and schema quality should be observable in production.

Track metrics and logs that help identify malformed events, oversized payloads, and contract incompatibilities.

### Application-level metrics

| Metric | Purpose |
|---|---|
| `event_publish_success_total` | Successful publish operations |
| `event_publish_failure_total` | Publish failures |
| `event_payload_size_bytes` | Serialized payload size |
| `event_validation_failure_total` | Invalid event count |
| `event_schema_version_total` | Event volume by schema version |
| `event_duplicate_total` | Duplicate event processing attempts |
| `event_processing_failure_total` | Consumer processing failures |
| `event_processing_duration_seconds` | Consumer processing latency |
| `event_s3_retrieval_failure_total` | External payload retrieval failures |

Use histograms for payload size and processing latency where supported by the monitoring platform.

### SNS and SQS metrics

Monitor relevant AWS service metrics, including:

- SNS `NumberOfMessagesPublished`.
- SNS `NumberOfNotificationsDelivered`.
- SNS `NumberOfNotificationsFailed`.
- SQS `ApproximateNumberOfMessagesVisible`.
- SQS `ApproximateAgeOfOldestMessage`.
- SQS `ApproximateNumberOfMessagesNotVisible`.
- SQS dead-letter queue depth.

Metric availability and dimensions depend on the protocol and service configuration. AWS service metrics should be combined with application-level telemetry to identify schema and payload failures.

### Logging

Include:
- Event ID.
- Event type.
- Schema version.
- Producer.
- Correlation ID.
- SNS message ID where available.
- Consumer identity.
- Processing result.
- Failure category.

Avoid logging full event bodies by default. Payloads may contain sensitive business information.

## Testing Event Contracts

Event contracts should be tested independently of infrastructure deployment.

### Unit tests

Test:
- Required fields.
- Invalid event types.
- Unsupported schema versions.
- Invalid timestamps.
- Incorrect data types.
- Missing business identifiers.
- Unexpected fields according to the consumer's compatibility policy.
- Message-size boundaries.

Example:

```python
import pytest
from pydantic import ValidationError


def test_valid_order_event():
    payload = {
        "event_id": "8d7f1a2c-9c2d-4e10-8a3d-1a9d8b2f1001",
        "event_type": "order.confirmed",
        "schema_version": 1,
        "occurred_at": "2026-11-26T10:30:00Z",
        "producer": "order-service",
        "data": {
            "order_id": "order-1042",
            "total_amount": "1499.00",
            "currency": "INR",
        },
    }

    event = OrderConfirmedEvent.model_validate(payload)

    assert event.data.order_id == "order-1042"


def test_reject_unsupported_schema_version():
    payload = {
        "event_id": "8d7f1a2c-9c2d-4e10-8a3d-1a9d8b2f1001",
        "event_type": "order.confirmed",
        "schema_version": 2,
        "occurred_at": "2026-11-26T10:30:00Z",
        "producer": "order-service",
        "data": {
            "order_id": "order-1042",
            "total_amount": "1499.00",
            "currency": "INR",
        },
    }

    with pytest.raises(ValidationError):
        OrderConfirmedEvent.model_validate(payload)
```

### Integration tests

Validate:
- SNS topic publishing permissions.
- Subscription delivery.
- Message attributes and filter policies.
- Raw versus enveloped delivery.
- SQS message parsing.
- S3 object retrieval permissions.
- Duplicate event handling.
- Consumer behavior for unsupported schema versions.
- DLQ behavior for repeated processing failures.

### Contract testing

Maintain producer and consumer contract tests in CI/CD.

A producer change should not silently break existing consumers. Validate schema compatibility before deployment and test representative event payloads against consumer implementations.

For systems with many producers and consumers, a centralized schema registry or version-controlled schema repository can improve governance. SNS itself is a message distribution service, not a schema registry.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Publishing large binary payloads | Can exceed SNS message limits and increase delivery overhead | Store content in S3 and publish references |
| Measuring Python object size | In-memory size differs from serialized payload size | Measure UTF-8 serialized bytes |
| Publishing database models directly | Couples consumers to persistence implementation | Define explicit event contracts |
| Omitting event IDs | Makes duplicate detection difficult | Use stable unique event identifiers |
| Reusing timestamps as identifiers | Timestamps are not guaranteed to be unique | Use UUIDs or equivalent identifiers |
| Changing field types without versioning | Breaks existing consumers | Introduce a compatible schema migration |
| Removing fields immediately | Older consumers may still depend on them | Use staged deprecation |
| Treating SNS as a schema registry | SNS does not enforce application event contracts | Validate schemas in application code or a schema registry |
| Publishing before S3 upload completes | Consumers may receive references to unavailable objects | Confirm object upload before publishing |
| Using expiring URLs as durable references | Delayed consumers may be unable to retrieve data | Publish IAM-protected object references |
| Assuming successful publish means successful processing | SNS acceptance does not guarantee business completion | Monitor subscriber and consumer processing |
| Logging complete payloads | May expose sensitive data and increase log costs | Log identifiers and processing metadata |
| Assuming exactly-once processing | Duplicate delivery and ambiguous retries remain possible | Implement transactional idempotency |

## Production Design Checklist

### Message design
- [ ] Serialized messages are measured in bytes.
- [ ] Messages remain comfortably below the SNS maximum size.
- [ ] Large payloads are stored externally.
- [ ] Event envelopes use consistent metadata fields.
- [ ] Event IDs are stable across retries of the same logical event.
- [ ] Event names describe business occurrences.
- [ ] Message attributes are used selectively for routing.

### Schema governance
- [ ] Every event has an explicit schema version.
- [ ] Required and optional fields are documented.
- [ ] Field types and semantic meanings are stable.
- [ ] Consumers handle unknown fields according to an explicit policy.
- [ ] Breaking changes follow a staged migration strategy.
- [ ] Producer and consumer contracts are tested in CI/CD.

### Reliability
- [ ] Consumers validate messages before processing.
- [ ] Duplicate deliveries are handled idempotently.
- [ ] Business updates and idempotency records share a transaction where possible.
- [ ] S3 objects remain available for the required processing and replay period.
- [ ] Orphaned S3 objects can be identified and reconciled.
- [ ] Unsupported schema versions have a defined failure path.

### Security and operations
- [ ] SNS, SQS, and S3 permissions follow least privilege.
- [ ] Sensitive information is excluded from unnecessary event payloads.
- [ ] Encryption requirements are implemented.
- [ ] Payload sizes and validation failures are monitored.
- [ ] Event IDs and correlation IDs are included in logs.
- [ ] DLQ depth and message age are monitored.
- [ ] Replay procedures preserve idempotency.

## Key Takeaways

- SNS messages should contain compact, versioned event contracts rather than large database records or binary payloads.
- Measure the serialized UTF-8 message size in bytes and account for SNS's 256 KiB message limit.
- Store large payloads in S3 and publish durable object references with appropriate IAM permissions and retention controls.
- Use stable event IDs, explicit schema versions, backward-compatible evolution, and consumer-side validation.
- SNS delivery does not guarantee successful business processing; consumers must implement idempotency, monitoring, and controlled failure handling.