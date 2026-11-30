# README

## Overview

This directory contains production-oriented operational documentation for **Amazon Simple Notification Service (SNS)**. It focuses on monitoring, auditing, troubleshooting, reliability, and operational management of SNS-based messaging systems.

The documentation is intended for backend engineers and cloud engineers responsible for operating event-driven architectures, microservices, and distributed notification pipelines on AWS.

## Documentation Structure

| File | Description |
|---|---|
| [01- SNS Monitoring Architecture and Metrics.md](./01-%20SNS%20Monitoring%20Architecture%20and%20Metrics.md) | SNS monitoring architecture, CloudWatch metrics, metric dimensions, and application-level observability. |
| [02- Message Publishing and Delivery Monitoring.md](./02-%20Message%20Publishing%20and%20Delivery%20Monitoring.md) | Monitoring message publishing, delivery outcomes, retries, failures, and endpoint delivery behavior. |
| [03- Subscription Health Monitoring.md](./03-%20Subscription%20Health%20Monitoring.md) | Subscription health, endpoint availability, subscription configuration, and delivery troubleshooting. |
| [04- Message Filtering Monitoring.md](./04-%20Message%20Filtering%20Monitoring.md) | Monitoring subscription filter policies, filtered notifications, and unexpected filtering behavior. |
| [05- CloudWatch Dashboards and Alarms.md](./05-%20CloudWatch%20Dashboards%20and%20Alarms.md) | Building operational dashboards, configuring CloudWatch alarms, and monitoring SNS delivery health. |
| [06- CloudTrail and AWS Config Auditing.md](./06-%20CloudTrail%20and%20AWS%20Config%20Auditing.md) | Auditing SNS API activity, tracking configuration changes, detecting drift, and enforcing compliance. |
| [07- Production Notification Monitoring.md](./07-%20Production%20Notification%20Monitoring.md) | End-to-end production notification monitoring, consumer observability, latency, DLQ recovery, and incident response. |

## Recommended Reading Order

Follow the sequence below when developing an operational monitoring strategy:

1. **Monitoring foundations** — Understand SNS monitoring architecture and available CloudWatch metrics.
2. **Publishing and delivery** — Monitor producer behavior and notification delivery outcomes.
3. **Subscription health** — Identify endpoint failures and subscription-level problems.
4. **Message filtering** — Distinguish intentional filtering from unexpected notification loss.
5. **Dashboards and alarms** — Build operational visibility and automated alerting.
6. **Auditing and compliance** — Track administrative activity and configuration drift.
7. **Production monitoring** — Establish end-to-end observability and incident recovery procedures.

## Key Operational Areas

| Area | Primary AWS services and tools | Engineering focus |
|---|---|---|
| Metrics and monitoring | Amazon SNS, Amazon CloudWatch | Publishing, delivery, filtering, and failure metrics |
| Dashboards and alerting | CloudWatch Dashboards, CloudWatch Alarms | Operational visibility and incident detection |
| Subscription monitoring | SNS, SQS, Lambda | Endpoint availability and delivery health |
| Auditing | AWS CloudTrail | API activity and administrative changes |
| Configuration compliance | AWS Config | Configuration history and compliance evaluation |
| Application observability | Python, Boto3, CloudWatch, OpenTelemetry | Publish latency, processing failures, and correlation |
| Recovery | SNS DLQs, SQS DLQs | Failed notification investigation and replay |

## Production Monitoring Principles

- Monitor publishing, delivery, and business processing as separate stages.
- Combine native SNS metrics with endpoint-specific and application-level telemetry.
- Use structured logs, stable event IDs, and correlation IDs for troubleshooting.
- Implement idempotent consumers to handle duplicate notification processing.
- Monitor dead-letter queues and maintain controlled replay procedures.
- Use CloudTrail and AWS Config for complementary auditing and configuration compliance.
- Manage dashboards, alarms, and monitoring infrastructure through infrastructure as code.

## Key Takeaways

- SNS operational monitoring requires visibility across producers, topics, subscriptions, endpoints, and consumers.
- CloudWatch provides metrics, dashboards, and alarms for detecting notification delivery problems.
- CloudTrail and AWS Config provide complementary API auditing and configuration compliance capabilities.
- Application-level observability is necessary to verify successful business processing.
- Production readiness requires actionable alarms, secure audit records, idempotent processing, and tested recovery procedures.