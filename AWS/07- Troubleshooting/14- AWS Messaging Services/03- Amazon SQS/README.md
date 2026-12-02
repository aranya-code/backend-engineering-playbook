# README

## Overview

This directory contains production troubleshooting documentation for **Amazon Simple Queue Service (SQS)**. It focuses on diagnosing message delivery failures, consumer processing issues, queue configuration problems, authorization errors, encryption failures, and operational incidents.

The documents are organized around practical troubleshooting scenarios encountered in backend systems, distributed applications, and AWS-based microservice architectures.

Use this directory as an operational reference when investigating SQS failures, validating queue behavior, or restoring message-processing pipelines.

## Documentation Index

### Troubleshooting Guides

| File | Description |
|---|---|
| [01- Troubleshooting Methodology.md](./01-%20Troubleshooting%20Methodology.md) | Systematic troubleshooting approach for SQS queues, producers, consumers, DLQs, and authorization failures. |
| [02- Messages Not Appearing in Queues.md](./02-%20Messages%20Not%20Appearing%20in%20Queues.md) | Diagnose queues not receiving messages: producer failures, incorrect queue URLs, permissions, and configuration issues. |
| [03- Consumers Unable to Receive Messages.md](./03-%20Consumers%20Unable%20to%20Receive%20Messages.md) | Investigate consumer polling failures, worker availability, receive permissions, and message-processing problems. |
| [04- Duplicate Message Processing.md](./04-%20Duplicate%20Message%20Processing.md) | Diagnose duplicate message delivery, at-least-once delivery semantics, and consumer idempotency requirements. |
| [05- Messages Reappearing After Processing.md](./05-%20Messages%20Reappearing%20After%20Processing.md) | Troubleshoot repeated message delivery, failed deletion, visibility timeout expiration, and duplicate processing. |
| [06- Message Deletion Failures.md](./06-%20Message%20Deletion%20Failures.md) | Diagnose message deletion failures, receipt handle expiry, and processing-acknowledgement issues. |
| [07- Visibility Timeout Issues.md](./07-%20Visibility%20Timeout%20Issues.md) | Diagnose visibility timeout misconfiguration, long-running consumers, and premature message redelivery. |
| [08- Dead Letter Queue and Redrive Failures.md](./08-%20Dead%20Letter%20Queue%20and%20Redrive%20Failures.md) | Investigate failed managed redrive tasks, queue compatibility, IAM permissions, KMS dependencies, and controlled message recovery. |
| [09- AccessDenied and IAM Permission Errors.md](./09-%20AccessDenied%20and%20IAM%20Permission%20Errors.md) | Diagnose SQS authorization failures involving identity policies, queue policies, permissions boundaries, SCPs, VPC endpoint policies, and cross-account access. |
| [10- KMS Encryption Permission Errors.md](./10-%20KMS%20Encryption%20Permission%20Errors.md) | Troubleshoot SSE-KMS failures, missing cryptographic permissions, KMS key policies, grants, and encrypted queue integrations. |
| [11- High Empty Receives and Polling Issues.md](./11-%20High%20Empty%20Receives%20and%20Polling%20Issues.md) | Diagnose excessive empty receive responses, polling configuration issues, and long-polling optimization. |
| [12- High Queue Backlog.md](./12-%20High%20Queue%20Backlog.md) | Investigate growing queue depth, insufficient consumer capacity, processing bottlenecks, and message-age increases. |
| [13- Amazon S3 Event Delivery Failures.md](./13-%20Amazon%20S3%20Event%20Delivery%20Failures.md) | Troubleshoot S3 event notification delivery to SQS: bucket configurations, queue resource policies, and delivery failures. |
| [14- Lambda Message Processing Failures.md](./14-%20Lambda%20Message%20Processing%20Failures.md) | Diagnose Lambda event source mapping failures, invocation errors, partial batch failures, concurrency throttling, and DLQ behavior. |
| [15- Production Diagnostic Commands.md](./15-%20Production%20Diagnostic%20Commands.md) | Practical AWS CLI commands for inspecting queues, messages, visibility timeouts, DLQs, IAM permissions, KMS configuration, and CloudWatch metrics. |

## Recommended Troubleshooting Workflow

Follow a structured investigation process instead of changing queue configuration or IAM policies immediately.

```mermaid
flowchart TD
    A["Identify SQS Incident"] --> B["Verify AWS Account and Region"]
    B --> C["Inspect Queue Configuration"]
    C --> D["Check Queue Depth and Message Age"]
    D --> E["Investigate Producer and Consumer"]
    E --> F["Inspect Visibility Timeout and Retries"]
    F --> G["Check DLQ and Redrive Configuration"]
    G --> H["Validate IAM and KMS Permissions"]
    H --> I["Inspect CloudWatch and CloudTrail"]
    I --> J["Apply Controlled Remediation"]
    J --> K["Verify Message Processing Recovery"]
```

### Investigation Priorities

| Priority | Investigation area | Primary objective |
|---|---|---|
| Critical | Queue availability and message flow | Establish whether messages can enter and leave the queue |
| High | Consumer health and processing | Identify worker failures and processing bottlenecks |
| High | Visibility timeout and retries | Detect repeated delivery and stuck messages |
| High | DLQ and redrive | Identify failed messages and recovery constraints |
| High | IAM and KMS | Resolve authorization and encryption failures |
| Medium | CloudWatch metrics | Understand queue behavior and incident duration |
| Medium | CloudTrail | Identify API activity and configuration changes |

## Production Diagnostic Checklist

Use this checklist during an SQS incident.

- [ ] Verify the active AWS identity using `aws sts get-caller-identity`.
- [ ] Confirm the correct AWS account and Region.
- [ ] Resolve and validate the queue URL and ARN.
- [ ] Inspect queue attributes and resource policies.
- [ ] Check visible, in-flight, and delayed message counts.
- [ ] Review `ApproximateAgeOfOldestMessage`.
- [ ] Verify producer publishing activity.
- [ ] Check consumer health, processing errors, and deletion behavior.
- [ ] Inspect visibility timeout and receive counts.
- [ ] Validate DLQ configuration and redrive permissions.
- [ ] Check IAM policies, permissions boundaries, and resource policies.
- [ ] Verify KMS key state and encryption permissions.
- [ ] Review relevant CloudWatch metrics and CloudTrail events.
- [ ] Apply controlled remediation and verify recovery.

## Operational Best Practices

- Use dedicated IAM roles for producers, consumers, administrators, and deployment pipelines.
- Implement idempotent message processing to tolerate duplicate deliveries.
- Configure visibility timeouts according to actual processing duration.
- Use DLQs to isolate repeatedly failing messages.
- Monitor queue backlog, oldest-message age, consumer errors, and DLQ depth.
- Use long polling to reduce unnecessary receive requests.
- Protect production queues against accidental purging and uncontrolled redrive.
- Treat KMS keys as critical dependencies for encrypted message recovery.
- Prefer infrastructure as code for queue configuration and permission management.
- Validate recovery through successful business processing rather than API responses alone.

## Related Documentation

- [Amazon SQS Operations](../../../../04-%20Operations/15-%20AWS%20Messaging%20Services/03-%20Amazon%20SQS/README.md)
- [Amazon SQS Concepts](../../../../01-%20Concepts/15-%20AWS%20Messaging%20Services/03-%20Amazon%20SQS/README.md)
- [Amazon SNS Operations](../../../../04-%20Operations/15-%20AWS%20Messaging%20Services/02-%20Amazon%20SNS/README.md)

*Update these links if the corresponding directories differ in the repository.*

## Key Takeaways

- Use the troubleshooting guides to isolate failures by operational symptom rather than changing multiple configurations simultaneously.
- Verify queue configuration, message flow, consumer health, and permissions before applying remediation.
- Treat IAM policies, queue policies, and KMS key policies as separate authorization layers.
- Use CloudWatch metrics, CloudTrail events, and structured application logs together for incident investigation.
- Validate recovery through actual message processing, backlog reduction, and healthy DLQ behavior.