# 02- Secrets Rotation with Lambda

## Overview

AWS Secrets Manager supports automatic secret rotation through AWS Lambda. Rotation allows credentials to be changed periodically without requiring operators to manually update secrets and dependent systems.

A rotation workflow must update two related states:

- The credential stored in the target system, such as an RDS database.
- The corresponding secret value stored in Secrets Manager.

Updating only one side creates an inconsistency that can cause authentication failures.

Secrets Manager provides a rotation framework that coordinates this process through Lambda functions, secret versions, staging labels, and rotation tokens.

Typical use cases include:

- Rotating Amazon RDS database credentials.
- Rotating Amazon Aurora credentials.
- Updating credentials for applications and external services.
- Managing service accounts and privileged database users.
- Enforcing credential rotation policies.
- Reducing long-lived credential exposure.

This document covers the rotation architecture, Lambda implementation, rotation strategies, security, failure recovery, monitoring, and production deployment considerations.

## Rotation Architecture

Secrets Manager invokes a configured Lambda function according to the rotation schedule.

The Lambda function performs the required operations against the target service and updates the secret lifecycle.

```mermaid
flowchart TD
    A[Secrets Manager Rotation Schedule] --> B[Rotation Lambda]
    B --> C[Create AWSPENDING Secret Version]
    C --> D[Update Target Credential]
    D --> E[Validate New Credential]
    E --> F[Promote AWSPENDING to AWSCURRENT]
    F --> G[Move Previous Version to AWSPREVIOUS]
    G --> H[Application Retrieves AWSCURRENT]
    D -->|Failure| I[Rotation Failure Handling]
    E -->|Failure| I
    F -->|Failure| I
```

The main components are:

| Component | Responsibility |
|---|---|
| AWS Secrets Manager | Stores secret versions and coordinates rotation |
| AWS Lambda | Executes credential rotation logic |
| Rotation schedule | Determines when rotation is initiated |
| Target system | Accepts and validates the replacement credential |
| AWS KMS | Encrypts and decrypts secret values |
| IAM execution role | Authorizes Lambda operations |
| Amazon CloudWatch | Captures logs, metrics, and alarms |

Secrets Manager manages the secret-version lifecycle, while Lambda implements the target-specific credential changes.

## Secrets Manager Versioning and Staging Labels

Secrets Manager uses versions to maintain different values of a secret.

Each version can have one or more staging labels.

| Staging label | Purpose |
|---|---|
| `AWSCURRENT` | Identifies the current active secret version |
| `AWSPENDING` | Identifies a candidate secret version during rotation |
| `AWSPREVIOUS` | Identifies the previous current secret version |

A typical rotation changes the staging labels as follows:

```mermaid
flowchart TD
    A[Version 1: AWSCURRENT] --> B[Create Version 2: AWSPENDING]
    B --> C[Update Target Credential]
    C --> D[Test Version 2]
    D --> E[Promote Version 2 to AWSCURRENT]
    E --> F[Version 1 becomes AWSPREVIOUS]
```

Secrets Manager uses a `ClientRequestToken` to identify a rotation attempt and its pending version.

The token is important for idempotency. If a rotation step is retried, the function can determine whether it is processing the same rotation attempt rather than creating unrelated secret versions.

### Version Lifecycle

A simplified version lifecycle is:

1. Secrets Manager initiates a rotation and supplies a unique client request token.
2. Lambda creates a candidate secret version labeled `AWSPENDING`.
3. Lambda updates the target system.
4. Lambda validates the candidate credentials.
5. Lambda moves `AWSCURRENT` to the new version.
6. The previous current version becomes `AWSPREVIOUS`.

The application should retrieve the current secret using the `AWSCURRENT` staging label rather than selecting a version by number.

## Rotation Steps

The standard Secrets Manager rotation framework defines four operations.

| Step | Lambda operation | Responsibility |
|---|---|---|
| Create | `createSecret` | Generate and store the pending credential |
| Set | `setSecret` | Apply the pending credential to the target system |
| Test | `testSecret` | Verify that the pending credential works |
| Finish | `finishSecret` | Promote the pending version to current |

The Lambda handler receives an event containing the secret ARN, client request token, and rotation step.

Example event:

```json
{
  "Step": "createSecret",
  "SecretId": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/prod/database-AbCdEf",
  "ClientRequestToken": "rotation-request-123456",
  "RotationToken": "optional-rotation-token"
}
```

The `RotationToken` field is relevant to supported cross-account rotation workflows. It should not be treated as a universal requirement for every rotation invocation.

### Create Secret

The `createSecret` operation generates the replacement credential and stores it as a pending version.

Responsibilities:

- Verify whether the pending version already exists.
- Generate a new credential if necessary.
- Preserve required secret metadata.
- Store the candidate using the supplied client request token.
- Assign the `AWSPENDING` staging label.

The function must not overwrite the current secret during this operation.

### Set Secret

The `setSecret` operation updates the target system using the pending credential.

For an RDS database, this may involve:

- Connecting with the current administrative or application credential.
- Identifying the correct database instance.
- Updating the target user's password.
- Applying any required database-specific operations.

The function must verify that the target system is the intended database before changing credentials.

### Test Secret

The `testSecret` operation verifies that the pending credential can authenticate successfully.

For database rotation, this normally involves:

- Connecting to the database using the pending username and password.
- Verifying the expected database identity.
- Executing a lightweight validation query.
- Closing the test connection.

A successful Lambda invocation is not sufficient evidence that the credential works. The test must authenticate against the actual target.

### Finish Secret

The `finishSecret` operation promotes the pending version to current.

It should:

- Check the current staging-label assignment.
- Avoid unnecessary label changes if the version is already current.
- Move `AWSCURRENT` to the candidate version.
- Allow Secrets Manager to manage the previous current version's staging label.

The operation should be safe to retry.

## Single-User Rotation

Single-user rotation changes the password of an existing database user.

For example:

```text
Username: app_user
Old password: previous-password
New password: replacement-password
```

The rotation function updates the user's password and validates the new credentials before promoting the pending secret version.

```mermaid
sequenceDiagram
    participant SM as Secrets Manager
    participant L as Rotation Lambda
    participant DB as RDS Database
    participant App as Application

    SM->>L: Invoke createSecret
    L->>SM: Store AWSPENDING
    SM->>L: Invoke setSecret
    L->>DB: Change app_user password
    DB-->>L: Password updated
    SM->>L: Invoke testSecret
    L->>DB: Authenticate using AWSPENDING
    DB-->>L: Authentication successful
    SM->>L: Invoke finishSecret
    L->>SM: Promote AWSPENDING to AWSCURRENT
    App->>SM: Retrieve AWSCURRENT
    SM-->>App: New credentials
```

### Advantages

- Simple database user management.
- Requires only one application database identity.
- Lower operational complexity than maintaining multiple users.

### Limitations

- The target user has only one active password.
- Applications using cached credentials may fail when creating new connections.
- The target credential can change before the secret version is promoted.
- Recovery is more difficult if the database update succeeds but rotation does not finish.

Use single-user rotation when the application can refresh credentials reliably and the database connection lifecycle is designed to tolerate the transition.

## Alternating-Users Rotation

Alternating-users rotation maintains two database users with equivalent application permissions.

For example:

```text
app_user
app_user_clone
```

During rotation, Secrets Manager updates the inactive user's password and tests the new credentials. The active secret can then reference the replacement user.

This allows the application to migrate to a new identity while the previous user remains available temporarily.

```mermaid
flowchart TD
    A[Current Secret: app_user] --> B[Rotation Begins]
    B --> C[Update app_user_clone]
    C --> D[Test app_user_clone]
    D --> E[Promote Clone Credentials]
    E --> F[Application Uses app_user_clone]
    F --> G[Next Rotation Updates app_user]
```

### Advantages

- Supports overlapping credentials.
- Reduces disruption when applications have long-lived connection pools.
- Allows migration before the previous user is reused.
- Provides a clearer recovery path when the target supports both identities.

### Limitations

- Requires additional database user management.
- Both users must have equivalent required permissions.
- Requires an administrative credential to manage the users.
- Database-specific behavior must be validated.
- The previous user should not be revoked before consumers have migrated.

Alternating-users rotation is useful when credential overlap is required, but it does not automatically guarantee zero downtime. Applications must still refresh their secret cache and connection pools.

## Creating a Rotation Lambda

AWS provides rotation templates for supported database engines. These templates implement the standard rotation steps and should be preferred over writing a custom database rotation framework when they satisfy the workload requirements.

A custom Lambda is appropriate when:

- The target system is not supported by AWS-provided templates.
- Credential updates require application-specific APIs.
- The target has a non-standard authentication workflow.
- Additional validation or approval steps are required.

### Python Lambda Handler

The following example demonstrates the rotation handler structure. It delegates each step to a dedicated implementation.

```python
import boto3
import logging

from botocore.exceptions import ClientError

logger = logging.getLogger()
logger.setLevel(logging.INFO)

secrets_manager = boto3.client("secretsmanager")

SUPPORTED_STEPS = {
    "createSecret",
    "setSecret",
    "testSecret",
    "finishSecret",
}


def lambda_handler(event, context):
    secret_id = event["SecretId"]
    token = event["ClientRequestToken"]
    step = event["Step"]

    if step not in SUPPORTED_STEPS:
        raise ValueError(f"Unsupported rotation step: {step}")

    metadata = secrets_manager.describe_secret(
        SecretId=secret_id
    )

    versions = metadata.get("VersionIdsToStages", {})

    if token not in versions:
        raise ValueError("Rotation token is not associated with the secret")

    if "AWSCURRENT" in versions[token]:
        logger.info(
            "Rotation already completed for this version"
        )
        return {"status": "already_completed"}

    if "AWSPENDING" not in versions[token]:
        raise ValueError("Pending secret version is missing")

    try:
        if step == "createSecret":
            create_secret(secret_id, token)

        elif step == "setSecret":
            set_secret(secret_id, token)

        elif step == "testSecret":
            test_secret(secret_id, token)

        elif step == "finishSecret":
            finish_secret(secret_id, token)

        return {
            "status": "success",
            "step": step,
        }

    except ClientError:
        logger.exception(
            "Secrets Manager rotation step failed: %s",
            step,
        )
        raise


def create_secret(secret_id: str, token: str) -> None:
    raise NotImplementedError


def set_secret(secret_id: str, token: str) -> None:
    raise NotImplementedError


def test_secret(secret_id: str, token: str) -> None:
    raise NotImplementedError


def finish_secret(secret_id: str, token: str) -> None:
    raise NotImplementedError
```

The example provides orchestration and basic version validation. It is not a complete rotation implementation. Each step must implement target-specific credential operations, validation, and idempotency.

Do not log secret values, passwords, connection strings, or complete secret JSON.

### Creating a Pending Secret Version

The `create_secret` operation should first check whether the pending version already exists.

```python
import json
import secrets
import string

import boto3

secrets_manager = boto3.client("secretsmanager")


def generate_password(length: int = 32) -> str:
    alphabet = (
        string.ascii_letters
        + string.digits
        + "!#$%&()*+,-./:;<=>?[]^_{|}~"
    )

    return "".join(
        secrets.choice(alphabet)
        for _ in range(length)
    )


def create_secret(secret_id: str, token: str) -> None:
    try:
        secrets_manager.get_secret_value(
            SecretId=secret_id,
            VersionId=token,
            VersionStage="AWSPENDING",
        )
        return

    except secrets_manager.exceptions.ResourceNotFoundException:
        pass

    current_response = secrets_manager.get_secret_value(
        SecretId=secret_id,
        VersionStage="AWSCURRENT",
    )

    current_secret = json.loads(
        current_response["SecretString"]
    )

    current_secret["password"] = generate_password()

    secrets_manager.put_secret_value(
        SecretId=secret_id,
        ClientRequestToken=token,
        SecretString=json.dumps(current_secret),
        VersionStages=["AWSPENDING"],
    )
```

This example preserves the current secret structure and replaces its password.

Production implementations should also:

- Validate the secret structure and target identity.
- Enforce password policies supported by the target.
- Handle missing or malformed secret values.
- Use the client request token consistently.
- Avoid generating a different password when retrying an existing rotation attempt.

### Updating the Target Credential

The `setSecret` operation must use the appropriate current or administrative credentials to update the target system.

For an RDS PostgreSQL database, the operation may use a PostgreSQL driver:

```python
import json

import boto3
import psycopg


secrets_manager = boto3.client("secretsmanager")


def load_secret(secret_id: str, stage: str, token: str | None = None):
    arguments = {
        "SecretId": secret_id,
        "VersionStage": stage,
    }

    if token:
        arguments["VersionId"] = token

    response = secrets_manager.get_secret_value(**arguments)

    return json.loads(response["SecretString"])


def set_secret(secret_id: str, token: str) -> None:
    current = load_secret(
        secret_id,
        "AWSCURRENT",
    )

    pending = load_secret(
        secret_id,
        "AWSPENDING",
        token,
    )

    if current["host"] != pending["host"]:
        raise ValueError("Secret target mismatch")

    if current["username"] != pending["username"]:
        raise ValueError("Unexpected username change")

    with psycopg.connect(
        host=current["host"],
        port=current["port"],
        dbname=current["dbname"],
        user=current["username"],
        password=current["password"],
        connect_timeout=10,
        sslmode="verify-full",
        sslrootcert="/opt/certs/global-bundle.pem",
    ) as connection:
        with connection.cursor() as cursor:
            cursor.execute(
                "ALTER USER app_user WITH PASSWORD %s",
                (pending["password"],),
            )
```

This is an illustrative PostgreSQL single-user operation. The target user, administrative privileges, database driver, TLS certificate, and SQL syntax must match the actual database environment.

For production, use a dedicated rotation implementation with explicit target validation and safe handling of partial failures. Do not assume that a successful password update means the rotation is complete.

### Testing the Pending Credential

The test operation should connect to the target using the pending credential.

```python
import psycopg


def test_secret(secret_id: str, token: str) -> None:
    pending = load_secret(
        secret_id,
        "AWSPENDING",
        token,
    )

    with psycopg.connect(
        host=pending["host"],
        port=pending["port"],
        dbname=pending["dbname"],
        user=pending["username"],
        password=pending["password"],
        connect_timeout=10,
        sslmode="verify-full",
        sslrootcert="/opt/certs/global-bundle.pem",
    ) as connection:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
            result = cursor.fetchone()

            if result != (1,):
                raise RuntimeError("Credential validation failed")
```

For production validation, confirm the database identity and required application privileges, not just successful authentication.

### Promoting the Pending Version

The finish operation moves `AWSCURRENT` to the candidate version.

```python
def finish_secret(secret_id: str, token: str) -> None:
    metadata = secrets_manager.describe_secret(
        SecretId=secret_id
    )

    versions = metadata.get("VersionIdsToStages", {})

    current_version = None

    for version_id, stages in versions.items():
        if "AWSCURRENT" in stages:
            current_version = version_id
            break

    if current_version == token:
        return

    secrets_manager.update_secret_version_stage(
        SecretId=secret_id,
        VersionStage="AWSCURRENT",
        MoveToVersionId=token,
        RemoveFromVersionId=current_version,
    )
```

The implementation should handle the case where the current version is missing and validate the token before changing staging labels.

## Lambda Execution Role and Permissions

The rotation Lambda requires permissions to retrieve and update the secret, inspect its versions, and access the target system.

Typical permissions include:

| Permission | Purpose |
|---|---|
| `secretsmanager:DescribeSecret` | Inspect version-stage assignments |
| `secretsmanager:GetSecretValue` | Retrieve current and pending values |
| `secretsmanager:PutSecretValue` | Create a pending secret version |
| `secretsmanager:UpdateSecretVersionStage` | Promote the pending version |
| `kms:Decrypt` | Decrypt secret values protected by a customer-managed key |
| `kms:GenerateDataKey` | Generate data keys where required by the encryption workflow |
| Target-specific permissions | Update and validate target credentials |
| CloudWatch Logs permissions | Publish Lambda logs |

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:DescribeSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "secretsmanager:UpdateSecretVersionStage"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/prod/database-*"
    },
    {
      "Sid": "DecryptDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

This policy is a starting point, not a universal rotation policy. The actual required actions depend on the rotation implementation, KMS configuration, target database, and AWS-managed rotation template.

For alternating-users rotation, the Lambda may need access to an elevated credentials secret. Scope that access to the exact administrative secret.

## Configuring Automatic Rotation

Secrets Manager supports scheduled rotation through a rotation schedule.

Rotation can be configured through:

- AWS Management Console.
- AWS CLI.
- AWS CloudFormation.
- AWS CDK.

### Enable Rotation Using AWS CLI

```bash
aws secretsmanager rotate-secret \
  --secret-id myapp/prod/database \
  --rotation-lambda-arn arn:aws:lambda:us-east-1:123456789012:function:database-rotation \
  --rotation-rules '{"ScheduleExpression":"rate(30 days)","Duration":"2h"}'
```

The Lambda must already exist and be configured for the secret.

The schedule expression determines when rotation is attempted. The duration defines the rotation window.

Inspect rotation configuration:

```bash
aws secretsmanager describe-secret \
  --secret-id myapp/prod/database \
  --query "{
    RotationEnabled:RotationEnabled,
    RotationLambdaARN:RotationLambdaARN,
    RotationRules:RotationRules,
    LastRotatedDate:LastRotatedDate,
    NextRotationDate:NextRotationDate
  }"
```

Force a rotation:

```bash
aws secretsmanager rotate-secret \
  --secret-id myapp/prod/database
```

Do not use forced rotation as an uncontrolled production test. Confirm application compatibility, target connectivity, and recovery procedures first.

## CloudFormation Rotation Configuration

CloudFormation supports rotation schedules through `AWS::SecretsManager::RotationSchedule`.

Example:

```yaml
Resources:
  DatabaseRotation:
    Type: AWS::SecretsManager::RotationSchedule
    Properties:
      SecretId: !Ref DatabaseSecret
      RotationLambdaARN: !GetAtt RotationFunction.Arn
      RotationRules:
        AutomaticallyAfterDays: 30
```

This configures a rotation schedule for an existing secret and Lambda function.

When using an AWS-hosted rotation function, CloudFormation also supports `HostedRotationLambda`. Its configuration depends on the rotation template and target database.

For database rotation, ensure that:

- The secret has the expected database metadata.
- The Lambda can connect to the target database.
- The execution role has required Secrets Manager and KMS permissions.
- The database security group allows traffic from the Lambda security group.
- The Lambda resource policy allows Secrets Manager to invoke it.
- The rotation schedule is created only after its dependencies are ready.

Reference: [AWS::SecretsManager::RotationSchedule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-rotationschedule.html).

## Lambda Networking and VPC Configuration

A rotation Lambda that connects to an RDS database in private subnets generally needs VPC connectivity.

A typical network architecture is:

```mermaid
flowchart TD
    A[Secrets Manager] --> B[Rotation Lambda]
    B --> C[Lambda ENI]
    C --> D[Private Subnet]
    D --> E[RDS Security Group]
    E --> F[Private RDS Database]
    B --> G[Secrets Manager VPC Endpoint]
```

Networking requirements:

- Place Lambda in private subnets with routes to the database.
- Allow outbound database traffic from the Lambda security group.
- Allow inbound database traffic from the Lambda security group.
- Provide Secrets Manager API connectivity through NAT or an interface VPC endpoint.
- Configure endpoint security groups and private DNS.
- Ensure subnet address capacity is sufficient for Lambda network interfaces.

For PostgreSQL, the default port is `5432`. For MySQL and MariaDB, it is typically `3306`.

Avoid allowing database access from `0.0.0.0/0` or exposing the database publicly just to support rotation.

## Reliability and Idempotency

Rotation is a multi-step workflow. The target database update and secret-version promotion are not part of a single atomic transaction.

A failure can occur after the target password has changed but before the secret is promoted.

For example:

1. Lambda creates `AWSPENDING`.
2. Lambda changes the database password.
3. Database validation succeeds.
4. Lambda times out before `finishSecret`.
5. Secrets Manager retries the unfinished rotation step.

A robust implementation must recognize the existing pending version and determine whether the target already accepts its credentials.

### Idempotency Requirements

- Use the supplied `ClientRequestToken` as the rotation attempt identifier.
- Reuse the same pending version during retries.
- Do not generate a new password if the pending version already exists.
- Validate the target before repeating a credential update.
- Make staging-label promotion safe to retry.
- Ensure the rotation function cannot update an unintended database.
- Keep operations bounded by Lambda timeout and database connection timeout.

### Recovery Scenarios

| Failure | Recovery approach |
|---|---|
| Pending version created, target unchanged | Retry target update |
| Target updated, pending version not promoted | Validate pending credential and finish rotation |
| Target update partially completed | Reconcile target state before retrying |
| Pending credential rejected | Keep current version and investigate target update |
| Lambda unavailable during rotation | Restore Lambda availability and resume the rotation workflow |
| KMS key unavailable | Restore key authorization or availability before continuing |

Do not manually delete pending versions or move staging labels without understanding the target credential state.

## Monitoring and Alerting

Rotation should be monitored as a security and availability operation.

Important signals include:

| Signal | Purpose |
|---|---|
| Rotation success | Confirms completed rotation |
| Rotation failure | Detects unsuccessful rotation |
| Last rotation timestamp | Identifies stale credentials |
| Lambda errors | Detects execution failures |
| Lambda duration | Identifies slow rotation operations |
| Lambda throttles | Detects concurrency or capacity problems |
| Database authentication failures | Detects credential mismatch |
| Secret version labels | Confirms promotion to current |
| KMS access-denied events | Detects encryption authorization problems |

Use CloudWatch Logs for Lambda diagnostics and CloudTrail for auditing Secrets Manager and KMS API activity.

Example structured log:

```json
{
  "event": "secret_rotation_completed",
  "secret_name": "myapp/prod/database",
  "rotation_step": "finishSecret",
  "rotation_id": "rotation-request-123456",
  "status": "success"
}
```

Never log secret values, generated passwords, connection strings, or authentication tokens.

Configure alarms for:

- Rotation failures.
- Lambda errors and timeouts.
- Rotation schedules that have not completed within the expected interval.
- Database authentication failures.
- KMS authorization failures.

A successful `finishSecret` operation does not prove that every application instance has refreshed its credentials. Monitor application connection health separately.

## Security Best Practices

### Secret Protection

- Store credentials in Secrets Manager rather than source code or container images.
- Use customer-managed KMS keys when explicit key control is required.
- Restrict secret access using IAM policies.
- Avoid returning decrypted secret values from Lambda handlers.
- Never log passwords or complete secret payloads.
- Restrict access to previous secret versions.
- Avoid sharing administrative credentials with application workloads.

### Rotation Lambda Protection

- Use a dedicated Lambda execution role.
- Scope secret permissions to the exact secret ARN.
- Restrict target database access through security groups.
- Validate the database identity before changing credentials.
- Use TLS certificate verification.
- Keep the Lambda package and dependencies maintained.
- Avoid exposing the rotation function through unnecessary public interfaces.
- Configure reserved concurrency when overlapping rotations could damage the target system.

### Administrative Credentials

Alternating-users rotation and some custom workflows require elevated database credentials.

Store those credentials in a separate protected secret. Grant access only to the rotation function and authorized administrative identities.

The application should not have access to the elevated credentials secret.

## High Availability and Disaster Recovery

Credential rotation must remain recoverable during infrastructure or service disruptions.

Recommended practices:

- Deploy rotation functions with appropriate regional resilience.
- Use supported database Multi-AZ configurations.
- Keep rotation Lambda networking aligned with the database failover architecture.
- Avoid rotation windows that overlap maintenance or planned failover operations.
- Ensure KMS keys remain available for secret decryption.
- Replicate secrets when recovery in another Region requires them.
- Validate rotation behavior against restored databases.
- Document recovery procedures for partially completed rotations.

Secrets Manager secret replication does not automatically replicate the target database credential state. A replicated secret must correspond to a valid credential in the recovery environment.

## Cost and Performance Considerations

Secrets Manager rotation introduces costs from:

- Secret storage.
- API requests.
- Lambda invocations and execution duration.
- CloudWatch Logs ingestion and retention.
- Supporting network infrastructure, such as NAT gateways or VPC endpoints.

Performance considerations include:

- Keep rotation logic short and deterministic.
- Use bounded database connection timeouts.
- Avoid unnecessary API calls between rotation steps.
- Keep the rotation schedule appropriate for the credential's security requirements.
- Avoid overlapping rotations for the same target.
- Monitor Lambda duration and database connection pressure.

Rotation frequency should be driven by security requirements, credential exposure risk, and operational capacity rather than choosing the shortest possible interval.

## Testing Strategy

Test the rotation workflow before enabling it in production.

### Unit Testing

Validate:

- Password generation.
- Secret JSON parsing and validation.
- Client request token handling.
- Version-stage validation.
- Duplicate invocation behavior.
- Error handling.
- Secret redaction in logs.

### Integration Testing

Validate:

- Lambda retrieval of `AWSCURRENT`.
- Creation of `AWSPENDING`.
- Database credential update.
- Authentication using pending credentials.
- Promotion of the pending version.
- Application retrieval of the new current version.

### Failure Injection

Test failures at each transition:

1. Pending version creation fails.
2. Target database is unavailable.
3. Database password update fails.
4. Authentication with the pending version fails.
5. Lambda times out after updating the database.
6. KMS denies decryption.
7. Lambda retries an already completed step.
8. Application continues using stale credentials.

The expected result is either a completed rotation or a recoverable state with clear diagnostics.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Implementing all rotation steps as one operation | Difficult recovery after partial failure | Implement the four-step rotation lifecycle |
| Generating a new password on every retry | Pending version and target state become inconsistent | Reuse the client request token |
| Updating the database before creating the pending version | No durable candidate credential exists for recovery | Create and persist `AWSPENDING` first |
| Promoting the pending version without testing | Invalid credentials become current | Authenticate against the target before promotion |
| Assuming rotation updates application connections | Existing pools may continue using stale credentials | Implement cache refresh and pool replacement |
| Ignoring Lambda VPC connectivity | Rotation cannot reach private databases | Configure private subnet and security-group access |
| Using broad IAM permissions | Increases impact of a compromised rotation function | Apply least privilege |
| Logging secret payloads | Exposes credentials through CloudWatch Logs | Log only rotation metadata |
| Deleting the old database user too early | Existing consumers may fail | Use an overlap period where supported |
| Treating secret replication as database recovery | Replicated credentials may not match the restored target | Coordinate database and secret recovery |
| Ignoring the pending version after failure | Future rotation attempts may encounter inconsistent state | Reconcile the target and secret staging labels |

## Official References

- [AWS Secrets Manager Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Rotation Lambda Function Structure](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_lambda-functions.html)
- [Rotation Function Templates](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_available-rotation-templates.html)
- [Rotation Schedule Configuration](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_schedule.html)
- [AWS Secrets Manager API](https://docs.aws.amazon.com/secretsmanager/latest/apireference/Welcome.html)
- [CloudFormation Rotation Schedule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-rotationschedule.html)
- [Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Secrets Manager Monitoring](https://docs.aws.amazon.com/secretsmanager/latest/userguide/monitoring-cloudwatch.html)

## Key Takeaways

- Secrets Manager uses Lambda to implement a four-step rotation lifecycle: `createSecret`, `setSecret`, `testSecret`, and `finishSecret`.
- Staging labels such as `AWSCURRENT` and `AWSPENDING` manage secret-version transitions.
- Rotation functions must be idempotent because retries and partial failures can occur between target updates and secret promotion.
- Application credential caching and database connection pools must be coordinated with rotation to avoid authentication failures.
- Production rotation requires least-privilege IAM, secure networking, monitoring, failure recovery, and tested disaster recovery procedures.