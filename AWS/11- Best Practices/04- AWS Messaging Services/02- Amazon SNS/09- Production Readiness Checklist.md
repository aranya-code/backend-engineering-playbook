# 09- Production Readiness Checklist

## Overview

Amazon SNS is a managed publish/subscribe messaging service used to distribute events and notifications across applications, microservices, and AWS services.

A production-ready SNS deployment must provide more than successful message publishing. It must ensure that messages reach the intended subscribers, consumers process events safely, failures are recoverable, access is controlled, and infrastructure remains observable and maintainable.

Production readiness should be evaluated across the complete messaging lifecycle:

- Topic and subscription architecture.
- Publisher reliability.
- Message and event schema design.
- Subscriber idempotency.
- Delivery retries and dead-letter queues.
- Security and access management.
- Monitoring and alerting.
- Infrastructure as Code.
- Scalability and performance.
- Cost management.
- Disaster recovery and operational procedures.

This checklist provides a practical review framework before deploying SNS-based messaging systems to production.

## Production Messaging Architecture

A common production architecture uses SNS for event distribution and SQS for independent consumer processing.

```mermaid
flowchart TD
    A[Backend Services] --> B[Publisher]
    B --> C[SNS Topic]

    C --> D[SQS Payment Queue]
    C --> E[SQS Notification Queue]
    C --> F[SQS Analytics Queue]

    D --> G[Payment Consumer]
    E --> H[Notification Consumer]
    F --> I[Analytics Consumer]

    D -. Processing Failure .-> J[Payment DLQ]
    E -. Processing Failure .-> K[Notification DLQ]
    F -. Processing Failure .-> L[Analytics DLQ]

    C -. Delivery Failure .-> M[SNS Subscription DLQ]

    N[CloudWatch Metrics and Alarms] --> O[Operations]
    P[CloudTrail] --> O
    Q[Infrastructure as Code] --> C
```

This architecture provides:
- Independent consumer scaling.
- Durable message buffering through SQS.
- Failure isolation between subscribers.
- Consumer-specific retry and DLQ policies.
- Centralized monitoring.
- Controlled infrastructure deployment.

Direct SNS-to-Lambda or HTTP/S subscriptions may be appropriate for specific workloads, but their delivery and processing failure boundaries must be understood separately.

## Architecture and Topic Design Checklist

### Topic design

- [ ] Topics represent meaningful business domains or event distribution boundaries.
- [ ] Topic names follow a consistent naming convention.
- [ ] Environment identifiers are included where appropriate.
- [ ] Standard versus FIFO topic selection is based on ordering and deduplication requirements.
- [ ] FIFO topic names use the required `.fifo` suffix.
- [ ] Topics are not unnecessarily fragmented into one topic per event.
- [ ] Unrelated business domains are not combined into a single unrestricted topic.
- [ ] Topic ownership and responsible teams are documented.
- [ ] Topic retention and message distribution assumptions are understood.

### Standard and FIFO selection

| Requirement | Standard topic | FIFO topic |
|---|---|---|
| High-throughput event distribution | Suitable | Subject to FIFO quotas |
| Best-effort ordering | Supported | Stronger ordering guarantees |
| Message deduplication | Application-level handling required | Deduplication within the configured FIFO mechanism |
| FIFO SQS subscription | Not applicable | Supported |
| Exactly-once business processing | Not guaranteed | Not guaranteed |

- [ ] Standard topics are used when best-effort ordering is acceptable.
- [ ] FIFO topics are used when ordering within message groups is required.
- [ ] FIFO message group identifiers represent the intended ordering boundary.
- [ ] Deduplication behavior is understood.
- [ ] Consumers remain idempotent even when FIFO topics are used.

FIFO deduplication does not guarantee exactly-once execution of arbitrary business operations.

### Subscription design

- [ ] Every logical consumer has an appropriate subscription.
- [ ] Consumers requiring independent copies receive independent queues.
- [ ] Shared SQS queues are used only when competing-consumer behavior is intended.
- [ ] Subscription protocols are selected according to workload requirements.
- [ ] Subscription ownership is documented.
- [ ] Unused subscriptions are removed.
- [ ] Subscription confirmation workflows are handled securely.
- [ ] Subscription filter policies are reviewed and tested.
- [ ] Raw message delivery settings are consistent with consumer expectations.

## Publisher Reliability Checklist

### Publishing behavior

- [ ] Publishers use AWS SDKs or approved service integrations.
- [ ] Topic ARNs are configuration-driven.
- [ ] AWS credentials are obtained through IAM roles or approved temporary credential mechanisms.
- [ ] Publish failures are handled explicitly.
- [ ] Network timeouts are configured appropriately.
- [ ] Retries use bounded exponential backoff with jitter.
- [ ] Retryable and permanent errors are distinguished.
- [ ] Ambiguous publish outcomes are handled safely.
- [ ] Publisher logs include event identifiers and correlation identifiers.
- [ ] Publish success and failure metrics are available.

### Event publication consistency

- [ ] Database changes and event publication are coordinated using an appropriate consistency pattern.
- [ ] The transactional outbox pattern is considered when event publication must follow a database transaction reliably.
- [ ] Outbox records are retried safely.
- [ ] Duplicate publication is expected and handled by consumers.
- [ ] Outbox records are monitored for publishing delays.
- [ ] Event publication state is durable where required.

### Publisher failure scenarios

| Failure | Expected behavior |
|---|---|
| Invalid topic ARN | Fail without indefinite retries |
| Access denied | Investigate IAM or topic policy |
| Throttling | Retry with bounded backoff and jitter |
| Network timeout | Treat outcome as potentially ambiguous |
| SNS service failure | Retry according to the application's reliability policy |
| Invalid message | Correct the payload rather than retrying unchanged input |

A timeout does not prove that SNS rejected a message. The service may have accepted it even if the publisher did not receive the response.

## Message Size and Event Schema Checklist

### Message size

- [ ] Serialized message size is measured in bytes.
- [ ] Messages remain within the SNS maximum message size of 256 KiB.
- [ ] Payload validation occurs before publishing.
- [ ] JSON serialization is consistent.
- [ ] Binary data is not unnecessarily embedded in messages.
- [ ] Large payloads are stored externally, typically in S3.
- [ ] S3 object references are durable and access-controlled.
- [ ] Object retention covers the expected processing and replay period.
- [ ] Consumers can retrieve referenced objects using their IAM roles.

### Event schema

- [ ] Every event has a stable event identifier.
- [ ] Event types use consistent naming conventions.
- [ ] Schema versions are explicit.
- [ ] Timestamps use a documented timezone convention.
- [ ] Producer identity is included where useful.
- [ ] Correlation identifiers are propagated across services.
- [ ] Event payloads represent business events rather than database models.
- [ ] Required and optional fields are documented.
- [ ] Field types and semantic meanings are stable.
- [ ] Sensitive information is excluded unless explicitly required.
- [ ] Schema validation is implemented at appropriate boundaries.

### Schema evolution

- [ ] Optional fields can be added without breaking existing consumers.
- [ ] Consumers handle unknown fields according to an explicit compatibility policy.
- [ ] Breaking changes use a staged migration strategy.
- [ ] Old schema versions remain supported for the required migration and replay period.
- [ ] Producer and consumer contract tests run in CI/CD.
- [ ] Unsupported schema versions have a defined failure path.

## Subscriber Reliability and Idempotency Checklist

SNS Standard topics provide at-least-once delivery behavior for supported subscription protocols. Duplicate notifications must be expected.

### Idempotent processing

- [ ] Every logical event has a stable application-level event ID.
- [ ] Event IDs remain unchanged across retries of the same logical event.
- [ ] Consumers detect duplicate events.
- [ ] Database uniqueness constraints enforce duplicate protection.
- [ ] Idempotency records and business updates share a database transaction where possible.
- [ ] Duplicate events do not repeat irreversible business operations.
- [ ] External API calls use downstream idempotency keys where supported.
- [ ] Idempotency retention covers the required retry and replay window.
- [ ] Concurrent processing of the same event is handled safely.

### Message acknowledgment

For SNS-to-SQS consumers:

- [ ] SQS messages are deleted only after successful durable processing.
- [ ] Database transactions complete before message acknowledgment.
- [ ] Failed processing leaves messages available for retry.
- [ ] Visibility timeout is aligned with processing duration.
- [ ] Long-running jobs extend visibility when necessary.
- [ ] Consumer shutdown handles in-flight work safely.
- [ ] Partial batch failures are handled correctly when using batch processing.

### External side effects

- [ ] Payment operations use provider-supported idempotency keys.
- [ ] Email and notification workflows account for duplicate execution.
- [ ] External API timeouts are treated as potentially ambiguous outcomes.
- [ ] Long-running workflows use durable processing state where required.
- [ ] Compensating operations are documented for workflows that cannot be made atomic.

## Delivery Reliability and Retry Checklist

### SNS delivery

- [ ] Delivery policies are configured where applicable.
- [ ] Endpoint-specific retry behavior is understood.
- [ ] SNS delivery failures are monitored.
- [ ] SNS subscription DLQs are configured for supported protocols where required.
- [ ] Endpoint permissions allow only intended service interactions.
- [ ] HTTP/S endpoints acknowledge notifications only after durable acceptance.
- [ ] Subscription confirmation and notification validation are implemented securely.

### SQS processing

- [ ] Consumer queue visibility timeout is configured.
- [ ] `maxReceiveCount` is selected based on workload behavior.
- [ ] Consumer DLQs are configured.
- [ ] Transient failures are distinguished from permanent failures.
- [ ] Poison messages do not cause uncontrolled retry loops.
- [ ] Retry behavior is bounded.
- [ ] Downstream dependency failures do not exhaust all consumer capacity.
- [ ] Queue backlog and message age are monitored.

### Failure boundaries

| Failure boundary | Required protection |
|---|---|
| Publisher to SNS | Retry policy, error handling, outbox where required |
| SNS to subscriber | Delivery policy, subscription DLQ where supported |
| SQS to consumer | Visibility timeout, redelivery, consumer DLQ |
| Consumer to database | Transaction management and idempotency |
| Consumer to external API | Timeouts, retries, downstream idempotency |
| DLQ to source queue | Controlled redrive and replay validation |

## Dead Letter Queue Checklist

- [ ] SNS subscription DLQs and SQS consumer DLQs are treated as separate mechanisms.
- [ ] DLQs are configured for critical delivery and processing paths.
- [ ] Each logical consumer has an appropriate failure-isolation strategy.
- [ ] DLQ queue policies restrict message producers.
- [ ] DLQ encryption is enabled where required.
- [ ] DLQ retention is appropriate for operational recovery.
- [ ] DLQ message counts are monitored.
- [ ] Oldest message age is monitored.
- [ ] DLQ inspection procedures are documented.
- [ ] Replay permissions are restricted.
- [ ] Replay operations are audited.
- [ ] Root causes are fixed before replay.
- [ ] Replay throughput is controlled.
- [ ] Long-term archival requirements are handled outside SQS.

### DLQ recovery procedure

```mermaid
flowchart TD
    A[DLQ Message Detected] --> B[Inspect Message and Failure]
    B --> C[Classify Failure]
    C --> D{Can the Failure Be Corrected?}
    D -->|No| E[Quarantine or Discard According to Policy]
    D -->|Yes| F[Fix Producer or Consumer]
    F --> G[Validate Idempotency and Compatibility]
    G --> H[Start Controlled Redrive]
    H --> I[Monitor Processing]
    I --> J{Processing Successful?}
    J -->|Yes| K[Close Recovery Incident]
    J -->|No| B
```

## Security and Access Management Checklist

### IAM permissions

- [ ] Publisher roles have only required `sns:Publish` permissions.
- [ ] Consumer roles are restricted to their own queues.
- [ ] Administrative permissions are separated from application permissions.
- [ ] Subscription management is restricted to trusted roles.
- [ ] Wildcard actions and resources are avoided unless justified.
- [ ] IAM policies are reviewed regularly.
- [ ] Applications use temporary credentials.
- [ ] Long-lived access keys are not embedded in application code or container images.

### Resource policies

- [ ] SNS topic policies define explicit trusted principals.
- [ ] SQS queue policies allow only intended SNS topics.
- [ ] `aws:SourceArn` conditions are used for service-to-service resource access where applicable.
- [ ] Cross-account access is explicitly configured.
- [ ] Cross-account publishers have both identity and resource permissions.
- [ ] Subscription creation is controlled.
- [ ] Unintended public access is prevented.

### Encryption

- [ ] SNS server-side encryption is enabled where required.
- [ ] Customer-managed KMS keys are used when explicit key control is required.
- [ ] KMS key policies grant only required permissions.
- [ ] SQS encryption requirements are satisfied.
- [ ] Encryption permissions are tested end to end.
- [ ] TLS is used for network communication.
- [ ] Sensitive information is minimized in event payloads.

### Endpoint security

- [ ] HTTP/S subscriptions use HTTPS.
- [ ] SNS signatures are validated.
- [ ] Expected topic ARNs are verified.
- [ ] Subscription confirmation requests are validated.
- [ ] Confirmation tokens and URLs are protected.
- [ ] Public endpoint exposure is minimized.
- [ ] Request parsing and rate limiting are implemented appropriately.

## Monitoring and Observability Checklist

### SNS metrics

- [ ] `NumberOfMessagesPublished` is monitored.
- [ ] `NumberOfNotificationsDelivered` is monitored.
- [ ] `NumberOfNotificationsFailed` is monitored.
- [ ] Message volume anomalies are investigated.
- [ ] Metric dimensions are configured correctly.
- [ ] Metric availability is verified for the subscription protocol.

### SQS metrics

- [ ] `ApproximateNumberOfMessagesVisible` is monitored.
- [ ] `ApproximateNumberOfMessagesNotVisible` is monitored.
- [ ] `ApproximateAgeOfOldestMessage` is monitored.
- [ ] Message receive and deletion activity is reviewed.
- [ ] Source queues and DLQs are monitored independently.
- [ ] Queue metrics are interpreted as approximate values.

### Application observability

- [ ] Publish success and failure counters exist.
- [ ] Consumer processing success and failure counters exist.
- [ ] Processing latency is measured.
- [ ] Duplicate event detection is measurable.
- [ ] Schema validation failures are measurable.
- [ ] Downstream dependency failures are measurable.
- [ ] Logs contain event IDs and correlation IDs.
- [ ] Sensitive payloads are not logged unnecessarily.
- [ ] High-cardinality identifiers are not used as metric dimensions.
- [ ] Distributed tracing context is propagated where supported.

### CloudWatch alarms and dashboards

- [ ] Delivery failure alarms are configured.
- [ ] Queue backlog alarms are configured.
- [ ] Message age alarms reflect business processing objectives.
- [ ] DLQ alarms are configured.
- [ ] Alarm actions reach the responsible operations team.
- [ ] Missing-data behavior is explicitly configured.
- [ ] Dashboards show publishing, delivery, queue, consumer, and DLQ health.
- [ ] Alarm thresholds are reviewed against actual workload behavior.

## Infrastructure as Code Checklist

### Terraform and CloudFormation

- [ ] SNS topics are managed through IaC.
- [ ] Subscriptions are declared explicitly.
- [ ] Topic policies are version-controlled.
- [ ] SQS queue policies are version-controlled.
- [ ] Encryption resources and key policies are managed.
- [ ] DLQs and redrive policies are defined.
- [ ] CloudWatch alarms are managed through IaC.
- [ ] Dashboards are managed through IaC where appropriate.
- [ ] Resource tags follow organizational standards.
- [ ] Provider and module versions are controlled.
- [ ] Environment-specific configuration is separated.
- [ ] Reusable modules have documented inputs and outputs.

### Terraform state

- [ ] Production state is stored remotely.
- [ ] State access is restricted.
- [ ] State encryption is enabled.
- [ ] State locking is configured using supported backend capabilities.
- [ ] State recovery and versioning are configured.
- [ ] Sensitive values are not assumed to be absent merely because variables are marked `sensitive`.
- [ ] Different environments use appropriate state boundaries.

### CI/CD

- [ ] Terraform formatting runs automatically.
- [ ] Terraform validation runs automatically.
- [ ] Static infrastructure security checks are included.
- [ ] IAM and resource policies are reviewed.
- [ ] Terraform plans are reviewed before production changes.
- [ ] Production deployment requires appropriate approval.
- [ ] CI/CD authentication uses OIDC or another approved temporary credential mechanism.
- [ ] Deployment roles follow least privilege.
- [ ] Post-deployment integration checks are performed.
- [ ] Drift detection is scheduled.

## Scalability and Performance Checklist

### Publishing scalability

- [ ] Expected message volume is documented.
- [ ] Peak publishing rates are understood.
- [ ] SNS service quotas are reviewed.
- [ ] Payload sizes are controlled.
- [ ] Publishers handle throttling.
- [ ] Retry behavior includes jitter.
- [ ] Large payloads use external storage where appropriate.
- [ ] Publishing latency is measured.

### Consumer scalability

- [ ] Each independent consumer has an appropriate queue.
- [ ] Consumer capacity is aligned with arrival rates.
- [ ] SQS backlog and message age drive scaling decisions where appropriate.
- [ ] Downstream database capacity is considered before scaling workers.
- [ ] External API rate limits are respected.
- [ ] Consumer concurrency is bounded.
- [ ] Visibility timeout is compatible with processing duration.
- [ ] Batch processing handles partial failures correctly.
- [ ] Backpressure is implemented where required.

### Ordering and concurrency

- [ ] Ordering requirements are explicitly documented.
- [ ] FIFO message groups represent the correct ordering boundary.
- [ ] Consumers do not assume global ordering from Standard topics.
- [ ] Duplicate processing is safe under concurrent execution.
- [ ] Database uniqueness constraints protect critical operations.
- [ ] FIFO throughput quotas and message group behavior are understood.

## Cost Management Checklist

- [ ] SNS publishing and delivery usage is reviewed.
- [ ] Message payload sizes are monitored.
- [ ] Subscription filtering avoids unnecessary deliveries.
- [ ] SMS usage is monitored separately where applicable.
- [ ] KMS usage is included in cost reviews.
- [ ] CloudWatch metrics, alarms, dashboards, and logs are reviewed.
- [ ] SQS request and storage costs are considered.
- [ ] Consumer compute costs are monitored.
- [ ] Log retention policies are configured.
- [ ] AWS Budgets or equivalent cost alerts are configured.
- [ ] Cost anomalies are investigated.

## High Availability and Disaster Recovery Checklist

- [ ] SNS regional boundaries are understood.
- [ ] Critical topics can be recreated through IaC.
- [ ] Subscription configuration can be restored.
- [ ] Queue and DLQ configuration can be restored.
- [ ] IAM policies and KMS permissions are recoverable.
- [ ] Publisher failover behavior is documented.
- [ ] Consumer failover behavior is documented.
- [ ] Event replay procedures are available.
- [ ] Duplicate handling remains effective during recovery.
- [ ] Cross-Region event replication is explicitly implemented where required.
- [ ] Recovery time objectives are documented.
- [ ] Recovery point objectives are documented.
- [ ] Disaster recovery procedures are tested periodically.

SNS does not automatically replicate topic messages and subscriptions across Regions. Multi-Region recovery requires an explicit design.

## Operational Runbooks

A production SNS deployment should have runbooks for common incidents.

| Incident | Runbook should cover |
|---|---|
| Publish failures | IAM, topic policy, throttling, SDK errors, service health |
| Delivery failures | Subscription protocol, endpoint health, permissions, delivery policy |
| Growing SQS backlog | Consumer health, scaling, downstream dependencies |
| Increasing message age | Processing latency, blocked workers, capacity |
| DLQ growth | Message inspection, root-cause analysis, controlled replay |
| KMS authorization failures | Key policy, IAM permissions, service integration |
| Unauthorized access | CloudTrail review, IAM changes, policy remediation |
| Regional outage | Failover, infrastructure recreation, event recovery |
| Cost anomaly | Usage analysis, message volume, delivery and logging costs |

### Incident response expectations

- [ ] Every critical alarm has a documented owner.
- [ ] Runbooks include investigation commands.
- [ ] Recovery steps identify required IAM permissions.
- [ ] Replay procedures include safety checks.
- [ ] Escalation paths are documented.
- [ ] Incident actions are auditable.
- [ ] Post-incident reviews identify preventive improvements.

## Pre-Deployment Validation

Before production deployment, verify the architecture in a representative non-production environment.

### Functional tests

- [ ] Authorized publisher can publish.
- [ ] Unauthorized publisher is denied.
- [ ] SNS delivers to the intended subscription.
- [ ] Unrelated subscriptions do not receive filtered messages.
- [ ] Raw message delivery behavior matches consumer expectations.
- [ ] Consumers validate event schemas.
- [ ] Consumers handle duplicate events.
- [ ] Consumer failures trigger the expected retry behavior.
- [ ] DLQs receive messages after configured failure conditions.
- [ ] DLQ redrive works as documented.

### Failure-injection tests

- [ ] Temporarily unavailable subscriber endpoint.
- [ ] Consumer process termination during processing.
- [ ] Database connection failure.
- [ ] Downstream API timeout.
- [ ] Invalid event payload.
- [ ] Unsupported schema version.
- [ ] KMS permission failure in a controlled environment.
- [ ] Queue backlog exceeding normal operating levels.
- [ ] Controlled DLQ replay.

### Operational tests

- [ ] CloudWatch alarms transition as expected.
- [ ] Alert notifications reach the correct team.
- [ ] Dashboards display expected metrics.
- [ ] CloudTrail records relevant administrative activity.
- [ ] IaC deployment is repeatable.
- [ ] Drift detection identifies manual configuration changes.
- [ ] Recovery procedures are executable.

## Production Sign-Off

Use the following review before enabling production traffic.

| Area | Required evidence | Status |
|---|---|---|
| Architecture | Approved topic and subscription design | [ ] |
| Publisher | Retry and failure handling tested | [ ] |
| Event contract | Schema and compatibility tests passing | [ ] |
| Subscriber | Idempotency and acknowledgment tested | [ ] |
| Delivery | SNS delivery behavior validated | [ ] |
| DLQ | Failure isolation and replay tested | [ ] |
| Security | IAM, resource policies, and encryption reviewed | [ ] |
| Monitoring | Metrics, dashboards, and alarms operational | [ ] |
| IaC | Infrastructure deployed through approved pipeline | [ ] |
| Scalability | Load and capacity assumptions validated | [ ] |
| Cost | Expected usage and budget reviewed | [ ] |
| Recovery | Disaster recovery and operational runbooks reviewed | [ ] |
| Ownership | Service owner and escalation path documented | [ ] |

Production approval should be based on tested evidence, not simply on the completion of configuration files.

## Key Takeaways

- Production SNS readiness requires end-to-end validation of publishing, delivery, consumer processing, retries, and recovery.
- Idempotent consumers, correctly configured DLQs, and controlled replay procedures are essential for reliable event processing.
- Least-privilege IAM, resource policies, encryption, and endpoint validation protect messaging boundaries.
- CloudWatch, CloudTrail, application telemetry, and Infrastructure as Code provide operational visibility and configuration control.
- Scalability, cost, disaster recovery, and incident runbooks must be validated before production traffic is enabled.