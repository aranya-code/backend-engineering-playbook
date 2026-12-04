# README

## Overview

Amazon Simple Notification Service (Amazon SNS) is a fully managed publish-subscribe messaging service used to distribute events and notifications from publishers to multiple subscribers.

SNS enables asynchronous communication between backend services by separating event producers from event consumers. Publishers send messages to topics, and SNS distributes those messages to configured subscriptions.

This directory contains production-oriented best practices for designing, implementing, securing, operating, and maintaining SNS-based messaging architectures.

SNS is particularly useful in microservices environments where multiple independent services need to react to the same business event without introducing direct synchronous dependencies.

## Documentation Index

| File | Topic | Description |
|---|---|---|
| [01- Topic and Subscription Design.md](./01-%20Topic%20and%20Subscription%20Design.md) | Topic and Subscription Design | Understand SNS topics, subscription protocols, Standard and FIFO topics, topic boundaries, and subscription architecture. |
| [02- Publisher and Subscriber Decoupling.md](./02-%20Publisher%20and%20Subscriber%20Decoupling.md) | Publisher and Subscriber Decoupling | Design asynchronous service communication, independent consumers, event contracts, transactional outbox integration, and failure isolation. |
| [03- Message Filtering Best Practices.md](./03-%20Message%20Filtering%20Best%20Practices.md) | Message Filtering | Configure subscription filter policies, route events efficiently, and avoid filtering-related delivery mistakes. |
| [04- Delivery Reliability and Retry Strategies.md](./04-%20Delivery%20Reliability%20and%20Retry%20Strategies.md) | Delivery Reliability | Understand SNS delivery semantics, endpoint-specific retries, delivery failures, and subscription dead-letter queues. |
| [05- Message Size and Event Schema Design.md](./05-%20Message%20Size%20and%20Event%20Schema%20Design.md) | Message Size and Event Schema Design | Design versioned event contracts, handle SNS message-size limits, and publish large payloads through external storage references. |
| [06- Idempotent Subscribers and Dead Letter Queues.md](./06-%20Idempotent%20Subscribers%20and%20Dead%20Letter%20Queues.md) | Idempotency and DLQs | Implement duplicate-safe consumers, durable idempotency, dead-letter handling, and controlled message replay. |
| [07- Security and Access Management Best Practices.md](./07-%20Security%20and%20Access%20Management%20Best%20Practices.md) | Security and Access Management | Apply IAM least privilege, topic resource policies, encryption, cross-account access controls, and secure subscription management. |
| [08- Monitoring and Infrastructure as Code.md](./08-%20Monitoring%20and%20Infrastructure%20as%20Code.md) | Monitoring and IaC | Monitor SNS delivery behavior and manage topics, subscriptions, policies, and alarms through Terraform or AWS CDK. |
| [09- Production Readiness Checklist.md](./09-%20Production%20Readiness%20Checklist.md) | Production Readiness | Validate SNS architecture, reliability, security, observability, deployment, and operational readiness. |
| [10- Common Anti-Patterns.md](./10-%20Common%20Anti-Patterns.md) | Common Anti-Patterns | Identify architectural mistakes, reliability issues, security weaknesses, and operational problems in SNS implementations. |

## Amazon SNS Architecture

SNS follows a publisher-to-topic-to-subscriber model.

```mermaid
flowchart TD
    A[Publisher Services] --> B[SNS Topic]

    B --> C[SQS Subscription]
    B --> D[Lambda Subscription]
    B --> E[HTTPS Subscription]
    B --> F[Email Subscription]
    B --> G[Other Supported Endpoints]

    C --> H[Independent Consumer Workers]
    D --> I[Lambda Processing]
    E --> J[External Service]
```

### Core components

| Component | Responsibility |
|---|---|
| Publisher | Produces and publishes messages to an SNS topic. |
| Topic | Logical communication channel that distributes messages to subscriptions. |
| Subscription | Defines the relationship between a topic and a delivery endpoint. |
| Subscriber | Receives and processes messages delivered through a subscription. |
| Filter policy | Controls which messages are delivered to a particular subscription. |
| Subscription DLQ | Captures messages SNS cannot successfully deliver to a subscription endpoint after configured delivery attempts. |

## Standard and FIFO Topics

SNS provides two topic types with different ordering and deduplication characteristics.

| Feature | Standard Topic | FIFO Topic |
|---|---|---|
| Ordering | Best-effort ordering | Ordering within message groups |
| Delivery semantics | At-least-once | FIFO delivery and deduplication capabilities |
| Duplicate delivery | Possible | Deduplication within the configured deduplication scope and interval |
| Throughput | High scalability | Throughput depends on FIFO configuration and quotas |
| Typical use case | Event notifications and fan-out | Workflows requiring ordered event delivery |

FIFO deduplication does not guarantee exactly-once execution of arbitrary business operations. Subscribers must still implement application-level idempotency.

## SNS and SQS Integration

SNS and SQS are frequently combined to build reliable asynchronous processing architectures.

SNS distributes messages, while SQS provides independent message buffering for consumers.

```mermaid
flowchart TD
    A[Order Service] --> B[SNS Order Events Topic]

    B --> C[SQS Inventory Queue]
    B --> D[SQS Payment Queue]
    B --> E[SQS Notification Queue]

    C --> F[Inventory Service]
    D --> G[Payment Service]
    E --> H[Notification Service]

    F --> I[Inventory DLQ]
    G --> J[Payment DLQ]
    H --> K[Notification DLQ]
```

Use one SQS queue per independent consumer when every consumer needs its own copy of each event.

A shared SQS queue distributes messages among competing workers. It does not broadcast every message to every worker.

Important reliability boundaries:

- SNS publishing success does not confirm subscriber processing.
- SNS-to-SQS delivery success does not confirm consumer business processing.
- SNS subscription DLQs capture endpoint delivery failures.
- SQS consumer DLQs capture messages that repeatedly fail during consumer processing.
- Consumers must handle duplicate delivery safely.

## Recommended Engineering Practices

### Architecture and event design

- Design topics around business domains and event distribution requirements.
- Keep publishers independent of subscriber implementation details.
- Use explicit, versioned event contracts.
- Generate stable application-level event identifiers.
- Prefer one SQS queue per independent consumer.
- Use SNS filtering to reduce unnecessary message delivery.
- Avoid publishing internal database models or sensitive application state.

### Reliability

- Account for at-least-once delivery and duplicate messages.
- Implement durable consumer idempotency.
- Use the transactional outbox pattern when database updates and event publication must remain consistent.
- Configure appropriate delivery retry policies.
- Configure subscription DLQs and consumer DLQs at their respective failure boundaries.
- Establish controlled replay and recovery procedures.

### Security

- Apply least-privilege IAM permissions.
- Restrict topic and queue resource policies.
- Use encryption at rest where required.
- Configure KMS key policies for authorized publishers and delivery services.
- Protect sensitive information in event payloads.
- Audit changes to topics, subscriptions, and access policies.

### Monitoring and operations

- Monitor message publication and delivery failures.
- Monitor subscription delivery latency.
- Track SQS queue depth and oldest message age.
- Monitor consumer processing rate and failure rate.
- Alert on DLQ growth.
- Propagate correlation IDs across asynchronous service boundaries.
- Manage infrastructure through version-controlled IaC.
- Test failure recovery and replay procedures.

## Practical Backend Integration

SNS integrates with common backend technologies and deployment architectures.

| Technology | Integration pattern |
|---|---|
| Python | Publish and consume messages using Boto3. |
| Django | Publish domain events from service-layer operations, preferably through a transactional outbox for critical workflows. |
| FastAPI | Publish events from application services and process asynchronous events through independent workers. |
| PostgreSQL | Persist transactional outbox records and consumer idempotency records. |
| Redis | Support caching, coordination, and short-lived processing controls where appropriate; do not use it as the sole durable idempotency mechanism. |
| Celery | Coordinate background execution and service workflows where Celery is already part of the application architecture. |
| Docker | Package publishers and subscriber workers independently. |
| Kubernetes | Deploy and scale consumer workloads independently. |
| Terraform | Provision topics, queues, subscriptions, policies, and monitoring resources. |
| AWS CloudWatch | Monitor SNS delivery metrics, SQS queue behavior, and application-level processing metrics. |

## Recommended Learning and Implementation Sequence

The documentation is organized to progress from foundational SNS architecture to production operations.

```mermaid
flowchart TD
    A[Topic and Subscription Design] --> B[Publisher and Subscriber Decoupling]
    B --> C[Message Filtering]
    C --> D[Delivery Reliability and Retries]
    D --> E[Message Size and Event Schema]
    E --> F[Idempotency and DLQs]
    F --> G[Security and Access Management]
    G --> H[Monitoring and IaC]
    H --> I[Production Readiness]
    I --> J[Common Anti-Patterns]
```

Recommended implementation progression:

1. Understand topic types, subscriptions, and delivery protocols.
2. Build a publisher and multiple independent subscribers.
3. Integrate SNS with separate SQS queues.
4. Introduce event filtering and schema versioning.
5. Implement idempotency, retry handling, and dead-letter queues.
6. Add transactional outbox publishing for critical business workflows.
7. Apply IAM policies, encryption, and monitoring.
8. Validate the complete architecture under failure and recovery scenarios.

## Key Takeaways

- SNS provides managed publish-subscribe messaging for distributing events across independent backend services.
- SNS with separate SQS queues is a common architecture for reliable fan-out and independently managed consumers.
- Event contracts, idempotency, retries, and dead-letter handling are essential for production reliability.
- Security, observability, and infrastructure as code should be part of the initial architecture rather than added after deployment.
- Successful SNS delivery is not equivalent to successful subscriber business processing; monitor the complete event lifecycle.