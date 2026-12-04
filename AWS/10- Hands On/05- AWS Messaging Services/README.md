# AWS Messaging Services — Hands-On Labs

## Overview

This directory contains practical, hands-on implementations for **Amazon Kinesis Data Streams**, **Amazon Simple Notification Service (SNS)**, and **Amazon Simple Queue Service (SQS)** using the AWS CLI and Python with Boto3.

Each section walks through resource provisioning, producer and consumer implementation, security and encryption configuration, CloudWatch monitoring, CloudTrail verification, and dependency-aware resource cleanup.

## Contents

| Section | Files | Focus |
|---|---|---|
| [01- Amazon Kinesis](./01-%20Amazon%20Kinesis/README.md) | 8 | Stream provisioning, Python Boto3 producers and consumers, retention and scaling, encryption and IAM, CloudWatch monitoring, multiple consumers, and CloudTrail cleanup. |
| [02- Amazon SNS](./02-%20Amazon%20SNS/README.md) | 9 | SNS-to-SQS fan-out lab, topic and subscription setup, publishing and receiving, message filtering, FIFO topics, SSE encryption, CloudWatch monitoring, Boto3 integration, and cleanup. |
| [03- Amazon SQS](./03-%20Amazon%20SQS/README.md) | 9 | End-to-end SQS lab, Standard and FIFO queues, sending/receiving messages, long polling and visibility timeout, DLQs, SSE encryption, CloudWatch monitoring, Python Boto3 producer/consumer with PostgreSQL idempotency, and cleanup. |

## Hands-On Architecture Overview

```mermaid
flowchart LR
    CLI["AWS CLI / Python Boto3"] --> K["Amazon Kinesis Data Streams"]
    CLI --> SNS["Amazon SNS Topic"]
    CLI --> SQS["Amazon SQS Queue"]

    SNS -->|Fan-out| SQS
    K --> KC["Kinesis Boto3 Consumers"]
    SQS --> SC["SQS Boto3 Consumers + PostgreSQL"]
    SQS -. repeated failure .-> DLQ["Dead-Letter Queue"]

    K --> CW["CloudWatch Metrics & Alarms"]
    SNS --> CW
    SQS --> CW
    CLI --> CT["CloudTrail Verification"]
```

## Section Summaries

### 01 — Amazon Kinesis

Hands-on labs for provisioning Kinesis Data Streams, publishing and consuming records with Python Boto3, configuring retention and scaling, applying IAM/KMS security, monitoring with CloudWatch, supporting multiple consumers, and cleaning up resources.

| File | Description |
|---|---|
| [01- Kinesis Data Streams Hands-On Lab.md](./01-%20Amazon%20Kinesis/01-%20Kinesis%20Data%20Streams%20Hands-On%20Lab.md) | End-to-end lab covering stream creation, producer implementation, consumer processing, checkpointing, IAM, encryption, monitoring, and cleanup. |
| [02- Creating Streams and Publishing Records.md](./01-%20Amazon%20Kinesis/02-%20Creating%20Streams%20and%20Publishing%20Records.md) | Stream provisioning, shard configuration, partition keys, record publishing, batch publishing, producer reliability, and transactional outbox integration. |
| [03- Reading Records with Python and Boto3.md](./01-%20Amazon%20Kinesis/03-%20Reading%20Records%20with%20Python%20and%20Boto3.md) | Consumer implementation using Boto3, shard discovery, iterators, record processing, checkpointing, idempotency, and recovery. |
| [04- Configuring Retention and Stream Scaling.md](./01-%20Amazon%20Kinesis/04-%20Configuring%20Retention%20and%20Stream%20Scaling.md) | Retention configuration, provisioned and on-demand capacity, shard scaling, hot partitions, consumer scaling, and capacity planning. |
| [05- Enabling Encryption and Testing IAM Permissions.md](./01-%20Amazon%20Kinesis/05-%20Enabling%20Encryption%20and%20Testing%20IAM%20Permissions.md) | Server-side encryption, KMS integration, IAM policies, permission verification, denied-operation testing, and security validation. |
| [06- Monitoring Streams with CloudWatch.md](./01-%20Amazon%20Kinesis/06-%20Monitoring%20Streams%20with%20CloudWatch.md) | Kinesis CloudWatch metrics, iterator age, throughput throttling, enhanced shard-level monitoring, dashboards, and alarms. |
| [07- Working with Multiple Consumers.md](./01-%20Amazon%20Kinesis/07-%20Working%20with%20Multiple%20Consumers.md) | Shared-throughput consumers, enhanced fan-out, independent checkpoints, consumer coordination, and failure isolation. |
| [08- CloudTrail Verification and Resource Cleanup.md](./01-%20Amazon%20Kinesis/08-%20CloudTrail%20Verification%20and%20Resource%20Cleanup.md) | CloudTrail event verification, audit logging, resource inventory, dependency-aware cleanup, and lifecycle management. |

### 02 — Amazon SNS

Hands-on labs for implementing SNS topics, SQS fan-out subscriptions, message filtering, FIFO ordering, server-side encryption, CloudWatch monitoring, Python Boto3 integration, and resource cleanup.

| File | Description |
|---|---|
| [01- SNS and SQS Fan-Out Hands-On Lab.md](./02-%20Amazon%20SNS/01-%20SNS%20and%20SQS%20Fan-Out%20Hands-On%20Lab.md) | End-to-end SNS-to-SQS fan-out lab: topic creation, queue subscriptions, resource policies, event publishing, independent consumers, DLQs, filtering, monitoring, and cleanup. |
| [02- Creating Topics and Subscriptions.md](./02-%20Amazon%20SNS/02-%20Creating%20Topics%20and%20Subscriptions.md) | Create SNS topics, configure subscriptions across protocols, manage subscription lifecycle, and set resource policies. |
| [03- Publishing and Receiving Messages.md](./02-%20Amazon%20SNS/03-%20Publishing%20and%20Receiving%20Messages.md) | Publish messages to topics, receive notifications in subscribers, and validate end-to-end delivery. |
| [04- Configuring Message Filtering.md](./02-%20Amazon%20SNS/04-%20Configuring%20Message%20Filtering.md) | Configure subscription filter policies, test attribute-based routing, and troubleshoot unexpected filtering. |
| [05- Configuring FIFO Topics.md](./02-%20Amazon%20SNS/05-%20Configuring%20FIFO%20Topics.md) | Create and configure FIFO topics, set message groups, manage deduplication IDs, and validate ordered delivery. |
| [06- Enabling Server-Side Encryption.md](./02-%20Amazon%20SNS/06-%20Enabling%20Server-Side%20Encryption.md) | Enable SSE on SNS topics, configure KMS keys, test encryption permissions, and validate secure message delivery. |
| [07- Monitoring SNS with CloudWatch.md](./02-%20Amazon%20SNS/07-%20Monitoring%20SNS%20with%20CloudWatch.md) | SNS CloudWatch metrics, delivery failure monitoring, subscription DLQ depth, dashboards, and alarms. |
| [08- Python Integration with Boto3.md](./02-%20Amazon%20SNS/08-%20Python%20Integration%20with%20Boto3.md) | Implement Python producers and consumers using Boto3, parse SNS notification envelopes, and handle delivery reliably. |
| [09- Validation and Resource Cleanup.md](./02-%20Amazon%20SNS/09-%20Validation%20and%20Resource%20Cleanup.md) | Validate end-to-end SNS delivery, verify CloudTrail audit records, and perform dependency-aware resource cleanup. |

### 03 — Amazon SQS

Hands-on labs for creating Standard and FIFO queues, sending and receiving messages, configuring long polling, visibility timeouts, DLQs, encryption, CloudWatch monitoring, Python/PostgreSQL idempotency, and cleanup.

| File | Description |
|---|---|
| [01- Amazon SQS Hands-On Lab.md](./03-%20Amazon%20SQS/01-%20Amazon%20SQS%20Hands-On%20Lab.md) | End-to-end SQS lab: queue creation, message send/receive, visibility timeout, DLQ configuration, encryption, monitoring, Python integration, and resource cleanup. |
| [02- Creating Standard and FIFO Queues.md](./03-%20Amazon%20SQS/02-%20Creating%20Standard%20and%20FIFO%20Queues.md) | Create Standard and FIFO queues, configure queue attributes, and understand queue-type selection. |
| [03- Sending and Receiving Messages.md](./03-%20Amazon%20SQS/03-%20Sending%20and%20Receiving%20Messages.md) | Send and receive messages using AWS CLI and Boto3, work with batch operations and message attributes. |
| [04- Configuring Long Polling and Visibility Timeout.md](./03-%20Amazon%20SQS/04-%20Configuring%20Long%20Polling%20and%20Visibility%20Timeout.md) | Configure long polling to reduce empty receives and tune visibility timeout for consumer processing duration. |
| [05- Creating and Configuring a Dead Letter Queue.md](./03-%20Amazon%20SQS/05-%20Creating%20and%20Configuring%20a%20Dead%20Letter%20Queue.md) | Create DLQs, configure redrive policies, test message routing on repeated failure, and manage DLQ recovery. |
| [06- Enabling Server-Side Encryption.md](./03-%20Amazon%20SQS/06-%20Enabling%20Server-Side%20Encryption.md) | Enable SSE on SQS queues, configure KMS keys, test encryption permissions, and validate secure message delivery. |
| [07- Monitoring Queue Health with CloudWatch.md](./03-%20Amazon%20SQS/07-%20Monitoring%20Queue%20Health%20with%20CloudWatch.md) | SQS CloudWatch metrics, queue backlog monitoring, oldest-message age alarms, and DLQ depth dashboards. |
| [08- Python Producer and Consumer Implementation.md](./03-%20Amazon%20SQS/08-%20Python%20Producer%20and%20Consumer%20Implementation.md) | Implement SQS producer and consumer using Python and Boto3 with long polling, visibility timeouts, batch operations, PostgreSQL-backed idempotent processing, DLQs, and transactional outbox. |
| [09- Validation and Resource Cleanup.md](./03-%20Amazon%20SQS/09-%20Validation%20and%20Resource%20Cleanup.md) | Validate end-to-end SQS message processing, verify CloudTrail audit records, and perform dependency-aware resource cleanup. |

## Prerequisites

- AWS account with permissions for Kinesis, SNS, SQS, KMS, CloudWatch, and CloudTrail.
- AWS CLI v2 installed and configured (`aws sts get-caller-identity`).
- Python 3.10+ with `boto3` installed.
- PostgreSQL (for transactional outbox and consumer idempotency exercises).

## Key Takeaways

- Always test **failure modes** (visibility timeout expiry, duplicate delivery, denied IAM/KMS actions, DLQ routing) as part of hands-on labs.
- Use **environment-based configuration and IAM roles** — never commit credentials or secrets.
- Always run the **validation and cleanup** steps at the end of each lab to avoid leaving idle billable AWS resources running.
