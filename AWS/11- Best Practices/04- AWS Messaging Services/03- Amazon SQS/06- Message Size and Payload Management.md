# 06- Message Size and Payload Management

## Overview

Amazon Simple Queue Service (Amazon SQS) allows distributed applications to exchange messages asynchronously without requiring producers and consumers to operate simultaneously.

Message size and payload design directly affect queue performance, network transfer, processing latency, memory consumption, cost, and reliability.

SQS supports messages up to **1 MiB (1,048,576 bytes)**. Applications that need to transfer larger documents, images, reports, or data exports should use an external storage system such as Amazon S3 and publish a reference through SQS.

A production-ready payload strategy should address:

- SQS message-size limits.
- Serialization and deserialization overhead.
- Payload structure and schema evolution.
- Large-object storage and retrieval.
- Message attributes and metadata.
- Sensitive information handling.
- Network and memory efficiency.
- Retry and replay behavior.
- Object lifecycle and retention.

The central design principle is to keep queue messages small, self-describing, and sufficient for the consumer to identify and process the intended work.

## SQS Message Size Limits

SQS imposes a maximum message size of 1 MiB.

The size limit applies to the message body and message attributes together. It is important to calculate the serialized payload size rather than relying on the size of the original Python object or source document.

For example, a Python dictionary may appear small in memory but become significantly larger after JSON serialization.

### Message size characteristics

| Property | Limit or consideration |
|---|---|
| Maximum message size | 1 MiB |
| Message body | Included in the message-size limit |
| Message attributes | Included in the message-size limit |
| Maximum message attributes | 10 |
| Large payload support | Use an external storage reference, commonly S3 |
| Batch operations | Up to 10 messages per batch, subject to batch size limits |

The maximum size of a `SendMessageBatch` request is also constrained by the aggregate message payload size. A batch must satisfy both the per-message and total batch size limits.

### Why message size matters

Large messages introduce several operational costs:

- More network bandwidth between producers, SQS, and consumers.
- Higher serialization and deserialization overhead.
- Increased memory pressure in worker processes.
- Longer message transfer and processing times.
- Greater risk of exceeding request limits.
- Potentially higher API request costs because SQS request pricing accounts for payload size in 64 KiB chunks.

For example, a message larger than 64 KiB can incur multiple request-size units even though it is submitted through one API call.

### Measuring serialized payload size

Always measure the actual serialized representation.

```python
import json


def calculate_message_size(payload: dict) -> int:
    serialized = json.dumps(
        payload,
        separators=(",", ":"),
        ensure_ascii=False,
    ).encode("utf-8")

    return len(serialized)
```

Example:

```python
event = {
    "event_id": "evt_12345",
    "event_type": "document.uploaded",
    "data": {
        "document_id": "doc_98765",
        "filename": "invoice.pdf",
    },
}

size_bytes = calculate_message_size(event)

print(f"Payload size: {size_bytes} bytes")
```

Using compact JSON separators avoids unnecessary whitespace, while UTF-8 encoding ensures the measurement reflects the actual transmitted bytes.

Do not calculate message size using `len(json.dumps(payload))` alone. That measures Python characters, not necessarily the number of UTF-8 bytes.

## Designing Efficient Message Payloads

A good SQS message should contain the information required to identify and process a unit of work without carrying unnecessary data.

Avoid treating the queue as a transport mechanism for entire database records, large API responses, or binary documents.

### Recommended event structure

```json
{
  "event_id": "evt_01JABC123XYZ",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "occurred_at": "2026-11-27T10:30:00Z",
  "producer": "document-service",
  "correlation_id": "req_01JABC123",
  "data": {
    "document_id": "doc_98765",
    "customer_id": "cus_12345",
    "storage_type": "s3",
    "bucket": "application-documents",
    "object_key": "documents/2026/11/doc_98765.pdf"
  }
}
```

### Payload field responsibilities

| Field | Purpose |
|---|---|
| `event_id` | Stable application-level identifier for idempotency |
| `event_type` | Identifies the business event or processing task |
| `schema_version` | Supports event contract evolution |
| `occurred_at` | Records when the event was created |
| `producer` | Identifies the originating service |
| `correlation_id` | Connects related operations across services |
| `data` | Contains event-specific information |

### Payload design recommendations

- Use explicit field names.
- Include stable business identifiers.
- Version event schemas.
- Avoid unnecessary nested structures.
- Avoid duplicating data already available through stable identifiers.
- Do not include complete ORM model representations.
- Avoid embedding large arrays or binary data.
- Include correlation and idempotency identifiers.
- Validate payloads before publishing.

A consumer should not need to understand the producer's internal database schema to process an event.

## Choosing Between Inline Payloads and External Storage

There are two common strategies for transferring data through SQS.

### Inline payload

The complete business payload is stored directly in the SQS message body.

```mermaid
flowchart LR
    A[Producer] --> B[SQS Queue]
    B --> C[Consumer]
    C --> D[Business Processing]
```

Use inline payloads when:

- The message is relatively small.
- The consumer needs the complete data immediately.
- The payload is self-contained.
- The data does not require separate object lifecycle management.

Advantages:

- Simple producer and consumer implementations.
- No additional storage retrieval request.
- Fewer infrastructure dependencies.
- Message and payload are delivered together.

Limitations:

- Restricted by the 1 MiB message-size limit.
- Larger payloads increase network transfer and processing overhead.
- Large messages increase worker memory consumption.
- Updating or retrieving the payload independently is difficult.

### External payload storage

The producer stores the large object in Amazon S3 and publishes an object reference through SQS.

```mermaid
flowchart TD
    A[Producer Service] --> B[S3 Bucket]
    A --> C[SQS Queue]
    C --> D[Consumer]
    D --> E[Retrieve Object from S3]
    E --> B
    E --> F[Process Document]
```

Use this approach for:

- PDF documents.
- Images and videos.
- Large JSON exports.
- Data-processing files.
- Reports.
- Machine-learning input datasets.
- Large batch-processing workloads.

Advantages:

- Small SQS messages.
- Independent object lifecycle management.
- Better handling of large files.
- Reduced message transfer overhead.
- Multiple consumers can retrieve the same object when authorized.

Limitations:

- Adds an S3 dependency.
- Requires separate IAM permissions.
- Introduces object availability and consistency considerations.
- Requires cleanup of unreferenced objects.
- Consumers must handle object retrieval failures.
- Object references must remain valid throughout the processing and replay window.

### Inline versus external storage comparison

| Consideration | Inline Payload | S3 Reference |
|---|---|---|
| Payload size | Suitable for small data | Suitable for large data |
| Consumer complexity | Lower | Higher |
| Network transfer | Through SQS | SQS reference followed by S3 retrieval |
| Storage lifecycle | Managed by queue retention | Managed separately in S3 |
| IAM permissions | SQS access | SQS and S3 access |
| Replay | Depends on queue retention | Possible while the referenced object remains available |
| Best use case | Small business events | Documents and large processing inputs |

For production systems, a hybrid strategy is often appropriate: keep identifiers and essential metadata in SQS while storing large payloads in S3.

## S3-Based Large Payload Architecture

The S3 reference pattern separates message delivery from large-object storage.

The producer uploads an object to S3 and sends a message containing the bucket and object key.

The consumer retrieves the message, downloads the object, and performs the required processing.

### End-to-end lifecycle

```mermaid
sequenceDiagram
    participant P as Producer
    participant S3 as Amazon S3
    participant Q as SQS Queue
    participant C as Consumer

    P->>S3: PutObject
    S3-->>P: Upload success
    P->>Q: SendMessage with object reference
    Q-->>P: MessageId
    C->>Q: ReceiveMessage
    Q-->>C: Message + ReceiptHandle
    C->>S3: GetObject
    S3-->>C: Object data
    C->>C: Process object
    C->>Q: DeleteMessage
```

The producer should publish the SQS message only after the object upload succeeds.

This prevents consumers from receiving references to objects that have not yet been stored successfully.

### Object reference structure

```json
{
  "event_id": "evt_01JABC123XYZ",
  "event_type": "document.uploaded",
  "schema_version": 1,
  "data": {
    "bucket": "application-documents",
    "object_key": "documents/2026/11/doc_98765.pdf",
    "version_id": "3Lg...example",
    "content_type": "application/pdf",
    "size_bytes": 5242880,
    "checksum_sha256": "example-checksum"
  }
}
```

Recommended reference fields:

| Field | Purpose |
|---|---|
| `bucket` | Identifies the S3 bucket |
| `object_key` | Identifies the object |
| `version_id` | Identifies a specific object version when versioning is enabled |
| `content_type` | Describes the object format |
| `size_bytes` | Supports validation and capacity planning |
| `checksum_sha256` | Supports integrity verification |

Use the object version ID when processing must reference an immutable version of the uploaded object.

Without versioning or another immutability strategy, an object can be overwritten after the message is published, potentially changing what a consumer retrieves.

## Python Implementation: Uploading Large Payloads to S3

The following example uploads a document to S3 and publishes its reference through SQS.

### Producer implementation

```python
import hashlib
import json
import logging
import os
import uuid

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

config = Config(
    connect_timeout=3,
    read_timeout=30,
    retries={
        "mode": "standard",
        "total_max_attempts": 4,
    },
)

s3 = boto3.client("s3", config=config)
sqs = boto3.client("sqs", config=config)

BUCKET_NAME = os.environ["DOCUMENT_BUCKET"]
QUEUE_URL = os.environ["DOCUMENT_QUEUE_URL"]


def publish_document(file_path: str, content_type: str) -> str:
    event_id = str(uuid.uuid4())
    object_key = f"documents/{event_id}/{os.path.basename(file_path)}"

    with open(file_path, "rb") as file:
        content = file.read()

    checksum = hashlib.sha256(content).hexdigest()

    s3_response = s3.put_object(
        Bucket=BUCKET_NAME,
        Key=object_key,
        Body=content,
        ContentType=content_type,
        Metadata={
            "event-id": event_id,
            "checksum-sha256": checksum,
        },
    )

    event = {
        "event_id": event_id,
        "event_type": "document.uploaded",
        "schema_version": 1,
        "data": {
            "bucket": BUCKET_NAME,
            "object_key": object_key,
            "version_id": s3_response.get("VersionId"),
            "content_type": content_type,
            "size_bytes": len(content),
            "checksum_sha256": checksum,
        },
    }

    sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(event),
    )

    logger.info(
        "Document reference published",
        extra={
            "event_id": event_id,
            "object_key": object_key,
        },
    )

    return event_id
```

This example reads the entire file into memory for checksum calculation and upload. For large files, use streaming or multipart upload approaches rather than loading the complete object into memory.

Production implementations should also consider:

- Unique object keys.
- S3 bucket versioning where required.
- Server-side encryption.
- Upload failure handling.
- Queue publication failure handling.
- Object cleanup and orphan detection.
- Durable upload and publication state.
- Content validation and malware scanning where appropriate.

### The dual-write problem

Uploading an object and publishing an SQS message are two independent operations.

Consider this sequence:

1. The producer uploads an object successfully.
2. The producer attempts to publish the SQS message.
3. The SQS operation fails.
4. The object remains in S3 without a corresponding queue message.

The reverse failure is also possible if an application publishes a reference before the object is available.

S3 and SQS do not share a distributed transaction.

For critical workflows, persist upload and publication state in a database or use an outbox-style workflow with reconciliation.

A typical state model might include:

| State | Meaning |
|---|---|
| `UPLOAD_PENDING` | Object upload has not completed |
| `UPLOADED` | Object exists and is ready for publication |
| `PUBLISH_PENDING` | Message publication needs to be attempted |
| `PUBLISHED` | SQS accepted the message |
| `FAILED` | Processing requires recovery or intervention |

The producer can retry publication using a stable event ID. Consumers must remain idempotent because the producer may not know whether a timed-out send operation was accepted.

## Python Consumer: Retrieving S3 Payloads

A consumer should validate the reference before accessing S3.

It should also avoid trusting arbitrary bucket names or object keys supplied by untrusted messages.

```python
import hashlib
import json
import logging
import os

import boto3

logger = logging.getLogger(__name__)

s3 = boto3.client("s3")

ALLOWED_BUCKET = os.environ["DOCUMENT_BUCKET"]


def retrieve_document(event: dict) -> bytes:
    data = event["data"]

    bucket = data["bucket"]
    object_key = data["object_key"]
    expected_checksum = data.get("checksum_sha256")

    if bucket != ALLOWED_BUCKET:
        raise ValueError("Unexpected S3 bucket")

    if not object_key.startswith("documents/"):
        raise ValueError("Unexpected object key")

    response = s3.get_object(
        Bucket=bucket,
        Key=object_key,
        VersionId=data.get("version_id"),
    )

    body = response["Body"]

    try:
        content = body.read()
    finally:
        body.close()

    if expected_checksum:
        actual_checksum = hashlib.sha256(content).hexdigest()

        if actual_checksum != expected_checksum:
            raise ValueError("Document checksum verification failed")

    return content


def process_message(message_body: str) -> None:
    event = json.loads(message_body)

    if event.get("event_type") != "document.uploaded":
        raise ValueError("Unsupported event type")

    document = retrieve_document(event)

    logger.info(
        "Document retrieved successfully",
        extra={
            "event_id": event["event_id"],
            "document_size": len(document),
        },
    )

    # Process the document using a bounded-memory workflow.
```

For large objects, avoid `body.read()` when it would load the entire object into memory.

Instead, stream the response to a temporary file or process it incrementally.

Example:

```python
import tempfile

import boto3

s3 = boto3.client("s3")


def download_to_temporary_file(
    bucket: str,
    object_key: str,
) -> str:
    temporary_file = tempfile.NamedTemporaryFile(
        prefix="sqs-document-",
        suffix=".bin",
        delete=False,
    )

    temporary_file.close()

    s3.download_file(
        bucket,
        object_key,
        temporary_file.name,
    )

    return temporary_file.name
```

The caller must remove temporary files after processing and implement cleanup for files left behind after unexpected worker termination.

## Payload Compression

Compression reduces the number of bytes transferred and stored, but introduces CPU overhead and decompression complexity.

It can be useful for:

- Large JSON documents.
- Repetitive text payloads.
- Structured exports.
- Data with significant compression potential.

It is generally less useful for already-compressed formats such as JPEG, PNG, ZIP, and many PDF files.

### Compression trade-offs

| Factor | Benefit | Cost |
|---|---|---|
| Network transfer | Smaller payloads | Compression and decompression overhead |
| Queue message size | May fit within the SQS limit | Still subject to the 1 MiB limit |
| CPU usage | Reduced transfer volume | More CPU consumption |
| Latency | Can improve transfer time | Can increase processing time |
| Memory | Potentially lower transfer volume | Compression libraries may buffer data |

For small messages, compression may add unnecessary complexity.

For large payloads, S3 is generally preferable to compressing data simply to fit inside an SQS message.

### Python compression example

```python
import gzip
import json


def serialize_compressed(payload: dict) -> bytes:
    serialized = json.dumps(
        payload,
        separators=(",", ":"),
    ).encode("utf-8")

    return gzip.compress(serialized)
```

If compressed content is stored in an SQS message, define an explicit payload encoding contract.

For example:

```json
{
  "payload_encoding": "gzip",
  "payload_format": "json",
  "schema_version": 1
}
```

The consumer must know how to decompress and validate the payload.

Compression does not remove the SQS message-size limit.

## Serialization and Deserialization

Serialization converts application data into a transferable representation.

Common formats include:

| Format | Characteristics | Typical use |
|---|---|---|
| JSON | Human-readable and widely supported | General application events |
| Protobuf | Compact binary format with schema support | Service-to-service contracts |
| MessagePack | Compact binary serialization | Space-efficient application payloads |
| Avro | Schema-oriented serialization | Data pipelines and event ecosystems |

SQS message bodies are represented as strings. Binary formats therefore need an explicit encoding strategy, commonly Base64, or an external object-storage reference.

Base64 increases payload size by approximately one-third before considering any additional envelope overhead.

For JSON-based backend systems, JSON is often the simplest default because it is portable and easy to inspect.

### Schema validation

Use a schema validation layer before publishing or processing messages.

Example with Pydantic:

```python
from datetime import datetime
from typing import Any
from pydantic import BaseModel, ConfigDict, Field


class DocumentEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    event_id: str
    event_type: str
    schema_version: int = Field(ge=1)
    occurred_at: datetime
    data: dict[str, Any]
```

Validation helps detect malformed messages before business processing begins.

For long-lived event contracts:

- Define compatibility rules.
- Keep schema versions explicit.
- Prefer additive optional fields.
- Avoid changing field meanings silently.
- Test old and new consumer versions against representative messages.

## Message Attributes and Metadata

SQS message attributes allow additional structured metadata to be sent separately from the message body.

They are useful for metadata such as:

- Event type.
- Producer name.
- Processing category.
- Tenant identifier.
- Environment.

Example:

```python
sqs.send_message(
    QueueUrl=QUEUE_URL,
    MessageBody=json.dumps(event),
    MessageAttributes={
        "event_type": {
            "DataType": "String",
            "StringValue": "document.uploaded",
        },
        "producer": {
            "DataType": "String",
            "StringValue": "document-service",
        },
    },
)
```

Use message attributes for metadata that benefits from separate access or filtering.

Do not move essential business information exclusively into message attributes. Consumers should be able to understand the event contract from the message body.

Remember that message attributes count toward the SQS message-size limit.

## Security and Payload Protection

Payload management is also a security concern.

Queue messages and external objects may contain sensitive business information, personal data, or confidential documents.

### Recommended controls

- Enable SQS server-side encryption where required.
- Use S3 server-side encryption.
- Restrict S3 bucket access through IAM and bucket policies.
- Use least-privilege producer and consumer roles.
- Avoid public S3 object access.
- Avoid embedding credentials in messages.
- Validate bucket names and object keys.
- Apply appropriate data retention and deletion policies.
- Restrict access to DLQs and diagnostic systems.
- Avoid logging complete message bodies or sensitive documents.

### S3 object authorization

A consumer should retrieve objects using its IAM role.

The event should contain a bucket and object key, not long-lived credentials.

Presigned URLs may be appropriate for specific external access scenarios, but they are bearer tokens and should be treated as sensitive data.

For internal backend consumers, IAM-based S3 access is generally easier to govern and audit.

### Encryption considerations

SQS and S3 encryption are independent.

Encrypting an SQS queue does not automatically encrypt the S3 object referenced by a message.

Apply encryption policies to both storage systems according to the data classification requirements.

## Payload Lifecycle and Retention

When a queue message references an S3 object, the object lifecycle must be coordinated with the message lifecycle.

A common failure occurs when an S3 lifecycle policy deletes an object while its corresponding SQS message is still waiting for processing.

For example:

1. A producer uploads a document.
2. The producer publishes its S3 reference.
3. The consumer remains unavailable for several days.
4. An S3 lifecycle rule deletes the object.
5. The consumer receives the message but cannot retrieve the document.

The message is technically available, but the business operation cannot complete.

### Retention alignment

| Resource | Retention consideration |
|---|---|
| SQS queue | Must cover the expected processing and recovery window |
| SQS DLQ | Must allow sufficient time for investigation and replay |
| S3 object | Must remain available for pending processing and replay |
| Database metadata | Must preserve the relationship between event and object |
| Audit records | Must satisfy business and regulatory retention requirements |

For Standard queues, messages moved to a DLQ retain their original enqueue timestamp for expiration calculations. For FIFO queues, the enqueue timestamp resets when a message moves to the DLQ.

Design S3 lifecycle policies with these behaviors in mind.

### Orphaned object cleanup

Objects may remain in S3 when:

- Upload succeeds but message publication fails.
- A producer crashes between upload and publication.
- A workflow is cancelled.
- A consumer permanently rejects the message.
- A message expires before processing.

Use a reconciliation process to identify objects that are not associated with an active business record or completed workflow.

Do not delete objects solely because they are old. Check publication state, processing state, replay requirements, and retention obligations first.

## Performance and Memory Optimization

Large payloads can create memory pressure in Python workers and containerized environments.

Consider the following processing patterns:

| Pattern | Memory behavior | Suitable use |
|---|---|---|
| `response["Body"].read()` | Loads the complete object into memory | Small objects |
| Stream to temporary file | Uses disk instead of retaining the complete object in memory | Large files |
| Incremental stream processing | Processes chunks progressively | Large data pipelines |
| S3 reference in SQS | Keeps queue messages small | Large-object workflows |

### Avoid unbounded memory usage

A worker that receives 10 messages and loads a 100 MiB object for each message could require approximately 1 GiB of raw payload memory, excluding Python objects, buffers, and processing overhead.

Use:

- Bounded worker concurrency.
- Streaming downloads.
- Temporary-file processing.
- Explicit payload-size validation.
- Container memory limits.
- Backpressure against downstream systems.

### Batch processing

SQS supports batch APIs for sending, receiving, and deleting up to 10 messages per request.

Batching reduces API request overhead, but it does not reduce the amount of payload data that must be transferred or processed.

For large-object workloads:

- Batch message retrieval where appropriate.
- Keep object processing concurrency bounded.
- Avoid downloading many large objects simultaneously.
- Handle individual batch-entry failures.
- Delete each message only after its corresponding work is complete.

## Monitoring and Operational Visibility

Payload management requires monitoring both SQS and S3 behavior.

### SQS metrics

| Metric | Operational significance |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Detects available message backlog |
| `ApproximateNumberOfMessagesNotVisible` | Indicates messages currently in flight |
| `ApproximateAgeOfOldestMessage` | Identifies delayed processing |
| `NumberOfMessagesSent` | Measures producer activity |
| `NumberOfMessagesReceived` | Measures consumer retrieval activity |
| `NumberOfMessagesDeleted` | Indicates message deletion activity |

### Application-level metrics

Track:

- Payload size distribution.
- Messages rejected for exceeding size limits.
- Serialization and deserialization failures.
- S3 upload failures.
- S3 retrieval failures.
- Object checksum mismatches.
- Object download duration.
- Processing duration by payload size.
- Orphaned object count.
- Temporary-file cleanup failures.

### Structured logging

Log identifiers and metadata rather than complete payloads.

Example:

```python
logger.info(
    "Processing document event",
    extra={
        "event_id": event["event_id"],
        "document_id": event["data"]["document_id"],
        "object_key": event["data"]["object_key"],
        "payload_size_bytes": event["data"]["size_bytes"],
    },
)
```

This provides useful operational context without exposing document contents or sensitive business information.

## Common Payload Management Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Sending complete files through SQS | Exceeds message-size limits or creates excessive overhead | Store files in S3 and publish references |
| Measuring Python character count instead of UTF-8 bytes | Incorrect payload-size validation | Measure serialized bytes |
| Ignoring message attributes in size calculations | Unexpected message-size failures | Include attributes in size budgeting |
| Reading large S3 objects fully into memory | Worker memory exhaustion | Stream or download to temporary storage |
| Publishing before S3 upload completes | Consumers receive invalid references | Publish only after successful upload |
| Using mutable object keys without versioning | Consumer may retrieve different content | Use immutable keys or object version IDs |
| Deleting S3 objects too early | Pending messages become unprocessable | Align object retention with processing and replay windows |
| Assuming SQS and S3 share a transaction | Orphaned objects or missing messages | Use durable workflow state and reconciliation |
| Embedding presigned URLs unnecessarily | Exposes bearer tokens and creates expiration dependencies | Prefer IAM-based access for internal consumers |
| Compressing already-compressed files | Adds CPU overhead with little size reduction | Evaluate compression effectiveness |
| Logging complete payloads | Exposes sensitive data and increases log volume | Log identifiers and metadata |
| Ignoring schema versions | Consumers break after producer changes | Use versioned contracts and compatibility tests |

## Production Readiness Checklist

### Message design

- [ ] Message body stays within the SQS 1 MiB limit.
- [ ] Serialized payload size is measured in bytes.
- [ ] Message attributes are included in size calculations.
- [ ] Payloads use documented schemas.
- [ ] Event identifiers are stable and suitable for idempotency.
- [ ] Large objects are stored outside SQS.
- [ ] Messages contain only required metadata and business identifiers.

### S3 integration

- [ ] Objects are uploaded before references are published.
- [ ] Object keys are unique or immutable.
- [ ] Version IDs are included when object versioning is required.
- [ ] Consumers validate bucket and key references.
- [ ] S3 access uses least-privilege IAM permissions.
- [ ] Object checksums are validated where required.
- [ ] Lifecycle rules preserve objects throughout processing and replay windows.
- [ ] Orphaned-object reconciliation is implemented.

### Performance and reliability

- [ ] Large objects are streamed or processed through temporary storage.
- [ ] Worker concurrency is bounded.
- [ ] Payload size and processing latency are monitored.
- [ ] Upload and publication failures have recovery procedures.
- [ ] Consumers handle duplicate messages safely.
- [ ] Message deletion occurs only after durable processing.
- [ ] DLQ replay preserves access to referenced objects.

### Security and operations

- [ ] SQS and S3 encryption requirements are implemented.
- [ ] Sensitive payloads are not written to application logs.
- [ ] Queue and bucket policies restrict access.
- [ ] Object retention meets business and compliance requirements.
- [ ] Payload-size failures and S3 retrieval failures are monitored.
- [ ] Infrastructure and lifecycle policies are managed through IaC.
- [ ] Recovery and reconciliation procedures are documented and tested.

## Key Takeaways

- SQS supports messages up to 1 MiB, including the message body and attributes; measure the actual serialized UTF-8 payload size.
- Keep queue messages small, self-describing, and versioned; use Amazon S3 for documents, binary files, and large processing inputs.
- Publish S3 references only after successful uploads, and use immutable object keys or version IDs when consumers must retrieve specific content.
- Align S3 object retention with SQS processing, DLQ recovery, and replay requirements to prevent messages from referencing deleted objects.
- Production payload management requires bounded memory usage, checksum validation, least-privilege access, structured monitoring, and reconciliation for failed or orphaned workflows.