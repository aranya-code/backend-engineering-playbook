# 02- Cognito User Pools

## Overview

Amazon Cognito User Pools provide a managed user directory and authentication service for web, mobile, and backend applications.

A User Pool manages the application identity lifecycle, including:

- User registration and confirmation.
- Sign-in and authentication.
- Password policies and recovery.
- Multi-factor authentication (MFA).
- User attributes and account management.
- OAuth 2.0 and OpenID Connect (OIDC) integration.
- Federation with external identity providers.
- JWT issuance and token management.
- Custom authentication challenges.

A User Pool is responsible for establishing user identity. It does not automatically implement application-specific authorization such as tenant isolation, resource ownership, or business permissions.

A typical backend architecture uses Cognito for authentication and Django, FastAPI, API Gateway, or other backend services for authorization and business operations.

## User Pool Architecture

A User Pool contains users, groups, app clients, authentication configuration, and federation settings.

```mermaid
flowchart TD
    A["Web or Mobile Application"] --> B["Cognito User Pool"]

    B --> C["User Directory"]
    B --> D["Authentication Engine"]
    B --> E["App Clients"]
    B --> F["External Identity Providers"]
    B --> G["Lambda Triggers"]

    D --> H["Password and MFA Validation"]
    H --> I["JWT Token Issuance"]

    I --> J["Backend API"]
    J --> K["JWT Validation"]
    K --> L["Application Authorization"]
    L --> M["Business Services"]
```

### Core Components

| Component | Responsibility |
|---|---|
| User Directory | Stores user identities and attributes. |
| App Client | Defines how an application interacts with the User Pool. |
| Authentication Flow | Controls supported sign-in mechanisms. |
| MFA Configuration | Defines additional authentication requirements. |
| User Groups | Organizes users and can contribute group claims to tokens. |
| Identity Providers | Enables federation with external identity systems. |
| Lambda Triggers | Extends selected authentication and user lifecycle operations. |
| Hosted UI / Managed Login | Provides Cognito-managed authentication interfaces. |
| JWT Tokens | Carries identity and authorization-related claims. |

## Creating a User Pool

A User Pool can be created through the AWS Console, AWS CLI, CloudFormation, AWS CDK, or Terraform.

For production environments, manage User Pool configuration through Infrastructure as Code rather than relying exclusively on manual console changes.

### AWS CLI

Create a basic User Pool:

```bash
aws cognito-idp create-user-pool \
  --pool-name customer-identity-pool \
  --region ap-south-1 \
  --policies '{
    "PasswordPolicy": {
      "MinimumLength": 12,
      "RequireUppercase": true,
      "RequireLowercase": true,
      "RequireNumbers": true,
      "RequireSymbols": true,
      "TemporaryPasswordValidityDays": 7
    }
  }'
```

The response includes the User Pool ID.

A User Pool ID has a Region-prefixed format similar to:

```text
ap-south-1_AbCdEf123
```

Retrieve the pool configuration:

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id ap-south-1_AbCdEf123 \
  --region ap-south-1
```

List User Pools:

```bash
aws cognito-idp list-user-pools \
  --max-results 20 \
  --region ap-south-1
```

### Production Configuration Areas

Review these settings before enabling a User Pool for production:

- Sign-in identifiers and aliases.
- Password policy.
- MFA enforcement.
- Account recovery.
- Email and SMS delivery.
- App client authentication flows.
- OAuth configuration.
- Token validity.
- Advanced security settings.
- Lambda trigger configuration.
- User attribute permissions.
- Deletion protection and infrastructure lifecycle.

## User Registration

User registration creates a new identity in the User Pool.

A typical registration workflow is:

1. The client submits registration details.
2. Cognito validates the request and configured password policy.
3. Cognito creates the user in an unconfirmed state when confirmation is required.
4. Cognito sends a verification code or confirmation link.
5. The user confirms the account.
6. Cognito marks the account as confirmed.
7. The user can authenticate according to the configured sign-in and verification requirements.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as User Pool
    participant Email as Email or SMS Provider

    Client->>Cognito: SignUp
    Cognito->>Cognito: Validate attributes and password
    Cognito-->>Client: UserSub and confirmation status
    Cognito->>Email: Send confirmation code
    Email-->>Client: Verification message
    Client->>Cognito: ConfirmSignUp
    Cognito->>Cognito: Confirm user
    Cognito-->>Client: Confirmation successful
```

### Sign Up with AWS CLI

```bash
aws cognito-idp sign-up \
  --client-id YOUR_APP_CLIENT_ID \
  --username user@example.com \
  --password 'StrongPasswordValue!' \
  --user-attributes \
    Name=email,Value=user@example.com \
  --region ap-south-1
```

The app client must allow the corresponding sign-up operation.

### Confirm Registration

```bash
aws cognito-idp confirm-sign-up \
  --client-id YOUR_APP_CLIENT_ID \
  --username user@example.com \
  --confirmation-code 123456 \
  --region ap-south-1
```

The confirmation code is illustrative. Applications should obtain the actual code through the configured verification channel.

### Production Considerations

- Use generic responses where necessary to reduce account enumeration.
- Apply registration rate limits and abuse protection.
- Validate email and phone ownership.
- Avoid trusting client-submitted privileged attributes.
- Keep registration workflows idempotent where possible.
- Define how duplicate registrations and unconfirmed accounts are handled.
- Do not log passwords or verification codes.

## User Attributes

User attributes store identity-related information associated with a Cognito user.

Cognito supports standard attributes and custom attributes.

### Standard Attributes

| Attribute | Description |
|---|---|
| `sub` | Unique user identifier. |
| `email` | User email address. |
| `email_verified` | Indicates whether the email is verified. |
| `phone_number` | User phone number. |
| `phone_number_verified` | Indicates whether the phone number is verified. |
| `name` | Full name. |
| `given_name` | First or given name. |
| `family_name` | Last or family name. |
| `preferred_username` | Preferred username. |
| `locale` | User locale. |
| `birthdate` | Date of birth. |

The `sub` attribute should generally be used as the stable identity key when associating Cognito users with application records.

Do not use email addresses as permanent database identifiers because users may change them.

### Custom Attributes

Custom attributes allow applications to store additional identity metadata.

Examples:

```text
custom:tenant_id
custom:customer_reference
custom:account_tier
```

Custom attributes are configured at the User Pool level.

Important characteristics:

- Custom attributes use the `custom:` prefix.
- Their schema must be defined before they are used.
- Attribute mutability is controlled by the schema configuration.
- App clients have read and write permissions for configured attributes.
- Custom attributes can be included in tokens when supported and configured.

Avoid using mutable custom attributes as the sole authority for sensitive permissions.

For example, a customer should not be able to assign themselves an administrator role by modifying a profile attribute.

## User Sign-In

Cognito supports several sign-in identifiers depending on User Pool configuration.

Common options include:

- Username.
- Email address.
- Phone number.
- Configured aliases.

The authentication request is processed according to the app client's enabled authentication flows.

### Authentication Flow Types

| Flow | Description | Typical Use |
|---|---|---|
| `USER_SRP_AUTH` | Uses Secure Remote Password authentication. | Password-based authentication with SRP. |
| `USER_PASSWORD_AUTH` | Sends username and password to Cognito over TLS. | Explicitly configured password authentication. |
| `CUSTOM_AUTH` | Uses custom Lambda-defined challenges. | Specialized authentication workflows. |
| `USER_AUTH` | Supports choice-based authentication where configured. | Password, passwordless, and supported sign-in methods. |
| `REFRESH_TOKEN_AUTH` | Exchanges a refresh token for new tokens when enabled. | Session renewal. |

The selected authentication flow must be enabled on the app client.

Do not enable every available flow by default. Enable only those required by the application.

### Password Authentication with AWS CLI

```bash
aws cognito-idp initiate-auth \
  --client-id YOUR_APP_CLIENT_ID \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters \
    USERNAME=user@example.com,PASSWORD='StrongPasswordValue!' \
  --region ap-south-1
```

A successful authentication response can contain:

- Access token.
- ID token.
- Refresh token.
- Token expiration information.

Authentication may also return a challenge instead of tokens, for example when MFA or another challenge is required.

Applications must handle the challenge response rather than assuming every authentication request immediately returns tokens.

## Password Policies

User Pools support configurable password policies.

Important settings include:

- Minimum password length.
- Uppercase requirements.
- Lowercase requirements.
- Numeric requirements.
- Symbol requirements.
- Temporary password validity.

Example configuration:

```json
{
  "PasswordPolicy": {
    "MinimumLength": 12,
    "RequireUppercase": true,
    "RequireLowercase": true,
    "RequireNumbers": true,
    "RequireSymbols": true,
    "TemporaryPasswordValidityDays": 7
  }
}
```

A password policy should be aligned with the application's risk profile and current security guidance.

Additional considerations:

- Prevent common and compromised passwords where supported by the selected security features.
- Support secure password recovery.
- Avoid forced periodic password changes without a risk-based reason.
- Protect authentication endpoints against automated attacks.
- Encourage MFA for privileged accounts.

## Multi-Factor Authentication

MFA requires an additional verification factor beyond the primary authentication mechanism.

Cognito supports MFA methods such as:

- TOTP authenticator applications.
- SMS-based MFA, subject to configuration and AWS service requirements.

MFA can be configured as optional or required, depending on User Pool capabilities.

### MFA Configuration

Example configuration for required MFA with TOTP support:

```bash
aws cognito-idp set-user-pool-mfa-config \
  --user-pool-id ap-south-1_AbCdEf123 \
  --mfa-configuration ON \
  --software-token-mfa-configuration Enabled=true \
  --region ap-south-1
```

### MFA Considerations

| Method | Advantages | Limitations |
|---|---|---|
| TOTP | Works with authenticator applications and does not require SMS delivery. | Requires device enrollment and recovery procedures. |
| SMS | Familiar and accessible to many users. | Exposed to SIM-swap and interception risks. |

Production recommendations:

- Require MFA for privileged and administrative users.
- Prefer TOTP where appropriate.
- Provide secure MFA reset and recovery workflows.
- Monitor repeated challenge failures.
- Avoid treating SMS as phishing-resistant authentication.

## App Clients

An app client represents an application that authenticates against a User Pool.

A User Pool can contain multiple app clients with different authentication and OAuth configurations.

Examples:

- Customer web application.
- Mobile application.
- Internal administration portal.
- Server-side application.

### Public and Confidential App Clients

| Client Type | Client Secret | Usage |
|---|---|---|
| Public | No | Browser and mobile applications. |
| Confidential | Yes | Trusted server-side applications. |

A client secret must never be embedded in browser JavaScript or distributed mobile application code.

Public clients should use Authorization Code Flow with PKCE for OAuth-based authentication.

### Creating an App Client

```bash
aws cognito-idp create-user-pool-client \
  --user-pool-id ap-south-1_AbCdEf123 \
  --client-name customer-web-client \
  --no-generate-secret \
  --explicit-auth-flows \
    ALLOW_USER_SRP_AUTH \
    ALLOW_USER_PASSWORD_AUTH \
    ALLOW_REFRESH_TOKEN_AUTH \
  --prevent-user-existence-errors ENABLED \
  --region ap-south-1
```

This example creates a public app client with selected authentication flows.

Review the enabled flows and remove any that the application does not require.

### App Client Configuration

| Property | Purpose |
|---|---|
| Client ID | Identifies the app client. |
| Client Secret | Authenticates confidential clients. |
| Explicit Auth Flows | Controls supported Cognito authentication flows. |
| OAuth Flows | Controls supported OAuth grant types. |
| OAuth Scopes | Defines requested authorization scopes. |
| Callback URLs | Defines permitted OAuth redirect destinations. |
| Logout URLs | Defines permitted sign-out redirect destinations. |
| Token Validity | Controls token expiration periods. |
| Attribute Permissions | Controls readable and writable user attributes. |

## OAuth 2.0 and OpenID Connect

Cognito User Pools support OAuth 2.0 and OpenID Connect integration through the Cognito authorization endpoints.

OAuth is used for delegated authorization, while OpenID Connect adds an identity layer on top of OAuth 2.0.

### Authorization Code with PKCE

Authorization Code with PKCE is the preferred OAuth flow for public clients such as browser and mobile applications.

```mermaid
sequenceDiagram
    participant User
    participant App as Browser or Mobile App
    participant Cognito as Cognito Authorization Endpoint
    participant API as Backend API

    User->>App: Start sign-in
    App->>App: Generate code verifier and challenge
    App->>Cognito: Authorization request with challenge
    Cognito->>User: Authenticate and authorize
    User->>Cognito: Complete authentication
    Cognito-->>App: Authorization code
    App->>Cognito: Exchange code and verifier
    Cognito-->>App: Tokens
    App->>API: Request with access token
    API-->>App: Protected response
```

PKCE protects the authorization code exchange by requiring the client to provide the original code verifier.

### OAuth Grant Types

| Grant Type | Usage |
|---|---|
| Authorization Code with PKCE | Browser and mobile public clients. |
| Authorization Code | Confidential server-side clients. |
| Client Credentials | Machine-to-machine authorization. |
| Implicit | Legacy browser authentication; avoid for modern implementations. |

For machine-to-machine communication, use a confidential app client with client credentials and narrowly scoped custom OAuth scopes.

Do not use a human user's password to authenticate backend services.

## Hosted UI and Managed Login

Cognito provides managed authentication interfaces through its hosted authentication experience.

Applications can redirect users to Cognito for:

- Sign-in.
- Sign-up.
- MFA challenges.
- Password recovery.
- External identity provider authentication.
- OAuth authorization.

The hosted interface reduces the amount of authentication UI that an application must implement.

### When to Use Managed Login

Use Cognito-managed authentication when:

- Standard authentication workflows are sufficient.
- External identity provider integration is required.
- The application benefits from a centralized authentication experience.
- Security-sensitive authentication UI should be delegated to the identity provider.

Use a custom authentication interface when the application requires more control over user experience, while continuing to use Cognito APIs and protocols correctly.

### Production Considerations

- Configure exact callback and sign-out URLs.
- Use HTTPS.
- Avoid wildcard redirect URLs.
- Configure custom domains and DNS correctly.
- Test federation and MFA flows.
- Verify OAuth scopes and grant types.
- Ensure redirect handling does not introduce open redirect vulnerabilities.

## Token Configuration

Cognito issues three JWT types:

| Token | Purpose |
|---|---|
| ID token | Contains authenticated user identity claims. |
| Access token | Carries authorization-related claims and scopes. |
| Refresh token | Obtains replacement tokens. |

### Token Validity

Token lifetimes should be selected according to application risk and usability requirements.

Shorter access token lifetimes reduce the exposure window of a stolen token but increase refresh activity.

Longer refresh token lifetimes improve user experience but require stronger token storage and revocation controls.

Example configuration using AWS CLI:

```bash
aws cognito-idp update-user-pool-client \
  --user-pool-id ap-south-1_AbCdEf123 \
  --client-id YOUR_APP_CLIENT_ID \
  --access-token-validity 15 \
  --id-token-validity 15 \
  --refresh-token-validity 30 \
  --token-validity-units \
    AccessToken=minutes,IdToken=minutes,RefreshToken=days \
  --region ap-south-1
```

These values are illustrative. Select lifetimes according to the application's security requirements and supported Cognito configuration.

### Token Claims

An access token can contain claims such as:

```json
{
  "sub": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "iss": "https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_AbCdEf123",
  "client_id": "exampleclientid",
  "token_use": "access",
  "scope": "openid profile orders/read",
  "cognito:groups": [
    "customers"
  ],
  "iat": 1790000000,
  "exp": 1790000900
}
```

This is an illustrative payload. Actual claims depend on the authentication flow, scopes, user configuration, and token customization.

JWT payloads are encoded, not encrypted. Do not place passwords, secrets, or sensitive business data in token claims.

## User Groups and Roles

Cognito User Pools support groups for organizing users.

Groups can be used to represent broad application roles such as:

- Administrators.
- Customers.
- Support agents.
- Auditors.
- Operations users.

Group membership can be included in tokens through the `cognito:groups` claim.

### Group-Based Authorization

A backend can inspect group claims after validating the access token.

However, groups should not be treated as a complete authorization system.

For example, a user in the `customers` group may still be allowed to access only their own orders.

A robust authorization model combines:

- User identity.
- Group or role membership.
- OAuth scopes.
- Tenant membership.
- Resource ownership.
- Business rules.

For sensitive or frequently changing permissions, use an authoritative backend authorization store.

## User Management Operations

Cognito provides APIs for administrative user management.

Common operations include:

| Operation | AWS CLI Command |
|---|---|
| Create user | `admin-create-user` |
| Delete user | `admin-delete-user` |
| Disable user | `admin-disable-user` |
| Enable user | `admin-enable-user` |
| Get user details | `admin-get-user` |
| Set user password | `admin-set-user-password` |
| Update attributes | `admin-update-user-attributes` |
| Add user to group | `admin-add-user-to-group` |
| Remove user from group | `admin-remove-user-from-group` |
| List users | `list-users` |

Administrative APIs require AWS credentials with appropriate IAM permissions.

They should be called from trusted backend services, administrative tools, or controlled operational workflows.

Never expose administrative Cognito APIs directly to untrusted clients.

### Create an Administrative User

```bash
aws cognito-idp admin-create-user \
  --user-pool-id ap-south-1_AbCdEf123 \
  --username admin@example.com \
  --user-attributes \
    Name=email,Value=admin@example.com \
    Name=email_verified,Value=true \
  --message-action SUPPRESS \
  --region ap-south-1
```

This creates a user without sending the default invitation message.

Use this pattern only when a trusted workflow is responsible for securely distributing temporary credentials or completing account setup.

### Disable a User

```bash
aws cognito-idp admin-disable-user \
  --user-pool-id ap-south-1_AbCdEf123 \
  --username user@example.com \
  --region ap-south-1
```

Disabling a user prevents normal authentication through the User Pool.

Applications should also enforce account status in their own authorization layer where immediate business access revocation is required.

## Lambda Triggers for User Pools

Lambda triggers allow custom code to execute during selected User Pool workflows.

Common triggers include:

| Trigger | Purpose |
|---|---|
| Pre sign-up | Validate or customize registration. |
| Post confirmation | Perform actions after account confirmation. |
| Pre authentication | Apply checks before authentication. |
| Post authentication | Execute logic after successful authentication. |
| Pre token generation | Customize supported token claims and scopes. |
| Custom message | Customize user communication. |
| Define auth challenge | Determine the next custom authentication challenge. |
| Create auth challenge | Generate a custom challenge. |
| Verify auth challenge response | Validate a custom challenge response. |

### Example: Pre Sign-Up Trigger

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    user_attributes = event["request"]["userAttributes"]

    email = user_attributes.get("email", "")

    if not email:
        raise ValueError("Email address is required")

    logger.info(
        "Processing sign-up request",
        extra={
            "trigger_source": event.get("triggerSource"),
        },
    )

    event["response"]["autoConfirmUser"] = False
    event["response"]["autoVerifyEmail"] = False

    return event
```

This example preserves the normal confirmation process. It does not automatically verify or confirm the user.

### Trigger Engineering Guidelines

- Keep trigger execution lightweight.
- Avoid unnecessary synchronous external calls.
- Use bounded timeouts.
- Design downstream operations to be idempotent.
- Handle transient failures deliberately.
- Avoid logging credentials and verification codes.
- Do not make a trigger the only enforcement point for critical business authorization.

A trigger failure can interrupt the associated Cognito operation, depending on the trigger and authentication flow.

## Integrating User Pools with FastAPI

A FastAPI backend commonly validates Cognito access tokens locally.

The validation process should include:

1. Extract the bearer token.
2. Read the token header and key identifier.
3. Retrieve the matching public key from Cognito JWKS.
4. Verify the JWT signature.
5. Validate issuer and expiration.
6. Verify that the token is an access token.
7. Validate the expected app client.
8. Enforce required scopes.
9. Apply application-specific authorization.

Example:

```python
from functools import lru_cache

import jwt
import requests
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from jwt import PyJWKClient

REGION = "ap-south-1"
USER_POOL_ID = "ap-south-1_AbCdEf123"
APP_CLIENT_ID = "exampleclientid"

ISSUER = (
    f"https://cognito-idp.{REGION}.amazonaws.com/{USER_POOL_ID}"
)

JWKS_URL = f"{ISSUER}/.well-known/jwks.json"

app = FastAPI()
bearer_scheme = HTTPBearer()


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
            raise jwt.InvalidTokenError("Access token required")

        if claims.get("client_id") != APP_CLIENT_ID:
            raise jwt.InvalidTokenError("Unexpected app client")

        return claims

    except (jwt.PyJWTError, requests.RequestException) as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication token",
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc


def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
) -> dict:
    return verify_access_token(credentials.credentials)


@app.get("/profile")
def get_profile(user: dict = Depends(get_current_user)):
    return {
        "user_id": user["sub"],
        "username": user.get("username"),
    }
```

Dependencies:

```bash
pip install fastapi uvicorn pyjwt[crypto] requests
```

For production:

- Configure network timeouts and resilient JWKS retrieval.
- Cache signing keys and handle key rotation.
- Avoid network access to JWKS on every request.
- Validate required OAuth scopes.
- Apply tenant and resource-level authorization.
- Return generic authentication errors.
- Monitor token validation failures.

The example validates the app client's identity through the access token's `client_id` claim. ID tokens use different audience validation semantics and should be validated accordingly if consumed for identity purposes.

## Integrating User Pools with Django REST Framework

Django REST Framework can use a custom authentication class to validate Cognito access tokens.

A typical implementation separates JWT verification from application permission checks.

Example:

```python
from functools import lru_cache

import jwt
import requests
from jwt import PyJWKClient
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

REGION = "ap-south-1"
USER_POOL_ID = "ap-south-1_AbCdEf123"
APP_CLIENT_ID = "exampleclientid"

ISSUER = (
    f"https://cognito-idp.{REGION}.amazonaws.com/{USER_POOL_ID}"
)

JWKS_URL = f"{ISSUER}/.well-known/jwks.json"


@lru_cache(maxsize=1)
def get_jwk_client():
    return PyJWKClient(JWKS_URL, cache_keys=True)


class CognitoUser:
    def __init__(self, claims):
        self.id = claims["sub"]
        self.username = claims.get("username")
        self.claims = claims
        self.is_authenticated = True


class CognitoJWTAuthentication(BaseAuthentication):
    def authenticate(self, request):
        authorization = request.headers.get("Authorization", "")

        if not authorization:
            return None

        parts = authorization.split()

        if len(parts) != 2 or parts[0].lower() != "bearer":
            raise AuthenticationFailed("Invalid authorization header")

        token = parts[1]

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
                raise jwt.InvalidTokenError("Access token required")

            if claims.get("client_id") != APP_CLIENT_ID:
                raise jwt.InvalidTokenError("Unexpected app client")

            return CognitoUser(claims), claims

        except (jwt.PyJWTError, requests.RequestException) as exc:
            raise AuthenticationFailed("Invalid authentication token") from exc
```

Register the authentication class:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "accounts.authentication.CognitoJWTAuthentication",
    ],
}
```

This implementation provides a lightweight authenticated principal. A production application may map the Cognito `sub` to a local Django user record to support business permissions, tenant membership, audit relationships, and application-specific account status.

## Token Revocation and Logout

Cognito supports token revocation and sign-out operations.

However, logout semantics must be understood carefully.

JWT access tokens are self-contained. A backend that validates signatures and expiration locally may continue accepting an already issued access token until it expires.

Revoking a refresh token prevents the corresponding session from obtaining new tokens, but it does not automatically guarantee immediate rejection by every independently validating API.

### Relevant Operations

| Operation | Purpose |
|---|---|
| `RevokeToken` | Revokes a refresh token. |
| `GlobalSignOut` | Signs the user out across Cognito sessions using the applicable user authentication context. |
| `AdminUserGlobalSignOut` | Administratively signs a user out of all Cognito sessions. |
| `AdminDisableUser` | Disables the User Pool user. |

Example:

```bash
aws cognito-idp admin-user-global-sign-out \
  --user-pool-id ap-south-1_AbCdEf123 \
  --username user@example.com \
  --region ap-south-1
```

### Immediate Revocation Strategies

If immediate access revocation is a business requirement, consider:

- Short access token lifetimes.
- Backend session or token denylist checks.
- Account status checks for sensitive operations.
- Centralized authorization decisions.
- Revocation-aware token validation where supported by the chosen architecture.

There is a trade-off between stateless JWT validation and immediate revocation.

## User Pool Monitoring

Authentication is a critical application dependency and should be monitored independently from business API performance.

| Area | Signals |
|---|---|
| Authentication | Successful and failed sign-in activity. |
| Registration | Sign-up and confirmation failures. |
| MFA | Challenge failures and completion rates. |
| Lambda triggers | Errors, throttling, duration. |
| Token validation | Invalid signatures, expired tokens, issuer mismatches. |
| Account security | Suspicious login activity and account compromise indicators. |
| Service health | Cognito service events and relevant AWS Health notifications. |

Use CloudWatch metrics and logs where available, CloudTrail for supported audit events, and application telemetry for API authentication outcomes.

Never log passwords, access tokens, refresh tokens, MFA codes, or authorization headers.

## High Availability and Scalability

Cognito is a managed AWS service, but production applications must still account for quotas, throttling, external dependencies, and downstream capacity.

Important considerations:

- Review Cognito quotas for expected authentication volume.
- Design for sign-in bursts during application launches and campaigns.
- Keep Lambda triggers lightweight.
- Cache JWKS signing keys.
- Avoid querying Cognito for every authenticated API request.
- Monitor external identity provider dependencies.
- Separate authentication availability from business database availability where practical.
- Define recovery and incident procedures for identity service disruptions.

For high-volume APIs, validate JWTs locally rather than making a Cognito API request for every backend operation.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Using email as the permanent user identifier | Email addresses can change. | Use Cognito `sub` as the identity key. |
| Embedding client secrets in frontend applications | Exposes credentials to users and attackers. | Use public app clients with PKCE. |
| Enabling unnecessary authentication flows | Expands the authentication attack surface. | Enable only required flows. |
| Using ID tokens for API authorization | Identity claims are not equivalent to API authorization grants. | Validate access tokens. |
| Trusting decoded JWT claims without verification | Allows forged or manipulated token claims. | Verify signatures and required claims. |
| Treating groups as complete authorization | Does not enforce resource ownership or tenant boundaries. | Apply backend authorization. |
| Allowing users to update privileged attributes | Can enable privilege escalation. | Restrict attribute permissions and use trusted backend workflows. |
| Performing slow operations in triggers | Increases authentication latency and failure risk. | Keep triggers fast and resilient. |
| Assuming logout immediately invalidates every access token | Locally validated JWTs may remain valid until expiration. | Use short lifetimes and revocation-aware controls. |
| Ignoring unconfirmed users | Can create inconsistent registration and recovery workflows. | Define confirmation and cleanup procedures. |
| Sharing one app client across unrelated applications | Couples authentication configuration and permissions. | Use separate app clients for distinct application types. |
| Skipping token rotation and storage controls | Increases the impact of token theft. | Secure refresh tokens and configure rotation appropriately. |

## Key Takeaways

- Cognito User Pools provide managed user directories, registration, authentication, MFA, federation, and JWT issuance.
- App clients define how applications authenticate and which authentication and OAuth flows are permitted.
- Access tokens should be validated using trusted JWKS, issuer, expiration, token-use, and client identity checks.
- Cognito groups and token claims support authorization, but tenant isolation, resource ownership, and business permissions must be enforced by backend services.
- Production User Pools require secure token handling, carefully configured MFA, lightweight Lambda triggers, monitoring, and explicit account lifecycle and revocation strategies.