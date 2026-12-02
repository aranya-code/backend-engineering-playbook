# AWS Messaging Services — Troubleshooting

## Overview

This directory contains production troubleshooting documentation for the three core AWS messaging services: **Amazon Kinesis Data Streams**, **Amazon Simple Notification Service (SNS)**, and **Amazon Simple Queue Service (SQS)**.

The guides provide structured investigation procedures, AWS CLI diagnostic commands, root-cause analysis patterns, and controlled remediation steps for failures commonly encountered in event-driven and asynchronous backend architectures.

## Contents

| Section | Files | Focus |
|---|---|---|
| [01- Amazon Kinesis](./01-%20Amazon%20Kinesis/README.md) | 13 | Ingestion failures, write/read throttling, hot shards, consumer lag, iterator age, duplicate records, retention, Lambda consumers, Firehose delivery, IAM/KMS, and production diagnostic commands. |
| [02- Amazon SNS](./02-%20Amazon%20SNS/README.md) | 14 | Delivery failures, subscription confirmation, IAM errors, topic configuration, message filtering, HTTP/Lambda/SQS endpoint failures, encryption, duplicate delivery, topic recovery, and monitoring gaps. |
| [03- Amazon SQS](./03-%20Amazon%20SQS/README.md) | 15 | Messages not appearing, consumer failures, duplicate processing, visibility timeout, message deletion, DLQ/redrive, IAM/KMS errors, empty receives, queue backlog, S3 events, Lambda processing, and production diagnostic commands. |

## Troubleshooting Architecture

```mermaid
flowchart TD
    INC["Production Incident"] --> ID["Identify Service and Symptom"]
    ID --> K["Kinesis\n(streaming ingestion / consumer lag)"]
    ID --> S["SNS\n(notification delivery / filtering)"]
    ID --> Q["SQS\n(message delivery / consumer processing)"]

    K --> KA["Inspect Stream, Shards, Producers"]
    KA --> KB["Check CloudWatch: throttling, iterator age"]
    KB --> KC["Diagnose Lambda / Firehose / KMS"]
    KC --> KR["Apply Controlled Remediation"]

    S --> SA["Verify Publisher, Topic ARN, IAM"]
    SA --> SB["Inspect Subscriptions and Filter Policies"]
    SB --> SC["Check Delivery Metrics and Endpoint Logs"]
    SC --> SR["Apply Controlled Remediation"]

    Q --> QA["Verify Queue URL, Producer, Consumer"]
    QA --> QB["Inspect Visibility Timeout, DLQ Config"]
    QB --> QC["Check IAM, KMS, CloudWatch Metrics"]
    QC --> QR["Apply Controlled Remediation"]

    KR --> DOC["Document Root Cause and Recovery"]
    SR --> DOC
    QR --> DOC
```

## Section Summaries

### 01 — Amazon Kinesis

Troubleshooting guides for Kinesis Data Streams and Amazon Data Firehose covering the full streaming pipeline from producer ingestion to consumer processing and delivery.

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./01-%20Amazon%20Kinesis/01-%20Troubleshooting%20Methodology.md) | Systematic troubleshooting approach for Kinesis resources, producers, consumers, and delivery pipelines. |
| [02- Write and Read Throttling.md](./01-%20Amazon%20Kinesis/02-%20Write%20and%20Read%20Throttling.md) | Diagnose producer and consumer throughput throttling, shard limits, and capacity constraints. |
| [03- Hot Shards and Uneven Record Distribution.md](./01-%20Amazon%20Kinesis/03-%20Hot%20Shards%20and%20Uneven%20Record%20Distribution.md) | Investigate partition-key distribution problems, hot shards, and uneven traffic patterns. |
| [04- High Consumer Lag and Iterator Age.md](./01-%20Amazon%20Kinesis/04-%20High%20Consumer%20Lag%20and%20Iterator%20Age.md) | Consumer backlog, iterator age, processing bottlenecks, and checkpoint progression. |
| [05- Access Denied and IAM Permission Errors.md](./01-%20Amazon%20Kinesis/05-%20Access%20Denied%20and%20IAM%20Permission%20Errors.md) | Troubleshoot IAM roles, resource policies, trust relationships, and authorization failures. |
| [06- Stream and Resource Availability Issues.md](./01-%20Amazon%20Kinesis/06-%20Stream%20and%20Resource%20Availability%20Issues.md) | Investigate stream lifecycle states, resource availability, provisioning, and service-level failures. |
| [07- Encryption and KMS Errors.md](./01-%20Amazon%20Kinesis/07-%20Encryption%20and%20KMS%20Errors.md) | KMS permissions, key policies, encryption configuration, and encryption-related failures. |
| [08- Duplicate Records and Processing Failures.md](./01-%20Amazon%20Kinesis/08-%20Duplicate%20Records%20and%20Processing%20Failures.md) | Duplicate delivery, at-least-once processing, idempotency, retries, and failed-record recovery. |
| [09- Retention and Expired Records.md](./01-%20Amazon%20Kinesis/09-%20Retention%20and%20Expired%20Records.md) | Retention configuration, expired records, replay limitations, and recovery strategies. |
| [10- Low Throughput and High Costs.md](./01-%20Amazon%20Kinesis/10-%20Low%20Throughput%20and%20High%20Costs.md) | Throughput inefficiencies, shard utilization, capacity planning, and cost optimization. |
| [11- Lambda Consumer Failures.md](./01-%20Amazon%20Kinesis/11-%20Lambda%20Consumer%20Failures.md) | Lambda event source mappings, invocation errors, retries, partial batch failures, and concurrency. |
| [12- Firehose Delivery Failures.md](./01-%20Amazon%20Kinesis/12-%20Firehose%20Delivery%20Failures.md) | Firehose destination failures, transformation errors, buffering delays, IAM permissions, and backup recovery. |
| [13- Production Diagnostic Commands.md](./01-%20Amazon%20Kinesis/13-%20Production%20Diagnostic%20Commands.md) | AWS CLI, CloudWatch, Boto3, SQL, and networking commands for production Kinesis incident investigation. |

### 02 — Amazon SNS

Troubleshooting guides for SNS topics, subscriptions, delivery endpoints, message filtering, encryption, duplicate delivery, and operational monitoring gaps.

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./02-%20Amazon%20SNS/01-%20Troubleshooting%20Methodology.md) | Systematic troubleshooting approach for SNS topics, subscriptions, publishers, delivery pipelines, and consumer integrations. |
| [02- Message Delivery Failures.md](./02-%20Amazon%20SNS/02-%20Message%20Delivery%20Failures.md) | Diagnose SNS message delivery failures, endpoint unavailability, delivery retries, and subscription DLQ behavior. |
| [03- Pending Subscription Confirmation.md](./02-%20Amazon%20SNS/03-%20Pending%20Subscription%20Confirmation.md) | Subscriptions remaining pending: lifecycle, endpoint confirmation, protocol-specific behavior, and common configuration problems. |
| [04- AccessDenied and IAM Permission Errors.md](./02-%20Amazon%20SNS/04-%20AccessDenied%20and%20IAM%20Permission%20Errors.md) | Diagnose SNS authorization failures involving IAM policies, topic resource policies, cross-account access, and KMS permissions. |
| [05- Invalid Topic ARN and Configuration Errors.md](./02-%20Amazon%20SNS/05-%20Invalid%20Topic%20ARN%20and%20Configuration%20Errors.md) | Malformed topic ARNs, nonexistent topics, incorrect accounts or Regions, and encryption configuration errors. |
| [06- Unexpected Message Filtering.md](./02-%20Amazon%20SNS/06-%20Unexpected%20Message%20Filtering.md) | Unexpected filtering caused by incorrect filter policies, message attributes, body structure, scope, and eventual consistency. |
| [07- HTTP and HTTPS Endpoint Delivery Failures.md](./02-%20Amazon%20SNS/07-%20HTTP%20and%20HTTPS%20Endpoint%20Delivery%20Failures.md) | HTTP/HTTPS endpoint delivery failures, TLS issues, endpoint reachability, and subscription confirmation problems. |
| [08- Lambda Subscription Failures.md](./02-%20Amazon%20SNS/08-%20Lambda%20Subscription%20Failures.md) | Lambda subscription failures: function permissions, invocation errors, concurrency throttling, and DLQ behavior. |
| [09- SQS Subscription Delivery Failures.md](./02-%20Amazon%20SNS/09-%20SQS%20Subscription%20Delivery%20Failures.md) | SNS-to-SQS delivery failures, queue resource policies, encryption compatibility, and redrive configuration. |
| [10- Encryption and KMS Errors.md](./02-%20Amazon%20SNS/10-%20Encryption%20and%20KMS%20Errors.md) | SNS SSE-KMS failures, missing cryptographic permissions, KMS key policies, and encrypted topic integrations. |
| [11- Duplicate Message Delivery.md](./02-%20Amazon%20SNS/11-%20Duplicate%20Message%20Delivery.md) | Duplicate notification delivery, at-least-once delivery semantics, and consumer idempotency requirements. |
| [12- Topic Deletion and Recovery Issues.md](./02-%20Amazon%20SNS/12-%20Topic%20Deletion%20and%20Recovery%20Issues.md) | Accidental topic deletion, subscription loss, ARN reuse behavior, and recovery procedures. |
| [13- CloudWatch Alarm and Monitoring Failures.md](./02-%20Amazon%20SNS/13-%20CloudWatch%20Alarm%20and%20Monitoring%20Failures.md) | CloudWatch metric gaps, alarm misconfigurations, and missing SNS delivery feedback. |
| [14- Production Diagnostic Commands.md](./02-%20Amazon%20SNS/14-%20Production%20Diagnostic%20Commands.md) | AWS CLI, CloudWatch, Boto3, and CloudTrail commands for production SNS incident investigation. |

### 03 — Amazon SQS

Troubleshooting guides for SQS queues covering message delivery failures, consumer issues, visibility timeout, DLQ/redrive, authorization, encryption, backlog, S3 events, and Lambda processing failures.

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./03-%20Amazon%20SQS/01-%20Troubleshooting%20Methodology.md) | Systematic troubleshooting approach for SQS queues, producers, consumers, DLQs, and authorization failures. |
| [02- Messages Not Appearing in Queues.md](./03-%20Amazon%20SQS/02-%20Messages%20Not%20Appearing%20in%20Queues.md) | Diagnose queues not receiving messages: producer failures, incorrect queue URLs, permissions, and configuration issues. |
| [03- Consumers Unable to Receive Messages.md](./03-%20Amazon%20SQS/03-%20Consumers%20Unable%20to%20Receive%20Messages.md) | Consumer polling failures, worker availability, receive permissions, and message-processing problems. |
| [04- Duplicate Message Processing.md](./03-%20Amazon%20SQS/04-%20Duplicate%20Message%20Processing.md) | Duplicate message delivery, at-least-once delivery semantics, and consumer idempotency requirements. |
| [05- Messages Reappearing After Processing.md](./03-%20Amazon%20SQS/05-%20Messages%20Reappearing%20After%20Processing.md) | Repeated message delivery, failed deletion, visibility timeout expiration, and duplicate processing. |
| [06- Message Deletion Failures.md](./03-%20Amazon%20SQS/06-%20Message%20Deletion%20Failures.md) | Message deletion failures, receipt handle expiry, and processing-acknowledgement issues. |
| [07- Visibility Timeout Issues.md](./03-%20Amazon%20SQS/07-%20Visibility%20Timeout%20Issues.md) | Visibility timeout misconfiguration, long-running consumers, and premature message redelivery. |
| [08- Dead Letter Queue and Redrive Failures.md](./03-%20Amazon%20SQS/08-%20Dead%20Letter%20Queue%20and%20Redrive%20Failures.md) | Failed managed redrive tasks, queue compatibility, IAM permissions, KMS dependencies, and controlled message recovery. |
| [09- AccessDenied and IAM Permission Errors.md](./03-%20Amazon%20SQS/09-%20AccessDenied%20and%20IAM%20Permission%20Errors.md) | SQS authorization failures: identity policies, queue policies, permissions boundaries, SCPs, VPC endpoint policies, and cross-account access. |
| [10- KMS Encryption Permission Errors.md](./03-%20Amazon%20SQS/10-%20KMS%20Encryption%20Permission%20Errors.md) | SSE-KMS failures, missing cryptographic permissions, KMS key policies, grants, and encrypted queue integrations. |
| [11- High Empty Receives and Polling Issues.md](./03-%20Amazon%20SQS/11-%20High%20Empty%20Receives%20and%20Polling%20Issues.md) | Excessive empty receive responses, polling configuration issues, and long-polling optimization. |
| [12- High Queue Backlog.md](./03-%20Amazon%20SQS/12-%20High%20Queue%20Backlog.md) | Growing queue depth, insufficient consumer capacity, processing bottlenecks, and message-age increases. |
| [13- Amazon S3 Event Delivery Failures.md](./03-%20Amazon%20SQS/13-%20Amazon%20S3%20Event%20Delivery%20Failures.md) | S3 event notification delivery to SQS: bucket configurations, queue resource policies, and delivery failures. |
| [14- Lambda Message Processing Failures.md](./03-%20Amazon%20SQS/14-%20Lambda%20Message%20Processing%20Failures.md) | Lambda event source mapping failures, invocation errors, partial batch failures, concurrency throttling, and DLQ behavior. |
| [15- Production Diagnostic Commands.md](./03-%20Amazon%20SQS/15-%20Production%20Diagnostic%20Commands.md) | AWS CLI commands for inspecting queues, messages, visibility timeouts, DLQs, IAM permissions, KMS configuration, and CloudWatch metrics. |

## Common Failure Patterns

| Symptom | Service | Primary investigation |
|---|---|---|
| Messages not arriving at consumer | Kinesis / SQS | Producer IAM, queue/stream URL, write throttling |
| Consumer falling behind | Kinesis / SQS | Iterator age, queue backlog, consumer scaling |
| Notifications not delivered | SNS | Subscription confirmation, endpoint health, delivery metrics |
| Messages unexpectedly filtered | SNS | Filter policy scope, message attribute structure |
| Messages redelivered repeatedly | SQS / Kinesis | Visibility timeout, failed deletion, idempotency |
| Authorization failures | All | IAM identity policy, resource policy, KMS key policy |
| Encryption errors | All | KMS key state, grants, cross-account key policies |
| DLQ filling up | SQS / SNS | Root-cause investigation before redrive |
| Lambda consumer errors | Kinesis / SQS / SNS | Event source mapping, function permissions, concurrency |

## Production Troubleshooting Principles

- Always start with `aws sts get-caller-identity` to confirm the active AWS identity and account.
- Inspect resource configuration before changing it — verify runtime state rather than relying on deployment output or Terraform state.
- Diagnose **producer**, **service**, and **consumer** failures independently before concluding which layer is at fault.
- Keep diagnostic commands read-only; apply configuration changes through controlled, versioned deployment processes.
- Correlate CloudWatch metrics, CloudTrail events, and structured application logs to identify the actual failure boundary.
- Treat DLQ messages as data to investigate, not discard — understand the root cause before redriving.
- Validate recovery through actual business-level processing, not just API responses or metric normalization.

## Key Takeaways

- SNS, SQS, and Kinesis share common failure patterns — IAM/KMS errors, duplicate delivery, and consumer lag — but each requires service-specific investigation procedures.
- Use the **Troubleshooting Methodology** document in each section as the starting point for structured incident investigation.
- Use the **Production Diagnostic Commands** document in each section for ready-to-run CLI commands during incidents.
- Design consumers for **at-least-once delivery** across all three services — idempotency and DLQ recovery are essential, not optional.
