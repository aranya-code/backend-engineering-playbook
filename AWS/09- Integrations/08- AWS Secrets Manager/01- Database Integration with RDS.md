# 01- Database Integration with RDS

## Overview

AWS Secrets Manager provides centralized storage, encryption, retrieval, and lifecycle management for sensitive information such as database credentials. Its integration with Amazon Relational Database Service (Amazon RDS) allows backend applications to retrieve database credentials securely without embedding passwords in source code, Docker images, deployment manifests, or environment-specific configuration files.

A typical backend application uses Secrets Manager to retrieve database connection details and establish connections to an RDS database such as PostgreSQL, MySQL, or MariaDB.

The integration provides several capabilities:

- Centralized storage of database credentials.
- Encryption using AWS KMS.
- Fine-grained IAM authorization.
- Automatic credential rotation using Lambda.
- Integration with RDS-managed master credentials.
- Secret versioning and staged versions.
- Client-side caching to reduce API calls and latency.

The important engineering consideration is that retrieving a secret and maintaining a database connection are separate operations. Applications must handle credential caching, connection pooling, rotation, and reconnection independently.

## Architecture

A typical application architecture uses Secrets Manager as the credential source and RDS as the database backend.

```mermaid
flowchart TD
    A[FastAPI / Django Application] --> B[AWS SDK - Boto3]
    B --> C[AWS Secrets Manager]
    C --> D[AWS KMS]
    C --> E[Secret JSON]
    E --> B
    B --> F[Database Connection Pool]
    F --> G[Amazon RDS PostgreSQL / MySQL]
    H[IAM Execution Role] --> B
    I[Secrets Manager Rotation] --> J[Lambda Rotation Function]
    J --> G
    J --> C
```

The main components have separate responsibilities:

| Component | Responsibility |
|---|---|
| AWS Secrets Manager | Stores and manages database credentials |
| AWS KMS | Encrypts and decrypts secret values |
| IAM execution role | Authorizes application access to secrets |
| Boto3 | Retrieves secrets through AWS APIs |
| Application connection pool | Maintains database connections |
| Amazon RDS | Hosts the relational database |
| Rotation Lambda | Updates database credentials and secret versions |
| Amazon CloudWatch | Monitors application and rotation operations |

## Creating Database Secrets

Secrets Manager supports storing database connection information as a JSON string.

A database secret typically contains:

```json
{
  "engine": "postgres",
  "host": "production-db.abc123.us-east-1.rds.amazonaws.com",
  "username": "app_user",
  "password": "replace-with-generated-password",
  "dbname": "application",
  "port": 5432
}
```

The exact JSON structure depends on the database engine and rotation strategy. The standard fields used by AWS rotation templates include:

| Field | Description |
|---|---|
| `engine` | Database engine identifier |
| `host` | RDS endpoint hostname |
| `username` | Database username |
| `password` | Database password |
| `dbname` | Database name |
| `port` | Database port |
| `dbInstanceIdentifier` | RDS DB instance identifier |
| `dbClusterIdentifier` | RDS DB cluster identifier |
| `masterarn` | ARN of the elevated credentials secret, where required |

Field names are case-sensitive. Additional fields can be included when the application requires connection options or environment-specific metadata.

For AWS-provided database rotation templates, use the documented secret structure for the selected database engine and rotation strategy.

Reference: [AWS Secrets Manager database secret JSON structures](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_secret_json_structure.html).

### Create a Secret Using AWS CLI

Create a local JSON file containing the database credentials:

```json
{
  "engine": "postgres",
  "host": "production-db.abc123.us-east-1.rds.amazonaws.com",
  "username": "app_user",
  "password": "replace-with-generated-password",
  "dbname": "application",
  "port": 5432
}
```

Create the secret:

```bash
aws secretsmanager create-secret \
  --name myapp/prod/database \
  --description "Production application database credentials" \
  --secret-string file://database-secret.json
```

Secrets Manager creates an initial secret version and assigns the `AWSCURRENT` staging label.

For production, generate credentials through a controlled provisioning process. Protect local files, avoid committing them to source control, and remove temporary plaintext files after use.

For workloads that require cross-account secret access or explicit KMS key control, specify an appropriate customer-managed KMS key.

### Retrieve Secret Metadata

```bash
aws secretsmanager describe-secret \
  --secret-id myapp/prod/database
```

Retrieve the secret value:

```bash
aws secretsmanager get-secret-value \
  --secret-id myapp/prod/database \
  --version-stage AWSCURRENT
```

The returned `SecretString` contains the JSON value. Avoid executing commands that print production credentials in shared terminals, CI/CD logs, or diagnostic output.

## RDS-Managed Master Credentials

Amazon RDS can manage the master user password through Secrets Manager.

When enabled, RDS:

- Generates the master password.
- Stores the password in Secrets Manager.
- Manages the associated secret.
- Supports automatic password rotation.
- Exposes the associated secret ARN and management status through RDS APIs.

This reduces the need to provision and maintain the master password independently.

Example using AWS CLI:

```bash
aws rds create-db-instance \
  --db-instance-identifier production-postgres \
  --engine postgres \
  --db-instance-class db.t3.medium \
  --allocated-storage 100 \
  --manage-master-user-password \
  --master-user-secret-kms-key-id alias/rds-secrets-key
```

The example assumes the selected RDS engine, instance class, Region, and account support the requested configuration.

To inspect the database configuration:

```bash
aws rds describe-db-instances \
  --db-instance-identifier production-postgres \
  --query "DBInstances[0].MasterUserSecret"
```

The result contains information about the managed master secret, including its ARN and status.

Important considerations:

- RDS-managed master credentials are intended for administrative database access.
- Applications should generally use dedicated database users with restricted permissions.
- RDS manages the associated secret lifecycle and rotation behavior.
- The secret can become impaired if RDS loses access to the required KMS key or permissions.
- Deleting an RDS resource with a managed master secret can also affect its associated secret and metadata.

Reference: [Password management with Amazon RDS and Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html).

## Application IAM Permissions

Applications should retrieve only the secrets they require.

A typical IAM policy for an application accessing one database secret is:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/prod/database-*"
    }
  ]
}
```

If the secret uses a customer-managed KMS key, the application role may also require `kms:Decrypt` permission.

The KMS key policy must authorize the intended access as well.

Recommended authorization boundaries:

| Identity | Responsibility |
|---|---|
| Application IAM role | Retrieve application database credentials |
| Rotation Lambda role | Read and update the rotating secret |
| RDS service integration | Manage RDS-owned master credentials |
| Deployment role | Provision database and secret infrastructure |
| Operations role | Inspect secret metadata and rotation status |

Do not grant applications access to the master database secret unless the application genuinely requires administrative access.

Use IAM roles instead of long-lived AWS access keys. For EC2, ECS, EKS, and Lambda workloads, use the appropriate workload identity mechanism.

## Retrieving Secrets with Python and Boto3

Boto3 provides the `get_secret_value` API for retrieving secret values.

Example:

```python
import json
import boto3


def get_database_credentials(secret_id: str) -> dict:
    client = boto3.client("secretsmanager")

    response = client.get_secret_value(
        SecretId=secret_id,
        VersionStage="AWSCURRENT",
    )

    secret_string = response.get("SecretString")

    if not secret_string:
        raise ValueError("Database secret does not contain SecretString")

    credentials = json.loads(secret_string)

    required_fields = {
        "host",
        "username",
        "password",
        "dbname",
        "port",
    }

    missing_fields = required_fields.difference(credentials)

    if missing_fields:
        raise ValueError(
            f"Database secret is missing required fields: {sorted(missing_fields)}"
        )

    return credentials
```

The example validates the minimum application connection fields. Engine-specific configuration should be validated separately.

### Connect to PostgreSQL

Install the required dependencies:

```bash
pip install boto3 "psycopg[binary]"
```

Example connection:

```python
import psycopg

from database_secrets import get_database_credentials


def create_database_connection():
    credentials = get_database_credentials(
        "myapp/prod/database"
    )

    return psycopg.connect(
        host=credentials["host"],
        port=int(credentials["port"]),
        dbname=credentials["dbname"],
        user=credentials["username"],
        password=credentials["password"],
        connect_timeout=10,
        sslmode="verify-full",
        sslrootcert="/etc/ssl/certs/rds-ca-bundle.pem",
    )
```

For production:

- Use the current AWS RDS CA certificate bundle.
- Validate server certificates with `verify-full`.
- Keep database connections private within the VPC where possible.
- Use connection pooling instead of creating a connection for every request.
- Apply connection and statement timeouts.
- Avoid logging the credentials dictionary.

The application also needs network connectivity to both Secrets Manager and RDS. This can be provided through NAT connectivity or a Secrets Manager interface VPC endpoint, depending on the deployment architecture.

## Client-Side Secret Caching

Retrieving a secret from Secrets Manager for every database connection or application request creates unnecessary API calls.

It also increases:

- Request latency.
- Secrets Manager API costs.
- Dependency on Secrets Manager availability.
- Risk of throttling under high application concurrency.

AWS provides a Python caching component:

```bash
pip install aws-secretsmanager-caching
```

Example:

```python
import json

import botocore.session
from aws_secretsmanager_caching import SecretCache
from aws_secretsmanager_caching import SecretCacheConfig


session = botocore.session.get_session()

client = session.create_client("secretsmanager")

cache_config = SecretCacheConfig(
    secret_refresh_interval=300
)

secret_cache = SecretCache(
    config=cache_config,
    client=client,
)


def get_database_credentials() -> dict:
    secret_string = secret_cache.get_secret_string(
        "myapp/prod/database"
    )

    if not secret_string:
        raise RuntimeError("Database secret is unavailable")

    return json.loads(secret_string)
```

The cache uses an LRU policy and refreshes values according to its configured refresh interval. Its default refresh interval is one hour.

Important considerations:

- A cached secret can remain stale after rotation.
- Cache refresh does not automatically replace existing database connections.
- A cache refresh failure can affect the application's ability to obtain current credentials.
- The caching library does not provide a complete security-hardened secret storage mechanism.
- Applications should define their own behavior for stale credentials and refresh failures.

Reference: [AWS Secrets Manager Python caching component](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_cache-python.html).

## Django Integration

Django applications commonly establish database connections through Django's database configuration.

Secrets Manager can provide the credentials without storing passwords in `settings.py` or `.env` files.

Example:

```python
import json
import os

import boto3


def load_database_secret():
    client = boto3.client("secretsmanager")

    response = client.get_secret_value(
        SecretId=os.environ["DATABASE_SECRET_ARN"]
    )

    return json.loads(response["SecretString"])


database_secret = load_database_secret()

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": database_secret["dbname"],
        "USER": database_secret["username"],
        "PASSWORD": database_secret["password"],
        "HOST": database_secret["host"],
        "PORT": database_secret["port"],
        "CONN_MAX_AGE": 60,
        "OPTIONS": {
            "sslmode": "verify-full",
            "sslrootcert": "/etc/ssl/certs/rds-ca-bundle.pem",
            "connect_timeout": 10,
        },
    }
}
```

This example retrieves the secret during Django settings initialization.

Consequently:

- The secret is not refreshed automatically after application startup.
- Existing database connections continue using their established authentication sessions.
- Restarting or recycling application workers may be necessary to apply new credentials.
- A deployment or worker lifecycle strategy should be coordinated with credential rotation.

For larger Django deployments, consider a dedicated secret provider and connection lifecycle strategy rather than embedding secret retrieval directly into multiple settings modules.

Avoid retrieving secrets during every HTTP request.

## FastAPI Integration

FastAPI applications can load database credentials through a dependency or application lifespan initialization.

For connection pools, retrieve the credentials during application startup and initialize the pool using the resulting configuration.

A simplified SQLAlchemy example:

```python
import json
import os
from contextlib import asynccontextmanager

import boto3
from fastapi import FastAPI
from sqlalchemy.ext.asyncio import (
    async_sessionmaker,
    create_async_engine,
)


def load_database_secret() -> dict:
    client = boto3.client("secretsmanager")

    response = client.get_secret_value(
        SecretId=os.environ["DATABASE_SECRET_ARN"]
    )

    return json.loads(response["SecretString"])


@asynccontextmanager
async def lifespan(app: FastAPI):
    secret = load_database_secret()

    database_url = (
        "postgresql+asyncpg://"
        f"{secret['username']}:{secret['password']}"
        f"@{secret['host']}:{secret['port']}"
        f"/{secret['dbname']}"
    )

    engine = create_async_engine(
        database_url,
        pool_size=10,
        max_overflow=5,
        pool_pre_ping=True,
        pool_recycle=1800,
    )

    app.state.database_engine = engine
    app.state.database_sessions = async_sessionmaker(
        engine,
        expire_on_commit=False,
    )

    try:
        yield
    finally:
        await engine.dispose()


app = FastAPI(lifespan=lifespan)
```

For production, URL-encode credentials when constructing a database URL or use SQLAlchemy's `URL.create()` to avoid parsing errors caused by special characters in passwords.

This example loads the secret once during application startup. It does not implement automatic credential refresh or pool replacement after rotation.

## Database Connection Pooling and Rotation

Secrets Manager rotation changes the credential stored in the secret and updates the corresponding database credential. It does not automatically update application connection pools.

A database connection authenticated before rotation may continue working because the database has already authenticated that session. However, new connections using the old password may fail after the old credential is revoked.

A production application must coordinate:

- Secret refresh.
- Connection-pool replacement.
- New connection authentication.
- Existing connection retirement.
- Rotation completion and old credential revocation.

### Recommended Connection Lifecycle

```mermaid
sequenceDiagram
    participant App as Application
    participant Cache as Secret Cache
    participant SM as Secrets Manager
    participant Pool as Connection Pool
    participant DB as RDS

    App->>Cache: Request database credentials
    Cache->>SM: GetSecretValue if cache expired
    SM-->>Cache: AWSCURRENT credentials
    Cache-->>App: Current credentials
    App->>Pool: Initialize or refresh pool
    Pool->>DB: Authenticate new connections
    DB-->>Pool: Connection established
    Note over SM,DB: Credential rotation occurs
    App->>Cache: Refresh secret
    Cache->>SM: Retrieve AWSCURRENT
    SM-->>Cache: Replacement credentials
    App->>Pool: Create replacement pool
    Pool->>DB: Authenticate using replacement credentials
    DB-->>Pool: Authentication successful
    App->>Pool: Retire old connections
```

The application should not destroy its existing pool until it has verified that the replacement pool can establish connections.

For rolling deployments, ensure that all application instances can retrieve the new secret before the old database credential is revoked.

## Automatic Secret Rotation

Secrets Manager supports automatic database credential rotation through Lambda.

Rotation updates both:

1. The database credential.
2. The secret value stored in Secrets Manager.

Secrets Manager uses staging labels to manage secret versions.

| Staging label | Purpose |
|---|---|
| `AWSCURRENT` | Current active secret version |
| `AWSPENDING` | Candidate secret version being tested during rotation |
| `AWSPREVIOUS` | Previous current version |

### Rotation Architecture

```mermaid
flowchart TD
    A[Secrets Manager Rotation Schedule] --> B[Rotation Lambda]
    B --> C[Create AWSPENDING Version]
    C --> D[Update Database Credential]
    D --> E[Test AWSPENDING Credentials]
    E --> F[Promote AWSPENDING to AWSCURRENT]
    F --> G[Move Previous Version to AWSPREVIOUS]
    G --> H[Application Retrieves AWSCURRENT]
```

Secrets Manager rotation uses a multi-step Lambda workflow. The standard rotation sequence is:

| Step | Responsibility |
|---|---|
| `createSecret` | Create the pending credential version |
| `setSecret` | Apply the pending credential to the database |
| `testSecret` | Verify that the pending credential can authenticate |
| `finishSecret` | Promote the pending version to current |

The rotation function uses the `ClientRequestToken` to identify the version being rotated. This helps make rotation steps idempotent.

### Rotation Strategies

Secrets Manager supports two common database rotation strategies.

| Strategy | Description | Considerations |
|---|---|---|
| Single-user rotation | Updates the password of the existing database user | Simpler, but applications must handle the transition to the new password |
| Alternating-users rotation | Maintains two database users and alternates which user is active | Allows credential overlap and can reduce connection disruption |

**Single-user rotation**

The password for one database user is changed. Existing authenticated sessions may continue, but new connections using the old password can fail after rotation.

Use this approach when:

- The application can refresh credentials reliably.
- The database user can change its own password or the rotation function has sufficient privileges.
- A short credential transition is operationally acceptable.

**Alternating-users rotation**

Two users have equivalent application permissions. Secrets Manager alternates between them during rotation.

For example:

```text
app_user
app_user_clone
```

The rotation function updates the inactive user and validates its credentials before promoting the new secret version.

Use this approach when:

- Applications need overlapping credentials.
- Connection pools cannot be replaced instantaneously.
- The database supports the required user-management operations.
- The rotation function can safely maintain equivalent privileges.

The alternating-users strategy requires an elevated credentials secret, commonly referenced through `masterarn`, for operations that need administrative privileges.

Reference: [Automatic database secret rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html).

## Network Connectivity for Rotation Lambda

If the RDS database is deployed in private subnets, the rotation Lambda must be able to connect to it.

The rotation function also needs access to Secrets Manager.

A typical architecture is:

```mermaid
flowchart TD
    A[Secrets Manager] --> B[Rotation Lambda]
    B --> C[Private Subnet]
    C --> D[RDS Security Group]
    D --> E[Private RDS Database]
    B --> F[Secrets Manager VPC Endpoint]
    F --> A
```

Networking requirements:

- Place the rotation Lambda in subnets that can route to the RDS database.
- Allow the Lambda security group to reach the database security group on the database port.
- Allow the RDS security group to accept traffic from the Lambda security group.
- Provide connectivity to Secrets Manager through NAT or an interface VPC endpoint.
- Configure DNS resolution and security groups for interface endpoints.
- Ensure the Lambda execution role has the required permissions.

Example security-group rules:

| Source | Destination | Port | Purpose |
|---|---|---:|---|
| Rotation Lambda security group | RDS security group | 5432 | PostgreSQL rotation |
| Application security group | RDS security group | 5432 | Application database connections |
| Rotation Lambda security group | Secrets Manager endpoint security group | 443 | Retrieve and update secrets |

For MySQL and MariaDB, use the appropriate database port, typically `3306`.

Avoid exposing RDS publicly merely to allow a rotation function to connect.

## CloudFormation Integration

CloudFormation can create Secrets Manager secrets, configure RDS resources, and associate a secret with a database rotation function.

For application-managed credentials, a secret resource can be created independently:

```yaml
Resources:
  DatabaseCredentials:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: myapp/prod/database
      Description: Application database credentials
      KmsKeyId: !GetAtt DatabaseSecretKey.Arn
      GenerateSecretString:
        SecretStringTemplate: '{"username":"app_user"}'
        GenerateStringKey: password
        PasswordLength: 32
        ExcludeCharacters: '"@/\'
```

This creates a secret containing a username and a generated password. The target database user must be provisioned with a matching password through a separate controlled workflow before the application can authenticate.

For RDS-managed master credentials, use the RDS `ManageMasterUserPassword` configuration instead of independently managing the master password.

For automatic rotation, CloudFormation supports the `AWS::SecretsManager::RotationSchedule` resource.

A conceptual resource configuration is:

```yaml
Resources:
  DatabaseRotation:
    Type: AWS::SecretsManager::RotationSchedule
    Properties:
      SecretId: !Ref DatabaseCredentials
      RotationRules:
        AutomaticallyAfterDays: 30
      HostedRotationLambda:
        RotationType: PostgreSQLSingleUser
        RotationLambdaName: myapp-postgres-rotation
        VpcSubnetIds: subnet-0123456789abcdef0,subnet-0123456789abcdef1
        VpcSecurityGroupIds: sg-0123456789abcdef0
```

This illustrates the hosted rotation configuration. Validate the rotation type, required properties, VPC configuration, and permissions against the current CloudFormation resource reference before deployment.

For a secret already associated with an RDS target, use the appropriate secret target attachment where required by the rotation configuration.

References:

- [AWS::SecretsManager::Secret](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-secret.html)
- [AWS::SecretsManager::RotationSchedule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-rotationschedule.html)
- [AWS::SecretsManager::SecretTargetAttachment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-secretsmanager-secrettargetattachment.html)

## AWS CDK Integration with Python

AWS CDK can define the secret, RDS database, and associated infrastructure.

Example of creating a Secrets Manager secret:

```python
from aws_cdk import (
    Stack,
    aws_kms as kms,
    aws_secretsmanager as secretsmanager,
)
from constructs import Construct


class DatabaseSecretsStack(Stack):

    def __init__(self, scope: Construct, construct_id: str, **kwargs):
        super().__init__(scope, construct_id, **kwargs)

        encryption_key = kms.Key(
            self,
            "DatabaseSecretKey",
            enable_key_rotation=True,
        )

        database_secret = secretsmanager.Secret(
            self,
            "DatabaseCredentials",
            secret_name="myapp/prod/database",
            description="Application database credentials",
            encryption_key=encryption_key,
            generate_secret_string=(
                secretsmanager.SecretStringGenerator(
                    secret_string_template='{"username":"app_user"}',
                    generate_string_key="password",
                    password_length=32,
                    exclude_characters='"@/\\',
                )
            ),
        )
```

The example creates a secret but does not provision the corresponding database user or configure rotation.

For production, separate the administrative database credential from application credentials and grant the application role access only to its own secret.

When creating an RDS instance with CDK, evaluate the RDS `Credentials` configuration and its managed Secrets Manager integration rather than manually creating a master password.

## Using IAM Database Authentication

Secrets Manager is not the only way to authenticate applications to RDS.

Amazon RDS supports IAM database authentication for supported database engines and configurations.

With IAM authentication:

- The application obtains temporary AWS credentials through its workload identity.
- The application generates a short-lived database authentication token.
- The token is used as the database password during connection establishment.
- The database validates the token through IAM authentication integration.

| Feature | Secrets Manager credentials | IAM database authentication |
|---|---|---|
| Authentication material | Stored database username and password | Short-lived authentication token |
| Credential storage | Secrets Manager | No long-lived database password required by the application |
| Rotation | Managed or custom secret rotation | Temporary tokens expire automatically |
| Application integration | Retrieve and cache secret | Generate token when opening connections |
| Database permissions | Database grants | Database grants plus IAM authorization |
| Operational complexity | Secret lifecycle and rotation | Token generation and connection lifecycle |

IAM database authentication can reduce password-management requirements, but it does not eliminate database authorization or connection-pooling concerns.

Tokens are valid for a limited period and are used when establishing a connection. Existing authenticated connections do not need a new token for every query.

Use IAM database authentication when the database engine, workload, and connection model support it and the operational requirements justify the integration.

Reference: [IAM database authentication for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html).

## Monitoring and Troubleshooting

Monitor secret retrieval, rotation, database authentication, and application connection-pool health separately.

Useful signals include:

| Signal | What it indicates |
|---|---|
| `GetSecretValue` API errors | Application cannot retrieve credentials |
| Secrets Manager rotation status | Whether rotation is successful or impaired |
| Lambda errors and timeouts | Rotation function execution failures |
| CloudWatch database metrics | Database load and connection pressure |
| Database authentication failures | Stale or incorrect credentials |
| Connection-pool exhaustion | Application connection management problems |
| KMS access-denied events | Encryption authorization problems |
| Rotation duration | Slow or degraded rotation workflow |

Useful commands:

Inspect the secret:

```bash
aws secretsmanager describe-secret \
  --secret-id myapp/prod/database
```

Inspect secret versions:

```bash
aws secretsmanager list-secret-version-ids \
  --secret-id myapp/prod/database
```

Retrieve the current secret:

```bash
aws secretsmanager get-secret-value \
  --secret-id myapp/prod/database \
  --version-stage AWSCURRENT
```

Inspect RDS-managed secret status:

```bash
aws rds describe-db-instances \
  --db-instance-identifier production-postgres \
  --query "DBInstances[0].MasterUserSecret"
```

Common problems:

| Problem | Likely cause | Recommended investigation |
|---|---|---|
| `AccessDeniedException` | Missing `secretsmanager:GetSecretValue` | Inspect the application IAM role |
| KMS access denied | Key policy or IAM authorization failure | Review the KMS key policy and CloudTrail |
| Secret not found | Incorrect secret ARN, name, account, or Region | Verify the secret metadata |
| Database connection timeout | Security group, routing, DNS, or subnet problem | Validate network connectivity |
| Authentication failure after rotation | Application is using stale credentials | Refresh the secret and replace affected connections |
| Rotation Lambda timeout | Database connectivity or rotation logic problem | Inspect Lambda logs and network configuration |
| Rotation status impaired | Missing permissions or inaccessible KMS key | Inspect RDS and Secrets Manager configuration |
| Connection pool exhaustion | Excessive connection creation or incomplete pool cleanup | Review pool sizing and lifecycle management |

Use CloudTrail to audit Secrets Manager API operations and KMS activity. Do not enable diagnostic logging that exposes secret values or database connection strings.

## Security Best Practices

### IAM and KMS

- Use workload IAM roles instead of static AWS credentials.
- Restrict `GetSecretValue` to specific secret ARNs.
- Use customer-managed KMS keys when explicit key control is required.
- Restrict `kms:Decrypt` to identities that genuinely need it.
- Review key policies and IAM policies together.
- Avoid granting application services access to administrative database credentials.

### Database Security

- Create dedicated database users for applications.
- Grant only the SQL privileges required by each service.
- Keep RDS instances private unless public access is explicitly justified.
- Enforce TLS certificate validation.
- Restrict database access using security groups.
- Use separate credentials for production, staging, and development.

### Application Security

- Never log secret values.
- Do not include passwords in exception messages.
- Avoid storing credentials in container images or source repositories.
- Use bounded client-side secret caching.
- Refresh credentials after rotation.
- Avoid sharing decrypted credentials across unrelated services.
- Protect debugging endpoints and application diagnostics.

## High Availability and Disaster Recovery

Secrets Manager and RDS are separate service dependencies. A highly available database does not eliminate the application's dependency on successful secret retrieval.

Recommended controls:

- Deploy RDS using an appropriate Multi-AZ configuration.
- Keep application and database networking highly available.
- Use regional Secrets Manager access appropriate to the deployment architecture.
- Cache secrets to reduce unnecessary runtime API dependencies.
- Define a bounded stale-secret policy for temporary Secrets Manager failures.
- Replicate secrets to recovery Regions when cross-Region recovery requires them.
- Ensure KMS keys and permissions are available in recovery Regions.
- Test database restoration and credential retrieval together.
- Document how to recover when rotation succeeds partially.

Secrets Manager replication does not replace database disaster recovery. A replicated credential is useful only if it corresponds to a valid credential in the recovered database environment.

## Cost and Performance Considerations

Secrets Manager pricing includes secret storage and API usage. Excessive retrieval can increase cost and create unnecessary service dependency.

Optimize integration through:

- Client-side caching.
- Retrieving secrets during controlled application initialization.
- Avoiding secret retrieval for every HTTP request.
- Reusing database connection pools.
- Choosing an appropriate cache refresh interval.
- Monitoring API request volume.
- Avoiding duplicate secrets for identical credentials unless isolation requires them.

Connection-pool sizing is also important. If each application instance creates a large pool, the combined connection count can exceed the RDS database connection capacity.

For example, ten application instances with a pool size of 20 can create up to 200 database connections, excluding administrative and background-worker connections.

Calculate pool capacity across all application instances, Celery workers, scheduled jobs, and other consumers.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Hardcoding database credentials | Credentials leak through source code and deployment artifacts | Retrieve credentials from Secrets Manager |
| Using the RDS master user in applications | Excessive database privileges | Create dedicated application users |
| Retrieving secrets on every request | Increased latency and API cost | Use client-side caching |
| Assuming secret rotation updates connection pools | New connections may continue using stale credentials | Implement explicit pool refresh |
| Logging secret JSON | Credential exposure | Log metadata only |
| Ignoring KMS key policies | Secret retrieval or rotation fails | Validate both IAM and key-policy authorization |
| Placing rotation Lambda outside database network access | Rotation cannot update or validate credentials | Configure VPC networking and security groups |
| Revoking the old credential too early | Existing application instances may fail | Coordinate rotation and consumer migration |
| Using a shared secret across environments | Development and production credentials become coupled | Isolate secrets by environment |
| Ignoring connection-pool capacity | RDS connection exhaustion | Calculate aggregate connection usage |
| Treating secret replication as database replication | Recovery environment may have invalid credentials | Coordinate database and secret recovery |

## Official References

- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Amazon RDS and Secrets Manager Integration](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [Database Secret JSON Structure](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_secret_json_structure.html)
- [Retrieve Secrets Using Python](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets-python.html)
- [Python Client-Side Caching](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_cache-python.html)
- [Automatic Database Secret Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html)
- [Secrets Manager Rotation Function Templates](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_available-rotation-templates.html)
- [IAM Database Authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)

## Key Takeaways

- Secrets Manager centralizes RDS database credentials and provides KMS encryption, IAM authorization, versioning, and automatic rotation.
- Applications should use dedicated database users rather than RDS master credentials.
- Client-side caching reduces API latency and cost, but applications must explicitly refresh credentials and database connection pools after rotation.
- Automatic rotation must update and validate both the database credential and the corresponding secret version.
- Production integration requires least-privilege access, secure networking, TLS validation, connection-pool management, monitoring, and coordinated disaster recovery.