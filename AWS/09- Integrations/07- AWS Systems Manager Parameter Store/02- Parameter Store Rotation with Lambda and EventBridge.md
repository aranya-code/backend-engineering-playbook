# 02- Parameter Store Rotation with Lambda and EventBridge

## Overview

AWS Systems Manager Parameter Store stores application configuration and encrypted values such as database credentials and API tokens. For credentials that require periodic rotation, Parameter Store can be combined with AWS Lambda and Amazon EventBridge to implement a scheduled rotation workflow.

Unlike AWS Secrets Manager, Parameter Store does not provide a native, fully managed secret rotation workflow. Rotation must be implemented through application-specific logic that updates the credential in the target system and stores the new value in Parameter Store.

A typical implementation uses:

- **Amazon EventBridge Scheduler:** Triggers rotation at a defined schedule.
- **AWS Lambda:** Executes the rotation workflow.
- **AWS Systems Manager Parameter Store:** Stores the updated credential as a `SecureString`.
- **AWS KMS:** Encrypts the parameter value.
- **Target service:** Accepts the new credential, such as an RDS database, an external API, or an application-managed account.

The central engineering challenge is coordinating credential changes between the target system and Parameter Store without causing authentication failures.

## Architecture

```mermaid
flowchart TD
    A[EventBridge Scheduler] -->|Scheduled invocation| B[Rotation Lambda]
    B --> C[Read current SecureString]
    C --> D[Generate new credential]
    D --> E[Update target system]
    E --> F[Validate new credential]
    F --> G[Write new SecureString to Parameter Store]
    G --> H[Application retrieves updated credential]
    H --> I[Application reconnects or refreshes credentials]
    F -->|Failure| J[Failure handling and alerting]
    G -->|Failure| J
```

The workflow separates scheduling, credential generation, target-system updates, and configuration publication.

A production implementation should avoid changing the target credential and publishing the new parameter as unrelated operations without a recovery strategy. These operations are not part of a single distributed transaction.

## Rotation Workflow

A robust rotation workflow follows a controlled sequence:

1. EventBridge Scheduler invokes the rotation Lambda.
2. Lambda retrieves the current parameter version.
3. Lambda generates a cryptographically strong replacement credential.
4. Lambda updates the target system with the new credential.
5. Lambda verifies that the new credential works.
6. Lambda writes the new value to Parameter Store as a new parameter version.
7. Applications retrieve the updated value.
8. Monitoring records the rotation outcome without logging the credential.

The exact order depends on the target system's capabilities.

For a database that supports multiple users or overlapping credentials, create a replacement user, validate it, publish the new credential, migrate consumers, and then revoke the old user. This reduces the risk of downtime.

For a system that supports only one active password, the workflow needs a recovery mechanism because the target password may change successfully while the Parameter Store update fails.

## EventBridge Scheduling

EventBridge Scheduler provides managed scheduling for invoking Lambda functions. It supports rate-based and cron-based schedules, time zones, retry policies, and dead-letter queues.

For example, a rotation can run daily:

```text
rate(1 day)
```

A monthly schedule can use:

```text
cron(0 2 1 * ? *)
```

This example schedules execution at 02:00 UTC on the first day of each month.

Use EventBridge Scheduler when:

- Rotation must run on a predictable schedule.
- Different credentials have different rotation intervals.
- The workflow requires retry and failure handling.
- A centralized scheduling mechanism is preferred over application-managed cron jobs.

Avoid assuming that a scheduled invocation executes at an exact millisecond. Design the rotation workflow to tolerate delayed execution and retries.

### Scheduler Configuration

A schedule can invoke a Lambda function through an execution role that permits `lambda:InvokeFunction`.

Example infrastructure using AWS CloudFormation:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Scheduled Parameter Store credential rotation

Resources:
  RotationSchedule:
    Type: AWS::Scheduler::Schedule
    Properties:
      Name: myapp-database-credential-rotation
      Description: Rotate the application database credential monthly
      State: ENABLED
      ScheduleExpression: cron(0 2 1 * ? *)
      ScheduleExpressionTimezone: UTC
      FlexibleTimeWindow:
        Mode: OFF
      Target:
        Arn: !GetAtt RotationFunction.Arn
        RoleArn: !GetAtt SchedulerExecutionRole.Arn
        RetryPolicy:
          MaximumEventAgeInSeconds: 3600
          MaximumRetryAttempts: 2
```

The `SchedulerExecutionRole` must trust `scheduler.amazonaws.com` and allow invocation of the target Lambda function.

For production, configure a dead-letter queue when failed invocations need durable investigation or replay.

## Lambda Rotation Implementation

The rotation Lambda should be designed as an idempotent workflow with explicit failure handling.

Its responsibilities include:

- Identifying the parameter and target system.
- Retrieving the current credential when required.
- Generating a replacement credential securely.
- Updating the target system.
- Verifying the replacement credential.
- Publishing the new value to Parameter Store.
- Emitting operational metrics and structured logs.

Do not implement rotation as a simple password generator followed by `PutParameter`. The target system must also accept the new credential, and the workflow must account for failures between operations.

### Required IAM Permissions

A rotation Lambda commonly requires:

| Permission | Purpose |
|---|---|
| `ssm:GetParameter` | Retrieve the current parameter |
| `ssm:PutParameter` | Publish the replacement value |
| `kms:Decrypt` | Decrypt the existing SecureString when using a customer-managed key |
| `kms:Encrypt` | Encrypt the new value when using a customer-managed key |
| Target-specific permissions | Update and validate the credential |
| `secretsmanager:GetSecretValue` | Retrieve bootstrap or administrative credentials if stored in Secrets Manager |

Grant only the permissions required by the selected rotation design.

For a customer-managed KMS key, verify that both IAM permissions and the key policy authorize the Lambda execution role. The exact KMS operations depend on the API path and encryption configuration.

### Python Rotation Example

The following example demonstrates the Parameter Store portion of a rotation workflow. It assumes that a target-specific function has already updated and validated the new credential.

```python
import os
import secrets
import string

import boto3
from botocore.exceptions import ClientError

ssm = boto3.client("ssm")

PARAMETER_NAME = os.environ["PARAMETER_NAME"]
KMS_KEY_ID = os.environ["KMS_KEY_ID"]


def generate_password(length: int = 32) -> str:
    alphabet = string.ascii_letters + string.digits + "!@#$%^&*()-_=+"
    return "".join(secrets.choice(alphabet) for _ in range(length))


def publish_parameter(value: str) -> None:
    ssm.put_parameter(
        Name=PARAMETER_NAME,
        Value=value,
        Type="SecureString",
        KeyId=KMS_KEY_ID,
        Overwrite=True,
        Tier="Standard",
    )


def lambda_handler(event, context):
    new_password = generate_password()

    try:
        # Replace this call with target-specific credential update and validation.
        update_and_validate_target_credential(new_password)

        publish_parameter(new_password)

        return {
            "status": "success",
            "parameter_name": PARAMETER_NAME,
        }

    except ClientError:
        # Do not log the secret or include it in exception messages.
        raise

    except Exception:
        raise
```

`update_and_validate_target_credential` is intentionally a target-specific integration point, not a boto3 function. Its implementation must authenticate to the target using a separate administrative identity and verify that the new credential works before publishing it.

For production, also implement:

- Idempotency and duplicate invocation handling.
- A defined rollback or recovery procedure.
- Parameter version and rotation metadata tracking.
- A bounded execution timeout.
- Concurrency control for overlapping rotations.
- Structured logs that exclude credentials.
- Explicit handling of target update success followed by Parameter Store write failure.

```python
def update_and_validate_target_credential(new_password: str) -> None:
    """
    Implement target-specific credential update and authentication validation.

    This function must raise an exception if either operation fails.
    """
    raise NotImplementedError("Implement the target-system integration")
```

The example is a building block, not a complete rotation implementation. In particular, a production implementation must persist rotation state so that a retry can determine whether the target credential was already changed.

## Idempotency and Failure Recovery

EventBridge Scheduler and Lambda provide at-least-once delivery behavior. A scheduled invocation can be retried, and duplicate executions must not cause inconsistent credentials.

Consider this failure sequence:

1. Lambda changes the database password.
2. Database authentication with the new password succeeds.
3. Lambda fails before updating Parameter Store.
4. EventBridge Scheduler retries the invocation.
5. Lambda attempts the rotation again using potentially outdated state.

Without idempotency, the retry can generate another password and leave the application and database out of sync.

### Rotation State Management

Use a durable state record to track each rotation attempt. DynamoDB is suitable when multiple rotation functions or concurrent invocations need coordination.

Example state:

```json
{
  "rotation_id": "database-prod-20261205",
  "parameter_name": "/myapp/prod/database/password",
  "status": "TARGET_UPDATED",
  "target_credential_id": "app-user-rotation-20261205",
  "started_at": "2026-12-05T02:00:00Z",
  "updated_at": "2026-12-05T02:01:00Z"
}
```

A useful state machine is:

```mermaid
stateDiagram-v2
    [*] --> STARTED
    STARTED --> CREDENTIAL_GENERATED
    CREDENTIAL_GENERATED --> TARGET_UPDATED
    TARGET_UPDATED --> TARGET_VALIDATED
    TARGET_VALIDATED --> PARAMETER_PUBLISHED
    PARAMETER_PUBLISHED --> COMPLETED

    STARTED --> FAILED
    CREDENTIAL_GENERATED --> FAILED
    TARGET_UPDATED --> RECOVERY_REQUIRED
    TARGET_VALIDATED --> RECOVERY_REQUIRED
    PARAMETER_PUBLISHED --> RECOVERY_REQUIRED

    RECOVERY_REQUIRED --> TARGET_VALIDATED
    RECOVERY_REQUIRED --> PARAMETER_PUBLISHED
```

The recovery logic should inspect the persisted state before repeating operations.

Recommended controls:

- Assign a unique rotation ID to each scheduled rotation.
- Use conditional DynamoDB writes to prevent concurrent rotations.
- Persist state transitions after successful operations.
- Make target-system operations repeatable or safely detectable.
- Use a lease or lock with an expiry time to recover from Lambda termination.
- Define how incomplete rotations are reconciled.
- Do not assume that retrying `PutParameter` alone makes the overall workflow idempotent.

Parameter Store creates a new parameter version when an existing value is overwritten. A duplicate publication can therefore create unnecessary versions even if the value is unchanged.

## Zero-Downtime Credential Rotation

Changing a password in place can interrupt applications that maintain existing connections or retrieve credentials only during startup.

Where supported, use a two-identity rotation strategy:

1. Maintain the current database user.
2. Create a replacement user with equivalent least-privilege permissions.
3. Generate and assign a new password to the replacement user.
4. Validate authentication and required database operations.
5. Publish the replacement username and password as application configuration.
6. Allow application instances to refresh credentials and establish new connections.
7. Verify that consumers have migrated.
8. Revoke the previous database user.

```mermaid
sequenceDiagram
    participant L as Rotation Lambda
    participant DB as Database
    participant SSM as Parameter Store
    participant App as Application

    L->>DB: Create replacement database user
    L->>DB: Assign new password and permissions
    L->>DB: Validate replacement credentials
    L->>SSM: Publish replacement credentials
    App->>SSM: Retrieve current credentials
    SSM-->>App: Replacement credentials
    App->>DB: Establish new connections
    DB-->>App: Authentication successful
    App-->>L: Migration health confirmed
    L->>DB: Revoke previous database user
```

This approach requires application support for credential refresh and a mechanism to determine when old connections and consumers have been retired.

If the target system supports only one active credential, use a carefully coordinated update and recovery process. Do not claim zero downtime when the target cannot accept overlapping credentials.

## Application Credential Refresh

Applications should not assume that updating Parameter Store automatically updates their in-memory configuration.

For example, a FastAPI application may retrieve its database credentials during startup and maintain a connection pool. Updating the parameter does not modify existing SQLAlchemy connections or automatically refresh the application's configuration.

Possible refresh strategies include:

| Strategy | Behavior | Consideration |
|---|---|---|
| Restart or rolling deployment | New instances retrieve the latest credentials | Operationally simple, but requires deployment coordination |
| Periodic retrieval | Application periodically reads Parameter Store | Adds API traffic and requires cache-expiry handling |
| Explicit refresh endpoint or signal | Application reloads configuration on demand | Requires authentication and operational controls |
| Sidecar or configuration agent | A separate process retrieves and distributes configuration | Adds infrastructure and synchronization complexity |

For long-running services:

- Cache credentials rather than calling Parameter Store for every request.
- Use bounded cache lifetimes.
- Refresh credentials before connection-pool replacement.
- Create new connections with the replacement credentials.
- Retire old connections after successful migration.
- Handle authentication failures without creating infinite retry loops.

For containerized workloads, use a controlled rolling deployment when application-level credential refresh is not implemented.

## EventBridge Scheduler and Lambda Infrastructure

The following CloudFormation example creates a scheduled Lambda invocation and its execution role. It assumes the Lambda function is defined elsewhere in the template.

```yaml
Resources:
  RotationFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: myapp-parameter-rotation
      Runtime: python3.12
      Handler: rotation.lambda_handler
      Role: !GetAtt RotationLambdaRole.Arn
      Timeout: 300
      MemorySize: 256
      Environment:
        Variables:
          PARAMETER_NAME: /myapp/prod/database/password
          KMS_KEY_ID: alias/myapp-ssm-key

  RotationLambdaRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: ParameterRotationAccess
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - ssm:GetParameter
                  - ssm:PutParameter
                Resource: !Sub >-
                  arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:parameter/myapp/prod/database/password
              - Effect: Allow
                Action:
                  - kms:Decrypt
                  - kms:Encrypt
                  - kms:GenerateDataKey
                Resource: !GetAtt RotationKey.Arn
              - Effect: Allow
                Action:
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                Resource: "*"

  SchedulerExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: scheduler.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: InvokeRotationLambda
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - lambda:InvokeFunction
                Resource: !GetAtt RotationFunction.Arn

  RotationSchedule:
    Type: AWS::Scheduler::Schedule
    Properties:
      Name: myapp-database-rotation
      State: ENABLED
      ScheduleExpression: cron(0 2 1 * ? *)
      ScheduleExpressionTimezone: UTC
      FlexibleTimeWindow:
        Mode: OFF
      Target:
        Arn: !GetAtt RotationFunction.Arn
        RoleArn: !GetAtt SchedulerExecutionRole.Arn
        Input: '{"rotation_type":"database"}'
        RetryPolicy:
          MaximumEventAgeInSeconds: 3600
          MaximumRetryAttempts: 2
```

`RotationKey` represents a customer-managed KMS key resource defined elsewhere in the template. Its key policy must authorize the Lambda execution role for the required cryptographic operations.

The example intentionally separates the Scheduler execution role from the Lambda execution role:

- Scheduler can invoke the Lambda function.
- Lambda can access the configured parameter and KMS key.
- Target-system permissions must be added separately.
- The Lambda role should also receive the minimum required logging permissions.

For production, add an SQS dead-letter queue to the schedule and grant the Scheduler execution role `sqs:SendMessage` on that queue. Configure CloudWatch alarms for failed invocations and rotation failures.

## Parameter Store Versioning and Rotation Metadata

Every successful overwrite creates a new parameter version. The `PutParameter` API returns the new version number.

Example:

```python
response = ssm.put_parameter(
    Name="/myapp/prod/database/password",
    Value=new_password,
    Type="SecureString",
    KeyId=KMS_KEY_ID,
    Overwrite=True,
)

parameter_version = response["Version"]
```

Record the returned version number in the rotation state record.

Parameter history can help with investigation:

```bash
aws ssm get-parameter-history \
  --name "/myapp/prod/database/password"
```

Retrieve a specific version:

```bash
aws ssm get-parameter \
  --name "/myapp/prod/database/password:3" \
  --with-decryption
```

Parameter versions are useful for auditing and recovery, but they should not be treated as a complete secret-rotation lifecycle system.

Consider the following:

- Standard parameters retain a limited number of versions.
- Old versions may eventually be removed as new versions are created.
- Historical values may remain decryptable while their versions and KMS key material are available.
- Restrict access to parameter history because it can expose old credentials.
- Do not rely on an old parameter version as the only rollback mechanism after a target credential has changed.

## Security Considerations

Credential rotation code handles plaintext secrets and privileged target-system operations. Treat the Lambda function as a sensitive security boundary.

### IAM Least Privilege

Separate permissions by responsibility:

| Component | Required access |
|---|---|
| Scheduler role | Invoke the designated rotation Lambda |
| Rotation Lambda | Read and update the designated parameter |
| Rotation Lambda | Use the designated KMS key |
| Rotation Lambda | Update and validate the target credential |
| Application role | Read only the parameters required by the application |
| Operations role | Inspect rotation state and operational metadata |

Avoid granting `ssm:*`, `kms:*`, or broad database administration permissions unless there is a documented requirement.

### KMS Encryption

Use a customer-managed KMS key when explicit control over key policies, auditability, and access separation is required.

Consider:

- Restricting decrypt permissions to the application and rotation roles that need them.
- Restricting encryption permissions to the rotation workflow.
- Reviewing key policies and IAM policies together.
- Monitoring KMS usage through CloudTrail.
- Avoiding unnecessary key-policy changes during active rotation.
- Ensuring the KMS key remains available for as long as historical parameter versions must be decrypted.

### Secret Handling

Never log:

- Current passwords.
- Newly generated passwords.
- Decrypted parameter values.
- Database connection strings containing credentials.
- API tokens or authentication headers.

Do not return credentials in Lambda responses or include them in exception messages.

Prefer retrieving administrative credentials from Secrets Manager rather than embedding them in Lambda environment variables or deployment templates.

## Monitoring and Alerting

A successful Lambda invocation does not necessarily mean the credential was rotated successfully. Monitor the complete workflow.

Useful operational signals include:

| Signal | Purpose |
|---|---|
| Rotation success count | Confirms completed rotations |
| Rotation failure count | Detects failed workflows |
| Rotation duration | Identifies slow target-system operations |
| Last successful rotation timestamp | Detects stale credentials |
| Parameter version | Confirms publication of a new value |
| Target authentication validation | Confirms the replacement credential works |
| Lambda errors and throttles | Detects execution problems |
| Scheduler invocation failures | Detects delivery problems |
| DLQ message count | Identifies exhausted retries |

Use CloudWatch metrics and structured logs. Emit rotation IDs, parameter names, target identifiers, and state transitions, but never secret values.

Example structured log:

```json
{
  "event": "credential_rotation_completed",
  "rotation_id": "database-prod-20261205",
  "parameter_name": "/myapp/prod/database/password",
  "parameter_version": 8,
  "target": "production-database",
  "duration_ms": 12450,
  "status": "success"
}
```

Configure alarms for:

- Lambda errors.
- Lambda timeouts.
- Scheduler delivery failures.
- DLQ messages.
- Rotation attempts exceeding the expected duration.
- Credentials exceeding the organization's maximum rotation age.

Parameter Store advanced parameter policies can also support expiration notifications and no-change notifications. These are useful monitoring controls, but they do not perform credential rotation.

## Reliability and Disaster Recovery

Rotation workflows should be recoverable independently of the scheduling mechanism.

Recommended controls:

- Persist rotation state outside Lambda execution memory.
- Use conditional writes to prevent concurrent rotations.
- Configure retries and an SQS DLQ.
- Retain enough diagnostic information to identify incomplete rotations.
- Define a manual recovery procedure for target updates that succeeded but parameter publication failed.
- Test recovery using a non-production target.
- Replicate required parameters and KMS keys to recovery Regions where needed.
- Ensure the recovery process does not accidentally revoke the only valid credential.

A dead-letter queue captures failed schedule invocations after retry exhaustion. It does not automatically repair the target credential or resume the rotation state machine. DLQ processing must be designed as a controlled recovery operation.

## Parameter Store vs Secrets Manager for Rotation

Parameter Store and Secrets Manager serve different operational requirements.

| Capability | Parameter Store | Secrets Manager |
|---|---|---|
| Secure storage | `SecureString` with KMS | KMS encryption |
| Parameter versioning | Supported | Supported with version staging labels |
| Native managed rotation | Not provided | Supported |
| Custom Lambda rotation | Build and operate the workflow yourself | Supported through rotation framework |
| EventBridge scheduling | Can trigger custom rotation | Can be used for custom workflows; native rotation scheduling is available |
| Database rotation integrations | Custom implementation | Native integrations for supported services |
| Rotation lifecycle | Application-defined | Managed rotation lifecycle |
| Typical use | Configuration and simpler secret-storage requirements | Credentials requiring managed rotation and lifecycle controls |

AWS recommends Secrets Manager for credentials requiring automatic rotation and richer secret lifecycle management. Parameter Store remains useful when a workload already depends on it and the organization is prepared to own the rotation workflow.

If a secret must remain accessible through Parameter Store while its lifecycle is managed by Secrets Manager, evaluate Parameter Store's integration for referencing Secrets Manager secrets rather than implementing a second independent rotation mechanism.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Updating Parameter Store before the target system | Applications receive credentials that the target rejects | Update and validate the target before publishing |
| Updating the target without a recovery strategy | Parameter Store and target credentials can become inconsistent | Persist state and implement reconciliation |
| Assuming Scheduler guarantees exactly-once execution | Duplicate rotations can occur | Implement idempotency |
| Generating a new password on every retry | Repeated updates can invalidate credentials | Persist generated rotation state |
| Logging generated passwords | Credential exposure through CloudWatch Logs | Log metadata only |
| Rotating credentials without application refresh | Existing services continue using stale credentials | Implement refresh or rolling deployment |
| Revoking the old credential immediately | Existing connections or instances may fail | Use an overlap and migration period |
| Ignoring KMS key policies | Lambda may fail to decrypt or encrypt parameters | Validate IAM and key-policy permissions |
| Treating the DLQ as automatic recovery | Failed rotations remain incomplete | Implement controlled reconciliation |
| Assuming Parameter Store provides native rotation | Credentials may never be rotated as expected | Use Secrets Manager or build and operate a complete workflow |

## Testing Strategy

Test rotation logic independently from the schedule.

### Unit Tests

Validate:

- Credential generation.
- Parameter naming and environment selection.
- State transitions.
- Duplicate invocation handling.
- Target update failure handling.
- Parameter publication failure handling.
- Secret redaction in logs.

### Integration Tests

Use a non-production database or test service to validate:

- Authentication with the replacement credential.
- Parameter Store `SecureString` publication.
- KMS authorization.
- Application retrieval of the new version.
- Connection-pool refresh.
- Recovery after partial failure.

### Failure Injection

Simulate failures at each critical boundary:

1. Parameter retrieval fails.
2. Credential generation fails.
3. Target update fails.
4. Target validation fails.
5. Parameter publication fails.
6. Lambda terminates after target update.
7. Scheduler retries the same rotation.
8. Application cannot retrieve the replacement parameter.

The workflow should either complete safely or enter a clearly identifiable recovery state.

## Official References

- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter Store PutParameter API](https://docs.aws.amazon.com/systems-manager/latest/APIReference/API_PutParameter.html)
- [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [EventBridge Scheduler Retry Policies and Dead-Letter Queues](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html)
- [Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Secrets Manager Lambda Rotation Functions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_lambda-functions.html)
- [Using Secrets Manager Secrets with Parameter Store](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_parameterstore.html)

## Key Takeaways

- Parameter Store does not provide native automatic secret rotation; Lambda and EventBridge can implement a custom workflow.
- Update and validate the target credential before publishing the replacement `SecureString` value.
- Rotation must be idempotent and recoverable because target updates and Parameter Store writes are not a single transaction.
- Applications need an explicit credential-refresh strategy to avoid authentication failures after rotation.
- Use Secrets Manager when managed credential rotation, staging labels, and supported database integrations are required.