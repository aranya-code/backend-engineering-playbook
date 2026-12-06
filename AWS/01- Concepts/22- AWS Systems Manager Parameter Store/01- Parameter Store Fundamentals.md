# 01- Parameter Store Fundamentals

## Overview

AWS Systems Manager Parameter Store is a managed configuration and secrets storage service provided by AWS Systems Manager. It allows applications and infrastructure automation workflows to centrally store, organize, retrieve, and manage configuration values.

Parameter Store is commonly used for:

- Application configuration such as database hostnames and service endpoints.
- Environment-specific settings.
- Feature flags and operational parameters.
- Deployment configuration.
- Sensitive values such as passwords and API tokens through `SecureString`.
- Infrastructure automation and AWS service configuration.

For backend applications built with Python, Django, FastAPI, Celery, and microservices, Parameter Store provides a centralized configuration source without requiring sensitive values to be embedded in source code or container images.

Parameter Store supports hierarchical naming, versioning, IAM-based access control, encryption through AWS KMS, and integration with other AWS services.

## Why Parameter Store Matters

Backend applications require configuration that changes independently of application code.

Examples include:

- Database connection endpoints.
- Redis hostnames.
- External API URLs.
- Feature flags.
- Application timeout values.
- Third-party API credentials.
- Environment-specific service configuration.

Keeping these values inside source code or deployment artifacts creates operational and security problems.

Parameter Store separates configuration from application deployment and provides a centralized mechanism for managing values across environments.

### Configuration Management Approaches

| Approach | Advantages | Limitations |
|---|---|---|
| Hardcoded configuration | Simple implementation | Requires code changes and creates security risks |
| `.env` files | Convenient for local development | Difficult to manage securely across distributed environments |
| Container environment variables | Easy runtime injection | Requires a secure provisioning mechanism and refresh strategy |
| Kubernetes ConfigMaps | Native Kubernetes configuration management | Limited to Kubernetes environments |
| AWS Systems Manager Parameter Store | Centralized AWS configuration, IAM access, versioning, and KMS encryption | Requires AWS connectivity and API authorization |
| AWS Secrets Manager | Managed secret lifecycle and rotation | Designed primarily for sensitive information and has a different pricing model |

Parameter Store is particularly useful when an application needs centralized configuration management with both non-sensitive and encrypted values.

## Core Concepts

| Concept | Description | Engineering Relevance |
|---|---|---|
| Parameter | A named configuration value stored in Parameter Store. | Represents an individual application setting or secret. |
| Parameter name | Hierarchical identifier used to organize parameters. | Supports environment and application separation. |
| Parameter value | The stored configuration data. | Contains application settings, endpoints, or credentials. |
| Parameter type | Defines how the parameter value is stored and protected. | Determines whether encryption is applied. |
| `String` | Stores a plain-text string. | Suitable for non-sensitive configuration. |
| `StringList` | Stores a comma-separated list of values. | Suitable for simple lists of configuration values. |
| `SecureString` | Stores an encrypted parameter value using KMS. | Suitable for passwords, tokens, and sensitive configuration. |
| Parameter version | Identifies a particular revision of a parameter. | Supports updates and controlled rollback. |
| Parameter label | Associates a label with a parameter version. | Supports deployment and configuration workflows. |
| Parameter hierarchy | Organizes parameters through path-like names. | Enables environment-specific access patterns. |
| Parameter tier | Defines storage and feature limits. | Affects capacity, advanced features, and pricing. |

## Parameter Store Architecture

Parameter Store is part of AWS Systems Manager. Applications communicate with it through AWS service APIs.

The application authenticates using an AWS workload identity, and IAM evaluates whether the principal can retrieve the requested parameter.

For `SecureString`, AWS KMS provides encryption and decryption operations.

### High-Level Architecture

```mermaid
flowchart TB
    APP["Backend Application<br/>Django / FastAPI / Worker"]
    IAM["IAM Role / Policy"]
    PS["Systems Manager<br/>Parameter Store"]
    KMS["AWS KMS"]
    DB["Database / External Service"]

    APP -->|"GetParameter"| PS
    IAM -->|"Authorize access"| PS
    PS -->|"Decrypt SecureString"| KMS
    KMS -->|"Decrypted value"| PS
    PS -->|"Configuration value"| APP
    APP -->|"Connect using configuration"| DB
```

### Parameter Retrieval Lifecycle

1. The application obtains AWS credentials through its workload identity.
2. The application calls the Systems Manager `GetParameter` API.
3. AWS evaluates the caller's IAM permissions.
4. Parameter Store retrieves the requested parameter.
5. For `SecureString`, the service uses KMS to decrypt the encrypted value when decryption is requested.
6. Parameter Store returns the value to the authorized application.
7. The application validates and uses the configuration.

The application receives plaintext when retrieving a `SecureString` with decryption enabled. It must protect the returned value just as carefully as any other credential.

## Parameter Types

Parameter Store supports three primary parameter types.

### String

`String` stores plain-text values without KMS encryption.

Typical use cases:

- Database hostnames.
- Service URLs.
- Application timeouts.
- Non-sensitive feature flags.
- Environment identifiers.

Example:

```text
/orders/production/database/host
```

Value:

```text
orders-db.internal.example
```

### StringList

`StringList` stores a comma-separated list of values.

Example:

```text
/orders/production/allowed-origins
```

Value:

```text
https://app.example.com,https://admin.example.com
```

Applications receive the value as a string and must parse it when a list is required.

Avoid using `StringList` when list elements themselves require commas or complex structured data. Use a JSON string parameter when a structured configuration format is more appropriate.

### SecureString

`SecureString` stores sensitive values encrypted through AWS KMS.

Typical use cases:

- Database passwords.
- Third-party API tokens.
- Service credentials.
- Sensitive application configuration.

Example:

```text
/orders/production/database/password
```

Value:

```text
replace-with-managed-password
```

When retrieving a `SecureString`, the application must request decryption.

### Parameter Type Comparison

| Feature | String | StringList | SecureString |
|---|---|---|---|
| Stores plaintext configuration | Yes | Yes | No, stored encrypted |
| KMS encryption | No | No | Yes |
| Suitable for credentials | No | No | Yes |
| Supports lists | No | Yes | Can store structured text |
| Retrieval decryption flag | Not required | Not required | Required for plaintext retrieval |
| Typical use | Endpoints and settings | Simple lists | Passwords and tokens |

## Parameter Naming and Hierarchy

Parameter Store supports hierarchical parameter names using `/` separators.

A consistent naming convention makes configuration easier to discover, authorize, and manage.

Recommended structure:

```text
/<application>/<environment>/<component>/<setting>
```

Example:

```text
/orders/production/database/host
/orders/production/database/port
/orders/production/database/name
/orders/production/database/password

/orders/production/redis/host
/orders/production/redis/port

/orders/production/external-api/base-url
/orders/production/external-api/api-token
```

For a staging environment:

```text
/orders/staging/database/host
/orders/staging/database/password
/orders/staging/redis/host
```

### Naming Best Practices

- Use consistent application and environment identifiers.
- Keep parameter names stable across deployments.
- Separate production and non-production configurations.
- Use meaningful component and setting names.
- Avoid storing secret values in parameter names.
- Use tags where supported and appropriate for ownership and inventory.
- Keep parameter paths aligned with IAM access boundaries.

### Hierarchical Access

Applications can retrieve parameters by path.

For example:

```text
/orders/production/database/
```

A workload can be granted access to parameters under a specific hierarchy when the IAM policy is appropriately scoped.

However, access to a parent path through recursive retrieval can expose every accessible descendant parameter. Do not grant broad path access without reviewing the entire hierarchy.

## Standard and Advanced Parameter Tiers

Parameter Store provides Standard and Advanced parameter tiers.

The tier determines storage limits and available capabilities.

| Feature | Standard | Advanced |
|---|---|---|
| Maximum value size | 4 KB | 8 KB |
| Maximum parameters per account and Region | 10,000 | Higher service quota |
| Parameter policies | Not supported | Supported |
| Advanced features | Limited | Additional lifecycle and governance features |
| Pricing | No additional parameter storage charge within the standard offering | Charged according to advanced parameter pricing |
| Typical use | General application configuration | Larger values and advanced parameter-management requirements |

Service quotas and pricing can change. Verify the current AWS documentation before designing around a specific quota.

### Choosing a Tier

Use Standard parameters when:

- Configuration values fit within the size limit.
- Parameter policies are unnecessary.
- The standard account quota is sufficient.

Use Advanced parameters when:

- Values exceed the Standard size limit.
- Parameter policies are required.
- Advanced parameter features justify the additional cost.

Do not select Advanced tier automatically for every parameter. Evaluate actual requirements and lifecycle needs.

## Parameter Versioning and Labels

Parameter Store maintains versions when a parameter value is updated.

Each parameter version represents a specific value.

Example:

| Version | Value | Purpose |
|---|---|---|
| 1 | `db.internal.old` | Initial database endpoint |
| 2 | `db.internal.new` | Updated endpoint |
| 3 | `db.internal.new` | Subsequent configuration update |

Parameter versions support configuration history and controlled retrieval.

### Parameter Labels

Labels can be attached to parameter versions to identify deployment or lifecycle states.

For example:

```text
current
previous
production
candidate
```

Labels are useful for deployment workflows that need to refer to a particular version without hardcoding its version number.

A label is not an independent copy of the parameter. It points to a version and can be moved to another version.

### Retrieve a Specific Version

```bash
aws ssm get-parameter \
    --name "/orders/production/database/host:2" \
    --region ap-south-1
```

Retrieve a parameter using a label:

```bash
aws ssm get-parameter \
    --name "/orders/production/database/host:production" \
    --region ap-south-1
```

Applications should use labels or explicit version references only when the deployment design requires them. For ordinary configuration retrieval, stable parameter names are usually sufficient.

## Encryption with AWS KMS

`SecureString` parameters use AWS KMS to encrypt sensitive values.

Parameter Store supports two encryption approaches depending on the parameter tier.

### Standard SecureString

For Standard `SecureString` parameters, Parameter Store uses KMS encryption operations to protect the parameter value.

The encryption and decryption operations are managed by the service.

Applications retrieve plaintext values by using the decryption option.

### Advanced SecureString

Advanced `SecureString` parameters use envelope encryption.

The parameter value is encrypted using data-key material, while KMS protects the data key.

This allows larger encrypted parameter values to be managed without requiring direct KMS encryption of the entire payload.

### AWS Managed Key and Customer-Managed Key

Parameter Store can use the AWS managed KMS key:

```text
alias/aws/ssm
```

A customer-managed KMS key can be selected when additional control is required.

| Dimension | AWS Managed Key | Customer-Managed Key |
|---|---|---|
| Key administration | AWS managed | Customer controlled |
| Custom key policy | Limited | Supported |
| Cross-account access | Limited for this use case | Supported with appropriate configuration |
| Key lifecycle control | AWS managed | Customer controlled |
| Operational complexity | Lower | Higher |
| Typical use | Standard encryption requirements | Custom governance and key-management requirements |

Use a customer-managed key when explicit key policies, cross-account access, or key administration separation are required.

### Important KMS Permissions

For customer-managed KMS keys, the caller and service integration must have the required authorization.

Commonly relevant permissions include:

- `kms:Decrypt` for retrieving encrypted values.
- `kms:Encrypt` for supported encryption workflows.
- `kms:GenerateDataKey` for envelope-encryption workflows where required.
- `kms:DescribeKey` where required by the integration or management workflow.

The exact permissions depend on the operation, parameter tier, and service integration.

Do not grant every application role broad KMS permissions.

## Creating Parameters with AWS CLI

The AWS CLI provides commands to create, update, retrieve, and delete parameters.

### Create a String Parameter

```bash
aws ssm put-parameter \
    --name "/orders/production/database/host" \
    --type String \
    --value "orders-db.internal.example" \
    --description "Production database hostname" \
    --region ap-south-1
```

### Create a StringList Parameter

```bash
aws ssm put-parameter \
    --name "/orders/production/allowed-origins" \
    --type StringList \
    --value "https://app.example.com,https://admin.example.com" \
    --region ap-south-1
```

### Create a SecureString Parameter

```bash
aws ssm put-parameter \
    --name "/orders/production/database/password" \
    --type SecureString \
    --value "replace-with-managed-password" \
    --key-id alias/orders-parameters \
    --region ap-south-1
```

The example uses a customer-managed KMS key alias.

Avoid placing actual production credentials directly in shell commands. Command-line arguments may be exposed through shell history, process inspection, terminal recordings, or CI/CD logs.

Use a controlled provisioning workflow that obtains sensitive values from an approved source.

### Update a Parameter

```bash
aws ssm put-parameter \
    --name "/orders/production/database/host" \
    --type String \
    --value "orders-db-v2.internal.example" \
    --overwrite \
    --region ap-south-1
```

Updating an existing parameter creates a new version.

### Retrieve a Parameter

```bash
aws ssm get-parameter \
    --name "/orders/production/database/host" \
    --region ap-south-1
```

Retrieve a `SecureString` with decryption:

```bash
aws ssm get-parameter \
    --name "/orders/production/database/password" \
    --with-decryption \
    --region ap-south-1
```

Without `--with-decryption`, the returned value remains encrypted.

### Retrieve Multiple Parameters

```bash
aws ssm get-parameters \
    --names \
        "/orders/production/database/host" \
        "/orders/production/database/port" \
        "/orders/production/database/password" \
    --with-decryption \
    --region ap-south-1
```

### Retrieve Parameters by Path

```bash
aws ssm get-parameters-by-path \
    --path "/orders/production/database/" \
    --recursive \
    --with-decryption \
    --region ap-south-1
```

For large parameter hierarchies, handle pagination using the API's `NextToken` response.

Avoid printing decrypted parameter values into CI logs or terminal output.

## Python Integration with Boto3

Python applications can access Parameter Store through Boto3.

Install the AWS SDK:

```bash
pip install boto3
```

### Retrieve a Single Parameter

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


class ParameterStoreError(RuntimeError):
    pass


class ParameterStoreClient:
    def __init__(self, region_name: str) -> None:
        self._client = boto3.client(
            "ssm",
            region_name=region_name,
        )

    def get_parameter(
        self,
        name: str,
        decrypt: bool = False,
    ) -> str:
        try:
            response = self._client.get_parameter(
                Name=name,
                WithDecryption=decrypt,
            )

            return response["Parameter"]["Value"]

        except (ClientError, BotoCoreError) as exc:
            raise ParameterStoreError(
                f"Unable to retrieve parameter {name!r}."
            ) from exc
```

### Usage

```python
parameter_store = ParameterStoreClient(
    region_name="ap-south-1",
)

database_host = parameter_store.get_parameter(
    "/orders/production/database/host",
)

database_password = parameter_store.get_parameter(
    "/orders/production/database/password",
    decrypt=True,
)
```

The implementation:

- Uses the AWS credential provider chain.
- Reuses the Boto3 client.
- Supports encrypted parameter retrieval.
- Avoids logging parameter values.
- Wraps SDK exceptions in an application-specific exception.

Production code should also validate configuration types and required values.

## Retrieving Multiple Parameters

Applications often require multiple related configuration values during startup.

Use `GetParameters` when retrieving a known set of parameter names.

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


def load_database_configuration(
    region_name: str,
) -> dict[str, str]:
    client = boto3.client(
        "ssm",
        region_name=region_name,
    )

    names = [
        "/orders/production/database/host",
        "/orders/production/database/port",
        "/orders/production/database/name",
        "/orders/production/database/username",
        "/orders/production/database/password",
    ]

    try:
        response = client.get_parameters(
            Names=names,
            WithDecryption=True,
        )

    except (ClientError, BotoCoreError) as exc:
        raise RuntimeError(
            "Unable to load database configuration."
        ) from exc

    parameters = {
        item["Name"]: item["Value"]
        for item in response["Parameters"]
    }

    missing = set(names) - set(parameters)

    if missing:
        raise RuntimeError(
            "Required database configuration is missing."
        )

    return {
        "host": parameters[names[0]],
        "port": parameters[names[1]],
        "database": parameters[names[2]],
        "username": parameters[names[3]],
        "password": parameters[names[4]],
    }
```

`GetParameters` has a limit on the number of parameter names per request. For larger collections, split requests into supported batches.

The API can return invalid or inaccessible parameter names separately. Always validate that every required parameter was returned.

## Parameter Retrieval by Path

For applications that follow a consistent naming convention, retrieving a hierarchy can simplify configuration loading.

Example hierarchy:

```text
/orders/production/
    database/
        host
        port
        name
        username
        password
    redis/
        host
        port
    application/
        debug
        request-timeout
```

Python example:

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


def get_parameters_by_path(
    path: str,
    region_name: str,
    decrypt: bool = True,
) -> dict[str, str]:
    client = boto3.client(
        "ssm",
        region_name=region_name,
    )

    values: dict[str, str] = {}
    paginator = client.get_paginator(
        "get_parameters_by_path",
    )

    try:
        for page in paginator.paginate(
            Path=path,
            Recursive=True,
            WithDecryption=decrypt,
        ):
            for parameter in page["Parameters"]:
                values[parameter["Name"]] = parameter["Value"]

    except (ClientError, BotoCoreError) as exc:
        raise RuntimeError(
            f"Unable to retrieve parameters under {path!r}."
        ) from exc

    return values
```

### Security Consideration

Recursive path retrieval can expose all accessible descendant parameters.

For example, granting access to:

```text
/orders/production/
```

may expose database passwords, API tokens, and other sensitive values under that hierarchy.

Use narrower paths and IAM policies whenever possible.

## IAM Access Control

Parameter Store uses IAM policies to control access to parameters.

Common permissions include:

| IAM Action | Purpose |
|---|---|
| `ssm:GetParameter` | Retrieve one parameter. |
| `ssm:GetParameters` | Retrieve multiple parameters. |
| `ssm:GetParametersByPath` | Retrieve parameters under a hierarchy. |
| `ssm:PutParameter` | Create or update a parameter. |
| `ssm:DeleteParameter` | Delete a parameter. |
| `ssm:DeleteParameters` | Delete multiple parameters. |
| `ssm:DescribeParameters` | Retrieve parameter metadata. |
| `ssm:GetParameterHistory` | Retrieve parameter version history. |

Applications should normally receive read-only permissions.

### Example IAM Policy

The following policy allows an application to retrieve parameters under its production configuration hierarchy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersProductionParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": "arn:aws:ssm:ap-south-1:123456789012:parameter/orders/production/*"
    },
    {
      "Sid": "DecryptOrdersParameterKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/KEY_ID"
    }
  ]
}
```

Replace the account ID, Region, and KMS key ID with the actual deployment values.

For AWS-managed KMS keys, customer-managed key policy configuration is not available in the same way. For customer-managed keys, ensure the key policy permits the intended access.

### IAM Security Recommendations

- Use workload roles instead of static AWS access keys.
- Restrict access to specific parameter ARNs or paths.
- Separate production and staging permissions.
- Grant write permissions only to infrastructure automation roles.
- Avoid broad `ssm:*` permissions.
- Review KMS permissions for `SecureString` parameters.
- Treat recursive path access as a potentially broad permission.
- Restrict access to parameter history when historical values are sensitive.

## Parameter Policies

Parameter policies are available for Advanced parameters.

They support lifecycle and governance controls for parameter management.

Important policy types include:

| Policy | Purpose |
|---|---|
| Expiration | Defines when a parameter should expire. |
| ExpirationNotification | Sends notifications before a parameter expires. |
| NoChangeNotification | Notifies when a parameter has not changed within a configured period. |

Parameter policies are useful for configuration governance and operational hygiene.

Examples:

- Identifying stale credentials.
- Notifying owners about parameters that have not been updated.
- Enforcing lifecycle expectations for temporary configuration.

Parameter policies do not replace a complete secret rotation mechanism. An expiration notification does not automatically rotate a database password or update an external service.

## Integration with Django and FastAPI

Parameter Store should be accessed through a configuration or infrastructure layer rather than directly from business logic.

### Recommended Project Structure

```text
application/
├── api/
│   ├── routes/
│   └── dependencies.py
├── config/
│   ├── settings.py
│   └── validation.py
├── infrastructure/
│   ├── parameter_store.py
│   ├── secrets_manager.py
│   └── database.py
├── services/
└── main.py
```

### Django Integration

Django settings can load parameters during application initialization.

```python
import os

from myproject.infrastructure.parameter_store import (
    ParameterStoreClient,
)

AWS_REGION = os.environ.get(
    "AWS_REGION",
    "ap-south-1",
)

parameter_store = ParameterStoreClient(
    region_name=AWS_REGION,
)

DATABASE_HOST = parameter_store.get_parameter(
    "/orders/production/database/host",
)

DATABASE_PASSWORD = parameter_store.get_parameter(
    "/orders/production/database/password",
    decrypt=True,
)
```

The retrieved values can be used to construct Django's database configuration.

Django settings are generally initialized once per process. Parameter changes do not automatically update existing application workers.

Define a deployment or refresh strategy for configuration changes.

### FastAPI Integration

FastAPI can load configuration during lifespan initialization.

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from myproject.infrastructure.parameter_store import (
    ParameterStoreClient,
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    parameter_store = ParameterStoreClient(
        region_name="ap-south-1",
    )

    app.state.database_host = parameter_store.get_parameter(
        "/orders/production/database/host",
    )

    app.state.database_password = parameter_store.get_parameter(
        "/orders/production/database/password",
        decrypt=True,
    )

    yield

    app.state.database_password = None


app = FastAPI(lifespan=lifespan)
```

The example uses synchronous Boto3 calls during startup. If startup latency or asynchronous execution is important, isolate blocking SDK operations appropriately.

Do not retrieve parameters independently inside every request handler.

## Integration with Docker and Kubernetes

Parameter Store can provide configuration to containerized applications.

### Docker

A containerized application can retrieve parameters at runtime using its AWS workload identity.

Avoid embedding parameter values in:

- Dockerfiles.
- Build arguments.
- Image layers.
- Source-controlled environment files.
- Container image metadata.

For local development, use a separate AWS profile or another approved credential mechanism. Do not reuse production credentials.

### Amazon ECS

ECS task definitions support retrieving Systems Manager parameters and injecting them into container environment variables through the `secrets` configuration.

Example:

```json
{
  "containerDefinitions": [
    {
      "name": "orders-api",
      "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/orders-api:latest",
      "essential": true,
      "secrets": [
        {
          "name": "DATABASE_PASSWORD",
          "valueFrom": "arn:aws:ssm:ap-south-1:123456789012:parameter/orders/production/database/password"
        }
      ]
    }
  ]
}
```

For `SecureString`, ECS retrieves the decrypted value through the configured execution-role permissions.

The task execution role generally needs the required parameter retrieval permission and, for customer-managed KMS keys, the appropriate KMS decryption permission.

Injected values are resolved during task startup. Running tasks do not automatically receive parameter updates.

### Amazon EKS

Kubernetes workloads can access Parameter Store through supported AWS integrations.

A common approach is the AWS provider for the Secrets Store CSI Driver.

Typical flow:

1. Configure an EKS workload identity mechanism.
2. Grant the workload permission to retrieve required parameters.
3. Install the Secrets Store CSI Driver and AWS provider.
4. Define a `SecretProviderClass`.
5. Mount the selected parameter values into the application pod.
6. Configure the application to read and refresh values where supported.

Avoid copying sensitive parameter values into source-controlled Kubernetes manifests.

If values are synchronized into Kubernetes Secret objects, protect them through Kubernetes RBAC, encryption at rest, and appropriate cluster security controls.

## Networking and Connectivity

Parameter Store is accessed through AWS Systems Manager service APIs.

Applications communicate with the regional Systems Manager endpoint using HTTPS.

For workloads in private subnets, connectivity can be provided through:

- NAT Gateway and the regional public service endpoint.
- AWS PrivateLink through the Systems Manager interface VPC endpoint.

### Private VPC Endpoint Considerations

- Configure the required interface endpoint in appropriate subnets.
- Enable private DNS where appropriate.
- Restrict endpoint security-group access to approved workloads.
- Review endpoint policies.
- Validate DNS resolution and routing.
- Confirm connectivity from the actual container or Kubernetes runtime.
- Account for KMS connectivity and other dependencies in the overall architecture.

A Systems Manager endpoint does not automatically provide private connectivity to every AWS service.

## Performance and Scalability

Parameter retrieval introduces network latency and AWS API usage.

Applications should avoid retrieving configuration values on every request.

### Performance Recommendations

- Retrieve configuration during application initialization.
- Use bounded in-memory caching where appropriate.
- Reuse Boto3 clients.
- Retrieve known parameters in batches.
- Use paginators for large hierarchies.
- Configure bounded retries for transient failures.
- Avoid unnecessary parameter updates.
- Monitor API throttling and retrieval latency.

### Caching Strategies

| Strategy | Advantages | Limitations |
|---|---|---|
| No cache | Retrieves the latest value on every call | Higher latency and API usage |
| Short TTL | Faster refresh after updates | More API requests |
| Long TTL | Lower API usage | Slower adoption of configuration changes |
| Startup-only retrieval | Simple runtime behavior | Requires restart or refresh after updates |

A cache TTL should reflect configuration criticality, update frequency, and availability requirements.

For example, a database hostname that changes infrequently may use a longer cache lifetime than a feature flag requiring rapid propagation.

### API Limits and Batching

Use `GetParameters` for a known set of parameter names and `GetParametersByPath` for hierarchical retrieval.

Both approaches have API limits and may require pagination or batching.

Do not assume that a single request can retrieve an unlimited number of parameters.

## Parameter Store vs Secrets Manager

Parameter Store and Secrets Manager overlap in their ability to store sensitive configuration, but their primary capabilities differ.

| Dimension | Parameter Store | Secrets Manager |
|---|---|---|
| Primary purpose | Configuration and parameter management | Secret lifecycle management |
| Non-sensitive configuration | Supported | Supported as secret values, but not its primary purpose |
| Encrypted values | `SecureString` | Encrypted secret values |
| KMS integration | Supported | Supported |
| Hierarchical naming | Native path-based organization | Secret naming and tags |
| Versioning | Supported | Supported with staging labels |
| Managed secret rotation | Not a native equivalent to Secrets Manager rotation workflows | Supported rotation workflows |
| Parameter policies | Advanced tier | Different lifecycle capabilities |
| Typical use | Application settings and operational configuration | Credentials, API tokens, and sensitive secrets |

### Choosing the Right Service

Use Parameter Store for:

- Application configuration.
- Environment-specific settings.
- Service endpoints.
- Operational parameters.
- Feature flags.
- Sensitive values where its `SecureString` capabilities meet the requirements.

Use Secrets Manager for:

- Database credentials requiring managed rotation.
- Third-party API credentials.
- Secrets requiring dedicated lifecycle management.
- Applications that need Secrets Manager rotation workflows.

A practical architecture can use both services. Store ordinary configuration in Parameter Store and credentials requiring managed rotation in Secrets Manager.

## Monitoring and Auditing

Parameter Store activity should be included in the application's operational monitoring and security auditing.

### CloudTrail

CloudTrail records supported Systems Manager API activity.

Relevant operations include:

- `GetParameter`
- `GetParameters`
- `GetParametersByPath`
- `PutParameter`
- `DeleteParameter`
- `DeleteParameters`
- `GetParameterHistory`

Audit events help identify:

- Which principal accessed a parameter.
- Which operation was performed.
- When the request occurred.
- Which parameter resource was involved.
- Which identity or workload initiated the request.

Do not assume that CloudTrail is a substitute for application-level monitoring.

### CloudWatch and Application Metrics

Monitor relevant service metrics and application behavior.

| Signal | Why It Matters |
|---|---|
| Parameter retrieval failures | Identifies IAM, KMS, network, and configuration problems |
| API latency | Detects configuration-loading delays |
| API throttling | Indicates excessive request volume |
| Parameter update activity | Helps identify unexpected configuration changes |
| Application authentication failures | Can indicate incorrect or outdated credentials |
| Cache refresh failures | Identifies workloads using potentially stale configuration |

Use CloudWatch alarms and centralized logging to detect operational problems.

Avoid logging decrypted `SecureString` values.

## High Availability and Disaster Recovery

Parameter Store is a Regional service. Parameters should not be assumed to be automatically replicated to another Region.

For multi-Region systems, define how configuration is provisioned and maintained in each deployment Region.

### Multi-Region Configuration

A common approach is to manage parameter definitions through infrastructure as code and deploy equivalent configuration into each Region.

Consider:

- Parameter naming consistency.
- Regional KMS keys.
- IAM policies in each Region.
- Configuration differences between Regions.
- Deployment ordering.
- Recovery of required application parameters.
- Secret availability in the recovery Region.

Parameter Store does not automatically replicate every parameter to another Region.

### Disaster Recovery Checklist

- [ ] Inventory parameters required by each application.
- [ ] Provision required parameters in recovery Regions.
- [ ] Configure suitable KMS keys in each Region.
- [ ] Validate application IAM permissions.
- [ ] Test retrieval from recovery workloads.
- [ ] Validate database and external-service connectivity.
- [ ] Include configuration recovery in deployment automation.
- [ ] Test recovery procedures periodically.

Infrastructure as code can help reproduce non-sensitive configuration. Sensitive values still require a secure provisioning and recovery mechanism.

## Cost Considerations

Parameter Store pricing depends on parameter tier and API usage.

Standard parameters are generally available without additional parameter storage charges within the standard offering. Advanced parameters have additional pricing.

Other potential costs include:

- Advanced parameter storage.
- API usage where applicable.
- KMS usage.
- NAT Gateway traffic.
- VPC interface endpoints.
- Related monitoring and automation resources.

### Cost Optimization

- Use Standard parameters when their limits satisfy requirements.
- Avoid unnecessary Advanced parameters.
- Cache frequently retrieved values.
- Retrieve parameters in batches.
- Remove obsolete parameters through an approved lifecycle process.
- Avoid unnecessary updates that create additional versions.
- Review network and KMS costs alongside Parameter Store usage.

Do not weaken access boundaries or combine unrelated secrets solely to reduce cost.

## Security Best Practices

### Access Control

- Use IAM roles and workload identities.
- Apply least-privilege permissions.
- Separate production and non-production parameter paths.
- Restrict `PutParameter` and deletion permissions.
- Review recursive path access carefully.
- Use customer-managed KMS keys when explicit key control is required.
- Review KMS key policies alongside IAM policies.

### Application Security

- Never log decrypted parameter values.
- Validate configuration before application startup.
- Avoid exposing configuration through health endpoints.
- Keep sensitive values out of exception messages.
- Protect environment variables and process inspection access.
- Use bounded caching with a documented refresh strategy.
- Avoid storing secrets in source code or container images.

### Infrastructure Security

- Provision parameters through controlled infrastructure automation.
- Protect CI/CD credentials and execution logs.
- Use private connectivity where required.
- Audit parameter access and modifications.
- Separate infrastructure administration from application runtime permissions.
- Monitor KMS key changes and scheduled deletion.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Storing passwords as `String` | Sensitive values are not protected through KMS encryption. | Use `SecureString`. |
| Forgetting `WithDecryption=True` | Applications receive encrypted values instead of plaintext. | Request decryption when retrieving `SecureString`. |
| Retrieving parameters on every request | Adds latency and API usage. | Use caching and startup initialization. |
| Granting access to an entire parent hierarchy | May expose unrelated sensitive parameters. | Restrict IAM access to required paths. |
| Ignoring KMS permissions | SecureString retrieval may fail. | Review KMS key policy and IAM authorization. |
| Using Standard tier for oversized values | Parameter creation fails when the size limit is exceeded. | Evaluate Advanced tier when required. |
| Assuming updates refresh running containers | Applications may continue using old configuration. | Implement refresh or deployment procedures. |
| Ignoring API pagination | Some parameters may not be processed. | Use SDK paginators and validate completeness. |
| Using Parameter Store as a full secret-rotation system | Credential changes may not be coordinated with downstream services. | Use Secrets Manager where managed rotation is required. |
| Printing decrypted values in CI/CD | Credentials may leak into build logs. | Suppress secret output and use secure execution workflows. |
| Assuming Regional replication | Recovery workloads may not find required parameters. | Provision and test configuration in each Region. |

## Production Engineering Checklist

### Configuration Design

- [ ] Define a consistent hierarchical naming convention.
- [ ] Separate configuration by application and environment.
- [ ] Select parameter types based on sensitivity.
- [ ] Select Standard or Advanced tier based on requirements.
- [ ] Define ownership and lifecycle for every parameter.
- [ ] Validate required configuration during startup.

### Security

- [ ] Use workload identities.
- [ ] Restrict access to required parameter ARNs.
- [ ] Use `SecureString` for sensitive values.
- [ ] Configure customer-managed KMS keys where required.
- [ ] Restrict write and delete permissions.
- [ ] Protect parameter history and decrypted values.
- [ ] Enable appropriate audit coverage.

### Reliability and Performance

- [ ] Retrieve configuration in batches where appropriate.
- [ ] Use bounded caching.
- [ ] Implement pagination for hierarchical retrieval.
- [ ] Configure bounded retries with backoff.
- [ ] Monitor throttling and retrieval failures.
- [ ] Define behavior when Parameter Store is temporarily unavailable.
- [ ] Test configuration updates during rolling deployments.

### Deployment and Recovery

- [ ] Provision parameters through controlled automation.
- [ ] Avoid embedding credentials in images and source control.
- [ ] Validate ECS or EKS runtime permissions.
- [ ] Provision required configuration in recovery Regions.
- [ ] Test KMS access during recovery.
- [ ] Document parameter rollback and restoration procedures.

## Interview Questions

**What is AWS Systems Manager Parameter Store?**

A managed service for storing and retrieving application configuration and sensitive values. It supports hierarchical naming, versioning, IAM access control, and KMS encryption through `SecureString`.

**What are the three parameter types?**

`String`, `StringList`, and `SecureString`.

**What is the difference between String and SecureString?**

`String` stores plain-text values. `SecureString` encrypts values using AWS KMS and requires decryption permission when retrieving plaintext.

**What is the difference between Standard and Advanced parameters?**

Advanced parameters support larger values, parameter policies, and higher capacity limits, with additional pricing.

**How does Parameter Store integrate with KMS?**

Parameter Store uses KMS to encrypt and decrypt `SecureString` values. Advanced `SecureString` parameters use envelope encryption.

**What is the difference between Parameter Store and Secrets Manager?**

Parameter Store is primarily a configuration-management service. Secrets Manager is designed for secret lifecycle management and supports managed rotation workflows.

**How can an application retrieve multiple parameters efficiently?**

Use `GetParameters` for a known set of parameter names or `GetParametersByPath` for hierarchical retrieval. Handle API limits and pagination.

**Does updating a parameter automatically update running applications?**

No. Applications generally need to retrieve the updated value through a refresh mechanism or restart.

**How should Parameter Store be used in a microservices architecture?**

Organize parameters by application and environment, grant each workload access only to its required paths, and isolate retrieval behind a configuration layer.

**Does Parameter Store automatically replicate parameters across Regions?**

No. Regional configuration must be provisioned or replicated through an appropriate deployment or automation strategy.

## Key Takeaways

- Parameter Store centralizes application configuration and supports hierarchical naming, versioning, IAM authorization, and KMS encryption.
- Use `String` and `StringList` for non-sensitive configuration and `SecureString` for sensitive values.
- Applications should retrieve configuration through a dedicated infrastructure layer and use bounded caching rather than making API calls per request.
- IAM permissions and KMS key policies must be designed together for encrypted parameter access.
- Parameter Store and Secrets Manager serve different lifecycle requirements; use each service according to configuration, security, and rotation needs.