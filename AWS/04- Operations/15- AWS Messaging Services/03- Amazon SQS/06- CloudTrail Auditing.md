# 06- CloudTrail Auditing

## Overview

AWS CloudTrail provides an audit trail of API activity across an AWS account. For Amazon Simple Queue Service (SQS), CloudTrail records supported management operations performed through the AWS Management Console, AWS CLI, SDKs, and other AWS service integrations.

CloudTrail is important for understanding who changed queue configurations, when a change occurred, which identity performed it, and whether an operation succeeded or failed.

SQS is often part of critical backend workflows involving order processing, payment events, notifications, document ingestion, and asynchronous microservices. Unauthorized configuration changes or accidental deletion of queues can disrupt these workflows. CloudTrail provides the audit evidence required to investigate such events.

CloudTrail auditing complements CloudWatch monitoring:

- **CloudWatch** monitors operational behavior, such as queue depth, message age, and processing failures.
- **CloudTrail** records supported AWS API activity, such as queue creation, attribute changes, policy updates, and queue deletion.
- **Application logs** record business-level processing and application behavior.
- **AWS Config** can provide resource configuration history and compliance evaluation where supported.

CloudTrail is not a replacement for application logging or SQS message-level auditing. It primarily records AWS API activity, not the complete lifecycle of individual messages.

## CloudTrail Architecture

CloudTrail records supported API activity and makes event data available for investigation and analysis.

A typical architecture sends account activity to a centralized S3 bucket, with optional integration into CloudWatch Logs and security monitoring systems.

```mermaid
flowchart TD
    A[AWS Console / CLI / SDK] --> B[SQS API Operations]
    B --> C[CloudTrail]

    C --> D[CloudTrail Event History]
    C --> E[CloudTrail Trail]

    E --> F[S3 Audit Bucket]
    E --> G[CloudWatch Logs]

    F --> H[Athena Queries]
    G --> I[CloudWatch Logs Insights]

    H --> J[Security Investigation]
    I --> J

    J --> K[Security Operations / Audit Team]
```

### Components

| Component | Responsibility |
|---|---|
| CloudTrail Event History | Provides recent management event history in the AWS Console and through lookup APIs |
| CloudTrail Trail | Delivers configured event records to S3 and optionally CloudWatch Logs |
| S3 audit bucket | Provides durable storage for CloudTrail log files |
| CloudWatch Logs | Supports centralized log monitoring and querying |
| Amazon Athena | Queries CloudTrail records stored in S3 |
| AWS CloudTrail Lake | Supports SQL-based event data analysis using event data stores |
| AWS Security Hub / SIEM | Supports centralized security monitoring when integrated |

### CloudTrail event lifecycle

```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant SQS as Amazon SQS
    participant CT as CloudTrail
    participant S3 as Audit S3 Bucket
    participant SIEM as Security Monitoring

    Admin->>SQS: Change queue configuration
    SQS-->>Admin: API response
    SQS->>CT: Record supported API activity
    CT->>S3: Deliver event log files
    S3->>SIEM: Event ingestion
    SIEM->>SIEM: Analyze and alert
```

CloudTrail event delivery is not a synchronous part of the SQS API response. Do not design application workflows that depend on an audit event appearing immediately after an API operation.

## CloudTrail Event Types

CloudTrail distinguishes between management events and data events.

Understanding this distinction is important when auditing SQS.

### Management events

Management events record control-plane operations that manage AWS resources.

Examples include:

- Creating an SQS queue.
- Deleting an SQS queue.
- Changing queue attributes.
- Setting queue permissions.
- Removing queue permissions.
- Tagging or untagging a queue.

Common SQS management API operations include:

| API operation | Audit purpose |
|---|---|
| `CreateQueue` | Identify queue creation |
| `DeleteQueue` | Identify queue deletion |
| `SetQueueAttributes` | Track configuration changes |
| `AddPermission` | Track permission grants |
| `RemovePermission` | Track permission removal |
| `TagQueue` | Track resource tagging |
| `UntagQueue` | Track resource tag removal |
| `ListQueues` | Track supported queue discovery activity |
| `GetQueueAttributes` | Track supported queue configuration reads |
| `GetQueueUrl` | Track supported queue URL lookup activity |

Management events are generally logged by CloudTrail by default as part of Event History, subject to CloudTrail event recording behavior and service support.

A trail can be configured to deliver management events to an S3 bucket and optionally CloudWatch Logs.

### Data events

Data events record resource-level operations that interact with data stored or processed by a service.

Examples for supported AWS services include object-level S3 operations and invocation activity for supported Lambda functions.

SQS message operations such as the following should not be assumed to be available as CloudTrail data events:

- `SendMessage`
- `ReceiveMessage`
- `DeleteMessage`
- `ChangeMessageVisibility`
- `SendMessageBatch`
- `DeleteMessageBatch`

CloudTrail does not provide a general-purpose message-level audit trail for SQS through these API calls.

If message-level auditing is required, implement it in the application or use an architecture that explicitly records business events.

### Management events versus data events

| Feature | Management events | Data events |
|---|---|---|
| Purpose | Track resource and control-plane operations | Track supported resource-level data operations |
| Examples | Queue creation and attribute changes | Supported object-level or invocation activity |
| Default Event History | Included for supported management events | Not included by default |
| Additional configuration | Trail event selectors can filter management events | Must be explicitly configured for supported resources |
| SQS message API auditing | Does not provide a complete message-operation audit trail | Do not assume SQS message APIs are supported |

Always verify the current CloudTrail event support matrix before designing an audit requirement around a specific API operation.

## SQS Operations and Audit Coverage

CloudTrail is especially useful for auditing changes that affect queue availability, security, and delivery behavior.

### Queue creation and deletion

Queue creation and deletion are important infrastructure lifecycle events.

A queue deletion can interrupt producers and consumers, cause application errors, and require infrastructure recovery.

Audit questions include:

- Who created the queue?
- Which AWS account performed the operation?
- Which Region was involved?
- When was the queue deleted?
- Was the operation performed by a human identity or an automation role?

### Queue configuration changes

`SetQueueAttributes` can modify important operational settings.

Examples include:

- Visibility timeout.
- Message retention period.
- Delivery delay.
- Receive message wait time.
- Redrive policy.
- Redrive allow policy.
- Queue policy.
- Server-side encryption configuration.

A configuration change can affect reliability without changing application code.

For example, reducing the visibility timeout below the normal processing duration can cause messages to become visible while a consumer is still processing them. This can produce concurrent duplicate processing.

CloudTrail provides evidence of the API operation. The event's request parameters can help identify the attempted configuration change, subject to the fields recorded by the service.

### Permission changes

Queue policies and permission changes can introduce security vulnerabilities.

Important operations include:

- `AddPermission`
- `RemovePermission`
- `SetQueueAttributes` when changing the queue policy

Investigate permission changes that:

- Grant access to unexpected AWS accounts.
- Allow untrusted principals to send or receive messages.
- Introduce overly broad resource access.
- Remove permissions required by production consumers.
- Change access patterns outside approved deployment windows.

### Encryption changes

SQS supports server-side encryption using SQS-managed encryption keys or AWS KMS keys.

Audit configuration changes involving:

- SSE-SQS.
- SSE-KMS.
- KMS key selection.
- KMS data key reuse configuration.

CloudTrail can also be used alongside AWS KMS event records to investigate key-management operations.

Do not assume that an SQS configuration event alone provides a complete record of all KMS activity.

## Understanding CloudTrail Event Records

CloudTrail events are JSON records containing information about an API operation.

A typical event includes:

| Field | Meaning |
|---|---|
| `eventVersion` | CloudTrail event schema version |
| `eventTime` | Time the event occurred |
| `eventSource` | AWS service endpoint associated with the event |
| `eventName` | API operation name |
| `awsRegion` | AWS Region |
| `sourceIPAddress` | Source IP address when available |
| `userAgent` | Client or service making the request |
| `userIdentity` | Identity associated with the API call |
| `requestParameters` | Request parameters recorded for the operation |
| `responseElements` | Response information recorded for the operation |
| `requestID` | AWS request identifier |
| `eventID` | Unique event identifier |
| `errorCode` | Error code when the operation failed |
| `errorMessage` | Error message when available |
| `recipientAccountId` | Account receiving the event |

The exact fields vary by service, API operation, and event type. Some fields may be absent or redacted.

### Example event structure

The following is an illustrative CloudTrail event structure, not a captured production event.

```json
{
  "eventVersion": "1.09",
  "eventTime": "2026-11-26T10:15:30Z",
  "eventSource": "sqs.amazonaws.com",
  "eventName": "SetQueueAttributes",
  "awsRegion": "ap-south-1",
  "sourceIPAddress": "203.0.113.10",
  "userAgent": "console.amazonaws.com",
  "userIdentity": {
    "type": "AssumedRole",
    "principalId": "EXAMPLE:session-name",
    "arn": "arn:aws:sts::123456789012:assumed-role/ProductionAdmin/session-name",
    "accountId": "123456789012"
  },
  "requestParameters": {
    "queueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"
  },
  "requestID": "example-request-id",
  "eventID": "example-event-id",
  "readOnly": false,
  "eventType": "AwsApiCall",
  "managementEvent": true,
  "recipientAccountId": "123456789012"
}
```

The example intentionally does not invent a complete `Attributes` payload. Actual request parameter fields depend on the API request and CloudTrail recording behavior.

### Interpreting identity information

The `userIdentity` field is particularly important during security investigations.

Common identity types include:

| Identity type | Meaning |
|---|---|
| `IAMUser` | IAM user credentials performed the operation |
| `AssumedRole` | Temporary credentials obtained through role assumption |
| `Root` | Root account credentials were used |
| `AWSService` | An AWS service identity performed the operation |
| `FederatedUser` | Federated identity credentials performed the operation |

For production environments, role-based access through IAM Identity Center or federated identity providers is generally preferable to long-lived IAM user credentials.

When investigating an assumed-role event, correlate:

- Role ARN.
- Session name.
- Session issuer.
- Source IP.
- User agent.
- Related role-assumption events.
- Request and event identifiers.

The assumed-role ARN identifies the role session, not necessarily the original human identity. Correlate it with the relevant STS session and identity-provider records when attribution is required.

## Enabling CloudTrail Auditing

CloudTrail Event History provides recent management event visibility without requiring a trail.

For long-term audit retention, create a trail that delivers events to an S3 bucket.

### Check existing trails

```bash
aws cloudtrail describe-trails \
  --include-shadow-trails \
  --region ap-south-1
```

### Check trail status

```bash
aws cloudtrail get-trail-status \
  --name production-audit-trail \
  --region ap-south-1
```

Review:

- Whether logging is enabled.
- Whether log delivery is succeeding.
- Latest delivery timestamps.
- Latest delivery errors.
- Latest digest delivery information when log file validation is enabled.

### Create an S3 audit bucket

The audit bucket should be created with a security configuration appropriate for centralized audit storage.

Example:

```bash
aws s3api create-bucket \
  --bucket company-production-cloudtrail-logs \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

For `us-east-1`, omit `--create-bucket-configuration`.

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket company-production-cloudtrail-logs \
  --versioning-configuration Status=Enabled
```

Enable default encryption:

```bash
aws s3api put-bucket-encryption \
  --bucket company-production-cloudtrail-logs \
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

For stricter audit environments, use SSE-KMS with a dedicated customer-managed key and an appropriately restricted key policy.

### Create an S3 bucket policy

CloudTrail requires permission to validate the destination bucket and write log objects.

The following policy illustrates the required service-principal permissions. Replace the account ID, bucket name, and trail path with actual values.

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
      "Resource": "arn:aws:s3:::company-production-cloudtrail-logs",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:ap-south-1:123456789012:trail/production-audit-trail"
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
      "Resource": "arn:aws:s3:::company-production-cloudtrail-logs/AWSLogs/123456789012/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "arn:aws:cloudtrail:ap-south-1:123456789012:trail/production-audit-trail"
        }
      }
    }
  ]
}
```

Apply the policy:

```bash
aws s3api put-bucket-policy \
  --bucket company-production-cloudtrail-logs \
  --policy file://cloudtrail-bucket-policy.json
```

The bucket policy should not grant broad write access to arbitrary principals.

### Create a CloudTrail trail

```bash
aws cloudtrail create-trail \
  --name production-audit-trail \
  --s3-bucket-name company-production-cloudtrail-logs \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1
```

Start logging:

```bash
aws cloudtrail start-logging \
  --name production-audit-trail \
  --region ap-south-1
```

Verify:

```bash
aws cloudtrail get-trail-status \
  --name production-audit-trail \
  --region ap-south-1
```

A multi-Region trail records supported management events across enabled Regions in the account. Confirm that the trail configuration meets organizational requirements for global service events and organization-wide coverage.

## Configuring Management Event Selectors

A trail can use event selectors to control which management events are recorded.

For SQS infrastructure auditing, recording both read and write management events provides visibility into resource changes and supported configuration queries.

### Configure management event logging

```bash
aws cloudtrail put-event-selectors \
  --trail-name production-audit-trail \
  --event-selectors '[
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true
    }
  ]' \
  --region ap-south-1
```

The `ReadWriteType` options are:

| Value | Behavior |
|---|---|
| `ReadOnly` | Records read-only management events |
| `WriteOnly` | Records write management events |
| `All` | Records both read and write management events |

For infrastructure auditing, `All` is useful when both configuration changes and supported resource inspection operations are relevant.

### Event selector considerations

- Event selectors apply to the trail.
- Changing selectors can change the scope of recorded events.
- Organization-wide trails require appropriate organization-level permissions and configuration.
- Data event selectors should only be used for supported resource types.
- Excluding read events may reduce audit visibility during investigations.
- Recording more events can increase storage and analysis costs.

Do not create a selector configuration that unintentionally removes existing audit coverage.

## Querying SQS Audit Events

CloudTrail events can be investigated through Event History, AWS CLI, Athena, or CloudTrail Lake.

### Using CloudTrail Event History

The AWS Console provides an Event History view for recent management events.

Filter by:

- Event source: `sqs.amazonaws.com`
- Event name: `CreateQueue`
- Event name: `DeleteQueue`
- Event name: `SetQueueAttributes`
- User name or identity
- Time range
- AWS Region

Event History is useful for quick investigations, but it is not a long-term audit archive. Use a trail or event data store for retention and historical analysis beyond Event History availability.

### Using AWS CLI

Find SQS events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sqs.amazonaws.com \
  --region ap-south-1
```

Find queue deletion events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteQueue \
  --region ap-south-1
```

Find queue configuration changes:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=SetQueueAttributes \
  --region ap-south-1
```

Find events performed by a specific username:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=example-user \
  --region ap-south-1
```

`lookup-events` returns CloudTrail event records containing an `CloudTrailEvent` JSON string.

For example, use `jq` to extract selected fields:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=sqs.amazonaws.com \
  --region ap-south-1 \
  --output json |
jq -r '
  .Events[].CloudTrailEvent
  | fromjson
  | [
      .eventTime,
      .eventName,
      .userIdentity.type,
      .userIdentity.arn,
      .sourceIPAddress
    ]
  | @tsv
'
```

The CLI lookup API has a limited historical lookup window and returns paginated results. Use `--start-time`, `--end-time`, and pagination when investigating a specific period.

### Using S3 CloudTrail logs

CloudTrail stores delivered log files in the configured S3 bucket.

A typical object path follows a structure similar to:

```text
AWSLogs/
└── 123456789012/
    └── CloudTrail/
        └── ap-south-1/
            └── 2026/
                └── 11/
                    └── 26/
                        └── <cloudtrail-log-file>.json.gz
```

For organization trails, the path includes the organization ID and account-specific hierarchy.

CloudTrail log files are compressed JSON documents containing event records.

Use S3 lifecycle policies to manage retention and storage costs according to audit requirements.

## Querying CloudTrail Logs with Amazon Athena

Amazon Athena can query CloudTrail log files stored in S3 using SQL.

This is useful for:

- Investigating queue configuration changes.
- Identifying unexpected queue deletions.
- Reviewing permission changes.
- Finding operations performed by specific IAM roles.
- Producing audit reports.
- Analyzing activity across multiple accounts and Regions.

### Create an Athena database

```sql
CREATE DATABASE cloudtrail_audit;
```

Use an appropriate CloudTrail table definition or the AWS-provided CloudTrail Athena integration for the log format and partition strategy.

A simplified illustrative table definition is shown below. Production table schemas should match the actual CloudTrail record structure and S3 layout.

```sql
CREATE EXTERNAL TABLE cloudtrail_audit.events (
    eventversion STRING,
    useridentity STRUCT<
        type:STRING,
        principalid:STRING,
        arn:STRING,
        accountid:STRING,
        invokedby:STRING
    >,
    eventtime STRING,
    eventsource STRING,
    eventname STRING,
    awsregion STRING,
    sourceipaddress STRING,
    useragent STRING,
    requestparameters STRING,
    responseelements STRING,
    errorcode STRING,
    errormessage STRING,
    requestid STRING,
    eventid STRING,
    readonly BOOLEAN,
    recipientaccountid STRING
)
PARTITIONED BY (
    region STRING,
    year STRING,
    month STRING,
    day STRING
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://company-production-cloudtrail-logs/AWSLogs/123456789012/CloudTrail/';
```

This simplified schema is intended to demonstrate querying. A production deployment should use a complete schema or the AWS CloudTrail table integration and verify partition projection or partition registration.

### Find SQS management operations

```sql
SELECT
    eventtime,
    eventname,
    awsregion,
    useridentity.type AS identity_type,
    useridentity.arn AS principal_arn,
    sourceipaddress,
    errorcode
FROM cloudtrail_audit.events
WHERE eventsource = 'sqs.amazonaws.com'
ORDER BY eventtime DESC
LIMIT 100;
```

### Find queue deletion events

```sql
SELECT
    eventtime,
    awsregion,
    useridentity.arn AS principal_arn,
    sourceipaddress,
    useragent,
    requestparameters
FROM cloudtrail_audit.events
WHERE eventsource = 'sqs.amazonaws.com'
  AND eventname = 'DeleteQueue'
ORDER BY eventtime DESC;
```

### Find queue configuration changes

```sql
SELECT
    eventtime,
    useridentity.arn AS principal_arn,
    sourceipaddress,
    requestparameters,
    errorcode
FROM cloudtrail_audit.events
WHERE eventsource = 'sqs.amazonaws.com'
  AND eventname = 'SetQueueAttributes'
ORDER BY eventtime DESC;
```

### Find failed SQS API operations

```sql
SELECT
    eventtime,
    eventname,
    useridentity.arn AS principal_arn,
    errorcode,
    errormessage,
    requestparameters
FROM cloudtrail_audit.events
WHERE eventsource = 'sqs.amazonaws.com'
  AND errorcode IS NOT NULL
ORDER BY eventtime DESC;
```

### Athena operational considerations

- Partition data by date, account, and Region where appropriate.
- Use partition pruning to reduce scanned data.
- Store CloudTrail logs in a dedicated audit bucket.
- Restrict access to query results and the Athena output location.
- Avoid scanning the entire audit history for routine investigations.
- Validate SQL against the actual table schema.
- Use workgroups to control query configuration and cost.

CloudTrail log delivery and Athena query availability are asynchronous. Do not expect newly generated events to be queryable immediately.

## CloudTrail Integration with CloudWatch Logs

CloudTrail can deliver events to CloudWatch Logs through a configured trail.

This enables centralized log analysis and metric filters for selected API operations.

A common use case is detecting sensitive SQS configuration changes.

### Integration architecture

```mermaid
flowchart TD
    A[SQS Management API] --> B[CloudTrail]
    B --> C[CloudWatch Logs]
    C --> D[Metric Filter]
    D --> E[CloudWatch Metric]
    E --> F[CloudWatch Alarm]
    F --> G[SNS Notification]
```

### Configure CloudWatch Logs integration

Create a log group:

```bash
aws logs create-log-group \
  --log-group-name /aws/cloudtrail/production \
  --region ap-south-1
```

Create or configure an IAM role that allows CloudTrail to deliver events to the log group.

The role trust policy should allow the CloudTrail service principal to assume it. Its permissions policy should grant the required CloudWatch Logs delivery operations for the designated log group.

Configure the trail:

```bash
aws cloudtrail update-trail \
  --name production-audit-trail \
  --cloud-watch-logs-log-group-arn arn:aws:logs:ap-south-1:123456789012:log-group:/aws/cloudtrail/production:* \
  --cloud-watch-logs-role-arn arn:aws:iam::123456789012:role/CloudTrailCloudWatchLogsRole \
  --region ap-south-1
```

### Create a metric filter for SQS configuration changes

CloudTrail events delivered to CloudWatch Logs are JSON records.

A metric filter can count selected SQS configuration changes.

```bash
aws logs put-metric-filter \
  --log-group-name /aws/cloudtrail/production \
  --filter-name sqs-configuration-changes \
  --filter-pattern '{ $.eventSource = "sqs.amazonaws.com" && $.eventName = "SetQueueAttributes" }' \
  --metric-transformations \
    metricName=SQSConfigurationChanges,metricNamespace=Security/Audit,metricValue=1 \
  --region ap-south-1
```

This filter counts matching events. It does not establish whether a configuration change was authorized or malicious.

### Create an alarm for configuration changes

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name sqs-configuration-change-detected \
  --alarm-description "SQS queue configuration change detected" \
  --namespace Security/Audit \
  --metric-name SQSConfigurationChanges \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 0 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --region ap-south-1
```

Attach an SNS action or another approved notification mechanism to the alarm.

For high-security environments, create separate filters for queue deletion, permission changes, and other sensitive operations.

## Detecting Suspicious SQS Activity

CloudTrail events can support security detections for unusual or unauthorized operations.

### Important detection scenarios

| Activity | Potential risk | Investigation |
|---|---|---|
| Unexpected `DeleteQueue` | Service disruption or accidental deletion | Identify principal, source IP, and deployment context |
| Unexpected `SetQueueAttributes` | Reliability or security configuration change | Compare requested attributes with approved configuration |
| Unexpected `AddPermission` | Unauthorized queue access | Review principals and queue policy |
| Unexpected `RemovePermission` | Consumer or producer outage | Identify removed access and affected services |
| Queue creation outside deployment | Unauthorized infrastructure change | Correlate with CI/CD execution history |
| API calls from unusual source IPs | Compromised credentials or unexpected access path | Review identity and network context |
| Repeated failed API calls | Misconfigured automation or attempted unauthorized access | Inspect error codes and caller identity |

### Correlating activity with CI/CD

Infrastructure changes should normally be performed through approved deployment pipelines.

For example, if Terraform updates an SQS queue, the CloudTrail event should be attributable to the deployment role.

Correlate:

- CloudTrail event time.
- Assumed-role identity.
- CI/CD workflow execution.
- Git commit or release identifier.
- Terraform deployment logs.
- AWS request ID.
- Infrastructure change review.

This makes it easier to distinguish expected automation from unexpected manual changes.

### Detection limitations

CloudTrail records API activity, but an event alone does not prove malicious intent.

For example, `SetQueueAttributes` may be a legitimate deployment operation or an unauthorized change. Detection logic should consider identity, source, timing, approved deployment windows, and expected configuration.

Avoid creating security alerts that treat every infrastructure update as an incident without context.

## Message-Level Auditing Limitations

CloudTrail should not be treated as a complete audit mechanism for individual SQS messages.

For example, a requirement to answer the following questions cannot be fulfilled reliably using SQS management events alone:

- Which customer event was published?
- Which consumer processed a specific message?
- Was the business transaction committed?
- How many processing attempts occurred?
- Was a message duplicated?
- Was a message permanently rejected?
- Which downstream operation completed?

These are application-level audit requirements.

### Recommended application audit architecture

```mermaid
flowchart TD
    P[Producer Service] --> Q[SQS Queue]
    Q --> C[Consumer Service]

    P --> A[Application Audit Events]
    C --> A

    C --> DB[(Business Database)]
    A --> S[Audit Storage]

    S --> L[Log Analytics / SIEM]
    CT[CloudTrail Management Events] --> L
```

For business-level auditing, record events such as:

| Audit event | Example fields |
|---|---|
| Message published | Event ID, event type, producer, creation time |
| Processing started | Event ID, consumer, attempt number, start time |
| Processing succeeded | Event ID, consumer, completion time, business reference |
| Processing failed | Event ID, failure category, error classification |
| Retry scheduled | Event ID, retry reason, attempt number |
| Message moved to recovery workflow | Event ID, failure category, recovery reference |

Avoid storing sensitive message payloads in audit records unless there is a documented requirement and appropriate protection.

### Idempotency and audit consistency

For consumers that update PostgreSQL, the business transaction and its audit record should be committed consistently.

A transactional pattern is:

1. Begin a database transaction.
2. Check or insert the idempotency record.
3. Perform the business operation.
4. Insert the audit record.
5. Commit the transaction.
6. Delete the SQS message.

If the consumer crashes after the database commit but before deleting the message, SQS may deliver the message again. The idempotency record prevents the business operation from being applied twice.

For reliable publication of business events, consider the transactional outbox pattern. It records the business change and outgoing event in the same database transaction, then publishes the event asynchronously.

## Log File Integrity Validation

CloudTrail supports log file integrity validation.

When enabled, CloudTrail delivers digest files that contain hashes of delivered log files. These digests can be used to verify whether log files have been modified or deleted after delivery.

This is important for audit and compliance environments where log integrity must be demonstrable.

### Enable log file validation

When creating a trail:

```bash
aws cloudtrail create-trail \
  --name production-audit-trail \
  --s3-bucket-name company-production-cloudtrail-logs \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region ap-south-1
```

For an existing trail:

```bash
aws cloudtrail update-trail \
  --name production-audit-trail \
  --enable-log-file-validation \
  --region ap-south-1
```

### Validate log files

```bash
aws cloudtrail validate-logs \
  --trail-arn arn:aws:cloudtrail:ap-south-1:123456789012:trail/production-audit-trail \
  --start-time "<START_TIME>" \
  --end-time "<END_TIME>" \
  --region ap-south-1
```

Validation uses CloudTrail digest files to verify the integrity of delivered log files.

Important considerations:

- Enable validation before the audit period that requires integrity verification.
- Protect digest files from modification.
- Retain log and digest files according to the same audit retention policy.
- Investigate validation failures.
- Restrict deletion permissions on the audit bucket.
- Do not assume integrity validation prevents a privileged administrator from changing bucket configuration.

Log file validation provides evidence of post-delivery integrity. It does not guarantee that every API event was captured or that the original event was authorized.

## Securing CloudTrail Audit Storage

CloudTrail logs contain sensitive operational information, including identities, resource names, source addresses, and API request details.

Protect audit storage as a security-critical resource.

### S3 security controls

Use the following controls:

- Enable S3 Block Public Access.
- Enable bucket versioning.
- Enforce encryption at rest.
- Use restrictive bucket policies.
- Enable CloudTrail log file validation.
- Configure lifecycle retention policies.
- Restrict `s3:DeleteObject` and `s3:PutBucketPolicy`.
- Enable access logging or appropriate data access auditing for the audit storage environment.
- Consider S3 Object Lock for retention requirements that demand WORM-style protection.
- Separate audit storage administration from application infrastructure administration.

### S3 Object Lock

S3 Object Lock can provide WORM-style retention protection when configured correctly.

It supports retention modes:

| Mode | Behavior |
|---|---|
| Governance | Authorized users with specific permissions can bypass retention |
| Compliance | Protected objects cannot be deleted or have retention shortened during the retention period, including by the account root user |

Object Lock must be configured according to the bucket's requirements and retention strategy. Consider the implications before enabling compliance mode because retained objects cannot be removed before the retention period expires.

### KMS encryption

When using SSE-KMS:

- Use a dedicated customer-managed KMS key where appropriate.
- Restrict key administration and usage permissions.
- Allow CloudTrail to use the key as required by its delivery configuration.
- Monitor KMS key policy changes.
- Plan key retention and rotation carefully.
- Avoid disabling or deleting a key while audit logs still depend on it.

An inaccessible encryption key can make retained audit logs unreadable.

## Multi-Account and Multi-Region Auditing

Production systems commonly use separate AWS accounts for development, staging, production, security, and shared services.

A centralized audit architecture makes investigation and compliance easier.

### Recommended architecture

```mermaid
flowchart TD
    A[Development Account] --> T[Organization Trail]
    B[Staging Account] --> T
    C[Production Account] --> T

    T --> S[Central Audit S3 Bucket]
    T --> L[Central CloudWatch Logs]

    S --> ATHENA[Amazon Athena]
    L --> SEC[Security Monitoring]

    ATHENA --> TEAM[Security and Compliance Team]
    SEC --> TEAM
```

### Organization trail considerations

An organization trail can collect CloudTrail events across accounts in an AWS Organization.

Benefits include:

- Centralized audit collection.
- Consistent event recording.
- Reduced dependence on account-by-account configuration.
- Easier security investigations.
- Centralized retention and access controls.

Production implementation considerations:

- Create and manage the trail from the appropriate management or delegated administrator account.
- Configure organization-level permissions.
- Protect the central audit bucket from member-account modification.
- Ensure all required Regions are covered.
- Monitor trail delivery failures.
- Restrict access to centralized audit data.
- Document account onboarding and removal procedures.

A centralized trail should not be the only security control. Protect the management account and audit configuration using separate administrative controls.

## Retention and Disaster Recovery

CloudTrail Event History provides a limited recent management event lookup window. Long-term retention requires a trail or CloudTrail Lake event data store with an appropriate retention configuration.

For S3-based audit storage, define retention based on:

- Regulatory requirements.
- Internal security policies.
- Incident investigation windows.
- Legal hold requirements.
- Storage cost.
- Recovery objectives.

### Retention strategy

| Storage tier | Typical use |
|---|---|
| S3 Standard | Recent audit logs requiring frequent access |
| S3 Standard-IA | Older audit logs with occasional access |
| S3 Glacier storage classes | Long-term audit retention with less frequent access |
| S3 Object Lock | Retention enforcement and tamper resistance |

Lifecycle transitions should be tested against retrieval requirements. Archived logs may require restoration before they can be queried.

### Disaster recovery considerations

- Keep audit storage in a dedicated account.
- Consider cross-Region replication for critical audit records.
- Protect replication permissions and destination bucket policies.
- Ensure encryption keys are available in the recovery Region.
- Test retrieval and query procedures.
- Preserve CloudTrail digest files alongside log files.
- Document how to investigate events if the primary Region is unavailable.

Cross-Region replication and retention controls should be designed together. Replication alone does not guarantee that the destination provides the same immutability or access controls as the source.

## Infrastructure as Code with Terraform

CloudTrail configuration should be managed through Infrastructure as Code.

The following example creates a multi-Region trail with management event logging, S3 delivery, and log file validation.

It assumes the audit bucket and required bucket policy already exist.

### CloudTrail trail

```hcl
resource "aws_cloudtrail" "production_audit" {
  name                          = "production-audit-trail"
  s3_bucket_name                = aws_s3_bucket.cloudtrail_logs.id
  is_multi_region_trail         = true
  include_global_service_events = true
  enable_logging                = true
  enable_log_file_validation    = true

  event_selector {
    read_write_type           = "All"
    include_management_events = true
  }

  tags = {
    Environment = "production"
    Purpose     = "security-auditing"
    ManagedBy   = "terraform"
  }
}
```

### Audit bucket

```hcl
resource "aws_s3_bucket" "cloudtrail_logs" {
  bucket = "company-production-cloudtrail-logs"

  tags = {
    Environment = "production"
    Purpose     = "cloudtrail-audit-storage"
  }
}

resource "aws_s3_bucket_versioning" "cloudtrail_logs" {
  bucket = aws_s3_bucket.cloudtrail_logs.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "cloudtrail_logs" {
  bucket = aws_s3_bucket.cloudtrail_logs.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "cloudtrail_logs" {
  bucket = aws_s3_bucket.cloudtrail_logs.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### Audit bucket policy

```hcl
data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

data "aws_iam_policy_document" "cloudtrail_bucket" {
  statement {
    sid    = "AWSCloudTrailAclCheck"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }

    actions = [
      "s3:GetBucketAcl"
    ]

    resources = [
      aws_s3_bucket.cloudtrail_logs.arn
    ]

    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"

      values = [
        "arn:aws:cloudtrail:${data.aws_region.current.name}:${data.aws_caller_identity.current.account_id}:trail/production-audit-trail"
      ]
    }
  }

  statement {
    sid    = "AWSCloudTrailWrite"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }

    actions = [
      "s3:PutObject"
    ]

    resources = [
      "${aws_s3_bucket.cloudtrail_logs.arn}/AWSLogs/${data.aws_caller_identity.current.account_id}/*"
    ]

    condition {
      test     = "StringEquals"
      variable = "s3:x-amz-acl"

      values = [
        "bucket-owner-full-control"
      ]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"

      values = [
        "arn:aws:cloudtrail:${data.aws_region.current.name}:${data.aws_caller_identity.current.account_id}:trail/production-audit-trail"
      ]
    }
  }
}

resource "aws_s3_bucket_policy" "cloudtrail_logs" {
  bucket = aws_s3_bucket.cloudtrail_logs.id
  policy = data.aws_iam_policy_document.cloudtrail_bucket.json
}
```

### Terraform deployment considerations

- Ensure the S3 bucket policy exists before enabling trail delivery.
- Keep the trail name and bucket policy source ARN consistent.
- Use a separate audit account for centralized environments.
- Restrict modification and deletion permissions.
- Configure retention and lifecycle policies explicitly.
- Pin and manage Terraform provider versions.
- Validate the trail after deployment.
- Monitor delivery status and audit storage access.

For multi-account organization trails, the bucket policy and resource configuration must account for organization-level delivery and account path structure. The single-account example above is not a complete organization-trail configuration.

## Operational Troubleshooting

### CloudTrail logs are not appearing in S3

Possible causes:

- Trail logging is disabled.
- S3 bucket policy is incorrect.
- CloudTrail cannot validate the destination bucket.
- KMS key policy prevents encryption.
- The wrong Region or account is being inspected.
- Delivery has not yet occurred.

Investigate:

```bash
aws cloudtrail get-trail-status \
  --name production-audit-trail \
  --region ap-south-1
```

Review:

- `IsLogging`.
- `LatestDeliveryTime`.
- `LatestDeliveryError`.
- `LatestNotificationError`.
- `LatestDigestDeliveryTime`.
- `LatestDigestDeliveryError`.

Correct the underlying permissions or configuration and verify that delivery resumes.

### SQS API activity is missing

Possible causes:

- The operation is not supported or recorded as the expected CloudTrail event.
- The wrong account or Region is being queried.
- Event selectors exclude the required event category.
- The event falls outside Event History's available period.
- The API call was made through another account or service identity.
- The event has not yet been delivered to the destination.

Verify the operation's CloudTrail support before assuming that an absent event indicates no activity.

### Unexpected queue configuration change

Investigation procedure:

1. Locate the `SetQueueAttributes` event.
2. Identify the principal and assumed-role session.
3. Review source IP and user agent.
4. Inspect recorded request parameters.
5. Correlate the event with CI/CD execution history.
6. Compare the resulting configuration with the approved infrastructure definition.
7. Restore the intended configuration through the approved deployment process.
8. Review related permission and identity activity.
9. Document the incident and preserve relevant audit records.

### Audit logs cannot be queried

Possible causes:

- Athena table schema does not match the CloudTrail records.
- S3 location is incorrect.
- Partitions are missing.
- Query results location is inaccessible.
- Encryption key permissions are insufficient.
- Archived objects require restoration.

Validate the table location, schema, partition configuration, and S3/KMS permissions before changing the underlying audit records.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Assuming CloudTrail records every SQS message operation | SQS message APIs are not a general-purpose CloudTrail data-event audit source | Implement application-level message auditing |
| Relying only on Event History | Event History has limited retention | Deliver trail logs to protected long-term storage |
| Enabling only write management events | Read operations may be important during investigations | Evaluate whether all management events are required |
| Using a public or broadly accessible audit bucket | Exposes sensitive operational information | Enforce Block Public Access and restrictive policies |
| Allowing application roles to delete audit logs | Compromises audit integrity | Separate audit administration from application permissions |
| Ignoring CloudTrail delivery status | Creates gaps in audit evidence | Monitor trail status and delivery errors |
| Treating every configuration change as malicious | Produces false positives | Correlate identity, deployment history, and approved changes |
| Ignoring assumed-role attribution | May misidentify the original actor | Correlate role sessions with STS and identity-provider records |
| Using incomplete Athena schemas | Causes missing fields or failed queries | Use a schema matching actual CloudTrail records |
| Assuming log validation prevents all tampering | Validation does not guarantee event completeness or prevent all administrative changes | Combine validation with restricted storage and retention controls |
| Storing message payloads in audit logs | Can expose sensitive customer or business data | Store minimal metadata and protected references |
| Using CloudTrail as an application audit system | Does not establish business processing outcomes | Maintain application-level audit events |

## Production Readiness Checklist

Before relying on CloudTrail for SQS auditing, verify the following:

- [ ] CloudTrail management events are enabled.
- [ ] Required AWS Regions are covered.
- [ ] SQS management operations are included in the audit scope.
- [ ] Trail delivery to S3 is configured.
- [ ] S3 Block Public Access is enabled.
- [ ] Audit storage encryption is configured.
- [ ] Bucket versioning is enabled where required.
- [ ] Log file integrity validation is enabled.
- [ ] Audit retention and lifecycle policies are documented.
- [ ] CloudTrail delivery errors are monitored.
- [ ] IAM permissions follow least privilege.
- [ ] Audit storage administration is separated from application administration.
- [ ] Sensitive SQS configuration changes can be investigated.
- [ ] Athena or another analysis workflow is available for historical queries.
- [ ] Application-level message auditing is implemented where required.
- [ ] CI/CD activity can be correlated with CloudTrail events.
- [ ] Centralized multi-account auditing is configured where applicable.
- [ ] Audit retrieval and disaster recovery procedures have been tested.

## Key Takeaways

- CloudTrail records supported SQS management API activity, providing evidence of queue creation, deletion, configuration changes, and permission updates.
- Do not assume CloudTrail provides message-level auditing for SQS operations such as `SendMessage`, `ReceiveMessage`, and `DeleteMessage`; implement application-level audit events for business workflows.
- Use multi-Region trails and protected S3 storage for durable audit retention, and enable log file integrity validation where audit integrity is required.
- Investigate events using identity information, assumed-role sessions, source IPs, request parameters, and correlated CI/CD records.
- Combine CloudTrail with CloudWatch, Athena, IAM controls, and application logging to build an effective production auditing strategy.