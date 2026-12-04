# README

## Overview

This folder contains a hands-on implementation of an event-driven fan-out architecture using Amazon Simple Notification Service (SNS) and Amazon Simple Queue Service (SQS).

The lab demonstrates how a single business event can be published to an SNS topic and independently delivered to multiple SQS queues. Each queue represents a separate downstream processing workflow.

The implementation uses an order-processing scenario:

- The producer publishes an `OrderCreated` event.
- SNS distributes the event to multiple SQS subscriptions.
- The inventory consumer processes stock reservations.
- The notification consumer handles customer notifications.
- The analytics consumer records business events.

This architecture decouples the producer from downstream services and allows each consumer to scale, fail, and recover independently.

## Architecture

```mermaid
flowchart TD
    A[Python Order Producer] --> B[SNS Topic: orders-events]

    B --> C[SQS: inventory-queue]
    B --> D[SQS: notification-queue]
    B --> E[SQS: analytics-queue]

    C --> F[Inventory Consumer]
    D --> G[Notification Consumer]
    E --> H[Analytics Consumer]

    F --> I[Inventory Database]
    G --> J[Email / SMS Provider]
    H --> K[Analytics Storage]

    C -.-> L[Inventory DLQ]
    D -.-> M[Notification DLQ]
    E -.-> N[Analytics DLQ]
```

### Architecture Components

| Component | Responsibility |
|---|---|
| SNS topic | Distributes published events to multiple subscribers |
| Inventory queue | Buffers events for inventory processing |
| Notification queue | Buffers events for notification processing |
| Analytics queue | Buffers events for analytics processing |
| Inventory consumer | Processes inventory-related business operations |
| Notification consumer | Handles customer notification workflows |
| Analytics consumer | Processes events for analytics |
| Dead-letter queues | Isolate messages that repeatedly fail processing |

Each SQS queue receives an independent copy of the published event. A failure in one consumer does not prevent other consumers from processing their copies.

## Project Structure

| File | Topic | Description |
|---|---|---|
| [01- SNS and SQS Fan-Out Hands-On Lab.md](./01-%20SNS%20and%20SQS%20Fan-Out%20Hands-On%20Lab.md) | Fan-Out Lab | End-to-end SNS-to-SQS fan-out lab: topic creation, queue subscriptions, resource policies, event publishing, independent consumers, DLQs, filtering, monitoring, and cleanup. |
| [02- Creating Topics and Subscriptions.md](./02-%20Creating%20Topics%20and%20Subscriptions.md) | Topics and Subscriptions | Create SNS topics, configure subscriptions across protocols, manage subscription lifecycle, and set resource policies. |
| [03- Publishing and Receiving Messages.md](./03-%20Publishing%20and%20Receiving%20Messages.md) | Publishing and Receiving | Publish messages to topics, receive notifications in subscribers, and validate end-to-end delivery. |
| [04- Configuring Message Filtering.md](./04-%20Configuring%20Message%20Filtering.md) | Message Filtering | Configure subscription filter policies, test attribute-based routing, and troubleshoot unexpected filtering. |
| [05- Configuring FIFO Topics.md](./05-%20Configuring%20FIFO%20Topics.md) | FIFO Topics | Create and configure FIFO topics, set message groups, manage deduplication IDs, and validate ordered delivery. |
| [06- Enabling Server-Side Encryption.md](./06-%20Enabling%20Server-Side%20Encryption.md) | Server-Side Encryption | Enable SSE on SNS topics, configure KMS keys, test encryption permissions, and validate secure message delivery. |
| [07- Monitoring SNS with CloudWatch.md](./07-%20Monitoring%20SNS%20with%20CloudWatch.md) | CloudWatch Monitoring | SNS CloudWatch metrics, delivery failure monitoring, subscription DLQ depth, dashboards, and alarms. |
| [08- Python Integration with Boto3.md](./08-%20Python%20Integration%20with%20Boto3.md) | Python and Boto3 | Implement Python producers and consumers using Boto3, parse SNS notification envelopes, and handle delivery reliably. |
| [09- Validation and Resource Cleanup.md](./09-%20Validation%20and%20Resource%20Cleanup.md) | Validation and Cleanup | Validate end-to-end SNS delivery, verify CloudTrail audit records, and perform dependency-aware resource cleanup. |

## Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Publish-subscribe messaging | SNS topic receives order events |
| Fan-out delivery | One event is distributed to three SQS queues |
| Message buffering | Each consumer processes its own queue |
| Service decoupling | Producer does not communicate directly with consumers |
| Independent scaling | Consumers operate separately |
| Failure isolation | One consumer can fail without blocking others |
| Retry handling | SQS visibility timeout controls message redelivery |
| Dead-letter queues | Repeatedly failing messages are isolated |
| Message filtering | SNS subscription filters control event distribution |
| Idempotency | Consumers must tolerate duplicate delivery |

## Technology Stack

| Technology | Purpose |
|---|---|
| Amazon SNS | Event distribution |
| Amazon SQS | Message buffering and asynchronous delivery |
| AWS CLI | Resource provisioning and diagnostics |
| Python | Producer and consumer implementation |
| Boto3 | AWS SDK integration |
| CloudWatch | Monitoring and operational visibility |
| IAM | Identity and access management |

## Execution Flow

```mermaid
sequenceDiagram
    participant P as Python Producer
    participant SNS as SNS Topic
    participant IQ as Inventory Queue
    participant NQ as Notification Queue
    participant AQ as Analytics Queue
    participant IC as Inventory Consumer
    participant NC as Notification Consumer
    participant AC as Analytics Consumer

    P->>SNS: Publish OrderCreated
    SNS->>IQ: Deliver message
    SNS->>NQ: Deliver message
    SNS->>AQ: Deliver message

    IC->>IQ: Receive and process
    NC->>NQ: Receive and process
    AC->>AQ: Receive and process

    IC->>IQ: Delete after success
    NC->>NQ: Delete after success
    AC->>AQ: Delete after success
```

## Important Engineering Considerations

The lab demonstrates the fundamental fan-out pattern. Production implementations should additionally address:

- **Idempotency:** Standard SNS and SQS delivery can produce duplicates. Consumers must prevent repeated business operations.
- **Transactional outbox:** Coordinate database transactions and event publication to avoid losing events between a database commit and SNS publication.
- **Message schema versioning:** Include event identifiers, event types, and schema versions in business payloads.
- **Least-privilege IAM:** Separate producer and consumer roles and restrict queue access to required actions.
- **Failure handling:** Configure independent DLQs and bounded retry policies for each consumer.
- **Observability:** Monitor SNS delivery, SQS backlog, consumer failures, and application-level processing independently.
- **Scalability:** Scale consumers according to their individual queue workloads.
- **Security:** Protect message contents, queue policies, encryption keys, and DLQ access.

## Key Takeaways

- SNS and SQS fan-out enables one event to trigger multiple independent backend workflows.
- Separate SQS queues provide independent buffering, scaling, and failure isolation.
- SNS-to-SQS delivery requires explicit queue resource policies authorizing the SNS topic.
- Reliable consumers require idempotency, controlled retries, and dead-letter queue handling.
- Production event-driven systems should include least-privilege IAM, monitoring, schema versioning, and reliable event publication.