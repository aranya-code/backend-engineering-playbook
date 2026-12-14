# 02- Multi-Region Secret Replication

## Overview

AWS Secrets Manager supports replication of secrets across multiple AWS Regions. This capability allows an application to retrieve secrets from a Regional replica rather than depending exclusively on the secret's primary Region.

Multi-Region secret replication is useful for applications that operate across Regions, require disaster recovery, or need to minimize latency when retrieving credentials from geographically distributed workloads.

Secrets Manager maintains a primary secret and one or more replica secrets. Updates to the primary secret are replicated to the configured Regions, while each replica remains a Regional Secrets Manager resource with its own ARN and Regional encryption configuration.

Typical use cases include:

- Multi-Region applications deployed on Amazon ECS, EKS, or EC2.
- Disaster recovery environments in a secondary AWS Region.
- Backend services operating in multiple geographic locations.
- Applications that need Regional access to database credentials or API keys.
- Business continuity architectures that must reduce dependence on a single Region.

Replication improves secret availability and Regional access patterns, but it does not automatically replicate the systems that use those secrets. Database endpoints, network connectivity, IAM permissions, KMS keys, application configuration, and dependent infrastructure must also be designed for multi-Region operation.

## Why Multi-Region Secret Replication Matters

A secret stored in one Region creates a Regional dependency.

For example, consider an application deployed in both `ap-south-1` and `ap-southeast-1`, while its database credentials are stored only in `ap-south-1`.

The application in the secondary Region must retrieve the secret from the primary Region. This introduces a cross-Region dependency and can prevent the secondary deployment from operating if the primary Region becomes unavailable.

Regional replicas reduce this dependency by providing a locally accessible copy of the secret.

### Without replication

```mermaid
flowchart TD
    A[Application - ap-south-1] --> C[Primary Secret]
    B[Application - ap-southeast-1] --> C
    C --> D[AWS KMS - Primary Region]
```

Both applications depend on the primary Region for secret retrieval.

### With replication

```mermaid
flowchart TD
    A[Application - ap-south-1] --> B[Primary Secret]
    C[Application - ap-southeast-1] --> D[Replica Secret]

    B --> E[Secrets Manager Replication]
    E --> D

    B --> F[KMS Key - ap-south-1]
    D --> G[KMS Key - ap-southeast-1]
```

Each application can retrieve its secret from the Region in which it operates.

## Core Concepts

### Primary Secret

The primary secret is the source secret from which Regional replicas are created.

It contains the authoritative secret value and manages replication to configured Regions.

Typical primary-secret responsibilities include:

- Maintaining the source secret value.
- Managing secret versions and staging labels.
- Initiating replication to configured Regions.
- Managing the replica configuration.
- Coordinating updates to replica secrets.

Applications can continue retrieving the secret from the primary Region when that is appropriate for their deployment.

### Replica Secret

A replica secret is a Regional copy maintained by Secrets Manager.

A replica has its own Regional ARN and is encrypted using a KMS key in its Region.

Replica secrets are useful for Regional workloads because applications can retrieve credentials from the same Region rather than depending on cross-Region secret retrieval.

A replica is not an independent primary secret while it remains part of the replication relationship.

### Replication Region

A replication Region is an AWS Region in which Secrets Manager maintains a replica of the primary secret.

For example:

| Role | Region |
|---|---|
| Primary | `ap-south-1` |
| Replica | `ap-southeast-1` |
| Replica | `ap-southeast-2` |

The actual Regions should be selected according to latency, regulatory requirements, service availability, and disaster recovery objectives.

### Regional KMS Key

Secrets Manager encrypts secret values using AWS KMS.

Each replica is encrypted in its own Region. A KMS key used in the primary Region is not automatically available as an ordinary Regional key in another Region.

When creating a replica, specify an appropriate KMS key in the destination Region or use the supported default encryption configuration.

The destination KMS key must have a policy that permits Secrets Manager and the relevant principals to perform the required operations.

### Secret Versions and Staging Labels

Secrets Manager uses versions and staging labels to identify secret values.

Important staging labels include:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | Current secret version |
| `AWSPREVIOUS` | Previous current version |
| `AWSPENDING` | Version being prepared during rotation |

When a primary secret is updated, Secrets Manager replicates the relevant secret versions and staging-label state to its replicas.

Applications should normally retrieve the `AWSCURRENT` version rather than depending on a hardcoded version ID.

```

```text
Primary secret:
Version A -> AWSCURRENT

Replica secret:
Version A -> AWSCURRENT
```

The replica maintains the primary secret's replicated value and version state. Applications should normally retrieve `AWSCURRENT` rather than depending on a hardcoded version ID.

## How Multi-Region Replication Works

Secrets Manager replicates secret values and supported metadata from the primary Region to configured replica Regions.

Replication is managed by Secrets Manager. Applications do not need to implement their own polling and copy mechanism for every secret update.

The replication process includes:

1. Creating a replica in the destination Region.
2. Encrypting the replica using a KMS key in that Region.
3. Replicating secret values and version information.
4. Maintaining the replication relationship.
5. Propagating subsequent primary-secret updates to replicas.

### Replication lifecycle

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant Primary as Secrets Manager - Primary
    participant KMS1 as KMS - Primary Region
    participant Replica as Secrets Manager - Replica
    participant KMS2 as KMS - Replica Region

    App->>Primary: Update secret value
    Primary->>KMS1: Encrypt secret value
    KMS1-->>Primary: Encrypted secret

    Primary->>Replica: Replicate secret update
    Replica->>KMS2: Encrypt for replica storage
    KMS2-->>Replica: Encrypted replica value

    Replica-->>Primary: Replication status
```

Replication is a managed process, but applications should not assume that a newly updated primary value is immediately available in every replica. Monitor replication status before relying on a newly replicated version during a failover or deployment.

### What gets replicated?

Secrets Manager replicates secret data and supported metadata.

| Attribute | Replicated |
|---|---|
| Secret value | Yes |
| Secret versions | Yes |
| Version staging labels | Yes |
| Secret description | Yes |
| Tags | Yes |
| Resource policy | Yes |
| KMS encryption key | No; each replica uses Regional encryption |
| Rotation configuration | Managed through the primary secret's rotation configuration |

The replica's ARN uses the same secret name and generated suffix as the primary, but its Region component is different.

For example:

```text
Primary:
arn:aws:secretsmanager:ap-south-1:123456789012:secret:prod/database-AbCdEf

Replica:
arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:prod/database-AbCdEf
```

The Region component identifies the Regional Secrets Manager resource.

## Configuring Multi-Region Replication

Replication can be configured using the AWS Management Console, AWS CLI, SDKs, CloudFormation, or other infrastructure-as-code tools.

Before replication:

- Enable the destination Region in the AWS account.
- Ensure the secret exists in the primary Region.
- Select an appropriate KMS key in the destination Region.
- Check whether a conflicting secret name already exists in the destination Region.
- Verify the permissions required to replicate and encrypt the secret.

### Replicate an existing secret using AWS CLI

The `replicate-secret-to-regions` command adds one or more replica Regions.

```bash
aws secretsmanager replicate-secret-to-regions \
    --region ap-south-1 \
    --secret-id prod/application/database \
    --add-replica-regions Region=ap-southeast-1,KmsKeyId=alias/prod-secrets
```

The `--region` option identifies the primary secret's Region. The `KmsKeyId` value must identify a suitable KMS key in the destination Region.

To use the AWS managed Secrets Manager key in the destination Region, omit `KmsKeyId` for that replica.

### Replicate to multiple Regions

```bash
aws secretsmanager replicate-secret-to-regions \
    --region ap-south-1 \
    --secret-id prod/application/database \
    --add-replica-regions \
        Region=ap-southeast-1,KmsKeyId=alias/prod-secrets \
        Region=ap-southeast-2,KmsKeyId=alias/prod-secrets
```

Each destination Region must have an appropriate encryption configuration.

### Create a secret with replicas

Replication can also be configured when creating a secret.

```bash
aws secretsmanager create-secret \
    --region ap-south-1 \
    --name prod/application/database \
    --description "Production application database credentials" \
    --secret-string '{"username":"application_user","password":"REPLACE_WITH_SECURE_VALUE"}' \
    --add-replica-regions Region=ap-southeast-1,KmsKeyId=alias/prod-secrets
```

Do not place real production passwords directly in shell commands, CI/CD logs, scripts, or shell history. Use a secure provisioning workflow to supply the initial secret value.

### Inspect replication status

Use `describe-secret` to inspect the replication configuration.

```bash
aws secretsmanager describe-secret \
    --region ap-south-1 \
    --secret-id prod/application/database \
    --query '{
        ARN:ARN,
        PrimaryRegion:PrimaryRegion,
        ReplicationStatus:ReplicationStatus
    }'
```

Replication status can indicate whether a replica is in progress, in sync, or failed.

Use the status information to detect replication failures before relying on a replica for production traffic.

## Retrieving Secrets from a Regional Replica

Applications should retrieve secrets from the Secrets Manager endpoint in their own Region.

For example:

- An application in `ap-south-1` retrieves the primary secret from `ap-south-1`.
- An application in `ap-southeast-1` retrieves the replica from `ap-southeast-1`.

This reduces cross-Region dependency and improves the locality of secret retrieval.

### Python implementation with Boto3

Boto3 clients are Regional. Configure the Secrets Manager client with the Region where the application is running.

```python
import json
import boto3
from botocore.exceptions import BotoCoreError, ClientError


def get_secret(
    secret_id: str,
    region_name: str,
) -> dict:
    client = boto3.client(
        "secretsmanager",
        region_name=region_name,
    )

    try:
        response = client.get_secret_value(
            SecretId=secret_id,
            VersionStage="AWSCURRENT",
        )

        return json.loads(response["SecretString"])

    except (BotoCoreError, ClientError):
        raise
    except (KeyError, json.JSONDecodeError) as exc:
        raise ValueError("Secret has an invalid JSON structure") from exc
```

Example usage:

```python
database_secret = get_secret(
    secret_id="prod/application/database",
    region_name="ap-southeast-1",
)

database_username = database_secret["username"]
database_password = database_secret["password"]
```

The application retrieves the Regional replica because the client targets `ap-southeast-1`.

Use IAM workload roles rather than static AWS credentials.

### FastAPI application integration

A FastAPI application can initialize a Regional Secrets Manager client using its deployment configuration.

```python
import json
import os

import boto3
from fastapi import FastAPI

app = FastAPI()

AWS_REGION = os.environ["AWS_REGION"]
SECRET_ID = os.environ["DATABASE_SECRET_ID"]

secrets_client = boto3.client(
    "secretsmanager",
    region_name=AWS_REGION,
)


def load_database_secret() -> dict:
    response = secrets_client.get_secret_value(
        SecretId=SECRET_ID,
        VersionStage="AWSCURRENT",
    )

    return json.loads(response["SecretString"])


@app.get("/internal/secret-health")
def secret_health():
    secret = load_database_secret()

    return {
        "secret_available": bool(
            secret.get("username") and secret.get("password")
        )
    }
```

This is a connectivity-oriented example, not a recommended public health endpoint. Do not expose secret contents or sensitive metadata through application health checks.

In production, retrieve secrets through a dedicated configuration or secret-provider component, cache them with a bounded lifetime, and avoid retrieving them on every request.

### Regional configuration

A deployment can use environment configuration to select the local Region.

```bash
AWS_REGION=ap-southeast-1
DATABASE_SECRET_ID=prod/application/database
```

This allows the same application image to run in multiple Regions without embedding Regional secret ARNs in the application code.

## Automatic Rotation with Multi-Region Replication

Secrets Manager supports automatic rotation on the primary secret.

When rotation is enabled on the primary:

1. Secrets Manager invokes the rotation Lambda in the primary Region.
2. The rotation workflow updates the target system.
3. The primary secret receives the new current version.
4. Secrets Manager propagates the updated secret value to associated replicas.

You do not need to configure an independent rotation schedule for each same-account Regional replica.

```mermaid
flowchart TD
    A[Rotation Schedule] --> B[Primary Secret]
    B --> C[Rotation Lambda - Primary Region]
    C --> D[Update Target Credential]
    D --> E[Test New Credential]
    E --> F[Update AWSCURRENT]
    F --> G[Replicate New Version]

    G --> H[Replica - Region A]
    G --> I[Replica - Region B]

    H --> J[Application - Region A]
    I --> K[Application - Region B]
```

### Important rotation considerations

Replication does not automatically update every dependent system.

For example, if the primary secret contains a database password and the database itself is not replicated or otherwise accessible in the secondary Region, the replicated secret does not create a usable secondary database credential.

The secret value is copied. The target database state and connectivity must be designed separately.

Applications must also refresh their cached secret values and database connection pools after rotation.

### Regional database endpoints

A common problem occurs when a secret contains a database endpoint.

For example:

```json
{
  "username": "application_user",
  "password": "example-password",
  "host": "primary-db.example.internal",
  "port": 5432,
  "dbname": "application"
}
```

Replicating this secret copies the same connection information to the replica Region.

If the secondary Region uses a different database endpoint, the replicated secret does not automatically replace the primary endpoint.

Possible approaches include:

- Use a globally reachable database endpoint where appropriate.
- Maintain separate Regional configuration outside the replicated secret.
- Include explicitly designed Regional connection metadata in the secret and manage it through the primary update workflow.
- Use separate secrets for Region-specific credentials when their values or target identities differ.

Do not assume that replication automatically makes a database credential Region-aware.

## KMS Encryption in Each Region

Secrets Manager encrypts secrets using AWS KMS.

For multi-Region replication, each replica is encrypted using a KMS key available in its destination Region.

For example:

| Secret | Region | Encryption Key |
|---|---|---|
| Primary | `ap-south-1` | `alias/prod-secrets` in `ap-south-1` |
| Replica | `ap-southeast-1` | `alias/prod-secrets` in `ap-southeast-1` |
| Replica | `ap-southeast-2` | `alias/prod-secrets` in `ap-southeast-2` |

The alias names can be identical, but they identify separate Regional KMS resources.

### AWS-managed key vs customer-managed key

| Consideration | AWS-managed key | Customer-managed key |
|---|---|---|
| Key administration | Managed by AWS | Managed by customer |
| Key policy customization | Limited | Full policy control |
| Fine-grained authorization | More limited | More flexible |
| Key rotation configuration | AWS-managed behavior | Customer-configurable options |
| Cross-service key policy design | Less flexible | More control |
| Operational responsibility | Lower | Higher |

Use a customer-managed key when the application requires custom key policies, separation of duties, or specific auditing and authorization controls.

### KMS permissions

The identity configuring replication needs appropriate permissions for the operation.

Depending on the configuration, relevant permissions can include:

- `secretsmanager:ReplicateSecretToRegions`
- `secretsmanager:DescribeSecret`
- `kms:DescribeKey`
- `kms:Decrypt`
- `kms:GenerateDataKey`
- `kms:Encrypt`

The exact required permissions depend on the operation, key configuration, and authorization path.

The KMS key policy must also allow the relevant usage. An IAM identity policy alone does not guarantee that KMS access is permitted.

### Example KMS key policy consideration

A customer-managed KMS key in the destination Region should allow the required Secrets Manager encryption operations while restricting usage to the intended principals and service context.

Do not copy a broad key policy across Regions without reviewing the account IDs, Regional service principals, and encryption-context conditions.

## Promoting a Replica to a Standalone Secret

A replica is normally managed through its primary secret.

During a disaster recovery event, the primary Region may become unavailable or the organization may need to operate independently from the primary.

Secrets Manager supports promoting a replica to a standalone secret.

Promotion removes the replication relationship and makes the replica independently manageable.

After promotion:

- The secret is no longer synchronized with the original primary.
- Updates to the former primary do not propagate to the promoted secret.
- The promoted secret can be managed independently.
- Applications should be configured to use the promoted secret in the recovery Region.

### Promotion workflow

```mermaid
flowchart TD
    A[Primary Region Failure] --> B[Select Healthy Replica]
    B --> C[Validate Replica Version]
    C --> D[Promote Replica to Standalone]
    D --> E[Update Application Configuration]
    E --> F[Validate Secret Retrieval]
    F --> G[Connect to Recovery Database]
    G --> H[Resume Application Traffic]
```

Promotion is a deliberate operational action. Do not promote a replica simply because replication is temporarily delayed.

### Promote using AWS CLI

Run the command in the Region containing the replica.

```bash
aws secretsmanager stop-replication-to-replica \
    --region ap-southeast-1 \
    --secret-id prod/application/database
```

This removes the replication relationship and promotes the replica to a standalone secret.

The operation requires the appropriate `secretsmanager:StopReplicationToReplica` permission.

After promotion, verify the secret and update the recovery application configuration.

### Failback considerations

Returning to the original primary Region requires an explicit recovery plan.

The promoted secret is now independent. It does not automatically synchronize changes back to the former primary.

A controlled failback process should:

1. Restore or validate the original Region's infrastructure.
2. Decide which secret value is authoritative.
3. Reconcile database credentials and application configuration.
4. Establish a new primary secret and replication relationship if required.
5. Validate replication before switching application traffic.
6. Remove obsolete replication relationships and secrets only after verification.

Do not assume that reversing application traffic restores the original replication relationship.

## Replication Status and Monitoring

Replication should be monitored independently from application health.

A replica can exist while its replication status indicates a problem.

Use `DescribeSecret` to inspect Regional replication status.

### Important status information

| Status | Meaning | Operational Action |
|---|---|---|
| `InSync` | Replica is synchronized with the primary | Normal operation |
| `InProgress` | Replication is being processed | Continue monitoring |
| `Failed` | Replication could not complete | Inspect the failure reason and remediate |
| `Pending` | Replica creation or replication is pending | Monitor until completion |

The exact statuses returned depend on the replication workflow and API response.

### CloudTrail

Secrets Manager records replication-related API activity in CloudTrail.

Use CloudTrail to investigate:

- Replication configuration changes.
- Secret updates.
- Replica creation.
- Replica removal.
- Promotion operations.
- Access denied events.

### CloudWatch and operational monitoring

Monitor:

- Replication failures.
- Time taken for replication to reach `InSync`.
- Secret retrieval errors in each Region.
- KMS authorization failures.
- Application authentication failures after rotation.
- Regional secret access latency.

Secrets Manager does not provide a universal application-level metric that proves every workload is successfully using its local replica. Instrument the application to record the Region and outcome of secret retrieval without recording secret values.

## Removing a Replica Region

A primary secret can have replicas removed when a Region is no longer required.

Use the `remove-regions-from-replication` command.

```bash
aws secretsmanager remove-regions-from-replication \
    --region ap-south-1 \
    --secret-id prod/application/database \
    --remove-replica-regions ap-southeast-1
```

Before removing a replica:

- Confirm that no application still depends on it.
- Verify that the Region is no longer part of the recovery plan.
- Confirm that the primary secret remains healthy.
- Check the retention and deletion requirements for the secret.
- Update infrastructure-as-code configuration to avoid recreating the replica.

Removing a replica is not the same as promoting it to a standalone secret.

Use promotion when the replica must continue operating independently. Use replica removal when the Regional copy is no longer required.

## Multi-Region Replication with Infrastructure as Code

Infrastructure as code makes replication configuration repeatable and reviewable.

For example, an AWS CloudFormation secret resource can define replica Regions.

```yaml
Resources:
  ApplicationDatabaseSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: prod/application/database
      Description: Production application database credentials
      KmsKeyId: !GetAtt PrimarySecretsKey.Arn
      ReplicaRegions:
        - Region: ap-southeast-1
          KmsKeyId: !GetAtt ReplicaSecretsKey.Arn
```

The referenced KMS keys must exist in their respective Regions. The example assumes that `PrimarySecretsKey` and `ReplicaSecretsKey` are valid key resources configured for the deployment.

For larger deployments, manage Regional KMS keys, secret resources, IAM policies, and application configuration as separate infrastructure components.

### Deployment practices

- Use separate deployment configurations for each Region.
- Keep secret values out of templates and source control.
- Use secure provisioning workflows for initial secret values.
- Ensure Regional KMS keys exist before configuring replication.
- Validate replication status after deployment.
- Avoid destructive changes to secret resources without reviewing dependencies.
- Test promotion and recovery procedures in a non-production environment.

## Reliability and Disaster Recovery

Secret replication is one component of a multi-Region disaster recovery architecture.

It protects against the loss of access to the primary secret Region, but it does not replicate all application dependencies.

A complete recovery architecture may require:

- Application workloads deployed in the recovery Region.
- Database replication or a separate recovery database.
- Regional networking and DNS configuration.
- Regional IAM roles and KMS keys.
- Replicated container images and deployment artifacts.
- Secret replication.
- Monitoring and incident-response procedures.

### Recovery objectives

Define explicit recovery objectives:

| Objective | Meaning |
|---|---|
| RTO | Maximum acceptable time to restore application service |
| RPO | Maximum acceptable amount of data loss |
| Secret availability | Ability to retrieve required credentials in the recovery Region |
| Replication lag | Delay between a primary secret update and its replica becoming current |

Secret replication alone does not establish the application's RPO. The database and other application data stores have their own replication and recovery characteristics.

### Disaster recovery checklist

| Area | Validation |
|---|---|
| Replica secret | Exists and is in sync |
| KMS | Destination key is enabled and usable |
| IAM | Recovery workload can retrieve the replica |
| Database | Recovery database is available |
| Credentials | Replica credentials authenticate successfully |
| Networking | Application can reach the recovery database |
| Application | Regional configuration points to the correct resources |
| Monitoring | Recovery Region has operational visibility |
| Promotion | Promotion procedure has been tested |
| Failback | Re-establishing the replication topology is documented |

## Security Considerations

Multi-Region replication expands the locations where secret values are stored.

Apply consistent security controls across all Regions.

### IAM and resource policies

- Use least-privilege IAM policies for secret retrieval.
- Restrict replication management to deployment or security roles.
- Review resource policies in every Region.
- Separate application access from secret administration.
- Avoid wildcard secret permissions.

### KMS

- Use a suitable KMS key in each Region.
- Restrict key usage to authorized principals.
- Monitor key disablement and deletion events.
- Ensure recovery roles have access to the destination key.
- Include KMS key availability in disaster recovery tests.

### Regional compliance

- Confirm that secret replication is permitted by data residency requirements.
- Select Regions according to organizational and regulatory policies.
- Review which secret metadata and values are copied.
- Apply consistent logging, retention, and access policies.

### Secret exposure

Replication does not make a secret less sensitive.

Protect replica secrets with the same controls as the primary:

- Do not expose secret values through application logs.
- Do not place credentials in container images.
- Avoid embedding secrets in CI/CD variables when a managed retrieval workflow is available.
- Use short-lived application caches where practical.
- Audit secret retrieval and administrative operations.

## Performance and Cost Considerations

Regional replicas reduce the need for cross-Region secret retrieval, but they introduce additional storage and management costs.

| Factor | Impact |
|---|---|
| Replica count | More Regional secret copies to manage and pay for |
| Secret retrieval | Local Regional retrieval can reduce cross-Region dependency |
| Replication updates | Primary secret changes must be propagated |
| KMS operations | Regional encryption operations contribute to KMS usage |
| Monitoring | Additional Regional operational visibility is required |
| Recovery testing | Requires resources and execution time in recovery Regions |

Evaluate the cost of replicas against the operational and availability benefits.

For applications with low secret retrieval frequency and no Regional availability requirement, retrieving a secret from its primary Region may be sufficient.

For critical multi-Region workloads, local replicas can reduce dependence on the primary Region.

## Common Mistakes and Production Pitfalls

| Mistake | Why It Happens | Prevention |
|---|---|---|
| Assuming replication is instantaneous | Treating replication as a synchronous write | Monitor replication status and design for propagation delay |
| Using the primary Region endpoint from every workload | Reusing one global configuration | Configure Regional Secrets Manager clients |
| Assuming the replica has a different database endpoint | Confusing secret replication with infrastructure replication | Manage Regional connection configuration explicitly |
| Using the primary KMS key in another Region | Treating KMS keys as globally available | Configure a destination-Region KMS key |
| Assuming replica rotation runs independently | Misunderstanding the primary-managed rotation workflow | Enable and manage rotation on the primary |
| Promoting a replica without updating applications | Treating promotion as a complete failover | Update Regional secret references and validate dependencies |
| Assuming promotion automatically supports failback | Overlooking the broken replication relationship | Define a new primary and replication workflow |
| Ignoring replication status | Checking only whether a replica exists | Monitor status and alert on failures |
| Removing a replica still used by workloads | Treating replica cleanup as an isolated task | Verify consumers and recovery requirements first |
| Replicating secrets without Regional access controls | Applying security only to the primary | Review IAM, resource policies, and KMS permissions in every Region |

## Interview Questions

### What is multi-Region secret replication?

It is a Secrets Manager capability that maintains Regional copies of a primary secret. Applications can retrieve secrets from a local Region rather than depending exclusively on the primary Region.

### What is the difference between a primary secret and a replica secret?

The primary secret is the source of replication and manages updates. A replica is a Regional copy that receives replicated secret values and supported metadata. A replica can be promoted to a standalone secret when independent management is required.

### Does automatic rotation work with replicas?

Yes. When rotation is configured on the primary secret, the primary rotation workflow updates the secret and the new value propagates to associated replicas. The application must still refresh cached credentials and dependent connections.

### Does Secrets Manager replicate KMS keys?

No. Each Regional secret uses a KMS key available in its own Region. The key configuration and authorization must be managed for each Region.

### Can a replica be updated independently?

Not while it remains a replica. Promote it to a standalone secret to manage it independently. Once promoted, it no longer receives updates from the former primary.

### Does replication provide complete disaster recovery?

No. It provides Regional copies of secrets, not the entire application environment. Workloads, databases, networking, IAM, KMS access, DNS, and deployment infrastructure must also be included in the recovery design.

### What happens if the primary Region becomes unavailable?

Applications in a healthy Region can continue retrieving an available local replica, subject to the replica's last successfully replicated state and the availability of its KMS key. If independent secret management is required, promote the replica to standalone and update the recovery workflow.

## Official Documentation

- [Replicate AWS Secrets Manager secrets across Regions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets.html)
- [Promote a replica secret to a standalone secret](https://docs.aws.amazon.com/secretsmanager/latest/userguide/standalone-secret.html)
- [Troubleshoot AWS Secrets Manager replication](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets_troubleshoot.html)
- [AWS Secrets Manager API Reference](https://docs.aws.amazon.com/secretsmanager/latest/apireference/Welcome.html)

## Key Takeaways

- Multi-Region secret replication maintains Regional copies of a primary secret, allowing applications to retrieve credentials locally.
- Secret values and supported metadata are replicated, while each replica uses a KMS key configured in its own Region.
- Automatic rotation is managed through the primary secret, and updated values propagate to associated replicas.
- Replication does not automatically replicate databases, application infrastructure, Regional endpoints, or application-side secret caches.
- Promoting a replica creates an independent secret and breaks the replication relationship, so failover and failback procedures must be explicitly designed and tested.