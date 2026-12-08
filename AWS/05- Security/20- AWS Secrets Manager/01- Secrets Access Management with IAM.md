# 01- Secrets Access Management with IAM

## Overview

AWS Secrets Manager stores, encrypts, retrieves, and manages sensitive application information such as database credentials, API keys, OAuth client secrets, and third-party service credentials.

IAM controls which users, roles, and AWS services can perform operations on those secrets.

Secrets access management is a critical security boundary in backend systems. A compromised application workload should not automatically gain access to every secret in an AWS account. Each workload should receive only the permissions required to retrieve and use its own credentials.

Secrets Manager access control combines several security mechanisms:

- **IAM identity-based policies:** Define what an IAM user or role can do.
- **Secrets Manager resource-based policies:** Define which principals can access an individual secret.
- **AWS KMS key policies and IAM permissions:** Control access to the encryption key protecting a secret.
- **IAM conditions:** Restrict access based on tags, VPC endpoints, Regions, and other supported request attributes.
- **AWS Organizations controls:** Service control policies and permissions boundaries can impose additional restrictions.

A production design must consider all applicable authorization layers. Permission to call `secretsmanager:GetSecretValue` does not necessarily mean the caller can decrypt the secret, and permission to decrypt a KMS key does not independently grant access to a secret.

## Secrets Manager IAM Authorization Model

Secrets Manager uses IAM to authorize API operations.

By default, IAM identities do not have permission to access secrets. An identity must receive an applicable allow through its identity policy or, where appropriate, a resource-based policy.

For a same-account request, authorization evaluates applicable identity-based policies, resource-based policies, and other policy controls. Explicit denies override allows, while the absence of an applicable allow results in an implicit deny.

For cross-account access, both the secret-owning account and the caller's account must authorize the request.

### Main Authorization Components

| Component | Responsibility | Example |
|---|---|---|
| IAM identity policy | Grants permissions to an IAM identity | Application role can retrieve a specific secret |
| Secret resource policy | Grants access to principals on a particular secret | A role in another account can retrieve a secret |
| KMS key policy | Controls access to the encryption key | Application role can decrypt using a customer-managed key |
| IAM condition | Adds restrictions to an allow or deny | Access only through a specific VPC endpoint |
| Permissions boundary | Limits the maximum permissions an identity can receive | Application roles cannot exceed approved secret access |
| Service control policy | Establishes organization-level permission guardrails | Workloads cannot delete production secrets |

### Authorization Flow

```mermaid
flowchart TD
    A["Application or IAM Principal"] --> B["AWS Credentials"]
    B --> C["Secrets Manager API Request"]
    C --> D["IAM Authorization Evaluation"]
    D --> E["Identity-Based Policies"]
    D --> F["Secret Resource Policy"]
    D --> G["Organizations and Other Guardrails"]
    E --> H{"Access Allowed?"}
    F --> H
    G --> H
    H -->|"No"| I["Access Denied"]
    H -->|"Yes"| J["Retrieve Encrypted Secret"]
    J --> K["KMS Decryption Authorization"]
    K --> L{"Decrypt Allowed?"}
    L -->|"No"| I
    L -->|"Yes"| M["Return Secret Value"]
```

The diagram represents the main authorization stages. The effective decision depends on all applicable policies and conditions, including explicit denies.

## IAM Identity-Based Policies

An identity-based policy is attached to an IAM user, group, or role.

For backend workloads, IAM roles are generally preferred over long-lived IAM user access keys.

Examples of identities that may need Secrets Manager access include:

- EC2 instance roles.
- ECS task roles.
- EKS workload roles through EKS Pod Identity or IRSA.
- Lambda execution roles.
- CI/CD deployment roles.
- Administrative IAM roles.

### Read Access to a Specific Secret

Suppose an application needs to retrieve a database credential stored in:

```text
arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf
```

Attach the following policy to the application's IAM role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf"
    }
  ]
}
```

This grants permission to retrieve the specified secret.

The application does not need permission to create, update, delete, rotate, or enumerate secrets merely to retrieve a credential.

### Read Access to a Secret and Its Metadata

Some applications need to inspect secret metadata in addition to retrieving its value.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf"
    }
  ]
}
```

`DescribeSecret` returns metadata such as tags, rotation configuration, and version information. It does not return the secret value.

Keep metadata access separate from value retrieval when different operational responsibilities require different permissions.

### Secret ARN and Random Suffix

Secrets Manager appends a six-character random suffix to the secret ARN.

For example:

```text
Secret name:
production/orders/database

Secret ARN:
arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf
```

When writing IAM policies, prefer the complete ARN when it is known.

For policies that must match a secret by name, account for the generated suffix. A wildcard can be used carefully:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-*"
    }
  ]
}
```

Avoid broad patterns such as `secret:*` unless the workload genuinely requires access to every secret in the account.

## Secrets Manager IAM Actions

IAM actions should match the application's actual operational responsibilities.

| IAM action | Purpose | Typical principal |
|---|---|---|
| `secretsmanager:GetSecretValue` | Retrieve secret contents | Application role |
| `secretsmanager:DescribeSecret` | Read secret metadata | Application or operations role |
| `secretsmanager:ListSecrets` | Enumerate secrets | Inventory or administration role |
| `secretsmanager:ListSecretVersionIds` | List secret versions | Operations role |
| `secretsmanager:PutSecretValue` | Create a new secret version | Rotation or deployment role |
| `secretsmanager:CreateSecret` | Create a secret | Provisioning role |
| `secretsmanager:UpdateSecret` | Update secret configuration or value | Secret administration role |
| `secretsmanager:DeleteSecret` | Schedule secret deletion | Restricted administration role |
| `secretsmanager:RotateSecret` | Configure or initiate rotation | Rotation administration role |
| `secretsmanager:GetResourcePolicy` | Retrieve a secret resource policy | Security or administration role |
| `secretsmanager:PutResourcePolicy` | Attach or replace a resource policy | Restricted security administration role |
| `secretsmanager:BatchGetSecretValue` | Retrieve multiple secret values | Application role with batch requirements |

Use the AWS Secrets Manager Service Authorization Reference to verify resource-level support and condition keys for each action:

[Secrets Manager Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html)

### Separate Read, Write, and Administration Permissions

Avoid attaching a broad Secrets Manager policy to every application role.

A practical separation is:

| Role | Permissions |
|---|---|
| Application runtime role | `GetSecretValue` for explicitly assigned secrets |
| Deployment role | Create or update secrets required by deployment |
| Rotation Lambda role | Access the specific secret and target credential system |
| Security administration role | Manage resource policies and access configuration |
| Audit role | Inspect metadata and relevant policies without retrieving secret values |

This separation reduces the impact of compromised application credentials.

## Access to Secrets Encrypted with AWS KMS

Secrets Manager encrypts secret values using AWS KMS.

The authorization requirements depend on the KMS key protecting the secret.

### AWS Managed Key

By default, Secrets Manager uses the AWS managed key:

```text
aws/secretsmanager
```

For ordinary same-account retrieval, the application typically needs `secretsmanager:GetSecretValue`. It does not normally need a separately granted `kms:Decrypt` permission for the AWS managed key.

The AWS managed key is convenient when the default encryption configuration is sufficient.

### Customer-Managed KMS Key

A customer-managed KMS key provides additional control over:

- Key policies.
- IAM permissions.
- Key rotation configuration.
- Key administration.
- Cross-account access.
- Audit and governance requirements.

When a secret is encrypted with a customer-managed key, the caller generally needs:

1. `secretsmanager:GetSecretValue` on the secret.
2. `kms:Decrypt` on the KMS key.
3. Authorization through the KMS key policy or an applicable grant.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf"
    },
    {
      "Sid": "DecryptOrdersSecret",
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The KMS key policy must also permit the required authorization path. An IAM allow alone does not automatically grant access when the key policy does not enable IAM delegation or directly authorize the principal.

### Restrict KMS Usage Through Secrets Manager

A customer-managed key policy can restrict decryption to requests made through Secrets Manager.

Example condition:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApplicationDecryptThroughSecretsManager",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/OrdersApplicationRole"
      },
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "secretsmanager.ap-south-1.amazonaws.com",
          "kms:CallerAccount": "123456789012"
        }
      }
    }
  ]
}
```

This is an illustrative key-policy statement. Integrate it with the complete key policy and preserve appropriate key-administration and recovery permissions.

The `kms:ViaService` condition restricts use of the key through the specified AWS service and Region. It is useful when an application should decrypt Secrets Manager values but should not directly use the KMS key for unrelated cryptographic operations.

Do not copy this statement as a replacement for an existing KMS key policy.

## Resource-Based Policies

A resource-based policy is attached directly to a secret.

It defines which principals can access that secret and which operations they can perform.

Use resource policies when:

- Multiple IAM roles need access to one secret.
- A secret must be shared with another AWS account.
- Access should be controlled at the secret level.
- A resource-specific security boundary is required.

### Example Resource Policy

The following policy allows a specific IAM role to retrieve a secret:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrdersApplicationRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/OrdersApplicationRole"
      },
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
  ]
}
```

In a Secrets Manager resource policy, `Resource` is normally `"*"` because the policy is attached to the individual secret.

This policy does not automatically grant access to the KMS key. The principal must also satisfy the KMS authorization requirements.

### Resource Policy Security Validation

When attaching resource policies, use the `--block-public-policy` option where supported.

Secrets Manager can use automated reasoning to identify policies that allow broad public access.

Example:

```bash
aws secretsmanager put-resource-policy \
  --secret-id production/orders/database \
  --resource-policy file://resource-policy.json \
  --block-public-policy \
  --region ap-south-1
```

`BlockPublicPolicy` is an important safeguard, but it does not replace manual policy review or least-privilege design.

Also remember that `PutResourcePolicy` replaces the existing resource policy. Retrieve and review the current policy before updating it.

## IAM Conditions and Attribute-Based Access Control

IAM conditions provide additional restrictions on secret access.

They are useful when permission should depend on resource tags, request context, network path, or other supported attributes.

### Restrict Access Using Resource Tags

Suppose production secrets are tagged:

```text
Environment = production
Application = orders
```

An IAM policy can allow access only to secrets with matching tags.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersProductionSecrets",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Environment": "production",
          "aws:ResourceTag/Application": "orders"
        }
      }
    }
  ]
}
```

This is an example of attribute-based access control (ABAC).

It reduces the need to maintain a separate explicit ARN for every secret, but it also makes tagging part of the authorization boundary.

Production considerations:

- Restrict who can add, modify, or remove security-relevant tags.
- Prevent application roles from changing their own authorization tags.
- Use consistent tag naming and values.
- Test behavior when tags are missing or changed.
- Avoid relying on tags that untrusted principals can modify.

### Restrict Access Through a VPC Endpoint

Secrets Manager supports interface VPC endpoints.

A policy can restrict access to requests that use a specific endpoint.

Example resource-policy deny:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRequestsOutsideApprovedEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:sourceVpce": "vpce-0123456789abcdef0"
        }
      }
    }
  ]
}
```

This restricts secret retrieval to requests arriving through the specified VPC endpoint.

Before applying this restriction, verify all legitimate access paths, including:

- Application workloads.
- Rotation Lambda functions.
- Administrative access.
- Deployment pipelines.
- AWS services that retrieve the secret.

A VPC endpoint condition can unintentionally block legitimate service integrations if their requests do not arrive through the expected endpoint.

## Secret Access for AWS Compute Services

Applications should use workload-specific IAM roles rather than shared credentials.

### EC2 Instance Role

An EC2 application can retrieve secrets through the instance profile role.

```mermaid
flowchart LR
    APP["Application on EC2"] --> SDK["AWS SDK"]
    SDK --> IMDS["Instance Metadata Service"]
    IMDS --> ROLE["EC2 Instance Role"]
    ROLE --> SM["Secrets Manager"]
    SM --> KMS["AWS KMS"]
    KMS --> SM
    SM --> APP
```

The application obtains temporary credentials from the instance role through the AWS SDK credential provider chain.

Do not place IAM access keys in environment variables or configuration files on the EC2 instance.

### ECS Task Role

For Amazon ECS, use the task role for application access to Secrets Manager.

| Role | Responsibility |
|---|---|
| Task execution role | Allows ECS infrastructure and agent operations, including supported image pulls and secret injection |
| Task role | Provides AWS permissions to the application running inside the container |

If application code retrieves secrets using Boto3, the task role should contain the required `secretsmanager:GetSecretValue` and, when applicable, KMS permissions.

Do not confuse the task execution role with the task role.

### EKS Workload Identity

For Kubernetes workloads on EKS, use EKS Pod Identity or IAM Roles for Service Accounts (IRSA).

Each workload should receive a dedicated IAM role with access only to its required secrets.

Avoid granting Secrets Manager access to the worker node role unless node-level access is explicitly required.

A Kubernetes workload can retrieve a secret using Boto3 through the configured AWS credential provider chain.

### Lambda Execution Role

A Lambda function that retrieves a secret at runtime needs permission through its execution role.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/orders/database-AbCdEf"
    }
  ]
}
```

Add `kms:Decrypt` when required by the customer-managed KMS key configuration.

For Lambda functions running inside a VPC, configure network connectivity to Secrets Manager, commonly through a VPC interface endpoint or an appropriate network egress path.

## Cross-Account Secret Access

Cross-account access allows an IAM principal in one AWS account to retrieve a secret owned by another account.

Example architecture:

- Account A owns the production secret.
- Account B runs the application.
- Account B contains the application's IAM role.
- Account A grants that role access through the secret's resource policy.
- The KMS key policy in Account A permits the required decryption operation.

```mermaid
flowchart TD
    subgraph A["Account A - Security Account"]
        SECRET["Secrets Manager Secret"]
        POLICY["Secret Resource Policy"]
        KEY["Customer-Managed KMS Key"]
        SECRET --> KEY
        POLICY --> SECRET
    end

    subgraph B["Account B - Application Account"]
        APP["Application"]
        ROLE["Application IAM Role"]
        IAM["Identity-Based Policy"]
        APP --> ROLE
        ROLE --> IAM
    end

    IAM --> SECRET
    POLICY --> ROLE
    ROLE --> KEY
    SECRET --> APP
```

### Resource Policy in the Secret-Owning Account

Attach a resource policy to the secret in Account A:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalApplicationRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/OrdersApplicationRole"
      },
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
  ]
}
```

### Identity Policy in the Application Account

Attach this policy to the application role in Account B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadCentralizedDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:111111111111:secret:production/orders/database-AbCdEf"
    },
    {
      "Sid": "DecryptCentralizedSecret",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:111111111111:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The KMS key policy in Account A must also authorize the external role or enable an appropriate IAM delegation path.

**Important:** Cross-account retrieval using Secrets Manager requires a customer-managed KMS key. The AWS managed `aws/secretsmanager` key cannot be used to authorize cross-account access in the same way.

Cross-account access should be restricted to specific roles and secrets. Avoid granting an entire external account broad access unless that is an intentional security design.

## Secrets Manager Access for Backend Applications

Backend services should retrieve secrets using their workload identity and the AWS SDK.

Avoid:

- Hardcoding secrets in Python settings.
- Storing secrets in Docker images.
- Committing credentials to Git.
- Passing secret values through command-line arguments.
- Sharing one IAM role across unrelated services.
- Logging complete secret responses.

### Boto3 Secret Retrieval

Example:

```python
import json
import boto3
from botocore.exceptions import ClientError


def get_database_secret(
    secret_arn: str,
    region_name: str = "ap-south-1",
) -> dict:
    client = boto3.client(
        "secretsmanager",
        region_name=region_name,
    )

    try:
        response = client.get_secret_value(
            SecretId=secret_arn,
            VersionStage="AWSCURRENT",
        )

        secret_string = response.get("SecretString")

        if secret_string is None:
            raise ValueError(
                "Expected a text-based database secret"
            )

        secret = json.loads(secret_string)

        required_fields = {"username", "password", "host", "dbname"}
        missing_fields = required_fields - secret.keys()

        if missing_fields:
            raise ValueError(
                "Database secret is missing required fields"
            )

        return secret

    except ClientError:
        raise
```

The example deliberately does not log the response or secret contents.

In production, the caller should handle service errors at an appropriate application boundary, distinguish access-denied errors from transient failures, and avoid exposing AWS error details to external API clients.

### FastAPI Integration

A FastAPI service can retrieve configuration through a dedicated secret provider.

```python
from functools import lru_cache

from pydantic import BaseModel


class DatabaseCredentials(BaseModel):
    username: str
    password: str
    host: str
    dbname: str


@lru_cache(maxsize=1)
def get_database_credentials() -> DatabaseCredentials:
    secret = get_database_secret(
        secret_arn=(
            "arn:aws:secretsmanager:ap-south-1:"
            "123456789012:secret:"
            "production/orders/database-AbCdEf"
        )
    )

    return DatabaseCredentials.model_validate(secret)
```

This example caches the credentials for the lifetime of the process. It is suitable only when the application has an explicit refresh strategy or can tolerate using the cached credentials until the process restarts.

For rotating credentials, a permanent process-level cache is insufficient. The application must refresh credentials and replace database connections safely.

### Django Integration

For Django applications:

- Retrieve secrets during controlled application initialization or through a dedicated configuration provider.
- Avoid fetching a secret on every request.
- Use a cache with a defined expiration and refresh strategy.
- Recreate database connections when credentials change.
- Ensure application workers can refresh credentials without exposing them in logs.

For Celery workers, remember that each worker process may hold its own cached configuration. Credential rotation must account for long-running processes.

## IAM Roles for Secret Rotation

Secret rotation requires more permissions than ordinary secret retrieval.

A rotation Lambda may need to:

- Read the current secret value.
- Create a pending secret version.
- Update credentials in the target system.
- Verify the new credentials.
- Move the `AWSCURRENT` staging label.
- Write the rotated secret value.

The rotation function should have a dedicated execution role.

Do not reuse the application's runtime role for secret administration and rotation.

### Example Permission Separation

| Operation | Application role | Rotation role |
|---|---:|---:|
| `GetSecretValue` | Yes | Yes |
| `DescribeSecret` | Optional | Yes |
| `PutSecretValue` | No | Yes |
| `UpdateSecretVersionStage` | No | Yes |
| Database credential update | No | Required target-system permissions |
| `DeleteSecret` | No | No, unless explicitly required |
| `PutResourcePolicy` | No | No |

The exact permissions depend on the rotation strategy and AWS rotation template. Review the required actions for the selected database engine or service.

Rotation workflows should be idempotent and should not expose credentials through logs or error messages.

## AWS CLI Operations

### Describe a Secret

```bash
aws secretsmanager describe-secret \
  --secret-id production/orders/database \
  --region ap-south-1
```

### Retrieve a Secret Value

```bash
aws secretsmanager get-secret-value \
  --secret-id production/orders/database \
  --version-stage AWSCURRENT \
  --region ap-south-1
```

This command returns the secret value to the caller. Avoid running it in shared terminals, CI logs, or environments where command output may be retained.

### Inspect a Secret Resource Policy

```bash
aws secretsmanager get-resource-policy \
  --secret-id production/orders/database \
  --region ap-south-1
```

### Attach a Resource Policy

```bash
aws secretsmanager put-resource-policy \
  --secret-id production/orders/database \
  --resource-policy file://resource-policy.json \
  --block-public-policy \
  --region ap-south-1
```

### Remove a Resource Policy

```bash
aws secretsmanager delete-resource-policy \
  --secret-id production/orders/database \
  --region ap-south-1
```

Removing a resource policy does not remove identity-based permissions attached to IAM principals. Review all authorization paths before assuming access has been revoked.

## Monitoring and Auditing

Secrets access should be monitored because secret retrieval is a sensitive operation.

Use CloudTrail to monitor supported Secrets Manager API activity.

Important events include:

- `GetSecretValue`
- `DescribeSecret`
- `PutSecretValue`
- `CreateSecret`
- `DeleteSecret`
- `PutResourcePolicy`
- `DeleteResourcePolicy`
- `RotateSecret`

Monitor for:

- Unexpected principals retrieving secrets.
- Access from unusual Regions or network paths.
- Unusual retrieval frequency.
- Failed access attempts.
- Unexpected resource policy changes.
- Secret deletion or rotation changes.
- Access outside normal deployment or application activity.

CloudTrail records supported API activity, but it does not provide a complete record of how an application uses a retrieved secret after receiving it.

Application audit events should record the secret identifier or logical configuration name, principal, operation, and correlation ID where appropriate. Never record the secret value.

## Performance and Scalability

Secrets Manager is a managed service, but secret retrieval still introduces network calls, authorization evaluation, KMS operations, and service latency.

Avoid retrieving secrets on every HTTP request.

Recommended patterns:

| Pattern | Benefit | Consideration |
|---|---|---|
| Process-level cache | Reduces repeated API calls | Requires refresh and rotation handling |
| SDK caching component | Simplifies caching and refresh behavior | Configure cache duration and rotation expectations |
| Startup retrieval | Loads configuration before serving requests | Startup depends on Secrets Manager availability |
| Periodic refresh | Supports credential rotation | Requires safe connection replacement |
| Backend secret provider | Centralizes retrieval and validation | Must avoid becoming an unnecessary bottleneck |

### Caching Considerations

Caching improves performance and reduces API request volume, but it creates a period during which an application may continue using an older credential.

Define:

- Maximum cache age.
- Refresh behavior.
- Retry strategy.
- Rotation coordination.
- Connection pool replacement.
- Behavior when refresh fails.

Do not assume that changing a secret in Secrets Manager automatically updates running application processes or existing database connections.

## Reliability and Disaster Recovery

A production secret access design should account for both Secrets Manager availability and the availability of the application dependencies that use the secret.

Recommended practices:

- Use workload roles rather than static AWS credentials.
- Configure appropriate SDK connection and retry behavior.
- Cache credentials for a controlled period.
- Define how applications behave when refresh fails.
- Monitor secret replication status when using multi-Region secrets.
- Document recovery procedures for KMS key and secret access failures.
- Restrict secret deletion and key administration.
- Test rotation and recovery procedures outside production.

Secrets Manager replication can improve availability across Regions, but it does not automatically replicate application infrastructure, IAM roles, network configuration, or databases.

A replicated secret also depends on the destination Region's KMS configuration and access policies.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Granting `secretsmanager:*` to application roles | Workloads can modify or delete secrets unnecessarily. | Grant only required API actions. |
| Using `Resource: "*"` for all application access | A compromised role may retrieve unrelated secrets. | Scope permissions to specific secret ARNs or controlled tags. |
| Forgetting KMS permissions | Secret retrieval fails when using a customer-managed key. | Review both Secrets Manager and KMS authorization. |
| Assuming IAM permission overrides a key policy | KMS may still deny decryption. | Configure the complete KMS authorization path. |
| Confusing ECS task and execution roles | Application code may lack the intended permissions or infrastructure roles become overprivileged. | Assign runtime access to the task role. |
| Giving EKS node roles access to all secrets | Every workload on the node may gain excessive access. | Use workload-specific identity through Pod Identity or IRSA. |
| Sharing secrets across unrelated applications | Compromise of one workload affects other services. | Separate secrets and IAM roles by application boundary. |
| Using broad resource policies | External principals may receive unintended access. | Restrict principals, actions, resources, and conditions. |
| Updating resource policies without inspection | Existing permissions may be replaced or removed. | Retrieve and review the current policy before using `PutResourcePolicy`. |
| Applying VPC endpoint restrictions without testing | Rotation or service integrations may stop working. | Validate all legitimate network paths. |
| Caching credentials indefinitely | Applications continue using expired or rotated credentials. | Implement bounded caching and safe refresh. |
| Logging secret values during debugging | Credentials can leak into centralized logs. | Log metadata and error categories only. |
| Allowing application roles to manage secrets | A compromised application can alter its own credentials or access boundaries. | Separate runtime and administration responsibilities. |

## Production Security Checklist

### IAM and Authorization

- [ ] Use IAM roles for application workloads.
- [ ] Grant only required Secrets Manager actions.
- [ ] Restrict access to specific secret ARNs or controlled resource tags.
- [ ] Separate read, write, rotation, and administration roles.
- [ ] Review secret resource policies.
- [ ] Enable `BlockPublicPolicy` protection when attaching resource policies.
- [ ] Review permissions boundaries and organization-level restrictions.

### KMS

- [ ] Identify whether each secret uses the AWS managed key or a customer-managed key.
- [ ] Verify the KMS key policy and IAM authorization path.
- [ ] Grant `kms:Decrypt` only when required.
- [ ] Restrict key usage with appropriate conditions such as `kms:ViaService`.
- [ ] Protect key administration and recovery permissions.
- [ ] Review cross-account key access separately.

### Application Integration

- [ ] Use workload identity instead of static AWS credentials.
- [ ] Avoid retrieving secrets on every request.
- [ ] Define cache expiration and refresh behavior.
- [ ] Handle secret rotation without unnecessary application downtime.
- [ ] Replace stale database connections safely.
- [ ] Never log secret values or temporary AWS credentials.

### Operations

- [ ] Monitor secret retrieval and policy changes through CloudTrail.
- [ ] Alert on unexpected access and permission failures.
- [ ] Test access-denied behavior.
- [ ] Test rotation and recovery workflows.
- [ ] Document secret ownership and application dependencies.
- [ ] Review access permissions periodically.

## Official References

- [Secrets Manager IAM Identity-Based Policies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_iam-policies.html)
- [Secrets Manager Resource-Based Policies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_resource-policies.html)
- [Determine Who Has Permissions to Secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/determine-acccess_examine-iam-policies.html)
- [Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [Cross-Account Secret Access](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_examples_cross.html)
- [Secrets Manager Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_secretsmanager.html)

## Key Takeaways

- IAM identity policies and Secrets Manager resource policies control who can access a secret; KMS policies independently govern access to its encryption key.
- Application roles should receive only the required actions, typically `secretsmanager:GetSecretValue`, scoped to specific secrets.
- Cross-account retrieval requires authorization in both accounts and a customer-managed KMS key with an appropriate key policy.
- Use workload-specific IAM roles, controlled caching, and explicit credential refresh to support secure backend integration and rotation.
- Monitor secret retrieval and policy changes, protect administrative permissions, and never expose secret values through logs or deployment artifacts.