# 03- KMS Key Ownership Models

## Overview

AWS Key Management Service (KMS) provides multiple key ownership and management models. These models determine who controls the cryptographic key material, who manages its lifecycle, how access is authorized, and which operational responsibilities remain with the customer.

Choosing the correct ownership model is an architectural and security decision. It affects:

- Control over key policies and permissions.
- Responsibility for key rotation and lifecycle management.
- Cross-account access.
- Auditability and compliance.
- Integration with AWS services.
- Disaster recovery and key availability.
- Operational overhead and cost.

KMS key ownership is commonly discussed through three categories:

- **AWS-owned keys** — owned and managed by AWS.
- **AWS-managed keys** — created and managed by AWS services within a customer's account.
- **Customer-managed keys** — created and managed by the customer through KMS.

These categories are different from key origin. For example, a customer-managed key can use AWS-generated key material or imported external key material.

## KMS Key Ownership Models

### Ownership Model Comparison

| Capability | AWS-owned keys | AWS-managed keys | Customer-managed keys |
|---|---|---|---|
| Owner | AWS | AWS manages the key in the customer's account | Customer |
| Visible in customer account | Generally no | Yes | Yes |
| Key policy customization | No direct customer control | Limited; managed by AWS | Yes |
| IAM permission management | Service-dependent | Limited customer control | Customer-controlled |
| Key rotation | Managed by AWS | Managed by AWS | Customer-configurable where supported |
| Key deletion control | AWS | AWS service lifecycle | Customer |
| CloudTrail visibility | Limited customer visibility into key management | Supported KMS activity is auditable | Supported KMS activity is auditable |
| Cross-account access | Service-dependent | Generally not directly configurable | Supported through appropriate policies |
| Operational responsibility | AWS | Primarily AWS | Customer |
| Typical use | AWS service encryption where supported | Default encryption for integrated services | Custom security and compliance requirements |

The exact capabilities available to a customer depend on the AWS service using the key.

## AWS-Owned Keys

### What They Are

AWS-owned keys are cryptographic keys owned and managed entirely by AWS.

They are used by AWS services to protect customer data without requiring the customer to create or manage a KMS key.

AWS-owned keys are not exposed as ordinary KMS key resources in the customer's account. Customers generally cannot inspect their key policies, configure rotation, or manage their lifecycle.

### How They Work

When an AWS service uses an AWS-owned key:

1. The customer configures encryption through the service.
2. The service selects an appropriate AWS-owned key.
3. AWS manages the cryptographic operations and key lifecycle.
4. The service provides access to encrypted data through its normal authorization model.

The customer does not directly interact with the underlying key.

```mermaid
flowchart TD
    A[Customer Application] --> B[AWS Service]
    B --> C[AWS-Owned Key]
    C --> D[Encryption or Decryption]
    D --> E[Encrypted Service Data]

    F[AWS Manages Key Lifecycle] --> C
```

### Why They Exist

AWS-owned keys simplify encryption for services where customers do not need direct key management.

They reduce operational overhead by removing the need to:

- Create KMS keys.
- Configure key policies.
- Manage rotation.
- Monitor key lifecycle.
- Maintain key availability.

### When to Use

AWS-owned keys are appropriate when:

- The AWS service offers them as an encryption option.
- Customer-managed key policies are not required.
- Direct control over key lifecycle is unnecessary.
- The workload has no requirement for customer-controlled cross-account key access.
- Simplified encryption management is sufficient.

### Advantages

- No direct key administration.
- No customer-managed KMS key lifecycle.
- Reduced configuration complexity.
- Minimal operational overhead.
- Suitable for workloads with standard encryption requirements.

### Limitations

- No direct visibility into the key resource.
- No customer-controlled key policy.
- No customer-controlled rotation configuration.
- No direct ability to disable or schedule deletion of the key.
- Limited customer control over key-level audit and lifecycle operations.

### Production Considerations

AWS-owned keys should not be selected when the security architecture requires customer-controlled key policies, independent key administration, or direct control over key lifecycle.

Before selecting this model, verify that the AWS service supports the required encryption configuration and that its service-level access controls satisfy the workload's security requirements.

## AWS-Managed Keys

### What They Are

AWS-managed keys are KMS keys created in the customer's AWS account and managed by AWS on behalf of an integrated AWS service.

They commonly have aliases beginning with:

```text
aws/
```

Examples include:

```text
aws/s3
aws/ebs
aws/rds
aws/dynamodb
aws/sqs
aws/secretsmanager
```

Availability depends on the AWS service and its encryption configuration.

Unlike AWS-owned keys, AWS-managed keys are visible in the customer's KMS console and can be referenced through KMS APIs.

However, AWS manages their key policies and lifecycle. Customers cannot customize them in the same way as customer-managed keys.

### How They Work

An AWS service creates or uses an AWS-managed key when the customer enables a supported encryption feature.

For example, when an S3 bucket uses SSE-KMS with the AWS-managed S3 key:

1. The application uploads an object.
2. S3 requests the required encryption operation.
3. KMS performs the operation using the AWS-managed key.
4. S3 stores the encrypted object.
5. During retrieval, the service performs the required decryption operation.

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant S3 as Amazon S3
    participant KMS as AWS KMS

    App->>S3: Upload object with SSE-KMS
    S3->>KMS: Request encryption operation
    KMS-->>S3: Encryption result
    S3->>S3: Store encrypted object

    App->>S3: Download object
    S3->>KMS: Request decryption operation
    KMS-->>S3: Decryption result
    S3-->>App: Object data
```

The application normally interacts with S3 rather than directly calling KMS.

### Why They Exist

AWS-managed keys provide stronger integration with AWS services than AWS-owned keys while avoiding the operational responsibilities of customer-managed keys.

They provide:

- A KMS key resource visible in the customer's account.
- AWS-managed key lifecycle.
- Service-specific integration.
- Encryption without requiring custom key administration.

### Advantages

- Easy to enable for supported AWS services.
- Visible in the customer's KMS account.
- Managed rotation and lifecycle.
- Reduced operational responsibility.
- Integrated with service-level encryption configuration.

### Limitations

- Key policies are managed by AWS.
- Customers cannot directly customize key policies.
- Customer-controlled rotation settings are unavailable.
- Cross-account access is generally more restrictive than with customer-managed keys.
- Fine-grained key administration is not available.

### When to Use

AWS-managed keys are appropriate when:

- Standard encryption is sufficient.
- The service supports the required AWS-managed key.
- Custom key policies are unnecessary.
- Cross-account key sharing is not required.
- The application does not need independent key lifecycle control.

### Production Considerations

AWS-managed keys are often suitable for internal workloads and applications with straightforward encryption requirements.

However, they may not satisfy requirements involving:

- Centralized customer-controlled key policies.
- Separation of key administrators and application operators.
- Cross-account access to encrypted resources.
- Customer-controlled key deletion and recovery procedures.
- Specific audit or compliance controls.

Do not assume that an AWS-managed key can be modified like a customer-managed key simply because it appears in the customer's KMS console.

## Customer-Managed Keys

### What They Are

Customer-managed keys are KMS keys that customers create and control through AWS KMS.

Customers manage the key's:

- Key policy.
- IAM authorization model.
- Grants.
- Enabled and disabled state.
- Rotation configuration, where supported.
- Deletion scheduling.
- Aliases and tags.
- Cross-account permissions.
- Monitoring and lifecycle procedures.

The cryptographic key material remains protected by KMS unless a supported external key-management configuration is deliberately selected.

Customer-managed keys provide the highest level of direct control among the three ownership models.

### How They Work

A customer creates a KMS key and configures its authorization and lifecycle.

Applications use the key through KMS APIs or through supported AWS service integrations.

```mermaid
flowchart TD
    A[Platform Security Team] --> B[Create Customer-Managed Key]
    B --> C[Configure Key Policy]
    C --> D[Configure IAM Permissions]
    D --> E[Backend Workload Role]
    E --> F[AWS KMS Cryptographic API]
    F --> G[Protected Key Material]

    H[CloudTrail and Monitoring] --> F
    I[Key Rotation and Lifecycle Management] --> B
```

### Why They Exist

Customer-managed keys are designed for workloads requiring explicit control over cryptographic access and key lifecycle.

They are useful when organizations need to enforce different access boundaries for different applications, environments, business domains, or tenants.

### Advantages

- Full control over key policies.
- Fine-grained IAM authorization.
- Cross-account access support.
- Customer-controlled enablement and deletion scheduling.
- Configurable automatic rotation where supported.
- Better alignment with custom security and compliance requirements.
- Explicit separation of key administration and key usage.
- Integration with encryption-context conditions and grants.

### Limitations

- Requires key administration.
- Incorrect policies can block legitimate workloads.
- Disabling or deleting a key can make data inaccessible.
- Additional KMS charges may apply.
- Cross-account access requires coordinated policies.
- Rotation and recovery procedures must be designed and tested.

### When to Use

Use customer-managed keys when:

- Multiple applications need separate encryption boundaries.
- Cross-account access is required.
- Key policies must enforce workload-specific access.
- Regulatory requirements demand customer-controlled key management.
- Key lifecycle operations must be explicitly controlled.
- Centralized security teams manage keys independently from application teams.
- Applications need custom encryption-context restrictions.

### Production Example: Backend Application

A Django or FastAPI application deployed on ECS can use a customer-managed key to generate data keys for sensitive application records.

```mermaid
flowchart LR
    A[Client Request] --> B[API Gateway or ALB]
    B --> C[FastAPI Service on ECS]
    C --> D[Application Encryption Layer]
    D --> E[AWS KMS Customer-Managed Key]
    D --> F[AES-GCM Encryption]
    F --> G[PostgreSQL or S3]

    H[ECS Task Role] --> E
```

The ECS task role receives only the KMS permissions required by the application.

The application stores ciphertext and encrypted data keys, not plaintext master keys.

This architecture provides explicit control over which workload can generate and decrypt application data keys.

## Ownership Model and Key Origin Are Different

A common source of confusion is treating key ownership and key origin as the same property.

They represent different concepts.

- **Ownership model** describes who manages the key and controls its lifecycle.
- **Key origin** describes where the cryptographic key material comes from.

For example, a customer-managed key can use AWS-generated material or imported material.

### Key Origin Comparison

| Key origin | Description | Typical use |
|---|---|---|
| `AWS_KMS` | KMS generates and manages key material | Standard customer-managed keys |
| `EXTERNAL` | Customer imports key material into KMS | Existing external key-generation requirements |
| `AWS_CLOUDHSM` | Key material is generated and managed in a custom key store backed by CloudHSM | Specialized key custody requirements |

Imported material does not make a key AWS-owned or AWS-managed. The ownership model remains customer-managed.

### Customer-Managed Key with AWS-Generated Material

This is the standard customer-managed configuration.

KMS generates and protects the cryptographic key material. The customer controls the key policy, permissions, and lifecycle.

### Customer-Managed Key with Imported Material

The customer generates key material externally and imports it into KMS.

This can support specific key custody requirements, but the customer becomes responsible for securely retaining the original material and managing reimport procedures.

If imported material is lost or expires, encrypted data may become unrecoverable unless the same material can be securely reimported.

### Customer-Managed Key in a Custom Key Store

A customer-managed key can be created in a custom key store backed by AWS CloudHSM.

This allows cryptographic operations to use key material maintained in the customer's CloudHSM cluster.

It provides additional control but introduces CloudHSM availability, capacity, backup, and operational responsibilities.

## Authorization Differences

Ownership models influence how much control customers have over KMS authorization.

### AWS-Owned Keys

Customers do not directly manage the key policy. Access is generally controlled through the AWS service's integration and authorization model.

### AWS-Managed Keys

AWS controls the key policy. Customers generally cannot directly edit it or grant arbitrary principals access.

### Customer-Managed Keys

Customers can configure key policies and IAM policies to define access.

KMS authorization can involve multiple policy layers:

- Key policy.
- IAM identity policy.
- KMS grants.
- Service control policies.
- Permission boundaries.
- VPC endpoint policies.

An IAM allow alone does not necessarily authorize access to a customer-managed key. The key policy must permit the principal directly or enable IAM-based delegation for the account.

### Example: Customer-Managed Key Policy

The following example enables a backend role to perform selected cryptographic operations.

It assumes the key policy includes the appropriate account-level administration and IAM delegation configuration.

```json
{
  "Sid": "AllowBackendApplicationUsage",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/backend-api-role"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*"
}
```

The role should also have an appropriate IAM policy granting access to the specific key ARN.

Keep administrative operations separate from application usage.

For example, the backend role should not normally have permissions such as:

```text
kms:PutKeyPolicy
kms:ScheduleKeyDeletion
kms:CancelKeyDeletion
kms:EnableKey
kms:DisableKey
```

## Cross-Account Access

Cross-account KMS access is a major reason to choose customer-managed keys.

AWS-owned and AWS-managed keys generally do not provide the same customer-controlled cross-account key policy capabilities.

With customer-managed keys, access can be granted to an IAM role in another AWS account.

### Cross-Account Authorization Flow

Assume:

- Account A owns the KMS key.
- Account B runs the backend application.
- The application role in Account B needs to decrypt data using the key in Account A.

Both accounts must participate in authorization.

```mermaid
flowchart TD
    A[Account A: KMS Key Owner] --> B[Customer-Managed Key]
    B --> C[Key Policy Allows Account B Role]

    D[Account B: Application Account] --> E[Backend IAM Role]
    E --> F[IAM Policy Allows KMS Decrypt]
    F --> G[KMS Decrypt Request]

    C --> G
    G --> H[Authorized Cryptographic Operation]
```

### Key Owner Account

The key policy must permit the external account or its specific IAM role to use the key.

### Caller Account

The caller role must have an IAM policy granting the required KMS operation on the external key ARN.

### Example: Caller IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDecryptUsingExternalKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:111122223333:key/example-key-id"
    }
  ]
}
```

The key policy in Account A must independently authorize the Account B principal.

Cross-account authorization does not bypass other applicable policy controls, such as explicit denies or service control policies.

### Production Considerations

- Use specific IAM role ARNs instead of broad account principals when practical.
- Coordinate key policy changes with the key-owning account.
- Keep key and workload Regions compatible with the intended integration.
- Monitor cross-account cryptographic operations.
- Define ownership for incident response and key lifecycle.
- Test access revocation and recovery procedures.

## AWS Service Integration and Ownership Models

Different AWS services expose different encryption options.

| AWS service | AWS-owned or service-managed encryption | AWS-managed KMS key | Customer-managed KMS key |
|---|---|---|---|
| Amazon S3 | SSE-S3 uses service-managed encryption | SSE-KMS with `aws/s3` | SSE-KMS with a customer-managed key |
| Amazon EBS | Service-managed encryption options | AWS-managed EBS key where supported | Customer-managed key |
| Amazon RDS | Service-managed encryption options | AWS-managed RDS key where supported | Customer-managed key |
| Amazon DynamoDB | Service-managed encryption options | AWS-managed DynamoDB key | Customer-managed key |
| Amazon SQS | Service-managed encryption options | AWS-managed SQS key | Customer-managed key |
| Amazon SNS | Service-managed encryption options | AWS-managed SNS key | Customer-managed key |
| AWS Secrets Manager | Service-managed default encryption behavior | AWS-managed Secrets Manager key | Customer-managed key |

The exact options and defaults vary by service, Region, and feature. Always verify the service's encryption documentation before designing an ownership model.

### Example: S3 Encryption Choices

Amazon S3 supports multiple server-side encryption options.

| Encryption mode | Key management | Customer control |
|---|---|---|
| SSE-S3 | S3-managed encryption keys | Limited |
| SSE-KMS with AWS-managed key | AWS-managed KMS key | Limited |
| SSE-KMS with customer-managed key | Customer-managed KMS key | Extensive |

For SSE-KMS with a customer-managed key, access to an object can require both the relevant S3 permissions and KMS permissions.

For example, downloading an encrypted object may require:

- `s3:GetObject`
- `kms:Decrypt`

The exact permissions depend on the operation and the encryption configuration.

### S3 Bucket Policy Example

A bucket policy can enforce the use of a specific customer-managed KMS key for uploads.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUploadsWithoutRequiredKmsKey",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::production-documents/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption-aws-kms-key-id": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
        }
      }
    }
  ]
}
```

A production policy should account for all intended upload paths, including multipart uploads and service integrations. Test the policy against actual client behavior before enforcement.

## Key Lifecycle Responsibilities

Ownership determines who is responsible for key lifecycle management.

| Lifecycle activity | AWS-owned keys | AWS-managed keys | Customer-managed keys |
|---|---|---|---|
| Key creation | AWS | AWS service | Customer |
| Key policy management | AWS | AWS | Customer |
| Rotation management | AWS | AWS | Customer-configurable where supported |
| Disablement | AWS | AWS-managed lifecycle | Customer |
| Deletion | AWS | AWS-managed lifecycle | Customer schedules deletion |
| Recovery planning | AWS service responsibility | Shared service behavior | Customer must plan and test |
| Application dependency tracking | Customer | Customer | Customer |

### Customer-Managed Key Lifecycle

A typical customer-managed key lifecycle includes:

```mermaid
stateDiagram-v2
    [*] --> Enabled
    Enabled --> Disabled: DisableKey
    Disabled --> Enabled: EnableKey
    Enabled --> PendingDeletion: ScheduleKeyDeletion
    Disabled --> PendingDeletion: ScheduleKeyDeletion
    PendingDeletion --> Disabled: CancelKeyDeletion
    PendingDeletion --> Deleted: Waiting period expires
    Deleted --> [*]
```

A key scheduled for deletion enters a waiting period. The waiting period is configurable within the supported KMS range.

Once deletion completes, the key cannot be recovered through KMS. Data encrypted under that key may become permanently inaccessible.

### Production Lifecycle Recommendations

- Maintain an inventory of keys and their application dependencies.
- Separate key administrators from key users.
- Review key policies regularly.
- Use tags to identify application, environment, owner, and data classification.
- Monitor key disablement and deletion scheduling.
- Test decryption of historical data.
- Document recovery procedures for imported material and custom key stores.
- Require change approval for destructive key lifecycle operations.

## Security and Compliance Considerations

The ownership model should align with the organization's security boundaries.

### Separation of Duties

Separate responsibilities across security, platform, and application teams.

| Responsibility | Suggested owner |
|---|---|
| Key creation and policy administration | Security or platform team |
| Application cryptographic usage | Backend workload role |
| Key lifecycle approval | Security/platform operations |
| Application data encryption design | Application engineering |
| Audit and access review | Security operations |
| Disaster recovery testing | Platform and application teams |

This prevents application workloads from modifying the policies that control their own encryption boundaries.

### Environment Isolation

Use separate keys for different environments:

```text
production/
    billing-data-key
    customer-data-key
    signing-key

staging/
    billing-data-key
    customer-data-key
    signing-key

development/
    application-data-key
```

Avoid sharing production keys with development or test workloads.

### Tenant Isolation

For multi-tenant systems, select a key strategy based on the required isolation level.

Possible approaches include:

- One customer-managed key per application.
- Separate keys per business domain.
- Separate keys for selected high-sensitivity tenants.
- Dedicated accounts for stronger isolation boundaries.

A separate key per tenant provides stronger cryptographic isolation but increases key administration, policy complexity, and cost.

Key separation alone does not enforce application-level tenant authorization. The backend must still validate tenant membership and resource ownership before decrypting data.

### Auditability

Use CloudTrail to monitor supported KMS API activity and key-management changes.

Important events include:

- `CreateKey`
- `PutKeyPolicy`
- `EnableKey`
- `DisableKey`
- `ScheduleKeyDeletion`
- `CancelKeyDeletion`
- `GenerateDataKey`
- `Decrypt`
- `Encrypt`
- `CreateGrant`
- `RevokeGrant`

Use CloudTrail event analysis and alerting to detect unexpected access patterns and sensitive administrative changes.

## Cost and Operational Trade-Offs

Customer-managed keys provide greater control but introduce additional operational and cost considerations.

| Factor | AWS-owned | AWS-managed | Customer-managed |
|---|---|---|---|
| Direct key administration | None | Limited | Required |
| Key policy maintenance | None | AWS-managed | Customer-managed |
| Lifecycle complexity | Low | Low | Higher |
| Custom authorization | Limited | Limited | Extensive |
| Cross-account flexibility | Service-dependent | Limited | Supported |
| KMS key charges | Depends on service pricing | Generally no separate customer-managed key charge | Customer-managed key charges apply |
| Operational ownership | AWS | Primarily AWS | Customer |

Actual costs depend on the AWS service, KMS pricing, API request volume, Region, and selected configuration.

For customer-managed keys, evaluate:

- Number of keys.
- Cryptographic request volume.
- Rotation requirements.
- Cross-Region usage.
- S3 SSE-KMS request volume.
- Custom key store infrastructure.
- Monitoring and operational costs.

Do not create a separate key for every resource without a clear security or compliance reason. Excessive key proliferation increases policy management and operational complexity.

## Selecting an Ownership Model

Use the following decision process.

```mermaid
flowchart TD
    A[Define Encryption Requirements] --> B{Need Customer-Controlled Key Policy?}
    B -->|No| C{Does Service Offer AWS-Managed KMS Key?}
    C -->|Yes| D[AWS-Managed Key]
    C -->|No| E[Use Supported AWS Service Encryption Option]

    B -->|Yes| F[Customer-Managed Key]
    F --> G{Need External Key Material?}
    G -->|Yes| H[Imported Key Material or Custom Key Store]
    G -->|No| I[AWS-Generated Key Material]

    H --> J[Define Lifecycle and Recovery Controls]
    I --> J
    D --> K[Validate Service-Level Security]
    E --> K
    J --> L[Validate Policies, Monitoring, and DR]
    K --> M[Production Deployment]
    L --> M
```

### Practical Recommendations

| Workload requirement | Recommended model |
|---|---|
| Standard encryption with minimal administration | AWS-owned or AWS-managed, depending on service support |
| Default encryption for an internal S3 bucket | SSE-S3 or SSE-KMS with AWS-managed key, based on requirements |
| Customer-controlled S3 encryption policy | Customer-managed key |
| Cross-account encrypted data access | Customer-managed key |
| Strict separation between production and non-production | Separate customer-managed keys |
| Centralized signing infrastructure | Customer-managed asymmetric key |
| Specialized external key custody | Customer-managed key with imported material or custom key store |
| Multi-Region encrypted data recovery | Customer-managed multi-Region key where appropriate |

The selected model should satisfy the security requirement with the least operational complexity necessary.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Treating AWS-owned and AWS-managed keys as identical | They differ in visibility and account-level key management | Understand the ownership and resource model |
| Assuming AWS-managed keys support custom key policies | AWS controls their key policies | Use customer-managed keys when policy customization is required |
| Choosing customer-managed keys without a clear requirement | Adds cost and lifecycle responsibilities | Select based on actual security and operational needs |
| Assuming customer-managed keys expose plaintext key material | KMS protects the underlying key material | Use KMS cryptographic APIs |
| Confusing key origin with ownership | Imported material does not change the ownership model | Evaluate origin and ownership independently |
| Giving application roles key administration permissions | A compromised workload could alter its encryption boundary | Separate key administration from key usage |
| Assuming cross-account access needs only an IAM policy | KMS key policy authorization is also required | Configure both caller IAM and key-owner policies |
| Deleting an unused-looking key | Historical ciphertext may still depend on it | Inventory dependencies and test recovery |
| Using one key for every environment | Expands the impact of credential compromise | Separate keys by environment and security boundary |
| Assuming key separation enforces tenant isolation | Application authorization is still required | Validate tenant ownership before cryptographic operations |
| Ignoring AWS service-specific encryption behavior | Service defaults and permissions differ | Verify the service's encryption documentation |
| Treating key deletion as ordinary cleanup | Deletion can permanently destroy access to encrypted data | Require approval and dependency validation |

## Testing and Operational Checklist

Before deploying a KMS ownership model, validate the following:

### Architecture

- [ ] Ownership model matches security and compliance requirements.
- [ ] Key origin is selected independently from ownership.
- [ ] Key usage matches the required cryptographic operations.
- [ ] Production and non-production boundaries are isolated.
- [ ] Cross-account requirements are documented.
- [ ] Regional and disaster recovery requirements are defined.

### Authorization

- [ ] Key policies follow least privilege.
- [ ] IAM policies reference the intended key ARNs.
- [ ] Application roles have only required cryptographic permissions.
- [ ] Key administrators are separate from application workloads.
- [ ] Cross-account authorization has been tested.
- [ ] Explicit denies and organization policies have been reviewed.

### Operations

- [ ] Key owners and application dependencies are documented.
- [ ] Rotation behavior is understood and configured where supported.
- [ ] Deletion protection and approval procedures are documented.
- [ ] CloudTrail monitoring is enabled.
- [ ] Alerts exist for sensitive key lifecycle operations.
- [ ] KMS throttling and access-denied failures are observable.
- [ ] Recovery procedures have been tested.

### Application Integration

- [ ] Applications use workload IAM roles.
- [ ] Plaintext key material is never logged or persisted.
- [ ] Encryption context contains no sensitive information.
- [ ] Existing ciphertext remains decryptable after rotation.
- [ ] Application authorization is enforced independently of KMS permissions.
- [ ] Failure handling covers disabled keys and unavailable dependencies.

## Interview Questions

**What is the difference between AWS-owned, AWS-managed, and customer-managed keys?**

AWS-owned keys are controlled by AWS and are generally not visible as customer KMS resources. AWS-managed keys are visible in the customer's account but managed by AWS. Customer-managed keys are created and controlled by the customer, including their key policies and lifecycle.

**Can a customer modify an AWS-managed key policy?**

No. AWS manages the key policy for AWS-managed keys. Customers generally cannot customize it as they can with customer-managed keys.

**Why would an organization choose customer-managed keys?**

Customer-managed keys provide control over key policies, IAM authorization, grants, lifecycle, cross-account access, and supported rotation settings. They are useful when security or compliance requirements demand explicit customer control.

**Can customer-managed keys use imported key material?**

Yes. A customer-managed key can use imported material when the key configuration supports it. The customer must securely retain the original material and plan for expiration and reimport where applicable.

**Does a customer-managed key mean the customer can retrieve the master key?**

No. Customer-managed describes ownership and administrative control. KMS protects the cryptographic material and does not expose it through ordinary key-management APIs.

**Why are customer-managed keys useful for cross-account access?**

Their key policies can authorize principals in another AWS account. The external principal also needs an appropriate IAM policy. Both authorization sides must permit the operation.

**Should every application use a separate customer-managed key?**

Not necessarily. Key separation should reflect actual security boundaries, compliance requirements, and operational constraints. Excessive key proliferation increases cost and policy complexity.

**What happens if a customer-managed key is deleted?**

After the deletion waiting period completes, the key is permanently deleted. Data protected by that key may become unrecoverable. Dependencies must be identified and recovery tested before deletion.

## Key Takeaways

- AWS-owned keys are controlled by AWS, AWS-managed keys are visible but managed by AWS, and customer-managed keys provide direct customer control.
- Ownership model and key origin are independent: customer-managed keys can use AWS-generated material, imported material, or a supported custom key store.
- Customer-managed keys are appropriate when custom key policies, cross-account access, lifecycle control, or compliance requirements are necessary.
- KMS authorization must be designed across key policies, IAM policies, grants, and applicable organization controls.
- Key lifecycle management is a data availability responsibility: disabling or deleting a key can make existing encrypted data inaccessible.