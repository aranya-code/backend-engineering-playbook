# README

## Overview

Amazon Cognito provides identity management capabilities for applications that need user authentication, federated identity, and controlled access to AWS resources.

Cognito supports two complementary services:

- **Cognito User Pools:** Authenticate users, manage user directories, support federation, and issue JSON Web Tokens (JWTs).
- **Cognito Identity Pools:** Federate identities from supported identity providers and exchange them for temporary AWS credentials through IAM roles and AWS STS.

A production authentication architecture must distinguish between verifying a user's identity and deciding what that user can access. Cognito provides identity and federation capabilities, while backend services, IAM policies, and resource-level controls enforce authorization.

This folder covers Cognito IAM roles, federated identity, and the relationship between authentication and authorization in backend systems.

## Documentation Index

| File | Description |
|---|---|
| [01- Cognito IAM Roles and Federated Identity.md](./01-%20Cognito%20IAM%20Roles%20and%20Federated%20Identity.md) | Identity Pools, authenticated and unauthenticated IAM roles, trust policies, role mapping, temporary AWS credentials, developer-authenticated identities, and production federation patterns. |
| [02- Authentication vs Authorization.md](./02-%20Authentication%20vs%20Authorization.md) | Authentication and authorization fundamentals, JWT validation, Cognito token usage, RBAC, ABAC, resource ownership, backend enforcement, and multi-tenant security. |

## Recommended Learning Path

Follow this sequence to understand Cognito identity management and apply it to backend systems.

```mermaid
flowchart TD
    A["Identity and Access Management Fundamentals"] --> B["Authentication vs Authorization"]
    B --> C["Cognito User Pools"]
    C --> D["JWTs and Token Validation"]
    D --> E["Cognito Identity Pools"]
    E --> F["Federated Identity"]
    F --> G["IAM Roles and Trust Policies"]
    G --> H["Temporary AWS Credentials"]
    H --> I["Backend and Resource Authorization"]
    I --> J["Production Security and Operations"]
```

## Cognito Identity Architecture

Cognito can participate in two distinct identity flows.

The first authenticates users and issues tokens for application APIs. The second exchanges federated identities for temporary AWS credentials.

```mermaid
flowchart TB
    USER["Application User"]

    subgraph AUTH["Authentication Flow"]
        USER --> UP["Cognito User Pool"]
        UP --> TOKENS["ID Token / Access Token / Refresh Token"]
        TOKENS --> API["Backend API"]
        API --> VALIDATE["JWT Validation"]
        VALIDATE --> AUTHZ["Application Authorization"]
        AUTHZ --> DB["Application Resources"]
    end

    subgraph FEDERATION["AWS Credential Federation"]
        TOKENS --> IP["Cognito Identity Pool"]
        IP --> ROLE["IAM Role Selection"]
        ROLE --> STS["AWS STS"]
        STS --> CREDS["Temporary AWS Credentials"]
        CREDS --> AWS["AWS Resources"]
    end
```

The two flows serve different purposes:

| Component | Responsibility |
|---|---|
| Cognito User Pool | User authentication and token issuance |
| Cognito Identity Pool | Federated identity resolution and AWS credential exchange |
| IAM role | Defines AWS permissions available to an assumed identity |
| AWS STS | Issues temporary security credentials |
| Backend API | Validates tokens and enforces application permissions |
| AWS resource policy | Controls access to resources such as S3 buckets and KMS keys |

## Core Concepts

### Authentication

Authentication establishes the identity of a user or system.

Cognito User Pools support:

- User registration and sign-in.
- Password-based authentication.
- Multi-factor authentication.
- Federated sign-in.
- User attributes and groups.
- Token issuance.
- Authentication triggers.

After successful authentication, Cognito issues tokens that applications can use according to their intended purpose.

### Authorization

Authorization determines whether an authenticated principal can perform an operation.

Backend systems commonly use:

- Roles and permissions.
- OAuth scopes.
- User groups.
- Resource ownership.
- Tenant membership.
- Attribute-based access rules.

Cognito groups and token claims can contribute to authorization decisions, but they do not automatically enforce resource ownership or tenant isolation.

### Federated Identity

Federated identity allows an application to authenticate users through supported identity providers and exchange those identities for AWS credentials.

Cognito Identity Pools support configured providers such as:

- Cognito User Pools.
- OpenID Connect providers.
- SAML providers.
- Social identity providers.
- Developer-authenticated identity providers.

### IAM Role Federation

An Identity Pool uses IAM roles to define the permissions available to authenticated and optionally unauthenticated identities.

Trust policies control which federated identities can assume a role. Permissions policies control which AWS operations those credentials can perform.

### Temporary Credentials

AWS STS issues temporary credentials for an assumed role.

These credentials contain an access key ID, secret access key, session token, and expiration timestamp. They should be refreshed before expiration and never treated as permanent application credentials.

## Authentication vs Authorization

| Area | Authentication | Authorization |
|---|---|---|
| Objective | Verify identity | Evaluate permissions |
| Cognito component | User Pool | Backend policy or Identity Pool role configuration |
| Common mechanism | Password, MFA, OIDC | IAM, RBAC, ABAC, resource ownership |
| Result | Authenticated principal and tokens | Allow or deny decision |
| Typical failure | Invalid or expired token | Insufficient permission |
| Backend responsibility | Validate identity assertions | Enforce operation and resource permissions |

A valid Cognito access token does not automatically authorize a user to access every API endpoint or application record.

The backend must validate the token and independently enforce the relevant authorization rules.

## Backend Engineering Integration

Cognito integrates with common backend architectures through standard token validation and AWS credential federation.

| Technology | Integration |
|---|---|
| FastAPI | JWT validation through dependencies and authorization policies |
| Django | Authentication middleware and Django REST Framework permissions |
| REST APIs | Bearer-token authentication and scope enforcement |
| gRPC | Token validation through interceptors and service-level authorization |
| PostgreSQL | Tenant isolation, ownership checks, and optional Row-Level Security |
| Redis | Carefully bounded caching of authorization metadata |
| S3 | User-scoped object access through IAM roles or backend-generated presigned URLs |
| Kubernetes | Workload identity for backend access to AWS services |
| Microservices | Token validation and service-specific authorization |

### Example Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as Cognito User Pool
    participant API as FastAPI / Django API
    participant DB as PostgreSQL

    Client->>Cognito: Authenticate
    Cognito-->>Client: Access token
    Client->>API: API request with bearer token
    API->>API: Validate JWT
    API->>DB: Resolve roles and tenant membership
    DB-->>API: Authorization context
    API->>API: Evaluate permission and ownership
    API-->>Client: Authorized response or denial
```

The backend should enforce authorization on every protected operation, including list, detail, update, and delete endpoints.

## Security and Production Considerations

### Token Security

- Validate JWT signatures using trusted JWKS keys.
- Verify issuer, expiration, token use, and client identity.
- Use access tokens for protected API authorization.
- Do not treat JWT payload decoding as signature validation.
- Protect refresh tokens and browser sessions.
- Never log raw tokens or credentials.
- Account for signing key rotation and token expiration.

### IAM Security

- Restrict IAM role trust policies to the intended Identity Pool.
- Use the `aud` condition to identify the expected Identity Pool.
- Use the appropriate `amr` condition for authenticated or unauthenticated identities.
- Apply least-privilege permissions.
- Keep guest access disabled unless explicitly required.
- Avoid broad resource access in federated roles.
- Review role mappings as security-sensitive configuration.

### Application Authorization

- Deny access by default.
- Enforce resource ownership and tenant membership on the backend.
- Do not trust frontend role checks.
- Do not allow client-controlled role or tenant identifiers to determine permissions.
- Separate user permissions from workload IAM permissions.
- Audit privileged operations and permission changes.

### Reliability and Operations

| Area | Recommendation |
|---|---|
| Token validation | Cache JWKS keys with appropriate refresh behavior. |
| Credential refresh | Refresh temporary AWS credentials before expiration. |
| Authorization | Fail closed when a required authorization decision cannot be established. |
| High availability | Design for identity-provider and authorization-database failures. |
| Monitoring | Track authentication failures, credential issuance failures, and authorization denials. |
| Auditing | Record identity, action, resource, decision, and correlation ID without logging secrets. |
| Multi-Region | Configure and test identity infrastructure and dependencies in each required Region. |
| Disaster recovery | Document identity-provider recovery, signing-key handling, and administrative access procedures. |

## Common Mistakes

| Mistake | Consequence | Prevention |
|---|---|---|
| Confusing User Pools and Identity Pools | Authentication and AWS credential federation become incorrectly coupled. | Define each service's responsibility explicitly. |
| Treating authentication as authorization | Authenticated users may access resources they do not own. | Enforce application permissions independently. |
| Trusting decoded JWT claims | Forged or modified tokens may be accepted. | Validate signatures and required claims. |
| Using broad IAM roles | Federated users receive excessive AWS permissions. | Apply least-privilege policies and resource scoping. |
| Confusing User Pool `sub` with Identity Pool identity ID | Resource isolation policies may use the wrong identifier. | Use the correct identifier for each identity system. |
| Relying on frontend authorization | Modified clients can bypass UI restrictions. | Enforce authorization on backend and resource boundaries. |
| Ignoring credential expiration | AWS requests fail when temporary credentials expire. | Use SDK-managed refresh or tested refresh logic. |
| Assuming Cognito groups enforce tenant isolation | Group membership alone does not guarantee resource ownership. | Combine roles with tenant and resource-level checks. |

## Production Readiness Checklist

### Identity and Authentication

- [ ] Configure the required Cognito User Pool and identity providers.
- [ ] Define token usage and validation requirements.
- [ ] Configure MFA and account recovery controls.
- [ ] Validate JWT signatures, issuer, expiration, and token use.
- [ ] Protect refresh tokens and browser sessions.

### Federation and IAM

- [ ] Configure Identity Pools only when AWS credential federation is required.
- [ ] Define authenticated and unauthenticated roles.
- [ ] Restrict trust policies using the correct Identity Pool and authentication conditions.
- [ ] Apply least-privilege permissions.
- [ ] Scope resource access to the intended identity or application boundary.
- [ ] Test role assumption and resource authorization.

### Backend Authorization

- [ ] Define roles, scopes, and resource permissions.
- [ ] Enforce authorization on every protected operation.
- [ ] Validate tenant membership and resource ownership.
- [ ] Filter list endpoints by authorized scope.
- [ ] Test both successful and denied access paths.

### Operations

- [ ] Monitor authentication and authorization failures.
- [ ] Audit privileged actions and role changes.
- [ ] Test token and credential refresh.
- [ ] Define compromised-account response procedures.
- [ ] Validate recovery and multi-Region requirements.
- [ ] Include identity and authorization tests in CI/CD.

## Key Takeaways

- Cognito User Pools authenticate users and issue tokens; Identity Pools federate identities and provide temporary AWS credentials.
- IAM trust policies determine which identities can assume roles, while permissions policies determine the AWS operations they can perform.
- Authentication and authorization are separate controls; backend APIs must validate tokens and enforce resource-level permissions.
- Production Cognito architectures require secure token handling, least-privilege IAM, tenant isolation, monitoring, and tested recovery procedures.
- Use Identity Pools when clients genuinely require direct AWS access; otherwise, backend APIs and presigned URLs can provide more controlled resource access.