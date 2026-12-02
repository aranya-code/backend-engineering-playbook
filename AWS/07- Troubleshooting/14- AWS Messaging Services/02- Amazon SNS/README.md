# README

## Overview

This directory contains troubleshooting documentation for Amazon Simple Notification Service (SNS). It focuses on diagnosing topic configuration problems, subscription behavior, message filtering, delivery failures, and operational issues commonly encountered in event-driven backend architectures.

SNS is frequently used to decouple microservices, distribute domain events, and implement fan-out messaging patterns. Troubleshooting requires understanding the complete messaging lifecycle, including publishers, topics, subscription policies, delivery protocols, and downstream consumers.

The documents in this directory provide practical investigation procedures, AWS CLI commands, configuration checks, and production-oriented remediation guidance.

## Documentation Structure

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./01-%20Troubleshooting%20Methodology.md) | Systematic troubleshooting approach for SNS topics, subscriptions, publishers, delivery pipelines, and consumer integrations. |
| [02- Message Delivery Failures.md](./02-%20Message%20Delivery%20Failures.md) | Diagnose SNS message delivery failures, endpoint unavailability, delivery retries, and subscription DLQ behavior. |
| [03- Pending Subscription Confirmation.md](./03-%20Pending%20Subscription%20Confirmation.md) | Investigates subscriptions that remain pending confirmation: lifecycle, endpoint confirmation, protocol-specific behavior, and common configuration problems. |
| [04- AccessDenied and IAM Permission Errors.md](./04-%20AccessDenied%20and%20IAM%20Permission%20Errors.md) | Diagnoses SNS authorization failures involving IAM identity policies, topic resource policies, cross-account access, service principals, and KMS permissions. |
| [05- Invalid Topic ARN and Configuration Errors.md](./05-%20Invalid%20Topic%20ARN%20and%20Configuration%20Errors.md) | Troubleshoots malformed topic ARNs, nonexistent topics, incorrect AWS accounts or Regions, topic configuration problems, and encryption issues. |
| [06- Unexpected Message Filtering.md](./06-%20Unexpected%20Message%20Filtering.md) | Explains unexpected message filtering caused by incorrect filter policies, message attributes, message body structure, filter policy scope, data types, and eventual consistency. |
| [07- HTTP and HTTPS Endpoint Delivery Failures.md](./07-%20HTTP%20and%20HTTPS%20Endpoint%20Delivery%20Failures.md) | Troubleshoot HTTP/HTTPS endpoint delivery failures, TLS issues, endpoint reachability, and subscription confirmation problems. |
| [08- Lambda Subscription Failures.md](./08-%20Lambda%20Subscription%20Failures.md) | Diagnose Lambda subscription failures: function permissions, invocation errors, concurrency throttling, and DLQ behavior. |
| [09- SQS Subscription Delivery Failures.md](./09-%20SQS%20Subscription%20Delivery%20Failures.md) | Investigate SNS-to-SQS delivery failures, queue resource policies, encryption compatibility, and redrive configuration. |
| [10- Encryption and KMS Errors.md](./10-%20Encryption%20and%20KMS%20Errors.md) | Troubleshoot SNS SSE-KMS failures, missing cryptographic permissions, KMS key policies, and encrypted topic integrations. |
| [11- Duplicate Message Delivery.md](./11-%20Duplicate%20Message%20Delivery.md) | Diagnose duplicate notification delivery, at-least-once delivery semantics, and consumer idempotency requirements. |
| [12- Topic Deletion and Recovery Issues.md](./12-%20Topic%20Deletion%20and%20Recovery%20Issues.md) | Investigate accidental topic deletion, subscription loss, ARN reuse behavior, and recovery procedures. |
| [13- CloudWatch Alarm and Monitoring Failures.md](./13-%20CloudWatch%20Alarm%20and%20Monitoring%20Failures.md) | Diagnose CloudWatch metric gaps, alarm misconfigurations, and missing SNS delivery feedback. |
| [14- Production Diagnostic Commands.md](./14-%20Production%20Diagnostic%20Commands.md) | AWS CLI, CloudWatch, Boto3, and CloudTrail commands for production SNS incident investigation. |

## SNS Troubleshooting Architecture

SNS troubleshooting should follow the message lifecycle from publisher to subscriber.

```mermaid
flowchart TD
    P["Backend Publisher"] --> T["SNS Topic"]
    T --> A["Topic Authorization"]
    A --> F["Subscription Filter Policy"]
    F --> D["SNS Delivery"]
    D --> S["Subscriber Endpoint"]

    F -->|No match| X["Message Filtered Out"]
    D -->|Delivery failure| R["SNS Retry Mechanism"]
    R --> DLQ["Subscription Delivery DLQ"]

    S --> C["Consumer Processing"]
    C --> Q["Application-Level Failure Handling"]
```

Each stage represents a separate failure boundary:

| Stage | Common problems | Primary investigation |
|---|---|---|
| Publisher | Invalid topic ARN, wrong Region, missing permissions | Application configuration, AWS identity, SNS API response |
| Topic | Incorrect resource policy, encryption configuration | Topic attributes, IAM, KMS |
| Subscription | Pending confirmation, incorrect endpoint | Subscription attributes and endpoint configuration |
| Filtering | Unexpected message exclusion | Filter policy and scope, published attributes or JSON body |
| Delivery | Endpoint unavailable, permission failure | SNS delivery metrics, endpoint logs, resource policies |
| Consumer | Processing errors, duplicate events | Consumer logs, idempotency, application retry strategy |

## Core Troubleshooting Workflow

Use the following investigation sequence when an SNS integration behaves unexpectedly.

1. **Verify the publisher:** Confirm the application uses the intended AWS account, Region, topic ARN, and IAM role.
2. **Verify the topic:** Inspect topic attributes, resource policies, and encryption configuration.
3. **Verify the subscription:** Confirm that the subscription exists, is confirmed, and references the intended endpoint.
4. **Inspect filtering:** Check `FilterPolicy` and `FilterPolicyScope` against the actual published message structure.
5. **Inspect delivery:** Review SNS delivery metrics and endpoint-specific logs.
6. **Inspect consumer processing:** Determine whether the message reached the endpoint but failed during application processing.

Useful diagnostic commands:

```bash
aws sts get-caller-identity

aws sns list-topics \
  --region ap-south-1

aws sns get-topic-attributes \
  --topic-arn <topic-arn> \
  --region ap-south-1

aws sns list-subscriptions-by-topic \
  --topic-arn <topic-arn> \
  --region ap-south-1

aws sns get-subscription-attributes \
  --subscription-arn <subscription-arn> \
  --region ap-south-1
```

These commands inspect different parts of the SNS configuration. A successful topic lookup does not prove that publishing or subscriber delivery will succeed.

## Important Engineering Considerations

### Message Delivery

- SNS standard topics provide at-least-once delivery.
- Consumers must tolerate duplicate notifications.
- Publishing success confirms acceptance by SNS, not successful business processing.
- Delivery retries and consumer processing retries are separate mechanisms.
- Subscription delivery failures should be distinguished from intentional filter exclusions.

### Filtering

- Filter policies are evaluated independently for each subscription.
- `MessageAttributes` and `MessageBody` are separate filter policy scopes.
- Multiple policy properties use AND logic.
- Multiple accepted values for one property use OR logic.
- Filter policy changes are eventually consistent.
- Filtered messages are not subscription delivery failures and do not enter the subscription delivery DLQ.

### Security

- Apply least-privilege IAM permissions to publishers and subscribers.
- Use narrowly scoped topic resource policies.
- Restrict service-principal access with conditions such as `aws:SourceArn` and `aws:SourceAccount` where applicable.
- Treat KMS permissions as a separate authorization boundary.
- Avoid exposing credentials, sensitive message bodies, or unrestricted endpoint information in diagnostic logs.

### Monitoring

Use CloudWatch metrics, CloudTrail, and application logs together.

| Monitoring source | Purpose |
|---|---|
| CloudWatch SNS metrics | Inspect publishing activity, delivery failures, and filtering behavior. |
| CloudTrail | Investigate SNS API calls, caller identities, and configuration changes where recorded. |
| Publisher logs | Identify topic ARN, event ID, request ID, and publishing errors. |
| Subscriber logs | Determine whether notifications reached the application and how they were processed. |
| Infrastructure state | Compare deployed topic and subscription configuration with intended configuration. |

## Production Troubleshooting Principles

- Capture the exact AWS error code and request ID before changing infrastructure.
- Diagnose publisher, topic, subscription, delivery, and consumer failures independently.
- Verify runtime configuration rather than relying only on Terraform state or deployment output.
- Avoid repeatedly changing policies while eventual consistency is in progress.
- Use dedicated diagnostic topics or explicitly identified test events when testing production integrations.
- Make configuration changes through the infrastructure ownership mechanism to prevent drift.
- Use idempotent consumers because duplicate delivery is possible.
- Distinguish intentional filtering from failed delivery when interpreting monitoring metrics.

## Key Takeaways

- SNS troubleshooting requires tracing the complete lifecycle from publisher through topic, subscription, filtering, delivery, and consumer processing.
- Topic existence, IAM authorization, subscription confirmation, and endpoint delivery are separate concerns.
- Filter policy scope and matching semantics must align with the actual message attributes or JSON body.
- SNS standard delivery is at-least-once, so consumers must implement idempotent processing.
- Combine CloudWatch, CloudTrail, application logs, and infrastructure configuration to identify the actual failure boundary.