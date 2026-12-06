# 02- Parameter Types and SecureString

## Overview

AWS Systems Manager Parameter Store supports multiple parameter types to store application configuration, operational settings, and sensitive values. Selecting the correct type affects encryption, access control, API behavior, service quotas, cost, and application integration.

The three primary parameter types are:

- `String` — stores plain-text configuration values.
- `StringList` — stores comma-separated plain-text values.
- `SecureString` — stores encrypted values using AWS Key Management Service (AWS KMS).

Parameter type selection should be based on the sensitivity and consumption requirements of the stored value, not simply on whether the value is represented as a string in application code.

For backend systems, a common approach is:

| Data | Recommended type |
|---|---|
| Application environment name | `String` |
| Feature flags | `String` |
| Comma-separated endpoint list | `StringList` |
| Database password | `SecureString` |
| Third-party API token | `SecureString` |
| Private application credential | `SecureString` |
| Non-sensitive application configuration | `String` |

Parameter Store is not a complete secrets lifecycle management system. `SecureString` provides encryption at rest and controlled decryption, but credential rotation, revocation, and downstream credential updates must be implemented separately.

## Parameter Types

### String

A `String` parameter stores a plain-text value.

It is appropriate for configuration that does not require encryption, such as:

- Application environment names.
- Feature flags.
- Service endpoint URLs.
- Non-sensitive configuration values.
- Retry limits and timeout settings.
- Application-level identifiers.

Example:

```bash
aws ssm put-parameter \
    --name "/payments/production/APP_ENV" \
    --type "String" \
    --value "production" \
    --description "Application environment"
```

Retrieve the parameter:

```bash
aws ssm get-parameter \
    --name "/payments/production/APP_ENV"
```

Example response:

```json
{
  "Parameter": {
    "Name": "/payments/production/APP_ENV",
    "Type": "String",
    "Value": "production",
    "Version": 1,
    "ARN": "arn:aws:ssm:ap-south-1:123456789012:parameter/payments/production/APP_ENV"
  }
}
```

**Advantages**

- Simple to create and retrieve.
- No KMS encryption or decryption operation is required.
- Suitable for frequently accessed application configuration.
- Supports parameter versioning and labels.

**Limitations**

- Values are not encrypted as `SecureString` parameters are.
- Users or roles authorized to retrieve the parameter can read its value.
- Should not be used for passwords, tokens, private keys, or other confidential data.

**Production considerations**

Use `String` for configuration that is safe to expose to authorized application operators and workloads. Apply least-privilege IAM policies even when the values are not sensitive.

Do not assume that a value is safe to store as `String` merely because it is not a password. Internal service URLs, tenant identifiers, and infrastructure details may still be sensitive in some environments.

### StringList

A `StringList` parameter stores multiple values as a comma-separated string.

Example:

```bash
aws ssm put-parameter \
    --name "/payments/production/ALLOWED_REGIONS" \
    --type "StringList" \
    --value "ap-south-1,ap-southeast-1,eu-west-1"
```

Retrieve it:

```bash
aws ssm get-parameter \
    --name "/payments/production/ALLOWED_REGIONS"
```

The returned value is a single comma-separated string:

```json
{
  "Parameter": {
    "Name": "/payments/production/ALLOWED_REGIONS",
    "Type": "StringList",
    "Value": "ap-south-1,ap-southeast-1,eu-west-1",
    "Version": 1
  }
}
```

The application is responsible for parsing the value.

Python example:

```python
import boto3

ssm = boto3.client("ssm", region_name="ap-south-1")

response = ssm.get_parameter(
    Name="/payments/production/ALLOWED_REGIONS"
)

regions = [
    region.strip()
    for region in response["Parameter"]["Value"].split(",")
    if region.strip()
]
```

**Advantages**

- Convenient for simple lists of scalar values.
- Retrieved through the same Parameter Store APIs as other parameter types.
- Useful for configuration such as allowed regions, feature names, or simple identifiers.

**Limitations**

- Uses comma-separated storage rather than a structured data format.
- Does not provide native support for nested objects or complex configuration.
- Values containing commas are difficult to represent unambiguously.
- Applications must handle parsing and validation.

**Production considerations**

Use `StringList` only when the configuration is genuinely a simple list of values. For structured configuration, prefer a `String` parameter containing validated JSON or use a dedicated configuration mechanism.

Do not treat `StringList` as an encrypted alternative to `SecureString`.

### SecureString

A `SecureString` parameter stores sensitive values encrypted using AWS KMS.

Typical use cases include:

- Database passwords.
- API credentials.
- Access tokens.
- Private application credentials.
- Sensitive integration configuration.

Example:

```bash
aws ssm put-parameter \
    --name "/payments/production/DATABASE_PASSWORD" \
    --type "SecureString" \
    --value "replace-with-a-real-secret" \
    --description "Production database password"
```

By default, Parameter Store uses the AWS managed KMS key for Systems Manager, `aws/ssm`.

For stronger key-management control, use a customer-managed KMS key.

```bash
aws ssm put-parameter \
    --name "/payments/production/DATABASE_PASSWORD" \
    --type "SecureString" \
    --key-id "arn:aws:kms:ap-south-1:123456789012:key/example-key-id" \
    --value "replace-with-a-real-secret" \
    --description "Production database password"
```

Retrieve the encrypted parameter without requesting decryption:

```bash
aws ssm get-parameter \
    --name "/payments/production/DATABASE_PASSWORD"
```

The returned value is encrypted ciphertext rather than the original password.

To retrieve the plaintext value:

```bash
aws ssm get-parameter \
    --name "/payments/production/DATABASE_PASSWORD" \
    --with-decryption
```

The caller must have the required Parameter Store permissions and KMS authorization to decrypt the value.

**Advantages**

- Encrypts sensitive values at rest.
- Integrates with AWS KMS.
- Supports customer-managed KMS keys.
- Supports IAM-based access control and encryption-key policies.
- Integrates with AWS services and application workloads.

**Limitations**

- Retrieval with decryption requires additional authorization.
- KMS permissions and key policies introduce configuration complexity.
- Encryption does not provide automatic credential rotation.
- KMS request quotas, latency, and cost may affect high-volume retrieval patterns.
- Parameter Store does not automatically update applications when a secret changes.

**Production considerations**

Use `SecureString` for confidential values and restrict both retrieval and decryption permissions. Avoid retrieving secrets repeatedly for every API request. Use controlled caching, define refresh behavior, and prevent secret values from entering application logs, traces, exception messages, or monitoring labels.

## SecureString Encryption Architecture

`SecureString` uses AWS KMS to protect parameter values. The encryption mechanism depends on the Parameter Store tier.

| Characteristic | Standard SecureString | Advanced SecureString |
|---|---|---|
| Maximum value size | 4 KB | 8 KB |
| Encryption approach | KMS encryption | Envelope encryption |
| KMS operation | Direct encryption/decryption | Data-key-based encryption/decryption |
| KMS key | AWS managed or customer managed | AWS managed or customer managed |
| Parameter Store tier cost | Standard tier pricing | Advanced tier pricing |

The encryption process is transparent to the application when using the Parameter Store API with decryption enabled.

### Standard SecureString Encryption

For Standard `SecureString` parameters, Parameter Store uses the KMS `Encrypt` operation to encrypt the parameter value.

Conceptually:

```text
Application
    |
    | PutParameter
    | Type = SecureString
    v
AWS Systems Manager Parameter Store
    |
    | KMS Encrypt
    v
AWS KMS
    |
    | Ciphertext
    v
Parameter Store
    |
    | Stores encrypted value
    v
Encrypted SecureString parameter
```

When retrieving the value with decryption:

```text
Application
    |
    | GetParameter
    | WithDecryption = true
    v
Parameter Store
    |
    | KMS Decrypt
    v
AWS KMS
    |
    | Plaintext
    v
Parameter Store
    |
    | Returns decrypted value
    v
Application
```

The application does not need to implement encryption or decryption logic.

### Advanced SecureString Encryption

Advanced `SecureString` parameters use envelope encryption.

Instead of directly encrypting the complete value with a KMS key, the encryption workflow uses a data key.

Conceptually:

1. Parameter Store requests a data key from AWS KMS.
2. KMS generates a plaintext data key and an encrypted copy.
3. Parameter Store uses the plaintext data key to encrypt the parameter value.
4. The plaintext data key is discarded after use.
5. The encrypted data key and encrypted parameter value are stored.

During retrieval:

1. Parameter Store retrieves the encrypted parameter and encrypted data key.
2. It requests KMS to decrypt the encrypted data key.
3. The plaintext data key is used to decrypt the parameter value.
4. The plaintext parameter value is returned to the authorized caller.

```mermaid
sequenceDiagram
    participant App as Application
    participant SSM as Parameter Store
    participant KMS as AWS KMS

    App->>SSM: PutParameter (SecureString)
    SSM->>KMS: GenerateDataKey
    KMS-->>SSM: Plaintext data key + encrypted data key
    SSM->>SSM: Encrypt parameter value
    SSM->>SSM: Store ciphertext and encrypted data key
    SSM-->>App: Parameter created

    App->>SSM: GetParameter (WithDecryption=true)
    SSM->>KMS: Decrypt encrypted data key
    KMS-->>SSM: Plaintext data key
    SSM->>SSM: Decrypt parameter value
    SSM-->>App: Plaintext parameter value
```

Envelope encryption reduces the need to use a KMS key directly for every byte of application data and is a common pattern in AWS encryption architectures.

The application still uses the same Parameter Store retrieval API regardless of the underlying encryption implementation.

## AWS KMS Key Selection

A `SecureString` parameter can use either the AWS managed KMS key or a customer-managed KMS key.

### AWS Managed Key

Parameter Store uses the AWS managed key:

```text
alias/aws/ssm
```

Characteristics:

- Managed by AWS.
- No customer-managed key creation is required.
- Suitable for many standard encryption requirements.
- Provides less control over key policies and lifecycle management than a customer-managed key.
- Cannot be used to define the same level of custom key-management controls available with customer-managed keys.

Example:

```bash
aws ssm put-parameter \
    --name "/payments/production/API_TOKEN" \
    --type "SecureString" \
    --value "replace-with-a-real-token"
```

### Customer-Managed KMS Key

A customer-managed key provides additional control over:

- Key policies.
- IAM authorization.
- Key administrators and users.
- Key rotation configuration.
- Cross-account access patterns.
- Key lifecycle and deletion scheduling.
- Audit and governance requirements.

Example:

```bash
aws ssm put-parameter \
    --name "/payments/production/API_TOKEN" \
    --type "SecureString" \
    --key-id "alias/payments-secrets-key" \
    --value "replace-with-a-real-token"
```

The key must be enabled and available in the same AWS Region as the parameter.

**When to use a customer-managed key**

Choose a customer-managed key when the organization needs explicit control over encryption authorization, key administration, audit requirements, or separation of duties.

Do not introduce a customer-managed key solely for the appearance of stronger security. It creates additional operational responsibilities, including policy management, monitoring, recovery planning, and key lifecycle management.

### KMS Authorization

Retrieving a `SecureString` with decryption involves more than permission to call Parameter Store.

The effective authorization depends on:

- IAM identity policies.
- KMS key policies.
- KMS grants, where applicable.
- Service-mediated access behavior.
- Resource policies and organization-level controls, where applicable.

For customer-managed keys, ensure the workload principal has the required KMS authorization. A key policy must also permit the intended access path.

A simplified workload policy may look like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationSecret",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter"
      ],
      "Resource": "arn:aws:ssm:ap-south-1:123456789012:parameter/payments/production/DATABASE_PASSWORD"
    },
    {
      "Sid": "DecryptApplicationSecret",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

This is an illustrative identity policy. The KMS key policy must also authorize the intended principal or otherwise enable the relevant IAM-based authorization.

For a workload that only retrieves an existing parameter, do not grant `ssm:PutParameter`, `ssm:DeleteParameter`, or `kms:Encrypt` unless its responsibilities require those operations.

## Parameter Type Selection

Selecting a parameter type should be based on the data structure and sensitivity.

| Requirement | Parameter type | Reason |
|---|---|---|
| Plain application configuration | `String` | Simple scalar value |
| Comma-separated list | `StringList` | Native list representation |
| Database password | `SecureString` | Sensitive credential |
| Third-party API token | `SecureString` | Confidential integration credential |
| JSON configuration without secrets | `String` | Structured configuration can be stored as JSON text |
| JSON containing credentials | `SecureString` | Entire parameter requires encryption |
| Private signing material | Usually `SecureString` or a dedicated key-management service | Depends on key size, usage, and export requirements |

A JSON value can be stored as a `String`:

```bash
aws ssm put-parameter \
    --name "/payments/production/SERVICE_CONFIG" \
    --type "String" \
    --value '{"timeout_seconds":10,"retry_limit":3}'
```

If the JSON contains sensitive values, store the entire value as `SecureString` instead.

For cryptographic private keys and signing operations, consider AWS KMS or AWS CloudHSM rather than using Parameter Store as a general-purpose key store. Parameter Store is designed to store configuration and secret values, not to provide a dedicated cryptographic key-operation interface.

## Creating and Updating SecureString Parameters

### Create a SecureString Parameter

```bash
aws ssm put-parameter \
    --name "/payments/production/REDIS_PASSWORD" \
    --type "SecureString" \
    --value "replace-with-a-real-secret" \
    --description "Redis authentication credential"
```

### Create with a Customer-Managed KMS Key

```bash
aws ssm put-parameter \
    --name "/payments/production/REDIS_PASSWORD" \
    --type "SecureString" \
    --key-id "alias/payments-secrets-key" \
    --value "replace-with-a-real-secret"
```

### Update an Existing Parameter

Use `--overwrite` to update an existing parameter:

```bash
aws ssm put-parameter \
    --name "/payments/production/REDIS_PASSWORD" \
    --type "SecureString" \
    --value "replace-with-the-new-secret" \
    --overwrite
```

Parameter Store creates a new version when an existing parameter is updated.

### Change the KMS Key

A parameter can be updated to use a different KMS key by specifying the new key identifier when overwriting it.

```bash
aws ssm put-parameter \
    --name "/payments/production/REDIS_PASSWORD" \
    --type "SecureString" \
    --key-id "alias/new-payments-secrets-key" \
    --value "replace-with-the-current-secret" \
    --overwrite
```

This operation re-encrypts the supplied value under the specified key. It does not automatically migrate every other parameter encrypted with the old key.

Before disabling or scheduling deletion of an old KMS key, identify all dependent parameters and other encrypted data. A key that is unavailable or permanently deleted can make ciphertext unrecoverable.

## Retrieving SecureString Parameters with Python

Backend services commonly retrieve configuration and credentials using the AWS SDK for Python, Boto3.

Install the dependency:

```bash
pip install boto3
```

Use the workload's IAM role or another supported AWS credential provider. Avoid embedding AWS access keys in application source code.

### Basic Retrieval

```python
import boto3

ssm = boto3.client("ssm", region_name="ap-south-1")

response = ssm.get_parameter(
    Name="/payments/production/DATABASE_PASSWORD",
    WithDecryption=True,
)

database_password = response["Parameter"]["Value"]
```

The `WithDecryption=True` argument instructs Parameter Store to return the decrypted value.

Without it, a `SecureString` retrieval returns ciphertext.

### Reusable Secret Retrieval Function

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


class ParameterRetrievalError(RuntimeError):
    """Raised when an application parameter cannot be retrieved."""


class ParameterStore:
    def __init__(self, region_name: str):
        self.client = boto3.client(
            "ssm",
            region_name=region_name,
        )

    def get_secure_string(self, name: str) -> str:
        try:
            response = self.client.get_parameter(
                Name=name,
                WithDecryption=True,
            )

            return response["Parameter"]["Value"]

        except (BotoCoreError, ClientError) as exc:
            raise ParameterRetrievalError(
                f"Unable to retrieve required parameter: {name}"
            ) from exc
```

The exception deliberately excludes the parameter value. Do not log the original SDK response because it may contain sensitive data.

Example:

```python
parameter_store = ParameterStore(
    region_name="ap-south-1"
)

database_password = parameter_store.get_secure_string(
    "/payments/production/DATABASE_PASSWORD"
)
```

In production, configure SDK retries, connection timeouts, and application-level failure behavior deliberately.

### Retrieving Multiple Parameters

Use `GetParameters` when retrieving a known set of parameters.

```python
response = ssm.get_parameters(
    Names=[
        "/payments/production/DATABASE_PASSWORD",
        "/payments/production/REDIS_PASSWORD",
        "/payments/production/API_TOKEN",
    ],
    WithDecryption=True,
)

parameters = {
    parameter["Name"]: parameter["Value"]
    for parameter in response["Parameters"]
}

invalid_parameters = response.get("InvalidParameters", [])

if invalid_parameters:
    raise RuntimeError(
        "One or more required parameters could not be retrieved"
    )
```

The API has a maximum number of names per request. Batch large sets into appropriately sized requests and handle `InvalidParameters`.

For hierarchical retrieval, use `GetParametersByPath` and paginate through the results. Avoid broad recursive reads unless the workload genuinely needs access to the entire hierarchy.

## Integrating SecureString with Django and FastAPI

### Django Configuration

Django applications often need database credentials during startup.

A settings module can retrieve the secret through a dedicated configuration layer:

```python
import os

import boto3


AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")

ssm = boto3.client(
    "ssm",
    region_name=AWS_REGION,
)

database_password_response = ssm.get_parameter(
    Name=os.environ["DATABASE_PASSWORD_PARAMETER"],
    WithDecryption=True,
)

DATABASE_PASSWORD = database_password_response["Parameter"]["Value"]
```

The environment variable contains the parameter name, not the password.

Example deployment configuration:

```text
AWS_REGION=ap-south-1
DATABASE_PASSWORD_PARAMETER=/payments/production/DATABASE_PASSWORD
```

Use an IAM role attached to the compute environment, such as an ECS task role or EC2 instance profile.

**Operational considerations**

- Retrieving secrets during startup means a temporary Parameter Store or KMS outage can prevent new application instances from starting.
- Existing processes generally continue using the credential already loaded into memory.
- Updating the parameter does not automatically update Django's database connection configuration.
- A process restart or explicit refresh mechanism may be required after credential rotation.
- Ensure startup failures are visible through health checks and deployment logs without exposing secret values.

### FastAPI Configuration

For FastAPI, retrieve configuration during application lifespan initialization when the application requires the secret before accepting requests.

```python
from contextlib import asynccontextmanager

import boto3
from fastapi import FastAPI


def load_database_password() -> str:
    client = boto3.client(
        "ssm",
        region_name="ap-south-1",
    )

    response = client.get_parameter(
        Name="/payments/production/DATABASE_PASSWORD",
        WithDecryption=True,
    )

    return response["Parameter"]["Value"]


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.database_password = load_database_password()

    try:
        yield
    finally:
        app.state.database_password = None


app = FastAPI(lifespan=lifespan)
```

This example illustrates startup retrieval. A production service should integrate the secret with its database connection lifecycle and connection-pool management.

Do not call the synchronous Boto3 client directly from every asynchronous request handler. Retrieve configuration outside the request path or use an appropriate asynchronous integration when runtime retrieval is necessary.

## Docker and Kubernetes Integration

### Docker

For containerized applications, pass the parameter name through deployment configuration and let the application retrieve the value using its task or instance role.

Avoid placing secret values directly in:

- Dockerfile instructions.
- Image build arguments.
- Image layers.
- Source-controlled `.env` files.
- Container command-line arguments.

For ECS, task definitions can reference Parameter Store parameters for container environment injection. The ECS task execution role needs the permissions required to retrieve and decrypt the parameter.

Environment injection occurs when the task starts. A running container does not automatically receive an updated value when the Parameter Store parameter changes.

For applications requiring controlled refresh, implement a retrieval and reload mechanism or replace the task after rotation.

### Kubernetes

In Amazon EKS, applications can retrieve parameters using supported AWS identity mechanisms such as EKS Pod Identity or IAM Roles for Service Accounts (IRSA).

A typical flow is:

```mermaid
flowchart TD
    A[Application Pod] --> B[Pod Identity or IRSA]
    B --> C[IAM Role]
    C --> D[Systems Manager Parameter Store]
    D --> E[AWS KMS]
    E --> F[Decrypted SecureString]
    F --> A
```

The workload identity should be associated with a narrowly scoped IAM role.

For Kubernetes deployments, choose an integration strategy based on how secrets are consumed:

- Application retrieves secrets directly through the AWS SDK.
- An external secrets integration synchronizes values into Kubernetes Secrets.
- A deployment process injects configuration through a supported secret-delivery mechanism.

Kubernetes Secret objects are not automatically equivalent to KMS-backed Parameter Store storage. Protect them with Kubernetes RBAC and encryption at rest, and avoid exposing secret values through manifests or deployment logs.

## Access Control and Security

`SecureString` encryption does not replace authorization.

A secure implementation must control:

1. Who can retrieve the parameter.
2. Who can decrypt the encrypted value.
3. Who can create or overwrite parameters.
4. Who can change the KMS key or its policy.
5. Who can delete parameters or schedule key deletion.

### Least-Privilege IAM

A workload that reads one database password should not automatically receive access to every parameter in the account.

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadPaymentDatabasePassword",
      "Effect": "Allow",
      "Action": "ssm:GetParameter",
      "Resource": "arn:aws:ssm:ap-south-1:123456789012:parameter/payments/production/DATABASE_PASSWORD"
    },
    {
      "Sid": "DecryptUsingPaymentSecretsKey",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

The corresponding KMS key policy must authorize the intended access path.

Use separate IAM roles for:

- Application secret retrieval.
- Secret creation and updates.
- Secret rotation.
- KMS key administration.
- Infrastructure deployment.

This separation reduces the impact of a compromised application workload.

### Avoid Secret Exposure

Never expose decrypted values through:

- Application logs.
- HTTP responses.
- Debugging endpoints.
- Exception messages.
- Metrics labels.
- Distributed tracing attributes.
- Shell history.
- CI/CD output.
- Container image layers.

Avoid commands that place real secrets directly in shell history or process arguments. For interactive or automated secret provisioning, use a secure input mechanism and a controlled deployment workflow.

### Audit Access

AWS CloudTrail records relevant Systems Manager and KMS API activity.

Monitor events such as:

- `PutParameter`
- `GetParameter`
- `GetParameters`
- `GetParametersByPath`
- `DeleteParameter`
- `Decrypt`
- `GenerateDataKey`

Use CloudTrail to investigate unexpected access, parameter modifications, and key usage.

CloudTrail records API activity and metadata; do not assume it provides a complete application-level audit of how a retrieved secret was subsequently used.

## Performance and Caching

Retrieving a secret from Parameter Store introduces a network request and potentially a KMS operation.

Fetching the same secret for every API request is inefficient and can increase:

- Request latency.
- KMS API usage.
- Parameter Store API usage.
- Throttling risk.
- Operational dependency on AWS service availability.

A common backend pattern is to retrieve required secrets during startup and keep them in process memory.

```text
Application startup
    |
    v
Retrieve SecureString parameters
    |
    v
Decrypt through KMS
    |
    v
Validate configuration
    |
    v
Initialize database and service clients
    |
    v
Handle application requests
```

### Caching Strategies

| Strategy | Advantages | Limitations |
|---|---|---|
| Startup-only retrieval | Low API overhead and simple implementation | Secret changes require refresh or restart |
| In-memory cache with TTL | Supports periodic refresh | Stale values may remain until refresh |
| Dedicated caching component | Centralizes retrieval and caching behavior | Adds dependency and configuration |
| Retrieve on every request | Fresh retrieval on each call | High latency, API usage, and throttling risk |

For most backend services, startup retrieval or bounded in-memory caching is preferable.

Define the cache policy based on the secret's sensitivity and rotation requirements:

- Cache lifetime.
- Refresh interval.
- Behavior when refresh fails.
- Whether stale values can be used temporarily.
- How applications reload dependent clients.
- How old credentials are retired.

Do not assume that a cache automatically makes rotation safe. A database connection pool may continue using old credentials even after the application cache has refreshed.

## Secret Rotation and Versioning

Parameter Store supports parameter versioning, but versioning is not equivalent to automatic credential rotation.

When a parameter is updated, Parameter Store creates a new version. Applications can retrieve the latest value or use a specific version where supported.

For example:

```bash
aws ssm put-parameter \
    --name "/payments/production/DATABASE_PASSWORD" \
    --type "SecureString" \
    --value "replace-with-the-new-password" \
    --overwrite
```

The parameter now has a newer version.

However, updating the parameter alone does not change the password in PostgreSQL, Redis, or an external API provider.

A complete rotation workflow must coordinate both the credential provider and the application.

```mermaid
sequenceDiagram
    participant R as Rotation Workflow
    participant DB as PostgreSQL
    participant SSM as Parameter Store
    participant App as Application

    R->>DB: Create or activate new credential
    DB-->>R: Credential accepted
    R->>SSM: Update SecureString
    SSM-->>R: New parameter version
    App->>SSM: Retrieve refreshed parameter
    SSM-->>App: New credential
    App->>DB: Establish new authenticated connection
    DB-->>App: Connection accepted
    R->>DB: Retire old credential after validation
```

For databases and other supported credential providers, AWS Secrets Manager may be a better choice when managed rotation is required.

### Rotation Design Considerations

- Use an overlap period when the target system supports multiple active credentials.
- Validate the new credential before retiring the old one.
- Refresh connection pools after credential changes.
- Ensure application instances do not all refresh simultaneously if this creates unnecessary load.
- Make rotation operations idempotent.
- Define rollback behavior if the new credential fails validation.
- Monitor failed authentication after rotation.

## Reliability and Disaster Recovery

Parameter Store is a Regional service. A parameter created in one Region is not automatically available in another Region.

For multi-Region applications, define how configuration and secrets are provisioned in each Region.

Possible approaches include:

- Infrastructure-as-code deployment to each Region.
- CI/CD workflows that create or update parameters in multiple Regions.
- Controlled replication and synchronization processes.
- Separate secret provisioning for Regional workloads.

When using customer-managed KMS keys, ensure the target Region has an appropriate KMS key and that the parameter is encrypted with the correct Regional key.

A multi-Region recovery plan should include:

- Parameter names and hierarchy.
- Parameter types and tiers.
- KMS key identifiers and policies.
- IAM roles and permissions.
- Secret provisioning procedures.
- Application startup dependencies.
- Credential validity in the recovery Region.
- Tested restoration and failover procedures.

Do not assume that copying parameter metadata is sufficient for recovery. The application must be able to decrypt and use the restored value, and the corresponding credential must remain valid in the target system.

## Monitoring and Cost Considerations

Monitor Parameter Store and KMS usage as part of application operations.

| Area | What to monitor |
|---|---|
| Parameter Store API | Request volume, throttling, access failures |
| KMS | Decrypt and data-key operation activity, throttling, key errors |
| Application startup | Secret retrieval failures and initialization duration |
| Application runtime | Authentication failures and secret refresh failures |
| Rotation | Rotation execution status and post-rotation validation |
| Security | Unexpected parameter reads, writes, and key-policy changes |

Use CloudWatch metrics and CloudTrail events where applicable. Add application-level metrics for retrieval failures and refresh outcomes, but never include plaintext secret values in metric dimensions.

### Cost Factors

Costs depend on the parameter tier, API usage, KMS key type, and KMS API activity.

Important considerations:

- Standard parameters have no additional parameter storage charge under the standard tier's pricing model, subject to applicable service limits and usage rules.
- Advanced parameters incur parameter storage charges.
- Advanced parameter interactions and higher-throughput configurations can affect cost.
- Customer-managed KMS keys have key-storage and API-related pricing.
- KMS requests associated with encryption and decryption can contribute to operating costs.
- Frequent retrieval increases API activity and may increase KMS usage.

Consult current AWS pricing and service quotas before designing a high-volume configuration retrieval system.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is a problem | Recommended approach |
|---|---|---|
| Storing passwords as `String` | Values are not protected as `SecureString` | Use `SecureString` |
| Forgetting `WithDecryption=True` | Application receives ciphertext | Request decryption when retrieving sensitive values |
| Granting broad `ssm:GetParametersByPath` access | Workload may read more secrets than intended | Scope access to specific parameter paths |
| Ignoring KMS key policies | IAM permission alone may not authorize decryption | Validate the complete KMS authorization path |
| Fetching secrets on every API request | Adds latency and API load | Use startup retrieval or bounded caching |
| Assuming parameter updates refresh applications | Running processes retain previously loaded values | Implement refresh or deployment replacement |
| Treating versioning as rotation | Downstream credentials remain unchanged | Coordinate updates with the credential provider |
| Deleting an old KMS key too early | Existing ciphertext may become unrecoverable | Audit dependencies and test migration first |
| Logging SDK responses | Responses may contain plaintext secrets | Log metadata and sanitized error details only |
| Using `StringList` for complex objects | Parsing becomes fragile | Use JSON in `String` or `SecureString` |
| Sharing one secret across environments | Increases blast radius | Separate parameters and access roles by environment |
| Assuming Regional replication is automatic | Recovery Region may not have required parameters | Implement and test Regional provisioning |

## Interview Questions

### What are the three Parameter Store parameter types?

- `String`: Plain-text scalar values.
- `StringList`: Comma-separated plain-text values.
- `SecureString`: Values encrypted using AWS KMS.

### What is the difference between String and SecureString?

`String` stores a plain-text value. `SecureString` stores an encrypted value and requires appropriate authorization to decrypt it.

### What happens if you retrieve SecureString without WithDecryption?

Parameter Store returns the encrypted ciphertext rather than the original plaintext value.

### What is the difference between Standard and Advanced SecureString encryption?

Standard `SecureString` uses direct KMS encryption. Advanced `SecureString` uses envelope encryption with a data key.

### Why would you use a customer-managed KMS key?

It provides additional control over key policies, administration, authorization, lifecycle management, and governance.

### Does SecureString automatically rotate database passwords?

No. It encrypts and stores the value. Rotation must update the actual database credential and then update the parameter through a coordinated workflow.

### Why should applications cache SecureString values?

Caching reduces network requests, API usage, KMS operations, latency, and throttling risk. The cache must still have a deliberate refresh and rotation strategy.

### Is Parameter Store suitable for storing private cryptographic keys?

It can store sensitive values, but it is not a dedicated cryptographic key-management interface. AWS KMS or CloudHSM is generally more appropriate when applications need controlled cryptographic operations without exporting private key material.

### What happens if the KMS key used by a SecureString parameter is disabled?

Operations requiring that key can fail, including decryption. Applications may be unable to retrieve the plaintext value until the key becomes usable again.

### Does Parameter Store automatically replicate parameters across Regions?

No. Regional provisioning or a supported replication workflow must be implemented and tested.

## Production Best Practices

- Use `String` for non-sensitive configuration, `StringList` for simple lists, and `SecureString` for confidential values.
- Use customer-managed KMS keys when explicit key-management controls are required.
- Apply least-privilege IAM permissions to both Parameter Store and KMS operations.
- Separate application read permissions from secret administration and key administration.
- Retrieve secrets at startup or through a bounded cache rather than on every request.
- Define cache refresh behavior and coordinate it with database connection pools and other dependent clients.
- Never log plaintext secrets or expose them through debugging and monitoring systems.
- Treat parameter updates, credential rotation, and application refresh as separate operations that must be coordinated.
- Test recovery in another Region, including KMS authorization and downstream credential validity.
- Monitor retrieval failures, throttling, KMS activity, and unexpected changes through CloudWatch and CloudTrail.

## Key Takeaways

- Parameter Store provides `String`, `StringList`, and `SecureString` for different configuration and sensitivity requirements.
- `SecureString` uses AWS KMS; Standard parameters use direct encryption, while Advanced parameters use envelope encryption.
- Successful decryption depends on the complete authorization path, including IAM permissions and KMS key policies.
- Parameter versioning and encryption do not provide automatic credential rotation or application refresh.
- Production systems should use least-privilege access, controlled caching, secret-safe logging, and tested Regional recovery procedures.