# 01- Automatic Secret Rotation

## Overview

AWS Secrets Manager provides managed storage, retrieval, and lifecycle management for application secrets such as database credentials, API tokens, and service passwords.

Automatic secret rotation periodically changes a secret and updates the corresponding system that uses it. This reduces the lifetime of credentials and limits the impact of credential exposure.

Secrets Manager supports rotation through AWS Lambda functions. A rotation function coordinates credential changes between Secrets Manager and the target service, such as Amazon RDS, Amazon Aurora, or a custom application.

Automatic rotation is particularly useful for backend systems that depend on long-lived credentials:

- Django and FastAPI applications connecting to PostgreSQL or MySQL.
- Microservices authenticating against external APIs.
- Background workers using database credentials.
- Applications deployed on ECS, EKS, and EC2.
- Systems that must satisfy credential rotation and security compliance requirements.

The central engineering challenge is ensuring that credential changes are coordinated without interrupting active application traffic.

## Why Automatic Secret Rotation Matters

Static credentials create operational and security risks:

- Credentials may remain valid for months or years.
- Developers may accidentally expose credentials in logs or source control.
- Manual rotation is error-prone.
- Multiple services may depend on the same credential.
- Updating credentials across distributed applications is difficult.

Automatic rotation reduces the need for manual credential management and establishes a repeatable credential lifecycle.

### Without automatic rotation

```mermaid
flowchart TD
    A[Administrator Creates Password] --> B[Store Password in Secrets Manager]
    B --> C[Application Retrieves Password]
    C --> D[Application Connects to Database]
    D --> E[Password Remains Unchanged]

    F[Administrator Manually Changes Password] --> G[Update Application Configuration]
    G --> H[Restart Services]
```

Manual rotation requires coordinating the database, secret store, and every application that consumes the credential.

### With automatic rotation

```mermaid
flowchart TD
    A[Secrets Manager Rotation Schedule] --> B[Invoke Rotation Lambda]
    B --> C[Generate New Credential]
    C --> D[Update Target Database]
    D --> E[Validate New Credential]
    E --> F[Update Secret AWSCURRENT]
    F --> G[Applications Retrieve New Version]
```

The rotation function automates the credential update process while Secrets Manager manages secret versions and rotation state.

## Core Concepts

### Secret

A secret is a resource stored in AWS Secrets Manager.

It can contain:

- Database usernames and passwords.
- API keys.
- OAuth client secrets.
- Service credentials.
- Application-specific configuration containing sensitive values.

Secrets Manager stores secret values encrypted using AWS KMS.

A secret can have multiple versions, each identified by a version ID and one or more staging labels.

### Secret Version

A secret version represents a particular value of a secret.

Secrets Manager uses staging labels to identify the role of each version.

| Staging Label | Purpose |
|---|---|
| `AWSCURRENT` | Identifies the version currently designated for application use |
| `AWSPREVIOUS` | Identifies the version previously designated as current |
| `AWSPENDING` | Identifies the version being prepared during rotation |

The staging labels are essential to the rotation workflow.

For example:

```text
Before rotation:

Version A -> AWSCURRENT

During rotation:

Version A -> AWSCURRENT
Version B -> AWSPENDING

After successful rotation:

Version A -> AWSPREVIOUS
Version B -> AWSCURRENT
```

`AWSPENDING` is not automatically equivalent to an active credential in the target database. The rotation function must coordinate the target system update and validation before promoting the pending version.

### Rotation Schedule

A rotation schedule determines when Secrets Manager initiates rotation.

Rotation can be configured using:

- A rotation interval.
- A supported schedule expression.
- An optional rotation window.

For example, a rotation interval of 30 days instructs Secrets Manager to rotate the secret according to the configured schedule.

The actual execution time depends on the configured rotation window and scheduling behavior.

### Rotation Lambda

A rotation Lambda function performs the actual credential update.

Its responsibilities typically include:

- Retrieving the current secret version.
- Generating a new credential.
- Creating or updating the pending secret version.
- Updating the target database or service.
- Validating the new credential.
- Allowing Secrets Manager to promote the pending version after successful completion.

Secrets Manager invokes the rotation function with rotation metadata and the required step information.

## Automatic Rotation Architecture

A typical architecture uses Secrets Manager, Lambda, KMS, and a target database.

```mermaid
flowchart TD
    A[Secrets Manager] -->|Scheduled Rotation| B[Rotation Lambda]

    B --> C[Retrieve AWSCURRENT]
    B --> D[Create AWSPENDING]

    D --> E[Update Database Credential]
    E --> F[Validate New Credential]

    F -->|Success| G[Promote AWSPENDING]
    F -->|Failure| H[Rotation Error and Retry]

    G --> I[AWSCURRENT Updated]

    J[Backend Application] -->|GetSecretValue| A
    A -->|Current Secret| J
    J --> K[Database]
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| AWS Secrets Manager | Stores secret versions and manages rotation scheduling |
| AWS Lambda | Executes credential rotation logic |
| AWS KMS | Encrypts secret values at rest |
| Amazon RDS / Aurora | Target database whose credentials are rotated |
| IAM | Authorizes secret retrieval and rotation operations |
| VPC | Provides network connectivity when the target service is privately accessible |
| CloudWatch Logs | Stores rotation function logs |
| CloudTrail | Records relevant Secrets Manager API activity |

## Rotation Strategies

Secrets Manager supports different rotation approaches depending on the target system and availability requirements.

### Single-user rotation

Single-user rotation changes the password of the existing database user.

For example:

```text
Before rotation:

Username: application_user
Password: old_password

After rotation:

Username: application_user
Password: new_password
```

The rotation Lambda changes the database password and updates the secret.

**Advantages:**

- Simple credential model.
- Requires only one database user.
- Easy to integrate with applications that use a single database identity.

**Limitations:**

- Existing database connections may remain authenticated using the old credentials.
- New connections using the old password can fail after the password changes.
- Applications with cached credentials may experience connection failures.
- Rotation can affect services that do not refresh credentials correctly.

Single-user rotation is appropriate when the application can refresh credentials and manage connection pools safely.

### Alternating-users rotation

Alternating-users rotation uses two database users with equivalent permissions.

For example:

```text
application_user_a
application_user_b
```

One user is active while the other is prepared with a new password.

A simplified sequence:

```text
Initial state:

application_user_a -> Active
application_user_b -> Standby

After rotation:

application_user_a -> Standby
application_user_b -> Active
```

The rotation process updates the inactive user, validates its credentials, and then makes its secret version current.

**Advantages:**

- Reduces authentication disruption during credential rotation.
- Allows the new credential to be tested before application adoption.
- Supports gradual application credential refresh.

**Limitations:**

- Requires two database users.
- Both users need appropriately maintained permissions.
- Application and rotation logic become more complex.
- Existing connections and application credential caches still require lifecycle management.

Alternating-users rotation is useful for production database workloads where minimizing authentication disruption is important.

### Comparison

| Feature | Single-user | Alternating-users |
|---|---|---|
| Database users | One | Two |
| Implementation complexity | Lower | Higher |
| Credential overlap | Limited | Supports two-user transition |
| Application compatibility | Requires credential refresh | Supports staged credential adoption |
| Permission management | One identity | Both identities must be maintained |
| Typical use case | Simpler workloads | Production workloads requiring reduced disruption |

## Rotation Lifecycle

Secrets Manager uses a four-step rotation workflow for the standard rotation process.

The rotation Lambda receives a `Step` value indicating which operation it must perform.

### CreateSecret

The function creates a new secret version with the `AWSPENDING` staging label.

Typical responsibilities:

- Retrieve the current secret.
- Generate a new password or credential.
- Create a pending version.
- Avoid creating duplicate versions during retries.

The function should use the rotation token as the version identifier to make the operation idempotent.

### SetSecret

The function updates the target system with the pending credentials.

For a database, this usually means executing an appropriate password-change operation.

The function must verify that it is modifying the expected database account and target endpoint.

Never blindly trust values in a pending secret when they determine which database or account should be modified.

### TestSecret

The function verifies that the pending credentials work against the target system.

For a database, this means establishing a connection using the pending username and password.

Validation should also confirm that the account has the required permissions for the application's intended operations.

### FinishSecret

The function promotes the pending version to `AWSCURRENT`.

Secrets Manager updates the staging labels after successful completion.

The previous current version generally receives the `AWSPREVIOUS` label.

### Rotation sequence

```mermaid
sequenceDiagram
    participant SM as Secrets Manager
    participant Lambda as Rotation Lambda
    participant DB as Database

    SM->>Lambda: Invoke createSecret
    Lambda->>SM: Read AWSCURRENT
    Lambda->>Lambda: Generate new password
    Lambda->>SM: Store AWSPENDING

    SM->>Lambda: Invoke setSecret
    Lambda->>SM: Read AWSPENDING
    Lambda->>DB: Update database password
    DB-->>Lambda: Update successful

    SM->>Lambda: Invoke testSecret
    Lambda->>DB: Authenticate using AWSPENDING
    DB-->>Lambda: Authentication successful

    SM->>Lambda: Invoke finishSecret
    Lambda->>SM: Move AWSCURRENT to pending version
    SM-->>Lambda: Rotation completed
```

The workflow is designed to support retries. Each step must therefore be implemented so that repeated execution does not produce inconsistent credential state.

## Configuring Automatic Rotation

Automatic rotation can be configured through the AWS Management Console, AWS CLI, CloudFormation, or infrastructure-as-code tools.

### Enable rotation using AWS CLI

The following example assumes that the secret and rotation Lambda function already exist and are configured correctly.

```bash
aws secretsmanager rotate-secret \
    --secret-id prod/application/database \
    --rotation-lambda-arn arn:aws:lambda:ap-south-1:123456789012:function:database-rotation \
    --rotation-rules '{"ScheduleExpression":"rate(30 days)"}'
```

This configures a rotation schedule of 30 days.

For an existing rotation configuration, inspect the secret before modifying it.

```bash
aws secretsmanager describe-secret \
    --secret-id prod/application/database
```

### Inspect rotation status

```bash
aws secretsmanager describe-secret \
    --secret-id prod/application/database \
    --query '{
        RotationEnabled:RotationEnabled,
        RotationLambdaARN:RotationLambdaARN,
        RotationRules:RotationRules,
        LastRotatedDate:LastRotatedDate,
        NextRotationDate:NextRotationDate
    }'
```

The response helps verify whether rotation is enabled and inspect the configured schedule.

### Trigger rotation manually

```bash
aws secretsmanager rotate-secret \
    --secret-id prod/application/database
```

Manual rotation is useful for testing, incident response, and operational maintenance.

Do not use repeated manual invocations as a substitute for understanding the state of an ongoing rotation.

## Implementing Rotation with Lambda

Secrets Manager provides rotation templates and supported rotation implementations for common database services.

For supported managed database engines, prefer the AWS-provided rotation implementation or template rather than creating a custom password-management workflow without a clear requirement.

A custom rotation Lambda must implement the required rotation steps and follow the Secrets Manager rotation protocol.

### Lambda event structure

A rotation invocation contains information similar to:

```json
{
  "SecretId": "prod/application/database",
  "ClientRequestToken": "example-version-id",
  "Step": "createSecret"
}
```

The `Step` value identifies the operation requested by Secrets Manager.

The rotation function should validate:

- The secret identifier.
- The rotation token.
- The requested step.
- The existence of the expected secret version.
- The target database identity.
- The network and authorization context.

### Rotation implementation design

A simplified Python structure:

```python
def lambda_handler(event, context):
    secret_id = event["SecretId"]
    token = event["ClientRequestToken"]
    step = event["Step"]

    if step == "createSecret":
        create_secret(secret_id, token)
    elif step == "setSecret":
        set_secret(secret_id, token)
    elif step == "testSecret":
        test_secret(secret_id, token)
    elif step == "finishSecret":
        finish_secret(secret_id, token)
    else:
        raise ValueError(f"Unsupported rotation step: {step}")
```

This illustrates the dispatch structure, not a complete production rotation implementation.

A production function must implement version-state checks, idempotency, target validation, secure credential generation, database-specific operations, and error handling.

### Important implementation requirements

**Idempotency**

Secrets Manager may retry a rotation step.

Use the rotation token as the version identifier and verify whether the pending version already exists before creating it.

Do not generate a different password every time a retried `createSecret` operation runs.

**Target validation**

Before changing credentials, verify that the current and pending secret values refer to the expected database or service.

This prevents a compromised or incorrectly configured secret from redirecting the rotation function to an unintended target.

**Credential generation**

Generate passwords using a cryptographically secure random generator.

Use the target system's supported password character set and length constraints.

**Error handling**

Distinguish between:

- Transient database connectivity errors.
- Authentication failures.
- Invalid secret versions.
- Permission errors.
- Unsupported rotation steps.
- Invalid target configuration.

Do not swallow exceptions. A failed step must be visible to Secrets Manager so the rotation can be retried or investigated.

## Network Configuration for Rotation Lambda

A rotation Lambda function may need network access to a database running inside a private VPC.

For example, an RDS instance may not have a public endpoint.

The Lambda function must then be configured with appropriate VPC connectivity.

```mermaid
flowchart TD
    A[Secrets Manager] -->|Invoke| B[Rotation Lambda]

    subgraph VPC
        B --> C[Private Subnet]
        C --> D[Security Group]
        D --> E[Amazon RDS]
    end

    E --> F[Database Authentication]
```

### Network requirements

- Place the Lambda function in suitable private subnets.
- Configure security groups to permit the required database port.
- Allow outbound traffic from Lambda to the database.
- Ensure the database security group allows inbound traffic from the Lambda security group.
- Provide access to Secrets Manager through an appropriate network path.
- Provide access to KMS and other required AWS services.

When a Lambda function runs inside a VPC, access to public AWS service endpoints may require a NAT gateway or appropriate VPC endpoints.

Use interface VPC endpoints where suitable to reduce dependency on NAT and keep service traffic within the AWS network.

### Common networking mistake

A Lambda function may have permission to invoke Secrets Manager APIs but still fail to connect to a private database.

IAM authorization and network connectivity are separate concerns.

Validate both independently.

## IAM Permissions

Automatic rotation involves multiple identities and permission boundaries.

The rotation Lambda execution role typically needs permissions to:

- Retrieve the secret.
- Create or update secret versions.
- Inspect secret metadata.
- Access the required KMS key.
- Connect to the target database through the configured network.
- Write logs to CloudWatch.

The exact permissions depend on the rotation implementation and whether the function uses additional AWS services.

### Example execution policy

The following is an illustrative policy for a rotation function. Adjust the resource ARNs and actions to the actual implementation.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageApplicationSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:DescribeSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "secretsmanager:UpdateSecretVersionStage"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:prod/application/database-*"
    },
    {
      "Sid": "UseSecretsEncryptionKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

This is not a universal policy. The required KMS actions depend on the secret encryption key, the operation, and the applicable AWS authorization model.

The execution role also needs the appropriate CloudWatch Logs permissions.

### Permission boundaries

Keep these identities separate:

| Identity | Responsibility |
|---|---|
| Application IAM role | Retrieve application secrets |
| Rotation Lambda role | Execute rotation and update secret versions |
| Database user | Authenticate to and operate on the database |
| Deployment role | Provision rotation infrastructure |
| Security administrator | Manage KMS keys and secret policies |

Do not give application workloads permission to modify secret versions or execute rotation unless they have a specific operational requirement.

## Application Integration After Rotation

Automatic rotation changes the credential stored in Secrets Manager. It does not automatically update credentials already loaded into application memory.

This is one of the most important production considerations.

A backend application may retrieve a database password during startup and retain it indefinitely.

After rotation:

- The application may continue using an old password.
- New database connections may fail.
- Existing connection pools may behave differently from new connections.
- Long-running Celery workers may continue using stale configuration.
- Multiple replicas may refresh credentials at different times.

Applications must have an explicit secret refresh strategy.

### Recommended application lifecycle

```mermaid
flowchart TD
    A[Application Starts] --> B[Retrieve AWSCURRENT]
    B --> C[Create Database Connection Pool]
    C --> D[Serve Requests]

    D --> E{Refresh Required?}
    E -->|No| D
    E -->|Yes| F[Retrieve Current Secret]
    F --> G[Compare Secret Version]
    G --> H[Rebuild or Refresh Connections]
    H --> D
```

### Python example: retrieve current secret

```python
import json
import boto3

secrets_client = boto3.client("secretsmanager")

def get_database_secret(secret_id: str) -> dict:
    response = secrets_client.get_secret_value(
        SecretId=secret_id,
        VersionStage="AWSCURRENT",
    )

    return json.loads(response["SecretString"])
```

Use an application-level secret provider to centralize retrieval and refresh behavior.

Avoid calling Secrets Manager on every database query. That increases latency, cost, and dependency on the Secrets Manager API.

### Cache secrets safely

A local application cache can reduce repeated secret retrieval requests.

However, it must have a bounded lifetime.

A typical policy includes:

- Cache the secret for a controlled interval.
- Refresh before the maximum permitted credential age.
- Support explicit refresh after rotation.
- Avoid logging secret values.
- Handle Secrets Manager failures without exposing credentials.
- Coordinate connection-pool replacement.

The cache TTL should be selected based on the rotation schedule and acceptable recovery time.

A cache TTL of several hours may be inappropriate if the application must adopt rotated credentials quickly.

### Database connection pool refresh

Refreshing a secret does not automatically update existing database connections.

A connection pool may need to be rebuilt or allowed to drain and recreate connections using the new credentials.

A safe refresh process should:

1. Retrieve the new `AWSCURRENT` version.
2. Validate the new connection credentials.
3. Create a replacement connection pool.
4. Route new requests to the replacement pool.
5. Drain the old pool.
6. Close old connections when safe.

Avoid abruptly closing active connections during a credential refresh.

For Django, this may require coordinating connection lifecycle with the deployment and worker model.

For SQLAlchemy-based FastAPI applications, create a new engine or connection pool and dispose of the previous one after active work has completed.

## Secrets Manager Rotation and AWS Service Integrations

Secrets Manager supports rotation integrations for several managed services and common database engines.

The available rotation templates and supported configurations depend on the service, engine, and deployment model.

Typical targets include:

- Amazon RDS for MySQL.
- Amazon RDS for PostgreSQL.
- Amazon Aurora.
- Amazon Redshift.
- Amazon DocumentDB.
- Supported external databases and services through custom rotation functions.

For managed services, use the documented AWS rotation templates where possible.

For custom services, implement and test the rotation protocol explicitly.

## Monitoring and Troubleshooting

Automatic rotation must be monitored as a production workflow.

A secret can have rotation enabled while its rotation function repeatedly fails.

Monitor both the scheduling configuration and actual rotation outcomes.

### CloudWatch monitoring

Track:

- Lambda invocation count.
- Lambda errors.
- Lambda duration.
- Lambda throttling.
- Lambda timeout events.
- Rotation failures.
- Database connection failures.
- Secrets Manager API errors.

Configure alarms for repeated rotation failures and missed operational expectations.

### CloudTrail auditing

CloudTrail records relevant Secrets Manager API activity.

Use it to investigate:

- Secret retrieval.
- Secret version creation.
- Staging label changes.
- Rotation configuration changes.
- Access denied events.
- Unexpected secret access.

CloudTrail is an audit source, not a substitute for application-level rotation metrics.

### Troubleshooting reference

| Problem | Likely Cause | Investigation |
|---|---|---|
| Rotation Lambda times out | Database connectivity or insufficient timeout | Inspect Lambda logs, VPC routes, and database response times |
| Access denied | Missing IAM or KMS permissions | Review execution role, key policy, and secret resource policy |
| Lambda cannot connect to RDS | Security group or subnet configuration | Validate network paths and security group rules |
| `AWSPENDING` remains after failure | Rotation did not complete successfully | Inspect rotation logs and secret version stages |
| Application authentication fails | Application still uses old credentials | Refresh secret cache and connection pool |
| Rotation repeatedly fails at `setSecret` | Database account update failed | Validate account permissions and SQL operation |
| Rotation fails at `testSecret` | Pending credentials cannot authenticate | Verify password update and database endpoint |
| Rotation succeeds but application fails | Application credential refresh is missing | Implement controlled refresh and pool replacement |

### Inspect rotation history

```bash
aws secretsmanager list-secret-version-ids \
    --secret-id prod/application/database \
    --include-deprecated
```

Inspect the version IDs and staging labels to understand the state of the secret.

Do not manually move staging labels during an active rotation without understanding the current rotation state.

## Reliability and Failure Recovery

Automatic rotation is a multi-step distributed workflow involving Secrets Manager, Lambda, and the target service.

There is no single atomic transaction spanning all three systems.

For example:

1. The database password is changed successfully.
2. The Lambda function times out before completing the remaining rotation steps.
3. Secrets Manager still identifies the previous version as `AWSCURRENT`.
4. A retry must reconcile the target database state with the pending secret version.

This is why idempotency and recovery behavior are essential.

### Recovery principles

- Make every rotation step safe to retry.
- Use the rotation token consistently.
- Detect whether the pending secret version already exists.
- Validate the target account before modifying credentials.
- Preserve sufficient logs for troubleshooting without logging secret values.
- Avoid manually deleting pending versions during an active rotation.
- Test recovery from failures between every rotation step.

### Recovery workflow

```mermaid
flowchart TD
    A[Rotation Failure] --> B[Inspect Lambda Logs]
    B --> C[Inspect Secret Version Labels]
    C --> D[Inspect Target Credential State]

    D --> E{Target and Pending Version Consistent?}
    E -->|Yes| F[Retry or Resume Rotation]
    E -->|No| G[Reconcile Credential State]
    G --> H[Validate Database Authentication]
    H --> F

    F --> I[Verify AWSCURRENT]
    I --> J[Validate Application Connectivity]
```

Do not assume that rolling back the secret version automatically rolls back the database password.

Credential state must be reconciled explicitly.

## Security Best Practices

- Use a dedicated rotation Lambda execution role.
- Restrict secret access to specific secret ARNs.
- Use least-privilege KMS permissions.
- Protect secret values with an appropriate KMS key.
- Keep rotation functions inside private network boundaries where required.
- Validate target database identity before changing credentials.
- Use cryptographically secure password generation.
- Never log secret values, passwords, or connection strings.
- Enable CloudTrail auditing.
- Monitor rotation failures and unexpected secret access.
- Use separate credentials for different applications and services.
- Avoid sharing one database credential across unrelated microservices.
- Define a recovery process for partially completed rotations.
- Test rotation in non-production environments before enabling it in production.

## Cost Considerations

Secrets Manager automatic rotation introduces costs from multiple AWS components.

| Component | Potential Cost |
|---|---|
| Secrets Manager | Secret storage and applicable API requests |
| AWS Lambda | Function invocations, execution duration, and configured resources |
| AWS KMS | Applicable cryptographic API requests |
| VPC networking | NAT gateway or other network infrastructure where used |
| CloudWatch | Log ingestion, storage, metrics, and alarms |

The overall cost depends on:

- Number of secrets.
- Rotation frequency.
- Lambda execution duration.
- Secret retrieval frequency.
- KMS key configuration.
- Network architecture.
- Monitoring and logging volume.

Avoid rotating secrets unnecessarily frequently. Choose a rotation interval based on security requirements, operational constraints, and the target system's capabilities.

## Deployment Considerations

Manage rotation configuration through infrastructure as code.

A production deployment should define:

- Secret resources.
- KMS encryption key references.
- Rotation Lambda function.
- Lambda execution role.
- Lambda networking.
- Rotation schedule.
- Target database permissions.
- CloudWatch log retention.
- Alarms and operational notifications.

### Deployment checklist

| Area | Validation |
|---|---|
| Secret | Correct secret ARN and JSON structure |
| KMS | Key policy permits required operations |
| Lambda | Rotation implementation and runtime are supported |
| IAM | Execution role follows least privilege |
| Networking | Lambda can reach the target database and required AWS services |
| Database | Rotation account has required permissions |
| Application | Secret refresh and connection-pool lifecycle are implemented |
| Monitoring | Failures and timeouts generate alerts |
| Recovery | Partial rotation failure has been tested |
| CI/CD | Rotation infrastructure is deployed and validated consistently |

## Common Mistakes and Production Pitfalls

| Mistake | Why It Happens | Prevention |
|---|---|---|
| Assuming secret rotation updates application memory | Secrets Manager updates the stored secret, not application state | Implement secret refresh and connection-pool lifecycle management |
| Using one database user for every microservice | Simplifies initial configuration | Use separate service identities and permissions |
| Ignoring `AWSPENDING` | Treating rotation as a single password update | Understand and validate all four rotation steps |
| Writing non-idempotent Lambda steps | Assuming each step executes only once | Use rotation tokens and version-state checks |
| Ignoring VPC connectivity | Confusing IAM permission with network access | Validate routing, endpoints, and security groups |
| Rotating without testing new credentials | Assuming a successful password update proves usability | Implement `testSecret` |
| Deleting pending versions manually | Attempting to recover without inspecting state | Reconcile database and secret version state first |
| Caching secrets indefinitely | Optimizing API requests without considering rotation | Use bounded TTLs and refresh policies |
| Reusing credentials across environments | Reducing secret management overhead | Separate development, staging, and production credentials |
| Assuming alternating users eliminate all downtime | Overlooking stale connections and application caches | Implement credential refresh and graceful pool replacement |

## Key Takeaways

- AWS Secrets Manager automatic rotation uses Lambda functions to coordinate credential changes between secret versions and target systems.
- The standard rotation workflow consists of `createSecret`, `setSecret`, `testSecret`, and `finishSecret`.
- Single-user rotation is simpler, while alternating-users rotation supports a staged credential transition with two database identities.
- Secret rotation does not automatically refresh credentials cached by Django, FastAPI, Celery, or other running application processes.
- Production rotation requires idempotent Lambda steps, least-privilege IAM, reliable network connectivity, monitoring, and recovery procedures for partially completed rotations.