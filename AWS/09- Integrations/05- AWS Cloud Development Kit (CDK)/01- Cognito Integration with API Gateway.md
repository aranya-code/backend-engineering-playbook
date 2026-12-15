# 01- Cognito Integration with API Gateway

## Overview

Amazon Cognito and Amazon API Gateway provide an authentication and authorization layer for serverless and API-driven applications.

Amazon Cognito User Pools manage application users, authenticate identities, and issue JSON Web Tokens (JWTs). API Gateway validates these tokens before forwarding authorized requests to backend integrations such as AWS Lambda, Django, FastAPI, or other HTTP services.

This integration allows backend systems to enforce authentication at the API entry point without implementing token validation independently in every service.

A typical architecture consists of:

- **Amazon Cognito User Pool:** Manages user registration, authentication, and token issuance.
- **Cognito App Client:** Represents an application that authenticates against a User Pool.
- **API Gateway:** Exposes REST or HTTP API endpoints.
- **API Gateway Authorizer:** Validates Cognito-issued tokens and applies authorization requirements.
- **Backend Integration:** Processes authorized requests.
- **IAM:** Controls service-to-service permissions independently of end-user authentication.

The integration is particularly useful for microservices, mobile applications, web applications, and serverless APIs.

## Authentication Architecture

### High-level architecture

```mermaid
flowchart TD
    A["Web / Mobile Client"] --> B["Amazon Cognito User Pool"]
    B --> C["Authentication"]
    C --> D["Access Token / ID Token"]
    D --> E["API Gateway"]
    E --> F["Cognito / JWT Authorizer"]
    F --> G{"Token Valid?"}
    G -->|"No"| H["401 Unauthorized"]
    G -->|"Yes"| I["Authorization Checks"]
    I --> J["Lambda / Backend Service"]
    J --> K["Application Database"]
    J --> L["API Response"]
    L --> A
```

The client authenticates with Cognito and receives tokens. It then sends an appropriate token with each protected API request.

API Gateway validates the token before invoking the backend integration.

### Authentication request lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as Cognito User Pool
    participant API as API Gateway
    participant Auth as Authorizer
    participant Lambda
    participant DB as Database

    Client->>Cognito: Sign in with credentials
    Cognito-->>Client: Access token and ID token
    Client->>API: Request with Bearer access token
    API->>Auth: Validate token
    Auth-->>API: Valid identity and authorization
    API->>Lambda: Forward authorized request
    Lambda->>DB: Execute business operation
    DB-->>Lambda: Return data
    Lambda-->>API: Backend response
    API-->>Client: HTTP response
```

API Gateway performs token validation before invoking the backend. Invalid or expired tokens are rejected at the gateway.

## Amazon Cognito User Pools

A Cognito User Pool is an identity directory for application users.

It provides:

- User registration and sign-in.
- Password-based authentication.
- Multi-factor authentication.
- Account recovery.
- OAuth 2.0 and OpenID Connect capabilities.
- JWT issuance.
- User groups and custom attributes.
- Federation with supported external identity providers.

A User Pool is responsible for authenticating users and issuing tokens. It does not automatically enforce application-level permissions such as tenant ownership or access to a particular database record.

### Important User Pool components

| Component | Responsibility |
|---|---|
| User Pool | Stores and authenticates application users |
| App Client | Identifies an application accessing the User Pool |
| Domain | Provides hosted authentication endpoints when configured |
| Resource Server | Defines custom OAuth scopes |
| User Group | Organizes users into groups and can associate IAM roles in supported Identity Pool workflows |
| Lambda Triggers | Extend selected authentication and token-generation workflows |
| Identity Provider | Supports federation with external identity providers |

### User Pool versus Identity Pool

These services solve different problems.

| Feature | User Pool | Identity Pool |
|---|---|---|
| Primary purpose | User authentication | AWS credential federation |
| User directory | Yes | No |
| Issues JWTs | Yes | Provides Cognito identity credentials rather than acting as a User Pool token issuer |
| AWS temporary credentials | Not directly | Yes |
| Common use | Authenticate users for REST APIs | Grant federated identities temporary AWS access |
| API Gateway integration | Directly supported through authorizers | Usually used through other authorization designs |

For a typical application where users authenticate and call backend APIs, a User Pool is sufficient.

An Identity Pool is useful when authenticated or guest users need temporary AWS credentials to access supported AWS resources directly.

## Cognito Tokens

After successful authentication, Cognito issues tokens in JWT format.

The three main token types are:

| Token | Purpose | Typical Consumer |
|---|---|---|
| ID token | Represents the authenticated user's identity and profile claims | Client application |
| Access token | Represents authorization to access APIs and protected operations | API Gateway and backend services |
| Refresh token | Obtains new tokens without requiring the user to authenticate again | Client authentication layer |

### ID token

The ID token contains claims describing the authenticated user.

Example decoded payload:

```json
{
  "sub": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "email": "user@example.com",
  "email_verified": true,
  "iss": "https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_example",
  "aud": "example-app-client-id",
  "token_use": "id",
  "iat": 1790000000,
  "exp": 1790003600
}
```

The `sub` claim identifies the user within the User Pool.

The ID token is primarily intended to communicate identity information to the client. It should not be treated as a general-purpose API authorization token when access-token scopes are required.

### Access token

The access token represents the user's authorization context.

Example decoded payload:

```json
{
  "sub": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "iss": "https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_example",
  "client_id": "example-app-client-id",
  "token_use": "access",
  "scope": "orders-api/orders.read orders-api/orders.write",
  "cognito:groups": [
    "customers"
  ],
  "iat": 1790000000,
  "exp": 1790003600
}
```

Important claims include:

| Claim | Meaning |
|---|---|
| `sub` | User identifier within the User Pool |
| `iss` | Token issuer |
| `client_id` | Cognito app client that requested the token |
| `scope` | OAuth scopes granted to the token |
| `cognito:groups` | Cognito groups associated with the user |
| `token_use` | Token type, such as `access` or `id` |
| `iat` | Token issuance time |
| `exp` | Token expiration time |

For Cognito access tokens, the app client is represented by `client_id`. The `aud` claim is generally associated with ID tokens and should not be assumed to exist in access tokens.

### Refresh token

A refresh token allows a client to obtain new tokens without asking the user to sign in again.

Its lifecycle is separate from the access token lifecycle.

Production considerations:

- Store refresh tokens securely.
- Never expose refresh tokens in URLs.
- Use appropriate refresh-token rotation and revocation settings.
- Protect browser-based applications against token theft.
- Avoid logging authentication responses containing tokens.

### Why access tokens are generally preferred for APIs

Access tokens support OAuth scopes that represent API permissions.

For example:

```text
orders-api/orders.read
orders-api/orders.write
```

A method can require a particular scope before API Gateway forwards the request.

This separates authentication from authorization:

- Authentication establishes who the user is.
- Authorization determines which operations the user can perform.

## Cognito App Clients

An App Client represents an application that interacts with a Cognito User Pool.

Examples include:

- React web applications.
- Mobile applications.
- Backend authentication services.
- Server-side applications.

A User Pool can have multiple app clients, each with different authentication and OAuth configurations.

### Public and confidential clients

| Client type | Characteristics | Typical use |
|---|---|---|
| Public client | Cannot securely store a client secret | Browser and mobile applications |
| Confidential client | Can securely protect a client secret | Server-side applications |

For browser-based applications, do not embed a Cognito app client secret in frontend JavaScript.

Use OAuth 2.0 Authorization Code Grant with PKCE for appropriate public-client authentication flows.

For server-side confidential clients, protect the client secret using a secrets-management system.

### App client configuration considerations

Configure:

- Supported authentication flows.
- OAuth grant types.
- Allowed callback URLs.
- Allowed sign-out URLs.
- OAuth scopes.
- Access-token expiration.
- ID-token expiration.
- Refresh-token expiration.
- Token revocation and rotation behavior.

Avoid enabling authentication flows that the application does not require.

## OAuth 2.0 Scopes and Authorization

OAuth scopes define the operations an access token is permitted to request.

They allow API Gateway to enforce authorization at the API method or route level.

### Standard and custom scopes

Cognito supports standard OAuth scopes, including:

- `openid`
- `email`
- `phone`
- `profile`

Applications can also define custom scopes through a User Pool resource server.

Example:

```text
Resource Server Identifier: orders-api

Custom Scopes:
- orders.read
- orders.write
- orders.delete
```

The resulting scope names are:

```text
orders-api/orders.read
orders-api/orders.write
orders-api/orders.delete
```

### Resource server configuration

A resource server defines the custom OAuth scopes exposed by an API.

For example:

```text
Resource Server: orders-api

Scope: orders.read
Scope: orders.write
Scope: orders.delete
```

An app client must be configured to allow the required scopes.

The client requests these scopes during authentication. Cognito issues an access token containing the scopes granted to the authenticated session.

### Scope-based authorization

Consider the following API:

| API Method | Required Scope |
|---|---|
| `GET /orders` | `orders-api/orders.read` |
| `GET /orders/{id}` | `orders-api/orders.read` |
| `POST /orders` | `orders-api/orders.write` |
| `PUT /orders/{id}` | `orders-api/orders.write` |
| `DELETE /orders/{id}` | `orders-api/orders.delete` |

A token containing `orders-api/orders.read` can access read operations but should not be accepted for write operations.

API Gateway evaluates the configured scopes before invoking the backend.

A valid token that lacks the required authorization scope is rejected.

**Important:** Cognito custom scopes are issued through the appropriate OAuth authorization flows. Do not assume that every authentication flow automatically produces arbitrary custom API scopes.

## API Gateway Authorization Models

API Gateway supports different API types and authorization mechanisms.

The two common Cognito integration patterns are:

- Cognito User Pool authorizer for REST APIs.
- JWT authorizer for HTTP APIs.

### REST API Cognito authorizer

API Gateway REST APIs support a dedicated Cognito User Pool authorizer.

The authorizer uses the Cognito User Pool as its identity provider.

It validates incoming tokens and can enforce authorization scopes at the method level.

### HTTP API JWT authorizer

API Gateway HTTP APIs support a JWT authorizer.

The JWT authorizer validates tokens using:

- Issuer URL.
- Audience configuration.
- Token signature.
- Token expiration.
- Configured authorization scopes.

Cognito User Pools can act as the issuer for these JWTs.

### REST API versus HTTP API integration

| Characteristic | REST API | HTTP API |
|---|---|---|
| Cognito integration | Dedicated Cognito User Pool authorizer | JWT authorizer |
| Authorization configuration | Method-level authorizer and scopes | Route-level JWT authorizer and scopes |
| API management features | Broader feature set | More streamlined feature set |
| JWT issuer configuration | User Pool authorizer or supported JWT authorizer options | Explicit JWT issuer and audience configuration |
| Typical use | APIs requiring REST API-specific features | Lightweight REST-style APIs and serverless backends |

Choose the API type based on the required API Gateway capabilities, integration behavior, authorization model, and operational requirements.

## Cognito Integration with API Gateway REST API

A REST API can use a Cognito User Pool authorizer directly.

### Authorization flow

```mermaid
flowchart TD
    A["Client"] --> B["Cognito User Pool"]
    B --> C["Access Token"]
    C --> D["API Gateway REST API"]
    D --> E["Cognito User Pool Authorizer"]
    E --> F{"Token Valid?"}
    F -->|"No"| G["401 Unauthorized"]
    F -->|"Yes"| H{"Required Scope Present?"}
    H -->|"No"| I["401 Unauthorized"]
    H -->|"Yes"| J["Backend Integration"]
    J --> K["API Response"]
```

For a REST API Cognito authorizer, method configuration determines whether API Gateway treats the supplied token as an identity token or an access token:

- Without authorization scopes, API Gateway treats the token as an identity token.
- With authorization scopes, API Gateway treats the token as an access token and checks its scopes.

For APIs using scope-based authorization, configure the method with the required scopes and send an access token.

### CDK implementation using Python

The following example creates:

- A Cognito User Pool.
- A Cognito App Client.
- A resource server with custom scopes.
- A Lambda function.
- A REST API.
- A Cognito authorizer.
- A protected API method.

```python
from aws_cdk import (
    Stack,
    Duration,
    aws_apigateway as apigateway,
    aws_cognito as cognito,
    aws_lambda as lambda_,
)
from constructs import Construct


class CognitoApiStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        user_pool = cognito.UserPool(
            self,
            "ApplicationUserPool",
            self_sign_up_enabled=False,
            sign_in_aliases=cognito.SignInAliases(
                email=True,
            ),
            standard_attributes=cognito.StandardAttributes(
                email=cognito.StandardAttribute(
                    required=True,
                    mutable=True,
                ),
            ),
            password_policy=cognito.PasswordPolicy(
                min_length=12,
                require_digits=True,
                require_lowercase=True,
                require_uppercase=True,
                require_symbols=True,
            ),
        )

        resource_server = user_pool.add_resource_server(
            "OrdersResourceServer",
            identifier="orders-api",
            scopes=[
                cognito.ResourceServerScope.custom(
                    "orders.read",
                    "Read orders",
                ),
                cognito.ResourceServerScope.custom(
                    "orders.write",
                    "Create and update orders",
                ),
            ],
        )

        app_client = user_pool.add_client(
            "OrdersApplicationClient",
            generate_secret=False,
            auth_flows=cognito.AuthFlow(
                user_srp=True,
            ),
            o_auth=cognito.OAuthSettings(
                flows=cognito.OAuthFlows(
                    authorization_code_grant=True,
                ),
                scopes=[
                    cognito.OAuthScope.resource_server(
                        resource_server,
                        resource_server.scopes[0],
                    ),
                    cognito.OAuthScope.resource_server(
                        resource_server,
                        resource_server.scopes[1],
                    ),
                ],
                callback_urls=[
                    "https://app.example.com/callback",
                ],
            ),
            access_token_validity=Duration.minutes(15),
            id_token_validity=Duration.minutes(15),
            refresh_token_validity=Duration.days(30),
        )

        handler = lambda_.Function(
            self,
            "OrdersHandler",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.lambda_handler",
            code=lambda_.Code.from_asset("src"),
            timeout=Duration.seconds(30),
            memory_size=512,
        )

        api = apigateway.RestApi(
            self,
            "OrdersApi",
            rest_api_name="Orders API",
            deploy_options=apigateway.StageOptions(
                stage_name="prod",
            ),
        )

        authorizer = apigateway.CognitoUserPoolsAuthorizer(
            self,
            "OrdersAuthorizer",
            cognito_user_pools=[user_pool],
            authorizer_name="OrdersCognitoAuthorizer",
            results_cache_ttl=Duration.minutes(5),
        )

        orders = api.root.add_resource("orders")

        orders.add_method(
            "GET",
            apigateway.LambdaIntegration(handler),
            authorization_type=apigateway.AuthorizationType.COGNITO,
            authorizer=authorizer,
            authorization_scopes=[
                "orders-api/orders.read",
            ],
        )

        orders.add_method(
            "POST",
            apigateway.LambdaIntegration(handler),
            authorization_type=apigateway.AuthorizationType.COGNITO,
            authorizer=authorizer,
            authorization_scopes=[
                "orders-api/orders.write",
            ],
        )
```

The application client configuration above is intended for an authorization-code-based public client. A production application must also configure the corresponding OAuth domain, login flow, callback handling, and secure token storage.

The example uses a REST API Cognito authorizer. The API methods require access-token scopes.

### CDK deployment

```bash
cdk synth CognitoApiStack
```

Review the generated infrastructure:

```bash
cdk diff CognitoApiStack
```

Deploy:

```bash
cdk deploy CognitoApiStack
```

The deployment role must have permission to create the required Cognito, API Gateway, Lambda, IAM, and CloudFormation resources.

## Cognito Integration with API Gateway HTTP API

HTTP APIs use JWT authorizers rather than the dedicated REST API Cognito authorizer.

A JWT authorizer can validate tokens from Cognito and other compatible OpenID Connect providers.

### JWT authorizer configuration

The authorizer requires:

| Configuration | Value |
|---|---|
| Issuer | Cognito User Pool issuer URL |
| Audience | Cognito App Client ID for ID tokens; Cognito access-token validation uses `client_id` |
| Identity source | Authorization request header |
| Authorization scopes | Optional route-level scope requirements |

The Cognito issuer URL follows this format:

```text
https://cognito-idp.<region>.amazonaws.com/<user-pool-id>
```

Example:

```text
https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_Example
```

### CDK implementation using Python

```python
from aws_cdk import (
    Stack,
    aws_apigatewayv2 as apigatewayv2,
    aws_apigatewayv2_authorizers as authorizers,
    aws_apigatewayv2_integrations as integrations,
    aws_lambda as lambda_,
)
from constructs import Construct


class OrdersHttpApiStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        user_pool_id: str,
        app_client_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        issuer = (
            f"https://cognito-idp.{self.region}.amazonaws.com/"
            f"{user_pool_id}"
        )

        handler = lambda_.Function(
            self,
            "OrdersHandler",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.lambda_handler",
            code=lambda_.Code.from_asset("src"),
        )

        jwt_authorizer = authorizers.HttpJwtAuthorizer(
            "CognitoJwtAuthorizer",
            issuer,
            jwt_audience=[
                app_client_id,
            ],
        )

        api = apigatewayv2.HttpApi(
            self,
            "OrdersHttpApi",
            api_name="Orders HTTP API",
        )

        api.add_routes(
            path="/orders",
            methods=[
                apigatewayv2.HttpMethod.GET,
            ],
            integration=integrations.HttpLambdaIntegration(
                "OrdersGetIntegration",
                handler,
            ),
            authorizer=jwt_authorizer,
            authorization_scopes=[
                "orders-api/orders.read",
            ],
        )

        api.add_routes(
            path="/orders",
            methods=[
                apigatewayv2.HttpMethod.POST,
            ],
            integration=integrations.HttpLambdaIntegration(
                "OrdersPostIntegration",
                handler,
            ),
            authorizer=jwt_authorizer,
            authorization_scopes=[
                "orders-api/orders.write",
            ],
        )
```

The stack expects an existing Cognito User Pool and App Client. They can be imported into CDK using their identifiers.

For example:

```python
from aws_cdk import aws_cognito as cognito

user_pool = cognito.UserPool.from_user_pool_id(
    self,
    "ImportedUserPool",
    user_pool_id,
)

app_client = cognito.UserPoolClient.from_user_pool_client_id(
    self,
    "ImportedAppClient",
    app_client_id,
)
```

The HTTP API JWT authorizer uses the issuer and audience configuration. For Cognito access tokens, API Gateway evaluates the `client_id` claim against the configured audience values.

Route scopes should be configured so that the API accepts access tokens carrying the required API permissions.

## How API Gateway Validates Cognito JWTs

JWT validation is performed at the gateway rather than by invoking a Lambda authorizer for every request.

### Validation process

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["Extract JWT"]
    B --> C["Read Issuer Claim"]
    C --> D["Resolve OIDC Discovery Metadata"]
    D --> E["Retrieve Signing Keys"]
    E --> F["Verify JWT Signature"]
    F --> G["Validate Expiration and Claims"]
    G --> H["Validate Client / Audience"]
    H --> I["Validate Required Scopes"]
    I --> J["Invoke Backend"]
```

The precise checks depend on the API type and authorizer configuration.

For Cognito tokens, important validation considerations include:

- The token must come from the expected User Pool.
- The JWT signature must be valid.
- The token must not be expired.
- The configured client or audience must match.
- Required authorization scopes must be present when configured.

API Gateway retrieves public signing keys through the issuer's OIDC discovery metadata and JSON Web Key Set (JWKS).

Cognito can rotate signing keys. Do not hardcode a single public key into application code.

### JWT structure

A JWT has three components:

```text
header.payload.signature
```

The header identifies the signing algorithm and key ID.

The payload contains claims.

The signature protects the integrity of the token.

Example conceptual payload:

```json
{
  "iss": "https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_example",
  "sub": "user-123",
  "client_id": "example-client-id",
  "token_use": "access",
  "scope": "orders-api/orders.read",
  "exp": 1790003600
}
```

Decoding a JWT does not validate it. Backend applications must never trust a token merely because its payload can be decoded.

## Passing Cognito Claims to Lambda

After successful authorization, API Gateway can expose token claims to backend integrations.

For REST API Lambda proxy integrations, authorizer claims are available in the request context.

Example event:

```json
{
  "resource": "/orders",
  "path": "/orders",
  "httpMethod": "GET",
  "headers": {
    "Authorization": "Bearer <access-token>"
  },
  "requestContext": {
    "authorizer": {
      "claims": {
        "sub": "user-123",
        "email": "user@example.com",
        "cognito:groups": "customers"
      }
    }
  }
}
```

The actual event structure depends on the API type and integration configuration.

### Python Lambda example

```python
import json


def lambda_handler(event, context):
    request_context = event.get("requestContext", {})
    authorizer = request_context.get("authorizer", {})

    claims = authorizer.get("claims", {})

    user_id = claims.get("sub")

    if not user_id:
        return {
            "statusCode": 401,
            "body": json.dumps({
                "message": "Authenticated user identity is missing",
            }),
        }

    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
        },
        "body": json.dumps({
            "message": "Request authorized",
            "user_id": user_id,
        }),
    }
```

For HTTP API JWT authorizers, claims are available under the JWT authorizer context, commonly through `requestContext.authorizer.jwt.claims`.

Example:

```python
def get_http_api_claims(event: dict) -> dict:
    authorizer = (
        event.get("requestContext", {})
        .get("authorizer", {})
    )

    jwt_context = authorizer.get("jwt", {})

    return jwt_context.get("claims", {})
```

Do not assume REST API and HTTP API event structures are identical.

## Integrating Cognito with FastAPI and Django

API Gateway can authenticate requests before forwarding them to a backend application.

However, API Gateway authentication does not automatically provide application-level authorization.

A backend may still need to enforce:

- Tenant isolation.
- Resource ownership.
- Business roles.
- Record-level permissions.
- Subscription limits.
- Data access restrictions.

### FastAPI integration

When API Gateway is the trusted authentication boundary, the backend can receive verified identity information through the integration event or carefully controlled headers.

For a Lambda-based FastAPI application, API Gateway can forward authorizer claims in the Lambda event.

A backend should not blindly trust arbitrary client-supplied identity headers.

A suitable architecture is:

```text
Client
  |
  v
API Gateway
  |
  | Cognito JWT validation
  v
Lambda / FastAPI
  |
  | Application authorization
  v
PostgreSQL
```

For a separately hosted FastAPI service behind API Gateway, ensure that clients cannot bypass API Gateway and directly reach the backend with forged identity headers.

Use private networking, authenticated service-to-service communication, or independent JWT verification at the backend boundary.

### Django integration

A Django REST Framework application can use the authenticated Cognito identity to resolve the application user.

A typical flow is:

1. API Gateway validates the Cognito token.
2. API Gateway forwards verified identity information.
3. Django receives the request.
4. Middleware or a custom authentication component establishes the user context.
5. DRF permissions enforce application-level authorization.
6. Querysets restrict access to the user's tenant and owned resources.

Do not use an email address as the only stable user identifier. Use the Cognito `sub` claim together with the expected User Pool or issuer context.

### Backend authorization example

```python
def get_tenant_orders(user_id: str, tenant_id: str):
    return Order.objects.filter(
        tenant_id=tenant_id,
        created_by_id=user_id,
    )
```

The application must independently establish that the authenticated principal is authorized to access the requested tenant.

A valid JWT proves token authenticity and establishes claims. It does not prove ownership of every resource referenced in the request.

## Authentication Versus Authorization

This distinction is central to secure API design.

| Concern | Authentication | Authorization |
|---|---|---|
| Question | Who is the caller? | What can the caller do? |
| Primary responsibility | Cognito | API Gateway scopes and backend policies |
| Example | User successfully signs in | User can read orders |
| Token information | Identity claims | Scopes and group claims |
| Failure | Invalid or expired credentials | Insufficient permissions |
| Typical response | `401 Unauthorized` | `403 Forbidden` |

API Gateway can enforce token validity and configured OAuth scopes.

It cannot automatically determine every business rule.

For example, a user may have `orders-api/orders.read` but still be allowed to read only orders belonging to their tenant.

That restriction belongs in the application authorization layer.

## Cognito Groups and Role-Based Access Control

Cognito User Pools support user groups.

Groups can represent broad application roles, such as:

```text
administrators
managers
customers
support
```

Group membership can be included in access-token claims.

Example:

```json
{
  "cognito:groups": [
    "managers"
  ]
}
```

A backend can use group claims to apply role-based access control.

However, groups should not replace resource-level authorization.

For example:

- `managers` may access management endpoints.
- A manager may still be restricted to a specific tenant.
- A support user may have read-only access to customer records.
- An administrator may have broader privileges but still require audit logging.

### Group-based versus scope-based authorization

| Mechanism | Purpose | Example |
|---|---|---|
| Cognito groups | Represents broad user membership or roles | `administrators` |
| OAuth scopes | Represents permission to invoke API operations | `orders-api/orders.read` |
| Backend policies | Enforces business and resource-level rules | User can access only their tenant's orders |

Use scopes for API-level permissions and backend policies for fine-grained business authorization.

## Token Expiration, Revocation, and Caching

JWT-based authentication introduces operational considerations around token lifetime and revocation.

### Token expiration

Tokens contain an expiration claim:

```json
{
  "exp": 1790003600
}
```

After expiration, API Gateway rejects the token.

Shorter access-token lifetimes reduce the time a stolen token remains usable but increase authentication and refresh activity.

Choose token lifetimes based on application risk and usability requirements.

### Token revocation

Revoking a Cognito refresh token prevents the associated refresh workflow from continuing as permitted by Cognito's revocation behavior.

However, API Gateway JWT validation is generally stateless. A previously issued JWT may remain usable until expiration if its signature and claims still pass gateway validation.

Do not assume that revoking a refresh token immediately invalidates every already-issued access token at API Gateway.

For sensitive operations requiring immediate revocation or account-state checks, introduce an additional authorization mechanism, such as:

- Backend token-state checks.
- A short access-token lifetime.
- A controlled denylist.
- A custom Lambda authorizer.
- Application-level account-status validation.

These mechanisms introduce additional latency and operational complexity.

### REST API authorizer caching

REST API Cognito authorizers can cache authorization results.

For example, a cache duration can be configured through CDK:

```python
authorizer = apigateway.CognitoUserPoolsAuthorizer(
    self,
    "OrdersAuthorizer",
    cognito_user_pools=[user_pool],
    results_cache_ttl=Duration.minutes(5),
)
```

Caching can reduce repeated authorization work, but it must be considered when designing identity and authorization behavior.

Use conservative cache durations when authorization context can change frequently.

Do not assume authorizer caching provides immediate revocation of previously issued JWTs.

## Security Best Practices

### Token handling

- Send tokens through the `Authorization` header.
- Never place access tokens or refresh tokens in URLs.
- Use HTTPS for all authentication and API communication.
- Validate tokens at a trusted boundary.
- Do not trust decoded JWT payloads without signature validation.
- Avoid logging JWTs or authentication responses.
- Protect refresh tokens using secure storage and rotation policies.

### OAuth configuration

- Prefer Authorization Code Grant with PKCE for public clients.
- Use confidential clients only where the client secret can be protected.
- Restrict callback and sign-out URLs.
- Enable only required OAuth scopes.
- Avoid unnecessary authentication flows.
- Use short-lived access tokens based on the application's risk profile.

### API Gateway configuration

- Require authorization on every protected route or method.
- Apply method-level or route-level scope restrictions.
- Avoid unintentionally exposing public endpoints.
- Restrict CORS origins to approved applications.
- Apply throttling and appropriate request limits.
- Enable access logging without recording credentials.
- Use AWS WAF when additional API-layer protection is required.

### Backend authorization

- Enforce tenant isolation in backend queries.
- Validate resource ownership.
- Avoid trusting user IDs supplied in request bodies.
- Use stable Cognito identity identifiers.
- Separate user identity from application roles.
- Audit privileged operations.

### Multi-tenant systems

For a multi-tenant application, Cognito authenticates the user, but the backend should resolve tenant membership using trusted application data.

A recommended model is:

```text
Cognito User Pool
       |
       v
Authenticated User (sub)
       |
       v
Application User Mapping
       |
       v
Tenant Membership
       |
       v
Tenant-Scoped Database Query
```

Do not assume a client-provided `tenant_id` is trustworthy.

A secure backend verifies that the authenticated user belongs to the requested tenant before accessing tenant-owned resources.

## Monitoring and Troubleshooting

Authentication failures should be distinguishable from application failures.

Monitor:

- API Gateway `4XXError` and `5XXError` metrics.
- API Gateway request latency and integration latency.
- Cognito authentication failures.
- Lambda invocation errors and duration.
- CloudWatch logs.
- Throttling and request rejection rates.
- Unusual authentication patterns.

Do not log complete JWTs, passwords, refresh tokens, or other sensitive authentication material.

### Common errors

| Error | Likely cause | Resolution |
|---|---|---|
| `401 Unauthorized` | Missing, malformed, expired, or invalid token | Verify the Authorization header and token validity |
| `403 Forbidden` | Token does not satisfy required scopes or another authorization policy | Verify token scopes and route or method configuration |
| Invalid issuer | Token issued by an unexpected User Pool | Check the configured issuer URL |
| Invalid audience | Token client or audience does not match configuration | Verify app client ID and authorizer configuration |
| Invalid signature | Token signature cannot be validated | Check issuer, signing keys, and token integrity |
| Missing scope | Access token lacks the required OAuth scope | Configure resource server scopes and app client permissions |
| Backend receives no claims | Integration event or mapping is incorrect | Inspect API Gateway integration configuration |
| CORS failure | Browser preflight or origin configuration is incorrect | Configure API Gateway CORS and required response headers |
| Authorization works in one stage only | Stage configuration or deployment differs | Review stage variables and redeploy configuration |

### Troubleshoot REST API authorizers

Inspect the authorizer configuration:

```bash
aws apigateway get-authorizers \
  --rest-api-id API_ID \
  --region ap-south-1
```

Inspect a method:

```bash
aws apigateway get-method \
  --rest-api-id API_ID \
  --resource-id RESOURCE_ID \
  --http-method GET \
  --region ap-south-1
```

Check:

- Authorizer ID.
- Authorization type.
- Authorization scopes.
- Token source.
- Associated User Pool.
- API deployment stage.

Changes to REST API methods and authorizers must be deployed to the relevant stage before they become effective.

### Troubleshoot HTTP API JWT authorizers

Inspect authorizers:

```bash
aws apigatewayv2 get-authorizers \
  --api-id API_ID \
  --region ap-south-1
```

Inspect routes:

```bash
aws apigatewayv2 get-routes \
  --api-id API_ID \
  --region ap-south-1
```

Verify:

- JWT issuer.
- Configured audience values.
- Identity source.
- Route authorization type.
- Route authorization scopes.
- Stage deployment configuration.

## Testing Cognito-Protected APIs

Testing should cover authentication, authorization, and backend business rules independently.

### Test cases

| Scenario | Expected Result |
|---|---|
| No Authorization header | `401 Unauthorized` |
| Malformed token | `401 Unauthorized` |
| Expired access token | `401 Unauthorized` |
| Token from another User Pool | `401 Unauthorized` |
| Valid access token with required scope | Request reaches backend |
| Valid token without required scope | Authorization rejected |
| User requests another tenant's resource | Backend rejects access |
| User has insufficient application role | Backend rejects operation |
| Valid user accesses permitted resource | Successful response |

### Invoke the API using an access token

```bash
curl --request GET \
  --url https://API_ID.execute-api.ap-south-1.amazonaws.com/prod/orders \
  --header "Authorization: Bearer ACCESS_TOKEN"
```

For a POST request:

```bash
curl --request POST \
  --url https://API_ID.execute-api.ap-south-1.amazonaws.com/prod/orders \
  --header "Authorization: Bearer ACCESS_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "product_id": "product-123",
    "quantity": 2
  }'
```

Use a real access token with the required scope. Do not use a refresh token as an API bearer token.

### Automated integration testing

A production test suite should include:

- Valid and invalid JWT scenarios.
- Token expiration handling.
- Scope enforcement.
- Tenant isolation.
- Group-based authorization.
- CORS behavior.
- Backend integration failures.
- API throttling.
- Authentication configuration changes.

For local backend tests, mock verified identity context rather than relying on unsigned or fabricated JWT payloads.

For end-to-end tests, obtain tokens from a dedicated non-production Cognito User Pool and test against the deployed API.

## Performance and Scalability Considerations

API Gateway authorizers validate tokens before backend execution.

This reduces authentication work inside application services and provides a centralized enforcement point.

Consider the following:

### Gateway-level validation

- Avoid unnecessary Lambda authorizer invocations when native Cognito or JWT authorizers meet the requirements.
- Use appropriate REST API authorizer caching where suitable.
- Keep token claims compact.
- Avoid excessive custom authorization logic in the request path.

### Backend performance

- Avoid repeated database lookups when verified claims provide sufficient identity context.
- Cache non-sensitive authorization metadata when appropriate.
- Keep tenant and ownership checks indexed in PostgreSQL.
- Avoid loading large user profiles for every request.
- Separate authentication from expensive business authorization operations.

### Availability

Cognito and API Gateway are managed services, but application availability still depends on:

- Correct token issuer configuration.
- Regional service availability.
- Backend Lambda availability.
- Database availability.
- DNS and networking.
- Correct deployment and stage configuration.

For critical workloads, design regional recovery procedures and ensure that client authentication and API endpoint configuration are consistent with the recovery architecture.

## Common Mistakes and Production Pitfalls

### Using ID tokens when access-token scopes are required

ID tokens contain identity claims but are not designed to represent API permissions through Cognito custom scopes.

**Avoidance:** Use access tokens for scope-protected API methods and routes.

### Confusing `aud` and `client_id`

Cognito ID tokens commonly use `aud` for the app client identifier. Cognito access tokens use `client_id`.

**Avoidance:** Understand the token type and configure the corresponding authorizer validation correctly.

### Assuming authentication provides complete authorization

A valid token establishes an authenticated identity but does not prove access to every resource.

**Avoidance:** Enforce tenant ownership, record-level permissions, and business rules in the backend.

### Using Cognito groups as the only authorization mechanism

Groups represent broad membership and are not a replacement for fine-grained permissions.

**Avoidance:** Combine groups, OAuth scopes, and backend authorization policies.

### Trusting client-supplied identity headers

A client can forge arbitrary headers if it can reach the backend directly.

**Avoidance:** Restrict direct backend access and use a trusted integration boundary or independently validate JWTs.

### Assuming refresh-token revocation immediately invalidates access tokens

Gateway JWT validation does not generally query Cognito's token-revocation state for every request.

**Avoidance:** Use short access-token lifetimes or an additional authorization mechanism when immediate revocation is required.

### Forgetting to redeploy a REST API

Updating a REST API authorizer or method does not automatically make the configuration active in an already deployed stage.

**Avoidance:** Ensure CDK or CloudFormation deployment updates the intended stage.

### Overusing authorizer caching

Cached authorization results may not reflect rapidly changing authorization context.

**Avoidance:** Choose cache durations according to security requirements and test behavior after permission changes.

### Logging sensitive tokens

JWTs and refresh tokens can be reused by attackers if exposed through logs.

**Avoidance:** Redact authentication headers and sensitive request data in application and API Gateway logging.

## Official References

- [Control Access to REST APIs Using Amazon Cognito User Pools](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html)
- [Integrate a REST API with an Amazon Cognito User Pool](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)
- [Control Access to HTTP APIs with JWT Authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [Amazon Cognito Access Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html)
- [Amazon Cognito User Pool OAuth 2.0 Scopes](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html)
- [AWS CDK API Gateway Construct Library](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_apigateway/README.html)
- [AWS CDK Cognito User Pools](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_cognito/README.html)

## Key Takeaways

- Cognito User Pools authenticate users and issue JWTs, while API Gateway authorizers validate tokens before requests reach backend services.
- Use Cognito access tokens with OAuth scopes for API authorization; distinguish access-token `client_id` from ID-token `aud`.
- REST APIs use Cognito User Pool authorizers, while HTTP APIs use JWT authorizers configured with the Cognito issuer and appropriate audience values.
- Gateway authentication does not replace backend authorization; tenant isolation, resource ownership, and business permissions must be enforced by the application.
- Production integrations require secure token handling, least-privilege authorization, controlled token lifetimes, monitoring, and automated authentication tests.