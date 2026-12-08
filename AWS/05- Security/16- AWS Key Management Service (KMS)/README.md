# README

## Overview

AWS Key Management Service (AWS KMS) is a managed service for creating, controlling, and auditing cryptographic keys used to protect application data and AWS resources. It provides centralized key management, cryptographic operations, access control, key rotation, and integration with AWS services.

KMS is commonly used to protect:

- Application data stored in Amazon S3, EBS, RDS, and DynamoDB.
- Database credentials and application secrets.
- Messages in Amazon SQS and Amazon SNS.
- Application-generated files and documents.
- Data exchanged between microservices.
- Encryption keys used by other cryptographic systems.

KMS is a foundational security service in AWS architectures. Backend applications typically use it indirectly through AWS service integrations or directly through the AWS SDK when implementing application-level encryption.

This directory documents KMS concepts, authorization, key policies, encryption workflows, operational practices, and production integration patterns.

## Directory Structure

```text
16- AWS Key Management Service (KMS)/
│
├── README.md
│
└── 01- KMS Key Policies.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- KMS Key Policies.md](./01-%20KMS%20Key%20Policies.md) | Explains KMS key policies, their authorization model, IAM delegation, cross-account access, grants, policy conditions, and production security practices. |

## KMS Fundamentals

Before implementing KMS integrations, understand the following concepts.

| Concept | Description |
|---|---|
| KMS key | Logical cryptographic key managed by AWS KMS. |
| Customer managed key | A KMS key created and controlled by an AWS customer. |
| AWS managed key | A key created and managed by AWS for a particular AWS service in an account. |
| AWS owned key | A key owned and managed by an AWS service and not visible as a customer-managed resource. |
| Key policy | Primary resource-based authorization policy controlling access to a KMS key. |
| IAM policy | Identity-based policy that can grant KMS permissions when the key policy enables IAM delegation. |
| Grant | Delegated permission mechanism for allowing principals or AWS services to use a KMS key. |
| Envelope encryption | Pattern in which KMS protects a data key while the application uses that data key to encrypt larger payloads. |
| Encryption context | Non-secret key-value metadata that can be required as part of authenticated encryption operations. |
| Key rotation | Process of periodically changing the backing cryptographic material associated with a KMS key. |

## KMS Authorization Model

KMS authorization differs from many other AWS services because key policies are the primary authorization mechanism.

A principal generally needs an effective authorization path through the key policy, IAM policies, or grants, depending on the operation and account relationship.

Important distinctions:

- A key policy can grant permissions directly to a principal.
- A key policy can enable IAM policies in the owning account to grant permissions.
- An IAM policy alone does not automatically provide access to a KMS key.
- Cross-account access generally requires authorization in both the key-owning account and the caller's account.
- Grants provide a separate mechanism for delegating specific KMS permissions.

The key policy is therefore a critical part of the security boundary around encrypted resources.

## Typical KMS Integration Architecture

```mermaid
flowchart TD
    A[Backend Application] --> B[AWS SDK]
    B --> C[AWS KMS]
    C --> D[Customer Managed KMS Key]

    A --> E[Application Data]
    E --> F[Encrypt with Data Key]
    F --> G[Encrypted Data]
    C --> H[Encrypted Data Key]

    G --> I[Amazon S3 / Database / Storage]
    H --> I
```

For application-level encryption, a common pattern is envelope encryption:

1. The application requests a data key from KMS.
2. KMS returns a plaintext data key and an encrypted copy.
3. The application encrypts the payload using the plaintext data key.
4. The application stores the encrypted payload and encrypted data key.
5. During decryption, the application sends the encrypted data key to KMS.
6. KMS returns the plaintext data key, allowing the application to decrypt the payload.

The plaintext data key should be protected in memory and discarded as soon as it is no longer required.

## Recommended Learning Order

| Order | Topic | Engineering Focus |
|---|---|---|
| 1 | KMS fundamentals | Understand keys, key types, encryption, and key lifecycle. |
| 2 | Key policies | Understand how KMS authorization works and how to control access securely. |
| 3 | IAM integration | Apply identity-based permissions and least-privilege access. |
| 4 | Envelope encryption | Design application-level encryption for large payloads. |
| 5 | AWS service integration | Configure encryption for S3, RDS, SQS, Secrets Manager, and other services. |
| 6 | Key rotation and lifecycle | Manage key rotation, deletion, and recovery considerations. |
| 7 | Monitoring and auditing | Use CloudTrail and operational monitoring to investigate key usage. |
| 8 | Production security | Design access boundaries, cross-account permissions, and disaster recovery procedures. |

## Production Engineering Considerations

When designing KMS integrations, account for the following concerns.

### Security

- Apply least-privilege permissions to key administrators and key users.
- Separate key administration from cryptographic usage permissions.
- Avoid broad permissions such as unrestricted `kms:*`.
- Restrict service-mediated access using conditions such as `kms:ViaService` where supported.
- Use encryption context conditions when application-level resource isolation is required.
- Protect plaintext data keys and avoid logging sensitive cryptographic material.
- Review key policies before deploying changes.

### Reliability and Availability

- KMS keys are regional resources.
- Design encryption and decryption workflows around the AWS Region containing the required key.
- For multi-Region requirements, evaluate multi-Region KMS keys or explicit re-encryption workflows.
- Ensure applications handle throttling, transient service failures, and authorization errors.
- Avoid making unnecessary KMS calls in high-throughput request paths.
- Consider caching data keys securely when the application's threat model and data-key caching policy permit it.

### Monitoring and Auditing

Use AWS CloudTrail to audit KMS API activity, including:

- `Encrypt`
- `Decrypt`
- `GenerateDataKey`
- `CreateGrant`
- `RevokeGrant`
- `PutKeyPolicy`
- `DisableKey`
- `ScheduleKeyDeletion`

Investigate unexpected key usage, policy modifications, failed decryption requests, and unusual access patterns.

### Cost Management

KMS costs can include:

- Customer managed key charges.
- Cryptographic API request charges.
- Additional charges for specific key types and features.

For high-throughput applications, evaluate request volume and data-key caching carefully. Caching can reduce API requests but introduces additional key-material lifecycle and security considerations.

### Disaster Recovery

- Maintain documented key ownership and recovery procedures.
- Protect key policies against accidental administrative lockout.
- Understand the consequences of disabling or scheduling a key for deletion.
- Use appropriate multi-Region strategies when regional recovery requirements demand them.
- Preserve access to required keys for as long as encrypted data must remain recoverable.

## Common Mistakes

| Mistake | Why It Matters | Recommended Practice |
|---|---|---|
| Assuming IAM permissions alone grant KMS access | The key policy must allow the relevant authorization path. | Review both the key policy and IAM policy. |
| Giving administrators unrestricted cryptographic permissions | Administrative and data-access responsibilities become coupled. | Separate key administrators and key users. |
| Using broad `kms:*` permissions | Increases the impact of compromised credentials. | Grant only the required KMS actions. |
| Storing plaintext data keys | Exposes the material used to encrypt application data. | Keep plaintext keys in memory only as long as necessary. |
| Ignoring encryption context | Can weaken application-level authorization boundaries. | Use consistent, non-sensitive encryption context values. |
| Deleting keys without checking dependencies | Encrypted data may become permanently inaccessible. | Validate dependencies and recovery requirements before deletion. |
| Assuming a key policy automatically enables cross-account access | Cross-account authorization requires permissions in the caller's account as well. | Configure both sides of the authorization relationship. |
| Making a KMS request for every small operation without evaluating overhead | Can increase latency, cost, and throttling exposure. | Evaluate envelope encryption and appropriately controlled data-key caching. |

## Official References

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS Key Policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Default Key Policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html)
- [KMS Permissions](https://docs.aws.amazon.com/kms/latest/developerguide/kms-api-permissions-reference.html)
- [Cross-Account Key Access](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html)
- [Envelope Encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping)

## Key Takeaways

- KMS provides centralized cryptographic key management and integrates with AWS services and application-level encryption workflows.
- Key policies are the primary authorization mechanism; IAM policies require an appropriate authorization path through the key policy.
- Envelope encryption protects application payloads efficiently without requiring KMS to encrypt every byte directly.
- Production KMS designs must account for least-privilege access, key lifecycle, regional availability, auditing, and recovery.
- Key deletion, policy changes, and plaintext data-key handling require deliberate operational controls.