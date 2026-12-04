# 07- Security and Infrastructure Best Practices

## Overview

Amazon Kinesis Data Streams is a managed event-streaming service used to transport application events between producers and consumers. Because streams frequently carry business-critical and potentially sensitive data, security and infrastructure design must address the entire event lifecycle.

A production Kinesis architecture should protect:

- Producer access and record publishing.
- Consumer access and event retrieval.
- Data in transit and at rest.
- Stream configuration and infrastructure changes.
- KMS encryption keys and permissions.
- Network connectivity between applications and AWS.
- Consumer coordination and checkpoint storage.
- Monitoring, auditing, and operational recovery.

Security should be implemented through multiple independent controls rather than relying on IAM permissions alone.

## Design a Secure Kinesis Architecture

A typical production architecture separates producers, streams, consumers, and operational infrastructure.

```mermaid
flowchart TD
    A[Backend Applications] --> B[Producer IAM Role]
    B --> C[Kinesis Data Stream]

    C --> D[Consumer IAM Role]
    D --> E[Consumer Applications]

    C --> F[AWS KMS]
    C --> G[CloudWatch]
    H[CloudTrail] --> I[Security Audit]

    J[Infrastructure Deployment Role] --> K[Infrastructure as Code]
    K --> C
    K --> F

    E --> L[PostgreSQL / Redis / Downstream Services]
```

Each component should have a clearly defined security boundary.

Recommended separation:

| Component | Responsibility | Security boundary |
|---|---|---|
| Producer | Publish application events | Write-only stream permissions where possible |
| Kinesis stream | Store and distribute records | Encryption, retention, and resource configuration |
| Consumer | Retrieve and process records | Read-only permissions where possible |
| KMS key | Encrypt and decrypt stream data | Restricted key policies and IAM permissions |
| CloudWatch | Monitor stream and application health | Restricted monitoring permissions |
| CloudTrail | Record supported AWS API activity | Protected audit storage |
| Deployment pipeline | Provision and update infrastructure | Dedicated deployment role |

Avoid using one IAM role for every component. Separate roles reduce the impact of compromised credentials and make access auditing easier.

## Apply Least-Privilege IAM Permissions

IAM controls which AWS principals can perform operations on Kinesis resources.

A producer generally needs permission to publish records, while a consumer needs permission to retrieve records.

Infrastructure deployment roles require a different set of permissions.

### Producer Permissions

A producer using `PutRecord` and `PutRecords` can use a policy similar to:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishApplicationEvents",
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/application-events"
    }
  ]
}
```

This policy restricts publishing access to one stream.

Avoid granting producer applications unnecessary permissions such as:

- `kinesis:DeleteStream`
- `kinesis:UpdateShardCount`
- `kinesis:IncreaseStreamRetentionPeriod`
- `kinesis:DecreaseStreamRetentionPeriod`
- `kinesis:DescribeStreamSummary`

Grant additional permissions only when the application genuinely requires them.

### Consumer Permissions

A consumer using the `GetRecords` API requires read-related permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationEvents",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/application-events"
    }
  ]
}
```

Additional permissions may be necessary depending on the consumer implementation.

For example:

- Enhanced fan-out consumers require consumer registration and subscription permissions.
- KCL applications require permissions for their coordination store, commonly DynamoDB.
- Lambda event source mappings require permissions appropriate to the event source mapping and execution model.
- Monitoring agents require relevant CloudWatch permissions.

Do not assume that every consumer uses the same permission set.

### Infrastructure Deployment Permissions

Infrastructure deployment roles may need permissions to:

- Create and delete streams.
- Update stream configuration.
- Configure retention.
- Manage encryption settings.
- Configure tags.
- Manage KMS policies and grants.
- Configure monitoring resources.

Separate deployment permissions from application runtime permissions.

A compromised producer should not automatically be able to delete the stream or modify its encryption configuration.

## Use IAM Roles Instead of Long-Lived Credentials

Applications running on AWS should obtain temporary credentials through IAM roles.

Avoid storing long-lived AWS access keys in:

- Django settings files.
- FastAPI environment files.
- Docker images.
- Kubernetes manifests.
- Git repositories.
- CI/CD workflow definitions.

### EC2 and ECS

For EC2 applications, use an instance profile.

For ECS applications, use task roles.

The AWS SDK can retrieve temporary credentials automatically through the standard credential provider chain.

### EKS

For Kubernetes workloads running on Amazon EKS, use an appropriate workload identity mechanism such as:

- EKS Pod Identity.
- IAM Roles for Service Accounts (IRSA).

Assign permissions to the specific application workload rather than giving every pod access to the same node role.

### Python Boto3 Example

```python
import boto3
from botocore.config import Config


kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 4,
        },
    ),
)

response = kinesis.put_record(
    StreamName="application-events",
    Data=b'{"event_id":"evt-123","event_type":"order.created"}',
    PartitionKey="order-123",
)
```

No credentials are hardcoded.

In production, the SDK obtains credentials from the workload's configured identity mechanism.

For local development, use an appropriate local AWS profile or another approved credential provider.

## Encrypt Data at Rest with AWS KMS

Kinesis Data Streams supports server-side encryption using AWS KMS.

Encryption protects records stored in the stream.

Kinesis supports:

- AWS-owned keys.
- AWS-managed KMS keys.
- Customer-managed KMS keys.

Customer-managed keys provide greater control over key policies, grants, rotation, and administrative access.

### Encryption Architecture

```mermaid
sequenceDiagram
    participant P as Producer
    participant K as Kinesis
    participant M as AWS KMS
    participant C as Consumer

    P->>K: Publish record
    K->>M: Obtain encryption data key
    M-->>K: Return protected key material
    K->>K: Encrypt and store record

    C->>K: Retrieve record
    K->>M: Request decryption capability
    M-->>K: Authorize decryption
    K-->>C: Return plaintext record
```

Applications interact with Kinesis APIs normally. Kinesis handles the encryption and decryption operations.

### Configure Encryption with AWS CLI

Enable encryption using a customer-managed KMS key:

```bash
aws kinesis start-stream-encryption \
    --stream-name application-events \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/00000000-0000-0000-0000-000000000000
```

Inspect stream encryption configuration:

```bash
aws kinesis describe-stream-summary \
    --stream-name application-events
```

Disable customer-managed encryption when appropriate:

```bash
aws kinesis stop-stream-encryption \
    --stream-name application-events \
    --encryption-type KMS \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/00000000-0000-0000-0000-000000000000
```

Disabling encryption should be an explicitly approved security decision.

### KMS Key Policy Considerations

A customer-managed key policy should:

- Allow the required Kinesis service operations.
- Restrict key administration.
- Avoid broad account-wide permissions.
- Preserve an administrative recovery path.
- Follow least-privilege access.
- Support the intended key rotation policy.

The Kinesis service needs permission to use the key. Applications generally do not need direct KMS decrypt permissions merely because they consume encrypted Kinesis records.

Do not grant application roles broad `kms:Decrypt` access without a specific requirement.

### Encryption Considerations

| Control | Recommendation |
|---|---|
| Encryption at rest | Enable server-side encryption |
| KMS key ownership | Use customer-managed keys when additional control is required |
| Key policy | Restrict administration and usage |
| Key rotation | Enable rotation where supported and appropriate |
| Key deletion | Use a controlled deletion process |
| Key disablement | Monitor because it can disrupt stream operations |
| Audit | Review relevant KMS activity |

KMS key disablement or deletion can make encrypted data inaccessible. Protect key lifecycle operations as carefully as stream deletion.

## Protect Data in Transit

Kinesis API communication should use HTTPS with TLS.

Applications should use AWS SDKs configured with secure transport defaults.

Avoid:

- Disabling certificate validation.
- Using custom HTTP clients without proper TLS verification.
- Sending AWS credentials through insecure endpoints.
- Logging authorization headers.
- Passing sensitive event payloads through untrusted intermediaries.

For Python applications, use supported AWS SDK configurations rather than manually constructing signed requests unless there is a specific integration requirement.

### Network Security

Applications can communicate with Kinesis through public AWS service endpoints or supported private connectivity options.

For workloads running inside a VPC, consider an AWS PrivateLink interface VPC endpoint for Kinesis Data Streams.

This allows private connectivity without requiring the workload to traverse the public internet.

## Use VPC Endpoints for Private Connectivity

A VPC endpoint provides private network access to supported AWS services.

For Kinesis Data Streams, use an interface endpoint backed by AWS PrivateLink.

This is useful when:

- Applications run in private subnets.
- Internet egress must be restricted.
- Network traffic should remain on private AWS connectivity.
- Security policies require controlled service access.
- Applications should not require NAT-based internet access for Kinesis communication.

### Network Architecture

```mermaid
flowchart TD
    A[Private Subnet] --> B[Backend Application]
    B --> C[Interface VPC Endpoint]
    C --> D[AWS PrivateLink]
    D --> E[Kinesis Data Streams]

    F[Security Group] --> C
    G[VPC Endpoint Policy] --> C
```

### Configure a Kinesis Interface Endpoint

Example AWS CLI command:

```bash
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-0123456789abcdef0 \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.ap-south-1.kinesis-streams \
    --subnet-ids subnet-0123456789abcdef0 subnet-0abcdef1234567890 \
    --security-group-ids sg-0123456789abcdef0 \
    --private-dns-enabled
```

The endpoint should be deployed in the required Availability Zones.

### Security Group Configuration

The endpoint security group should allow inbound HTTPS traffic from the application security group.

Example Terraform:

```hcl
resource "aws_security_group" "kinesis_endpoint" {
  name        = "kinesis-endpoint-sg"
  description = "Allow application access to Kinesis endpoint"
  vpc_id      = aws_vpc.application.id

  ingress {
    description     = "HTTPS from application workloads"
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    security_groups = [aws_security_group.application.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

The endpoint security group controls network access to the endpoint. IAM policies and endpoint policies separately control which AWS operations are authorized.

### VPC Endpoint Policies

Endpoint policies can restrict which principals and resources are accessible through the endpoint.

They do not replace IAM identity policies or Kinesis resource-level authorization.

Use endpoint policies as an additional restriction layer.

## Configure Stream Resource Policies

Kinesis Data Streams supports resource-based policies for supported cross-account access scenarios.

These policies allow administrators to grant access to principals in other AWS accounts.

Use resource policies when applications in different AWS accounts need to interact with a shared stream.

### Cross-Account Access

Example architecture:

```mermaid
flowchart LR
    A[AWS Account A] --> B[Producer Application]
    B --> C[Kinesis Stream in Account B]

    D[AWS Account B] --> C
    E[Consumer Role in Account C] --> C
```

A resource policy can grant a specific external role permission to publish records.

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::210987654321:role/application-producer"
      },
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:123456789012:stream/application-events"
    }
  ]
}
```

The external role may also need an identity policy allowing the same operations.

Cross-account access should be explicit and limited to approved accounts and roles.

Avoid wildcard principals unless the access requirement specifically justifies them and compensating restrictions are in place.

## Protect Stream Configuration

Stream configuration is part of the security boundary.

Unauthorized changes can affect availability, data retention, throughput, encryption, and operational recovery.

Restrict permissions for:

- Stream deletion.
- Retention changes.
- Shard scaling.
- Encryption configuration.
- Consumer registration and deletion.
- Resource policy updates.
- Tag modification where tags drive access or governance controls.

### Protect Critical Resources

For critical production streams, consider deletion protection and infrastructure-level safeguards where supported by the selected deployment method.

Also use:

- IAM restrictions on destructive operations.
- CI/CD approval gates.
- Terraform state protection.
- Resource tagging.
- Change reviews.
- CloudTrail auditing.
- Backup and archival procedures.

Do not rely on a single protection mechanism.

## Manage Infrastructure with Terraform

Infrastructure as Code makes Kinesis configuration repeatable and reviewable.

A production stream definition should explicitly configure:

- Stream mode.
- Retention.
- Encryption.
- Tags.
- Relevant consumers.
- Monitoring and alarms.
- Supporting IAM roles.
- VPC endpoints where required.

### Example Terraform Configuration

```hcl
resource "aws_kms_key" "kinesis" {
  description             = "Encryption key for application events"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  tags = {
    Environment = "production"
    Application = "event-processing"
  }
}

resource "aws_kinesis_stream" "application_events" {
  name             = "application-events"
  retention_period = 168

  stream_mode_details {
    stream_mode = "ON_DEMAND"
  }

  encryption_type = "KMS"
  kms_key_id      = aws_kms_key.kinesis.arn

  tags = {
    Environment = "production"
    Application = "event-processing"
    ManagedBy   = "Terraform"
  }

  lifecycle {
    prevent_destroy = true
  }
}
```

The `prevent_destroy` lifecycle rule protects against Terraform planning a resource deletion through normal lifecycle operations.

It is not an absolute AWS-side deletion lock. IAM controls and deployment safeguards are still required.

### Terraform State Security

Terraform state may contain sensitive configuration and infrastructure metadata.

Protect it using:

- Encrypted remote state storage.
- Restricted access.
- State locking where supported by the backend.
- Versioning and recovery procedures.
- Separate state for production and non-production environments.
- Restricted CI/CD credentials.

Never commit production state files or AWS credentials to Git.

## Implement Infrastructure Separation

Separate development, staging, and production resources.

A production Kinesis stream should not be shared casually with development applications.

Recommended environment separation:

```text
AWS Organization
    |
    +-- Development Account
    |      |
    |      +-- application-events-dev
    |
    +-- Staging Account
    |      |
    |      +-- application-events-staging
    |
    +-- Production Account
           |
           +-- application-events-prod
```

Separate AWS accounts provide stronger isolation than relying only on resource naming conventions.

For organizations that cannot use separate accounts, use strict IAM boundaries, separate streams, and environment-specific KMS keys.

## Design High Availability

Kinesis Data Streams is a managed regional service designed for high availability.

Application architecture must still account for producer failures, consumer failures, downstream outages, and regional disruptions.

### Availability Considerations

| Component | Recommendation |
|---|---|
| Producers | Use retry policies and durable event handoff |
| Kinesis stream | Select an appropriate capacity mode and monitor throttling |
| Consumers | Run redundant workers with appropriate shard coordination |
| Checkpoints | Use durable coordination storage |
| Database | Use suitable Multi-AZ or managed high-availability configuration |
| Archive | Maintain an independent S3 archive where required |
| Deployment | Use controlled rollouts and rollback procedures |
| Monitoring | Alert on consumer lag and processing failures |

### Multi-AZ Architecture

Kinesis manages the underlying service infrastructure across Availability Zones within a Region.

Applications should avoid introducing unnecessary single-AZ dependencies.

For example:

- Run consumer workers across multiple Availability Zones.
- Use highly available downstream databases.
- Avoid a single worker host as the only consumer.
- Ensure coordination storage is available during worker recovery.
- Test consumer reassignment after worker failure.

### Cross-Region Disaster Recovery

For workloads requiring regional disaster recovery, evaluate:

- Replication of events to another Region.
- Independent regional streams.
- S3 cross-Region replication for archived data.
- Infrastructure deployment in the recovery Region.
- KMS key availability in the recovery Region.
- Consumer checkpoint recovery.
- DNS and application failover.
- Replay and deduplication behavior.

Kinesis Data Streams should not be assumed to replicate application records automatically across Regions.

Cross-Region recovery requires an explicit architecture and tested operational procedures.

## Design Monitoring and Auditing

Security monitoring should cover both AWS service operations and application behavior.

### CloudWatch Monitoring

Monitor:

| Metric | Purpose |
|---|---|
| `IncomingRecords` | Track event ingestion |
| `IncomingBytes` | Track incoming data volume |
| `WriteProvisionedThroughputExceeded` | Detect write throttling |
| `ReadProvisionedThroughputExceeded` | Detect read throttling |
| `GetRecords.IteratorAgeMilliseconds` | Detect consumer lag |
| `PutRecords.Success` | Monitor successful record publishing |

Metric availability and dimensions depend on the stream configuration and API usage.

Also publish application-level metrics for:

- Producer authentication failures.
- Consumer authorization failures.
- Event processing failures.
- Retry rates.
- Quarantined events.
- Consumer checkpoint age.
- KMS-related errors.
- Archive delivery failures.

### CloudTrail Auditing

CloudTrail records supported AWS API activity for Kinesis and related services.

Use it to investigate administrative and configuration changes such as:

- Stream creation and deletion.
- Stream configuration updates.
- Encryption changes.
- Retention changes.
- Consumer registration changes.
- Resource policy modifications.
- IAM and KMS administrative operations.

Do not assume CloudTrail automatically records every Kinesis record-level data operation such as `PutRecord`, `PutRecords`, or `GetRecords` as an event. Verify the supported event categories and data-event capabilities for the service and required audit use case.

### Audit Architecture

```mermaid
flowchart TD
    A[Kinesis Administration] --> B[CloudTrail]
    C[KMS Operations] --> B
    D[IAM Changes] --> B

    B --> E[CloudTrail S3 Bucket]
    E --> F[Security Analysis]
    F --> G[Alerts and Incident Response]

    H[Application Metrics] --> I[CloudWatch]
    I --> G
```

Protect CloudTrail logs using restricted bucket policies, encryption, retention controls, and appropriate integrity validation.

## Integrate with CI/CD Securely

Infrastructure changes should pass through controlled deployment pipelines.

A production deployment pipeline should:

1. Validate Terraform configuration.
2. Run static security checks.
3. Generate and review an infrastructure plan.
4. Require approval for sensitive production changes.
5. Apply changes using a dedicated deployment role.
6. Verify stream configuration.
7. Validate producer and consumer connectivity.
8. Monitor the deployment for operational regressions.

Example GitHub Actions workflow:

```yaml
name: Kinesis Infrastructure Validation

on:
  pull_request:
    paths:
      - "infrastructure/**"

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Terraform Format
        run: terraform fmt -check -recursive infrastructure/

      - name: Terraform Validate
        working-directory: infrastructure
        run: |
          terraform init -backend=false
          terraform validate
```

This example performs validation only.

A deployment workflow should use short-lived AWS credentials through GitHub Actions OIDC rather than storing long-lived access keys in repository secrets.

Pin third-party actions to reviewed commit SHAs in security-sensitive production workflows.

### Use GitHub Actions OIDC

OIDC allows GitHub Actions to assume an AWS IAM role using short-lived credentials.

The trust policy should restrict:

- GitHub organization.
- Repository.
- Branch or deployment environment.
- Approved workflow context where practical.

Avoid allowing every repository in an organization to assume the same production role.

## Manage Secrets and Sensitive Event Data

Kinesis records may contain sensitive business information.

Security controls should extend beyond stream encryption.

Recommended practices:

- Avoid publishing passwords, API tokens, or private keys.
- Minimize personally identifiable information in event payloads.
- Use references to sensitive objects where appropriate.
- Apply field-level protection when business requirements demand it.
- Restrict access to archived events.
- Avoid logging complete payloads.
- Define retention and deletion policies.
- Protect replay tools and operational access.

For example, instead of publishing a complete customer profile, publish a customer identifier and retrieve authorized details through the appropriate service.

This reduces the amount of sensitive data replicated across event consumers and archives.

## Operational Security Checklist

### IAM and Access Control

- [ ] Use separate producer, consumer, and deployment roles.
- [ ] Apply least-privilege permissions.
- [ ] Avoid wildcard resource access.
- [ ] Use temporary workload credentials.
- [ ] Restrict destructive stream operations.
- [ ] Review cross-account policies.
- [ ] Audit IAM role and policy changes.

### Encryption and Networking

- [ ] Enable encryption at rest.
- [ ] Use customer-managed KMS keys when required.
- [ ] Restrict KMS key administration and usage.
- [ ] Protect key lifecycle operations.
- [ ] Use TLS for service communication.
- [ ] Evaluate VPC interface endpoints.
- [ ] Restrict endpoint security groups and policies.

### Infrastructure

- [ ] Manage streams through Infrastructure as Code.
- [ ] Separate production and non-production environments.
- [ ] Protect Terraform state.
- [ ] Enable deletion safeguards.
- [ ] Review retention and capacity configuration.
- [ ] Tag resources consistently.
- [ ] Use controlled CI/CD deployment roles.

### Monitoring and Recovery

- [ ] Monitor write and read throttling.
- [ ] Monitor consumer lag.
- [ ] Audit administrative changes.
- [ ] Protect CloudTrail logs.
- [ ] Test consumer recovery.
- [ ] Maintain an archival strategy where required.
- [ ] Document cross-Region recovery procedures.
- [ ] Test disaster recovery periodically.

## Common Security and Infrastructure Mistakes

| Mistake | Risk | Recommended approach |
|---|---|---|
| Giving producer roles administrator permissions | Compromised producers can modify infrastructure | Use write-only stream permissions |
| Sharing one IAM role across all workloads | Weak isolation and difficult auditing | Separate workload roles |
| Hardcoding AWS access keys | Credential exposure and difficult rotation | Use IAM roles and temporary credentials |
| Granting broad KMS permissions | Unnecessary access to encrypted data | Restrict key policies and grants |
| Assuming encryption replaces IAM | Unauthorized principals may still access permitted operations | Combine encryption with least-privilege authorization |
| Exposing Kinesis through unnecessary public egress | Expands network exposure | Evaluate PrivateLink endpoints |
| Treating VPC endpoint policies as IAM replacements | Authorization assumptions become incorrect | Use endpoint and IAM policies together |
| Allowing unrestricted stream deletion | Critical event data may become unavailable | Use IAM restrictions and deployment safeguards |
| Ignoring Terraform state security | Infrastructure metadata may be exposed | Encrypt and restrict remote state |
| Assuming CloudTrail records every message operation | Audit coverage may be incomplete | Verify supported event logging capabilities |
| Ignoring KMS key lifecycle | Key disablement can disrupt data access | Monitor and protect key administration |
| Sharing production streams with development workloads | Environment isolation is weakened | Separate accounts and streams |

## Key Takeaways

- Separate producer, consumer, and infrastructure permissions using least-privilege IAM roles and temporary credentials.
- Protect stream data with KMS encryption, TLS, and appropriately restricted network connectivity.
- Use VPC endpoints, resource policies, and security groups as complementary controls rather than substitutes for IAM authorization.
- Manage streams, encryption, monitoring, and access policies through reviewed Infrastructure as Code and controlled CI/CD pipelines.
- Treat auditing, key lifecycle management, high availability, and disaster recovery as ongoing operational responsibilities.