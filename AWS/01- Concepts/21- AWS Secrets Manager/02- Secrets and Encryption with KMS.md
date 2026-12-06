# 02- Secrets and Encryption with KMS

## Overview

AWS Secrets Manager uses AWS Key Management Service (KMS) to encrypt secret values at rest. Understanding this integration is essential when designing secure backend systems because secret storage, encryption, authorization, and key lifecycle management are separate but interconnected responsibilities.

Secrets Manager manages the secret lifecycle and provides APIs for storing and retrieving sensitive values. KMS manages cryptographic keys and performs the cryptographic operations required to protect those values.

This separation allows applications to retrieve secrets without directly managing encryption keys or implementing cryptographic algorithms.

This document focuses on:

- How Secrets Manager uses KMS.
- Envelope encryption and data-key management.
- AWS-managed and customer-managed KMS keys.
- IAM and KMS authorization.
- Encryption context and key policies.
- Cross-account access and multi-Region considerations.
- Python integration and application security.
- Key rotation, secret rotation, monitoring, and recovery.

## Secrets Manager Encryption Architecture

Secrets Manager encrypts secret values before storing them. KMS protects the encryption key material used by Secrets Manager.

The application normally interacts with the Secrets Manager API. It does not need to call KMS directly to encrypt or decrypt ordinary Secrets Manager secret values.

### Main Components

| Component | Responsibility |
|---|---|
| Secrets Manager | Stores encrypted secret values and manages secret versions. |
| KMS key | Protects the encryption key material used by Secrets Manager. |
| Data key | Cryptographic key material used by the service's envelope-encryption process. |
| Encryption context | Non-secret metadata cryptographically associated with an encryption operation. |
| IAM policy | Controls which principals can invoke Secrets Manager and relevant KMS operations. |
| KMS key policy | Defines which principals and AWS services can use or administer a KMS key. |
| Secret resource policy | Controls access to an individual secret, including supported cross-account access patterns. |
| CloudTrail | Records supported Secrets Manager and KMS API activity. |

### High-Level Architecture

```mermaid
flowchart TB
    APP["Backend Application"]
    IAM["Application IAM Role"]
    SM["AWS Secrets Manager"]
    KMS["AWS KMS"]
    STORE["Encrypted Secret Storage"]
    DB["Database / External API"]

    APP -->|"GetSecretValue"| SM
    IAM -->|"Authorize access"| SM
    SM -->|"Decrypt protected data key"| KMS
    KMS -->|"Return data key material to service"| SM
    SM -->|"Retrieve plaintext secret"| APP
    SM --> STORE
    APP -->|"Authenticate using secret"| DB
```

The diagram represents the logical interaction. Secrets Manager manages the underlying encryption and storage implementation.

## Envelope Encryption

Envelope encryption is a cryptographic pattern in which a data key encrypts the actual data, while another key protects the data key.

Secrets Manager uses envelope encryption so that secret values can be encrypted without requiring the service to use a KMS cryptographic operation directly on every byte of the secret payload.

### Why Envelope Encryption Exists

Using a centralized key-management service for every data-encryption operation can introduce unnecessary cryptographic API overhead.

Envelope encryption separates responsibilities:

- The data key encrypts the secret value.
- KMS protects the data key.
- The encrypted data key can be stored alongside the encrypted payload.
- Decryption requires access to the appropriate KMS key.

This design allows the service to encrypt data efficiently while retaining centralized key-management controls.

### Encryption Flow

At a conceptual level:

1. Secrets Manager obtains data-key material through KMS.
2. The plaintext data key is used by the service to encrypt the secret value.
3. The encrypted data key is retained with the encrypted secret representation.
4. The plaintext data key is discarded after the encryption operation.
5. The encrypted secret and protected key material are stored.

```mermaid
flowchart TD
    A["Plaintext Secret"] --> B["Secrets Manager"]
    B --> C["Request Data Key from KMS"]
    C --> D["Plaintext Data Key"]
    C --> E["Encrypted Data Key"]
    D --> F["Encrypt Secret Value"]
    A --> F
    F --> G["Encrypted Secret"]
    E --> H["Store Protected Key Material"]
    G --> I["Encrypted Secret Storage"]
    H --> I
```

The internal encryption implementation is managed by AWS. Applications should not attempt to reproduce or depend on undocumented internal storage formats.

### Decryption Flow

When an authorized application requests a secret:

1. The application calls `GetSecretValue`.
2. Secrets Manager checks the caller's authorization.
3. Secrets Manager obtains the encrypted secret representation.
4. Secrets Manager requests the required KMS decryption operation.
5. KMS evaluates the relevant key policy and authorization controls.
6. Secrets Manager uses the recovered key material to decrypt the secret.
7. The plaintext value is returned to the authorized application.

```mermaid
sequenceDiagram
    participant APP as Backend Application
    participant IAM as IAM Authorization
    participant SM as Secrets Manager
    participant KMS as AWS KMS
    participant DB as Secret Storage

    APP->>SM: GetSecretValue
    SM->>IAM: Evaluate caller permissions
    IAM-->>SM: Authorized
    SM->>DB: Retrieve encrypted secret
    DB-->>SM: Encrypted secret and protected key material
    SM->>KMS: Decrypt protected data key
    KMS-->>SM: Data key material
    SM->>SM: Decrypt secret value
    SM-->>APP: Plaintext secret
    APP->>DB: Authenticate using credentials
```

### Advantages

- Centralized key management.
- Separation of data encryption and key protection.
- Reduced need for direct application-level cryptographic implementation.
- Support for key-level authorization and auditing.
- Ability to change key-management configuration without changing the application-facing retrieval API.

### Limitations

- Secret retrieval depends on Secrets Manager availability and authorization.
- Customer-managed KMS keys introduce additional policy and lifecycle responsibilities.
- KMS authorization failures can prevent secret retrieval.
- Applications still receive plaintext credentials and must protect them.
- Envelope encryption does not eliminate the need for secure key administration.

## AWS-Managed Key vs Customer-Managed Key

Secrets Manager can use different KMS key ownership models.

### AWS Managed Key

The default AWS-managed key for Secrets Manager is:

```text
aws/secretsmanager
```

AWS manages the key on behalf of the account. It is suitable for standard secret-encryption requirements where customer-specific key policy management is unnecessary.

Characteristics:

- Created and managed by AWS for the service.
- Available for supported Secrets Manager encryption workflows.
- Limited customer control over key policy and lifecycle.
- Does not provide the same cross-account key-sharing flexibility as a customer-managed key.

### Customer-Managed KMS Key

A customer-managed key provides additional control over encryption and authorization.

Use it when requirements include:

- Custom key policies.
- Explicit key administration separation.
- Cross-account secret access.
- Centralized security governance.
- Customer-controlled key lifecycle operations.
- More granular key-level auditing and operational controls.

### Comparison

| Dimension | AWS Managed Key | Customer-Managed Key |
|---|---|---|
| Key management | AWS | Customer |
| Key policy customization | Limited | Supported |
| Key administration | AWS managed | Customer controlled |
| Cross-account access | Limited for this use case | Supported with appropriate policies |
| Key lifecycle control | AWS managed | Customer controlled |
| Deletion scheduling | Not directly controlled by customer | Customer can schedule deletion |
| Operational complexity | Lower | Higher |
| Typical use | Standard secret encryption | Custom governance and access requirements |

### Choosing a Key

Use the AWS-managed key when the default integration satisfies the application's security requirements.

Choose a customer-managed key when the architecture requires explicit key ownership, cross-account access, custom key policies, or stronger administrative separation.

A customer-managed key does not automatically make an application more secure. Incorrect key policies, excessive permissions, or poor lifecycle management can introduce additional risks.

## Creating a Customer-Managed KMS Key

A customer-managed symmetric encryption key can be created through the AWS CLI.

```bash
aws kms create-key \
    --description "KMS key for production application secrets" \
    --key-usage ENCRYPT_DECRYPT \
    --origin AWS_KMS \
    --region ap-south-1
```

The response includes the key ARN and key ID.

Create an alias:

```bash
aws kms create-alias \
    --alias-name alias/orders-secrets \
    --target-key-id KEY_ID \
    --region ap-south-1
```

Configure the secret to use the customer-managed key:

```bash
aws secretsmanager create-secret \
    --name /orders/production/database \
    --description "Production database credentials" \
    --kms-key-id alias/orders-secrets \
    --secret-string file://secret.json \
    --region ap-south-1
```

The `secret.json` file must contain the secret payload. Do not commit it to source control or expose it through build artifacts.

For production provisioning, prefer a controlled infrastructure deployment process that does not store plaintext secret values in repository files or CI logs.

## IAM and KMS Authorization

A successful secret retrieval can depend on multiple authorization layers.

For a customer-managed KMS key, the application may need:

1. Permission to retrieve the secret through Secrets Manager.
2. Permission to use the KMS key for the required decryption operation.
3. A KMS key policy that permits the required access path.
4. Any applicable resource-policy and organizational-policy permissions.

### Authorization Flow

```mermaid
flowchart TD
    A["Application calls GetSecretValue"]
    B{"Secrets Manager IAM authorization"}
    C{"Secret resource policy"}
    D{"KMS key authorization"}
    E["Secret retrieval succeeds"]
    F["Access denied"]

    A --> B
    B -->|"Allowed"| C
    B -->|"Denied"| F
    C -->|"Allowed or not restrictive"| D
    C -->|"Denied"| F
    D -->|"Allowed"| E
    D -->|"Denied"| F
```

The diagram is conceptual. AWS evaluates applicable identity policies, resource policies, key policies, grants, permissions boundaries, session policies, and organizational controls according to its authorization model.

### Application IAM Policy

The following policy grants an application permission to retrieve one secret and use a specific customer-managed KMS key for decryption.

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
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:/orders/production/database-*"
    },
    {
      "Sid": "DecryptOrdersSecretsKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/KEY_ID"
    }
  ]
}
```

The application does not normally need `kms:Encrypt` or `kms:GenerateDataKey` merely to retrieve an existing secret.

Grant only the KMS operations required by the actual application workflow.

### KMS Key Policy

A customer-managed key policy must permit the intended use.

A common key-policy structure enables the account to use IAM policies for authorization and grants the application role access to the required operation.

Illustrative policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountIAMDelegation",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowOrdersApplicationDecrypt",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/orders-api-role"
      },
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "*"
    }
  ]
}
```

The account root principal in the first statement enables IAM policy delegation for the account. It does not mean every IAM principal automatically receives unrestricted KMS access.

The second statement grants the named application role permission to decrypt through this key. The IAM policy and key policy should be reviewed together.

For service integrations, AWS may use grants or other service-specific authorization mechanisms. Do not remove or modify service-created grants without understanding their purpose.

## Encryption Context

Encryption context is a set of non-secret key-value pairs associated with supported KMS encryption operations.

It provides additional authenticated metadata that is cryptographically bound to the encryption operation.

### Why Encryption Context Matters

Encryption context can:

- Bind ciphertext to a specific application or purpose.
- Prevent decryption when required context values do not match.
- Support policy conditions that restrict cryptographic operations.
- Improve auditability by associating metadata with KMS operations.

Encryption context is not encrypted. It can appear in audit records, so it must never contain passwords, tokens, personal data, or other confidential values.

### Example

An application using KMS directly might associate encryption with:

```json
{
  "application": "orders",
  "environment": "production",
  "purpose": "database-credential"
}
```

During decryption, the same encryption context must be supplied.

For direct KMS cryptographic operations, the context must match the context used during encryption. A mismatch causes decryption to fail.

### Encryption Context in Secrets Manager

Secrets Manager manages its own encryption workflow and service-specific encryption context. Applications should not assume they can supply arbitrary encryption context values to ordinary `GetSecretValue` or `PutSecretValue` operations.

When using Secrets Manager, rely on the service's documented encryption behavior. Use secret resource policies, IAM conditions, and KMS key policies for the supported authorization controls.

## Secret Encryption and Direct KMS Encryption

Secrets Manager and direct KMS encryption solve related but different problems.

| Dimension | Secrets Manager | Direct KMS Encryption |
|---|---|---|
| Primary purpose | Secret storage and lifecycle management | Cryptographic operations |
| Secret versioning | Built in | Application-managed |
| Rotation | Supported workflows | Application-managed |
| Encryption | Managed by the service | Application invokes KMS APIs |
| Data retrieval | `GetSecretValue` | `Decrypt` |
| Data size | Supports service-defined secret size limits | Symmetric KMS `Encrypt` supports plaintext up to 4,096 bytes |
| Application responsibility | Manage retrieval and credential lifecycle | Manage ciphertext format, metadata, and encryption workflow |

Use Secrets Manager for credentials and application secrets that need managed storage and lifecycle management.

Use direct KMS operations when an application has a specific cryptographic requirement that is not adequately served by Secrets Manager.

For larger application payloads, use envelope encryption rather than sending the complete payload to the KMS `Encrypt` API.

## Secret Rotation and KMS Key Rotation

Secret rotation and KMS key rotation are separate operations.

| Operation | What Changes | Primary Purpose |
|---|---|---|
| Secret rotation | Password, token, or credential value | Replace credentials in the dependent system |
| KMS key rotation | Cryptographic key material associated with a KMS key | Reduce long-term reliance on one key material version |
| KMS key replacement | A new KMS key is created and configured | Change key identity or migrate to a different key |
| Secret re-encryption | Secret data is encrypted under a different key configuration | Migrate protection to another key |

### KMS Automatic Rotation

Customer-managed symmetric encryption keys may support automatic rotation depending on key configuration and origin.

Automatic KMS key rotation changes the backing key material while retaining the logical KMS key identity.

AWS KMS retains the previous key material versions required to decrypt existing ciphertext.

Automatic KMS rotation does not:

- Change the database password.
- Change an API token.
- Rotate the secret value.
- Automatically migrate application data to a different KMS key.
- Replace the KMS key ARN.

Rotation support and configuration depend on key type, origin, and current AWS KMS capabilities. Verify the supported configuration before enabling rotation.

### Changing the KMS Key Used by a Secret

Secrets Manager supports changing the KMS key associated with a secret through its management APIs.

Example:

```bash
aws secretsmanager update-secret \
    --secret-id /orders/production/database \
    --kms-key-id alias/orders-secrets-new \
    --region ap-south-1
```

Changing the KMS key association should be treated as a controlled migration.

Considerations include:

- Whether the application role can use the new key.
- Whether the new key policy permits the service's required operations.
- Whether all relevant secret versions remain retrievable.
- Whether cross-account permissions need updating.
- Whether rollback to the previous key is possible.
- Whether the change has been validated in a non-production environment.

Do not schedule deletion of the old KMS key until all required secret versions and dependent ciphertext have been verified against the new configuration.

## Cross-Account Secret Access

A common enterprise architecture stores secrets in a centralized security account while applications run in separate workload accounts.

For example:

- Security account: owns Secrets Manager secrets and KMS keys.
- Production account: runs the orders API.
- Analytics account: runs an approved data-processing workload.

Cross-account retrieval requires coordinated authorization.

### Required Configuration

1. Create the secret in the owning account.
2. Use a customer-managed KMS key for the cross-account encryption design.
3. Configure the secret resource policy to permit the approved external role.
4. Configure the KMS key policy to permit the required external key usage.
5. Add an IAM policy to the consuming role.
6. Validate retrieval from the consuming account.
7. Audit access through CloudTrail.

### Architecture

```mermaid
flowchart TB
    subgraph SECURITY["Security Account"]
        SM["Secrets Manager"]
        KMS["Customer-Managed KMS Key"]
        POLICY["Secret Resource Policy"]
    end

    subgraph WORKLOAD["Production Workload Account"]
        ROLE["Orders API IAM Role"]
        APP["Orders API"]
    end

    APP --> ROLE
    ROLE -->|"GetSecretValue"| POLICY
    POLICY --> SM
    SM --> KMS
    KMS -->|"Authorized decryption"| SM
    SM -->|"Plaintext secret"| APP
```

### Cross-Account Security Considerations

- Use exact role ARNs instead of broad account principals where possible.
- Restrict the secret resource policy to required actions.
- Configure the KMS key policy for the external role.
- Avoid wildcard access across accounts.
- Review trust policies and role-assumption paths.
- Ensure the consuming workload cannot administer the secret or key.
- Test access revocation and credential rotation.

Cross-account access should be designed as an explicit security boundary rather than a convenience mechanism.

## Multi-Region Considerations

Secrets Manager supports replication of eligible secrets to other AWS Regions.

KMS is Regional. A customer-managed KMS key used in a replica Region must be available in that Region.

A multi-Region secret architecture should consider:

- Primary and replica secret ownership.
- KMS key selection in each Region.
- Regional IAM permissions.
- Replication status and failure handling.
- Rotation and replication behavior.
- Application configuration during failover.
- Regional recovery and access validation.

Do not assume that a KMS multi-Region key automatically replicates a Secrets Manager secret. These are separate AWS capabilities.

Likewise, replicating a secret does not replicate the database or external service associated with that credential.

## Python Integration

Python applications typically use Boto3 to retrieve secrets. They do not need to implement the KMS encryption workflow when using Secrets Manager.

### Retrieve a Secret

```python
import json

import boto3
from botocore.exceptions import BotoCoreError, ClientError


class SecretAccessError(RuntimeError):
    pass


class SecretProvider:
    def __init__(self, region_name: str) -> None:
        self._client = boto3.client(
            "secretsmanager",
            region_name=region_name,
        )

    def get_secret(self, secret_id: str) -> dict:
        try:
            response = self._client.get_secret_value(
                SecretId=secret_id,
                VersionStage="AWSCURRENT",
            )

            secret_string = response.get("SecretString")

            if secret_string is None:
                raise SecretAccessError(
                    f"Secret {secret_id!r} does not contain a string value."
                )

            value = json.loads(secret_string)

            if not isinstance(value, dict):
                raise SecretAccessError(
                    f"Secret {secret_id!r} must contain a JSON object."
                )

            return value

        except (ClientError, BotoCoreError, json.JSONDecodeError) as exc:
            raise SecretAccessError(
                f"Unable to retrieve secret {secret_id!r}."
            ) from exc
```

The implementation:

- Uses the default AWS credential provider chain.
- Does not embed AWS access keys.
- Retrieves the current secret version.
- Validates the returned JSON structure.
- Avoids logging secret values.
- Wraps SDK failures in an application-specific exception.

### Application Usage

```python
provider = SecretProvider(
    region_name="ap-south-1",
)

database_secret = provider.get_secret(
    "/orders/production/database",
)

database_config = {
    "host": database_secret["host"],
    "port": int(database_secret["port"]),
    "database": database_secret["dbname"],
    "username": database_secret["username"],
    "password": database_secret["password"],
}
```

### Error Handling

Common failures include:

| Error | Possible Cause | Recommended Response |
|---|---|---|
| `AccessDeniedException` | Missing Secrets Manager permission or restrictive resource policy | Review IAM and secret resource policies. |
| `DecryptionFailure` | KMS authorization or decryption problem | Review KMS key policy, IAM permissions, and key state. |
| `ResourceNotFoundException` | Incorrect secret identifier or deleted resource | Validate the secret ARN or name. |
| `InvalidRequestException` | Secret state does not permit the requested operation | Inspect secret lifecycle and version state. |
| `ThrottlingException` | API request rate exceeds service limits | Apply bounded retries and caching. |
| Network timeout | Connectivity or endpoint problem | Review VPC routing, DNS, endpoint policies, and retry behavior. |

Do not retry authorization failures indefinitely. Retry only transient failures using bounded exponential backoff and jitter.

## Backend Application Design

A production backend should isolate secret retrieval from business logic.

### Recommended Design

```text
application/
├── api/
│   ├── routes/
│   └── dependencies.py
├── config/
│   ├── settings.py
│   └── validation.py
├── infrastructure/
│   ├── secrets_manager.py
│   ├── kms.py
│   └── database.py
├── services/
└── main.py
```

The `secrets_manager.py` module should handle retrieval and caching. The configuration layer should validate the secret schema and expose the resulting settings to application components.

Business services should receive database clients or configuration through dependency injection rather than retrieving secrets directly.

### Django Considerations

Django settings are generally loaded once per process.

If a secret changes in Secrets Manager, existing Django workers do not automatically reload their settings.

A production rotation design should define whether to:

- Restart application workers after rotation.
- Refresh credentials through a controlled configuration layer.
- Recreate database connection pools.
- Use a database authentication mechanism that supports short-lived credentials.

Existing database connections may remain authenticated after a password change, while new connections may fail if the application still uses an outdated password.

### FastAPI Considerations

FastAPI applications can retrieve configuration during lifespan initialization.

For long-running services, a controlled refresh mechanism may be required if credentials rotate while the process remains active.

Avoid performing synchronous Secrets Manager calls inside every asynchronous request handler. Boto3 is synchronous; use a controlled thread boundary or an appropriate asynchronous integration when retrieval must occur during asynchronous execution.

### Connection Pooling

Credential rotation does not necessarily terminate existing authenticated database connections.

However, new connections created by a pool may fail if the pool uses an outdated password.

A safe rotation strategy should coordinate:

1. Credential update in the database.
2. New secret version creation.
3. Validation of the new credential.
4. Promotion of the new secret version.
5. Application cache refresh.
6. Connection-pool replacement or gradual recycling.
7. Monitoring of authentication failures.

For high-availability systems, consider overlapping credentials or alternating database users where supported.

## Direct KMS Encryption for Application Data

Some applications need to encrypt data directly rather than store credentials in Secrets Manager.

Examples include:

- Encrypting sensitive application records.
- Protecting small confidential metadata values.
- Signing or verifying application payloads.
- Managing data-encryption keys for application-level envelope encryption.

Secrets Manager should not be treated as a general-purpose database encryption API.

### Direct KMS Encryption Limit

For symmetric KMS encryption, the plaintext size limit for the `Encrypt` API is 4,096 bytes.

For larger payloads, use envelope encryption:

1. Call `GenerateDataKey`.
2. Encrypt application data locally with the plaintext data key using an authenticated encryption algorithm such as AES-GCM.
3. Store the encrypted payload and encrypted data key.
4. Discard the plaintext data key as soon as practical.
5. Retrieve the encrypted data key during decryption.
6. Call KMS `Decrypt` to recover the data key.
7. Decrypt the application payload locally.

Applications should use maintained cryptographic libraries and established envelope-encryption formats rather than implementing cryptographic primitives themselves.

### Direct KMS vs Secrets Manager

| Requirement | Recommended Service |
|---|---|
| Store database credentials | Secrets Manager |
| Store API tokens | Secrets Manager |
| Rotate supported database credentials | Secrets Manager |
| Encrypt small application values directly | KMS |
| Encrypt large application payloads | KMS with envelope encryption |
| Manage application signing keys | KMS asymmetric keys or CloudHSM, depending on requirements |
| Store application configuration | Systems Manager Parameter Store or another configuration service |

## Monitoring and Auditing

Secrets Manager and KMS activity should be monitored together.

### CloudTrail Events

Review supported events associated with:

- `GetSecretValue`
- `PutSecretValue`
- `CreateSecret`
- `UpdateSecret`
- `RotateSecret`
- `DeleteSecret`
- KMS `Decrypt`
- KMS `GenerateDataKey`
- KMS key-policy and lifecycle changes

KMS cryptographic operations and Secrets Manager API activity provide complementary audit information.

Encryption context may be included in KMS audit events. Never place confidential values in encryption context.

### Operational Metrics

| Signal | Operational Meaning |
|---|---|
| Secret retrieval failures | Possible IAM, KMS, network, or resource configuration issue |
| KMS decryption failures | Key policy, key state, or authorization issue |
| Rotation failures | Credential lifecycle may be inconsistent |
| Unexpected retrieval volume | Possible application defect or suspicious access |
| API throttling | Excessive request rate or insufficient caching |
| Database authentication failures | Potential stale credentials or failed rotation |

### Alerting Recommendations

Create alerts for:

- Repeated secret retrieval failures.
- Unexpected KMS decryption failures.
- Failed rotation workflows.
- Unauthorized secret access attempts.
- Unexpected key-policy modifications.
- KMS key disabling or scheduled deletion.
- Application authentication failures after credential rotation.

Use CloudTrail and application telemetry together. A successful secret retrieval does not guarantee that the downstream database or external API will accept the credential.

## Disaster Recovery and Key Lifecycle

Secrets Manager recovery depends on both secret availability and the KMS key required to decrypt the secret.

A secret that exists but cannot be decrypted is not usable by the application.

### Key Lifecycle Risks

Important KMS key operations include:

| Operation | Impact |
|---|---|
| Disable key | Cryptographic operations requiring the key may fail. |
| Enable key | Restores permitted operations if other authorization conditions are satisfied. |
| Schedule deletion | Starts a waiting period before permanent deletion. |
| Cancel deletion | Stops scheduled deletion during the waiting period. |
| Modify key policy | Can grant or remove access to cryptographic operations. |
| Rotate key material | Changes backing key material while preserving supported decryption behavior. |

### Recovery Considerations

- Keep a documented inventory of secrets and associated KMS keys.
- Separate key administrators from application key users.
- Monitor key state and scheduled deletion.
- Test secret retrieval after key-policy changes.
- Validate Regional replication and recovery procedures.
- Preserve required key access for historical secret versions.
- Include secret and key dependencies in application disaster-recovery tests.

Deleting a customer-managed KMS key can permanently make dependent ciphertext unrecoverable after the deletion waiting period. A backup of the encrypted secret alone does not restore access if the required key is permanently unavailable.

## Common Mistakes and Pitfalls

| Mistake | Consequence | Prevention |
|---|---|---|
| Assuming Secrets Manager IAM permission is sufficient | Retrieval can fail because KMS authorization is missing. | Review IAM, secret resource policy, and KMS key policy together. |
| Giving every application KMS administrator permissions | Increases the impact of application compromise. | Separate key administration from cryptographic usage. |
| Storing secrets in encryption context | Exposes confidential metadata in audit records. | Use only non-sensitive metadata. |
| Confusing secret rotation with KMS rotation | Database credentials remain unchanged even when key material rotates. | Manage credential and encryption-key lifecycles separately. |
| Deleting an old KMS key immediately after migration | Historical secret versions or ciphertext may become inaccessible. | Validate all required data before scheduling deletion. |
| Assuming a KMS key alias is immutable | Alias reassignment can change which key a name resolves to. | Use stable key ARNs or IDs where immutable identity is required. |
| Using direct KMS encryption for large payloads | Exceeds the symmetric `Encrypt` API plaintext limit. | Use envelope encryption. |
| Logging SDK responses | Plaintext secret values may leak into logs. | Log error classifications and resource metadata only. |
| Assuming KMS multi-Region keys replicate secrets | Secret data and KMS resources have separate replication behavior. | Configure and test Secrets Manager replication independently. |
| Ignoring running application connections during rotation | New database connections may fail with stale credentials. | Coordinate cache refresh and connection-pool recycling. |

## Production Security Checklist

### Encryption

- [ ] Confirm that all required secrets are encrypted through Secrets Manager.
- [ ] Select an AWS-managed or customer-managed KMS key based on explicit requirements.
- [ ] Review the KMS key policy.
- [ ] Avoid placing sensitive information in encryption context.
- [ ] Protect application-level encrypted data keys and ciphertext metadata.

### Authorization

- [ ] Grant applications access only to required secret ARNs.
- [ ] Restrict KMS decryption permissions.
- [ ] Separate key administrators from application roles.
- [ ] Review cross-account resource and key policies.
- [ ] Monitor key-policy changes and permission grants.

### Rotation and Recovery

- [ ] Define secret rotation and KMS key rotation separately.
- [ ] Test rotation with active application connections.
- [ ] Validate new credentials before promoting them.
- [ ] Maintain a documented key recovery procedure.
- [ ] Test secret retrieval in recovery Regions.
- [ ] Avoid deleting keys until all dependent ciphertext is accounted for.

### Application Operations

- [ ] Retrieve secrets through workload identities.
- [ ] Use bounded caching and controlled refresh.
- [ ] Never log plaintext secret values.
- [ ] Classify retryable and non-retryable errors.
- [ ] Monitor KMS and Secrets Manager failures.
- [ ] Include secret retrieval and decryption in deployment tests.

## Key Takeaways

- Secrets Manager uses envelope encryption backed by AWS KMS; applications normally retrieve plaintext through Secrets Manager rather than implementing decryption themselves.
- Customer-managed KMS keys provide additional control over key policies, administration, and cross-account access, but require stronger operational ownership.
- Successful secret retrieval depends on coordinated IAM, secret resource policy, and KMS authorization.
- Secret rotation and KMS key rotation are different lifecycle operations and must be managed independently.
- Protecting encrypted secrets requires preserving the availability, permissions, and lifecycle of the KMS keys needed to decrypt them.