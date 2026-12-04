# 08- Production Readiness Checklist

## Overview

Amazon Kinesis Data Streams should be treated as a critical infrastructure component when it carries business events between backend services, microservices, and data-processing systems.

A production-ready Kinesis deployment requires more than creating a stream and successfully publishing records. It must handle traffic spikes, producer failures, consumer restarts, duplicate delivery, downstream outages, security requirements, and operational recovery.

This checklist provides a practical readiness assessment covering:

- Architecture and stream configuration.
- Producer reliability and throughput.
- Consumer processing and checkpointing.
- Idempotency and event ordering.
- Capacity planning and performance.
- Retention, archival, and replay.
- Security and infrastructure.
- Monitoring and alerting.
- Deployment and disaster recovery.
- Operational ownership and incident response.

Use it during architecture reviews, pre-production validation, and production deployment approvals.

## Production Architecture

A typical production architecture separates event publishing, stream ingestion, event processing, and downstream persistence.

```mermaid
flowchart TD
    A[Backend Services] --> B[Producer Layer]
    B --> C[Kinesis Data Stream]

    C --> D[Consumer Group A]
    C --> E[Consumer Group B]
    C --> F[Archive Consumer]

    D --> G[PostgreSQL]
    E --> H[Redis / External Services]
    F --> I[Amazon S3]

    J[CloudWatch] --> K[Monitoring and Alerts]
    L[CloudTrail] --> M[Security Auditing]

    N[CI/CD Pipeline] --> O[Infrastructure as Code]
    O --> C
```

The architecture should define ownership and failure behavior for every component.

| Component | Responsibility | Critical readiness requirement |
|---|---|---|
| Producer | Publish events | Reliable publishing and bounded retries |
| Kinesis stream | Store and distribute events | Correct capacity, retention, and encryption |
| Consumer | Retrieve and process records | Idempotency and checkpoint recovery |
| Database | Persist business state | Transactional processing and capacity |
| Archive pipeline | Retain historical events | Independent archival and recovery |
| Monitoring | Detect operational problems | Actionable metrics and alerts |
| CI/CD | Deploy application and infrastructure | Controlled changes and rollback |

## Architecture and Stream Configuration

### Stream Design

- [ ] Define the purpose and ownership of each stream.
- [ ] Separate unrelated workloads when they require different throughput, retention, or security boundaries.
- [ ] Define event types and payload contracts.
- [ ] Establish a partition-key strategy.
- [ ] Validate partition-key cardinality and traffic distribution.
- [ ] Identify hot-key risks.
- [ ] Define ordering requirements for each business entity.
- [ ] Document producer and consumer dependencies.
- [ ] Define stream naming conventions across environments.

### Capacity Configuration

- [ ] Select provisioned or on-demand capacity based on traffic characteristics.
- [ ] Calculate capacity using both records/sec and bytes/sec.
- [ ] Account for average and peak record sizes.
- [ ] Include traffic bursts, retries, and replay workloads.
- [ ] Define capacity headroom.
- [ ] Validate applicable AWS quotas.
- [ ] Test stream behavior under expected peak load.
- [ ] Document shard scaling and capacity-management procedures.

For provisioned capacity, use both record-rate and byte-throughput calculations.

\[
Shards = \max\left(
\left\lceil \frac{RecordsPerSecond}{1000} \right\rceil,
\left\lceil \frac{BytesPerSecond}{1\ MiB} \right\rceil
\right)
\]

This is a simplified theoretical estimate based on commonly referenced per-shard write limits. Production planning must also consider traffic distribution, API constraints, and applicable quotas.

### Retention Configuration

- [ ] Configure retention based on the expected recovery window.
- [ ] Include incident detection and repair time.
- [ ] Validate retention against consumer lag.
- [ ] Define extended retention requirements.
- [ ] Review retention-related costs.
- [ ] Protect retention changes through deployment controls.
- [ ] Document the consequences of reducing retention.

## Producer Readiness

Producers are responsible for delivering events reliably without creating excessive request overhead or uncontrolled retries.

### Event Design

- [ ] Assign a stable event ID.
- [ ] Include an event type.
- [ ] Include a schema version.
- [ ] Include an event creation timestamp.
- [ ] Include an aggregate or entity identifier.
- [ ] Include correlation or trace identifiers where appropriate.
- [ ] Validate payloads before publishing.
- [ ] Define schema compatibility rules.
- [ ] Avoid publishing unnecessary sensitive data.

Example event envelope:

```json
{
  "event_id": "evt-12345",
  "event_type": "order.created",
  "schema_version": 1,
  "occurred_at": "2026-11-26T10:30:00Z",
  "aggregate_id": "order-123",
  "correlation_id": "req-456",
  "payload": {
    "order_id": "order-123",
    "customer_id": "customer-456",
    "total_amount": 2500
  }
}
```

### Publishing Reliability

- [ ] Use `PutRecords` batching for high-volume workloads where appropriate.
- [ ] Respect API record-count and payload-size limits.
- [ ] Batch using both record count and accumulated bytes.
- [ ] Configure a maximum batch age.
- [ ] Use bounded producer queues.
- [ ] Apply bounded concurrency.
- [ ] Configure connection and read timeouts.
- [ ] Use exponential backoff with jitter.
- [ ] Retry only failed records when using `PutRecords`.
- [ ] Handle ambiguous network outcomes.
- [ ] Persist failed events when delivery must survive application restarts.
- [ ] Monitor publishing latency and failure rates.

### Transactional Outbox

If business updates and event publishing must remain consistent:

- [ ] Implement a transactional outbox where required.
- [ ] Save business changes and outbox records in one database transaction.
- [ ] Use stable outbox event IDs.
- [ ] Implement concurrent publisher coordination.
- [ ] Retry unpublished events safely.
- [ ] Handle duplicate publishing.
- [ ] Monitor the oldest unpublished event.
- [ ] Define recovery for stale publisher claims.

### Producer Testing

- [ ] Test normal publishing.
- [ ] Test partial `PutRecords` failures.
- [ ] Test throttling.
- [ ] Test network timeouts.
- [ ] Test duplicate publication.
- [ ] Test application restart with pending events.
- [ ] Test batch-size boundaries.
- [ ] Test high-volume publishing.

## Consumer Readiness

Consumers are responsible for retrieving records, processing business operations, and maintaining reliable progress through each shard.

### Consumer Architecture

- [ ] Select the appropriate consumption model.
- [ ] Evaluate shared throughput versus enhanced fan-out.
- [ ] Use KCL when managed shard coordination is beneficial.
- [ ] Use Lambda event source mappings for suitable serverless workloads.
- [ ] Define shard ownership and worker coordination.
- [ ] Account for shard splits and merges.
- [ ] Define processing concurrency.
- [ ] Respect ordering requirements.

### Processing Reliability

- [ ] Validate records before processing.
- [ ] Implement idempotent business operations.
- [ ] Use durable event deduplication.
- [ ] Apply database changes and deduplication records in one transaction.
- [ ] Checkpoint only after successful processing.
- [ ] Handle consumer restarts.
- [ ] Handle iterator expiration.
- [ ] Configure retry policies.
- [ ] Quarantine poison records.
- [ ] Define behavior for permanent business failures.
- [ ] Avoid unbounded processing queues.

### Checkpointing

- [ ] Persist consumer progress durably.
- [ ] Associate checkpoints with the correct stream and shard.
- [ ] Define checkpoint frequency.
- [ ] Avoid checkpointing before business commits.
- [ ] Account for replay after a crash between commit and checkpoint.
- [ ] Test recovery from an earlier checkpoint.
- [ ] Validate parent-child shard handling.

### Lambda Consumer Configuration

For Lambda event source mappings:

- [ ] Configure an appropriate batch size.
- [ ] Configure a batching window where appropriate.
- [ ] Configure retry and record-age behavior.
- [ ] Enable `ReportBatchItemFailures` when partial batch reporting is required.
- [ ] Return correct sequence-number failure identifiers.
- [ ] Evaluate parallelization settings against ordering requirements.
- [ ] Configure failure destinations where appropriate.
- [ ] Monitor iterator age and Lambda concurrency.
- [ ] Verify that downstream dependencies can handle invocation concurrency.

## Idempotency and Data Integrity

Kinesis consumers can process the same event more than once.

Idempotency must be implemented at the business-processing layer.

### Deduplication

- [ ] Generate event IDs once at event creation.
- [ ] Preserve event IDs across producer retries.
- [ ] Enforce uniqueness in the database.
- [ ] Use transactional deduplication.
- [ ] Avoid relying exclusively on in-memory deduplication.
- [ ] Define Redis deduplication expiration carefully if Redis is used.
- [ ] Track duplicate-processing metrics.

### Business Consistency

- [ ] Use database transactions for related business changes.
- [ ] Define behavior for stale or out-of-order events.
- [ ] Use entity versions where necessary.
- [ ] Protect concurrent updates.
- [ ] Ensure replay does not duplicate financial or external side effects.
- [ ] Use downstream idempotency keys for external APIs where supported.
- [ ] Define compensation procedures for irreversible operations.

### Ordering

- [ ] Identify which workflows require ordering.
- [ ] Use meaningful partition keys.
- [ ] Avoid assuming global stream ordering.
- [ ] Avoid uncontrolled parallel processing within an ordering domain.
- [ ] Use version checks for state updates.
- [ ] Test out-of-order completion scenarios.

## Performance and Throughput

### Producer Performance

- [ ] Measure average and peak publishing throughput.
- [ ] Optimize batch size.
- [ ] Bound in-flight requests.
- [ ] Monitor producer queue depth.
- [ ] Track retry amplification.
- [ ] Avoid unnecessary serialization work.
- [ ] Keep payload sizes within service limits.
- [ ] Store large objects in S3 and publish references when appropriate.

### Consumer Performance

- [ ] Measure records processed per second.
- [ ] Measure processing duration.
- [ ] Monitor consumer lag.
- [ ] Tune batch sizes.
- [ ] Tune worker concurrency.
- [ ] Use bulk database operations where appropriate.
- [ ] Configure bounded downstream connection pools.
- [ ] Apply backpressure.
- [ ] Avoid blocking workers on slow external dependencies.
- [ ] Validate throughput under realistic traffic distributions.

### Capacity and Scaling

- [ ] Identify hot shards.
- [ ] Monitor per-shard throttling where available.
- [ ] Review partition-key distribution.
- [ ] Scale provisioned capacity when justified.
- [ ] Evaluate on-demand mode for variable workloads.
- [ ] Evaluate enhanced fan-out for independent high-throughput consumers.
- [ ] Avoid scaling workers beyond useful shard-level parallelism.
- [ ] Verify database and API capacity before increasing concurrency.

## Retention, Archival, and Replay

### Retention

- [ ] Define the required recovery window.
- [ ] Configure stream retention.
- [ ] Monitor consumer progress against retention.
- [ ] Document retention limits.
- [ ] Review the impact of retention reductions.

### Archival

- [ ] Archive events to S3 when long-term retention is required.
- [ ] Run archival independently of primary business processing.
- [ ] Preserve event IDs and original metadata.
- [ ] Use predictable time-based partitioning.
- [ ] Avoid excessive small objects.
- [ ] Configure encryption and access controls.
- [ ] Monitor archive delivery failures.
- [ ] Verify archive completeness.

### Replay

- [ ] Define replay scope and target.
- [ ] Support timestamp-based or sequence-based recovery.
- [ ] Use stable event IDs.
- [ ] Enforce idempotent processing.
- [ ] Persist replay checkpoints.
- [ ] Apply bounded concurrency.
- [ ] Rate-limit historical workloads.
- [ ] Protect live consumer capacity.
- [ ] Record replay audit information.
- [ ] Test replay before relying on it for disaster recovery.

## Security and Infrastructure

### IAM

- [ ] Use separate producer, consumer, and deployment roles.
- [ ] Apply least-privilege permissions.
- [ ] Restrict stream deletion and configuration changes.
- [ ] Use temporary credentials.
- [ ] Avoid hardcoded AWS keys.
- [ ] Review cross-account access.
- [ ] Audit IAM policy changes.

### Encryption

- [ ] Enable encryption at rest.
- [ ] Select the appropriate KMS key type.
- [ ] Restrict KMS key policies.
- [ ] Protect key disablement and deletion operations.
- [ ] Enable key rotation where appropriate.
- [ ] Use TLS for API communication.
- [ ] Protect archived data with S3 encryption.

### Networking

- [ ] Evaluate interface VPC endpoints.
- [ ] Restrict endpoint security groups.
- [ ] Review endpoint policies.
- [ ] Avoid unnecessary public network exposure.
- [ ] Validate DNS and connectivity from private workloads.
- [ ] Test connectivity from each deployment environment.

### Infrastructure as Code

- [ ] Manage stream resources through Terraform or an approved deployment mechanism.
- [ ] Define retention explicitly.
- [ ] Define encryption explicitly.
- [ ] Configure tags.
- [ ] Protect production resources from accidental deletion.
- [ ] Encrypt and restrict Terraform state.
- [ ] Review infrastructure plans.
- [ ] Require approval for sensitive production changes.
- [ ] Avoid manual configuration drift.

## Monitoring and Alerting

A production stream needs both AWS service metrics and application-level observability.

### CloudWatch Metrics

| Metric | Operational purpose |
|---|---|
| `IncomingRecords` | Measure ingestion rate |
| `IncomingBytes` | Measure incoming data volume |
| `PutRecords.Success` | Monitor successful batch publishing |
| `WriteProvisionedThroughputExceeded` | Detect write throttling |
| `ReadProvisionedThroughputExceeded` | Detect read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Detect consumer lag |
| `GetRecords.Records` | Measure records retrieved |
| `GetRecords.Bytes` | Measure read throughput |

Metric availability and dimensions depend on the stream mode and API usage.

### Application Metrics

- [ ] Producer request latency.
- [ ] Producer failures and retries.
- [ ] Producer queue depth.
- [ ] Consumer processing rate.
- [ ] Consumer processing duration.
- [ ] Consumer failures.
- [ ] Duplicate event count.
- [ ] Quarantine count.
- [ ] Checkpoint age.
- [ ] Database latency.
- [ ] External API latency.
- [ ] End-to-end event processing latency.
- [ ] Archive delivery latency.
- [ ] Outbox backlog.

### Alerts

- [ ] Sustained write throttling.
- [ ] Sustained read throttling.
- [ ] Consumer lag above the service-level threshold.
- [ ] Producer failure rate above baseline.
- [ ] Consumer processing failure rate above baseline.
- [ ] Growing outbox backlog.
- [ ] Quarantine count increasing unexpectedly.
- [ ] Archive delivery falling behind.
- [ ] KMS authorization or encryption failures.
- [ ] Consumer checkpoints no longer advancing.

Alerts should have documented severity, ownership, and response procedures.

## High Availability and Disaster Recovery

### High Availability

- [ ] Run consumer workers across multiple Availability Zones where applicable.
- [ ] Use appropriate database high availability.
- [ ] Avoid single-host consumer dependencies.
- [ ] Ensure coordination storage is durable.
- [ ] Test worker failure and reassignment.
- [ ] Define deployment rollback procedures.
- [ ] Verify downstream dependency availability.

### Disaster Recovery

- [ ] Define recovery point objective (RPO).
- [ ] Define recovery time objective (RTO).
- [ ] Maintain independent event archives where required.
- [ ] Define cross-Region recovery architecture if needed.
- [ ] Provision recovery infrastructure.
- [ ] Validate KMS key availability in the recovery Region.
- [ ] Document consumer checkpoint recovery.
- [ ] Test historical replay.
- [ ] Conduct periodic disaster recovery exercises.

A successful stream deployment does not prove that the complete event-processing system can recover from a regional outage.

Test the entire recovery path, including producers, streams, consumers, databases, archives, and external dependencies.

## Deployment and Release Readiness

### Application Deployment

- [ ] Validate event schema compatibility.
- [ ] Test producer and consumer integration.
- [ ] Run unit and integration tests.
- [ ] Test consumer restarts during processing.
- [ ] Verify idempotency across deployments.
- [ ] Test rollback behavior.
- [ ] Avoid incompatible event contract changes.
- [ ] Verify IAM permissions in the target environment.

### Infrastructure Deployment

- [ ] Review Terraform plan output.
- [ ] Validate retention changes.
- [ ] Validate encryption configuration.
- [ ] Validate stream capacity settings.
- [ ] Review IAM policy changes.
- [ ] Review KMS policy changes.
- [ ] Confirm resource deletion safeguards.
- [ ] Verify monitoring and alarms after deployment.

### CI/CD

- [ ] Use dedicated deployment roles.
- [ ] Use OIDC or another approved temporary credential mechanism.
- [ ] Avoid long-lived AWS credentials in CI/CD.
- [ ] Protect production deployment environments.
- [ ] Require approval for sensitive infrastructure changes.
- [ ] Pin third-party actions to reviewed commit SHAs.
- [ ] Preserve deployment logs and audit records.

## Load Testing and Failure Testing

Production readiness must be demonstrated through tests rather than configuration review alone.

### Load Testing

- [ ] Test expected average throughput.
- [ ] Test peak throughput.
- [ ] Test burst traffic.
- [ ] Test uneven partition-key distributions.
- [ ] Test maximum expected record sizes.
- [ ] Test producer batching behavior.
- [ ] Test consumer scaling.
- [ ] Test downstream database limits.
- [ ] Test replay throughput.
- [ ] Measure end-to-end processing latency.

### Failure Testing

- [ ] Simulate producer network timeouts.
- [ ] Simulate Kinesis throttling.
- [ ] Restart consumers during processing.
- [ ] Simulate database outages.
- [ ] Simulate external API failures.
- [ ] Test duplicate delivery.
- [ ] Test poison records.
- [ ] Test checkpoint recovery.
- [ ] Test shard split and merge handling.
- [ ] Test archive delivery failure.
- [ ] Test replay after an application defect.

### Expected Results

For every failure test, document:

- Expected system behavior.
- Observed behavior.
- Data-loss risk.
- Duplicate-processing risk.
- Recovery procedure.
- Recovery duration.
- Required operational action.

## Operational Runbooks

Production ownership requires documented procedures for common incidents.

| Incident | Required runbook |
|---|---|
| Write throttling | Inspect partition keys, capacity, and producer retries |
| Read throttling | Inspect consumer sharing and read capacity |
| Consumer lag | Inspect processing rate and downstream dependencies |
| Producer failures | Inspect connectivity, IAM, and API errors |
| Database outage | Apply backpressure and recover processing |
| Poison records | Quarantine, investigate, and replay |
| Consumer crash | Recover from durable checkpoint |
| KMS access failure | Inspect key policy, grants, and key state |
| Archive delivery failure | Recover archive pipeline and verify completeness |
| Accidental stream configuration change | Restore approved configuration |
| Regional outage | Execute documented disaster recovery procedure |

Each runbook should include:

- Detection signals.
- Diagnostic commands.
- Relevant dashboards.
- Escalation contacts.
- Safe remediation steps.
- Recovery validation.
- Post-incident documentation requirements.

## Production Go-Live Approval

Use the following checklist during the final production review.

{@body const groups = [{name:"Architecture",items:["Stream ownership and event contracts are documented","Capacity and retention settings are approved","Partition-key distribution has been validated"]},{name:"Reliability",items:["Producer retries and durable handoff are implemented","Consumer idempotency and checkpointing are tested","Poison-record handling and replay are operational"]},{name:"Security",items:["IAM roles follow least privilege","Encryption and KMS policies are configured","Network access and audit controls are validated"]},{name:"Operations",items:["Dashboards and actionable alerts are deployed","Runbooks and operational ownership are documented","Load, failure, and recovery tests have passed"]},{name:"Release",items:["Infrastructure changes have been reviewed","Rollback and disaster recovery procedures are tested","Production approval has been recorded"]}]}
{@body const [checked,setChecked] = DIL.useState({})}
{@body const total = groups.reduce((n,g)=>n+g.items.length,0)}
{@body const completed = Object.values(checked).filter(Boolean).length}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Go-live readiness**
    <title size="xl" color="default" tabularNums>{completed}/{total}</title>
  </row>
  <box background="surface-tertiary" height="8px" radius="full" clip>
    <box background="surface-inverted" height="8px" radius="full" width={`${completed/total*100}%`} />
  </box>
  {#each groups as group}
    <box gap={2}>
      **{group.name}**
      {#each group.items as item}
        <checkbox checked={!!checked[item]} onChange={v=>setChecked(old=>({...old,[item]:v}))}>{item}</checkbox>
      {/each}
    </box>
  {/each}
  <row align="center" justify="between">
    <text color="secondary" size="xs">Checklist progress is local to this interaction.</text>
    <button size="sm" variant="outline" color="secondary" onClick={()=>setChecked({})}>Reset</button>
  </row>
  {#if completed===total}
    <badge color="success">All checklist items marked complete</badge>
  {/if}
</box>

A checklist marked complete is not a substitute for technical evidence. Link each approval to test results, infrastructure plans, dashboards, runbooks, or documented risk acceptance.

## Common Production Readiness Gaps

| Gap | Production impact | Required action |
|---|---|---|
| Capacity based only on average traffic | Peak throttling | Model peak records/sec and bytes/sec |
| No stable event ID | Duplicate business operations | Add durable event identity |
| Checkpoint before database commit | Potential event loss | Commit before checkpointing |
| Unbounded consumer concurrency | Database overload | Apply bounded workers and backpressure |
| No archive strategy | Limited historical recovery | Archive to S3 when required |
| No replay testing | Recovery may fail during incidents | Test replay procedures |
| No hot-key testing | Uneven shard utilization | Test realistic key distributions |
| Broad IAM permissions | Larger security impact | Apply least privilege |
| No operational alerts | Delayed incident detection | Define actionable alerts |
| No recovery runbooks | Slow incident resolution | Document and exercise recovery |

## Key Takeaways

- Production readiness requires validating the complete event lifecycle, from producer publishing through consumer processing and downstream persistence.
- Capacity planning must account for peak traffic, record sizes, partition-key distribution, consumer throughput, and downstream limits.
- Idempotency, transactional processing, checkpoint recovery, and controlled replay are essential for reliable event processing.
- Security, encryption, least-privilege IAM, infrastructure automation, and monitoring must be established before production deployment.
- Load testing, failure testing, operational runbooks, and disaster recovery exercises provide evidence that the system can operate reliably under real production conditions.