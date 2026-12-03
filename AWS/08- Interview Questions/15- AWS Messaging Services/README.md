# AWS Messaging Services — Interview Questions

## Overview

This directory contains senior-level interview preparation material for the three core AWS messaging services: **Amazon Kinesis Data Streams**, **Amazon Simple Notification Service (SNS)**, and **Amazon Simple Queue Service (SQS)**.

The material covers core concepts, architecture design, production engineering, troubleshooting, service comparisons, and senior-level distributed systems scenarios. It is designed for backend engineers preparing for Senior Python Developer, Backend Engineer, Cloud Engineer, and AWS Architect interviews.

## Contents

| Section | Files | Focus |
|---|---|---|
| [01- Amazon Kinesis](./01-%20Amazon%20Kinesis/README.md) | 10 | Streams, shards, partitioning, producers/consumers, scaling, advanced streaming, architecture scenarios, troubleshooting, service comparisons, interview traps, and senior-level design. |
| [02- Amazon SNS](./02-%20Amazon%20SNS/README.md) | 10 | Topics, subscriptions, delivery and filtering, FIFO and deduplication, security, architecture scenarios, troubleshooting, service comparisons, interview traps, and senior-level design. |
| [03- Amazon SQS](./03-%20Amazon%20SQS/README.md) | 11 | Core concepts, standard/FIFO queues, message lifecycle, visibility timeout, long polling, DLQs, security, architecture scenarios, troubleshooting, service comparisons, interview traps, and senior-level design. |

## Recommended Study Order

```mermaid
flowchart LR
    subgraph SQS["Amazon SQS (Start here)"]
        S1["Core Concepts"] --> S2["Queue Types"]
        S2 --> S3["Message Lifecycle"]
        S3 --> S4["DLQ and Retry"]
        S4 --> S5["Architecture and Senior"]
    end
    subgraph SNS["Amazon SNS"]
        N1["Core Concepts"] --> N2["Delivery and Filtering"]
        N2 --> N3["FIFO and Security"]
        N3 --> N4["Architecture and Senior"]
    end
    subgraph Kinesis["Amazon Kinesis"]
        K1["Streams and Shards"] --> K2["Producers and Consumers"]
        K2 --> K3["Scaling and Advanced"]
        K3 --> K4["Architecture and Senior"]
    end
    SQS --> SNS --> Kinesis
```

## Section Summaries

### 01 — Amazon Kinesis

Interview preparation for Kinesis Data Streams covering distributed streaming fundamentals through senior-level architecture and system design.

| File | Topic | Coverage |
|---|---|---|
| [01- Core Kinesis Interview Questions.md](./01-%20Amazon%20Kinesis/01-%20Core%20Kinesis%20Interview%20Questions.md) | Core Concepts | Streams, shards, partition keys, producers, consumers, ordering, retention, and integrations. |
| [02- Shards and Partitioning Questions.md](./01-%20Amazon%20Kinesis/02-%20Shards%20and%20Partitioning%20Questions.md) | Shards and Partitioning | Hash-key distribution, hot shards, ordering, shard capacity, resharding, and partition-key design. |
| [03- Producers and Consumers Questions.md](./01-%20Amazon%20Kinesis/03-%20Producers%20and%20Consumers%20Questions.md) | Producers and Consumers | PutRecord, PutRecords, GetRecords, checkpointing, KCL, retries, and consumer reliability. |
| [04- Scaling and Capacity Questions.md](./01-%20Amazon%20Kinesis/04-%20Scaling%20and%20Capacity%20Questions.md) | Scaling and Capacity | Throughput calculations, provisioned and on-demand modes, shard scaling, consumer capacity, and backpressure. |
| [05- Advanced Streaming Questions.md](./01-%20Amazon%20Kinesis/05-%20Advanced%20Streaming%20Questions.md) | Advanced Streaming | Exactly-once processing limitations, enhanced fan-out, event-time processing, state management, and reliability. |
| [06- Architecture Scenario Questions.md](./01-%20Amazon%20Kinesis/06-%20Architecture%20Scenario%20Questions.md) | Architecture Scenarios | Event-driven systems, clickstream pipelines, fraud detection, payment processing, replay, and multi-Region design. |
| [07- Troubleshooting Scenario Questions.md](./01-%20Amazon%20Kinesis/07-%20Troubleshooting%20Scenario%20Questions.md) | Troubleshooting | Producer throttling, consumer lag, hot shards, checkpoint failures, poison records, and downstream bottlenecks. |
| [08- Service Comparison Questions.md](./01-%20Amazon%20Kinesis/08-%20Service%20Comparison%20Questions.md) | Service Comparisons | Kinesis vs SQS, SNS, Kafka, MSK, Firehose, EventBridge, and Managed Service for Apache Flink. |
| [09- Common Interview Traps.md](./01-%20Amazon%20Kinesis/09-%20Common%20Interview%20Traps.md) | Interview Traps | Misconceptions about ordering, delivery, checkpointing, throughput, deduplication, retention, and recovery. |
| [10- Senior Level Interview Questions.md](./01-%20Amazon%20Kinesis/10-%20Senior%20Level%20Interview%20Questions.md) | Senior-Level Engineering | Distributed systems design, transactional outbox, idempotency, consumer coordination, disaster recovery, and architecture. |

### 02 — Amazon SNS

Interview preparation for SNS covering publish-subscribe fundamentals through senior-level distributed architecture and reliability engineering.

| File | Topic | Coverage |
|---|---|---|
| [01- Core SNS Interview Questions.md](./02-%20Amazon%20SNS/01-%20Core%20SNS%20Interview%20Questions.md) | Core SNS Concepts | SNS architecture, topics, publishers, subscribers, delivery semantics, message attributes, APIs, and fundamentals. |
| [02- Topics and Subscription Questions.md](./02-%20Amazon%20SNS/02-%20Topics%20and%20Subscription%20Questions.md) | Topics and Subscriptions | Topic design, subscription protocols, SNS-to-SQS integration, filtering, cross-account subscriptions, and lifecycle. |
| [03- Message Delivery and Filtering Questions.md](./02-%20Amazon%20SNS/03-%20Message%20Delivery%20and%20Filtering%20Questions.md) | Delivery and Filtering | Delivery lifecycle, retries, duplicate notifications, filter policies, delivery failures, and subscription DLQs. |
| [04- FIFO and Deduplication Questions.md](./02-%20Amazon%20SNS/04-%20FIFO%20and%20Deduplication%20Questions.md) | FIFO and Deduplication | Message groups, ordering boundaries, deduplication IDs, content-based deduplication, throughput, and idempotency. |
| [05- Security and Access Control Questions.md](./02-%20Amazon%20SNS/05-%20Security%20and%20Access%20Control%20Questions.md) | Security | IAM policies, topic resource policies, cross-account access, KMS encryption, HTTPS signature validation, and auditing. |
| [06- Architecture Scenario Questions.md](./02-%20Amazon%20SNS/06-%20Architecture%20Scenario%20Questions.md) | Architecture Scenarios | Microservice fan-out, transactional outbox, webhook processing, notification platforms, sagas, and disaster recovery. |
| [07- Troubleshooting Scenario Questions.md](./02-%20Amazon%20SNS/07-%20Troubleshooting%20Scenario%20Questions.md) | Troubleshooting | AccessDenied, subscription confirmation, filter mismatches, SQS delivery failures, duplicate notifications, and DLQ recovery. |
| [08- SNS vs SQS and Other Services.md](./02-%20Amazon%20SNS/08-%20SNS%20vs%20SQS%20and%20Other%20Services.md) | Service Comparisons | SNS vs SQS, EventBridge, Kinesis, Firehose, Amazon MQ, Kafka, and direct Lambda invocation. |
| [09- Common Interview Traps.md](./02-%20Amazon%20SNS/09-%20Common%20Interview%20Traps.md) | Interview Traps | Incorrect assumptions about delivery guarantees, ordering, deduplication, filtering, security, retries, and processing. |
| [10- Senior Level Interview Questions.md](./02-%20Amazon%20SNS/10-%20Senior%20Level%20Interview%20Questions.md) | Senior-Level Questions | Distributed systems, architecture decisions, reliability, scaling, disaster recovery, and advanced scenarios. |

### 03 — Amazon SQS

Interview preparation for SQS covering message queuing fundamentals through senior-level architecture, reliability, and distributed systems design.

| File | Topic | Coverage |
|---|---|---|
| [01- Core SQS Interview Questions.md](./03-%20Amazon%20SQS/01-%20Core%20SQS%20Interview%20Questions.md) | Core Concepts | Queue fundamentals, message lifecycle, delivery guarantees, and SQS architecture. |
| [02- Standard and FIFO Queue Questions.md](./03-%20Amazon%20SQS/02-%20Standard%20and%20FIFO%20Queue%20Questions.md) | Standard and FIFO Queues | Queue behavior, ordering, deduplication, throughput, and message group design. |
| [03- Message Lifecycle and Operations Questions.md](./03-%20Amazon%20SQS/03-%20Message%20Lifecycle%20and%20Operations%20Questions.md) | Message Lifecycle | Message delivery, visibility timeout, acknowledgement, batch operations, and deletion. |
| [04- Visibility Timeout and Delay Queue Questions.md](./03-%20Amazon%20SQS/04-%20Visibility%20Timeout%20and%20Delay%20Queue%20Questions.md) | Visibility Timeout and Delay Queues | Timeout configuration, delay queues, long-running consumers, and premature redelivery. |
| [05- Long Polling and Dead Letter Queue Questions.md](./03-%20Amazon%20SQS/05-%20Long%20Polling%20and%20Dead%20Letter%20Queue%20Questions.md) | Long Polling and DLQs | Long polling, DLQ configuration, redrive policies, and failed-message recovery. |
| [06- Security and Monitoring Questions.md](./03-%20Amazon%20SQS/06-%20Security%20and%20Monitoring%20Questions.md) | Security and Monitoring | IAM, KMS, queue policies, VPC endpoints, CloudWatch, and operational monitoring. |
| [07- Architecture Scenario Questions.md](./03-%20Amazon%20SQS/07-%20Architecture%20Scenario%20Questions.md) | Architecture Scenarios | Practical architecture and distributed-systems design scenarios. |
| [08- Troubleshooting Scenario Questions.md](./03-%20Amazon%20SQS/08-%20Troubleshooting%20Scenario%20Questions.md) | Troubleshooting | Production troubleshooting, diagnostics, and incident handling. |
| [09- SQS vs SNS vs Kinesis Questions.md](./03-%20Amazon%20SQS/09-%20SQS%20vs%20SNS%20vs%20Kinesis%20Questions.md) | Service Comparisons | Messaging and streaming service comparisons. |
| [10- Common Interview Traps.md](./03-%20Amazon%20SQS/10-%20Common%20Interview%20Traps.md) | Interview Traps | Frequently misunderstood SQS behaviors and interview pitfalls. |
| [11- Senior Level Interview Questions.md](./03-%20Amazon%20SQS/11-%20Senior%20Level%20Interview%20Questions.md) | Senior-Level Engineering | Advanced architecture, reliability, scalability, and system design questions. |

## Cross-Service Comparison Reference

A common interview question is when to choose each service:

| Requirement | Best fit |
|---|---|
| Fan-out to multiple independent consumers | SNS + SQS (one queue per consumer) |
| Competing consumers processing same workload | SQS |
| Strict per-entity ordering | SQS FIFO or Kinesis (per shard/group) |
| Real-time streaming with replay | Kinesis Data Streams |
| High-throughput event ingestion | Kinesis Data Streams |
| Independent consumer replay at different rates | Kinesis Data Streams |
| Managed delivery to S3, Redshift, OpenSearch | Kinesis Data Firehose |
| Event routing with schema filtering | Amazon EventBridge |
| Kafka-compatible API | Amazon MSK |
| Short-lived async task queuing | SQS Standard |
| Sequential business workflow | SQS FIFO |
| Broadcast notification to HTTP/email/SMS | SNS |

## Key Interview Themes

### Shared across all three services

- **At-least-once delivery** — All three services can deliver messages more than once; consumers must be idempotent.
- **IAM and resource policies** — Understand identity policies, resource policies, cross-account access, and KMS encryption as separate authorization layers.
- **Dead-letter queues** — Know when messages move to DLQs, how to investigate them, and how to safely redrive.
- **Transactional outbox** — The pattern for reliably publishing events when database changes and message publication must stay consistent.
- **Infrastructure as code** — Senior engineers are expected to manage queues, topics, and streams through Terraform or CloudFormation.

### Kinesis-specific

- Shard-level ordering vs. global ordering (global ordering is not guaranteed).
- Checkpoint advancement must only happen after durable business processing.
- Hot shards from low-cardinality partition keys are a common design trap.

### SNS-specific

- SNS publishes to all confirmed subscriptions; SQS isolates consumers.
- Filter policy scope (`MessageAttributes` vs `MessageBody`) is a common interview trap.
- Subscription DLQs capture delivery failures — not intentionally filtered messages.

### SQS-specific

- Visibility timeout must exceed the longest expected processing time.
- Messages deleted before processing completes are permanently lost.
- FIFO deduplication window is 5 minutes — application-level idempotency is still required.

## Key Takeaways

- Senior-level interviews test architectural judgment and distributed systems thinking, not just API knowledge.
- For each service, practice explaining: delivery guarantees, ordering, failure handling, idempotency, security, scaling, and disaster recovery.
- Use the **Architecture Scenario** documents to practice designing complete production systems under time pressure.
- Use the **Common Interview Traps** documents to avoid the misconceptions that most commonly cause candidates to lose marks.
- Use the **Senior Level** documents as the final preparation stage — these questions require owning the full system design conversation.
