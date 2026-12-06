# 03- Cognito Identity Pools

## Overview

Amazon Cognito Identity Pools provide temporary AWS credentials to authenticated and, optionally, unauthenticated application identities. They allow applications to access supported AWS services directly without embedding long-term AWS credentials in clients.

Identity Pools are distinct from Cognito User Pools:

- **User Pools** authenticate users and issue OpenID Connect (OIDC) tokens.
- **Identity Pools** exchange supported identity tokens or other configured identity-provider identities for temporary AWS credentials through AWS Security Token Service (STS).

An application commonly uses both services:

1. A user signs in through a Cognito User Pool or an external identity provider.
2. The application receives an identity token.
3. The application sends the token to its Cognito Identity Pool.
4. The Identity Pool maps the identity to an IAM role.
5. STS issues temporary AWS credentials.
6. The application uses those credentials to access authorized AWS resources.

Identity Pools are useful when a mobile, browser, or desktop application needs controlled direct access to AWS services such as S3, AppSync, or other IAM-authorized APIs.

## Identity Pool Architecture

An Identity Pool acts as an identity broker between an application and AWS IAM.

It does not normally manage application passwords, user registration, or authentication workflows. Instead, it establishes an AWS identity from a configured identity provider and obtains temporary credentials for that identity.

### Core components

| Component | Responsibility |
|---|---|
| Cognito Identity Pool | Exchanges provider identities for AWS credentials |
| Identity provider | Authenticates the user and supplies an identity token |
| IAM roles | Define AWS permissions available to identities |
| STS | Issues temporary security credentials |
| IAM role trust policy | Defines which identities can assume a role |
| IAM permission policy | Defines what the assumed role can access |
| Identity ID | Represents an identity within an Identity Pool |
| Application | Uses temporary credentials to call AWS services |

### High-level architecture

```mermaid
flowchart TD
    A[Mobile or Browser Application] --> B[Identity Provider]
    B --> C[User Pool or External Provider]
    C --> D[Identity Token]
    D --> E[Cognito Identity Pool]
    E --> F[Identity-to-Role Mapping]
    F --> G[AWS STS]
    G --> H[Temporary AWS Credentials]
    H --> I[S3 / AppSync / Other AWS Services]
```

### Identity Pool versus User Pool

| Capability | User Pool | Identity Pool |
|---|---|---|
| User registration | Yes | No |
| User authentication | Yes | No, delegates to identity providers |
| Password management | Yes | No |
| JWT issuance | Yes | No, consumes provider tokens |
| AWS credential issuance | No | Yes |
| IAM role association | No | Yes |
| Temporary AWS access | Indirectly through application services | Directly through temporary credentials |
| Anonymous identities | Not applicable | Supported when enabled |
| Federation | Supports external identity providers | Exchanges supported provider identities for AWS credentials |

A common architecture combines both services rather than choosing one.

## Identity Pool Identity Types

Identity Pools support authenticated identities and optionally unauthenticated identities.

### Authenticated identities

An authenticated identity is associated with a user who has authenticated through a configured identity provider.

Examples include:

- Cognito User Pool users.
- Users authenticated through supported social identity providers.
- Users authenticated through SAML or other configured federation providers.
- Users authenticated through supported OIDC providers.

The Identity Pool validates the provider identity and associates it with an Identity Pool identity.

The resulting identity can assume an IAM role configured for authenticated access.

**Use cases:**

- Allowing users to upload files directly to S3.
- Providing authenticated clients access to AppSync.
- Granting users access to their own application resources.
- Supporting mobile applications that need temporary AWS credentials.

### Unauthenticated identities

Unauthenticated identities allow applications to obtain limited AWS credentials without requiring a user to sign in.

They are also commonly called guest identities.

Typical use cases include:

- Public content retrieval.
- Anonymous application initialization.
- Access to public or low-risk resources.
- Limited telemetry or application functionality.

Unauthenticated access should be disabled unless there is a clear requirement.

If enabled, its IAM role must be extremely restrictive. Anonymous access must never grant permissions to private user data or sensitive operations.

### Identity type comparison

| Identity type | Authentication required | IAM role | Typical access |
|---|---|---|---|
| Authenticated | Yes | Authenticated role | User-specific or application permissions |
| Unauthenticated | No | Unauthenticated role | Limited public functionality |

## Identity Pool Identity Lifecycle

An Identity Pool identity is represented by an Identity ID.

An Identity ID is not the same as a Cognito User Pool username or JWT subject.

The Identity Pool uses the identity provider information and its identity mapping configuration to establish the identity.

### Identity lifecycle

```mermaid
sequenceDiagram
    participant App
    participant IdP as Identity Provider
    participant Pool as Cognito Identity Pool
    participant STS
    participant AWS as AWS Service

    App->>IdP: Authenticate user
    IdP-->>App: Return identity token
    App->>Pool: GetId with provider token
    Pool-->>App: Return Identity ID
    App->>Pool: GetCredentialsForIdentity
    Pool->>STS: Assume mapped IAM role
    STS-->>Pool: Temporary credentials
    Pool-->>App: Access key, secret key, session token
    App->>AWS: Signed AWS API request
    AWS-->>App: Authorized response
```

### Identity ID

An Identity ID is a unique identifier within an Identity Pool.

Example format:

```text
us-east-1:12345678-1234-1234-1234-123456789012
```

It is used by Identity Pool APIs to identify an application identity.

Important distinctions:

- A User Pool `sub` identifies a user within the User Pool.
- An Identity Pool Identity ID identifies an identity within the Identity Pool.
- An IAM role ARN identifies a role, not an individual user.
- Temporary AWS credentials represent a session authorized through an IAM role.

Do not assume that an Identity ID is a permanent business identifier. Maintain application-owned user records in a database when stable domain identity and lifecycle management are required.

## Identity Providers and Federation

Identity Pools can integrate with supported identity providers and exchange their identities for AWS credentials.

### Cognito User Pools

A common configuration uses a User Pool as the authentication provider.

The User Pool authenticates the user and issues JWTs. The Identity Pool consumes the appropriate provider token to establish an authenticated AWS identity.

The application must configure the User Pool provider in the Identity Pool.

The integration uses:

- User Pool ID.
- App client ID.
- Region.
- User Pool ID token or supported provider token, as required by the configured flow.

The User Pool and Identity Pool must be configured consistently, including their regions and provider identifiers.

### External identity providers

Identity Pools can federate identities from supported providers.

| Provider category | Authentication responsibility |
|---|---|
| Cognito User Pools | Managed user authentication |
| Social providers | External social authentication |
| SAML providers | Enterprise identity federation |
| OIDC providers | OpenID Connect authentication |
| Developer-authenticated identities | Custom server-controlled authentication |

Provider support and configuration requirements differ. Validate the exact provider and flow against the current AWS documentation before implementation.

### Developer-authenticated identities

Developer-authenticated identities allow a trusted backend to authenticate users using a custom identity system.

This is useful when an application already has an established authentication platform and needs to issue AWS credentials through Cognito Identity Pools.

The backend is responsible for validating the user and calling the appropriate Cognito Identity API.

A typical flow is:

1. The application authenticates against its backend.
2. The backend validates the user's application session.
3. The backend calls `GetOpenIdTokenForDeveloperIdentity`.
4. Cognito returns an Identity ID and an OpenID token.
5. The application exchanges the token for temporary AWS credentials.

The developer provider name must be configured in the Identity Pool.

Never allow an untrusted client to independently assert a developer identity. The backend must control identity issuance.

## IAM Roles for Identity Pools

IAM roles determine what an Identity Pool identity can do in AWS.

An Identity Pool commonly uses separate roles for authenticated and unauthenticated identities.

### Authenticated role

The authenticated role is assumed by identities that have successfully authenticated through configured providers.

Example permissions might allow users to upload objects into their own S3 prefix.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadOwnFiles",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::application-uploads/private/${cognito-identity.amazonaws.com:sub}/*"
    }
  ]
}
```

The `${cognito-identity.amazonaws.com:sub}` policy variable represents the Cognito Identity Pool identity subject in supported IAM policy contexts. It is not the same as the User Pool JWT `sub`.

Verify policy-variable support and the resulting principal value for the exact Identity Pool integration before deploying the policy.

Avoid broad permissions such as:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

This grants excessive access and makes compromise of a client session significantly more damaging.

### Unauthenticated role

An unauthenticated role is used for guest identities when unauthenticated access is enabled.

A restrictive policy might allow reading a public content prefix:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadPublicAssets",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::application-assets/public/*"
    }
  ]
}
```

Do not attach write, administrative, or private-data permissions to an unauthenticated role unless a narrowly scoped and reviewed requirement exists.

### Trust policy

The role trust policy determines which service and identities can assume the role.

A typical Cognito Identity Pool trust relationship uses `cognito-identity.amazonaws.com` as the federated principal.

Example authenticated-role trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "cognito-identity.amazonaws.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "cognito-identity.amazonaws.com:aud": "us-east-1:12345678-1234-1234-1234-123456789012"
        },
        "ForAnyValue:StringLike": {
          "cognito-identity.amazonaws.com:amr": "authenticated"
        }
      }
    }
  ]
}
```

For an unauthenticated role, the `amr` condition typically uses `unauthenticated`.

The `aud` condition restricts the role to the intended Identity Pool. Without it, another Identity Pool may be able to use the trust relationship if the remaining conditions permit it.

### Trust policy versus permission policy

| Policy | Purpose |
|---|---|
| Trust policy | Determines who or what can assume the IAM role |
| Permission policy | Determines what the assumed role can access |
| Permissions boundary | Limits the maximum permissions available to a role |
| Session policy | Further restricts permissions for a particular role session when supported by the assumption flow |

Both trust and permission policies must be reviewed.

A restrictive permission policy does not compensate for an overly broad trust policy, and a restrictive trust policy does not compensate for excessive permissions.

## Role Selection and Role Mapping

An Identity Pool must determine which IAM role applies to an identity.

### Default role selection

The simplest configuration uses:

- One authenticated role.
- Optionally, one unauthenticated role.

All authenticated identities receive the authenticated role unless role mapping changes the selection.

This is appropriate when every authenticated application user needs the same broad AWS permissions.

### Role mapping

Role mapping allows an Identity Pool to select an IAM role based on identity provider information.

It is useful when different identity providers or token claims represent different authorization categories.

For example:

| Application group | Possible IAM role |
|---|---|
| Standard users | Basic authenticated role |
| Content administrators | Content administration role |
| Reporting users | Read-only reporting role |

Role mapping can use token claims or provider-specific rules depending on the configuration.

Important considerations:

- Claims used for role selection must come from trusted providers.
- Rules must be ordered and tested carefully.
- The default role must remain appropriately restrictive.
- Token claims must not be treated as trusted authorization data if users can modify them.
- Role selection is not a replacement for application-level authorization.

### Principal tags and ABAC

Attribute-based access control (ABAC) can use principal tags to express permissions based on identity attributes.

For example, an IAM policy can use a trusted tenant attribute to constrain access to tenant-specific resources.

This can reduce the need to create a separate IAM role for every tenant.

However, principal tags are security-sensitive. Only trusted identity-provider claims and controlled role-mapping configurations should populate authorization attributes.

Do not allow clients to supply arbitrary tenant IDs or privilege attributes that influence IAM permissions.

## Creating an Identity Pool

Identity Pools can be created through the AWS Console, AWS CLI, CloudFormation, or infrastructure-as-code tools.

### Prerequisites

Before creating an Identity Pool:

- Identify the authentication provider.
- Create or select the User Pool or external provider.
- Decide whether guest identities are required.
- Define authenticated and unauthenticated IAM roles.
- Design least-privilege permission policies.
- Determine whether role mapping or ABAC is required.

### AWS CLI

Create an Identity Pool with unauthenticated access disabled:

```bash
aws cognito-identity create-identity-pool \
  --identity-pool-name application-identity-pool \
  --no-allow-unauthenticated-identities \
  --region us-east-1
```

The response includes the Identity Pool ID.

Example:

```json
{
  "IdentityPoolId": "us-east-1:12345678-1234-1234-1234-123456789012",
  "IdentityPoolName": "application-identity-pool",
  "AllowUnauthenticatedIdentities": false
}
```

### Configure a User Pool provider

An Identity Pool can be configured with a Cognito User Pool provider.

Example:

```bash
aws cognito-identity update-identity-pool \
  --identity-pool-id us-east-1:12345678-1234-1234-1234-123456789012 \
  --identity-pool-name application-identity-pool \
  --no-allow-unauthenticated-identities \
  --cognito-identity-providers \
    ProviderName=cognito-idp.us-east-1.amazonaws.com/us-east-1_example,ClientId=exampleclientid,ServerSideTokenCheck=true \
  --region us-east-1
```

Replace the example User Pool ID and app client ID with actual values.

`ServerSideTokenCheck` controls whether Cognito checks the associated User Pool token's revocation and user status as part of the identity operation. Understand its behavior and availability for the selected flow before relying on it as an application-wide immediate-revocation mechanism.

### Associate IAM roles

Use `set-identity-pool-roles` to associate IAM roles with the Identity Pool.

```bash
aws cognito-identity set-identity-pool-roles \
  --identity-pool-id us-east-1:12345678-1234-1234-1234-123456789012 \
  --roles authenticated=arn:aws:iam::123456789012:role/CognitoAuthenticatedRole \
  --region us-east-1
```

If guest identities are enabled, configure the unauthenticated role as well:

```bash
aws cognito-identity set-identity-pool-roles \
  --identity-pool-id us-east-1:12345678-1234-1234-1234-123456789012 \
  --roles \
    authenticated=arn:aws:iam::123456789012:role/CognitoAuthenticatedRole \
    unauthenticated=arn:aws:iam::123456789012:role/CognitoUnauthenticatedRole \
  --region us-east-1
```

The IAM roles must have compatible trust policies.

## Obtaining Temporary Credentials

The primary Identity Pool APIs involved in obtaining credentials are:

| API | Purpose |
|---|---|
| `GetId` | Resolves or creates an Identity Pool identity |
| `GetCredentialsForIdentity` | Returns temporary AWS credentials for an identity |
| `GetOpenIdToken` | Returns an OpenID token for an Identity Pool identity |
| `GetOpenIdTokenForDeveloperIdentity` | Creates or resolves a developer-authenticated identity |
| `DescribeIdentity` | Retrieves identity metadata |
| `ListIdentities` | Lists identities in an Identity Pool, subject to permissions |
| `DeleteIdentities` | Deletes identities, subject to permissions and API constraints |

For a User Pool integration, the application normally supplies the provider token to `GetId`, then requests credentials using `GetCredentialsForIdentity`.

### Request lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant UserPool
    participant IdentityPool
    participant STS
    participant S3

    Client->>UserPool: Authenticate
    UserPool-->>Client: ID token
    Client->>IdentityPool: GetId(provider token)
    IdentityPool-->>Client: Identity ID
    Client->>IdentityPool: GetCredentialsForIdentity
    IdentityPool->>STS: AssumeRoleWithWebIdentity
    STS-->>IdentityPool: Temporary credentials
    IdentityPool-->>Client: Temporary credentials
    Client->>S3: PutObject using SigV4
    S3-->>Client: Upload response
```

### Credential structure

Temporary AWS credentials contain:

```json
{
  "AccessKeyId": "ASIAEXAMPLE",
  "SecretKey": "example-secret",
  "SessionToken": "example-session-token",
  "Expiration": "2026-12-04T12:00:00Z"
}
```

The values above are illustrative.

The session token is required when signing requests with temporary credentials.

Credentials must be treated as secrets even though they are temporary.

### Credential lifecycle

Temporary credentials:

- Have an expiration time.
- Are associated with an assumed IAM role session.
- Can be refreshed by obtaining new credentials through the appropriate Identity Pool flow.
- Must not be stored as permanent application credentials.
- Should be cached securely by the AWS SDK where possible.

Do not assume credentials remain valid for the entire user session.

Applications must handle expiration and refresh failures without exposing credentials or interrupting unrelated application operations.

## Python Integration

Python applications can use the AWS SDK for Python (`boto3`) to interact with Identity Pools.

In a browser or mobile application, use the platform's supported AWS SDK or credential provider rather than embedding a backend service's permanent AWS credentials.

Python examples are useful for backend orchestration, integration tests, and trusted server-side workflows.

### Install dependencies

```bash
pip install boto3
```

### Obtain an Identity ID and credentials

```python
import boto3

REGION = "us-east-1"
IDENTITY_POOL_ID = (
    "us-east-1:12345678-1234-1234-1234-123456789012"
)

USER_POOL_PROVIDER = (
    "cognito-idp.us-east-1.amazonaws.com/"
    "us-east-1_example"
)

USER_POOL_ID_TOKEN = "<user-pool-id-token>"

identity_client = boto3.client(
    "cognito-identity",
    region_name=REGION,
)

identity_response = identity_client.get_id(
    IdentityPoolId=IDENTITY_POOL_ID,
    Logins={
        USER_POOL_PROVIDER: USER_POOL_ID_TOKEN,
    },
)

identity_id = identity_response["IdentityId"]

credentials_response = identity_client.get_credentials_for_identity(
    IdentityId=identity_id,
    Logins={
        USER_POOL_PROVIDER: USER_POOL_ID_TOKEN,
    },
)

credentials = credentials_response["Credentials"]

print("Identity ID:", identity_id)
print("Expiration:", credentials["Expiration"])
```

This example demonstrates the API sequence. Do not print credentials or tokens in production logs.

### Use temporary credentials with boto3

```python
import boto3
from datetime import datetime, timezone


def create_s3_client(credentials: dict, region: str):
    expiration = credentials["Expiration"]

    if expiration <= datetime.now(timezone.utc):
        raise ValueError("Temporary AWS credentials have expired")

    return boto3.client(
        "s3",
        region_name=region,
        aws_access_key_id=credentials["AccessKeyId"],
        aws_secret_access_key=credentials["SecretKey"],
        aws_session_token=credentials["SessionToken"],
    )
```

For production systems, prefer the SDK's credential-provider abstractions and refresh behavior rather than manually passing credential dictionaries throughout the application.

Do not build a long-lived backend service around credentials copied from a browser or mobile client. Backend services should normally use workload identity, such as an ECS task role, EKS workload identity, or EC2 instance profile.

## Direct S3 Access from Client Applications

One of the most common Identity Pool use cases is allowing a mobile or browser application to upload files directly to S3.

The application obtains temporary credentials and uses them to sign S3 requests.

### Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[User Pool Authentication]
    B --> C[Identity Pool]
    C --> D[Temporary AWS Credentials]
    D --> E[S3 API]
    E --> F[User-specific S3 Prefix]
    G[Backend API] --> H[Metadata Validation]
    H --> I[PostgreSQL]
    F --> G
```

### Example IAM policy

A policy can restrict an identity to its own object prefix:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOwnPrefix",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::application-uploads",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "private/${cognito-identity.amazonaws.com:sub}/*",
            "private/${cognito-identity.amazonaws.com:sub}"
          ]
        }
      }
    },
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

The application should not be allowed to select an arbitrary user's prefix.

### Backend responsibilities

Direct S3 uploads reduce backend bandwidth consumption, but they do not eliminate backend responsibilities.

A backend service should still handle:

- Business-level authorization.
- File metadata persistence.
- Ownership validation.
- File type and size validation.
- Malware scanning where required.
- Workflow state transitions.
- Audit logging.
- Asynchronous processing through SQS, EventBridge, or Celery.

S3 object access permissions should not be treated as proof that a file is valid or safe to process.

## Identity Pools with Django and FastAPI

Identity Pools are commonly used by client applications. Django and FastAPI backends generally should not use client-provided temporary credentials as their primary service identity.

A typical architecture separates client authorization from backend AWS access.

### Recommended architecture

```mermaid
flowchart TD
    A[Web or Mobile Client] --> B[Cognito User Pool]
    B --> C[JWT]
    A --> D[Backend API]
    D --> E[JWT Validation]
    E --> F[Application Authorization]
    F --> G[PostgreSQL]
    D --> H[AWS SDK]
    H --> I[Backend IAM Role]
    I --> J[S3 / SQS / Other Services]
    A --> K[Identity Pool]
    K --> L[Temporary Client Credentials]
    L --> M[Direct S3 Access]
```

### Backend authorization

A backend should validate the appropriate User Pool JWT and enforce application-level authorization.

For example:

- Validate issuer and signature.
- Validate expiration.
- Validate `token_use`.
- Validate the expected client or audience.
- Enforce scopes and application permissions.
- Check resource ownership in the database.

Identity Pool credentials are not a replacement for backend authorization.

### When to use direct client access

| Requirement | Recommended approach |
|---|---|
| Backend uploads files to S3 | Backend IAM role |
| Browser uploads directly to S3 | Identity Pool or presigned URL |
| Mobile application downloads user-specific objects | Identity Pool with restricted IAM policy or backend-mediated access |
| Sensitive file processing | Backend-controlled workflow |
| Long-running background jobs | Workload IAM role |
| Fine-grained business authorization | Backend API and application policy |

Presigned URLs are often preferable when the backend must control each upload or download operation individually.

Identity Pools are useful when clients need broader but still tightly scoped temporary AWS access.

## Credential Security

Identity Pools reduce the need to distribute permanent AWS credentials, but temporary credentials still provide real AWS permissions.

A compromised client can use credentials until they expire or become otherwise invalid.

### Security controls

| Control | Recommendation |
|---|---|
| IAM permissions | Grant only required actions and resources |
| Trust policy | Restrict the Identity Pool using the `aud` condition |
| Guest identities | Disable unless required |
| Credential lifetime | Use appropriate role session durations |
| Token handling | Never log or expose provider tokens |
| Client storage | Use secure platform storage |
| S3 access | Enforce identity-specific prefixes |
| TLS | Use HTTPS for all authentication and AWS API requests |
| CORS | Configure only required browser origins and methods |
| Monitoring | Track role assumptions and sensitive AWS operations |
| Data protection | Use S3 encryption and appropriate bucket policies |

### Credential exposure

Do not:

- Commit temporary credentials to source control.
- Store credentials in browser local storage without understanding the security implications.
- Include credentials in URLs or query strings.
- Write credentials to application logs.
- Send credentials to third-party analytics services.
- Use Identity Pool credentials as a substitute for backend workload identity.

Use secure storage and platform-supported credential providers.

### IAM policy boundaries

A secure Identity Pool design requires more than a narrow role policy.

Review:

- Identity Pool role trust policies.
- IAM permission policies.
- S3 bucket policies.
- KMS key policies.
- Resource-based policies.
- Organization service control policies.
- Permissions boundaries.
- VPC endpoint policies where applicable.

An explicit deny in an applicable policy can override an allow. Conversely, an allow from another applicable policy may grant access beyond what a single reviewed policy suggests.

Evaluate effective permissions across the complete authorization path.

## Role Mapping and Multi-Tenant Applications

Multi-tenant applications need strict separation between tenant identities and tenant resources.

Identity Pools can participate in tenant-aware authorization, but they should not be the only enforcement mechanism.

### Tenant isolation example

Consider a SaaS application where users belong to different organizations.

```text
Tenant A
  ├── User A1
  ├── User A2
  └── S3 prefix: tenants/tenant-a/

Tenant B
  ├── User B1
  ├── User B2
  └── S3 prefix: tenants/tenant-b/
```

A trusted tenant attribute can be used in a role-mapping or principal-tag design when the provider and IAM configuration support it.

The backend must verify tenant membership and ownership independently.

### Recommended tenant controls

- Derive tenant membership from trusted backend-managed records.
- Do not trust a tenant ID supplied directly by the client.
- Avoid mutable user attributes as the sole source of authorization.
- Use IAM policy variables only with verified principal tags or supported identity attributes.
- Validate tenant ownership for every backend resource operation.
- Use separate AWS accounts or stronger isolation boundaries for high-risk tenants when required.

IAM role mapping is not a complete multi-tenant authorization system.

## Identity Pools and Temporary Credential Refresh

Temporary credentials expire. Applications must obtain replacement credentials before or after expiration, depending on the SDK's credential-provider behavior.

A robust client implementation should:

1. Store provider tokens securely.
2. Use an AWS SDK credential provider that supports refreshing.
3. Refresh provider authentication when its token expires.
4. Request new Identity Pool credentials.
5. Retry safe AWS operations when credentials expire.
6. Avoid retrying non-idempotent operations without an idempotency strategy.

### Refresh considerations

There are two separate expiration concerns:

- **Identity provider token expiration:** The User Pool or external provider token may expire.
- **AWS credential expiration:** The temporary STS credentials may expire independently.

Refreshing AWS credentials does not necessarily refresh the original authentication session.

The application must handle both lifecycles.

## Identity Pool Monitoring and Auditing

Identity Pools participate in authentication and AWS authorization flows. Monitoring should cover both identity operations and downstream resource access.

### CloudTrail

AWS CloudTrail can record supported Cognito Identity API operations and STS role-assumption activity.

Useful events include:

- Identity Pool configuration changes.
- Identity API calls.
- IAM role changes.
- STS role assumptions.
- Sensitive S3 operations.
- Changes to bucket policies and KMS permissions.

Use CloudTrail to investigate unexpected identity activity and changes to access configuration.

### CloudWatch

CloudWatch can be used for application and service operational monitoring.

Monitor:

- Identity credential acquisition failures.
- Authentication-provider errors.
- Credential refresh failures.
- S3 authorization failures.
- Application upload and download failures.
- Unusual API request rates.
- Backend authorization failures.

Cognito Identity Pools do not expose every application-level metric automatically. Emit application metrics for credential acquisition latency, refresh failures, and downstream operation outcomes.

### Logging practices

Log:

- Correlation IDs.
- Identity Pool IDs where operationally useful.
- Non-sensitive identity references.
- AWS request IDs.
- Authorization failure categories.
- Operation results.

Never log:

- Access keys.
- Secret keys.
- Session tokens.
- User Pool JWTs.
- Developer identity tokens.

## Reliability and Scalability

Identity Pools remove the need for applications to manage permanent AWS credentials, but they introduce a dependency on identity and credential acquisition services.

### Reliability considerations

- Handle transient network failures with bounded retries and exponential backoff.
- Refresh credentials before expiration when supported by the SDK.
- Avoid requesting credentials independently for every AWS operation.
- Cache credentials securely within the supported SDK credential provider.
- Avoid retry storms when the identity provider or Cognito APIs are unavailable.
- Use request timeouts and cancellation where supported.
- Make upload and processing operations idempotent.

### Scalability considerations

Identity Pool credential acquisition is typically separate from downstream AWS operations.

After obtaining credentials, clients can make authorized requests directly to AWS services. This can reduce backend API traffic and transfer load.

However:

- Credential acquisition still depends on Cognito and STS.
- Large client populations can generate credential-refresh bursts.
- Direct S3 access can increase the number of requests reaching S3.
- IAM policies must remain manageable as the number of users and tenants grows.
- Application-level rate limits and quotas are still necessary.

Use SDK caching and sensible refresh behavior to avoid unnecessary credential requests.

### High availability

For production systems:

- Design applications to handle temporary identity-provider or credential-service failures.
- Avoid hard dependencies on Identity Pool availability for unrelated backend operations.
- Keep backend service credentials independent from client Identity Pool sessions.
- Use durable storage and asynchronous processing for critical uploads.
- Provide retryable workflows for interrupted client operations.

An Identity Pool does not automatically provide application-level disaster recovery. Identity Pool configuration, IAM roles, trust policies, and provider registrations should be reproducible through infrastructure as code.

## Cost Considerations

Identity Pools participate in AWS identity and credential operations. Evaluate the broader cost of the authentication architecture rather than assuming that temporary credential issuance is the only cost component.

Potential cost areas include:

- Cognito User Pool usage and applicable pricing tiers.
- External identity provider charges.
- SMS and email delivery for authentication flows.
- S3 storage and request charges.
- Data transfer.
- KMS requests where customer-managed keys are used.
- CloudTrail data events and log storage.
- CloudWatch metrics and logs.

Direct client-to-S3 access can reduce backend compute and data transfer through application servers, but it may increase direct S3 request volume.

Review current AWS pricing and service quotas before production deployment.

## Infrastructure as Code

Identity Pool configuration should be managed through infrastructure as code to support repeatable deployments and controlled changes.

CloudFormation provides the `AWS::Cognito::IdentityPool` resource.

### CloudFormation example

```yaml
Resources:
  ApplicationIdentityPool:
    Type: AWS::Cognito::IdentityPool
    Properties:
      IdentityPoolName: application-identity-pool
      AllowUnauthenticatedIdentities: false
      CognitoIdentityProviders:
        - ProviderName: !Sub
            - cognito-idp.${AWS::Region}.amazonaws.com/${UserPoolId}
            - UserPoolId: !Ref ApplicationUserPool
          ClientId: !Ref ApplicationUserPoolClient
          ServerSideTokenCheck: true

  AuthenticatedIdentityRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: application-cognito-authenticated-role
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Federated: cognito-identity.amazonaws.com
            Action: sts:AssumeRoleWithWebIdentity
            Condition:
              StringEquals:
                cognito-identity.amazonaws.com:aud: !Ref ApplicationIdentityPool
              ForAnyValue:StringLike:
                cognito-identity.amazonaws.com:amr: authenticated
      Policies:
        - PolicyName: application-upload-policy
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:PutObject
                Resource:
                  - !Sub
                    - arn:${AWS::Partition}:s3:::${BucketName}/private/\${cognito-identity.amazonaws.com:sub}/*
                    - BucketName: !Ref ApplicationUploadsBucket

  IdentityPoolRoleAttachment:
    Type: AWS::Cognito::IdentityPoolRoleAttachment
    Properties:
      IdentityPoolId: !Ref ApplicationIdentityPool
      Roles:
        authenticated: !GetAtt AuthenticatedIdentityRole.Arn
```

The example assumes that `ApplicationUserPool`, `ApplicationUserPoolClient`, and `ApplicationUploadsBucket` are defined elsewhere in the template.

Review generated CloudFormation and IAM policies before deployment. Test policy-variable substitution and role assumption in the target account.

### Deployment recommendations

- Keep Identity Pool and User Pool configuration in the same infrastructure repository where practical.
- Use environment-specific parameters for account and Region values.
- Avoid embedding secrets in templates.
- Review IAM trust policies during pull requests.
- Run infrastructure validation and policy checks in CI/CD.
- Use separate AWS accounts for development, staging, and production.
- Detect configuration drift.
- Test role assumption and actual resource access after deployment.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is a problem | Recommended approach |
|---|---|---|
| Confusing User Pools with Identity Pools | They perform different responsibilities | Use User Pools for authentication and Identity Pools for AWS credentials |
| Giving authenticated users administrator access | A compromised client gains broad AWS access | Apply least-privilege IAM policies |
| Enabling guest access without a requirement | Anonymous clients may receive unnecessary AWS permissions | Disable unauthenticated identities by default |
| Omitting the `aud` trust condition | Other Identity Pools may be able to assume the role | Restrict the trust policy to the intended Identity Pool |
| Using User Pool `sub` as an Identity Pool ID | The identifiers represent different identity domains | Use the correct identity identifier for each operation |
| Trusting client-provided tenant IDs | Users may access another tenant's resources | Derive tenant authorization from trusted backend data |
| Treating temporary credentials as harmless | They still grant real AWS permissions | Protect credentials and restrict their scope |
| Ignoring credential expiration | AWS operations fail when sessions expire | Use refresh-capable SDK credential providers |
| Using Identity Pool credentials for backend workloads | Client credentials couple backend operations to user sessions | Use workload IAM roles |
| Relying only on IAM for business authorization | IAM does not enforce every application ownership rule | Validate authorization in the backend |
| Logging credentials for debugging | Logs become a credential-exfiltration path | Log request IDs and error categories instead |
| Assuming role changes instantly revoke active credentials | Existing temporary sessions may remain usable until expiration or other applicable revocation mechanisms take effect | Use short sessions and application-level controls for sensitive operations |

## Troubleshooting

### `NotAuthorizedException`

Possible causes:

- Invalid or expired provider token.
- Incorrect provider name.
- Incorrect User Pool or app client configuration.
- Identity Pool provider configuration mismatch.
- Token supplied in the wrong format.

Verify the token issuer, provider name, region, app client ID, and token expiration.

### `InvalidIdentityPoolConfigurationException`

Possible causes:

- Incorrect IAM role configuration.
- Invalid role trust relationship.
- Missing role attachment.
- Incorrect Identity Pool ID.
- Incompatible identity-provider configuration.

Inspect the Identity Pool role attachment and IAM trust policy.

### `AccessDeniedException`

Possible causes:

- The assumed IAM role lacks the required permission.
- The role trust policy does not permit the identity.
- An explicit deny applies.
- An S3 bucket policy or KMS key policy blocks access.
- A condition or resource ARN does not match the request.

Inspect the actual assumed role, CloudTrail event, IAM policies, and resource policies.

### S3 upload succeeds for one user but fails for another

Possible causes:

- Incorrect identity-specific prefix.
- Incorrect principal-tag mapping.
- A policy variable does not resolve as expected.
- Role mapping selects a different role.
- Bucket policy conditions differ by principal.

Inspect the assumed role session and the effective resource ARN. Test using separate identities rather than relying only on administrator credentials.

### Credentials expire unexpectedly

Possible causes:

- The application does not refresh credentials.
- The provider token has expired.
- The application caches credentials beyond their expiration.
- The credential provider cannot reach Cognito or STS.
- Role session duration is shorter than expected.

Use a supported refresh-capable credential provider and handle both provider-token and AWS-credential expiration.

## Testing Strategy

Identity Pool behavior should be tested at both the identity and AWS authorization layers.

### Configuration tests

Verify:

- Unauthenticated identities are disabled unless required.
- Provider identifiers match the intended User Pool or external provider.
- Authenticated and unauthenticated roles are attached correctly.
- Trust policies restrict the expected Identity Pool.
- IAM policies contain only required actions and resources.

### Integration tests

Test the following scenarios:

| Scenario | Expected result |
|---|---|
| Valid authenticated provider token | Identity ID and credentials are returned |
| Expired provider token | Credential acquisition is rejected |
| Invalid provider token | Credential acquisition is rejected |
| Guest access disabled | Unauthenticated identity flow is rejected |
| Authenticated user uploads to own prefix | Upload succeeds |
| Authenticated user uploads to another user's prefix | Access denied |
| Role lacks required permission | AWS operation is denied |
| Expired temporary credentials | Operation fails until credentials are refreshed |
| Invalid role trust policy | Role assumption fails |

### Security tests

- Attempt cross-user S3 access.
- Attempt cross-tenant resource access.
- Test guest permissions independently.
- Verify that provider claims cannot be manipulated to obtain elevated roles.
- Test behavior after disabling a user or revoking a provider session.
- Verify that application logs do not contain tokens or credentials.

Use non-production AWS accounts and isolated test resources for integration testing.

## Interview Questions

### What is Amazon Cognito Identity Pools?

Identity Pools exchange identities from supported identity providers for temporary AWS credentials. Applications use those credentials to access AWS resources under an IAM role.

### What is the difference between User Pools and Identity Pools?

User Pools authenticate users and issue JWTs. Identity Pools exchange authenticated or guest identities for temporary AWS credentials through STS.

### Why does Cognito use STS?

STS issues temporary credentials for an IAM role. This avoids distributing long-term AWS access keys to client applications.

### What is an Identity ID?

An Identity ID uniquely identifies an identity within an Identity Pool. It is distinct from a User Pool username and the User Pool JWT `sub` claim.

### What is the purpose of authenticated and unauthenticated roles?

The authenticated role grants permissions to identities authenticated through configured providers. The unauthenticated role grants restricted permissions to guest identities when guest access is enabled.

### What is the purpose of the `aud` condition in the trust policy?

It restricts role assumption to the intended Identity Pool, preventing an unrelated Identity Pool from using the same trust relationship.

### Can Identity Pools replace a backend authorization system?

No. IAM controls AWS resource permissions, while the backend must still enforce business rules, ownership, tenant isolation, and application-specific authorization.

### When should an application use presigned URLs instead of Identity Pool credentials?

Use presigned URLs when the backend should authorize individual upload or download operations without giving the client broader AWS credentials. Use Identity Pools when clients need controlled direct access to AWS services.

### Are temporary AWS credentials safe to expose to a browser or mobile application?

They can be used in client applications when designed for that purpose, but they must be treated as secrets. Their permissions should be narrowly scoped, their lifetime controlled, and their storage protected.

### Does disabling a User Pool user immediately invalidate every existing AWS credential?

Not necessarily. Existing temporary AWS sessions may remain usable until expiration or until an applicable revocation mechanism takes effect. Design sensitive operations with additional backend authorization and session controls.

### How would you implement tenant isolation with Identity Pools?

Use trusted identity attributes and carefully configured role mapping or principal tags where appropriate. Restrict IAM resource access and independently validate tenant ownership in the backend.

## Key Takeaways

- Cognito User Pools authenticate users; Identity Pools exchange provider identities for temporary AWS credentials.
- Identity Pools use IAM roles and STS to provide controlled access to AWS services without distributing permanent credentials.
- Trust policies must restrict the intended Identity Pool, and permission policies must enforce least privilege.
- Direct client access to S3 can reduce backend load, but business authorization, validation, and tenant isolation remain backend responsibilities.
- Treat temporary credentials as sensitive, implement refresh handling, and monitor identity and resource-access activity.