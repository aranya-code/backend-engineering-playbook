# README

## Overview

Amazon Simple Notification Service (SNS) is a fully managed publish-subscribe messaging service used to distribute messages from publishers to multiple subscribers.

SNS is commonly used in event-driven architectures to decouple microservices, distribute domain events, implement notification systems, and integrate AWS services.

This directory contains interview preparation material covering SNS fundamentals, topic and subscription management, message delivery, FIFO behavior, security, architecture design, troubleshooting, service comparisons, and senior-level engineering scenarios.

The documentation progresses from core concepts to production architecture and operational decision-making.

## Documentation Structure

| File | Topic | Coverage |
|---|---|---|
| [01- Core SNS Interview Questions.md](./01-%20Core%20SNS%20Interview%20Questions.md) | Core SNS concepts | SNS architecture, topics, publishers, subscribers, delivery semantics, message attributes, APIs, and fundamental concepts |
| [02- Topics and Subscription Questions.md](./02-%20Topics%20and%20Subscription%20Questions.md) | Topics and subscriptions | Topic design, subscription protocols, SNS-to-SQS integration, filtering, cross-account subscriptions, and lifecycle management |
| [03- Message Delivery and Filtering Questions.md](./03-%20Message%20Delivery%20and%20Filtering%20Questions.md) | Delivery and filtering | Delivery lifecycle, retries, duplicate notifications, filter policies, delivery failures, and subscription DLQs |
| [04- FIFO and Deduplication Questions.md](./04-%20FIFO%20and%20Deduplication%20Questions.md) | FIFO and deduplication | Message groups, ordering boundaries, deduplication IDs, content-based deduplication, throughput, and idempotent processing |
| [05- Security and Access Control Questions.md](./05-%20Security%20and%20Access%20Control%20Questions.md) | Security | IAM policies, topic resource policies, cross-account access, KMS encryption, HTTPS signature validation, and auditing |
| [06- Architecture Scenario Questions.md](./06-%20Architecture%20Scenario%20Questions.md) | Architecture scenarios | Microservice fan-out, transactional outbox, webhook processing, notification platforms, sagas, disaster recovery, and observability |
| [07- Troubleshooting Scenario Questions.md](./07-%20Troubleshooting%20Scenario%20Questions.md) | Troubleshooting | AccessDenied, subscription confirmation, filter mismatches, SQS delivery failures, duplicate notifications, KMS permissions, and DLQ recovery |
| [08- SNS vs SQS and Other Services.md](./08-%20SNS%20vs%20SQS%20and%20Other%20Services.md) | Service comparisons | SNS vs SQS, EventBridge, Kinesis, Firehose, Amazon MQ, Kafka, and direct Lambda invocation |
| [09- Common Interview Traps.md](./09-%20Common%20Interview%20Traps.md) | Common interview traps | Incorrect assumptions about delivery guarantees, ordering, deduplication, filtering, security, retries, and message processing |
| [10- Senior Level Interview Questions.md](./10-%20Senior%20Level%20Interview%20Questions.md) | Senior-level questions | Distributed systems, architecture decisions, reliability, scaling, disaster recovery, backend integration, and advanced scenarios |

## Recommended Reading Order

Follow the sequence below to build knowledge progressively.

```mermaid
flowchart TD
    A[Core SNS Concepts] --> B[Topics and Subscriptions]
    B --> C[Message Delivery and Filtering]
    C --> D[FIFO and Deduplication]
    D --> E[Security and Access Control]
    E --> F[Architecture Scenarios]
    F --> G[Troubleshooting]
    G --> H[Service Comparisons]
    H --> I[Common Interview Traps]
    I --> J[Senior-Level Questions]
```

| Stage | Documents | Focus |
|---|---|---|
| Fundamentals | 01–02 | Understand SNS architecture and subscription management |
| Messaging behavior | 03–04 | Understand delivery guarantees, filtering, ordering, and deduplication |
| Production security | 05 | Understand permissions, encryption, and secure integrations |
| System design | 06, 08 | Evaluate architecture patterns and messaging service selection |
| Operations | 07, 09 | Diagnose failures and avoid common implementation mistakes |
| Advanced preparation | 10 | Practice senior-level architecture and distributed systems questions |

## Core Concepts Covered

### SNS Architecture

- Publishers and subscribers.
- Standard and FIFO topics.
- Topic and subscription lifecycle.
- Supported subscription protocols.
- SNS-to-SQS fan-out.
- Message attributes and filtering.
- Raw message delivery.

### Message Delivery and Reliability

- At-least-once delivery.
- Best-effort ordering.
- FIFO ordering within message groups.
- Five-minute FIFO deduplication interval.
- Endpoint-specific delivery retries.
- Subscription dead-letter queues.
- Consumer idempotency.
- Transactional outbox pattern.

### Security and Access Control

- IAM identity policies.
- SNS topic resource policies.
- Cross-account publishing and subscriptions.
- SQS queue resource policies.
- AWS KMS encryption.
- HTTPS signature validation.
- Least-privilege access.
- CloudTrail auditing.

### Production Architecture

- Event-driven microservices.
- Independent SQS queues for consumers.
- Notification distribution platforms.
- Webhook processing.
- Saga patterns.
- Event schema evolution.
- Backpressure and consumer scaling.
- Multi-Region recovery.
- Event replay strategies.

### Monitoring and Troubleshooting

- SNS CloudWatch metrics.
- Subscription delivery failures.
- Filtered notification metrics.
- SQS queue depth and message age.
- Subscription DLQ monitoring.
- Consumer DLQ monitoring.
- Duplicate event investigation.
- End-to-end event tracing.

## Important Production Engineering Patterns

The following patterns are particularly important when using SNS in backend systems.

| Pattern | Purpose | Typical implementation |
|---|---|---|
| SNS + SQS fan-out | Independent subscriber processing | One SQS queue per consumer |
| Transactional outbox | Avoid database-to-SNS dual-write failures | PostgreSQL outbox table and publisher |
| Idempotent consumer | Prevent duplicate business operations | Unique event ID and database constraint |
| FIFO message grouping | Preserve per-entity ordering | `MessageGroupId` based on business entity ID |
| Subscription filtering | Route relevant events | SNS subscription filter policies |
| Large payload pointer | Avoid SNS message-size limitations | Store payload in S3 and publish object reference |
| Webhook inbox | Durably accept HTTP/S notifications | Validate, persist, acknowledge, process asynchronously |
| Dead-letter recovery | Isolate repeatedly failing messages | SNS subscription DLQ and SQS consumer DLQ |

## Backend Integration Reference

SNS integrates with common backend technologies through AWS SDKs and messaging components.

| Technology | Integration approach |
|---|---|
| Python | Boto3 for publishing and subscription management |
| Django | Service-layer publishing with PostgreSQL transactional outbox |
| Django REST Framework | Publish events after durable business transactions |
| FastAPI | API endpoints with asynchronous outbox publishing |
| PostgreSQL | Store business state, outbox events, and idempotency records |
| Celery | Background outbox publishing and application processing |
| SQS | Buffer messages and isolate independent consumers |
| Redis | Optional caching, rate limiting, and coordination |
| Docker | Package publisher and consumer applications |
| Kubernetes | Deploy independent publisher and consumer workloads |
| CloudWatch | Monitor SNS delivery and downstream processing |
| IAM | Manage publisher and subscriber permissions |

## Important Design Considerations

Before introducing SNS into a production architecture, evaluate the following:

- **Delivery guarantees:** Design for duplicate delivery and application-level idempotency.
- **Ordering:** Use FIFO only when ordering is a genuine business requirement.
- **Fan-out:** Prefer separate SQS queues when consumers require independent processing and failure isolation.
- **Reliability:** Use a transactional outbox when database changes must reliably produce events.
- **Filtering:** Treat subscription filters as routing controls, not authorization mechanisms.
- **Security:** Apply least-privilege IAM policies, restrictive resource policies, and appropriate encryption.
- **Scalability:** Account for downstream database limits, external API quotas, and consumer concurrency.
- **Observability:** Monitor both infrastructure delivery and business-level processing.
- **Recovery:** Define DLQ ownership, redrive procedures, and event replay requirements.
- **Cost:** Evaluate publication volume, subscription delivery volume, retries, SQS requests, and downstream processing.

## Interview Preparation Strategy

Use the following approach when preparing for SNS interviews.

1. Understand the SNS publishing and subscription lifecycle.
2. Explain the difference between SNS, SQS, EventBridge, Kinesis, and Kafka.
3. Practice designing independent consumer fan-out architectures.
4. Explain at-least-once delivery, FIFO ordering, and deduplication limitations.
5. Understand transactional outbox and idempotent consumer implementations.
6. Practice troubleshooting subscription, permission, filtering, and delivery failures.
7. Prepare production scenarios involving scaling, security, monitoring, and disaster recovery.
8. Practice explaining architectural trade-offs rather than memorizing definitions.

## Key Takeaways

- SNS is a publish-subscribe distribution service used to decouple publishers from multiple subscribers.
- SNS combined with independent SQS queues provides reliable fan-out and consumer isolation.
- FIFO ordering and bounded deduplication do not eliminate the need for durable application-level idempotency.
- Production SNS architectures require explicit security, monitoring, retry, DLQ, and disaster recovery strategies.
- Senior-level preparation should focus on distributed systems behavior, architectural trade-offs, failure recovery, and operational ownership.