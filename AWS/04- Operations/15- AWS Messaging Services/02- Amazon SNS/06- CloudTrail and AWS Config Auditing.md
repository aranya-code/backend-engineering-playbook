# 06- CloudTrail and AWS Config Auditing

## Overview

Amazon SNS is a security-sensitive messaging service because its topics, subscriptions, access policies, encryption settings, and delivery configurations determine how applications exchange events across AWS accounts and services.

Two AWS services provide complementary auditing capabilities:

- **AWS CloudTrail** records API activity, helping identify who performed an action, what operation was performed, when it occurred, and which resources were affected.
- **AWS Config** records resource configuration changes and evaluates resources against configuration rules, helping identify configuration drift and policy violations.

Together, they provide visibility into both operational activity and the resulting resource configuration.

For production SNS environments, auditing is important for:

- Detecting unauthorized topic or subscription changes.
- Investigating accidental deletion or modification.
- Tracking changes to topic access policies.
- Verifying encryption and delivery configuration.
- Identifying configuration drift.
- Supporting compliance and security investigations.
- Establishing an auditable history of infrastructure changes.

CloudTrail and AWS Config solve different problems. CloudTrail answers who performed an API operation, while AWS Config helps establish what a resource's configuration looked like and how it changed over time.

## CloudTrail Auditing for Amazon SNS

AWS CloudTrail records supported AWS API activity associated with an account.

For SNS, CloudTrail is useful for tracking management operations such as:

- Creating and deleting topics.
- Updating topic attributes.
- Creating and deleting subscriptions.
- Updating subscription attributes.
- Adding or removing topic permissions.
- Confirming subscriptions.
- Modifying encryption configuration through supported SNS API operations.

CloudTrail records provide an audit trail that can be used for security investigations, change tracking, and operational troubleshooting.

### How CloudTrail Works

When an authorized principal performs a supported SNS API operation, CloudTrail records the event.

```mermaid
sequenceDiagram
    participant U as IAM Principal
    participant SNS as Amazon SNS
    participant CT as CloudTrail
    participant S3 as S3 Audit Bucket
    participant CW as CloudWatch Logs

    U->>SNS: CreateTopic / SetTopicAttributes
    SNS-->>U: API response
    SNS-->>CT: Management event
    CT->>S3: Deliver audit event
    CT->>CW: Deliver event if configured
    Note over S3,CW: Retained for investigation and monitoring
```

CloudTrail captures information such as:

- AWS account ID.
- Event timestamp.
- Event source.
- API operation name.
- Identity that initiated the operation.
- Source IP address where available.
- Request parameters.
- Response elements where recorded.
- AWS Region.
- Affected resource information where available.

CloudTrail event records should be interpreted carefully. Not every API response field or resource attribute is necessarily included in every event.

### CloudTrail Management Events

SNS configuration operations are generally represented as CloudTrail management events.

Examples include:

| API operation | Purpose | Audit relevance |
|---|---|---|
| `CreateTopic` | Creates an SNS topic | Detect unexpected topic creation |
| `DeleteTopic` | Deletes a topic | Investigate accidental or unauthorized deletion |
| `SetTopicAttributes` | Changes topic configuration | Track policy, encryption, and delivery configuration changes |
| `Subscribe` | Creates a subscription | Detect unexpected notification endpoints |
| `Unsubscribe` | Removes a subscription | Investigate missing notification consumers |
| `SetSubscriptionAttributes` | Changes subscription configuration | Track filtering, endpoint, and delivery settings |
| `AddPermission` | Adds topic permissions | Detect access expansion |
| `RemovePermission` | Removes topic permissions | Track permission changes |
| `ConfirmSubscription` | Confirms a subscription | Investigate subscription lifecycle changes |

The exact event details depend on the API operation and CloudTrail event record.

### Management Events vs Data Events

CloudTrail distinguishes management events from data events.

| Event category | Purpose | SNS auditing consideration |
|---|---|---|
| Management events | Record control-plane operations | Useful for auditing SNS resource configuration and administration |
| Data events | Record supported data-plane resource operations | Must be checked against the service's supported event types and selector capabilities |

Do not assume that every SNS message publication or notification delivery is automatically recorded as a CloudTrail management event.

For message-level observability, use SNS CloudWatch metrics, application logs, distributed tracing, and endpoint telemetry.

CloudTrail event history is also not a substitute for a complete message audit log.

## Viewing SNS Events in CloudTrail

CloudTrail Event history provides a searchable record of recent management events in a Region.

### Using the AWS Console

1. Open the AWS CloudTrail console.
2. Select **Event history**.
3. Select the required AWS Region.
4. Filter by event source.
5. Enter `sns.amazonaws.com`.
6. Review relevant event names and event details.

Useful event names include:

- `CreateTopic`
- `DeleteTopic`
- `SetTopicAttributes`
- `Subscribe`
- `Unsubscribe`
- `SetSubscriptionAttributes`
- `AddPermission`
- `RemovePermission`

Event history is useful for immediate investigation, but it has retention and query limitations. For centralized, long-term auditing, configure a CloudTrail trail with an S3 destination.

### Using AWS CLI

Retrieve recent SNS management events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sns.amazonaws.com \
  --region ap-south-1
```

Filter for topic configuration changes:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=SetTopicAttributes \
  --region ap-south-1
```

Retrieve topic creation events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateTopic \
  --region ap-south-1
```

Retrieve subscription changes:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=SetSubscriptionAttributes \
  --region ap-south-1
```

The `lookup-events` operation supports one lookup attribute per request. For more complex filtering and historical analysis, use CloudTrail Lake or query exported CloudTrail logs.

## Inspecting CloudTrail Event Details

CloudTrail events contain structured JSON data.

A simplified example of an SNS topic configuration event:

```json
{
  "eventVersion": "1.09",
  "eventTime": "2026-11-26T10:15:30Z",
  "eventSource": "sns.amazonaws.com",
  "eventName": "SetTopicAttributes",
  "awsRegion": "ap-south-1",
  "sourceIPAddress": "203.0.113.10",
  "userAgent": "console.amazonaws.com",
  "requestParameters": {
    "topicArn": "arn:aws:sns:ap-south-1:123456789012:order-events",
    "attributeName": "DisplayName",
    "attributeValue": "Order Events"
  },
  "responseElements": null,
  "requestID": "example-request-id",
  "eventID": "example-event-id",
  "readOnly": false,
  "eventType": "AwsApiCall",
  "managementEvent": true
}
```

This is an illustrative event structure. Actual CloudTrail records vary by operation and event version.

### Important fields

| Field | Description |
|---|---|
| `eventTime` | Time at which the API operation occurred |
| `eventSource` | AWS service that received the API request |
| `eventName` | API operation name |
| `awsRegion` | Region in which the operation occurred |
| `userIdentity` | Identity associated with the API request |
| `sourceIPAddress` | Source address of the request, where available |
| `userAgent` | Client or tool that initiated the request |
| `requestParameters` | Request parameters recorded by CloudTrail |
| `responseElements` | Recorded response information, if available |
| `eventID` | Unique identifier for the event |
| `requestID` | Request identifier associated with the API call |

### Identifying the principal

The `userIdentity` field helps determine which principal initiated an operation.

Common identity types include:

- `IAMUser`
- `AssumedRole`
- `Root`
- `AWSService`

For assumed roles, inspect fields such as:

- `sessionContext`
- `sessionIssuer`
- `principalId`
- `arn`

This is particularly important when infrastructure changes are performed through CI/CD pipelines, deployment roles, or automation services.

For example, if a production topic policy changes unexpectedly, the investigation should identify whether the operation originated from:

- An authorized infrastructure deployment.
- A developer's administrative session.
- A third-party integration.
- An unexpected assumed role.
- An unauthorized principal.

## Configuring a CloudTrail Trail

A CloudTrail trail provides ongoing event collection and delivery to configured destinations.

For production environments, a common design is:

- Capture relevant management events.
- Deliver audit records to a dedicated S3 bucket.
- Enable log file integrity validation.
- Use encryption for stored audit data.
- Restrict access to audit records.
- Optionally deliver events to CloudWatch Logs for near-real-time monitoring.
- Use centralized logging for multi-account environments.

### Trail architecture

```mermaid
flowchart TD
    A[IAM Users and Roles] --> B[Amazon SNS API]
    B --> C[CloudTrail]

    C --> D[S3 Audit Bucket]
    C --> E[CloudWatch Logs]

    E --> F[Metric Filters]
    F --> G[CloudWatch Alarms]
    G --> H[Operations Alert Topic]

    D --> I[CloudTrail Lake or Athena]
    I --> J[Security Investigation]
```

### Create a trail using AWS CLI

Create an S3 bucket for audit logs:

```bash
aws s3api create-bucket \
  --bucket company-cloudtrail-audit-logs \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

For `us-east-1`, omit `--create-bucket-configuration`.

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket company-cloudtrail-audit-logs \
  --versioning-configuration Status=Enabled
```

Create a CloudTrail trail:

```bash
aws cloudtrail create-trail \
  --name sns-audit-trail \
  --s3-bucket-name company-cloudtrail-audit-logs \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1
```

Start logging:

```bash
aws cloudtrail start-logging \
  --name sns-audit-trail \
  --region ap-south-1
```

Inspect trail status:

```bash
aws cloudtrail get-trail-status \
  --name sns-audit-trail \
  --region ap-south-1
```

A production trail should be configured with the required event selectors and destinations before being considered operational.

### Multi-Region auditing

A multi-Region trail captures supported management events across AWS Regions.

This is useful when:

- Applications deploy SNS topics in multiple Regions.
- Administrators can modify resources from multiple Regions.
- Security teams require centralized auditing.
- Regional infrastructure changes must be investigated consistently.

A multi-Region trail does not mean that every AWS service event is automatically available in every Region. Verify the service's regional behavior and event coverage.

## CloudWatch Logs Integration

CloudTrail can deliver events to CloudWatch Logs, enabling metric filters and alarms.

This allows security teams to detect potentially dangerous SNS operations.

Examples include:

- Topic deletion.
- Topic policy modification.
- Subscription removal.
- Unexpected subscription creation.
- Encryption configuration changes.

### Example log event pattern

A CloudWatch Logs metric filter can match SNS topic deletion events.

```json
{
  "eventSource": [
    "sns.amazonaws.com"
  ],
  "eventName": [
    "DeleteTopic"
  ]
}
```

This is a CloudWatch Logs filter pattern using JSON matching syntax.

### Creating a metric filter

Assume CloudTrail events are delivered to a log group named:

```text
/aws/cloudtrail/sns-audit
```

Create a metric filter:

```bash
aws logs put-metric-filter \
  --log-group-name /aws/cloudtrail/sns-audit \
  --filter-name SNS-Topic-Deletion \
  --filter-pattern '{ $.eventSource = "sns.amazonaws.com" && $.eventName = "DeleteTopic" }' \
  --metric-transformations \
    metricName=SNSDeleteTopicEvents,metricNamespace=Security/SNS,metricValue=1 \
  --region ap-south-1
```

Create an alarm:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sns-topic-deletion-detected \
  --alarm-description "An SNS topic deletion API event was recorded" \
  --namespace Security/SNS \
  --metric-name SNSDeleteTopicEvents \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:security-alerts \
  --region ap-south-1
```

The metric filter detects matching events, not whether the operation was malicious or unauthorized. Security workflows should correlate the event with identity, source, change approvals, and deployment activity.

## AWS Config for SNS Auditing

AWS Config continuously records supported resource configuration changes and evaluates resources against configuration rules.

For SNS, AWS Config can help monitor configuration properties such as:

- Topic access policies.
- Encryption configuration.
- Topic settings.
- Subscription configuration where the resource type is supported.
- Resource relationships and configuration changes where available.

AWS Config answers questions such as:

- What was the topic configuration before a change?
- When did the configuration change?
- Which resources are currently noncompliant?
- Does the current configuration satisfy security requirements?

CloudTrail and AWS Config complement each other:

| Capability | CloudTrail | AWS Config |
|---|---|---|
| Identify API caller | Yes, through event identity | Not its primary purpose |
| Record API operations | Yes | No |
| Record resource configuration history | Not as a complete configuration-history service | Yes, for supported resource types |
| Evaluate compliance rules | No | Yes |
| Detect configuration drift | Indirectly through API events | Yes, through configuration history and rules |
| Investigate administrative changes | Yes | Provides configuration context |
| Identify current noncompliant resources | No | Yes |

## How AWS Config Works

AWS Config discovers supported resources, records configuration snapshots and changes, and evaluates resources against configured rules.

```mermaid
flowchart TD
    A[AWS Account Resources] --> B[AWS Config Recorder]
    B --> C[Configuration Items]
    C --> D[Configuration History]
    C --> E[Configuration Snapshots]
    C --> F[Config Rules]

    F --> G[Compliance Evaluation]
    G --> H[Compliant]
    G --> I[Noncompliant]

    I --> J[Security Notification]
    D --> K[Configuration Investigation]
```

A configuration item can contain information such as:

- Resource identifier.
- Resource type.
- Configuration details.
- Capture time.
- Resource relationships.
- Configuration status.

AWS Config records only resource types supported by the recorder and service integration. Verify that the required SNS resource types are supported in the target Region.

### SNS resource types

SNS topic and subscription resource types have AWS Config support considerations that should be checked before designing compliance rules.

Relevant resource types include:

| Resource type | Purpose |
|---|---|
| `AWS::SNS::Topic` | Represents an SNS topic |
| `AWS::SNS::Subscription` | Represents an SNS subscription, where supported |

Do not assume that every SNS property or subscription attribute is available in AWS Config configuration items. Validate the recorded configuration schema and resource coverage in the target account.

## Enabling AWS Config

AWS Config requires a configuration recorder and a delivery channel.

The recorder identifies which resources should be recorded. The delivery channel specifies where configuration snapshots and history files are delivered.

### Create an S3 bucket

```bash
aws s3api create-bucket \
  --bucket company-aws-config-history \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket company-aws-config-history \
  --versioning-configuration Status=Enabled
```

In production, configure the bucket policy, encryption, lifecycle rules, and access controls required by AWS Config.

### Create a configuration recorder

The following example records all supported resource types in the account.

```json
{
  "name": "default",
  "roleARN": "arn:aws:iam::123456789012:role/aws-config-role",
  "recordingGroup": {
    "allSupported": true,
    "includeGlobalResourceTypes": false
  }
}
```

Save this as `config-recorder.json`.

Create the recorder:

```bash
aws configservice put-configuration-recorder \
  --configuration-recorder file://config-recorder.json \
  --region ap-south-1
```

Recording all supported resource types can increase configuration recording volume and cost. For large environments, evaluate whether a narrower recording strategy is appropriate.

### Create a delivery channel

```json
{
  "name": "default",
  "s3BucketName": "company-aws-config-history"
}
```

Save this as `config-delivery-channel.json`.

Create the delivery channel:

```bash
aws configservice put-delivery-channel \
  --delivery-channel file://config-delivery-channel.json \
  --region ap-south-1
```

### Start the configuration recorder

```bash
aws configservice start-configuration-recorder \
  --configuration-recorder-name default \
  --region ap-south-1
```

Verify recorder status:

```bash
aws configservice describe-configuration-recorder-status \
  --region ap-south-1
```

The recorder requires an appropriate IAM role and permissions to discover supported resource configurations and deliver records.

## Auditing SNS Configuration with AWS Config

Once recording is enabled, inspect supported SNS resource configuration.

List discovered SNS topics:

```bash
aws configservice list-discovered-resources \
  --resource-type AWS::SNS::Topic \
  --region ap-south-1
```

Retrieve configuration history for a topic:

```bash
aws configservice get-resource-config-history \
  --resource-type AWS::SNS::Topic \
  --resource-id arn:aws:sns:ap-south-1:123456789012:order-events \
  --region ap-south-1
```

The resource identifier format must match the identifier expected by the relevant AWS Config resource type.

Configuration history is useful for comparing successive configurations and determining when a resource changed.

### Configuration drift investigation

Consider a production topic that requires server-side encryption.

A developer accidentally modifies the topic configuration and removes the expected encryption setting.

AWS Config can help identify the resulting configuration change and evaluate the topic against an encryption compliance rule.

CloudTrail can then identify the API operation and principal associated with the change.

This provides two complementary investigation paths:

1. AWS Config establishes the configuration state and its history.
2. CloudTrail identifies the API activity associated with the change.

## AWS Config Rules for SNS

AWS Config rules evaluate resource configurations against compliance requirements.

Rules can be:

- AWS managed rules.
- Custom rules implemented using AWS Lambda or Guard.
- Organization-level rules deployed through AWS Config conformance packs.

Before selecting a rule, verify that its resource types and configuration properties cover the SNS controls being enforced.

### Managed rules

AWS Config provides managed rules for supported AWS resource types and configuration controls.

Do not assume that a managed rule exists for every SNS requirement. Check the current AWS Config managed-rule catalog and its supported resource types before deployment.

### Custom rules

Custom rules are useful when requirements are specific to an organization's SNS architecture.

Examples:

- Production topics must use an approved encryption configuration.
- Public or overly permissive topic policies are prohibited.
- Topics must use approved naming conventions.
- Critical topics must have required delivery or recovery configuration.
- Sensitive topics must follow approved access-control policies.

A custom rule should evaluate only configuration properties that AWS Config actually records for the resource type.

### Example compliance requirements

| Requirement | Configuration to evaluate | Possible enforcement |
|---|---|---|
| Encryption required | Topic encryption configuration | Custom Config rule |
| Restrict public access | Topic access policy | Custom Config rule or policy validation |
| Approved topic naming | Topic name | Custom Config rule |
| Required subscription configuration | Supported subscription attributes | Custom Config rule |
| Approved delivery configuration | Supported topic or subscription settings | Custom Config rule |

## Example Custom AWS Config Rule

The following example illustrates a Lambda-backed Config rule that checks whether an SNS topic has an approved name prefix.

It demonstrates the evaluation structure. It does not validate encryption or topic policy security.

```python
import json
import os

import boto3

config = boto3.client("config")

APPROVED_PREFIX = os.environ["APPROVED_TOPIC_PREFIX"]


def evaluate_compliance(configuration: dict) -> str:
    topic_name = configuration.get("TopicName", "")

    if topic_name.startswith(APPROVED_PREFIX):
        return "COMPLIANT"

    return "NON_COMPLIANT"


def lambda_handler(event, context):
    invoking_event = json.loads(event["invokingEvent"])
    configuration_item = invoking_event.get("configurationItem")

    if not configuration_item:
        return {
            "statusCode": 200,
            "body": "No configuration item available"
        }

    resource_type = configuration_item.get("resourceType")
    resource_id = configuration_item.get("resourceId")

    if resource_type != "AWS::SNS::Topic":
        return {
            "statusCode": 200,
            "body": "Unsupported resource type"
        }

    configuration = configuration_item.get("configuration") or {}

    compliance_type = evaluate_compliance(configuration)

    config.put_evaluations(
        Evaluations=[
            {
                "ComplianceResourceType": resource_type,
                "ComplianceResourceId": resource_id,
                "ComplianceType": compliance_type,
                "OrderingTimestamp": configuration_item["configurationItemCaptureTime"],
                "Annotation": "SNS topic naming convention validation"
            }
        ],
        ResultToken=event["resultToken"],
    )

    return {
        "statusCode": 200,
        "body": f"Evaluation completed: {compliance_type}"
    }
```

Production considerations:

- Verify the exact configuration schema for the SNS resource type.
- Handle deleted and unsupported resource states appropriately.
- Implement periodic evaluations where required.
- Restrict the Lambda execution role to the required AWS Config operations.
- Keep evaluation logic deterministic.
- Test compliance and noncompliance cases.
- Ensure the rule handles oversized or malformed invocation events.
- Avoid assuming that every invocation contains a populated configuration item.

For complex security requirements, validate the topic policy and encryption configuration using the actual recorded configuration schema or a controlled AWS API inspection workflow.

## Detecting Configuration Drift

Configuration drift occurs when the deployed infrastructure differs from the approved configuration.

For SNS, drift can involve:

- Topic access policies.
- Encryption settings.
- Subscription filter policies.
- Delivery retry configuration.
- Dead-letter queue configuration.
- Subscription endpoint changes.
- Topic attributes.

A typical drift detection workflow combines infrastructure as code, CloudTrail, AWS Config, and CI/CD.

```mermaid
flowchart TD
    A[Terraform or CloudFormation] --> B[Approved SNS Configuration]
    B --> C[AWS SNS Resources]

    D[Manual or Automated Change] --> C

    C --> E[AWS Config Recorder]
    C --> F[CloudTrail]

    E --> G[Configuration History]
    F --> H[API Activity History]

    G --> I[Compliance Evaluation]
    H --> J[Change Attribution]

    I --> K[Drift Investigation]
    J --> K

    K --> L[Approved Infrastructure Correction]
```

### Recommended drift management process

1. Define the expected SNS configuration in infrastructure as code.
2. Deploy the approved configuration through CI/CD.
3. Enable CloudTrail and AWS Config.
4. Evaluate resources against security and configuration requirements.
5. Investigate unexpected changes.
6. Identify the responsible principal using CloudTrail.
7. Compare actual configuration with the version-controlled definition.
8. Restore the approved configuration through the deployment workflow.

Avoid automatically reverting every configuration change without investigation. Some changes may be authorized emergency operations or temporary incident mitigations.

## Security Auditing of SNS Topic Policies

SNS topic policies control which principals can perform operations on a topic.

A weak policy can expose sensitive event streams or allow unauthorized publishing and subscription management.

CloudTrail and AWS Config provide complementary visibility into policy changes.

### Important operations

| Operation | Security relevance |
|---|---|
| `SetTopicAttributes` | Can modify the topic access policy |
| `AddPermission` | Can grant additional permissions |
| `RemovePermission` | Can remove permissions |
| `Subscribe` | Can introduce a new notification endpoint |
| `Unsubscribe` | Can remove a legitimate consumer |

### Policy review considerations

Inspect topic policies for:

- Wildcard principals.
- Unnecessary cross-account access.
- Broad publishing permissions.
- Unauthorized subscription permissions.
- Missing conditions.
- Unexpected service principals.
- Inappropriate administrative permissions.

Example of a restrictive topic policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrderServicePublish",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/order-service-role"
      },
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:order-events"
    }
  ]
}
```

The policy allows a specific IAM role to publish to the topic.

Use IAM identity policies and SNS resource policies together. A resource policy should not be treated as a replacement for least-privilege identity permissions.

## Centralized Auditing Across AWS Accounts

Large organizations commonly operate SNS resources across multiple AWS accounts.

Centralized auditing provides consistent visibility without requiring security teams to inspect each account independently.

A common architecture uses:

- AWS Organizations.
- Organization-level CloudTrail trails.
- Centralized S3 audit storage.
- AWS Config aggregators.
- Security monitoring accounts.
- Cross-account read-only investigation roles.

```mermaid
flowchart TD
    subgraph A[Production Account]
        A1[SNS Topics]
        A2[CloudTrail]
        A3[AWS Config]
    end

    subgraph B[Staging Account]
        B1[SNS Topics]
        B2[CloudTrail]
        B3[AWS Config]
    end

    subgraph C[Development Account]
        C1[SNS Topics]
        C2[CloudTrail]
        C3[AWS Config]
    end

    A2 --> D[Central Audit Account]
    B2 --> D
    C2 --> D

    A3 --> E[AWS Config Aggregator]
    B3 --> E
    C3 --> E

    D --> F[S3 Audit Storage]
    E --> G[Central Compliance View]

    F --> H[Security Investigation]
    G --> H
```

### CloudTrail organization trail

An organization trail can collect supported management events across member accounts.

Recommended controls:

- Restrict trail modification permissions.
- Use a dedicated audit account for log storage.
- Enable log file integrity validation.
- Protect the destination bucket from unauthorized deletion.
- Use appropriate encryption and retention policies.
- Monitor changes to the trail itself.
- Validate that all required accounts and Regions are covered.

### AWS Config aggregator

An AWS Config aggregator provides a centralized view of configuration and compliance data from multiple accounts and Regions.

It is useful for:

- Organization-wide SNS configuration reviews.
- Compliance reporting.
- Detecting inconsistent encryption settings.
- Identifying resources that violate naming or access policies.
- Centralizing configuration investigations.

An aggregator provides visibility into collected configuration data. It does not replace configuration recording in the source accounts.

## Querying CloudTrail Data with Athena

For large audit environments, CloudTrail logs stored in S3 can be queried using Amazon Athena.

This is useful for investigating historical SNS API activity across accounts and Regions.

Typical use cases include:

- Identifying all topic deletion operations.
- Reviewing topic policy modifications.
- Finding subscription changes.
- Investigating administrative activity.
- Auditing changes made by a particular assumed role.

### Example Athena query

Assume CloudTrail logs are stored in a table named `cloudtrail_logs`.

Find SNS topic deletion events:

```sql
SELECT
    eventtime,
    awsregion,
    useridentity.arn AS principal_arn,
    sourceipaddress,
    eventname,
    requestparameters
FROM cloudtrail_logs
WHERE eventsource = 'sns.amazonaws.com'
  AND eventname = 'DeleteTopic'
ORDER BY eventtime DESC
LIMIT 100;
```

Find SNS configuration changes:

```sql
SELECT
    eventtime,
    awsregion,
    useridentity.arn AS principal_arn,
    eventname,
    requestparameters
FROM cloudtrail_logs
WHERE eventsource = 'sns.amazonaws.com'
  AND eventname IN (
      'SetTopicAttributes',
      'SetSubscriptionAttributes',
      'AddPermission',
      'RemovePermission'
  )
ORDER BY eventtime DESC;
```

The SQL assumes a table schema in which the relevant CloudTrail fields are available with the shown names. Adapt the query to the actual Glue or Athena table definition.

For large datasets:

- Partition data by date, account, and Region where appropriate.
- Use columnar formats such as Parquet for transformed datasets.
- Restrict queries to relevant partitions.
- Avoid scanning the entire audit history unnecessarily.
- Apply appropriate access controls to audit tables.

## Security and Retention Best Practices

Audit records are sensitive security assets. Protect them against unauthorized access, modification, and deletion.

### S3 audit storage

Recommended controls:

- Enable versioning.
- Use server-side encryption.
- Apply restrictive bucket policies.
- Enable S3 Block Public Access.
- Use lifecycle policies aligned with retention requirements.
- Consider S3 Object Lock when immutable retention is required.
- Separate audit administrators from application administrators.
- Monitor access to audit records.

CloudTrail log file integrity validation helps detect modification or deletion of delivered log files. It does not prevent an administrator from deleting the underlying objects. Use S3 access controls and retention protections to reduce that risk.

### CloudTrail security

- Enable multi-Region trails where required.
- Enable log file integrity validation.
- Capture relevant management events.
- Protect trail configuration.
- Monitor attempts to stop logging or delete trails.
- Use centralized organization-level auditing where appropriate.
- Review account and Region coverage regularly.

### AWS Config security

- Record the resource types required by the security program.
- Protect the configuration recorder and delivery channel.
- Monitor recorder status.
- Protect the delivery bucket.
- Use aggregators for centralized compliance visibility.
- Review rule scope and evaluation frequency.
- Investigate noncompliant resources instead of assuming every finding is malicious.

## Operational Monitoring for Audit Infrastructure

Auditing infrastructure itself must be monitored.

A CloudTrail trail that stops logging or an AWS Config recorder that becomes inactive creates an observability gap.

Monitor:

| Component | Operational check |
|---|---|
| CloudTrail | Trail logging status |
| CloudTrail | Delivery errors and failed log delivery |
| CloudTrail | Trail configuration changes |
| S3 audit bucket | Unauthorized access and deletion attempts |
| AWS Config | Recorder status |
| AWS Config | Delivery channel health |
| AWS Config | Resource discovery coverage |
| AWS Config | Noncompliant resource count |
| Security alerts | Notification delivery and processing |

Useful CLI commands:

Check CloudTrail status:

```bash
aws cloudtrail get-trail-status \
  --name sns-audit-trail \
  --region ap-south-1
```

Check AWS Config recorder status:

```bash
aws configservice describe-configuration-recorder-status \
  --region ap-south-1
```

List AWS Config rules:

```bash
aws configservice describe-config-rules \
  --region ap-south-1
```

List noncompliant resources:

```bash
aws configservice get-compliance-details-by-resource \
  --resource-type AWS::SNS::Topic \
  --resource-id arn:aws:sns:ap-south-1:123456789012:order-events \
  --compliance-types NON_COMPLIANT \
  --region ap-south-1
```

Use the actual resource identifier and verify that the relevant rule evaluates the resource type.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Treating CloudTrail as a complete message audit log | SNS publishing and delivery are not comprehensively represented by management events | Use application logs, metrics, and tracing for message-level observability |
| Assuming CloudTrail and AWS Config are interchangeable | One records API activity; the other records configuration state and evaluates compliance | Use both for complementary audit coverage |
| Enabling only a single-Region trail | Changes in other Regions may be missed | Use multi-Region or organization-level trails where required |
| Ignoring trail integrity validation | Tampering with delivered logs may be harder to detect | Enable log file integrity validation |
| Storing audit logs in an unrestricted bucket | Audit records can be exposed or deleted | Apply restrictive policies, encryption, and retention controls |
| Assuming AWS Config records every SNS attribute | Resource coverage and configuration schemas vary | Validate supported resource types and recorded properties |
| Assuming an aggregator enables recording | Aggregators collect data but do not configure source recorders | Enable AWS Config recording in source accounts and Regions |
| Ignoring recorder health | Configuration history may become incomplete | Monitor recorder status and delivery health |
| Automatically reverting every drift finding | Legitimate emergency changes may be overwritten | Investigate and approve corrective actions |
| Relying only on CloudTrail Event history | Event history is not a long-term centralized audit archive | Configure trails and durable storage |
| Ignoring audit infrastructure changes | Attackers may disable or weaken monitoring | Monitor trail, recorder, and delivery configuration changes |
| Using broad administrator access for auditing | Audit records and monitoring configuration become vulnerable | Separate audit, application, and infrastructure permissions |

## Production Auditing Checklist

### CloudTrail

- [ ] Relevant SNS management events are captured.
- [ ] Multi-Region or organization-level coverage is configured where required.
- [ ] Audit logs are delivered to a dedicated S3 bucket.
- [ ] Log file integrity validation is enabled.
- [ ] Trail configuration changes are monitored.
- [ ] Audit logs have appropriate encryption and retention controls.
- [ ] Access to audit records is restricted.
- [ ] Event history and historical log analysis procedures are documented.

### AWS Config

- [ ] Configuration recording is enabled in required accounts and Regions.
- [ ] Required SNS resource types are supported and recorded.
- [ ] The configuration recorder uses an appropriate IAM role.
- [ ] The delivery channel is configured and operational.
- [ ] Relevant configuration rules are deployed.
- [ ] Noncompliant resources are reviewed and investigated.
- [ ] Aggregators are configured for centralized visibility where required.
- [ ] Recorder and delivery health are monitored.

### Security operations

- [ ] Topic policy changes are auditable.
- [ ] Subscription creation and deletion are monitored.
- [ ] Encryption configuration changes are reviewed.
- [ ] Unexpected administrative activity triggers investigation.
- [ ] Audit storage is protected against unauthorized modification.
- [ ] Drift correction follows an approved deployment workflow.
- [ ] Audit coverage is periodically tested.

## Key Takeaways

- CloudTrail records supported SNS API activity and helps identify the principal responsible for configuration changes.
- AWS Config records supported resource configuration history and evaluates SNS resources against compliance requirements.
- CloudTrail and AWS Config complement each other: one provides API activity context, while the other provides configuration-state visibility.
- Production audit infrastructure requires multi-Region coverage where appropriate, protected S3 storage, integrity validation, and monitoring of the auditing services themselves.
- Use infrastructure as code, centralized auditing, and controlled drift remediation to maintain consistent SNS security configurations.