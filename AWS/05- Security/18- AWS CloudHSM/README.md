# README

## Overview

AWS CloudHSM provides dedicated hardware security modules (HSMs) in an AWS-managed cluster. It gives applications control over cryptographic keys and operations while keeping key material protected within FIPS-validated HSM hardware.

Unlike AWS KMS, where AWS manages the underlying key infrastructure and exposes cryptographic operations through managed APIs, CloudHSM provides a dedicated HSM environment with customer-managed HSM users, key ownership, and cryptographic administration.

CloudHSM is relevant when an application requires dedicated HSM infrastructure, direct control over cryptographic operations, or compatibility with standards and applications that use interfaces such as PKCS #11, Java Cryptography Architecture (JCA), or OpenSSL.

This folder focuses on CloudHSM tenancy, access management, operational boundaries, and production integration patterns.

## Documentation Index

| File | Description |
|---|---|
| [01- CloudHSM Tenancy and Access Management.md](./01-%20CloudHSM%20Tenancy%20and%20Access%20Management.md) | Dedicated HSM tenancy, HSM user types, cluster access, user lifecycle, quorum authentication, multi-tenant considerations, and production access-management practices. |

## Recommended Learning Path

Follow this sequence to understand CloudHSM from infrastructure ownership through production access management.

```mermaid
flowchart TD
    A["CloudHSM Fundamentals"] --> B["Dedicated HSM Tenancy"]
    B --> C["Cluster Architecture and Availability"]
    C --> D["HSM User Types and Responsibilities"]
    D --> E["User Lifecycle and Access Management"]
    E --> F["Quorum Authentication and Administrative Controls"]
    F --> G["Application Integration"]
    G --> H["Production Operations and Disaster Recovery"]
```

## CloudHSM Architecture

A CloudHSM cluster contains dedicated HSM instances distributed across Availability Zones. Applications connect to the cluster through supported client software and perform cryptographic operations using keys managed inside the HSM environment.

```mermaid
flowchart TB
    subgraph AWS["AWS Account"]
        subgraph VPC["Application VPC"]
            APP["Backend Applications"]
            CLIENT["CloudHSM Client / SDK"]
            APP --> CLIENT
        end

        subgraph CLUSTER["CloudHSM Cluster"]
            HSM1["HSM Instance - AZ A"]
            HSM2["HSM Instance - AZ B"]
            HSM3["HSM Instance - AZ C"]
        end

        CLIENT --> HSM1
        CLIENT --> HSM2
        CLIENT --> HSM3
    end

    subgraph ADMIN["Administrative Access"]
        CO["Crypto Officer"]
        CU["Crypto User"]
        AU["Appliance User"]
        CO --> CLUSTER
        CU --> CLUSTER
        AU --> CLUSTER
    end
```

The diagram represents the logical responsibilities and connectivity. Actual user roles, commands, and client behavior depend on the CloudHSM SDK generation and management interface in use.

## Core Engineering Concepts

| Concept | Engineering significance |
|---|---|
| Dedicated HSM | Provides dedicated hardware security infrastructure for cryptographic workloads. |
| HSM cluster | Groups HSM instances to support availability and synchronized cluster operation. |
| HSM user | Represents an identity authenticated by the HSM, distinct from an AWS IAM identity. |
| Crypto Officer (CO) | Manages HSM users and administrative operations in the CloudHSM Client SDK 5-compatible management model. |
| Crypto User (CU) | Performs cryptographic operations and manages keys according to assigned permissions. |
| Appliance User (AU) | Supports appliance-level synchronization and administrative functions in applicable SDK generations. |
| Quorum authentication | Requires approval from multiple authorized users for protected administrative operations. |
| Client SDK | Provides application connectivity and cryptographic interfaces to the HSM cluster. |

**Important:** PRECO, CO, CU, and AU are terminology associated with particular CloudHSM management workflows, especially the Client SDK 5-compatible management utility. Newer CloudHSM CLI and SDK generations may use different commands and role terminology. Use the documentation for the deployed SDK version rather than mixing command sets.

## CloudHSM and AWS KMS

CloudHSM and AWS KMS address different cryptographic infrastructure requirements.

| Area | AWS KMS | AWS CloudHSM |
|---|---|---|
| Infrastructure | Fully managed key management service | Dedicated HSM cluster |
| Key administration | Managed through KMS APIs and policies | Managed through HSM users and supported client interfaces |
| Cryptographic operations | Managed service APIs | HSM client and cryptographic interfaces |
| Key material control | Managed according to KMS key type and configuration | Customer-controlled key operations within the HSM |
| Application integration | AWS SDK and service integrations | CloudHSM SDK, PKCS #11, JCA, OpenSSL integrations where supported |
| Operational responsibility | AWS manages most infrastructure operations | Customer manages more of the HSM user, client, and cluster integration lifecycle |
| Typical use case | General-purpose encryption, signing, and AWS service integration | Dedicated HSM requirements, specialized cryptographic workloads, and application compatibility needs |

Choose based on cryptographic requirements, compliance obligations, integration needs, operational ownership, and total cost. Dedicated HSM infrastructure is not automatically necessary for applications that can use AWS KMS.

## Security and Access Management

CloudHSM separates AWS infrastructure authorization from HSM-level authentication and authorization.

- **AWS IAM:** Controls AWS API operations such as cluster administration and infrastructure management.
- **HSM users:** Control authentication and permissions for cryptographic and administrative operations inside the HSM.
- **Network controls:** Restrict which workloads and administrative systems can reach HSM endpoints.
- **Quorum authentication:** Adds multi-person approval for supported sensitive administrative operations.
- **Application identities:** Use dedicated HSM credentials and least-privilege access rather than sharing administrative identities.

A workload having IAM permission to describe a CloudHSM cluster does not automatically grant it permission to perform cryptographic operations inside an HSM.

## Backend Engineering Use Cases

CloudHSM can support backend systems that require cryptographic operations to occur inside dedicated HSM hardware.

| Backend use case | Potential CloudHSM role |
|---|---|
| Digital signing services | Protect private signing keys and perform signing operations inside the HSM. |
| Payment processing | Support cryptographic workloads requiring dedicated HSM infrastructure and specialized integrations. |
| Certificate management | Protect private keys used for certificate-related operations. |
| Financial platforms | Support specialized cryptographic operations subject to applicable compliance requirements. |
| Multi-tenant platforms | Separate application identities and key access within a carefully designed HSM authorization model. |
| Legacy cryptographic systems | Provide compatibility through supported cryptographic interfaces and client libraries. |

### Example Backend Integration

A Python service can use a supported CloudHSM integration through a cryptographic interface such as PKCS #11. The application should call the cryptographic library rather than exporting private key material into application memory.

```mermaid
sequenceDiagram
    participant API as FastAPI Service
    participant AUTH as Application Authorization
    participant CRYPTO as PKCS #11 Integration
    participant HSM as CloudHSM Cluster

    API->>AUTH: Validate request and tenant permissions
    AUTH-->>API: Authorized operation
    API->>CRYPTO: Request signing operation
    CRYPTO->>HSM: Authenticate and invoke key operation
    HSM-->>CRYPTO: Signature
    CRYPTO-->>API: Signature result
    API-->>API: Record audit metadata
```

Production integration should account for client initialization, credential protection, connection behavior, retry handling, HSM availability, key identifiers, and application-level audit logging.

## Production Security Considerations

- Use dedicated HSM users for applications and administrative responsibilities.
- Avoid embedding HSM credentials in source code, container images, or deployment manifests.
- Store and distribute credentials through controlled secret-management workflows.
- Restrict HSM network access using private networking and security groups.
- Separate administrative and application responsibilities.
- Enable quorum authentication for supported sensitive administrative operations.
- Maintain an auditable key inventory and ownership model.
- Avoid logging plaintext keys, credentials, sensitive cryptographic inputs, or complete authentication responses.
- Test key recovery and disaster-recovery procedures before production deployment.
- Validate SDK versions and supported cryptographic mechanisms before application rollout.

## Availability and Operational Considerations

CloudHSM clusters can contain multiple HSM instances across Availability Zones. Production systems should be designed to tolerate individual HSM or client connectivity failures.

| Area | Recommended practice |
|---|---|
| High availability | Deploy cluster capacity across multiple Availability Zones where supported by the workload. |
| Client connectivity | Validate behavior when an HSM becomes unavailable and ensure the client can use healthy cluster members. |
| Synchronization | Monitor cluster synchronization and investigate user or key inconsistencies. |
| Credentials | Maintain controlled credential provisioning, rotation, and recovery procedures. |
| Monitoring | Monitor cluster health, HSM availability, client connectivity, and application cryptographic failures. |
| Audit | Combine AWS control-plane records with application-level audit events for cryptographic operations. |
| Disaster recovery | Document backup, restore, cluster recreation, and key-recovery procedures. |
| Deployment | Validate client SDK compatibility, networking, and HSM authentication in a non-production environment. |

CloudTrail provides visibility into supported AWS control-plane activity. Do not assume it records every cryptographic operation performed internally by an HSM. Applications should emit appropriate audit events without exposing sensitive material.

## Common Mistakes

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Treating IAM users as HSM users | AWS IAM authorization and HSM authentication are separate systems. | Manage both identity layers explicitly. |
| Sharing administrative credentials | Reduces accountability and increases the impact of credential compromise. | Use individual administrative identities and controlled application identities. |
| Using administrative users in applications | Grants workloads unnecessary privileges. | Use dedicated cryptographic users with narrowly scoped access. |
| Ignoring SDK generation differences | Commands, user roles, and management workflows vary by SDK generation. | Pin the SDK version and follow its corresponding documentation. |
| Assuming all HSM user changes propagate automatically | Synchronization behavior depends on the management workflow. | Verify cluster-wide user state and synchronize where required. |
| Relying only on CloudTrail | HSM-internal cryptographic activity may not appear as individual CloudTrail events. | Add application-level audit logging. |
| Treating multiple HSM users as complete tenant isolation | Separate identities alone do not guarantee application or key isolation. | Define key ownership, permissions, application boundaries, and administrative controls. |
| Testing only successful cryptographic operations | Failures can occur during HSM unavailability, authentication, synchronization, or network interruption. | Test failure handling and recovery paths. |

## Production Readiness Checklist

- [ ] Select the CloudHSM SDK and management interface appropriate for the application.
- [ ] Define cluster ownership, administrative responsibilities, and application access boundaries.
- [ ] Deploy HSM capacity across appropriate Availability Zones.
- [ ] Configure private network connectivity and restrictive security groups.
- [ ] Create dedicated HSM identities for administrative and application workloads.
- [ ] Establish credential provisioning, rotation, and recovery procedures.
- [ ] Configure quorum authentication for supported sensitive operations.
- [ ] Validate key creation, access, signing, encryption, and decryption workflows.
- [ ] Test HSM failure, client reconnection, and cluster synchronization behavior.
- [ ] Implement application-level cryptographic audit events.
- [ ] Document backup, recovery, and disaster-recovery procedures.
- [ ] Review operational ownership, capacity, and cost before production rollout.

## Key Takeaways

- AWS CloudHSM provides dedicated HSM infrastructure for workloads requiring control over cryptographic operations and HSM-level administration.
- IAM permissions, HSM user permissions, and network access are separate security layers that must be configured together.
- Use dedicated application identities, least-privilege permissions, and quorum controls for sensitive administrative operations.
- Production integrations must handle HSM availability, client compatibility, synchronization, auditing, and disaster recovery.
- Choose CloudHSM based on explicit cryptographic and compliance requirements rather than assuming it is a universal replacement for AWS KMS.