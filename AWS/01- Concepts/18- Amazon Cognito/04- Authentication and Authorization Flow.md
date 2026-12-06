# 04- Authentication and Authorization Flow

## Overview

Amazon Cognito provides managed identity capabilities for applications that need user authentication, token issuance, federation, and controlled access to AWS resources.

A production authentication architecture must distinguish between **authentication** and **authorization**:

- **Authentication** establishes who the user is.
- **Authorization** determines what the authenticated user is allowed to do.

Cognito User Pools primarily handle authentication. They authenticate users and issue JSON Web Tokens (JWTs) containing identity and authorization-related claims.

Cognito Identity Pools can exchange supported identity-provider tokens for temporary AWS credentials. Those credentials provide access to AWS services according to IAM policies.

Cognito does not replace application-level authorization. A backend must still enforce business permissions, resource ownership, tenant isolation, and operational policies.

This document covers the complete authentication and authorization lifecycle, including OAuth 2.0, OpenID Connect, JWT validation, IAM integration, backend enforcement, and production security.

## Authentication Architecture

A common architecture uses a Cognito User Pool for authentication and a backend API for authorization.

```mermaid
flowchart TD
    A[Web or Mobile Client] --> B[Amazon Cognito User Pool]
    B --> C[Authentication]
    C --> D[JWT Tokens]
    D --> E[Backend API]
    E --> F[JWT Validation]
    F --> G[Application Authorization]
    G --> H[PostgreSQL / Redis]
    G --> I[Business Logic]
    I --> J[AWS Services]

    D --> K[Amazon Cognito Identity Pool]
    K --> L[STS Temporary Credentials]
    L --> M[Direct AWS Resource Access]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Cognito User Pool | User authentication and JWT issuance |
| Identity provider | Authenticates users using credentials or federation |
| OAuth 2.0 | Defines delegated authorization flows |
| OpenID Connect | Adds authentication and identity claims to OAuth 2.0 |
| JWT | Carries signed identity and authorization-related claims |
| Backend API | Validates tokens and enforces business authorization |
| IAM | Controls access to AWS resources |
| Identity Pool | Exchanges supported identities for temporary AWS credentials |
| PostgreSQL | Stores application users, roles, memberships, and ownership data |
| Redis | Supports session-related caching, rate limiting, or revocation state |

The separation is important because a valid token does not automatically imply permission to access every application resource.

## Authentication and Authorization

### Authentication

Authentication verifies a user's identity.

Typical authentication methods include:

- Username and password.
- Email or phone-based authentication.
- Multi-factor authentication.
- Social identity providers.
- Enterprise federation using SAML or OIDC.
- Custom authentication challenges.

Cognito User Pools handle the authentication workflow and issue tokens after successful authentication.

### Authorization

Authorization determines whether a user can perform a specific operation.

For example, an authenticated user might be allowed to:

- Read their own profile.
- Update their own preferences.
- Upload documents to their own storage prefix.
- View resources belonging to their organization.

The same user might not be allowed to:

- Delete another user's account.
- Access another tenant's documents.
- Change organization-wide security settings.
- Perform administrative operations.

Authorization is usually enforced through a combination of:

- OAuth scopes.
- Token claims.
- Application roles.
- Resource ownership.
- Tenant membership.
- Backend policy checks.
- IAM policies for AWS resource access.

### Authentication versus authorization

| Aspect | Authentication | Authorization |
|---|---|---|
| Main question | Who are you? | What can you do? |
| Typical responsibility | Cognito User Pool | Backend and IAM |
| Input | Credentials or identity-provider assertion | Identity, claims, policies, resource context |
| Output | Authenticated identity and tokens | Allow or deny decision |
| Example | User successfully signs in | User can update their own profile |
| Failure | Invalid credentials | Insufficient permissions |

A production backend should never treat successful authentication as sufficient authorization.

## Cognito User Pool Authentication Flow

A User Pool can authenticate users directly or delegate authentication to external identity providers.

### Password-based authentication

A typical authentication flow is:

1. The client submits authentication information.
2. Cognito validates the credentials.
3. Cognito evaluates configured security requirements such as MFA.
4. Cognito completes the authentication challenge.
5. Cognito issues tokens.
6. The client stores tokens securely.
7. The client sends an access token to protected APIs.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as Cognito User Pool
    participant API as Backend API

    Client->>Cognito: Initiate authentication
    Cognito->>Cognito: Validate credentials
    Cognito->>Client: MFA or challenge if required
    Client->>Cognito: Complete challenge
    Cognito-->>Client: ID, access, refresh tokens
    Client->>API: Authorization: Bearer access_token
    API->>API: Validate JWT
    API->>API: Evaluate authorization
    API-->>Client: Protected resource response
```

The exact API sequence depends on the selected authentication flow and whether the application uses Cognito's managed login experience.

### Authentication APIs

Common Cognito User Pool APIs include:

| API | Purpose |
|---|---|
| `SignUp` | Registers a new user |
| `ConfirmSignUp` | Confirms registration |
| `InitiateAuth` | Starts an authentication flow |
| `RespondToAuthChallenge` | Responds to authentication challenges |
| `AdminInitiateAuth` | Starts an administrator-initiated authentication flow |
| `GetUser` | Retrieves information about the authenticated user |
| `GlobalSignOut` | Signs out the user's sessions across devices |
| `RevokeToken` | Revokes a refresh token |
| `ForgotPassword` | Starts password recovery |
| `ConfirmForgotPassword` | Completes password recovery |

Use the API appropriate to the client type and authentication architecture. Administrative APIs require AWS credentials and should remain server-side.

## OAuth 2.0 and OpenID Connect

Cognito supports OAuth 2.0 and OpenID Connect through User Pool app clients and managed login.

Understanding their distinction is essential when designing authentication flows.

### OAuth 2.0

OAuth 2.0 is an authorization framework.

It allows a client application to obtain access tokens representing delegated access to protected resources.

For example, a client may obtain a token with permission to read a user's profile.

OAuth 2.0 itself does not define a standard authentication protocol.

### OpenID Connect

OpenID Connect extends OAuth 2.0 with an identity layer.

It introduces:

- ID tokens.
- Standard identity claims.
- Authentication-related protocol behavior.
- Discovery metadata.
- JWKS-based public key distribution.

Cognito uses OIDC-compatible tokens and endpoints for User Pool authentication.

### Token responsibilities

| Token | Purpose | Typical consumer |
|---|---|---|
| ID token | Represents authenticated user identity | Client application |
| Access token | Authorizes access to protected APIs | Backend API or resource server |
| Refresh token | Obtains replacement tokens | Client or authentication SDK |

Do not use an ID token as a general-purpose API access token.

The access token is the appropriate token for authorizing protected API requests.

### Authorization Code flow with PKCE

Authorization Code with Proof Key for Code Exchange (PKCE) is the recommended flow for public clients such as:

- Single-page applications.
- Mobile applications.
- Desktop applications that cannot safely protect a client secret.

PKCE protects the authorization code exchange against interception by requiring a verifier associated with the original authorization request.

The flow uses:

- A cryptographically random code verifier.
- A derived code challenge.
- An authorization code.
- A token exchange that includes the original verifier.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant API

    Client->>Client: Generate code verifier and challenge
    Client->>Cognito: Authorization request with challenge
    Cognito->>Client: Authenticate user
    Cognito-->>Client: Authorization code
    Client->>Cognito: Exchange code with verifier
    Cognito-->>Client: ID, access, refresh tokens
    Client->>API: Access token
    API->>API: Validate access token
    API-->>Client: Protected response
```

The client must use a secure random generator and follow the selected SDK's PKCE implementation.

### OAuth flow comparison

| Flow | Typical use | Recommendation |
|---|---|---|
| Authorization Code with PKCE | Browser and mobile public clients | Preferred |
| Authorization Code | Confidential server-side clients | Appropriate when the client secret is securely protected |
| Client Credentials | Machine-to-machine access | Use for service-to-service authorization where supported |
| Implicit | Legacy browser applications | Avoid for new implementations |
| Resource Owner Password Credentials | Direct username/password exchange by the client | Avoid for new architectures |

For browser and mobile applications, use Authorization Code with PKCE rather than embedding a client secret.

For machine-to-machine access, use a dedicated confidential app client and the Client Credentials grant where supported. This flow does not represent an end-user login and should be separated from user authentication.

## Cognito JWT Structure

Cognito issues signed JWTs after successful authentication.

A JWT consists of three Base64URL-encoded sections:

```text
header.payload.signature
```

### JWT header

The header contains signing metadata.

Example:

```json
{
  "alg": "RS256",
  "kid": "example-key-id"
}
```

- `alg` identifies the signing algorithm.
- `kid` identifies the public key used to verify the signature.

### JWT payload

The payload contains claims.

Example access token payload:

```json
{
  "sub": "user-subject-id",
  "iss": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_example",
  "client_id": "example-client-id",
  "token_use": "access",
  "scope": "openid profile api/read",
  "auth_time": 1796400000,
  "iat": 1796400000,
  "exp": 1796403600,
  "jti": "example-token-id",
  "username": "example-user"
}
```

This payload is illustrative.

### Important JWT claims

| Claim | Meaning |
|---|---|
| `sub` | User subject identifier |
| `iss` | Token issuer |
| `exp` | Token expiration time |
| `iat` | Token issuance time |
| `auth_time` | Time of authentication |
| `token_use` | Token type: `id` or `access` |
| `client_id` | App client identifier in an access token |
| `aud` | Audience, commonly present in an ID token |
| `scope` | OAuth scopes in an access token |
| `cognito:groups` | User Pool group membership when configured |
| `jti` | JWT identifier |
| `kid` | Signing key identifier in the JWT header |

A JWT is signed, not encrypted. Anyone who obtains it can decode its header and payload.

Never place passwords, API secrets, private keys, or sensitive personal information in JWT claims.

### ID token versus access token claims

| Claim | ID token | Access token |
|---|---|---|
| `token_use` | `id` | `access` |
| `aud` | App client ID | Not generally the primary client identifier |
| `client_id` | Not the normal ID token client identifier | App client ID |
| `scope` | Not the normal API authorization claim | OAuth scopes |
| `cognito:groups` | May be present | May be present |
| Primary purpose | Identity information | API authorization |

JWT validation must account for these differences.

## JWT Signature Validation

A backend must validate JWT signatures before trusting claims.

Decoding a JWT is not validation.

A secure validation process should verify:

1. The JWT signature.
2. The expected issuer.
3. The expiration time.
4. The expected token type.
5. The expected app client.
6. Required scopes or authorization claims.
7. Any application-specific authorization requirements.

Cognito User Pool tokens are signed using RS256.

### JWKS endpoint

Cognito exposes public signing keys through a JSON Web Key Set endpoint:

```text
https://cognito-idp.<region>.amazonaws.com/<user_pool_id>/.well-known/jwks.json
```

The issuer URL is:

```text
https://cognito-idp.<region>.amazonaws.com/<user_pool_id>
```

The backend retrieves the public key matching the JWT's `kid` and verifies the signature.

### Python implementation

Install dependencies:

```bash
pip install PyJWT cryptography
```

Example FastAPI-compatible validation service:

```python
import os
from functools import lru_cache

import jwt
from jwt import PyJWKClient


AWS_REGION = os.environ["AWS_REGION"]
USER_POOL_ID = os.environ["COGNITO_USER_POOL_ID"]
APP_CLIENT_ID = os.environ["COGNITO_APP_CLIENT_ID"]

ISSUER = (
    f"https://cognito-idp.{AWS_REGION}.amazonaws.com/"
    f"{USER_POOL_ID}"
)

JWKS_URL = f"{ISSUER}/.well-known/jwks.json"


@lru_cache(maxsize=1)
def get_jwks_client() -> PyJWKClient:
    return PyJWKClient(
        JWKS_URL,
        cache_keys=True,
        cache_jwk_set=True,
        lifespan=3600,
        timeout=5,
    )


def validate_access_token(token: str) -> dict:
    signing_key = get_jwks_client().get_signing_key_from_jwt(token)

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
        raise jwt.InvalidTokenError("Unexpected app client")

    return claims
```

This example validates an access token for a single app client.

Production implementations should also:

- Handle network and JWKS retrieval errors.
- Apply request timeouts.
- Monitor key retrieval failures.
- Support signing-key rotation.
- Avoid fetching JWKS on every request.
- Validate required scopes for each endpoint.
- Keep issuer and app client configuration environment-specific.

If multiple app clients or resource servers are supported, validate the appropriate client and audience rules for each trust boundary.

### JWKS caching and key rotation

Cognito can rotate signing keys.

A backend should not permanently pin one public key. It should use the `kid` from the JWT header to select the corresponding public key from the JWKS.

A robust implementation:

- Caches the JWKS.
- Refreshes keys periodically.
- Refreshes the key set when an unknown `kid` is encountered.
- Rejects tokens when no trusted key can be found.
- Does not accept an untrusted key supplied by the token itself.

This avoids unnecessary network requests while supporting signing-key rotation.

## Backend Authorization Model

JWT claims provide identity and token-related information, but they should not contain every application permission.

A backend authorization model commonly combines:

- User identity.
- Application roles.
- OAuth scopes.
- Resource ownership.
- Tenant membership.
- Contextual policy checks.

### Role-based access control

Role-based access control (RBAC) assigns permissions to roles.

Example:

| Role | Permissions |
|---|---|
| User | Read and update own profile |
| Support | Read permitted customer records |
| Manager | Approve assigned business operations |
| Administrator | Manage application configuration |

Cognito User Pool groups can represent broad application roles.

A group claim such as `cognito:groups` can be used as an authorization input, but the backend must validate the token and interpret the claim according to application policy.

Avoid creating a separate group for every resource or customer.

### Scope-based authorization

OAuth scopes represent delegated permissions.

Example:

```text
api/read
api/write
documents/read
documents/upload
```

An access token might contain:

```json
{
  "scope": "openid profile api/read documents/read"
}
```

The backend can require specific scopes for API operations.

For example:

| Endpoint | Required scope |
|---|---|
| `GET /api/profile` | `api/read` |
| `PATCH /api/profile` | `api/write` |
| `GET /api/documents` | `documents/read` |
| `POST /api/documents` | `documents/upload` |

Scopes should describe API-level capabilities, not replace object-level authorization.

### Resource-based authorization

Resource-based authorization checks whether the authenticated user can access a specific resource.

For example:

```python
def can_access_document(user_id: str, document) -> bool:
    return document.owner_id == user_id
```

A more complete application may also check tenant membership, sharing rules, document status, and administrative permissions.

Do not rely only on a role claim when the operation depends on ownership.

## Django REST Framework Integration

Django REST Framework can validate Cognito access tokens through a custom authentication class.

The authentication class should establish the identity. Permission classes should enforce application-specific authorization.

### Authentication class

```python
from dataclasses import dataclass

import jwt
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed


@dataclass(frozen=True)
class CognitoPrincipal:
    user_id: str
    claims: dict


class CognitoAuthentication(BaseAuthentication):
    def authenticate(self, request):
        authorization = request.headers.get("Authorization")

        if not authorization:
            return None

        scheme, separator, token = authorization.partition(" ")

        if not separator or scheme.lower() != "bearer" or not token:
            raise AuthenticationFailed("Invalid authorization header")

        try:
            claims = validate_access_token(token)
        except jwt.PyJWTError as exc:
            raise AuthenticationFailed("Invalid access token") from exc

        principal = CognitoPrincipal(
            user_id=claims["sub"],
            claims=claims,
        )

        return principal, claims

    def authenticate_header(self, request):
        return "Bearer"
```

Register the authentication class:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "myapp.authentication.CognitoAuthentication",
    ],
}
```

The example assumes `validate_access_token` is provided by the shared token-validation module.

### Permission class

```python
from rest_framework.permissions import BasePermission


class HasDocumentReadScope(BasePermission):
    message = "The documents/read scope is required."

    def has_permission(self, request, view):
        claims = request.auth or {}
        scopes = set(claims.get("scope", "").split())

        return "documents/read" in scopes
```

Use it on an endpoint:

```python
from rest_framework.views import APIView
from rest_framework.response import Response


class DocumentListView(APIView):
    permission_classes = [HasDocumentReadScope]

    def get(self, request):
        documents = Document.objects.filter(
            owner_id=request.user.user_id
        )

        return Response(
            DocumentSerializer(documents, many=True).data
        )
```

In a complete DRF application, configure a consistent principal abstraction and use object-level permission checks where required.

The example demonstrates the separation between authentication, scope authorization, and ownership filtering.

## FastAPI Integration

FastAPI supports reusable dependencies for authentication and authorization.

A token-validation dependency can be shared across routes.

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer


bearer_scheme = HTTPBearer(auto_error=False)


def get_current_claims(
    credentials: HTTPAuthorizationCredentials | None = Depends(
        bearer_scheme
    ),
) -> dict:
    if credentials is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Authentication required",
            headers={"WWW-Authenticate": "Bearer"},
        )

    try:
        return validate_access_token(credentials.credentials)
    except jwt.PyJWTError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid access token",
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc


def require_scope(required_scope: str):
    def dependency(claims: dict = Depends(get_current_claims)):
        scopes = set(claims.get("scope", "").split())

        if required_scope not in scopes:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )

        return claims

    return dependency
```

Use the dependency:

```python
from fastapi import APIRouter, Depends

router = APIRouter()


@router.get("/documents")
def list_documents(
    claims: dict = Depends(require_scope("documents/read")),
):
    user_id = claims["sub"]

    return {
        "user_id": user_id,
        "documents": [],
    }
```

The route still needs database-level ownership and tenant checks before returning real document data.

### HTTP status conventions

| Status | Meaning | Typical situation |
|---|---|---|
| `401 Unauthorized` | Authentication is missing or invalid | Missing, expired, or invalid token |
| `403 Forbidden` | Authentication succeeded but access is denied | Missing scope or insufficient permissions |
| `404 Not Found` | Resource does not exist or is intentionally concealed | Object-level access policy |
| `429 Too Many Requests` | Request rate limit exceeded | Abuse protection or quota enforcement |

Use `401` for invalid authentication and `403` for authenticated users who lack permission.

Some systems intentionally return `404` for resources that the caller must not discover.

## Token Refresh and Session Management

Access tokens are short-lived credentials used to access protected APIs.

Refresh tokens allow a client to obtain new tokens without requiring the user to authenticate again, subject to the configured session and revocation rules.

### Refresh lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant API

    Client->>Cognito: Authenticate
    Cognito-->>Client: Access, ID, refresh tokens
    Client->>API: Access token
    API-->>Client: Protected response
    Note over Client: Access token expires
    Client->>Cognito: Refresh token request
    Cognito-->>Client: New access and ID tokens
    Client->>API: New access token
    API-->>Client: Protected response
```

### Token expiration

Token lifetimes should be configured according to security and usability requirements.

| Token | Lifecycle consideration |
|---|---|
| Access token | Short lifetime limits exposure |
| ID token | Used for identity information and client-side session context |
| Refresh token | Longer lifetime; must be protected carefully |

Do not assume that refreshing a token extends every existing token or session automatically.

### Refresh token rotation

Where supported and enabled, refresh token rotation can issue a replacement refresh token when the current one is used.

Applications must handle the replacement token correctly.

Important considerations:

- Store the latest refresh token securely.
- Handle concurrent refresh requests.
- Prevent multiple requests from using the same refresh token unexpectedly.
- Implement a controlled reauthentication path.
- Avoid logging refresh tokens.

### Secure token storage

For browser applications:

- Prefer secure, HttpOnly, Secure, SameSite cookies when using a backend-for-frontend architecture.
- If tokens are managed directly by a browser client, understand the XSS exposure of JavaScript-accessible storage.
- Apply a strong Content Security Policy.
- Avoid placing tokens in URLs.
- Protect state-changing requests against CSRF where cookie-based authentication is used.

For mobile applications:

- Use platform-provided secure storage.
- Avoid storing refresh tokens in ordinary application preferences.
- Use supported authentication SDKs.
- Protect application logs and diagnostic reports.

## Logout and Token Revocation

Logout is not a single operation. It can involve several different session and token states.

### Client logout

Client logout removes locally stored authentication state and prevents the application from using its current session.

This is necessary but does not necessarily invalidate every token already issued.

### Cognito logout

Cognito provides mechanisms such as:

- `GlobalSignOut`.
- `AdminUserGlobalSignOut`.
- `RevokeToken`.
- Managed login logout endpoints.

These operations affect Cognito session or refresh-token behavior according to their semantics.

### Access token limitations

JWT access tokens are self-contained.

A backend that validates an access token locally can continue accepting it until expiration unless it performs additional checks.

Revoking a refresh token does not automatically guarantee that every already-issued access token will immediately fail local signature validation.

Disabling a user also does not automatically make every existing locally validated JWT unusable.

For sensitive applications, consider:

- Short access-token lifetimes.
- Backend session or account-status checks.
- A revocation or denylist mechanism where immediate invalidation is required.
- Reauthentication for sensitive operations.
- Event-driven updates to application session state.

A Redis-backed denylist can track selected revoked token identifiers until their expiration, but it introduces a distributed state dependency and must be designed for availability and consistency.

## Cognito Identity Pools and AWS Authorization

Identity Pools extend authentication into AWS resource authorization.

They exchange supported provider identities for temporary credentials through STS.

The resulting IAM role determines which AWS operations the client can perform.

### Authentication and AWS credential flow

```mermaid
sequenceDiagram
    participant Client
    participant UserPool
    participant IdentityPool
    participant STS
    participant S3

    Client->>UserPool: Authenticate
    UserPool-->>Client: User Pool token
    Client->>IdentityPool: GetId with provider token
    IdentityPool-->>Client: Identity ID
    Client->>IdentityPool: GetCredentialsForIdentity
    IdentityPool->>STS: AssumeRoleWithWebIdentity
    STS-->>IdentityPool: Temporary credentials
    IdentityPool-->>Client: AWS credentials
    Client->>S3: Signed request using SigV4
    S3-->>Client: Authorized response
```

### IAM authorization

IAM evaluates the assumed role's permissions and applicable resource policies.

For example, an authenticated user might be permitted to upload objects into an identity-specific prefix.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadOwnObjects",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::application-uploads/private/${cognito-identity.amazonaws.com:sub}/*"
    }
  ]
}
```

The Cognito Identity Pool identity subject in this policy context is not the same as the User Pool JWT `sub`.

Test the resolved principal value and effective resource permissions before production deployment.

### IAM authorization versus application authorization

| Requirement | Authorization layer |
|---|---|
| Upload to an allowed S3 prefix | IAM |
| Read a permitted S3 object | IAM and bucket policy |
| Update own profile | Backend application |
| Access a document owned by another user | Backend application |
| Access a tenant's business records | Backend application |
| Assume an AWS role | IAM trust policy and STS |
| Invoke an AWS API using temporary credentials | IAM and resource policies |

Do not use Identity Pool IAM permissions as a replacement for domain-level authorization.

## Machine-to-Machine Authentication

Not every authentication flow represents a human user.

Microservices and backend integrations often need to authenticate as applications.

Cognito User Pool app clients can support the OAuth 2.0 Client Credentials grant for supported resource-server scopes.

### Client Credentials flow

```mermaid
sequenceDiagram
    participant ServiceA
    participant Cognito
    participant ServiceB

    ServiceA->>Cognito: Client ID and client secret
    Cognito->>Cognito: Validate confidential app client
    Cognito-->>ServiceA: Access token
    ServiceA->>ServiceB: Authorization: Bearer access_token
    ServiceB->>ServiceB: Validate token and scopes
    ServiceB-->>ServiceA: Authorized response
```

Use this flow when one service needs to call another service without acting on behalf of a human user.

### Security requirements

- Use a confidential app client.
- Store the client secret in a managed secret store.
- Rotate secrets according to organizational policy.
- Request only required scopes.
- Use short-lived access tokens.
- Validate the expected client and scopes at the receiving service.
- Do not use client credentials for browser or mobile applications.

For workloads running on AWS, use IAM roles for AWS service access rather than static AWS credentials or unnecessary OAuth exchanges.

## Multi-Tenant Authorization

Multi-tenant authorization requires explicit tenant isolation.

A valid Cognito token identifies an authenticated principal, but it does not prove that the principal belongs to the tenant referenced by an API request.

### Recommended data model

A typical application may maintain:

```text
users
  ├── id
  ├── cognito_sub
  └── status

tenants
  ├── id
  └── name

tenant_memberships
  ├── user_id
  ├── tenant_id
  └── role

documents
  ├── id
  ├── tenant_id
  ├── owner_id
  └── storage_key
```

The backend should:

1. Validate the Cognito access token.
2. Resolve the application user using the stable User Pool `sub`.
3. Load the user's tenant membership.
4. Verify the requested tenant is accessible.
5. Apply role and resource-level authorization.
6. Execute the operation using tenant-scoped database queries.

### Example tenant check

```python
def get_authorized_document(
    *,
    user_id: str,
    tenant_id: str,
    document_id: str,
):
    return Document.objects.get(
        id=document_id,
        tenant_id=tenant_id,
        owner_id=user_id,
    )
```

This example enforces ownership. A production implementation may also allow access through tenant roles, explicit sharing, or delegated permissions.

Avoid trusting a tenant ID directly from a request header or URL without validating membership.

### Database isolation

For PostgreSQL-backed applications, tenant filtering should be consistently applied.

Possible strategies include:

- Explicit tenant filters in repository or service methods.
- PostgreSQL row-level security.
- Separate schemas for selected isolation requirements.
- Separate databases or AWS accounts for stronger isolation boundaries.

If using PostgreSQL row-level security, set tenant context safely within the transaction and ensure connection pooling cannot leak session-level context between requests.

## API Gateway Authorization

AWS API Gateway can validate Cognito-issued tokens before forwarding requests to backend services.

### REST API Cognito User Pool authorizer

API Gateway REST APIs support Cognito User Pool authorizers.

The authorizer validates the token and can enforce configured OAuth scopes.

This reduces the need to duplicate basic token verification at every API entry point.

### HTTP API JWT authorizer

API Gateway HTTP APIs support JWT authorizers.

Configure:

- Issuer URL.
- Audience values.
- Route authorization scopes.

The JWT authorizer validates token signature and standard claims before allowing the request through.

### Authorization architecture

```mermaid
flowchart TD
    A[Client] --> B[API Gateway]
    B --> C[JWT or Cognito Authorizer]
    C --> D[Backend Lambda or Service]
    D --> E[Business Authorization]
    E --> F[Database]
    E --> G[AWS Services]
```

### Gateway authorization versus backend authorization

API Gateway authorization is useful for:

- Rejecting invalid tokens early.
- Enforcing route-level scopes.
- Centralizing authentication configuration.

The backend must still enforce:

- Resource ownership.
- Tenant isolation.
- Business rules.
- State-dependent permissions.
- Sensitive operation constraints.

A gateway authorizer does not know every domain-specific rule.

## Microservices Authorization

In a microservice architecture, authentication and authorization responsibilities must be consistent across service boundaries.

A common design uses a trusted API gateway or edge service for initial token validation, with downstream services enforcing their own authorization requirements.

### Architecture

```mermaid
flowchart TD
    A[Client] --> B[API Gateway]
    B --> C[Identity Validation]
    C --> D[User Service]
    C --> E[Document Service]
    C --> F[Order Service]

    D --> G[PostgreSQL]
    E --> H[S3]
    F --> I[PostgreSQL]

    E --> J[Internal Authorization]
    F --> K[Internal Authorization]
```

### Token propagation

When a service calls another service, it must use an intentional identity propagation strategy.

Common approaches include:

- Forwarding the original user access token when the downstream service is designed to validate it.
- Using service-to-service credentials for machine identities.
- Exchanging tokens through a trusted token-exchange architecture where supported.
- Passing a validated identity context over a strongly authenticated internal channel.

Do not blindly trust arbitrary identity headers such as:

```text
X-User-Id: 123
X-Role: admin
```

A client can forge these headers unless they are removed at the trust boundary and recreated by a trusted component.

For internal service communication, use authenticated channels such as TLS and workload identity. Do not assume that traffic is trusted merely because it originates inside a private network.

## Security Best Practices

### Token security

- Use Authorization Code with PKCE for public clients.
- Use confidential clients only where secrets can be protected.
- Validate JWT signatures and claims.
- Validate the expected issuer and token type.
- Enforce access-token scopes.
- Use appropriate token lifetimes.
- Protect refresh tokens.
- Never accept unsigned or incorrectly signed JWTs.
- Do not store secrets in JWT claims.

### Application authorization

- Keep application roles and memberships under trusted backend control.
- Validate resource ownership on every relevant request.
- Enforce tenant boundaries in database queries.
- Use least privilege for administrative operations.
- Revalidate permissions for high-risk state transitions.
- Avoid treating a group claim as complete resource authorization.

### Authentication hardening

- Enable MFA where appropriate.
- Configure password policies.
- Enable user-existence error protection where applicable.
- Apply account recovery controls.
- Configure secure app clients.
- Review external identity provider trust.
- Monitor suspicious authentication activity.

### Browser security

For browser-based applications:

- Use HTTPS everywhere.
- Apply a restrictive Content Security Policy.
- Protect against XSS.
- Use secure cookie attributes when using cookies.
- Apply CSRF protection for cookie-authenticated state-changing requests.
- Avoid storing long-lived tokens in JavaScript-accessible storage when a safer architecture is available.

### Rate limiting

Authentication endpoints and protected APIs should have rate limits.

Use:

- API Gateway throttling.
- AWS WAF where appropriate.
- Application-level rate limiting.
- Redis-backed distributed counters.
- Account recovery and MFA abuse protections.

Rate limits should distinguish between authentication failures, normal traffic, and legitimate high-volume API operations.

## Monitoring and Auditing

Authentication and authorization failures are operational and security signals.

### Monitoring areas

| Area | What to monitor |
|---|---|
| Authentication | Sign-in failures, challenge failures, unusual sign-in patterns |
| Token validation | Invalid signatures, expired tokens, unknown signing keys |
| Authorization | Missing scopes, denied roles, ownership failures |
| User lifecycle | Registration, confirmation, disablement, recovery |
| Federation | External provider errors and callback failures |
| IAM | Unexpected role assumptions and denied AWS operations |
| API traffic | Request volume, latency, throttling, error rates |

### CloudWatch and CloudTrail

Use Cognito and application monitoring capabilities together.

- Configure Cognito User Pool logging and threat-protection features as appropriate.
- Use CloudWatch for application logs, metrics, and alarms.
- Use CloudTrail to audit supported AWS API activity and configuration changes.
- Use API Gateway access logs for request-level operational visibility.
- Use structured application logs for authorization decisions.

### Security logging

Log:

- Correlation ID.
- Request ID.
- Application user identifier where appropriate.
- API route.
- Authorization outcome.
- Required scope.
- Failure category.
- Relevant AWS request identifiers.

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- Authorization headers.
- Client secrets.
- Temporary AWS secret keys or session tokens.

Avoid logging full JWT payloads unless there is a reviewed, explicit need and the data has been appropriately minimized.

## Reliability and Performance

Authentication is a critical dependency. Failures in token validation, JWKS retrieval, or provider connectivity can affect the entire API.

### Token validation performance

Signature validation is local once the public key is available.

Avoid retrieving JWKS for every API request.

Recommended behavior:

- Cache JWKS keys.
- Use bounded cache lifetimes.
- Refresh on unknown `kid`.
- Set network timeouts.
- Fail closed when signature verification cannot be established.
- Avoid excessive refresh requests during key rotation.
- Monitor cache misses and retrieval failures.

### Backend authorization performance

Authorization checks may involve database queries.

Optimize them without weakening correctness:

- Index `cognito_sub` and membership lookup columns.
- Use tenant-aware composite indexes where appropriate.
- Fetch required authorization context efficiently.
- Avoid repeated role lookups within the same request.
- Cache stable authorization metadata only when invalidation is well-defined.
- Recheck sensitive permissions when they may have changed.

Redis can cache selected authorization metadata, but stale cache entries can create security vulnerabilities.

### High availability

- Keep authentication and authorization dependencies observable.
- Use resilient JWKS retrieval and caching.
- Apply bounded retries to transient provider failures.
- Avoid making every API request depend on a remote Cognito call.
- Keep local backend authorization available when its required data is available.
- Define behavior for database or Redis outages.
- Avoid accepting unvalidated tokens as a fallback.

A fail-open authentication implementation can turn a dependency outage into a security incident.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is dangerous | Recommended approach |
|---|---|---|
| Using an ID token to authorize APIs | Identity tokens are not general-purpose API access tokens | Validate access tokens |
| Decoding JWTs without verifying signatures | Attackers can forge claims | Verify signatures with trusted JWKS keys |
| Accepting any valid Cognito token | A token from another app client or User Pool may be accepted | Validate issuer, client, and token type |
| Ignoring `token_use` | ID and access tokens can be confused | Require the expected token type |
| Treating groups as complete authorization | Group membership does not prove resource ownership | Apply backend resource checks |
| Trusting client-provided tenant IDs | Enables cross-tenant access | Verify tenant membership from trusted data |
| Fetching JWKS on every request | Adds latency and unnecessary network dependency | Cache public keys |
| Permanently pinning a signing key | Breaks when Cognito rotates keys | Support `kid` lookup and JWKS refresh |
| Using client secrets in browser code | Secrets are exposed to users | Use PKCE for public clients |
| Assuming logout instantly invalidates access tokens | Locally validated JWTs may remain valid until expiration | Use short TTLs and additional revocation controls |
| Forwarding arbitrary identity headers | Clients can forge identity context | Recreate trusted context at the boundary |
| Using Cognito groups for every object permission | Creates unmanageable role and group complexity | Use resource-based authorization |
| Caching permissions indefinitely | Revoked access may remain effective | Define cache expiry and invalidation |
| Treating IAM as business authorization | IAM does not understand all application rules | Enforce domain authorization in the backend |

## Testing Strategy

Authentication and authorization must be tested independently.

### Authentication tests

Verify:

- Valid access token is accepted.
- Expired token is rejected.
- Invalid signature is rejected.
- Wrong issuer is rejected.
- Wrong app client is rejected.
- ID token is rejected where an access token is required.
- Missing token returns `401`.
- Unknown signing key is handled safely.
- JWKS retrieval failure does not cause authentication bypass.

### Authorization tests

Verify:

- Valid token without the required scope receives `403`.
- User can access permitted resources.
- User cannot access another user's resources.
- User cannot access another tenant's resources.
- Non-administrators cannot perform administrative operations.
- Revoked or changed application membership is handled according to policy.
- Anonymous requests cannot access protected endpoints.

### Integration tests

A useful integration test matrix:

| Scenario | Expected result |
|---|---|
| User authenticates successfully | Cognito returns tokens |
| User submits invalid credentials | Authentication fails |
| User provides expired access token | API returns `401` |
| User provides ID token to protected API | API rejects token |
| User has valid token and required scope | API permits route access |
| User lacks required scope | API returns `403` |
| User accesses another tenant's document | Access denied |
| User refreshes a valid session | New tokens are issued |
| User signs out | Client session is cleared and Cognito session controls are applied |
| User attempts direct S3 access outside allowed prefix | AWS returns access denied |

Test authorization at the service and database layers, not only at the API gateway.

## Deployment and Configuration Best Practices

Use separate Cognito resources for development, staging, and production where practical.

Manage configuration through environment-specific infrastructure as code.

Example environment variables:

```bash
AWS_REGION=us-east-1
COGNITO_USER_POOL_ID=us-east-1_example
COGNITO_APP_CLIENT_ID=example-client-id
COGNITO_ISSUER=https://cognito-idp.us-east-1.amazonaws.com/us-east-1_example
```

### Deployment checklist

- [ ] User Pool and app clients are configured for the intended client types.
- [ ] Public clients use Authorization Code with PKCE.
- [ ] Confidential client secrets are stored securely.
- [ ] Access-token validation checks issuer, signature, expiration, and token type.
- [ ] App client validation is enforced.
- [ ] Required scopes are enforced at the API.
- [ ] Application roles and tenant memberships are backend-managed.
- [ ] Resource ownership is validated.
- [ ] Identity Pool guest access is disabled unless required.
- [ ] IAM trust policies restrict the correct Identity Pool.
- [ ] Temporary AWS permissions follow least privilege.
- [ ] Token refresh and logout behavior are tested.
- [ ] JWKS caching and key rotation are tested.
- [ ] Authentication and authorization failures are monitored.
- [ ] Sensitive tokens and credentials are excluded from logs.
- [ ] CI/CD validates infrastructure and security configuration.

## Interview Questions

### What is the difference between authentication and authorization?

Authentication verifies identity. Authorization evaluates whether that identity can perform a specific operation or access a resource.

### What is the difference between OAuth 2.0 and OpenID Connect?

OAuth 2.0 is an authorization framework for delegated access. OpenID Connect adds an identity layer on top of OAuth 2.0 and defines authentication-related behavior and ID tokens.

### Why should APIs use access tokens instead of ID tokens?

Access tokens are intended to authorize access to protected resources. ID tokens represent authentication information for the client application.

### How does a backend validate a Cognito JWT?

It retrieves trusted public keys from the User Pool JWKS endpoint, selects the key using `kid`, verifies the signature, validates the issuer and expiration, checks `token_use`, and enforces the expected app client and scopes.

### Why is JWT signature verification necessary?

JWT payloads are Base64URL encoded, not encrypted. Without signature verification, an attacker could construct a token containing forged claims.

### What happens when Cognito rotates its signing keys?

The JWT contains a `kid` identifying the signing key. The backend should refresh its cached JWKS when an unknown key is encountered and validate the token against the newly retrieved trusted key.

### What is the difference between RBAC and scope-based authorization?

RBAC assigns permissions to application roles. Scope-based authorization evaluates delegated API capabilities represented in an access token. Both can be used together.

### Are Cognito groups sufficient for multi-tenant authorization?

No. Groups can represent broad roles, but tenant membership and resource ownership must be validated using trusted application data.

### Does revoking a refresh token immediately invalidate an access token?

Not necessarily. A backend performing local JWT signature validation may continue accepting an already-issued access token until expiration unless it performs additional revocation or session checks.

### How should a microservice authenticate another microservice?

Use a dedicated service identity, such as a confidential OAuth client or AWS workload IAM role, depending on the resource being accessed. Do not rely on untrusted identity headers.

### How would you implement authorization in a Django or FastAPI backend?

Use a reusable authentication component to validate the access token, then enforce scopes, application roles, tenant membership, and resource ownership through permission classes, dependencies, or service-layer policy checks.

### When should Cognito Identity Pools be used?

Use Identity Pools when a client needs temporary AWS credentials for direct access to AWS resources. They are not required when all AWS operations are performed through a backend using its own IAM role.

## Key Takeaways

- Cognito User Pools authenticate users and issue JWTs; backend services must independently enforce application authorization.
- Validate access-token signatures, issuer, expiration, token type, app client, and required scopes before trusting claims.
- Combine scopes and broad roles with resource ownership and tenant-membership checks for fine-grained authorization.
- Use Authorization Code with PKCE for public clients, protect refresh tokens, and understand the limitations of JWT revocation.
- Use Identity Pools and IAM for controlled direct AWS access, while keeping backend workloads on their own IAM roles.