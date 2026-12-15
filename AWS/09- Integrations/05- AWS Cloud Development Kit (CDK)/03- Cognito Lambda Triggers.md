# 03- Cognito Lambda Triggers

## Overview

Amazon Cognito Lambda triggers allow custom AWS Lambda functions to execute during specific stages of a Cognito user pool authentication and user-management lifecycle.

They provide extension points for implementing application-specific identity workflows without operating a separate authentication service.

Common use cases include:

- Custom validation during user registration.
- Enriching user attributes before tokens are generated.
- Implementing custom authentication challenges.
- Sending custom verification and invitation messages.
- Synchronizing user records with PostgreSQL or other application databases.
- Applying additional checks during authentication.
- Integrating Cognito with internal identity and customer-management systems.

Cognito invokes the configured Lambda function when the corresponding user pool event occurs. The function receives an event payload, performs the required operation, and returns a response in the format expected by that trigger.

AWS CDK can define the Lambda functions, execution roles, permissions, and Cognito user pool trigger configuration as infrastructure as code.

## Cognito Trigger Architecture

A Cognito user pool trigger connects a user pool lifecycle event to a Lambda function.

```mermaid
flowchart TD
    A[Client Application] --> B[Amazon Cognito User Pool]
    B --> C{User Pool Lifecycle Event}
    C --> D[Pre Sign-up Trigger]
    C --> E[Post Confirmation Trigger]
    C --> F[Pre Authentication Trigger]
    C --> G[Pre Token Generation Trigger]
    C --> H[Custom Message Trigger]

    D --> I[AWS Lambda]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J[Validation / Enrichment / Custom Logic]
    J --> K[Trigger Response]
    K --> B
    B --> L[Authentication or User Management Continues]
```

The integration is synchronous for most user pool triggers: Cognito waits for the Lambda invocation and its response before continuing the associated operation.

This means trigger execution time, availability, permissions, and response correctness directly affect the user-facing authentication workflow.

## Trigger Lifecycle and Categories

Cognito triggers are grouped by the user pool operation they extend.

| Category | Trigger | Typical responsibility |
|---|---|---|
| Sign-up | Pre sign-up | Validate or modify sign-up behavior |
| Sign-up | Post confirmation | Perform work after user confirmation |
| Authentication | Pre authentication | Validate sign-in attempts |
| Authentication | Post authentication | Execute logic after successful authentication |
| Authentication | Define auth challenge | Define a custom authentication challenge |
| Authentication | Create auth challenge | Generate challenge data |
| Authentication | Verify auth challenge response | Validate a submitted challenge |
| Token generation | Pre token generation | Customize claims and scopes in tokens |
| Messaging | Custom message | Customize Cognito-generated messages |
| Messaging | Custom email sender | Deliver custom email messages |
| Messaging | Custom SMS sender | Deliver custom SMS messages |
| Migration | User migration | Migrate users from an existing identity system |
| User management | Custom sender and other supported triggers | Customize supported user management workflows |

The available triggers and their supported event versions depend on the Cognito feature and user pool configuration. Confirm the current AWS documentation before selecting a trigger version.

## Trigger Invocation Flow

A typical sign-up workflow may involve multiple triggers.

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant PreSignUp as Pre Sign-up Lambda
    participant PostConfirm as Post Confirmation Lambda
    participant DB as Application Database

    Client->>Cognito: Sign up
    Cognito->>PreSignUp: Invoke pre sign-up trigger
    PreSignUp->>PreSignUp: Validate registration
    PreSignUp-->>Cognito: Return trigger response

    Cognito-->>Client: Confirmation required
    Client->>Cognito: Confirm sign-up
    Cognito->>PostConfirm: Invoke post-confirmation trigger
    PostConfirm->>DB: Create application user record
    DB-->>PostConfirm: Persist result
    PostConfirm-->>Cognito: Return trigger response
    Cognito-->>Client: Confirmation completed
```

A trigger should perform only the work necessary for its lifecycle stage. Long-running business workflows should generally be handed off to asynchronous processing rather than executed inside the authentication request.

## Important Trigger Execution Characteristics

| Characteristic | Engineering implication |
|---|---|
| Invocation model | Cognito invokes the configured Lambda function |
| Execution | Most triggers execute synchronously within the user pool operation |
| Response contract | The response must follow the trigger-specific event schema |
| Latency | Trigger execution adds latency to authentication or user management |
| Failure behavior | A failed invocation can cause the associated Cognito operation to fail |
| Permissions | Cognito needs permission to invoke the Lambda function |
| Networking | VPC-connected functions must have suitable access to required dependencies |
| Versioning | Trigger event versions and supported capabilities must be managed explicitly |

Do not treat Cognito triggers as general-purpose event subscriptions. Their execution contract is part of the Cognito operation itself.

## Pre Sign-up Trigger

### Purpose

The pre sign-up trigger executes before Cognito completes a sign-up operation.

It is useful for:

- Validating registration attributes.
- Enforcing organization-specific registration rules.
- Automatically confirming users under controlled conditions.
- Automatically verifying email or phone attributes when the application has independently established their validity.
- Restricting registration based on business rules.

The trigger can reject a registration by raising an exception.

### Event Structure

A simplified pre sign-up event:

```json
{
  "version": "1",
  "triggerSource": "PreSignUp_SignUp",
  "region": "ap-south-1",
  "userPoolId": "ap-south-1_example",
  "userName": "user@example.com",
  "callerContext": {
    "awsSdkVersion": "example",
    "clientId": "exampleclientid"
  },
  "request": {
    "userAttributes": {
      "email": "user@example.com"
    },
    "validationData": {
      "registration_source": "web"
    },
    "clientMetadata": {}
  },
  "response": {
    "autoConfirmUser": false,
    "autoVerifyEmail": false,
    "autoVerifyPhone": false
  }
}
```

The actual event includes trigger-specific fields and can vary by trigger source and event version.

### Python Implementation

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


ALLOWED_DOMAINS = {
    "example.com",
    "company.example",
}


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})
    email = attributes.get("email", "")

    if not email or "@" not in email:
        raise ValueError("A valid email address is required")

    domain = email.rsplit("@", 1)[-1].lower()

    if domain not in ALLOWED_DOMAINS:
        raise ValueError("Registration is not permitted for this email domain")

    response = event["response"]

    response["autoConfirmUser"] = False
    response["autoVerifyEmail"] = False
    response["autoVerifyPhone"] = False

    logger.info(
        "Pre sign-up validation completed",
        extra={
            "trigger_source": event.get("triggerSource"),
            "user_pool_id": event.get("userPoolId"),
        },
    )

    return event
```

### Auto-Confirmation

Cognito supports response flags that can automatically confirm a user or verify an attribute.

```python
response = event["response"]

response["autoConfirmUser"] = True
response["autoVerifyEmail"] = True
```

Use these flags only when the application has a trusted process for establishing the user's identity or verifying the attribute.

Automatically verifying an email address solely because it belongs to an approved domain is not proof that the user controls that mailbox.

### Production Considerations

- Keep validation deterministic and fast.
- Avoid external API calls when a local validation rule is sufficient.
- Do not automatically confirm users without a documented trust model.
- Avoid logging complete registration payloads.
- Test all relevant trigger sources, including administrative and federated sign-up flows where applicable.

## Post Confirmation Trigger

### Purpose

The post confirmation trigger runs after a user is confirmed.

It is commonly used to initialize application-specific records and workflows.

Examples:

- Create a user profile in PostgreSQL.
- Initialize tenant membership.
- Create default application preferences.
- Publish a user-registration event.
- Synchronize identity data with an internal service.

### Python Implementation

```python
import json
import logging
import os

import boto3

logger = logging.getLogger()
logger.setLevel(logging.INFO)

events = boto3.client("events")

EVENT_BUS_NAME = os.environ["EVENT_BUS_NAME"]


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})

    user_id = attributes.get("sub")
    email = attributes.get("email")

    if not user_id:
        raise ValueError("Cognito subject identifier is missing")

    detail = {
        "user_id": user_id,
        "email": email,
        "user_pool_id": event["userPoolId"],
        "trigger_source": event["triggerSource"],
    }

    response = events.put_events(
        Entries=[
            {
                "Source": "identity.user-pool",
                "DetailType": "UserConfirmed",
                "EventBusName": EVENT_BUS_NAME,
                "Detail": json.dumps(detail),
            }
        ]
    )

    if response.get("FailedEntryCount", 0) > 0:
        logger.error(
            "Failed to publish user confirmation event",
            extra={"failed_entry_count": response["FailedEntryCount"]},
        )
        raise RuntimeError("Unable to publish user confirmation event")

    return event
```

This implementation publishes an event to EventBridge rather than performing all downstream work inside the trigger.

The consumer can create application records, send notifications, or update other services.

**Important:** EventBridge publishing and Cognito confirmation are not one atomic transaction. If the event is published but the trigger invocation fails or is retried, duplicate events can occur. Consumers must be idempotent.

## Pre Authentication Trigger

### Purpose

The pre authentication trigger executes before Cognito authenticates a user.

It can enforce additional sign-in rules, such as:

- Blocking access for suspended users.
- Checking application-specific account status.
- Enforcing organization-level restrictions.
- Rejecting authentication based on trusted risk signals.

### Python Implementation

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})

    user_id = attributes.get("sub")

    if not user_id:
        raise ValueError("User identity is missing")

    account_status = attributes.get("custom:account_status")

    if account_status == "suspended":
        raise ValueError("Account is suspended")

    logger.info(
        "Pre-authentication validation completed",
        extra={
            "user_pool_id": event.get("userPoolId"),
            "trigger_source": event.get("triggerSource"),
        },
    )

    return event
```

The example assumes that the account status is maintained in a trusted Cognito attribute. Do not rely on a user-editable attribute for access-control decisions.

For security-sensitive account status, use a trusted source of authorization data and protect it from unauthorized modification.

### Performance Considerations

Pre authentication is on the sign-in path. An external database lookup can increase login latency and create an additional availability dependency.

If external validation is required:

- Use strict connection and request timeouts.
- Reuse SDK clients outside the handler.
- Keep the lookup narrowly scoped.
- Avoid unbounded retries.
- Define fail-open or fail-closed behavior explicitly.
- Monitor latency and dependency errors.

For security controls, fail-closed behavior is often appropriate, but it must be balanced against the availability requirements of the authentication service.

## Post Authentication Trigger

### Purpose

The post authentication trigger runs after successful authentication.

Typical use cases include:

- Recording sign-in audit events.
- Updating last-login metadata.
- Publishing authentication activity to EventBridge.
- Updating internal identity synchronization state.
- Capturing application-specific security signals.

It should not be used as the only enforcement point for authentication because the user has already authenticated when this trigger executes.

### Python Implementation

```python
import json
import logging
import os

import boto3

logger = logging.getLogger()
logger.setLevel(logging.INFO)

events = boto3.client("events")

EVENT_BUS_NAME = os.environ["EVENT_BUS_NAME"]


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})

    detail = {
        "user_id": attributes.get("sub"),
        "user_pool_id": event.get("userPoolId"),
        "trigger_source": event.get("triggerSource"),
    }

    result = events.put_events(
        Entries=[
            {
                "Source": "identity.user-pool",
                "DetailType": "UserAuthenticated",
                "EventBusName": EVENT_BUS_NAME,
                "Detail": json.dumps(detail),
            }
        ]
    )

    if result.get("FailedEntryCount", 0):
        raise RuntimeError("Unable to publish authentication event")

    return event
```

Authentication auditing should avoid recording passwords, access tokens, refresh tokens, or other credentials.

## Pre Token Generation Trigger

### Purpose

The pre token generation trigger executes before Cognito issues tokens.

It allows custom claims and, for supported event versions and configurations, scopes to be added or modified.

Use it when applications require identity or authorization information in tokens, such as:

- Tenant identifiers.
- Application roles.
- Organization membership.
- Feature entitlements.
- Custom authorization claims.
- Context-specific access scopes.

### Token Generation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Cognito
    participant Trigger as Pre Token Generation Lambda
    participant DB as Authorization Store

    Client->>Cognito: Authenticate
    Cognito->>Trigger: Invoke pre token generation
    Trigger->>DB: Retrieve trusted authorization data
    DB-->>Trigger: Roles and tenant membership
    Trigger->>Trigger: Construct custom claims
    Trigger-->>Cognito: Return claims override
    Cognito->>Cognito: Generate tokens
    Cognito-->>Client: ID and access tokens
```

### Event Versions

Pre token generation supports different event versions and capabilities.

| Event version | Main capabilities |
|---|---|
| `V1_0` | Customize ID token claims |
| `V2_0` | Customize ID and access token claims, with supported scope customization |
| `V3_0` | Adds supported machine-to-machine token customization capabilities |

The required app client configuration and Cognito feature availability depend on the selected version.

Do not assume that a Lambda response designed for one event version is valid for another. Use the exact event schema and response contract documented for the configured version.

### Python Implementation

The following example illustrates a V2-style response that adds trusted application claims to the ID token.

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    attributes = event.get("request", {}).get("userAttributes", {})

    user_id = attributes.get("sub")

    if not user_id:
        raise ValueError("Cognito subject identifier is missing")

    tenant_id = attributes.get("custom:tenant_id")
    role = attributes.get("custom:role", "customer")

    if not tenant_id:
        raise ValueError("User tenant is not configured")

    event["response"] = {
        "claimsAndScopeOverrideDetails": {
            "idTokenGeneration": {
                "claimsToAddOrOverride": {
                    "tenant_id": tenant_id,
                    "application_role": role,
                },
                "claimsToSuppress": [],
            }
        }
    }

    logger.info(
        "Token claims prepared",
        extra={
            "user_id": user_id,
            "user_pool_id": event.get("userPoolId"),
        },
    )

    return event
```

This is a simplified V2-style example. The exact response structure must match the configured trigger event version and the desired token type.

### Token Claims Design

Keep tokens small and avoid embedding frequently changing application data.

Good candidates for custom claims:

- Stable tenant identifiers.
- Stable role identifiers.
- Coarse-grained permissions.
- Identity classification.

Poor candidates:

- Large permission lists.
- Frequently changing account balances.
- Complete user profiles.
- Sensitive internal records.
- Data that must be immediately revoked.

JWT claims remain available until the token expires unless the application applies additional revocation or authorization checks.

For sensitive operations, combine token claims with server-side authorization checks.

## Custom Message Trigger

### Purpose

The custom message trigger allows Cognito-generated messages to be customized.

Supported message types include:

- Sign-up confirmation.
- Resend confirmation code.
- Forgot password.
- Authentication verification.
- User invitation.
- Attribute verification.

It is useful when the default Cognito message format does not satisfy application requirements.

### Python Implementation

```python
import os

APPLICATION_NAME = os.environ.get(
    "APPLICATION_NAME",
    "Example Application",
)


def lambda_handler(event, context):
    code = event["request"]["codeParameter"]
    username = event["userName"]

    event_type = event["triggerSource"]

    if event_type == "CustomMessage_SignUp":
        event["response"]["emailSubject"] = (
            f"Verify your {APPLICATION_NAME} account"
        )
        event["response"]["emailMessage"] = (
            f"Hello {username}, "
            f"your verification code is {code}."
        )

    elif event_type == "CustomMessage_ForgotPassword":
        event["response"]["emailSubject"] = (
            f"Reset your {APPLICATION_NAME} password"
        )
        event["response"]["emailMessage"] = (
            f"Your password reset code is {code}."
        )

    return event
```

The `codeParameter` is a Cognito substitution placeholder. Cognito replaces it with the actual code when sending the message.

For custom message triggers, preserve the required placeholder in the response. Do not attempt to retrieve the actual verification code from the event.

### Message Template Considerations

- Keep templates concise and accessible.
- Use approved application branding.
- Avoid exposing internal user identifiers unnecessarily.
- Support the required verification-code placeholder.
- Test each trigger source separately.
- Do not log verification codes or password-reset information.

Custom message triggers customize message content. They do not independently deliver messages through an arbitrary provider. Use custom sender triggers when implementing a custom email or SMS delivery integration.

## Custom Authentication Challenge Triggers

Cognito supports custom authentication flows through three related triggers.

| Trigger | Responsibility |
|---|---|
| Define auth challenge | Determines the next authentication challenge or whether authentication succeeds |
| Create auth challenge | Generates challenge data and public/private parameters |
| Verify auth challenge response | Validates the user's submitted challenge response |

These triggers are used together to implement custom authentication mechanisms.

Examples include:

- Custom one-time password workflows.
- External challenge providers.
- Specialized authentication requirements.
- Additional challenge steps beyond standard password authentication.

### Custom Authentication Flow

```mermaid
flowchart TD
    A[Initiate Authentication] --> B[Define Auth Challenge]
    B --> C{Next Action}

    C -->|Issue Challenge| D[Create Auth Challenge]
    D --> E[Return Challenge to Client]
    E --> F[Client Submits Response]
    F --> G[Verify Auth Challenge Response]
    G --> H[Define Auth Challenge]

    H --> I{Authentication Result}
    I -->|Success| J[Issue Tokens]
    I -->|Retry Allowed| D
    I -->|Failure| K[Reject Authentication]
```

### Define Auth Challenge Example

```python
def lambda_handler(event, context):
    session = event["request"].get("session", [])

    if not session:
        event["response"]["challengeName"] = "CUSTOM_CHALLENGE"
        event["response"]["issueTokens"] = False
        event["response"]["failAuthentication"] = False

    elif session[-1]["challengeResult"]:
        event["response"]["issueTokens"] = True
        event["response"]["failAuthentication"] = False

    elif len(session) >= 3:
        event["response"]["issueTokens"] = False
        event["response"]["failAuthentication"] = True

    else:
        event["response"]["challengeName"] = "CUSTOM_CHALLENGE"
        event["response"]["issueTokens"] = False
        event["response"]["failAuthentication"] = False

    return event
```

### Create Auth Challenge Example

```python
import secrets


def lambda_handler(event, context):
    challenge_code = f"{secrets.randbelow(1_000_000):06d}"

    event["response"]["publicChallengeParameters"] = {
        "challenge": "verification_code",
    }

    event["response"]["privateChallengeParameters"] = {
        "answer": challenge_code,
    }

    event["response"]["challengeMetadata"] = "CUSTOM_OTP"

    return event
```

This example generates a code but does not deliver it. A complete implementation must deliver the code through a secure channel and protect challenge state.

Do not expose private challenge parameters to the client. Use a secure delivery mechanism and ensure the challenge cannot be replayed indefinitely.

### Verify Auth Challenge Response Example

```python
import hmac


def lambda_handler(event, context):
    expected_answer = event["request"][
        "privateChallengeParameters"
    ]["answer"]

    submitted_answer = event["request"][
        "challengeAnswer"
    ]

    event["response"]["answerCorrect"] = hmac.compare_digest(
        str(expected_answer),
        str(submitted_answer),
    )

    return event
```

This is an illustrative comparison only. A production challenge implementation must address:

- Secure challenge delivery.
- Attempt limits.
- Expiration.
- Replay prevention.
- Challenge state management.
- Rate limiting.
- Account lockout and abuse detection.
- Secure storage of challenge secrets.

Do not use a newly generated in-memory challenge value as the sole source of state if the workflow requires reliable recovery across retries or separate invocations.

## User Migration Trigger

### Purpose

The user migration trigger supports gradual migration from an existing identity provider to Cognito.

It can be invoked during:

- User authentication.
- Forgot-password operations.

Cognito invokes the migration trigger when the user does not yet exist in the user pool and the migration flow is applicable.

The Lambda function validates the user against the existing identity system and returns the attributes Cognito should use to create the migrated user.

### Migration Architecture

```mermaid
flowchart TD
    A[User Signs In] --> B[Cognito User Pool]
    B --> C{User Exists?}

    C -->|Yes| D[Normal Authentication]
    C -->|No| E[User Migration Trigger]

    E --> F[Legacy Identity System]
    F --> G{Credentials Valid?}

    G -->|No| H[Reject Authentication]
    G -->|Yes| I[Return User Attributes]
    I --> J[Cognito Creates User]
    J --> K[Authentication Continues]
```

### Python Example

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    username = event["userName"]
    password = event["request"]["password"]

    # Replace with a secure integration to the legacy identity provider.
    legacy_user = authenticate_legacy_user(
        username=username,
        password=password,
    )

    if not legacy_user:
        raise ValueError("Invalid username or password")

    event["response"]["userAttributes"] = {
        "email": legacy_user["email"],
        "email_verified": "true",
    }

    event["response"]["finalUserStatus"] = "CONFIRMED"
    event["response"]["messageAction"] = "SUPPRESS"

    return event


def authenticate_legacy_user(username: str, password: str):
    raise NotImplementedError(
        "Implement a secure legacy identity provider integration"
    )
```

The `authenticate_legacy_user` function is an integration boundary and must be implemented against the actual legacy identity provider.

Never log the supplied password or send it to an untrusted service.

### Migration Considerations

- Use TLS for communication with the legacy identity system.
- Apply strict connection and response timeouts.
- Protect legacy credentials and secrets.
- Rate-limit migration attempts.
- Avoid exposing whether a username exists.
- Define behavior when the legacy system is unavailable.
- Plan the eventual shutdown of the legacy authentication system.
- Test password migration and forgot-password behavior separately.

## Custom Email and SMS Sender Triggers

### Purpose

Cognito custom sender triggers allow user pool messages to be delivered through a custom email or SMS provider.

They are useful when an organization needs:

- A centralized messaging provider.
- Custom delivery workflows.
- Advanced email templates.
- Integration with an existing notification platform.
- Specialized delivery and compliance controls.

Unlike the custom message trigger, custom sender triggers receive encrypted message data and are responsible for decrypting and delivering the message.

### Security Requirements

Custom sender integrations require careful handling of encryption keys and message payloads.

The implementation must:

- Use the supported Cognito custom sender encryption model.
- Decrypt the supplied code using the required AWS Encryption SDK integration.
- Protect the KMS key and encryption context.
- Avoid logging decrypted codes.
- Send messages through the approved provider.
- Handle provider failures without exposing sensitive data.

The encryption and event contracts differ from ordinary Cognito Lambda triggers. Implement these integrations from the current AWS custom sender documentation rather than reusing a standard custom message handler.

## AWS CDK Integration

AWS CDK supports Cognito user pool trigger configuration through `UserPool` properties.

A trigger Lambda can be created with `aws_lambda.Function` and associated with the user pool.

### Basic CDK Example

```python
from aws_cdk import (
    Duration,
    Stack,
    aws_cognito as cognito,
    aws_iam as iam,
    aws_lambda as lambda_,
)
from constructs import Construct


class CognitoTriggerStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        pre_signup_function = lambda_.Function(
            self,
            "PreSignUpFunction",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="pre_signup.lambda_handler",
            code=lambda_.Code.from_asset("lambda/pre_signup"),
            timeout=Duration.seconds(5),
            memory_size=256,
            environment={
                "APPLICATION_NAME": "Orders Platform",
            },
        )

        post_confirmation_function = lambda_.Function(
            self,
            "PostConfirmationFunction",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="post_confirmation.lambda_handler",
            code=lambda_.Code.from_asset(
                "lambda/post_confirmation"
            ),
            timeout=Duration.seconds(10),
            memory_size=256,
        )

        user_pool = cognito.UserPool(
            self,
            "ApplicationUserPool",
            self_sign_up_enabled=True,
            sign_in_aliases=cognito.SignInAliases(
                email=True,
            ),
            lambda_triggers=cognito.UserPoolTriggers(
                pre_sign_up=pre_signup_function,
                post_confirmation=post_confirmation_function,
            ),
        )

        pre_signup_function.add_permission(
            "AllowCognitoPreSignUpInvocation",
            principal=iam.ServicePrincipal(
                "cognito-idp.amazonaws.com"
            ),
            source_arn=user_pool.user_pool_arn,
        )

        post_confirmation_function.add_permission(
            "AllowCognitoPostConfirmationInvocation",
            principal=iam.ServicePrincipal(
                "cognito-idp.amazonaws.com"
            ),
            source_arn=user_pool.user_pool_arn,
        )
```

The user pool trigger association and Lambda invocation permissions are both required.

CDK versions may manage the Lambda resource permissions when the trigger is configured through the supported `UserPool` APIs. Inspect the synthesized CloudFormation template before adding explicit permissions to avoid duplicate permission resources.

## Pre Token Generation Configuration in CDK

Pre token generation requires additional configuration because the selected trigger event version determines which token customization capabilities are available.

A simplified CDK configuration:

```python
from aws_cdk import (
    Duration,
    aws_cognito as cognito,
    aws_lambda as lambda_,
)

pre_token_function = lambda_.Function(
    self,
    "PreTokenGenerationFunction",
    runtime=lambda_.Runtime.PYTHON_3_12,
    handler="pre_token.lambda_handler",
    code=lambda_.Code.from_asset("lambda/pre_token"),
    timeout=Duration.seconds(5),
    memory_size=256,
)

user_pool = cognito.UserPool(
    self,
    "ApplicationUserPool",
    lambda_triggers=cognito.UserPoolTriggers(
        pre_token_generation=pre_token_function,
    ),
)
```

The exact event version and feature configuration must be selected through the supported Cognito user pool configuration for the CDK version in use.

Do not assume that setting the Lambda trigger alone enables every pre-token-generation capability. Verify the synthesized `LambdaConfig` and relevant user pool feature configuration.

## Lambda Permissions and Invocation Security

Cognito needs permission to invoke the trigger Lambda.

The permission should restrict invocation to the intended user pool.

Example CloudFormation permission:

```yaml
CognitoPreSignUpPermission:
  Type: AWS::Lambda::Permission
  Properties:
    Action: lambda:InvokeFunction
    FunctionName: !GetAtt PreSignUpFunction.Arn
    Principal: cognito-idp.amazonaws.com
    SourceArn: !GetAtt ApplicationUserPool.Arn
```

The `SourceArn` restriction prevents unrelated Cognito user pools from invoking the function through the same permission statement.

For production:

- Use resource-based Lambda permissions scoped to the user pool.
- Avoid broad service-principal permissions without source restrictions.
- Keep the Lambda execution role separate from the invocation permission.
- Grant only the permissions required by the trigger's downstream dependencies.
- Avoid allowing the trigger function to modify arbitrary user pools.

## Lambda Runtime and Dependency Design

Cognito triggers are part of an authentication or user-management request path. Keep their execution environment small and predictable.

Recommended practices:

- Use a supported Lambda runtime.
- Reuse SDK clients outside the handler.
- Keep deployment packages small.
- Set explicit timeouts and memory.
- Pin dependencies.
- Avoid unnecessary network calls.
- Use environment variables for non-secret configuration.
- Retrieve secrets from Secrets Manager or Parameter Store when required.

Example:

```python
import boto3

dynamodb = boto3.resource("dynamodb")


def lambda_handler(event, context):
    table = dynamodb.Table("user-profiles")

    user_id = event["request"]["userAttributes"]["sub"]

    table.put_item(
        Item={
            "user_id": user_id,
            "status": "active",
        },
        ConditionExpression="attribute_not_exists(user_id)",
    )

    return event
```

This example demonstrates a conditional write that prevents duplicate profile creation. A real application should also handle conditional-check failures as an idempotent outcome where appropriate.

## Reliability and Idempotency

Cognito triggers should be designed to tolerate repeated invocation and partial failures.

A trigger may successfully perform an external operation but fail before Cognito completes the associated request. A retry or subsequent user operation may repeat the side effect.

Examples:

- A post-confirmation trigger creates a database record but times out before returning.
- An EventBridge event is published but the Lambda invocation fails afterward.
- A user registration is retried after a transient dependency failure.

Use idempotency controls for external side effects.

Common approaches include:

- Conditional database writes.
- Unique constraints on Cognito `sub`.
- Idempotency records.
- Deterministic event identifiers.
- Transactional outbox patterns in the application database.
- Idempotent downstream consumers.

For example, use the Cognito `sub` as the stable external identity key rather than the email address. Email addresses can change, while the subject identifier remains associated with the Cognito user.

## Asynchronous Processing

Not every business operation belongs in a Cognito trigger.

A trigger should perform the minimum synchronous work required to allow or reject the Cognito operation.

For longer-running tasks, publish an event to EventBridge or SQS and process it asynchronously.

```mermaid
flowchart TD
    A[Cognito User Event] --> B[Trigger Lambda]
    B --> C[Validate Required Data]
    C --> D[Publish Event]
    D --> E[EventBridge or SQS]
    E --> F[Worker Lambda]
    F --> G[PostgreSQL]
    F --> H[Notification Service]
    F --> I[CRM Integration]
```

This architecture reduces authentication latency and isolates Cognito from downstream service availability.

The asynchronous consumer must be idempotent and should use retries, dead-letter handling, and operational monitoring.

Do not assume that publishing an event and completing the Cognito operation form a single atomic transaction.

## Testing Cognito Triggers

Testing should cover event contracts, response behavior, failure conditions, and integration with Cognito.

### Unit Testing

Example using pytest:

```python
from pre_signup import lambda_handler


def test_pre_signup_accepts_allowed_domain():
    event = {
        "triggerSource": "PreSignUp_SignUp",
        "userPoolId": "ap-south-1_example",
        "userName": "user@example.com",
        "request": {
            "userAttributes": {
                "email": "user@example.com",
            },
        },
        "response": {
            "autoConfirmUser": False,
            "autoVerifyEmail": False,
            "autoVerifyPhone": False,
        },
    }

    result = lambda_handler(event, None)

    assert result["response"]["autoConfirmUser"] is False
    assert result["response"]["autoVerifyEmail"] is False


def test_pre_signup_rejects_unapproved_domain():
    event = {
        "triggerSource": "PreSignUp_SignUp",
        "userPoolId": "ap-south-1_example",
        "userName": "user@untrusted.example",
        "request": {
            "userAttributes": {
                "email": "user@untrusted.example",
            },
        },
        "response": {
            "autoConfirmUser": False,
            "autoVerifyEmail": False,
            "autoVerifyPhone": False,
        },
    }

    try:
        lambda_handler(event, None)
    except ValueError as exc:
        assert "not permitted" in str(exc)
    else:
        raise AssertionError("Expected registration to be rejected")
```

### Integration Testing

Use a dedicated development user pool to test:

- Sign-up and confirmation.
- Sign-in and failed authentication.
- Password reset.
- Custom message delivery.
- Token customization.
- User migration.
- Custom authentication challenges.
- Lambda timeout and dependency failure behavior.

Unit tests cannot fully validate Cognito event generation, trigger configuration, OAuth behavior, or service invocation permissions.

### Test Event Fixtures

Keep representative event fixtures under version control:

```text
tests/
├── fixtures/
│   ├── pre_signup.json
│   ├── post_confirmation.json
│   ├── pre_authentication.json
│   ├── pre_token_generation_v2.json
│   └── custom_message.json
│
├── test_pre_signup.py
├── test_post_confirmation.py
└── test_pre_token_generation.py
```

Use fixtures that match the exact event version configured in the user pool.

## Monitoring and Observability

Cognito trigger failures can interrupt authentication and user-management operations.

Monitor the Lambda functions associated with each trigger.

Important metrics:

| Metric | Purpose |
|---|---|
| `Invocations` | Trigger execution volume |
| `Errors` | Failed executions |
| `Duration` | Trigger execution latency |
| `Throttles` | Lambda concurrency or account-limit pressure |
| `ConcurrentExecutions` | Active execution count |
| `IteratorAge` | Relevant to stream consumers, not ordinary Cognito trigger execution |

For Cognito triggers, focus on invocation errors and duration rather than stream-specific metrics.

Use structured logs containing:

- Trigger source.
- User pool identifier.
- Correlation or request identifier where available.
- Execution result.
- Dependency failure category.
- Processing duration.

Do not log:

- Passwords.
- Verification codes.
- Access tokens.
- Refresh tokens.
- Full authentication event payloads.
- Sensitive personal information unless explicitly required and protected.

Configure CloudWatch alarms for sustained errors, elevated latency, and throttling.

## Security Considerations

Cognito triggers operate within the identity boundary of the application. A vulnerable trigger can affect user registration, authentication, and token issuance.

Apply the following controls:

- Validate all event fields before using them.
- Treat client metadata and validation data as untrusted input.
- Do not trust user-editable attributes for privileged authorization.
- Keep Lambda execution permissions minimal.
- Restrict Lambda invocation permissions to the intended user pool.
- Encrypt sensitive data at rest and in transit.
- Avoid logging credentials and verification codes.
- Validate external API responses.
- Use strict network timeouts.
- Protect custom challenge secrets.
- Validate authorization data before adding token claims.
- Monitor administrative changes to user pool trigger configuration.

### Client Metadata Is Not Trusted

Cognito client metadata can be passed to supported trigger events, but it is supplied by the client.

Do not use client metadata as proof of identity, role, tenant membership, or privileged authorization.

Use trusted server-side data for security decisions.

### Token Claim Security

Claims added by a pre-token-generation trigger become part of issued tokens.

Before adding a claim:

- Confirm that the source data is trusted.
- Avoid exposing sensitive internal information.
- Keep claims small.
- Define token lifetime and revocation expectations.
- Ensure downstream services validate token signatures, issuer, audience, and expiration.

A stale role claim may remain usable until the token expires. High-risk authorization decisions may require server-side checks.

## Performance and Scalability

Cognito trigger performance affects the associated user operation.

Recommendations:

- Keep synchronous trigger execution short.
- Avoid calling multiple downstream services sequentially.
- Reuse SDK clients.
- Configure bounded connection and read timeouts.
- Avoid large Lambda deployment packages.
- Use appropriate memory settings.
- Monitor concurrency and throttling.
- Move non-critical work to asynchronous consumers.
- Use caching only when stale authorization data is acceptable.

A trigger that performs multiple sequential network calls can become a bottleneck for sign-in throughput.

For example, a pre-token-generation function that calls three independent services can add the combined latency of those calls to token issuance. Consolidate required authorization data or use a suitably designed data store.

## Deployment and Version Management

Cognito user pools reference Lambda functions through trigger configuration.

Deployment changes must preserve compatibility between:

- User pool trigger configuration.
- Lambda runtime and handler.
- Event schema version.
- Lambda permissions.
- Downstream dependency contracts.

### Safe Deployment Strategy

1. Deploy the new Lambda function version.
2. Validate the function independently with representative event fixtures.
3. Confirm execution role and resource-based invocation permissions.
4. Update the user pool trigger configuration.
5. Execute end-to-end authentication tests.
6. Monitor trigger errors and latency.
7. Retain the previous function version for rollback.

For production, use Lambda aliases or version-aware deployment patterns where supported by the Cognito trigger configuration. Verify the exact alias and permission behavior before relying on it.

### Infrastructure Drift

Avoid modifying Cognito trigger configuration manually in the AWS Console when CDK owns the user pool.

Manual changes can create CloudFormation drift and may be overwritten during a later deployment.

Use CDK as the source of truth for:

- Trigger associations.
- Lambda permissions.
- User pool configuration.
- App client configuration.
- Event version settings.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Returning an invalid event response | Trigger response schemas differ | Use the exact event contract for the configured trigger |
| Performing long-running operations synchronously | Treating triggers as general workflow engines | Publish events and process asynchronously |
| Logging complete events | Debugging without filtering sensitive fields | Log selected metadata only |
| Trusting client metadata | Assuming values came from a trusted application backend | Treat client metadata as untrusted |
| Adding user-editable roles to tokens | Confusing profile attributes with authorization data | Use trusted authorization records |
| Ignoring duplicate side effects | Assuming a trigger executes exactly once | Use idempotency keys and conditional writes |
| Using external API calls without timeouts | Assuming downstream services always respond | Configure bounded timeouts and failure policies |
| Auto-confirming every user | Optimizing registration without a trust model | Confirm users only through approved verification processes |
| Using pre-authentication for post-login work | Misunderstanding trigger lifecycle | Select the trigger matching the required operation |
| Using post-authentication for access denial | Assuming it runs before authentication completes | Enforce authentication restrictions before or during the appropriate authentication flow |
| Ignoring event versions | Reusing an older token-generation response | Configure and test the required event version |
| Publishing events without idempotent consumers | Assuming EventBridge or SQS provides application-level exactly-once processing | Design consumers for duplicate delivery |
| Deploying a trigger without invocation permissions | Configuring the Lambda ARN but not its resource policy | Verify Cognito invocation permission |
| Using a broad Lambda execution role | Granting unnecessary downstream access | Apply least privilege |
| Testing only Lambda unit functions | Not exercising actual Cognito behavior | Run integration tests against a dedicated user pool |

## Official References

- [Amazon Cognito User Pool Lambda Triggers](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-working-with-lambda-triggers.html)
- [Pre Sign-up Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-sign-up.html)
- [Post Confirmation Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-post-confirmation.html)
- [Pre Authentication Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-authentication.html)
- [Post Authentication Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-post-authentication.html)
- [Pre Token Generation Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-pre-token-generation.html)
- [Custom Message Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-message.html)
- [Custom Authentication Challenge Triggers](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-challenge.html)
- [User Migration Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-migrate-user.html)
- [Custom Email Sender Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-email-sender.html)
- [Custom SMS Sender Lambda Trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-sms-sender.html)
- [AWS CDK Cognito User Pool](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_cognito/UserPool.html)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

## Key Takeaways

- Cognito Lambda triggers extend user pool lifecycle operations with custom validation, authentication, messaging, migration, and token-generation logic.
- Trigger handlers must follow the exact event and response schema for their trigger type and configured event version.
- Keep synchronous triggers fast and deterministic; move non-critical workflows to EventBridge or SQS with idempotent consumers.
- Protect identity decisions with trusted server-side data, least-privilege permissions, and careful handling of tokens, client metadata, and user attributes.
- Use CDK to manage trigger associations and invocation permissions, and validate changes through integration tests and CloudWatch monitoring.