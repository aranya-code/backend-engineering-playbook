# README

## Overview

This directory contains hands-on implementations of Amazon Simple Queue Service (Amazon SQS) for backend messaging workflows. It focuses on building reliable producers and consumers using Python and Boto3, integrating SQS with PostgreSQL-backed processing, and applying production patterns for message delivery, retries, idempotency, and failure isolation.

The implementations demonstrate how to use SQS as an asynchronous communication layer between backend services without requiring producers and consumers to be available at the same time.

## Directory Structure

| File | Topic | Description |
|---|---|---|
| [01- Amazon SQS Hands-On Lab.md](./01-%20Amazon%20SQS%20Hands-On%20Lab.md) | Hands-On Lab | End-to-end SQS lab: queue creation, message send/receive, visibility timeout, DLQ configuration, encryption, monitoring, Python integration, and resource cleanup. |
| [02- Creating Standard and FIFO Queues.md](./02-%20Creating%20Standard%20and%20FIFO%20Queues.md) | Creating Queues | Create Standard and FIFO queues, configure queue attributes, and understand queue-type selection. |
| [03- Sending and Receiving Messages.md](./03-%20Sending%20and%20Receiving%20Messages.md) | Sending and Receiving | Send and receive messages using AWS CLI and Boto3, work with batch operations and message attributes. |
| [04- Configuring Long Polling and Visibility Timeout.md](./04-%20Configuring%20Long%20Polling%20and%20Visibility%20Timeout.md) | Long Polling and Visibility Timeout | Configure long polling to reduce empty receives and tune visibility timeout for consumer processing duration. |
| [05- Creating and Configuring a Dead Letter Queue.md](./05-%20Creating%20and%20Configuring%20a%20Dead%20Letter%20Queue.md) | Dead Letter Queues | Create DLQs, configure redrive policies, test message routing on repeated failure, and manage DLQ recovery. |
| [06- Enabling Server-Side Encryption.md](./06-%20Enabling%20Server-Side%20Encryption.md) | Server-Side Encryption | Enable SSE on SQS queues, configure KMS keys, test encryption permissions, and validate secure message delivery. |
| [07- Monitoring Queue Health with CloudWatch.md](./07-%20Monitoring%20Queue%20Health%20with%20CloudWatch.md) | CloudWatch Monitoring | SQS CloudWatch metrics, queue backlog monitoring, oldest-message age alarms, and DLQ depth dashboards. |
| [08- Python Producer and Consumer Implementation.md](./08-%20Python%20Producer%20and%20Consumer%20Implementation.md) | Python Integration | Implement SQS producer and consumer using Python and Boto3 with long polling, visibility timeouts, batch operations, PostgreSQL-backed idempotent processing, DLQ configuration, and the transactional outbox pattern. |
| [09- Validation and Resource Cleanup.md](./09-%20Validation%20and%20Resource%20Cleanup.md) | Validation and Cleanup | Validate end-to-end SQS message processing, verify CloudTrail audit records, and perform dependency-aware resource cleanup. |

## Architecture Overview

The implementation follows a producer–queue–consumer architecture.

```mermaid
flowchart LR
    API["Backend API<br/>(FastAPI / Django)"]
    Producer["Python SQS Producer"]
    Queue["Amazon SQS Queue"]
    Consumer["Python SQS Consumer"]
    DB[("PostgreSQL")]
    DLQ["Dead-Letter Queue"]

    API --> Producer
    Producer -->|SendMessage| Queue
    Queue -->|ReceiveMessage| Consumer
    Consumer -->|Transactional processing| DB
    Consumer -->|DeleteMessage after success| Queue
    Queue -.->|Repeated processing failures| DLQ
```

### Message Processing Lifecycle

1. A backend service creates a message representing an asynchronous business operation.
2. The producer publishes the message using `SendMessage`.
3. SQS stores the message and makes it available for consumption.
4. A consumer receives the message using `ReceiveMessage`.
5. SQS temporarily hides the received message using its visibility timeout.
6. The consumer validates and processes the message.
7. After successful processing, the consumer deletes the message using its receipt handle.
8. If processing repeatedly fails, the message can be moved to a configured dead-letter queue.

## Key Engineering Concepts

| Concept | Engineering purpose |
|---|---|
| Producer | Publishes messages without waiting for downstream processing. |
| Consumer | Processes messages independently from the producer. |
| Long polling | Reduces empty receives and unnecessary API requests. |
| Visibility timeout | Prevents concurrent consumers from processing the same message under normal conditions. |
| Message attributes | Carry metadata used for routing, filtering, and processing decisions. |
| Batch operations | Reduce API request overhead for suitable workloads. |
| Idempotency | Prevents duplicate message delivery from producing duplicate business effects. |
| Dead-letter queue | Isolates messages that repeatedly fail processing. |
| Transactional outbox | Coordinates database changes and asynchronous event publication. |

## Implementation Scope

### Python Producer

The producer implementation demonstrates:

- Configuring Boto3 clients using the AWS credential provider chain.
- Publishing messages with `send_message`.
- Serializing application events into JSON.
- Adding message attributes.
- Handling AWS API errors.
- Separating message construction from transport logic.
- Avoiding hardcoded AWS credentials.

### Python Consumer

The consumer implementation demonstrates:

- Receiving messages with `receive_message`.
- Configuring long polling.
- Processing messages before deletion.
- Using receipt handles correctly.
- Configuring visibility timeouts.
- Handling malformed messages and processing failures.
- Using batch receive and delete operations.
- Reading message system attributes.

### Database-Backed Idempotent Processing

The implementation demonstrates how to combine SQS processing with PostgreSQL transactions.

A typical processing flow is:

```text
Receive SQS message
        |
        v
Validate message
        |
        v
Begin database transaction
        |
        v
Check idempotency key
        |
        +---- Already processed ----> Commit / no-op
        |
        v
Apply business changes
        |
        v
Record processed event
        |
        v
Commit transaction
        |
        v
Delete SQS message
```

The database transaction ensures that the business operation and its idempotency record are committed together. SQS message deletion occurs only after successful processing.

## Reliability and Failure Handling

SQS standard queues provide at-least-once delivery. A message can therefore be delivered more than once, even when the consumer previously processed it successfully.

Production consumers must be designed around this delivery model.

| Failure scenario | Recommended handling |
|---|---|
| Temporary database failure | Retry processing with appropriate backoff and visibility timeout. |
| Consumer crashes | Allow the message to become visible again after the visibility timeout. |
| Duplicate delivery | Use a stable application-level idempotency key. |
| Invalid message payload | Apply a poison-message policy and allow controlled DLQ isolation. |
| Repeated processing failure | Configure a redrive policy with an appropriate `maxReceiveCount`. |
| Long-running processing | Extend visibility using `ChangeMessageVisibility` when necessary. |
| Partial batch failure | Retry only failed entries rather than treating the entire batch as successful. |

A successful `SendMessage` call confirms that SQS accepted the message. It does not confirm that a consumer processed the message or completed the associated business operation.

## Production Considerations

### Message Processing

- Keep message payloads versioned and backward-compatible.
- Use stable event IDs for deduplication and tracing.
- Validate messages before executing business operations.
- Delete messages only after the required business transaction commits.
- Avoid performing long-running operations without accounting for visibility timeout expiry.
- Keep message payloads within SQS size limits. Store large payloads in S3 and send references when necessary.

### Scalability

- Scale consumers according to queue backlog and processing throughput.
- Use long polling to reduce unnecessary receive requests.
- Tune batch sizes based on processing cost and failure behavior.
- Monitor visible, in-flight, and delayed messages.
- Avoid excessive consumer concurrency that overloads downstream databases or APIs.

### Security

- Use separate IAM permissions for producers and consumers.
- Restrict producer access to required queues.
- Restrict consumer access to receive, delete, and visibility operations.
- Use encryption at rest where required.
- Protect sensitive information in message bodies and logs.
- Use TLS for service communication.

### Monitoring

Monitor the following CloudWatch metrics:

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Tracks messages waiting to be processed. |
| `ApproximateNumberOfMessagesNotVisible` | Tracks messages currently in flight. |
| `ApproximateAgeOfOldestMessage` | Identifies processing delays and backlog growth. |
| `NumberOfMessagesSent` | Tracks producer activity. |
| `NumberOfMessagesReceived` | Tracks consumer receive activity. |
| `NumberOfMessagesDeleted` | Tracks successful message deletion activity. |
| `NumberOfMessagesSent` (DLQ) | Helps identify messages moved into a dead-letter queue. |

Queue metrics are approximate and should be interpreted alongside application-level processing metrics, structured logs, and distributed traces.

## Important Engineering Rules

- Treat SQS standard delivery as at-least-once, not exactly-once business processing.
- Use the receipt handle returned by the current receive operation when deleting a message.
- Do not assume a message is processed merely because it was received.
- Ensure the visibility timeout is appropriate for the processing duration.
- Make database-backed consumers idempotent.
- Configure DLQs and redrive policies for workloads that require poison-message isolation.
- Account for partial failures in batch APIs.
- Use the transactional outbox pattern when database updates and event publication must remain consistent.
- Test duplicate delivery, consumer crashes, database outages, and DLQ behavior before production deployment.

## Key Takeaways

- Amazon SQS decouples backend services and enables asynchronous, independently scalable processing.
- Standard queues provide at-least-once delivery, so consumers must support duplicate messages through idempotent processing.
- Message deletion must happen only after successful business processing and durable state changes.
- Visibility timeouts, long polling, batch operations, and DLQs must be configured according to workload behavior.
- Production reliability requires application-level monitoring, least-privilege IAM, and explicit failure-handling strategies.