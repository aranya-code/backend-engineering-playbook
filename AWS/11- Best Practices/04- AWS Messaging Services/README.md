# AWS Messaging Services — Best Practices

## Overview

This directory contains production-oriented engineering best practices for the three core AWS messaging services: **Amazon Kinesis Data Streams**, **Amazon Simple Notification Service (SNS)**, and **Amazon Simple Queue Service (SQS)**.

The guides cover architectural design, partitioning, idempotency, visibility timeout and retry strategies, dead-letter queues, large-payload handling, security, infrastructure as code, production readiness checklists, and common anti-patterns to avoid.

## Contents

| Section | Files | Focus |
|---|---|---|
| [01- Amazon Kinesis](./01-%20Amazon%20Kinesis/README.md) | 9 | Partition key design, scaling and capacity planning, producer/consumer best practices, throughput optimization, idempotent processing, retention and replay, security, readiness checklist, and anti-patterns. |
| [02- Amazon SNS](./02-%20Amazon%20SNS/README.md) | 10 | Topic and subscription design, publisher/subscriber decoupling, message filtering, delivery reliability, event schemas, idempotent subscribers and DLQs, security, monitoring/IaC, readiness checklist, and anti-patterns. |
| [03- Amazon SQS](./03-%20Amazon%20SQS/README.md) | 11 | Queue and workload design, idempotent consumers, visibility timeout and retries, DLQ best practices, long polling and batching, payload management, security, reliability, monitoring/IaC, readiness checklist, and anti-patterns. |

## Architecture Overview

```mermaid
flowchart TD
    API["Backend Service (FastAPI / Django)"] --> DB[("PostgreSQL + Transactional Outbox")]
    DB --> PUB["Event / Message Publisher"]

    PUB -->|Real-time stream| K["Amazon Kinesis Data Streams"]
    PUB -->|Fan-out events| SNS["Amazon SNS Topic"]
    PUB -->|Direct async tasks| SQS["Amazon SQS Queue"]

    SNS -->|Filter + fan-out| SQS_A["Consumer Queue A"]
    SNS -->|Filter + fan-out| SQS_B["Consumer Queue B"]

    K --> KW["Kinesis Workers (Idempotent + Checkpointed)"]
    SQS --> SW["SQS Workers (Idempotent + Long Polling)"]
    SQS_A --> WA["Service A Workers"]
    SQS_B --> WB["Service B Workers"]

    SQS -. repeated failures .-> DLQ["Dead-Letter Queue"]
    SQS_A -. repeated failures .-> DLQ_A["Consumer A DLQ"]
    SNS -. endpoint failure .-> SDLQ["Subscription DLQ"]
```

## Section Summaries

### 01 — Amazon Kinesis

Best practices for designing, scaling, securing, and operating Amazon Kinesis Data Streams in production backend systems.

| File | Description |
|---|---|
| [01- Partition Key Design Best Practices.md](./01-%20Amazon%20Kinesis/01-%20Partition%20Key%20Design%20Best%20Practices.md) | Partition key hashing, write and read throughput distribution, ordering guarantees, and avoiding hot shards. |
| [02- Scaling and Capacity Planning.md](./01-%20Amazon%20Kinesis/02-%20Scaling%20and%20Capacity%20Planning.md) | Matching stream throughput, shard capacity, provisioned vs. on-demand modes, consumer lag, and cost planning. |
| [03- Producer and Consumer Best Practices.md](./01-%20Amazon%20Kinesis/03-%20Producer%20and%20Consumer%20Best%20Practices.md) | Reliable record publication, batching, checkpoint management, idempotency, shard-aware concurrency, and backpressure. |
| [04- Performance and Throughput Optimization.md](./01-%20Amazon%20Kinesis/04-%20Performance%20and%20Throughput%20Optimization.md) | Balancing producer batching, partition distribution, read/write capacity, and consumer parallelism end-to-end. |
| [05- Reliability and Idempotent Processing.md](./01-%20Amazon%20Kinesis/05-%20Reliability%20and%20Idempotent%20Processing.md) | Handling at-least-once delivery, duplicate processing, durable idempotency, ordering, recovery, and poison-record isolation. |
| [06- Data Retention and Replay Strategies.md](./01-%20Amazon%20Kinesis/06-%20Data%20Retention%20and%20Replay%20Strategies.md) | Retention configuration, historical replay, failure recovery, archival strategies, and replay isolation. |
| [07- Security and Infrastructure Best Practices.md](./01-%20Amazon%20Kinesis/07-%20Security%20and%20Infrastructure%20Best%20Practices.md) | Least-privilege IAM, encryption in transit and at rest, KMS key policies, network controls, and auditing. |
| [08- Production Readiness Checklist.md](./01-%20Amazon%20Kinesis/08-%20Production%20Readiness%20Checklist.md) | Pre-production readiness assessment covering architecture, reliability, scaling, security, monitoring, and disaster recovery. |
| [09- Common Anti-Patterns.md](./01-%20Amazon%20Kinesis/09-%20Common%20Anti-Patterns.md) | Common Kinesis streaming anti-patterns and practical production-oriented alternatives. |

### 02 — Amazon SNS

Best practices for designing, decoupling, filtering, securing, monitoring, and validating Amazon SNS publish-subscribe architectures.

| File | Description |
|---|---|
| [01- Topic and Subscription Design.md](./02-%20Amazon%20SNS/01-%20Topic%20and%20Subscription%20Design.md) | SNS topics, subscription protocols, Standard and FIFO topics, topic boundaries, and subscription architecture. |
| [02- Publisher and Subscriber Decoupling.md](./02-%20Amazon%20SNS/02-%20Publisher%20and%20Subscriber%20Decoupling.md) | Asynchronous service communication, independent consumers, event contracts, transactional outbox integration, and failure isolation. |
| [03- Message Filtering Best Practices.md](./02-%20Amazon%20SNS/03-%20Message%20Filtering%20Best%20Practices.md) | Configuring subscription filter policies, routing events efficiently, and avoiding filtering-related delivery mistakes. |
| [04- Delivery Reliability and Retry Strategies.md](./02-%20Amazon%20SNS/04-%20Delivery%20Reliability%20and%20Retry%20Strategies.md) | SNS delivery semantics, endpoint-specific retries, delivery failures, and subscription dead-letter queues. |
| [05- Message Size and Event Schema Design.md](./02-%20Amazon%20SNS/05-%20Message%20Size%20and%20Event%20Schema%20Design.md) | Designing versioned event contracts, handling SNS message-size limits, and publishing large payloads via external storage references. |
| [06- Idempotent Subscribers and Dead Letter Queues.md](./02-%20Amazon%20SNS/06-%20Idempotent%20Subscribers%20and%20Dead%20Letter%20Queues.md) | Duplicate-safe consumers, durable idempotency, dead-letter handling, and controlled message replay. |
| [07- Security and Access Management Best Practices.md](./02-%20Amazon%20SNS/07-%20Security%20and%20Access%20Management%20Best%20Practices.md) | IAM least privilege, topic resource policies, encryption, cross-account access controls, and secure subscription management. |
| [08- Monitoring and Infrastructure as Code.md](./02-%20Amazon%20SNS/08-%20Monitoring%20and%20Infrastructure%20as%20Code.md) | Monitoring SNS delivery behavior and managing topics, subscriptions, policies, and alarms through Terraform or AWS CDK. |
| [09- Production Readiness Checklist.md](./02-%20Amazon%20SNS/09-%20Production%20Readiness%20Checklist.md) | Validating SNS architecture, reliability, security, observability, deployment, and operational readiness. |
| [10- Common Anti-Patterns.md](./02-%20Amazon%20SNS/10-%20Common%20Anti-Patterns.md) | Architectural mistakes, reliability issues, security weaknesses, and operational problems in SNS implementations. |

### 03 — Amazon SQS

Best practices for designing, securing, scaling, monitoring, and operating Amazon SQS queues in distributed backend workloads.

| File | Description |
|---|---|
| [01- Queue and Workload Design.md](./03-%20Amazon%20SQS/01-%20Queue%20and%20Workload%20Design.md) | Queue architecture, Standard and FIFO queues, workload isolation, capacity planning, and queue configuration. |
| [02- Idempotent Consumer Design.md](./03-%20Amazon%20SQS/02-%20Idempotent%20Consumer%20Design.md) | Duplicate delivery, durable idempotency, database transactions, external side effects, and safe message processing. |
| [03- Visibility Timeout and Retry Strategies.md](./03-%20Amazon%20SQS/03-%20Visibility%20Timeout%20and%20Retry%20Strategies.md) | Visibility timeout behavior, message redelivery, heartbeat extensions, retry classification, and failure recovery. |
| [04- Dead Letter Queue Best Practices.md](./03-%20Amazon%20SQS/04-%20Dead%20Letter%20Queue%20Best%20Practices.md) | DLQ configuration, redrive policies, poison messages, investigation, and controlled message replay. |
| [05- Long Polling and Batch Processing.md](./03-%20Amazon%20SQS/05-%20Long%20Polling%20and%20Batch%20Processing.md) | Long polling, batch APIs, partial failures, consumer concurrency, and polling efficiency. |
| [06- Message Size and Payload Management.md](./03-%20Amazon%20SQS/06-%20Message%20Size%20and%20Payload%20Management.md) | Message size limits, payload design, S3-based payload references, compression, and large-message handling. |
| [07- Queue Security and Encryption Best Practices.md](./03-%20Amazon%20SQS/07-%20Queue%20Security%20and%20Encryption%20Best%20Practices.md) | IAM permissions, queue policies, KMS encryption, TLS, cross-account access, and secure message handling. |
| [08- Reliability and Failure Handling.md](./03-%20Amazon%20SQS/08-%20Reliability%20and%20Failure%20Handling.md) | End-to-end reliability, producer failures, consumer recovery, retries, idempotency, and disaster recovery. |
| [09- Monitoring and Infrastructure as Code.md](./03-%20Amazon%20SQS/09-%20Monitoring%20and%20Infrastructure%20as%20Code.md) | CloudWatch metrics, alarms, dashboards, application observability, Terraform, CDK, and CI/CD integration. |
| [10- Production Readiness Checklist.md](./03-%20Amazon%20SQS/10-%20Production%20Readiness%20Checklist.md) | Production deployment requirements covering architecture, security, reliability, testing, monitoring, and operations. |
| [11- Common Anti-Patterns.md](./03-%20Amazon%20SQS/11-%20Common%20Anti-Patterns.md) | Common SQS design mistakes, implementation pitfalls, operational risks, and recommended alternatives. |

## Core Cross-Service Principles

| Principle | Kinesis | SNS | SQS |
|---|---|---|---|
| **Delivery model** | At-least-once per shard | At-least-once push fan-out | At-least-once competing pull |
| **Ordering** | Per partition key within a shard | FIFO topics by `MessageGroupId` | FIFO queues by `MessageGroupId` |
| **Idempotency** | Required in consumer before checkpoint | Required in every subscriber | Required before deleting message |
| **Database consistency** | Transactional outbox + producer | Transactional outbox + publisher | Transactional outbox + sender |
| **Large payloads** | Store in S3 and pass object pointer | Store in S3 and pass object pointer | Store in S3 and pass object pointer |
| **Failure isolation** | Consumer-managed error handling / archival | Subscription DLQ + consumer SQS DLQ | Source queue redrive to DLQ |
| **Security baseline** | Least-privilege IAM + KMS + TLS + VPC endpoints | Least-privilege IAM + topic policy + KMS | Least-privilege IAM + queue policy + KMS |
| **Infrastructure** | Terraform / AWS CDK | Terraform / AWS CDK | Terraform / AWS CDK |

## Key Takeaways

- Treat **at-least-once delivery** as the universal baseline across Kinesis, SNS, and SQS — implement durable, business-level idempotency everywhere.
- Use the **transactional outbox pattern** whenever database commits and event publication must stay consistent.
- Separate **infrastructure configuration** (IaC) from application code, and verify every service against its **Production Readiness Checklist** before launch.
- Combine **SNS + dedicated SQS queues** for independent fan-out consumers rather than overloading a single queue or consumer.
- Review the **Common Anti-Patterns** guides during architecture and code reviews to catch partitioning, checkpointing, visibility timeout, and filtering pitfalls early.
