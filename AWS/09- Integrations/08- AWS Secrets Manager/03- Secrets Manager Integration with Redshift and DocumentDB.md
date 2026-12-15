# 03- Secrets Manager Integration with Redshift and DocumentDB

## Overview

AWS Secrets Manager integrates with Amazon Redshift and Amazon DocumentDB to securely store, retrieve, and rotate database credentials. It removes the need to embed passwords in application configuration, container images, deployment manifests, or source code.

Both services support managed credential integration, but their capabilities and operational behavior differ:

- **Amazon Redshift** can manage its provisioned cluster or Serverless namespace admin credentials through Secrets Manager. It generates the password, stores it in a secret, and manages its rotation.
- **Amazon DocumentDB** can manage the primary user password through Secrets Manager. It generates and stores the password and rotates it automatically.
- **Application-specific database credentials** can also be stored in Secrets Manager. These credentials may require a separate rotation workflow, depending on the database and credential type.

A production integration should address more than secret storage. Applications must retrieve credentials using IAM roles, handle credential caching, establish secure database connections, recover from rotation events, and avoid exposing secrets through logs or diagnostics.

This document covers the managed integrations, application access patterns, rotation strategies, security controls, and operational considerations for both database services.

## Architecture

A typical application retrieves its database credentials from Secrets Manager at runtime and uses them to establish a database connection.

```mermaid
flowchart TD
    A[Backend Application] --> B[IAM Execution Role]
    B --> C[AWS Secrets Manager]
    C --> D[AWS KMS]
    C --> E[Database Credentials]
    E --> F[Amazon Redshift]
    E --> G[Amazon DocumentDB]

    H[Managed Rotation] --> C
    H --> F
    H --> G

    I[CloudTrail and CloudWatch] --> C
    I --> H
```

The application does not need direct permission to modify database credentials. Its normal responsibility is limited to retrieving the required secret and connecting to the database.

Credential rotation is a separate privileged workflow. Depending on the database, it may be managed by the database service or implemented using a Secrets Manager rotation Lambda.

## Integration Models

Secrets Manager supports two primary integration models.

### Service-managed credentials

The database service manages the primary or administrative credentials and maintains the associated secret.

| Database | Managed credential | Default rotation behavior |
|---|---|---|
| Amazon Redshift provisioned cluster | Admin password | Every 30 days |
| Amazon Redshift Serverless | Admin password | Every 30 days |
| Amazon DocumentDB | Primary user password | Every 7 days |

The default schedules are service-managed defaults and can be changed where supported.

Advantages:

- Database credentials are generated and stored automatically.
- Credential rotation is integrated with the database service.
- No custom rotation Lambda is required for the managed credential.
- Secret lifecycle is associated with the database resource.

Limitations:

- Managed credentials generally represent administrative or primary users, not application-specific least-privilege users.
- Applications still need to retrieve and refresh credentials.
- Service-specific lifecycle restrictions apply.
- Deleting the database resource can affect the associated managed secret.

### Application-managed credentials

An application-specific database user is created separately. Its credentials are stored in Secrets Manager and retrieved by the application.

This model is useful when applications require different database permissions or independent credential lifecycles.

Advantages:

- Supports least-privilege database access.
- Allows different applications to use different database users.
- Separates application credentials from administrative credentials.
- Supports custom rotation and credential lifecycle policies.

Limitations:

- Database user creation and permission management remain the responsibility of the database administrator or automation.
- Rotation must update both the database and the secret.
- Applications must handle credential refresh and existing connection replacement.
- Custom rotation introduces additional operational complexity.

For production systems, use service-managed credentials for administrative access where appropriate, and create dedicated application users for normal application traffic.

## Amazon Redshift Integration

Amazon Redshift is a managed data warehouse used for analytical workloads, reporting, and large-scale SQL processing.

Secrets Manager integrates with Redshift in two distinct ways:

- Managing the admin password for a provisioned cluster or Serverless namespace.
- Storing credentials used by applications, query clients, and the Redshift Data API.

These approaches should not be treated as interchangeable.

### Managed admin credentials

When managed credentials are enabled, Redshift generates the admin password and stores it in Secrets Manager.

The database service manages the password and updates the associated secret during rotation.

This avoids manually generating, distributing, and periodically replacing the administrative password.

#### Provisioned clusters

A provisioned Redshift cluster can use Secrets Manager to manage its master user password.

The integration can be configured when creating a cluster or when modifying its admin credentials.

Example CLI operation:

```bash
aws redshift modify-cluster \
    --cluster-identifier analytics-cluster \
    --manage-master-password
```

The operation enables managed master-password management for the specified cluster, subject to the cluster's supported configuration and the caller's IAM permissions.

To inspect the cluster configuration:

```bash
aws redshift describe-clusters \
    --cluster-identifier analytics-cluster \
    --query 'Clusters[0].{
        ClusterIdentifier:ClusterIdentifier,
        MasterUsername:MasterUsername,
        SecretArn:MasterPasswordSecretArn
    }'
```

The returned secret ARN identifies the managed credential secret.

#### Redshift Serverless

Redshift Serverless namespaces also support managed admin credentials.

The namespace can be configured to use Secrets Manager when it is created or when its admin credentials are modified.

The following example illustrates inspecting namespace information:

```bash
aws redshift-serverless get-namespace \
    --namespace-name analytics-namespace \
    --query 'namespace.{
        NamespaceName:namespaceName,
        AdminUsername:adminUsername,
        SecretArn:adminPasswordSecretArn
    }'
```

Use the returned secret ARN when configuring application access.

The exact available response fields depend on the API response and service configuration.

#### Rotation behavior

Redshift manages rotation for its service-managed admin secret.

By default, the password is rotated every 30 days. Manual rotation can also be initiated through Secrets Manager.

```bash
aws secretsmanager rotate-secret \
    --secret-id "$REDSHIFT_SECRET_ARN"
```

Important operational behavior:

- Redshift updates the database password and the associated secret.
- Applications retrieving the secret during rotation may temporarily receive the previous credential version.
- A paused provisioned cluster can cause an automatic rotation attempt to fail.
- When automatic rotation fails because the cluster is paused, the rotation schedule must be restarted after the cluster resumes.
- A Serverless namespace without an associated workgroup can also cause rotation failure.

Monitor rotation status rather than assuming that the configured schedule guarantees successful rotation.

Reference: [Managing Amazon Redshift admin passwords using Secrets Manager](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-secrets-manager-integration.html).

### Application-specific Redshift credentials

Administrative credentials should not normally be used by application workloads.

Create a dedicated database user with only the required permissions, then store that user's credentials in Secrets Manager.

Example secret structure:

```json
{
  "engine": "redshift",
  "host": "analytics-cluster.abc123.us-east-1.redshift.amazonaws.com",
  "username": "reporting_app",
  "password": "REPLACE_WITH_GENERATED_PASSWORD",
  "dbname": "analytics",
  "port": 5439
}
```

For Redshift Serverless, the secret should contain the connection information appropriate to the namespace and workgroup.

The exact JSON fields required depend on the integration. Secrets Manager rotation templates expect a documented database secret structure.

Reference: [JSON structure of Secrets Manager secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_secret_json_structure.html).

### Retrieve Redshift credentials with Boto3

The application execution role should have permission to retrieve the specific secret.

```python
import json
import os

import boto3


class RedshiftSecretProvider:
    def __init__(self, secret_arn: str, region_name: str):
        self.secret_arn = secret_arn
        self.client = boto3.client(
            "secretsmanager",
            region_name=region_name,
        )

    def get_credentials(self) -> dict:
        response = self.client.get_secret_value(
            SecretId=self.secret_arn,
        )

        secret_string = response.get("SecretString")

        if not secret_string:
            raise RuntimeError(
                "Redshift credentials are not available as SecretString"
            )

        credentials = json.loads(secret_string)

        required_fields = {
            "host",
            "username",
            "password",
            "dbname",
        }

        missing_fields = required_fields.difference(credentials)

        if missing_fields:
            raise ValueError(
                f"Redshift secret is missing required fields: "
                f"{', '.join(sorted(missing_fields))}"
            )

        return credentials


provider = RedshiftSecretProvider(
    secret_arn=os.environ["REDSHIFT_SECRET_ARN"],
    region_name=os.environ.get("AWS_REGION", "us-east-1"),
)

credentials = provider.get_credentials()
```

The example retrieves credentials but does not implement caching. A production application should use a cache with a bounded lifetime and refresh credentials when required.

### Connect using psycopg

Redshift supports PostgreSQL-compatible SQL connectivity through supported PostgreSQL drivers.

The following example uses `psycopg`:

```python
import psycopg


def connect_to_redshift(credentials: dict):
    return psycopg.connect(
        host=credentials["host"],
        port=int(credentials.get("port", 5439)),
        dbname=credentials["dbname"],
        user=credentials["username"],
        password=credentials["password"],
        connect_timeout=10,
        sslmode="verify-full",
    )
```

For `sslmode="verify-full"`, configure the appropriate trusted certificate authority and ensure the hostname matches the certificate.

Production considerations:

- Use TLS for database connections.
- Set connection and statement timeouts.
- Use connection pooling where appropriate.
- Avoid opening a new database connection for every API request.
- Do not use the Redshift admin account for routine application queries.
- Validate network access through security groups, routing, and the database endpoint.

### Redshift Data API integration

The Redshift Data API allows applications to execute SQL without maintaining a persistent database connection.

It is useful for:

- Serverless application workloads.
- Event-driven processing.
- Lambda-based data operations.
- Asynchronous query execution.
- Applications that do not require a continuously maintained database connection.

The Data API supports credentials retrieved from Secrets Manager.

Example:

```python
import os

import boto3


client = boto3.client("redshift-data")

response = client.execute_statement(
    ClusterIdentifier=os.environ["REDSHIFT_CLUSTER_ID"],
    Database="analytics",
    SecretArn=os.environ["REDSHIFT_SECRET_ARN"],
    Sql="SELECT current_user, current_database();",
)

statement_id = response["Id"]

print(f"Statement submitted: {statement_id}")
```

For Redshift Serverless, use the workgroup identifier instead of the provisioned cluster identifier:

```python
response = client.execute_statement(
    WorkgroupName=os.environ["REDSHIFT_WORKGROUP"],
    Database="analytics",
    SecretArn=os.environ["REDSHIFT_SECRET_ARN"],
    Sql="SELECT current_user, current_database();",
)
```

The application role requires permission to execute the relevant Redshift Data API operations and retrieve the secret through the supported integration.

The Data API is asynchronous. Submission does not mean that the SQL statement has completed.

Poll the statement status or use an appropriate event-driven completion workflow:

```python
import time


def wait_for_statement(client, statement_id: str):
    while True:
        result = client.describe_statement(
            Id=statement_id,
        )

        status = result["Status"]

        if status == "FINISHED":
            return result

        if status in {"FAILED", "ABORTED"}:
            raise RuntimeError(
                f"Redshift statement {status}: "
                f"{result.get('Error', 'No error details available')}"
            )

        time.sleep(2)
```

For long-running workloads, avoid excessive polling. Use bounded exponential backoff or an event-driven completion mechanism.

Reference: [How Amazon Redshift uses Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_how-services-use-secrets_RS.html).

## Amazon DocumentDB Integration

Amazon DocumentDB is a managed document database with MongoDB compatibility.

Secrets Manager integrates with DocumentDB to manage the primary user password and to store application-specific database credentials.

### Managed primary user credentials

When managed password management is enabled, DocumentDB:

1. Generates the primary user's password.
2. Stores the credentials in Secrets Manager.
3. Associates the secret with the database cluster.
4. Rotates the password according to the configured schedule.

The default rotation interval is seven days.

This is useful for managing the primary database user's password without manually distributing or updating it.

Example CLI operation:

```bash
aws docdb modify-db-cluster \
    --db-cluster-identifier documentdb-cluster \
    --manage-master-user-password
```

Inspect the cluster configuration:

```bash
aws docdb describe-db-clusters \
    --db-cluster-identifier documentdb-cluster \
    --query 'DBClusters[0].{
        ClusterIdentifier:DBClusterIdentifier,
        MasterUsername:MasterUsername,
        SecretArn:MasterUserSecret.SecretArn,
        SecretStatus:MasterUserSecret.SecretStatus
    }'
```

The returned secret ARN identifies the managed primary-user credential secret.

DocumentDB also supports specifying a customer-managed KMS key for secret encryption where required.

Reference: [Password management with Amazon DocumentDB and Secrets Manager](https://docs.aws.amazon.com/documentdb/latest/devguide/docdb-secrets-manager.html).

### Managed credential limitations

DocumentDB managed primary-user password integration has service-specific limitations.

For example:

- It is not supported for clusters that are part of a DocumentDB global database.
- It is not supported for DocumentDB cross-Region read replicas.
- Applications still need to refresh credentials after rotation.
- The managed primary user should not be used as the normal application identity.

Check the current DocumentDB documentation before applying managed credentials to specialized cluster topologies.

### Application-specific DocumentDB credentials

A production application should normally use a dedicated database user.

For example, a document-processing service may need permission to read and write only a specific application database.

Its secret can use the following structure:

```json
{
  "engine": "mongo",
  "host": "documentdb-cluster.cluster-abc123.us-east-1.docdb.amazonaws.com",
  "username": "document_processor",
  "password": "REPLACE_WITH_GENERATED_PASSWORD",
  "port": 27017,
  "dbname": "documents",
  "ssl": true,
  "dbClusterIdentifier": "documentdb-cluster"
}
```

The `engine`, `host`, `username`, and `password` fields are important for the standard DocumentDB rotation templates.

Additional fields can be included for application configuration.

For automatic rotation through the provided templates, follow the documented secret structure and required cluster metadata.

Reference: [JSON structure of Secrets Manager secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_secret_json_structure.html).

### Retrieve DocumentDB credentials with Boto3

```python
import json
import os

import boto3


class DocumentDBSecretProvider:
    def __init__(self, secret_arn: str, region_name: str):
        self.secret_arn = secret_arn
        self.client = boto3.client(
            "secretsmanager",
            region_name=region_name,
        )

    def get_credentials(self) -> dict:
        response = self.client.get_secret_value(
            SecretId=self.secret_arn,
        )

        secret_string = response.get("SecretString")

        if not secret_string:
            raise RuntimeError(
                "DocumentDB credentials are not available as SecretString"
            )

        credentials = json.loads(secret_string)

        required_fields = {
            "host",
            "username",
            "password",
        }

        missing_fields = required_fields.difference(credentials)

        if missing_fields:
            raise ValueError(
                f"DocumentDB secret is missing required fields: "
                f"{', '.join(sorted(missing_fields))}"
            )

        return credentials


provider = DocumentDBSecretProvider(
    secret_arn=os.environ["DOCUMENTDB_SECRET_ARN"],
    region_name=os.environ.get("AWS_REGION", "us-east-1"),
)

credentials = provider.get_credentials()
```

The provider retrieves credentials but does not cache them. Production services should avoid retrieving the secret on every database operation.

### Connect using PyMongo

DocumentDB requires TLS configuration according to the cluster's security configuration.

Download the current AWS DocumentDB CA bundle from the official AWS documentation and include it in the application's trusted certificate configuration.

```python
import os

from pymongo import MongoClient


def connect_to_documentdb(credentials: dict) -> MongoClient:
    ca_bundle = os.environ["DOCUMENTDB_CA_BUNDLE"]

    return MongoClient(
        host=credentials["host"],
        port=int(credentials.get("port", 27017)),
        username=credentials["username"],
        password=credentials["password"],
        authSource=credentials.get("authSource", "admin"),
        tls=True,
        tlsCAFile=ca_bundle,
        serverSelectionTimeoutMS=10_000,
        connectTimeoutMS=10_000,
        socketTimeoutMS=30_000,
        retryWrites=False,
    )
```

The connection uses `admin` as the default authentication database. Override `authSource` when the database user is configured in a different authentication database.

The `retryWrites=False` setting is appropriate for DocumentDB configurations that do not support MongoDB retryable writes.

Use the compatibility documentation for the specific DocumentDB engine version to validate driver behavior and supported MongoDB features.

Reference: [Amazon DocumentDB MongoDB compatibility](https://docs.aws.amazon.com/documentdb/latest/devguide/mongo-apis.html).

### Use the connection in a backend service

A FastAPI application can initialize the MongoDB client during application startup and close it during shutdown.

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI):
    credentials = documentdb_secret_provider.get_credentials()

    client = connect_to_documentdb(credentials)

    try:
        client.admin.command("ping")
        app.state.documentdb_client = client
        yield
    finally:
        client.close()


app = FastAPI(lifespan=lifespan)


@app.get("/health/database")
def database_health(request: Request):
    client = request.app.state.documentdb_client
    client.admin.command("ping")

    return {"database": "available"}
```

This example demonstrates application lifecycle management, not automatic credential refresh.

If credentials rotate while the process is running, the existing client may continue using connections authenticated with the old credentials. The application must refresh the secret and establish new authenticated connections according to its rotation strategy.

For high-availability services, implement controlled client replacement rather than closing all existing connections abruptly.

## Database Credential Rotation

Credential rotation must update both the secret and the database.

Updating only the Secrets Manager value does not change the database password. Updating only the database password leaves applications retrieving an outdated secret.

Secrets Manager supports managed rotation for the service-managed credentials discussed earlier. It also provides Lambda rotation templates for supported database credentials.

### Rotation strategies

| Strategy | Description | Availability considerations |
|---|---|---|
| Service-managed rotation | Database service manages its associated credential and secret | Application must handle credential refresh |
| Single-user rotation | Updates the password for one database user | Existing connections may be affected |
| Alternating-users rotation | Maintains two users and alternates credentials | Reduces credential-change disruption, but requires permission and connection coordination |

For Redshift and DocumentDB application-specific credentials, use the appropriate supported rotation template or a carefully tested custom workflow.

AWS provides rotation templates for:

- Amazon Redshift single-user rotation.
- Amazon Redshift alternating-users rotation.
- Amazon DocumentDB single-user rotation.
- Amazon DocumentDB alternating-users rotation.

Reference: [Secrets Manager rotation function templates](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_available-rotation-templates.html).

### Single-user rotation

Single-user rotation changes the password for one database user.

```mermaid
sequenceDiagram
    participant SM as Secrets Manager
    participant L as Rotation Lambda
    participant DB as Database
    participant APP as Application

    SM->>L: createSecret
    L->>SM: Store AWSPENDING credentials
    SM->>L: setSecret
    L->>DB: Update user password
    SM->>L: testSecret
    L->>DB: Validate AWSPENDING credentials
    SM->>L: finishSecret
    L->>SM: Promote AWSPENDING to AWSCURRENT
    APP->>SM: Retrieve AWSCURRENT
    APP->>DB: Connect using refreshed credentials
```

The rotation workflow uses version staging labels:

| Label | Purpose |
|---|---|
| `AWSCURRENT` | Current active credentials |
| `AWSPENDING` | Credentials being prepared for rotation |
| `AWSPREVIOUS` | Previous current version after promotion |

The rotation function should be idempotent because execution can be retried.

Single-user rotation has an important limitation: existing authenticated sessions may continue working, but new connections using the old password can fail after the database password changes.

Applications must refresh credentials and replace affected connections.

### Alternating-users rotation

Alternating-users rotation uses two database users with equivalent permissions.

For example:

- `reporting_app`
- `reporting_app_clone`

During rotation, the workflow updates the inactive user and switches the current secret to the newly prepared credentials.

This can reduce downtime caused by changing a password for a user that is actively serving traffic.

However, it does not guarantee zero downtime. Existing connections, connection pools, application caches, and permission synchronization still need to be handled.

Alternating-users rotation requires an elevated credential with permission to create or modify users and grant the required permissions.

For Redshift and DocumentDB, follow the database-specific rotation template requirements rather than assuming that the same SQL or user-management operations apply to both systems.

## Implementing a Custom Rotation Workflow

Use AWS-provided rotation templates for supported database configurations unless custom behavior is required.

A custom rotation Lambda must implement the Secrets Manager rotation protocol and handle the database-specific operations correctly.

The four rotation steps are:

| Step | Responsibility |
|---|---|
| `createSecret` | Generate and store the pending credential |
| `setSecret` | Apply the pending credential to the database |
| `testSecret` | Validate the pending credential |
| `finishSecret` | Promote the pending version to current |

A simplified handler structure:

```python
import boto3


secretsmanager = boto3.client("secretsmanager")


def lambda_handler(event, context):
    secret_arn = event["SecretId"]
    token = event["ClientRequestToken"]
    step = event["Step"]

    metadata = secretsmanager.describe_secret(
        SecretId=secret_arn,
    )

    versions = metadata.get("VersionIdsToStages", {})

    if token not in versions:
        raise ValueError("Rotation token is not associated with the secret")

    if "AWSCURRENT" in versions[token]:
        return

    if "AWSPENDING" not in versions[token]:
        raise ValueError("Pending secret version is not available")

    if step == "createSecret":
        create_secret(secret_arn, token)

    elif step == "setSecret":
        set_secret(secret_arn, token)

    elif step == "testSecret":
        test_secret(secret_arn, token)

    elif step == "finishSecret":
        finish_secret(secret_arn, token)

    else:
        raise ValueError(f"Unsupported rotation step: {step}")


def create_secret(secret_arn: str, token: str):
    raise NotImplementedError


def set_secret(secret_arn: str, token: str):
    raise NotImplementedError


def test_secret(secret_arn: str, token: str):
    raise NotImplementedError


def finish_secret(secret_arn: str, token: str):
    raise NotImplementedError
```

This is a rotation-handler skeleton, not a complete deployable rotation function. The four functions must implement the database-specific credential operations and the documented Secrets Manager rotation protocol.

Production implementations should:

- Check whether the pending version already exists before generating another password.
- Associate the pending value with the supplied rotation token.
- Verify the target database and username before changing credentials.
- Validate the pending credential by connecting to the database.
- Promote the pending version only after successful validation.
- Handle retries without creating conflicting user states.
- Avoid logging secret values or database connection strings containing passwords.

The Secrets Manager rotation framework should be followed exactly. A custom implementation must not treat a successful Lambda invocation as proof that the database and secret are synchronized.

## Application Credential Caching

Calling `GetSecretValue` for every database operation creates unnecessary network traffic, increases latency, and can increase Secrets Manager API costs.

Applications should cache credentials for a bounded period.

A useful strategy is:

1. Retrieve the secret during application initialization.
2. Cache the parsed credentials.
3. Reuse the credentials for new connections while the cache is valid.
4. Refresh the secret periodically.
5. On authentication failure, perform a controlled refresh before retrying.
6. Replace affected database connections safely.

Avoid refreshing credentials on every failed query. Authentication failures can also indicate invalid permissions, network problems, or an incorrect database endpoint.

### Cache implementation

The following example provides a simple time-based cache for a synchronous Python service.

```python
import json
import threading
import time

import boto3


class SecretCache:
    def __init__(
        self,
        secret_arn: str,
        region_name: str,
        ttl_seconds: int = 300,
    ):
        self.secret_arn = secret_arn
        self.ttl_seconds = ttl_seconds

        self.client = boto3.client(
            "secretsmanager",
            region_name=region_name,
        )

        self._lock = threading.Lock()
        self._value = None
        self._expires_at = 0.0

    def get(self, force_refresh: bool = False) -> dict:
        with self._lock:
            now = time.monotonic()

            if (
                not force_refresh
                and self._value is not None
                and now < self._expires_at
            ):
                return self._value.copy()

            response = self.client.get_secret_value(
                SecretId=self.secret_arn,
            )

            secret_string = response.get("SecretString")

            if not secret_string:
                raise RuntimeError(
                    "Expected a SecretString value"
                )

            value = json.loads(secret_string)

            self._value = value
            self._expires_at = now + self.ttl_seconds

            return value.copy()
```

This implementation is intentionally process-local.

In a multi-worker deployment, each worker maintains its own cache. The application must therefore tolerate different workers refreshing at slightly different times.

For production deployments, consider the AWS Secrets Manager caching component for Python:

```bash
pip install aws-secretsmanager-caching
```

The caching component provides a managed in-process cache and reduces repeated Secrets Manager API calls.

Reference: [AWS Secrets Manager Python caching client](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_cache-python.html).

### Cache design considerations

| Concern | Recommended approach |
|---|---|
| Cache lifetime | Use a bounded TTL appropriate to the rotation interval |
| Rotation | Refresh before or shortly after the expected rotation window |
| Authentication failure | Refresh once and retry only when the operation is safe |
| Concurrent refresh | Use locking or a single-flight mechanism |
| Multiple workers | Expect independent cache state |
| Connection pools | Replace connections gradually after credential refresh |
| Secret retrieval failure | Use bounded retries and explicit failure handling |
| Memory exposure | Minimize credential lifetime and avoid unnecessary copies |

Do not blindly retry database writes after an authentication error. A network failure or connection interruption can occur after a transaction has been submitted. Retry only when the operation is known to be safe or protected by an idempotency mechanism.

## IAM Permissions

The application execution role should have only the permissions required to retrieve its assigned secret.

Example policy for a Redshift application:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadRedshiftApplicationSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/redshift/reporting-*"
    }
  ]
}
```

Example policy for a DocumentDB application:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadDocumentDBApplicationSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/documentdb/processor-*"
    }
  ]
}
```

When a secret uses a customer-managed KMS key, the application may also require permission to decrypt the secret through that key.

Example additional permission:

```json
{
  "Sid": "DecryptDatabaseSecret",
  "Effect": "Allow",
  "Action": [
    "kms:Decrypt"
  ],
  "Resource": "arn:aws:kms:us-east-1:123456789012:key/11111111-2222-3333-4444-555555555555"
}
```

The KMS key policy must also allow the relevant principal or delegate authorization through IAM policies.

For service-managed secrets, do not assume that the application role should receive permission to rotate or modify the secret.

### Rotation Lambda permissions

A rotation Lambda requires a different permission set from the application.

Depending on the rotation implementation, its execution role may need:

- `secretsmanager:DescribeSecret`
- `secretsmanager:GetSecretValue`
- `secretsmanager:PutSecretValue`
- `secretsmanager:UpdateSecretVersionStage`
- `secretsmanager:GetRandomPassword`
- `secretsmanager:ListSecretVersionIds`
- `kms:Decrypt`
- `kms:GenerateDataKey`

It also needs database-level permissions to update credentials and validate connectivity.

Scope permissions to the relevant secret and KMS key wherever supported. Avoid using broad managed policies as permanent production permissions.

## Networking and Deployment

Secrets Manager and the database are separate network dependencies.

An application running inside a private VPC must be able to reach:

1. The Secrets Manager API.
2. The database endpoint.
3. KMS where required by the applicable access path and configuration.

### VPC networking flow

```mermaid
flowchart TD
    A[Application in Private Subnet] --> B[Secrets Manager Interface Endpoint]
    B --> C[Secrets Manager API]
    C --> D[KMS Decryption]

    A --> E[Database Security Group]
    E --> F[Redshift Endpoint]

    A --> G[DocumentDB Security Group]
    G --> H[DocumentDB Cluster Endpoint]

    I[Rotation Lambda in VPC] --> F
    I --> H
    I --> B
```

### Secrets Manager VPC endpoint

For private workloads, create an interface VPC endpoint for Secrets Manager.

Service name:

```text
com.amazonaws.<region>.secretsmanager
```

Example:

```bash
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-0123456789abcdef0 \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.us-east-1.secretsmanager \
    --subnet-ids subnet-0123456789abcdef0 subnet-0abcdef0123456789 \
    --security-group-ids sg-0123456789abcdef0 \
    --private-dns-enabled
```

The endpoint security group must allow inbound HTTPS traffic from the application security group.

The application security group must allow outbound HTTPS traffic to the endpoint.

A VPC endpoint avoids requiring NAT-based internet access for Secrets Manager API calls.

### Database security groups

Use separate security groups for applications, rotation functions, and database resources where practical.

| Resource | Inbound rule | Source |
|---|---|---|
| Redshift | TCP 5439 | Approved application or rotation security group |
| DocumentDB | TCP 27017 | Approved application or rotation security group |
| Secrets Manager endpoint | TCP 443 | Application and rotation security groups |

Do not expose Redshift or DocumentDB directly to the public internet unless there is a specific, reviewed requirement.

### Lambda rotation networking

A rotation Lambda deployed inside a VPC must reach both:

- The database endpoint.
- The Secrets Manager API.

A common configuration uses private subnets, a Secrets Manager interface endpoint, and appropriate database security-group rules.

If the function relies on public AWS API endpoints instead, it may require NAT connectivity.

A Lambda function attached to private subnets does not automatically receive internet access.

## Deployment with Infrastructure as Code

Infrastructure as Code should define secret access, database configuration, encryption, networking, and monitoring consistently.

### CloudFormation: Redshift managed credentials

The following example illustrates a provisioned Redshift cluster with managed admin credentials.

```yaml
AWSTemplateFormatVersion: "2010-09-09"

Resources:
  AnalyticsCluster:
    Type: AWS::Redshift::Cluster
    Properties:
      ClusterIdentifier: analytics-cluster
      NodeType: ra3.xlplus
      ClusterType: single-node
      DBName: analytics
      MasterUsername: analytics_admin
      ManageMasterPassword: true
      PubliclyAccessible: false
      Encrypted: true
```

The service manages the admin password and associated secret.

For production deployments, also configure the appropriate subnet group, VPC security groups, maintenance settings, logging, and encryption key according to the environment.

### CloudFormation: DocumentDB managed credentials

```yaml
AWSTemplateFormatVersion: "2010-09-09"

Resources:
  DocumentDBCluster:
    Type: AWS::DocDB::DBCluster
    Properties:
      DBClusterIdentifier: documentdb-cluster
      EngineVersion: "5.0.0"
      MasterUsername: documentdb_admin
      ManageMasterUserPassword: true
      StorageEncrypted: true
      Port: 27017
      VpcSecurityGroupIds:
        - sg-0123456789abcdef0
```

The example assumes that the specified engine version and properties are supported in the target Region and account.

A production cluster also requires suitable subnet groups, instance resources, backup retention, parameter configuration, and security controls.

### IAM role for application access

A reusable application role can be defined with a secret-specific policy.

```yaml
Resources:
  ApplicationExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - ecs-tasks.amazonaws.com
            Action:
              - sts:AssumeRole

      Policies:
        - PolicyName: ReadDatabaseSecret
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - secretsmanager:GetSecretValue
                Resource:
                  - !Ref DatabaseSecretArn

  DatabaseSecretArn:
    Type: AWS::SSM::Parameter
    Properties:
      Name: /application/database-secret-arn
      Type: String
      Value: arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/database/example-AbCdEf
```

This is an illustrative policy pattern. In a complete template, define the secret or pass its ARN as a deployment parameter, and use the actual IAM role appropriate to the compute service.

For ECS tasks, attach the role as the task execution identity or application task role according to the operation:

- Use the task role when application code calls Secrets Manager through the AWS SDK.
- Use the execution role for ECS agent operations such as retrieving injected secrets during task startup.

For EKS, use an appropriate workload identity mechanism such as EKS Pod Identity or IAM Roles for Service Accounts.

Avoid static AWS access keys in container environment variables.

## Application Deployment Patterns

### ECS and Docker

For applications running on ECS:

- Attach a task role with permission to retrieve the required secret.
- Retrieve secrets through the AWS SDK or supported ECS secret injection.
- Prefer runtime retrieval when applications need to refresh credentials after rotation.
- Avoid baking credentials into Docker images.
- Ensure task replacement and connection draining are handled during deployment.

ECS secret injection is useful for startup-time configuration, but it does not automatically refresh a running container's environment variable when the secret rotates.

Applications requiring rotation-aware credentials should retrieve the secret at runtime and implement a refresh strategy.

### Kubernetes and EKS

For EKS workloads:

- Use EKS Pod Identity or IRSA to grant workload-specific AWS permissions.
- Retrieve secrets through the AWS SDK or a supported Secrets Store CSI integration.
- Scope access to individual secrets.
- Configure refresh and pod restart behavior explicitly.
- Avoid storing long-lived AWS credentials in Kubernetes manifests.

If secrets are synchronized into Kubernetes Secrets, consider the additional exposure and lifecycle implications of storing database passwords in the Kubernetes API.

### Django and FastAPI

For Django and FastAPI services:

- Load credentials through a dedicated secret provider.
- Avoid retrieving secrets inside individual request handlers.
- Initialize connection pools or clients through the application lifecycle.
- Define a controlled credential-refresh strategy.
- Close database connections and clients during shutdown.
- Avoid logging database URLs that contain credentials.

Django database connection settings are commonly loaded during process initialization. Updating the underlying secret does not automatically update the settings of an already-running process.

For SQLAlchemy or PyMongo clients, replacing credentials may require creating a new engine or client and safely draining the old connection pool.

## Monitoring and Observability

Secrets Manager integration introduces operational dependencies that should be monitored independently from database health.

### CloudTrail

Secrets Manager API calls are recorded in CloudTrail.

Monitor relevant events such as:

- `GetSecretValue`
- `DescribeSecret`
- `PutSecretValue`
- `UpdateSecret`
- `RotateSecret`
- `UpdateSecretVersionStage`
- `DeleteSecret`

Unexpected retrieval patterns may indicate excessive application requests or unauthorized access.

CloudTrail records should not be treated as a substitute for application-level authentication and connection metrics.

### CloudWatch monitoring

Monitor:

| Area | Signals |
|---|---|
| Secrets Manager | API errors, throttling, retrieval latency |
| Rotation | Rotation failures, duration, last successful rotation |
| Redshift | Connection failures, query failures, cluster availability |
| DocumentDB | Connection failures, connection count, replication lag |
| Application | Authentication failures, secret refresh failures, pool exhaustion |
| Lambda rotation | Errors, duration, throttles, concurrent executions |

Create alarms for failed rotations and repeated credential retrieval failures.

For managed Redshift credentials, monitor the cluster state as well as the secret's rotation status. A paused cluster can prevent rotation from succeeding.

For DocumentDB, monitor cluster health and rotation status independently.

### Application metrics

Useful application-level metrics include:

```text
database_secret_retrieval_success_total
database_secret_retrieval_failure_total
database_secret_refresh_total
database_authentication_failure_total
database_connection_pool_active
database_connection_pool_idle
database_connection_pool_wait_seconds
database_connection_replacement_total
```

Do not include secret values, passwords, tokens, or complete credential-bearing connection strings in metric labels.

Use structured logs with secret ARNs or non-sensitive identifiers where appropriate.

## Security Best Practices

### Use least-privilege database users

Do not distribute the Redshift admin or DocumentDB primary user credentials to every application.

Create separate users for:

- API services.
- Reporting workloads.
- Background workers.
- Data ingestion pipelines.
- Administrative automation.

Grant only the required database permissions.

### Use IAM roles

Prefer workload identities over static AWS access keys.

Examples include:

- ECS task roles.
- EKS Pod Identity or IRSA.
- Lambda execution roles.
- EC2 instance profiles.

Each workload should retrieve only the secrets it needs.

### Encrypt secrets with KMS

Secrets Manager encrypts secret values at rest using KMS.

Use a customer-managed key when requirements include:

- Cross-account access.
- Explicit key-policy control.
- Centralized key governance.
- Dedicated audit and key lifecycle policies.

Restrict KMS permissions and monitor key usage.

### Protect secret values

Never:

- Commit database passwords to Git.
- Include secrets in Docker build arguments.
- Print secrets in application logs.
- Return database credentials in API responses.
- Expose credentials through exception messages.
- Store passwords in unencrypted configuration files.
- Use administrative credentials for ordinary application operations.

### Restrict secret access by environment

Use separate secrets for development, staging, and production.

Example naming convention:

```text
/dev/redshift/reporting
/staging/redshift/reporting
/prod/redshift/reporting

/dev/documentdb/processor
/staging/documentdb/processor
/prod/documentdb/processor
```

Apply separate IAM policies and, where appropriate, separate KMS keys.

Do not allow a development workload to retrieve production database credentials.

## Reliability and Disaster Recovery

Secrets Manager availability and database availability are separate concerns.

An application may have an available database but be unable to retrieve credentials. Conversely, it may retrieve credentials successfully while the database is unavailable.

Design for both failure domains.

### Secret retrieval failures

Use bounded retries with exponential backoff and jitter for transient API failures.

Do not retry indefinitely.

If the application already has a valid cached credential, it may continue using that credential according to the system's security and availability requirements.

Do not silently fall back to hardcoded passwords.

### Rotation failures

A failed rotation can leave the database and secret in different states.

Recovery should include:

1. Inspect the rotation Lambda or managed rotation status.
2. Identify the current and pending secret versions.
3. Verify which credentials are valid against the database.
4. Restore synchronization between the database and secret.
5. Validate application connectivity.
6. Restart the rotation schedule if the managed integration requires it.

Do not manually promote a pending version without confirming that the database accepts those credentials.

### Regional recovery

Secrets Manager supports secret replication to other Regions.

However, replication of a secret does not replicate the database itself.

A disaster recovery design must coordinate:

- Database backup and restore.
- Target Region database endpoints.
- Credential validity.
- KMS key availability.
- IAM policies and resource policies.
- Application configuration.
- DNS or endpoint switching.

A replicated secret may still contain the source database endpoint. Update regional connection information as part of the recovery process.

For DocumentDB, account for managed-credential integration limitations involving global databases and cross-Region read replicas.

## Performance and Cost Considerations

### API retrieval overhead

Every Secrets Manager retrieval is an API request.

Retrieving credentials for every database query adds latency and unnecessary API usage.

Use caching and refresh credentials at controlled intervals.

### Connection pooling

Database connection establishment is more expensive than reusing an existing authenticated connection.

Use connection pools or long-lived clients where appropriate.

However, pools must be refreshed after credential rotation. A pool that continues creating connections with an expired password can cause repeated authentication failures.

### Secret cost

Secrets Manager charges for stored secrets and API usage according to its pricing model.

Additional costs may include:

- Customer-managed KMS keys.
- Rotation Lambda invocations.
- NAT gateway traffic.
- VPC interface endpoints.
- CloudWatch logs and alarms.
- CloudTrail data retention and analysis.

Caching reduces API calls but introduces a credential freshness trade-off.

Choose a cache TTL based on rotation frequency, operational risk, and application availability requirements.

Reference: [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/).

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Using admin credentials in applications | Managed credentials are convenient to retrieve | Create dedicated application users |
| Assuming secret rotation refreshes application connections | Secret updates are mistaken for connection updates | Refresh credentials and replace connections safely |
| Retrieving secrets on every request | No caching layer is implemented | Use bounded caching |
| Updating only the secret during custom rotation | Database and secret updates are treated as one operation | Validate both sides of the rotation |
| Exposing database endpoints publicly | Network access is configured for convenience | Use private networking and restricted security groups |
| Using static AWS access keys | Workload identity is not configured | Use IAM roles |
| Injecting secrets only at container startup | Environment variables are assumed to refresh automatically | Use runtime retrieval when rotation-aware refresh is required |
| Using the same secret across environments | Configuration is shared for simplicity | Separate secrets and IAM permissions by environment |
| Ignoring paused Redshift clusters | Rotation schedule is assumed to be independent of cluster state | Monitor cluster state and rotation status |
| Assuming DocumentDB managed credentials support every topology | Managed integration limitations are overlooked | Validate global database and cross-Region requirements |
| Retrying every failed database operation | Authentication and network failures are treated identically | Retry only when safe and distinguish failure types |
| Logging connection strings | Debug logging exposes credentials | Redact credentials and log non-sensitive metadata |

## Interview Questions

### What is the difference between service-managed and application-managed credentials?

Service-managed credentials are generated and maintained by the database service through its Secrets Manager integration.

Application-managed credentials are created and maintained separately. The application or an independent rotation workflow manages their lifecycle.

Service-managed credentials simplify administrative password management, while application-managed credentials provide more control over least-privilege application identities.

### Does rotating a secret automatically update an application's database connection?

No.

Rotation updates the database credential and the secret, but it does not automatically update every application's in-memory cache or connection pool.

Applications must refresh credentials and establish new authenticated connections.

### Why should an application avoid using the Redshift admin user?

The admin user has broader privileges than an application normally requires.

A compromised application using admin credentials can cause much greater damage.

Use a dedicated Redshift user with permissions limited to the schemas, tables, and operations required by the workload.

### What is the difference between Secrets Manager and IAM database authentication?

Secrets Manager stores and manages credentials that applications retrieve.

IAM database authentication uses AWS identity to generate short-lived authentication tokens for supported database connections.

They represent different authentication models. Do not assume that a database supports IAM authentication merely because it integrates with Secrets Manager.

### What happens if a rotation Lambda fails after updating the database password?

The database and secret may be out of synchronization.

The rotation workflow must be inspected to determine whether the pending credential was applied successfully and whether the current secret still matches the database.

Recovery should validate actual database authentication before promoting or restoring a secret version.

### Why use alternating-users rotation?

Alternating-users rotation maintains two database users with equivalent permissions and switches between them.

It reduces the disruption associated with changing the password of an actively used user, but requires elevated permissions and careful synchronization of user grants and application connections.

### Can Secrets Manager replication provide complete database disaster recovery?

No.

Replication copies the secret, not the database state.

A complete recovery process must restore or fail over the database, update regional connection details, validate credentials, and configure the application to use the recovered database.

## Official References

- [AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Managing Amazon Redshift admin passwords with Secrets Manager](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-secrets-manager-integration.html)
- [How Amazon Redshift uses Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_how-services-use-secrets_RS.html)
- [Creating Redshift database credential secrets](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-secrets-manager-integration-create.html)
- [Password management with Amazon DocumentDB and Secrets Manager](https://docs.aws.amazon.com/documentdb/latest/devguide/docdb-secrets-manager.html)
- [How Amazon DocumentDB uses Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_how-services-use-secrets_DocDBlong.html)
- [Secrets Manager database secret JSON structures](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_secret_json_structure.html)
- [Secrets Manager rotation function templates](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_available-rotation-templates.html)
- [Automatic rotation for Redshift and DocumentDB](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html)
- [Retrieving secrets with the Python caching client](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_cache-python.html)

## Key Takeaways

- Redshift and DocumentDB support service-managed credentials through Secrets Manager, with different default rotation schedules and service-specific limitations.
- Use dedicated least-privilege database users for applications instead of distributing administrative or primary-user credentials.
- Secret rotation does not automatically refresh application caches or database connection pools; implement controlled credential refresh and connection replacement.
- Custom rotation must keep the database credential and Secrets Manager version synchronized, with idempotent steps and explicit validation.
- Production integrations require scoped IAM permissions, KMS controls, private networking, rotation monitoring, and a tested disaster recovery procedure.