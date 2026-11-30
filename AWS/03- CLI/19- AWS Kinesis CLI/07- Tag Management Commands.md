# 07- Tag Management Commands

## Overview

Amazon Kinesis Data Streams supports resource tagging to organize streams and registered consumers, manage access through tag-based IAM policies, allocate costs, and integrate resources with operational governance systems.

Tags are key-value metadata associated with AWS resources. They do not change stream processing behavior, shard topology, retention, or throughput. Their primary purpose is resource classification and lifecycle management.

Tag management is particularly useful in environments where multiple teams operate Kinesis streams across development, staging, and production accounts.

Typical use cases include:

- Identifying the owning team or application.
- Classifying resources by environment and business domain.
- Allocating AWS costs to departments or services.
- Enforcing access policies using resource tags.
- Automating inventory, compliance, and cleanup workflows.
- Supporting infrastructure governance across multiple AWS accounts.

This document covers AWS CLI commands for managing Kinesis Data Streams tags, including listing, adding, updating, removing, and auditing tags.

## Tagging Model

Kinesis Data Streams supports tags on stream resources and registered stream consumers.

A tag consists of:

| Attribute | Description |
|---|---|
| Key | Identifier for the tag, such as `Environment` |
| Value | Metadata associated with the key, such as `Production` |
| Resource ARN | ARN of the Kinesis resource receiving the tag |

Example:

```text
Environment = Production
Application = payment-processing
Owner = platform-engineering
CostCenter = engineering
ManagedBy = terraform
```

Tags are regional resource metadata. A stream in one AWS Region does not automatically inherit tags from a similarly named stream in another Region.

### Recommended Tagging Strategy

Use a consistent naming convention across infrastructure resources.

| Tag | Example | Purpose |
|---|---|---|
| `Environment` | `Production` | Environment classification |
| `Application` | `payment-processing` | Application ownership |
| `Owner` | `platform-engineering` | Responsible team |
| `CostCenter` | `CC-1001` | Cost allocation |
| `ManagedBy` | `terraform` | Infrastructure ownership |
| `DataClassification` | `confidential` | Data governance |
| `BusinessUnit` | `finance` | Organizational classification |

Use stable, machine-readable values. Avoid embedding secrets, credentials, customer information, or sensitive operational details in tag values.

## Resource ARN Discovery

Most Kinesis tagging operations require the resource ARN rather than its stream name.

Retrieve the stream ARN using `describe-stream-summary`:

```bash
aws kinesis describe-stream-summary \
    --stream-name payment-events \
    --region ap-south-1 \
    --query 'StreamDescriptionSummary.StreamARN' \
    --output text
```

Example output:

```text
arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events
```

Store the ARN in a shell variable:

```bash
STREAM_NAME="payment-events"
AWS_REGION="ap-south-1"

STREAM_ARN=$(aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --region "$AWS_REGION" \
    --query 'StreamDescriptionSummary.StreamARN' \
    --output text)

echo "$STREAM_ARN"
```

Using the ARN avoids repeatedly resolving the stream name during automation.

## List Tags

### ListTagsForStream

`list-tags-for-stream` retrieves tags associated with a Kinesis stream.

```bash
aws kinesis list-tags-for-stream \
    --stream-name payment-events \
    --region ap-south-1
```

Example output:

```json
{
    "Tags": [
        {
            "Key": "Environment",
            "Value": "Production"
        },
        {
            "Key": "Application",
            "Value": "payment-processing"
        },
        {
            "Key": "Owner",
            "Value": "platform-engineering"
        }
    ],
    "HasMoreTags": false
}
```

### Using a Stream ARN

The command can also identify the stream using its ARN.

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1
```

Use the ARN form when the resource identifier is already available from infrastructure discovery or deployment outputs.

### Paginated Tag Retrieval

The API returns a limited number of tags per response. The response includes `HasMoreTags` when additional tags exist.

Use the AWS CLI paginator to retrieve all available tags:

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1 \
    --no-cli-pager
```

The AWS CLI automatically handles pagination unless pagination is disabled or constrained through pagination options.

For scripts, prefer the CLI paginator or an SDK paginator instead of assuming a single API response contains every tag.

### Filter Specific Tags

Use JMESPath to inspect selected tag values.

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1 \
    --query "Tags[?Key=='Environment']"
```

Retrieve only tag keys:

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1 \
    --query 'Tags[].Key' \
    --output text
```

Retrieve tags as a key-value map:

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1 \
    --query 'Tags[].{Key:Key,Value:Value}' \
    --output table
```

## Add or Update Tags

### AddTagsToStream

`add-tags-to-stream` adds tags to an existing stream.

If a supplied key already exists, its value is updated.

```bash
aws kinesis add-tags-to-stream \
    --stream-arn "$STREAM_ARN" \
    --tags \
        Environment=Production \
        Application=payment-processing \
        Owner=platform-engineering \
    --region ap-south-1
```

The operation does not replace unrelated existing tags.

For example, if the stream already contains:

```text
Environment = Staging
Owner = platform-engineering
```

Applying:

```text
Environment = Production
Application = payment-processing
```

results in:

```text
Environment = Production
Owner = platform-engineering
Application = payment-processing
```

### Update an Existing Tag

Use the same command to update an existing key.

```bash
aws kinesis add-tags-to-stream \
    --stream-arn "$STREAM_ARN" \
    --tags Environment=Production \
    --region ap-south-1
```

The existing `Environment` value is replaced.

### Use JSON Input

For automation, JSON input is easier to maintain than long command-line tag lists.

Create `stream-tags.json`:

```json
{
    "Environment": "Production",
    "Application": "payment-processing",
    "Owner": "platform-engineering",
    "CostCenter": "CC-1001",
    "ManagedBy": "terraform"
}
```

Apply the tags:

```bash
aws kinesis add-tags-to-stream \
    --stream-arn "$STREAM_ARN" \
    --tags file://stream-tags.json \
    --region ap-south-1
```

JSON input is useful when tags are generated from deployment configuration or shared across multiple infrastructure resources.

### Tag Limits and Validation

Kinesis tagging APIs enforce service-specific tag limits and validation rules. Validate the current service quota and supported key/value constraints before deploying large tag sets.

General tagging practices:

- Use non-empty, consistent tag keys.
- Avoid duplicate keys in generated input.
- Keep values within AWS service limits.
- Use predictable casing.
- Avoid storing sensitive information.
- Validate tags before applying them to production resources.

## Remove Tags

### RemoveTagsFromStream

`remove-tags-from-stream` removes one or more tags from a stream.

```bash
aws kinesis remove-tags-from-stream \
    --stream-arn "$STREAM_ARN" \
    --tag-keys Owner CostCenter \
    --region ap-south-1
```

Only the specified keys are removed. Other tags remain unchanged.

### Remove a Single Tag

```bash
aws kinesis remove-tags-from-stream \
    --stream-arn "$STREAM_ARN" \
    --tag-keys Environment \
    --region ap-south-1
```

### Verify Tag Removal

```bash
aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1
```

Tag removal is a metadata operation. It does not delete the stream or affect its records, shards, consumers, or retention configuration.

Be careful when removing tags used by IAM conditions, cost allocation, automation, or compliance policies. Removing a required tag can change access behavior or make a resource invisible to governance automation.

## Tag Registered Stream Consumers

Kinesis Data Streams supports registered consumers for enhanced fan-out.

A registered consumer has its own resource ARN and can be tagged independently of its parent stream.

### Retrieve Consumer ARN

List registered consumers:

```bash
aws kinesis list-stream-consumers \
    --stream-arn "$STREAM_ARN" \
    --region ap-south-1
```

Example response:

```json
{
    "Consumers": [
        {
            "ConsumerName": "payment-analytics",
            "ConsumerARN": "arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events/consumer/payment-analytics:1732000000",
            "ConsumerStatus": "ACTIVE"
        }
    ]
}
```

Store the consumer ARN:

```bash
CONSUMER_ARN="arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events/consumer/payment-analytics:1732000000"
```

### List Consumer Tags

```bash
aws kinesis list-tags-for-stream-consumer \
    --consumer-arn "$CONSUMER_ARN" \
    --region ap-south-1
```

### Add or Update Consumer Tags

```bash
aws kinesis add-tags-to-stream-consumer \
    --consumer-arn "$CONSUMER_ARN" \
    --tags \
        Environment=Production \
        Application=payment-analytics \
        Owner=data-platform \
    --region ap-south-1
```

### Remove Consumer Tags

```bash
aws kinesis remove-tags-from-stream-consumer \
    --consumer-arn "$CONSUMER_ARN" \
    --tag-keys Owner \
    --region ap-south-1
```

Consumer tags and stream tags have separate resource scopes. Updating a stream's tags does not automatically update its registered consumers.

## Tag-Based IAM Access Control

Tags can be used with IAM condition keys to enforce resource governance.

This is useful when teams share an AWS account but should only manage resources belonging to their application or environment.

### Restrict Access Using Resource Tags

The `aws:ResourceTag` condition key allows IAM policies to evaluate tags on supported resources.

Example policy allowing stream description and record-reading operations only when the stream has an approved application tag:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadPaymentStreams",
            "Effect": "Allow",
            "Action": [
                "kinesis:DescribeStream",
                "kinesis:DescribeStreamSummary",
                "kinesis:GetRecords",
                "kinesis:GetShardIterator",
                "kinesis:ListShards"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:ResourceTag/Application": "payment-processing"
                }
            }
        }
    ]
}
```

Validate resource-level authorization and condition-key support for each action before deploying the policy. Not every Kinesis action supports resource-level permissions or tag conditions.

Avoid assuming that a policy using `Resource: "*"` becomes narrowly scoped merely because it contains a tag condition. Test the policy against the exact API operations and resource types used by the application.

### Restrict Tag Modification

Tag-management permissions should be separated from normal producer and consumer permissions.

Example policy for managing tags on a specific stream:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ManagePaymentStreamTags",
            "Effect": "Allow",
            "Action": [
                "kinesis:AddTagsToStream",
                "kinesis:RemoveTagsFromStream",
                "kinesis:ListTagsForStream"
            ],
            "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events"
        }
    ]
}
```

The tag-management APIs for registered consumers use separate actions and consumer resource ARNs.

### Prevent Unauthorized Tag Changes

A governance policy can deny removal of mandatory tags.

Example:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PreventRemovalOfEnvironmentTag",
            "Effect": "Deny",
            "Action": "kinesis:RemoveTagsFromStream",
            "Resource": "*",
            "Condition": {
                "ForAnyValue:StringEquals": {
                    "aws:TagKeys": [
                        "Environment"
                    ]
                }
            }
        }
    ]
}
```

Validate the condition-key behavior against the applicable Kinesis API and IAM authorization context before enforcing this policy organization-wide.

For stronger governance, combine IAM policies with AWS Organizations service control policies, deployment validation, and infrastructure-as-code controls.

## Automated Tag Management

Manual tagging is manageable for a small number of streams. In larger environments, tag management should be part of the infrastructure deployment process.

### Shell Script for Tag Auditing

The following script retrieves stream tags and checks whether required tags exist.

```bash
#!/usr/bin/env bash

set -euo pipefail

STREAM_NAME="${1:?Usage: ./audit-tags.sh STREAM_NAME}"
AWS_REGION="${AWS_REGION:-ap-south-1}"

REQUIRED_TAGS=(
    "Environment"
    "Application"
    "Owner"
    "CostCenter"
)

STREAM_ARN=$(aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --region "$AWS_REGION" \
    --query 'StreamDescriptionSummary.StreamARN' \
    --output text)

TAGS=$(aws kinesis list-tags-for-stream \
    --stream-arn "$STREAM_ARN" \
    --region "$AWS_REGION" \
    --output json)

MISSING=()

for KEY in "${REQUIRED_TAGS[@]}"; do
    VALUE=$(jq -r --arg key "$KEY" \
        '.Tags[]? | select(.Key == $key) | .Value' \
        <<< "$TAGS")

    if [[ -z "$VALUE" ]]; then
        MISSING+=("$KEY")
    fi
done

if (( ${#MISSING[@]} > 0 )); then
    echo "Missing required tags for $STREAM_NAME:"
    printf ' - %s\n' "${MISSING[@]}"
    exit 1
fi

echo "Tag audit passed for $STREAM_NAME"
```

Run:

```bash
chmod +x audit-tags.sh

./audit-tags.sh payment-events
```

Dependencies:

- AWS CLI v2
- `jq`
- An AWS identity with permission to describe the stream and list its tags

The script checks tag presence, not organizational correctness. Production governance should also validate allowed values and ownership rules.

### Apply Tags Through a Deployment Script

A deployment script can apply a standard tag set after creating a stream.

```bash
#!/usr/bin/env bash

set -euo pipefail

STREAM_NAME="payment-events"
AWS_REGION="ap-south-1"

STREAM_ARN=$(aws kinesis describe-stream-summary \
    --stream-name "$STREAM_NAME" \
    --region "$AWS_REGION" \
    --query 'StreamDescriptionSummary.StreamARN' \
    --output text)

aws kinesis add-tags-to-stream \
    --stream-arn "$STREAM_ARN" \
    --tags \
        Environment=Production \
        Application=payment-processing \
        Owner=platform-engineering \
        ManagedBy=deployment-pipeline \
    --region "$AWS_REGION"

echo "Tags applied to $STREAM_NAME"
```

For production deployment pipelines, prefer declarative tagging through Terraform, CloudFormation, or CDK when those tools manage the stream. Avoid having multiple independent systems continuously overwrite the same tag set.

## Boto3 Tag Management

Python automation can use the Kinesis client from Boto3.

### Initialize the Client

```python
import boto3

session = boto3.Session(region_name="ap-south-1")

kinesis = session.client("kinesis")
```

In production, use IAM roles or workload identity rather than hardcoded access keys.

### Retrieve Stream Tags

```python
def list_stream_tags(stream_arn: str) -> dict[str, str]:
    paginator = kinesis.get_paginator("list_tags_for_stream")

    tags: dict[str, str] = {}

    for page in paginator.paginate(StreamARN=stream_arn):
        for tag in page.get("Tags", []):
            tags[tag["Key"]] = tag["Value"]

    return tags
```

The paginator handles responses containing multiple pages of tags.

### Add or Update Tags

```python
def add_stream_tags(
    stream_arn: str,
    tags: dict[str, str],
) -> None:
    if not tags:
        raise ValueError("At least one tag is required")

    tag_list = [
        {"Key": key, "Value": value}
        for key, value in tags.items()
    ]

    kinesis.add_tags_to_stream(
        StreamARN=stream_arn,
        Tags=tag_list,
    )
```

Example:

```python
add_stream_tags(
    stream_arn="arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events",
    tags={
        "Environment": "Production",
        "Application": "payment-processing",
        "Owner": "platform-engineering",
    },
)
```

### Remove Tags

```python
def remove_stream_tags(
    stream_arn: str,
    tag_keys: list[str],
) -> None:
    if not tag_keys:
        raise ValueError("At least one tag key is required")

    kinesis.remove_tags_from_stream(
        StreamARN=stream_arn,
        TagKeys=tag_keys,
    )
```

### Validate Required Tags

```python
def validate_required_tags(
    stream_arn: str,
    required_tags: set[str],
) -> None:
    existing_tags = list_stream_tags(stream_arn)

    missing_tags = required_tags - existing_tags.keys()

    if missing_tags:
        raise ValueError(
            f"Missing required tags: {sorted(missing_tags)}"
        )
```

Example:

```python
validate_required_tags(
    stream_arn="arn:aws:kinesis:ap-south-1:123456789012:stream/payment-events",
    required_tags={
        "Environment",
        "Application",
        "Owner",
        "CostCenter",
    },
)
```

These functions can be integrated into deployment validation, internal infrastructure APIs, or scheduled compliance jobs.

## Infrastructure as Code

For resources managed through infrastructure as code, define tags in the resource declaration rather than relying exclusively on post-deployment CLI commands.

### Terraform

Example Kinesis stream:

```hcl
resource "aws_kinesis_stream" "payment_events" {
  name             = "payment-events"
  retention_period = 48
  shard_count      = 2

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  tags = {
    Environment = "Production"
    Application = "payment-processing"
    Owner       = "platform-engineering"
    CostCenter  = "CC-1001"
    ManagedBy   = "terraform"
  }
}
```

Terraform manages the declared tag set as part of the resource lifecycle.

Operational considerations:

- Review plans before applying tag changes.
- Avoid manual changes that create configuration drift.
- Use provider-level default tags where appropriate.
- Keep ownership of shared tags consistent across modules.
- Do not allow deployment scripts and Terraform to compete over the same tag keys.

### AWS CDK

Python CDK example:

```python
from aws_cdk import (
    Stack,
    aws_kinesis as kinesis,
    Tags,
)
from constructs import Construct


class PaymentStreamStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        stream = kinesis.Stream(
            self,
            "PaymentEvents",
            stream_name="payment-events",
            shard_count=2,
            retention_period=None,
        )

        Tags.of(stream).add("Environment", "Production")
        Tags.of(stream).add("Application", "payment-processing")
        Tags.of(stream).add("Owner", "platform-engineering")
        Tags.of(stream).add("ManagedBy", "cdk")
```

The CDK tagging system applies tags during synthesis and deployment according to construct tagging behavior and resource support.

Review the synthesized CloudFormation template to confirm that expected tags are present.

## Monitoring and Governance

Tags are metadata, not a monitoring system. They become useful operationally when combined with AWS governance and reporting services.

| Service | Tag-management use case |
|---|---|
| AWS Cost Explorer | Group and analyze costs using activated cost allocation tags |
| AWS Resource Groups | Organize resources using tag queries |
| AWS Config | Evaluate resource configuration and compliance |
| AWS Organizations | Enforce organization-level governance through policies |
| CloudTrail | Audit tag-management API activity |
| Terraform | Maintain declarative tag configuration |
| AWS CDK | Apply consistent tags during deployment |

### Cost Allocation

Tags can identify the application or team responsible for Kinesis costs.

Example:

```text
Environment = Production
Application = payment-processing
CostCenter = CC-1001
```

After applying tags, activate the relevant user-defined cost allocation tags in the AWS Billing and Cost Management console.

Cost reports may not immediately reflect newly activated tags. Tag activation and billing data processing are separate from the Kinesis tagging API.

### CloudTrail Auditing

Tag changes are administrative API operations and can be audited through CloudTrail management events.

Relevant operations include:

- `AddTagsToStream`
- `RemoveTagsFromStream`
- `ListTagsForStream`
- `AddTagsToStreamConsumer`
- `RemoveTagsFromStreamConsumer`
- `ListTagsForStreamConsumer`

Use CloudTrail event history or a configured trail to investigate unauthorized or unexpected tag changes.

CloudTrail management events record API activity and associated request metadata. They should not be treated as a replacement for a centralized resource inventory or tag-compliance system.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Using a stream name where an ARN is required | API validation failure | Retrieve and use the stream ARN |
| Assuming stream tags apply to consumers | Consumer resources remain unclassified | Tag registered consumers independently |
| Removing mandatory tags | Breaks governance or tag-based access policies | Protect required keys through IAM and deployment controls |
| Assuming one response contains all tags | Incomplete inventory | Use pagination |
| Storing secrets in tag values | Unnecessary exposure through metadata APIs | Store secrets in Secrets Manager or Parameter Store |
| Mixing manual and Terraform tag changes | Configuration drift | Establish one authoritative owner |
| Assuming tags change stream behavior | Incorrect operational expectations | Treat tags strictly as metadata |
| Using inconsistent tag casing | Duplicate or missing classifications | Standardize keys and values |
| Assuming cost tags are immediately available in reports | Incomplete cost attribution | Activate cost allocation tags and allow billing data processing |

## Production Best Practices

- Define a mandatory tag schema before deploying Kinesis resources.
- Apply tags during infrastructure provisioning.
- Use `Application`, `Environment`, `Owner`, and `CostCenter` consistently.
- Keep stream and registered-consumer tagging responsibilities explicit.
- Use IAM policies to restrict who can add, remove, and modify tags.
- Validate tag conditions against the authorization behavior of each Kinesis API action.
- Audit tag compliance periodically using Boto3, AWS Config, or centralized inventory automation.
- Activate cost allocation tags required by finance and engineering teams.
- Use CloudTrail to investigate administrative tag changes.
- Avoid storing sensitive or personally identifiable information in tags.
- Keep infrastructure-as-code configuration as the source of truth.
- Include tag validation in CI/CD pipelines before production deployment.

## CLI Command Reference

| Operation | AWS CLI command |
|---|---|
| Retrieve stream ARN | `aws kinesis describe-stream-summary` |
| List stream tags | `aws kinesis list-tags-for-stream` |
| Add or update stream tags | `aws kinesis add-tags-to-stream` |
| Remove stream tags | `aws kinesis remove-tags-from-stream` |
| List registered consumers | `aws kinesis list-stream-consumers` |
| List consumer tags | `aws kinesis list-tags-for-stream-consumer` |
| Add or update consumer tags | `aws kinesis add-tags-to-stream-consumer` |
| Remove consumer tags | `aws kinesis remove-tags-from-stream-consumer` |

## Operational Checklist

Before deploying or modifying Kinesis tags, verify:

- [ ] The target stream or consumer ARN is correct.
- [ ] The AWS account and Region are correct.
- [ ] Required tags are defined by the organization's tagging standard.
- [ ] Tag keys and values follow the agreed naming convention.
- [ ] No secrets or sensitive information are included.
- [ ] The executing IAM role has only the required tagging permissions.
- [ ] Tag-based IAM conditions have been tested.
- [ ] Terraform or CDK remains the authoritative configuration source.
- [ ] Cost allocation tags are activated where required.
- [ ] CloudTrail auditing is available for administrative changes.
- [ ] Compliance automation detects missing or invalid tags.

## Key Takeaways

- Kinesis tags provide resource metadata for ownership, environment classification, cost allocation, and governance; they do not affect stream processing behavior.
- Use `list-tags-for-stream`, `add-tags-to-stream`, and `remove-tags-from-stream` to manage stream tags, and the corresponding consumer APIs for registered consumers.
- Tag operations should use resource ARNs, account for pagination, and follow consistent key-value conventions.
- IAM tag conditions can support resource-level governance, but action-level resource and condition-key support must be validated.
- Manage production tags declaratively through Terraform or CDK, and combine deployment validation with CloudTrail auditing and compliance automation.