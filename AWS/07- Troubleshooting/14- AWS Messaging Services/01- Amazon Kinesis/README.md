# README

## Overview

This directory contains production troubleshooting documentation for **Amazon Kinesis Data Streams** and **Amazon Data Firehose**.

It provides practical guidance for diagnosing streaming ingestion failures, shard throttling, consumer lag, duplicate processing, retention issues, Lambda integration failures, and Firehose delivery problems.

The documentation is intended for backend engineers, cloud engineers, and SREs responsible for operating AWS-based streaming architectures.

## Documentation Structure

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./01-%20Troubleshooting%20Methodology.md) | Establishes a systematic troubleshooting approach for Kinesis resources, producers, consumers, and delivery pipelines. |
| [02- Write and Read Throttling.md](./02-%20Write%20and%20Read%20Throttling.md) | Diagnoses producer and consumer throughput throttling, shard limits, and capacity constraints. |
| [03- Hot Shards and Uneven Record Distribution.md](./03-%20Hot%20Shards%20and%20Uneven%20Record%20Distribution.md) | Investigates partition-key distribution problems, hot shards, and uneven traffic patterns. |
| [04- High Consumer Lag and Iterator Age.md](./04-%20High%20Consumer%20Lag%20and%20Iterator%20Age.md) | Covers consumer backlog, iterator age, processing bottlenecks, and checkpoint progression. |
| [05- Access Denied and IAM Permission Errors.md](./05-%20Access%20Denied%20and%20IAM%20Permission%20Errors.md) | Troubleshoots IAM roles, resource policies, trust relationships, and authorization failures. |
| [06- Stream and Resource Availability Issues.md](./06-%20Stream%20and%20Resource%20Availability%20Issues.md) | Investigates stream lifecycle states, resource availability, provisioning, and service-level failures. |
| [07- Encryption and KMS Errors.md](./07-%20Encryption%20and%20KMS%20Errors.md) | Covers KMS permissions, key policies, encryption configuration, and encryption-related failures. |
| [08- Duplicate Records and Processing Failures.md](./08-%20Duplicate%20Records%20and%20Processing%20Failures.md) | Explains duplicate delivery, at-least-once processing, idempotency, retries, and failed-record recovery. |
| [09- Retention and Expired Records.md](./09-%20Retention%20and%20Expired%20Records.md) | Covers retention configuration, expired records, replay limitations, and recovery strategies. |
| [10- Low Throughput and High Costs.md](./10-%20Low%20Throughput%20and%20High%20Costs.md) | Investigates throughput inefficiencies, shard utilization, capacity planning, and cost optimization. |
| [11- Lambda Consumer Failures.md](./11-%20Lambda%20Consumer%20Failures.md) | Troubleshoots Lambda event source mappings, invocation errors, retries, partial batch failures, and concurrency. |
| [12- Firehose Delivery Failures.md](./12-%20Firehose%20Delivery%20Failures.md) | Diagnoses Firehose destination failures, transformation errors, buffering delays, IAM permissions, and backup recovery. |
| [13- Production Diagnostic Commands.md](./13-%20Production%20Diagnostic%20Commands.md) | Provides AWS CLI, CloudWatch, Boto3, SQL, and networking commands for production incident investigation. |

## Troubleshooting Coverage

### Kinesis Data Streams

The documentation covers the operational lifecycle of a streaming pipeline:

- Stream creation, availability, and configuration.
- Producer ingestion and write throttling.
- Partition-key distribution and hot shards.
- Shard capacity and read throughput.
- Consumer lag and iterator age.
- Consumer checkpointing and processing failures.
- Duplicate records and idempotent processing.
- Retention limits and expired records.
- IAM authorization and KMS encryption.
- Lambda event source mappings and consumer concurrency.

### Amazon Data Firehose

Firehose troubleshooting focuses on managed delivery pipelines:

- Destination availability and delivery failures.
- S3, Redshift, OpenSearch, and HTTP endpoint integration.
- Lambda transformation failures.
- Buffering and delivery latency.
- IAM and KMS permission issues.
- VPC networking and destination connectivity.
- Retry behavior and failed-record backups.
- Record recovery and duplicate prevention.
- Delivery monitoring and operational validation.

## Recommended Troubleshooting Workflow

Use a consistent diagnostic sequence instead of immediately changing stream configuration or increasing capacity.

```mermaid
flowchart TD
    A[Production Incident] --> B[Identify AWS Account and Region]
    B --> C[Inspect Resource Configuration]
    C --> D[Check CloudWatch Metrics]
    D --> E{Ingestion Healthy?}
    E -->|No| F[Investigate Producers and IAM]
    E -->|Yes| G{Consumer or Delivery Healthy?}
    G -->|No| H[Investigate Shards, Consumers, or Firehose]
    G -->|Yes| I[Validate Downstream Data]
    H --> J[Inspect Logs and Failure Details]
    J --> K[Identify Root Cause]
    F --> K
    I --> L[Check Data Completeness]
    K --> M[Apply Controlled Remediation]
    M --> L
    L --> N[Verify Recovery and Document Incident]
```

Recommended investigation order:

1. Confirm the AWS account, role, and Region.
2. Identify the affected stream, consumer, or delivery stream.
3. Inspect resource status and configuration.
4. Check CloudWatch metrics for ingestion, throttling, lag, and delivery freshness.
5. Inspect producer, consumer, Lambda, and Firehose logs.
6. Verify IAM, KMS, networking, and destination configuration.
7. Identify the root cause before changing production resources.
8. Apply controlled remediation and validate data completeness.

## Production Diagnostic Reference

| Diagnostic area | Primary tools | Important checks |
|---|---|---|
| Resource inspection | AWS CLI, Boto3 | Stream status, shard count, retention, destination configuration |
| Producer health | CloudWatch, application logs | Incoming records, write throttling, API failures |
| Shard distribution | Kinesis API, CloudWatch | Partition-key distribution, hot shards, shard capacity |
| Consumer health | CloudWatch, KCL logs | Iterator age, checkpoint progression, processing throughput |
| Lambda consumers | Lambda CLI, CloudWatch Logs | Invocation errors, throttles, mapping state, retries |
| Firehose delivery | Firehose CLI, CloudWatch | Delivery freshness, destination failures, transformation errors |
| Authorization | IAM, KMS, CloudTrail | Role permissions, trust policies, key policies |
| Networking | EC2 CLI, DNS tools, `curl` | VPC configuration, routes, security groups, endpoint connectivity |
| Data integrity | S3, PostgreSQL, application metrics | Missing records, duplicates, replay completeness |

## Operational Best Practices

- Monitor ingestion and delivery independently. Successful ingestion does not guarantee successful downstream processing.
- Track consumer lag, iterator age, and delivery freshness against explicit service-level objectives.
- Use stable application event identifiers and idempotent processing to tolerate retries and duplicate delivery.
- Preserve failed records using appropriate backup and recovery mechanisms.
- Validate IAM and KMS permissions whenever resource ownership, account boundaries, or encryption configuration changes.
- Avoid unnecessary shard changes before investigating partition-key distribution and actual throughput.
- Use structured logs and correlate failures with timestamps, stream names, shard identifiers, and event identifiers.
- Test replay and recovery procedures before relying on them during production incidents.
- Keep diagnostic commands read-only by default and apply infrastructure changes through controlled deployment processes.

## Key Takeaways

- Diagnose Kinesis ingestion, shard capacity, consumer processing, and Firehose delivery as separate operational stages.
- Use CloudWatch metrics, service logs, and resource configuration together to establish root cause.
- Treat retries and duplicate delivery as normal distributed-system behavior; design consumers to be idempotent.
- Preserve failed records and validate recovery procedures to protect data completeness.
- Use controlled, observable, and least-privilege operational practices when troubleshooting production streaming systems.