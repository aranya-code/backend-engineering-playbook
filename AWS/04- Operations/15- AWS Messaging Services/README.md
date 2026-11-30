# AWS Messaging Services — Operations

## Overview

This directory contains production-oriented operational documentation for the three core AWS messaging services: **Amazon Kinesis Data Streams**, **Amazon Simple Notification Service (SNS)**, and **Amazon Simple Queue Service (SQS)**.

The documentation covers monitoring, alerting, auditing, troubleshooting, scaling, cost optimization, and production readiness for event-driven and asynchronous backend architectures on AWS.

## Contents

| Section | Files | Focus |
|---|---|---|
| [01- Amazon Kinesis](./01-%20Amazon%20Kinesis/README.md) | 8 | Stream ingestion health, producer/consumer monitoring, iterator age, throughput throttling, scaling, cost, dashboards, and auditing. |
| [02- Amazon SNS](./02-%20Amazon%20SNS/README.md) | 7 | Topic and subscription monitoring, message delivery observability, filter policy monitoring, dashboards, CloudTrail auditing, and production incident response. |
| [03- Amazon SQS](./03-%20Amazon%20SQS/README.md) | 9 | Queue depth, message age, consumer throughput, DLQ recovery, dashboards, CloudTrail auditing, autoscaling, cost optimization, and production operations checklist. |

## Architecture Overview

```mermaid
flowchart TD
    subgraph Producers
        API["Backend API / Service"]
        WORKER["Background Worker"]
    end

    subgraph Kinesis["Amazon Kinesis Data Streams"]
        KS["Stream / Shards"]
    end

    subgraph SNS["Amazon SNS"]
        TOPIC["Topic"]
    end

    subgraph SQS["Amazon SQS"]
        Q["Standard / FIFO Queue"]
        DLQ["Dead-Letter Queue"]
    end

    subgraph Consumers
        LAMBDA["AWS Lambda"]
        ECS["ECS / EKS Worker"]
        PY["Python Consumer"]
    end

    API --> KS
    API --> TOPIC
    API --> Q
    WORKER --> KS
    TOPIC --> Q
    KS --> LAMBDA
    KS --> ECS
    Q --> LAMBDA
    Q --> ECS
    Q --> PY
    Q -. failed .-> DLQ
    DLQ --> PY
```

## Section Summaries

### 01 — Amazon Kinesis

Documentation for operating Kinesis Data Streams in production: stream ingestion health, producer reliability, consumer throughput, iterator age monitoring, throttling, shard scaling, cost management, CloudWatch dashboards, and CloudTrail auditing.

| File | Topic | Description |
|---|---|---|
| [01- CloudWatch Monitoring and Metrics.md](./01-%20Amazon%20Kinesis/01-%20CloudWatch%20Monitoring%20and%20Metrics.md) | CloudWatch Monitoring | Kinesis CloudWatch namespace, core stream metrics, incoming/outgoing bytes and records, shard-level monitoring, dashboards, and alarms. |
| [02- Producer and Consumer Monitoring.md](./01-%20Amazon%20Kinesis/02-%20Producer%20and%20Consumer%20Monitoring.md) | Producer and Consumer Monitoring | Publish success/failure rates, PutRecord monitoring, throttling, hot shard detection, checkpoint monitoring, and Python instrumentation. |
| [03- Consumer Lag and Iterator Age Monitoring.md](./01-%20Amazon%20Kinesis/03-%20Consumer%20Lag%20and%20Iterator%20Age%20Monitoring.md) | Consumer Lag and Iterator Age | Consumer lag semantics, GetRecords.IteratorAgeMilliseconds, shard-level lag, CloudWatch alarms, KCL checkpoint monitoring, and recovery strategies. |
| [04- Throughput and Throttling Monitoring.md](./01-%20Amazon%20Kinesis/04-%20Throughput%20and%20Throttling%20Monitoring.md) | Throughput and Throttling | Write and read throughput monitoring, throttling metrics, shard capacity limits, and scaling decisions. |
| [05- CloudWatch Dashboards and Alarms.md](./01-%20Amazon%20Kinesis/05-%20CloudWatch%20Dashboards%20and%20Alarms.md) | Dashboards and Alarms | Operational dashboards and actionable CloudWatch alarms for Kinesis stream health. |
| [06- CloudTrail and AWS Config Auditing.md](./01-%20Amazon%20Kinesis/06-%20CloudTrail%20and%20AWS%20Config%20Auditing.md) | CloudTrail and Config Auditing | Auditing Kinesis API activity, tracking configuration changes, detecting drift, and enforcing compliance. |
| [07- Scaling and Capacity Management.md](./01-%20Amazon%20Kinesis/07-%20Scaling%20and%20Capacity%20Management.md) | Scaling and Capacity | Shard scaling strategies, capacity planning, on-demand vs provisioned mode, and resharding operations. |
| [08- Cost Monitoring and Optimization.md](./01-%20Amazon%20Kinesis/08-%20Cost%20Monitoring%20and%20Optimization.md) | Cost Monitoring and Optimization | Kinesis cost components, shard-hour tracking, payload optimization, and cost reduction strategies. |

### 02 — Amazon SNS

Documentation for operating SNS topics and subscriptions: monitoring architecture, delivery observability, subscription health, filter policy monitoring, CloudWatch dashboards and alarms, CloudTrail auditing, and end-to-end production notification monitoring.

| File | Topic | Description |
|---|---|---|
| [01- SNS Monitoring Architecture and Metrics.md](./02-%20Amazon%20SNS/01-%20SNS%20Monitoring%20Architecture%20and%20Metrics.md) | Monitoring Architecture | SNS monitoring architecture, CloudWatch metrics, metric dimensions, and application-level observability. |
| [02- Message Publishing and Delivery Monitoring.md](./02-%20Amazon%20SNS/02-%20Message%20Publishing%20and%20Delivery%20Monitoring.md) | Publishing and Delivery Monitoring | Monitoring message publishing, delivery outcomes, retries, failures, and endpoint delivery behavior. |
| [03- Subscription Health Monitoring.md](./02-%20Amazon%20SNS/03-%20Subscription%20Health%20Monitoring.md) | Subscription Health | Subscription health, endpoint availability, subscription configuration, and delivery troubleshooting. |
| [04- Message Filtering Monitoring.md](./02-%20Amazon%20SNS/04-%20Message%20Filtering%20Monitoring.md) | Message Filtering Monitoring | Subscription filter policies, filtered notification metrics, and unexpected filtering behavior. |
| [05- CloudWatch Dashboards and Alarms.md](./02-%20Amazon%20SNS/05-%20CloudWatch%20Dashboards%20and%20Alarms.md) | Dashboards and Alarms | Building operational dashboards and configuring CloudWatch alarms for SNS delivery health. |
| [06- CloudTrail and AWS Config Auditing.md](./02-%20Amazon%20SNS/06-%20CloudTrail%20and%20AWS%20Config%20Auditing.md) | CloudTrail and Config Auditing | Auditing SNS API activity, tracking configuration changes, detecting drift, and enforcing compliance. |
| [07- Production Notification Monitoring.md](./02-%20Amazon%20SNS/07-%20Production%20Notification%20Monitoring.md) | Production Monitoring | End-to-end production notification monitoring, consumer observability, latency, DLQ recovery, and incident response. |

### 03 — Amazon SQS

Documentation for operating SQS queues: monitoring architecture, queue depth and message age, consumer throughput, DLQ recovery, CloudWatch dashboards and alarms, CloudTrail auditing, consumer autoscaling, cost and capacity optimization, and the production operations checklist.

| File | Topic | Description |
|---|---|---|
| [01- CloudWatch Monitoring Architecture.md](./03-%20Amazon%20SQS/01-%20CloudWatch%20Monitoring%20Architecture.md) | Monitoring Architecture | SQS monitoring architecture, CloudWatch metrics, application instrumentation, and operational visibility. |
| [02- Queue Depth and Message Age Monitoring.md](./03-%20Amazon%20SQS/02-%20Queue%20Depth%20and%20Message%20Age%20Monitoring.md) | Queue Depth and Message Age | Queue backlog, visible/in-flight messages, oldest message age, and processing delay monitoring. |
| [03- Consumer Processing and Throughput Metrics.md](./03-%20Amazon%20SQS/03-%20Consumer%20Processing%20and%20Throughput%20Metrics.md) | Consumer Throughput | Consumer throughput, processing latency, failures, retries, and business-level completion metrics. |
| [04- Dead Letter Queue Monitoring.md](./03-%20Amazon%20SQS/04-%20Dead%20Letter%20Queue%20Monitoring.md) | DLQ Monitoring | Configure and monitor DLQs, investigate failed messages, and implement controlled recovery and redrive procedures. |
| [05- CloudWatch Dashboards and Alarms.md](./03-%20Amazon%20SQS/05-%20CloudWatch%20Dashboards%20and%20Alarms.md) | Dashboards and Alarms | Operational dashboards and actionable alarms for queue health, consumers, and failure conditions. |
| [06- CloudTrail Auditing.md](./03-%20Amazon%20SQS/06-%20CloudTrail%20Auditing.md) | CloudTrail Auditing | Audit SQS management operations using CloudTrail and understand the limitations of message-level auditing. |
| [07- Consumer Auto Scaling.md](./03-%20Amazon%20SQS/07-%20Consumer%20Auto%20Scaling.md) | Consumer Auto Scaling | Scale SQS consumers using ECS, EKS, EC2 Auto Scaling, and Lambda event source mappings. |
| [08- Queue Cost and Capacity Optimization.md](./03-%20Amazon%20SQS/08-%20Queue%20Cost%20and%20Capacity%20Optimization.md) | Cost and Capacity Optimization | Optimize SQS request patterns, batching, polling, payload sizes, worker utilization, and operational costs. |
| [09- Production Operations Checklist.md](./03-%20Amazon%20SQS/09-%20Production%20Operations%20Checklist.md) | Production Operations Checklist | Production readiness checks, operational reviews, incident response procedures, security controls, and recovery practices. |

## Recommended Learning Order

For engineers new to operating AWS messaging services:

1. Start with **SQS monitoring architecture** to understand the fundamentals of queue observability.
2. Move to **Kinesis monitoring** for stream ingestion and consumer lag concepts.
3. Study **SNS monitoring** for fan-out notification pipelines.
4. Apply **DLQ monitoring** and **CloudTrail auditing** across all three services.
5. Configure **dashboards and alarms** to establish operational visibility.
6. Review **scaling, cost optimization, and production checklists** before deploying to production.

## Key Operational Signals

| Service | Critical Signal | What it Indicates |
|---|---|---|
| Kinesis | `GetRecords.IteratorAgeMilliseconds` | Consumer is falling behind the stream |
| Kinesis | `WriteProvisionedThroughputExceeded` | Producers are throttled — shard capacity exceeded |
| SNS | `NumberOfNotificationsFailed` | Delivery failures to subscribed endpoints |
| SNS | `NumberOfNotificationsFilteredOut` | Messages dropped by subscription filter policies |
| SQS | `ApproximateNumberOfMessagesVisible` | Queue backlog — consumers may be lagging |
| SQS | `ApproximateAgeOfOldestMessage` | Oldest unprocessed message — SLA risk indicator |
| SQS | DLQ `ApproximateNumberOfMessagesVisible` | Failed messages requiring investigation |

## Key Takeaways

- Monitor each messaging service at three layers: **infrastructure metrics**, **application-level telemetry**, and **business processing outcomes**.
- Treat iterator age (Kinesis), DLQ depth (SQS), and delivery failure rate (SNS) as primary health indicators.
- Use **CloudWatch dashboards and alarms** for real-time operational visibility and incident detection.
- Use **CloudTrail and AWS Config** for API auditing, change tracking, and configuration compliance.
- Design consumers for **at-least-once delivery** — idempotency, bounded retries, and DLQ recovery are required in all three services.
- Manage monitoring infrastructure (dashboards, alarms, IAM policies) through **infrastructure as code**.
