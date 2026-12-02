# 06- Stream and Resource Availability Issues

## Overview

Amazon Kinesis Data Streams availability issues occur when a stream, shard, registered consumer, or related AWS resource cannot be accessed or is not in a state that supports the requested operation.

These failures can interrupt event ingestion, consumer processing, and downstream data pipelines.

Common symptoms include:

- Stream creation or deletion failures.
- Stream stuck in `CREATING`, `UPDATING`, or `DELETING`.
- `ResourceNotFoundException` during producer or consumer operations.
- `ResourceInUseException` during resource modifications.
- Shards unavailable or not in an expected state.
- Consumer registration or subscription failures.
- Resharding operations that do not complete as expected.
- Incorrect Region, account, or resource identifiers.
- Temporary service disruptions or API throttling.

Resource availability troubleshooting requires distinguishing between resource lifecycle problems, configuration errors, authorization failures, service limits, and transient service conditions.

A stream can exist but still be unavailable for a particular operation. For example, a stream in `CREATING` state cannot be treated as ready for normal record ingestion.

This document explains how to diagnose Kinesis resource availability failures, inspect stream and shard states, recover from lifecycle problems, and design production systems that tolerate temporary resource unavailability.

## Kinesis Resource Lifecycle

### Stream States

A Kinesis stream moves through lifecycle states as AWS creates, modifies, and deletes the resource.

| State | Meaning | Operational behavior |
|---|---|---|
| `CREATING` | Stream creation is in progress | Wait before normal operations |
| `ACTIVE` | Stream is available | Normal stream operations are supported |
| `UPDATING` | Stream configuration is being modified | Some operations may be temporarily restricted |
| `DELETING` | Stream deletion is in progress | Do not expect normal access |
| `UPDATING` or related transitional conditions | Configuration or capacity changes are being applied | Inspect the operation and wait for completion |

For normal ingestion and consumption, the expected stream state is `ACTIVE`.

Do not assume that successful completion of a stream creation API request means the stream is immediately ready for all operations.

### Stream Lifecycle Flow

```mermaid
stateDiagram-v2
    [*] --> CREATING
    CREATING --> ACTIVE
    ACTIVE --> UPDATING
    UPDATING --> ACTIVE
    ACTIVE --> DELETING
    DELETING --> [*]
```

A failed or delayed transition should be investigated using the stream description, CloudTrail events, and the operation that initiated the change.

### Why Lifecycle States Matter

A backend application may start immediately after infrastructure deployment and attempt to access a stream that is still being created.

For example:

1. Terraform creates a Kinesis stream.
2. A deployment pipeline starts a consumer.
3. The consumer immediately calls `DescribeStreamSummary`.
4. The stream is still `CREATING`.
5. The application fails during initialization.

This is a deployment sequencing problem, not necessarily an application defect.

Use readiness checks and bounded retries before starting dependent workloads.

## Initial Troubleshooting Workflow

Start by confirming the identity and resource being accessed.

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

Confirm:

- AWS account ID.
- IAM role or user.
- Assumed-role session.
- Expected deployment environment.

An incorrect AWS profile can make an existing stream appear unavailable because the command is targeting a different account.

### Verify AWS Region

```bash
aws configure get region
```

For a specific profile:

```bash
aws configure get region --profile production
```

Explicitly specify the Region during investigation:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Kinesis streams are Region-specific. A stream in `ap-south-1` is not available through a request directed to `us-east-1`.

### Verify Stream Existence

```bash
aws kinesis list-streams \
  --region ap-south-1
```

Describe the target stream:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect relevant fields:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.{
    Name:StreamName,
    ARN:StreamARN,
    Status:StreamStatus,
    Mode:StreamModeDetails.StreamMode
  }'
```

If the stream cannot be found, verify the account, Region, stream name, and resource lifecycle.

### Initial Diagnostic Decision Tree

```mermaid
flowchart TD
    A[Application cannot access Kinesis resource] --> B[Verify AWS identity]
    B --> C[Verify Region and resource name]
    C --> D{Resource exists?}
    D -->|No| E[Check account, Region, deletion and deployment]
    D -->|Yes| F[Inspect resource state]
    F --> G{State ACTIVE?}
    G -->|No| H[Investigate lifecycle transition]
    G -->|Yes| I[Inspect IAM and resource policies]
    I --> J{Authorized?}
    J -->|No| K[Correct authorization]
    J -->|Yes| L[Inspect service limits and API errors]
    L --> M[Check CloudWatch and CloudTrail]
    M --> N[Apply recovery procedure]
```

## ResourceNotFoundException

### What It Means

`ResourceNotFoundException` indicates that the requested resource could not be found in the context of the API operation.

For Kinesis, common causes include:

- Incorrect stream name.
- Incorrect consumer name.
- Wrong AWS Region.
- Wrong AWS account.
- Resource deleted before the request.
- Resource creation not completed.
- Incorrect ARN.
- Stale application configuration.

### Example Error

```text
ResourceNotFoundException:
Stream orders-stream under account 123456789012
does not exist.
```

### Troubleshooting

Verify the stream:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

List available streams:

```bash
aws kinesis list-streams \
  --region ap-south-1
```

Verify the stream ARN:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.StreamARN' \
  --output text
```

For enhanced fan-out consumers, inspect registered consumers:

```bash
aws kinesis list-stream-consumers \
  --stream-arn <stream-arn> \
  --region ap-south-1
```

### Production Considerations

Avoid hardcoding resource identifiers independently across application components.

Use deployment configuration, environment variables, or a configuration service to maintain consistent resource references.

Example:

```python
import os

AWS_REGION = os.environ["AWS_REGION"]
KINESIS_STREAM_NAME = os.environ["KINESIS_STREAM_NAME"]
```

Validate configuration during application startup and fail with a clear configuration error rather than repeatedly retrying an invalid resource name.

## ResourceInUseException

### What It Means

`ResourceInUseException` indicates that an operation cannot proceed because the resource is currently being used or is in a state that conflicts with the requested operation.

Examples include:

- Deleting a stream while another operation is modifying it.
- Attempting incompatible stream configuration changes.
- Performing an operation while a previous lifecycle transition is still in progress.
- Trying to create a resource with an existing name.

### Example

```text
ResourceInUseException:
Stream is currently being updated.
```

### Troubleshooting

Inspect the stream state:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

If an operation is in progress, wait for it to finish before retrying the conflicting operation.

Do not repeatedly issue the same update or delete request while the resource is transitioning.

### Recommended Recovery

1. Identify the operation that initiated the transition.
2. Inspect the current stream status.
3. Check deployment and infrastructure logs.
4. Wait for the resource to reach a stable state.
5. Retry the intended operation only after validating its preconditions.

Use bounded polling rather than continuous API requests.

## Stream Creation Failures

### Common Causes

Stream creation can fail because of:

- Insufficient IAM permissions.
- Invalid stream configuration.
- Account-level service quotas.
- Invalid encryption configuration.
- Resource naming conflicts.
- Service-side errors.
- Incorrect Region.

### Create a Stream

Provisioned mode:

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --shard-count 2 \
  --region ap-south-1
```

On-demand mode:

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Choose the stream mode according to workload characteristics and capacity-management requirements.

### Wait for Stream Availability

Use the AWS CLI waiter:

```bash
aws kinesis wait stream-exists \
  --stream-name orders-stream \
  --region ap-south-1
```

The waiter confirms that the stream exists, but production applications should still verify that the stream is `ACTIVE` before relying on it.

Inspect the final state:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'StreamDescriptionSummary.StreamStatus' \
  --output text
```

### Python Readiness Check

```python
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError


def wait_for_active_stream(
    stream_name: str,
    region: str,
    timeout_seconds: int = 300,
) -> None:
    client = boto3.client("kinesis", region_name=region)
    deadline = time.monotonic() + timeout_seconds

    while time.monotonic() < deadline:
        try:
            response = client.describe_stream_summary(
                StreamName=stream_name
            )

            status = response["StreamDescriptionSummary"]["StreamStatus"]

            if status == "ACTIVE":
                return

            if status == "DELETING":
                raise RuntimeError(
                    f"Stream {stream_name} is being deleted"
                )

        except ClientError as exc:
            code = exc.response.get("Error", {}).get("Code")

            if code not in {
                "ResourceNotFoundException",
                "LimitExceededException",
                "InternalFailure",
            }:
                raise

        except BotoCoreError:
            raise

        time.sleep(5)

    raise TimeoutError(
        f"Stream {stream_name} did not become ACTIVE "
        f"within {timeout_seconds} seconds"
    )
```

This example uses bounded polling and a monotonic clock.

In production, refine retry behavior according to the actual error code. For example, a persistent authorization failure should not be treated as a transient lifecycle condition.

## Stream Update and Configuration Failures

Kinesis stream configuration changes can temporarily affect resource availability.

Common changes include:

- Shard count changes.
- Retention period changes.
- Encryption configuration changes.
- Stream mode-related operations.
- Enhanced monitoring configuration.

### Inspect Stream Configuration

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect the full stream description:

```bash
aws kinesis describe-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

Review:

- Stream status.
- Stream mode.
- Shard count.
- Retention period.
- Encryption type.
- KMS key ID.
- Open and closed shard information.

### Shard Count Updates

For provisioned streams, shard count changes can be performed using `UpdateShardCount`.

Example:

```bash
aws kinesis update-shard-count \
  --stream-name orders-stream \
  --target-shard-count 4 \
  --scaling-type UNIFORM_SCALING \
  --region ap-south-1
```

A shard-count update is an asynchronous operation.

After requesting the change, inspect the stream status and wait for the operation to complete before initiating another conflicting update.

Do not assume that increasing shard count automatically resolves all availability or throughput problems. Hot partition keys and downstream bottlenecks can remain.

### Retention Period Changes

Increase retention:

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 168 \
  --region ap-south-1
```

Decrease retention:

```bash
aws kinesis decrease-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 24 \
  --region ap-south-1
```

Retention changes should be coordinated with consumer recovery requirements and data retention policies.

## Shard Availability and Lifecycle Problems

### Understanding Shard States

A Kinesis stream is composed of shards. Shards can be created, split, merged, and closed as stream topology changes.

A shard may be closed after resharding. Its records can still be available for consumption according to the stream's retention period.

A closed shard is not necessarily a failed shard.

### Shard Lifecycle

```mermaid
flowchart TD
    A[Open parent shard] --> B[Resharding operation]
    B --> C{Operation type}
    C -->|Split| D[Two child shards]
    C -->|Merge| E[One resulting shard]
    D --> F[Parent shard closed]
    E --> F
    F --> G[Consumers process remaining parent records]
    G --> H[Consumers discover child shards]
```

### Inspect Shards

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1
```

Inspect shard identifiers and hash-key ranges:

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1 \
  --query 'Shards[].{
    ShardId:ShardId,
    ParentShardId:ParentShardId,
    AdjacentParentShardId:AdjacentParentShardId,
    StartingHashKey:HashKeyRange.StartingHashKey,
    EndingHashKey:HashKeyRange.EndingHashKey
  }'
```

Use shard metadata to understand the current topology and parent-child relationships.

### Common Shard Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Expected shard missing | Resharding or incorrect stream | Inspect shard metadata |
| Closed shard | Split or merge completed | Process remaining records |
| Child shard not discovered | Consumer discovery logic is incomplete | Inspect shard synchronization |
| Shard iterator unavailable | Expired iterator or invalid shard | Request a new iterator |
| Read throttling | Shared read throughput exceeded | Inspect read metrics |
| Uneven shard traffic | Partition-key skew | Analyze key distribution |

### Production Considerations

Consumers should handle shard topology changes dynamically.

Do not permanently hardcode shard IDs in an application.

When using KCL, rely on its shard coordination and lifecycle management. When using custom consumers, implement shard discovery, parent-child handling, iterator renewal, and checkpoint recovery carefully.

## Expired Shard Iterators

### What Causes Iterator Expiration?

Kinesis shard iterators have a limited validity period.

An application that stores an iterator and reuses it after expiration can receive an error.

This can happen when:

- Processing takes too long.
- A consumer is paused.
- A worker is suspended.
- An application stores iterators across restarts.
- A downstream operation blocks the polling loop.

### Correct Recovery

A shard iterator is a temporary read position, not a durable checkpoint.

Persist sequence numbers or use a consumer library that manages checkpointing.

When an iterator expires:

1. Retrieve the last durable checkpoint.
2. Request a new iterator from the appropriate sequence position.
3. Resume processing.
4. Preserve idempotency to handle possible duplicate records.

Example:

```python
def create_iterator(
    client,
    stream_name: str,
    shard_id: str,
    sequence_number: str | None = None,
) -> str:
    if sequence_number:
        response = client.get_shard_iterator(
            StreamName=stream_name,
            ShardId=shard_id,
            ShardIteratorType="AFTER_SEQUENCE_NUMBER",
            StartingSequenceNumber=sequence_number,
        )
    else:
        response = client.get_shard_iterator(
            StreamName=stream_name,
            ShardId=shard_id,
            ShardIteratorType="TRIM_HORIZON",
        )

    return response["ShardIterator"]
```

Do not use `LATEST` automatically during recovery if older unprocessed records must be preserved.

## Registered Consumer Availability

Enhanced fan-out consumers are registered resources associated with a stream.

A consumer can become unavailable because of:

- Incorrect consumer ARN.
- Consumer not registered.
- Consumer registration still in progress.
- Consumer deleted.
- Incorrect stream association.
- Missing IAM permissions.
- Registration or subscription limits.

### List Registered Consumers

```bash
aws kinesis list-stream-consumers \
  --stream-arn <stream-arn> \
  --region ap-south-1
```

Inspect a consumer:

```bash
aws kinesis describe-stream-consumer \
  --stream-arn <stream-arn> \
  --consumer-name orders-analytics \
  --region ap-south-1
```

Verify:

- Consumer name.
- Consumer ARN.
- Associated stream ARN.
- Consumer status.
- Registration timestamp.

### Register a Consumer

```bash
aws kinesis register-stream-consumer \
  --stream-arn <stream-arn> \
  --consumer-name orders-analytics \
  --region ap-south-1
```

Registration is asynchronous. Wait for the consumer to become active before attempting to subscribe.

### Subscribe to a Shard

Enhanced fan-out consumers use `SubscribeToShard`.

The application must use the correct registered consumer ARN and have the required IAM permissions.

A successful stream lookup does not prove that enhanced fan-out subscription is available.

## Service Quotas and Resource Limits

Kinesis operations can fail when account-level or resource-level limits are exceeded.

### Common Limit-Related Problems

- Too many streams.
- Too many registered consumers.
- Shard scaling constraints.
- Excessive concurrent control-plane operations.
- API request throttling.
- Limits on stream or consumer creation.

### Inspect Service Quotas

Use the AWS Service Quotas console or CLI:

```bash
aws service-quotas list-service-quotas \
  --service-code kinesis \
  --region ap-south-1
```

Inspect a specific quota:

```bash
aws service-quotas get-service-quota \
  --service-code kinesis \
  --quota-code <quota-code> \
  --region ap-south-1
```

Not every Kinesis limit is necessarily exposed through Service Quotas. Consult the relevant Kinesis service quota documentation when investigating a specific API limit.

### Responding to LimitExceededException

Recommended procedure:

1. Identify the API operation that failed.
2. Inspect the error message and CloudTrail event.
3. Determine whether the limit is account-level, resource-level, or operation-specific.
4. Check current resource usage.
5. Reduce unnecessary resource creation or concurrent operations.
6. Request a quota increase when supported and justified.

Do not repeatedly retry a request that cannot succeed until resource usage or the applicable quota changes.

## API Throttling and Transient Service Errors

Resource availability problems can also result from temporary service conditions.

Common errors include:

- `LimitExceededException`
- `ProvisionedThroughputExceededException`
- `InternalFailure`
- `ServiceUnavailable`
- HTTP 5xx responses.

These errors require different recovery strategies.

| Error category | Recommended response |
|---|---|
| Authorization failure | Correct permissions |
| Resource not found | Verify resource identity and lifecycle |
| Resource in use | Wait for conflicting operation |
| Throttling | Back off and reduce request pressure |
| Provisioned throughput exceeded | Review shard capacity and workload distribution |
| Internal service failure | Retry with bounded exponential backoff |
| Invalid request | Correct request parameters |

### Exponential Backoff with Jitter

Use exponential backoff with jitter for retryable failures.

```python
import random
import time
from collections.abc import Callable
from typing import TypeVar

from botocore.exceptions import ClientError

T = TypeVar("T")


RETRYABLE_ERRORS = {
    "LimitExceededException",
    "ProvisionedThroughputExceededException",
    "InternalFailure",
    "ServiceUnavailable",
}


def call_with_retry(
    operation: Callable[[], T],
    max_attempts: int = 5,
    base_delay: float = 0.5,
    max_delay: float = 10.0,
) -> T:
    for attempt in range(max_attempts):
        try:
            return operation()

        except ClientError as exc:
            code = exc.response.get("Error", {}).get("Code")

            if code not in RETRYABLE_ERRORS:
                raise

            if attempt == max_attempts - 1:
                raise

            delay = min(max_delay, base_delay * (2 ** attempt))
            time.sleep(random.uniform(0, delay))

    raise RuntimeError("Retry loop exited unexpectedly")
```

This is an application-level example. Configure the Boto3 retry mode and maximum attempts deliberately so that SDK retries and application retries do not multiply unexpectedly.

Do not retry:

- `AccessDeniedException`.
- Invalid stream names.
- Invalid resource ARNs.
- Permanently invalid request parameters.

Those require configuration or authorization changes.

## Application-Level Resource Readiness

Production applications should not assume that infrastructure resources are immediately available after deployment.

A service that depends on Kinesis should implement an explicit readiness strategy.

### Readiness vs Liveness

| Probe | Purpose | Kinesis dependency |
|---|---|---|
| Liveness | Determines whether the application process is functioning | Should not fail solely because Kinesis is temporarily unavailable |
| Readiness | Determines whether the application can serve its intended workload | Can include required Kinesis dependency checks |
| Startup | Allows time for initialization | Can wait for required resource availability |

A temporary Kinesis outage should not necessarily trigger an endless container restart loop.

For Kubernetes, distinguish between a process failure and a dependency availability failure.

### FastAPI Readiness Endpoint

```python
import os

import boto3
from botocore.exceptions import BotoCoreError, ClientError
from fastapi import FastAPI, Response, status

app = FastAPI()

kinesis = boto3.client(
    "kinesis",
    region_name=os.environ["AWS_REGION"],
)

stream_name = os.environ["KINESIS_STREAM_NAME"]


@app.get("/health/ready")
def readiness(response: Response) -> dict[str, str]:
    try:
        result = kinesis.describe_stream_summary(
            StreamName=stream_name
        )

        stream_status = result["StreamDescriptionSummary"]["StreamStatus"]

        if stream_status != "ACTIVE":
            response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
            return {
                "status": "not_ready",
                "dependency": "kinesis",
                "stream_status": stream_status,
            }

        return {
            "status": "ready",
            "dependency": "kinesis",
        }

    except (BotoCoreError, ClientError):
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE

        return {
            "status": "not_ready",
            "dependency": "kinesis",
        }
```

For high-volume deployments, avoid making every health probe generate a Kinesis API request.

Use cached dependency state, controlled probe intervals, and appropriate timeouts.

Do not expose detailed AWS error messages or sensitive resource information through public health endpoints.

## Terraform and Deployment Ordering

Infrastructure dependencies must be ready before dependent applications start.

### Common Deployment Problem

```text
Terraform creates Kinesis stream
        |
        v
Application deployment starts immediately
        |
        v
Consumer initializes before stream is ACTIVE
        |
        v
Resource or lifecycle error
```

### Terraform Example

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-stream"
  shard_count      = 2
  retention_period = 48

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  tags = {
    Environment = "production"
    Application = "orders"
  }
}
```

A deployment system should verify the stream is active before deploying or enabling consumers.

Terraform resource dependency ordering ensures that dependent resources are created in the correct order, but it does not automatically guarantee that every external application is ready to consume the stream.

Use deployment health checks or an explicit readiness stage.

### CI/CD Readiness Check

```yaml
- name: Wait for Kinesis stream
  run: |
    aws kinesis wait stream-exists \
      --stream-name orders-stream \
      --region ap-south-1

- name: Verify stream is active
  run: |
    STATUS=$(aws kinesis describe-stream-summary \
      --stream-name orders-stream \
      --region ap-south-1 \
      --query 'StreamDescriptionSummary.StreamStatus' \
      --output text)

    if [ "$STATUS" != "ACTIVE" ]; then
      echo "Kinesis stream is not ACTIVE: $STATUS"
      exit 1
    fi
```

For production pipelines, add a bounded polling stage if the stream can remain in a transitional state after it becomes discoverable.

## CloudWatch Monitoring

Monitor both resource state and operational symptoms.

### Important Metrics

| Metric | Purpose | What to investigate |
|---|---|---|
| `IncomingRecords` | Record ingestion volume | Unexpected traffic changes |
| `IncomingBytes` | Incoming data volume | Increased payload size |
| `WriteProvisionedThroughputExceeded` | Write capacity throttling | Shard capacity and partition keys |
| `ReadProvisionedThroughputExceeded` | Read capacity throttling | Consumer read pressure |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag | Consumer health and downstream processing |
| `GetRecords.Records` | Records retrieved | Consumer read activity |
| `GetRecords.Bytes` | Bytes retrieved | Read throughput |

Resource lifecycle status is generally inspected through APIs and service events rather than relying on these data-plane metrics alone.

### Monitor Resource Availability

Track:

- Stream status.
- Stream creation and deletion failures.
- Consumer registration failures.
- Shard scaling operations.
- API throttling.
- Resource-not-found errors.
- Authorization failures.
- Consumer startup failures.

Use CloudWatch dashboards and application metrics to correlate resource transitions with ingestion and consumption failures.

### Example Alarm for Read Throttling

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name orders-stream-read-throttling \
  --namespace AWS/Kinesis \
  --metric-name ReadProvisionedThroughputExceeded \
  --dimensions Name=StreamName,Value=orders-stream \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions <sns-topic-arn> \
  --region ap-south-1
```

This example is for provisioned read-throttling monitoring. Adjust dimensions and metric selection for the monitoring configuration and stream mode.

## CloudTrail Investigation

CloudTrail helps establish which operation changed a resource or failed during an incident.

Inspect events such as:

- `CreateStream`
- `DeleteStream`
- `DescribeStream`
- `UpdateShardCount`
- `IncreaseStreamRetentionPeriod`
- `DecreaseStreamRetentionPeriod`
- `RegisterStreamConsumer`
- `DeregisterStreamConsumer`
- `PutResourcePolicy`
- `DeleteResourcePolicy`

Query a specific operation:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=UpdateShardCount \
  --max-results 50 \
  --region ap-south-1
```

Inspect:

- Caller identity.
- Event time.
- Resource name or ARN.
- Request parameters.
- Error code.
- Error message.
- Source IP address.

CloudTrail Event History is useful for management operations, but it is not a complete record of every Kinesis data-plane request. Configure the appropriate logging capabilities when deeper data-plane investigation is required.

## High Availability and Recovery

### Avoid Single-Point Dependencies

A production architecture should tolerate temporary Kinesis resource unavailability.

Consider:

- Multiple application instances.
- Durable producer-side buffering.
- Bounded retries.
- Consumer checkpointing.
- Idempotent downstream processing.
- Graceful application startup.
- Health-based traffic management.

A producer should not silently discard events when the stream is temporarily unavailable.

### Producer Buffering

For important business events, use a durable outbox or another persistent buffering mechanism.

For example, a Django application can write a business transaction and an outbox event in the same PostgreSQL transaction. A separate publisher sends pending events to Kinesis.

This prevents a temporary Kinesis outage from causing the business transaction and event publication to become inconsistent.

### Recovery Architecture

```mermaid
flowchart LR
    A[Backend API] --> B[(PostgreSQL)]
    B --> C[Transactional Outbox]
    C --> D[Publisher Worker]
    D --> E[Kinesis Data Stream]
    E --> F[Consumer]
    F --> G[Downstream Service]
    D --> H[Retry and Failure Monitoring]
```

The publisher should:

- Retry transient failures.
- Preserve event identity.
- Mark events published only after successful acknowledgement.
- Use bounded concurrency.
- Avoid duplicate side effects through idempotency.

The consumer should:

- Resume from durable checkpoints.
- Handle shard lifecycle changes.
- Process records idempotently.
- Monitor lag and downstream health.

### Disaster Recovery

Define:

- Stream recreation procedures.
- Infrastructure-as-code recovery.
- Event replay requirements.
- Retention requirements.
- Backup or archival strategy.
- Cross-Region recovery architecture.
- Consumer checkpoint recovery.
- Maximum acceptable data loss and recovery time.

Kinesis stream deletion or prolonged unavailability can affect event availability. If the workload requires recovery beyond stream retention, maintain an independent durable event archive.

## Security Considerations

Resource availability troubleshooting should not weaken access controls.

Follow these practices:

- Use IAM roles and temporary credentials.
- Restrict stream access to required principals.
- Protect resource policies from unauthorized modification.
- Encrypt streams using appropriate KMS configuration.
- Restrict KMS key administration.
- Avoid logging sensitive event payloads.
- Protect CloudTrail and CloudWatch access.
- Use private network connectivity where required.
- Separate deployment and runtime permissions.

Resource deletion and configuration changes should be restricted to controlled deployment or administrative roles.

For production streams, consider safeguards against accidental deletion and unauthorized retention reductions.

## Cost Considerations

Resource availability incidents can create unnecessary costs through:

- Repeated failed API calls.
- Excessive polling.
- Unnecessary shard capacity.
- Unused registered consumers.
- Extended retention.
- Duplicate stream creation.
- Excessive producer retries.
- Additional buffering infrastructure.

Use bounded polling and retry policies.

Review resource utilization before increasing capacity or creating replacement streams.

Do not create a new stream as the default response to every availability failure. First determine whether the existing stream is temporarily transitioning, misconfigured, throttled, or inaccessible.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Assuming stream creation means immediate readiness | Stream may still be `CREATING` | Wait for `ACTIVE` |
| Ignoring AWS Region | Requests target a different resource namespace | Configure Region explicitly |
| Testing with the wrong AWS profile | Produces misleading resource-not-found results | Verify caller identity |
| Retrying `ResourceInUseException` continuously | Repeated requests conflict with lifecycle operations | Wait for a stable state |
| Treating closed shards as failed shards | Closed shards can contain unprocessed records | Process remaining records |
| Hardcoding shard IDs | Resharding changes stream topology | Discover shards dynamically |
| Persisting shard iterators | Iterators expire | Persist durable checkpoints |
| Restarting with `LATEST` during recovery | Can skip existing records | Resume from a valid checkpoint |
| Scaling shards without investigating partition keys | Hot keys may remain concentrated | Analyze distribution |
| Using unbounded readiness polling | Can generate unnecessary API traffic | Use bounded polling and backoff |
| Restarting containers for every dependency failure | Can create restart loops | Separate readiness from liveness |
| Creating replacement streams immediately | Can introduce duplicate or split event pipelines | Diagnose the existing resource first |

## Troubleshooting Checklist

### Identity and Configuration

- [ ] Verified the AWS account ID.
- [ ] Verified the IAM principal.
- [ ] Verified the AWS Region.
- [ ] Verified stream name and ARN.
- [ ] Checked application environment variables.
- [ ] Confirmed that the intended resource belongs to the expected environment.

### Stream Availability

- [ ] Confirmed the stream exists.
- [ ] Inspected stream status.
- [ ] Confirmed the stream is `ACTIVE`.
- [ ] Checked recent create, update, and delete operations.
- [ ] Inspected shard metadata.
- [ ] Checked stream mode and retention configuration.

### Consumers and Shards

- [ ] Verified registered consumer status.
- [ ] Confirmed enhanced fan-out consumer ARN.
- [ ] Checked shard iterator validity.
- [ ] Verified parent-child shard handling.
- [ ] Confirmed checkpoint recovery behavior.
- [ ] Checked consumer lag.

### Service and Infrastructure

- [ ] Checked IAM and resource policies.
- [ ] Reviewed service quotas.
- [ ] Inspected API throttling.
- [ ] Reviewed CloudWatch metrics.
- [ ] Checked CloudTrail events.
- [ ] Verified Terraform deployment ordering.
- [ ] Confirmed application readiness checks.

### Recovery

- [ ] Applied bounded retries only to transient errors.
- [ ] Avoided duplicate resource creation.
- [ ] Preserved unprocessed records.
- [ ] Verified downstream consistency.
- [ ] Confirmed normal ingestion and consumption after recovery.
- [ ] Documented the root cause and corrective action.

## Interview Questions

### What does the `ACTIVE` stream state indicate?

It indicates that the stream is available for normal operations. Applications should verify this state before depending on a newly created or modified stream.

### What is the difference between `ResourceNotFoundException` and `ResourceInUseException`?

`ResourceNotFoundException` indicates that the requested resource cannot be found in the current request context. `ResourceInUseException` indicates that the resource exists but the requested operation conflicts with its current state or usage.

### Why can a stream exist but still be unavailable?

It may be in a transitional state such as `CREATING`, `UPDATING`, or `DELETING`, or the request may be blocked by IAM, resource policies, quotas, or network restrictions.

### Why should shard IDs not be hardcoded?

Resharding changes stream topology. Consumers must discover shards dynamically and handle parent-child relationships to avoid missing records.

### What should an application do when a shard iterator expires?

Retrieve a new iterator from a durable checkpoint or known sequence number. Do not treat the iterator itself as a permanent checkpoint.

### How do you prevent application startup failures when a stream is still being created?

Use bounded readiness checks that inspect stream status, and ensure the application starts consuming only after the stream reaches `ACTIVE`.

### Should every Kinesis availability error be retried?

No. Retry transient service failures and throttling with bounded exponential backoff and jitter. Correct invalid resource names, authorization failures, and invalid configurations instead of retrying them indefinitely.

### How can a backend preserve events during temporary Kinesis unavailability?

Use a durable transactional outbox or persistent buffer, retry publication safely, preserve event identifiers, and make downstream processing idempotent.

## Key Takeaways

- Verify AWS identity, account, Region, resource identifiers, and lifecycle state before diagnosing a Kinesis availability failure.
- A stream must reach `ACTIVE` before normal ingestion and consumption should be expected; resource creation and configuration changes are asynchronous.
- Shard and consumer availability must account for resharding, parent-child relationships, iterator expiration, and enhanced fan-out registration.
- Use bounded retries with exponential backoff for transient failures, but correct permanent configuration, authorization, and quota problems directly.
- Production systems should combine readiness checks, durable event buffering, checkpoint recovery, monitoring, and infrastructure-as-code to tolerate temporary resource unavailability.