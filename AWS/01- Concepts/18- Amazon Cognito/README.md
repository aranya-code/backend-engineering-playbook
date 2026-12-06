# README

## Overview

Amazon Cognito provides managed identity services for applications that need user authentication, identity federation, token issuance, and controlled access to AWS resources.

Cognito integrates with backend applications, mobile clients, browser applications, API Gateway, IAM, and external identity providers.

This documentation covers Cognito's core architecture and the engineering practices required to implement authentication and authorization securely in production systems.

The folder focuses on four areas:

- Cognito fundamentals and its main service components.
- User Pool configuration and authentication capabilities.
- Identity Pools and temporary AWS credential issuance.
- End-to-end authentication and authorization flows.

## Documentation Index

| File | Description |
|---|---|
| [01- Cognito Fundamentals.md](./01-%20Cognito%20Fundamentals.md) | Cognito architecture, User Pools, Identity Pools, JWTs, authentication flows, federation, and core concepts. |
| [02- Cognito User Pools.md](./02-%20Cognito%20User%20Pools.md) | User Pool configuration, registration, sign-in, MFA, app clients, OAuth, token management, and backend integration. |
| [03- Cognito Identity Pools.md](./03-%20Cognito%20Identity%20Pools.md) | Identity federation, IAM role mapping, STS credentials, direct AWS access, and client-side AWS authorization. |
| [04- Authentication and Authorization Flow.md](./04-%20Authentication%20and%20Authorization%20Flow.md) | End-to-end authentication, OAuth 2.0, OIDC, JWT validation, backend authorization, and production security. |

## Learning Path

Follow the documents in sequence to understand Cognito from architecture fundamentals to production authentication design.

```mermaid
flowchart TD
    A[Cognito Fundamentals] --> B[Cognito User Pools]
    B --> C[Cognito Identity Pools]
    C --> D[Authentication and Authorization Flow]
    D --> E[Production Integration]
```

| Stage | Focus | Engineering outcome |
|---|---|---|
| Fundamentals | Service architecture and identity concepts | Understand Cognito's responsibilities and boundaries |
| User Pools | Authentication and token issuance | Configure user authentication and federation |
| Identity Pools | AWS credential federation | Grant controlled client access to AWS resources |
| Authentication and Authorization | JWT validation and access control | Implement secure backend authorization |

## Cognito Architecture

Cognito has two primary components with different responsibilities.

| Component | Responsibility | Typical use |
|---|---|---|
| User Pools | Authenticate users and issue JWTs | User registration, sign-in, MFA, and federation |
| Identity Pools | Exchange supported identities for temporary AWS credentials | Direct client access to S3 and other AWS services |

A common production architecture combines both components with a backend API.

```mermaid
flowchart TD
    A[Browser or Mobile Application] --> B[Cognito User Pool]
    B --> C[JWT Tokens]
    C --> D[Backend API]
    D --> E[JWT Validation]
    E --> F[Application Authorization]
    F --> G[PostgreSQL]
    F --> H[Backend AWS IAM Role]
    H --> I[AWS Services]

    C --> J[Cognito Identity Pool]
    J --> K[STS Temporary Credentials]
    K --> L[Direct AWS Resource Access]
```

### Core responsibilities

- User Pools handle user authentication and identity-provider federation.
- Identity Pools provide temporary AWS credentials through IAM role assumption.
- JWTs carry signed identity and authorization-related claims.
- Backend APIs enforce business permissions and resource ownership.
- IAM controls access to AWS resources.

## Core Concepts

| Concept | Description |
|---|---|
| User Pool | User directory and authentication service |
| Identity Pool | Identity federation and temporary AWS credential service |
| App Client | Application registration and authentication configuration |
| JWT | Signed token containing claims |
| ID Token | Represents authenticated user identity |
| Access Token | Authorizes access to protected APIs |
| Refresh Token | Obtains replacement tokens |
| OAuth 2.0 | Delegated authorization framework |
| OpenID Connect | Identity layer built on OAuth 2.0 |
| MFA | Additional authentication factor |
| Federation | Authentication through external identity providers |
| IAM Role | Defines permissions for AWS access |
| STS | Issues temporary AWS security credentials |
| JWKS | Publishes public signing keys used for JWT verification |

## Authentication and Authorization Lifecycle

The typical application lifecycle consists of authentication, token validation, authorization, and resource access.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant API as Backend API
    participant DB as PostgreSQL
    participant AWS as AWS Services

    Client->>Cognito: Authenticate
    Cognito-->>Client: Access, ID and refresh tokens
    Client->>API: Request with access token
    API->>API: Validate JWT
    API->>DB: Resolve user and permissions
    DB-->>API: Authorization context
    API->>API: Enforce business rules
    API->>AWS: Execute authorized operation
    AWS-->>API: Operation result
    API-->>Client: Response
```

The important security boundary is the backend authorization layer. A valid JWT establishes an authenticated identity, but the application must still verify that the identity can access the requested resource.

## Backend Integration

Cognito integrates with common backend technologies.

| Technology | Integration approach |
|---|---|
| Python | Use `boto3` for Cognito APIs and PyJWT for token validation |
| Django | Implement custom DRF authentication and permission classes |
| FastAPI | Use reusable authentication and authorization dependencies |
| API Gateway | Use Cognito User Pool authorizers or JWT authorizers |
| PostgreSQL | Store application users, memberships, roles, and ownership |
| Redis | Cache selected authorization metadata and support rate limiting |
| S3 | Use Identity Pool credentials or backend-generated presigned URLs |
| Microservices | Validate trusted identity context and enforce service-level authorization |
| Docker | Inject non-secret Cognito configuration through environment variables |
| CI/CD | Deploy User Pools, Identity Pools, IAM policies, and app clients through infrastructure as code |

## Production Design Principles

### Authentication

- Use Authorization Code with PKCE for browser and mobile public clients.
- Use confidential app clients only when their secrets can be protected.
- Enable MFA according to application risk.
- Configure appropriate password and account recovery policies.
- Use separate Cognito resources for development, staging, and production where practical.

### Token validation

- Verify JWT signatures using trusted JWKS keys.
- Validate issuer, expiration, and token type.
- Validate the expected app client.
- Enforce required OAuth scopes.
- Cache JWKS keys and support signing-key rotation.
- Never treat JWT decoding as signature verification.

### Authorization

- Separate authentication from application authorization.
- Use scopes for API-level capabilities.
- Use backend-managed roles and memberships.
- Enforce resource ownership and tenant isolation.
- Do not rely exclusively on Cognito groups for fine-grained authorization.
- Recheck permissions for sensitive operations.

### AWS resource access

- Use IAM roles with least-privilege permissions.
- Restrict Identity Pool trust policies to the intended pool.
- Disable unauthenticated identities unless required.
- Prefer backend IAM roles for backend workloads.
- Use Identity Pools or presigned URLs for controlled direct client access.

### Reliability and monitoring

- Cache JWKS keys and configure bounded network timeouts.
- Handle token expiration and refresh failures.
- Monitor authentication and authorization failures.
- Audit relevant Cognito, IAM, and STS activity.
- Never log passwords, JWTs, refresh tokens, or AWS credentials.
- Define application behavior for Cognito, database, and Redis outages.

## Common Mistakes

| Mistake | Correct approach |
|---|---|
| Confusing User Pools and Identity Pools | Use User Pools for authentication and Identity Pools for AWS credentials |
| Using ID tokens for API authorization | Validate access tokens |
| Decoding JWTs without verifying signatures | Verify against trusted JWKS keys |
| Treating authentication as authorization | Enforce application permissions independently |
| Trusting client-provided tenant IDs | Validate tenant membership using trusted backend data |
| Giving broad IAM permissions to authenticated users | Apply least-privilege policies |
| Exposing client secrets in browser applications | Use Authorization Code with PKCE |
| Assuming logout immediately invalidates every access token | Understand token revocation and expiration behavior |
| Fetching JWKS on every API request | Cache keys and support rotation |
| Using Cognito groups for object-level permissions | Combine roles with resource ownership checks |

## Recommended Development Workflow

1. Define authentication requirements and supported identity providers.
2. Design User Pools, app clients, and authentication flows.
3. Configure token lifetimes, MFA, and account recovery.
4. Create Identity Pools only when direct AWS client access is required.
5. Define IAM roles and least-privilege policies.
6. Implement backend JWT validation.
7. Implement scopes, roles, tenant membership, and resource-level authorization.
8. Add integration and security tests.
9. Deploy Cognito and IAM configuration through infrastructure as code.
10. Monitor authentication, authorization, and credential issuance behavior.

## Production Checklist

- [ ] User Pool authentication flows are explicitly configured.
- [ ] Public clients use Authorization Code with PKCE.
- [ ] Confidential client secrets are stored securely.
- [ ] MFA and account recovery policies meet application requirements.
- [ ] Access tokens are validated using trusted JWKS keys.
- [ ] Token issuer, expiration, token type, and app client are checked.
- [ ] API scopes are enforced.
- [ ] Application roles are managed through trusted backend data.
- [ ] Resource ownership and tenant isolation are enforced.
- [ ] Identity Pool access is restricted to required AWS resources.
- [ ] IAM trust and permission policies follow least privilege.
- [ ] Token refresh and logout behavior are tested.
- [ ] Authentication and authorization failures are monitored.
- [ ] Sensitive credentials are excluded from logs.
- [ ] Infrastructure configuration is managed through version-controlled IaC.

## Key Takeaways

- Cognito User Pools manage authentication, while Identity Pools provide temporary AWS credentials through federation and STS.
- JWT signature validation and claim verification are mandatory before trusting an authenticated identity.
- Backend services must enforce application roles, scopes, resource ownership, and tenant isolation independently.
- IAM policies should provide least-privilege access to AWS resources without replacing business authorization.
- Production Cognito implementations require secure token handling, reliable refresh behavior, monitoring, and infrastructure-as-code management.