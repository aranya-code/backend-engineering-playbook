# 12- Topic Deletion and Recovery Issues

## Overview

Amazon SNS topics are regional resources that hold configuration for message distribution, subscriptions, access policies, encryption, and delivery behavior. Deleting a topic removes the resource and disrupts every publisher and subscriber that depends on it.

Topic deletion is generally irreversible. SNS does not provide a built-in undelete operation or automatic restoration of a deleted topic with its previous ARN, subscriptions, policies, and configuration.

Recovery therefore depends on infrastructure definitions, backups of configuration, application event replay capabilities, and the ability to recreate dependent resources.

This document covers common deletion scenarios, prevention strategies, recovery procedures, and production considerations for SNS topic lifecycle management.

## Understanding SNS Topic Deletion

An SNS topic is more than a name and ARN. It is a resource with configuration and dependencies.

A topic can have:

- Topic attributes and delivery settings.
- Subscriptions to SQS, Lambda, HTTP/S, email, and other supported endpoints.
- Resource-based access policies.
- Server-side encryption configuration.
- FIFO settings, where applicable.
- Tags.
- Publishers and consumers configured with its ARN.

Deleting the topic removes the SNS resource and its associated topic configuration. Existing subscribers can no longer receive messages through that topic.

### What happens when a topic is deleted?

| Component | Effect of topic deletion |
|---|---|
| Topic ARN | Resource is removed; the ARN cannot be assumed to remain usable |
| Topic attributes | Lost unless separately recorded |
| Subscriptions | Removed with the topic |
| Topic access policy | Removed |
| Topic tags | Removed |
| Encryption configuration | Topic-specific configuration is removed |
| Publisher applications | Publish requests to the deleted topic fail |
| Subscriber applications | Stop receiving new messages from that topic |
| Previously delivered SQS messages | Remain in SQS according to queue retention settings |
| Previously delivered application data | Remains in the destination system |
| SNS delivery logs and CloudTrail records | May remain available according to their respective retention settings |

Deleting an SNS topic does not delete independently managed SQS queues, Lambda functions, databases, or other subscriber resources.

However, the SNS subscriptions connecting those resources to the topic are removed.

### Topic deletion lifecycle

```mermaid
flowchart TD
    A[Active SNS topic] --> B[DeleteTopic API request]
    B --> C{Deletion authorized?}
    C -->|No| D[AccessDenied]
    C -->|Yes| E[Topic deleted]
    E --> F[Subscriptions removed]
    E --> G[Topic policy and attributes removed]
    E --> H[Publish requests fail]
    E --> I[Subscribers stop receiving new messages]
    I --> J[Recreate topic and dependencies]
    J --> K[Restore configuration and subscriptions]
    K --> L[Validate publisher and consumer delivery]
```

The diagram describes the operational impact. The exact timing of dependency visibility and application failures can vary.

## Common Causes of Topic Deletion

Topic deletion can be intentional or accidental.

### Manual deletion

An operator may delete a topic through:

- AWS Management Console.
- AWS CLI.
- SDK calls.
- Automation scripts.
- Infrastructure management tools.

A common operational mistake is deleting a topic while troubleshooting permissions or delivery failures instead of correcting the underlying configuration.

### Terraform resource destruction

Terraform can delete an SNS topic when:

- A resource is removed from configuration.
- A module is removed.
- A workspace is destroyed.
- A resource address changes and state migration is not handled correctly.
- A deployment pipeline applies an unexpected plan.
- A resource replacement is triggered by a configuration change.

Example:

```hcl
resource "aws_sns_topic" "orders" {
  name = "orders-events"
}
```

Removing this resource from the configuration and applying the resulting plan can destroy the topic if Terraform manages it and no lifecycle protection prevents deletion.

### CloudFormation stack deletion

Deleting a CloudFormation stack can delete an SNS topic managed by that stack, depending on its deletion policy.

Without an appropriate retention policy, stack deletion may remove the topic and its configuration.

### Automated cleanup jobs

Scripts that remove unused or temporary resources can accidentally delete production topics when they:

- Use broad resource discovery.
- Match topic names incorrectly.
- Ignore account and region boundaries.
- Do not distinguish production from non-production resources.
- Lack approval requirements.

### Account or environment mistakes

Operators sometimes execute deletion commands using the wrong AWS profile, account, or region.

Always verify the caller identity and target ARN before destructive operations.

```bash
aws sts get-caller-identity
```

Check the active CLI configuration:

```bash
aws configure list
```

Specify the intended region explicitly:

```bash
aws sns list-topics \
    --region ap-south-1
```

## Diagnosing a Deleted or Missing Topic

A missing topic does not always mean it was deleted. It may be an account, region, partition, or configuration mismatch.

Use a structured diagnostic process before attempting recovery.

### Verify account and region

SNS topics are regional resources. A topic created in one region is not automatically available in another.

Check the account:

```bash
aws sts get-caller-identity
```

List topics in the expected region:

```bash
aws sns list-topics \
    --region ap-south-1
```

If the topic is not listed, verify:

- AWS account ID.
- AWS partition.
- Region.
- CLI profile.
- Role or assumed-role identity.
- Topic name and ARN.

### Inspect a known topic ARN

If the topic ARN is available:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --region ap-south-1
```

A deleted or inaccessible topic may result in an error. Interpret the error alongside the caller's permissions and account context rather than assuming deletion immediately.

### Inspect CloudTrail

CloudTrail can help determine whether a topic was deleted and which identity initiated the operation.

Search CloudTrail Event history for:

- Event source: `sns.amazonaws.com`
- Event name: `DeleteTopic`
- Resource name or ARN.
- Event time.
- User identity.
- AWS account and region.

Example AWS CLI lookup:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
        AttributeKey=EventName,AttributeValue=DeleteTopic \
    --region ap-south-1 \
    --max-results 50
```

Filter the returned event records for the affected topic ARN.

CloudTrail Event history provides a limited retention window. For longer investigations, use an appropriately configured trail or CloudTrail Lake event data store.

CloudTrail records help identify the API request and caller, but they do not restore the deleted resource.

### Verify whether the topic is actually missing

Use the following decision process:

```mermaid
flowchart TD
    A[Publisher reports topic unavailable] --> B[Check AWS account and region]
    B --> C[Check caller permissions]
    C --> D[List topics and inspect ARN]
    D --> E{Topic exists?}
    E -->|Yes| F[Investigate IAM and topic configuration]
    E -->|No| G[Search CloudTrail DeleteTopic events]
    G --> H{Deletion confirmed?}
    H -->|Yes| I[Start recovery procedure]
    H -->|No| J[Investigate account, region, ARN, and access]
```

## Can a Deleted SNS Topic Be Recovered?

SNS does not provide a native undelete operation for a deleted topic.

Recovery means creating a new topic and reconstructing its configuration and integrations.

A recreated topic with the same name in the same account and region can have the same ARN structure, but it is a newly created resource. It does not automatically recover the original subscriptions, policies, attributes, messages, or delivery state.

### What can be restored?

| Resource or data | Recovery approach |
|---|---|
| Topic name | Recreate the topic with the same name if available |
| Topic ARN | Recreated topic may have the same ARN structure in the same account and region |
| Topic attributes | Restore from Terraform, CloudFormation, configuration exports, or backups |
| Subscriptions | Recreate each subscription |
| Subscription filter policies | Restore from configuration or deployment definitions |
| Topic access policy | Reapply the resource policy |
| Encryption configuration | Reconfigure the topic's KMS key |
| Tags | Restore from infrastructure definitions or backups |
| Messages published before deletion | Not recoverable from SNS after deletion |
| Messages already delivered to SQS | Retained according to SQS retention and deletion behavior |
| Consumer processing state | Recover from destination systems and application databases |
| Delivery and operational history | Investigate retained CloudTrail, CloudWatch, and application logs |

A recreated topic should be treated as a new messaging resource even when its ARN is identical to the previous ARN.

## Recovery Procedure

A safe recovery process should restore the topic in dependency order and validate delivery before enabling all production publishers.

### Step 1: Confirm the deletion

Collect:

- Original topic ARN.
- AWS account and region.
- Topic name.
- Approximate deletion time.
- Deleting principal.
- Infrastructure deployment history.
- Known publisher and subscriber dependencies.

Inspect CloudTrail and deployment logs before making changes.

### Step 2: Retrieve the original configuration

Use the best available source of truth:

1. Terraform or CloudFormation definitions.
2. Version-controlled infrastructure configuration.
3. Configuration backups.
4. Deployment pipeline artifacts.
5. Operational documentation.
6. CloudTrail and application logs for additional evidence.

Do not rely only on memory or manually reconstructed settings for a production topic.

### Step 3: Recreate the topic

For a standard topic:

```bash
aws sns create-topic \
    --name orders-events \
    --region ap-south-1
```

For a FIFO topic:

```bash
aws sns create-topic \
    --name orders-events.fifo \
    --attributes FifoTopic=true \
    --region ap-south-1
```

The topic type must match the original architecture. FIFO topics have different naming and delivery characteristics from standard topics.

For an encrypted topic, specify the intended KMS key:

```bash
aws sns create-topic \
    --name orders-events \
    --attributes KmsMasterKeyId=alias/orders-sns-key \
    --region ap-south-1
```

Use the correct key ARN or alias and verify that its key policy and IAM permissions support the required publishing and delivery operations.

Capture the returned ARN:

```bash
export TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:orders-events"
```

### Step 4: Restore topic attributes

Inspect the new topic:

```bash
aws sns get-topic-attributes \
    --topic-arn "$TOPIC_ARN"
```

Apply the required attributes using `set-topic-attributes`.

Example:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name DisplayName \
    --attribute-value "Orders Events"
```

Other configuration may include:

- Delivery retry policies.
- HTTP/S delivery status logging.
- Encryption key configuration.
- FIFO settings, where applicable.
- Application-specific topic attributes.

Not all topic attributes are mutable. Some settings are established at topic creation and must be supplied during recreation.

### Step 5: Restore the topic access policy

A topic policy controls which principals can access the topic.

Example policy allowing a specific application role to publish:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersPublisher",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/orders-publisher"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

Apply the policy:

```bash
aws sns set-topic-attributes \
    --topic-arn "$TOPIC_ARN" \
    --attribute-name Policy \
    --attribute-value file://topic-policy.json
```

The policy must be adapted to the actual publisher identities and cross-account requirements. Preserve required service integrations and avoid broad wildcard permissions.

### Step 6: Recreate subscriptions

List the subscriptions for the new topic:

```bash
aws sns list-subscriptions-by-topic \
    --topic-arn "$TOPIC_ARN"
```

A newly created topic will not automatically recover its old subscriptions.

Recreate each subscription using its original protocol and endpoint.

Example SQS subscription:

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol sqs \
    --notification-endpoint "$QUEUE_ARN" \
    --region ap-south-1
```

Example Lambda subscription:

```bash
aws sns subscribe \
    --topic-arn "$TOPIC_ARN" \
    --protocol lambda \
    --notification-endpoint "$LAMBDA_ARN" \
    --region ap-south-1
```

For Lambda subscriptions, ensure the Lambda resource-based policy permits SNS invocation from the recreated topic:

```bash
aws lambda add-permission \
    --function-name orders-event-handler \
    --statement-id AllowOrdersSnsInvoke \
    --action lambda:InvokeFunction \
    --principal sns.amazonaws.com \
    --source-arn "$TOPIC_ARN"
```

For SQS subscriptions, verify that the queue policy allows `sns.amazonaws.com` to call `sqs:SendMessage`, restricted by the recreated topic ARN.

HTTP/S subscriptions may require endpoint confirmation. Do not assume that creating the subscription means the endpoint is confirmed.

### Step 7: Restore subscription-specific configuration

For each subscription, restore relevant settings:

- Filter policy.
- Filter policy scope.
- Raw message delivery.
- Redrive policy.
- Delivery policy, where supported.
- Subscription confirmation state.

Example filter policy:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicy \
    --attribute-value '{"event_type":["order.created","order.updated"]}'
```

Example filter scope:

```bash
aws sns set-subscription-attributes \
    --subscription-arn "$SUBSCRIPTION_ARN" \
    --attribute-name FilterPolicyScope \
    --attribute-value MessageAttributes
```

Reapply subscription attributes only after confirming the subscription ARN and endpoint are correct.

### Step 8: Validate encryption and delivery permissions

If the topic uses a customer-managed KMS key, verify:

- The key exists and is enabled.
- The key is in the correct region.
- The topic references the intended key.
- Required IAM and KMS key policies are configured.
- Cross-account access is correct where applicable.

For encrypted SQS destinations, also validate the SQS queue's KMS configuration independently.

SNS topic encryption and destination encryption are separate authorization boundaries.

### Step 9: Test publishing and delivery

Publish a controlled test event:

```bash
aws sns publish \
    --topic-arn "$TOPIC_ARN" \
    --message '{"event_id":"recovery-test-001","event_type":"recovery.test"}' \
    --region ap-south-1
```

Verify:

- SNS accepts the publish request.
- Each expected subscription exists.
- Filter policies behave as intended.
- SQS receives the message or Lambda is invoked.
- HTTP/S endpoints acknowledge delivery.
- Consumer processing succeeds.
- No unexpected authorization or KMS errors occur.

A successful `Publish` response proves only that SNS accepted the message. It does not prove successful delivery or business processing.

### Step 10: Restore production traffic

After validation:

- Update publisher configuration if the topic ARN changed.
- Restore application environment variables and secrets.
- Re-enable scheduled publishers and event producers.
- Monitor delivery failures and consumer backlogs.
- Confirm that all expected subscriptions are active.
- Reconcile events that may have been missed during the outage.

## Infrastructure-as-Code Recovery

Infrastructure as Code is the preferred mechanism for reconstructing SNS topics consistently.

### Terraform example

```hcl
resource "aws_sns_topic" "orders" {
  name              = "orders-events"
  kms_master_key_id = aws_kms_key.sns.arn

  tags = {
    Environment = "production"
    Service     = "orders"
    ManagedBy   = "terraform"
  }

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_sns_topic_policy" "orders" {
  arn = aws_sns_topic.orders.arn

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowOrdersPublisher"
        Effect = "Allow"
        Principal = {
          AWS = "arn:aws:iam::123456789012:role/orders-publisher"
        }
        Action   = "sns:Publish"
        Resource = aws_sns_topic.orders.arn
      }
    ]
  })
}
```

`prevent_destroy` blocks Terraform plans that would destroy the protected resource. It does not protect against deletion through the AWS Console, CLI, SDKs, CloudFormation, or other tools.

It is a safeguard, not a backup.

### Terraform subscription example

```hcl
resource "aws_sns_topic_subscription" "orders_queue" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.orders.arn

  raw_message_delivery = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_subscription_dlq.arn
  })
}
```

The destination queue policy must independently authorize SNS to send messages from the recreated topic.

For Lambda subscriptions, create the corresponding Lambda permission and subscription resources. Ensure Terraform dependencies are explicit where necessary.

### Protect production topics

Use multiple layers of protection:

- Terraform `prevent_destroy`.
- CloudFormation `DeletionPolicy: Retain` where appropriate.
- IAM policies that restrict `sns:DeleteTopic`.
- Separate production deployment roles.
- Approval gates for destructive infrastructure changes.
- CI/CD plan review and policy checks.
- Resource tags and ownership metadata.
- CloudTrail monitoring for deletion events.

Example IAM deny policy for a protected production topic:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyProductionTopicDeletion",
      "Effect": "Deny",
      "Action": "sns:DeleteTopic",
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  ]
}
```

An explicit deny overrides an allow for the affected principal, subject to the policy's scope and applicable AWS authorization controls. Manage such restrictions carefully so authorized recovery procedures remain possible.

## CloudFormation Deletion Protection

CloudFormation supports deletion policies that control what happens to resources when a stack or resource is removed.

Example:

```yaml
Resources:
  OrdersTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: orders-events
    DeletionPolicy: Retain
```

`DeletionPolicy: Retain` prevents CloudFormation from deleting the physical topic when the stack is deleted or the resource is removed from the template.

It does not prevent an operator from deleting the topic directly through SNS APIs.

For replacement operations, also understand `UpdateReplacePolicy`. A resource replacement can have different lifecycle behavior from stack deletion.

Use both policies where the resource's lifecycle requires retention:

```yaml
Resources:
  OrdersTopic:
    Type: AWS::SNS::Topic
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      TopicName: orders-events
```

Retained resources may become unmanaged by the stack and require explicit import or separate lifecycle management. Document how retained resources are tracked and cleaned up.

## Recovering Terraform State and Drift

Topic deletion can leave Terraform state referencing a resource that no longer exists.

Before modifying state, inspect the current configuration and state:

```bash
terraform state list
```

Inspect the topic:

```bash
terraform state show aws_sns_topic.orders
```

Generate a plan:

```bash
terraform plan
```

If the topic is missing in AWS but remains in Terraform state, Terraform may propose recreating it.

Review the plan carefully before applying it. Confirm that the topic name, region, encryption, policies, and dependent resources match the intended architecture.

Do not remove state entries blindly. `terraform state rm` only removes Terraform's tracking of a resource; it does not recreate or delete the AWS resource.

If a topic was recreated outside Terraform, import it when appropriate:

```bash
terraform import \
    aws_sns_topic.orders \
    arn:aws:sns:ap-south-1:123456789012:orders-events
```

After import, reconcile the configuration and state with a reviewed plan.

Importing a topic does not automatically reconstruct all its subscriptions, policies, or related resources. Manage those resources separately.

## Message Recovery and Event Replay

Recreating a topic restores the messaging infrastructure, not messages that were lost when the topic was deleted.

SNS does not provide a native historical message archive for deleted topics.

Message recovery depends on where event data was persisted before or during the outage.

### Possible recovery sources

| Source | Recovery capability |
|---|---|
| SQS queues | Process messages already delivered and still retained |
| SQS dead-letter queues | Redrive eligible messages after fixing the underlying issue |
| Application database | Reconstruct events from durable business records |
| Transactional outbox | Republish unpublished or uncertain events |
| EventBridge archive | Replay matching archived events when the architecture uses an archive |
| Kinesis or Kafka event log | Replay retained events when configured as an independent event source |
| Application logs | May help investigate events but are not a reliable replay source by themselves |
| CloudTrail | Records API activity, not a complete archive of SNS message payloads |

### Replay architecture

A reliable event replay process should preserve original event IDs.

```mermaid
flowchart TD
    A[Outbox or event archive] --> B[Select recovery window]
    B --> C[Validate event schema]
    C --> D[Preserve original event_id]
    D --> E[Publish to recreated SNS topic]
    E --> F[Subscriber receives event]
    F --> G[Idempotency check]
    G --> H[Apply missing business operation]
```

Before replaying:

- Identify the outage time window.
- Determine which subscribers missed events.
- Exclude events already processed successfully.
- Preserve original event IDs.
- Confirm consumer idempotency.
- Rate-limit replay to avoid overwhelming downstream services.
- Monitor backlog and processing latency.

Replaying every event to every subscriber without checking processing state can create duplicate business operations.

### Selective replay

For a system with multiple subscribers, recovery should be subscriber-aware.

For example, the order service may have processed an event before deletion, while the analytics service missed it.

Replaying the event to every subscriber may cause unnecessary duplicate processing in the order service.

Consider using:

- Subscriber-specific replay topics.
- A dedicated replay workflow.
- Consumer inbox records.
- Event processing checkpoints.
- Durable per-consumer processing state.

The replay mechanism should preserve event identity and distinguish original delivery from operational replay through metadata such as a replay correlation ID.

## Monitoring and Alerting

Monitor topic lifecycle changes and the operational health of dependent services.

### CloudTrail monitoring

Create alerts for destructive SNS operations, particularly:

- `DeleteTopic`
- Unexpected `SetTopicAttributes` changes.
- Unexpected subscription deletion.
- Unauthorized publish attempts after deletion.

CloudTrail EventBridge integration can route matching management events to an alerting workflow.

Example EventBridge pattern:

```json
{
  "source": [
    "aws.sns"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "sns.amazonaws.com"
    ],
    "eventName": [
      "DeleteTopic"
    ]
  }
}
```

Route the event to an operational target such as an SNS alert topic, Lambda function, or incident-management integration.

Protect the alerting path independently so that deleting the affected application topic does not also disable deletion alerts.

### Operational metrics

Monitor:

| Signal | Why it matters |
|---|---|
| SNS publish failures | Detect publishers referencing missing or inaccessible topics |
| SNS delivery failures | Detect broken subscriptions after recreation |
| SQS visible message count | Identify consumer backlog |
| SQS oldest message age | Detect delayed processing |
| Lambda invocation errors | Detect subscriber processing failures |
| Lambda throttles | Detect concurrency or capacity issues |
| HTTP/S delivery failures | Detect endpoint availability or acknowledgment problems |
| Outbox backlog age | Detect events not published during the outage |
| Recovery replay count | Track operational replay activity |

SNS topic deletion does not necessarily produce a dedicated metric that identifies every affected application. Combine CloudTrail events, application errors, delivery logs, and destination metrics.

## Disaster Recovery Planning

Production messaging systems should treat SNS topic configuration as recoverable infrastructure.

### Configuration backup

Maintain version-controlled definitions for:

- Topic names and types.
- Encryption configuration.
- Topic access policies.
- Subscription endpoints.
- Filter policies and scopes.
- Delivery retry policies.
- Subscription DLQs.
- Tags.
- Lambda permissions.
- SQS resource policies.
- KMS key references and authorization requirements.

Do not store KMS key material or credentials in configuration repositories. Store references and manage key access through AWS security controls.

### Recovery objectives

Define recovery objectives for messaging infrastructure.

| Objective | Example requirement |
|---|---|
| RTO | Maximum time to recreate the topic and restore delivery |
| RPO | Maximum acceptable loss of events not durably archived elsewhere |
| Replay window | Maximum period of events that can be reconstructed |
| Subscription recovery | Maximum time to restore all required destinations |
| Validation | Required publish and end-to-end consumer tests |

The actual objectives should reflect business impact and the durability of independent event sources.

### Multi-Region considerations

SNS topics are regional. A topic in one region does not automatically provide a replica in another region.

For multi-Region recovery:

- Deploy equivalent topics in the recovery region.
- Maintain region-specific KMS keys and policies.
- Recreate subscriptions to regional endpoints.
- Keep publisher configuration capable of selecting the active region.
- Use an independent durable event source for replay.
- Test failover and failback procedures.

A second SNS topic alone does not provide message replication or automatic recovery of subscriber state.

## Common Mistakes

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Assuming deleted topics can be undeleted | SNS does not provide a native undelete operation | Recreate the topic and restore configuration |
| Assuming the old ARN restores the old resource | Matching ARN structure does not restore previous state | Treat the recreated topic as a new resource |
| Recreating only the topic | Subscriptions and policies are not automatically restored | Restore all dependencies |
| Assuming SQS queues are deleted with the topic | Destination resources have independent lifecycles | Inspect and reuse existing destination resources |
| Replaying all historical events | Already processed subscribers may repeat side effects | Use event IDs and subscriber-specific replay |
| Relying only on Terraform `prevent_destroy` | It does not protect against direct API deletion | Add IAM restrictions and monitoring |
| Ignoring CloudFormation retention policies | Stack deletion may remove production resources | Configure and test deletion and replacement policies |
| Deleting Terraform state to fix drift | State removal does not restore infrastructure | Reconcile actual resources and state carefully |
| Recreating a FIFO topic as standard | Changes ordering and deduplication semantics | Restore the original topic type |
| Reusing an existing topic name without verification | A different resource may already occupy the name | Verify account, region, ownership, and configuration |
| Assuming publish success proves recovery | SNS acceptance does not prove subscriber processing | Run end-to-end validation |
| Using application logs as the only event archive | Logs may be incomplete or unsuitable for replay | Maintain a durable event source or outbox |

## Production Recovery Checklist

Use this checklist during an SNS topic deletion incident.

- [ ] Confirm the AWS account, region, and original topic ARN.
- [ ] Identify the deletion time and principal through CloudTrail.
- [ ] Check whether the topic is actually missing or merely inaccessible.
- [ ] Identify all publishers and subscribers.
- [ ] Retrieve the original topic and subscription configuration.
- [ ] Recreate the topic with the correct standard or FIFO type.
- [ ] Restore encryption, topic policy, attributes, and tags.
- [ ] Recreate subscriptions and destination permissions.
- [ ] Restore filter policies, delivery settings, and DLQ configuration.
- [ ] Validate SQS, Lambda, HTTP/S, and KMS integrations.
- [ ] Publish a controlled test event.
- [ ] Verify end-to-end consumer processing.
- [ ] Identify events missed during the outage.
- [ ] Replay only required events using original event IDs.
- [ ] Monitor publisher errors, delivery failures, and consumer backlogs.
- [ ] Add deletion safeguards and verify recovery documentation.

## Key Takeaways

- SNS topic deletion is not reversible through a native undelete operation; recovery requires recreating the topic and its configuration.
- Recreating a topic does not restore subscriptions, policies, attributes, or previously published messages.
- Use Terraform, CloudFormation retention policies, IAM restrictions, and CloudTrail monitoring to reduce accidental deletion risk.
- Recover missed events from durable sources such as transactional outboxes, SQS queues, or event archives, preserving original event IDs.
- Validate the complete publisher-to-consumer path before restoring production traffic or initiating event replay.