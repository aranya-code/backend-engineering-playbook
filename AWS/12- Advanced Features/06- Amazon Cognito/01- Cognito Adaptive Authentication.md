# 01- Cognito Adaptive Authentication

## Overview

Amazon Cognito Adaptive Authentication is a risk-based authentication capability in Amazon Cognito User Pools. It evaluates authentication activity and assigns risk levels to sign-in attempts, allowing applications to apply additional security controls when suspicious behavior is detected.

Traditional authentication primarily validates credentials. Adaptive authentication adds contextual risk evaluation to determine whether a sign-in attempt appears normal or potentially malicious.

For example, a user signing in from their usual device and location may authenticate without additional friction. A sign-in attempt involving unusual device characteristics, suspicious IP activity, or anomalous behavior may trigger multi-factor authentication (MFA) or be blocked.

Adaptive authentication is useful for applications that need to balance account security with user experience without implementing a complete risk-scoring engine themselves.

### Why Adaptive Authentication Matters

Credential-based authentication alone cannot reliably distinguish legitimate users from attackers who have obtained valid credentials.

Common threats include:

- Credential stuffing using previously leaked credentials.
- Password spraying against multiple accounts.
- Account takeover using stolen passwords.
- Automated sign-in attempts from suspicious infrastructure.
- Unauthorized access from unusual devices or locations.
- Repeated authentication attempts intended to discover valid credentials.

Adaptive authentication introduces risk evaluation into the authentication lifecycle and allows applications to respond according to the assessed risk.

### Where It Fits in Cognito

Amazon Cognito User Pools provide user directory and authentication capabilities. Adaptive authentication adds risk-based controls to the User Pool authentication process.

```mermaid
flowchart TD
    A[Client Application] --> B[Amazon Cognito User Pool]
    B --> C[Credential Validation]
    C --> D[Adaptive Risk Evaluation]
    D --> E{Risk Level}
    E -->|Low| F[Continue Authentication]
    E -->|Medium| G[Require Additional Verification]
    E -->|High| H[Block Authentication]
    G --> I[MFA or Additional Challenge]
    I --> J[Issue Tokens]
    F --> J
    H --> K[Authentication Denied]
    J --> L[Backend API]
```

Adaptive authentication is part of the User Pool authentication process. It is not a replacement for application authorization, API security, or backend access controls.

## Core Concepts

### Risk-Based Authentication

Risk-based authentication evaluates contextual signals associated with a sign-in attempt and determines whether additional verification is necessary.

Cognito uses its threat protection capabilities to assess authentication risk. Depending on the configured protection mode and risk configuration, the service can identify suspicious authentication activity and apply appropriate responses.

Risk evaluation may consider signals such as:

- IP address and associated threat intelligence.
- Device characteristics and device consistency.
- Authentication behavior and suspicious activity patterns.
- Unusual sign-in context.

The exact signals and evaluation behavior are managed by Cognito and should not be treated as a fully transparent or deterministic scoring algorithm.

**When to use it:**

- Applications handling sensitive user information.
- Financial or payment-related applications.
- Enterprise applications with account takeover risk.
- Customer-facing applications with large user populations.
- Systems where applying MFA to every sign-in would create unnecessary friction.

### Risk Levels

Cognito Adaptive Authentication classifies sign-in risk into three levels.

| Risk level | Meaning | Typical response |
|---|---|---|
| Low | Sign-in appears consistent with expected behavior | Allow authentication |
| Medium | Sign-in has suspicious characteristics | Require additional verification |
| High | Sign-in is considered highly suspicious | Block authentication |

The application should configure responses according to its security requirements.

A low-risk classification does not guarantee that an authentication attempt is legitimate. Similarly, a high-risk classification is a security signal rather than proof of malicious intent.

### Adaptive Authentication Responses

Cognito supports configurable responses to detected risk.

| Response | Behavior | Typical use |
|---|---|---|
| No additional action | Continue normal authentication | Low-risk sign-ins |
| MFA | Require an additional authentication factor | Medium-risk sign-ins |
| Block | Deny the authentication attempt | High-risk sign-ins |

The exact available configuration depends on the User Pool threat protection mode and MFA configuration.

For production systems, avoid treating every risk level identically. A graduated response provides stronger protection while reducing unnecessary authentication challenges.

## Cognito Threat Protection Modes

Cognito threat protection provides different levels of monitoring and enforcement.

The available capabilities depend on the selected Cognito threat protection mode and AWS feature availability.

### Audit Mode

Audit mode evaluates authentication activity and records risk-related information without enforcing configured risk responses.

It is useful when introducing adaptive authentication into an existing application.

**Why use it:**

- Understand the risk profile of existing users.
- Identify potential false positives.
- Observe authentication patterns before enforcing controls.
- Validate monitoring and alerting integrations.
- Assess the effect of risk policies before enabling enforcement.

Audit mode should be used during rollout when the impact of enforcement is not yet understood.

### Full-Function Mode

Full-function mode enables threat protection enforcement according to the configured risk responses.

Depending on the configuration, Cognito can allow, challenge, or block authentication attempts based on assessed risk.

**Production considerations:**

- Configure MFA before requiring it for suspicious sign-ins.
- Validate recovery and account verification workflows.
- Monitor authentication failures and challenge completion rates.
- Test legitimate users connecting from new devices or networks.
- Establish a support process for users who cannot complete additional verification.

### Mode Comparison

| Capability | Audit mode | Full-function mode |
|---|---|---|
| Evaluate authentication risk | Yes | Yes |
| Record risk-related events | Yes | Yes |
| Enforce configured risk responses | No | Yes |
| Require additional verification based on risk | No | Yes |
| Block high-risk authentication based on configuration | No | Yes |
| Suitable for initial rollout | Yes | After validation |

Audit mode is useful for observing behavior, while full-function mode is intended for active protection.

## Authentication Risk Evaluation Lifecycle

Adaptive authentication operates as part of the Cognito authentication lifecycle.

A typical sign-in flow looks like this:

```mermaid
sequenceDiagram
    participant Client
    participant Cognito as Cognito User Pool
    participant Risk as Threat Protection
    participant User as User
    participant API as Backend API

    Client->>Cognito: Submit authentication request
    Cognito->>Cognito: Validate credentials
    Cognito->>Risk: Evaluate authentication context
    Risk-->>Cognito: Return risk assessment

    alt Low risk
        Cognito-->>Client: Authentication succeeds
    else Medium risk
        Cognito-->>Client: Additional verification challenge
        Client->>User: Request MFA verification
        User->>Client: Submit verification code
        Client->>Cognito: Respond to challenge
        Cognito-->>Client: Authentication succeeds
    else High risk
        Cognito-->>Client: Authentication denied
    end

    Client->>API: Send access token
    API->>API: Validate token and authorize request
    API-->>Client: Protected resource response
```

The exact challenge sequence depends on the selected authentication flow, MFA configuration, and User Pool settings.

### Authentication Context

Risk evaluation is based on contextual information associated with an authentication attempt.

Important considerations include:

- Whether the device is recognized.
- Whether the IP address has suspicious characteristics.
- Whether the sign-in behavior differs from expected patterns.
- Whether the authentication attempt resembles known attack activity.

Applications should not assume that every signal is exposed as a configurable field or that Cognito publishes its complete risk-scoring algorithm.

## Device Tracking and Remembered Devices

Device tracking allows Cognito to maintain information about devices associated with a user.

This capability can support device recognition and improve authentication decisions.

A remembered device may help reduce unnecessary authentication challenges for legitimate users, depending on the User Pool configuration.

### Device Tracking Concepts

| Concept | Description |
|---|---|
| Device remembering | Allows Cognito to remember user devices |
| Device authentication | Uses device-related information during authentication |
| Device confirmation | Associates a device with a user account |
| Device status | Indicates whether the device is remembered or not |
| Device metadata | Contains device-related attributes maintained by Cognito |

Device tracking and adaptive authentication are related but distinct capabilities. Enabling device tracking does not automatically configure all risk-based authentication behavior.

### Device Tracking Configuration

Device tracking is configured at the User Pool level.

The AWS CLI can be used to inspect or update User Pool configuration.

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id us-east-1_example123
```

Device configuration can be updated using `UpdateUserPool`, but the request must preserve existing User Pool settings that should remain unchanged.

Avoid issuing partial configuration updates without first inspecting the current configuration.

### Production Considerations

- Use device remembering only when it supports a defined security requirement.
- Avoid assuming device recognition is equivalent to MFA.
- Provide account recovery options when a user loses access to a remembered device.
- Test device behavior across browsers, mobile applications, and application reinstalls.
- Avoid storing sensitive device information unnecessarily in application databases.

## MFA Integration

Adaptive authentication can require MFA when a sign-in attempt is classified as suspicious.

MFA adds an independent verification step beyond the user's password.

Cognito supports MFA methods including:

- SMS message MFA.
- Time-based one-time password (TOTP) software tokens.
- Email MFA where supported by the selected Cognito configuration.

The available methods and combinations depend on the User Pool configuration and AWS feature support.

### MFA Configuration

Cognito supports different MFA configurations.

| Configuration | Behavior |
|---|---|
| OFF | MFA is disabled |
| OPTIONAL | Users can configure MFA, but it is not universally required |
| ON | MFA is required according to the User Pool configuration |

Adaptive authentication responses must be compatible with the configured MFA capabilities.

For example, configuring a medium-risk response to require MFA is ineffective if the application cannot complete the required challenge.

### MFA Challenge Lifecycle

```mermaid
sequenceDiagram
    participant App as Application
    participant Cognito as Cognito
    participant User
    participant MFA as MFA Provider

    App->>Cognito: Initiate authentication
    Cognito-->>App: MFA challenge
    App->>User: Request verification
    User->>App: Provide verification code
    App->>Cognito: Respond to authentication challenge
    Cognito->>MFA: Validate verification
    MFA-->>Cognito: Verification result

    alt Verification successful
        Cognito-->>App: Authentication result and tokens
    else Verification failed
        Cognito-->>App: Challenge failure
    end
```

The actual challenge names and API calls depend on the authentication flow and MFA method.

### Production Recommendations

- Prefer TOTP or other supported phishing-resistant authentication options where appropriate.
- Avoid relying exclusively on SMS for high-value accounts.
- Configure account recovery independently from MFA enrollment.
- Monitor MFA challenge failures and repeated verification attempts.
- Ensure support personnel cannot bypass MFA without an auditable process.
- Test MFA enrollment, verification, reset, and recovery workflows.

## Configuring Adaptive Authentication

Adaptive authentication is configured through the Cognito User Pool threat protection settings.

The configuration process generally involves:

1. Selecting a threat protection mode.
2. Configuring risk-based responses.
3. Configuring MFA methods and availability.
4. Enabling device tracking if required.
5. Reviewing authentication event logging.
6. Testing expected behavior before enforcement.

### AWS Management Console

Navigate to:

1. Amazon Cognito.
2. User Pools.
3. Select the target User Pool.
4. Open the threat protection configuration.
5. Select the appropriate protection mode.
6. Configure responses for low-, medium-, and high-risk sign-ins.
7. Save and validate the configuration.

The console labels and available options may change as AWS updates Cognito.

### AWS CLI

Inspect the current User Pool configuration:

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id us-east-1_example123 \
  --query 'UserPool.{Id:Id,Name:Name,Policies:Policies,MFAConfiguration:MfaConfiguration,ThreatProtection:UserPoolAddOns}'
```

The `UserPoolAddOns` configuration exposes the threat protection mode.

An illustrative configuration fragment is:

```json
{
  "UserPoolAddOns": {
    "AdvancedSecurityMode": "ENFORCED"
  }
}
```

Supported values for `AdvancedSecurityMode` include:

| Value | Meaning |
|---|---|
| `OFF` | Advanced security is disabled |
| `AUDIT` | Evaluate and record risk without enforcing risk responses |
| `ENFORCED` | Enforce configured threat protection responses |

The exact capabilities available through the selected mode should be verified against the current Cognito API and pricing configuration.

### Updating User Pool Configuration

An update can be performed using the AWS CLI:

```bash
aws cognito-idp update-user-pool \
  --user-pool-id us-east-1_example123 \
  --user-pool-add-ons AdvancedSecurityMode=ENFORCED
```

**Important:** `UpdateUserPool` is a configuration update API. Do not assume omitted settings will be preserved automatically. Before applying an update, retrieve the complete current configuration and include the settings that must remain unchanged.

For production deployments, prefer infrastructure as code rather than manual configuration changes.

## Infrastructure as Code

Threat protection should be managed through the same deployment process as other security-sensitive User Pool settings.

Amazon Cognito User Pools can be managed using AWS CloudFormation, AWS CDK, and Terraform.

### CloudFormation

An illustrative User Pool configuration:

```yaml
Resources:
  ApplicationUserPool:
    Type: AWS::Cognito::UserPool
    Properties:
      UserPoolName: application-users

      UserPoolAddOns:
        AdvancedSecurityMode: ENFORCED

      MfaConfiguration: OPTIONAL

      EnabledMfas:
        - SOFTWARE_TOKEN_MFA
```

This configuration enables enforced advanced security and optional software-token MFA.

The example does not configure the complete adaptive authentication policy. Risk-based responses and other threat protection settings must also be configured through the supported User Pool configuration interfaces.

Validate the CloudFormation resource schema and current Cognito capabilities before deployment.

### Terraform

An illustrative Terraform configuration:

```hcl
resource "aws_cognito_user_pool" "application" {
  name = "application-users"

  mfa_configuration = "OPTIONAL"

  software_token_mfa_configuration {
    enabled = true
  }

  user_pool_add_ons {
    advanced_security_mode = "ENFORCED"
  }
}
```

The Terraform provider version must support the required Cognito configuration.

For production deployments:

- Pin provider versions.
- Review plan output before applying changes.
- Avoid modifying security settings outside the infrastructure deployment pipeline.
- Protect Terraform state because it may contain sensitive configuration.
- Test configuration changes in a non-production User Pool.
- Validate that risk responses are configured in addition to enabling the threat protection mode.

## Backend Integration

Adaptive authentication is primarily enforced by Cognito. Backend services should consume the resulting authentication tokens and apply independent authorization rules.

A typical architecture consists of:

- A frontend application that initiates authentication.
- Cognito User Pools that authenticate users and apply risk-based controls.
- An API Gateway or application backend that validates tokens.
- Backend services that enforce business authorization.
- Monitoring infrastructure that collects authentication and application events.

```mermaid
flowchart LR
    A[Web or Mobile Client] --> B[Amazon Cognito]
    B --> C[Adaptive Authentication]
    C --> D[Authentication Tokens]
    D --> E[API Gateway or Nginx]
    E --> F[FastAPI or Django]
    F --> G[Authorization Layer]
    G --> H[(PostgreSQL)]
    F --> I[Redis]
    B --> J[CloudWatch and Security Events]
```

### Token Validation

After successful authentication, Cognito issues tokens according to the configured authentication flow.

Backend services should validate:

- Token signature.
- Issuer.
- Expiration.
- Token use.
- Client ID or audience, as appropriate.
- Required scopes and claims.

Do not assume that receiving a valid token means the user is authorized to perform every operation.

Adaptive authentication controls whether a user can authenticate. Backend authorization determines what an authenticated user can access.

### FastAPI Example

The following example validates Cognito JWTs using the User Pool's JSON Web Key Set (JWKS).

Install dependencies:

```bash
pip install fastapi uvicorn "PyJWT[crypto]" httpx
```

Implementation:

```python
import os

import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from jwt import PyJWKClient

app = FastAPI()

region = os.environ["AWS_REGION"]
user_pool_id = os.environ["COGNITO_USER_POOL_ID"]
client_id = os.environ["COGNITO_APP_CLIENT_ID"]

issuer = (
    f"https://cognito-idp.{region}.amazonaws.com/"
    f"{user_pool_id}"
)

jwks_url = f"{issuer}/.well-known/jwks.json"

jwks_client = PyJWKClient(jwks_url)
bearer_scheme = HTTPBearer()


def validate_access_token(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
):
    token = credentials.credentials

    try:
        signing_key = jwks_client.get_signing_key_from_jwt(token)

        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            issuer=issuer,
            options={
                "require": ["exp", "iat", "iss", "token_use"],
            },
        )

        if claims.get("token_use") != "access":
            raise HTTPException(
                status_code=401,
                detail="Invalid token type",
            )

        if claims.get("client_id") != client_id:
            raise HTTPException(
                status_code=401,
                detail="Invalid application client",
            )

        return claims

    except HTTPException:
        raise

    except jwt.PyJWTError:
        raise HTTPException(
            status_code=401,
            detail="Invalid or expired access token",
        ) from None


@app.get("/protected")
async def protected_endpoint(
    claims: dict = Depends(validate_access_token),
):
    return {
        "message": "Authenticated request",
        "username": claims.get("username"),
    }
```

This example demonstrates token validation, not complete production authorization.

For production systems:

- Cache JWKS keys rather than fetching them for every request.
- Handle key rotation and unknown signing key IDs.
- Apply request timeouts to JWKS retrieval.
- Validate required scopes and application-specific permissions.
- Avoid logging raw JWTs.
- Use a maintained JWT library and keep dependencies updated.
- Consider API Gateway Cognito authorizers where appropriate.

### Django and Django REST Framework

A Django backend can use the same JWT validation principles.

A typical implementation should:

1. Extract the bearer token from the request.
2. Validate its signature using Cognito JWKS.
3. Validate issuer and expiration.
4. Confirm the token is an access token.
5. Validate the expected application client.
6. Map Cognito claims to an application user or authorization context.
7. Enforce endpoint permissions.

Keep token validation separate from business authorization.

For example, a valid Cognito access token may establish the caller's identity, while Django REST Framework permissions determine whether that caller can access a particular order, account, or administrative endpoint.

## Authentication Flow Compatibility

Cognito supports multiple authentication flows. Adaptive authentication behavior depends on the selected flow and supported threat protection capabilities.

| Authentication flow | Description | Engineering consideration |
|---|---|---|
| User password authentication | Uses username and password | Validate risk-based challenge behavior |
| SRP authentication | Uses Secure Remote Password protocol | Ensure the client supports required challenges |
| Custom authentication | Uses Lambda-defined challenges | Validate compatibility with threat protection |
| Hosted UI and managed login | Delegates sign-in interaction to Cognito | Test configured MFA and risk responses |
| OAuth 2.0 authorization code flow | Uses browser-based authorization | Keep tokens and redirect handling secure |

Not every authentication flow exposes identical challenge behavior.

Before choosing a flow, verify that the required adaptive authentication capabilities are supported for that flow and application type.

### Custom Authentication Considerations

Custom authentication flows use Cognito Lambda triggers to implement application-specific challenge logic.

They should not be treated as a replacement for Cognito's built-in threat protection.

When combining custom authentication with adaptive authentication:

- Verify supported feature combinations.
- Avoid implementing duplicate risk evaluation without a clear requirement.
- Ensure custom challenges do not bypass required MFA.
- Keep challenge state short-lived.
- Protect challenge responses from replay.
- Test failure and retry behavior.

## Monitoring and Observability

Adaptive authentication requires monitoring beyond successful login counts.

Authentication security signals should be correlated with application activity to identify suspicious patterns.

### Important Metrics

| Metric or signal | Why it matters |
|---|---|
| Authentication success rate | Detects changes in normal sign-in behavior |
| Authentication failure rate | Identifies credential failures and possible attacks |
| MFA challenge rate | Shows how frequently additional verification is required |
| MFA completion rate | Helps identify user friction or delivery problems |
| High-risk sign-in events | Indicates potentially malicious activity |
| Account lockout or throttling events | Helps identify abuse patterns |
| New device activity | Provides context for unusual authentication behavior |

### CloudWatch Integration

Cognito authentication events can be monitored through the supported logging and threat protection integrations.

Depending on the configured capabilities, threat protection events may be available through Cognito event logging and associated AWS monitoring services.

Use CloudWatch dashboards and alarms to monitor:

- Authentication failures.
- Elevated MFA challenge activity.
- Suspicious authentication events.
- Changes in sign-in volume.
- Authentication service errors.

Avoid assuming that every risk evaluation signal is automatically available as a CloudWatch metric. Inspect the event schema and configure log ingestion or metric filters where required.

### Security Event Processing

For larger systems, authentication events can be forwarded to a centralized security pipeline.

```mermaid
flowchart TD
    A[Cognito Authentication Events] --> B[Event Logging]
    B --> C[CloudWatch]
    C --> D[Subscription or Export Pipeline]
    D --> E[Amazon Kinesis or SQS]
    E --> F[Security Event Processor]
    F --> G[Alerting and SIEM]
    F --> H[Security Analytics Storage]
```

A security event processor can correlate authentication activity with application-level events, such as password changes, payment updates, or account recovery attempts.

Use asynchronous processing for analytics and alerting rather than adding unnecessary latency to the authentication path.

## Security Best Practices

Adaptive authentication should be one layer in a broader identity security architecture.

### Account Protection

- Enable threat protection according to the application's risk profile.
- Use MFA for sensitive accounts and operations.
- Prefer stronger MFA methods where supported.
- Enforce secure password policies.
- Protect account recovery workflows.
- Monitor suspicious login and password reset activity.
- Apply rate limits to application authentication endpoints where appropriate.

### Token Security

- Validate tokens on every protected backend request.
- Use access tokens for API authorization.
- Keep token lifetimes appropriate to application risk.
- Avoid storing tokens in insecure browser storage.
- Use secure cookie settings when implementing cookie-based sessions.
- Validate issuer, audience or client ID, expiration, and token use.
- Do not trust user identity claims without validating the token signature.

### Network and Application Security

- Use HTTPS for all authentication and API communication.
- Apply appropriate CORS policies.
- Avoid exposing administrative Cognito APIs to untrusted clients.
- Use least-privilege IAM permissions for backend services.
- Protect Lambda trigger permissions and execution roles.
- Keep secrets out of source code and container images.
- Monitor account recovery and MFA reset operations.

### Adaptive Authentication Is Not Authorization

A common design mistake is assuming that successful adaptive authentication makes every subsequent API request safe.

Adaptive authentication evaluates the sign-in attempt. It does not replace:

- Role-based access control.
- Attribute-based access control.
- Resource ownership validation.
- Tenant isolation.
- Business-level permission checks.
- API rate limiting.
- Transaction-level risk controls.

For example, a low-risk sign-in does not mean the user should automatically be allowed to modify another customer's account.

## Scalability and Reliability

Cognito manages the authentication and risk evaluation infrastructure, reducing the need to operate a custom authentication risk engine.

However, the application remains responsible for reliable integration.

### Scalability Considerations

- Use Cognito rather than implementing password verification and risk scoring independently.
- Keep backend token validation efficient through JWKS caching.
- Avoid calling Cognito APIs unnecessarily for every authenticated API request.
- Use asynchronous pipelines for authentication analytics.
- Separate authentication availability from downstream analytics availability.
- Design frontend challenge handling to support retries and interrupted sessions.

### Reliability Considerations

- Handle authentication challenge failures explicitly.
- Provide recovery paths for users who lose access to MFA devices.
- Avoid retrying invalid credentials indefinitely.
- Design client applications to handle expired sessions.
- Monitor Cognito service errors and AWS service health.
- Test behavior when logging or analytics integrations are temporarily unavailable.

Risk evaluation and authentication should not be coupled to an application-owned analytics service unless the architecture explicitly requires it.

### Disaster Recovery

Cognito User Pools are Regional resources. A multi-Region architecture requires deliberate planning.

Consider:

- Provisioning equivalent User Pool configurations in the recovery Region.
- Managing app clients, domains, identity providers, and trigger integrations.
- Planning user migration or account synchronization.
- Replicating required application-side identity metadata.
- Updating application configuration and issuer validation during failover.
- Testing DNS, redirect URI, and token issuer changes.
- Documenting recovery procedures for authentication dependencies.

A User Pool in one Region should not be assumed to replicate automatically to another Region.

## Cost Considerations

Cognito pricing depends on the selected features, usage, and AWS pricing model.

Advanced security and threat protection capabilities may introduce additional charges beyond basic User Pool usage.

Evaluate:

- Monthly active users.
- Advanced security or threat protection pricing.
- Authentication volume and expected growth.
- SMS delivery charges for SMS MFA.
- Email delivery costs.
- CloudWatch log ingestion and retention.
- Downstream event processing and storage costs.

Before enabling enforcement in production, review the current Amazon Cognito pricing page and estimate costs using realistic authentication volumes.

Avoid enabling expensive security features without understanding their usage model, but do not disable important protections solely to reduce cost without evaluating the resulting risk.

## Testing Strategy

Adaptive authentication should be tested across normal, suspicious, and recovery scenarios.

### Test Scenarios

| Scenario | Expected behavior |
|---|---|
| Normal sign-in from a recognized environment | Authentication proceeds according to policy |
| Sign-in from a new device | Behavior follows configured device and risk policies |
| Suspicious authentication activity | Risk-based response is applied |
| Medium-risk sign-in | Additional verification is required when configured |
| High-risk sign-in | Authentication is blocked when configured |
| MFA verification failure | Authentication does not complete |
| MFA device unavailable | Recovery process is available |
| Expired access token | Backend rejects the request |
| Invalid token signature | Backend rejects the request |
| Authentication event logging failure | Authentication and analytics behavior follow the designed failure policy |

### Test Environments

Use separate User Pools for development, staging, and production.

Do not generate suspicious traffic against real customer accounts to test threat detection.

Use controlled test accounts and AWS-supported testing procedures. Validate enforcement behavior in a non-production environment before changing production policies.

### Deployment Checklist

- [ ] Threat protection mode is explicitly configured.
- [ ] Risk-based responses are configured and reviewed.
- [ ] MFA methods are enabled and tested.
- [ ] Device tracking is enabled only when required.
- [ ] Authentication flows support the intended challenge behavior.
- [ ] Account recovery has been tested.
- [ ] Backend token validation is implemented.
- [ ] API authorization is independent of authentication.
- [ ] Authentication events are monitored.
- [ ] Security alerts and operational dashboards are configured.
- [ ] Infrastructure configuration is version-controlled.
- [ ] Cost implications have been reviewed.
- [ ] Multi-Region recovery requirements are documented.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Enabling enforcement without observing audit events | Legitimate users may experience unexpected challenges | Start with audit mode and review observed behavior |
| Treating low risk as proof of identity safety | Risk assessment is probabilistic | Continue validating tokens and enforcing authorization |
| Configuring MFA responses without enabling MFA | Required challenges may not be satisfiable | Configure and test compatible MFA methods |
| Assuming device tracking enables adaptive authentication | Device tracking and threat protection are separate capabilities | Configure both according to the security design |
| Assuming every authentication flow behaves identically | Challenge behavior varies by flow | Validate the selected flow end to end |
| Relying on SMS as the only MFA option | SMS has security and delivery limitations | Offer stronger supported MFA methods |
| Ignoring account recovery | Users can become permanently locked out | Design secure recovery and support procedures |
| Trusting JWT claims without signature validation | Tokens can be forged or modified | Validate signature, issuer, expiration, and token use |
| Treating authentication as authorization | Authenticated users may access unauthorized resources | Enforce application-level permissions |
| Updating User Pools with incomplete configuration | Existing settings may be unintentionally changed | Retrieve and preserve required configuration |
| Assuming cross-Region replication | User Pools are Regional resources | Build and test an explicit recovery architecture |
| Ignoring security event costs | Logging and analytics can grow significantly | Define retention, filtering, and ingestion policies |

## Interview Questions

### What is Amazon Cognito Adaptive Authentication?

It is a risk-based authentication capability in Cognito User Pools that evaluates sign-in context and applies configurable responses such as allowing authentication, requiring MFA, or blocking suspicious attempts.

### What is the difference between traditional authentication and adaptive authentication?

Traditional authentication primarily validates credentials. Adaptive authentication additionally evaluates contextual risk signals and can apply stronger verification when a sign-in appears suspicious.

### What are the Cognito risk levels?

Cognito uses low, medium, and high risk classifications. Applications can configure different responses for each classification.

### What is the difference between audit mode and full-function mode?

Audit mode evaluates and records risk without enforcing configured risk responses. Full-function mode enforces the configured threat protection responses.

### Does adaptive authentication replace MFA?

No. Adaptive authentication can use MFA as an additional verification response. MFA remains an independent authentication factor and must be configured appropriately.

### Does device tracking automatically enable adaptive authentication?

No. Device tracking and threat protection are distinct capabilities. Device information can contribute to authentication context, but device tracking alone does not enable the complete adaptive authentication feature.

### Does a successful adaptive authentication check guarantee that a user is authorized?

No. Authentication establishes identity, while authorization determines which resources and operations that identity can access. Backend services must enforce authorization independently.

### Should adaptive authentication be enabled directly in production?

For an existing application, begin by observing authentication risk in audit mode. Review events, validate expected behavior, test MFA and recovery flows, and then move to enforcement through a controlled deployment.

### How should adaptive authentication be integrated with FastAPI or Django?

Cognito handles authentication and risk evaluation. The backend validates Cognito access tokens using the User Pool issuer and JWKS, then applies application-specific authorization rules.

### What should be monitored after enabling adaptive authentication?

Monitor authentication failures, risk-related events, MFA challenge rates, challenge completion, suspicious sign-in patterns, and account recovery activity. Correlate these events with application security logs.

## Key Takeaways

- Cognito Adaptive Authentication evaluates sign-in context and applies risk-based authentication responses.
- Low-, medium-, and high-risk classifications support graduated responses such as allowing authentication, requiring MFA, or blocking sign-in.
- Audit mode helps validate risk behavior before enabling enforcement through full-function mode.
- Adaptive authentication does not replace MFA, JWT validation, backend authorization, or account recovery controls.
- Production deployments require monitoring, controlled rollout, secure infrastructure configuration, cost assessment, and an explicit multi-Region recovery strategy.