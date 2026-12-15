# 02- KMS Integration with AWS Services

## Overview

AWS Key Management Service (AWS KMS) integrates with AWS services to provide encryption at rest, cryptographic operations, and centralized key governance.

Instead of implementing encryption independently in every application and infrastructure component, teams can configure supported AWS services to use AWS-managed or customer-managed KMS keys.

Common integrations include:

- Amazon S3 object encryption.
- Amazon EBS volume and snapshot encryption.
- Amazon RDS database and snapshot encryption.
- Amazon DynamoDB table encryption.
- Amazon SQS queue and Amazon SNS topic encryption.
- AWS Lambda environment variable encryption.
- AWS Secrets Manager secret encryption.
- Amazon CloudWatch Logs encryption.
- AWS CloudTrail log-file encryption.

The integration model differs across services. Some services use envelope encryption and data keys, some create KMS grants on behalf of resources, and others use KMS as part of a service-specific encryption workflow.

A key design decision is whether to use an AWS-managed key or a customer-managed key. Customer-managed keys provide greater control over key policies, access boundaries, auditing, rotation configuration, and cross-account authorization. They also introduce lifecycle, availability, and operational responsibilities.

## KMS Key Types and Selection

### AWS-Owned Keys

AWS-owned keys are created, managed, and used by AWS services. They are not customer-managed resources in the account, and customers generally cannot inspect or modify their policies.

Use them when the service's default encryption model satisfies the workload's requirements.

### AWS-Managed Keys

AWS-managed keys are created in the customer's account and managed by AWS for a particular service.

They provide a service-specific encryption option without requiring customers to manage the complete key lifecycle.

For example, an S3 bucket can use the AWS-managed `aws/s3` key for SSE-KMS.

### Customer-Managed Keys

Customer-managed keys are created and controlled by the customer.

They support additional governance capabilities:

- Explicit key policies and permissions.
- Separation of key administration from application administration.
- Configurable rotation settings for supported keys.
- CloudTrail visibility into key-management operations.
- Cross-account access where supported by the integrating service.
- More granular restrictions using encryption context and policy conditions.

Use customer-managed keys when organizational security or compliance requirements need these controls.

A customer-managed key is not automatically more secure. An overly permissive key policy, incorrect grants, or accidental key deletion can make the configuration less secure or less reliable than the service-managed alternative.

### Key Type Comparison

| Key type | Customer controls key policy | Customer manages lifecycle | Typical use |
|---|---|---|---|
| AWS-owned | No | No | Default service-managed encryption |
| AWS-managed | Limited | No | Service encryption with AWS-managed governance |
| Customer-managed | Yes | Yes | Custom authorization and key governance |

The exact key options depend on the AWS service. Not every service supports all three key types.

## How AWS Services Use KMS

### Envelope Encryption

Most AWS service integrations use envelope encryption rather than sending complete application payloads to KMS for direct encryption.

Envelope encryption uses two levels of keys:

1. A data encryption key (DEK) encrypts the actual data.
2. A KMS key protects the data encryption key.

The encrypted data and encrypted data key are stored by the integrating service. The plaintext data key is used within the service's trusted execution environment and discarded when no longer required.

```mermaid
sequenceDiagram
    participant App as Application
    participant Svc as AWS Service
    participant KMS as AWS KMS
    participant Store as Encrypted Storage

    App->>Svc: Write data
    Svc->>KMS: GenerateDataKey
    KMS-->>Svc: Plaintext DEK and encrypted DEK
    Svc->>Svc: Encrypt data using plaintext DEK
    Svc->>Store: Store ciphertext and encrypted DEK
    Note over Svc: Discard plaintext DEK

    App->>Svc: Read data
    Svc->>KMS: Decrypt encrypted DEK
    KMS-->>Svc: Plaintext DEK
    Svc->>Svc: Decrypt stored data
    Svc-->>App: Return plaintext data
```

The AWS service performs the data encryption and decryption operations. Applications normally interact with the service's APIs and do not call KMS directly.

### Why Envelope Encryption Matters

- Large payloads can be encrypted locally by the service.
- KMS protects keys instead of processing every byte of application data.
- Encrypted data keys can be stored alongside encrypted data.
- Key rotation can be managed without necessarily re-encrypting every stored object.
- KMS authorization and auditing can be applied centrally.

The exact data-key caching, encryption context, grant usage, and cryptographic workflow vary by service.

### Direct KMS Encryption Versus Envelope Encryption

| Approach | Description | Appropriate use |
|---|---|---|
| Direct KMS encryption | Send plaintext data directly to the KMS `Encrypt` API | Small payloads within the KMS direct-encryption size limit |
| Envelope encryption | Encrypt data locally using a data key protected by KMS | Large payloads and service-managed encryption |
| AWS service integration | Configure a service to use a KMS key | Managed encryption for supported AWS resources |

KMS symmetric `Encrypt` operations support plaintext up to 4,096 bytes. For larger payloads, use envelope encryption or an appropriate client-side encryption library.

## Authorization Model

KMS integration requires more than specifying a key ARN. Authorization can involve several independent policy layers.

### IAM Policies

IAM policies determine which identities can perform KMS operations, subject to the key policy and applicable grants.

Common permissions include:

| Permission | Purpose |
|---|---|
| `kms:Encrypt` | Encrypt data |
| `kms:Decrypt` | Decrypt data |
| `kms:GenerateDataKey` | Generate a data encryption key |
| `kms:DescribeKey` | Retrieve key metadata |
| `kms:CreateGrant` | Create a grant for another principal |
| `kms:ReEncrypt*` | Re-encrypt ciphertext under another key |

Grant only the operations required by the service integration and requesting principal.

### Key Policies

Every KMS key has a key policy. The key policy is the primary resource-based authorization mechanism for the key.

When a customer-managed key is used by an AWS service, its key policy must authorize the required service or calling principals according to that service's integration model.

Do not assume that every service requires the same service-principal statement. Some services use grants, some act on behalf of the caller, and some require both service and IAM authorization.

A typical account-administration statement may look like this:

```json
{
  "Sid": "EnableAccountAdministration",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": "kms:*",
  "Resource": "*"
}
```

This statement enables IAM-based delegation within the account. It does not automatically grant every IAM principal unrestricted access to the key.

### KMS Grants

A KMS grant delegates specific permissions on a key to a grantee principal.

AWS services can create grants to use a customer-managed key for a resource. A grant may be created when the resource is provisioned or when the service needs to perform an operation.

Grants are relevant to resource-oriented integrations such as EBS and other AWS-managed workflows.

Avoid manually creating grants unless the service documentation or architecture requires it. Service-managed grants should normally be managed by the integrating service.

### Encryption Context

Encryption context is a set of non-secret key-value pairs associated with supported symmetric encryption operations.

It provides authenticated additional data and can be used in IAM policies, key policies, and grant constraints.

For example, an integration may use a resource identifier:

```json
{
  "aws:s3:arn": "arn:aws:s3:::company-production-data"
}
```

The exact encryption-context keys and values are service-specific. Never copy an encryption-context condition from one service's policy into another service's integration without checking its documentation.

Encryption context is not secret. It may appear in CloudTrail records and should not contain passwords, tokens, or other confidential values.

### `kms:ViaService`

The `kms:ViaService` condition key can restrict KMS usage to requests made through a supported AWS service.

For example, a policy may use:

```json
{
  "StringEquals": {
    "kms:ViaService": "secretsmanager.ap-south-1.amazonaws.com"
  }
}
```

The service name and Region must match the actual integration.

`kms:ViaService` is not a universal requirement. Use it only where the service's authorization model supports it and where it does not block required service operations.

## Amazon S3 Integration

Amazon S3 supports server-side encryption using KMS keys through SSE-KMS and DSSE-KMS.

When an object is uploaded, S3 uses KMS-backed data keys to encrypt the object. The encrypted data key is stored with the encrypted object metadata.

### Encryption Options

| Option | Description |
|---|---|
| SSE-S3 | S3-managed server-side encryption |
| SSE-KMS | KMS-backed server-side encryption |
| DSSE-KMS | Dual-layer server-side encryption using two independent encryption layers |

SSE-KMS supports AWS-managed and customer-managed KMS keys. Cross-account sharing of SSE-KMS objects requires a customer-managed key with appropriate permissions.

### CDK Implementation

```python
from aws_cdk import (
    RemovalPolicy,
    Stack,
    aws_kms as kms,
    aws_s3 as s3,
)
from constructs import Construct


class S3EncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "DataBucketKey",
            description="KMS key for production data bucket",
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN,
        )

        bucket = s3.Bucket(
            self,
            "EncryptedDataBucket",
            encryption=s3.BucketEncryption.KMS,
            encryption_key=key,
            enforce_ssl=True,
            versioned=True,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

This configures bucket default encryption. It does not by itself guarantee that every upload request uses the expected encryption configuration.

For strict enforcement, consider an S3 bucket policy that denies uploads without the required encryption settings. Account for AWS service integrations and the behavior of the clients that upload objects.

### Production Considerations

- Use bucket policies to enforce required encryption where appropriate.
- Scope KMS permissions to the relevant bucket and object operations.
- Use S3 Bucket Keys where supported to reduce KMS request costs.
- Keep the KMS key in the same Region as the bucket.
- Test multipart uploads and cross-account access.
- Retain the key for as long as encrypted objects must remain readable.
- Account for S3 Bucket Keys when writing encryption-context conditions: the encryption context can use the bucket ARN rather than an individual object ARN.

## Amazon EBS Integration

Amazon EBS uses KMS keys to encrypt volumes and snapshots.

EBS encryption protects data at rest, data moving between an EC2 instance and its attached volume, and snapshots created from encrypted volumes.

Common use cases include:

- Encrypted EC2 root volumes.
- Persistent application data.
- Database storage.
- Encrypted backup snapshots.
- Centralized encryption requirements for compute infrastructure.

### Enable EBS Encryption by Default

EBS encryption by default can be enabled per account and Region.

```bash
aws ec2 enable-ebs-encryption-by-default \
  --region ap-south-1
```

To use a specific KMS key as the default:

```bash
aws ec2 modify-ebs-default-kms-key-id \
  --kms-key-id arn:aws:kms:ap-south-1:123456789012:key/<key-id> \
  --region ap-south-1
```

Verify the configuration:

```bash
aws ec2 get-ebs-encryption-by-default \
  --region ap-south-1
```

```bash
aws ec2 get-ebs-default-kms-key-id \
  --region ap-south-1
```

### Production Considerations

- Enable encryption by default in every required Region.
- Ensure the EBS service workflows have the required KMS permissions and grants.
- Validate permissions before sharing encrypted snapshots across accounts.
- Understand that copying an encrypted snapshot may require a destination key.
- Do not disable or delete a key while volumes or snapshots depend on it.
- Test restore workflows using the intended recovery role.

## Amazon RDS Integration

Amazon RDS supports encryption at rest for supported database engines and storage configurations using KMS.

Encryption covers database storage, automated backups, read replicas, and snapshots according to the RDS encryption model.

Common use cases include:

- Production PostgreSQL and MySQL databases.
- Sensitive customer records.
- Financial and transactional workloads.
- Encrypted database backups.
- Compliance-driven storage protection.

### CDK Implementation

```python
from aws_cdk import (
    Duration,
    RemovalPolicy,
    Stack,
    aws_ec2 as ec2,
    aws_kms as kms,
    aws_rds as rds,
)
from constructs import Construct


class RdsEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        vpc = ec2.Vpc(
            self,
            "DatabaseVpc",
            max_azs=2,
            nat_gateways=1,
        )

        key = kms.Key(
            self,
            "DatabaseEncryptionKey",
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN,
        )

        database = rds.DatabaseInstance(
            self,
            "OrdersDatabase",
            engine=rds.DatabaseInstanceEngine.POSTGRES,
            instance_type=ec2.InstanceType.of(
                ec2.InstanceClass.BURSTABLE3,
                ec2.InstanceSize.MEDIUM,
            ),
            vpc=vpc,
            credentials=rds.Credentials.from_generated_secret(
                "dbadmin"
            ),
            database_name="orders",
            storage_encrypted=True,
            storage_encryption_key=key,
            multi_az=True,
            backup_retention=Duration.days(7),
            deletion_protection=True,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

This example demonstrates storage encryption. A production deployment should additionally define database connectivity, subnet placement, security groups, monitoring, backup requirements, and capacity settings.

### Production Considerations

- RDS encryption is generally selected when the DB instance is created.
- An existing unencrypted database cannot simply be converted in place; use an appropriate snapshot-copy and restore or migration strategy.
- Ensure snapshot copies and cross-Region recovery use the intended destination key.
- Retain the key for the complete lifetime of dependent backups and snapshots.
- Encryption at rest does not replace TLS for database connections.

## Amazon DynamoDB Integration

DynamoDB encrypts data at rest by default.

It supports AWS-owned keys, AWS-managed keys, and customer-managed KMS keys for table encryption, subject to the table's configuration and supported features.

Common use cases include:

- Customer profile storage.
- Session and application state.
- Event metadata.
- Sensitive business records.
- Workloads requiring customer-controlled key policies.

### CDK Implementation

```python
from aws_cdk import (
    RemovalPolicy,
    Stack,
    aws_dynamodb as dynamodb,
    aws_kms as kms,
)
from constructs import Construct


class DynamoDbEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "OrdersTableKey",
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN,
        )

        table = dynamodb.Table(
            self,
            "OrdersTable",
            partition_key=dynamodb.Attribute(
                name="order_id",
                type=dynamodb.AttributeType.STRING,
            ),
            encryption=dynamodb.TableEncryption.CUSTOMER_MANAGED,
            encryption_key=key,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

### Production Considerations

- Review encryption configuration and table replacement behavior before deployment.
- Understand the effect of key disablement on table access.
- Evaluate KMS request costs and service-specific caching behavior.
- Use a customer-managed key only when its additional governance is required.
- Protect backups and exports according to their own encryption configuration.

## Amazon SQS Integration

Amazon SQS supports server-side encryption using SQS-managed encryption or AWS KMS keys.

With SSE-KMS, SQS uses KMS-backed data keys to encrypt message bodies. SQS manages the encryption process, while IAM and KMS policies control access.

New SQS queues default to SQS-managed server-side encryption (SSE-SQS) unless another supported encryption mode is configured.

Common use cases for customer-managed KMS encryption include:

- Sensitive asynchronous job payloads.
- Payment-processing queues.
- Customer notification workflows.
- Inter-service event delivery.
- Compliance-controlled message storage.

### CDK Implementation

```python
from aws_cdk import (
    Duration,
    Stack,
    aws_kms as kms,
    aws_sqs as sqs,
)
from constructs import Construct


class SqsEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "OrdersQueueKey",
            enable_key_rotation=True,
        )

        queue = sqs.Queue(
            self,
            "OrdersQueue",
            encryption=sqs.QueueEncryption.KMS,
            encryption_master_key=key,
            data_key_reuse=Duration.minutes(5),
            visibility_timeout=Duration.seconds(60),
        )
```

The data-key reuse period controls how long SQS can reuse a data key before requesting another one. It affects KMS request volume and the frequency of KMS authorization checks.

### Production Considerations

- Producers and consumers need the required SQS permissions.
- The KMS key policy must support the documented SQS encryption workflow.
- Consumers may require `kms:Decrypt` authorization.
- Use a customer-managed key when custom key policies or cross-account access are required.
- Account for the data-key reuse period when evaluating KMS request volume and authorization behavior.
- Encryption at rest does not replace TLS for API calls.

## Amazon SNS Integration

Amazon SNS supports server-side encryption for topics using AWS KMS keys.

Encrypted topics are useful when notifications contain sensitive business information or when message storage must meet organizational encryption requirements.

### CDK Implementation

```python
from aws_cdk import (
    Stack,
    aws_kms as kms,
    aws_sns as sns,
)
from constructs import Construct


class SnsEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "NotificationsTopicKey",
            enable_key_rotation=True,
        )

        topic = sns.Topic(
            self,
            "NotificationsTopic",
            master_key=key,
        )
```

### Production Considerations

- Publishers need permission to publish to the topic.
- The KMS key policy must support the SNS service integration.
- AWS service publishers may require additional KMS permissions.
- Validate cross-account subscriptions and encrypted delivery workflows.
- Avoid including credentials or unnecessary personal data in notification payloads.

## AWS Secrets Manager Integration

Secrets Manager uses KMS to encrypt secret values at rest.

It uses envelope encryption and generates a data key when a secret value is created or updated. The encrypted data key is stored with the secret metadata.

Common use cases include:

- Database credentials.
- Third-party API tokens.
- Application credentials.
- Service-to-service authentication secrets.
- Rotating credentials for supported databases and services.

### CDK Implementation

```python
from aws_cdk import (
    RemovalPolicy,
    Stack,
    aws_kms as kms,
    aws_secretsmanager as secretsmanager,
)
from constructs import Construct


class SecretsEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "ApplicationSecretsKey",
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN,
        )

        secret = secretsmanager.Secret(
            self,
            "DatabaseCredentials",
            encryption_key=key,
            secret_name="production/orders/database",
        )
```

### Production Considerations

- Use the AWS-managed `aws/secretsmanager` key when its access model is sufficient.
- Use a customer-managed key for custom key policies or supported cross-account access.
- Grant applications `secretsmanager:GetSecretValue` and the required KMS authorization.
- Cache secrets in applications to reduce latency and API costs.
- Never log secret values.
- Plan key retention around secret versions, replicas, and recovery requirements.

## AWS Lambda Integration

Lambda integrates with KMS for several encryption-related capabilities, including environment variable encryption and supported service-side encryption workflows.

For environment variables, Lambda encrypts values at rest. A customer-managed key can be configured to provide additional control.

### CDK Implementation

```python
from aws_cdk import (
    Stack,
    aws_kms as kms,
    aws_lambda as lambda_,
)
from constructs import Construct


class LambdaEncryptionStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        key = kms.Key(
            self,
            "FunctionEnvironmentKey",
            enable_key_rotation=True,
        )

        function = lambda_.Function(
            self,
            "OrdersFunction",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.handler",
            code=lambda_.Code.from_asset("lambda"),
            environment={
                "APP_ENV": "production",
            },
            environment_encryption=key,
        )
```

### Production Considerations

- Understand the difference between encryption at rest and application-level secret retrieval.
- Configure the execution role and deployment principal according to the Lambda encryption workflow.
- Avoid storing high-value credentials directly in environment variables when Secrets Manager or Systems Manager Parameter Store is more appropriate.
- Do not confuse Lambda environment-variable encryption with encryption of data written by the function to S3, DynamoDB, or other services.
- Test deployment and invocation after changing the key policy.

## Amazon CloudWatch Logs Integration

CloudWatch Logs supports customer-managed KMS keys at the log group level.

This is useful for application logs, audit records, and operational data that require customer-controlled encryption.

The key must be symmetric and in the same Region as the log group. The key policy must authorize the regional CloudWatch Logs service principal and use appropriate encryption-context restrictions.

Refer to [AWS CloudWatch Logs Encryption with KMS](./01-%20AWS%20CloudWatch%20Logs%20Encryption%20with%20KMS.md) for the complete implementation and operational guidance.

## AWS CloudTrail Integration

CloudTrail supports KMS encryption for log files delivered to S3.

This enables customer-controlled encryption for audit logs and supports key usage auditing through CloudTrail itself.

The integration requires an appropriate KMS key policy that authorizes CloudTrail to use the key for the relevant trail and S3 delivery workflow.

### Production Considerations

- Use a dedicated key for security audit data where isolation is required.
- Protect both the CloudTrail trail configuration and its S3 bucket.
- Ensure the key remains available for the complete audit retention period.
- Validate cross-account log delivery and key access.
- Monitor changes to the trail and KMS key policy.

## Service Integration Comparison

| AWS service | Encryption feature | Typical key configuration | Important consideration |
|---|---|---|---|
| Amazon S3 | SSE-KMS, DSSE-KMS | Bucket default encryption or per-object configuration | Cross-account access and S3 Bucket Keys |
| Amazon EBS | Volume and snapshot encryption | Volume key and account-level default encryption | Snapshot sharing and restore workflows |
| Amazon RDS | Database and backup encryption | Storage encryption key | Existing unencrypted databases require migration |
| Amazon DynamoDB | Table encryption at rest | Table encryption configuration | Key availability affects access |
| Amazon SQS | Server-side queue encryption | Queue KMS key | Producer and consumer permissions |
| Amazon SNS | Server-side topic encryption | Topic KMS key | Service publishers may need key authorization |
| AWS Secrets Manager | Secret-value encryption | Secret encryption key | Secret access and key access must both be authorized |
| AWS Lambda | Environment-variable encryption and supported service workflows | Function KMS configuration | Deployment and runtime permissions differ |
| CloudWatch Logs | Log group encryption | Log group KMS association | Historical data depends on original keys |
| CloudTrail | Log-file encryption | Trail KMS configuration | Audit retention and delivery permissions |

## Cross-Account KMS Integration

Cross-account encryption requires authorization in both the key-owning account and the resource or caller account.

For a typical cross-account workflow:

1. Account A owns the customer-managed KMS key.
2. Account B owns or accesses the encrypted resource.
3. Account A's key policy permits the required external principal or account.
4. Account B's IAM policy grants the caller the required KMS permissions.
5. The integrating AWS service must support the cross-account workflow.
6. The resource policy and service-specific permissions must also authorize access.

A key policy in Account A alone does not grant every principal in Account B access. IAM permissions in Account B alone also cannot override a key policy that does not authorize cross-account use.

### Example Key Policy Statement

The following is an illustrative statement allowing a specific external role to use a key.

```json
{
  "Sid": "AllowExternalApplicationRole",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::210987654321:role/ExternalApplicationRole"
  },
  "Action": [
    "kms:Decrypt",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

The external role must also have an IAM policy authorizing the required KMS operations.

Do not use this generic statement without adapting it to the service integration. Some services require additional permissions, grants, encryption-context conditions, or service-principal authorization.

## Key Rotation and Resource Lifecycle

### Automatic Key Rotation

For supported symmetric customer-managed keys, automatic rotation changes the backing key material while retaining the logical KMS key.

The key ARN remains unchanged, so AWS services referencing the key do not normally need to be reconfigured.

```bash
aws kms enable-key-rotation \
  --key-id <key-id> \
  --region ap-south-1
```

Automatic rotation does not mean that every encrypted resource is immediately re-encrypted. KMS retains previous backing key material to decrypt data encrypted before rotation.

### Key Replacement

Replacing a KMS key is a separate operation from automatic rotation.

A safe replacement process should include:

1. Create the replacement key.
2. Configure its key policy and required grants.
3. Configure the AWS service to use the new key.
4. Verify new writes and reads.
5. Validate access to historical data.
6. Retain the old key while dependent data remains.
7. Schedule deletion only after confirming that no retained resource needs it.

Some AWS services do not support changing the encryption key of an existing resource directly. In those cases, use the service's documented migration, copy, snapshot, or restore workflow.

### Key Deletion

Deleting a KMS key can permanently destroy access to data encrypted under that key.

Before scheduling deletion:

- Identify all dependent AWS resources.
- Review backups, snapshots, replicas, and archived data.
- Confirm retention and legal-hold requirements.
- Verify recovery procedures.
- Check whether the key is referenced by resources in other accounts.
- Allow the required deletion waiting period and approval process.

Do not assume that deleting an AWS resource also means its KMS key can be safely deleted.

## AWS CDK Design Patterns

### Shared Key Versus Dedicated Keys

A shared KMS key can reduce key-management overhead, while dedicated keys provide stronger isolation boundaries.

| Design | Advantages | Limitations |
|---|---|---|
| Shared key | Fewer keys, simpler administration, potentially lower fixed key costs | Larger blast radius and more complex policy conditions |
| Dedicated key per workload | Stronger isolation and independent lifecycle | More keys, policies, grants, and operational overhead |
| Dedicated key per data classification | Aligns key boundaries with security requirements | Requires consistent classification and governance |

Choose key boundaries based on data classification, account ownership, operational responsibility, and recovery requirements.

Do not create one key per resource automatically. A key-per-resource strategy can become difficult to administer at scale.

### Reusable CDK Key Construct

A reusable construct can standardize key creation and lifecycle settings.

```python
from aws_cdk import (
    RemovalPolicy,
    aws_kms as kms,
)
from constructs import Construct


class WorkloadEncryptionKey(Construct):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        *,
        description: str,
    ) -> None:
        super().__init__(scope, construct_id)

        self.key = kms.Key(
            self,
            "Key",
            description=description,
            enable_key_rotation=True,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

Service-specific constructs should still define their own permissions and encryption configuration. Avoid putting broad service permissions into a shared key construct without knowing which services will use the key.

### Environment-Specific Configuration

Use separate keys for production and non-production environments when isolation requirements justify it.

Example configuration:

```python
ENVIRONMENT_CONFIG = {
    "dev": {
        "key_rotation": True,
        "retention_days": 7,
    },
    "staging": {
        "key_rotation": True,
        "retention_days": 30,
    },
    "prod": {
        "key_rotation": True,
        "retention_days": 365,
    },
}
```

This configuration is illustrative. Each environment must translate these values into actual service retention settings, key policies, and deployment configuration.

## Monitoring and Auditing

KMS integration should be monitored as part of the overall resource-security model.

### AWS CloudTrail

CloudTrail records KMS API activity, including relevant operations such as:

- `Encrypt`
- `Decrypt`
- `GenerateDataKey`
- `ReEncrypt`
- `CreateGrant`
- `RetireGrant`
- `PutKeyPolicy`
- `DisableKey`
- `ScheduleKeyDeletion`

Use CloudTrail to investigate unexpected key usage, policy changes, and key lifecycle operations.

### Operational Monitoring

Monitor:

- Failed service operations caused by KMS authorization errors.
- Unexpected key disablement.
- Key deletion scheduling.
- Changes to key policies and grants.
- Failed resource creation or restoration.
- Encryption configuration drift.
- Unexpected KMS request volume and cost changes.

Use EventBridge, CloudTrail, CloudWatch alarms, and security monitoring services to detect high-risk changes.

### Configuration Auditing

Regularly verify:

- Sensitive resources use the intended encryption configuration.
- Customer-managed keys are enabled.
- Key policies are appropriately scoped.
- Service-specific grants are valid.
- Key rotation settings match organizational policy.
- Keys are retained for the lifetime of dependent resources.
- Cross-account access is explicitly authorized.

AWS Config managed rules and Security Hub controls can help identify encryption misconfigurations, depending on the resource type and enabled standards.

## Performance and Cost Considerations

KMS integration introduces key-management operations, but the impact varies by service.

### Performance

- Envelope encryption avoids sending large payloads to KMS.
- Services may cache or reuse data keys.
- KMS API request rates and quotas can affect workloads.
- Service-specific caching behavior determines how frequently KMS is called.
- Direct KMS calls in application request paths can introduce network latency.

For high-throughput workloads, understand the service's data-key reuse behavior and KMS request quotas before deployment.

Do not add direct KMS calls to every API request when a managed service already performs encryption internally.

### Cost

Potential costs include:

- Customer-managed KMS key charges.
- KMS API request charges.
- Resource-specific encryption charges where applicable.
- Storage and backup costs.
- Cross-Region data transfer.
- Additional operational overhead.

Cost optimization should not weaken required security boundaries.

Examples:

- Use S3 Bucket Keys where appropriate.
- Configure SQS data-key reuse based on security and operational requirements.
- Avoid unnecessary dedicated keys.
- Remove obsolete keys only after verifying that no encrypted data depends on them.
- Monitor KMS request volume by workload.

## Reliability and Disaster Recovery

KMS keys are dependencies of encrypted resources. Their availability and recoverability must be included in the workload's disaster recovery design.

### Regional Scope

Most AWS service integrations require the KMS key to be in the same Region as the encrypted resource.

For multi-Region systems:

- Provision keys in the required Regions.
- Use service-supported cross-Region replication or copy operations.
- Configure destination keys and policies.
- Test restoration in the destination Region.
- Do not assume that an encrypted snapshot or object can be restored without the appropriate key.

KMS multi-Region keys can simplify some cryptographic workflows, but they do not automatically replicate AWS resources or make every service integration multi-Region compatible.

### Recovery Testing

A recovery exercise should verify:

1. The destination resource can be provisioned or restored.
2. The destination key is enabled and correctly configured.
3. The recovery role has the required IAM permissions.
4. The key policy authorizes the service integration.
5. Historical encrypted data can be read.
6. Application connectivity and service permissions work after restoration.

A successful infrastructure deployment does not prove that encrypted historical data is recoverable.

## Common Mistakes and Troubleshooting

| Problem | Likely cause | Recommended action |
|---|---|---|
| `AccessDeniedException` from KMS | Missing IAM, key-policy, or grant authorization | Inspect all applicable authorization layers |
| Resource creation fails | Key is disabled, in the wrong Region, or has an incompatible key type | Verify key state, Region, and service requirements |
| Encrypted resource becomes inaccessible | Key disabled or policy changed | Restore key availability and required authorization |
| Cross-account access fails | Key-owning account or caller account has incomplete permissions | Review both key policy and caller IAM policy |
| Service cannot use the key | Incorrect service principal or missing grant | Follow the service-specific key policy requirements |
| KMS request volume increases | High data-key generation frequency or reduced reuse | Review service-specific data-key caching settings |
| Historical data cannot be read | Original key was deleted or made inaccessible | Restore access if possible; deleted key material cannot be recovered |
| CDK deployment creates unexpected resources | Key replacement or resource lifecycle changes | Review `cdk diff` and synthesized CloudFormation |
| Rotation appears not to re-encrypt data | Automatic rotation changes backing key material, not every stored object | Understand the service's encryption and rotation model |

### Debugging Workflow

When an AWS service reports a KMS authorization failure:

1. Identify the exact AWS resource and Region.
2. Identify the KMS key ARN configured on the resource.
3. Verify that the key is enabled and not pending deletion.
4. Inspect the key policy.
5. Inspect the caller's IAM policy.
6. Inspect relevant grants.
7. Verify service-specific encryption-context conditions.
8. Check `kms:ViaService` restrictions where applicable.
9. Inspect CloudTrail events for the failed KMS operation.
10. Re-test the service operation using the intended workload role.

Avoid resolving authorization failures by granting `kms:*` to the service or application role. Fix the missing permission at the narrowest appropriate policy layer.

## Production Checklist

- [ ] Classify data before choosing an encryption-key strategy.
- [ ] Determine whether AWS-managed or customer-managed keys meet the requirements.
- [ ] Use symmetric KMS keys for supported service encryption integrations.
- [ ] Verify the service's Region and key-type requirements.
- [ ] Configure service-specific key policies and grants.
- [ ] Use encryption-context and `kms:ViaService` conditions where supported.
- [ ] Separate key administrators from application operators.
- [ ] Scope application permissions to required resources and operations.
- [ ] Enable rotation where supported and required.
- [ ] Protect keys from accidental disablement and deletion.
- [ ] Retain keys while dependent resources, snapshots, and backups exist.
- [ ] Test cross-account access where required.
- [ ] Test cross-Region recovery and restoration.
- [ ] Monitor KMS usage and key-management events through CloudTrail.
- [ ] Review encryption configuration drift.
- [ ] Include KMS dependencies in disaster recovery exercises.

## Interview Questions

### What is the difference between AWS-managed and customer-managed KMS keys?

AWS-managed keys are created and managed by AWS for supported services. Customer-managed keys are controlled by the customer, who can configure key policies, grants, rotation, and lifecycle management.

### What is envelope encryption?

Envelope encryption uses a data key to encrypt the actual data and a KMS key to encrypt the data key. This allows large data payloads to be encrypted locally by an AWS service or application without sending the entire payload to KMS.

### Why do AWS services use symmetric KMS keys for encryption at rest?

Symmetric encryption is efficient for bulk data encryption and is supported by the envelope-encryption workflows used by integrated AWS services. Asymmetric keys are designed for supported public-key encryption and signing operations.

### What is the difference between a key policy and an IAM policy?

A key policy is the resource-based policy attached to a KMS key and controls access to that key. An IAM policy grants permissions to an identity. Effective authorization depends on the key policy, IAM policy, grants, and applicable conditions.

### What is a KMS grant?

A grant delegates specific permissions on a KMS key to a grantee principal. AWS services may create grants to use customer-managed keys for resource operations.

### Does enabling automatic key rotation re-encrypt all existing data?

No. Automatic rotation changes the backing key material while preserving the logical KMS key. KMS retains previous backing key material so existing ciphertext can still be decrypted.

### Why can deleting a KMS key make an AWS resource inaccessible?

Encrypted resources may contain ciphertext or encrypted data keys that depend on the original KMS key. If the key material is permanently deleted, the data cannot be decrypted.

### Is a customer-managed key always the best option?

No. It provides additional governance and access-control capabilities but also introduces operational responsibilities. An AWS-managed or AWS-owned key may be sufficient when custom key control is unnecessary.

## Official Documentation

- [Using AWS KMS with AWS services](https://docs.aws.amazon.com/kms/latest/developerguide/service-integration.html)
- [AWS services that require permissions in key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-services.html)
- [AWS KMS key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [AWS KMS grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)
- [AWS KMS encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html)
- [AWS KMS condition keys](https://docs.aws.amazon.com/kms/latest/developerguide/conditions.html)
- [Amazon S3 SSE-KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [Amazon EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
- [Amazon RDS encryption](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html)
- [Amazon DynamoDB encryption at rest](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html)
- [Amazon SQS key management](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-key-management.html)
- [Amazon SNS data encryption](https://docs.aws.amazon.com/sns/latest/dg/sns-server-side-encryption.html)
- [Secrets Manager encryption and decryption](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html)
- [AWS Lambda environment variable encryption](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars-encryption.html)
- [CloudWatch Logs encryption with KMS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html)
- [AWS CDK Python API Reference](https://docs.aws.amazon.com/cdk/api/v2/python/)

## Key Takeaways

- AWS services commonly use envelope encryption, where data keys encrypt payloads and KMS keys protect those data keys.
- Customer-managed keys provide additional governance but require correct key policies, IAM permissions, grants, and lifecycle controls.
- KMS integration behavior is service-specific; verify encryption context, service principals, permissions, and regional requirements before deployment.
- Key rotation does not automatically re-encrypt every stored resource, and historical data may remain dependent on its original key.
- Include KMS key availability, retention, cost, and recovery procedures in production and disaster recovery planning.