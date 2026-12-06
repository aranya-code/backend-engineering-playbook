# 01- Cognito Fundamentals

## Overview

Amazon Cognito is an AWS identity service for authentication, authorization, and user identity management in web and mobile applications.

It provides managed capabilities for user registration, sign-in, password management, multi-factor authentication (MFA), token issuance, federation with external identity providers, and access control integration with AWS services.

Cognito is commonly used in backend architectures where applications need centralized identity management without implementing password storage, credential verification, and authentication protocols independently.

A typical architecture uses:

- **Amazon Cognito User Pools** for user directories and authentication.
- **Amazon Cognito Identity Pools** for exchanging identities and credentials for temporary AWS access.
- **Application backends** such as Django, FastAPI, and microservices for business authorization.
- **JWT access tokens** for authenticating API requests.
- **External identity providers** for federated authentication.

## Cognito Architecture

Cognito separates user authentication from AWS resource access.

```mermaid
flowchart TD
    A["Web or Mobile Application"] --> B["Amazon Cognito User Pool"]
    B --> C["Authentication"]
    C --> D["JWT Tokens"]

    D --> E["API Gateway or Backend API"]
    E --> F["JWT Validation"]
    F --> G["Application Authorization"]
    G --> H["Business Services"]

    B --> I["Identity Pool"]
    I --> J["Temporary AWS Credentials"]
    J --> K["AWS Services"]
```

The distinction between authentication and authorization is important:

- Authentication establishes who the user is.
- Authorization determines what the authenticated user can access.
- Cognito can provide identity information and token claims, but application-specific authorization often remains the responsibility of the backend.

## Core Cognito Components

Amazon Cognito has two primary components: User Pools and Identity Pools.

### User Pools

A User Pool is a managed user directory that handles application user authentication.

It supports:

- User registration and confirmation.
- Username, email, and phone-based sign-in.
- Password authentication.
- Password recovery.
- Multi-factor authentication.
- Account management.
- JWT issuance.
- Federation with external identity providers.
- Custom authentication challenges.

When a user authenticates successfully, Cognito issues JSON Web Tokens (JWTs) that applications can use to authenticate subsequent requests.

**Typical use cases:**

- Customer-facing web applications.
- Mobile application authentication.
- SaaS user management.
- REST API authentication.
- Applications supporting social or enterprise sign-in.

### Identity Pools

An Identity Pool provides temporary AWS credentials to authenticated or, when explicitly configured, unauthenticated identities.

It can accept identities from Cognito User Pools and supported external identity providers.

The credentials are issued through AWS Security Token Service (STS) and are associated with IAM roles.

**Typical use cases:**

- Direct browser uploads to Amazon S3.
- Mobile applications accessing selected AWS services.
- Client-side access to AWS resources without embedding long-term credentials.
- Applications requiring identity-based AWS permissions.

Identity Pools do not replace User Pools. They solve a different problem: obtaining temporary AWS credentials rather than managing an application user directory.

### User Pools vs Identity Pools

| Area | User Pool | Identity Pool |
|---|---|---|
| Primary purpose | User authentication | Temporary AWS credentials |
| User directory | Yes | No |
| Password management | Yes | No |
| JWT issuance | Yes | Can accept tokens from identity providers |
| IAM role association | Not directly for normal API authorization | Yes |
| Temporary AWS credentials | No | Yes |
| MFA | Supported | Depends on the upstream identity provider and authentication flow |
| Typical use | Application sign-in | Direct AWS resource access |

A common production architecture uses a User Pool for authentication and an Identity Pool only when clients need direct, restricted access to AWS resources.

## Authentication Lifecycle

A typical User Pool authentication flow involves the following stages:

1. The client submits credentials to Cognito.
2. Cognito validates the authentication request.
3. Additional challenges may be required, such as MFA.
4. Cognito issues tokens after successful authentication.
5. The client stores tokens using an appropriate secure storage mechanism.
6. The client sends an access token to the backend API.
7. The backend validates the token and applies application authorization.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as Cognito User Pool
    participant API as Backend API
    participant DB as Application Database

    Client->>Cognito: Sign-in credentials
    Cognito->>Cognito: Validate credentials
    Cognito-->>Client: Access, ID, and refresh tokens

    Client->>API: Request with access token
    API->>API: Verify JWT signature and claims
    API->>DB: Load user permissions
    DB-->>API: Authorization data
    API-->>Client: Protected resource response
```

The backend should not trust a token merely because it is structurally valid. It must verify the signature, issuer, expiration, token type, and relevant claims.

## JWT Tokens in Cognito

Cognito User Pools issue three types of JWTs:

- ID token.
- Access token.
- Refresh token.

Each token serves a different purpose.

### ID Token

The ID token represents the authenticated user's identity and contains claims about the user.

Common claims include:

| Claim | Purpose |
|---|---|
| `sub` | Unique user identifier within the User Pool. |
| `email` | User email address, when available. |
| `email_verified` | Indicates whether the email address is verified. |
| `name` | User's display name, when available. |
| `aud` | Intended audience, commonly the app client ID. |
| `iss` | Token issuer. |
| `exp` | Token expiration time. |
| `iat` | Token issuance time. |

Use the ID token for client-side identity information and profile display.

Do not use it as a substitute for an access token when protecting APIs.

### Access Token

The access token represents the authorization context of the authenticated user.

It can contain:

- Scopes.
- OAuth client information.
- User groups.
- Token-use information.
- Issuer and expiration claims.

Common claims include:

| Claim | Purpose |
|---|---|
| `sub` | User identifier. |
| `client_id` | Cognito app client identifier. |
| `scope` | Granted OAuth scopes. |
| `cognito:groups` | User Pool groups associated with the user, when present. |
| `token_use` | Identifies the token as an access token. |
| `iss` | Token issuer. |
| `exp` | Token expiration time. |

Use access tokens to authorize requests to protected backend APIs.

### Refresh Token

A refresh token is used to obtain new access and ID tokens without requiring the user to authenticate again.

Refresh tokens generally have a longer lifetime than access tokens.

Production considerations:

- Store refresh tokens securely.
- Use refresh token rotation where appropriate.
- Revoke tokens during logout or account compromise workflows.
- Configure token lifetimes according to application risk.
- Avoid exposing refresh tokens to untrusted browser code.

### Token Comparison

| Token | Primary Purpose | Typical Consumer |
|---|---|---|
| ID token | User identity information | Client application |
| Access token | API authorization | Backend API or resource server |
| Refresh token | Obtain replacement tokens | Client authentication component |

JWTs are signed, not encrypted by default. Their payloads can be decoded by anyone who possesses them. Do not place passwords, secrets, or sensitive internal data in token claims.

## User Pool Configuration

A User Pool defines how users register, authenticate, and manage their accounts.

Important configuration areas include:

| Configuration | Purpose |
|---|---|
| Sign-in options | Defines username, email, or phone-based sign-in. |
| Password policy | Controls password length and complexity requirements. |
| MFA | Adds an additional authentication factor. |
| Account recovery | Defines password recovery mechanisms. |
| Attributes | Defines standard and custom user attributes. |
| App clients | Defines application-specific authentication configuration. |
| Token validity | Controls access, ID, and refresh token lifetimes. |
| Authentication flows | Controls supported authentication mechanisms. |
| User verification | Defines email or phone verification behavior. |
| Federation | Connects external identity providers. |

### User Attributes

Cognito supports standard attributes such as:

- `email`
- `phone_number`
- `name`
- `given_name`
- `family_name`
- `preferred_username`
- `locale`
- `birthdate`

Custom attributes can be defined using the `custom:` prefix.

Example:

```text
custom:tenant_id
custom:customer_reference
custom:account_tier
```

Use custom attributes for identity-related metadata that must be available through Cognito.

Do not treat mutable user attributes as authoritative business authorization data. For example, a tenant assignment or account status used for critical authorization should be controlled by trusted backend processes.

## App Clients

An app client represents an application that interacts with a User Pool.

Examples include:

- Browser-based applications.
- Mobile applications.
- Backend services.
- Internal administration portals.

App clients control authentication configuration and OAuth settings.

Important properties include:

- Client ID.
- Client secret, when configured.
- Supported authentication flows.
- OAuth grant types.
- Allowed callback URLs.
- Allowed sign-out URLs.
- OAuth scopes.
- Token expiration settings.

### Public and Confidential Clients

| Client Type | Client Secret | Typical Use |
|---|---|---|
| Public client | No | Browser and mobile applications |
| Confidential client | Yes | Trusted server-side applications |

A client secret must never be embedded in browser JavaScript or a mobile application package.

For browser-based applications, Authorization Code Flow with PKCE is generally the preferred OAuth flow.

## Authentication Flows

Cognito supports different authentication and OAuth flows depending on the app client configuration.

### User Authentication Flows

| Flow | Description | Typical Use |
|---|---|---|
| `USER_SRP_AUTH` | Uses Secure Remote Password protocol. | Password-based authentication without directly transmitting the password to Cognito. |
| `USER_PASSWORD_AUTH` | Sends username and password through the Cognito authentication API over TLS. | Applications requiring this explicitly enabled flow. |
| `CUSTOM_AUTH` | Uses Lambda-defined authentication challenges. | Custom authentication mechanisms. |
| `USER_AUTH` | Supports choice-based authentication where configured. | Password, passwordless, or other supported sign-in methods. |
| `REFRESH_TOKEN_AUTH` | Uses a refresh token to obtain new tokens. | Session renewal where this flow is enabled. |

Choose authentication flows based on the application threat model and client capabilities.

Avoid enabling authentication flows that the application does not need.

### OAuth 2.0 Flows

Cognito User Pools support OAuth 2.0 authorization flows.

| Flow | Description | Recommendation |
|---|---|---|
| Authorization Code | Returns an authorization code that is exchanged for tokens. | Preferred for server-side web applications. |
| Authorization Code with PKCE | Adds a code verifier and challenge to protect the authorization code exchange. | Preferred for browser and mobile public clients. |
| Implicit | Returns tokens directly through the authorization response. | Avoid for modern application designs. |
| Client Credentials | Obtains tokens for machine-to-machine access using a confidential client. | Use for service-to-service authorization. |

For browser applications, use Authorization Code with PKCE rather than the implicit flow.

For machine-to-machine communication, use a separate confidential app client and narrowly scoped OAuth permissions.

## Multi-Factor Authentication

Multi-factor authentication adds another verification step beyond the primary authentication factor.

Cognito supports MFA configurations using supported methods such as:

- Time-based one-time passwords (TOTP).
- SMS-based verification, subject to supported configuration and AWS service requirements.

MFA can be configured as optional or required depending on User Pool capabilities and policy.

### MFA Design Considerations

| Area | Recommendation |
|---|---|
| Administrative accounts | Require strong MFA. |
| Customer accounts | Select MFA policy based on application risk. |
| TOTP | Prefer authenticator-based MFA where practical. |
| SMS | Consider SIM-swap and interception risks. |
| Recovery | Provide secure account recovery procedures. |
| Enforcement | Apply consistent MFA policies across authentication paths. |

MFA improves account security but does not eliminate phishing, session theft, or compromised-device risks.

## Federation and External Identity Providers

Cognito supports federation with external identity providers.

Common providers include:

- Google.
- Sign in with Apple.
- Facebook.
- SAML 2.0 identity providers.
- OpenID Connect identity providers.

Federation allows users to authenticate through an existing identity provider while Cognito acts as the application-facing identity service.

```mermaid
flowchart TD
    A["Application"] --> B["Cognito Hosted UI or Managed Login"]
    B --> C{"Identity Provider"}

    C --> D["Cognito Native User"]
    C --> E["Google"]
    C --> F["Enterprise SAML"]
    C --> G["OIDC Provider"]

    D --> H["Cognito User Pool"]
    E --> H
    F --> H
    G --> H

    H --> I["Application Tokens"]
```

### Federation Use Cases

| Scenario | Identity Provider |
|---|---|
| Customer social login | Google, Apple, Facebook |
| Enterprise single sign-on | SAML 2.0 |
| Existing identity platform | OpenID Connect |
| AWS application identity | Cognito User Pool |

Federation reduces password management responsibilities for the application but introduces dependencies on external identity providers.

Production implementations should define account-linking rules, verified email handling, provider availability expectations, and identity lifecycle behavior.

## Cognito and Backend API Authorization

Cognito authenticates users, but backend services must still enforce business authorization.

A typical architecture uses API Gateway or a Python backend to validate access tokens.

```mermaid
flowchart TD
    A["Client Application"] --> B["Cognito User Pool"]
    B --> C["Access Token"]
    C --> D["API Gateway or FastAPI"]
    D --> E["JWT Validation"]
    E --> F["Scope and Group Checks"]
    F --> G["Business Authorization"]
    G --> H["Database and Services"]
```

Authorization should consider more than whether a token is valid.

For example, an authenticated user may still lack permission to access another customer's order.

Backend authorization should evaluate:

- User identity.
- Tenant membership.
- Resource ownership.
- Roles and permissions.
- OAuth scopes.
- Account status.
- Business rules.

### API Gateway Integration

API Gateway can use a Cognito User Pool authorizer for supported API Gateway REST API configurations.

For HTTP APIs, JWT authorizers can validate tokens issued by Cognito or other compatible identity providers.

The API configuration should validate the expected issuer and audience or client identity according to the API type and token configuration.

### FastAPI Integration

A FastAPI backend can validate Cognito JWTs using the User Pool's JSON Web Key Set (JWKS).

The backend must verify:

- Signature.
- Allowed signing algorithm.
- Issuer.
- Expiration.
- Token use.
- Expected app client or audience, depending on token type.
- Required scopes or claims.

Example:

```python
import time
from functools import lru_cache

import jwt
import requests
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from jwt import PyJWKClient

REGION = "ap-south-1"
USER_POOL_ID = "ap-south-1_example"
APP_CLIENT_ID = "exampleclientid"

ISSUER = (
    f"https://cognito-idp.{REGION}.amazonaws.com/{USER_POOL_ID}"
)

JWKS_URL = f"{ISSUER}/.well-known/jwks.json"

security = HTTPBearer()


@lru_cache(maxsize=1)
def get_jwk_client() -> PyJWKClient:
    return PyJWKClient(JWKS_URL, cache_keys=True)


def verify_access_token(token: str) -> dict:
    try:
        signing_key = get_jwk_client().get_signing_key_from_jwt(token)

        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            issuer=ISSUER,
            options={
                "require": ["exp", "iat", "iss", "sub", "token_use"],
            },
            leeway=30,
        )

        if claims.get("token_use") != "access":
            raise jwt.InvalidTokenError("Expected an access token")

        if claims.get("client_id") != APP_CLIENT_ID:
            raise jwt.InvalidTokenError("Unexpected Cognito app client")

        return claims

    except (jwt.PyJWTError, requests.RequestException) as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication token",
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc


def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
) -> dict:
    return verify_access_token(credentials.credentials)
```

Dependencies:

```bash
pip install fastapi uvicorn pyjwt[crypto] requests
```

This example validates access tokens for a configured User Pool and app client.

Production implementations should additionally:

- Configure appropriate HTTP timeouts and resilient JWKS retrieval.
- Cache signing keys safely and support key rotation.
- Avoid fetching JWKS for every request.
- Validate required scopes for protected operations.
- Apply tenant and resource-level authorization.
- Monitor authentication failures.
- Avoid exposing detailed token validation errors to clients.

For an access token, validate `client_id` and relevant scopes. Do not assume the ID token's `aud` validation rules apply identically to access tokens.

## Cognito and AWS Identity Pools

Identity Pools exchange supported identity tokens for temporary AWS credentials.

The general flow is:

1. A user authenticates with a User Pool or external identity provider.
2. The client receives an identity token.
3. The client sends the token to the Identity Pool.
4. The Identity Pool maps the identity to an IAM role.
5. AWS STS provides temporary credentials.
6. The client uses those credentials to access permitted AWS resources.

```mermaid
sequenceDiagram
    participant Client
    participant UserPool as Cognito User Pool
    participant IdentityPool as Cognito Identity Pool
    participant STS as AWS STS
    participant S3 as Amazon S3

    Client->>UserPool: Authenticate
    UserPool-->>Client: ID token
    Client->>IdentityPool: Exchange identity token
    IdentityPool->>STS: Assume configured IAM role
    STS-->>Client: Temporary AWS credentials
    Client->>S3: Authorized S3 request
    S3-->>Client: Resource response
```

Temporary credentials reduce the need to proxy every AWS resource operation through a backend.

However, client-side AWS access must be tightly controlled.

Use IAM roles with narrowly scoped permissions and, where appropriate, identity-based restrictions such as tenant or user prefixes.

## Cognito User Lifecycle

A User Pool manages several stages of a user's lifecycle.

Typical states and transitions include:

- Registration.
- Confirmation.
- Authentication.
- Password reset.
- Account attribute updates.
- Account disablement.
- Account deletion.

A common registration workflow is:

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> ConfirmationPending
    ConfirmationPending --> Confirmed
    Confirmed --> Active
    Active --> PasswordReset
    PasswordReset --> Active
    Active --> Disabled
    Disabled --> Active
    Active --> Deleted
    Deleted --> [*]
```

Actual Cognito user statuses and transitions depend on the authentication flow and administrative operations.

Applications should maintain their own business account lifecycle when it differs from Cognito's user status.

For example, disabling a customer account in a business system should prevent protected business operations even if the Cognito user can still authenticate.

## Lambda Triggers

Cognito supports Lambda triggers that execute custom logic at specific points in authentication and user management workflows.

Common trigger categories include:

| Trigger | Purpose |
|---|---|
| Pre sign-up | Validate or customize registration behavior. |
| Post confirmation | Execute logic after user confirmation. |
| Pre authentication | Apply checks before authentication. |
| Post authentication | Execute logic after successful authentication. |
| Pre token generation | Customize supported token claims and scopes. |
| Custom message | Customize verification and authentication messages. |
| Custom authentication challenge | Implement custom challenge flows. |

Example use cases:

- Synchronizing a new user to an application database.
- Applying tenant metadata to token claims.
- Customizing verification messages.
- Enforcing additional authentication requirements.
- Integrating with existing identity systems.

### Trigger Design Considerations

Lambda triggers execute as part of Cognito workflows and can affect authentication latency and availability.

Production guidance:

- Keep trigger execution fast.
- Use strict timeouts.
- Avoid unnecessary synchronous external API calls.
- Make operations idempotent.
- Handle transient downstream failures deliberately.
- Avoid relying on triggers as the only enforcement layer for business authorization.
- Monitor trigger errors and latency.

A failed trigger can prevent or disrupt the associated Cognito operation, depending on trigger type and configuration.

## Security Best Practices

Cognito is a security-sensitive infrastructure component. Its configuration should be reviewed as part of the application's threat model.

### Authentication Security

- Enforce strong password policies where passwords are used.
- Enable MFA for privileged accounts.
- Prefer Authorization Code with PKCE for public clients.
- Avoid implicit OAuth flows.
- Restrict enabled authentication flows.
- Configure appropriate token lifetimes.
- Use refresh token rotation where appropriate.
- Implement secure account recovery.

### Token Security

- Validate JWT signatures using trusted Cognito JWKS.
- Validate issuer and expiration.
- Verify token type.
- Validate app client identity or audience as appropriate.
- Enforce scopes and resource-level permissions.
- Never trust decoded JWT claims without signature verification.
- Avoid storing tokens in insecure browser storage.
- Never log access or refresh tokens.

### Application Security

- Keep business authorization in trusted backend services.
- Prevent users from modifying privileged identity attributes.
- Validate tenant membership and resource ownership.
- Use rate limiting and abuse detection.
- Protect administrative APIs.
- Define account disablement and revocation procedures.

### Identity Pool Security

- Use narrowly scoped IAM roles.
- Avoid broad S3 or DynamoDB access.
- Restrict unauthenticated identities unless explicitly required.
- Apply conditions to user-specific resource access.
- Monitor credential usage through AWS logging and audit services.

## Monitoring and Operations

Cognito authentication should be observable independently from application request processing.

Important monitoring areas include:

| Area | Signals |
|---|---|
| Authentication | Sign-in failures, successful sign-ins, authentication volume. |
| Registration | Sign-up failures, confirmation failures. |
| MFA | Challenge failures and completion rates. |
| Lambda triggers | Invocation errors, throttles, duration. |
| API authorization | Invalid tokens, missing scopes, forbidden requests. |
| Account security | Suspicious authentication activity and compromised-account indicators. |
| Service health | Cognito service events and relevant AWS Health notifications. |

Use Amazon CloudWatch metrics and logs where available, CloudTrail for supported management and audit events, and application-level telemetry for authentication outcomes.

Avoid logging passwords, verification codes, authorization headers, or raw tokens.

## Availability and Scalability

Cognito is a managed AWS service, but application architecture still needs to account for service limits, regional dependencies, and downstream systems.

Consider:

- Cognito service quotas and request throttling.
- Authentication bursts during application launches or campaigns.
- Lambda trigger concurrency and downstream capacity.
- External identity provider availability.
- JWKS caching and key rotation.
- Backend database load during login and profile synchronization.
- Regional recovery requirements.

Do not make every API request depend on a synchronous call to Cognito for user profile retrieval.

Validate JWTs locally using cached public signing keys. Fetch keys from the trusted JWKS endpoint when needed and support key rotation.

For business permissions that change frequently, use an authoritative backend authorization store rather than relying entirely on long-lived token claims.

## Cost Considerations

Cognito pricing depends on the selected capabilities, authentication volume, feature configuration, and applicable service pricing model.

Evaluate:

- Monthly active users.
- Authentication request volume.
- MFA delivery costs.
- SMS and email delivery charges.
- Advanced security features.
- Lambda trigger execution.
- External identity provider costs.
- Downstream database and API usage.

Review current AWS pricing before selecting an architecture or estimating production costs.

## Cognito vs Custom Authentication

| Area | Amazon Cognito | Custom Authentication |
|---|---|---|
| User directory | Managed | Must be implemented |
| Password storage | Managed by Cognito | Must be designed and secured |
| MFA | Built-in capabilities | Must be integrated |
| JWT issuance | Managed | Must be implemented |
| Federation | Built-in provider integration | Requires additional integration |
| Operational responsibility | Lower for identity infrastructure | Higher |
| Customization | Controlled by Cognito capabilities and extension points | Full implementation control |
| AWS integration | Native | Requires integration |
| Vendor dependency | AWS Cognito | Depends on selected architecture |

Custom authentication may be appropriate when requirements cannot be met by Cognito or when an organization has an established identity platform.

However, implementing authentication independently introduces substantial security, compliance, and operational responsibilities.

## Common Mistakes and Production Pitfalls

| Mistake | Why It Is Dangerous | Recommended Practice |
|---|---|---|
| Using ID tokens for API authorization | ID tokens represent identity, not API authorization grants. | Validate access tokens for protected APIs. |
| Decoding JWTs without verifying signatures | Attackers can manipulate unverified claims. | Validate signatures using trusted JWKS. |
| Skipping issuer validation | Tokens from an unintended issuer may be accepted. | Validate the exact User Pool issuer. |
| Ignoring token type | ID and access tokens have different semantics. | Validate `token_use`. |
| Embedding client secrets in frontend code | Public clients cannot protect embedded secrets. | Use public clients with PKCE. |
| Treating Cognito groups as complete authorization | Group membership may not represent resource ownership or tenant permissions. | Enforce business authorization in the backend. |
| Giving Identity Pools broad IAM roles | Client applications may gain excessive AWS access. | Apply least-privilege IAM policies. |
| Storing refresh tokens insecurely | Token theft can enable persistent account access. | Use secure platform-specific token storage. |
| Fetching JWKS for every API request | Adds latency and unnecessary external dependencies. | Cache signing keys and support rotation. |
| Performing slow operations in Lambda triggers | Authentication becomes slower and more failure-prone. | Keep triggers lightweight and resilient. |
| Assuming logout immediately invalidates every issued JWT | Existing self-contained access tokens can remain valid until expiration unless additional enforcement is used. | Use short token lifetimes and appropriate revocation or session controls. |
| Trusting mutable custom attributes for critical permissions | Users or untrusted workflows may influence authorization data. | Maintain authoritative permissions in trusted backend systems. |

## Key Takeaways

- Amazon Cognito User Pools manage application users and authentication, while Identity Pools provide temporary AWS credentials.
- Cognito issues ID, access, and refresh tokens; backend APIs should validate access tokens for authorization.
- JWT validation requires signature, issuer, expiration, token-use, and appropriate client or scope checks.
- Authentication and business authorization are separate responsibilities; tenant membership, resource ownership, and permissions must be enforced by trusted backend services.
- Production Cognito deployments require secure token handling, least-privilege IAM, MFA strategy, monitoring, and reliable account lifecycle management.