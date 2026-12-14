# 02- Cognito Authentication Triggers

## Overview

Amazon Cognito Authentication Triggers are AWS Lambda functions invoked by Cognito User Pools at specific points in the authentication and user lifecycle.

They allow applications to customize authentication behavior without implementing and operating a complete identity management system.

For example, an application can use Cognito triggers to:

- Validate additional authentication requirements.
- Implement custom authentication challenges.
- Enrich user attributes during registration.
- Customize verification messages.
- Add application-specific claims to issued tokens.
- Integrate authentication with external systems.
- Perform post-authentication auditing.
- Synchronize user information with application databases.

Cognito invokes the configured Lambda function when the corresponding trigger event occurs. The function receives an event containing user, request, response, and trigger-specific information. It can modify supported response fields and return the event to Cognito.

Authentication triggers are particularly useful when built-in Cognito behavior is insufficient and application-specific logic must participate in the identity lifecycle.

## Cognito Trigger Architecture

Cognito User Pools support multiple Lambda trigger categories covering authentication, registration, messaging, and token generation.

```mermaid
flowchart TD
    A[Client Application] --> B[Amazon Cognito User Pool]

    B --> C[Authentication Triggers]
    B --> D[Registration Triggers]
    B --> E[Messaging Triggers]
    B --> F[Token Generation Triggers]

    C --> G[AWS Lambda]
    D --> G
    E --> G
    F --> G

    G --> H[Application Services]
    G --> I[(PostgreSQL)]
    G --> J[External Identity Provider]

    B --> K[Authentication Result]
    K --> A
```

A trigger is configured on a User Pool and associated with a Lambda function.

The integration follows this general lifecycle:

1. A client initiates an operation against Cognito.
2. Cognito identifies whether a configured trigger applies.
3. Cognito invokes the associated Lambda function.
4. Lambda receives a trigger event.
5. The function executes application-specific logic.
6. Lambda returns the event with supported response fields.
7. Cognito continues, modifies, or rejects the operation according to the trigger contract.

Not every trigger can modify every part of the event. The supported request and response fields depend on the trigger type and version.

## Cognito Trigger Categories

Cognito provides several trigger categories.

| Category | Purpose | Common triggers |
|---|---|---|
| Authentication | Customize sign-in and authentication challenges | Pre authentication, post authentication, custom challenge triggers |
| Registration | Customize user creation and confirmation | Pre sign-up, post confirmation |
| Messaging | Customize verification and authentication messages | Custom message |
| Token generation | Customize claims and scopes in issued tokens | Pre token generation |
| User migration | Migrate users from an external or legacy directory | Migrate user |
| User attribute validation | Customize selected attribute validation behavior | Pre sign-up and related lifecycle triggers |

The trigger set and supported versions vary by feature. Verify the current Cognito trigger documentation before designing an integration around a specific event.

## Authentication Triggers

Authentication triggers execute during the sign-in process.

They are useful for adding application-specific checks and custom authentication behavior.

### Pre Authentication

The pre-authentication trigger runs before Cognito completes authentication.

It can perform additional checks before the authentication attempt proceeds.

**Use cases:**

- Reject users who are disabled in an external application system.
- Enforce application-specific account eligibility.
- Validate business rules associated with a user account.
- Record security-related authentication attempts.

The trigger receives information about the user and authentication request.

Example event structure:

```json
{
  "version": "1",
  "triggerSource": "PreAuthentication_Authentication",
  "region": "us-east-1",
  "userPoolId": "us-east-1_example123",
  "userName": "user@example.com",
  "request": {
    "userAttributes": {
      "email": "user@example.com",
      "email_verified": "true"
    },
    "validationData": {
      "application": "customer-portal"
    },
    "clientMetadata": {}
  },
  "response": {}
}
```

The exact event fields depend on the authentication flow and trigger source.

#### Python Implementation

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    username = event["userName"]
    attributes = event.get("request", {}).get("userAttributes", {})

    email = attributes.get("email")

    logger.info(
        "Pre-authentication check initiated",
        extra={
            "username": username,
            "email_present": bool(email),
        },
    )

    if attributes.get("custom:account_status") == "suspended":
        raise Exception("Account is not permitted to authenticate")

    return event
```

In this example, authentication is rejected when the user's Cognito attributes indicate a suspended account.

For production systems, an authoritative account status should generally be maintained in a trusted application or identity system rather than relying on a client-controlled value.

**Important considerations:**

- Do not trust arbitrary client metadata for authorization decisions.
- Avoid slow external API calls in the authentication path.
- Use explicit timeouts when calling external services.
- Keep the trigger idempotent.
- Avoid logging passwords, tokens, or sensitive attributes.
- Treat trigger failures as authentication availability risks.

### Post Authentication

The post-authentication trigger runs after Cognito successfully authenticates a user.

It is commonly used for post-login processing.

**Use cases:**

- Record successful authentication events.
- Update application-level login metadata.
- Publish security audit events.
- Trigger asynchronous analytics processing.
- Synchronize non-critical application information.

Example:

```python
import json
import logging
import os

import boto3

logger = logging.getLogger()
logger.setLevel(logging.INFO)

events = boto3.client("events")
event_bus_name = os.environ["EVENT_BUS_NAME"]


def lambda_handler(event, context):
    detail = {
        "user_pool_id": event["userPoolId"],
        "username": event["userName"],
        "trigger_source": event["triggerSource"],
    }

    response = events.put_events(
        Entries=[
            {
                "Source": "application.cognito",
                "DetailType": "UserAuthenticated",
                "Detail": json.dumps(detail),
                "EventBusName": event_bus_name,
            }
        ]
    )

    if response.get("FailedEntryCount", 0) > 0:
        logger.error("Failed to publish authentication event")

    return event
```

This example publishes an event to Amazon EventBridge.

The Lambda execution role requires permission to call `events:PutEvents` on the target event bus.

For non-critical analytics, consider whether publishing failures should fail the authentication operation. If authentication must remain available during analytics outages, design an independent event delivery mechanism and define an explicit failure policy.

### Custom Authentication Challenge Triggers

Cognito supports custom authentication flows through three Lambda triggers:

- Define Auth Challenge.
- Create Auth Challenge.
- Verify Auth Challenge Response.

Together, these triggers implement an application-defined challenge lifecycle.

They are useful when standard username/password and MFA flows do not satisfy the application's authentication requirements.

Examples include:

- Custom one-time password challenges.
- External identity verification.
- Application-specific verification workflows.
- Additional challenge steps for selected users.

These triggers should not be used to implement a weaker alternative to established authentication methods.

#### Define Auth Challenge

The Define Auth Challenge trigger determines what Cognito should do next in a custom authentication flow.

It examines the session history and selects the next challenge or authentication outcome.

Typical response fields include:

- `challengeName`
- `issueTokens`
- `failAuthentication`

Example:

```python
def lambda_handler(event, context):
    session = event.get("request", {}).get("session", [])

    if not session:
        event["response"]["challengeName"] = "CUSTOM_CHALLENGE"
        event["response"]["issueTokens"] = False
        event["response"]["failAuthentication"] = False

    elif session[-1].get("challengeResult") is True:
        event["response"]["issueTokens"] = True
        event["response"]["failAuthentication"] = False

    else:
        event["response"]["issueTokens"] = False
        event["response"]["failAuthentication"] = True

    return event
```

This simplified example issues tokens after a successful challenge response and fails authentication otherwise.

Production implementations must account for retries, challenge attempt limits, challenge names, and the full session history.

#### Create Auth Challenge

The Create Auth Challenge trigger generates the challenge presented to the user.

It can populate challenge parameters and private challenge parameters.

- `publicChallengeParameters` are returned to the client.
- `privateChallengeParameters` are retained by Cognito for challenge verification.
- `challengeMetadata` can identify the challenge instance or type.

Example:

```python
import secrets


def lambda_handler(event, context):
    code = f"{secrets.randbelow(1_000_000):06d}"

    event["response"]["publicChallengeParameters"] = {
        "challengeType": "EMAIL_OTP"
    }

    event["response"]["privateChallengeParameters"] = {
        "expectedCode": code
    }

    event["response"]["challengeMetadata"] = "EMAIL_OTP"

    return event
```

This example illustrates challenge parameter generation only. It does not deliver the OTP to the user.

A production implementation must securely deliver the code through an approved communication service and implement expiration, replay prevention, attempt limits, and rate limiting.

Do not expose the expected OTP in public challenge parameters or client metadata.

#### Verify Auth Challenge Response

The Verify Auth Challenge Response trigger validates the user's challenge answer.

It compares the submitted answer with the expected challenge information retained in the private challenge parameters.

Example:

```python
import hmac


def lambda_handler(event, context):
    private_parameters = (
        event.get("request", {})
        .get("privateChallengeParameters", {})
    )

    expected_code = private_parameters.get("expectedCode")
    submitted_code = (
        event.get("request", {})
        .get("challengeAnswer")
    )

    is_valid = (
        expected_code is not None
        and submitted_code is not None
        and hmac.compare_digest(
            str(expected_code),
            str(submitted_code),
        )
    )

    event["response"]["answerCorrect"] = is_valid

    return event
```

This example demonstrates comparison only. A production OTP implementation must use a durable, secure challenge-delivery and verification design.

In particular:

- Store challenge state securely when it must survive beyond a single invocation.
- Associate challenges with a user and authentication session.
- Enforce expiration.
- Prevent replay.
- Apply attempt limits.
- Avoid storing plaintext OTPs in logs or general-purpose databases.
- Use cryptographically secure random generation.
- Consider the operational and delivery risks of SMS and email OTPs.

#### Custom Authentication Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant Define as Define Auth Challenge
    participant Create as Create Auth Challenge
    participant Verify as Verify Auth Challenge Response
    participant User

    Client->>Cognito: InitiateAuth
    Cognito->>Define: Inspect authentication session
    Define-->>Cognito: Request custom challenge

    Cognito->>Create: Generate challenge
    Create-->>Cognito: Challenge parameters
    Cognito-->>Client: Challenge details

    Client->>User: Request challenge response
    User->>Client: Submit answer

    Client->>Cognito: RespondToAuthChallenge
    Cognito->>Verify: Validate answer
    Verify-->>Cognito: Answer result

    Cognito->>Define: Evaluate updated session

    alt Challenge successful
        Define-->>Cognito: Issue tokens
        Cognito-->>Client: Authentication tokens
    else Challenge failed
        Define-->>Cognito: Continue or fail
        Cognito-->>Client: Next challenge or failure
    end
```

Custom authentication flows require the client to handle Cognito challenge responses correctly. A backend or frontend implementation must preserve the Cognito session value between challenge requests.

## Registration Triggers

Registration triggers customize user creation and confirmation behavior.

### Pre Sign-up

The pre-sign-up trigger executes before Cognito creates a user through supported sign-up operations.

It can validate registration rules and configure selected confirmation behavior.

**Use cases:**

- Validate an invitation code.
- Restrict registration to approved email domains.
- Enforce organization-specific registration policies.
- Automatically confirm users under controlled conditions.
- Automatically verify selected attributes when the application has independently established their validity.

Example:

```python
ALLOWED_DOMAINS = {
    "example.com",
    "partner.example.com",
}


def lambda_handler(event, context):
    email = (
        event.get("request", {})
        .get("userAttributes", {})
        .get("email", "")
    )

    domain = email.rpartition("@")[2].lower()

    if domain not in ALLOWED_DOMAINS:
        raise Exception("Registration is not permitted for this email domain")

    event["response"]["autoConfirmUser"] = False
    event["response"]["autoVerifyEmail"] = False

    return event
```

This example restricts registration to approved domains.

Do not automatically verify an email address merely because its domain is trusted. Verification should represent evidence that the user controls the address.

The pre-sign-up trigger supports response flags such as:

| Response field | Purpose |
|---|---|
| `autoConfirmUser` | Automatically confirms the user |
| `autoVerifyEmail` | Marks the email attribute as verified |
| `autoVerifyPhone` | Marks the phone number as verified |

These flags must be used only when the application has a valid reason to assert the corresponding state.

### Post Confirmation

The post-confirmation trigger runs after a user is confirmed.

It is useful for provisioning application-side records and initiating downstream workflows.

**Use cases:**

- Create an application profile.
- Initialize tenant membership.
- Create onboarding records.
- Publish a user registration event.
- Synchronize user metadata with another service.

Example:

```python
import os

import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["USER_TABLE"])


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})
    user_sub = attributes["sub"]

    table.put_item(
        Item={
            "user_id": user_sub,
            "email": attributes.get("email", ""),
            "status": "ACTIVE",
        },
        ConditionExpression="attribute_not_exists(user_id)",
    )

    return event
```

The example uses the Cognito `sub` as the application identity key.

A conditional write helps prevent duplicate profile creation when the same event is processed more than once.

**Production considerations:**

- Use `sub` as a stable Cognito user identifier rather than relying on email addresses.
- Make provisioning idempotent.
- Handle transient database failures.
- Define reconciliation for users confirmed in Cognito but not provisioned in the application database.
- Avoid performing long-running onboarding operations synchronously.

Post-confirmation triggers can run for different confirmation-related operations, including sign-up confirmation and certain administrative confirmation paths. Inspect `triggerSource` before applying operation-specific logic.

## Messaging Triggers

### Custom Message

The custom-message trigger allows applications to customize Cognito messages sent for supported operations.

Common scenarios include:

- Sign-up verification.
- Resending verification codes.
- Forgot-password messages.
- Authentication-related verification messages.
- User invitation messages.

The trigger can customize message content and subject where supported.

Example:

```python
def lambda_handler(event, context):
    code = event["request"]["codeParameter"]
    username = event["userName"]

    event["response"]["emailSubject"] = "Verify your account"

    event["response"]["emailMessage"] = (
        f"Hello {username}, "
        f"your verification code is {code}. "
        "Do not share this code with anyone."
    )

    return event
```

The code parameter is a Cognito substitution placeholder. Cognito replaces it with the actual verification code when sending the message.

The custom-message trigger does not itself send the email or SMS. Cognito handles message delivery through its configured messaging infrastructure.

**Production considerations:**

- Escape user-controlled content before inserting it into HTML messages.
- Keep messages concise and clear.
- Do not log verification codes.
- Ensure the message includes the required Cognito code placeholder.
- Test templates for each supported trigger source.
- Configure appropriate email delivery and sender identities.
- Monitor delivery failures and throttling.

## Token Generation Triggers

### Pre Token Generation

The pre-token-generation trigger executes during token generation and allows applications to customize supported token claims and scopes.

It is useful when application-specific identity information must be included in Cognito-issued tokens.

Typical use cases include:

- Adding tenant identifiers.
- Adding application roles.
- Adding entitlement information.
- Customizing selected claims.
- Controlling selected OAuth scopes where supported by the trigger version.

For example, a multi-tenant application may need a tenant identifier in the access token so backend services can apply tenant isolation.

#### Python Implementation

```python
def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})

    tenant_id = attributes.get("custom:tenant_id")
    role = attributes.get("custom:role")

    claims = {}

    if tenant_id:
        claims["tenant_id"] = tenant_id

    if role:
        claims["application_role"] = role

    event["response"] = {
        "claimsAndScopeOverrideDetails": {
            "accessTokenGeneration": {
                "claimsToAddOrOverride": claims
            }
        }
    }

    return event
```

This example illustrates access-token claim customization using the newer response structure.

The supported response structure depends on the configured pre-token-generation event version. Older event versions use different response fields and have different capabilities.

#### Token Generation Event Versions

| Event version | General capability |
|---|---|
| `V1_0` | Basic ID token claim customization |
| `V2_0` | Supports access token customization in addition to ID token customization |
| `V3_0` | Extends supported customization capabilities for machine-to-machine client credentials flows |

The supported versions and feature availability depend on the Cognito User Pool configuration and feature plan.

Review the current AWS documentation before selecting an event version.

#### Security Considerations

Token claims are security-sensitive because downstream services may use them for authorization.

- Derive roles and tenant membership from trusted server-side data.
- Never trust client-supplied role or tenant values.
- Keep tokens small.
- Avoid placing secrets or sensitive personal data in claims.
- Consider token lifetime when changing user permissions.
- Ensure backend services validate the token before trusting its claims.
- Define how permission changes invalidate or supersede previously issued tokens.

A token containing a role claim does not automatically enforce that role. Every backend service must implement the corresponding authorization checks.

## User Migration Trigger

### Migrate User

The migrate-user trigger supports gradual migration from a legacy user directory into Cognito.

It can be invoked during authentication or password-recovery operations for users who do not yet exist in the Cognito User Pool.

Typical migration scenarios include:

- Moving users from a legacy authentication database.
- Migrating users from a custom identity service.
- Replacing an older authentication platform.
- Moving user accounts without forcing an immediate password reset for every user.

The trigger can retrieve a user from the legacy directory and return user attributes to Cognito.

For authentication-based migration, the function can validate the supplied password against the legacy authentication system.

#### Migration Flow

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant Lambda as Migrate User Lambda
    participant Legacy as Legacy Identity Store

    Client->>Cognito: Sign in with legacy credentials
    Cognito->>Lambda: Invoke migrate-user trigger
    Lambda->>Legacy: Retrieve user and validate credentials
    Legacy-->>Lambda: User data and validation result

    alt Valid credentials
        Lambda-->>Cognito: Return user attributes
        Cognito->>Cognito: Create Cognito user
        Cognito-->>Client: Continue authentication
    else Invalid credentials
        Lambda-->>Cognito: Reject migration
        Cognito-->>Client: Authentication failure
    end
```

#### Python Example

```python
import os

import httpx


LEGACY_AUTH_URL = os.environ["LEGACY_AUTH_URL"]


def lambda_handler(event, context):
    if event.get("triggerSource") != "UserMigration_Authentication":
        raise Exception("Unsupported migration operation")

    username = event["userName"]
    password = event["request"].get("password")

    if not password:
        raise Exception("Authentication failed")

    with httpx.Client(timeout=3.0) as client:
        response = client.post(
            f"{LEGACY_AUTH_URL}/authenticate",
            json={
                "username": username,
                "password": password,
            },
        )

    if response.status_code != 200:
        raise Exception("Authentication failed")

    user = response.json()

    event["response"]["userAttributes"] = {
        "email": user["email"],
        "email_verified": "true" if user["email_verified"] else "false",
    }

    event["response"]["finalUserStatus"] = "CONFIRMED"
    event["response"]["messageAction"] = "SUPPRESS"

    return event
```

This is an illustrative integration contract. The legacy authentication service must securely validate credentials, and the returned attributes must comply with Cognito's migration requirements.

**Important considerations:**

- Never log plaintext passwords.
- Use HTTPS and strict timeouts for legacy service calls.
- Do not return untrusted legacy attributes without validation.
- Preserve account status and verification semantics.
- Plan for users who never sign in during the migration window.
- Define a migration completion strategy.
- Remove legacy authentication dependencies after migration is complete.

Password migration is particularly sensitive. Cognito must receive the appropriate migration information during the authentication operation so that it can establish the user's Cognito credentials.

## Client Metadata and Validation Data

Cognito trigger events can contain metadata supplied by the client or by the authentication request.

Two important fields are:

| Field | Description | Trust level |
|---|---|---|
| `clientMetadata` | Metadata passed through supported Cognito API operations | Untrusted client input |
| `validationData` | Additional validation data supplied in supported sign-up and authentication operations | Untrusted input unless independently verified |

These fields are useful for passing contextual information to Lambda triggers.

For example, a client may provide an invitation identifier during registration.

The trigger must validate the invitation against a trusted backend system rather than assuming that the supplied identifier is valid.

Do not use client metadata as an authoritative source for:

- User roles.
- Tenant ownership.
- Account status.
- Payment status.
- Privileged permissions.
- Identity verification.

Metadata is not automatically propagated through every Cognito operation or trigger. Verify the behavior of the specific API and trigger combination.

## Lambda Trigger Configuration

Cognito triggers are associated with a User Pool through its Lambda configuration.

### AWS CLI

Inspect the User Pool:

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id us-east-1_example123 \
  --query 'UserPool.LambdaConfig'
```

The Lambda configuration contains associations between trigger types and Lambda function ARNs.

An illustrative configuration fragment:

```json
{
  "PreAuthentication": "arn:aws:lambda:us-east-1:123456789012:function:cognito-pre-auth",
  "PostAuthentication": "arn:aws:lambda:us-east-1:123456789012:function:cognito-post-auth",
  "PreSignUp": "arn:aws:lambda:us-east-1:123456789012:function:cognito-pre-signup",
  "PostConfirmation": "arn:aws:lambda:us-east-1:123456789012:function:cognito-post-confirmation",
  "CustomMessage": "arn:aws:lambda:us-east-1:123456789012:function:cognito-custom-message",
  "PreTokenGeneration": "arn:aws:lambda:us-east-1:123456789012:function:cognito-pre-token"
}
```

This is a configuration fragment, not a complete replacement for an existing User Pool configuration.

### Lambda Invocation Permission

Cognito must be authorized to invoke the Lambda function.

The Lambda resource-based policy can grant permission to the Cognito User Pool.

```bash
aws lambda add-permission \
  --function-name cognito-pre-auth \
  --statement-id AllowCognitoUserPoolInvoke \
  --action lambda:InvokeFunction \
  --principal cognito-idp.amazonaws.com \
  --source-arn arn:aws:cognito-idp:us-east-1:123456789012:userpool/us-east-1_example123 \
  --source-account 123456789012
```

Restrict invocation permissions to the intended User Pool and AWS account.

Avoid granting broad invocation permissions to all Cognito User Pools.

### IAM Execution Role

The Lambda execution role controls what the function can access.

For example, a post-confirmation trigger that writes to DynamoDB needs permission to write to the specific table.

A narrowly scoped IAM policy might look like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/application-users"
    }
  ]
}
```

Use separate execution roles for triggers with different responsibilities.

A token-generation Lambda should not inherit permissions to modify unrelated application databases unless required.

## Infrastructure as Code

Manage trigger associations and Lambda permissions through infrastructure as code.

### AWS CDK with Python

The following example configures a pre-authentication trigger and grants Cognito permission to invoke it.

```python
from aws_cdk import (
    Stack,
    aws_cognito as cognito,
    aws_lambda as lambda_,
)
from constructs import Construct


class IdentityStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        pre_auth_lambda = lambda_.Function(
            self,
            "PreAuthenticationFunction",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="handler.lambda_handler",
            code=lambda_.Code.from_asset("lambda/pre_auth"),
            timeout=None,
        )

        user_pool = cognito.UserPool(
            self,
            "ApplicationUserPool",
            self_sign_up_enabled=True,
            sign_in_aliases=cognito.SignInAliases(email=True),
            lambda_triggers=cognito.UserPoolTriggers(
                pre_authentication=pre_auth_lambda,
            ),
        )
```

For a real deployment, configure an explicit Lambda timeout supported by the service integration and an appropriate memory allocation. Do not leave runtime resource settings implicit in production infrastructure.

The CDK construct manages the trigger association and invocation permissions. Review the synthesized CloudFormation template before deployment.

### Deployment Recommendations

- Keep trigger code in version-controlled repositories.
- Separate Lambda functions when their responsibilities or permissions differ.
- Use Lambda versions and aliases for controlled releases where supported by the integration.
- Deploy trigger code before associating it with the User Pool.
- Verify resource-based invocation permissions.
- Test changes against a non-production User Pool.
- Review synthesized infrastructure changes.
- Maintain rollback procedures for trigger failures.

## Performance and Reliability

Cognito invokes Lambda triggers synchronously for operations that depend on their response.

This makes trigger execution part of the authentication or user lifecycle request path.

A slow trigger can increase sign-in latency or prevent authentication from completing.

### Performance Considerations

- Keep trigger execution short.
- Avoid unnecessary database queries.
- Cache read-only configuration where appropriate.
- Use connection reuse for external HTTP services.
- Configure strict network timeouts.
- Avoid large payloads.
- Use asynchronous processing for non-critical side effects.
- Monitor cold starts and execution duration.

### Reliability Considerations

A trigger failure can cause the corresponding Cognito operation to fail.

For example, if a pre-authentication trigger cannot access a required external account-status service, the application must decide whether authentication should fail closed or whether a safe fallback is acceptable.

For security-critical checks, failing closed is generally appropriate. For non-critical analytics, avoid coupling successful authentication to the availability of the analytics system.

### Synchronous and Asynchronous Responsibilities

| Responsibility | Recommended approach |
|---|---|
| Account eligibility validation | Synchronous trigger |
| Custom challenge verification | Synchronous trigger |
| Token claim customization | Synchronous trigger |
| Login analytics | Asynchronous event processing |
| Welcome email workflow | Asynchronous processing where appropriate |
| Reporting and dashboards | Asynchronous processing |
| Non-critical profile enrichment | Asynchronous processing |

A trigger should perform only the work required to make the current Cognito operation safe and correct.

## Security Best Practices

Cognito triggers execute with the permissions of their Lambda execution roles and can influence authentication outcomes.

They should be treated as security-critical application components.

### Input Validation

- Validate all user attributes and metadata.
- Treat client metadata as untrusted.
- Validate external service responses.
- Reject malformed or unexpected event structures.
- Avoid dynamically executing values from event payloads.

### Secret Management

- Store API credentials in AWS Secrets Manager or Systems Manager Parameter Store.
- Use IAM permissions to restrict secret access.
- Avoid hardcoding credentials in Lambda source code.
- Never log passwords, access tokens, refresh tokens, or OTP values.

### Authorization

- Derive permissions from trusted server-side sources.
- Avoid trusting client-provided roles.
- Use stable user identifiers such as Cognito `sub`.
- Validate tenant membership before adding tenant-related token claims.
- Apply authorization checks in backend services even when claims are present.

### Lambda Security

- Use least-privilege execution roles.
- Restrict Lambda invocation permissions to intended User Pools.
- Keep dependencies patched.
- Use environment variables for non-secret configuration.
- Encrypt sensitive data at rest.
- Enable appropriate logging and monitoring.
- Review Lambda code changes through normal CI/CD security controls.

## Monitoring and Observability

Cognito trigger failures can directly affect sign-up, sign-in, and token issuance.

Monitor both Cognito operations and Lambda execution behavior.

### Important Metrics

| Metric | Purpose |
|---|---|
| Lambda invocation count | Measures trigger activity |
| Lambda errors | Identifies failed trigger executions |
| Lambda duration | Tracks authentication-path latency |
| Lambda throttles | Detects concurrency or account limits |
| Concurrent executions | Helps identify scaling pressure |
| Cognito authentication failures | Identifies sign-in problems |
| Challenge failures | Helps detect authentication friction or abuse |
| Registration failures | Identifies onboarding problems |

### CloudWatch Logs

Use structured logging to make authentication operations traceable without exposing credentials.

Example:

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    logger.info(
        json.dumps(
            {
                "message": "Cognito trigger executed",
                "trigger_source": event.get("triggerSource"),
                "user_pool_id": event.get("userPoolId"),
                "request_id": context.aws_request_id,
            }
        )
    )

    return event
```

Avoid logging the complete Cognito event because it may contain sensitive user attributes, challenge information, or authentication data.

### Alerting

Configure CloudWatch alarms for:

- Elevated Lambda error rates.
- Sustained execution latency.
- Lambda throttling.
- Unexpected authentication failure increases.
- Trigger-specific failure patterns.

Correlate Lambda logs with Cognito authentication events using request identifiers and carefully selected non-sensitive fields.

## Testing Strategy

Authentication triggers require more than unit testing because their behavior depends on Cognito event contracts and authentication flows.

### Unit Testing

Test the Lambda handler using representative Cognito event fixtures.

Example:

```python
def test_pre_authentication_allows_active_user():
    event = {
        "triggerSource": "PreAuthentication_Authentication",
        "userName": "user@example.com",
        "request": {
            "userAttributes": {
                "email": "user@example.com",
                "custom:account_status": "active",
            }
        },
        "response": {},
    }

    from handler import lambda_handler

    result = lambda_handler(event, None)

    assert result["userName"] == "user@example.com"


def test_pre_authentication_rejects_suspended_user():
    event = {
        "triggerSource": "PreAuthentication_Authentication",
        "userName": "user@example.com",
        "request": {
            "userAttributes": {
                "email": "user@example.com",
                "custom:account_status": "suspended",
            }
        },
        "response": {},
    }

    from handler import lambda_handler

    try:
        lambda_handler(event, None)
    except Exception as exc:
        assert "not permitted" in str(exc)
    else:
        raise AssertionError("Expected authentication to be rejected")
```

In a larger project, use `pytest.raises` for exception assertions and separate handler logic from AWS clients so dependencies can be mocked.

### Integration Testing

Use a dedicated test User Pool to validate:

- Trigger invocation permissions.
- Event structure and trigger source.
- Authentication challenge behavior.
- User registration and confirmation.
- Token claim customization.
- Lambda timeout behavior.
- Failure handling.
- External service dependencies.

### Test Matrix

| Test case | Expected result |
|---|---|
| Valid pre-authentication request | Authentication continues |
| Suspended account | Authentication is rejected |
| Valid registration domain | Sign-up continues |
| Invalid registration domain | Sign-up is rejected |
| Successful custom challenge | Authentication can continue |
| Invalid custom challenge | Authentication fails or continues according to policy |
| Valid user migration | Cognito user is created |
| Invalid legacy credentials | Migration is rejected |
| Valid token customization | Expected claims are present |
| Lambda invocation failure | Cognito operation fails according to trigger semantics |

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Putting all business logic in one trigger | Creates tightly coupled authentication code | Separate responsibilities into focused functions |
| Performing long-running operations synchronously | Increases authentication latency and failure risk | Move non-critical work to asynchronous processing |
| Trusting client metadata | Clients can manipulate supplied values | Validate against trusted server-side systems |
| Logging complete trigger events | May expose credentials or personal information | Log selected non-sensitive fields |
| Assuming all triggers receive identical events | Event structures vary by trigger and version | Use trigger-specific event validation |
| Ignoring trigger source | One Lambda may receive multiple operation types | Branch explicitly on `triggerSource` |
| Assuming trigger execution is asynchronous | Some Cognito operations wait for Lambda responses | Keep synchronous trigger logic minimal |
| Ignoring duplicate event effects | Retries or repeated operations can create duplicate records | Implement idempotent writes |
| Exposing private challenge parameters | Allows attackers to discover expected challenge values | Keep expected answers private |
| Omitting OTP expiration and attempt limits | Enables replay and brute-force attempts | Enforce expiration, rate limits, and attempt limits |
| Trusting token claims without backend checks | Claims may become stale or insufficient for authorization | Validate tokens and enforce current business permissions |
| Granting broad Lambda permissions | Expands the impact of a compromised function | Apply least-privilege IAM and resource policies |
| Deploying triggers without integration tests | Authentication can fail after deployment | Test against a dedicated User Pool |
| Using email as the permanent user identifier | Email addresses can change | Use Cognito `sub` as the stable identifier |

## Operational Checklist

Before deploying Cognito authentication triggers:

- [ ] Each trigger has a clearly defined responsibility.
- [ ] Event structures are validated against the expected trigger version.
- [ ] Lambda execution roles follow least-privilege principles.
- [ ] Cognito invocation permissions are restricted to the intended User Pool.
- [ ] External dependencies use strict timeouts.
- [ ] Synchronous logic is kept minimal.
- [ ] Non-critical operations use asynchronous processing.
- [ ] Sensitive information is excluded from logs.
- [ ] Custom challenge flows enforce expiration and attempt limits.
- [ ] User provisioning operations are idempotent.
- [ ] Token claims are derived from trusted data.
- [ ] Lambda errors, duration, and throttles are monitored.
- [ ] Trigger behavior is tested in a non-production User Pool.
- [ ] Infrastructure changes are deployed through CI/CD.
- [ ] Rollback and recovery procedures are documented.

## Interview Questions

### What are Cognito Authentication Triggers?

They are AWS Lambda functions invoked by Cognito User Pools at specific points in authentication and user lifecycle operations. They allow applications to customize behavior such as sign-in validation, user registration, messaging, custom challenges, and token generation.

### What is the difference between pre-authentication and post-authentication triggers?

Pre-authentication executes before Cognito completes authentication and can reject an attempt based on application-specific rules. Post-authentication executes after successful authentication and is commonly used for auditing and post-login processing.

### What are the three triggers used for custom authentication?

- Define Auth Challenge determines the next authentication step.
- Create Auth Challenge generates the challenge and its parameters.
- Verify Auth Challenge Response validates the user's answer.

### What is the purpose of the pre-sign-up trigger?

It allows applications to validate registration requests and configure supported confirmation behavior before Cognito creates the user.

### What is the difference between pre-sign-up and post-confirmation?

Pre-sign-up runs before user creation and can influence registration behavior. Post-confirmation runs after confirmation and is useful for application-side provisioning and onboarding.

### What is the purpose of the pre-token-generation trigger?

It customizes supported claims and scopes in Cognito-issued tokens. It is useful for adding trusted application context such as tenant identifiers and roles.

### How does Cognito support legacy user migration?

The migrate-user trigger can retrieve users from a legacy identity system during supported authentication or password-recovery operations and return the information Cognito needs to create the user in the User Pool.

### Are Cognito triggers synchronous?

Triggers that participate in Cognito operations requiring a Lambda response are synchronous from the operation's perspective. Their execution time and availability can therefore affect authentication and registration latency.

### How should trigger failures be handled?

Security-critical checks should generally fail closed. Non-critical processing should be moved to asynchronous workflows so that analytics or notification failures do not unnecessarily prevent authentication.

### How should Cognito triggers be secured?

Use least-privilege IAM roles, restricted Lambda invocation permissions, strict input validation, secure secret storage, minimal logging, and trusted server-side data for authorization decisions.

## Key Takeaways

- Cognito triggers extend User Pool behavior through Lambda functions invoked at specific authentication and user lifecycle stages.
- Authentication, registration, messaging, migration, and token-generation triggers have different event contracts and responsibilities.
- Custom authentication uses Define Auth Challenge, Create Auth Challenge, and Verify Auth Challenge Response to implement challenge workflows.
- Synchronous triggers must be fast, secure, idempotent, and resilient because their failures can affect authentication availability.
- Production trigger implementations require least-privilege IAM, secure event handling, structured monitoring, integration testing, and controlled CI/CD deployment.