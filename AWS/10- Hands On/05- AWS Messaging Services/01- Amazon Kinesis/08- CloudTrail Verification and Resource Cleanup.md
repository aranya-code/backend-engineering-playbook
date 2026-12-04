# 08- CloudTrail Verification and Resource Cleanup

## Overview

Amazon Kinesis Data Streams integrates with AWS CloudTrail to record API activity performed against Kinesis resources. CloudTrail provides an audit trail of management operations, helping engineering and security teams understand who performed an action, when it occurred, which resource was affected, and whether the request succeeded.

CloudTrail verification is particularly important when managing production streams because operations such as creating streams, registering consumers, changing retention, enabling encryption, and deleting resources can affect data availability and application behavior.

Resource cleanup is equally important in hands-on environments. Kinesis streams, enhanced fan-out consumers, CloudWatch alarms, dashboards, IAM policies, and supporting resources can continue to incur costs or create security exposure after testing is complete.

This document covers:

- CloudTrail event history and event lookup.
- Kinesis management-event verification.
- CloudTrail trails and S3 delivery.
- EventBridge integration for automated monitoring.
- Audit investigation using AWS CLI and Python.
- Resource inventory and dependency-aware cleanup.
- Production audit and cleanup practices.

## CloudTrail Architecture for Kinesis

CloudTrail records supported AWS API activity. For Kinesis, management events can capture operations that create, configure, inspect, and delete stream resources.

```mermaid
flowchart TD
    U[Engineer or AWS Workload] --> API[Kinesis API]
    API --> K[Kinesis Data Streams]

    API --> CT[AWS CloudTrail]
    CT --> EH[CloudTrail Event History]
    CT --> S3[(S3 Audit Bucket)]

    CT --> EB[Amazon EventBridge]
    EB --> A[Security or Operations Automation]

    S3 --> ATH[Athena Audit Queries]
```

The audit flow is:

1. An IAM identity or AWS workload invokes a Kinesis API.
2. Kinesis processes the API request.
3. CloudTrail records supported API activity.
4. Events become available through CloudTrail Event History or a configured trail.
5. Events can be delivered to S3 and optionally integrated with EventBridge.
6. Security and operations teams use the records for investigation, compliance, and automation.

CloudTrail and CloudWatch serve different purposes.

| Service | Primary responsibility |
|---|---|
| CloudTrail | Records AWS API activity for auditing |
| CloudWatch Metrics | Measures service and application behavior |
| CloudWatch Logs | Stores application and service logs |
| EventBridge | Routes matching events to targets |
| Amazon S3 | Stores durable audit records |

CloudTrail answers questions such as who changed a stream's retention configuration. CloudWatch answers questions such as whether the stream is experiencing read throttling.

## CloudTrail Event Types

CloudTrail classifies events into different categories.

| Event category | Description | Kinesis examples |
|---|---|---|
| Management events | Record control-plane operations | CreateStream, DeleteStream, UpdateShardCount |
| Data events | Record supported data-plane operations | Supported record-level operations where CloudTrail data-event logging is available |
| Insights events | Identify unusual API activity patterns | Unusual increases in supported API activity |

### Management events

Management events capture control-plane operations.

Common Kinesis operations include:

| API operation | Purpose |
|---|---|
| `CreateStream` | Creates a Kinesis stream |
| `DeleteStream` | Deletes a stream |
| `DescribeStream` | Retrieves stream information |
| `DescribeStreamSummary` | Retrieves stream summary information |
| `UpdateShardCount` | Changes provisioned shard count |
| `IncreaseStreamRetentionPeriod` | Increases record retention |
| `DecreaseStreamRetentionPeriod` | Decreases record retention |
| `StartStreamEncryption` | Enables stream encryption |
| `StopStreamEncryption` | Disables stream encryption |
| `RegisterStreamConsumer` | Registers an enhanced fan-out consumer |
| `DeregisterStreamConsumer` | Removes an enhanced fan-out consumer registration |

Management events are generally enabled in CloudTrail Event History without requiring a separately configured trail.

### Data events

Data events provide visibility into supported data-plane operations.

For a Kinesis workload, these can be relevant when auditing record-level activity, such as publishing or consuming records, where the relevant event types are supported.

Important considerations:

- Data events are not automatically included in CloudTrail Event History in the same way as management events.
- A trail or event data store must be configured to collect the relevant supported data events.
- Data-event logging can generate significant event volume and additional charges.
- Verify the supported resource types and event selectors for the specific Kinesis operations before relying on data events for auditing.

Do not assume that enabling CloudTrail management events provides a complete record of every record published to or retrieved from a stream.

### Insights events

CloudTrail Insights can identify unusual patterns in supported management API activity.

For example, an unexpected increase in stream deletion or configuration-change operations may warrant investigation.

Insights is intended to identify unusual API activity, not replace explicit security alarms or application monitoring.

## Verify Kinesis API Activity with CloudTrail Event History

CloudTrail Event History provides a searchable history of management events for the selected AWS account and Region.

It is useful for investigating recent Kinesis resource changes without first creating a custom audit pipeline.

### Verify the AWS identity

Before investigating events, confirm the active AWS identity.

```bash
aws sts get-caller-identity \
    --region ap-south-1
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/deployment-user"
}
```

Use the account and Region associated with the Kinesis stream.

### Look up CreateStream events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=CreateStream \
    --region ap-south-1
```

This retrieves recent matching events from Event History.

### Look up DeleteStream events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteStream \
    --region ap-south-1
```

Use this when investigating whether a stream was deleted and which identity initiated the operation.

### Look up UpdateShardCount events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=UpdateShardCount \
    --region ap-south-1
```

This helps investigate changes to provisioned stream capacity.

### Look up consumer registration events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=RegisterStreamConsumer \
    --region ap-south-1
```

Check consumer deregistration activity:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=DeregisterStreamConsumer \
    --region ap-south-1
```

### Filter by username

CloudTrail supports lookup by several attributes, including username.

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=Username,AttributeValue=deployment-user \
    --region ap-south-1
```

Other useful lookup attributes include:

| Attribute | Purpose |
|---|---|
| `EventId` | Retrieve a specific event |
| `EventName` | Find a particular API operation |
| `EventSource` | Filter by AWS service |
| `ResourceName` | Find events associated with a resource name |
| `ResourceType` | Filter by resource type |
| `Username` | Find activity associated with an identity |

CloudTrail Event History supports one lookup attribute per request. For more complex investigations, retrieve events and filter their contents programmatically or query delivered logs.

### Filter Kinesis events by service

Kinesis API events use the Kinesis service event source.

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kinesis.amazonaws.com \
    --region ap-south-1
```

This retrieves matching events for the service rather than a single API operation.

### Retrieve a specific event

After identifying an event ID:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventId,AttributeValue=EVENT_ID \
    --region ap-south-1
```

Replace `EVENT_ID` with the actual event identifier.

## Understand CloudTrail Event Records

CloudTrail returns event records containing details about the API request.

Example structure:

```json
{
  "EventId": "example-event-id",
  "EventName": "CreateStream",
  "EventSource": "kinesis.amazonaws.com",
  "Username": "deployment-user",
  "EventTime": "2026-11-22T08:30:00Z",
  "CloudTrailEvent": "{\"eventVersion\":\"1.09\",\"userIdentity\":{\"type\":\"IAMUser\",\"userName\":\"deployment-user\"},\"eventSource\":\"kinesis.amazonaws.com\",\"eventName\":\"CreateStream\",\"awsRegion\":\"ap-south-1\",\"requestParameters\":{\"streamName\":\"orders-stream\",\"shardCount\":3},\"responseElements\":null,\"readOnly\":false,\"eventType\":\"AwsApiCall\",\"managementEvent\":true}"
}
```

The `CloudTrailEvent` field contains a serialized JSON event.

Important fields include:

| Field | Purpose |
|---|---|
| `eventTime` | Time the API request occurred |
| `eventSource` | AWS service that received the request |
| `eventName` | API operation name |
| `awsRegion` | Region where the operation occurred |
| `userIdentity` | Identity that initiated the request |
| `sourceIPAddress` | Source address associated with the request |
| `userAgent` | Client or SDK information |
| `requestParameters` | Parameters supplied to the API |
| `responseElements` | Response details when available |
| `errorCode` | Error code when the request failed |
| `errorMessage` | Error details when available |
| `requestID` | AWS request identifier |
| `eventID` | Unique CloudTrail event identifier |
| `readOnly` | Whether the operation is classified as read-only |
| `managementEvent` | Whether the event is a management event |

CloudTrail event records can contain sensitive operational information. Restrict access to audit logs and avoid exposing them through public application endpoints.

## Inspect CloudTrail Events with Python and Boto3

Boto3 provides the `lookup_events` operation for programmatic Event History queries.

### Retrieve Kinesis events

```python
import json
from datetime import datetime, timedelta, timezone

import boto3

cloudtrail = boto3.client(
    "cloudtrail",
    region_name="ap-south-1",
)


def get_kinesis_events(
    start_time: datetime,
    end_time: datetime,
) -> list[dict]:
    events = []
    paginator = cloudtrail.get_paginator("lookup_events")

    for page in paginator.paginate(
        LookupAttributes=[
            {
                "AttributeKey": "EventSource",
                "AttributeValue": "kinesis.amazonaws.com",
            }
        ],
        StartTime=start_time,
        EndTime=end_time,
    ):
        for record in page.get("Events", []):
            event = json.loads(record["CloudTrailEvent"])
            events.append(event)

    return events


end_time = datetime.now(timezone.utc)
start_time = end_time - timedelta(hours=24)

for event in get_kinesis_events(start_time, end_time):
    print(
        event.get("eventTime"),
        event.get("eventName"),
        event.get("userIdentity", {}).get("arn"),
    )
```

This example retrieves Kinesis management activity available through Event History for the specified time window.

### Detect failed Kinesis API requests

```python
def find_failed_kinesis_events(
    events: list[dict],
) -> list[dict]:
    return [
        event
        for event in events
        if event.get("errorCode")
    ]


failed_events = find_failed_kinesis_events(
    get_kinesis_events(start_time, end_time)
)

for event in failed_events:
    print(
        {
            "event_name": event.get("eventName"),
            "event_time": event.get("eventTime"),
            "identity": event.get("userIdentity", {}).get("arn"),
            "error_code": event.get("errorCode"),
            "error_message": event.get("errorMessage"),
        }
    )
```

Failed API calls are useful for investigating:
- Permission failures.
- Invalid stream configuration.
- Missing resources.
- Resource state conflicts.
- API throttling.

Not every failure represents a security incident. Correlate the event with deployment activity and application logs.

### Detect stream deletion events

```python
def find_stream_deletions(
    events: list[dict],
) -> list[dict]:
    return [
        event
        for event in events
        if event.get("eventName") == "DeleteStream"
    ]


deletions = find_stream_deletions(
    get_kinesis_events(start_time, end_time)
)

for event in deletions:
    print(
        {
            "time": event.get("eventTime"),
            "identity": event.get("userIdentity", {}).get("arn"),
            "source_ip": event.get("sourceIPAddress"),
            "request": event.get("requestParameters"),
        }
    )
```

For production audit automation, persist investigation results in a controlled audit store rather than relying on transient console output.

## Configure a CloudTrail Trail for Durable Audit Storage

Event History provides a limited searchable history. For long-term retention, centralized auditing, and advanced queries, configure a CloudTrail trail that delivers logs to Amazon S3.

A trail can capture management events and selected data events and deliver log files to a configured S3 bucket.

### Create an audit bucket

Choose a dedicated bucket for CloudTrail logs.

```bash
aws s3api create-bucket \
    --bucket my-company-cloudtrail-audit \
    --region ap-south-1 \
    --create-bucket-configuration LocationConstraint=ap-south-1
```

The `LocationConstraint` parameter is required for this bucket creation pattern outside `us-east-1`.

Enable bucket versioning:

```bash
aws s3api put-bucket-versioning \
    --bucket my-company-cloudtrail-audit \
    --versioning-configuration Status=Enabled \
    --region ap-south-1
```

Enable default encryption:

```bash
aws s3api put-bucket-encryption \
    --bucket my-company-cloudtrail-audit \
    --server-side-encryption-configuration '{
      "Rules": [
        {
          "ApplyServerSideEncryptionByDefault": {
            "SSEAlgorithm": "AES256"
          }
        }
      ]
    }' \
    --region ap-south-1
```

For environments requiring customer-managed encryption keys, configure SSE-KMS and ensure that CloudTrail has the required permissions to use the key.

### Configure the bucket policy

CloudTrail needs permission to verify the bucket and write log files.

A simplified bucket policy is shown below. Replace the account ID, bucket name, and trail ARN with the actual values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::my-company-cloudtrail-audit",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:ap-south-1:123456789012:trail/kinesis-audit-trail"
        }
      }
    },
    {
      "Sid": "AWSCloudTrailWrite",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-company-cloudtrail-audit/AWSLogs/123456789012/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "arn:aws:cloudtrail:ap-south-1:123456789012:trail/kinesis-audit-trail"
        }
      }
    }
  ]
}
```

Save the policy as `cloudtrail-bucket-policy.json`.

Apply it:

```bash
aws s3api put-bucket-policy \
    --bucket my-company-cloudtrail-audit \
    --policy file://cloudtrail-bucket-policy.json \
    --region ap-south-1
```

The bucket policy is a complete policy document. Applying a new policy replaces the existing bucket policy, so preserve any required statements.

### Create a trail

```bash
aws cloudtrail create-trail \
    --name kinesis-audit-trail \
    --s3-bucket-name my-company-cloudtrail-audit \
    --is-multi-region-trail \
    --enable-log-file-validation \
    --region ap-south-1
```

This creates a multi-Region trail and enables log-file integrity validation.

For an organization-wide audit architecture, consider an organization trail managed through AWS Organizations.

### Start logging

```bash
aws cloudtrail start-logging \
    --name kinesis-audit-trail \
    --region ap-south-1
```

### Verify trail configuration

```bash
aws cloudtrail describe-trails \
    --trail-name-list kinesis-audit-trail \
    --include-shadow-trails \
    --region ap-south-1
```

Check logging status:

```bash
aws cloudtrail get-trail-status \
    --name kinesis-audit-trail \
    --region ap-south-1
```

Important status fields include:
- `IsLogging`
- `LatestDeliveryTime`
- `LatestDeliveryError`
- `LatestNotificationTime`
- `LatestNotificationError`
- `LatestDigestDeliveryTime`

A successful `CreateTrail` response does not prove that log delivery is working. Verify the trail status and confirm that log files arrive in S3.

## Configure Event Selectors

CloudTrail event selectors determine which events a trail records.

### Configure management events

The following example configures management-event collection for read and write operations.

```bash
aws cloudtrail put-event-selectors \
    --trail-name kinesis-audit-trail \
    --event-selectors '[
      {
        "ReadWriteType": "All",
        "IncludeManagementEvents": true
      }
    ]' \
    --region ap-south-1
```

This captures management events rather than only Kinesis operations. CloudTrail trails are service-level audit resources and can record supported management activity across AWS services.

### Configure data events

Data-event selectors must be configured for supported data-event resource types.

Do not assume that a management-event selector automatically enables data-event logging.

Before configuring data events:
- Confirm that the relevant Kinesis resource type is supported.
- Confirm which API operations are available for data-event logging.
- Estimate event volume and associated cost.
- Scope selectors to the required resources and event types.

Example selector structure for a supported resource type:

```json
{
  "EventSelectors": [
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true,
      "DataResources": [
        {
          "Type": "AWS::Kinesis::Stream",
          "Values": [
            "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream"
          ]
        }
      ]
    }
  ]
}
```

Use this as a selector-structure example only. Validate the resource type and supported data-event operations against the current CloudTrail documentation before deploying it.

Apply event selectors using the appropriate CloudTrail CLI operation and preserve all selectors required by the existing trail.

## Verify CloudTrail Log Delivery

CloudTrail logs are delivered to the configured S3 bucket.

A typical log prefix resembles:

```text
s3://my-company-cloudtrail-audit/
    AWSLogs/
        123456789012/
            CloudTrail/
                ap-south-1/
                    2026/
                        11/
                            22/
                                <log-file>.json.gz
```

The exact delivery path depends on the trail configuration and account structure.

List delivered logs:

```bash
aws s3 ls \
    s3://my-company-cloudtrail-audit/AWSLogs/123456789012/CloudTrail/ap-south-1/ \
    --recursive
```

Download a specific log file:

```bash
aws s3 cp \
    s3://my-company-cloudtrail-audit/AWSLogs/123456789012/CloudTrail/ap-south-1/2026/11/22/example.json.gz \
    ./cloudtrail-event.json.gz
```

Extract the compressed file:

```bash
gzip -d cloudtrail-event.json.gz
```

Inspect the JSON:

```bash
python -m json.tool cloudtrail-event.json
```

CloudTrail log delivery is not instantaneous. Do not treat a short delay in S3 delivery as proof that the trail is broken.

## Verify Log File Integrity

CloudTrail log-file integrity validation helps detect whether delivered log files have been modified or deleted after delivery.

When enabled, CloudTrail delivers digest files containing hashes and references to log files.

Verify a trail's integrity:

```bash
aws cloudtrail validate-logs \
    --trail-arn arn:aws:cloudtrail:ap-south-1:123456789012:trail/kinesis-audit-trail \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --region ap-south-1
```

Integrity validation helps establish whether delivered files match the digest chain.

It does not prove that:
- Every relevant API operation was configured for collection.
- The trail was continuously enabled.
- The account was never compromised.
- The event content accurately represents application-level business processing.

For stronger audit controls:
- Restrict S3 bucket write and delete permissions.
- Enable versioning.
- Consider S3 Object Lock where immutable retention is required.
- Protect KMS keys and key policies.
- Monitor trail configuration changes.
- Use a separate security or audit account for centralized log storage.

## Automate Audit Detection with EventBridge

CloudTrail events can be delivered to EventBridge for near-real-time event-driven automation.

This is useful for detecting sensitive Kinesis operations such as stream deletion, encryption changes, and consumer registration changes.

### EventBridge architecture

```mermaid
flowchart TD
    K[Kinesis API Operation] --> CT[CloudTrail]
    CT --> EB[EventBridge Event Bus]

    EB --> R[Event Rule]
    R --> SNS[Amazon SNS]
    R --> L[Lambda Security Handler]

    L --> CW[CloudWatch Logs]
    SNS --> O[Operations Team]
```

### Example event pattern

The following pattern matches Kinesis stream deletion events:

```json
{
  "source": [
    "aws.kinesis"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "kinesis.amazonaws.com"
    ],
    "eventName": [
      "DeleteStream"
    ]
  }
}
```

Save it as `kinesis-delete-event-pattern.json`.

Create an EventBridge rule:

```bash
aws events put-rule \
    --name detect-kinesis-stream-deletion \
    --event-pattern file://kinesis-delete-event-pattern.json \
    --state ENABLED \
    --description "Detect Kinesis stream deletion API calls" \
    --region ap-south-1
```

Configure a target such as an SNS topic or Lambda function:

```bash
aws events put-targets \
    --rule detect-kinesis-stream-deletion \
    --targets '[
      {
        "Id": "operations-alert",
        "Arn": "arn:aws:sns:ap-south-1:123456789012:operations-alerts"
      }
    ]' \
    --region ap-south-1
```

The target must have an appropriate resource policy allowing EventBridge to invoke or publish to it.

For an SNS target, configure a topic policy that permits the EventBridge service to publish, scoped to the relevant rule ARN where applicable.

### Other useful event patterns

Sensitive encryption changes:

```json
{
  "source": [
    "aws.kinesis"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "kinesis.amazonaws.com"
    ],
    "eventName": [
      "StartStreamEncryption",
      "StopStreamEncryption"
    ]
  }
}
```

Stream retention changes:

```json
{
  "source": [
    "aws.kinesis"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "kinesis.amazonaws.com"
    ],
    "eventName": [
      "IncreaseStreamRetentionPeriod",
      "DecreaseStreamRetentionPeriod"
    ]
  }
}
```

EventBridge rules should be tested with representative events before being used for security-critical automation.

## Resource Inventory Before Cleanup

Resource cleanup should begin with discovery rather than immediate deletion.

A Kinesis hands-on environment may contain:

| Resource | Example |
|---|---|
| Kinesis stream | `orders-stream` |
| Enhanced fan-out consumers | `order-processor`, `analytics-processor` |
| CloudWatch alarms | `orders-stream-high-iterator-age` |
| CloudWatch dashboard | `orders-kinesis-monitoring` |
| EventBridge rules | `detect-kinesis-stream-deletion` |
| SNS topics | `operations-alerts` |
| IAM roles and policies | `KinesisConsumerRole` |
| CloudTrail trail | `kinesis-audit-trail` |
| S3 audit bucket | `my-company-cloudtrail-audit` |
| KMS key | Customer-managed encryption key |

Not every resource should be deleted as part of a Kinesis lab cleanup.

For example, a CloudTrail trail or audit bucket may be shared by several projects. Deleting it simply because a test stream is no longer required can remove audit coverage for unrelated workloads.

### List Kinesis streams

```bash
aws kinesis list-streams \
    --region ap-south-1
```

Inspect a stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

### List enhanced fan-out consumers

```bash
aws kinesis list-stream-consumers \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

### List CloudWatch alarms

```bash
aws cloudwatch describe-alarms \
    --region ap-south-1
```

### List CloudWatch dashboards

```bash
aws cloudwatch list-dashboards \
    --region ap-south-1
```

### List EventBridge rules

```bash
aws events list-rules \
    --region ap-south-1
```

### List SNS topics

```bash
aws sns list-topics \
    --region ap-south-1
```

### List CloudTrail trails

```bash
aws cloudtrail describe-trails \
    --include-shadow-trails \
    --region ap-south-1
```

### Inspect S3 bucket contents

```bash
aws s3 ls \
    s3://my-company-cloudtrail-audit/ \
    --recursive
```

Inventory results should be reviewed against deployment configuration, Terraform state, and ownership metadata before deleting resources.

## Dependency-Aware Cleanup Strategy

Delete resources in dependency-aware order.

A typical cleanup sequence for a dedicated Kinesis lab is:

```mermaid
flowchart TD
    A[Confirm Environment and Ownership] --> B[Stop Producers and Consumers]
    B --> C[Remove EventBridge Rules and Targets]
    C --> D[Delete Consumer Registrations]
    D --> E[Delete CloudWatch Alarms and Dashboards]
    E --> F[Delete Kinesis Stream]
    F --> G[Remove Lab-Specific IAM Resources]
    G --> H[Review CloudTrail and Audit Storage]
    H --> I[Delete Dedicated Audit Resources if Approved]
```

The exact order depends on the resources and dependencies in the environment.

Important considerations:

- Stop producers before deleting the stream.
- Stop consumer workers before deregistering enhanced fan-out consumers.
- Remove EventBridge targets and rules only when they belong exclusively to the lab.
- Delete CloudWatch alarms and dashboards after confirming they are not shared.
- Preserve CloudTrail audit logs according to retention requirements.
- Delete KMS keys only after confirming that no retained data or service depends on them.

## Stop Producers and Consumers

Before deleting a stream, stop applications that depend on it.

For example, stop local Python workers or container deployments.

For Docker Compose:

```bash
docker compose down
```

For Kubernetes:

```bash
kubectl scale deployment order-processor \
    --replicas=0 \
    --namespace messaging
```

For ECS, update the service desired count to zero or use the deployment system responsible for the service.

Do not delete the stream while production workers are still attempting to publish or consume records.

Verify that no application deployment still references the stream ARN.

## Deregister Enhanced Fan-Out Consumers

List consumers:

```bash
aws kinesis list-stream-consumers \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

Deregister a consumer:

```bash
aws kinesis deregister-stream-consumer \
    --consumer-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream/consumer/order-processor:1234567890 \
    --region ap-south-1
```

Repeat for other lab-specific consumers.

Deregistration is not equivalent to deleting the stream. It removes the enhanced fan-out consumer registration.

Confirm that the consumer is no longer required by any active application before deregistering it.

## Delete the Kinesis Stream

Deleting a stream permanently removes the stream resource and makes its retained records unavailable through that stream.

Before deletion:
- Confirm the AWS account and Region.
- Confirm the stream name and ARN.
- Stop producers and consumers.
- Confirm that required records have been archived.
- Confirm that no other application depends on the stream.
- Confirm that the deletion is approved.

Delete the stream:

```bash
aws kinesis delete-stream \
    --stream-name orders-stream \
    --region ap-south-1
```

For streams with registered consumers, the service may require those consumers to be deregistered before deletion. The `--enforce-consumer-deletion` option can be used when intentional removal of registered consumers is approved and supported for the operation.

Example:

```bash
aws kinesis delete-stream \
    --stream-name orders-stream \
    --enforce-consumer-deletion \
    --region ap-south-1
```

This option should not be used as a shortcut for production cleanup. Confirm consumer ownership and dependencies first.

### Wait for deletion

Inspect the stream:

```bash
aws kinesis describe-stream-summary \
    --stream-name orders-stream \
    --region ap-south-1
```

A deleted stream may remain in a transitional state before it is fully removed.

Do not immediately assume that a failed describe operation or temporary resource visibility indicates that every dependent resource has also been deleted.

## Delete CloudWatch Alarms and Dashboards

Delete lab-specific alarms:

```bash
aws cloudwatch delete-alarms \
    --alarm-names \
        orders-stream-high-iterator-age \
        orders-stream-write-throttling \
        orders-stream-read-throttling \
    --region ap-south-1
```

Delete the dashboard:

```bash
aws cloudwatch delete-dashboards \
    --dashboard-names orders-kinesis-monitoring \
    --region ap-south-1
```

CloudWatch metric data may remain available for its configured retention period even after the stream is deleted.

Deleting an alarm or dashboard does not delete the underlying Kinesis stream or its historical metrics.

## Delete EventBridge Rules and Targets

Remove targets before deleting the rule.

Inspect targets:

```bash
aws events list-targets-by-rule \
    --rule detect-kinesis-stream-deletion \
    --region ap-south-1
```

Remove the target:

```bash
aws events remove-targets \
    --rule detect-kinesis-stream-deletion \
    --ids operations-alert \
    --region ap-south-1
```

Delete the rule:

```bash
aws events delete-rule \
    --name detect-kinesis-stream-deletion \
    --region ap-south-1
```

If the rule is shared or managed by infrastructure-as-code, update the owning configuration instead of manually deleting it.

## Delete Lab-Specific IAM Resources

Inspect attached policies and role relationships before deleting IAM resources.

List roles:

```bash
aws iam list-roles
```

Inspect a specific role:

```bash
aws iam get-role \
    --role-name KinesisConsumerRole
```

List attached managed policies:

```bash
aws iam list-attached-role-policies \
    --role-name KinesisConsumerRole
```

List inline policies:

```bash
aws iam list-role-policies \
    --role-name KinesisConsumerRole
```

Delete an inline policy:

```bash
aws iam delete-role-policy \
    --role-name KinesisConsumerRole \
    --policy-name KinesisConsumerInlinePolicy
```

Detach a managed policy:

```bash
aws iam detach-role-policy \
    --role-name KinesisConsumerRole \
    --policy-arn arn:aws:iam::123456789012:policy/KinesisConsumerPolicy
```

Delete a role after removing its policies and dependencies:

```bash
aws iam delete-role \
    --role-name KinesisConsumerRole
```

Do not delete shared IAM roles or policies based only on their names. Verify ownership and attachment relationships.

## CloudTrail Resource Cleanup

CloudTrail is often shared infrastructure and should not normally be removed as part of a stream-specific cleanup.

If a dedicated lab trail was created solely for testing, inspect its status:

```bash
aws cloudtrail get-trail-status \
    --name kinesis-audit-trail \
    --region ap-south-1
```

Stop logging:

```bash
aws cloudtrail stop-logging \
    --name kinesis-audit-trail \
    --region ap-south-1
```

Delete the dedicated trail:

```bash
aws cloudtrail delete-trail \
    --name kinesis-audit-trail \
    --region ap-south-1
```

Deleting a trail does not automatically delete:
- S3 audit buckets.
- Previously delivered CloudTrail log files.
- CloudWatch Logs groups.
- EventBridge rules.
- KMS keys.
- Other resources used by the trail.

Review each resource separately.

### Preserve audit history

Before deleting a dedicated audit bucket:

1. Confirm that no other trail uses it.
2. Confirm that log retention requirements have been met.
3. Confirm whether the logs must be retained for compliance.
4. Export or archive required records.
5. Confirm that no legal hold or Object Lock retention prevents deletion.

Audit data should not be removed simply because the Kinesis stream has been deleted.

## S3 Audit Bucket Cleanup

If the audit bucket was created exclusively for a temporary lab and deletion is approved, inspect its contents first.

```bash
aws s3 ls \
    s3://my-company-cloudtrail-audit/ \
    --recursive
```

For a non-versioned, dedicated lab bucket, objects can be removed with:

```bash
aws s3 rm \
    s3://my-company-cloudtrail-audit/ \
    --recursive
```

Delete the bucket:

```bash
aws s3api delete-bucket \
    --bucket my-company-cloudtrail-audit \
    --region ap-south-1
```

Versioned buckets require additional cleanup because deleting an object normally creates a delete marker rather than permanently removing all object versions.

For a versioned bucket, inspect versions and delete markers:

```bash
aws s3api list-object-versions \
    --bucket my-company-cloudtrail-audit \
    --region ap-south-1
```

Delete specific object versions using their version IDs:

```bash
aws s3api delete-object \
    --bucket my-company-cloudtrail-audit \
    --key AWSLogs/123456789012/example.json.gz \
    --version-id VERSION_ID \
    --region ap-south-1
```

Object Lock, retention policies, and legal holds can prevent permanent deletion. Do not attempt to bypass required retention controls.

## KMS Key Cleanup Considerations

If the Kinesis stream used a customer-managed KMS key, inspect the key before considering deletion.

List aliases:

```bash
aws kms list-aliases \
    --region ap-south-1
```

Describe a key:

```bash
aws kms describe-key \
    --key-id alias/orders-stream-key \
    --region ap-south-1
```

Inspect key rotation:

```bash
aws kms get-key-rotation-status \
    --key-id alias/orders-stream-key \
    --region ap-south-1
```

A KMS key may also be used by:
- Other Kinesis streams.
- S3 buckets.
- CloudTrail.
- Application services.
- Other encrypted resources.

Disabling or scheduling deletion of a key can make encrypted data inaccessible.

If deletion is approved, schedule it using the required waiting period:

```bash
aws kms schedule-key-deletion \
    --key-id alias/orders-stream-key \
    --pending-window-in-days 30 \
    --region ap-south-1
```

The minimum and maximum waiting periods are controlled by AWS KMS. A scheduled deletion can be cancelled before the key is permanently deleted.

Never delete a shared or production KMS key as part of a temporary Kinesis lab cleanup.

## Verify Resource Cleanup

After cleanup, repeat the inventory commands.

### Verify stream deletion

```bash
aws kinesis list-streams \
    --region ap-south-1
```

### Verify consumer removal

For a stream that still exists:

```bash
aws kinesis list-stream-consumers \
    --stream-arn arn:aws:kinesis:ap-south-1:123456789012:stream/orders-stream \
    --region ap-south-1
```

### Verify CloudWatch alarms

```bash
aws cloudwatch describe-alarms \
    --alarm-name-prefix orders-stream \
    --region ap-south-1
```

### Verify EventBridge rules

```bash
aws events list-rules \
    --name-prefix detect-kinesis \
    --region ap-south-1
```

### Verify CloudTrail status

```bash
aws cloudtrail describe-trails \
    --trail-name-list kinesis-audit-trail \
    --region ap-south-1
```

### Verify IAM role removal

```bash
aws iam get-role \
    --role-name KinesisConsumerRole
```

A `NoSuchEntity` response indicates that the role no longer exists.

### Verify S3 bucket removal

```bash
aws s3api head-bucket \
    --bucket my-company-cloudtrail-audit
```

A failed `head-bucket` request is not always proof that the bucket is deleted. It can also indicate insufficient permissions or other access errors. Confirm the result using the appropriate account and permissions.

## Infrastructure-as-Code Cleanup

For production and repeatable environments, manage Kinesis resources using Terraform or AWS CDK.

Infrastructure-as-code provides:
- Explicit resource ownership.
- Reproducible provisioning.
- Reviewable deletion plans.
- Dependency management.
- Drift detection.
- Consistent cleanup procedures.

### Terraform example

A Kinesis stream:

```hcl
resource "aws_kinesis_stream" "orders" {
  name             = "orders-stream"
  shard_count      = 3
  retention_period = 24

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  tags = {
    Environment = "development"
    Project     = "messaging-lab"
    ManagedBy   = "terraform"
  }
}
```

An enhanced fan-out consumer:

```hcl
resource "aws_kinesis_stream_consumer" "orders_processor" {
  name       = "order-processor"
  stream_arn = aws_kinesis_stream.orders.arn
}
```

A CloudWatch alarm:

```hcl
resource "aws_cloudwatch_metric_alarm" "iterator_age" {
  alarm_name          = "orders-stream-high-iterator-age"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 3
  datapoints_to_alarm = 2
  metric_name         = "GetRecords.IteratorAgeMilliseconds"
  namespace           = "AWS/Kinesis"
  period              = 60
  statistic           = "Maximum"
  threshold           = 30000
  treat_missing_data  = "notBreaching"

  dimensions = {
    StreamName = aws_kinesis_stream.orders.name
  }
}
```

Remove lab resources through Terraform:

```bash
terraform plan -destroy
```

Review the plan before applying:

```bash
terraform destroy
```

Do not manually delete Terraform-managed resources unless the state and configuration are reconciled afterward.

For shared audit infrastructure, use separate Terraform states or modules so that destroying a Kinesis lab cannot accidentally remove organization-wide logging resources.

## Production Audit and Cleanup Best Practices

### Audit best practices

- Enable CloudTrail across the required Regions.
- Use organization trails for centralized account governance where appropriate.
- Store audit logs in a dedicated, access-restricted S3 bucket.
- Enable log-file integrity validation.
- Use appropriate encryption and key policies.
- Configure data events only where supported and required.
- Monitor trail configuration changes.
- Use EventBridge for important security-sensitive API activity.
- Restrict access to CloudTrail logs.
- Retain audit records according to compliance and incident-response requirements.

### Cleanup best practices

- Confirm account, Region, environment, and resource ownership before deletion.
- Stop producers and consumers before removing streams.
- Review enhanced fan-out registrations.
- Remove lab-specific alarms, dashboards, and EventBridge rules.
- Preserve shared CloudTrail and security infrastructure.
- Check KMS dependencies before scheduling key deletion.
- Use infrastructure-as-code for repeatable cleanup.
- Review S3 versioning and Object Lock before deleting audit storage.
- Verify resource removal after cleanup.
- Keep an auditable record of approved destructive operations.

## Common Mistakes and Production Pitfalls

### Assuming CloudTrail Event History captures every Kinesis operation

Event History primarily provides management-event visibility. It does not automatically provide complete record-level data-event auditing.

**Better approach:** Identify the required API activity and configure supported data-event collection where necessary.

### Assuming trail creation guarantees log delivery

A trail can exist while log delivery is failing because of bucket policies, KMS permissions, or configuration errors.

**Better approach:** Check `get-trail-status` and verify actual S3 log delivery.

### Deleting the audit bucket during stream cleanup

The bucket may contain audit records required for investigations or compliance.

**Better approach:** Treat audit storage as a separate resource with independent ownership and retention requirements.

### Deleting KMS keys too early

A key may protect data in other services or retained audit logs.

**Better approach:** Inspect key usage and dependencies before disabling or scheduling deletion.

### Removing EventBridge rules without removing targets

A rule can retain target configuration and may fail to delete while targets remain attached.

**Better approach:** Remove targets before deleting the rule.

### Deleting resources by name without verifying ownership

Names such as `operations-alerts` or `audit-trail` may represent shared infrastructure.

**Better approach:** Verify account, Region, ARN, tags, Terraform state, and ownership metadata.

### Assuming a missing resource is always deleted

A failed describe operation can indicate missing permissions, an incorrect Region, or an invalid identifier.

**Better approach:** Verify using the correct account and Region and interpret AWS error codes.

### Treating CloudTrail as an application audit log

CloudTrail records AWS API activity, not every business-level action performed inside an application.

**Better approach:** Maintain application audit events for business operations such as order approval, payment authorization, and account changes.

## Final Verification Checklist

### CloudTrail verification

- [ ] AWS account and Region are confirmed.
- [ ] Kinesis management events are visible in Event History.
- [ ] Relevant API operations can be identified.
- [ ] Failed API requests can be investigated.
- [ ] Trail logging is enabled where long-term audit storage is required.
- [ ] S3 log delivery has been verified.
- [ ] Log-file integrity validation is enabled where required.
- [ ] Data-event requirements have been reviewed.
- [ ] EventBridge security rules have been tested.
- [ ] Audit log access is restricted.

### Resource cleanup

- [ ] Producers and consumers are stopped.
- [ ] Enhanced fan-out consumers are reviewed and deregistered where appropriate.
- [ ] Kinesis stream deletion is approved.
- [ ] CloudWatch alarms and dashboards are reviewed.
- [ ] EventBridge targets and rules are removed when lab-specific.
- [ ] IAM roles and policies are reviewed before deletion.
- [ ] CloudTrail resources are preserved unless explicitly dedicated to the lab.
- [ ] S3 audit records are retained or archived as required.
- [ ] KMS dependencies are reviewed.
- [ ] Terraform state is reconciled.
- [ ] Resource removal is verified.

## Key Takeaways

- CloudTrail provides an audit trail of supported Kinesis API activity, while CloudWatch focuses on service metrics and application behavior.
- CloudTrail Event History is useful for recent management-event investigations; durable audit storage requires a configured trail and verified S3 delivery.
- Data-event logging must be explicitly configured for supported operations and should be scoped carefully because of event volume and cost.
- Kinesis cleanup must account for dependent consumers, alarms, dashboards, IAM resources, encryption keys, and shared audit infrastructure.
- Preserve CloudTrail logs and shared security resources independently of temporary stream cleanup, and use infrastructure-as-code for repeatable resource lifecycle management.