# 06- CloudTrail and AWS Config Auditing

## Overview

Amazon Kinesis Data Streams is commonly used to transport business-critical events between producers, consumers, and downstream services. Because streams can contain sensitive application data and support important processing workflows, changes to their configuration and access policies must be auditable.

AWS provides two complementary services for this purpose:

- **AWS CloudTrail** records API activity, including who performed an operation, when it occurred, and which AWS resources were affected.
- **AWS Config** records resource configuration changes, maintains configuration history, and evaluates resources against defined compliance rules.

Together, these services provide visibility into administrative activity and resource configuration.

For example, consider a production event-processing platform:

- A developer changes a Kinesis stream's retention period.
- An administrator modifies its encryption configuration.
- A deployment role updates a resource policy.
- A service account changes stream access permissions.
- An operator deletes a stream during an infrastructure migration.

CloudTrail helps identify the API activity responsible for these changes. AWS Config helps determine the resulting resource configuration and whether it complies with organizational policies.

## CloudTrail Auditing for Kinesis

### What CloudTrail records

AWS CloudTrail records activity generated through AWS management interfaces, including:

- AWS Management Console.
- AWS CLI.
- AWS SDKs such as Boto3.
- AWS service integrations.

CloudTrail events contain information about API activity, including:

| Field | Description |
|---|---|
| `eventTime` | Time when the API operation occurred |
| `eventSource` | AWS service that received the request |
| `eventName` | API operation name |
| `awsRegion` | Region where the operation occurred |
| `sourceIPAddress` | Source address associated with the request |
| `userAgent` | Client or application making the request |
| `userIdentity` | Identity associated with the API request |
| `requestParameters` | Request parameters, when recorded |
| `responseElements` | Response information, when recorded |
| `resources` | Resources associated with the event, when available |
| `errorCode` | Error code when the operation fails |
| `errorMessage` | Error details when available |

CloudTrail is particularly useful for answering:

- Who created or deleted a Kinesis stream?
- Who changed stream retention?
- Which IAM role modified a resource policy?
- When was encryption configuration changed?
- Which principal attempted an unauthorized operation?
- Which deployment caused an unexpected configuration change?

### Management events and data events

CloudTrail distinguishes between management events and data events.

| Event category | Description | Kinesis relevance |
|---|---|---|
| Management events | Record control-plane operations | Stream creation, deletion, configuration changes, and policy modifications |
| Data events | Record supported data-plane resource operations | Supported Kinesis record production and consumption operations |

Management events are commonly enabled through CloudTrail trails and event history.

Data events require explicit configuration and can generate substantial event volume in high-throughput systems.

For Kinesis, data-event support and selectors should be verified against the current CloudTrail event-source documentation. Do not assume that every Kinesis API operation is available as a CloudTrail data event.

### Important Kinesis API operations to audit

| Operation | Operational significance |
|---|---|
| `CreateStream` | New stream creation |
| `DeleteStream` | Stream deletion |
| `UpdateShardCount` | Provisioned shard-capacity changes |
| `IncreaseStreamRetentionPeriod` | Retention increase |
| `DecreaseStreamRetentionPeriod` | Retention decrease |
| `StartStreamEncryption` | Encryption configuration enabled or changed |
| `StopStreamEncryption` | Encryption configuration disabled |
| `PutResourcePolicy` | Resource policy modification |
| `DeleteResourcePolicy` | Resource policy removal |
| `RegisterStreamConsumer` | Enhanced fan-out consumer registration |
| `DeregisterStreamConsumer` | Enhanced fan-out consumer removal |

Review the API event names and availability in the relevant Region when building audit queries.

## CloudTrail Event Architecture

A typical CloudTrail auditing architecture sends management events to a centralized S3 bucket. EventBridge can route selected events to notification or automation workflows.

```mermaid
flowchart TD
    A[Developer or AWS Workload] --> B[AWS API Request]
    B --> C[Amazon Kinesis Data Streams]
    B --> D[AWS CloudTrail]
    D --> E[CloudTrail Trail]
    E --> F[S3 Audit Bucket]
    D --> G[Amazon EventBridge]
    G --> H[Security Monitoring]
    G --> I[Amazon SNS]
    I --> J[Operations Team]
    F --> K[Audit and Forensic Analysis]
```

CloudTrail and EventBridge serve different purposes:

- CloudTrail provides the audit record.
- EventBridge provides event routing and automation.
- S3 provides durable storage for trail log files.
- SNS or an incident-management integration provides notifications.

Do not use EventBridge notifications as a replacement for durable CloudTrail log retention.

## Configure CloudTrail for Kinesis Auditing

### Create an audit S3 bucket

CloudTrail trails can deliver log files to an S3 bucket.

Create a dedicated bucket:

```bash
aws s3api create-bucket \
  --bucket company-cloudtrail-audit-logs \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket company-cloudtrail-audit-logs \
  --versioning-configuration Status=Enabled
```

Enable default encryption:

```bash
aws s3api put-bucket-encryption \
  --bucket company-cloudtrail-audit-logs \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'
```

For environments with centralized encryption requirements, use SSE-KMS with a customer-managed key and configure the required KMS key permissions.

### Create a CloudTrail trail

Create a trail that records management events:

```bash
aws cloudtrail create-trail \
  --name kinesis-audit-trail \
  --s3-bucket-name company-cloudtrail-audit-logs \
  --is-multi-region-trail \
  --enable-log-file-validation
```

Start logging:

```bash
aws cloudtrail start-logging \
  --name kinesis-audit-trail
```

Verify trail status:

```bash
aws cloudtrail get-trail-status \
  --name kinesis-audit-trail
```

A multi-Region trail is generally appropriate for centralized auditing because it records supported management activity across AWS Regions.

For organization-wide environments, consider an organization trail managed through AWS Organizations.

### Configure management event selectors

CloudTrail management events can be configured to record read and write operations.

Example:

```bash
aws cloudtrail put-event-selectors \
  --trail-name kinesis-audit-trail \
  --event-selectors '[
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true
    }
  ]'
```

This configuration records management events of both read and write types.

For a security-focused production environment, recording both categories provides visibility into administrative inspection and modification activity.

### Verify trail configuration

```bash
aws cloudtrail describe-trails \
  --trail-name-list kinesis-audit-trail
```

Inspect event selectors:

```bash
aws cloudtrail get-event-selectors \
  --trail-name kinesis-audit-trail
```

Check logging status:

```bash
aws cloudtrail get-trail-status \
  --name kinesis-audit-trail
```

Verify:

- Logging is enabled.
- The intended Regions are covered.
- Management event selectors are correct.
- S3 delivery is configured.
- Log file validation is enabled.
- The destination bucket has appropriate access controls.

## CloudTrail Data Events

### Why data events matter

Management events reveal changes to the Kinesis infrastructure. They do not necessarily provide visibility into every record-level operation.

Data events provide additional visibility into supported resource operations.

For high-security environments, data-event auditing may help investigate:

- Which workload accessed a stream.
- Which principal performed supported record operations.
- Unexpected data-plane activity.
- Unauthorized or unusual access patterns.

However, data-event collection can generate significant volume and cost.

### Configure data-event selectors

CloudTrail advanced event selectors allow more granular event selection.

An example selector structure for supported Kinesis data events is shown below. Verify the event category and supported resource type against the current CloudTrail documentation before deploying it.

```json
[
  {
    "Name": "Kinesis data events",
    "FieldSelectors": [
      {
        "Field": "eventCategory",
        "Equals": [
          "Data"
        ]
      },
      {
        "Field": "resources.type",
        "Equals": [
          "AWS::Kinesis::Stream"
        ]
      },
      {
        "Field": "resources.ARN",
        "StartsWith": [
          "arn:aws:kinesis:ap-south-1:123456789012:stream/orders-"
        ]
      }
    ]
  }
]
```

Deploy supported selectors through the CloudTrail `PutEventSelectors` API or the corresponding AWS CLI command.

Do not deploy a selector merely because its JSON is syntactically valid. CloudTrail validates event categories, resource types, and field combinations against service support.

### Data-event cost considerations

Data events can become expensive in high-throughput systems.

For example, a stream processing hundreds of thousands of records per second can produce a large volume of auditable activity if the relevant operations are supported and selected.

Use targeted selectors:

- Include only required streams.
- Select only required event categories.
- Avoid unnecessary broad resource matching.
- Review event volume and CloudTrail charges.
- Establish retention requirements before enabling high-volume auditing.

## Query CloudTrail Events

CloudTrail Event History provides recent management event visibility. For long-term investigation, query the delivered logs using services such as Amazon Athena.

### Find stream creation events

Using AWS CLI:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateStream \
  --region ap-south-1
```

### Find stream deletion events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteStream \
  --region ap-south-1
```

### Find retention changes

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=IncreaseStreamRetentionPeriod \
  --region ap-south-1
```

Repeat the query for `DecreaseStreamRetentionPeriod` when investigating retention reductions.

### Find policy modifications

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=PutResourcePolicy \
  --region ap-south-1
```

### Inspect event details with Python

Boto3 can retrieve CloudTrail management events for automated audit reporting.

```python
import json

import boto3


cloudtrail = boto3.client("cloudtrail", region_name="ap-south-1")


def find_kinesis_events(event_name: str) -> list[dict]:
    paginator = cloudtrail.get_paginator("lookup_events")

    events = []

    for page in paginator.paginate(
        LookupAttributes=[
            {
                "AttributeKey": "EventName",
                "AttributeValue": event_name,
            }
        ],
        PaginationConfig={
            "PageSize": 50,
        },
    ):
        for item in page.get("Events", []):
            event = json.loads(item["CloudTrailEvent"])

            if event.get("eventSource") == "kinesis.amazonaws.com":
                events.append(event)

    return events


if __name__ == "__main__":
    for event in find_kinesis_events("DeleteStream"):
        print(
            json.dumps(
                {
                    "event_time": event.get("eventTime"),
                    "event_name": event.get("eventName"),
                    "region": event.get("awsRegion"),
                    "identity": event.get("userIdentity"),
                    "request_parameters": event.get("requestParameters"),
                    "error_code": event.get("errorCode"),
                },
                indent=2,
                default=str,
            )
        )
```

Production considerations:

- Use IAM roles for the audit application.
- Handle pagination and API throttling.
- Avoid printing sensitive event details into unrestricted application logs.
- Persist audit findings in an appropriately protected system.
- Distinguish failed API attempts from successful configuration changes.
- Do not assume every API event contains complete request or response details.

## AWS Config for Kinesis Auditing

### What AWS Config provides

AWS Config records resource configuration information and maintains a history of configuration changes.

For Kinesis, it can help answer:

- What is the current stream configuration?
- When did the configuration change?
- Was encryption enabled?
- Did the retention period change?
- Does the resource comply with organizational policies?
- Which resources are noncompliant?

AWS Config complements CloudTrail.

| Capability | CloudTrail | AWS Config |
|---|---|---|
| API activity history | Yes | Not its primary purpose |
| Resource configuration history | Indirectly through API activity | Yes |
| Configuration compliance | No native resource-rule evaluation equivalent | Yes |
| Identity associated with API activity | Yes | Not its primary purpose |
| Configuration snapshots | No | Yes |
| Change detection | API activity | Resource configuration changes |

CloudTrail explains the API activity. AWS Config explains the resulting resource configuration and compliance state.

### How AWS Config works

AWS Config uses configuration recorders to capture supported resource configurations.

A delivery channel specifies where configuration snapshots and history files are delivered, commonly to S3. AWS Config rules evaluate recorded resources against compliance requirements.

```mermaid
flowchart TD
    A[Kinesis Stream Configuration] --> B[AWS Config Recorder]
    B --> C[Configuration Items]
    C --> D[S3 Delivery Channel]
    C --> E[AWS Config Rules]
    E --> F[Compliance Evaluation]
    F --> G[Compliant or Noncompliant]
    G --> H[Security and Operations Monitoring]
    I[CloudTrail API Activity] --> J[Change Investigation]
    C --> J
```

AWS Config recording and rule evaluation are separate capabilities:

- The recorder captures configuration information.
- Rules evaluate resource compliance.
- The delivery channel stores configuration history and snapshots.

A configured rule cannot provide meaningful results if the relevant resource type is not being recorded.

## Enable AWS Config

### Create an S3 bucket

AWS Config requires an appropriate delivery destination.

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

In production, configure the bucket policy, encryption, retention, and access controls according to organizational audit requirements.

### Create an AWS Config service role

AWS Config needs permissions to discover and record resource configurations.

A commonly used AWS-managed policy is:

`service-role/AWS_ConfigRole`

The role must also have an appropriate trust relationship allowing the AWS Config service to assume it.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "config.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

For production, review the managed policy's permissions and use an organization-approved least-privilege approach where practical.

### Create a configuration recorder

The following example configures recording for all supported resource types in the Region.

```bash
aws configservice put-configuration-recorder \
  --configuration-recorder '{
    "name": "default",
    "roleARN": "arn:aws:iam::123456789012:role/aws-config-role",
    "recordingGroup": {
      "allSupported": true,
      "includeGlobalResourceTypes": true
    }
  }' \
  --region ap-south-1
```

Recording all supported resource types provides broad visibility but may increase cost and configuration volume.

For environments that require narrower scope, configure recording for specific resource types after verifying their current AWS Config support.

### Create a delivery channel

```bash
aws configservice put-delivery-channel \
  --delivery-channel '{
    "name": "default",
    "s3BucketName": "company-aws-config-history"
  }' \
  --region ap-south-1
```

### Start the recorder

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

Verify recorder configuration:

```bash
aws configservice describe-configuration-recorders \
  --region ap-south-1
```

Verify delivery channel:

```bash
aws configservice describe-delivery-channels \
  --region ap-south-1
```

A successful configuration API call does not guarantee that recording and delivery are operating correctly. Check the recorder status and delivery errors.

## AWS Config Rules for Kinesis

AWS Config rules evaluate resource configurations against defined requirements.

Rules can be:

- AWS managed rules.
- Custom Lambda-backed rules.
- Custom policy-based rules where supported.

For Kinesis, rule availability depends on the resource type and the properties exposed by the configuration recorder.

### Common Kinesis compliance requirements

| Requirement | Compliance objective |
|---|---|
| Encryption enabled | Stream data must be encrypted at rest |
| Approved KMS key | Streams must use an approved customer-managed key where required |
| Minimum retention period | Streams must retain records for the required operational window |
| Approved capacity mode | Streams must follow organizational capacity policies |
| Resource policy restrictions | Public or unauthorized cross-account access must be prevented |
| Approved naming convention | Streams must follow environment and ownership conventions |
| Required tags | Streams must include owner, environment, and cost-allocation metadata |

These are compliance requirements, not a guarantee that AWS provides a dedicated managed rule for every item.

Check the AWS Config managed-rule catalog for supported rules before selecting one. Implement missing controls through custom rules or preventive infrastructure policies.

### Deploy an AWS managed rule

The following example illustrates deployment of a managed rule only after verifying that the rule identifier and supported resource scope match the intended control.

```bash
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "required-tags-kinesis",
    "Description": "Validate required resource tags",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "REQUIRED_TAGS"
    },
    "InputParameters": "{\"tag1Key\":\"Environment\",\"tag2Key\":\"Owner\"}"
  }' \
  --region ap-south-1
```

Important: The generic `REQUIRED_TAGS` rule supports resource types defined by AWS Config for that rule. Verify that the target Kinesis resource type is supported before relying on this configuration.

### Custom compliance evaluation

When no suitable managed rule exists, implement a custom rule.

For example, an organization may require:

- Server-side encryption.
- A minimum retention period.
- Approved stream naming.
- Required ownership tags.

A custom Lambda-backed rule can evaluate the configuration item supplied by AWS Config.

The following example demonstrates the evaluation logic. It assumes the rule is configured for the appropriate Kinesis resource type and receives a valid configuration item.

```python
import json

import boto3


config = boto3.client("config")


def evaluate_configuration(configuration_item: dict) -> str:
    configuration = configuration_item.get("configuration") or {}

    retention_hours = int(
        configuration.get("retentionPeriodHours", 0)
    )

    encryption_type = configuration.get("encryptionType")

    if retention_hours < 24:
        return "NON_COMPLIANT"

    if encryption_type != "KMS":
        return "NON_COMPLIANT"

    return "COMPLIANT"


def lambda_handler(event: dict, context: object) -> dict:
    invoking_event = json.loads(event["invokingEvent"])
    configuration_item = invoking_event["configurationItem"]

    compliance_type = evaluate_configuration(configuration_item)

    config.put_evaluations(
        Evaluations=[
            {
                "ComplianceResourceType": configuration_item[
                    "resourceType"
                ],
                "ComplianceResourceId": configuration_item[
                    "resourceId"
                ],
                "ComplianceType": compliance_type,
                "OrderingTimestamp": configuration_item[
                    "configurationItemCaptureTime"
                ],
                "Annotation": (
                    "Kinesis stream satisfies required controls"
                    if compliance_type == "COMPLIANT"
                    else "Kinesis stream violates required controls"
                ),
            }
        ],
        ResultToken=event["resultToken"],
    )

    return {
        "statusCode": 200,
        "body": json.dumps(
            {
                "compliance": compliance_type,
            }
        ),
    }
```

This is a simplified evaluation example. A production custom rule must also handle:

- Deleted resources.
- Unsupported or missing configuration properties.
- Configuration item statuses.
- Oversized configuration events where applicable.
- Rule invocation permissions.
- Evaluation retries and failures.
- Correct handling of resource-specific configuration schemas.

The Lambda execution role requires permission to call `config:PutEvaluations`.

Do not assume that configuration property names or values are identical across every resource type and API response. Validate them using actual AWS Config configuration items.

## Investigate Configuration Changes

### Retrieve resource configuration history

AWS Config stores configuration history for recorded resources.

Retrieve configuration history for a resource:

```bash
aws configservice get-resource-config-history \
  --resource-type AWS::Kinesis::Stream \
  --resource-id orders-stream \
  --region ap-south-1
```

This helps compare historical and current configurations.

### Inspect compliance results

Retrieve compliance information for a specific rule:

```bash
aws configservice describe-compliance-by-config-rule \
  --config-rule-names required-tags-kinesis \
  --region ap-south-1
```

Retrieve noncompliant resources:

```bash
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name required-tags-kinesis \
  --compliance-types NON_COMPLIANT \
  --region ap-south-1
```

For large environments, use paginated APIs and export compliance findings to a centralized reporting system.

### Correlate CloudTrail and AWS Config

A useful investigation combines both services.

Consider an unexpected change to a production stream's retention period.

1. AWS Config shows that the retention configuration changed.
2. CloudTrail identifies the API operation responsible.
3. The CloudTrail event identifies the calling principal.
4. The event timestamp provides a correlation point.
5. Deployment logs and CI/CD history help determine whether the change was expected.
6. Security monitoring determines whether the activity violated policy.

This correlation is more useful than examining either service independently.

## EventBridge Monitoring for Configuration Changes

CloudTrail events can be delivered to EventBridge for near-real-time routing and automation.

EventBridge rules can detect selected API operations and forward them to SNS, Lambda, or other supported targets.

### Detect stream deletion attempts

Example EventBridge event pattern:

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

This pattern matches `DeleteStream` API events delivered through CloudTrail.

It detects matching API activity, not necessarily successful deletion. Inspect the event's error information before treating it as a completed change.

### Create an EventBridge rule

```bash
aws events put-rule \
  --name detect-kinesis-stream-deletion \
  --description "Detect Kinesis DeleteStream API activity" \
  --event-pattern file://delete-stream-pattern.json \
  --state ENABLED \
  --region ap-south-1
```

Attach an SNS target:

```bash
aws events put-targets \
  --rule detect-kinesis-stream-deletion \
  --targets '[
    {
      "Id": "platform-alerts",
      "Arn": "arn:aws:sns:ap-south-1:123456789012:platform-alerts"
    }
  ]' \
  --region ap-south-1
```

The SNS topic policy must allow EventBridge to publish messages.

For production, use an appropriately scoped topic policy and validate delivery permissions.

### Other useful audit events

| Event | Monitoring purpose |
|---|---|
| `DeleteStream` | Detect stream deletion attempts |
| `CreateStream` | Detect unexpected stream creation |
| `UpdateShardCount` | Detect capacity changes |
| `StopStreamEncryption` | Detect encryption being disabled |
| `PutResourcePolicy` | Detect resource policy changes |
| `DeleteResourcePolicy` | Detect policy removal |
| `DecreaseStreamRetentionPeriod` | Detect retention reductions |

For security-sensitive events, consider separate notification severity levels and escalation policies.

## Centralized Auditing Across AWS Accounts

Production systems often operate across multiple AWS accounts:

- Development.
- Testing.
- Staging.
- Production.
- Security.
- Shared infrastructure.

Centralized auditing allows security and platform teams to investigate activity across accounts without requiring direct access to every workload account.

### Recommended architecture

```mermaid
flowchart TD
    A[Development Account] --> D[Organization CloudTrail]
    B[Staging Account] --> D
    C[Production Account] --> D

    D --> E[Central Audit Account]
    E --> F[S3 Audit Bucket]
    E --> G[Security Monitoring]

    A --> H[AWS Config]
    B --> H
    C --> H

    H --> I[Centralized Compliance Reporting]
    I --> J[Security Operations]
```

Recommended controls:

- Use AWS Organizations to manage organization-wide trails where appropriate.
- Deliver audit logs to a dedicated security account.
- Restrict deletion and modification of audit trails.
- Use cross-account access roles with least privilege.
- Centralize compliance reporting.
- Monitor changes to audit configurations themselves.
- Apply retention and archival policies.

### Protect audit logs

Audit logs are security evidence and must be protected against unauthorized modification.

Recommended controls include:

- S3 versioning.
- S3 Block Public Access.
- Encryption at rest.
- Restrictive bucket policies.
- CloudTrail log file validation.
- Object Lock where immutable retention is required.
- Separate administrative roles for audit storage.
- Monitoring for bucket policy and lifecycle changes.

For regulated environments, define retention and deletion requirements with the security and compliance teams.

## Security and Compliance Considerations

### Identity auditing

CloudTrail helps identify the principal responsible for API activity.

Review:

- IAM users.
- IAM roles.
- Assumed-role sessions.
- Federated identities.
- AWS service principals.
- Cross-account access.

Use the `userIdentity` field to understand the identity context. For assumed roles, inspect session information and associated identity-provider details where available.

Do not rely exclusively on the role name. Multiple workloads may assume the same role, so session names and other identity context may be needed for attribution.

### Encryption auditing

Kinesis supports server-side encryption using AWS KMS.

Audit:

- Encryption enablement.
- Encryption configuration changes.
- KMS key selection.
- Key policy changes.
- KMS key disablement or deletion scheduling.
- Unauthorized encryption operations.

A stream configured for KMS encryption may still experience access failures if producer or consumer identities lack required KMS permissions.

CloudTrail KMS events can help investigate key-related authorization failures.

### Resource policy auditing

Kinesis resource policies can grant access to principals in other AWS accounts.

Monitor policy changes for:

- Unexpected cross-account access.
- Broad principal permissions.
- Unauthorized producer or consumer access.
- Accidental policy removal.
- Changes that weaken organizational access boundaries.

Use IAM Access Analyzer where appropriate to identify unintended external access.

### Audit the auditing configuration

Monitoring infrastructure must itself be monitored.

Protect and audit changes to:

- CloudTrail trails.
- CloudTrail event selectors.
- S3 audit bucket policies.
- S3 lifecycle rules.
- S3 Object Lock settings.
- AWS Config recorders.
- AWS Config delivery channels.
- AWS Config rules.
- EventBridge audit rules.

A security control that can be silently disabled by an ordinary application role is not a reliable audit control.

## Operational Best Practices

### CloudTrail

- Enable multi-Region trails for centralized management-event auditing.
- Record read and write management events according to policy.
- Enable log file validation.
- Use targeted data-event selectors where supported and justified.
- Store logs in a dedicated audit bucket.
- Restrict trail modification permissions.
- Monitor logging and delivery status.
- Use EventBridge for operational detection, not as the sole audit repository.

### AWS Config

- Enable configuration recording for required resource types.
- Verify that Kinesis resources are supported and recorded in the target Region.
- Configure delivery channels and verify delivery.
- Use managed rules where suitable.
- Implement custom rules for organization-specific controls.
- Review noncompliant resources regularly.
- Monitor recorder status and rule evaluation failures.

### Incident response

Maintain runbooks for:

- Unexpected stream deletion.
- Unauthorized retention changes.
- Encryption configuration changes.
- Resource policy modifications.
- Unexpected cross-account access.
- Disabled audit logging.
- Noncompliant stream configurations.

An effective runbook should identify the relevant CloudTrail event, AWS Config resource history, affected account, Region, resource identifier, and remediation owner.

### Cost management

CloudTrail and AWS Config costs depend on event volume, recording scope, rule evaluations, storage, and retention.

Control costs by:

- Selecting only required data events.
- Avoiding unnecessary broad selectors.
- Reviewing AWS Config recording scope.
- Removing obsolete custom rules.
- Applying appropriate S3 lifecycle policies.
- Archiving long-term audit records.
- Monitoring ingestion and storage volume.

Do not reduce audit coverage below organizational security or regulatory requirements solely to reduce cost.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Assuming CloudTrail records every data-plane operation by default | Data-event coverage requires explicit configuration and service support | Verify event categories and selectors |
| Treating EventBridge as the audit repository | Event routing does not replace durable trail storage | Retain CloudTrail logs in protected S3 storage |
| Enabling AWS Config rules without recording resources | Rules cannot reliably evaluate resources that are not recorded | Verify recorder scope and resource support |
| Assuming every compliance requirement has a managed rule | Managed rules cover only supported controls | Implement custom rules when required |
| Ignoring failed API calls | Failed attempts can indicate unauthorized activity | Audit both successful and failed operations |
| Treating a `DeleteStream` event as confirmed deletion | The API request may have failed | Inspect error fields and resulting resource state |
| Storing audit logs in an ordinary application bucket | Application administrators may be able to modify evidence | Use a dedicated, restricted audit account and bucket |
| Ignoring audit configuration changes | Attackers may disable monitoring before modifying resources | Audit CloudTrail and Config administration |
| Assuming a role name identifies an individual | Shared roles can be assumed by multiple workloads | Inspect session and identity context |
| Ignoring CloudTrail and Config delivery failures | Audit coverage may silently become incomplete | Monitor service status and delivery errors |
| Applying overly broad data-event selectors | High event volume increases cost and investigation complexity | Use targeted resource selectors |
| Treating AWS Config compliance as proof of runtime security | Configuration compliance does not establish application behavior or data correctness | Combine configuration auditing with runtime monitoring |

## Key Takeaways

- CloudTrail records AWS API activity and helps identify who performed Kinesis management operations and when.
- AWS Config maintains resource configuration history and evaluates Kinesis resources against compliance requirements.
- Management events and data events provide different audit coverage; configure data-event selectors only for supported operations and required resources.
- Correlating CloudTrail events with AWS Config history provides stronger change investigation and compliance evidence.
- Protect audit trails, configuration recorders, delivery channels, and audit storage against unauthorized modification or deletion.