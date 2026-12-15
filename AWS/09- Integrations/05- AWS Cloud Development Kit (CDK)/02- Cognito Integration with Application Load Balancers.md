# 02- Cognito Integration with Application Load Balancers

## Overview

Amazon Cognito can integrate directly with an Application Load Balancer (ALB) to authenticate users before requests reach backend applications.

An ALB can use the `authenticate-cognito` listener action to delegate authentication to an Amazon Cognito user pool. After successful authentication, the ALB forwards the request to the configured target group.

This approach moves browser-based authentication out of individual backend services and centralizes it at the load-balancing layer.

It is useful for applications running on:

- Amazon ECS and Fargate.
- Amazon EC2.
- Kubernetes workloads exposed through an ALB.
- Containerized Django and FastAPI applications.
- Internal business applications.
- Microservices that share a common authentication boundary.

AWS CDK can define the complete integration, including the Cognito user pool, app client, user pool domain, ALB, HTTPS listener, and authentication action.

## Architecture

### Core Components

| Component | Responsibility |
|---|---|
| Amazon Cognito User Pool | Manages user identities, authentication, and user attributes |
| Cognito App Client | Defines OAuth configuration and application authentication settings |
| Cognito User Pool Domain | Provides the hosted authentication endpoints |
| Application Load Balancer | Receives requests and enforces authentication |
| HTTPS Listener | Processes requests over TLS and executes listener actions |
| Authentication Action | Redirects unauthenticated users to Cognito and validates the authentication response |
| Target Group | Routes authenticated requests to backend services |
| ACM Certificate | Provides the TLS certificate for the application domain |

### Request Architecture

```mermaid
flowchart TD
    A[Browser] --> B[Route 53 / Application Domain]
    B --> C[Application Load Balancer]
    C --> D{Authenticated Session?}

    D -->|No| E[Cognito Authentication]
    E --> F[User Pool Hosted Login]
    F --> G[User Authentication]
    G --> H[OAuth Authorization Code Flow]
    H --> C

    D -->|Yes| I[ALB Authentication Action]
    C --> I
    I --> J[Target Group]
    J --> K[Django / FastAPI / ECS Application]

    K --> L[Application Response]
    L --> A
```

The ALB acts as an authentication gateway. Backend services receive requests only after the configured authentication action succeeds.

## Authentication Flow

ALB authentication with Cognito uses the OAuth 2.0 authorization code flow.

The ALB redirects unauthenticated users to the Cognito hosted sign-in interface. Cognito authenticates the user and returns an authorization code to the ALB callback endpoint.

The ALB exchanges the authorization code for tokens and establishes an authenticated session.

### Detailed Request Lifecycle

```mermaid
sequenceDiagram
    participant Browser
    participant ALB as Application Load Balancer
    participant Cognito as Cognito User Pool
    participant App as Backend Application

    Browser->>ALB: GET /dashboard
    ALB->>ALB: Check authentication session

    alt No valid session
        ALB-->>Browser: Redirect to Cognito authorization endpoint
        Browser->>Cognito: Open hosted sign-in page
        Cognito->>Cognito: Authenticate user
        Cognito-->>Browser: Redirect with authorization code
        Browser->>ALB: /oauth2/idpresponse?code=...
        ALB->>Cognito: Exchange authorization code for tokens
        Cognito-->>ALB: ID token and access token
        ALB->>ALB: Establish authentication session
    end

    ALB->>App: Forward request with identity headers
    App-->>ALB: Application response
    ALB-->>Browser: HTTP response
```

The browser does not need to implement the complete token exchange itself. The ALB handles the authentication redirect and authorization-code exchange.

### Authentication Stages

| Stage | Description |
|---|---|
| Initial request | Browser accesses an application endpoint |
| Session validation | ALB checks its authentication session cookie |
| Authentication redirect | ALB redirects the browser to Cognito when authentication is required |
| User authentication | Cognito authenticates the user |
| Authorization callback | Cognito redirects the browser to the ALB callback endpoint |
| Token exchange | ALB exchanges the authorization code for tokens |
| Session establishment | ALB establishes an authenticated session |
| Request forwarding | ALB forwards the request to the target group with authentication information |

## Cognito User Pool Configuration

### User Pool

A Cognito user pool is the identity directory used to authenticate application users.

It supports:

- Username and password authentication.
- Email and phone-based sign-in.
- Multi-factor authentication.
- Password policies.
- Account recovery.
- Federated identity providers.
- OAuth 2.0 and OpenID Connect integration.

For ALB authentication, the user pool must be configured with an app client and a user pool domain.

### App Client Requirements

The Cognito app client must satisfy the ALB integration requirements.

| Setting | Requirement |
|---|---|
| Client secret | Enabled |
| OAuth flow | Authorization code grant |
| OAuth scope | Must include a scope that returns an ID token, normally `openid` |
| Callback URL | Must include the ALB authentication callback |
| User pool domain | Must be configured |
| Identity provider | Must include the intended identity provider |

The callback URL follows this format:

```text
https://app.example.com/oauth2/idpresponse
```

The callback URL must match the hostname users access. If the application uses a custom DNS name, register that hostname rather than relying on an unrelated endpoint.

The callback URL configured in the Cognito app client must use lowercase letters.

### OAuth Scopes

Common OpenID Connect scopes include:

| Scope | Purpose |
|---|---|
| `openid` | Requests OpenID Connect authentication and an ID token |
| `email` | Requests email-related claims |
| `profile` | Requests standard profile claims |
| `phone` | Requests phone-related claims |

For ALB authentication, `openid` is important because the integration requires an ID token.

Do not confuse OAuth scopes with application authorization roles. A scope controls requested identity information and access permissions; it does not automatically define which application resources a user can access.

## AWS CDK Implementation

The following implementation uses AWS CDK with Python.

It creates:

- A VPC.
- A Cognito user pool.
- A Cognito app client.
- A Cognito hosted domain.
- An Application Load Balancer.
- An HTTPS listener.
- A Cognito authentication action.
- A target group for the backend application.

The example uses a pre-existing ACM certificate and a custom application domain.

### Project Structure

```text
cognito-alb/
│
├── app.py
├── requirements.txt
│
└── cognito_alb/
    ├── __init__.py
    └── cognito_alb_stack.py
```

### Dependencies

`requirements.txt`:

```text
aws-cdk-lib
constructs
```

Install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### CDK Application Entry Point

`app.py`:

```python
#!/usr/bin/env python3

import aws_cdk as cdk

from cognito_alb.cognito_alb_stack import CognitoAlbStack


app = cdk.App()

CognitoAlbStack(
    app,
    "CognitoAlbStack",
    env=cdk.Environment(
        account=app.node.try_get_context("account"),
        region=app.node.try_get_context("region") or "ap-south-1",
    ),
)

app.synth()
```

For production, configure the account and Region explicitly through deployment configuration or environment-specific CDK context.

### CDK Stack

`cognito_alb/cognito_alb_stack.py`:

```python
from aws_cdk import (
    CfnOutput,
    Stack,
    aws_certificatemanager as acm,
    aws_cognito as cognito,
    aws_ec2 as ec2,
    aws_elasticloadbalancingv2 as elbv2,
    aws_elasticloadbalancingv2_actions as actions,
)
from constructs import Construct


class CognitoAlbStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        application_domain = "app.example.com"
        cognito_domain_prefix = "orders-auth-example"

        # Network for the load balancer and backend application.
        vpc = ec2.Vpc(
            self,
            "ApplicationVpc",
            max_azs=2,
            nat_gateways=1,
        )

        # Cognito user directory.
        user_pool = cognito.UserPool(
            self,
            "ApplicationUserPool",
            self_sign_up_enabled=False,
            sign_in_aliases=cognito.SignInAliases(
                email=True,
            ),
            password_policy=cognito.PasswordPolicy(
                min_length=12,
                require_digits=True,
                require_lowercase=True,
                require_uppercase=True,
                require_symbols=True,
            ),
            account_recovery=cognito.AccountRecovery.EMAIL_ONLY,
        )

        # OAuth app client used by the ALB authentication action.
        user_pool_client = cognito.UserPoolClient(
            self,
            "ApplicationUserPoolClient",
            user_pool=user_pool,
            generate_secret=True,
            o_auth=cognito.OAuthSettings(
                flows=cognito.OAuthFlows(
                    authorization_code_grant=True,
                ),
                scopes=[
                    cognito.OAuthScope.OPENID,
                    cognito.OAuthScope.EMAIL,
                    cognito.OAuthScope.PROFILE,
                ],
                callback_urls=[
                    f"https://{application_domain}/oauth2/idpresponse",
                ],
            ),
            supported_identity_providers=[
                cognito.UserPoolClientIdentityProvider.COGNITO,
            ],
        )

        # Cognito hosted domain.
        user_pool_domain = cognito.UserPoolDomain(
            self,
            "ApplicationUserPoolDomain",
            user_pool=user_pool,
            cognito_domain=cognito.CognitoDomainOptions(
                domain_prefix=cognito_domain_prefix,
            ),
        )

        # Import an existing ACM certificate in the same Region as the ALB.
        certificate = acm.Certificate.from_certificate_arn(
            self,
            "ApplicationCertificate",
            "arn:aws:acm:ap-south-1:123456789012:certificate/"
            "11111111-2222-3333-4444-555555555555",
        )

        # Application Load Balancer.
        load_balancer = elbv2.ApplicationLoadBalancer(
            self,
            "ApplicationLoadBalancer",
            vpc=vpc,
            internet_facing=True,
            security_group=ec2.SecurityGroup(
                self,
                "LoadBalancerSecurityGroup",
                vpc=vpc,
                allow_all_outbound=True,
            ),
        )

        load_balancer.connections.allow_from_any_ipv4(
            ec2.Port.tcp(443),
            "HTTPS application traffic",
        )

        # Backend target group.
        target_group = elbv2.ApplicationTargetGroup(
            self,
            "ApplicationTargetGroup",
            vpc=vpc,
            port=8000,
            protocol=elbv2.ApplicationProtocol.HTTP,
            target_type=elbv2.TargetType.IP,
            health_check=elbv2.HealthCheck(
                path="/health",
                healthy_http_codes="200-399",
            ),
        )

        # Attach an ECS service or other IP-based backend targets
        # to this target group in the application infrastructure.

        # HTTPS listener with Cognito authentication.
        listener = load_balancer.add_listener(
            "HttpsListener",
            port=443,
            certificates=[certificate],
            default_action=actions.AuthenticateCognitoAction(
                user_pool=user_pool,
                user_pool_client=user_pool_client,
                user_pool_domain=user_pool_domain,
                scope="openid email profile",
                session_timeout=3600,
                next=elbv2.ListenerAction.forward(
                    [target_group],
                ),
            ),
        )

        CfnOutput(
            self,
            "LoadBalancerDnsName",
            value=load_balancer.load_balancer_dns_name,
        )

        CfnOutput(
            self,
            "ApplicationUrl",
            value=f"https://{application_domain}",
        )

        CfnOutput(
            self,
            "UserPoolId",
            value=user_pool.user_pool_id,
        )

        CfnOutput(
            self,
            "UserPoolClientId",
            value=user_pool_client.user_pool_client_id,
        )

        CfnOutput(
            self,
            "UserPoolDomain",
            value=user_pool_domain.domain_name,
        )

        CfnOutput(
            self,
            "TargetGroupArn",
            value=target_group.target_group_arn,
        )
```

The certificate ARN and domain prefix are placeholders and must be replaced with values appropriate for the deployment.

The application domain must resolve to the ALB through the corresponding DNS configuration. The ACM certificate must cover that domain and be available in the ALB's Region.

The example creates an empty target group. Attach an ECS service, EC2 instances, or another supported backend target before expecting application requests to succeed.

### Important CDK Configuration Details

#### App Client Secret

```python
generate_secret=True
```

The ALB Cognito integration requires an app client configured with a client secret.

Do not expose this secret to browser-side JavaScript or application frontend code. The ALB performs the authorization-code exchange using the configured app client.

#### Authorization Code Grant

```python
o_auth=cognito.OAuthSettings(
    flows=cognito.OAuthFlows(
        authorization_code_grant=True,
    ),
    scopes=[
        cognito.OAuthScope.OPENID,
        cognito.OAuthScope.EMAIL,
        cognito.OAuthScope.PROFILE,
    ],
    callback_urls=[
        "https://app.example.com/oauth2/idpresponse",
    ],
)
```

The authorization code grant is required for this integration. The callback URL must match the hostname and protocol used by the browser.

#### User Pool Domain

```python
user_pool_domain = cognito.UserPoolDomain(
    self,
    "ApplicationUserPoolDomain",
    user_pool=user_pool,
    cognito_domain=cognito.CognitoDomainOptions(
        domain_prefix="orders-auth-example",
    ),
)
```

The domain provides Cognito's hosted authentication endpoints.

A Cognito domain prefix must be unique within the applicable AWS Region and domain namespace. A custom Cognito domain can also be used when configured with the required certificate and DNS records.

#### Authentication Action

```python
default_action=actions.AuthenticateCognitoAction(
    user_pool=user_pool,
    user_pool_client=user_pool_client,
    user_pool_domain=user_pool_domain,
    scope="openid email profile",
    next=elbv2.ListenerAction.forward([target_group]),
)
```

The `next` action defines what happens after successful authentication.

For this example, authenticated requests are forwarded to the backend target group.

## CDK Deployment

### Bootstrap

Bootstrap the target AWS environment if it has not already been bootstrapped:

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

### Synthesize the Template

```bash
cdk synth
```

Review the generated CloudFormation template for:

- Cognito user pool configuration.
- App client OAuth settings.
- Cognito domain.
- ALB and listener.
- Authentication action configuration.
- Target group.
- Security group rules.

### Review Infrastructure Changes

```bash
cdk diff
```

Inspect resource replacements, deletions, and permission changes before deployment.

### Deploy

```bash
cdk deploy
```

For a specific stack:

```bash
cdk deploy CognitoAlbStack
```

The deployment role needs the permissions required to provision Cognito, Elastic Load Balancing, networking, IAM resources where applicable, and CloudFormation resources.

## Listener Authentication Configuration

### HTTPS Requirement

The `authenticate-cognito` listener action is supported on HTTPS listeners.

It cannot be configured as an authentication action on an HTTP listener.

A typical configuration is:

```text
HTTP : 80
    |
    +--> Redirect to HTTPS : 443

HTTPS : 443
    |
    +--> Authenticate with Cognito
    |
    +--> Forward to Target Group
```

An HTTP listener should normally redirect users to HTTPS rather than serve the authenticated application directly.

### Listener Action Ordering

ALB listener rules support authentication actions followed by a routing action.

The routing action must be the final action in the chain.

Valid examples include:

- Authenticate with Cognito, then forward.
- Authenticate with Cognito, then redirect.
- Authenticate with Cognito, then return a fixed response.

Example:

```python
actions.AuthenticateCognitoAction(
    user_pool=user_pool,
    user_pool_client=user_pool_client,
    user_pool_domain=user_pool_domain,
    next=elbv2.ListenerAction.forward(
        [target_group],
    ),
)
```

The authentication action runs before the forwarding action.

### Unauthenticated Request Behavior

The ALB authentication action supports configurable behavior for unauthenticated requests.

The CDK property is:

```python
on_unauthenticated_request
```

Available behaviors include:

| Behavior | Description |
|---|---|
| `authenticate` | Redirects the user to the identity provider |
| `allow` | Forwards the request without requiring successful authentication |
| `deny` | Returns an HTTP unauthorized response |

For browser-based applications, the default authentication behavior is commonly appropriate.

For API endpoints, redirecting an API client to a hosted login page is often undesirable. Consider a separate listener rule or API authentication architecture for machine-to-machine traffic.

## Authentication Headers and Backend Integration

After successful authentication, the ALB forwards authentication information to the target application through HTTP headers.

Important headers include:

| Header | Purpose |
|---|---|
| `x-amzn-oidc-data` | Contains user claims in an ALB-signed JWT |
| `x-amzn-oidc-identity` | Contains the authenticated user's subject identifier |
| `x-amzn-oidc-accesstoken` | Contains the access token returned by the identity provider |

These headers allow backend applications to access authenticated identity information without implementing the complete browser authentication redirect flow.

### Backend Request Flow

```mermaid
flowchart TD
    A[Browser Request] --> B[ALB Authentication]
    B --> C[Authenticated Request]
    C --> D[ALB Adds OIDC Headers]
    D --> E[Backend Application]
    E --> F[Verify ALB-Signed Claims]
    F --> G[Extract User Identity]
    G --> H[Application Authorization]
    H --> I[Business Logic]
```

The backend should distinguish between authentication and authorization:

- Authentication establishes the user's identity.
- Authorization determines what the authenticated user is allowed to do.

Cognito authentication at the ALB does not automatically enforce application-specific permissions.

### Python Backend Example

A FastAPI application can read the identity headers after receiving traffic through the ALB.

```python
from fastapi import FastAPI, Header, HTTPException

app = FastAPI()


@app.get("/api/profile")
async def get_profile(
    oidc_identity: str | None = Header(
        default=None,
        alias="x-amzn-oidc-identity",
    ),
):
    if not oidc_identity:
        raise HTTPException(
            status_code=401,
            detail="Authenticated identity is missing",
        )

    return {
        "user_id": oidc_identity,
    }
```

This example demonstrates identity extraction only. It does not independently verify the ALB-signed claims.

For production, do not treat an arbitrary incoming identity header as proof of authentication. Restrict direct access to the backend and verify the ALB-signed claims where the application relies on them for security-sensitive decisions.

### Validating the ALB-Signed JWT

The `x-amzn-oidc-data` header contains a JWT signed by the ALB.

The backend should validate:

- The signature using the appropriate ALB public key.
- The expected signing algorithm.
- The expected ALB signer identity.
- The expected AWS account and Region.
- The token expiration.
- The intended application context where applicable.

ALB public keys are published through the regional endpoint:

```text
https://public-keys.auth.elb.<region>.amazonaws.com/<key-id>
```

The JWT contains ALB-specific claims and signing metadata. Do not validate it as though it were simply a Cognito ID token.

A production verifier should use a maintained JWT library, validate the ALB signing key and claims, and handle public-key caching and rotation.

### Trust Boundary

The backend must not be directly reachable by untrusted clients if it relies on ALB-injected headers.

Recommended controls:

- Allow backend traffic only from the ALB security group.
- Avoid exposing backend target ports publicly.
- Validate the ALB signature before using claims for security-sensitive decisions.
- Do not rely on `x-amzn-oidc-identity` alone as a cryptographic proof.
- Apply application-level authorization independently.

## Application Authorization

Cognito authentication establishes identity, but applications still need authorization policies.

Examples:

- A customer can access only their own orders.
- An administrator can manage tenant users.
- A support user can view customer records but cannot modify them.
- A service operator can access operational endpoints.

A backend should map authenticated identities to application permissions using a controlled authorization model.

For example:

```python
from enum import StrEnum


class Role(StrEnum):
    CUSTOMER = "customer"
    SUPPORT = "support"
    ADMIN = "admin"


def can_manage_users(role: Role) -> bool:
    return role == Role.ADMIN
```

In production, roles and permissions should come from trusted application authorization data or validated identity claims.

Avoid assuming that every Cognito user attribute is suitable for authorization. User-editable attributes should not be treated as privileged permissions.

## Integrating with Django

A Django application behind an ALB can use the authenticated identity to establish application-level user context.

Possible approaches include:

- Mapping Cognito subjects to Django users.
- Creating application sessions after validating the ALB claims.
- Using a custom Django authentication middleware.
- Maintaining authorization and tenant membership in PostgreSQL.

A simplified middleware structure:

```python
class AlbIdentityMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        request.alb_identity = request.headers.get(
            "x-amzn-oidc-identity"
        )

        return self.get_response(request)
```

This middleware only extracts a header. It must not be used as a complete authentication mechanism without the required network restrictions and cryptographic validation.

For production Django applications:

- Validate the ALB-signed identity information.
- Map the validated Cognito subject to an internal user record.
- Enforce Django permissions and object-level authorization.
- Protect state-changing requests with CSRF controls when using cookie-based sessions.
- Avoid trusting forwarded identity headers from untrusted network paths.

## ALB Session Management

The ALB maintains an authentication session using a session cookie.

The authentication action supports configuration of:

| Property | Purpose |
|---|---|
| `session_cookie_name` | Controls the authentication session cookie name |
| `session_timeout` | Controls the ALB authentication session duration |
| `scope` | Defines the OAuth scopes requested |
| `authentication_request_extra_params` | Adds supported parameters to the authentication request |
| `on_unauthenticated_request` | Controls behavior when authentication is missing or invalid |

Example:

```python
actions.AuthenticateCognitoAction(
    user_pool=user_pool,
    user_pool_client=user_pool_client,
    user_pool_domain=user_pool_domain,
    scope="openid email profile",
    session_cookie_name="OrdersAuthSession",
    session_timeout=3600,
    next=elbv2.ListenerAction.forward(
        [target_group],
    ),
)
```

The session timeout is expressed in seconds.

### Cookie Considerations

Authentication cookies are security-sensitive.

Consider:

- Session expiration.
- Browser cookie handling.
- Cookie forwarding through proxies.
- Cookie size and header limits.
- Secure transport.
- Logout behavior.
- Session invalidation requirements.

ALB authentication cookies can be split into multiple cookies when the authentication information exceeds the size supported by a single cookie. Applications and intermediate proxies must not assume that authentication state is represented by one small cookie.

The ALB session timeout is not equivalent to immediate revocation of every token issued by Cognito. Plan separately for account disablement, token revocation, and application session invalidation.

## Logout and Session Termination

Logout requires coordination between the application session and the Cognito authentication session.

A backend application may maintain its own session independently of the ALB session. Clearing the Django or FastAPI application session does not automatically terminate the ALB authentication session.

For a complete logout experience, consider:

1. Clearing the application's own session.
2. Ending the Cognito hosted authentication session where required.
3. Clearing the ALB authentication session using the supported ALB authentication logout flow.
4. Redirecting the browser to an appropriate public application page.

The application should not assume that deleting its own cookies invalidates all identity-provider sessions.

Test logout behavior with the exact Cognito domain, ALB listener configuration, browser, and application domain used in production.

## HTTPS, DNS, and Certificate Configuration

### DNS Configuration

The application hostname must resolve to the ALB.

Example:

```text
app.example.com
    |
    +--> Route 53 Alias Record
             |
             +--> Application Load Balancer
```

The Cognito app client callback URL must use the same hostname:

```text
https://app.example.com/oauth2/idpresponse
```

### ACM Certificate

The HTTPS listener requires a valid certificate for the application hostname.

Example:

```python
certificate = acm.Certificate.from_certificate_arn(
    self,
    "ApplicationCertificate",
    "arn:aws:acm:ap-south-1:123456789012:certificate/"
    "11111111-2222-3333-4444-555555555555",
)
```

The certificate must be available in the same Region as the ALB.

### HTTP to HTTPS Redirect

A separate HTTP listener can redirect requests to HTTPS.

```python
load_balancer.add_listener(
    "HttpListener",
    port=80,
    default_action=elbv2.ListenerAction.redirect(
        protocol="HTTPS",
        port="443",
        permanent=True,
    ),
)
```

Do not expose the application through an unauthenticated HTTP listener.

## Networking Considerations

The ALB must be able to communicate with the Cognito endpoints required by the authentication flow.

For an internet-facing ALB, its subnet routing and security group configuration must permit the required outbound HTTPS communication.

For an internal ALB, carefully design outbound connectivity to the Cognito public endpoints. This commonly requires suitable routing through NAT infrastructure.

Consider:

- ALB subnet route tables.
- Outbound security group rules.
- NAT Gateway availability for private subnet routing.
- DNS resolution.
- Cognito domain endpoint reachability.
- Backend target group connectivity.
- Security group references between ALB and backend services.

### Network Architecture

```mermaid
flowchart TD
    A[Browser] --> B[Internet-facing ALB]
    B --> C[Cognito Public Endpoints]
    B --> D[Private Backend Subnets]
    D --> E[ECS / EC2 / Container Application]

    D --> F[Database]
    D --> G[Internal Services]

    H[NAT Gateway] --> C
```

The diagram represents a possible network design. The exact routing depends on whether the ALB is internet-facing or internal and how outbound connectivity is configured.

## CloudFront Integration

CloudFront can be placed in front of an ALB for global content delivery and edge-level routing.

However, authenticated requests require careful cache and forwarding configuration.

For ALB authentication, CloudFront must forward the information needed by the authentication flow.

Important settings include:

| CloudFront configuration | Requirement |
|---|---|
| Headers | Forward required headers; forwarding all headers is the conservative configuration |
| Query strings | Forward required query strings, including authentication callback parameters |
| Cookies | Forward authentication cookies |
| Cache policy | Avoid caching personalized authenticated responses |
| Origin protocol | Use HTTPS consistently for the authentication flow |

If CloudFront caches authenticated responses incorrectly, one user's response could be served to another user or a response could remain accessible beyond the expected session lifetime.

For authenticated application paths, use a cache policy that disables caching unless the application has a carefully designed user-specific caching strategy.

Ensure that the hostname and HTTPS port used throughout the request path are consistent with the registered Cognito callback URL.

## Cross-Account Cognito Integration

An ALB and Cognito user pool can exist in separate AWS accounts, but the integration requires additional configuration.

The ALB account must be able to describe the Cognito app client, and the Cognito configuration must allow the ALB's callback URL.

Cross-account integration requires careful management of:

- User pool and app client identifiers.
- Cognito domain.
- OAuth callback URLs.
- IAM permissions.
- Region compatibility.
- Network access to Cognito endpoints.
- Ownership and rotation of client credentials.

Do not assume that creating an app client in another account automatically grants the ALB account permission to configure or use it.

Refer to AWS's cross-account integration guidance before implementing this architecture.

## Security Best Practices

### Authentication Boundary

Use the ALB as the authentication boundary for browser-facing applications.

However, do not assume that ALB authentication eliminates application-level security requirements.

The backend remains responsible for:

- Authorization.
- Tenant isolation.
- Resource ownership checks.
- Business-level access policies.
- Input validation.
- CSRF protection where applicable.
- Audit logging.

### Least Privilege

Use separate IAM roles for infrastructure deployment and application execution.

The deployment role needs permissions to manage the ALB and Cognito resources. The application execution role should not inherit those deployment permissions.

### Client Secret Protection

The Cognito app client secret must remain under infrastructure and AWS service control.

Do not:

- Commit it to source control.
- Expose it to frontend JavaScript.
- Include it in application logs.
- Return it through application APIs.
- Store it in unencrypted configuration files.

### Backend Network Isolation

The backend should accept application traffic only from the ALB security group.

Example:

```python
backend_security_group.add_ingress_rule(
    peer=load_balancer.connections.security_groups[0],
    connection=ec2.Port.tcp(8000),
    description="Allow application traffic from ALB",
)
```

This prevents direct public access to the backend port.

### Header Trust

Never trust authentication headers merely because they have an AWS-looking name.

A client that can reach the backend directly may attempt to supply forged headers.

Use network isolation and verify the ALB-signed JWT before relying on its claims.

### Multi-Factor Authentication

Enable Cognito MFA according to the application's risk profile.

For administrative applications, privileged accounts should have stronger authentication requirements than ordinary user accounts.

Use appropriate Cognito threat protection and account security features where required.

## High Availability and Scalability

ALB and Cognito are managed services, but the application architecture must still account for availability and scaling.

Recommendations:

- Deploy the ALB across multiple Availability Zones.
- Use healthy backend targets across multiple Availability Zones.
- Configure appropriate health checks.
- Monitor ALB target health.
- Avoid single-AZ NAT dependencies for critical private networking paths.
- Monitor Cognito authentication failures and throttling.
- Design backend services to handle concurrent authenticated requests.
- Keep application sessions independent of individual backend instances.

ALB authentication reduces the need for each backend service to implement the browser redirect flow, but it does not remove backend capacity requirements.

The application must still scale according to request volume and downstream dependency limits.

## Monitoring and Troubleshooting

### Important Metrics

Monitor both the load balancer and Cognito authentication behavior.

| Area | Metric or signal | Purpose |
|---|---|---|
| ALB | `RequestCount` | Tracks incoming request volume |
| ALB | `HTTPCode_ELB_4XX_Count` | Identifies load-balancer-generated client errors |
| ALB | `HTTPCode_ELB_5XX_Count` | Identifies load-balancer-generated server errors |
| ALB | `TargetResponseTime` | Measures backend response latency |
| ALB | `HealthyHostCount` | Tracks healthy backend targets |
| ALB | `UnHealthyHostCount` | Identifies unavailable targets |
| Cognito | Authentication errors and service events | Helps identify login failures |
| Application | Authorization failures | Identifies rejected application operations |

ALB authentication failures can occur before a request reaches the backend. Therefore, application logs alone may not provide enough information to diagnose login problems.

Use CloudWatch metrics, ALB access logs, Cognito service events, and application logs together.

### ALB Access Logs

Enable ALB access logging to an S3 bucket.

Access logs can help investigate:

- Authentication redirects.
- Listener rule execution.
- HTTP response codes.
- Target selection.
- Backend response behavior.
- Request timing.

Protect access logs because they can contain sensitive request metadata.

### Common Problems

| Problem | Likely cause | Resolution |
|---|---|---|
| Cognito redirect fails | Incorrect user pool domain or app client | Verify domain and client configuration |
| Callback URL mismatch | Callback hostname or protocol differs | Register the exact lowercase HTTPS callback URL |
| Invalid client configuration | Client secret or authorization code grant is missing | Verify app client settings |
| Authentication fails after redirect | Incorrect OAuth scopes | Include a scope that returns an ID token, such as `openid` |
| ALB cannot communicate with Cognito | Outbound HTTPS or DNS connectivity problem | Verify ALB networking and security group rules |
| Backend receives no traffic | Authentication action fails or target group is unhealthy | Inspect ALB logs and target health |
| Backend receives missing identity headers | Request did not pass through the expected authentication action | Inspect listener rules and request routing |
| Authentication works with ALB DNS but not custom domain | Callback URL or certificate mismatch | Configure the custom hostname consistently |
| CloudFront authentication loops | Cookies, query strings, or headers are not forwarded correctly | Review CloudFront cache and origin request policies |
| Users remain authenticated after application logout | ALB or Cognito session remains active | Implement coordinated session termination |
| Backend accepts forged identity headers | Direct backend access or missing signature validation | Restrict backend ingress and verify ALB JWT signatures |

### Diagnostic Commands

Inspect ALB details:

```bash
aws elbv2 describe-load-balancers \
  --names application-load-balancer \
  --region ap-south-1
```

Inspect HTTPS listeners:

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn arn:aws:elasticloadbalancing:ap-south-1:123456789012:loadbalancer/app/example/1234567890abcdef \
  --region ap-south-1
```

Inspect listener rules:

```bash
aws elbv2 describe-rules \
  --listener-arn arn:aws:elasticloadbalancing:ap-south-1:123456789012:listener/app/example/1234567890abcdef/abcdef1234567890 \
  --region ap-south-1
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:ap-south-1:123456789012:targetgroup/application/1234567890abcdef \
  --region ap-south-1
```

Inspect the Cognito user pool:

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id ap-south-1_example \
  --region ap-south-1
```

Inspect the app client:

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id ap-south-1_example \
  --client-id exampleclientid \
  --region ap-south-1
```

Do not expose client secrets when collecting or sharing diagnostic output.

## Limitations and Design Trade-offs

| Consideration | Implication |
|---|---|
| HTTPS listener requirement | Authentication actions require HTTPS |
| Browser-oriented flow | Redirect-based authentication is not ideal for every API client |
| Cognito dependency | Authentication depends on Cognito availability and endpoint connectivity |
| Application authorization | ALB authentication does not implement business authorization |
| Session management | ALB, Cognito, and application sessions have separate lifecycles |
| Header validation | Backend applications must establish trust in forwarded identity information |
| CloudFront caching | Incorrect caching can expose authenticated content |
| Cross-account configuration | Requires additional IAM and identity-provider configuration |
| Custom login requirements | Hosted authentication may not satisfy every user experience requirement |

### When to Use ALB Authentication

Use Cognito authentication at the ALB when:

- The application is primarily browser-facing.
- Multiple backend services share a common authentication requirement.
- Authentication should be centralized before requests reach application targets.
- The application uses Cognito as its identity provider.
- The backend can consume validated identity information from ALB headers.

### When to Use Application-Level Authentication

Consider application-level authentication when:

- APIs primarily serve mobile applications or machine clients.
- Different services require independent authorization policies.
- The application needs custom token validation or authentication flows.
- Fine-grained API authorization is required.
- The application must support multiple identity providers with custom behavior.

A hybrid architecture is also possible: use ALB authentication for browser-facing routes and separate token-based authentication for machine-to-machine APIs.

## Cost Considerations

The integration uses several independently billed AWS services.

| Component | Cost consideration |
|---|---|
| Application Load Balancer | ALB hours and capacity-unit usage |
| Amazon Cognito | Monthly active users and applicable feature charges |
| Amazon VPC | NAT Gateway, data processing, and networking costs |
| Amazon CloudWatch | Metrics, alarms, and log ingestion |
| Amazon S3 | ALB access log storage |
| AWS Certificate Manager | Public certificate issuance is generally provided without an additional certificate charge when used with integrated AWS services |

Additional costs may arise from:

- NAT Gateway traffic to public Cognito endpoints.
- CloudWatch log retention.
- High request volume.
- Advanced Cognito security features.
- Cross-Region or cross-account data transfer.

Estimate costs based on expected authentication volume, ALB traffic, networking design, and logging retention.

## Common Engineering Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Configuring authentication on an HTTP listener | ALB authentication actions require HTTPS | Use an HTTPS listener and redirect HTTP traffic |
| Disabling the Cognito app client secret | ALB Cognito integration requires a client secret | Enable `generate_secret` |
| Using implicit OAuth flow | Does not satisfy the required ALB authorization-code configuration | Configure authorization code grant |
| Omitting the `openid` scope | The required ID token may not be returned | Include `openid` |
| Registering the wrong callback URL | Cognito rejects the redirect or authentication fails | Match the actual application hostname and callback path |
| Trusting identity headers without validation | Headers can be forged if the backend is reachable directly | Restrict ingress and validate ALB signatures |
| Treating authentication as authorization | Authenticated users may gain access to unauthorized resources | Enforce application-level permissions |
| Exposing the backend publicly | Bypasses the ALB authentication boundary | Allow backend traffic only from the ALB security group |
| Ignoring CloudFront cookie forwarding | Authentication sessions may fail or behave inconsistently | Forward required cookies and query strings |
| Assuming application logout ends all sessions | ALB and Cognito sessions may remain active | Coordinate application and identity-provider logout |
| Ignoring callback URL casing | Cognito callback configuration requires lowercase URLs | Use lowercase callback URLs consistently |
| Using a fixed authentication session duration without review | Session lifetime may not match application risk | Define session policies based on application requirements |

## Official References

- [Authenticate Users Using an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-authenticate-users.html)
- [Application Load Balancer Listener Actions](https://docs.aws.amazon.com/elasticloadbalancing/latest/APIReference/API_Action.html)
- [AWS CDK AuthenticateCognitoAction](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_elasticloadbalancingv2_actions/AuthenticateCognitoAction.html)
- [AWS CDK ELBv2 Authentication Actions](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_elasticloadbalancingv2_actions/README.html)
- [AWS CDK Application Load Balancer](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_elasticloadbalancingv2.html)
- [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html)
- [Configure a User Pool App Client](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)
- [Configure a User Pool Domain](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-assign-domain.html)
- [AWS re:Post: ALB and Cognito Authentication](https://repost.aws/knowledge-center/cognito-user-pool-alb-authentication)
- [AWS re:Post: Cross-Account Cognito Authentication](https://repost.aws/knowledge-center/cognito-user-pool-cross-account-alb)

## Key Takeaways

- ALB Cognito authentication centralizes browser-based authentication at the load-balancing layer using the OAuth 2.0 authorization code flow.
- The Cognito app client requires a client secret, authorization code grant, a suitable OAuth scope such as `openid`, and the exact HTTPS ALB callback URL.
- The backend receives ALB authentication headers but must establish trust through network restrictions and validation of the ALB-signed JWT.
- Authentication does not replace application authorization, tenant isolation, or resource-level access control.
- Production deployments must account for HTTPS, DNS, session lifecycle, CloudFront forwarding, outbound connectivity, monitoring, and rollback requirements.